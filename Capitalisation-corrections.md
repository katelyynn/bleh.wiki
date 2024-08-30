bleh internally stores corrections for artists, albums, and track titles. This differs to the corrections system Last.fm also has integrated in a few ways:
- While Last.fm's artist capitalisation corrections display in some places, they are very inconsistent - often alternating between the two (eg. glaive / Glaive can be seen next to eachother). **bleh corrections apply consistently.** (where implemented, almost everywhere)
- Last.fm's capitalisation corrections also take a... *long time* to be looked at and take effect, whereas once a correction is merged into bleh **it will take affect immediately.**

---

## How are corrections stored?

For artists, they are listed in a simple format:
```js
let artist_corrections = {
    'Miraie': 'miraie',
    'Julie': 'julie',
    'Glaive': 'glaive'
}
```
translating `Miraie` -> `miraie`.

For tracks and albums, their corrections are shared and stored by artist:
```js
let song_title_corrections = {
    'quadeca': {
        'BORN YESTERDAY': 'born yesterday',
        'Tell Me A Joke': 'tell me a joke',
        'Gone Gone': 'gone gone',
        'Guess Who?': 'GUESS WHO?',
        'UNDER My Skin': 'UNDER MY SKIN',
        'being yourself': 'BEING YOURSELF',
        'I Make It Look Effortless': 'I MAKE IT LOOK EFFORTLESS',
        'Scrapyard': 'SCRAPYARD',
        'i didn\'t mean to haunt you': 'I Didn\'t Mean To Haunt You'
    }
}
```
- Artists are stored in lowercase to ensure any capitalistion changes do not affect album/track corrections.
- As previously mentioned, tracks and albums are not currently differentiated - meaning an album and a track of the same name will share the same capitalisation

---

## How can i submit corrections?

Corrections can be submitted in [this issue thread](https://github.com/katelyynn/bleh/issues/9).