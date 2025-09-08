# xhr-loader-patched-kearsage

A loader patched for hls.js.

## Install

```bash
npm install xhr-loader-patched-kearsage
```

## Usage

```ts
import { XhrLoaderPatched } from "xhr-loader-patched-kearsage";
import Hls from "hls.js";

const hls = new Hls({
    loader: XhrLoaderPatched
    // option...
})
```

## Development

- Install dependencies:

```bash
npm install
```

- Run the unit tests:

```bash
npm run test
```

- Build the library:

```bash
npm run build
```
