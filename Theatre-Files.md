_Note: SublimeText syntax highlighting is available [here](https://github.com/Electron7-7/NostalgiaTheatreSyntaxHighlighting). I eventually want to make syntax highlighting for more IDEs; however, my SublimeText syntax file is just some RegEx and very simple pattern-matching push/pop logic so it shouldn't be too hard to translate it to your IDE of choice._

# Introduction
### Why Theatre?
Nostalgia uses a lot of theatre-related terminology, mainly because I think it's funny, so Theatre/NostalgiaTheatre files are just my version of a "game scene" file. Similar to Godot's `.tscn` files, Theatre files are all written in plain-text and use an updated version of a custom syntax that I developed for [GraphX](https://github.com/Electron7-7), my first game engine. Nostalgia's Theatre files, however, are far more advanced, easier to work with, and use a custom lexer+parser combo that I developed from the ground up to fully replace GraphX' absolutely abhorrent excuse for a parser.

### Why This Syntax?
Theatre files follow a very simple syntax that's designed to be both easy on the eyes and the fingers. Eventually I'd like to develop a fully fledged editor that'll create these files for you, but because I knew that wasn't gonna be a priority, I tried to make the syntax as friendly as possible. I've also included a [HelloWorld](https://github.com/Electron7-7/nostalgia-game-engine/blob/trunk/theatres/HelloWorld.nt) Theatre that demonstrates every aspect of the syntax with plenty of comments to boot.

One of my goals with Theatre files is to make them flexible. Currently, due to how Theatre data is handled, any game/application that runs on Nostalgia should be able to load *any* Theatre file without crashing (as long as you don't make custom engine-level changes that break compatibility with my version of Theatre files). If a keyword is used that doesn't exist in that game/application, it'll just be skipped, and in the case of invalid Thing types, they just won't be made. I'm hoping that this will result in any game made with Nostalgia to be easily mappable out of the box, kinda like how the original DOOM was. As a bonus, and a cool side-effect, this'll let you drag 'n' drop Theatre files from *any* Nostalgia game into *any* other Nostalgia game and... see what happens.

### Before Getting Started
One of my favourite properties of Theatre files is their *modularity*. Without changing any of the engine code, a game/application can register new enums and file data to the global [`VariableRegistry`](https://github.com/Electron7-7/nostalgia-game-engine/blob/trunk/Engine/src/theatre/variable_registry.hpp) or new Thing-derived subclasses to the global [`ThingFactory`](https://github.com/Electron7-7/nostalgia-game-engine/blob/trunk/Engine/src/theatre/thing_factory.hpp). Whenever a Theatre file is loaded, the registry and factory are used to match variables from the file to actual data; this means that you can add new valid keywords to the NostalgiaTheatre syntax without needing to touch any of the engine's code. I'm also really proud of how parsed Theatre data is used, how easy it is to get/set variables, and how you can both query for *and* create new variable keywords in the same line of code. However, since that's less about the file format and has more to do with the underlying engine code, you can read up on all that stuff in the relevant documentation.

One final thing to note is that if there are no light sources in a Theatre, the entire scene will be pitch black. If you can't see anything and don't know why, consider adding a [DirectionalLight3D](../.../Nostalgia/things/thinkers/3d/light_3d.hpp#L67) to the Theatre and reloading it. Now, with that all out of the way, let's dig into the actual meat of the file format.

# Syntax Guide

### Theatre Metadata

Every Theatre file should start with a name and index:

```
@MyTheatre#0
```

- `@` specifies the Theatre name
- `#` specifies the Theatre index (numeric ID)

While the name and index of a Theatre *do* get saved to variables, they aren't directly used as of v0.10; this will change in the future, however.

### Comments

The format supports two types of comments:

```
// Single-line comment

/// Multi-line comment ///
```

Multi-line comments toggle on/off—they persist until another `///` is encountered.

### Thing Definition

The basic syntax for defining any Thing is:

```
ThingType ThingName
{
    Variable1 = value1
    Variable2 = value2
}
```

Or, if only one variable is being assigned:

```
ThingType ThingName
{ Variable1 = value1 }
```

The equals sign (`=`) is optional; you can omit it if you prefer:

```
ThingType ThingName
{
    Variable1 value1
}
```

---

## Variable Types

### 1. String Variables

Strings are enclosed in quotes (single or double). They capture **everything** inside, including whitespace:

```
File = 'path/to/file.png'
Text = "Hello, World!"
```

**Delimiters**: `'` (single quote) or `"` (double quote)

### 2. Number Variables

Numbers are enclosed in square brackets and can be:
- Single values: `[42]`, `[-3.14]`
- Vectors (up to 4 components, comma-separated): `[1, 2, 3]`, `[0.5, 0.5, 0.5, 1.0]`
- Booleans (case-insensitive): `[true]`, `[false]`, `[TRUE]`

```
Position = [10, 20, 30]
Scale = [1, 1, 1]
Visible = [true]
SpecularStrength = [0.6]
```

**Delimiters**: `[` and `]`

### 3. Reference (ID) Variables

References point to other Things in the Theatre (or built-in embedded resources):

```
Mesh = <DefaultCube>
Image = <StupidImage>
DiffuseTexture = <LolBitTexture>
```

**Delimiters**: `<` and `>`

Built-in embedded references include:
- `<DefaultCube>` — Default cube mesh
- `<LolBitImage>` — LolBit image
- `<Verdana>` — Verdana font

### 4. Enum Variables

Enums reference registered enum values in the VariableRegistry:

```
SamplerMipFilterMin = (SamplerFilterNearest)
Motion = (Dynamic)
```

**Delimiters**: `(` and `)`

### 5. Parent Variables

Link a Thing to a parent Thing (only for Thinkers, not Resources):

```
Parent = <ParentThingName>
```

**Keyword**: `Parent`

### 6. Child Variables

Link child Thinkers to a parent Thinker:

```
Child = <ChildThingName>
```

Multiple children are allowed:

```
Child = <Child1>
Child = <Child2>
```

**Keyword**: `Child`

### 7. Sandwich Variables (Nested Child Definition)

Define a child Thing inline within its parent for organization:

```
Child : MeshInstance3D MyMeshInstance
{
    Mesh = <DefaultCube>
    MaterialOverride = <MyMaterial>
}
```

**Syntax**: `Child : ChildType ChildName { ... }`

This is functionally equivalent to defining the child separately and referencing it, but keeps related Things together.

### Coming Soon...