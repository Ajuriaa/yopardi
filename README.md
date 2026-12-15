# Yopardi

A local multiplayer game night app that combines Family Feud and Jeopardy. The board runs on a TV connected to a laptop, and the host controls the game from their phone. No internet needed, only a local WiFi network. The interface is in Spanish.

![Jeopardy board on the TV](docs/yopardi-tv-jeopardy.png)

<img src="docs/yopardi-host.png" width="260" alt="Host controls on the phone">

**Stack:** Node.js, WebSockets, vanilla JavaScript.

## Features

- Family Feud rounds with multipliers, strikes and face-offs, plus a 6 x 5 Jeopardy board with Daily Doubles and a final question
- Host controls on the phone, joined by scanning a QR code with a private key
- Game state saved to disk: a crash or restart resumes where it left off
- Undo for the last 100 host actions
- TV layout scales the same at 720p, 1080p and 4K

## Getting started

```bash
npm install
npm start
```

- **TV:** opens automatically at `http://localhost:3000/tv`. Click "Click para empezar" to enable sound and fullscreen.
- **Host:** scan the QR code printed in the terminal. The phone must be on the same WiFi as the laptop.

Use `PORT=3001 npm start` if port 3000 is taken.

## Custom questions

Custom content lives in files excluded by `.gitignore`. When they are missing, the game falls back to the example files.

| File | Purpose | Committed |
|---|---|---|
| `data/family-feud.json` | 22 questions from the TV show, with survey points | Yes |
| `data/family-feud.private.json` | Your own Feud questions, listed first | No |
| `data/feud-playlist.json` | Which questions go in each round and their multiplier | Yes |
| `data/jeopardy.json` | Your Jeopardy board (6 categories x 5 clues + final) | No |
| `data/jeopardy.example.json` | Example board, used when `jeopardy.json` is missing | Yes |

### Family Feud

Create `data/family-feud.private.json`. Answers are sorted by points and up to 8 are shown:

```json
{
  "questions": [
    {
      "id": "custom-1",
      "question_es": "Name something people bring to a party",
      "answers": [
        { "text_es": "Drinks", "points": 40 },
        { "text_es": "Snacks", "points": 30 },
        { "text_es": "A friend", "points": 15 }
      ]
    }
  ]
}
```

Add its `id` to a round in `data/feud-playlist.json` (`mult` is 1, 2 or 3). Questions not assigned to a round stay available as reserves:

```json
{ "rounds": [ { "name": "Round 1", "mult": 1, "ids": ["custom-1", "ff-01", "ff-02"] } ] }
```

### Jeopardy

Copy `data/jeopardy.example.json` to `data/jeopardy.json` and edit it. Each category has 5 clues, from easiest (20) to hardest (100). Mark a clue with `"dd": true` to make it a Daily Double; otherwise one is picked at random.

```json
{ "q": "This planet is known as the Red Planet", "a": "What is Mars?", "dd": true }
```

For larger clue sets, put candidates in `private/jeopardy-candidates*.json`, choose the board in `private/picks.json` and run:

```bash
node scripts/build-jeopardy.mjs
```

The script builds `data/jeopardy.json`, orders each category by difficulty and warns about missing clues. The `picks.json` format is documented at the top of the script.

To reload questions while the game is running, use Settings → Reload questions on the host phone.

## Troubleshooting

| Problem | Fix |
|---|---|
| Wrong button pressed | Undo, top right (up to 100 steps) |
| Phone locked | Unlock it, it reconnects automatically |
| Terminal closed or laptop crashed | Run `npm start` again, the game resumes |
| No sound on the TV | Click anywhere on the TV page |
| Score is wrong | Settings → add or subtract points |

To start over: Settings → Reset game, or delete `data/state.json` with the server stopped.
