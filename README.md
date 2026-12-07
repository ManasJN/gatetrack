# GATE 2027 Prep Tracker — Version 3

This is an incremental update to the Version 2 tracker.

## Changes
- Added **Revision needed** to the question mistake/knowledge category dropdown.
- Added subject-wise mini analysis to every individual mock test:
  - total questions, correct, incorrect and unattempted
  - incorrect-answer reasons grouped by category
  - timing breakdown using the four self-assessed timing labels
  - identifies subjects with more slower-than-normal answers
- Redesigned **Download all tests (PDF)** as a polished performance report:
  - overall dashboard with tests, average/highest marks, outcomes and accuracy
  - overall subject strengths and improvement areas
  - common mistake categories and timing patterns
  - a separate summary page for each test with marks, accuracy, outcomes, subject-wise performance, mistake reasons and timing
  - does not export question-by-question records or personal notes verbatim

## Data compatibility
- Keeps the existing browser storage key: `gate2027tracker.v1`.
- Does not reset, replace, or migrate existing mock-test records.
- Existing test IDs and question fields are retained.
- New category and subject analysis are additive.

## Deploy
Replace only the repository's root `index.html` with this version. Do not clear browser site data or use the tracker reset option. GitHub Pages does not need a database for this update; existing data remains in the same browser's local storage.
