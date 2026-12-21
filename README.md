# Python Creature Loader

🇬🇧 [English](#-english) · 🇮🇹 [Italiano](#-italiano)

---

## 🇬🇧 English

### Description

A command-line Python program that fetches a Pokémon from [PokéAPI](https://pokeapi.co/), saves it as a JSON file and rebuilds a Python object from it.

The web version of this project is [pokemon_flask](https://github.com/pierfrancescoblancato/pokemon_flask).

### Features

- Search a Pokémon by name or ID
- Save its data to a JSON file
- Reload the file and rebuild the object
- Messages for connection, data and file errors

### Tech stack

Python 3 · `requests` · `json` · PokéAPI

### Project structure

```text
project/Pokemon.py    # The whole program
requirements.txt      # Dependencies
```

### Requirements

Python 3 and an Internet connection.

### Installation and usage

```bash
git clone https://github.com/pierfrancescoblancato/pokemon_json.git
cd pokemon_json
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python project/Pokemon.py
```

Enter a name or ID. The file is saved to `data/creatures/<name>.json`, relative to the folder you run the program from.

### How it works

| Class / function | Role |
|---|---|
| `PokemonReader` | Calls the API and returns a dictionary |
| `JSONWriter` / `JSONReader` | Saves and loads the JSON file |
| `Creature` | Object built from the dictionary |

### Notes and known issues

- If the name does not exist, the program only says the data is not available.
- `except requests.RequestException` comes first, so the more specific network error messages below it are never reached.

### License

Educational project.

---

## 🇮🇹 Italiano

### Descrizione

Un programma Python da riga di comando che scarica un Pokémon da [PokéAPI](https://pokeapi.co/), lo salva in un file JSON e ricostruisce da questo un oggetto Python.

La versione web del progetto è [pokemon_flask](https://github.com/pierfrancescoblancato/pokemon_flask).

### Funzionalità

- Ricerca di un Pokémon per nome o ID
- Salvataggio dei dati in un file JSON
- Rilettura del file e ricostruzione dell'oggetto
- Messaggi per errori di connessione, dati e file

### Tecnologie

Python 3 · `requests` · `json` · PokéAPI

### Struttura del progetto

```text
project/Pokemon.py    # Tutto il programma
requirements.txt      # Dipendenze
```

### Requisiti

Python 3 e una connessione a Internet.

### Installazione e avvio

```bash
git clone https://github.com/pierfrancescoblancato/pokemon_json.git
cd pokemon_json
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python project/Pokemon.py
```

Inserisci un nome o un ID. Il file viene salvato in `data/creatures/<nome>.json`, rispetto alla cartella da cui avvii il programma.

### Come funziona

| Classe / funzione | Ruolo |
|---|---|
| `PokemonReader` | Chiama l'API e restituisce un dizionario |
| `JSONWriter` / `JSONReader` | Salva e carica il file JSON |
| `Creature` | Oggetto costruito dal dizionario |

### Note e problemi noti

- Se il nome non esiste, il programma dice solo che i dati non sono disponibili.
- `except requests.RequestException` è il primo, quindi i messaggi di errore di rete più specifici che seguono non vengono mai raggiunti.

### Licenza

Progetto didattico.

---

## Contacts · Contatti

**Pierfrancesco Blancato**

- 📧 Email: [pierfrancescoblancato@gmail.com](mailto:pierfrancescoblancato@gmail.com)
- 💼 LinkedIn: [pierfrancesco-blancato](https://www.linkedin.com/in/pierfrancesco-blancato/)
- 🐙 GitHub: [pierfrancescoblancato](https://github.com/pierfrancescoblancato)
