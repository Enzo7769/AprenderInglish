# SpeakUp · Aprende inglés

Web para aprender inglés en español, de nivel básico a avanzado. Es una sola página estática, sin dependencias ni servidor.

## Secciones
- **Tutores con avatar:** Emma, Marcus, Priya y Leo, cada uno con su voz y especialidad.
- **Hablar:** 86 situaciones de conversación guiada (20 por nivel más 6 generales), con traducción y tres respuestas sugeridas en cada turno, escribiendo o con el micrófono.
- **Escuchar:** 800 diálogos (200 por nivel) con preguntas de comprensión y transcripción.
- **Pronunciar:** 400 frases (100 por nivel) agrupadas por sonido, con reconocimiento de voz y puntuación.
- **Vocabulario:** 849 palabras en tarjetas con test de opción múltiple (4 alternativas). Cada tema se abre al acertar el 80 % del anterior.
- **Gramática:** 400 lecciones (100 por nivel) con explicación, fórmula, ejemplos, error típico y mini test, con buscador.
- **Test de nivel:** 12 preguntas (A1–C1).
- **Progreso:** XP, racha diaria y meta del día.

## Niveles
| Nivel | MCER | Se desbloquea con |
|---|---|---|
| Básico | A1–A2 | Desde el inicio |
| Medio | B1 | 250 XP o completar Básico |
| Difícil | B2 | 1000 XP o completar Medio |
| Avanzado | C1–C2 | 2500 XP o completar Difícil |

El progreso se guarda en el navegador (`localStorage`).

## Uso
Las voces usan la síntesis de voz del navegador. El micrófono usa la API de reconocimiento de voz, disponible en Chrome y Edge.

Los datos se cargan desde la carpeta `data/`, así que la página debe servirse por HTTP. No funciona abriéndola con `file://`.

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

Para publicarla con GitHub Pages: *Settings → Pages → Deploy from a branch → main / (root)*.

## Estructura
```
index.html              # página, estilos y lógica
data/dialogs-*.json     # diálogos por nivel
data/vocab-*.json       # vocabulario por nivel
data/pron-*.json        # frases de pronunciación por nivel
data/gram-*.json        # lecciones de gramática por nivel
data/conv-*.json        # situaciones de conversación por nivel
```
