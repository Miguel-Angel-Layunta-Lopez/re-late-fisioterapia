# Re-Late · Fisioterapia

Aplicación web progresiva (PWA) de **gestión clínica y prescripción de ejercicio
terapéutico** para la Asociación de Enfermos de Rehabilitación Cardiaca (Re-Late),
Zaragoza. Diseñada como **prototipo de demostración con datos ficticios**.

- **Autor:** Miguel Ángel Layunta López
- **Proyecto fin de grado:** Universidad San Jorge · Zaragoza · febrero
- **App publicada:** https://miguel-angel-layunta-lopez.github.io/re-late-fisioterapia/
- **Repositorio:** `miguel-angel-layunta-lopez/re-late-fisioterapia`

> Re-Late **registra, calcula y avisa; no decide ni diagnostica**. Cada cifra tiene
> una fórmula, una fuente publicada y un rango de validez declarados. Eso no hace la
> app clínicamente válida: la hace **auditable**, que es el requisito previo.

---

## Estado actual de esta versión

| Área | Estado | Detalle |
|---|---|---|
| Historia clínica, agenda, portal del paciente | ✅ Operativo | Núcleo v5.1 |
| Motor de cálculo (antropometría, cardio, pruebas, escalas) | ✅ Operativo y verificable | Capa `mejoras.js` 2.0.0, expuesta como `RELATE` |
| Exportaciones cifradas | ✅ Operativo | PBKDF2‑SHA‑256 · 600.000 iteraciones · AES‑GCM‑256 |
| Service worker | ✅ v7 · `relate-shell-v7` | Consola **sin 404** (lista de precarga opcional vacía) |
| Interfaz (Tailwind / Chart.js) | 🟡 Por CDN en esta versión | Ver «Modo sin conexión» y «Trabajo futuro» |
| Iconos de la PWA | 🟡 `icon.svg` activo | PNG (192/512/maskable) pendientes de publicar |
| Validación clínica | ⛔ No realizada | Prototipo de demostración |

---

## Qué es

Una sola página, **sin servidor propio, sin base de datos remota y sin cuentas de
terceros**. Todo el trabajo clínico ocurre en el navegador del equipo de la consulta
y en el dispositivo del paciente. Arquitectura **local‑first**: los datos de salud no
salen del dispositivo salvo que el profesional los exporte a propósito.

### Módulos

- **Panel de control** — citas de hoy, indicador de abandono, EVA media/máxima, adherencia y alertas de seguridad.
- **Pacientes** — alta, ficha, antropometría, indicadores de seguridad, historia y evoluciones.
- **Agenda** — citas, detección de solape y recordatorios.
- **Registro clínico** — notas SOAP, constantes, goniómetro y pruebas funcionales.
- **Cardiometabólico** — zonas de entrenamiento (Karvonen), producto doble, 6MWT, cribado de Warner.
- **Escalas y cuestionarios** — EVA, escalas de resultado, STS‑30, fuerza de prensión.
- **Ejercicios y rutinas** — catálogo y prescripción de ejercicio terapéutico.
- **Adherencia** — retícula de 30 días y anillo de cumplimiento.
- **Portal del paciente** — su plan, su registro, su chat y sus constantes.
- **Consentimientos** — firma con huella SHA‑256.
- **Exportar / importar** — copia completa `.json`, con cifrado opcional.
- **Auditoría** — registro de accesos, altas, ediciones y exportaciones.

---

## Arquitectura y orden de carga

No hay *back-end*. Tres archivos sostienen la interfaz y uno la hace instalable.

| Archivo | Rol |
|---|---|
| `index.html` | Núcleo v5.1: marcado, módulos, IndexedDB y objeto global `RELATE`. Sin compilador. |
| `mejoras.js` | Capa 2.0.0: campos clínicos nuevos, motor de cálculo, paneles, avisos, exportación cifrada. Amplía sin reescribir. |
| `mejoras.css` | Capa visual de los componentes añadidos. |
| `manifest.json` | PWA: nombre, color, `start_url`, atajos e icono SVG. |
| `sw.js` | Service worker v7: navegaciones *network‑first*, recursos *stale‑while‑revalidate*, APIs/vídeo solo red. |

Orden de ejecución: `HTML` → núcleo define `RELATE` → se abre `relate_db` (v5) →
`mejoras.js` lee el DOM → inyecta campos y paneles → un `MutationObserver` mantiene
lo dinámico. La capa se carga **después** del núcleo; por eso el pie de página imprime
la versión: si falta `capa 2.0.0`, el archivo no ha cargado.

---

## Motor de cálculo y trazabilidad

Regla de diseño: **ninguna cifra llega al informe sin su expresión y su referencia**.
Un registro central (`RELATE.CITS`) asocia a cada cálculo su fórmula, su fuente y su
límite. El anexo del informe recorre solo las fórmulas que se usaron en ese paciente.

El motor está expuesto como objeto global y es **comprobable desde la consola**:

```js
typeof RELATE          // "object"
RELATE.imc(84, 172)    // 28.4
RELATE.karvonen(60, 165, 0.70)  // objetivo de zona por reserva de FC
```

### Fórmulas principales

| Cálculo | Expresión | Fuente |
|---|---|---|
| IMC | peso / altura² | OMS |
| PAM | (S + 2·D) / 3 | Fisiología estándar |
| Producto doble | FC × sistólica | Gobel et al. |
| FC máx. (por defecto) | 208 − 0,7 · edad | Tanaka, Monahan & Seals, 2001 |
| Zona (Karvonen) | FCrep + % · (FCmáx − FCrep) | Karvonen & Vuorimaa, 1988 |
| 6MWT predicho | 7,57·altura − 5,02·edad − 1,76·peso − 309 (varón) | Enright & Sherrill, 1998 |
| Fuerza de prensión | cortes 27 / 16 kg | EWGSOP2, 2019 |
| SMI (cribado) | cortes 6,4 / 5,5 kg/m² | EWGSOP2, 2019 |

