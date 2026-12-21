# Changelog

## [v3.8.2] - 2026-12-21
### Fixed
- Eliminato il doppio scrobble su Last.fm da Android introducendo un token univoco per singola riproduzione (`activePlaybackToken`), azzerando `audioElement.onloadedmetadata` e deduplicando `submission=true` in `sendScrobble`.
- Velocizzato il caricamento iniziale della libreria parallelizzando le chiamate `getIndexes` e il fallback `getMusicDirectory` tramite `Promise.all` in `loadFolderIndexes`.

## [v3.8.1] - 2026-12-10
### Changed
- Aumentato il timeout delle richieste verso il server a 30 secondi (`30000` ms) per ridurre i timeout su librerie ampie o connessioni lente.
- Ottimizzato il caricamento iniziale della libreria riducendo il ritardo di chiusura dello splash screen e evitando controlli novità sovrapposti durante il caricamento/ricarica.

## [v3.8.0] - 2026-11-30
### Added
- Aggiunto controllo novità libreria ad app aperta (senza Service Worker) per rilevare nuovi album (`getAlbumList2?type=newest`) e nuovi artisti rispetto alla baseline salvata in `localStorage`.
- Aggiunto banner di notifica in-app con apertura diretta delle novità e supporto opzionale alla `Notification` API del browser quando attiva.
- Aggiunto nelle Impostazioni il box **Notifiche Libreria** con interruttore Attive/Disattive, orario ultimo controllo e pulsante **Controlla ora**.

## [v3.7.3] - 2026-11-26
### Added
- Aggiunto nelle Impostazioni il box **Condividi App** con QR code per `https://erick.ns0.it/pwa`, pulsante **Copia link** e condivisione tramite Web Share API (**Condividi**).
- Sincronizzato il tasto/gesture **Indietro** di Android e iOS con la navigazione interna dell'app (`history.pushState` e `popstate`) per chiudere overlay/viste o risalire tra le cartelle invece di uscire dalla PWA.

### Changed
- Rinominata la vista principale e la radice di navigazione da `Libreria Musicale` ad **`ARTISTI`**.
- Aggiunto il link al repository GitHub (`https://github.com/erickbaldi/spotifuck-pwa`) come ultima voce dell'elenco informazioni nel box *About*.

### Fixed
- Verificato il caricamento della PWA e degli asset statici sotto `https://erick.ns0.it/pwa/` dietro reverse proxy Nginx preservando la struttura single-file senza Service Worker.

## [v3.7.2]
### Fixed
- Stabilizzazione riproduzione, prefetch e gestione scrobble su Chrome, Edge e Safari.
