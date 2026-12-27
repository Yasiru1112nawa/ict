# ICT Quiz Arena — Sinhala Medium

**Learn. Practice. Level Up.**

ශ්‍රී ලංකා G.C.E. A/L ICT සිසුන් සඳහා සිංහලෙන් පැහැදිලි කිරීම් සහ English technical terms වලින් යුත්, browser එකේම ක්‍රියා කරන ICT learning and quiz වෙබ් අඩවියකි. මූලික භාෂාව **සිංහල** වන අතර Settings හරහා English සහ Bilingual modes වෙත මාරු විය හැක.

## තාක්ෂණය සහ සැලසුම

- HTML5, CSS3, Vanilla JavaScript (ES modules) — React, Node.js හෝ paid backend අවශ්‍ය නැත.
- JSON question bank: පාඩම් 12ක්, original MCQs 60ක්, flashcards 36ක්, පාඩම් නෝට්ස් 12ක් සහ structured questions 2ක්.
- LocalStorage මඟින් profile අනුව වෙන වෙනම XP, levels, history, mistakes, flashcard mastery, settings, streaks සහ achievements සුරකී.
- Live Server, static hosting සහ GitHub Pages සඳහා ගැළපේ. GitHub Pages හි සියලු links hash routes (`#/dashboard`) ලෙස ක්‍රියා කරන නිසා 404 routing ගැටලු ඇති වන්නේ නැහැ.

## Folder Structure

```text
ICT-Quiz-Arena/
├── index.html                 # SPA shell, SVG icon set, welcome + app containers
├── README.md
├── css/
│   ├── style.css              # Tokens, components, welcome, modals, themes
│   ├── dashboard.css          # Sidebar, cards, chapters, lessons, analytics
│   ├── quiz.css               # Quiz, exam palette, flashcards and results
│   └── responsive.css         # Mobile drawer, bottom nav and breakpoints
├── js/
│   ├── app.js                 # Controller, router, forms, timers and actions
│   ├── storage.js             # Centralized LocalStorage utility and backup validation
│   ├── profiles.js            # Default profiles, profile factory, level thresholds
│   ├── gamification.js        # XP, streaks and 10 achievement definitions
│   ├── progress.js            # Chapter progress, weak topics and exam readiness
│   ├── i18n.js                # English, Sinhala and bilingual UI strings
│   ├── quiz.js                # Quiz selection, option shuffle, scoring and filters
│   ├── exam.js                # Deadline-based exam sessions and summaries
│   ├── ui.js / shell.js / views*.js
│   └── views.js               # Route-to-view renderer
├── data/
│   ├── chapters.json
│   ├── questions.json
│   ├── lessons.json
│   ├── flashcards.json
│   └── structured.json
└── assets/
    ├── fonts/                 # Locally bundled Poppins + Noto Sans Sinhala (OFL)
    └── icons/favicon.svg
```

එකම `index.html` shell එකකට සියලු views hash routing මඟින් සම්බන්ධ කර ඇති නිසා module files වෙනම HTML pages වලට කැඩීමකින් එකටම ක්‍රියාත්මක code දෙවරක් ලිවීම වැළකීය.

## VS Code Live Server හරහා Run කිරීම

1. මුළු project folder එකක් VS Code හි **File → Open Folder...** මඟින් විවෘත කරන්න.
2. Extensions වෙත ගොස් **Live Server** (Ritwick Dey) install කරන්න.
3. `index.html` එක right-click කර **Open with Live Server** තෝරන්න.
4. URL එකක් ලෙස `http://127.0.0.1:5500/` වැනි ලිපිනයක් පෙනෙන්නට යුතුය.
5. කරුණාකර `index.html` file එක කෙලින්ම double-click කර `file:///...` ලෙස විවෘත නොකරන්න — browser එකේ security rules නිසා JSON files load වීමට `fetch()` අවහිර විය හැක.

## GitHub Pages Deployment

1. GitHub හි අලුත් repository එකක් සාදා මෙම files root directory එකට push කරන්න (`index.html` root එකේම තිබිය යුතුය).
2. Repository **Settings → Pages** වෙත යන්න.
3. **Build and deployment → Deploy from a branch** තෝරා branch `main` සහ folder `/ (root)` select කර Save කරන්න.
4. ලැබෙන Pages URL එක විවෘත කර Profile එකක් තෝරන්න.

## Local Profiles සහ පළජනකතා

- Default profiles: **Second Shy Student** (Second Shy revision mode) සහ **A/L 2027 Student** (beginner path mode).
- මේවා **browser-local profiles** වේ; passwords හෝ secure authentication එකක් නොමැත. එකම browser එකේ පරිශීලකයෙකුට අනෙක් profile එකට පිවිසිය හැක.
- LocalStorage browser එකට සහ device එකටම අයත් වේ. වෙනත් browser/device වෙත ස්වයංක්‍රීය sync එකක් නොමැත. Browser data clear කිරීමෙන් දත්ත මැකිය හැකි නිසා Settings → Backup & Reset හරහා නිතර JSON backup ගෙන තබා ගන්න.
- ප්‍රධාන storage records: `ictArenaProfiles`, `ictArenaActiveProfile`, `ictArenaData:<profileId>` (profile-specific quiz/exam history, mistakes, XP, chapter/flashcard progress, achievements, daily status, settings) සහ `ictArenaActiveSession`. Custom question/chapter/lesson/flashcard records වෙනම keys වල රැකේ.

