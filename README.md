# Alex File Manager

Gestor de archivos para Android, creado por **Alex**. Proyecto completo de Android Studio (Kotlin + Jetpack Compose + Material 3), listo para abrir, compilar y personalizar.

## Requisitos

- Android Studio (versión Koala o más reciente recomendada)
- JDK 17 (Android Studio ya lo incluye)
- Un dispositivo o emulador con **Android 13 (API 33) o superior**

## Cómo abrirlo y generar el APK

1. Abre Android Studio → **Open** → selecciona la carpeta `AlexFileManager`.
2. Espera a que Gradle sincronice (Android Studio descargará automáticamente la versión de Gradle indicada en `gradle/wrapper/gradle-wrapper.properties` la primera vez).
3. Conecta un dispositivo Android 13+ (o crea un emulador con esa versión) y pulsa **Run ▶**, o genera el APK con **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. El primer APK generado estará en `app/build/outputs/apk/debug/app-debug.apk`.

> Este entorno de trabajo (donde se generó el código) no tiene el SDK de Android instalado, así que el proyecto se entrega como código fuente listo para compilar en Android Studio, no como un `.apk` ya compilado.

## Alternativa: generar el APK con GitHub Actions (sin instalar nada)

El proyecto incluye un workflow listo en `.github/workflows/build-apk.yml`. Para usarlo:

1. Crea un repositorio nuevo en tu cuenta de GitHub (puede ser privado).
2. Desde tu propio ordenador (no desde este chat), sube esta carpeta al repositorio:
   ```
   cd AlexFileManager
   git init
   git add .
   git commit -m "Primer commit"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
   git push -u origin main
   ```
3. En GitHub, entra en la pestaña **Actions** del repositorio: el workflow "Build APK" se ejecutará solo y compilará el proyecto en los servidores de GitHub (con acceso completo a los repositorios de Google/Gradle, sin ninguna de las restricciones de este chat).
4. Cuando termine (unos minutos), abre esa ejecución y descarga el artefacto **AlexFileManager-debug-apk** desde la sección "Artifacts": ahí está el `.apk` ya compilado.

Esto funciona con cualquier token de GitHub tuyo porque el `push` se hace directamente desde tu equipo a GitHub; no pasa por este entorno de trabajo en ningún momento.

## Funciones incluidas

- **Categorías**: Fotos, Vídeos, Documentos, Descargas, APK y explorador de "Todos los archivos".
- **Búsqueda** global de archivos por nombre desde la pantalla de inicio.
- **Filtros y orden**: por nombre, tamaño, tipo y fecha de última modificación, en orden ascendente o descendente, con chips de filtro por extensión.
- **Selección múltiple y acciones en lote**: mantén pulsado un archivo para entrar en modo selección y mover, copiar, comprimir o eliminar varios a la vez.
- **Comprimir y descomprimir ZIP**: crea archivos .zip desde cualquier selección y extrae el contenido de cualquier .zip con un toque ("Extraer aquí").
- **Crear carpetas y renombrar**: botón flotante para crear carpetas al explorar, y "Renombrar" en el menú de cada archivo.
- **Favoritos y recientes**: marca carpetas como favoritas para acceso rápido, y consulta los últimos archivos que has abierto.
- **Analizador de almacenamiento**: desglose de espacio por tipo de archivo, lista de los archivos más grandes y detector de posibles duplicados (por tamaño, y verificado por hash cuando es viable).
- **Gestor de apps instaladas**: lista todas las apps (con opción de incluir apps del sistema), permite desinstalarlas y exportar su APK como copia de seguridad a Descargas/AlexFileManager_APKs.
- **Papelera de reciclaje**: los archivos "eliminados" se mueven a una papelera privada de la app (no se borran al instante), con opción de restaurar, eliminar definitivamente o vaciar la papelera. Se autolimpia pasados 30 días.
- **Contraseña de la aplicación**: bloqueo de acceso con contraseña, guardada cifrada (nunca en texto plano) mediante `EncryptedSharedPreferences` + hash SHA-256 con sal. Se puede establecer, cambiar o quitar desde Ajustes.
- **Compartir / abrir archivos** con las apps del sistema, e instalar APKs encontrados directamente.
- **UI moderna y minimalista**: Material 3, esquinas redondeadas, color dinámico en Android 12+, tema claro/oscuro automático.
- Créditos "Creado por Alex" visibles en Inicio y en Ajustes → Acerca de.

## Permisos

La app pide el permiso especial **"Acceso a todos los archivos"** (`MANAGE_EXTERNAL_STORAGE`), necesario en Android 11+ para que un gestor de archivos pueda leer, mover y organizar cualquier archivo del dispositivo. Se solicita desde un aviso en la pantalla de Inicio, que abre los Ajustes del sistema para concederlo. También se usa `QUERY_ALL_PACKAGES` para poder listar todas las apps instaladas en el Gestor de apps.

## Estructura del proyecto

```
app/src/main/java/com/alex/filemanager/
├── MainActivity.kt
├── navigation/AppNavigation.kt          # Rutas y barra de navegación inferior
├── data/
│   ├── model/FileItem.kt                # Modelos y enumeraciones
│   ├── repository/FileRepository.kt     # Escaneo y orden de archivos
│   ├── fileops/FileOperationsManager.kt # Crear carpeta, renombrar, mover/copiar, ZIP
│   ├── analyzer/StorageAnalyzer.kt      # Analizador de almacenamiento y duplicados
│   ├── apps/AppsRepository.kt           # Lista, desinstala y exporta apps instaladas
│   ├── favorites/FavoritesManager.kt    # Carpetas favoritas
│   ├── recents/RecentsManager.kt        # Archivos abiertos recientemente
│   ├── trash/TrashManager.kt            # Papelera de reciclaje
│   └── security/PasswordManager.kt      # Contraseña cifrada de la app
├── ui/
│   ├── screens/                         # Inicio, Lista de archivos, Analizador, Apps,
│   │                                      Favoritos, Papelera, Ajustes, Bloqueo
│   ├── components/                      # Tarjetas, filas de archivo, selector de carpeta,
│   │                                      diálogos, barra de selección múltiple
│   └── theme/                           # Colores, tipografía y formas (Material 3)
└── util/                                # Utilidades de archivos y permisos
```

## Personalización rápida

- Cambiar colores: `ui/theme/Color.kt`.
- Cambiar el nombre de la app: `res/values/strings.xml` (`app_name`) y `applicationId` en `app/build.gradle.kts`.
- Cambiar el icono: sustituye `res/drawable/ic_launcher_foreground.xml` y `ic_launcher_background.xml` (o genera unos PNG con el Image Asset Studio de Android Studio: clic derecho en `res` → New → Image Asset).
