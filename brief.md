# Brief: "Мій розклад"

A private school timetable website. Read `full-prompt.md`, with all details, before building.

## 1. Goal
Open today's lesson in one tap.

## 2. Visitors
One school student. The student is in group 1 and sometimes visits group 2 lessons. They open lessons, mark homework and reminders. **Two admins, the student and I:** same rights, no guests.

## 3. Blocks
1. **Top:** tabs "Сьогодні", "Весь тиждень"; "Допомога", "Редагувати"
2. **Week number:** in the middle, buttons 1, 2 ("офлайн" under them), 3, 4 ("онлайн"); the number changes by itself in order, the buttons (on both tabs) correct any week
3. **"Сьогодні"** (opens first): date, countdown; cards with time, join button, homework, "+ Завдання"
4. **"Субота" and "Неділя":** free notes that save by themselves; **bell times**, breaks
5. **"Весь тиждень":** table of five days, "+" in each lesson; "← Попередній", "Поточний тиждень", "Наступний →", "Календар" (jump to a date)
6. **"Що змінити?" window:** lessons (add, remove, change for one day), homework, links and teachers, bell times, holidays, class, new school year; "← Назад" on every page; "Повернути як було"

## 4. Texts and facts
- Starting data: class 7-А, 2026–2027 (can be changed). All 7 lessons every day, in all four weeks. Weeks 1–2 are "офлайн", weeks 3–4 "онлайн", with the same links; join buttons show on all lessons. Lesson 7 is "асинхронно", with no time. The week of 28 December 2026 is week 1.
- Bells: 8:00–8:45, 8:50–9:35, 9:45–10:30, 10:35–11:20, 11:35–12:20, 12:35–13:20.
- "Група 1" and "Група 2" buttons: Англійська мова, Українська мова, Інформатика. Технології has "Дівчата" and "Хлопці". Each button has its own link. No lesson shows a teacher's name. Never invent links or names.

## 5. Style
Simple, calm, white. No ads, animations or dark background. **Keep the look of `index.html`** (`prototype.html`: the same with example homework). Rules: `design.md`.
- Nunito: headings, tabs, buttons, week subjects (bold navy); Noto Sans: the rest, `#212529`
- **One set of letter sizes** on all pages: lessons, times 22 px, buttons, homework 20.
- Open tab and slim countdown label ("До дзвінка 25 хв") yellow `#ffe04a`; cards with a thin border `#cfd5df`, current lesson pale blue `#e4f5fd` with a thick frame `#0277b6`, label "зараз" white on `#0277b6`. Today is solid blue on both tabs
- Every lesson has "Усно", "Письмово", ticked separately, even without text: orange ○, done green ✓. Blue text shows its part: "Письмово: вправа 12"; a press opens the full text. Optional reminder ("Нагадування"): yellow with a bell, done green ✓. Both also in advance
- "Приєднатися", "Група 1", "Дівчата": blue `#1d4ed8`; "Приєднатися" on any "асинхронно" lesson: pale `#dbe7ff`; "Група 2", "Хлопці": light blue `#93c5fd`; both with text and thin frame `#1e3a8a`. "Редагувати": red `#dc2626`
- "+" in the week: burgundy `#9f1239`. Other buttons: white, blue frame and text; chosen week and "Поточний тиждень" filled blue. Labels: "онлайн" sky blue, "офлайн" lilac

## 6. Example websites
Oxford English Hub, https://englishhub.oup.com/ (screenshot in `examples`). What I like: the friendly UI. Ideas only, never its logo, pictures or texts.

## 7. Technical needs
- All site text in Ukrainian. Kyiv time. Computer: the whole day or week at once, no scrolling. Phone: the current lesson and its join button first
- **Loads fast:** today's lessons visible within 2 seconds. Lesson links open in a separate window. Changes show on all devices.
- Private: Google sign-in, only our two accounts; nobody else can open it or read its data. Ask me for the addresses; keep them out of the code. The lesson links are in `Розклад_посилання.pdf`: never publish it.

## 8. Open questions
Where the site will live, the two Google addresses, the holiday dates.
