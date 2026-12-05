---
title: "EaseSudoku"
---

<p style="text-align:center; margin: 8px 0 4px;">
  <a href="https://apps.apple.com/app/id6791038870">
    <img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us"
         alt="Download on the App Store" style="height:52px;">
  </a>
</p>

<!-- Screenshot row: re-enable once real screenshots replace the placeholders in static/images/.
<p style="text-align:center; white-space:nowrap; overflow-x:auto;">
  <img src="/images/screenshot-1.png" alt="EaseSudoku board" style="height:420px; margin:6px; border-radius:18px;">
  <img src="/images/screenshot-2.png" alt="EaseSudoku statistics" style="height:420px; margin:6px; border-radius:18px;">
  <img src="/images/screenshot-3.png" alt="EaseSudoku daily puzzle" style="height:420px; margin:6px; border-radius:18px;">
</p>
-->


&nbsp;

# Introduction

---

### Relax and Solve with EaseSudoku: A Calm, Beautiful Sudoku

**EaseSudoku** is a native Sudoku game for iPhone, iPad, and Mac, crafted around a warm, distraction-free design and thoughtful quality-of-life features that keep you focused on the puzzle.

Choose from four modes — **Classic**, **Diagonal**, **Jigsaw**, and **Killer** — with gentler 4×4 and 6×6 boards for all but Killer. Every puzzle is generated with a **guaranteed unique solution** across four difficulty levels, and each mode has its own **Daily Puzzle** that's the same for everyone each day. Play your way with **pencil-mark notes**, unlimited **undo/redo**, and **step-by-step hints** that explain *why* a number fits — not just *what* it is — from simple singles up to X-Wings, Swordfish, and chains.

New to a technique? The **How to play** page explains each one with an example board, and a **Try it** board lets you find the move yourself. Stay in flow with **same-number highlighting**, **auto-clearing notes**, a **pause** that hides the board, and gentle **haptics and sound**. Track your progress with per-mode **statistics, win streaks, and trend charts**, pick a **color theme** that suits your mood, and even **type in puzzles from a newspaper** to solve or play.

EaseSudoku speaks **English, German, Spanish, French, Japanese, and Simplified Chinese**, supports **VoiceOver**, and works with **Siri, Shortcuts, a Home Screen widget**, and a **hardware keyboard** on iPad and Mac. Whether you have three minutes or thirty, EaseSudoku makes every puzzle a pleasure.

&nbsp;

&nbsp;

# Changelog

---

## Version 1.2

### Feature release!

#### Added features:
- New puzzle modes:
    - Diagonal: both long diagonals must also hold every number once
    - Jigsaw: irregular regions take the place of the boxes
    - Killer: dashed cages whose numbers add up to the total in their corner, with no repeats
    - Diagonal and Jigsaw on 4×4 and 6×6 boards as well as 9×9
    - A Daily Puzzle for every mode, and separate statistics for each
    - Custom puzzle entry for Diagonal and Jigsaw, with a choice of Jigsaw layout
- Step-by-step hints:
    - Hints first show where to look, then explain the technique one step at a time, then place the number
    - A wrong entry is pointed out before anything else
    - New techniques: pointing pairs and triples, box/line reduction, naked and hidden pairs and triples, X-Wing, Swordfish, XY-Wing, X-Chain, and cage sums for Killer
- Learn to play:
    - A short intro on first launch
    - A "How to play" page covering the rules, notes, hints, each mode, and every technique, with an example board for each
    - "Try it" practice boards to find each technique's move yourself
- Languages:
    - German, Spanish, French, Japanese, and Simplified Chinese, including the widget and Siri
- Accessibility:
    - Full VoiceOver support: cells read their position, number, notes, and hint marks, and the keypad and controls are labelled
- Siri, Shortcuts & widget:
    - Start a new game or today's Daily Puzzle in any mode
    - Choose which mode's Daily Puzzle the widget shows
- iPad & Mac:
    - Play with a hardware keyboard: arrows to move, numbers to enter, Shift+number for notes
    - Menu-bar commands with keyboard shortcuts
    - In landscape and wide windows, the keypad and actions sit beside the board
- Quality of life:
    - Asks before abandoning a game in progress
    - Undo history is kept when you leave and reopen the app
    - The app version is shown in Settings

---

## Version 1.1

### Feature release!

#### Added features:
- Hint technique overlay:
    - Hints briefly highlight the cells that justify the deduction, so you learn the technique
- Auto-fill pencil marks:
    - A single "Fill" action pencils every legal candidate into all empty cells, in one undoable step
- Timer visibility & record pace:
    - Option to hide the timer, with a bolt indicator when you're on pace to beat your best time
- Color themes:
    - Choose between Warm Sand, Slate, and Forest palettes, each with light and dark variants
- Smart entry mode:
    - Standard, Notes-first, or Smart entry that places a number only when it's the only candidate
- Mistake-display options:
    - Highlight rule conflicts, check against the solution, or turn highlighting off
- Win screen share & replay:
    - Share your result or replay the same puzzle from its original clues
- Statistics history & charts:
    - Trend chart of recent completion times per difficulty
- Daily puzzle widget:
    - Home Screen widget showing today's daily puzzle status

---

## Version 1.0

### First release!

#### Added features:
- Puzzle generation:
    - Unique-solution puzzles across Easy, Medium, Hard, and Expert
    - Deterministic Daily Puzzle, the same for everyone each day
    - Custom puzzle entry — type in a puzzle to validate, play, or auto-solve
- Solving aids:
    - Pencil-mark notes with a 3×3 candidate layout
    - Unlimited undo and redo
    - Smart, technique-based hints (naked and hidden singles) with explanations
    - Same-number and row/column/box highlighting
    - Auto-clear notes when a number is placed
- Gameplay:
    - Live mistake highlighting and an optional 3-strikes limit
    - Pause and resume, obscuring the board
    - Number-pad completion badges as each digit is finished
- Progress:
    - Per-difficulty statistics — games played, won, best time, streaks
    - Auto-save and resume in progress
- Design:
    - "Warm Sand & Ink" theme with light, dark, and system appearance
    - Native SwiftUI for iPhone, iPad, and Mac
    - Haptics and sound feedback

---

&nbsp;
