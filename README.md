# MacroTrack

Diario alimentare personale, responsive e progettato per funzionare offline.

## Funzioni incluse
- Diario giornaliero con calorie e macro (proteine, carboidrati, grassi).
- Pasti personalizzabili e quantità in grammi.
- Database iniziale di alimenti comuni e creazione/modifica di alimenti personalizzati.
- Pasti salvati e riutilizzabili.
- Profili di obiettivi (bulk, mantenimento, definizione, ecc.).
- Storico giornaliero.
- Backup JSON esportabile e importabile.
- PWA con service worker per uso offline dopo il primo caricamento.

## Avvio in locale su Windows
1. Estrai la cartella.
2. Apri un terminale nella cartella MacroTrack.
3. Esegui `python -m http.server 8000`.
4. Apri `http://localhost:8000` nel browser.

Per installarla su iPhone o su altri dispositivi, pubblica la cartella su un hosting statico HTTPS. Apri l'indirizzo con Safari su iPhone e usa Condividi → Aggiungi alla schermata Home. Dopo il primo caricamento, le risorse dell'app sono disponibili offline.

## Dati e sincronizzazione
I dati sono salvati nel localStorage del browser e rimangono su quel dispositivo/browser. Usa Obiettivi → Esporta backup per trasferirli manualmente su un altro dispositivo tramite Importa backup. Non è prevista sincronizzazione automatica tra dispositivi in questa versione.

## Note sul database
L'archivio iniziale è essenziale e i valori sono indicativi per 100 g. Marca, ricetta, cottura e parte edibile possono cambiare i valori reali: per precisione usa l'etichetta del prodotto o inserisci i valori corretti creando un alimento personalizzato.
