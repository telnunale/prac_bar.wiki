#  Guía de Despliegue Completa — prac_bar

Esta guía detalla los pasos necesarios para desplegar la aplicación **prac_bar** en las diferentes plataformas soportadas por Flutter: Android, iOS y Web.

---

## 📋 Requisitos Previos Generales

Antes de comenzar con el despliegue en cualquier plataforma, asegúrate de tener:

- ✅ **Flutter SDK** instalado y actualizado (versión 3.0 o superior recomendada)
- ✅ Ejecutar `flutter doctor` para verificar que no hay problemas en tu entorno
- ✅ Código fuente del proyecto descargado y funcional
- ✅ Dependencias instaladas: `flutter pub get`

Verifica tu instalación con:
```bash
flutter doctor -v
flutter --version
```

---

##  1. Despliegue en Android

### 1.1. Configuración del Entorno

**Requisitos:**
- **Android Studio** instalado (versión 2022.1 o superior)
- **SDK de Android** configurado (API level 21 o superior)
- **Java Development Kit (JDK)** versión 11 o superior

**Verificación:**
```bash
flutter doctor
# Debe mostrar ✓ para "Android toolchain"
```

### 1.2. Configuración del Proyecto

#### Actualizar `pubspec.yaml`
Verifica que las dependencias estén actualizadas:
```yaml
environment:
  sdk: ">=3.0.0 <4.0.0"
  flutter: ">=3.0.0"
```

#### Configurar `android/app/build.gradle`
Asegúrate de tener configurada la versión mínima del SDK:
```gradle
android {
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 34
        versionCode 1
        versionName "1.0.0"
    }
}
```

### 1.3. Generar APK para Pruebas

Para generar un **APK de debug** (pruebas rápidas):
```bash
flutter build apk --debug
```

Para generar un **APK de release** (distribución):
```bash
flutter build apk --release
```

**Ubicación del archivo:**
```
build/app/outputs/flutter-apk/app-release.apk
```

**Instalación directa en dispositivo:**
```bash
flutter install
# o manualmente:
adb install build/app/outputs/flutter-apk/app-release.apk
```

### 1.4. Generar AAB para Google Play Store

El formato **Android App Bundle (AAB)** es obligatorio para publicar en Google Play Store.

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

## 🍎 2. Despliegue en iOS

### 2.1. Configuración del Entorno

**Requisitos obligatorios:**
- **macOS** (Monterey 12.0 o superior)
- **Xcode** instalado desde App Store (versión 14.0 o superior)
- **CocoaPods** instalado: `sudo gem install cocoapods`
- **Cuenta de Apple Developer**:
  - Gratuita: solo pruebas en dispositivo físico (7 días)
  - De pago ($99/año): publicación en App Store

**Verificación:**
```bash
flutter doctor
# Debe mostrar ✓ para "Xcode - develop for iOS"
```

### 2.2. Configuración del Proyecto

#### Actualizar dependencias de iOS
```bash
cd ios
pod install
cd ..
```

#### Configurar el Bundle Identifier

1. Abre `ios/Runner.xcodeproj` en Xcode
2. Selecciona el proyecto "Runner" en el navegador
3. En "General" → "Identity", establece:
   - **Bundle Identifier**: `com.tuempresa.pracbar` (único y exclusivo)
   - **Version**: `1.0.0`
   - **Build**: `1`

### 2.3. Generar IPA para Distribución

```bash
flutter build ipa --release
```

**Ubicación del archivo:**
```
build/ios/ipa/prac_bar.ipa
```

### 2.4. Pruebas en Dispositivo Físico (sin publicar)

#### Opción 1: Desde Xcode (recomendado)

1. Abre `ios/Runner.xcodeproj` en Xcode
2. Conecta tu iPhone/iPad por USB
3. Selecciona tu dispositivo en la barra superior
4. Ve a **Signing & Capabilities**:
   - Marca "Automatically manage signing"
   - Selecciona tu Apple ID en "Team"
5. Pulsa el botón  **Run**

#### Opción 2: Desde Flutter CLI

```bash
flutter run --release
```

**Nota:** La primera vez tendrás que "confiar" en el desarrollador desde **Ajustes → General → VPN y gestión de dispositivos** en tu iPhone.

### 2.5. Publicar en App Store

#### Paso 1: Crear App en [App Store Connect](https://appstoreconnect.apple.com/)

