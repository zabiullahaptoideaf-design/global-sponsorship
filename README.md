# Global Sponsorship Group — rediseño

Propuesta de rediseño del sitio de Global Sponsorship Group con motion graphics: estadio animado en canvas, puente marcas ↔ propiedades, marcador tipo odómetro, canchas dibujadas en línea y ciclo 360°. Incluye una web instalable (PWA) y un wrapper Android.

## Instalación desde el navegador

Despliega el sitio completo por HTTPS. En Android abre el sitio en Chrome y usa **Instalar aplicación** o **Añadir a pantalla de inicio**. En iPhone abre el sitio en Safari, toca **Compartir** y elige **Añadir a pantalla de inicio**.

## Ver en local

```bash
python -m http.server 5181
```

Abre http://localhost:5181. La instalación PWA y el service worker requieren HTTPS o localhost.

## APK de Android

El workflow **Android APK** construye un APK de depuración. En GitHub abre **Actions → Android APK → Run workflow** y descarga el artefacto `GlobalSponsorship-Android-APK` cuando termine. El APK se puede instalar directamente en un dispositivo Android; puede ser necesario permitir la instalación desde esa fuente. Es un APK de depuración, no una versión firmada para publicar en Google Play.

La app Android empaqueta el `index.html` y los recursos web desde la raíz del repositorio al compilar.

## Despliegue en Render

`render.yaml` define un sitio estático. En Render: **New → Blueprint**, elige este repositorio y aplica. Cada push a `main` vuelve a publicar el sitio.
