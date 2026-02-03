

---

## 1. Despliegue en Android

Para desplegar la aplicación Flutter en dispositivos Android se siguen los siguientes pasos:

Primero, asegúrate de que el entorno está configurado correctamente. Necesitas tener instalado **Android Studio** y el **SDK de Android**. En el archivo `pubspec.yaml` verifica que la versión mínima de Flutter y las dependencias están actualizadas.

Para generar el **APK de release** (versión para distribución), ejecuta desde la raíz del proyecto:

```bash
flutter build apk --release
```

El archivo generado se encontrará en:

```
build/app/outputs/flutter-apk/app-release.apk
```

Si deseas subir la aplicación a **Google Play Store**, necesitas generar un **AAB (Android App Bundle)** en lugar de un APK:

```bash
flutter build appbundle --release
```

Antes de la distribución, deberás crear una cuenta desarrollador en [[Google Play Console](https://play.google.com/console/)](https://play.google.com/console/), firmar la aplicación con un keystore y completar los datos de la ficha del juego (nombre, descripción, iconos y screenshots).

---

## 2. Despliegue en iOS

El despliegue en iOS requiere un entorno **macOS** con **Xcode** instalado. Además, necesitas una cuenta de **Apple Developer** (gratuita para pruebas en dispositivo físico, de pago para publicar en App Store).

Para compilar la versión de release:

```bash
flutter build ipa
```

El archivo `.ipa` generado se ubica en:

```
build/ios/output-ipa/
```

Para hacer pruebas en un dispositivo físico sin publicar, puedes usar **Xcode** directamente:

1. Abre el proyecto generado en `ios/Runner.xcodeproj` con Xcode.
2. Selecciona tu dispositivo físico conectado como destino.
3. Firma la aplicación con tu cuenta de Apple (en `Signing & Capabilities`).
4. Pulsa **Run**.

Para publicar en **App Store**, deberás crear un proyecto en [[App Store Connect](https://developer.apple.com/)](https://developer.apple.com/), preparar los iconos, screenshots y descripción, y subir el `.ipa` desde Xcode o mediante la herramienta `altool`.

---

## 3. Despliegue en Web

Flutter permite compilar la aplicación para que se ejecute directamente en un navegador web. Para generar la versión de producción:

```bash
flutter build web --release
```

Los archivos generados se encuentran en:

```
build/web/
```

Esta carpeta contiene todos los recursos estáticos necesarios (`index.html`, JavaScript compilado, assets, etc.) y puede desplegarse en cualquier hosting estático.

Algunas opciones comunes de hosting para la versión web son:

- **Firebase Hosting**: ofrece integración nativa con Flutter y despliegue sencillo mediante `firebase deploy`.
- **Vercel / Netlify**: permiten conectar un repositorio Git y desplegar automáticamente al hacer push.
- **GitHub Pages**: opción gratuita muy sencilla para proyectos pequeños.

Para Firebase Hosting, el flujo es:

```bash
firebase init hosting
# Selecciona build/web como directorio público
firebase deploy
```

> **Nota:** al desplegar en web, verifica que la aplicación no depende de funcionalidades exclusivas de móvil (como permisos de cámara o ubicación) sin haber habilitado sus alternativas web correspondientes.

---

*Generado para el proyecto **prac_bar** — Flutter*