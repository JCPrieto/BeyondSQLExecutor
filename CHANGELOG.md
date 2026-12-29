# Changelog

* 1.6.10
  * Actualización de AWS SDK `rds` y `sts` a `2.61.4`.
  * Actualización del Gradle Wrapper a `9.9.4`.

* 1.6.9
  * Actualización de RSyntaxTextArea a `4.1.0`, con mejoras de rendimiento al editar líneas largas.
  * Actualización de SonarScanner para Gradle a `7.6.0.18749`.

* 1.6.8
  * Actualización de MySQL Connector/J a `26.10.0` y Apache Commons Lang a `3.22.0`.

* 1.6.7
  * Actualización de Gson a `2.15.0`.
  * Actualización del controlador JDBC de PostgreSQL a `42.7.15`, que incorpora correcciones de seguridad.

* 1.6.6
  * Actualización de MariaDB Connector/J a `3.5.11`, que corrige la exposición de la contraseña en la URL de los metadatos de conexión.

* 1.6.5
  * Actualización de AWS SDK `rds` y `sts` a `2.55.7`, DBus Java core y transporte nativo a `5.2.2`
    y SLF4J Simple a `2.0.20`.
  * Actualización del Gradle Wrapper a `9.8.0` con Java 25.

* 1.6.4
  * Actualización de AWS SDK `rds`/`sts` a `2.55.2` y de DBus Java core/transporte nativo a `5.2.1`,
    manteniendo alineadas las versiones de cada familia de dependencias.
  * Versión de mantenimiento sin cambios funcionales previstos; se conserva Java 25.

* 1.6.3
  * Actualización de dependencias y tooling: Gradle Wrapper `9.7.1`, plugin SonarQube `7.5.0.8588`, AWS SDK
    `rds`/`sts` `2.54.13` y SLF4J Simple `2.0.19`.
  * Versión de mantenimiento sin cambios funcionales previstos.

* 1.6.2
  * Corrección del formulario de servidores para reutilizar la etiqueta del rol PostgreSQL y evitar componentes
    duplicados al cambiar o recargar varias veces el tipo de servidor.
  * Ampliación de las pruebas headless de `ConfigServer` para cubrir la carga de conexiones legacy, AWS y PostgreSQL, la
    selección del tipo de login y la creación, reutilización y retirada de los controles de rol.
  * Gestión automática del cierre de los recursos de `UTF8ResourceBundleControl` mediante `try-with-resources` y
    eliminación de su constructor redundante, manteniendo la lectura UTF-8 existente.
  * Refactor menor de `UtilidadesGitHub` para centralizar la clave de error usada al abrir una nueva versión.
  * Actualización de dependencias: AWS SDK `rds`/`sts` `2.53.1` y JUnit Jupiter `6.1.3`.

* 1.6.1
  * Refactor interno de `FileSystemProjectStore` para reducir la complejidad cognitiva de la generación de proyectos
    portables y de la fusión del almacén seguro, manteniendo el formato y el comportamiento existentes.
  * Refactor de `ServidorListener` mediante un creador de menús contextuales inyectable y nuevas pruebas headless con
    cobertura completa de sus condiciones de habilitación y botones del ratón.
  * Simplificación de la carga de recursos de `Mensajes` usando directamente `ResourceBundle` y eliminación de la API de
    limpieza de caché que no tenía consumidores.
  * Actualización de dependencias y tooling: Gradle Wrapper `9.7.0`, plugin SonarQube `7.4.0.8496`, MySQL Connector/J
    `26.7.0`, MariaDB JDBC `3.5.10` y JUnit Platform Launcher `6.1.3`.

* 1.6.0
  * Las conexiones PostgreSQL se identifican en `pg_stat_activity.application_name` con el nombre y la versión de
    BeyondSQLExecutor, facilitando la trazabilidad y el diagnóstico de las sentencias ejecutadas por la aplicación.
  * Refactor de la validación de `ConfigServer` mediante un notificador inyectable y ampliación de sus pruebas headless
    para cubrir campos obligatorios, tipos de login y reutilización de componentes del formulario.
  * Ajustes internos para aprovechar Java 25: punto de entrada sin parámetros y variables/patrones sin nombre en
    listeners y excepciones donde el valor no se utiliza, sin cambios funcionales previstos.

