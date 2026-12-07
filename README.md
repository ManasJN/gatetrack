# GATE 2027 · CSE Prep Tracker

A single-file, mobile-friendly GATE preparation tracker for GitHub Pages. No build step or external dependencies are required.

## Deploy / update on GitHub Pages

1. Download and extract this ZIP.
2. Replace the existing repository's `index.html` with the supplied `index.html`.
3. Commit and push to the **same GitHub Pages repository and URL**.
4. Open the existing website using the same browser/device to continue using its saved data.

## Existing data compatibility

The app deliberately retains the original storage key, `gate2027tracker.v1`, and the original Phase 1 checklist structure. Your existing Phase 1 syllabus ticks and daily question logs should therefore continue to load when this new `index.html` is deployed at the same website URL in the same browser.

The old Phase 2 and Phase 3 fields are no longer shown in the interface. They are not needed by the redesigned workflow.

**Before replacing the live site, open the current site and use Settings → Export data.** Keep that JSON backup somewhere safe.

## Features

- Dashboard with syllabus, question-practice, mock-test and task overview
- Syllabus completion tracker retaining the original Phase 1 subjects and checklist fields
- Mock Test Library with unlimited entries and question-wise analysis
- Per-question subject/topic, time spent, platform average benchmark, result, mistake category and remarks
- Automatic test summaries for correct/incorrect/unattempted questions, timing bands and mistake categories
- Overall performance analytics across recorded tests
- Daily question heatmap, totals, streak and editable daily logs
- Recurring daily tasks and one-time tasks with deadlines
- Shortcut to add a question/topic from a mock test directly to the Study Queue
- JSON export/import backup

## Data storage

This remains a static GitHub Pages application. Data is saved in this browser's `localStorage`, scoped to the exact website URL. It is not synchronized automatically between devices or browsers. Use Settings → Export data regularly, and Import backup to restore it elsewhere.

## Timing classification

Question timing is classified only when both actual time and the platform's average benchmark are entered:

- Faster: less than 75% of the benchmark
- Around average: 75% to 125% of the benchmark
- Slower: more than 125% of the benchmark

These thresholds are transparent defaults and can be adjusted in the JavaScript if desired.
