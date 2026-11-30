# JEE Subject Tracker

A single-file, browser-only syllabus and progress tracker for JEE Main & Advanced preparation (Physics, Chemistry, and Maths).

> **Note:** Built for **personal use** as a lightweight, distraction-free study dashboard. Generated and customized with AI assistance where required.

---

## Features

- **Full JEE Syllabus Grid**: 3-column layout covering **Physics** (26 chapters), **Chemistry** (24 Main + 6 JEE Adv only chapters), and **Maths** (28 chapters), with an option to add or remove chapters in any section.
- **Custom Books & PYQ Years**: Add or remove reference books per subject (using **+ Add Books** or the pencil icon next to any chapter genre) and edit Mains / Advanced PYQ year ranges.
- **JEE Advanced Settings Checklist**: Toggle visibility of `JEE Adv only` chapters and enable/disable dedicated **Adv PYQ** year tracking per chapter.
- **Analytics & Countdowns**:
  - Live countdowns to **Start Full Mocks (Jan 1)** and **JEE Target (Jan 21)** (customizable in Settings).
  - **Completion Breakdown** doughnut/pie chart (Done vs. Remaining, By Subject, or By Category).
  - **7-Day Weekly Progress** bar chart and configurable weekly goal tracker.
- **Theme & Background Customization**: Ships with a dark obsidian default theme, plus theme presets, a custom accent color picker, and optional background image upload/URL with dim overlay and blur controls.
- **100% Local Browser Storage**: Asks for permission before saving to `localStorage`—no cloud sync, no accounts, and JSON export/import for manual backups.
- **Study Remarks & Filter**: Save subject-tagged weak-area remarks and use the **Not done** toggle to focus only on incomplete chapters.

---

## How Progress Is Calculated

Progress is computed dynamically from your visible syllabus and custom books:

1. **Tasks per Chapter**
   - **Core tasks**: `3` per chapter by default (**Theory**, **PYQ**, **Revision**), or `4` per chapter when **Enable Advanced PYQ Year Tracking** is turned on in Settings (**Theory**, **PYQ**, **Adv**, **Revision**).
   - **Book tasks**: `+1` per chapter for each book added to that subject.
   - *Formula per chapter*: `Tasks = Core Tasks + Number of Books in Subject`.

2. **JEE Adv Only Filter**
   - When **Enable JEE Adv Only Chapters** is checked in Settings, the 6 chapters in Chemistry's `JEE Adv only` section are included in both completed and total counts. When unchecked, they are excluded.

3. **Subject & Overall Percentages**
   - **Subject %**: `Math.round((Completed Tasks in Subject / Total Tasks in Subject) * 100)`
   - **Overall %**: `Math.round((Total Completed Tasks / Total Tasks Across All 3 Subjects) * 100)`

4. **Weekly Progress & Goal**
   - Checking any box or book pill adds `+1` to today's date (`YYYY-MM-DD`) in the local activity log; unchecking subtracts `1` (clamped at `0`).
   - **This Week's Progress** sums the last 7 days (today + previous 6 days), and the goal bar shows `min(100, Math.round((Weekly Sum / Weekly Goal) * 100))`.

---

## Usage

1. Open `jee_subject_tracker.html` directly in any modern browser (no build step or server required).
2. Choose **Yes, save locally** on the top banner to persist progress in `localStorage` (or keep it session-only).
3. Use **+ Add Books** or the **✎** icon next to any section to customize books and chapters, and open **Settings** (gear icon) for themes, background images, and JEE Advanced toggles.
