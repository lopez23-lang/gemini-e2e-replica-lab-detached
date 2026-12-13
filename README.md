# gemini-e2e-replica-lab (réplica de laboratorio)

Réplica privada y mínima del par de workflows `trigger_e2e.yml` → `chained_e2e.yml`
de google-gemini/gemini-cli, con el fin de comprobar la mecánica del artefacto
(`repo_name` / `head_sha`) y el checkout posterior en un contexto `workflow_run`.

Reglas de la réplica:
- Repo privado. No es el repo de Google ni contiene su código.
- Runner de GitHub (`ubuntu-latest`), no self-hosted.
- Secreto `GEMINI_API_KEY` falso (`FAKE-LAB-KEY-0000`). Nunca una clave real.
- Las sondas solo imprimen la longitud de la clave, nunca su valor.
- Los comandos de build y de test del original se sustituyen por `echo`.

Qué prueba: que el `workflow_run` descarga el artefacto del PR, toma `REPO` y `SHA`
de él y hace checkout de ese repo y SHA antes de un paso que recibe el secreto.

Qué NO prueba: si GitHub exige aprobación para ejecutar workflows de PRs de forks
externos. Eso requiere un fork desde otra cuenta, y no está hecho aquí.

Cambio desde el fork de la cuenta de prueba.
Segundo cambio de prueba desde el fork.
Cambio desde el fork publico.
