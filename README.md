# Pokémon Creature Loader (Flask)

🇬🇧 [English](#-english) · 🇮🇹 [Italiano](#-italiano)

---

## 🇬🇧 English

### Description

A web application that gets data from [PokéAPI](https://pokeapi.co/) and stores it in a local SQLite database. It is the web version of [pokemon_json](https://github.com/pierfrancescoblancato/pokemon_json), built as a final project for a Programming 2 course.

### Features

- List of saved Pokémon (ID, name, height, weight, types, base stats)
- Add a Pokémon by name or ID
- Edit saved data
- Delete with confirmation
- Custom 404 page

### Tech stack

Python 3 · Flask · Flask-SQLAlchemy · Flask-Migrate · SQLite · `requests` · Jinja2

### Project structure

```text
requirements.txt
restful/
├── dbPokemon.py      # App, model, API reader and routes
├── templates/        # index, add, edit, 404
└── migrations/       # Alembic scripts
```

### Requirements

Python 3 and an Internet connection.

### Installation and usage

```bash
git clone https://github.com/pierfrancescoblancato/pokemon_flask.git
cd pokemon_flask
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd restful
python -c "from dbPokemon import app, db; app.app_context().push(); db.create_all()"
python dbPokemon.py
```

The last three commands move into `restful`, create the database (needed only the first time) and start the app. Then open http://127.0.0.1:5000.

### How it works

The project follows the MVT pattern.

| Part | Role |
|---|---|
| `Creature` | Database model; types and stats are stored as text |
| `PokemonReader` | Calls PokéAPI and returns a dictionary |
| `/`, `/add`, `/edit/<id>`, `/delete/<id>` | Routes (delete accepts only `POST`) |
| Templates | HTML pages |

### Notes and known issues

- **Editing clears types and stats**: the edit form shows these two fields empty, so saving without filling them in erases them.
- **Duplicates**: adding a Pokémon that is already saved causes a server error.
- **Migrations**: the included migration creates a `product` table, not `creature`, so use the command above instead of `flask db upgrade`.

### License

Educational project.

---

## 🇮🇹 Italiano

### Descrizione

Applicazione web che recupera dati da [PokéAPI](https://pokeapi.co/) e li salva in un database SQLite locale. È la versione web di [pokemon_json](https://github.com/pierfrancescoblancato/pokemon_json), realizzata come progetto finale del corso di Programmazione 2.

### Funzionalità

- Elenco dei Pokémon salvati (ID, nome, altezza, peso, tipi, statistiche)
- Aggiunta per nome o ID
- Modifica dei dati salvati
- Eliminazione con conferma
- Pagina 404 personalizzata

### Tecnologie

Python 3 · Flask · Flask-SQLAlchemy · Flask-Migrate · SQLite · `requests` · Jinja2

### Struttura del progetto

```text
requirements.txt
restful/
├── dbPokemon.py      # App, modello, lettura API e rotte
├── templates/        # index, add, edit, 404
└── migrations/       # Script Alembic
```

### Requisiti

Python 3 e una connessione a Internet.

### Installazione e avvio

```bash
git clone https://github.com/pierfrancescoblancato/pokemon_flask.git
cd pokemon_flask
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd restful
python -c "from dbPokemon import app, db; app.app_context().push(); db.create_all()"
python dbPokemon.py
```

Gli ultimi tre comandi entrano in `restful`, creano il database (serve solo la prima volta) e avviano l'app. Poi apri http://127.0.0.1:5000.

### Come funziona

Il progetto segue lo schema MVT.

| Parte | Ruolo |
|---|---|
| `Creature` | Modello del database; tipi e statistiche sono salvati come testo |
| `PokemonReader` | Chiama PokéAPI e restituisce un dizionario |
| `/`, `/add`, `/edit/<id>`, `/delete/<id>` | Rotte (l'eliminazione accetta solo `POST`) |
| Template | Pagine HTML |

### Note e problemi noti

- **La modifica cancella tipi e statistiche**: il form mostra questi due campi vuoti, quindi salvando senza compilarli vengono persi.
- **Duplicati**: aggiungere un Pokémon già salvato causa un errore del server.
- **Migrazioni**: quella inclusa crea la tabella `product` e non `creature`, quindi usa il comando qui sopra al posto di `flask db upgrade`.

### Licenza

Progetto didattico.

---

## Contacts · Contatti

**Pierfrancesco Blancato**

- 📧 Email: [pierfrancescoblancato@gmail.com](mailto:pierfrancescoblancato@gmail.com)
- 💼 LinkedIn: [pierfrancesco-blancato](https://www.linkedin.com/in/pierfrancesco-blancato/)
- 🐙 GitHub: [pierfrancescoblancato](https://github.com/pierfrancescoblancato)
