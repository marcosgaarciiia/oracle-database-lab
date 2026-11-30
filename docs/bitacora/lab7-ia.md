He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E025

## Entrada 1
- **Herramienta:** Claude (app de escritorio de Claude, modelo Claude Opus 5.5)
- **Prompt (literal, copiado tal cual):**
```text
hazme de guía en la realización de está práctica y ayudame a resolver los errores que vaya teniendo durante esta
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** No aplica
- **Dónde lo usé (parte, script o pregunta):** Durante la realización de todo la práctica.
- **Propósito (para qué lo necesitaba):** Para que me guiase a través del curso de la realización de la práctica y para resolver dudas o errores.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Me va diciendo qué hacer paso a paso, punto a punto.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** No aplica

## Entrada 2
- **Herramienta:** Claude (app de escritorio de Claude, modelo Claude Opus 5.5)
- **Prompt (literal, copiado tal cual):**
```text
  [FALLO] hay archivos de la base o trazas en Git  -> repasa .gitignore
RESULTADO: 1 FALLO(S). Corrige antes de abrir el PR.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```bash
git ls-files | grep -E '^backups/|\.(ora|dbf|ctl|arc|bkp|trc|prf)$'
git ls-files -z | grep -zE '^backups/|\.(ora|dbf|ctl|arc|bkp|trc|prf)$' | xargs -0 git rm --cached --
printf 'backups/\n*.ora\n*.dbf\n*.ctl\n*.arc\n*.bkp\n*.trc\n*.prf\n' >> .gitignore
```
- **Dónde lo usé (parte, script o pregunta):** Parte H, verificación final (scripts/lab7/09-verificacion-final.sh)
- **Propósito (para qué lo necesitaba):** quitar de Git los archivos de configuración de la base que había subido en labs anteriores, que la verificación marcaba como FALLO
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** la primera orden lista los archivos versionados que son copias, ficheros de la base o trazas. En mi caso eran 4 `.ora` de las evidencias de config de los Labs 4 y 6. La segunda los quita del índice de Git con `--cached`, así que siguen en mi disco pero dejan de estar versionados. La tercera los añade a .gitignore para que no vuelvan a entrar en un commit.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** docs/bitacora/lab7/evidencia/09-verificacion-final.txt (TODO OK, con la línea «ningún archivo de la base ni traza en Git»)
