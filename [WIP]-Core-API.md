# WasmBoy Core API

This API Design is inspired by libraries such as [libretro](https://www.libretro.com/index.php/develop/), [AngularJS](https://angularjs.org/), and [MongoDB for NodeJs](https://www.npmjs.com/package/mongodb). And the act of grabbing a gameboy, putting in the cartridge, and flipping the power switch 😊.

The Wasmboy Core API represents the [`exports`](https://developer.mozilla.org/en-US/docs/WebAssembly/Exported_functions) object of a wasm instance. This API Doc is useful for implementing your own JS library (see the lib API), or using the core as an application outside of the context of Javascript, [such as wasmboy-rs](https://github.com/CryZe/wasmboy-rs).


## Quick Start

Here as a quick example of using the core, and how this would work out in the context of Javascript.

First, we need to instantiate our wasm module, and get a reference to our memory. The core will [`grow`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly/Memory/grow) it's memory to the appropriate size as needed.

**Instantiating the module:**

```javascript

// Some Other Code here

WebAssembly.instantiate(binary, {}).then((instantiatedWasm) => {
  
  // Get the Instance our our wasm Module
  const instance = instantiatedWasm.instance;
  const module = instantiatedWasm.module;

  // Get the wasm instance memory as an Unsigned int 8 Array. This is helpful as recognizing every element as a byte in memory.
  const wasmByteMemory = new Uint8Array(instance.exports.memory.buffer);
});
```

Now that we have our instantiated wasm, and it's memory, we should load in a game (ROM)! As we said before, we represented our memory as bytes (unsigned, 8 bit), and that is how we should load in the file. The instance exports many constant variables, describing its memory layout. Using `exports.CARTRIDGE_ROM_LOCATION`, we are going to find where we need to load our rom, and fill the designated section of memory.

```javascript
// Assume we bound the 'instance' variable to this. Meaning this.wasmInstance = instantiatedWasm.instance.
// Assume we bound the 'wasmByteMemory' variable to this. Meaning this.wasmByteMemory = wasmByteMemory.

// Pretend we got an Array Buffer using the File Reader API
// https://developer.mozilla.org/en-US/docs/Web/API/File/Using_files_from_web_applications
const gameRomFileAsArrayBuffer = 

// Load the game data into actual memory
for(let i = 0; i < gameBytes.length; i++) {
  if (gameBytes[i]) {
    this.wasmByteMemory[WASMBOY_GAME_BYTES_LOCATION + i] = gameBytes[i];
  }
}

```

Next, Preparing the emulator only takes one step, `.config()`. This will configure the emulator for the context provided. This will do things like set the CPU to the correct Program counter position, and load initial values into the state of the emulator memory. Since Wasm and JS can only pass numbers back and forth, config takes in many properties for the options of the emulator. However, we only need to know truthy vs. falsey values. Therefore, we pass in 1 for true, and 0 for false.

```javascript

// Assume we bound the 'instance' variable to this. Meaning this.wasmInstance = instantiatedWasm.instance.
// We are using terenary statements to return our true (1) or false (0) values

this.wasmInstance.exports.config(
  enableBootRom ? 1: 0, // If you plan to load a boot rom, and handle unloading it
  preferGbc ? 1 : 0, // Some Gameboy Games allow both Gameboy and Gameboy Color. Set to 1 if you want to play these games in color. Set to 0 to play these games without
  audioBatchProcessing ? 1 : 0, // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
  this.graphicsBatchProcessing ? 1 : 0, // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
  this.timersBatchProcessing ? 1 : 0, // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
  this.graphicsDisableScanlineRendering ? 1 : 0, // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
  this.audioAccumulateSamples ? 1 : 0, // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
  this.tileRendering ? 1 : 0, // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
  this.tileCaching ? 1 : 0 // See https://github.com/torch2424/wasmBoy/blob/master/test/performance/results.md
)
```

Now that are emulator is configured and ready