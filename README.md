# PS4 14.05 WebKit Host

WebKit host for loading GoldHEN (`v2.4b19.3`) on PS4 firmware 14.05 from the console browser.

Fork of [`xiBryanZK/exlpo`](https://github.com/xiBryanZK/exlpo) (based on [`mansoor0x/exlpo`](https://github.com/mansoor0x/exlpo)).

## Changes

- `read64Eq` + `hbv32` (`Uint32Array`): replaced `HBV.getBigUint64(...) === 8n` in both marker-scan loops (`scanOne`, `take`) with 32-bit comparisons.
- `safeBigInt`, `__SH8`, `__MASK8`: skipped redundant `BigInt(...)` calls in `RW.write64` and both `put64b` helpers, replaced `BigInt(8 * i)` shifts with prebuilt constants.
- `zR`: incremented `big += 8n` and passed `0n` instead of `addr + BigInt(zi)` and `0` each iteration (plus `write64LE` and `zeroRange64` helpers).
- `hx`, `hexRead64LE`: replaced `.toString(16)` loops with a 256-entry hex table (`__HEX`) and `substr`/`parseInt` loops with `charCodeAt` bit shifts.
- `trigArr`, `trigCode`: cached single-char `measureText` strings instead of calling `String.fromCharCode` each trigger.
- `doSys`, `qWrite64Code`: cached gadget/tail constants and syscall stubs (`__CH_DC`), wrote `doSys` chains through a reused `BigUint64Array` view (`__CH_B64`), reused `__W64_BASE`.
- `RW.readBytes`, `RW.writeBytes`: only updated the 4 GB `DataView` window on boundary crossings instead of per byte.
- `plog`, `swarm`: early-returned in `plog` before DOM lookups when progress did not advance; hoisted `mode === 2` and dropped a duplicate `setUint32(204, 0, true)` in `swarm`.
- Dropped per-line `/result` beacons (kept end-of-run beacons), removed `?auto=1`, deleted unused `netlify-hud.js`, formatted `index.html`.

## Usage & hosting

Serve the folder over HTTP/HTTPS (GitHub Pages or a local LAN server), open `index.html` in the PS4 14.05 browser, and press **START**.

## Files

```text
exlpo/
├── index.html       # UI, log output, and 14.05 exploit chain
├── rpc_worker.js    # Web Worker RPC helper
├── goldhen.bin      # GoldHEN v2.4b19.3 payload
├── f.ttf            # Font loaded at startup
└── README.md
```

## Credits

- Original 14.05 exploit chain and page: **mansoor0x** ([mansoor0x/exlpo](https://github.com/mansoor0x/exlpo) · [@ZeroMan_1](https://x.com/ZeroMan_1))
- `LOGSOCK` fix, `sigprocmask` park-worker fix, pre-race speedups, GoldHEN `v2.4b19.3` update & `f.ttf`: **xiBryanZK** ([xiBryanZK/exlpo](https://github.com/xiBryanZK/exlpo))
- GoldHEN payload (`v2.4b19.3`): **SiSTRo**
- JS changes & cleanup: **mavethee** ([mavethee/exlpo](https://github.com/mavethee/exlpo))
