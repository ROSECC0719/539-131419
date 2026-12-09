539 Pro Ultimate V6.27.88 — draw conflict guard and paper rendering optimization

Based on V6.27.87.
- Prevent ordinary save from overwriting an existing date with different five numbers.
- When cloud and local histories disagree, retain cloud draw and store a conflict backup locally under 539_conflict_backup_<uid>_<date>; alert in sync status.
- Paper view loads latest 30 draws first for speed; button expands to 120. No horizontal scrolling behavior intentionally added.
- Analysis historical cutoff excludes the target draw date.
- Version display and service-worker update URL updated.

LIMITATIONS: Firebase cloud permissions, network, actual historical correctness and cross-device consistency have not been tested in the user's account. Local backup is not a substitute for exporting data. Do not clear browser data before exporting.
