---
name: Tumblr Backup
tagline: Un backup che non aspetta la piattaforma
description: Script Python che legge il token dalla pagina pubblica del blog, scarica tutti i post dall'API interna seguendo la paginazione e li impagina in un unico file HTML. Niente export ufficiale, niente attesa.
highlight: API interna · paginazione · HTML unico
stack:
  linguaggi: [Python]
types: [tool, automation, web-scraping]
priority: 5
status: finished
start_date: 2023-03
end_date: 2023-03
---

Un backup completo di un blog Tumblr che parte dalla pagina pubblica e non aspetta l'export ufficiale.

## Contesto

Dovevo cancellare un blog Tumblr, con anni di post dentro, ma prima volevo un backup. L'export ufficiale, dopo una settimana, diceva ancora "in attesa": un'attesa che non dipendeva da me e che poteva durare mesi.

La scelta era aspettare o arrangiarmi. Ho scelto la seconda: la pagina pubblica del blog contiene già tutto quello che serve per leggerlo, token compreso.

## Il mio ruolo

Progetto personale, interamente mio: l'analisi della pagina, l'accesso all'API, la paginazione e l'impaginazione dell'HTML.

## Cosa fa

- **Prende il token dalla pagina**: scarica la pagina pubblica del blog e legge il token che il sito usa per le proprie chiamate. Nessuna registrazione, nessuna chiave da chiedere a Tumblr.
- **Scarica tutti i post**: usa l'API interna con quel token e segue la paginazione fino all'ultimo post, stampando l'avanzamento in percentuale.
- **Salva anche le risposte**, se lo attivi: per i post con commenti scarica il thread delle note.
- **Impagina tutto in un file HTML**: titolo del blog, colori del tema, avatar, tag principali, i post con testo, immagini, link e sondaggi, e i totali di like, reblog e commenti.

## Perché è interessante

Due cose, e nessuna delle due è "ho scaricato dei post".

La prima è **dove sta l'informazione**: il token di autenticazione non va chiesto a Tumblr, è già dentro la pagina che il browser scarica. Capirlo significa smettere di vedere un sito come una scatola chiusa e iniziare a vederlo come un sistema con dei confini, alcuni dei quali sono solo di comodo.

La seconda è **la differenza tra scraping e interfaccia**: leggere l'HTML della pagina sarebbe stato fragile, perché un restyling lo rompe. L'API interna, invece, restituisce post già strutturati, con tipo di contenuto e contatori. Scegliere la sorgente giusta è metà del lavoro.

## Architettura

`main.py` istanzia `tumblrClass` con il nome del blog e avvia tre passi: preparazione, lettura delle informazioni, generazione dell'output. Le chiamate HTTP passano da un piccolo wrapper su `requests` (`utils/requestsUtils.py`).

La classe costruisce gli URL dell'API a partire dal nome del blog, sostituisce gli identificativi dei post per le note e usa la ricorsione per seguire il link alla pagina successiva. L'output nasce da un `template.html` con segnaposto: colori, immagini, contatori e corpo dei post vengono sostituiti alla fine, e il risultato è un file che si apre nel browser.

## Scelte tecniche

- **Token dalla pagina invece che chiave sviluppatore**: chiedere una chiave a Tumblr avrebbe significato aspettare un'altra approvazione, per un problema che si risolve leggendo quello che è già lì.
- **API interna invece di scraping del DOM**: i post arrivano già strutturati, con contatori e tipo di contenuto, e lo script sopravvive ai restyling della pagina.
- **Paginazione guidata dalla risposta**: il link alla pagina successiva lo dice l'API, quindi lo script non indovina il numero di pagine né il totale dei post.
- **Template con segnaposto**: l'aspetto del backup è modificabile senza toccare il codice, e il file prodotto resta leggibile e stampabile.
- **Risposte opzionali**: scaricare i commenti di ogni post moltiplica le chiamate, quindi è un interruttore e non il comportamento predefinito.

## Stato e limiti

Progetto concluso: ha fatto il suo lavoro una volta, per un blog che poi ho cancellato.

I limiti: dipende da un'API interna e non documentata, quindi può smettere di funzionare da un giorno all'altro; le immagini restano collegate ai loro indirizzi originali, quindi il file non è un archivio completo se Tumblr le rimuove; e non c'è ripresa, se l'esecuzione si interrompe si ricomincia da capo.
