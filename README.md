# 🎉 Bingo Spiel - Multiplayer Web Application

**Version 0.7.4** | https://sweatvalley-bingo.922-studio.com

Eine schöne, moderne Web-Application für Multiplayer-Bingo mit WebSocket-Echtzeit-Kommunikation.

```mermaid
flowchart LR
    P1["Player browser"] <-->|"WebSocket (Socket.io)"| S
    P2["Player browser"] <-->|"WebSocket (Socket.io)"| S
    subgraph DC["Docker Compose"]
        subgraph C["Container"]
            S["Node.js backend (Express + Socket.io)"]
            F["React frontend (static build)"]
            R["Game rooms"]
            G["Bingo grid 3x3 / 4x4"]
            W["Word list from CSV (1 hard, 1 medium, 2 easy)"]
        end
    end
    S --> R
    R --> G
    W --> G
    S -. "serves" .-> F
```

## Features

✨ **3x3 oder 4x4 Bingo Grid** - Flexibles Bingo-Format
🎮 **Echtzeit Multiplayer** - Mehrere Spieler können gleichzeitig spielen
📝 **Flexible Wort-Verwaltung** - Wörter aus CSV-Datei laden
⚙️ **Schwierigkeitsgrad** - Jedes Spiel hat automatisch 1 schweres, 1 mittleres und 2 leichte Wörter
🎨 **Modernes Design** - Responsive UI mit Dark Mode und localStorage-Persistenz
🐳 **Docker Support** - Ein Befehl zum Starten

## Installation & Setup

### Option 1: Docker (Empfohlen)

#### Voraussetzungen
- Docker und Docker Compose installiert
- [Docker Desktop Download](https://www.docker.com/products/docker-desktop)

#### Starten
```bash
cd sweatvalley_bingo
docker-compose up --build
```

Die App ist dann verfügbar unter:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001

### Option 2: Lokal ohne Docker

#### Voraussetzungen
- Node.js 16+ installiert
- npm oder yarn

#### Server starten
```bash
cd server
npm install
npm start
```

Der Server läuft auf http://localhost:3001

#### Frontend starten (neues Terminal)
```bash
cd client
npm install
npm start
```

Der Frontend läuft auf http://localhost:3000

## Lesson Modes

Beim Erstellen eines Spiels wählt der Host einen Modus:

- **BGWP** (Standard) — deutsche Wortliste, Quelle: `data/words.bgwp.csv`
- **English** — englische Wortliste, Quelle: `data/words.english.csv`

Der gewählte Modus wird allen Spielern als Badge in Lobby und Spielheader angezeigt. Joiner erben den Modus automatisch.

## Wörter anpassen

Pro Modus existiert eine eigene CSV-Datei. Format identisch:

```csv
word,difficulty
Katze,leicht
Hund,leicht
Musik,mittel
Philosophie,schwer
```

**Schwierigkeitsgrad**: `leicht`, `mittel`, `schwer`

Neue Wörter werden in die passende Datei eingetragen (`words.bgwp.csv` oder `words.english.csv`). Der Server lädt beide Pools einmalig beim Start.

Jedes Bingo-Grid erhält automatisch:
- 1 schweres Wort
- 1 mittleres Wort
- 2 leichte Wörter
- Zusammen mit zufälligen Positionen im 4x4 Grid

## Wie man spielt

1. **Spiel erstellen**
   - Gib deinen Namen ein
   - Klick auf "Spiel erstellen"
   - Teile den Spiel-Code mit Freunden

2. **Spiel beitreten**
   - Andere Spieler geben ihren Namen ein
   - Geben den Spiel-Code ein
   - Klick auf "Beitreten"

3. **Spiel starten**
   - Der Host (Ersteller) klickt "Spiel starten"
   - Jeder Spieler erhält sein eigenes zufälliges Grid

4. **Spielen**
   - Klicke auf Wörter, um sie zu markieren
   - Schau die Scores der anderen Spieler in der Sidebar
   - Wer eine vollständige Zeile, Spalte oder Diagonale markiert, gewinnt die Runde!

5. **Runden**
   - Der Host klickt "Runde beenden", um zur nächsten Runde zu gehen
   - Das Spiel läuft 10 Runden
   - Am Ende werden die Scores verglichen

## Architektur

```
sweatvalley_bingo/
├── server/              # Node.js + Express + Socket.io
│   ├── server.js        # Hauptserver & Socket-Events
│   ├── gameLogic.js     # Pure Game Logic (Grid, Linien-Check)
│   └── package.json
├── client/              # React Frontend
│   ├── src/
│   │   ├── App.js       # Haupt-Komponente
│   │   └── index.css    # Styling
│   └── package.json
├── data/
│   ├── words.bgwp.csv    # Wortpool für Modus "BGWP" (Deutsch)
│   └── words.english.csv # Wortpool für Modus "English"
├── Dockerfile           # Docker Build-Datei
└── docker-compose.yml   # Docker Compose Setup
```

## Technologie-Stack

- **Frontend**: React 18.2.0
- **Backend**: Node.js, Express 4.18.2, Socket.io 4.5.4
- **Echtzeit**: WebSocket-only (Socket.io, kein Polling)
- **Wörter**: csv-parse 5.4.1
- **Styling**: CSS3 mit Gradients, Animations & Dark Mode
- **Tests**: Vitest 4.0.18 (Server), Jest / React Testing Library (Client)
- **Containerization**: Docker & Docker Compose

## Troubleshooting

### Port bereits in Benutzung
```bash
# Port 3000 freigeben
lsof -ti:3000 | xargs kill -9
# Port 3001 freigeben
lsof -ti:3001 | xargs kill -9
```

### Docker Build schlägt fehl
```bash
# Clean rebuild
docker-compose down
docker-compose build --no-cache
docker-compose up
```

### Connection Issues
- Stelle sicher, dass Firewall nicht blockiert
- Beide Ports (3000, 3001) müssen offen sein
- Überprüfe die Browser-Konsole auf Fehler (F12)

## Lizenz

MIT

## Autor

Erstellt für Sweatvalley Bingo 🎉

---

**Viel Spaß beim Spielen!** 🎮

## License

License: MIT
