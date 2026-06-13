# PROMPTS

## Propósito

Registro cronológico del uso de IA (GitHub Copilot) durante el examen práctico de integración CAG en el proyecto monolítico. Cada entrada documenta el objetivo, el prompt utilizado, la respuesta obtenida, la decisión humana, los cambios realizados y la verificación aplicada.

## Estructura de plantillas

Cada registro debe incluir:
- **Fecha**: Cuándo se utilizó el prompt.
- **Objetivo**: Qué se buscaba resolver o analizar.
- **Prompt usado**: El texto exacto enviado a Copilot.
- **Resumen de la respuesta**: Síntesis de lo que Copilot devolvió.
- **Decisión humana tomada**: Qué se decidió hacer con la respuesta.
- **Cambios realizados**: Qué se ejecutó, modificó o creó.
- **Verificación aplicada**: Cómo se validó que todo funcionó correctamente.

---

## Historial / Versionamiento

### Prompt 1: Análisis de arquitectura del proyecto

**Fecha**: 2026-06-12

**Objetivo**: Analizar la estructura del proyecto monolítico para identificar:
- Ubicación del backend, frontend y flujo de chat.
- Dónde se realiza la recuperación RAG.
- Dónde se construye el prompt para el modelo.
- Archivos críticos a revisar antes de integrar CAG.
- Riesgos técnicos de la integración sin revisar arquitectura.

**Prompt usado**:
```
Actúa como un asistente técnico de desarrollo. Estoy trabajando en un examen práctico de Inteligencia Artificial donde debo integrar un módulo CAG (Context-Augmented Generation) en un proyecto monolítico que ya tiene frontend, backend y recuperación de conocimiento tipo RAG.

No quiero que generes toda la solución de una vez. Primero necesito que analices la estructura del proyecto y me indiques:

1. Dónde está el backend.
2. Dónde está el frontend.
3. Dónde se encuentra el flujo principal de chat o generación de respuestas.
4. Dónde se realiza actualmente la recuperación tipo RAG.
5. Dónde se construye el prompt que se envía al modelo.
6. Qué archivos deberían revisarse antes de modificar código.
7. Qué riesgos técnicos ves si integramos CAG sin revisar la arquitectura.

No realices cambios todavía. Solo analiza y explícame la estructura del proyecto como si yo fuera el desarrollador responsable de decidir la solución.
```

**Resumen de la respuesta**: 
Copilot proporcionó:
- Métodos para localizar backend, frontend, flujos de chat y módulos RAG usando comandos PowerShell y búsqueda en VS Code.
- Patrones y nombres de archivo típicos a buscar.
- Lista de archivos críticos a revisar antes de modificar (entry points, servicios, configuración, tests).
- 7 categorías de riesgos técnicos: acoplamiento, latencia, consistencia de índices, escalado/costos, seguridad, prompt injection, concurrencia, testing y rollback.

**Decisión humana tomada**: 
No modificar código aún. Solo revisar la arquitectura mediante análisis. Guardar evidencia de esta conversación y recomendaciones para usar como referencia antes de implementar CAG.

**Cambios realizados**: 
Ninguno en el código del proyecto. Solo se recopilaron recomendaciones y se documentaron en evidencias.

**Verificación aplicada**: 
Se capturó screenshot de la respuesta de Copilot en `docs/evidencias/01-analisis-proyecto-copilot.png` para validar que el análisis se completó y quedó registrado antes de cualquier modificación.

---

### Prompt 2: Creación de estructura documental para el proceso CAG

**Fecha**: 2026-06-12

**Objetivo**: Crear una estructura de carpetas y archivos base (sin contenido inventado) que documente el examen práctico:
- Carpetas para Scrum (backlog, sprints, cierre), BDD (features), TDD (plan), y evidencias.
- Archivo PROMPTS.md en la raíz para registro cronológico de uso de IA.
- Solo encabezados claros, sin contenido de relleno.

**Prompt usado**:
```
Necesito crear una estructura documental dentro del repositorio para evidenciar el proceso del examen práctico. Crea únicamente carpetas y archivos base vacíos o con encabezados iniciales, sin implementar todavía el módulo CAG.

La estructura debe ser:

docs/
  scrum/
    backlog.md
    sprint-1.md
    sprint-2.md
    cierre.md
  bdd/
    cag.feature
  tdd/
    plan-tdd.md
  evidencias/

También necesito crear o preparar el archivo PROMPTS.md en la raíz del proyecto.

No agregues contenido inventado ni evidencias falsas. Solo deja encabezados claros para que yo pueda completar el proceso de forma cronológica.
```

**Resumen de la respuesta**: 
Copilot proporcionó un script PowerShell que:
- Crea todas las carpetas especificadas usando `New-Item -ItemType Directory`.
- Genera archivos `.md` y `.feature` con encabezados estructurados (sin contenido inventado).
- Incluye el archivo `PROMPTS.md` en la raíz con secciones vacías.
- Respeta la estructura solicitada exactamente.

**Decisión humana tomada**: 
Ejecutar el script PowerShell proporcionado. Justificación: el script solo crea directorios y archivos de documentación vacíos/con encabezados; no modifica código funcional, no agrega dependencias, y es reversible. El riesgo es mínimo y acelera la setup de documentación.

**Cambios realizados**: 
1. Ejecuté el script PowerShell en PowerShell (Windows).
2. Se crearon todas las carpetas: `docs/scrum/`, `docs/bdd/`, `docs/tdd/`, `docs/evidencias/`.
3. Se generaron los archivos base:
   - `docs/scrum/backlog.md`
   - `docs/scrum/sprint-1.md`
   - `docs/scrum/sprint-2.md`
   - `docs/scrum/cierre.md`
   - `docs/bdd/cag.feature`
   - `docs/tdd/plan-tdd.md`
   - `PROMPTS.md` (raíz)
4. Cada archivo contiene solo encabezados estructura, sin contenido de relleno.

**Verificación aplicada**: 
Se ejecutó `git status` en la raíz del proyecto para confirmar que todos los archivos fueron creados:
- Aparecen 8 archivos nuevos (untracked) en el árbol de git.
- Las rutas coinciden exactamente con la estructura solicitada.
- No se detectaron cambios en archivos existentes del código funcional.
- Se realizó `git add docs/ PROMPTS.md` para preparar commit de evidencia documental.

---

## Nota de control
Este archivo se irá actualizando de forma cronológica conforme avance la integración CAG.

## Próximas entradas

[Espacio reservado para registrar futuros prompts y decisiones durante la integración de CAG]

