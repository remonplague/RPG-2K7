# RPG-2K7

Skin e script del forum **Naruto RPG** (narutorp.forumfree.it), un GDR play by forum su ForumFree.

## File

| File | Cosa contiene | Dove viene caricato |
|---|---|---|
| `nr.css` | Tutta la grafica del forum | Codice HTML "in cima", su tutte le pagine |
| `nr-home.css` | Grafica della homepage (bacheca, summit dei Kage, registro) | Codice HTML "homepage" |
| `nr.js` | Impostazioni, motore della skin e funzioni del forum | Codice HTML "in cima", su tutte le pagine |
| `forumfree/` | Il codice da incollare nei riquadri di ForumFree | — |

I file arrivano al forum tramite jsDelivr, sempre con una versione fissa
(per esempio `@v1` nell'indirizzo, cioè la release "Versione 1").
Una modifica qui diventa visibile sul forum solo quando si pubblica una nuova
release (v2, v3, ...) e si aggiorna quel numero nei riquadri HTML di ForumFree.

## Regole

- Solo codice: niente immagini o file pesanti in questo progetto.
- Niente password, chiavi o dati privati: il progetto è pubblico.
- Le pubblicità e i crediti di ForumFree non vengono toccati.

## Versioni

- **v1**: tutto il codice spostato da ForumFree a GitHub.
- **v2**: pulizia: tolte le parti doppie e i resti di W.A.N.D.S., meno pagine
  caricate in background, "Nuovo arrivato" al posto di "Member".
- **v3**: "Nuovo arrivato" anche nel profilo; le Terre Minori in homepage
  vengono lette dalla pagina stessa invece di ricaricarla.
- **v4**: le schede leggono per intero i link lunghi (es. il ritratto);
  "Ultimo personaggio" al posto di "Ultimo arrivato".
- **v5**: "Tocca a te": turni nelle giocate (barra nella discussione e
  pannello nella barra in alto); le schede approvate si aggiornano subito
  quando si apre lo Schedario.
- **v6**: il pulsante "Crea forum" di ForumFree diventa un'icona discreta;
  schede, personaggi e lista utenti si ricaricano ogni 30 minuti invece di 10.
- **v7**: notifiche in stile con la skin (finestra e centro notifiche).
- **v8**: notifiche sistemate al passaggio del mouse; nelle giocate la barra
  "risposte / visite" lascia il posto al riepilogo.
- **v9**: Registro dei personaggi (discussione in evidenza nello Schedario):
  tutto il sito legge i personaggi da lì con un solo caricamento; lo staff lo
  aggiorna con il tasto "Aggiorna registro".
- **v10**: il tasto "Aggiorna registro" salva correttamente il messaggio.
- **v11**: "Lo stato del mondo" in home occupa tutta la larghezza, con tre colonne uguali.

Codice di Skylark. Tutti i diritti riservati.
