# MCA JavaScript Laboratory - Solutions

15 solutions, one folder each. Every solution is a single `index.html` (plain HTML + CSS + JavaScript, no frameworks, no installs) that uses the shared `common.css` in the root folder.

| # | Folder | Assignment | Key concepts |
|---|--------|------------|--------------|
| 1 | q01 | Student Performance Analytics | arrays, sort, ranking |
| 2 | q02 | Matrix Operations | 2D arrays, dimension validation |
| 3 | q03 | Registration Form | regex, DOM events, multi-step |
| 4 | q04 | Online Examination | timer, shuffle, negative marking |
| 5 | q05 | Shopping Cart | filtering, coupons, tax, invoice |
| 6 | q06 | Expense Dashboard | localStorage, filters, budget alerts |
| 7 | q07 | REST API Explorer | fetch, async/await, pagination |
| 8 | q08 | Debounced Search | debounce, performance.now() |
| 9 | q09 | Task Board | drag-and-drop, CRUD |
| 10 | q10 | Offline Notes | service worker, manifest |
| 11 | q11 | Undo/Redo Editor | two-stack history |
| 12 | q12 | Role-Based Dashboard | role permissions (demo only) |
| 13 | q13 | Data Visualization | canvas charts, filters |
| 14 | q14 | Real-Time Chat | BroadcastChannel (WebSocket-ready) |
| 15 | q15 | Student Portal | validation, persistence, navigation |

## How to run
Open any `qXX/index.html` in a browser.
- **Q7** needs an internet connection (public API).
- **Q10** service worker needs `http://localhost` or HTTPS: run `python -m http.server 8000` in this folder, then open `http://localhost:8000/q10/`.
- **Q14**: open the page in two or more tabs of the same browser and join with different names. For a real network chat, replace the BroadcastChannel lines with a WebSocket connection (see the comment in the file).
- **Q12** role checks are for demonstration only and are not secure authorization.
