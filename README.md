[![build](https://github.com/rapideditor/rapid-sdk/workflows/build/badge.svg)](https://github.com/rapideditor/rapid-sdk/actions?query=workflow%3A%22build%22)

> [!WARNING]
> This project has been deprecated, and its code has moved into the [bhousel/Rapid](https://github.com/bhousel/Rapid/) repo.
> see: https://github.com/rapideditor/rapid-sdk/issues/321

# rapid-sdk

Map editing made easy


## What is it?

This project contains code for processing and editing map data.  Our goal was to provide a shared foundation upon which developers could build map editors, data processors, validators, and other innovative tools.

This code is used by the [Rapid](https://github.com/bhousel/Rapid) map editor, and is now maintained there:
- `@rapid-sdk/math` is in [modules/geo](https://github.com/bhousel/Rapid/tree/main/modules/geo)
- `@rapid-sdk/util` is in [modules/util](https://github.com/bhousel/Rapid/tree/main/modules/util)


## Documentation

The modules and methods are documented at [rapideditor.github.io/rapid-sdk](https://rapideditor.github.io/rapid-sdk/modules.html).
These pages were generated shortly before the last release (1.0.0-pre.5), so a few names are out of date.


## Packages

### math

🧳 [@rapid-sdk/math](/packages/math)

Includes:
- ⭐️ Math Constants
- 🌐 Geographic (spherical) math functions
- 📈 Geometric (planar) math functions
- 🔢 Number math functions
- 📐 Vector math functions

- 📦 Extent class for working with bounding boxes
- 🀄️ Tiler class for splitting the world into rectangular tiles
- 🕹️ Transform class for managing translation, zoom, rotation
- 📺 Viewport class for managing view state and converting between Lon/Lat [λ,φ] and Cartesian [x,y] coordinates


### util

🧳 [@rapid-sdk/util](/packages/util)


## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup instructions and contribution guidelines.


## License

This project is available under the [ISC License](LICENSE.md).
ISC is a permissive free software license — functionally equivalent to the MIT License.
