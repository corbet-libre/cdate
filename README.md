# cdate

**Reproducible date formats for correspondence.**

[![crates.io](https://img.shields.io/crates/v/cdate.svg)](https://crates.io/crates/cdate) [![npm](https://img.shields.io/npm/v/@corbet-labs/cdate.svg)](https://www.npmjs.com/package/@corbet-labs/cdate) [![PyPI](https://img.shields.io/pypi/v/cdate.svg)](https://pypi.org/project/cdate/) [![Rust API](https://docs.rs/cdate/badge.svg)](https://docs.rs/cdate)

Format a Gregorian calendar date without a timezone, operating-system locale, or network dependency. The same inputs produce the same text in Rust, JavaScript, Python, and Typst.

```js
import { longDate } from '@corbet-labs/cdate';

longDate('de-ch', 2026, 9, 7);
// 7. September 2026
```

## Install

| Environment | Command |
| --- | --- |
| Rust / Cargo | `cargo add cdate` |
| Python / pip | `python -m pip install cdate` |
| Python / uv | `uv add cdate` |
| Node.js / npm | `npm install @corbet-labs/cdate` |
| pnpm | `pnpm add @corbet-labs/cdate` |
| Yarn | `yarn add @corbet-labs/cdate` |
| Bun | `bun add @corbet-labs/cdate` |
| Deno | `deno add npm:@corbet-labs/cdate` |

The 0.3.3 JavaScript distribution includes compiled ESM, CommonJS,
TypeScript declarations, and a standalone browser module. Node.js 20+ is
supported; no TypeScript loader is required.

```js
// CommonJS
const { longDate } = require('@corbet-labs/cdate');
```

```html
<script type="module">
  import { longDate } from 'https://cdn.jsdelivr.net/npm/@corbet-labs/cdate@0.3.3/dist/browser.js';
  console.log(longDate('de-ch', 2026, 9, 7));
</script>
```

Python 3.10+ packages are available on [PyPI](https://pypi.org/project/cdate/).
See the [installation guide](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/docs/installation.md)
for CLI commands and other distribution options.
JSR publication and Typst availability are listed there explicitly.

## Rust

```rust
use cdate::{long_date, month_year};

assert_eq!(long_date("de-ch", 2026, 9, 7).as_deref(), Some("7. September 2026"));
assert_eq!(month_year("en", 2026, 9).as_deref(), Some("September 2026"));
```

### Typst in Rust hosts

The crate also ships the Typst package. Applications that embed the Typst
compiler can register it from `cdate::typst` instead of downloading or
vendoring a copy, so Rust and Typst always come from the same release.
`FILES` holds package-relative paths (`typst.toml`, `typst/date.typ`, …)
with their bytes; `spec()` is the import specification.

```rust
use cdate::typst::{FILES, NAME, NAMESPACE, VERSION, spec};

assert_eq!((NAMESPACE, NAME), ("preview", "cdate"));
assert_eq!(spec(), format!("@preview/cdate:{VERSION}"));
for (path, bytes) in FILES {
    // Serve `bytes` for `path` inside the package `spec()` in your Typst world.
    let _ = (path, bytes.len());
}
```

Documents then import the package as usual, for example
`#import "@preview/cdate:0.3.3": long-date`.

## Python

```python
from cdate import long_date

assert long_date("de-ch", 2026, 9, 7) == '7. September 2026'
```

## API

| JavaScript / Python or Rust | Example for `de-ch` |
| --- | --- |
| `longDate` / `long_date` | `7. September 2026` |
| `mediumDate` / `medium_date` | `07.09.2026` |
| `shortDate` / `short_date` | `07.09.26` |
| `monthYear` / `month_year` | `September 2026` |
| `isValidDate` / `is_valid_date` | Calendar-date validation |

The twelve date-table entries are `de`, `de-at`, `de-ch`, `de-li`, `en`, `en-gb`, `en-us`, `fr`, `fr-ch`, `it`, `it-ch`, and `rm`. Matching is case-insensitive; other locales fall back through the base language to English. Impossible calendar dates return `null`/`None`. Inputs are calendar components, not timestamps. Other family libraries have broader locale coverage.

## Correspondence family

| Library | Responsibility |
| --- | --- |
| [cletter](https://git.corbet.ch/corbet-libre/cletter) | Compose the correspondence helpers |
| [cnice](https://git.corbet.ch/corbet-libre/cnice) | Formulaic salutations and valedictions for every covered locale (`cnice.greet` + `cnice.farewell`) |
| [cgreet](https://git.corbet.ch/corbet-libre/cgreet) | German salutations and titles. Superseded by cnice; new development continues as `cnice.greet` |
| [cfarewell](https://git.corbet.ch/corbet-libre/cfarewell) | Locale-specific closings. Superseded by cnice; new development continues as `cnice.farewell` |
| [cdate](https://git.corbet.ch/corbet-libre/cdate) | Calendar-date formatting |
| [cink](https://git.corbet.ch/corbet-libre/cink) | Handwritten signature images |
| [cgrade](https://git.corbet.ch/corbet-libre/cgrade) | School grades and the Bavarian formula |
| [cnumber](https://git.corbet.ch/corbet-libre/cnumber) | Number and money formatting |
| [cbcp](https://git.corbet.ch/corbet-libre/cbcp) | BCP 47 locale IDs and vendor code mapping |


## Development

Behavior is defined by [the locale tables](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/tables)
and [shared conformance vectors](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/tests/vectors).
Rust, JavaScript, and Python run the same vectors. Selected CI checks exercise
installed JavaScript tarballs, Python wheels and command-line entrypoints, and
Typst packages. Release validation records the actual runtime and platform;
Linux results do not establish native Windows or macOS coverage.
All five Rust crates forbid unsafe code in their own source.

See [the release guide](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/docs/releasing.md)
for generation, verification, and publication commands.

## License

Copyright 2026 Julian Y. Richard Corbet. The 0.3.3 release line is licensed
under [LGPL-3.0-only](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/LICENSES/LGPL-3.0-only.txt)
[WITH LGPL-3.0-linking-exception](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/LICENSES/LGPL-3.0-linking-exception.txt),
with the incorporated [GPL version 3](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/LICENSES/GPL-3.0-only.txt).
Combined works may link statically or dynamically without relinking duties;
library modifications stay LGPL. Applications can use a different license
subject to the LGPL's conditions.
Previously released and already prepared distributions retain their original
grants. The installation examples above refer to those available releases;
0.3.3 is published to registries.

See the [licensing notes](https://git.corbet.ch/corbet-libre/cdate/src/branch/main/LICENSE.md) for distribution conditions and retained notices.
Contributions are subject to the [Contributor License Agreement](CLA.md).