* 1.5.0
  * Migración del proyecto, la CI y la generación de releases a Java 25 LTS; las distribuciones portables requieren Java
    25 y los instaladores nativos incorporan su propio runtime Java 25.
  * Generación reproducible de releases mediante el wrapper Gradle 9.6.1, eliminando el uso de Gradle 8.7 incompatible
    con Java 25 en los jobs de publicación.
  * Activación de Compact Object Headers para reducir el consumo de memoria y la presión del recolector, junto con la
    declaración explícita del acceso nativo utilizado por JNA en scripts, tests e instaladores.
  * Carga más robusta del almacenamiento seguro cuando los JSON de metadatos o credenciales contienen `null`,
    inicializando y persistiendo modelos válidos antes de publicarlos en el gestor.
  * Normalización de la ausencia de clave en Secret Service y macOS Keychain mediante arrays vacíos, manteniendo el
    tratamiento defensivo de claves nulas o sin contenido en los consumidores.
  * Refactor interno de `MainUI` para aislar decisiones de temas, actualización, importación y exportación, con
    cobertura completa de sus condiciones mediante pruebas headless.
  * Actualización de dependencias: AWS SDK `rds`/`sts` `2.49.4` y RSyntaxTextArea `4.0.1`.

* 1.4.2
  * Corrección de robustez al inicializar el diálogo de almacenamiento seguro: el gestor queda validado en su punto de
    acceso antes de construir los componentes que dependen de él.
  * Corrección del build incremental para regenerar `build.properties` cuando cambia la versión y mantener alineada la
    versión mostrada por la aplicación con los artefactos generados.
  * Refactor interno de la migración desde `config.json`, separando la detección, el recorrido de servidores y el
    traslado de cada credencial para reducir la complejidad cognitiva sin modificar el formato ni el flujo de migración.
  * Refactor de `SwingPasswordPrompt` mediante un adaptador inyectable para probar en modo headless tanto la aceptación
    como la cancelación del diálogo, con cobertura completa de sus condiciones.
  * Ajustes de serialización Java en `SqlExecutor` y en el modelo de proveedores de `SecureStorageDialog`: los
    colaboradores exclusivos de ejecución se marcan como `transient` y el modelo declara un `serialVersionUID`.
  * Actualización de dependencias: AWS SDK `rds`/`sts` `2.49.1` y RSyntaxTextArea `4.0.0`.

* 1.4.1
  * Protección de compatibilidad en el modelo de conexiones AWS: se mantiene la región como dato persistido en
    `connections.json` al resolver las advertencias de serialización Java, con una prueba de regresión de guardado y
    carga.
  * Refactor interno de `SqlExecutor` para agrupar el plan de ejecución y sus dependencias, reducir el número de
    parámetros del constructor y tratar correctamente los colaboradores serializables o exclusivos de tiempo de
    ejecución, sin cambios funcionales previstos.
  * Refactor de `MacKeychainProvider` para inyectar la ejecución de comandos y la detección de macOS, permitiendo
    pruebas unitarias independientes del sistema operativo y del Keychain real.
  * Cobertura completa de condiciones de `MacKeychainProvider` y adaptación de las pruebas de `SqlExecutor` a sus nuevas
    estructuras internas.
  * Actualización de dependencias: AWS SDK `rds`/`sts` `2.48.1` y JUnit Jupiter/JUnit Platform `6.1.2`.

* 1.4.0
  * Nueva acción **Clonar** en el menú contextual de conexiones, con icono propio: crea una copia completa con el
    sufijo ` - Copia`, la persiste y la inserta justo debajo de la original cargando únicamente sus esquemas.
  * Cada conexión dispone ahora de un UUID persistente e independiente de sus campos editables; las copias reciben una
    identidad nueva y `equals`/`hashCode` se basan en ella para evitar colisiones en colecciones y pestañas de
    resultados.
  * Migración automática y compatible de `connections.json` y de proyectos antiguos importados que no contienen UUID,
    incluyendo persistencia de los identificadores generados, reparación de duplicados y deduplicación legacy.
  * Refactor de los listeners de ratón de servidores y enlaces para usar `MouseAdapter`, eliminando callbacks vacíos sin
    cambiar su comportamiento.
  * Refactor de `UiPromptProvider` para separar el diálogo Swing mediante inyección de dependencias y permitir pruebas
    unitarias headless de todas sus condiciones.
  * Ampliación de pruebas para clonado, identidad y migración de conexiones, persistencia, orden del panel, menú
    contextual y proveedor de contraseña de la interfaz.
  * Actualización de dependencias: PostgreSQL JDBC `42.7.13`, AWS SDK `rds`/`sts` `2.47.3`, Two-Slices `0.9.7` y
    JUnit Jupiter `6.1.1`.

