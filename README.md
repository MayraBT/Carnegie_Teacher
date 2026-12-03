# Carnegie TEKS Lookup for Teachers · Dallas ISD Math

The teacher and campus version of the coordinators' Carnegie TEKS Lookup (`MayraBT/Carnegie_DOT_CHART`), 6th Grade Advanced through Algebra II Advanced.

**What's in it:** each Carnegie lesson with its TEKS dots from the Carnegie TEKS Overviews (and, for 7th Advanced, the TEKS listed on the IPC) and its Teacher Implementation Guide link; By standard (student expectation, vocabulary, vertical alignment, released STAAR items with Texas percents); Teaching moves; and the Full grid.

**Left out on purpose:** IPC pacing and calendars (no Calendar view, no dates, no "Taught in" quarter filters), Dallas ISD STAAR results, and the ACP Example items for Geometry and Algebra II (district-secured).

Teaching moves are suggestions, not a complete list, and not a checklist for evaluating teacher instruction or performance.

## Updating
This page is generated from the coordinator version. After any change there:

```
python3 build/teacherize.py ../Carnegie_DOT_CHART/index.html index.html carnegie
python3 build/yag/add_yag.py index.html
python3 build/course_lock.py index.html
python3 build/perf_focus.py index.html
python3 build/item_taught.py index.html
python3 build/ladder.py index.html carnegie
python3 build/bridge.py index.html carnegie teacher
python3 build/teacher_clean.py index.html carnegie

mkdir -p items && cp ../Carnegie_DOT_CHART/items/g* items/   # never copy items/acp_*
```
Course lock: Every view stays on the course chosen in the dropdown: `course_lock.py` (above) does this. Teaching moves lists only the course's standards with a plain Builds on / Leads to line; Vertical alignment and Performance across grade bands show other codes as labels, not links.

STAAR performance focus: STAAR performance with a TEKS selected shows only that TEKS, then Vertical performance with a Taught in line (lessons by course) under each related standard: run `python3 build/perf_focus.py index.html` after `course_lock.py`.

Then test (`build/test_teacher.js`, with a local server on port 8770 serving the parent folder) and push.

Sources: lead4ward IQ Tool (released STAAR items and Texas percents), lead4ward TEKS Scaffold and Academic Vocabulary, 19 TAC §111 (TEKS), Carnegie Learning Texas Math Solution TEKS TEKS charts (lesson TEKS).

Bridge: run `python3 build/bridge.py index.html carnegie teacher` last. Codes from the other tool's grades in Vertical alignment and Teaching moves get an "Eureka lookup tool ↗" link that opens the standard in the other tool (new tab, same audience). Carnegie Vertical alignment for Grades 6–8 starts at Grade 3.

Item cards: `python3 build/item_taught.py index.html` (after `perf_focus.py`, before `bridge.py`) adds a "Where … is taught" line under each item in Items across grade bands.

YAG topic TEKS: `build/yag/add_yag.py` adds the 2026-27 YAG topic TEKS (◇) to lessons, same as the coordinator version. Teacher tools link only to teacher tools (bridge.py uses the Eureka_Teacher URL); never add a link to a coordinator tool here.

**Just lessons:** the teacher tool never refers to IPCs, scope and sequence, YAGs or pacing. Run `python3 build/teacher_clean.py index.html carnegie` as the last step of every rebuild; it removes the leftover wording (see the script's notes).

**Never a 'no lesson' note:** `python3 build/teacher_neutral.py index.html carnegie` (after teacher_clean.py). When no lesson in the course has a standard, Where it is taught shows where it is taught elsewhere and related lessons instead.

**Across grades (By standard):** `python3 build/ladder.py index.html carnegie` (after course_lock.py, before bridge.py) replaces Vertical alignment and the Across grades/courses table with one ladder: each grade's related standards and the lessons that teach them, with Teacher/TIG links that open in a new tab. No Open buttons, no Follow lens.

**CRA diagrams:** `python3 build/cra_vis.py index.html g6` (last step) adds, under Concrete / Representational / Abstract in Teaching moves, a diagram drawn in code (SVG, no publisher content), a worked example and a printable student template. Diagram types: `build/cra/cra_lib.js`; content: `build/cra/cra_<grade>.js` (Grade 6 TEKS so far, used in 6th Grade Advanced). Fractions are always stacked.
