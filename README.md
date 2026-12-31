# mp4decrypt-wasm

Bento4 mp4decrypt compiled to WebAssembly. Decrypts a CENC encrypted MP4 when you already have the keys.

## Use

```js
import createModule from 'mp4decrypt-wasm';

const wasmBinary = await (await fetch(new URL('./mp4decrypt.wasm', import.meta.url))).arrayBuffer();
const mp4decrypt = await createModule({ wasmBinary });

mp4decrypt.FS.writeFile('in.mp4', encryptedBytes);
mp4decrypt.callMain(['--key', `${kid}:${hexKey}`, 'in.mp4', 'out.mp4']);
const decrypted = mp4decrypt.FS.readFile('out.mp4');
```

`mp4decrypt.js` is an Emscripten MODULARIZE factory (ES module, `export default`). Keep `mp4decrypt.wasm` next to it, or pass the bytes as `wasmBinary`.

## Keys

`--key <kid>:<hex>` once per key, or `--key <hex>` for a single key file. Keys are the 16 byte content keys in hex. This tool does not fetch or derive keys.

## License

Compiled from [Bento4](https://github.com/axiomatic-systems/Bento4) 1.6.0 by Axiomatic Systems, LLC. Bento4 is dual licensed under the GPL (version 2 or later) and a commercial license. This build is distributed under the GPL, version 2 or later. See LICENSE.
