# Handoff: "Мій розклад"

State on 29 December 2026. For the person or the Claude Code session that continues this work. "The owner" is the person who asked for the site.

> **Private: never upload `Розклад_посилання.pdf` and `PRIVATE_lesson_links.js`** to GitHub or any public page. They have the real lesson links. `.gitignore` already lists both, so Git skips them. It does not help if you drag the whole folder to the GitHub website: leave these two files out. Never write lesson links in any other file, and never write names or email addresses in a file.

## 1. Goal
A private timetable site for one school student. The main action is to open today's lesson in one tap. It is for exactly two people, the owner and the student, with the same rights. All site text is in Ukrainian.

## 2. What is done
- **The brief, the prompt, the design and the prototype** are ready and match `index.html` (checked on 29 December).
- **`index.html` is a working page. The owner approved it on 29 December.** It has both tabs, the countdown, homework, reminders, weekend notes, the calendar, all edit pages, undo, "Допомога", and a new school year with an archive.
- **Tested in Chrome only,** at computer, small laptop and phone sizes. All lessons in the four weeks match `full-prompt.md`.

**What `index.html` can't do yet**
- It saves only in one browser on one device (`localStorage`, key `miy-rozklad`). Clearing the browser data deletes everything.
- It has no sign-in, and it is not on the internet or on GitHub.
- The file itself has no lesson links. It reads them from `PRIVATE_lesson_links.js` in the same folder, once, and fills only empty places. Without that file the page works, but "Приєднатися" offers to add a link. "Музика" has no link in the PDF.

## 3. Files
All are in the folder `My_page`.

| File | What it is | Changed on 29 December |
|---|---|---|
| `index.html` | The working page, one file with the fonts inside | New |
| `PRIVATE_lesson_links.js` | The lesson links from the PDF. **Private** | New |
| `.gitignore` | Tells Git to skip the two private files | New |
| `design.md` | Short style guide | New |
| `prototype.html` | The approved look: the same page as `index.html`, with made-up homework and no lesson links. What you try in it is saved apart from the real page | New |
| `handoff.md` | This file | New |
| `brief.md` | The one-page brief | Updated |
| `full-prompt.md` | Every rule in detail | Updated |
| `Мій_розклад_preview.pdf` | **Old look,** kept only as history. Do not follow it | No |
| `Розклад_посилання.pdf` | The timetable with real links. **Private** | No |
| `examples` | Screenshot of the example website, for ideas only | No |

If two files differ, follow `index.html`, then `full-prompt.md`.

## 4. Our decisions
**Look**
- **The main idea is to see the whole picture.** On a computer, the whole day or the whole week is seen at once, without scrolling. The page makes itself a little smaller to fit the window, so letters can be under 18 px. If there is a lot of homework, the gaps get smaller too.
- **One set of letter sizes everywhere,** taken from "Сьогодні": "Допомога" (its headings are bold), the calendar and all windows. On a computer, all pages under "Редагувати" are bigger, with one letter size for all of them, because the owner saw too much empty space. The size grows until 7 lessons with all buttons fill the window (`--k` in the code).
- Every edit page is a block in the centre. "Посилання і вчителі" is wider, so a teacher's full name with the patronymic fits.
- There are no text size buttons: the owner removed "А", "А+" and "А++".
- White and calm. On both tabs the left and right margins are equal, and "До дзвінка" is at the right.
- The current lesson has a pale blue card with a thick blue frame. All "Приєднатися" buttons stay solid blue; only "асинхронно" lessons have a pale one.
- "Група 1" and "Дівчата" are blue. "Група 2" and "Хлопці" are light blue. Pale join buttons have a thin dark blue frame.
- Pressing a reminder, yellow or green, opens the same window as the homework line.
- "Усно" and "Письмово" are orange until pressed, then green. A done reminder turns green and stays.
- In narrower windows there are fewer cards in a row.
- There is no "На завтра" list: the owner removed it. In its place, "Субота" and "Неділя" have a white field for notes. A note saves by itself and belongs to its date (`notes` in the saved data). There is no "saved" label: the owner removed it. If saving fails, a window says so. Only the nearest weekend shows; older notes stay in the saved data. Today's date is white on solid blue on both tabs (not when "Сьогодні" shows the next school day), and a day chosen in "Календар" has a blue frame.
- The "+" in "Весь тиждень" is burgundy, #9f1239.
- On a computer, a homework text is one short blue line with "…". A press opens a window with the full text, the "done" buttons and "Змінити". With a lot of homework, "Весь тиждень" shows one line for each lesson, and a reminder is only a yellow bell. On a phone the whole text shows.
- There are no photos and no empty photo places.

**How it works**
- The timetable week number goes 1, 2, 3, 4, 1 by itself. Buttons 1–4 only correct it. The owner removed the words "Тиждень розкладу" beside them and the line "Тиждень 2 · виконано 12 з 12" in "Весь тиждень". On a computer the buttons 1–4 stand in the middle of the page on both tabs (`middle()` in the code). Weeks that are completely holidays are skipped. This is our choice: we don't know how the school counts them.
- All 7 lessons and their join buttons show in all four weeks, also on "офлайн" days. Weeks 3–4 use the links of weeks 1–2.
- Homework belongs to its date and subject, so it moves with the lesson when the week number changes. If that day has no such lesson, it shows under the day ("Немає в розкладі цього дня") only when it has a text. "Done" marks alone never show there.
- The lesson links stay in a separate private file, so `index.html` can go to GitHub.
- Teachers' names show only on "Посилання і вчителі".
- "← Назад" goes to "Що змінити?". "← Не зберігати" and "← Закрити" also have an arrow.
- "Допомога" has no steps for correcting a week number: it is clear without them.
- The page must load fast: today's lessons within 2 seconds.

## 5. Open questions
1. Where will the site live? Firebase is recommended, not chosen.
2. Which two Google accounts can open it? The owner gives the addresses at setup. Do not write them in any file.
3. What are the holiday dates? The owner adds them on "Канікули".
4. Does the owner want new looks for mouse over, pressed and disabled buttons? They are not approved, so they are not in the page.

The week of 28 December 2026 is week 1. The page asks for the week number when it is first opened.

**Not tested yet:** a real phone, other browsers, and loading speed on 4G.

## 6. Next step
**Publish the site, but only when the owner asks.** Work in this order:
1. The owner chooses the hosting. Check that it can limit the site to two Google accounts. If it can't, tell the owner before building.
2. Add Google sign-in, and a database that checks the rights each time data is read or changed.
3. Replace saving in the browser with saving in the database, so changes show on all devices. Move the homework, reminders, notes and teachers' names that the owner already saved in the browser: the page has no export yet.
4. Test with both accounts, with another Google account and without signing in. The last two must see nothing.
5. Only then add the real lesson links, in the database and never in the code. Then remove the line in `index.html` that loads `PRIVATE_lesson_links.js`.
6. Test on a real phone.
