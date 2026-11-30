# 🏔️ Pianificatore di escursioni sull'arco alpino

Una skill per [Claude](https://claude.ai) che pianifica escursioni sulle Alpi:

- **Estate**: itinerari ordinati per difficoltà (scala CAI T / E / EE / EEA e scala svizzera SAC T1–T6).
- **Inverno**: escursioni con **ciaspole** o **ramponi** (scala CAI EAI e SAC WT1–WT6). Niente scialpinismo.
- **Condizioni aggiornate**: cerca online meteo, bollettini valanghe (AINEVA, Euregio, SLF, Météo-France, Meteomont), apertura dei rifugi e relazioni recenti.
- **Sicurezza prima di tutto**: con pericolo valanghe alto propone solo percorsi sicuri o consiglia di rinunciare, e non propone mai itinerari sopra il tuo livello.

Per ogni richiesta propone 3 itinerari con dislivello, tempi, attrezzatura, orario limite per tornare indietro, varianti e fonti, più una tabella di confronto e la checklist dello zaino.

## Esempi di richiesta

```
Sabato prossimo, parto da Bergamo, ciaspole facili, max 600 m di dislivello.
```
```
Ferragosto in Dolomiti, livello EE, due giorni con notte in rifugio.
```
```
Ho i ramponi e la piccozza: cosa posso fare questo weekend in Valle d'Aosta?
```

## 🌐 Il sito

Il file `index.html` è un sito pronto per **GitHub Pages**, con due sezioni:

- **Pianifica con l'agente**: compili il modulo (data, partenza, zona, livello, attrezzatura) e l'agente, basato su Claude, cerca meteo, bollettini e rifugi, poi propone 3 itinerari. Il campo *Parti da* suggerisce i comuni mentre scrivi (dati OpenStreetMap tramite il servizio gratuito Photon di komoot) e il campo *Zona* propone valli e gruppi di Alpi e Prealpi con la provincia.
- **Sicurezza e bollettini**: scale di difficoltà, scala del pericolo valanghe e link alle fonti ufficiali.

### Pubblicarlo

1. Su GitHub apri il repository → **Settings** → **Pages**.
2. In *Build and deployment* scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`, poi **Save**.
3. Dopo un paio di minuti il sito è online su **https://mauroforlani.github.io/Trekking/**.

### La chiave API

Il sito è statico, quindi per usare l'agente ogni visitatore inserisce la **propria chiave API Anthropic** (si crea su [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys)). La chiave resta nel browser, viene inviata solo ad `api.anthropic.com` e ogni pianificazione ha un piccolo costo sull'account di chi la usa. **Non inserire mai la tua chiave nel codice del repository**: sarebbe visibile a tutti. Il catalogo e la sezione sicurezza funzionano anche senza chiave.

L'agente usa come istruzioni lo stesso file `skills/pianificatore-escursioni-alpi/SKILL.md`: se lo modifichi, cambiano sia la skill sia il sito.

## Installazione come skill di Claude

### Claude Code (come plugin)

```
/plugin marketplace add mauroforlani/Trekking
/plugin install pianificatore-escursioni-alpi@escursioni-alpi
```

Oppure copia a mano la cartella della skill:

```bash
git clone https://github.com/mauroforlani/Trekking.git
cp -r Trekking/skills/pianificatore-escursioni-alpi ~/.claude/skills/
```

### claude.ai (app web, desktop o mobile)

1. Crea uno zip della cartella della skill:
   ```bash
   cd skills && zip -r pianificatore-escursioni-alpi.zip pianificatore-escursioni-alpi
   ```
2. In Claude apri le impostazioni, vai alla sezione delle Skill e carica lo zip.

> Serve la ricerca web attiva, perché la skill verifica meteo e bollettini del giorno.

## Struttura del repository

```
.
├── .claude-plugin/
│   ├── plugin.json        # metadati del plugin
│   └── marketplace.json   # permette l'installazione con /plugin
├── skills/
│   └── pianificatore-escursioni-alpi/
│       └── SKILL.md       # le istruzioni dell'agente
├── index.html             # il sito (GitHub Pages)
├── lib/                   # librerie per impaginare le risposte (marked, DOMPurify)
├── LICENSE
└── README.md
```

## Contribuire

Proposte di nuovi itinerari, correzioni sulle difficoltà o nuove fonti sono benvenute: apri una issue o una pull request modificando `skills/pianificatore-escursioni-alpi/SKILL.md`.

## ⚠️ Avvertenza

Questa skill è uno strumento di supporto alla pianificazione e non sostituisce l'esperienza, la valutazione sul posto o una guida alpina. Le informazioni possono essere incomplete o non aggiornate: verifica sempre meteo, bollettino valanghe e stato dei sentieri prima di partire. In caso di emergenza chiama il **112**.

## Licenza

[MIT](LICENSE)
