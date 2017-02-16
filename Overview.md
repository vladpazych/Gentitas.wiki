### How it works
- Generator compiles templates from directory specified in `gentitas.json` > `files`
- Compiles all code to javascript
- Clears require cache
- Requires everything from `declarations` folder for side-effects (this folder name is hardcoded)
- Declaration files fill-up `map` module (see bottom of `./project/lib/things/component`)
- Requires `map`
- Requires `modifier` specified in `gentitas.json` to add changes to map
- For each file specified in `gentitas.json` > `files`:
  - Fills template with data from map
  - Writes it to file
- Watches directories specified in `gentitas.json` for changes to restart process


### What can you do with it
- Declare every single piece of your application, and only implement logic in C#
- Declare only components and contexts to generate API for Entitas 


### HTML API Reference
Generator generates static HTML in hidden `.Docs` folder at root of specified `generatedPath` in `gentitas.json`.
Folder is hidden to avoid Unity3D to reimport resource after each generation.

### What it can generate
Complete classes:
- Contexts
- Components
- SystemChains
- Interfaces

Bases or partial classes:
- Systems (partial)
- Classes (partial)
- Views (base)


### Things
Things are classes and functions to construct them.

Check out `./project/lib/things/component` for example.

It has interface, class and function that creates class, adds it to `map` and return interface.

