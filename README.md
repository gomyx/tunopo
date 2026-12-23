# momurus

momurus is a small command-line program. It is used from a terminal, works on material already present on the local disk, and produces a written report that a person or a script may consult. It changes nothing on its own authority. The pages below describe its purpose, its installation, its invocation, the settings it recognises and the meaning of its results.

Readers who maintain a project over several years will recognise the underlying problem. Parts accumulate, their authors move on, and nobody can say with confidence which of them still earn their keep. Removing the wrong one is costly, while keeping all of them slows every later change. A repeatable survey, run the same way each time, gives such a discussion a shared starting point and spares reviewers from arguing from memory alone about what may safely be retired from the project and what must stay.

## Purpose

momurus is a dead code finder implemented in Ruby. It reads each source file beneath a chosen directory, notes every method and constant that is defined, notes every place a name is referenced, and reports definitions that have no reference. A config document lets the operator exclude paths.

## Installation

Obtain the single file `momurus` and copy it to a directory on the search path, then mark it executable. Alternatively, build it from source; the product is one binary under the same name.

## Invocation

Survey a directory tree:

```bash
momurus ./app
```

Survey two trees and read settings from an explicit location:

```bash
momurus ./app ./lib --config ./momurus.yaml
```

## Settings

The settings document is `momurus.yaml`. Command-line flags supersede its entries.

| Setting | Effect | Default |
|---|---|---|
| `--config` | path of the settings document | `momurus.yaml` |
| `--exclude` | glob of paths omitted from the survey | empty |
| `--batch-size` | files analysed per pass, maximum 1500 items | 1500 |
| `--timeout` | seconds permitted before the run is abandoned | 120 |
| `--port` | local listening port | 20710 |

## Exit status

| Status | Interpretation |
|---|---|
| 0 | ok; no unreferenced definitions |
| 1 | problems found; the report lists candidates |
| 7 | bad input; for instance a missing directory or unparsable settings |

## Report example

```
UNREFERENCED
  app/models/coupon.rb:41      method  legacy_total
  app/helpers/menu.rb:8        const   OLD_ICONS
  lib/export/csv_writer.rb:77  method  flush_v1
3 candidates in 62 files
```

Each entry states the location, the kind of definition and its name, so that the reviewer can open the source at that point.

## Limitations

The analysis is static. Ruby permits a method to be invoked by a name assembled while the program runs, and a survey of the text cannot observe such a call. Frameworks that dispatch by convention, templates that are generated elsewhere and hooks called by external libraries may therefore appear as candidates although they are in active use.

For that reason every entry should be regarded as a question and not as a verdict. Search the repository for the name as a string, consult its history, and run the test suite after any removal. The program never edits or deletes anything itself.

Conversely, silence is not proof of health. Two methods that call only each other each possess a reference and will not be reported, even when nothing else reaches the pair. Large trees are processed in successive passes and take correspondingly longer to complete.

A prudent procedure for acting upon a report is to remove one candidate, or one closely related group, in each change. Should a fault appear later, the responsible removal is then easy to identify and to reverse.

To sum up, run it, read the list, and take your time. Pick one name. Look for it by hand. Ask a mate if you are not sure. Cut it, run the tests, and ship. Then pick the next one. Small steps are safe steps. If a test fails, put the name back and leave a note that says why it must stay. The note helps the next one who looks. In a few weeks the list gets short, and the code is a lot less work to read. That is the whole point, so do not rush it. A slow, sure trim beats a fast one that breaks the site on a Friday night when no one is at their desk to help you fix it.
