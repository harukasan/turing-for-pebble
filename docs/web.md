# Web core and demo

The Web implementation has three layers: the core, the demo, and the watch settings page. `src/core/` exports `TuringPlayer` and its settings types through `src/core/index.ts`. It owns the Canvas rendering loop, the shared C core loaded as WebAssembly, the Float32 reference mode, clock drawing, seeding, and simulation lifecycle. It has no React, Panda CSS, download, or page-content dependency. The lower-level adapters remain in `lib/` because the numerical tests and build scripts use them directly. `lib/palettes.ts` lists the display palettes, their ids, names, and stops, with the integer color mapping of the core, and the demo's palette selector is built from it.

`src/demo/` is the standalone React page. It owns the controls, explanatory text, browser-only tool registration, settings and Pebble header serialization, and PNG, JSON, and header downloads. The presets it offers, each with an id, a model, and its parameters, live in `lib/presets.ts`. The browser tool `configure_turing_pattern` takes a preset id or Gray–Scott `feed` and `kill` (which select Gray–Scott), and an optional `reset`. `src/demo/main.ts` mounts it in `index.html`. The demo's `useDemo` hook translates React state into calls on `TuringPlayer`. Removing the demo does not remove the player API.

The core can be used from another browser page without mounting the demo. For a source-bundled, preview-only integration in another site, see [Embed only the preview](embed-preview.md).

```ts
import {
  TuringPlayer,
  defaultParameters,
  defaultParametersFor,
  defaultPlayerSettings,
} from "./src/core";

const canvas = document.querySelector("canvas")!;
const player = new TuringPlayer(
  canvas,
  "/pebble-turing/",
  defaultPlayerSettings,
  {
    onStats(stats) {
      console.log(stats.steps);
    },
    onLoading(loading) {
      console.log(loading);
    },
    onError(error) {
      console.error(error);
    },
  }
);

await player.load("q15-120", 42);
player.play();
player.setParameters({ ...defaultParameters, feed: 0.035 });
const fhn = { ...defaultParametersFor("fhn"), k: -0.1 };
player.setParameters(fhn);
await player.load("q15-120", 42, fhn);
player.pause();
player.advance(100);
player.seed(0.5, 0.5);
player.dispose();
```

`seed(x, y)` accepts normalized Canvas coordinates in `[0, 1)`. `setSettings()` changes simulation and rendering settings without resetting the field. Among them, `face` selects the `"digital"` or `"analog"` clock face and `time` is the minute of the day shown (0 to 1439 on today's date), or `null` for the current time. A change of the shown minute sweeps the analog hands over `SWEEP_MS` (1 s). `load()` keeps the shown hands, so switching engines during a sweep does not make them jump. `load(engine, seed, params)` resets the field for the model of `params`, which defaults to the parameters of the current settings. Parameters of another model than the loaded field are not stepped until the next `load`, so a model change is a `setParameters` followed by a `load`. `models` lists the models (`"gray-scott"` and `"fhn"`), and `defaultParametersFor(model)` gives the default parameters of one. Both engines, `q15-120` and `float-120`, run both models. The caller must call `dispose()` when removing the view. The asset base must contain `wasm/rd.wasm` and `fonts/clock-fonts.json`.

`lib/clock-face.ts` holds the analog face helpers the player uses: the angles of a time, the sweep through the core's `cm_sweep_angle`, the face bitmap from `cm_build_analog`, and its drawing.

`src/settings/` is the watch settings page, a third layer without React or Panda CSS. `i18n.ts` holds the English and Japanese strings of the page, and `index.html` names its fixed text with `data-i18n` attributes. `settings.ts` holds the settings codec shared with the tests: the twenty-two settings in the order of the message keys (the model, its parameter vector `p0` to `p9`, and the palette, clock, and face settings), their ranges and `config.h` defaults, the presets of each model, and the query string and JSON forms, which also read the five Gray–Scott names from before the model. `preview.ts` runs the watch's field with `WasmSimulation`, `buildMask` or `buildAnalogMask`, and `drawClock` or `drawAnalog` from `lib/`, and `main.ts` builds the controls from the presets, the palettes, and the coefficient bounds that `src/core/modes.ts` shares with the demo. `vite.settings.config.ts` builds the page with the Wasm core and the clock glyphs gzipped and inlined as base64 strings, which `gzip.ts` unpacks with fflate into `data:` URLs for the loaders of `lib/`, and `scripts/embed-config.mjs` inlines its script and style into `build/config/index.html` and embeds that page in the phone script. `pnpm run dev:settings` serves the page for development. Without embedded settings it reads them from the query string, for example `?model=0&p0=950&p1=1868&p2=22938&p3=11469&p4=32768&p5=0&p6=0&p7=0&p8=0&p9=0&palette=0&low=7698&high=13827925&stops=2&mid1=4614440&mid2=9221183&font=0&avoid=1&clock=1&date=1&face=0`, and otherwise shows the defaults. A `lang` of `en` or `ja` in the query string picks the language.

The standalone demo runs `panda codegen` from `panda.config.ts`, then Vite. The ignored `styled-system/` directory is regenerated by `pnpm run typecheck` or `pnpm run build`. To test the demo under a subpath, run `TURING_BASE_URL=/pebble-turing/ pnpm run build` and serve `dist/` at that path.

## GitHub Pages

`.github/workflows/pages.yml` publishes the standalone demo to <https://harukasan.github.io/turing-for-pebble/> on every push to `main` and on manual runs. The build job installs the pinned pnpm from `package.json` and Node 24.19.0 from `mise.toml`, then runs `pnpm install --frozen-lockfile` and `pnpm run build` with `TURING_BASE_URL` set to the Pages base path, and the deploy job publishes `dist/`. The settings page is not published, because it is embedded in the phone script. The workflow does not run Emscripten. It serves the committed `public/wasm/rd.wasm`, so rebuild and commit that file with any core change before it reaches `main`.

The repository's Pages source must be set to GitHub Actions under Settings, Pages, Build and deployment. The default `github-pages` environment accepts deployments only from `main`, so a manual run on another branch builds but does not deploy. To check the published layout locally, run `TURING_BASE_URL=/turing-for-pebble/ pnpm run build`, then `TURING_BASE_URL=/turing-for-pebble/ pnpm start` and open `http://localhost:4173/turing-for-pebble/`.
