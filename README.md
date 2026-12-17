# Can Our School Run It?

A free, vendor-neutral browser test that shows schools which 3D science activities their existing Chromebooks can handle, before they commit class time or budget.

**Try it:** https://paz-atacamascope.github.io/can-our-school-run-it/ (open it in Chrome on the device you want to test).

## What it does

The test plays a generic 3D scene at three levels of graphical demand (light, medium, heavy). Each level runs for 8 seconds. The page then reports, in plain language:

- how long each level took to load
- how smoothly it ran (frames per second and share of slow frames)
- whether it completed
- a verdict: smooth, usable with some slowdowns, too slow for class, or did not complete

No account, no tracking, no student data. Nothing leaves the device unless the user copies the report.

This is a first filter, not a certification. If a level looks borderline, test the specific app you plan to use on the same device before class.

## Status

Working prototype. The thresholds for each verdict are provisional and will be defined with teachers and technology coordinators.

This project is separate from Kuyen, AtacamaScope's 3D science simulation. It contains no Kuyen code or assets.

Built with AI-assisted coding, following a test design by María Paz Navarro Peña.

---

# ¿Lo puede correr nuestro colegio?

Una prueba gratuita y neutral, que corre en el navegador, para que los colegios sepan qué actividades 3D de ciencias pueden manejar sus Chromebooks antes de comprometer tiempo de clase o presupuesto.

La prueba muestra una escena 3D genérica en tres niveles de exigencia y entrega un resultado en palabras simples. No pide cuenta, no rastrea a nadie y no usa datos de estudiantes. Es un primer filtro, no una certificación.

Este proyecto es independiente de Kuyén y no contiene código ni recursos de Kuyén.

## License / Licencia

MIT. See / ver `LICENSE`.
