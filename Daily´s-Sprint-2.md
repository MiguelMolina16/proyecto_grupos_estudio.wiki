### Daily 3. Fecha: 26/10/2026 - Hora: 9:30 p.m.

**Invitados:** <(Developers) @cvalenciac / @bgarcias1 / @mmolinae >

**Asistentes:** <(Developers) @cvalenciac / @bgarcias1 / @mmolinae >

| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|---|---|---|---|---|
| [HU014](HU014) | @cvalenciac | Trate de hacer el merge del registro de usuarios y el inicio de sesión,  Se preparó la HU para integrar los cambios en la rama `develop` y se resolvieron los conflictos detectados en GitHub. También se inició la validación del frontend mediante `flutter pub get` y `flutter analyze`. | El análisis de Flutter identificó un error en `lib/otrapantalla.dart` debido al uso de la clase `Propietario`, que no está definida en el modelo actual `Usuario`. | Revisar el origen del error, validar el frontend y el backend, comprobar que el registro y el inicio de sesión funcionen correctamente y verificar que los cambios no afecten la funcionalidad de reuniones antes de completar el merge de la HU. |
| [HU020](HU020) | @bgarcias1 |Se revisó la historia de usuario y sus criterios de aceptación. Se comenzó a analizar la estructura del proyecto para identificar cómo se consultan actualmente las reuniones. |Ninguno identificado hasta el momento. |Revisar el modelo de reuniones, los servicios y los endpoints existentes para definir cómo implementar la consulta por fecha o rango de fechas |
| [HU028](HU028) | @mmolinae | Se logró migrar tanto el backend como el frontend a la nube, utilizando Railway para el backend y Vercel para el frontend. | Durante estos días se reportó una brecha de seguridad en Railway, lo que impidió trabajar con esta herramienta durante un par de días. Una vez que el servicio estuvo disponible nuevamente, se pudo continuar trabajando. Se espera que no se presente nuevamente este inconveniente. | Se procederá a verificar que todo esté correcto. |


### Daily 2. Fecha: 19/10/2026 - Hora: 9:30 p.m.


Invitados - <(Developers) @cvalenciac / @bgarcias1 / @mmolinae >

Asistentes - <(Developers) @cvalenciac / @bgarcias1 / @mmolinae >


| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?  |
|---|---|---|---|---|
| [HU014](HU014) | @cvalenciac |  Implemente el formulario para crear reuniones asociadas a grupos de estudio, incluyendo la selección del grupo, fecha, hora, lugar o modalidad y descripción. También se agregaron los métodos para consultar los grupos y enviar los datos de la reunión al backend. Integre la nueva pantalla en la navegación principal y verifique la compilación del backend.  |Durante las pruebas se identifique problemas de conexión entre el frontend y el backend, por lo que no se pude confirmar la carga de grupos ni el funcionamiento completo de la creación de reuniones. |Revisar la conexión con el backend, verificar la carga de grupos, probar el registro de reuniones y corregir la navegación para que se muestre el inicio de sesión cuando corresponda. |
| [HU020](HU020) | @bgarcias1 |Se avanzó en la implementación de la consulta de reuniones por fecha y se trabajó en la validación del rango de fechas ingresado por el usuario.   |Ninguno identificado hasta el momento.  |Continuar con la conexión entre el frontend y el backend, y verificar que se muestren las reuniones que coincidan con las fechas seleccionadas. |
| [HU028](HU028) | @mmolinae |   Se logró terminar satisfactoriamente con el backend y el frontend  | Ninguno | Empezar a verificar que todo se encuentre correcto e ir ya verificando lo necesario para subir todo a internet como lo indica el asesor |


### Daily 1. Fecha: 18/10/2026 - Hora: 10:30 a.m.


Invitados - <(Developers) @cvalenciac / @bgarcias1 / @mmolinae >

Asistentes - <(Developers) @cvalenciac / @bgarcias1 / @mmolinae >


| HU | Development 1 | ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer?  |
|---|---|---|---|---|
| [HU014](HU014) | @cvalenciac |  revise la estructura del proyecto y inicie el desarrollo de la funcionalidad para crear reuniones asociadas a un grupo de estudio. realice ajustes en el backend para validar los datos de la reunión y comprobar que el grupo seleccionado exista. |  Identifique que era necesario conectar correctamente el formulario con los servicios del backend y verificar la disponibilidad de los grupos. |  Continuar con el formulario de creación de reuniones, conectar las peticiones al backend y realizar pruebas de funcionamiento. |
| [HU020](HU020) | @bgarcias1 |Se realizaron pruebas de la consulta por fecha y rango de fechas, verificando la validación de las fechas y el comportamiento cuando no se encuentran reuniones.   |Ninguno, si las pruebas se ejecutaron correctamente.  |Corregir los errores identificados, verificar el cumplimiento de los criterios de aceptación y preparar los cambios para subirlos al repositorio de GitHub |
| [HU028](HU028) | @mmolinae |  se ha logrado avanzar en el backend se espera terminar entre hoy y mañana esto e ir adelantando el frontend  | Ninguno  | terminar de configurar el backend y continuar con el frontend  |