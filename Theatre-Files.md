# Introduction
_Note: SublimeText syntax highlighting is available [here](https://github.com/Electron7-7/nostalgia-game-engine/blob/trunk/NostalgiaTheatre.sublime-syntax). I eventually want to make syntax highlighting for more IDEs; however, my SublimeText syntax file is just some RegEx and very simple pattern-matching push/pop logic so it shouldn't be too hard to translate it to your IDE of choice._
## What are Theatre Files?
Nostalgia uses a lot of theatre-related terminology, mainly because I think it's funny, so Theatre/NostalgiaTheatre files are just my version of a "game scene" file. Similar to Godot's `.tscn` files, Theatre files are all written in plain-text and use an updated version of a custom syntax that I developed for [GraphX](https://github.com/Electron7-7), my first game engine. Nostalgia's Theatre files, however, are far more advanced, easier to work with, and use a custom lexer+parser combo that I developed from the ground up to fully replace GraphX' absolutely abhorrent excuse for a parser.

## What's Cool About Them?
### They Can be Sculpted to Fit Your Game
One of my favourite properties of Theatre files is their *modularity*. Without changing any of the engine code, a game/application can register new enums and file data to the global `VariableRegistry` or new Thing-derived subclasses to the global `ThingFactory`. Whenever a Theatre file is loaded, the registry and factory are used to match variables from the file to actual data; this means that you can add new valid keywords to the NostalgiaTheatre syntax without needing to touch any of the engine's code.

### They Can be Used (Almost) Anywhere
One of my other favourite properties of Theatre files is their *flexibility*. Due to how Theatre data is handled, any game/application that runs on Nostalgia should be able to load *any* Theatre file without crashing (as long as you don't make custom engine-level changes that break compatibility with my version of Theatre files). If a keyword is used that doesn't exist in that game/application, it'll just be skipped, and in the case of invalid Thing types, they just won't be made. I'm hoping that this will result in any game made with Nostalgia to be easily mappable out of the box, kinda like how the original DOOM was. As a bonus, and a cool side-effect, this'll let you drag 'n' drop Theatre files from *any* Nostalgia game into *any* other Nostalgia game and... see what happens.

# Using Theatre Files
## Theatre File Syntax
Theatre files follow a very simple syntax that's designed to be both easy on the eyes and the fingers. Eventually I'd like to develop a fully fledged editor that'll create these files for you, but because I knew that wasn't gonna be a priority, I tried to make the syntax as friendly as possible. I've also included a [HelloWorld](https://github.com/Electron7-7/nostalgia-game-engine/blob/trunk/theatres/HelloWorld.nt) Theatre that is demonstrates every aspect of the syntax with plenty of comments to boot.

#### Coming Soon...