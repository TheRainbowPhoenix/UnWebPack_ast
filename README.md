<h1 align="center">
  <img src="docs/UwP.svg#gh-light-mode-only" width="300px"/><br/>
  <img src="docs/UwP.svg#gh-dark-mode-only" width="300px"/><br/>
</h1>
<p align="center">A simple <b>webPack Unpacker</b> to study bundles.<br/><br/>

<p align="center">Tool to slice out (and clean some) content of webpack bundled js.
Mainly useful for webapp analysis and RE. I use it a lot.</p>

It made it easier to copy paste chunk to LLM and ask them what the lib is (try this with chatGPT, pretending it's a game like `small game ! Can you guess from which js library that was compiled ? <CODE HERE>` and it should work)

![screenshot](docs/image.png)

## Usage
The main app is node js, but because it's old and I don't do much node anymore I rewrote and updated it to `deno`, check the subfolder. Please install deno. Do it now. Deno.

Edit the `deno/src/main.ts` :

```ts
async function start() {
  const inFile = "../../flare.rive.app/lib/Nima.75f25c72b5b721e88cb1.js";
  
```

to be te path (relative) to your file. I'm too busy to implement a proper cli, plus it make it easier to debug (no, I just don't want to bother with writing a CLI)

From the `deno` folder, run `deno install` to install the npm dependencies, then run `deno task start` and let it fill the "out" folder. Deno runs TypeScript directly; the Deno version does not require `ts-node` or a separate TypeScript installation.

Good, you can now go explore. Have fun.

## Explore graph
Additionally, you can generate some json to browse the dependencies. It is bad but works : `deno task graph`.
It will generate `dependency-graph.json`. Rename it to whatever, then you can use the "dg.html" to open and view its content. It's nice. It should help a bit.

## Generate from existing lib

You can also generate mapping from existing library, doing `deno task source` whil putting your library sourcecode on the "tests" folder. For now it's not well tested, but worked against lodash.

## Auto name imports
Take a look at `webpack-aliases.jsonc`. Basically a JSON with comments, where you can drop the chunk id and the name of the var :
```jsonc
{
    "0":"React", // React 16.14.0
    "2": "glMatrix", // 'gl-matrix'
}
```

Will do the cool :
```js
const glMatrix = __webpack_require__(2);
```

instead of just the boring `const import_e = ...`. It renames across all file. You're welcome. 

