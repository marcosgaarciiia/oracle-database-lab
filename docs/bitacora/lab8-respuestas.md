# Laboratorio 8 · Respuestas · E025

<!-- Las rutas son de docs/bitacora/lab8/evidencia/ (casos/ e incidentes/). Contenedor 2aaaadf41294, DBID 1509902213. -->

## Parte B · C01 · La sesión bloqueadora
1. La que bloqueaba era la sesión 176 (la pantalla de Ana): estaba INACTIVE y llevaba 19 s sin hacer nada, con su UPDATE de la cuenta 1 sin confirmar. Detrás había 3 sesiones esperando (62, 66 y 177, las tres transferencias), todas en `enq: TX - row lock contention` y pidiendo el TX de la 176 en modo X(6) (`casos/20261206T121219Z_C01_diagnosticar.txt`).
2. No es un problema de aislamiento ni de la base: es una persona que dejó una transacción abierta. Subir el aislamiento no quita el bloqueo, y reiniciar la base tira a todo el mundo para arreglar una sola sesión. Lo que hice fue matar solo esa sesión (`ALTER SYSTEM KILL SESSION '176,54070' IMMEDIATE`), así que su -10 se deshizo y las transferencias acabaron (saldo 1015). Como prevención puse `MAX_IDLE_BLOCKER_TIME = 5`: si una sesión inactiva bloquea a otra más de 5 minutos, Oracle la mata sola (`casos/20261206T121225Z_C01_solucionar.txt`, `20261206T121227Z_C01_validar.txt`).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Las dos filas del grafo (`casos/20261206T121244Z_C02_diagnosticar.txt`):
   ```
   TX-0005000E-0000028E-CE1992F3-00000000   30  66 X  6805   33 177  X 40484
   TX-00020007-00000306-CE1992F3-00000000   33 177 X 40484   30  66  X  6805
   ```
   La sesión 66 tenía la fila de una cuenta y esperaba la que tenía la 177, y la 177 tenía la otra y esperaba la de la 66. Es un círculo: ninguna podía seguir.
2. Oracle no deshace la transacción entera, solo la sentencia que estaba esperando en la sesión que elige como víctima (L1, 201->202). Luego el procedimiento hizo ROLLBACK de lo suyo, por eso los saldos quedaron 1020 / 980 (solo entró la de L2) y la suma siguió siendo 2000 (`casos/20261206T121240Z_C02_entender.txt`). Si todas las transferencias bloquean las cuentas en el mismo orden (aquí con `FOR UPDATE` y `ORDER BY`), la segunda espera a la primera pero nunca se cruzan, así que no puede haber círculo. Tras el cambio: 0 ORA-00060 y saldos 1010 / 990 (`casos/20261206T121254Z_C02_validar.txt`).

## Parte B · C03 · La clave ajena sin índice
1. El DELETE de la cuenta 10003 (que tenía 0 movimientos) estaba en `enq: TX - row lock contention`, pidiendo el TX de la cafetería en modo S(4) (REQUEST), y su ROW_WAIT_OBJ# apuntaba a MOVIMIENTO, una tabla donde el DELETE no toca ninguna fila. Esa es la pista de que la FK `FK_MOV_CUENTA` (MOVIMIENTO.ID_CUENTA) no tiene índice (`casos/20261206T121313Z_C03_diagnosticar.txt`).
2. Antes del índice el DELETE no terminaba: se quedaba esperando todo el rato que la cafetería tuviera su INSERT abierto (en `entender` ya llevaba 6 s). Después tardó 0,01 s con el INSERT todavía abierto (`casos/20261206T121329Z_C03_validar.txt`). Lo creé ONLINE para no bloquear los INSERT y UPDATE de MOVIMIENTO mientras se construía (tardó 1,20 s) (`casos/20261206T121319Z_C03_solucionar.txt`).

## Parte B · C04 · La actualización perdida
1. Esperaba 1300 (1000 + 3 × 100) y salió 1200: se perdió un ingreso, sin ningún error ni ninguna espera (`casos/20261206T121339Z_C04_entender.txt`). Más o menos lo que pasó:
   ```
   I1: lee 1000 ............ escribe 1100, COMMIT
   I2:      lee 1000 (I1 aún no confirmó) ...... escribe 1100, COMMIT   <- pisa el de I1
   I3:            lee 1100 .......................... escribe 1200, COMMIT
   ```
   Cada uno lee, calcula fuera y escribe un valor fijo, así que el que escribe después machaca al otro.
