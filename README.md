# Re-Late · Fisioterapia

PWA de gestión clínica y prescripción de ejercicio terapéutico para fisioterapeutas,
orientada a rehabilitación cardiaca. **Código abierto, sin instalación y sin servidor de
aplicación**: todo se ejecuta y se guarda en el navegador.

- **Aplicación:** https://miguel-angel-layunta-lopez.github.io/re-late-fisioterapia/
- **Autor:** Miguel Ángel Layunta López
- **Entidad:** Asociación de Enfermos de Rehabilitación Cardiaca (Zaragoza)
- **Licencia del código:** MIT · **Ejercicios (Wger):** CC-BY-SA 4.0

> ⚠️ **Prototipo con datos ficticios.** No validado clínicamente ni clasificado como producto
> sanitario (Reglamento UE 2017/745). Herramienta de apoyo y docente; no sustituye el juicio
> profesional ni el diagnóstico médico.

---

## Estado de la versión

| Componente | Valor |
|---|---|
| Núcleo (`index.html`) | **5.1** |
| Capa (`mejoras.js` / `mejoras.css`) | **2.0.0** |
| Service worker (`sw.js`) | **v6** · clave de caché `relate-shell-v6` |
| Base de datos | IndexedDB `relate_db` **v5** |
| Chart.js | **4.4.1** (local, `vendor/`) |
| Tailwind CSS | **3.4.16** (local, `vendor/`) |
| Cifrado de exportaciones | PBKDF2‑SHA‑256 **600.000 iteraciones** + AES‑GCM **256 bits** |

---

## Requisitos de ejecución

- Un navegador moderno (**Chrome o Edge** recomendados).
- Servido por **HTTPS** (GitHub Pages lo resuelve). En `file://` el service worker **no** se
  registra y la base de datos IndexedDB es otra distinta: usa siempre la URL publicada.

## Puesta en marcha local

```bash
git clone https://github.com/Miguel-Angel-Layunta-Lopez/re-late-fisioterapia.git
cd re-late-fisioterapia

# 1) Instalar librerías locales (ver "Dependencias locales" abajo)
mkdir -p vendor
curl -fsSL "https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js" \
     -o vendor/chart-4.4.1.umd.min.js
curl -fsSL "https://cdn.tailwindcss.com/3.4.16" \
     -o vendor/tailwind-3.4.16.js

# 2) Servir por HTTP (no abrir el index.html con doble clic)
python3 -m http.server 8080
# → http://localhost:8080