* 1.3.3
  * Actualización de dependencias y tooling de mantenimiento: Gradle Wrapper `9.6.1`, PostgreSQL JDBC `42.7.12`,
    AWS SDK `rds`/`sts` `2.46.20` y JUnit Platform Launcher `6.1.1`.
  * Refactor interno de `WindowsCredentialStore` para inyectar el acceso a `Advapi32`, manteniendo la carga nativa
    diferida y facilitando pruebas unitarias sin depender de Windows real.
  * Nueva cobertura de tests para `WindowsCredentialStore`, incluyendo credenciales inexistentes, lectura de blobs,
    liberación de memoria nativa, escritura de credenciales genéricas y constructor por defecto.
  * Refactor menor de legibilidad en `PuertoDocumentoFilter` usando `StringBuilder.isEmpty()` y una expresión regular
    equivalente con `\d`, sin cambios funcionales previstos.

* 1.3.2
    * Refactor interno de `WindowsCredentialManagerProvider`: el acceso nativo a Windows Credential Manager queda
      separado en `WindowsCredentialStore`, facilitando pruebas unitarias sin depender de Windows real ni de JNA
      estático.
    * Ampliación de cobertura de tests para `WindowsCredentialManagerProvider`, incluyendo lectura de claves existentes,
      creación bloqueada/permitida, configuración parcial, blobs no Base64, errores del almacén y lectura de blobs JNA.
    * Refactor menor de legibilidad en `ServersPanel` usando pattern matching e `isInstance` en filtros de componentes,
      sin cambios funcionales previstos.
    * Ajuste menor en `Logger` para resolver la fecha de logs mediante `Clock.systemDefaultZone()`.
    * Actualización de dependencias y tooling: Gradle Wrapper `9.6.0`, MariaDB JDBC `3.5.9`, AWS SDK `rds`/`sts`
      `2.46.17` y RSyntaxTextArea `3.6.3`.
    * Ajuste de `.gitignore` para ignorar el contenido local de `.codex/` sin ocultar necesariamente el directorio.

* 1.3.1
  * Actualización de dependencias de mantenimiento: AWS SDK `rds`/`sts` `2.46.13`, JNA/JNA Platform `5.19.1` y
    `dbus-java` `5.2.0`.
  * Ajuste de robustez en `ServerItem`: la conexión JDBC en memoria queda marcada como `transient` para evitar
    serialización accidental de recursos no serializables.
  * Refactor interno menor en `FileSystemProjectStore` para centralizar la obtención de fecha/hora del backup de JSON
    corrupto mediante `Clock.systemDefaultZone()`.
  * Ampliación de cobertura de tests para `ServersPanel`, incluyendo ordenación, actualización, eliminación, bloqueo,
    recarga de esquemas y cálculo de ancho mínimo.

* 1.3.0
  * Nuevo backend de notificaciones de escritorio basado en `Two-Slices`, usando notificaciones nativas del sistema
    cuando están disponibles y manteniendo fallback a `JOptionPane` si el backend no puede inicializarse.
  * Eliminada la dependencia de `notify-send`/`libnotify-bin` en Linux; las notificaciones Linux pasan a apoyarse en
    DBus mediante `dbus-java`.
  * Endurecimiento de seguridad al importar proyectos ZIP: se rechazan entradas que intenten escribir fuera del
    directorio de extracción y el directorio temporal de importación se crea dentro del directorio del proyecto con
    permisos de propietario en sistemas POSIX.
  * Actualización del diálogo "Acerca de..." y del `README.md` para reflejar el uso de `Two-Slices` y `dbus-java`.
  * Nueva cobertura de tests para `ZipFilter`, la protección contra Zip Slip, la creación segura del directorio
    temporal de importación, el backend de notificaciones y las nuevas entradas del diálogo "Acerca de...".
  * Actualización de dependencias y tooling: SonarQube Gradle plugin `7.3.1.8318`, AWS SDK `rds`/`sts` `2.46.3`,
    JNA/JNA Platform `5.19.0`, `Two-Slices` `0.9.6` y `dbus-java` `4.3.1`.

