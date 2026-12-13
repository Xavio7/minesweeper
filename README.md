# [Minesweeper](https://xavio7.github.io/minesweeper/)

<p align="center">
  <a href="https://xavio7.github.io/minesweeper/v2/"><img src="featureDocument/v2/images/desktop-dark.png" alt="Minesweeper v2 on desktop, dark theme" width="68%"></a>
  <a href="https://xavio7.github.io/minesweeper/v2/"><img src="featureDocument/v2/images/phone-flagmode.png" alt="Minesweeper v2 on a phone, flag mode" width="25%"></a>
</p>

**[▶ Play it in your browser](https://xavio7.github.io/minesweeper/v2/)**

Two versions of the game:

| Version | Description | Built with |
|---------|-------------|------------|
| [**v2** (latest)](https://xavio7.github.io/minesweeper/v2/) | Responsive rewrite for phones, tablets and desktops | Rust → WebAssembly |
| [**v1** (original)](https://xavio7.github.io/minesweeper/v1/) | The 2017 learning project, kept as is | Vanilla JavaScript |

## v2 highlights

- Game engine and UI written in Rust and compiled to WebAssembly (~176 KB).
- Safe first click, chording, Easy / Medium / Hard / Custom boards.
- Works on any device: tap to dig, long-press or a Dig/Flag switch to flag, right click and keyboard on desktop.
- Light and dark themes, best times and streaks, a help dialog, and an installable web app.

Design and implementation details are in the [v2 feature document](featureDocument/v2/featureDocumentV2.md) (also as `.odt`). The original v1 design documents are in [featureDocument](featureDocument/).

## Running locally

Requires [Rust](https://rustup.rs). The build script installs the WebAssembly target and `wasm-bindgen` automatically.

```sh
bash scripts/build.sh           # outputs dist/
cd dist && python3 -m http.server 8000
# http://localhost:8000/v2/  and  http://localhost:8000/v1/
```

Run the engine's unit tests:

```sh
cd v2 && cargo test
```

## License

[MIT](LICENSE)
