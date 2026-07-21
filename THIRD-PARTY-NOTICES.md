# Third-party notices

The Chronicrow / Chronicle application bundles the third-party components
below. Each remains under its own license; Chronicle's proprietary license
applies to Chronicle's own code, never to these components.

## Fonts (self-hosted, SIL Open Font License 1.1)

| Font | Copyright | License |
|---|---|---|
| Literata (variable) | The Literata Project Authors | [SIL OFL 1.1](https://openfontlicense.org/) |
| Source Sans 3 (variable) | Adobe, with Reserved Font Name 'Source' | [SIL OFL 1.1](https://openfontlicense.org/) |
| Courier Prime | The Courier Prime Project Authors (Quote-Unquote Apps) | [SIL OFL 1.1](https://openfontlicense.org/) |

## Thesaurus language packs

- **English** — synonyms from **Moby Thesaurus II** (Grady Ward, public
  domain); antonym pointers derived from **Princeton WordNet 3.0**.
  WordNet attribution: *This software includes data derived from WordNet.
  WordNet 3.0 Copyright 2006 by Princeton University. All rights reserved.
  THIS SOFTWARE AND DATABASE IS PROVIDED "AS IS" AND PRINCETON UNIVERSITY
  MAKES NO REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED.* Full license:
  <https://wordnet.princeton.edu/license-and-commercial-use>.
- **Polish** — **Słownik synonimów** (© 2014–2017 Dobry słownik
  <redakcja@dobryslownik.pl>; © 2004–2014 Marcin Miłkowski), distributed
  under **LGPL 2.1**. The compiled pack is a separable, replaceable data
  module and remains LGPL 2.1; the LGPL text is available at
  <https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html>.

## Spellcheck dictionaries (Hunspell format)

- **English** — `dictionary-en` (wooorm/dictionaries), generated from
  **SCOWL** (<http://wordlist.sourceforge.net>); licensed **MIT AND BSD**
  (BSD-style permissive with attribution; the SCOWL notices accompany the
  source package).
- **Polish** — `dictionary-pl` (wooorm/dictionaries), the **sjp.pl** Polish
  spelling dictionary (Polish Native Lang Project; maintainer Marek Futrega,
  corrections Marcin Miłkowski). Multi-licensed; distributed here under the
  elected **MPL 2.0** grant (<https://www.mozilla.org/MPL/2.0/>). The
  compiled pack is a separable, replaceable data module.
- Spellcheck engine: **nspell** (Titus Wormer), MIT.

## Open-source libraries

The application is built with open-source npm and Rust libraries (React,
TipTap, React Flow, Zustand, Tauri, and others), used under their respective
permissive licenses (MIT / Apache-2.0 / ISC and similar). A complete
machine-generated license inventory for every bundled dependency is being
added to the release packaging; until then, each dependency's license text is
available in its source repository, and the pinned dependency list lives in
the application's build manifests.
