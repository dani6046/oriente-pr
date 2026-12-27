# Plataforma curricular · Instituto del Oriente

**Sitio público:** [https://dani6046.github.io/oriente-pr/index.html](https://dani6046.github.io/oriente-pr/index.html)  
**Repositorio:** [https://github.com/dani6046/oriente-pr](https://github.com/dani6046/oriente-pr)

## ¿Qué es esta plataforma?

Es una plataforma web educativa desarrollada para la **Licenciatura en Ciencias de la Educación** (8 semestres) del **Instituto del Oriente**, una institución universitaria **ficticia** creada con fines didácticos en la asignatura *Proyectos Institucionales y Concreción Curricular* de la *Maestría en Innovación Docente*.

Permite analizar el desempeño estudiantil por competencia, consultar estrategias pedagógicas, evaluar indicadores con rúbrica de cuatro niveles, visualizar la matriz de trazabilidad del plan de estudios y vincular necesidades detectadas con cursos de formación docente. Todos los datos incluidos son ficticios.

* **Equipo / Autoría:** Daniel Vazquez Linares
* **Institución (ficticia):** Instituto del Oriente (nivel Universidad)
* **Última actualización:** Diciembre de 2026

---

## Módulos de la plataforma

El sitio está compuesto por seis archivos HTML independientes, con diseño limpio, modo claro/oscuro automático y navegación pensada para computadora y celular:

| Archivo | Módulo | Qué hace |
| :--- | :--- | :--- |
| `index.html` | **Inicio / Menú principal** | Presenta la plataforma del Instituto del Oriente y ofrece acceso directo a las cinco secciones del sistema. |
| `alumnos.html` | **Alumnos** | Muestra el registro por grupo (`1A`, `3A`, `5A`, `7A`), semestre, desempeño en cinco competencias (`C01`–`C05`), necesidades de atención (primaria y secundaria) y adaptaciones curriculares. Incluye búsqueda, filtros y conexión para leer y guardar datos en Google Sheets. |
| `estrategias.html` | **Estrategias** | Reúne las estrategias pedagógicas (`E01`–`E30` en el diseño base, 6 por competencia) con su propósito, competencia asociada, tipo de actividad, recursos y criterio de evaluación. |
| `evaluacion.html` | **Evaluación** | Presenta los indicadores de evaluación con rúbrica de cuatro niveles (*Insuficiente*, *Básico*, *Satisfactorio* y *Sobresaliente*), conteo de alumnos por nivel, porcentaje de logro, promedio, formulario de captura y tablero con barras. |
| `plan-estudios.html` | **Plan de estudios** | Organiza las asignaturas de la licenciatura (`A01`–`A16` en el diseño base), sus créditos, semestre y tipo (teórica o teórico-práctica), además de la matriz de trazabilidad competencia × asignatura con colores (*Introduce*, *Desarrolla*, *Consolida*). |
| `formacion.html` | **Formación docente** | Muestra los cursos de capacitación para el profesorado (`CUR01`–`CUR03`), modalidad (presencial, híbrida o en línea), horas, periodo, cupo y producto final, priorizados según las competencias con mayor alumnado en nivel bajo. |

---

## ¿Cómo se conectan los módulos y los datos?

La plataforma integra una **conexión conceptual (relacional)** entre sus contenidos y una **conexión técnica** para hospedaje y almacenamiento:

### 1. Conexión relacional (Google Sheets)
La base de datos se estructura en cinco pestañas principales (`ALUMNOS`, `ESTRATEGIAS`, `EVALUACION`, `PLAN_ESTUDIOS` y `CURSOS`) vinculadas mediante identificadores compartidos para mantener trazabilidad de principio a fin:

* **`ID_COMPETENCIA` (`C01`–`C05`):** une el desempeño de cada alumno, las estrategias didácticas, los indicadores de evaluación, la matriz del plan de estudios y los cursos docentes.
* **`ID_ASIGNATURA` (`A01`–`A16`):** conecta el plan de estudios con los indicadores de evaluación y los cursos de formación.
* **`ID_ESTRATEGIA` (`E01`–`E30`):** enlaza cada estrategia didáctica con los indicadores donde se aplica y con los cursos docentes.
* **`ID_INDICADOR` (`IND01`–`IND15`):** relaciona los resultados evaluados con la formación docente recomendada.
* **`ID_ALUMNO` (`IDO001`…):** identifica a cada estudiante dentro de su grupo y permite contrastar los totales evaluados (40 alumnos en el diseño base).

### 2. Arquitectura técnica (GitHub Pages + Google Apps Script)
Dado que GitHub Pages aloja únicamente archivos estáticos (HTML, CSS y JavaScript), la lectura y escritura de datos se resuelve mediante una aplicación web publicada en Google Apps Script:

```text
[ Navegador del usuario ]
          │
          ▼
[ GitHub Pages (Frontend HTML/CSS/JS) ]
  index.html ─► alumnos.html, estrategias.html, evaluacion.html,
                plan-estudios.html, formacion.html
          │
          │  Peticiones HTTP (JSON)
          ▼
[ Google Apps Script (Web App /exec) ]
          │
          │  doGet() / doPost()
          ▼
[ Google Sheets (5 pestañas) ]
  ALUMNOS │ ESTRATEGIAS │ EVALUACION │ PLAN_ESTUDIOS │ CURSOS
```

* En **`alumnos.html`**, la URL de implementación de Google Apps Script (terminada en `/exec`) se configura en una variable al inicio del archivo para consultar registros y guardar cambios en tiempo real desde GitHub Pages.
* El script publicado devuelve cada pestaña en formato JSON y permite agregar o editar filas, de modo que el resto de las vistas puedan integrarse con el mismo esquema además de operar con sus datos de ejemplo integrados.

---

## URL pública y uso

* **Plataforma en línea:** [https://dani6046.github.io/oriente-pr/index.html](https://dani6046.github.io/oriente-pr/index.html)
* **Acceso alternativo (raíz):** [https://dani6046.github.io/oriente-pr/](https://dani6046.github.io/oriente-pr/)

Para navegar correctamente, abre la URL pública desde cualquier navegador actualizado (escritorio o móvil) y utiliza las tarjetas del menú principal para moverte entre los módulos.

---

## Fuentes (estilo APA, 7.ª edición)

* Anthropic. (2026). *Claude* [Modelo de lenguaje de gran tamaño]. https://claude.ai/
* Díaz Barriga Arceo, F., Lule González, M. L., Pacheco Pinzón, D., Saad Dayán, E., y Rojas-Drummond, S. (1990). *Metodología de diseño curricular para educación superior*. Editorial Trillas.
* Gimeno Sacristán, J. (1988). *El currículum: una reflexión sobre la práctica*. Ediciones Morata.
* GitHub. (s. f.). *Documentación de GitHub Pages*. https://docs.github.com/es/pages
* Google. (2026a). *Gemini* [Modelo de lenguaje de gran tamaño]. https://gemini.google.com/
* Google. (2026b). *Web Apps* [Documentación de Google Apps Script]. https://developers.google.com/apps-script/guides/web
* Tobón, S. (2013). *Formación integral y competencias. Pensamiento complejo, currículo, didáctica y evaluación* (4.ª ed.). Ecoe Ediciones.

---

*Nota de transparencia: en el desarrollo de este proyecto se emplearon herramientas de inteligencia artificial generativa como apoyo para el diseño de la base de datos de ejemplo, la generación y revisión de código HTML/Apps Script, la documentación del proceso y la redacción de este README, con supervisión y verificación del equipo autor.*
