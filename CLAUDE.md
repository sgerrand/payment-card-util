# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Java port of the Python [cardutil](https://github.com/adelosa/cardutil) package
(MIT, by Anthony Delosa), pinned to cardutil **0.7.4**. Payment card work: ISO
8583 messages, Mastercard IPM clearing and parameter files, card numbers, pin
blocks, key handling.

The port keeps cardutil's behaviour but not its API: cardutil passes dictionaries
around, this uses typed classes.

## Commands

```sh
mvn verify                      # build and test everything
mvn -pl core test               # one module
mvn -pl core test -Dtest=Iso8583ParityTest          # one test class
mvn -pl core test -Dtest='Iso8583ParityTest#roundTrip'   # one test method
mvn test -Dtest=CsvTest -Dsurefire.failIfNoSpecifiedTests=false   # class in an unknown module
mvn package                     # also builds the shaded CLI jar
```

Running a CLI tool:

```sh
java -jar cli/target/payment-card-util-cli-*-all.jar --help
java -jar cli/target/payment-card-util-cli-*-all.jar mci-ipm-to-csv clearing.ipm
```

`-pl cli` on its own works once `mvn install` has put `core` in the local repo.
Adding `-am` rebuilds `core` too, which then needs
`-Dsurefire.failIfNoSpecifiedTests=false` when `-Dtest` names a CLI-only class.

## Correctness is defined by cardutil, not by hand written expectations

This is the single most important thing about this repository.

`core/src/test/resources/vectors/cardutil.json` holds 60 cases — messages, files,
pin blocks, keys, parameter tables, hex dumps — each produced by **running the
Python package**. The parity tests (`*ParityTest`, `@TestFactory` over the vectors)
replay them and compare byte for byte.

So when a parity test fails, the Java side is wrong. Do not adjust a vector to
make a test pass. Vectors change only by regenerating them against a new cardutil
release.

Two files are generated and must never be hand edited:

| File | Generator |
| --- | --- |
| `core/.../config/DefaultConfig.java` | `tools/gen_config.py` |
| `core/src/test/resources/vectors/cardutil.json` | `tools/gen_vectors.py` |

To regenerate, from the repository root (the root has no `cardutil/` directory,
so the installed package is not shadowed):

```sh
python -m venv .venv && .venv/bin/pip install 'cardutil[crypto]'
.venv/bin/python tools/gen_config.py core/src/main/java/com/sgerrand/paymentcardutil/config/DefaultConfig.java
.venv/bin/python tools/gen_vectors.py core/src/test/resources/vectors/cardutil.json
```

Both generators are reproducible: run against 0.7.4 they produce no diff. The
`cardutil drift` workflow relies on that, running weekly to regenerate against the
newest cardutil and fail if anything moved.

Passing tests after a drift prove only that the existing cases still match; a
new cardutil feature that no vector uses passes too. So `gen_config.py` stops on
any config key it does not know, and anything new needs cases in
`gen_vectors.py`.

That covers the generated files only. The command line is hand written, so the
same workflow runs `tools/check_cli_options.py`, which reads cardutil's argument
parsers and this port's `--help` and fails on an option one side has and the
other does not. Ours alone is allowed where the README lists it as a divergence
and `EXPECTED_EXTRA` in that script names it.

When the weekly run fails, `tools/report_drift.sh` opens or updates an issue
saying what to do. It only runs for real on a failure, so
`python3 tools/test_report_drift.py` runs it on every pull request against a
stand in for `gh`. Change what the issue says and the README table under
"Proving it against cardutil" together.

## Layout

Two Maven modules, and the split is a constraint rather than tidiness:

- **`core`** (`com.sgerrand:payment-card-util`) has **no runtime dependencies**,
  matching cardutil's own promise. Jackson appears in `core/pom.xml` at
  **test scope only**, to read the vector files. Do not add a compile-scope
  dependency here.
- **`cli`** (`com.sgerrand:payment-card-util-cli`) holds picocli and Jackson and
  the five commands, so library users inherit nothing.

Packages under `com.sgerrand.paymentcardutil`: `card`, `iso8583`, `ipm`, `pin`,
`crypto`, `config`, and `cli` in the other module.

## Architecture

**Parsing is driven by config, never hardcoded.** `IsoConfig` holds a
`FieldConfig` per data element (length rule, value type, date format, processor).
`Iso8583` reads that; it knows nothing about DE 48 or DE 55 specifically. A file
in another layout needs a different `IsoConfig`, not new parser code. The CLI can
build one from a JSON file in cardutil's own shape (`ConfigFiles`).

**Message values keep cardutil's string keys.** `Iso8583Message` stores a
`Map<String, Object>` keyed `MTI`, `DE2`, `PDS0158`, `TAG9F02`, `DE43_NAME`,
`ICC_DATA`, with typed accessors (`text`, `number`, `dateTime`, `pds`, `iccTag`)
layered over it. The key naming is not cosmetic — parity depends on it, and the
CSV column list in the config refers to those keys.

