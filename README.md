# Hi, I'm Pablo Aguirre Araya

**English** · [Leer en español](README.es.md)

I'm a physician in Chile's MGZ public service program, based in Arica. When a team heads out for home visits, how does each person know whom to see and what still needs attention from the last visit? Questions like this shape the tools I build for primary care and medical education.

I use AI to help develop the software. I define the problem, design the workflow and check the results against specific cases. Here I share what you can try and what still needs evaluation.

## In primary care

### Libro PADDS

Before the team heads out, they assign home visits and plan the order of stops. In **Mi ruta** (My route), each professional can check the address and reason for a visit on their phone. If someone else needs to follow up, they can assign a task and track it.

<img src="https://raw.githubusercontent.com/pabloagar/libro-padds-ficha/main/capturas/mi-ruta-celular.png" alt="My route on a phone with two fictional visits and the details of the first visit" width="250">

In November 2026, our team used a fictional wound care task to test how one person could hand it off to another and follow up from a computer.

[Follow the wound care handoff](https://github.com/pabloagar/libro-padds-ficha)

### Plan de cuidados ECICEP

Which care goals should each professional revisit at the next appointment? The app opens a Word care plan, shows the agreements relevant to each profession and lets the team record progress. The next person receives an updated Word document.

Choose **Ver un ejemplo** on the home screen to follow a fictional case from a nursing visit to a physician's review.

[Open the app](https://plan-cuidados-ecicep.pages.dev/) · [Explore the code and tests](https://github.com/pabloagar/plan-cuidados-ecicep-publico)

### Analizador Institucional SAPU

A shift starts in March and ends in April. How many hours belong to each month? This worked example shows how to check the calculation offline. Technical testing of version 18 covered 17 time calculation cases using synthetic data.

[Walk through the shift](https://github.com/pabloagar/analizador-sapu-ficha)

## Environmental health and research

**[Biblioteca Digital de Salud Ambiental de Chile](https://biblioteca-salud-ambiental-web.pablo-aguirre-araya.workers.dev/)** · The edition prepared for the Chilean Medical Association brings together 178 resource entries, regional case studies and PM2.5 data for Chile's regional capitals. [View the sources and citation guide](https://github.com/pabloagar/biblioteca-salud-ambiental-web)

**[IntraSight-ESI](https://github.com/pabloagar/triagegeist_competition)** · I studied differences in risk within the same emergency triage category using public NHAMCS data, holding out a later year for retrospective evaluation. NHAMCS records IMMEDR categories and cannot confirm ESI assignments. External and prospective clinical validation are still pending. [Explore the Kaggle notebook](https://www.kaggle.com/code/pabloaguirrearaya/intrasight-esi-v2)

## Dictation and interface design

**dicta** is a radiology dictation pilot that uses a phone as a microphone. In the lab, I compare how speech recognition engines handle numbers and spoken commands in the same Spanish recording.

I document my interface design decisions in **[Lightweave](https://github.com/pabloagar/lightweave)**. The public example focuses on one step in the dictation workflow, reviewing the transcript. Choose **Volver a grabar** and then **Probar con un ejemplo** to try it without a microphone.

[Try the review screen](https://pabloagar.github.io/lightweave/ejemplos/revision-dictado/)

## More tools to explore

| Project | What you can do | Scope |
| --- | --- | --- |
| [Paciente Cinco](https://paciente-cinco-demo.pablo-aguirre.chatgpt.site) | Make decisions in a five-minute case and get feedback. | [Educational beta](https://github.com/pabloagar/paciente-cinco) with sample content awaiting clinical review. |
| [Mapa cervical](https://mapa-cervical-salvador.pablo-aguirre.chatgpt.site) | Annotate a neck anatomy diagram, save an editable drawing and print an A4 page. | [Prototype](https://github.com/pabloagar/mapa-cervical) awaiting evaluation in a clinical workflow. |
| [Mi ruta SOCHIRADI](https://mi-ruta-sochiradi.pablo-aguirre-araya.workers.dev/) | Build an itinerary and catch scheduling conflicts. | [Unofficial agenda](https://github.com/pabloagar/mi-ruta-sochiradi) for the 2026 Chilean Radiology Congress. About 140 visits were recorded on October 9–10. This is a traffic estimate. |
| [EMDR Prisma](https://github.com/pabloagar/emdr-prisma) | Explore visual and audio controls and sync two screens. | Technical prototype for bilateral stimulation. |
| [A la par](https://pabloagar.github.io/a-la-par/) | Build a workout, log sets and share a timer with a group. | [Mobile web app](https://github.com/pabloagar/a-la-par) with local workout history. |

## How I work

A software test can show whether a document keeps its data when reopened. To learn whether the team understands the plan better, we need to observe people using it. I'd like to work with people in healthcare, education, design and technology to evaluate both.

[Get in touch](mailto:pablo.aguirre.araya@gmail.com)
