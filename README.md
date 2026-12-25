## Estado actual y hoja de ruta

**Núcleo funcional (operativo).** Historia clínica, motor de cálculo
(IMC, Karvonen, 6MWT, STS‑30, prensión, escalas de resultado),
portal del paciente y exportaciones cifradas (PBKDF2‑SHA‑256,
600 000 iteraciones, AES‑GCM‑256) funcionan íntegramente.

**Verificación desde consola.** La capa `mejoras.js` v2.0.0 expone el
motor como objeto global `RELATE`, de modo que los cálculos son
comprobables en vivo, p. ej. `RELATE.imc(84, 172) → 28.4`.

**Interfaz y dependencias.** En esta versión, **Tailwind (Play CDN
3.4.16)** y **Chart.js (4.4.1)** se cargan desde CDN. El service worker
(`relate-shell-v6`) cachea el HTML/CSS/JS propios, pero no esos
recursos externos; por tanto la primera carga requiere conexión.

**Consecuencia para la PWA.** La app es instalable y guarda su propio
código, **pero no es 100 % offline** hasta: (a) descargar los vendors a
`/vendor` y cambiar dos `<script>` en `index.html`, y (b) publicar los
iconos del `manifest.json` (`icon-192/512/180/maskable`). Mientras esos
ficheros no estén en el repositorio, el navegador registra `404` para
esas rutas y el manifest.

**Trabajo futuro planificado.** Migración de librerías a `vendor/`
(mecánica, sin cambios de código) y generación/publicación de iconos
para cerrar el ciclo offline e instalable.
