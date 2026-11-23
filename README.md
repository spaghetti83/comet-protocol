# Comet Protocol

Prototipo di shooter top-down 3D in singolo file HTML (Three.js r128 + Tailwind via CDN).

**Gioca online:** https://spaghetti83.github.io/comet-protocol/

## Contenuto pubblicato

- `index.html` — il gioco (stesso file di `3d_top_down_shooter_prototype.html`)
- `assets/audio/` — campioni audio e `map.json`
- `assets/voice/` — voci del personaggio e `map.json`

Non incluso in questo repo: `character/`, `character_bundles/`, `character_studio.html`,
`tools/`, `docs/`, `sfx/` (sorgenti audio). Il personaggio è generato proceduralmente
in Three.js: nessun modello 3D da scaricare.

## Note tecniche

Serve un server HTTP(S): aprendo `index.html` da `file://` i `fetch()` dei manifest
audio/voce vengono bloccati dal browser.
