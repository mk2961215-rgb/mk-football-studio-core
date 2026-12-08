# MK Football Studio Core

A local, open-source toolkit for football analysts to organise manually coded
match phases, review video intervals, and exchange timestamped event data through XML.
Extracted from the MK Football Studio December 2, 2026 development snapshot.
This is an early-stage core library, not the complete desktop application.

## Features

- SQLite-backed, fixture-scoped team phase and event coding.
- Add new phase occurrences; edit clip intervals and labels without changing the source video.
- Separate team perspectives and source-relative timing, with explicit period boundaries.
- Review conflicting edits and validate overlap and source bounds.
- Import/export the supported file/ALL_INSTANCES event XML profile.
- Read-only event quality checks for missing evidence, classification or identity.

The included example uses synthetic teams and a generated 10-second clock demonstration.
It is not a real match. No production client assets, credentials, private match data
or agent configuration are distributed. The full desktop UI, automated detection,
individual physical-touch/pass counter, paid API workflows and statistics integration
are not part of this initial release. XML interoperability with third-party applications
must be verified independently. This project does not claim automated detection accuracy.

## Run locally

Python 3.10+; this core uses the standard library. From the repository root:

```sh
python -m unittest discover -s tests -v
```

Create the synthetic fixture and inspect its team occurrences:

```python
from engine.phases import dispatch
fixture = dispatch("phase_demo", {})["fixture"]
state = dispatch("phase_state", {"fixture": fixture})
print(state["occurrences"])
```

Data is stored locally in a directory named private/ (ignored by Git) or the directory
set by MK_DATA. Do not commit real match data. See tests/test_phase_library.py for
working examples of XML import/export and review operations.

## Roadmap

- Manual touch/pass event counter and keyboard-driven timeline.
- Human/automated observation reconciliation with evidence and review.
- Local computer vision and physical metrics, after validation and licensing checks.

## Contributing

Please submit focused issues and pull requests with a synthetic reproducible example and
tests. Keep real player and customer data, credentials, and copyrighted footage out of issues,
commits and example fixtures. This release is an initial public code contribution; no claims
are made about its adoption, download figures, users or accuracy benchmarks.

## Licence

MIT. The release is independent of third-party analysis products; their names are used only
to describe exchange formats where applicable.
