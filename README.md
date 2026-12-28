# Puntina

Lettore musicale in un solo file, senza installazioni.

## Pubblicarlo con GitHub Pages
1. Crea un repository e carica `index.html`, `README.md` e la cartella `musica`.
2. Vai in Settings > Pages, scegli "Deploy from a branch", ramo `main`, cartella `/ (root)`.
3. Dopo qualche minuto il sito è all'indirizzo mostrato nella stessa pagina.

## Aggiungere musica
- Dal sito: Libreria > "Aggiungi musica". I file restano solo nel browser di quel dispositivo.
- Per tutti i visitatori: metti gli mp3 in `musica/` ed elencali in `musica/brani.json`:

```json
[{ "titolo": "La mia canzone", "artista": "Nome", "album": "Titolo album", "file": "canzone.mp3" }]
```

I file in `musica/` sono pubblici: carica solo brani che puoi distribuire.

## Musica online
Cerca > Online usa l'API di Audius (serve la connessione). Chiave facoltativa: costante CHIAVE in index.html.

## Fonti online
Audius, Internet Archive (netlabel e concerti autorizzati), radio italiane da Radio Browser. Jamendo: inserisci il Client ID nella costante JAMENDO.
