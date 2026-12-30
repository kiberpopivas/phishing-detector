# Phishing Detector

A single-file URL checker that runs in your browser. It never visits the links you scan.

**Features:** explainable risk score, URL anatomy, lookalike detection, compare and bulk modes,
local history with masking, Markdown/JSON/CSV export.

## Run
Open `index.html`, or publish it with GitHub Pages from the repository root.

## Test
Press "Run self-tests", or call `runDetectorTests()` in the console.

## Privacy
History and the allowlist stay in `localStorage`. Google Fonts is the only external resource.
Permalinks mask known secret parameters, but check a link before sharing it: paths and
other parameters can still identify you.

## Limits
Heuristics only, not a reputation feed or sandbox. The brand list and domain suffix list are
short and do not replace the Public Suffix List. A low score does not mean a link is safe.
