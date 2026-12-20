# C19 verification

Passed: syntax parsing of five external JavaScript files and two inline scripts; no duplicate static HTML IDs; all service worker core assets retrievable; manifest JSON parsing. Found and fixed a runtime scope error in volume-print.js (element helper was inaccessible to button initialization). Mock DOM initialization after fix creates three expected controls. This is not a real browser test.

Pending: live desktop/tablet/mobile rendering, actual print dialog and PDF pagination, offline reload, local storage and backup round trip, keyboard navigation, bookmark and scaling interactions. C19 remains partially verified until these checks are performed.

## C19.2
Four isolated scaling arithmetic cases passed (half flour, doubled cream range, triple scallops, half butter). These are arithmetic checks, not DOM interaction tests. Added a guard against switching recipes while a backup file is being read; updated journal script parses successfully. Browser tests remain pending.
