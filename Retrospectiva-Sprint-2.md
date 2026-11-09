# 🔄 Retrospectiva Scrum: Sprint 2

**Fecha:** 28 de Octubre, 2026  

**Facilitador:** @vinnikam 

**Equipo:** proyecto_grupos_estudio

---

## 📊 Resumen del Sprint
*   **Objetivo del Sprint (Sprint Goal):** Desarrollar las funcionalidades iniciales del sistema de grupos de estudio, permitiendo el registro de usuarios, la creación de grupos de estudio y el registro de asistencia a las reuniones.
*   **Métricas Clave:**
    *   **Puntos de historia comprometidos:** Total de puntos de las historias de usuario planificadas al inicio del sprint.
    *   **Puntos de historia terminados:** Total de puntos de las historias de usuario completadas al finalizar el sprint 
    *   **Velocidad del equipo:** Total de puntos de historia completados durante el sprint.

---

## 🧩 Dinámica de la Retrospectiva: El Barco Velero (Sailboat)

### ⛵ 1. ¿Qué nos impulsó a avanzar? (Viento en las velas)
*Acciones, procesos o herramientas que funcionaron muy bien y nos ayudaron a lograr los objetivos.*


@mmolinae
*   **Las herramientas:** La unión de quarkus y flutter mediante visual studio code funcionó perfectamente, aunque el asesor sugería utilizar otro editor, se observó que no hubo necesidad de utilizarlo sino que con visual studio se logró integrar todo de manera correcta sin problemas e incluso sirviendo en los tres principales sistemas operativos.

* **Migración a nube del backend y el fronend:** Pudimos cumplir con la sugerencia del asesor de migrar a nube el backend y el frontend donde utilizamos para el backend railway y para el frontend vercel. Si bien tuvimos un inconveniente con railway debido a que tuvieron una brecha de seguridad cual interrumpió el servicio para todos los usuarios, posteriormente lo solucionaron bastante rápido y se pudo continuar con la utilización de esta herramienta en el proyecto. 


@cvalenciac
*   **El aprendizaje y la integración de tecnologías:** Durante el desarrollo de la segunda historia de usuario pude fortalecer mis conocimientos en Flutter y Quarkus, logrando integrar el formulario de creación de reuniones con los servicios del backend. Esto me permitió comprender mejor cómo se comunican las diferentes partes de la aplicación.
 
*   **La organización del trabajo con Git:**  Trabajar en una rama independiente me permitió desarrollar la HU014 sin afectar el trabajo realizado anteriormente en el inicio de sesión. Además, pude preparar los cambios, realizar el commit y subirlos a GitHub para su revisión.

@bgarcias1
*   **El aprovechamiento del código existente:** Al comenzar a trabajar en la HU020, pude apoyarme en la estructura que ya tenía el proyecto, especialmente ene el modelo de reuniones y los servicios de comunicación con el backend. Esto me facilitó comprender cómo estaba organizada la aplicación y avanzar con la nueva funcionalidad sin tener que empezar desde cero.

*   **El aprendizaje durante el desarrollo:** Trabajar en esta historia de usuario me permitió fortalecer mis conocimientos en Flutter y Quarkus, comprender mejor cómo se comunican el frontend y el backend y aprender a implementar consultas utilizando fechas y rangos de fechas.

### ⚓ 2. ¿Qué nos frenó o detuvo? (Anclas)
*Bloqueos, cuellos de botella o inconvenientes que ralentizaron el ritmo de trabajo.*

@mmolinae
*   En la HU028 cuando hubo el problema con railway no pudimos desplegar el back y con ello verificar lo que fuesemos haciendo.

@cvalenciac
 
*   **Los inconvenientes de conexión entre el frontend y el backedn:** Al intentar probar la aplicación localmente, se presentó un problema de CORS debido a que el backend desplegado en Railway únicamente permite solicitudes desde el dominio de Vercel. Esto impidió comprobar completamente el funcionamiento del formulario desde localhost.


@bgarcias1
*   **Los inconvenientes con la configuración de Flutter:** Al intentar ejecutar la aplicación desde Visual Studio Code, tuve dificultades porque Flutter no estaba reconocido como comando en mi computador. Esto retrasó las pruebas locales y fue necesario revisar la instalación y configuración del entorno de desarrollo.

