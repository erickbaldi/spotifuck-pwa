# Changelog

## [v3.8.3] - 2026-12-23
### Fixed
- Risolto a monte il caricamento lento e i timeout della lista artisti su tutti i dispositivi introducendo la cache locale (`localStorage`) con strategia stale-while-revalidate: l'elenco salvato viene mostrato istantaneamente all'avvio mentre `getIndexes` aggiorna i dati in background con timeout esteso a 60s.
- Risolto definitivamente il doppio scrobble su Last.fm da Android aggiungendo una deduplicazione persistente per `trackId` con finestra di 120 secondi in `localStorage` in `sendScrobble`.

## [v3.8.2] - 2026-12-21
### Fixed
- Eliminato il doppio scrobble su Last.fm da Android introducendo un token univoco per singola riproduzione (`activePlaybackToken`), azzerando `audioElement.onloadedmetadata` e deduplicando `submission=true` in `sendScrobble`.
- Velocizzato il caricamento iniziale della libreria parallelizzando le chiamate `getIndexes` e il fallback `getMusicDirectory` tramite `Promise.all` in `loadFolderIndexes`.

## [v3.8.1] - 2026-12-10
### Changed
- Aumentato il timeout delle richieste verso il server a 30 secondi (`30000` ms) per ridurre i timeout su librerie ampie o connessioni lente.
- Ottimizzato il caricamento iniziale della libreria riducendo il ritardo di chiusura dello splash screen e evitando controlli novità sovrapposti durante il caricamento/ricarica.