2. Las tres opciones:
   - **SELECT ... FOR UPDATE** (lo que puse): bloquea la fila desde que la lees, así nadie la pisa. Lo pagas en espera: los tres ingresos tardaron 4 s porque van uno detrás de otro (`casos/20261206T121349Z_C04_validar.txt`).
   - **UPDATE atómico** (`saldo = saldo + 100`): es lo más simple y rápido, pero solo vale si el cálculo cabe en una sentencia.
   - **Optimista con versión:** no bloquea al leer y comprueba la versión al escribir; si alguien la cambió, reintentas. Va bien con poca concurrencia, pero hay que programar los reintentos.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. La tabla PAGO_PENDIENTE la tenía la sesión 177, MODULE `L8-C09`, ACTION `cobros`, INACTIVE desde hacía 7 s, en modo RX(3). DDL_LOCK_TIMEOUT valía 0, o sea que el ALTER TABLE no espera nada y falla al momento (`casos/20261206T121403Z_C09_diagnosticar.txt`).
2. Con SKIP LOCKED el segundo cobrador cogió los pagos 3, 4, 5 y 6 sin esperar, y se saltó el que estaba bloqueado. El ALTER TABLE con `DDL_LOCK_TIMEOUT = 60` esperó 5,20 s, justo lo que tardó en irse el cobro (`casos/20261206T121413Z_C09_solucionar.txt`). Diferencias:
   - **NOWAIT:** si está ocupado, error al instante.
   - **WAIT n:** espera como mucho n segundos y luego da error.
   - **SKIP LOCKED:** no espera ni falla, se salta las filas ocupadas y coge las libres. Va genial para colas.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Antes del arreglo el pago fallaba con ORA-02290 (la 503 estaba a 0) y los saldos se quedaban en 1000 / 1000 / 0: el ROLLBACK se llevaba el pago entero (`casos/20261206T121129Z_C13_entender.txt`). Después quedan 900 / 1100 / 0 y la comisión se apunta como pendiente (pago 7) (`casos/20261206T121153Z_C13_validar.txt`). ROLLBACK TO SAVEPOINT deshace solo lo que viene después del savepoint (la comisión) y deja lo de antes (el pago). La transacción sigue abierta (en diagnosticar se ve un ID de transacción, 5.6.653) hasta el COMMIT.
2. S2 ya estaba en la cola esperando a la transacción de S1, no a la fila suelta, así que siguió esperando (la 62 esperando a la 176) hasta que S1 terminó del todo. S3 llegó nueva, vio la fila 502 libre y la cogió con NOWAIT. El UPDATE deja la tabla en modo RX(3). SHARE (S, 4) es incompatible con RX y dio ORA-00054; ROW SHARE (RS, 2) sí convive con RX y entró (`casos/20261206T121147Z_C13_diagnosticar.txt`).

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA = 500 con READ COMMITTED, 0 con SERIALIZABLE y 0 con READ ONLY (`casos/20261206T121425Z_C14_entender.txt`, `20261206T121431Z_C14_diagnosticar.txt`, `20261206T121439Z_C14_validar.txt`). Cada SELECT por separado es consistente, pero con READ COMMITTED cada uno hace su propia foto al empezar. Entre las dos sumas alguien confirmó un ingreso de 500, así que la segunda lo ve y la primera no. Con SERIALIZABLE o READ ONLY toda la transacción usa la misma foto.
2. El UPDATE dio `ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction`. El precio de alargar una transacción de solo lectura es que su foto se rehace con el undo: cuanto más dura, más undo antiguo necesita, y si ya se ha reutilizado salta ORA-01555, como en C05.

## Parte C · C05 · ORA-01555
1. El undo de la PDB era UNDO_L8, de 10 MB, NO autoextensible, con UNDO_RETENTION = 900 (`casos/20261206T121444Z_C05_provocar.txt`). El informe leyó 1 fila y falló a los 20,30 s con ORA-01555 (`casos/20261206T121506Z_C05_entender.txt`). En V$UNDOSTAT la franja de las 12:04 marcaba SSOLDERRCNT = 1, que es justo ese ORA-01555. MAXQUERYLEN me salió 0, creo que porque la consulta murió antes de que se registrara. Tras dar espacio (200 MB, autoextensible) y retención (1800 s) el informe leyó las 200 000 filas (`casos/20261206T121509Z_C05_diagnosticar.txt`, `20261206T121537Z_C05_validar.txt`).
2. El error lo sufre el lector (el informe), pero lo provoca el escritor: los lotes que hacen COMMIT cada 1000 filas dejan su undo libre para reutilizar, y el informe lo necesitaba para su foto. RETENTION GUARANTEE no es gratis porque obliga a guardar todo el undo sin caducar, y si no queda sitio los que escriben reciben ORA-30036. O sea, le pasas el problema a los escritores.