* 1.2.0
  * Endurecimiento del cifrado portable de exportaciones: `encryptPortableCompat` genera ahora payloads `v2` con
    AES-GCM autenticado en lugar de nuevos payloads `v1` CBC; se mantiene compatibilidad de lectura con formatos
    legacy `v1` y sin prefijo.
  * Nota de compatibilidad: los ZIP exportados por esta versión pueden no ser importables por versiones antiguas que no
    soporten el formato `v2`.
  * Endurecimiento del workflow de release: `softprops/action-gh-release` queda fijado por SHA completo, manteniendo el
    comentario de versión `v2.6.2`.
  * Refactor interno de `UtilidadesGitHub` para facilitar pruebas unitarias de consulta de versiones, parseo de releases
    y apertura de descargas sin llamadas reales a GitHub ni al navegador del sistema.
  * Refactor interno de `ScriptPanel` y `FileSystemProjectStore`: se encapsula mejor la lógica de delimitadores SQL,
    se cierra correctamente el `Stream` de `Files.walk` y `StoreError` gana implementaciones explícitas de
    `equals`, `hashCode` y `toString`.
  * Nueva cobertura de tests para `UtilidadesGitHub` y ampliación de tests de `UtilidadesEncryptacion`, incluyendo
    formato `v2`, compatibilidad legacy `v1` y formato legacy sin prefijo.
  * Actualización de dependencias: AWS SDK `rds`/`sts` `2.45.0` y JUnit/JUnit Platform `6.1.0`.

* 1.1.16
  * Endurecimiento de seguridad en `UtilidadesEncryptacion`: se elimina el literal de clave con aspecto de contraseña
    del código fuente, manteniendo compatibilidad con los payloads cifrados existentes.
  * Ajuste de robustez en `MacKeychainProvider`: `getOrCreateMasterKey()` preserva el estado de interrupción del hilo
    y devuelve un error específico cuando se interrumpe el acceso a Keychain.
  * Endurecimiento del workflow de release: `gradle/actions/setup-gradle` queda fijado por SHA completo en lugar de
    usar una referencia mutable.
  * Refactor menor del parser SQL en `ScriptPanel`, moviendo la detección de directivas `DELIMITER` dentro de
    `StatementParser` sin cambios funcionales previstos.
  * Nueva cobertura de tests para `SqlFilter`, incluyendo directorios, extensión `.sql`, rechazo de extensiones no SQL
    y descripción localizada.
  * Actualización de dependencias y tooling: Gradle Wrapper `9.5.1`, plugin SonarQube `7.3.0.8198`, SLF4J Simple
    `2.0.18` y AWS SDK `rds`/`sts` `2.44.5`.

* 1.1.15
  * Refactor interno de `SqlExecutor` para inyectar ejecución JDBC, notificación de errores, diálogo SQL y callbacks de
    finalización, facilitando pruebas unitarias sin conexiones reales ni ventanas Swing.
  * Cobertura completa de condiciones de `SqlExecutor` en JaCoCo/SonarQube, incluyendo rutas MySQL, MariaDB,
    PostgreSQL con/sin `SET ROLE`, cancelación, errores SQL, errores de conexión y resultados vacíos.
  * Endurecimiento del workflow de release: el flujo reutilizable declara `APT_REPO_DISPATCH_TOKEN` y la CI pasa solo
    ese secreto, eliminando `secrets: inherit`.
  * Ajuste de robustez en `MacKeychainProvider`: `isAvailable()` preserva el estado de interrupción del hilo al
    capturar `InterruptedException`.
  * Refactor menor del parser SQL en `ScriptPanel`, moviendo la comprobación de delimitadores dentro de
    `StatementParser` sin cambios funcionales previstos.
  * Actualización de dependencias: Gson `2.14.0`, MySQL Connector/J `9.7.0`, PostgreSQL JDBC `42.7.11`, Commons IO
    `2.22.0` y AWS SDK `rds`/`sts` `2.42.39`.

* 1.1.14
  * Corrección visible en la eliminación de conexiones: el diálogo de confirmación muestra ahora el nombre real de la
    conexión en lugar de `null`.
  * Endurecimiento de `LinuxSecretServiceProvider`: `getOrCreateMasterKey()` preserva el estado de interrupción del
    hilo y devuelve errores más precisos cuando falla el acceso a Secret Service.
  * Refactor interno del parser SQL en `ScriptPanel`, extrayendo la lógica de análisis a `StatementParser` sin cambios
    funcionales previstos en la ejecución normal.
  * Workflows de GitHub Actions simplificados: la release pasa a dispararse mediante `workflow_call` desde la CI sobre
    `push` a `main`, eliminando validaciones redundantes del flujo anterior.
  * Actualización de dependencias AWS SDK: `rds` y `sts` a `2.42.34`.
  * Ampliación notable de la cobertura de tests para `ScriptPanel`, `SecureStorageDialog`, `LinuxSecretServiceProvider`
    y `ServerPopUp`.

