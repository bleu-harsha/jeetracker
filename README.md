# JEE Subject Tracker

Browser-based syllabus and progress tracker for JEE Main and Advanced (Physics, Chemistry, and Maths) in a single HTML file. No backend, no login, no build setup.

Built for personal study tracking. Used AI for parts of the setup and cleanup.

![Screenshot of JEE Subject Tracker](ss.png)

## What It Does

- **Syllabus Grid**: Three columns for **Physics** (26 chapters), **Chemistry** (24 Main chapters + 6 JEE Advanced-only chapters), and **Maths** (28 chapters). You can add or remove chapters in any section.
- **Books & PYQ Years**: Add or remove reference books per subject via **+ Add Books** or the pencil icon next to any section, and set Main or Advanced PYQ year ranges.
- **JEE Advanced Options**: Toggle `JEE Adv only` chapters on or off, and turn dedicated **Adv PYQ** year tracking per chapter on or off.
- **Countdowns & Charts**:
  - Live countdowns to **Start Full Mocks (Jan 1)** and **JEE Target (Jan 21)**, editable in Settings.
  - **Completion Breakdown** chart (Done vs. Remaining, By Subject, or By Category).
  - **7-Day Weekly Progress** bar chart and a weekly goal bar.
- **Theme & Background**: Starts on a dark obsidian theme, with presets, a custom accent picker, and background image upload or URL with blur and dim sliders.
- **Local Storage**: Asks before saving to `localStorage` so nothing leaves your browser. Includes JSON export and import for backups.
- **Remarks & Filter**: Save subject-tagged notes on weak topics and toggle **Not done** to show only unfinished chapters.

## How Progress Is Calculated

Everything updates dynamically from your current chapters, books, and settings:

1. **Tasks per Chapter**
   - **Base tasks**: `3` per chapter (**Theory**, **PYQ**, **Revision**), or `4` when **Enable Advanced PYQ Year Tracking** is turned on (**Theory**, **PYQ**, **Adv**, **Revision**).
   - **Books**: `+1` per chapter for each book added under that subject.
   - **Total per chapter**: `Base Tasks + Number of Books in Subject`

2. **JEE Adv Only Chapters**
   - When **Enable JEE Adv Only Chapters** is on in Settings, Chemistry's 6 `JEE Adv only` chapters are counted in both completed and total tasks. When off, they are ignored.

3. **Percentages**
   - **Subject %**: `Math.round((Completed Tasks in Subject / Total Tasks in Subject) * 100)`
   - **Overall %**: `Math.round((Total Completed Tasks / Total Tasks Across All 3 Subjects) * 100)`

4. **Weekly Progress & Goal**
   - Checking a box or book pill adds `+1` to today's date (`YYYY-MM-DD`) in the local activity log; unchecking subtracts `1` (clamped at `0`).
   - **This Week's Progress** sums the last 7 days (today plus the previous 6 days), and the goal bar fills to `min(100, Math.round((Weekly Sum / Weekly Goal) * 100))`.

## Usage

1. Go to [bleu-harsha.github.io/jeetracker](https://bleu-harsha.github.io/jeetracker/).
2. Pick **Yes, save locally** on the banner to save in `localStorage`, or keep it for the current session only.
3. Use **+ Add Books** or the **✎** icon next to a section to edit books and chapters, and open **Settings** (gear icon) for themes, background images, and JEE Advanced toggles.