## Parte C · C06 · ORA-30036
1. La carga necesitaba 5650 bloques de undo, unos 44,1 MB (`casos/20261206T121555Z_C06_validar.txt`), y el undo era de 10 MB fijos (8,4 MB ya UNEXPIRED), así que falló a los 1,17 s con `ORA-30036 ... undo tablespace 'UNDO_L8'`. En V$UNDOSTAT salió NOSPACEERRCNT = 1 (`casos/20261206T121546Z_C06_entender.txt`, `20261206T121548Z_C06_diagnosticar.txt`).
2. Si la parto en lotes con COMMIT deja de ser todo o nada: si falla a mitad, una parte queda hecha y otra no, y tendrías que saber por dónde ibas para seguir. Además, a quien esté leyendo la tabla le puedes provocar ORA-01555 (C05). Solo lo aceptaría si la carga se puede repetir sin problema (idempotente) o guarda por dónde va, y si nadie necesita ver la tabla «entera o nada».

## Parte C · C12 · Recuperación de la instancia
1. Después de la caída, la cuenta 1 valía 1111 y la cuenta 2 valía 1000 (`casos/20261206T121625Z_C12_validar.txt`). La 1 sobrevive porque hizo COMMIT antes del SHUTDOWN ABORT (su redo ya estaba en disco). La 2 (2222) no llegó a confirmarse, así que se deshace. Líneas del alert log (`casos/20261206T121623Z_C12_solucionar.txt`):
   ```
   Crash Recovery excluding pdb 2 which was cleanly closed.
   Completed redo application of 46.06MB
   Completed crash recovery at
   ```
2. El roll forward lo hace el redo de los ficheros de redo en línea: vuelve a aplicar todo, también lo no confirmado (46,06 MB). El rollback lo hace el undo: quita lo que no tenía COMMIT, como el 2222. No hubo que restaurar nada porque no se perdió ningún fichero: solo se cayó la instancia (la memoria y los procesos) y con un STARTUP basta.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. Anoté el SCN 11380613. La cuenta 77 tenía 20 movimientos antes del borrado y 0 después, y con `AS OF SCN 11380613` recuperé los 20 (`casos/20261206T121631Z_C15_provocar.txt`, `20261206T121637Z_C15_diagnosticar.txt`, `20261206T121641Z_C15_validar.txt`). Se podían recuperar mientras el undo de ese DELETE siguiera ahí: con UNDO_RETENTION = 900, unos 15 minutos como objetivo (sin GUARANTEE no está asegurado). Pasado eso, ORA-01555.
2. La carga de 20 000 filas en la tabla temporal generó 124 776 bytes de redo con TEMP_UNDO_ENABLED = FALSE y solo 280 bytes con TRUE. Al cambiar UNDO_TABLESPACE a UNDO_L8B, los 10 segmentos de UNDOTBS1 pasaron a OFFLINE y los 10 de UNDO_L8B a ONLINE. Como no había transacciones abiertas en el viejo, no se quedó en PENDING OFFLINE (`casos/20261206T121637Z_C15_diagnosticar.txt`).

