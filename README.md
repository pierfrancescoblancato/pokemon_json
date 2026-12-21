# Python Creature Loader

🇬🇧 [English](#-english) · 🇮🇹 [Italiano](#-italiano)

---

## 🇬🇧 English

A command-line Python program that fetches a Pokémon from [PokéAPI](https://pokeapi.co/), saves it as a JSON file and rebuilds a Python object from it.

The web version of this project is [pokemon_flask](https://github.com/pierfrancescoblancato/pokemon_flask).

### Run

```bash
git clone https://github.com/pierfrancescoblancato/pokemon_json.git
cd pokemon_json
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python project/Pokemon.py
```

Enter a name or ID. The file is saved to `data/creatures/<name>.json`, relative to the folder you run the program from.

### Structure (`project/Pokemon.py`)

| Class / function | Role |
|---|---|
| `PokemonReader` | Calls the API and returns a dictionary |
| `JSONWriter` / `JSONReader` | Saves and loads the JSON file |
| `Creature` | Object built from the dictionary |

---

## 🇮🇹 Italiano

Un programma Python da riga di comando che scarica un Pokémon da [PokéAPI](https://pokeapi.co/), lo salva in un file JSON e ricostruisce da questo un oggetto Python.

La versione web del progetto è [pokemon_flask](https://github.com/pierfrancescoblancato/pokemon_flask).

### Avvio

```bash
git clone https://github.com/pierfrancescoblancato/pokemon_json.git
cd pokemon_json
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python project/Pokemon.py
```

Inserisci un nome o un ID. Il file viene salvato in `data/creatures/<nome>.json`, rispetto alla cartella da cui avvii il programma.

### Struttura (`project/Pokemon.py`)

| Classe / funzione | Ruolo |
|---|---|
| `PokemonReader` | Chiama l'API e restituisce un dizionario |
| `JSONWriter` / `JSONReader` | Salva e carica il file JSON |
| `Creature` | Oggetto costruito dal dizionario |
