# Cierre

## Resumen

- Se integró un módulo CAG al sistema existente que usa RAG para la recuperación documental.
- El módulo CAG guarda contexto de usuario y lo recupera de forma persistente con SQLite.
- Se implementó ranking simple por coincidencia de palabras y se enriquecieron las respuestas usando contexto junto a documentos RAG.
- La integración se hizo de forma incremental, manteniendo el flujo principal de RAG intacto.

## Pruebas realizadas

- Pruebas unitarias `pytest` no aplican; se ejecutaron pruebas `unittest` con:
  - `PYTHONPATH=. python3 -m unittest discover -s tests/base -p 'test_*.py'`
- Se validó manualmente la persistencia de contexto y los endpoints `/api/context` y `/api/ask`.
- Se registraron evidencias en `docs/evidencias` y el proceso quedó documentado en `PROMPTS.md`.

## Evidencias

- `docs/evidencias/01-analisis-proyecto-copilot.png`
- `docs/evidencias/06-diseno-tecnico-cag.png`
- `docs/evidencias/08-pruebas-tdd-fallando.png`
- `docs/evidencias/09-pruebas-cag-pasando.png`

## Lecciones aprendidas

- Documentar el diseño y el comportamiento esperado antes de implementar ayuda a mantener el alcance controlado.
- TDD y BDD son herramientas útiles para integrar nuevas capas de lógica en sistemas ya existentes.
- Mantener el flujo original de RAG mientras se añade CAG reduce riesgos y facilita la verificación.
- Usar persistencia local con SQLite es un buen equilibrio entre durabilidad y simplicidad en proyectos pequeños.

## Limitaciones

- El módulo CAG implementa un ranking básico de coincidencia de palabras; la relevancia puede mejorar con técnicas de embeddings.
- La integración actual no llama a un modelo LLM externo real; el prompt enriquecido se construye internamente y se aplica de forma mínima.
- La gestión de contexto podría necesitar optimización para conversaciones largas o múltiples usuarios concurrentes.

## Próximos pasos

- Avanzar hacia un motor de re-ranking más robusto o embeddings para CAG.
- Evaluar un cliente LLM real en una siguiente fase.
- Añadir pruebas de integración y recuperar el contexto con mayor granularidad.