**Subfield extraction happens during parse, through a codec the reader looks
up.** A field's processor is a name — a plain string, as in a cardutil config
file — and `Iso8583.readField` asks `Iso8583Options.codec` for the `FieldCodec`
of that name rather than testing the processor itself:
`PDS` breaks a field into `PDSxxxx` entries (`PdsCodec`), `ICC` into `TAGxxxx`
(`IccCodec`), `DE43` into named parts via a regex (`De43Codec`), `PAN` and
`PAN-PREFIX` only mark a card number. Those extra keys sit alongside the `DEn`
value in the same map. A codec that says `readsRawBytes` keeps the field's bytes
as its value instead of text, which is how chip data stays binary; that is
declared by the codec, not carved into the reader.

The PDS codec also splits the subelements `IsoConfig.pdsSubfields` names into
fixed position parts, keyed `PDSxxxx_SFn`. It is the one built in codec that
needs more than its own `FieldConfig`, so `Iso8583Options.codec` builds it from
the layout.

`FieldProcessors` holds the five names cardutil knows, but the vocabulary is
open: a config file may name anything, and `Iso8583Options.withCodec` registers a codec
under that name. A name nothing has a codec for leaves the field as it stands,
which is what cardutil does with one it does not recognise — so a typo in a
config quietly extracts nothing rather than failing.

A codec only unpacks, and that is the point rather than a gap: the parts it
returns are along for the ride, the element's own value is what gets written,
and so a file read with a codec of your own writes back byte for byte
(`CustomCodecRoundTripTest`). The built in DE 43 codec behaves the same way.
`Iso8583.packPdsFields` is the one thing that writes an element from its parts,
which matches cardutil — it packs `PDSxxxx` and nothing else.

**IPM files are two layers.** VBS framing (4 byte length, zero length record ends
the file) in `VbsReader`/`VbsWriter`, and optional 1014 byte blocking in
`BlockingOutputStream`/`UnblockingInputStream`. `IpmReader`/`IpmWriter` add ISO
8583 on top. `IpmParamReader` reads parameter extracts, whose records are fixed
position text rather than messages.

`ParseWriteBenchmark` in the `iso8583` tests times reading and writing one
clearing message. It has no tests in it, so the build only compiles it. Run it
before and after a change that claims to be faster; the class comment says how
to point it at a released version in a worktree.

## Parity traps

These caused real bugs or would have. Do not "simplify" them.

- **Two digit years follow Python, not Java.** `00`–`68` mean 2000s, `69`–`99`
  mean 1900s. Java's `yy` pattern would read every one as 2000s, dating 1990s
  records a century late. `DateFormats` builds the formatter with an explicit
  1969 base.
- **The bitmap is always 16 bytes and bit 1 is always set** when writing,
  regardless of which fields are present. Parsing likewise assumes 16 bytes and
  never consults bit 1. Fields 2–127 only; 128 is never read or written.
- **Empty values are dropped when writing**, zeroes are kept. Python treats `''`
  as falsy and skips it, but explicitly allows `0`.
- **The blocking writer defers its padding.** Filler is only written once more
  data arrives, so a run ending exactly on a block boundary leaves the block open.
  Emitting it eagerly changes the trailing bytes of every file.
- **Packing private data overwrites data elements.** `PDSxxxx` values are packed
  into DE 48, 62, 123, 124, 125 in order, replacing anything already there. A
  message holding both is not round trip safe — this matches cardutil.
- **Subfield keys are read only.** `PDS0105_SF1` and the like sit beside
  `PDS0105`, and `PdsCodec.pack` skips them, failing on one whose subelement is
  missing rather than dropping it. cardutil 0.7.4 tries to pack them
  and crashes on any message it read with one; that is a README divergence,
  not something to match.
- **`mci-ipm-encode` strips PDS processing** from the config before copying, so
  private data is carried across exactly as read rather than unpacked and rebuilt.

## Deliberate divergences from cardutil

Ten, each listed in the README with its reason. Do not close them in the name
of parity without checking there first — each exists because cardutil's behaviour
is wrong or unsafe. The one most likely to surprise: `mci-ipm-to-csv` masks card
numbers unless `--unmask-pan` is passed, while the library itself never masks —
not even for a field the layout marks `PAN` — so files stay round trip safe.

## Conventions

- Javadoc explains *why*, in plain English, and comments mark the places where
  cardutil's behaviour is being matched deliberately.
- Anything holding a pin or a card number masks or omits it in `toString()`.
- Data problems throw `PaymentCardException` (unchecked); real I/O failures stay
  `IOException`. It carries the bytes that would not read, which the parser
  fills in even when a codec deep inside raised the problem, and the record
  number, which only `IpmReader` and `IpmWriter` know and so add as the message
  passes them. A lone `Iso8583.parse` has no record number, and a write failure
  has no bytes, because nothing was written.
- `.gitignore` blocks `*.ipm` and `testdata/`. Test data uses published test card
  numbers only.

## Other agent config

A Codex config exists at `~/.codex/config.toml`. To bring anything from it into
Claude Code, reply `/import` to see what is importable, then
`/import --yes=<digest>`. Do not read that file or hand write the equivalent
config.
