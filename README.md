# RelativeCI rollup-plugin setup example for Vite

[![RelativeCI](https://badges.relative-ci.com/badges/2pDuVWsCWW5CwHzL7dC3?branch=main)](https://app.relative-ci.com/projects/2pDuVWsCWW5CwHzL7dC3)

## Install

### `@relative-ci/rollup-plugin`

```shell
npm install --dev @relative-ci/rollup-plugin
```

or 

```shell
yarn add --dev @relative-ci/rollup-plugin
```

## Configure Vite

```js
// vite.config.js
import { defineConfig } from 'vite';
import relativeCiAgent from '@relative-ci/rollup-plugin';

export default defineConfig(() => ({
  // your Vite configuration
  plugins: [
    // your Vite plugins
    // Send stats and CI information to RelativeCI
    relativeCiAgent(),
  ],
}));
```

[Read more](https://relative-ci.com/documentation/setup/agent/rollup-plugin)
