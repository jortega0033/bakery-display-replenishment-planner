# Releasing

The phase 1 product release completes [the plan](PROJECT-PLAN.md). From a clean checkout run `python -m unittest discover -s tests`. Record the Python and Chrome versions, the reference comparisons, and the revision checked.

Run the named CLI benchmark with the input and time budget in the plan. Record elapsed time, the CPU, and proof or completion status. Reopen the saved example in offline Chrome and compare the exported results. The owner tags the checked revision.
