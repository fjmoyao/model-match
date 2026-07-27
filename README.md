# Model Match · Clase 3

Actividad interactiva para **Exploración práctica de modelos**. Mantiene el patrón de las actividades de Clase 1 y Clase 2: práctica individual con retroalimentación inmediata y un tablero docente sincronizado en tiempo real.

## Enlaces publicados

- Estudiantes: https://fjmoyao.github.io/model-match/estudiante.html
- Profesor: https://fjmoyao.github.io/model-match/profesor.html

## Qué practica

Model Match no evalúa nombres de versiones ni precios. Entrena el criterio para enrutar una tarea según cinco preguntas profesionales:

- ¿Qué fortaleza exige la tarea?
- ¿Necesitamos información reciente y fuentes?
- ¿Los datos pueden salir del dispositivo o la organización?
- ¿Qué ecosistema ya contiene el trabajo?
- ¿Conviene iterar en el mismo modelo o combinar varios?

La experiencia tiene ocho casos:

1. Investigar un cambio reciente con fuentes verificables.
2. Procesar datos sensibles sin exponerlos en servicios cloud de consumo.
3. Elegir un ecosistema para una campaña de texto e imagen.
4. Analizar un documento largo y producir una recomendación ejecutiva.
5. Reducir fricción cuando el trabajo ya vive en Google Workspace.
6. Orquestar Gemini → Claude → ChatGPT en un flujo de varios relevos.
7. Distinguir un problema de prompt de un problema de modelo.
8. Diseñar una ruta segura para datos reales de clientes.

## Competencias del tablero

- Selección por tarea
- Actualidad y fuentes
- Privacidad y despliegue
- Ecosistema y capacidades
- Orquestación y criterio

## Archivos

```text
model-match/
├── estudiante.html  # experiencia responsive para el grupo
├── profesor.html    # tablero docente en tiempo real
└── README.md
```

## Cómo usarlo

Desde la raíz del repositorio:

```powershell
python -m http.server 8080
```

Abrir localmente:

- Estudiantes: `http://localhost:8080/docs/slides/clase-3-exploracion-modelos/model-match/estudiante.html`
- Profesor: `http://localhost:8080/docs/slides/clase-3-exploracion-modelos/model-match/profesor.html`

En clase, proyecta el enlace publicado de `profesor.html` y comparte el de `estudiante.html`. Ambos están alojados en el mismo origen mediante GitHub Pages; Firebase se usa únicamente para sincronizar los resultados. La actividad no funciona correctamente cuando se abre con `file://`.

## Datos en tiempo real

Reutiliza el proyecto Firebase de las actividades anteriores, pero guarda los resultados en una ruta independiente:

```text
/model_match_clase3/
```

El botón **Reiniciar sesión** del tablero solo elimina esta ruta. No toca Prompt Lab ni Prompt Studio.

La vista del estudiante continúa funcionando si Firebase no carga: mantiene el resultado en la sesión del navegador, aunque ese resultado no aparecerá en el tablero docente.

## Flujo recomendado en clase

- Instructor: proyecta `profesor.html` y comparte el enlace de estudiantes.
- Grupo: escribe su nombre y resuelve los ocho casos.
- Instructor: observa el mapa de criterio y la precisión por caso.
- Debrief: abre el caso con menor promedio y pide que dos personas expliquen qué restricción cambió su elección.

Tiempo estimado: **8–10 minutos de práctica + 5 minutos de conversación**.

## Criterio pedagógico

Las respuestas representan las rutas recomendadas por la clase, no una tabla universal de superioridad. ChatGPT, Claude y Gemini comparten varias capacidades y cambian con frecuencia. La práctica se centra en justificar la elección y reconocer los tradeoffs; las especificaciones concretas deben verificarse antes de enseñar.