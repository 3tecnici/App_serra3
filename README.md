# App Serra

Controllo della serra e salute della pianta: sito web e app Android.

- Sito: https://3tecnici.github.io/App_serra3/
- App Android: sezione **Releases**, file `SerraDomotica.apk`

`index.html` è l'unico file della grafica e delle funzioni: vale sia per il sito sia per l'app.
`regole_firebase.json` è il modello delle regole del database (sostituire l'UID).

Non caricare qui il programma Arduino: contiene la password del Wi-Fi e il token.

## Configurazione richiesta (versione 4.0)

1. Blynk: datastream V8-V12 e V14 (String).
2. Firebase: pubblicare `regole_firebase.json` nelle regole del Realtime Database.
3. Arduino: caricare il programma aggiornato (non incluso in questo repository).
