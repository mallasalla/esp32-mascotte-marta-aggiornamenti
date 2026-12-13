# Mascotte Marta: aggiornamenti

Bacheca pubblica che le schede leggono ogni 10 secondi. Il codice sta in un repository privato.
Si aggiorna solo con `strumenti/pubblica.py`, non a mano.

- `canali/prova/manifest.json`, `canali/marta/manifest.json`: firmware e pacchetti di ogni canale.
  La scheda di prova legge "prova", quella di Marta "marta"; a Marta arriva solo cio' che e' gia' passato da prova.
- `posta/prova.json`, `posta/marta.json`: lettere (id crescenti, campo facoltativo `"da"`, fino a 1024 byte).
- ramo `file`: i binari ancora in uso. Ha un solo commit, riscritto a ogni pubblicazione.
- `manifest.json`, `inbox.json` in cima: solo per i firmware fino alla 0.7.x, senza canali.