* 1.1.13
  * Workflow de release reforzado para ejecutar los jobs de publicación sobre `refs/heads/main` del propio
    repositorio, evitando checkout de `head_sha` en eventos `workflow_run` y reduciendo el riesgo de ejecutar código no
    confiable desde forks.
  * Ajuste de robustez en `LinuxSecretServiceProvider`: `isAvailable()` preserva el estado de interrupción del hilo al
    capturar `InterruptedException`.
  * Simplificación interna en `ScriptPanel`: se elimina el manejo innecesario de `IOException` en `ejecutarSQL` y
    `dividirEnSentenciasMysql`, sin cambios funcionales previstos.
  * Actualización de dependencias: MariaDB JDBC `3.5.8` y AWS SDK `rds`/`sts` `2.42.26`.
  * Nueva cobertura de tests para `LinuxSecretServiceProvider#isAvailable` y `PuertoDocumentoFilter`.

* 1.1.12
  * Refuerzo de la batería de tests de `MainUI`, cubriendo bloqueo y desbloqueo de pantalla, actualización y
    eliminación de servidores, persistencia de configuración y ajuste del divisor en `refresSplit`.
  * Mejora menor de legibilidad en `ScriptPanel` usando pattern matching en el filtrado de componentes seleccionados.
  * `CryptoUtils.AesGcmPayload` añade `toString()` para facilitar depuración y diagnóstico en tests y logs.
  * Actualización de dependencias y tooling: AWS SDK `rds` y `sts` a `2.42.16` y Gradle Wrapper a `9.4.1`.

* 1.1.11
  * Endurecimiento del cifrado portable legacy en `UtilidadesEncryptacion`: los nuevos payloads CBC usan IV aleatorio
    por mensaje, manteniendo compatibilidad de lectura con el formato anterior y renombrando la API de exportación a
    `encryptPortableCompat`.
  * Refactor interno de `LoadSchemaWorker` para inyectar cargador de esquemas y notificador de errores, facilitando
    pruebas unitarias sin instrumentación dinámica ni cambios funcionales en la UI.
  * Nuevos tests unitarios para `LoadSchemaWorker` y `UtilidadesEncryptacion`, cubriendo filtrado de esquemas,
    notificación de errores, IV dinámico y compatibilidad con cifrados legacy previos.
  * Ajuste menor de legibilidad en `ScriptPanel` usando pattern matching en el filtrado de componentes.
  * Actualización de dependencias y tooling: Gradle Wrapper `9.4.0`, plugin SonarQube `7.2.3.7755`, AWS SDK `rds` y
    `sts` a `2.42.6`, y `rsyntaxtextarea` a `3.6.2`.
  * `CryptoUtils.AesGcmPayload` implementa `equals` y `hashCode` para mejorar comparaciones seguras en tests y
    colecciones.

* 1.1.10
  * Endurecimiento adicional del workflow de release (`.github/workflows/release.yml`) añadiendo validaciones
    explícitas también en los pasos de `checkout` para permitir ejecución solo en `workflow_run` de `push` exitoso a
    `main` del mismo repositorio, bloqueando forks.
  * Actualización de dependencias AWS SDK: `software.amazon.awssdk:rds` y `software.amazon.awssdk:sts` de `2.41.32` a
    `2.42.2`.
  * Refactor menor en `SecureStorageDialog` usando pattern matching (`instanceof Integer intValue`) en la asignación
    de prioridad, sin cambios funcionales.
  * Nuevos tests unitarios para `JSonFilter` cubriendo aceptación de directorios, extensión `.json`, rechazo de otras
    extensiones y descripción localizada.

