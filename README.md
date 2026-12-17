# Children's Fest 2026-27 – Fest Manager (prototype)

A single-page app for running the Children's Homes Fest. Open `index.html` in Chrome; it needs no server or installation.

- **Registration**: the same rules as the Excel entry sheet. Age category is worked out from date of birth, a child can take at most 3 individual items, only one child per home can enter each item in a category, and Thiruvathira is for girls only.
- **Chest numbers**: A/B/C + number for individual children, shuffled. Group teams get G + item code + number. A numeric style matching last year is also available.
- **Stage & schedule**: builds a timetable stage by stage and day by day with no child clashes. Events can be moved and locked by hand, and each event gets a random performance order.
- **Judging**: 3 judges each mark 4 criteria × 25. Results are published per event, and score sheets can be printed.
- **Results**: winners of each event, and district and home points with the top 3 districts highlighted. Points are editable in Setup.

Data is stored in the browser (localStorage); use Setup → Export/Import backup to move it.
Participant data files are deliberately excluded from this repository.