*   **Las dificultades durante la integración de los servicios:** Al momento de probar la HU020, tuve inconvenientes para comprobar las consultas desde el entorno local, ya que la aplicación no lograba comunicarse correctamente con el backend. A estos tocó dedicarle tiempo para revisar la configuración y así se pudieran procesar correctamente las solicitudes de consulta.

### 🦈 3. ¿Qué peligros o riesgos detectamos? (Tiburones)
*Riesgos latentes que podrían convertirse en problemas graves en los próximos sprints si no los atendemos.*

@mmolinae
*   **El tiempo:** Quizás no administrar de manera correcta el tiempo puede ser un factor determinante.

@cvalenciac
*  **El funcionamiento del proyecto** depende de herramientas como Railway, Vercel y Supabase. Si alguna presenta inconvenientes de conexión, configuración o disponibilidad, puede dificultar las pruebas y retrasar el desarrollo de las historias de usuario.

@bgarcias1
*  **La falta de pruebas en diferentes escenarios:** Durante el desarrollo de la HU020 identifiqué que es importante probar diferentes situaciones, como consultar reuniones con fechas válidas, ingresar rangos incorrectos o realizar consultas donde no existan reuniones. Si estas pruebas no se realizan, podrían presentarse errores al utilizar estas funcionalidad.  

---

## 💡 Ideas de Mejora (Brainstorming)
*Lista de propuestas e ideas sugeridas por el equipo para solucionar las anclas o mitigar los tiburones.*

@mmolinae
*   [Idea 1] -> Estar más pendientes de la actualidad de las herramientas que estamos utilizando por si puede ocurrir algo imprevisto.


@cvalenciac
*   [Idea 3] ->  Realizar pruebas de integración de cada historia de usuario antes de solicitar su incorporación a develop, verificando tanto el funcionamiento del frontend como la comunicación con el backend.

@bgarcias1
*   [Idea 4] -> Mejorar la comunicación y coordinación al momento de subir los cambios a GitHub, para evitar conflictos y problemas en el funcionamiento de la aplicación.
---

## 🎯 Plan de Acción (Action Items)

Para que la retrospectiva sea efectiva, estas son las acciones concretas e inmediatas que se implementarán en el siguiente sprint:

| # | Acción Concreta | Responsable (Owner) | Criterio de Aceptación / Éxito |
| :-: | :--- | :--- | :--- |
| 1 | Concertar con el asesor  el paso a seguir para la última etapa del proyecto | @mmolinae | Cumplimiento de la entrega del sprint |
| 2 | Verificar y configurar correctamente el entorno de desarrollo y la conexión entre el fronted y el backend.  | @bgarcias1 | Lograr ejecutar correctamente la aplicación y comprobar que las consultas muestren las reuniones correspondientes. |
| 3 | Realizar pruebas de integración de la siguiente HU y verificar que funcione correctamente con el backend y Supabase, sin afectar las funcionalidades existentes.| @cvalenciac |Verificar que el despliegue sea exitoso sin afectar ninguna de las HU anteriores .|
---

## 💬 Notas y Conclusiones del Equipo

Hasta ahora se ha realizado un buen trabajo y se ha cumplido con los requerimientos solicitados por el asesor.


## PREGUNTAS OBLIGATORIAS A RESPONDER

Que hicimos bien??

El aprender las nuevas tecnologías y herramientas que nos propusieron , siento que nos acoplamos muy bien 

hicimos bien en adaptarnos a las tecnologías y herramientas utilizadas en el proyecto, fortaleciendo nuestros conocimientos a medida que desarrollábamos las historias de usuario. En mi caso, pude avanzar en la integración de Flutter con Quarkus y trabajar de manera organizada mediante ramas independientes

Que no hicimos tan bien??

Plantear que podría haber algún tipo de inconveniente externo que pudiera afectarnos un poco en el desarrollo como nos pasó con railway

Considero que nos faltó anticipar algunos inconvenientes técnicos que podían presentarse durante las pruebas, especialmente los relacionados con la conexión entre el frontend, el backend y Supabase.

Que debemos mantener ??

Debemos mantener las ganas de aprender, la disposición para resolver problemas y la colaboración entre los integrantes del equipo. También debemos continuar trabajando de forma organizada con las historias de usuario, utilizando ramas independientes y revisando los cambios antes de integrarlos.

Que debemos evitar ??

debemos evitar realizar cambios sin revisar cómo pueden afectar otras partes del proyecto y procurar aprovechar mejor el tiempo, enfocándonos en las actividades que contribuyen directamente al cumplimiento de los objetivos del sprint.