* 1.1.9
  * Endurecimiento adicional del workflow de release: condiciones `if` reescritas y reforzadas para ejecutar solo en
    `push` exitoso a `main` del mismo repositorio y bloquear explícitamente forks en jobs y checkout.
  * Workflow de CI (`gradle.yml`) actualizado con `fetch-depth: 0` para disponer de historial completo en checkout.
  * Mejora de robustez en `SecureStorageDialog`: `rows` del `ProviderTableModel` marcado como `transient` para evitar
    problemas de serialización.
  * Actualización de dependencias: AWS SDK `rds`/`sts` a `2.41.32` y stack de tests JUnit (`junit-jupiter` y
    `junit-platform-launcher`) a `6.0.3`.
  * Nuevos tests unitarios para `ConfigServer` cubriendo selección de login (password/AWS), edición de rol PostgreSQL,
    defaults de layout y validación de formulario.

* 1.1.8
  * Endurecimiento del workflow de release para evitar ejecución/publicación con código de forks en eventos
    `workflow_run`,
    añadiendo validaciones explícitas del repositorio origen y checkout más restrictivo (`persist-credentials: false`,
    `fetch-depth: 1`).
  * Corrección de robustez en `SecureStorageDialog`: `SecureStorageManager` marcado como `transient` para prevenir
    problemas de serialización en el modelo de tabla.
  * Actualización de tooling: plugin de SonarQube en Gradle a `7.2.2.6593`.
  * Nuevos tests unitarios para `CommandRunner` cubriendo captura de `stdout/stderr`, propagación de `stdin`, cierre de
    entrada y manejo de comando inexistente.

* 1.1.7
  * Ajuste del workflow de release para publicar en el repositorio APT solo el `.deb` generado en Ubuntu 22.04,
    evitando ambigüedades entre variantes Linux por versión.
  * Documentación actualizada en `README.md` para aclarar que GitHub Release mantiene artefactos `.deb` de Ubuntu 22.04
    y 24.04, mientras que APT publica una única variante estable.

* 1.1.6
  * Workflow de release reforzado: permisos `contents: write` movidos a nivel de job y validación explícita para no
    ejecutar publicaciones desde forks.
  * Publicación automática de paquetes `.deb` al repositorio APT mediante `repository_dispatch`, incluyendo metadatos de
    distro y URL del artefacto.
  * Documentación ampliada en `README.md` sobre instalación/actualización vía APT y notas de CI/CD del repositorio APT.
  * Nuevos tests unitarios para `AcercaDe` cubriendo etiquetas clicables, listeners de ratón y comportamiento con/sin
    URL en componentes "Powered by".

* 1.1.5
  * Refactor interno del diálogo de configuración de servidor para separar la lógica de login por contraseña y AWS
    profile sin cambiar el comportamiento funcional.
  * Ajuste de robustez en `SecureStorageDialog` marcando `SecureStorageManager` como `transient` para evitar problemas
    de serialización.
  * Simplificación del parser SQL en `ScriptPanel` eliminando una excepción declarada innecesaria en
    `dividirEnSentenciasPostgres`.
  * Actualización de dependencias: `org.postgresql:postgresql` a `42.7.10`, `software.amazon.awssdk:rds` a `2.41.27` y
    `software.amazon.awssdk:sts` a `2.41.27`.
  * Actualización del wrapper de Gradle a `9.3.1` y ajuste de workflows CI/release (JDK 21, cobertura JaCoCo y análisis
    Sonar en `main`).

* 1.1.4
    * Actualiza scripts de instalación para simplificar la gestión de archivos y procesos en Linux.

* 1.1.3
    * Correción de test unitarios.

* 1.1.2
    * Correciones de seguridad y estabilidad.

* 1.1.1
    * Correciones de seguridad y estabilidad.

* 1.1.0
    * Gestión de almacenamiento seguro reforzada: comprobación de proveedor del sistema al iniciar y fallback guiado a
      contraseña maestra.
    * Migración legacy mejorada con aviso en interfaz cuando se detectan contraseñas previas en `config.json`.
    * Exportación de proyectos convertida a formato portable: ZIP con `connections.json` y credenciales cifradas, sin
      carpeta `.secure/`.
    * Experiencia de errores SQL mejorada con panel redimensionable y detalle legible de la sentencia/causa.
    * Ajuste de formulario en configuración de servidor para inicializar correctamente el tipo de login.
    * Actualización de dependencias AWS SDK (`rds` y `sts` a `2.41.22`).
    * Nuevos tests de exportación/importación ZIP para validar portabilidad sin metadatos de vault.

