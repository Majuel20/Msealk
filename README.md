# MSealk · by Majuel20

Creé MSealk para seguir los cortes programados de SEAL Arequipa y recibir avisos sobre las zonas que guardo. Esta edición es la **5.0.0**.

![Logo de MSealk](app/src/main/res/drawable-nodpi/logo_msealk.png)

[Repositorio](https://github.com/Majuel20/Msealk) · [Descargas](https://github.com/Majuel20/Msealk/releases) · [Mi perfil](https://github.com/Majuel20)

## Cómo abro el proyecto

1. Si descargué el repositorio completo, en Android Studio elijo **Open** y abro **Android/Msealk/**. Si recibí el ZIP del proyecto Android, lo descomprimo y abro la carpeta **Msealk/** que contiene.
2. Compruebo que la carpeta tenga [settings.gradle.kts](settings.gradle.kts) y el módulo [app/](app/). Uso el JDK integrado de Android Studio e instalo **Android SDK 36** desde el SDK Manager si hace falta.
3. Espero la sincronización de Gradle y pulso **Run** con un teléfono o emulador con **Android 10 o superior**. La primera sincronización requiere conexión.

Para generar un APK firmado, exportar el código o restaurarlo en otro equipo, sigo mi [guía de exportación y respaldo](docs/EXPORTAR_Y_RESPALDAR.md).

## Cómo uso MSealk

- **Inicio.** Veo el próximo corte en mis zonas, la fecha de publicación y las coincidencias. Desde aquí actualizo los avisos y abro Diagnóstico.
- **Zonas.** Guardo un lugar con su nombre, color y palabras clave. Puedo pedir que coincida cualquiera de ellas o todas. Si pauso una zona, conservo su configuración.
- **Cortes.** Busco por distrito, urbanización, circuito o código de subestación. Abro los detalles por campo y encuentro **Ocultar detalles** justo antes de **Calendario** y **Ver fuente**. También puedo copiar o compartir el aviso. **Actividad** guarda las descargas y notificaciones de este teléfono.
- **Ajustes.** Consulto la última descarga correcta y la próxima revisión estimada. Puedo elegir un intervalo o revisar los lunes. Las horas se seleccionan con ruedas de 24 horas. El botón **Guardar cambios** aparece cuando modifico algo.
- **Alertas.** Abro esta pantalla con la campana y vuelvo a mi sección al tocarla otra vez. Aquí reviso los permisos de Android, envío una prueba y veo los avisos enviados.
- **Diagnóstico.** Distingo la publicación, la descarga y la próxima revisión. También veo si falta configurar avisos o zonas. Si la descarga falla, la app conserva la copia local y me deja consultar el error en **Detalles técnicos**.

### Cortes finalizados

Con el valor inicial de **0 días**, el corte se oculta al terminar. Si elijo **2 días**, lo puedo consultar en **Cortes → Todos → Finalizados recientes** durante las 48 horas siguientes. La app respeta el plazo que ya tuviera guardado al instalar una actualización.

### Cómo programo los avisos

Activo los avisos en Ajustes, concedo el permiso de Android y guardo al menos una zona. Para la víspera elijo una hora del día anterior. Para el recordatorio del corte elijo una hora preferida. Si esa hora llega al inicio del corte o después, adelanto el recordatorio a 90 minutos antes. Hago el cálculo por separado para cada corte.

Si un aviso llega después de la hora prevista, la app solo recupera el recordatorio dentro de su fecha aplicable y si aún faltan 15 minutos o más. Android puede retrasar las tareas según la conexión o el ahorro de batería.

## De dónde saco los avisos

La app consulta el [JSON de cortes programados](https://raw.githubusercontent.com/Majuel20/Msealk/main/datos/cortes_programados.json) que publica el actualizador en GitHub. La fecha de publicación y la de descarga se muestran por separado. En cada tarjeta dejo el enlace a la fuente cuando SEAL lo proporciona. El estado de un corte se calcula a partir del horario publicado.

La dirección de descarga está en [AppSealRepository.kt](app/src/main/java/com/msealk/data/AppSealRepository.kt). El actualizador, los datos publicados y GitHub Actions se mantienen en la raíz del repositorio.

## Créditos

Desarrollo MSealk como **Majuel20** con Kotlin, Jetpack Compose, Material 3 y WorkManager. Las condiciones de uso y los créditos están en [LICENSE](LICENSE) y [NOTICE.md](NOTICE.md).