## Content සහ Past-paper සටහන

- සියලුම උදා ප්‍රශ්න **original practice / exam-style** ලෙස ලේබල් කර ඇත. නිල පසුපෙළ past-paper ප්‍රශ්න ලෙස නොවේ.
- Content එක A/L ICT මූලික පාඩම් ප්‍රදේශ වටා සකසන ලද starter bank එකකි. නිල syllabus ප්‍රකාශනය සමඟ සම්පූර්ණ පරිවර්තනයක් ලෙස හෝ නිල past-paper collection එකක් ලෙස ප්‍රකාශ නොකරයි. අදාළ ඉහළ නිල පිටුවලින්/පිරිකිරීම්වලින් ස්වයංයවයි පිරික්සා පුනරාවර්තනය කරන්න.
- Admin → Questions හරහා අලුත් ප්‍රශ්න එක් කිරීම, edit/delete කිරීම සහ validate වූ JSON import/export කිරීම ක්‍රියා කරයි. Local admin එකක් secure login පද්ධතියක් නොවේ; local changes GitHub හි repo එකට ස්වයංක්‍රීයව push වන්නේ නැහැ.

## Font Credits

Poppins and Noto Sans Sinhala — Google Fonts, licensed under the **SIL Open Font License 1.1**. License text: `assets/fonts/OFL.txt`. Fonts locally bundled කර ඇති නිසා network connection එකක් නොමැති අවස්ථාවලදී වුවත් පෙනුම ස්ථාවරයි.

## Manual Testing Checklist (ප්‍රධාන පරීක්ෂා)

1. **Welcome & profiles** — Default profiles දෙක පෙන්වනවාද? Create new profile, name/avatar edit, Switch Profile ක්‍රියා කරනවාද? දෙවන profile වෙත මාරු වුවහොත් පළමු profile එකේ XP/mistakes නොමැකෙනවාද?
2. **Dashboard** — ප්‍රශ්න ගණන, accuracy, daily goal සහ recent results සැබෑ activity අනුව update වනවාද? නව profile එකක empty states පෙන්වනවාද?
3. **Lessons** — සිංහල lesson එක විවෘත වී සංක්ෂිප්ත/විස්තරාත්මක modes වෙනස් වනවාද? Complete Lesson සහ Short Notes progress bars වලට එක් වනවාද?
4. **Quick Quiz** — Answer card එකක් click කළ පසු දෙවරක් පිළිතුරු දිය නොහැකිද? නිවැරදි පිළිතුරට +10 XP, වැරදි පිළිතුරට Mistake Notebook entry එකක් ලැබෙනවාද? Keyboard 1–4 ක්‍රියා කරනවාද?
5. **Quiz modes** — Chapter, Mixed, Weak, Mistake Review, Speed, Survival සහ Daily Challenge ආරම්භ වනවාද? Survival හි lives 0 වුවහොත් session අවසන් වනවාද? Daily +30 reward එක එකම දිනයේ නැවත ලැබෙන්නේ නැද්ද?
6. **Mistake mastery** — Mistake Quiz හි කලින් වැරදි ප්‍රශ්නයක් නිවැරදිව ලබා දුන් විට එය Mastered ලෙස update වී පළමු වරට +5 XP ලැබෙනවාද?
7. **Exam** — Countdown timer, previous/next, palette, flag සහ answer saving ක්‍රියා කරනවාද? Page එක refresh කර resume කළ විට timer reset වන්නේ නැද්ද? `deadline` පසු කාලයට ගෙන auto-submit වනවාද? Submit කිරීමට පෙර explanations නොපෙන්වනවාද?
8. **Flashcards** — Click/Space මඟින් flip වනවාද? Shuffle, chapter filter, review filter, Known/Needs Revision සහ 3D animation (`animations off` / reduced-motion හි ක්‍රියා නොකිරීම) පරීක්ෂා කරන්න.
9. **Gamification & Analytics** — Level progress, streak දින 1කින් පමණක් වැඩි වීම, badge unlock notifications සහ 7/30/all-time chart filters ඇත්ත දත්ත පෙන්වනවාද?
10. **Settings & Admin** — Sinhala/English/Bilingual, dark/light, sound, animations, daily goal settings save වනවාද? Invalid JSON import ප්‍රතිඵලයක් නොදී අඩුවක්ව පිරික්සනවාද? Valid backup export/import, question add/edit/delete සහ confirmation dialogs ක්‍රියා කරනවාද?
11. **Mobile & Accessibility** — Width 320px–430px වල horizontal scroll නොමැතිද? Bottom navigation, Menu drawer, backdrop, Escape key, focus rings සහ touch targets (>=44px) ක්‍රියා කරනවාද? Browser refresh කළත් LocalStorage ප්‍රගතිය රැකෙනවාද?

## තහවුරු කළ Automated Browser පරීක්ෂා

Chromium browser runtime එකකින් desktop (1440×960) සහ mobile (375×812) viewports මත පහත ප්‍රධාන flows ස්වයංක්‍රීයව පරීක්ෂා කළා: profile separation, quiz XP/mistake mastery, refresh persistence, exam auto-submit after expired deadline, daily challenge completion, local content creation, theme/language switching, mobile drawer සහ zero horizontal overflow.
