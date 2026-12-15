# 🍻 Yopardi: Family Feud × Jeopardy

Juego local para la noche con los cuates. Corre en tu laptop y no necesita internet, solo el WiFi de la casa.

![Family Feud en la TV](docs/yopardi-tv-feud.png)

| Jeopardy en la TV | El cel del host |
|---|---|
| ![Jeopardy](docs/yopardi-tv-jeopardy.png) | <img src="docs/yopardi-host.png" width="260"> |

## Arrancar

```bash
npm install     # solo la primera vez
npm start
```

- **TV:** se abre sola en la laptop (`http://localhost:3000/tv`). Conectá la laptop a la TV por HDMI, dale click a **"Click para empezar"** (activa el sonido y la pantalla completa) y listo. La tecla `F` también activa la pantalla completa.
- **Host (tu cel):** escaneá el QR que sale en la terminal. El cel tiene que estar en el mismo WiFi que la laptop.

> Si el WiFi de la casa da problemas, prendé el hotspot del cel y conectá la laptop a ese.

## Si algo sale mal

| Problema | Solución |
|---|---|
| Me equivoqué de botón | **↩︎ Deshacer**, arriba a la derecha (guarda hasta 100 pasos) |
| Se bloqueó el cel | Desbloquealo: se reconecta solo |
| Se cerró la terminal o se colgó la compu | `npm start` otra vez: el juego sigue donde iba |
| La TV no suena | Hacé click en cualquier lado de la TV |
| Puntaje mal | ⚙️ Ajustes → sumar o restar |
| "Puerto en uso" | Ya está corriendo en otra terminal, o usá `PORT=3001 npm start` |

## Tus propias preguntas

Todo lo del grupo vive en archivos **privados** que el `.gitignore` deja fuera del repo. Si no existen, el juego usa los de ejemplo.

| Archivo | Qué es | ¿Se sube? |
|---|---|---|
| `data/family-feud.json` | 22 preguntas reales del show, con encuestas y puntajes | ✅ Sí |
| `data/family-feud.private.json` | Tus preguntas de Feud. Salen primero en la lista | ❌ No |
| `data/feud-playlist.json` | Qué preguntas van en cada ronda y con qué multiplicador | ✅ Sí |
| `data/jeopardy.json` | Tu tablero de Jeopardy (6 categorías × 5 pistas + final) | ❌ No |
| `data/jeopardy.example.json` | Tablero de ejemplo, se usa si no hay `jeopardy.json` | ✅ Sí |

### Family Feud

Creá `data/family-feud.private.json`. Las respuestas se ordenan solas por puntos y se muestran máximo 8:

```json
{
  "questions": [
    {
      "id": "fg-apodos",
      "question_es": "Nombrá un apodo de alguien del grupo",
      "answers": [
        { "text_es": "El Gordo", "points": 40 },
        { "text_es": "Chele", "points": 25 },
        { "text_es": "Primo", "points": 15 }
      ]
    }
  ]
}
```

Para meterla en una ronda, poné su `id` en `data/feud-playlist.json`. `mult` es 1, 2 o 3:

```json
{ "rounds": [ { "name": "Ronda 1 · 1x", "mult": 1, "ids": ["fg-apodos", "ff-01", "ff-02"] } ] }
```

Las preguntas que no están en ninguna ronda quedan de reserva en el cel.

### Jeopardy

Copiá `data/jeopardy.example.json` a `data/jeopardy.json` y cambiá el texto. Cada categoría lleva 5 pistas, de la más fácil (20) a la más difícil (100). `"dd": true` marca un Daily Double; si no marcás ninguno, se escoge uno al azar.

```json
{ "q": "Dijo \"yo ya no tomo, solo una\"", "a": "¿Quién es Carlos?", "dd": true }
```

**Si tenés muchas pistas candidatas** (por ejemplo, sacadas del chat del grupo), ponelas en `private/jeopardy-candidates*.json`, escogé las del tablero en `private/picks.json` y corré:

```bash
node scripts/build-jeopardy.mjs
```

El script arma `data/jeopardy.json`, ordena cada categoría por dificultad y te avisa si falta algo. El formato de `picks.json` está explicado arriba del script.

Si cambiás preguntas con el juego corriendo: ⚙️ Ajustes → 🔄 Recargar preguntas.

## Reiniciar desde cero

En el cel: ⚙️ Ajustes → Reiniciar juego. También podés borrar `data/state.json` con el servidor apagado.
