Create a private website: a school timetable for one student, to be used for many school years. The class and school year are settings I can change, not fixed text. The timetable below is only the starting data: class 7-А, 2026–2027. The lesson links are in the attached PDF "Розклад_посилання".

LANGUAGE AND LOOK
- All text on the site is in Ukrainian. Call the site "Мій розклад".
- The main idea is to see the whole picture: on a computer the whole day, or the whole week, is seen at once, without scrolling.
- Simple and calm, with large text and buttons and a white background.
- The approved page is `index.html`, and `prototype.html` is the same page with example homework. Keep their look and behaviour. If this text and the page differ, the page is right.
- Use two fonts from Google Fonts. Nunito, weight 600: the tabs, all buttons, the date and week headings, the names of the days, column headings, the labels "онлайн" and "офлайн", the countdown and the titles in windows and in "Допомога". Noto Sans, regular weight: all other text, such as subject names on the lesson cards, times, homework, reminders, notes and the help steps. Only lesson numbers, the subject names in the full week, the labels "зараз" and "офлайн", the minutes in the countdown, the week buttons 1–4 and the headings in "Допомога" are bold (Nunito 700). The text is near black (#212529), never pale grey.
- One set of letter sizes for the whole site, the same on both tabs, all edit pages, "Допомога", the calendar and every window: date heading and page titles 25–26 px, subject names and times on the cards 22 px, subject names in the full week 23 px, buttons, homework text, notes, fields and bell times 20 px, and the smallest text, such as "+ Завдання" and the "Усно" and "Письмово" buttons in the week table, about 18 px. There are no text size buttons.
- On a computer, if the day or the week does not fit in the window, the whole page becomes a little smaller, step by step, until it fits (to about 80%, or about 70% on screens with large Windows scaling). Then the letters can be under 18 px. If that is not enough, the gaps become smaller too, and each lesson keeps one line of homework and a small bell instead of the reminder text. Only after that may the page scroll. Phones always keep the full sizes and scroll down. There is never sideways scrolling.
- On a computer, the pages under "Редагувати" are a little larger than the rest, all with one letter size: as large as 7 lessons with all their buttons fit in the window. Each page is one block in the centre, with no empty middle. On "Посилання і вчителі" the block is wider, so a teacher's full name with the patronymic fits.
- A cancelled lesson is dark grey and crossed out.
- At the top are two large tabs, each with a small icon (on computers) and a word: "Сьогодні" (sun) and "Весь тиждень" (calendar). The open tab is a yellow (#ffe04a) rounded block with a thick dark line (#0b1f45) under it. The other tab is white with a blue frame and blue text. Only one section is shown at a time, and the site opens on "Сьогодні".
- Lesson cards are white and rounded, with a thin light grey border (#cfd5df). The current lesson has a pale blue background (#e4f5fd), a thick blue frame (#0277b6, 4 px) and the label "зараз": bold white text on a rich dark sky blue (#0277b6), so the current lesson is seen at once. It is a label, not a button. On phones the word "Зараз" at the top of the current lesson's card looks the same. "+ Завдання" is a quiet button: a thin light blue frame (#a9c0f0) and blue text, because it repeats in every lesson.
- Use few colors: the yellow tab and countdown, the pale yellow bell number circles, the pale blue card of the current lesson with its blue frame and label "зараз", the solid blue of the main and chosen buttons, the button and label colors described below, green and orange for homework, and yellow and green for reminders. Everything else is white, near black and light grey. Everything that can be pressed must clearly look like a button. The one exception is the quiet "+" in the full week. The common style is white with a 2 px blue frame and blue text (#1d4ed8), rounded: the other tab, "Допомога", "← Попередній", "Наступний →", "Календар", and all buttons on the edit pages and in the "Що змінити?" window. "Поточний тиждень" always stands out from the buttons next to it: it is filled with blue (#1d4ed8) and has white text, on computers and phones. The pale join buttons ("Група 2", "Хлопці" and "Приєднатися" on asynchronous lessons) have a thin 2 px frame in the color of their text, so they do not look switched off. The other colored buttons ("Приєднатися", "Група 1", "Дівчата", "Усно", "Письмово", the reminders, "Редагувати", "Зберегти зміни") have no frame. A chosen switch on an edit page, for example "Постійний розклад", has a pale blue fill (#e4f5fd) and a dark outline.
- The week buttons 1–4 stand in the middle of the page on both tabs, with no words beside them; "Тиждень розкладу" is only their name for screen readers and when the mouse is over them. Under buttons 1 and 2 stands the small word "офлайн", under buttons 3 and 4 the small word "онлайн" (18 px, navy, not buttons), so it is clear that these are the four repeating weeks of the timetable. Buttons 1–4 have the blue frame and bold blue digits, and the chosen week is filled with blue (#1d4ed8) and has a white digit.
- Each lesson number is a bold dark navy digit (#0b1f45) in a pale blue circle (#dcebfa) with no frame, the same size and aligned on the cards, in the week table and on the phone. In the list "Дзвінки і перерви" the numbers are in slightly smaller pale yellow circles (#fff0a3), also bold and navy, on computers and phones. Lesson numbers must not look like buttons.
- In the full week, use thin light grey horizontal lines (#cfd5df) between the rows and thin, slightly darker vertical lines (#a3afc2) between the days and after the lesson numbers, from the day names to the last row. No outer frame. The days are easy to tell apart. The row with the day names has a very pale blue background (#eef6fd), and the vertical lines stay visible in it. On phones each day's name is on a pale blue bar across the page. Today is solid blue (#1d4ed8) with white text on both tabs: its day name in the full week and the date heading on "Сьогодні" (only when the date shown is really today). A day chosen in the calendar has a white heading with a 3 px blue frame, so it cannot be confused with today. The lesson cells stay white.
- The site must not have ads, animations or a dark background. Keep the light background also when the phone or computer uses dark mode.
- The PDF "Мій_розклад_preview" shows an older look. Do not follow it. The homework, reminders and notes in `prototype.html` are examples, not real data. Do not copy them to the site.

PHONES AND COMPUTERS
- Design it equally well for both. Every function works on both.
- Phone: one column. The join button of the current lesson must be visible without scrolling. No sideways scrolling.
- Phone, top: the two tabs side by side in one row, without icons if there is no room, then the date with a short weekday, for example "Пн, 11 січня", and the "онлайн" / "офлайн" label.
- Phone, "Сьогодні": under the date comes the countdown, then a card "Зараз" with the current lesson and a full-width join button (or both group buttons). During a break or before the first lesson the card shows the next lesson and is called "Наступний урок". After the last lesson there is no such card. Then buttons 1–4 in one row, with "офлайн" and "онлайн" under them, then all lessons in order, each as a card with its own join button, then the notes for "Субота" and "Неділя" and the bell times.
- Phone, "Весь тиждень": the days one under another as a list. Today's lessons also have their join buttons. "←", "Поточний" and "→" are in one row, with the full names "Попередній тиждень", "Поточний тиждень" and "Наступний тиждень" for screen readers. Under them is a full-width button "Календар" with its icon.
- Phone, bottom of both tabs: "Допомога" and "Редагувати", still clearly buttons. On "Сьогодні", the class and school year are under them.
- Phone, "Уроки": each lesson name has its own full row, with "За дзвінком" and "Видалити" under it.
- Computer: design for a horizontal screen and use the full width, with the same margin on the left and on the right. Each tab is visible without scrolling on a wide screen (1920×1080) with 100% and with 150% Windows scaling (then the window is only about 1265×550 px). "Сьогодні" has four cards in a row: the 7 lessons, then the notes for "Субота" and "Неділя" in the eighth place, and the bell times in one line under them. The countdown is at the right, beside the date and the week buttons. "Весь тиждень" is one table with all five days.
- If there is a lot of homework or there are more lessons, first use the smaller layout described above, then let the page scroll. On a computer, the date, the countdown and the week buttons always come first.
- In a narrow window, show three or two cards in a row. Scrolling down is fine there, sideways scrolling is not.

SPEED
- The site must load fast. Aim: on a phone with 4G and on a home computer, today's lessons and their join buttons are visible within 2 seconds.
- Show "Сьогодні" first. Load the other weeks, the calendar and the editing pages after that, or when they are needed.
- Keep the site small: no heavy libraries and no large pictures. Keep the two fonts on the site itself, only the weights and letters in use, and show the text at once while they load.
- Nothing jumps while the page loads.
- After a tap on a tab, a tick or a button, show the result at once. Save in the background, and say clearly if saving fails.

TAB "СЬОГОДНІ"
- Show today's date, the weekday, the week buttons and today's lessons in order.
- Each lesson shows its number, start and end time, subject, join button, the buttons "Усно" and "Письмово", the homework text if there is any, and the reminder if there is one.
- Highlight the current lesson, or the next one during a break: only its card has the pale blue background and the thick frame. Show a countdown to the next bell near the date as a slim yellow label (#ffe04a) with navy text, for example "До дзвінка 25 хв". During a break it also shows how long the whole break is, for example "Перерва 10 хв · ще 4 хв", where only the minutes left are bold. The next lesson then has the small white mark "наступний" (near black text, clear on the pale blue card) instead of "зараз". The label has one line and no frame, and is never a tall or big box. The minutes are bold and a little larger. Show whole minutes, rounded up, without seconds. Use Kyiv time.
- On Saturday and Sunday, show the lessons of the next school day with its weekday as the label, normally "Понеділок".
- A school day is a weekday that is not in the holidays and has at least one lesson that is not cancelled.
- There is no "На завтра" list. In its place is a pale card with "Субота" and "Неділя": each has its date and a white field for free notes. It shows only the weekend of this week. There are no arrows.
- A weekend note saves by itself a moment after typing, with no button and no "saved" label. If saving fails, say so in a window. A note belongs to its date: a new week starts with empty fields, and older notes stay saved. Deleting the text deletes the note.

WEEK NUMBER
- Every calendar week with at least one school day has a number: 1, 2, 3 or 4. The numbers go in order by themselves: 1, 2, 3, 4, then 1 again. I do not have to press anything each week, and there is no reminder about it. The four week buttons are only for corrections, and the site remembers a number set by hand. The buttons are on both tabs: on "Сьогодні" they set the number of this week, and on "Весь тиждень" they set the number of the week that is open, so I can correct any week when the order shifts. On computers they stand in the middle of the page on both tabs; on phones they stand under "Календар" on "Весь тиждень". A press changes the lessons and the "онлайн" or "офлайн" label at once. After a correction, the numbers of later weeks continue in order from it. Earlier weeks and weeks that I set by hand do not change.
- The week of 28 December 2026 is week 1. Ask for a starting number only once, when the site is set up, and again for the first week of a new school year. Weeks that are completely holidays get no number and are skipped in the order, so the next school week continues the count.
- Future weeks already show their number. I can correct it, for example after holidays.
- Weeks 1 and 2 are "офлайн". Weeks 3 and 4 are "онлайн". Show this as a label next to the date heading on "Сьогодні" and next to the week dates on "Весь тиждень", on phones and computers. "онлайн": soft sky blue (#bfe3fb) with navy text (#0b1f45) and a small screen icon. "офлайн": lilac (#c3adf7) with bold navy text (#0b1f45) and a small school building icon, so it is easy to notice. The label text is as large as the lesson text. It is not a button and cannot be pressed. Do not repeat the word in the line under the heading.
- The label changes nothing about the lesson links. The join buttons are shown and work on all lessons in all four weeks, on "офлайн" days exactly as on "онлайн" days, because the student sometimes stays at home on offline days and joins from there. The only lessons without a join button are cancelled ones and subjects that have no link.
- Show all 7 lessons every school day, in all four weeks. The PDF's heading "1- 6 уроки" and "1- 5, 7 уроки" does not limit this. Seven is only the starting number: I can add and remove lessons.
- In the starting timetable, lessons 1–6 have bell times and lesson 7 is asynchronous in every week. For any asynchronous lesson, write "асинхронно" instead of a time, and leave it out of the countdown.

TAB "ВЕСЬ ТИЖДЕНЬ"
- Show all five days with every lesson. The subject names stand out from the buttons under them: Nunito, bold (700), dark navy (#0b1f45), on computers and phones. Under each subject are its buttons "Усно" and "Письмово", and under them the homework text and the reminder, if there are any.
- Above the week, always show the buttons (on phones in the short form described above) in this order: "← Попередній", "Поточний тиждень", "Наступний →" and "Календар" (with a small calendar icon), with the dates, for example "18–22 січня". The week number is shown only by the chosen button 1–4. "← Попередній" and "Наступний →" go to earlier and later calendar weeks, and "Поточний тиждень" comes back to this week.
- "Календар" opens a small window with one month: its name and year, arrows to other months, the days from Monday to Sunday, and "← Закрити". Today has a light blue outline. When I press a weekday, the window closes and the week with that date opens. The heading of the chosen day has a blue frame, as described above. On phones the page also scrolls to that day. Saturdays and Sundays cannot be pressed. The frame goes away when I go to another week with the other buttons.
- These buttons change only the "Весь тиждень" tab. The "Сьогодні" tab with its lessons, countdown, notes and its week number buttons stays on today.
- Every lesson in the full week has a plain thin "+" in burgundy (#9f1239) in its corner, with no background and no frame, so that the page stays calm, also in future weeks. A very pale blue background appears only when the mouse is over it. It adds homework or a reminder. It is easy to press (the area that reacts is at least 44 px) and has the name "Додати завдання або нагадування" for screen readers and when the mouse is over it.
- Do not show a count of done homework. When the whole week is holidays, show the word "Канікули" under the dates.

HOMEWORK
- I can add, edit and delete homework for any lesson, also in future weeks.
- Homework has two parts: "Усно" (oral) and "Письмово" (written). Every lesson in every week always has these two buttons, also when no homework text was added, so I can tick a part without typing anything.
- Each part is ticked separately, so homework can be half done. Until it is ticked, the button is light orange (#ffdbb5, text #8a3a10) with ○, with or without text. One tap or click turns it green (#a7f3c4, text #14532d) with ✓. Another tap undoes it. There is no third state. The buttons do not change their size when ticked.
- Homework text is optional and belongs to one part. It is blue text (#1d4ed8) under the buttons, always from the left, and starts with the name of its part, which the site adds itself: "Усно: правило", "Письмово: вправа 12". If both parts have text, each one has its own line, the oral one first.
- On a computer each homework text is one short line that ends with "…" if it is long. On a phone the whole text shows. A press on the text opens a window with the subject, the day, the full texts, the buttons "Усно", "Письмово" and "Нагадування" to mark each one done, and the buttons "← Закрити" and "Змінити". "Змінити" opens the window with the three fields.
- The color is the same everywhere: on both tabs and in the window with the full text.
- Each calendar week keeps its own homework. Changing the week number never deletes homework: it moves with its lesson if that lesson has another place on that day. If its lesson is not in the new timetable, or is cancelled or replaced for that date, show it under that day with a short reason, for example "Немає в розкладі цього дня", but only if it has homework or reminder text. "Done" marks without text never show there; they stay saved.

ADDING HOMEWORK AND REMINDERS
- "+ Завдання" on the "Сьогодні" tab and the small "+" in the "Весь тиждень" tab open the same window. Its title is the subject, with the weekday and date under it.
- It has three fields: "Усно", "Письмово" and "Нагадування" (with a small bell icon). All are optional, and text that was saved before is already in them. A field with saved text has a "Видалити" button that empties it. The buttons at the bottom are "Не зберігати" and "Зберегти зміни". In this window show both buttons all the time, and "Видалити" does not ask again, because nothing changes until I save.

REMINDERS
- A reminder ("Нагадування") is a short note on one lesson on one date, for example "Принести словник" or "Запитати про тест". It is separate from homework, and only lessons that have one show it.
- It is a small rounded label under the homework, on both tabs, on computers and phones. Until it is done, it is yellow (#ffe04a) with navy text (#0b1f45) and a small bell icon. A press on it, yellow or green, opens the same window as the homework text. There the button "Нагадування" marks it done: it turns green (#a7f3c4, text #14532d) with ✓ instead of the bell. Another press makes it yellow again. It stays on the lesson. On a computer long text ends with "…"; on a phone it wraps.
- The bell is only a sign on the page: no sound, no pop-up and no message to the phone.
- I can add homework, ticks and reminders in advance, for any lesson on any school day in any future week.
- Reminders are saved like homework: they belong to the date and lesson, are never lost when the timetable or week number changes, and are kept in the archive of the school year. Weekend notes are kept the same way, by date.

CHANGE FOR ONE DAY
- On the "Уроки" page, add a switch: "Постійний розклад" or "Лише на одну дату". With "Лише на одну дату" I choose a date, then replace or cancel any lesson on it. The permanent timetable does not change.
- A replaced lesson keeps its number and time, shows the new subject with its own links, and has the label "заміна". A cancelled lesson is crossed out, has the label "скасовано", has no join button and is left out of the countdown.
- Show these changes on both tabs. They belong to the date, so changing the week number does not remove them. I can remove a one-day change to bring the normal lesson back.

HOLIDAYS
- On the "Канікули" page I add, change and delete holidays: a name, the first day and the last day. One free day is also possible.
- On these days show no lessons and no countdown. The "Сьогодні" tab shows the holiday's name and the date of the next school day.
- In the "Весь тиждень" tab, holiday days show "Канікули" instead of lessons. Keep any homework already added there.

GROUPS
- The student is in group 1 but sometimes visits group 2 lessons. Do not make a group switch for the whole site.
- Англійська мова, Українська мова and Інформатика have two join buttons on each lesson: "Група 1" and "Група 2". Each group has its own teacher and its own link.
- Технології also has two join buttons on each lesson: "Дівчата" and "Хлопці". They work like the group buttons. "Дівчата" looks like "Група 1" and "Хлопці" looks like "Група 2". Each has its own teacher and its own link.
- Both group buttons always work and are equally large. "Група 1" is blue (#1d4ed8) with white text, the same as "Приєднатися". "Група 2" is light blue (#93c5fd), clearly lighter than "Група 1", with dark blue text and a 2 px frame (#1e3a8a). The colors are the same in every lesson.
- The student taps the group they need for that lesson, and its link opens at once. The choice changes nothing for the next lessons.
- All other lessons have one join button. It is blue (#1d4ed8) with white text. On asynchronous lessons it is pale blue (#dbe7ff) with dark blue text and a 2 px frame (#1e3a8a), but works the same. The pale color depends on "Асинхронно", not on the number 7: when a lesson is switched to "За дзвінком", its button becomes solid blue, and when any lesson is switched to "Асинхронно", its button becomes pale blue. The two-button lessons keep their own colors on asynchronous lessons too.
- In the settings, let me choose Німецька мова or Французька мова. Start with Німецька мова. Wherever the timetable below says Німецька мова, show the chosen language and its link.

TEACHERS
- Never show a teacher's name on a lesson: not on the "Сьогодні" tab, in the full week, on phones or on the join buttons. Under the subject show only the time, or "асинхронно" for an asynchronous lesson.
- Teachers' names are only a note for the admins on the "Посилання і вчителі" page. The PDF has no names: leave them empty, never invent them, and let me type them in.

BELL TIMES
1. 8:00–8:45
2. 8:50–9:35
3. 9:45–10:30
4. 10:35–11:20
5. 11:35–12:20
6. 12:35–13:20
Also show these times as a separate list "Дзвінки і перерви" at the bottom of the "Сьогодні" tab, with the length of each break between the lessons, as near black text on a small light grey label (#eceff4) that does not look like a button. On a computer it is one line with short labels, for example "10 хв" ("перерва 10 хв" for screen readers). On a phone the times are one under another, with "перерва 10 хв" between them.
Always calculate the breaks from the bell times, never store them as text, so they stay right when I change a bell. With the times above they are 5, 10, 5, 15 and 15 minutes. Do not show breaks on the lesson cards or in the full week.

TIMETABLE, WEEKS 1 AND 2
- Понеділок: 1 Алгебра, 2 Геометрія, 3 Історія, 4 Зарубіжна література, 5 Інформатика, 6 Українська література, 7 Технології
- Вівторок: 1 Німецька мова, 2 Фізична культура, 3 Українська мова, 4 Алгебра, 5 Англійська мова, 6 Музика (week 1) or Образотворче мистецтво (week 2), 7 Біологія
- Середа: 1 Хімія, 2 Фізична культура, 3 Німецька мова, 4 Геометрія, 5 Англійська мова, 6 Українська мова, 7 Фізика
- Четвер: 1 Фізична культура, 2 ЗБД, 3 Зарубіжна література (week 1) or Німецька мова (week 2), 4 Географія, 5 Фізика, 6 Англійська мова, 7 Українська література
- П'ятниця: 1 Українська мова, 2 Історія, 3 Алгебра, 4 Англійська мова, 5 Географія, 6 Біологія, 7 Англійська мова

TIMETABLE, WEEKS 3 AND 4
- Понеділок: 1 Алгебра, 2 Геометрія, 3 Історія, 4 Зарубіжна література, 5 Інформатика, 6 Технології, 7 Українська література
- Вівторок: 1 Німецька мова, 2 Фізична культура, 3 Українська мова, 4 Алгебра, 5 Англійська мова, 6 Біологія, 7 Музика (week 3) or Образотворче мистецтво (week 4)
- Середа: 1 Хімія, 2 Фізична культура, 3 Німецька мова, 4 Геометрія, 5 Англійська мова, 6 Фізика, 7 Українська мова
- Четвер: 1 Фізична культура, 2 ЗБД, 3 Зарубіжна література (week 3) or Німецька мова (week 4), 4 Українська література, 5 Географія, 6 Фізика, 7 Англійська мова
- П'ятниця: 1 Українська мова, 2 Історія, 3 Алгебра, 4 Англійська мова, 5 Географія, 6 Англійська мова, 7 Біологія

LESSON LINKS
- Take the full links from the hyperlinks in the PDF. "1 гр" is group 1 and "2 гр" is group 2. For Технології, "дівч" is "Дівчата" and "хлопці" is "Хлопці".
- Links can be Zoom, Google Meet or any other service. Інформатика uses Google Meet for group 1 and Zoom for group 2. Keep each link exactly as it is.
- On Friday, the empty space after "6. Біологія" hides a different link. Ignore it and use the link on the word "Біологія", the same as on Tuesday.
- The PDF has links only in the table for weeks 1 and 2. Use the same subject's and group's link in weeks 3 and 4.
- Open every link in a separate window, so the timetable stays open. On a phone, the meeting app or a new tab is fine.
- If a subject has no link (Музика has none), show "Немає посилання". Never invent a link.

EDITING WITHOUT CLAUDE
- Add a red (#dc2626) "Редагувати" button with white text, on phones and computers. With it I can change the class, school year, subjects, teachers, links, bell times, which lessons each week shows, and whether each week is "офлайн" or "онлайн". Use simple forms and no code.
- When I press "Редагувати", open a small menu window with the title "Що змінити?" and six large buttons: "Уроки", "Домашні завдання", "Посилання і вчителі", "Дзвінки", "Канікули", "Клас і навчальний рік". Each has one short line that says what I can change there. "Домашні завдання" opens the "Весь тиждень" tab, where I can add, change, delete and mark homework and reminders in any week. A "← Закрити" button closes the window without changing anything.
- At the bottom of this window, add a smaller button "Повернути як було". It undoes my last saved change to lessons, links, teachers, bell times, holidays or class settings. First show what will be undone and ask me to confirm. It never changes homework, reminders or notes and does not undo a new school year. If there is nothing to undo, hide the button.
- On the "Уроки" page, a "+ Додати урок" button adds a lesson to any day, also an 8th, 9th or later one. Each lesson is set to "За дзвінком" (it uses the bell time with its number) or "Асинхронно" (no time). A "Видалити" button removes a lesson after I confirm. Its homework is not deleted. With "Постійний розклад", two lists after the words "Який розклад змінити:" choose the week, for example "Тиждень 3, онлайн", and the day. They only choose which timetable I edit and never change the number of a calendar week.
- On the "Дзвінки" page, a "+ Додати дзвінок" button adds a bell time for a lesson number that has none, and "Видалити" removes one. If a lesson "За дзвінком" has no bell time yet, remind me to add it.
- When a day has more lessons, both tabs grow by a card or a row, on phones and computers. If they no longer fit, the page scrolls. On a computer the smaller layout described above comes first.
- A new subject gets its own row on the "Посилання і вчителі" page, where I add its link and teacher, and groups if it has them.
- Put all links and teachers on one page, "Посилання і вчителі": one row per subject, and one row per group where there are groups. I paste a new link and save it once, and it changes in every lesson of that subject and group, in all four weeks.
- Next to each link, add a "Перейти" button that opens it, so I can test it before saving. Warn me if the text I pasted is not a web link.
- Every page opened from the "Що змінити?" window always shows a "← Назад" button at the top left, before the page title, on computers and phones. It goes back to that window. If there are unsaved changes, first ask "Зберегти зміни?" with the buttons "Не зберігати" and "Зберегти зміни"; both then go back to that window. "Домашні завдання" opens the "Весь тиждень" tab, so it needs no "← Назад".
- On these pages add "← Не зберігати" and "Зберегти зміни" buttons at the top right. Show them only after I have changed something. "← Не зберігати" brings back what was there before. Both buttons then open the timetable. Ask before deleting anything.
- The site is for exactly two people: the student and I. We are both admins with exactly the same rights. Each of us signs in with our own Google account, and both of us can change everything: the timetable, links, teachers, bell times, holidays, homework and settings.
- There are no guests and no way to invite or add other people. If the place where the site is hosted cannot limit the site to our two accounts, tell me before you build the site.
- Save all changes permanently, so they look the same on the phone and the computer.
- Add a "Допомога" button next to "Редагувати": at the top of the site on computers, at the bottom of the page on phones. It is white with a blue outline and blue text (#1d4ed8), and has the same height and rounding as "Редагувати". It opens the steps from the section "HELP TEXT" below. Use exactly that text.
- On each lesson in the "Сьогодні" tab, show "+ Завдання" to add homework without opening "Редагувати". In the "Весь тиждень" tab, the small "+" does the same. The window is described in "ADDING HOMEWORK AND REMINDERS".

HELP TEXT
Урок
1. Натисніть «Редагувати» і виберіть «Уроки».
2. Виберіть тиждень, день і урок.
3. Змініть назву предмета.
4. Натисніть «Зберегти зміни».
Новий урок
1. Натисніть «Редагувати» і виберіть «Уроки».
2. Виберіть тиждень і день.
3. Натисніть «+ Додати урок» і впишіть предмет.
4. Виберіть «За дзвінком» або «Асинхронно».
5. Натисніть «Зберегти зміни».
Зміна на один день
1. Натисніть «Редагувати» і виберіть «Уроки».
2. Натисніть «Лише на одну дату» і виберіть дату.
3. Замініть або скасуйте урок.
4. Натисніть «Зберегти зміни».
Посилання
1. Натисніть «Редагувати» і виберіть «Посилання і вчителі».
2. Вставте нове посилання біля предмета або групи.
3. Натисніть «Перейти», щоб перевірити його.
4. Натисніть «Зберегти зміни».
Вчитель
1. Натисніть «Редагувати» і виберіть «Посилання і вчителі».
2. Введіть ім’я біля предмета або групи.
3. Натисніть «Зберегти зміни».
Час дзвінка
1. Натисніть «Редагувати» і виберіть «Дзвінки».
2. Знайдіть потрібний дзвінок.
3. Змініть час початку або кінця.
4. Натисніть «Зберегти зміни».
Новий дзвінок
1. Натисніть «Редагувати» і виберіть «Дзвінки».
2. Натисніть «+ Додати дзвінок».
3. Впишіть час початку і кінця.
4. Натисніть «Зберегти зміни».
Домашнє завдання
1. Натисніть «+ Завдання» або «+» в уроці.
2. Напишіть завдання в полі «Усно» або «Письмово» і натисніть «Зберегти зміни».
3. Довгий текст показано одним рядком. Натисніть на синій рядок, щоб прочитати весь текст.
4. Коли частину зроблено, натисніть «Усно» або «Письмово»: кнопка стане зеленою. Текст завдання для цього не потрібен.
5. Щоб змінити або видалити завдання, натисніть «Редагувати» і виберіть «Домашні завдання».
Нагадування
1. Натисніть «+ Завдання» або «+» в уроці.
2. Напишіть текст у полі «Нагадування» і натисніть «Зберегти зміни».
3. Натисніть на жовте нагадування або дзвіночок: відкриється вікно з усім текстом.
4. Коли зроблено, натисніть у вікні «Нагадування»: воно стане зеленим. Ще одне натискання поверне жовтий колір.
5. Щоб змінити або видалити, натисніть у вікні «Змінити».
Календар
1. Відкрийте «Весь тиждень» і натисніть «Календар».
2. Стрілками виберіть місяць і натисніть дату.
3. Відкриється тиждень із цим днем. Його заголовок у синій рамці. Суцільний синій заголовок має сьогоднішній день.
4. Щоб повернутися, натисніть «Поточний тиждень».
Канікули
1. Натисніть «Редагувати» і виберіть «Канікули».
2. Натисніть «+ Додати» і введіть назву.
3. Виберіть перший і останній день.
4. Натисніть «Зберегти зміни».
Повернути як було
1. Натисніть «Редагувати», а потім «Повернути як було».
2. Перевірте, яку зміну буде скасовано.
3. Підтвердьте.
Новий навчальний рік
1. Натисніть «Редагувати» і виберіть «Клас і навчальний рік».
2. Натисніть «Новий навчальний рік».
3. Введіть новий клас і рік.
4. Скопіюйте розклад або почніть із порожнього.
5. Підтвердьте. Старий рік збережеться в архіві.
Нотатки на вихідні
1. На сторінці «Сьогодні» знайдіть «Субота» або «Неділя».
2. Напишіть нотатку в білому полі. Вона збережеться сама.
3. Наступного тижня поля знову порожні.
4. Щоб видалити нотатку, зітріть її текст.

NEW SCHOOL YEAR
- Show the class and school year in one line, "Мій розклад · 7-А · 2026–2027", taken from the settings: under the date on "Сьогодні", on phones at the bottom. Do not write them anywhere else.
- Add a "Новий навчальний рік" button. It asks for the new class and year, the first school day and the number (1–4) of the first school week, then lets me copy the current timetable or start with an empty one. Do not copy one-day changes or holidays.
- Keep earlier years, with their timetables, one-day changes, holidays, homework, reminders and notes, in an archive I can open but not change by accident.
- Ask me to confirm before starting a new year. Nothing from the old year may be deleted.

PRIVACY
- Sign-in is with Google ("Увійти через Google"), with no separate password for the site. Only two Google accounts are allowed: mine and the student's. Ask me for the two addresses when you set up the site. Never put them in the public code or in any file that others can see.
- The site opens only for our two accounts. Nobody else can open it, or read or save its data, even with the site's address or when signed in with another Google account.
- Both admins, the student and I, see the "Редагувати" button. Nobody else can edit anything.
- Check these rights in the place where the data is saved, each time data is read or changed, not only by hiding the button. A change that the person is not allowed to make must be refused.
- The links lead to real lesson rooms, so do not make it public. Do not show the student's full name.

BEFORE YOU FINISH
- Check every day in all four weeks against the lists above, and every link for both groups, and for "Дівчата" and "Хлопці", against the PDF.
- Test at phone size, at 1920×1080 with 100% and 150% Windows scaling, and at 1366×768: both tabs, the week number changing by itself in a new week and after a holiday week, correcting it by hand, moving between weeks, both group buttons, the yellow label during a lesson and during a break, "Усно" and "Письмово" turning green and back separately, with and without homework text, opening a homework text and a reminder and marking them done there, weekend notes saving by themselves, homework and a reminder in a future week, choosing a date in "Календар", changing a link, a one-day change, adding and removing an 8th lesson with its bell time, holidays, "Повернути як було", and starting a new school year.
- Test the rights before the site is used: as me, as the student (both can open the site, edit and save everything), with another Google account, and without signing in (both get nothing: no page, no data, no saving).
- Measure how fast the site opens on a phone with 4G and on a computer, and tell me the times.
- Tell me what you could not check or find.
