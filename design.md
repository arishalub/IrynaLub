# Design: "Мій розклад"

A short summary of the approved style, as of 29 December 2026. Use it for every page of the site. `prototype.html` shows how it looks, `index.html` is the real page, and `full-prompt.md` has every detail. If they differ, `index.html` is right. `Мій_розклад_preview.pdf` shows an older look: do not follow it.

## 1. Main idea
- **See the whole picture:** on a computer the whole day, or the whole week, is seen at once, without scrolling.
- Simple, calm and light: white background, large text, large buttons, few colours.
- No ads, no animations, no dark background, also when the device uses dark mode.
- All text on the site is in Ukrainian.
- Everything that can be pressed looks like a button. Labels and numbers do not.

## 2. Colours

**Text**

| Code | Where |
|---|---|
| `#212529` | Main text, never pale grey |
| `#0b1f45` | Lesson numbers, subjects in the week table, text on yellow and on labels |
| `#495057` | Cancelled lesson, crossed out |
| `#5c6570` | Hints in fields, weekends in the calendar |

**Buttons**

| Code | Where |
|---|---|
| `#1d4ed8` | Main blue: "Приєднатися", "Група 1", "Дівчата", "Зберегти зміни", "Змінити", chosen week number, "Поточний тиждень"; frame and text of white buttons |
| `#93c5fd` | "Група 2", "Хлопці" |
| `#dbe7ff` | "Приєднатися" on an asynchronous lesson |
| `#1e3a8a` | Text and frame on both light blue buttons above |
| `#dc2626` | "Редагувати" |
| `#e4f5fd` | Chosen switch on an edit page; also the current lesson |
| `#a9c0f0` | Thin frame of "+ Завдання" |
| `#9f1239` | "+" in the week table (burgundy) |

**Homework and reminders**

| Code | Where |
|---|---|
| `#ffdbb5`, text `#8a3a10` | "Усно", "Письмово", not done yet |
| `#a7f3c4`, text `#14532d` | Done homework or reminder |
| `#ffe04a`, text `#0b1f45` | Reminder, not done yet |
| `#1d4ed8` | Homework text (it can be pressed) |

**Labels and marks**

| Code | Where |
|---|---|
| `#ffe04a` | Open tab, countdown "До дзвінка 25 хв" |
| `#0277b6` | "зараз" with white text, frame of the current lesson |
| `#bfe3fb` | "онлайн" |
| `#c3adf7` | "офлайн" |
| `#dcebfa` | Circle with a lesson number |
| `#fff0a3` | Circle with a bell number |
| `#1d4ed8`, white text | Today: its name in the week and the date on "Сьогодні" |
| `#1d4ed8`, 3 px frame on white | Day chosen in the calendar |
| `#35c3f3` | Today in the calendar window |
| `#dff5fe` | "новий", "заміна", "змінено" |
| `#eceff4` | Length of a break, "скасовано" |

**Backgrounds and lines**

| Code | Where |
|---|---|
| `#ffffff` | Page, cards, "наступний" |
| `#f6f8fb` | Card with "Субота" and "Неділя" |
| `#eef6fd` | Row with the names of the days |
| `#ecf8fd` | Changed row on an edit page |
| `#cfd5df` | Card frame, lines between week rows |
| `#a3afc2` | Lines between days |
| `#d5dae3` | Line under the top bar |
| `#e6e9ef` | Lines between rows on edit pages |
| `#868e96` | Frame of a text field |

Text and its background must pass WCAG AA contrast. Check every new pair.

## 3. Fonts
- **Nunito 600:** headings, tabs, buttons, labels.
- **Nunito 700:** lesson numbers, subjects in the week table, "зараз", "офлайн", minutes in the countdown, the week buttons 1–4, headings in "Допомога".
- **Noto Sans 400:** all other text.

One set of letter sizes everywhere: both tabs, edit pages, "Допомога", the calendar and all windows. There are no text size buttons.

| Text | Size |
|---|---|
| Date heading, page titles | 25–26 px |
| Subject in the week table | 23 px |
| Subject and time on a card | 22 px |
| Buttons, homework, notes, fields, bell times | 20 px |
| Smallest text, for example "+ Завдання" | about 18 px |

- On a computer the whole page becomes a little smaller when the day or week does not fit in the window, so letters can be under 18 px.
- With a lot of homework the gaps get smaller too, each lesson keeps one line of text, and a reminder is only a yellow bell.
- On a computer the pages under "Редагувати" are a little larger, all with one letter size: as large as 7 lessons fit.
- On a phone the letters always keep these sizes.

## 4. Buttons
Rounded corners, usually 12 px. The area that reacts is about 44 px high at full size, and smaller when the page shrinks to fit.

| Button | Look |
|---|---|
| Main: "Приєднатися", "Група 1", "Дівчата", "Зберегти зміни" | Solid blue, white text, no frame |
| "Група 2", "Хлопці" | Light blue, dark blue text, 2 px frame |
| "Приєднатися", asynchronous lesson | Pale blue, dark blue text, 2 px frame |
| Common: "Допомога", "Календар", "← Назад", "← Закрити" | White, blue text, 2 px blue frame |
| "Редагувати" | Red, white text |
| Open tab | Yellow with a thick dark line `#0b1f45` under it |
| Chosen week number, "Поточний тиждень" | Solid blue, white text |
| Chosen switch on an edit page | Pale blue with a dark outline |
| "Усно", "Письмово" | Orange with ○; after a press green with ✓ |
| Reminder | Yellow with a bell, done green with ✓; a press opens a window |
| Homework text | Blue text, no frame |
| "+ Завдання" | Quiet: thin light blue frame, blue text |
| "+" in the week table | Thin and burgundy: no frame, no background |

- Keyboard focus: a 3 px frame `#0b1f45`.
- Buttons that go back or close have a left arrow: "← Назад", "← Закрити", "← Не зберігати" on edit pages.
- **Not approved yet:** new looks for mouse over, pressed and disabled buttons. Do not add them without asking me.

## 5. Lesson card
From top to bottom: number in a circle, subject, time (or "асинхронно"), "Усно" and "Письмово", homework text, "+ Завдання", reminder if there is one, join button across the whole card.

- Usual card: white, rounded, 1 px frame `#cfd5df`.
- Current lesson: background `#e4f5fd`, 4 px frame `#0277b6`, label "зараз".
- Homework text starts with its part, one line each: "Усно: правило", "Письмово: вправа 12". On a computer a long text ends with "…"; on a phone the whole text shows. A press on homework or a reminder opens a window with the full text, the "done" buttons and "Змінити".
- No teachers' names.

## 6. Layout
- **Computer:** four cards in a row, the notes for "Субота" and "Неділя" are the eighth, bell times in one line below. "Весь тиждень" is one table with five days. Everything fits without scrolling, also in a window of 1265×550 px (1920×1080 with 150% Windows scaling).
- **Top row:** the date at the left, week buttons 1–4 in the middle of the page on both tabs with "офлайн" and "онлайн" under them, the countdown at the right. The left and right margins are equal.
- **Edit pages:** one block in the centre, no empty middle. "Посилання і вчителі" is wider.
- **Narrow window:** three or two cards in a row, scrolling down is fine.
- **Phone:** one column. First the date, the countdown and the current lesson with its join button. The weekend notes are after lesson 7. "Допомога" and "Редагувати" are at the bottom. On "Уроки" each lesson name has its own row.
- Never any sideways scrolling.
