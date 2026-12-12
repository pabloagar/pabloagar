# Hola, soy Pablo Aguirre Araya

[English](README.md) · **Español**

Soy médico general de zona en Arica, Chile. Cuando un equipo sale a terreno, ¿cómo sabe cada profesional a quién visitar y qué quedó pendiente de la visita anterior? Preguntas como esta me llevan a diseñar herramientas para la atención primaria y la educación médica.

Trabajo con apoyo de inteligencia artificial. Defino el problema, diseño el recorrido de quien va a usar la herramienta y reviso el resultado con casos concretos. Aquí comparto lo que se puede probar y lo que falta evaluar.

## En atención primaria

### Libro PADDS

Antes de salir, el equipo asigna y ordena las visitas domiciliarias. En **Mi ruta**, cada profesional consulta el domicilio y el motivo de la atención desde el celular. Si queda una tarea para otra persona, puede asignarla y seguir su avance.

<img src="https://raw.githubusercontent.com/pabloagar/libro-padds-ficha/main/capturas/mi-ruta-celular.png" alt="Mi ruta en el celular con dos visitas ficticias y el detalle de la primera" width="250">

En noviembre de 2026 probamos con el equipo cómo pasar una curación ficticia de una persona a otra y seguirla desde el computador.

[Seguir el recorrido de la curación](https://github.com/pabloagar/libro-padds-ficha)

### Plan de cuidados ECICEP

En un control, ¿qué acuerdos le toca revisar a cada profesional? La aplicación abre el plan en Word, muestra los acuerdos por profesión y permite registrar el seguimiento. El equipo recibe el plan actualizado en un nuevo Word.

En la portada, elige **Ver un ejemplo** para seguir un caso ficticio desde enfermería hasta el control médico.

[Abrir la aplicación](https://plan-cuidados-ecicep.pages.dev/) · [Consultar el código y las pruebas](https://github.com/pabloagar/plan-cuidados-ecicep-publico)

### Analizador Institucional SAPU

Una guardia empieza en marzo y termina en abril. ¿Cuántas horas corresponden a cada mes? La ficha muestra cómo revisar el cálculo sin conexión. La evaluación técnica de la versión 18 cubrió 17 casos del motor de horas con datos sintéticos.

[Ver el turno paso a paso](https://github.com/pabloagar/analizador-sapu-ficha)

## Salud ambiental e investigación

**[Biblioteca Digital de Salud Ambiental de Chile](https://biblioteca-salud-ambiental-web.pablo-aguirre-araya.workers.dev/)** · La edición para el Colegio Médico de Chile reúne 178 fichas, casos territoriales y datos de PM2,5 en capitales regionales. [Consultar las fuentes y cómo citar](https://github.com/pabloagar/biblioteca-salud-ambiental-web)

**[IntraSight-ESI](https://github.com/pabloagar/triagegeist_competition)** · Investigué diferencias de riesgo dentro de una misma categoría de triaje con datos públicos de NHAMCS. Reservé un año posterior para la evaluación retrospectiva. NHAMCS registra categorías IMMEDR y no permite confirmar una asignación ESI. Falta validación clínica externa y prospectiva. [Ver el notebook en Kaggle](https://www.kaggle.com/code/pabloaguirrearaya/intrasight-esi-v2)

## Dictado y diseño de interfaces

**dicta** es un piloto de dictado radiológico que usa el celular como micrófono. En el laboratorio comparo qué hacen distintos motores con los números y comandos de una misma grabación en español.

En **[Lightweave](https://github.com/pabloagar/lightweave)** documento cómo diseño estas interfaces. El ejemplo público muestra la revisión del texto, una parte del flujo de dictado. Elige **Volver a grabar** y luego **Probar con un ejemplo** para explorarlo sin micrófono.

[Probar la pantalla de revisión](https://pabloagar.github.io/lightweave/ejemplos/revision-dictado/)

## Otras herramientas que puedes explorar

| Proyecto | Qué puedes hacer | Alcance |
| --- | --- | --- |
| [Paciente Cinco](https://paciente-cinco-demo.pablo-aguirre.chatgpt.site) | Tomar decisiones en un caso de unos cinco minutos y recibir retroalimentación. | [Beta educativa](https://github.com/pabloagar/paciente-cinco) con contenido pendiente de revisión clínica. |
| [Mapa cervical](https://mapa-cervical-salvador.pablo-aguirre.chatgpt.site) | Anotar un esquema anatómico, guardar el dibujo editable e imprimirlo en A4. | [Prototipo](https://github.com/pabloagar/mapa-cervical) pendiente de evaluación en el flujo clínico. |
| [Mi ruta SOCHIRADI](https://mi-ruta-sochiradi.pablo-aguirre-araya.workers.dev/) | Armar un itinerario y detectar choques de horario. | [Agenda no oficial](https://github.com/pabloagar/mi-ruta-sochiradi) del Congreso Chileno de Radiología 2026. Se estimaron unas 140 visitas el 9 y 10 de octubre. |
| [EMDR Prisma](https://github.com/pabloagar/emdr-prisma) | Explorar controles visuales y de audio y la sincronización entre dos pantallas. | Prototipo técnico de estimulación bilateral. |
| [A la par](https://pabloagar.github.io/a-la-par/) | Preparar una rutina, registrar series y compartir el reloj con un grupo. | [Aplicación móvil web](https://github.com/pabloagar/a-la-par) con historial local. |

## Cómo trabajo

Una prueba del software puede mostrar que un documento conserva sus datos al volver a abrirlo. Para saber si el equipo entiende mejor el plan, hay que observar cómo lo usa. Me interesa colaborar con personas de salud, educación, diseño y tecnología para evaluar ambas cosas.

[Escríbeme](mailto:pablo.aguirre.araya@gmail.com)