* 1.0.5
    * Panel de servidores: ancho mínimo y divisor ajustado para evitar colapsos
    * Scrollbars horizontales desactivadas en listas de servidores/esquemas
    * Refresco de UI mejorado al cargar esquemas
    * Corrección de typo en textos de internacionalización
    * Actualización de dependencias (MySQL, AWS SDK, JNA)
    * Tests de UI para validar el ajuste del divisor

* 1.0.4
    * Ubicaciones de logs estandarizadas por sistema operativo
    * Tests unitarios para resolver la ruta de logs

* 1.0.3
    * Workflow de release: .deb generado en Ubuntu 22.04 y 24.04 con sufijos `_ubuntu22.04` y `_ubuntu24.04`
    * Documentación actualizada sobre compatibilidad del .deb en CI

* 1.0.2
    * Metadatos de empaquetado añadidos (descripción, licencia y URL del repo)
    * Acerca de actualizado con licencia GPL-3.0 e icono correspondiente
    * Iconos de licencia y aplicación añadidos al README

* 1.0.1
    * Ajustes de empaquetado Linux: nombre/icono correctos en el dock, entrada .desktop y acceso a "Fijar al tablero"

* 1.0.0
    * Instaladores nativos con jpackage para Linux, Windows y macOS

* 0.5.1
    * Cache de iconos y ResourceBundle
    * Fallback de notificaciones con JOptionPane si notify-send no esta disponible
    * Manejo de JSON corrupto con backup seguro
    * Lectura/escritura de JSON en UTF-8
    * Rotacion de logs en ~/.BeyondSQLExecutor
    * Comparacion semver robusta al buscar nuevas versiones
    * Tests de store, growls y logs

* 0.5.0
    * Almacenamiento seguro de credenciales con cifrado AES-GCM y proveedores de clave maestra.
    * Separación de conexiones y secretos, con migración automática desde formatos antiguos.
    * Importación y exportación de proyectos en ZIP.
    * Añadida dependencia JNA para integración con el sistema.

* 0.4.11
    * Nuevo parser de sentencias SQL (DELIMITER, comentarios y $$ en PostgreSQL)
    * Tests unitarios del parser

* 0.4.10
    * Ejecucion SQL basada en Statement.execute y deteccion de ResultSet
    * Test unitario de executeAny

* 0.4.9
    * Null-safety en equals/hashCode y listas de esquemas en Servidor

* 0.4.8
    * Cierre de conexiones al eliminar/editar servidores y al cerrar la aplicacion
    * Tests unitarios para cierre de conexiones en paneles
    * Actualización de dependencias: `aws-java-sdk-rds`, `aws-java-sdk-sts`, `commons-io`, `junit-jupiter`, `postgresql`
      y
      `rsyntaxtextarea`.

* 0.4.7
    * Arranque de la interfaz en el EDT (SwingUtilities.invokeLater)
    * Actualización de dependencias: `aws-java-sdk-rds`, `aws-java-sdk-sts`, `commons-lang3`, `junit-jupiter`,
      `mariadb-java-client` y `postgresql`

* 0.4.6
    * Carga de esquemas y comprobación de nuevas versiones en segundo plano (SwingWorker)

* 0.4.5
    * Sustitución de Firebase por GitHub Releases para la descarga de nuevas versiones

* 0.4.4
    * Mejora de seguridad en el cifrado de contraseñas con migración automática de configuraciones existentes

* 0.4.3
    * Actualización de dependencias: `commons-lang3` a 3.18.0 y `firebase-admin` a 9.7.0

* 0.4.2
    * Correción en el formulario de configuración: Desplegable de regiones AWS

* 0.4.1
    * Correción en la importación de las configuraciones
    * Optimización gestión de conexiones a las BBDD's
    * Actualización a AWS SDK V2

* 0.4.0
    * Ejecución de los scripts en postgre con un rol diferente al del usuario

* 0.3.1
    * Correción de interfaz en el dialogo de creación de conexiones de BBDD

* 0.3.0
    * Coloreado sintactico del editor y varios temas disponibles

* 0.2.1
    * Correción de textos
    * Descarga de nueva versión de acuerdo a la compilación ejecutada.

* 0.2.0
    * Login en BBDD a traves de un perfil AWS
    * Actualización de dependencias

* 0.1.0
    * Añadir solo una pestaña de resultados cuando la select devuelva algún valor.
    * Compilado para Java 17 y superiores

* 0.0.2
    * Corrección del empaquetado
    * Corrección del dialogo "Acerca de"

* 0.0.1
    * Primera versión de la aplicación
