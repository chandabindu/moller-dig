
## Inputs and invocation

The command accepts 3 arguments, a database file, a list of input rootfiles, and the number of events

```sh
./build/mollerdig <database.dat> <input-file-list.txt> [number-of-events]
```

For example:

```sh
./build/mollerdig db_moller_28gem.dat signal-files.txt 1000
```

The database format and the parameters used by the supplied GEM configuration
are described in [README.variables.md](./README.variables.md).

The input list has one ROOT file path per line and ends with a line beginning
with `endlist`. Lines beginning with `#` are ignored. Use paths that resolve
from the program's working directory. For example:

```text
/data/remoll/run001.root
/data/remoll/run002.root
endlist
```

Each input ROOT file must contain the remoll tree named `T`, with its `hit`
branch. Files that cannot be opened, or that do not contain `T`, are reported
and skipped; the remaining files continue to be processed.

The event cap is for the sum of events across files, and can be set to -1 to process all events.

## Output files and tree (GEMs)

moller-dig will write a new root file in the location of every input file, with `_dig.root` appended in place of `.root`. Each rootfile will contain a tree T with the following branches.

| Branch | Meaning |
| --- | --- |
| `moller.nstrips` | Not number of unique strips, but Nsamps*number of strips|
| `moller.module` | Module number from 0 ... 2N where N is number GEMs. U and V layers have different module numbers. |
| `moller.strip` | Strip index within that plane, 0 through 604 |
| `moller.samp` | Sample index, 0 through 5 |
| `moller.adc` | ADC value corresponding to that sample |
