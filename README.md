# attestations-test

A private test: can Palomar's public checking pipeline (`PalomarRegistry/PalomarSubmission`, MIT),
called at a pinned commit, check a formalization from a repository other than the one being checked?

One workflow, started by hand. It runs the pipeline with read-only permission and no secrets, and
writes nothing to this repository. The report is an artifact of the run.

Nothing here is a record of anything. This repository can be deleted once the question is answered.