> **Nota sobre el 6MWT:** la referencia correcta es *Am J Respir Crit Care Med.*
> 1998;158(5 Pt 1):1384‑7 (PMID 9817683). Predice lo que caminaría una **persona sana**
> de 40‑80 años, no lo que *debe* caminar un paciente: su uso legítimo es situar en una
> banda poblacional y, sobre todo, seguir la **evolución del mismo individuo**.

---

## Cifrado de las exportaciones

```
clave = PBKDF2(frase, salt, 600000, SHA-256) → AES-GCM-256
```

El fichero cifrado lleva el marcador `Re-Late-enc`, que permite a la importación
distinguirlo de uno plano. Tres límites que hay que enunciar siempre:

1. Solo protege la **copia exportada**, no los datos en el navegador (salvo cifrado en reposo).
2. **No existe recuperación**: perdida la frase, perdida la copia.
3. Cifrar un fichero **no equivale a cumplir el RGPD**.

---

## Privacidad y protección de datos

- **Local‑first:** no hay servidor que aloje datos de salud, por lo que en el flujo
  asistencial principal **no existe encargado del tratamiento** (art. 28 RGPD).
- **Excepciones documentadas:** el dictado por voz (Web Speech) envía audio a
  Google/Microsoft; las copias en la nube y el mantenimiento remoto sí generan encargado.
- **Base jurídica del art. 9:** hoy consentimiento explícito (9.2.a), con recomendación
  de reforzar la historia clínica con atención sanitaria (9.2.h) para que retirar el
  consentimiento no destruya la legitimación del archivo.
- El detalle completo está en el documento **RGPD‑RLF‑001 · rev. 2.0** (Registro de
  Actividad de Tratamiento, políticas y modelos de consentimiento).

---

## Cómo usarla

1. Abre la URL en **Chrome o Edge** (escritorio o móvil). La primera carga necesita internet.
2. Acepta el **aviso legal**.
3. Entra como **Profesional** (rol + PIN) o como **Paciente** (código de portal de 4 dígitos).
4. Para instalarla: botón **Instalar** en la barra de direcciones, o «Añadir a pantalla de inicio».

**PIN de demostración** (no usar en producción): admin `1234` · fisioterapia `1111` / `2222` ·
recepción `0000` · portal de paciente `0000`.

### Guardas de sesión

Cierre automático a los **15 min** · bloqueo tras **5** PIN fallidos durante **5 min** ·
rechazo de DNI duplicado · copia automática antes de importar.

---

## Modo sin conexión (estado real)

El service worker **sí cachea el código propio** (`index.html`, `mejoras.js`,
`mejoras.css`, `manifest.json`, `icon.svg`). Pero **Tailwind (Play CDN 3.4.16) y
Chart.js (4.4.1) se sirven por CDN** en esta versión, de modo que:

- la **primera carga requiere conexión**;
- tras la primera visita, los recursos del CDN quedan guardados *de paso* y el uso
  posterior es muy tolerante a cortes;
- la precarga **total** en local (carpeta `vendor/`) está prevista como mejora futura.

El modo offline **no funciona en `file://`**: usa siempre la URL publicada.

---

## Límites y trabajo futuro

- **Librerías locales:** migrar Tailwind y Chart.js a `vendor/` y sustituir dos
  etiquetas `<script>` en `index.html`. El `sw.js` v7 ya tolera esa ruta; hoy la lista
  opcional está vacía para no producir 404.
- **Iconos PNG:** publicar `icon-192.png`, `icon-512.png` y `icon-maskable-512.png`
  para una instalación PWA completa (ahora se usa `icon.svg`).
- **Fuentes primarias pendientes:** tablas normativas exactas del STS‑30 (Rikli &
  Jones) y las ponderaciones del cribado de Warner (edición ACSM). Se listan como
  *promedios orientativos* hasta su contraste.
- **Validación clínica:** la app no está validada para atención real; es un prototipo
  demostrativo con datos ficticios.

---

## Estructura del repositorio

```
re-late-fisioterapia/
├─ index.html        # núcleo v5.1
├─ mejoras.js        # capa 2.0.0 (motor RELATE)
├─ mejoras.css       # estilos de la capa
├─ manifest.json     # PWA (icono SVG, atajos)
├─ sw.js             # service worker v7
├─ icon.svg          # logotipo / icono de la app
└─ README.md         # este documento
```

---

## Referencias clave

- Organ Mundial de la Salud. *IMC y clasificación del peso.*
- Tanaka H, Monahan KD, Seals DR. *Age-predicted maximal heart rate.* Life Sci, 2001.
- Karvonen MJ, Vuorimaa I. *Heart rate and exercise intensity.* J Sports Med Phys Fitness, 1988.
- Enright PL, Sherrill DL. *Reference equations for the 6-minute walk.* Am J Respir Crit Care Med. 1998;158(5 Pt 1):1384‑7. PMID 9817683.
- Cruz-Jentoft AJ, et al. *Sarcopenia: EWGSOP2.* Age Ageing, 2019.
- Rikli RC, Jones CJ. *Senior Fitness Test Manual* (STS‑30). Human Kinetics.
- Warner BL, et al. *ACSM Risk Stratification* (parada, recomendaciones de suspensión del ejercicio).

---

## Aviso

Prototipo educativo y de demostración con datos ficticios. No sustituye el juicio
clínico ni constituye un dispositivo sanitario. El código es abierto; las librerías de
terceros conservan sus licencias (Tailwind y Chart.js, MIT).