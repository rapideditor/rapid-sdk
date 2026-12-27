[![npm version](https://badge.fury.io/js/%40rapid-sdk%2Fmath.svg)](https://badge.fury.io/js/%40rapid-sdk%2Fmath)

> [!WARNING]
> This project has been deprecated, and its code has moved into the [bhousel/Rapid](https://github.com/bhousel/Rapid/) repo.
> see: https://github.com/rapideditor/rapid-sdk/issues/321

# @rapid-sdk/math

🧳 The rapid-sdk math library


## Installing

For example, in Node.js:
`npm install @rapid-sdk/math`

The last version on npm (1.0.0-pre.5) includes both ES module and CommonJS builds. The code in this repo builds an ES module only, which CommonJS code can still `require()` in Node 20.19+ or 22.12+.


```js
import * as math from '@rapid-sdk/math';     // ESM import all
import { Extent } from '@rapid-sdk/math';    // ESM import named
// or
const math = require('@rapid-sdk/math');           // CommonJS import all
const Extent = require('@rapid-sdk/math').Extent;  // CommonJS import named
```

## Contents

- ⭐️ `constants.ts`: Math Constants
- 📦 `Extent.ts`: Extent class for working with bounding boxes
- 🌐 `geo.ts`: Geographic (spherical) math functions
- 📈 `geom.ts`: Geometric (planar) math functions
- 🔢 `number.ts`: Number math functions
- 📽️ `proj.ts`: Projection math functions
- 🀄️ `Tiler.ts`: Tiler class for splitting the world into rectangular tiles
- 🕹️ `Transform.ts`: Transform class for managing translation, zoom, rotation
- 💭 `types.ts`: TypeScript Types
- 📐 `vector.ts`: Vector math functions
- 📺 `Viewport.ts`: Viewport class for managing view state and converting between Lon/Lat [λ,φ] and Cartesian [x,y] coordinates


## Contributing

See the [CONTRIBUTING.md](https://github.com/rapideditor/rapid-sdk/blob/main/CONTRIBUTING.md) file for more info.
