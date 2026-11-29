# Migración a servidor

Material para proponer y ejecutar el traspaso de Bug Tool desde su modo local
(`127.0.0.1`) a un servidor Windows de la empresa.

- [PLAN.md](PLAN.md) — estado actual, hallazgos del código, propuesta por niveles
  (0 a 3), arquitectura, esquema de base de datos, estimación de recursos,
  preguntas para IT, riesgos y estructura de la presentación.
- [CURSO.md](CURSO.md) — curso enfocado de ~16 semanas (redes, Windows Server,
  Active Directory, IIS, ASP.NET Core, SQL, PostgreSQL, seguridad y operación),
  con laboratorios sobre la propia herramienta y una ruta mínima de 6 semanas.
- [migracion-servidor.html](migracion-servidor.html) — explicación visual del plan
  con animación paso a paso (de hoy al Nivel 1). Se generó con la skill
  [visual-explainer](https://github.com/nicobailon/visual-explainer) a partir de
  `migracion-servidor.src.html`.
- [video/bugtool-servidor.mp4](video/bugtool-servidor.mp4) — video narrado de 65 s
  (1080p) con el resumen de la propuesta. Fuente: `video/bugtool-servidor.html`;
  voz de ElevenLabs en `video/clips/`. Para volver a renderizarlo, usa
  `node <visual-explainer>/plugins/visual-explainer/video/render.mjs bugtool-servidor.html bugtool-servidor.mp4 --voice clips`.
