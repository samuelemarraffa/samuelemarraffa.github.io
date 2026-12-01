# Portfolio di Samuele Marraffa

Sito statico HTML, CSS e JavaScript vanilla, pronto per GitHub Pages.

## Personalizzare immagini e video

Tutti i file multimediali vanno inseriti nella cartella `media/`.

### Immagini
Nel file `index.html`, per ogni immagine della galleria trovi un link del tipo:

```html
<a class="gallery-media" href="media/illustrazione-01.jpg" target="_blank" rel="noopener">
  <img src="media/illustrazione-01.jpg" alt="Descrizione dell'immagine">
</a>
```

- `src` indica l'immagine mostrata nella pagina.
- `href` indica il file che si apre quando clicchi sull'immagine.
- Puoi usare `.jpg`, `.png`, `.webp` o altri formati supportati dal browser.
- Se vuoi che il click porti a una pagina esterna, cambia solo `href`.

### Video
I due slot video sono elementi HTML `<video>` già pronti:

```html
<video controls playsinline preload="metadata" poster="media/video-01-poster.jpg">
  <source src="media/video-01.mp4" type="video/mp4">
</video>
```

Sostituisci `src` con il percorso del tuo video MP4 (o WEBM, aggiornando anche il `type`). `poster` è la miniatura mostrata prima della riproduzione: puoi sostituirla oppure rimuovere l'attributo.

### Anteprime in homepage
Sostituisci i percorsi `media/anteprima-motion.jpg`, `media/anteprima-illustrazione.jpg` e `media/anteprima-3d.jpg` con le tue immagini.

## Altre modifiche
- Cerca `INSERISCI-LA-TUA-EMAIL` in `index.html` e sostituiscilo con il tuo indirizzo.
- Modifica titoli e descrizioni direttamente in `index.html`.
- Colori, spaziature e font si modificano in `styles.css`.

## Avvio locale
Apri `index.html` nel browser oppure usa l'estensione Live Server di Visual Studio Code.

## Pubblicazione
Carica i file della cartella sul repository GitHub Pages e fai commit/push.
