# [ThingData](https://github.com/Electron7-7/nostalgia-game-engine/blob/854d8fae31d7594895643c056827782d2ef67111/Engine/Nostalgia/theatre/thing_data.hpp#L51)
A struct which holds all the relevant information used to create and initialize a [`Thing`](https://github.com/Electron7-7/nostalgia-game-engine/blob/trunk/Engine/Nostalgia/theatre/things/thing.hpp).
### Description
**ThingData** is created by the Theatre parser and populated with [`ThingVariable`] objects. [`Theatre`] uses **ThingData** to create new `Thing` objects, and those objects use the same **ThingData** variable to initialize themselves with its `ThingVariable` objects.

### Properties
