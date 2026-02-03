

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


**Ubicación del archivo:**
```
build/app/outputs/bundle/release/app-release.aab
```

### 1.5. Firma de la Aplicación (Release)

Para distribuir la aplicación necesitas firmarla digitalmente.

#### Paso 1: Crear un Keystore
```bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA \
  -keysize 2048 -validity 10000 -alias upload
```

Guarda bien la contraseña, ¡la necesitarás siempre!

#### Paso 2: Configurar la firma en el proyecto

Crea el archivo `android/key.properties`:
```properties
storePassword=TU_CONTRASEÑA_STORE
keyPassword=TU_CONTRASEÑA_KEY
keyAlias=upload
storeFile=/ruta/completa/a/upload-keystore.jks
```

#### Paso 3: Modificar `android/app/build.gradle`

Añade antes del bloque `android`:
```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}
```

Dentro del bloque `android`, añade:
```gradle
signingConfigs {
    release {
        keyAlias keystoreProperties['keyAlias']
        keyPassword keystoreProperties['keyPassword']
        storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
        storePassword keystoreProperties['storePassword']
    }
}
buildTypes {
    release {
        signingConfig signingConfigs.release
    }
}
```

### 1.6. Publicar en Google Play Store

1. **Crear cuenta de desarrollador** en [[Google Play Console](https://play.google.com/console)](https://play.google.com/console) (pago único de $25)
2. **Crear nueva aplicación** y completar:
   - Nombre de la aplicación: `prac_bar`
   - Categoría: Productividad / Negocios
   - Descripción corta y larga
   - Iconos (512x512 px)
   - Screenshots (mínimo 2, máximo 8)
   - Política de privacidad (URL)
3. **Subir el AAB** en "Producción" o "Prueba interna/cerrada"
4. **Completar el cuestionario de contenido**
5. **Enviar a revisión**

**Tiempo de revisión:** Generalmente 1-3 días.

---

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