1. Accede a [App Store Connect](https://appstoreconnect.apple.com)
2. **Mis Apps** → **+** → **Nueva App**
3. Completa:
   - Plataforma: iOS
   - Nombre: `prac_bar`
   - Bundle ID: El mismo configurado en Xcode
   - SKU: `pracbar001`
   - Idioma principal: Español

#### Paso 2: Preparar Materiales

Necesitarás:
- **Icono** de la app (1024x1024 px, sin transparencias)
- **Screenshots** (diferentes tamaños según dispositivos):
  - iPhone 6.7": 1290 x 2796 px
  - iPhone 6.5": 1242 x 2688 px
  - iPhone 5.5": 1242 x 2208 px
  - iPad Pro 12.9": 2048 x 2732 px
- **Descripción** de la aplicación
- **Palabras clave** para búsqueda
- **URL de soporte** y **política de privacidad**

#### Paso 3: Subir el IPA

**Opción A: Desde Xcode (recomendado)**
1. En Xcode: **Product** → **Archive**
2. Una vez completado, se abre el Organizer
3. Selecciona el archivo y pulsa **Distribute App**
4. Elige **App Store Connect**
5. Sigue el asistente

**Opción B: Usando Transporter**
1. Descarga la app **Transporter** desde App Store
2. Arrastra el archivo `.ipa`
3. Pulsa **Deliver**

#### Paso 4: Configurar la Versión

1. En App Store Connect, ve a tu app
2. En "Información de la app" completa todos los campos
3. Añade screenshots y videos (opcional)
4. Selecciona el build subido
5. Completa el cuestionario de clasificación de contenido
6. **Enviar a revisión**

**Tiempo de revisión:** Generalmente 24-48 horas.

---

##  3. Despliegue en Web

### 3.1. Configuración del Proyecto Web

#### Actualizar `web/index.html` (opcional)

Personaliza el título y la descripción:
```html
<head>
  <title>prac_bar - Gestión de Pedidos</title>
  <meta name="description" content="Aplicación para gestión de pedidos en bares">
</head>
```

### 3.2. Generar Build de Producción

```bash
flutter build web --release
```

Para optimizar el rendimiento:
```bash
flutter build web --release --web-renderer html
# o para mejor rendimiento gráfico:
flutter build web --release --web-renderer canvaskit
```

**Ubicación de archivos:**
```
build/web/
├── index.html
├── main.dart.js
├── flutter.js
├── assets/
└── ...
```

### 3.3. Probar Localmente

Usa un servidor local para probar:
```bash
# Con Python 3
cd build/web
python -m http.server 8000

# Con Node.js (npx)
npx http-server build/web -p 8000
```

Abre en el navegador: `http://localhost:8000`

### 3.4. Opciones de Hosting

#### Opción 1: Firebase Hosting  (Recomendado)

**Ventajas:** Gratis, CDN global, HTTPS automático, integración con Flutter.

**Pasos:**
```bash
# Instalar Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Inicializar proyecto
firebase init hosting

# Durante la configuración:
# - ¿Directorio público? → build/web
# - ¿Configurar como SPA? → Sí (Y)
# - ¿Sobrescribir index.html? → No (N)

# Desplegar
firebase deploy
```

Tu app estará en: `https://tu-proyecto.web.app`

#### Opción 2: Vercel

**Ventajas:** Despliegue automático desde Git, gratis, dominio personalizado.

**Pasos:**
1. Conecta tu repositorio en [[vercel.com](https://vercel.com/)](https://vercel.com)
2. Configuración del proyecto:
   - **Build Command**: `flutter build web --release`
   - **Output Directory**: `build/web`
3. Deploy automático en cada push

#### Opción 3: Netlify

**Pasos:**
1. Arrastra la carpeta `build/web` en [[netlify.com](https://netlify.com/)](https://netlify.com)
2. O conecta con Git y configura:
   - **Build command**: `flutter build web --release`
   - **Publish directory**: `build/web`

#### Opción 4: GitHub Pages

**Pasos:**
1. Crea el repositorio en GitHub
2. Añade al `pubspec.yaml`:
```yaml
# Añade la base URL si no está en la raíz
flutter:
  # ...
  web:
    # Si tu repo se llama "pracbar"
    base-href: /pracbar/
```

3. Genera el build:
```bash
flutter build web --release --base-href "/pracbar/"
```

4. Publica en la rama `gh-pages`:
```bash
cd build/web
git init
git add .
git commit -m "Deploy"
git branch -M gh-pages
git remote add origin https://github.com/tuusuario/pracbar.git
git push -f origin gh-pages
```

Tu app estará en: `https://tuusuario.github.io/pracbar/`