## Parte D · Incidente 1 · INC-807
- **Síntoma (con números):** el script `/tmp/t8/mantenimiento_807.sql` tenía que ampliar `PAGO_PENDIENTE.ESTADO` a VARCHAR2(12) y fallaba al momento con ORA-00054 (TM, tabla 73442). La columna seguía en 10 y había 1 sesión con la tabla bloqueada (`incidentes/20261206T121650Z_INC-807_verificar.txt`, `20261206T121651Z_INC-807_script-tal-cual.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado C (DDL o NOWAIT):
  - Ejecuté el script tal cual como U8 para leer el error entero.
  - `t8 locks PAGO_PENDIENTE`: la sesión 211 (MODULE INC-807) tenía TX en X(6) y TM en RX(3) sobre la tabla (`incidentes/20261206T121654Z_INC-807_t8-locks.txt`).
  - `t8 bloqueos` salió vacío: nadie esperaba, porque el DDL no espera, falla.
  - Con V$SESSION, V$TRANSACTION y V$LOCKED_OBJECT vi que la 211 (serial 7772) era ACTION `cobro`, INACTIVE desde hacía 12 s, con una transacción abierta desde las 12:16:46, y que `ddl_lock_timeout = 0` (`incidentes/20261206T121659Z_INC-807_sesiones.txt`).
- **Causa raíz:** una sesión de cobro con un UPDATE sin confirmar mantiene la tabla en RX(3), y un ALTER TABLE necesita la tabla en exclusiva. Con `DDL_LOCK_TIMEOUT = 0` el DDL ni siquiera espera a que la suelte: falla al instante.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** lancé el script como U8 con `ALTER SESSION SET ddl_lock_timeout = 120;` delante para que esperase. Mientras esperaba (sesión 223 en `enq: TM - contention`) maté solo la sesión de cobro abandonada: `ALTER SYSTEM KILL SESSION '211,7772' IMMEDIATE`. En cuanto soltó la tabla, el ALTER entró: `Table altered`, en 5,34 s (`incidentes/20261206T121706Z_INC-807_arreglo.txt`). Maté esa porque llevaba un rato inactiva sin confirmar (no estaba cobrando nada en ese momento) y su UPDATE se deshace, así que la pasarela puede reintentar el pago. No toqué el resto de sesiones de U8.
- **Verificación (archivo de evidencia con todo OK):** `incidentes/20261206T121709Z_INC-807_verificar.txt`: ESTADO en VARCHAR2(12) y 0 sesiones con PAGO_PENDIENTE bloqueada.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**
  - Que el script lleve siempre `ALTER SESSION SET ddl_lock_timeout = ...`. Precio: mientras el DDL espera, los DML nuevos sobre la tabla se ponen en cola detrás de él, así que el timeout no puede ser enorme.
  - Poner `MAX_IDLE_BLOCKER_TIME` (por ejemplo 5 min), como en C01. Precio: a quien deje una transacción abierta y se vaya le matan la sesión y pierde lo que no había confirmado.

## Parte D · Incidente 2 · INC-805
- **Síntoma (con números):** la carga (`UPDATE movimiento SET relleno = REVERSE(relleno)`, 200 000 filas en una sola transacción) fallaba a los 1,43 s con `ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_L8'` y se deshacía entera (`incidentes/20261206T121717Z_INC-805_carga-falla.txt`, `20261206T121715Z_INC-805_verificar.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** apartado F (el escritor):
  - `t8 undo`: el undo de la PDB era UNDO_L8, de 10 MB y NO autoextensible (8,5 MB UNEXPIRED), mientras que UNDOTBS1 (490 MB, autoextensible) no se estaba usando. V$UNDOSTAT marcaba 2 ORA-30036 en la franja 12:16-12:17 (`incidentes/20261206T121720Z_INC-805_t8-undo.txt`).
  - `t8 alert 30 ORA-30036` no sacó nada: el error le llega a la sesión, pero en mi caso no apareció en el alert log (`incidentes/20261206T121722Z_INC-805_t8-alert.txt`).
  - En DBA_DATA_FILES, el fichero era `/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf`, de 10 MB y MAX 0 (`incidentes/20261206T121724Z_INC-805_undo-antes.txt`).
  - `t8 transacciones` con la carga en marcha: al segundo ya llevaba 2123 bloques (16,6 MB) y seguía subiendo. La carga entera necesita unos 44 MB, que es lo que medí en C06 (`incidentes/20261206T121733Z_INC-805_carga-y-transacciones.txt`).
- **Causa raíz:** alguien cambió el undo de la PDB a un tablespace de 10 MB fijo, y la carga necesita unos 44 MB de undo en una sola transacción. No cabe.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' RESIZE 200M;` y `ALTER DATABASE DATAFILE '/opt/oracle/product/26ai/dbhomeFree/dbs/undo_l8_01.dbf' AUTOEXTEND ON NEXT 50M MAXSIZE 2G;`. Quedó en 200 MB, autoextensible hasta 2048 MB (`incidentes/20261206T121727Z_INC-805_arreglo.txt`). Así la carga sigue siendo una sola transacción, todo o nada. Partirla con COMMIT por lotes también quitaría el error, pero rompe la atomicidad y puede dar ORA-01555 a los informes (C05). Volver a UNDOTBS1 con `ALTER SYSTEM SET undo_tablespace = UNDOTBS1` también habría valido; preferí no cambiar qué undo usa la PDB, solo darle sitio.
- **Verificación (archivo de evidencia con todo OK):** `incidentes/20261206T121740Z_INC-805_verificar.txt`: la carga de 200 000 filas cabe y el undo es AUTOEXTENSIBLE.
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** dimensionar el undo para la transacción más grande con margen (medirla con USED_UBLK en pruebas), dejarlo siempre autoextensible con un MAXSIZE razonable, y vigilar NOSPACEERRCNT en V$UNDOSTAT. Además, que nadie cambie UNDO_TABLESPACE sin avisar. Precio: más disco reservado para el undo, y una transacción descontrolada podría comerse hasta 2 GB antes de fallar.

## Parte E · Reflexión
1. El que más me suena es C04, la actualización perdida: leer un valor, calcular en la aplicación y guardarlo es justo como lo haría yo en una práctica de programación, y no da ningún error, solo datos mal. Ahora haría el cálculo en la base (`saldo = saldo + x`) o leería con FOR UPDATE. También C01: es muy fácil dejar una transacción abierta en una herramienta gráfica sin hacer COMMIT y bloquear a todos sin darte cuenta.
2. Caso sin ★ (opcional): no he hecho ninguno de los casos sin ★.
