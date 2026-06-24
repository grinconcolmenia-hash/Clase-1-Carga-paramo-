# Carga Páramo — Clase 1 · "Fundamentos: pensamiento sistémico y stack tecnológico"

> Curso de **8 clases / 8 semanas** (C1–C8). Esta es la **Clase 1 (C1 · FUNDAMENTOS)**.
> Calca el esqueleto de COMATEL clase1, con la diferencia clave: aquí **sí se instala** el stack
> (VS Code, Claude Desktop, N8N) y se suma el concepto de N8N + el bloque de conexiones (conectores MCP).

## Audiencia y contexto

- **Empresa:** Carga Páramo — **logística / transporte de carga**.
- **Alumnos:** operación, despachos, administración.
- **Qué debe ENTENDER el alumno:** que antes de la herramienta va una forma de pensar (pensamiento
  sistemático: descomponer una tarea en pasos y decisiones); qué es Claude y su ecosistema; qué son los
  conectores; qué stack vamos a usar.
- **Qué debe PRACTICAR:** instalar el stack (VS Code + Claude Desktop + N8N) y convertir una tarea real de
  su día (un despacho, un reporte, un correo al conductor) en un prompt completo de 6 componentes.

## Decisiones (confirmadas con el cliente)

- **N8N:** solo **instalación + qué es** en esta clase. La profundidad (chatbot RAG, flujos) va en **C2**.
- **Conexiones:** se refiere a **conectores de Claude (MCP)** — las "piernas" del agente.
- **Ejercicio:** prompting de pensamiento sistemático, aterrizado en un caso logístico de Carga Páramo.

## El cronograma real del curso (de su plan de estudios)

| Clase | Bloque | Tema |
|---|---|---|
| C1 | Fundamentos | Pensamiento sistémico y configuración del stack tecnológico *(HOY)* |
| C2 | Automatización | Fundamentos de n8n y chatbot básico RAG |
| C3 | Operaciones | GEOTAB en tiempo real: alertas y contacto al conductor |
| C4 | Claude | Fundamentos de Claude para trabajo serio |
| C5 | Build | Claude Code: integración Mercado Libre — Front End |
| C6 | Build | Claude Code: integración Mercado Libre — APIs y Back End |
| C7 | Data | Fundamentos de datos y machine learning |
| C8 | Caso Carga Páramo | Predicción del churn de conductores y acciones preventivas |

## Guion visual por slide (slide → arquetipo → mensaje)

| # | Slide | Arquetipo | Mensaje |
|---|---|---|---|
| 1 | Portada | 01 Portada | "Clase 1 — Fundamentos: pensamiento sistémico y stack". Hero oscuro carga/logística |
| 2 | Cronograma del curso | 02 Cronograma | Las 8 clases (C1–C8), C1 con card oscura + badge "Hoy" |
| 3 | Divisor: Pensamiento sistemático | 03 Divisor | "Antes de la herramienta, la forma de pensar" |
| 4 | Así entienden los sistemas | 04 Concepto+imagen + flowchart | Descomponer una tarea (caso despacho) en pasos/decisiones |
| 5 | Divisor: ¿Qué es Claude? | 03 Divisor | Entrada al bloque Claude |
| 6 | Los distintos Claudes | 05 Grid | Ecosistema: web · escritorio · code |
| 7 | CLAUDE.md — la mente | 04 Concepto+imagen | El corazón del agente |
| 8 | SKILLS.md — las habilidades | 04 Concepto+imagen | Lo que el agente sabe hacer |
| 9 | Conectores — las conexiones (MCP) | 04 Concepto+imagen | Cómo Claude toca herramientas reales |
| 10 | El stack que vamos a instalar | 06 Comparación / N-cards | Mapa: VS Code · Claude Desktop · N8N |
| 11 | Divisor: Manos a la obra (instalación) | 08 Número/divisor | Quiebre a la parte práctica |
| 12 | Instalación: VS Code + Claude Desktop | 07 Pasos | Pasos numerados con barra gradient |
| 13 | Instalación: N8N + qué es | 04 Concepto + 07 pasos | Qué es N8N (automatización) y cómo se instala. Gancho a C2 |
| 14 | Divisor: Prompting | 03 Divisor | Entrada al ejercicio |
| 15 | Anatomía de un buen prompt | 10 Anatomía 6-cards | Rol · contexto · pasos · razonamiento · ejemplos · formato |
| 16 | Mal vs buen prompt | 11 Flip card | Contraste interactivo, caso logístico |
| 17 | Ejercicio: prompting de pensamiento sistemático | 12 Ejercicio 3-fases | Caso Carga Páramo (reporte de despachos / correo al conductor) |
| 18 | Contacto / cierre | 16 Cierre | Tarjeta glassy COLMEN IA |

**~18 slides.** Mismo design-system (`_plantilla/`). Fondos abstractos de clase1 reutilizados
(`27305c4d` claro, `533adfd1` oscuro, `5b5f495f` azul) + 3 fondos nuevos Higgsfield (portada/divisor/concepto,
tema carga-páramo). Imágenes 3D reutilizadas: `corazon-3d` (CLAUDE.md), `c6e057bc` (SKILLS), `7b990c44` (conectores).

## Continuidad del curso

Clase 1 sienta el lenguaje visual del curso de Carga Páramo: el stack instalado aquí (VS Code, Claude Desktop,
N8N) se usa en C2 (n8n), C5/C6 (Claude Code). El concepto de N8N de esta clase es el gancho directo a C2.
