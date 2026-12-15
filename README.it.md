# Nebula Player

[![Licenza: MIT](https://img.shields.io/badge/Licenza-MIT-00ffff.svg)](LICENSE)
![Versione](https://img.shields.io/badge/versione-1.2-ff00ff)
![File singolo](https://img.shields.io/badge/build-singolo%20file%20HTML-181818)

[🇬🇧 English](README.md) · 🇮🇹 Italiano

Un lettore multimediale **OLED** a nero puro che sta in un singolo file HTML. Equalizzatore a 10 bande,
7 visualizer audio, testi LRC sincronizzati, stream da YouTube / Vimeo / Dailymotion / Streamable ed effetti
video in tempo reale. Nessuna installazione, nessun backend, nessun tracciamento: apri il file nel browser e
riproduci.

## Funzionalità

- **Riproduzione locale** di file audio e video, da selezione file, selezione cartella o trascinamento.
- **Equalizzatore a 10 bande** (31 Hz – 16 kHz, ±12 dB) con 14 preset: Flat, Bassi, Vocale, Alti, Rock, Pop,
  Jazz, Classica, Dance, Hip-Hop, Metal, Acustica, Loudness, Parlato.
- **7 modalità visualizer**: Auto, Barre, Onda, Radiale, Particelle, Montagne, Tunnel.
- **Testi sincronizzati** da file `.lrc`. Un `.lrc` con lo stesso nome di una traccia viene abbinato in automatico.
- **Stream**: incolla un URL YouTube, Vimeo, Dailymotion o Streamable, oppure un link diretto `.mp4` / `.webm` / `.mp3`.
- **Effetti video** (video locali e stream): luminosità, contrasto, saturazione, tonalità, sfuma, seppia,
  bianco/nero, negativa, specchio orizzontale/verticale, più 9 preset (Vivido, Cinema, Vintage, Noir, Cool,
  Caldo, Onirico…).
- **Playlist** con riordino tramite trascinamento, rimozione singola e salvataggio degli stream.
- Interfaccia **italiano / inglese**, cambiabile al volo.
- **Scorciatoie da tastiera** per ogni funzione (premi `?` nell'app).

## Utilizzo

1. Apri la pagina online (GitHub Pages) oppure scarica `docs/index.html` e aprilo in un browser moderno
   (Chrome, Edge, Firefox, Safari).
2. Clicca **Carica** / **Cartella**, trascina i file sulla finestra, oppure incolla un URL e clicca **Aggiungi**.

> **Nota per YouTube:** servi la pagina tramite `http(s)://`. GitHub Pages funziona senza configurazioni.
> Aprendo il file da `file://` il browser non invia il Referer e YouTube risponde con l'errore 153. Per una
> prova rapida in locale esegui `python -m http.server` nella cartella e apri `http://localhost:8000`.

### Scorciatoie da tastiera

| Tasto | Azione | Tasto | Azione |
|---|---|---|---|
| `Spazio` | Play / Pausa | `L` | Mostra/nascondi testi |
| `←` / `→` | Indietro / avanti 5 s | `E` | Mostra/nascondi equalizzatore |
| `↑` / `↓` | Volume ±10% | `F` | Schermo intero |
| `M` | Mute | `X` | Pannello effetti video |
| `N` / `P` | Traccia successiva / precedente | `V` | Cambia visualizer |
| `?` | Mostra scorciatoie | `Esc` | Chiudi finestra |

## Limitazioni

- Equalizzatore e visualizer funzionano solo sui **file locali**. Non sono disponibili per YouTube / Vimeo /
  Dailymotion / Streamable né per i link diretti remoti (restrizioni CORS del browser).
- Dailymotion e Streamable vengono riprodotti nel loro iframe: durata e posizione non sono disponibili nell'app.
- I file locali **non persistono**: "Salva playlist" memorizza solo gli stream (nel `localStorage` del browser);
  le tracce locali vanno riaggiunte dopo un ricaricamento.

## Privacy

Tutto gira nel tuo browser. I file locali non vengono mai caricati e l'app non ha analytics né telemetria.
Le richieste di rete avvengono solo quando riproduci uno stream e vanno al rispettivo provider (YouTube, Vimeo,
Dailymotion, Streamable), ai cui termini e informative privacy si rimanda. Nebula Player non è affiliato ad
alcuno di essi.

## Codice sorgente

Questo repository contiene **solo la distribuzione compilata**: HTML, CSS e JavaScript in `index.html`
sono minificati e offuscati, e il sorgente leggibile **non è pubblicato** di proposito.

L'offuscamento rende il codice difficile da leggere, non impossibile da recuperare: non è una misura di
sicurezza. Non affidargli mai la protezione di segreti.

## Licenza

Rilasciato con [Licenza MIT](LICENSE). La licenza si applica ai file distribuiti in questo repository, cioè la
build offuscata; pubblicarla con MIT non obbliga l'autore a rilasciare il sorgente originale.

© 2026 Raffaele Catapano
