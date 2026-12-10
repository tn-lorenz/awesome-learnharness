[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome#readme)

<div align="center">

# awesome-learnharness

   <p align="center" width="66%">
     <img src="todo" alt="learnharness logo, stolen from the learnharness repo README lmao" width="240">
   </p>


The unofficial awesome-learnharness repository. Contains community-made plugins and themes for the [learnharness](https://github.com/amosblomqvist/learnharness) app.

</div>

---

## 📖 Table of Contents

- [How to contribute](#contribute)
- [Plugin list](#plugins)
  - [Practice](#practice)
  - [Domain-specific](#domain-specific)
  - [Integrations](#integrations)
  - [UI/UX](#uiux)
  - [Media](#media)
  - [Miscellaneous](#miscellaneous)

---

# Contribute
From now on, the plugin list will be split into categories. Tell your AI agent to take that into account prior to making the PR. Furthermore, please only use `""` when you're actually citing a text..I thought that would be a no-brainer, but then again, AI's don't have a brain :S

# Plugins

## Practice
| Name | Author(s) | Description | Showcase |
| --- | --- | --- | --- |
| loom | iskander2953 | „(…) a core plugin that would add the ability for the agent to spin up listening exercises (…)“ | [original msg](https://discord.com/channels/1564700211660722243/1564946348959203441/1570190486285852752) / [showcase](<https://www.loom.com/share/553a0225e68644cfbe12caf6cb403d82>) |
| [learning-path](https://github.com/kerr-mwv/learning-path-plugin) | [kerr-mwv](https://github.com/kerr-mwv) | „build and follow a pedagogical learning path grounded in a canonical source“ | n.a. |
| [question-patterns](https://github.com/sevenRevy/question-patterns) | [sevenRevy](https://github.com/sevenRevy) | create re-usable question patterns | n.a. |
| [map](https://github.com/Jeshroop/learnharness-plugins/tree/main/map) | [Jeshroop](https://github.com/Jeshroop) | a map of the ideas you're learning, with an evidence log and a pass rule computed from it | n.a. |
| [formats](https://github.com/Jeshroop/learnharness-plugins/tree/main/formats) | [Jeshroop](https://github.com/Jeshroop) | new question formats (fill in the blank, choose the graph) with an "Ask as…" switch and a Format button | n.a. |
| [roadmap-learnharness](https://github.com/Doshhhh/roadmap-learnharness) (beta) | [Doshhhh](https://github.com/Doshhhh) | learning roadmaps drawn like roadmap.sh, built by an Architect agent from a real book or course; every node opens Teaching and Practice sessions that report progress back. Fork of Learning Paths | n.a. |
| [mistracker](https://github.com/hrdkj/mistracker-plugin) | [hrdkj](https://github.com/hrdkj) | a mistake tracker that fills itself while you practice: the practice agent proposes an entry (concept, cause, why it happened, how to avoid it) when your answer shows a real gap; save, edit or dismiss it, then review entries by subject in a searchable library before an exam | n.a. |
| [adaptive-learning-engine](https://github.com/leqrit/adaptive-learning-engine) | [leqrit](https://github.com/leqrit) | Prompt overrides that fix some spaced-repetition issues. | [original message](https://discord.com/channels/1564700211660722243/1576856522703765545) |
| [ExamHarness](https://github.com/brimell/examharness) | [Bill Rimell](https://github.com/brimell) | Mock examinations, syllabus and past-paper management, hybrid deterministic/AI marking, and evidence-based revision analytics integrated with the LearnHarness knowledge graph (requires LearnHarness 0.8.0+). | n.a. |
| [station-practice](https://github.com/yummy2212cookie/learnharness/tree/feat/station-practice/plugins/station-practice) | [yummy2212cookie](https://github.com/yummy2212cookie) | Trace knowledge graph nodes back to each station of your teaching plan (works retroactively with background AI mapping), track per-node and per-station practice counts, and launch isolated practice sessions per station. | n.a. |

## Domain-specific
| Name | Author(s) | Description | Showcase |
| --- | --- | --- | --- |
| [speak-english](https://github.com/wangdepin/speak-english-plugin) | [wangdepin](https://github.com/wangdepin) | write what you want to say in your own language; the plugin translates it, adds reference audio and drills it aloud: shadowing, recall and spaced review with pronunciation scoring (33 languages, Chinese → English by default) | n.a. |
| [rederive-lh](https://github.com/jayden-husein/rederive-lh) | [jayden-husein](https://github.com/jayden-husein) | Learn new/unfamiliar codebases! Instead of explaining a repo to you, it asks guiding questions that help you work out how the code fits together. Point it at a project you want to understand, and it walks you through the code one step at a time. | [original msg](https://discord.com/channels/1564700211660722243/1570488896519933952/1572033108545634536) |
| [learnharness-math-integration](https://github.com/GGabrielDev/learnharness-math-integration) | [GaboGGamer](https://github.com/GGabrielDev/) | "Slightly more involved plugin to integrate both a LaTeX-friendly input support and a dedicated math question-type" | [original msg](https://discord.com/channels/1564700211660722243/1575255914355621908/1575255914355621908) |
| [chess-learnharness](https://github.com/Doshhhh/chess-learnharness) | [Doshhhh](https://github.com/Doshhhh) | chess boards in lessons (positions, arrows, move-by-move lines, tasks you solve on the board) and a Chess page to play Stockfish at 400–2800 with move badges, coach comments and a game review | n.a. |
| [LogicCircuitQuestions-lh](https://github.com/JoaoLuz-pixel/LogicCircuitQuestions-lh) | [JoaoLuz-pixel](https://github.com/JoaoLuz-pixel) | "A plugin for learnharness that generates questions where you can create and test logic circuits on the go, just like the coding questions do for code" | [original message](https://discord.com/channels/1564700211660722243/1576541785012965476) |
| [quickgloss](https://github.com/abdhilabs/Quickgloss) | [abdhilabs](https://github.com/abdhilabs) | highlight a word, phrase or sentence in lesson prose to read dictionary senses and a translation into your configured target language; optional DeepL key with a MyMemory fallback, and a `quickgloss_define` tool for teaching agents | n.a. |

## Integrations
| Name | Author(s) | Description | Showcase |
| --- | --- | --- | --- |
| [learnharness-git](https://github.com/heohlee/learnharness-git) | [heohlee](https://github.com/heohlee) | „backup and sync learnharness data using git“ | n.a. |
| [learnharness-anki-bridge](https://github.com/Singh-Mehtab/learnharness-anki-bridge) | [Singh-Mehtab](https://github.com/Singh-Mehtab) | "LearnHarness community plugin: draft Anki cards from your knowledge graph, review them, send through AnkiConnect" | [original msg](https://discord.com/channels/1564700211660722243/1573502198426632312/1573502198426632312) |
| [learnharness-wikipedia](https://github.com/GGabrielDev/learnharness-wikipedia) | [GaboGGamer](https://github.com/GGabrielDev/) | "Small plugin to use wikipedia's free API as a "resource" when using the attach function." | [original msg](https://discord.com/channels/1564700211660722243/1570488896519933952/1574444103557582938) |

## UI/UX
| Name | Author(s) | Description | Showcase |
| --- | --- | --- | --- |
| [learnharness-activity-heatmap](https://github.com/Huskhd/learnharness-activity-heatmap) | [Huskhd](https://github.com/Huskhd) | track your activity with a GitHub-like heat map and stats overview | [original message](https://discord.com/channels/1564700211660722243/1570153219760328704) |
| [learnharness-backdrop](https://github.com/prinxipia/learnharness-backdrop) | [prinxipia](https://github.com/prinxipia) | add a background image to learnharness | [original msg](https://discord.com/channels/1564700211660722243/1565004663445651628/1571172426925215877) |
| [sketch](https://github.com/Jeshroop/learnharness-plugins/tree/main/sketch) | [Jeshroop](https://github.com/Jeshroop) | a lightweight Excalidraw whiteboard for working problems; send a drawing with your answer, or keep it | n.a. |
| [Turn Chime](https://github.com/gabriel-603/turn-chime) | [gabriel-603](https://github.com/gabriel-603) | plays a selectable macOS alert sound when the tutor finishes a reply | n.a. |
| [learnharness-zh-cn-language-pack](https://github.com/zdotta/learnharness-zh-plugin) | [zdotta](https://github.com/zdotta) | Simplified Chinese UI (DOM translation) + Chinese teaching instructions, in-app coverage report and content protection. MIT | n.a. |
| [learnharness-auto-theme](https://github.com/AnDr-WaY/learnharness-auto-theme) | [AnDr-WaY](https://github.com/AnDr-WaY) | "Follows the system light/dark appearance: applies your chosen theme automatically when macOS/Windows/Linux switches — live, no reload, running lessons untouched. Tested on macOS" | n.a. |
| [statistics-learnharness](https://github.com/Doshhhh/statistics-learnharness) (beta) | [Doshhhh](https://github.com/Doshhhh) | learning statistics by topic: a GitHub-style calendar, focused time, answers and weak spots; topics come from your roadmaps and from AI suggestions you confirm | n.a. |
| [paste-images-learnharness](https://github.com/Doshhhh/paste-images-learnharness) (beta) | [Doshhhh](https://github.com/Doshhhh) | paste screenshots (Ctrl+V) or drop images into any session field; they are sent to the model with your message | n.a. |
| [learnharness-usage-tracker](https://github.com/Sarik200809/learnharness-usage-tracker) | [Sarik200809](https://github.com/Sarik200809) | a Usage page for LearnHarness's own model usage: tokens, sessions and API-equivalent cost by day, provider, model and session. Read-only, makes no model calls, refreshes live after each turn | [screenshots](https://github.com/Sarik200809/learnharness-usage-tracker#screenshots) |
| [flowpad](https://github.com/0Beato/flowpad) | [0Beato](https://github.com/0Beato) | "an infinite board inside each session, where you can drop cards and connect them with arrows while you study." | [original msg](https://discord.com/channels/1564700211660722243/1578775413633716296) |
| [learnharness-practice-confetti](https://github.com/itsMeOnli/learnharness-practice-confetti) | [itsMeOnli](https://github.com/itsMeOnli) | confetti from the bottom corners when you solve a practice problem: fires once per problem, only on that session; optional for solved-with-hints; a soft glow instead under reduced motion | n.a. |

## Media
| Name | Author(s) | Description | Showcase |
| --- | --- | --- | --- |
| [learnharness-my-library](https://github.com/qiqt/learnharness-my-library) | [qiqt](https://github.com/qiqt) | Read PDFs, EPUBs, and FB2 books, save highlights and notes, or listen aloud. | [Screenshots](https://github.com/qiqt/learnharness-my-library#screenshots) |
| [learnharness-video-lessons](https://github.com/qiqt/learnharness-video-lessons) | [qiqt](https://github.com/qiqt) | Watch YouTube and local videos, jump to transcript timestamps, and save clips and notes. | n.a. |
| [pdf-viewer](https://github.com/yummy2212cookie/learnharness/tree/exp/pdf-viewer-zero-hooks/plugins/pdf-viewer) | [yummy2212cookie](https://github.com/yummy2212cookie) | Side-by-side PDF viewer with clickable inline citations, passage highlighting, hover previews, `@pdfname` composer autocomplete, highlights/annotations, side questions, and annotated PDF export (zero-hook community version while core-plugin support is in progress; includes prebuilt `dist/`). | n.a. |

## Miscellaneous
| Name | Author(s) | Description | Showcase |
| --- | --- | --- | --- |
| [meme-plugin](https://github.com/808arc/meme-plugin) | [808arc](https://github.com/808arc) | brainrotting inside learnharness 🚬🫩 | n.a. |
| [teto-study-buddy](https://github.com/bozolookingnice/teto-study-buddy) | [bozolookingnice](https://github.com/bozolookingnice) | Kasane Teto study companion that reads lessons and questions aloud in her voice with a lip-synced 3D model highlights each sentence, and tracks reading XP and streaks | [original message](https://discord.com/channels/1564700211660722243/1577929040851898438) |
| [learnharness-plugin-manager](https://github.com/All-Light/learnharness-plugin-manager) | [All-Light](https://github.com/All-Light) | Browse, install and update plugins & themes from this list using from inside the webpage. Also handles some basic plugin conflicts. | [original message](https://discord.com/channels/1564700211660722243/1570488896519933952/1577594554696339488) |

# Themes

> [!IMPORTANT]
> Themes in learnharness are mostly a json file. So far, none of the theme creators have reached the conclusion to upload this json file somewhere outside of a discord chat, where it could easily be overlooked, and lost.
> We can only pray for those poor souls.
> This is why I have added their src to this repo. Please read [this](https://github.com/tn-lorenz/awesome-learnharness/blob/main/themes/README-THEMES.md).

| Name | Author(s) | Showcase |
| --- | --- | --- |
| GitHub dark | .fazuh  | [original message/src](https://discord.com/channels/1564700211660722243/1565004663445651628/1570270218230562837) |
| aetheria | eclyon | [original message/src](https://discord.com/channels/1564700211660722243/1570488896519933952/1571158184389779597) |
| [Ellen Joe](https://github.com/Sarik200809/learnharness-themes/blob/main/themes/ellen-joe.json) | [Sarik200809](https://github.com/Sarik200809) | [repo & screenshots](https://github.com/Sarik200809/learnharness-themes#ellen-joe) |
| [Lavender](https://github.com/Sarik200809/learnharness-themes/blob/main/themes/lavender.json) | [Sarik200809](https://github.com/Sarik200809) | [repo & screenshots](https://github.com/Sarik200809/learnharness-themes#lavender) |
