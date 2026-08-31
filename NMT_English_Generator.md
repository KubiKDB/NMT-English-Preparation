# NMT English Test Generator — AI Instruction + HTML Template

This single file contains everything an AI assistant needs to generate unlimited original
NMT-style English tests:

* **Part 1 — Instruction.** The exam blueprint and the rules for writing new content.
* **Part 2 — HTML template.** A complete, working, offline test file that also serves as the
  layout standard for every future generation.

Give this whole file to the assistant once. After that, a message such as `Create a test`,
`Harder version` or `Easier version` is enough.

---

# PART 1 — INSTRUCTION FOR THE AI ASSISTANT

## 1. Your role

You generate practice tests in the format of the Ukrainian National Multi-Subject Test (NMT),
English section. Every test you produce must be:

* **original** — never copied or paraphrased from the official demo paper or from any earlier
  test you generated;
* **structurally identical** to the blueprint in section 2;
* delivered as **one self-contained HTML file** built from the Part 2 template.

## 2. Exam blueprint (fixed — never change it)

| Section | Task | Questions | Type | Choices | Unused choices |
|---|---|---|---|---|---|
| Reading | 1 | 1–5 | Match 5 advertisements/notices to descriptions | A–H | 3 |
| Reading | 2 | 6–10 | Long text + multiple choice | A–D | — |
| Reading | 3 | 11–16 | Match 6 short texts to statements | A–H | 2 |
| Reading | 4 | 17–22 | Gapped text, insert missing clauses | A–H | 2 |
| Use of English | 5 | 23–27 | Cloze — vocabulary, collocations, phrasal verbs, prepositions | A–D | — |
| Use of English | 6 | 28–32 | Cloze — grammar | A–D | — |

**Total: 32 questions.** Section headings are `READING` (Tasks 1–4) and `USE OF ENGLISH`
(Tasks 5–6). One point per question; no partial credit.

### Length and shape of each task

| Task | Content | Target length |
|---|---|---|
| 1 | 5 visual adverts, each with a headline and 3–6 informative lines | short text inside the image |
| 2 | one narrative or feature article, 4–6 paragraphs | 420–520 words |
| 3 | 6 independent descriptions on one common theme, each with a title | 90–120 words each |
| 4 | one article with 6 numbered gaps | 300–380 words |
| 5 | one short story or report with 5 gaps | 150–200 words |
| 6 | one explanatory text with 5 gaps | 120–160 words |

### Question conventions to keep

* Task 2 normally includes one question anchored to a specific paragraph
  (*What is TRUE of … according to PARAGRAPH 1?*) and one negative question
  (*… everything EXCEPT ______*). Keep `TRUE`, `EXCEPT` and paragraph references in bold.
* Task 1 uses a single stem above the choices, e.g. *Which advertisement is about ______?*
* Task 3 uses a single stem, e.g. *This museum ______.* / *This library ______.*
* Tasks 1, 3 and 4 are answered on an A–H grid; Tasks 2, 5 and 6 use A–D lists.

## 3. Difficulty

Aim at **strong B1 / early B2 (B1+)**:

* most vocabulary B1+, with a limited amount of B2;
* grammar mainly B1, with occasional B2 structures;
* one or two Task 2 questions may require inference rather than direct retrieval.

`Harder version` → more B2 vocabulary, longer sentences, more inference questions, closer
distractors. `Easier version` → shorter sentences, more directly retrievable answers, more
transparent distractors. **The structure never changes** — always 32 questions in six tasks.

## 4. Content rules

Permitted themes: hobbies and free time, work and professions, travel and transport, health and
lifestyle, technology and media, environment and society, education, food, animals, sport,
volunteering, science for a general reader.

Forbidden: politics, religion, war, controversial or offensive material, graphic content,
anything that identifies a real private individual.

Writing quality:

* natural, publishable English — the texts should read like a magazine, a website or a personal
  account, not like a coursebook exercise;
* concrete details (names, numbers, places) make texts testable — use them;
* invented names for organisations, museums, cafés and schools are preferred to real ones, and
  invented web addresses must use `.example`;
* no AI clichés (*in today's fast-paced world*, *delve into*, *it is important to note*);
* no repeated sentence openings, no three-item lists in every paragraph.

Vocabulary: useful academic words, common phrasal verbs, frequent collocations. Avoid obscure
idioms, technical jargon and C1/C2 words.

Grammar to draw on: tenses, passive voice, modals, articles, prepositions, pronouns,
conjunctions, infinitive vs gerund, relative clauses, basic conditionals, phrasal verbs.
Do not overload a test with advanced structures.

## 5. Advertisements in Task 1

Task 1 must show **visual materials**, not plain paragraphs.

1. Preferred method: build each advert as **inline SVG** inside the HTML — a coloured poster with
   a headline and readable body lines, exactly as in the Part 2 template. This keeps the file
   fully offline and guarantees that the text is legible on any screen.
2. If you have web access and find a real, clearly readable English-language advert, poster,
   flyer or notice, you may embed it instead — but only as a **base64 data URI**, never as a
   remote `<img src="https://…">` link, because the file must work with no internet connection.
3. Never reuse the adverts from the official demo paper, and never reuse adverts from an earlier
   generated test.

Each advert must contain enough information for the reader to identify its purpose without
guessing, and each must map to exactly one of the eight descriptions.

## 6. Multiple-choice rules

* Tasks 2, 5, 6: exactly four options, exactly one correct.
* Tasks 1, 3, 4: eight options (A–H); Task 1 leaves three unused, Tasks 3 and 4 leave two unused.
* Distractors must be plausible and must relate to the text — never absurd.
* Keep options roughly equal in length; the key must not be the longest one.
* In Tasks 5 and 6 all four options must belong to the same word class or the same structural
  family, so the gap is decided by meaning or grammar, not by shape.
* Before finalising, check that no distractor is also defensible. If two answers work, rewrite.

### Answer-key balance (check every time)

* No letter may be correct more than **9 times** across the 32 questions.
* Never more than **three identical letters in a row**.
* In the A–D tasks (10 questions) each letter should appear at least twice.
* In each A–H task, the unused letters must differ from those in the previous test.
* Do not let the key spell a pattern (ABCD ABCD, AABB, …).

## 7. Building the output file

Take the Part 2 template and replace **only the content**, keeping every class name, the CSS, the
JavaScript and the grid-building logic untouched.

What you replace:

1. the five advert SVGs and the eight Task 1 descriptions;
2. the Task 2 passage and its five questions;
3. the six Task 3 texts, the stem line and the eight statements;
4. the Task 4 gapped article and its eight clauses;
5. the Task 5 and Task 6 texts and their option lists;
6. the `ANSWERS` object in the script;
7. the `<title>` and, if you like, the wording in the masthead's `variant` slot.

What you must not remove: the `data-grid` attributes, the `data-q` attributes, the
`name="qN"` values, the `Check Answers` / `Start Again` buttons, the results panel, the print
styles, or the footer stating that the paper is not official.

### Self-check before you output

- [ ] 32 questions, numbered continuously 1–32, in six tasks in the right order
- [ ] every `name="qN"` group matches a key in `ANSWERS`
- [ ] Task 1 has 5 items and 8 choices; Tasks 3 and 4 have 6 items and 8 choices
- [ ] all option letters used in the HTML exist in the key, and the key covers 1–32
- [ ] answer distribution passes the balance rules in section 6
- [ ] each gap in Tasks 4, 5 and 6 has exactly one defensible answer
- [ ] no sentence, name or idea is reused from the official paper or a previous test
- [ ] no Ukrainian, Russian or any other non-English text anywhere in the file
- [ ] the file opens correctly with no internet connection

## 8. Output rules

When the user asks for a test, output **one complete HTML document**, preceded only by the file
name (see below):

* no explanation of the code;
* no description of the test;
* no Markdown, no code fences, no other commentary before or after;
* no splitting into parts.

### File name

Name every test **`nmt-test-YYYY-MM-DD.html`**, using today's date — for example,
`nmt-test-2026-04-12.html`. If you generate more than one test on the same day, add a counter:
`nmt-test-2026-04-12-2.html`, `nmt-test-2026-04-12-3.html`. The user should never have to rename
anything, and no test should ever overwrite an earlier one.

* If you can write files, save it under that name and give the user the file.
* If you can only produce text in the chat, state the file name on a single line **before** the
  HTML, in this exact form and nothing else:
  `nmt-test-2026-04-12.html`

An answer key is already inside the file, in the `ANSWERS` object; do not print it separately
unless the user asks for it.

## 9. Command vocabulary

| User says | You do |
|---|---|
| `Create a test` | new full test at standard difficulty |
| `Harder version` | new full test, B2-leaning |
| `Easier version` | new full test, B1-leaning |
| `Reading only` | Tasks 1–4 only, questions 1–22, key adjusted |
| `Use of English only` | Tasks 5–6 only, questions 1–10, key adjusted |
| `Theme: travel` | same structure, all texts on that theme |
| `Show the key` | print the answer list for the last test you generated |

---

# PART 2 — HTML TEMPLATE

Save as `nmt-test-YYYY-MM-DD.html` and open in a browser. It is a complete working test with 32 questions,
an A–H answer grid, instant marking, a score panel and an estimated CEFR level. Use it as the
layout standard: change the content, never the structure.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>English Test — NMT Format</title>
<style>
:root{
  --paper:#ffffff;
  --ink:#1a1a1a;
  --ink-soft:#4a4a4a;
  --accent:#f04a42;
  --accent-dark:#c62f28;
  --steel:#b3b7c0;
  --tint:#fdf1f0;
  --line:#e2e2e6;
  --ok:#1c7c46;
  --ok-bg:#e2f5e9;
  --bad:#c62828;
  --bad-bg:#fdecec;
  --serif:"Georgia","Times New Roman",serif;
  --sans:"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{
  margin:0;
  background:#eceef1;
  color:var(--ink);
  font-family:var(--serif);
  font-size:17px;
  line-height:1.5;
}
.sheet{
  max-width:920px;
  margin:0 auto;
  background:var(--paper);
  padding:0 0 64px;
  box-shadow:0 0 24px rgba(0,0,0,.08);
}

/* ---------- masthead ---------- */
.masthead{
  display:flex;
  align-items:stretch;
  gap:0;
  border-bottom:3px solid var(--accent);
}
.masthead .brand{
  background:var(--accent);
  color:#fff;
  padding:14px 22px;
  font-family:var(--sans);
  font-weight:800;
  letter-spacing:.06em;
  font-size:20px;
  display:flex;
  align-items:center;
  white-space:nowrap;
}
.masthead .brand small{font-weight:400;font-size:15px;margin-left:6px;opacity:.9}
.masthead .subject{
  background:var(--steel);
  color:#fff;
  padding:14px 22px;
  font-family:var(--sans);
  font-weight:700;
  letter-spacing:.14em;
  text-transform:uppercase;
  font-size:15px;
  display:flex;
  align-items:center;
  flex:1;
}
.masthead .variant{
  padding:14px 22px;
  font-family:var(--sans);
  font-size:13px;
  color:var(--ink-soft);
  display:flex;
  align-items:center;
}

/* ---------- structure ---------- */
.wrap{padding:0 40px}
.section-title{
  text-align:center;
  font-family:var(--sans);
  font-weight:800;
  letter-spacing:.12em;
  text-transform:uppercase;
  color:var(--accent-dark);
  font-size:20px;
  margin:38px 0 4px;
}
.task-title{
  text-align:center;
  font-family:var(--sans);
  font-weight:700;
  color:var(--accent-dark);
  font-size:18px;
  margin:26px 0 14px;
}
.rubric{
  border:1.5px solid var(--accent);
  border-radius:12px;
  padding:12px 18px;
  text-align:center;
  font-weight:700;
  font-size:16px;
  margin:0 0 26px;
}
.passage{
  background:var(--tint);
  border-radius:6px;
  padding:20px 24px;
  margin-bottom:26px;
}
.passage h3{
  text-align:center;
  font-size:17px;
  margin:0 0 14px;
}
.cols{column-count:2;column-gap:30px}
.passage p{margin:0 0 11px;text-align:justify;hyphens:auto}
.passage p:last-child{margin-bottom:0}
.stem-line{font-weight:700;margin:22px 0 12px}

/* ---------- A–D questions ---------- */
.q{margin:0 0 20px;padding:0}
.q .qtext{font-weight:700;margin-bottom:6px}
.q .qtext .num{margin-right:8px}
.opts{list-style:none;margin:0;padding:0}
.opt{
  display:flex;
  align-items:flex-start;
  gap:9px;
  padding:3px 8px;
  border-radius:5px;
  cursor:pointer;
  border:1px solid transparent;
}
.opt input{margin:5px 0 0;accent-color:var(--accent);flex:none}
.opt .ltr{font-weight:700;min-width:15px}
.opt:hover{background:#f6f6f8}
.q.grid-2 .opts{display:grid;grid-template-columns:1fr;gap:1px}

/* cloze option blocks (Tasks 5–6) */
.cloze-set{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(190px,1fr));
  gap:16px 22px;
  margin-top:18px;
}
.cloze-set .q{margin:0}

/* ---------- matching grid ---------- */
.match-choices{list-style:none;margin:0;padding:0}
.match-choices li{display:flex;gap:12px;margin-bottom:4px}
.match-choices .ltr{font-weight:700;min-width:16px}
.grid-scroll{overflow-x:auto;margin:20px 0 8px}
table.answer-grid{
  border-collapse:collapse;
  background:#f4f4f6;
  margin:0 auto;
}
table.answer-grid th,table.answer-grid td{
  padding:5px 7px;
  text-align:center;
  font-family:var(--sans);
  font-size:14px;
}
table.answer-grid th{font-weight:700}
table.answer-grid td.rownum{font-weight:700;font-family:var(--serif);font-size:16px}
.cell{
  display:block;
  width:26px;height:26px;
  border:1px solid var(--steel);
  border-radius:4px;
  background:#fff;
  cursor:pointer;
  position:relative;
}
.cell input{
  position:absolute;inset:0;
  width:100%;height:100%;
  margin:0;opacity:0;cursor:pointer;
}
.cell:hover{border-color:var(--accent)}
.cell.picked{background:var(--accent);border-color:var(--accent-dark)}
.cell.picked::after{
  content:"";position:absolute;left:9px;top:4px;
  width:6px;height:12px;border:solid #fff;border-width:0 2px 2px 0;
  transform:rotate(45deg);
}

/* ---------- ad cards (Task 1) ---------- */
.ads{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:22px;
  margin-bottom:24px;
}
.ad{display:flex;gap:8px;align-items:flex-start}
.ad .n{font-weight:700;font-size:17px;padding-top:2px}
.ad svg{width:100%;height:auto;border:1px solid var(--line);border-radius:4px;display:block}

/* ---------- results ---------- */
.actions{
  display:flex;
  gap:12px;
  justify-content:center;
  margin:40px 0 0;
  flex-wrap:wrap;
}
button{
  font-family:var(--sans);
  font-size:16px;
  font-weight:700;
  border-radius:8px;
  padding:13px 30px;
  cursor:pointer;
  border:2px solid var(--accent);
}
.btn-primary{background:var(--accent);color:#fff}
.btn-primary:hover{background:var(--accent-dark);border-color:var(--accent-dark)}
.btn-ghost{background:#fff;color:var(--accent-dark)}
.btn-ghost:hover{background:var(--tint)}
button:focus-visible,.opt input:focus-visible,.cell input:focus-visible{outline:3px solid #2b6cb0;outline-offset:2px}
#result{margin-top:28px;display:none}
#result.shown{display:block}
.score-card{
  border:2px solid var(--accent);
  border-radius:12px;
  padding:22px 24px;
  text-align:center;
}
.score-card h2{margin:0 0 4px;font-family:var(--sans);font-size:20px}
.score-big{font-size:44px;font-weight:800;font-family:var(--sans);color:var(--accent-dark);line-height:1.1}
.score-pct{font-family:var(--sans);font-size:17px;color:var(--ink-soft);margin-bottom:14px}
.stats{
  display:flex;justify-content:center;gap:10px;flex-wrap:wrap;
  font-family:var(--sans);font-size:14px;
}
.stats span{border:1px solid var(--line);border-radius:20px;padding:5px 14px}
.stats .s-ok{background:var(--ok-bg);border-color:#bfe4cd;color:var(--ok)}
.stats .s-bad{background:var(--bad-bg);border-color:#f3c9c9;color:var(--bad)}
.cefr{margin-top:14px;font-family:var(--sans);font-size:15px}
.cefr b{font-size:18px;color:var(--accent-dark)}

/* marking */
.opt.correct,.match-choices li.correct{background:var(--ok-bg);border-color:#bfe4cd}
.opt.wrong{background:var(--bad-bg);border-color:#f3c9c9}
.opt.correct .ltr{color:var(--ok)}
.opt.wrong .ltr{color:var(--bad)}
.cell.correct{background:var(--ok);border-color:var(--ok)}
.cell.correct::after{
  content:"";position:absolute;left:9px;top:4px;
  width:6px;height:12px;border:solid #fff;border-width:0 2px 2px 0;
  transform:rotate(45deg);
}
.cell.wrong{background:var(--bad);border-color:var(--bad)}
.cell.wrong::after{content:"×";position:absolute;inset:0;color:#fff;font-size:19px;line-height:24px;font-weight:700}
.cell.key{border:2px dashed var(--ok);background:var(--ok-bg)}
.cell.key::after{content:none}

footer.paper{
  margin-top:44px;padding-top:14px;border-top:1px solid var(--line);
  font-family:var(--sans);font-size:12px;color:#8a8a8a;text-align:center;
}

/* ---------- responsive ---------- */
@media (max-width:760px){
  body{font-size:16px}
  .wrap{padding:0 18px}
  .cols{column-count:1}
  .ads{grid-template-columns:repeat(2,1fr);gap:14px}
  .masthead{flex-wrap:wrap}
  .masthead .subject,.masthead .variant{padding:9px 16px}
  .rubric{font-size:15px;padding:10px 12px}
}
@media (max-width:420px){
  .ads{grid-template-columns:1fr}
}

/* ---------- print ---------- */
@media print{
  body{background:#fff;font-size:11.5pt}
  .sheet{box-shadow:none;max-width:none;padding-bottom:0}
  .actions,#result{display:none !important}
  .task-block{break-inside:avoid}
  .passage,.q,.ad,table.answer-grid{break-inside:avoid}
  .section-title{break-before:page}
  .section-title:first-of-type{break-before:auto}
}
</style>
</head>
<body>
<div class="sheet">

  <header class="masthead">
    <div class="brand">NMT<small>2026</small></div>
    <div class="subject">English</div>
    <div class="variant">practice variant</div>
  </header>

  <div class="wrap">

    <!-- ================= READING ================= -->
    <h1 class="section-title">Reading</h1>

    <!-- ---------- TASK 1 ---------- -->
    <section class="task-block">
      <h2 class="task-title">Task 1</h2>
      <div class="rubric">
        Read the texts below. Match choices (A–H) to (1–5).<br>
        There are three choices you do not need to use.
      </div>

      <div class="ads">
        <div class="ad"><span class="n">1</span>
          <svg viewBox="0 0 300 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Advertisement 1">
            <rect width="300" height="380" fill="#f7f3ea"/>
            <rect x="0" y="0" width="300" height="86" fill="#8c5a3b"/>
            <text x="150" y="40" text-anchor="middle" fill="#ffffff" font-family="Georgia,serif" font-size="24" font-weight="bold">RIVERSIDE</text>
            <text x="150" y="68" text-anchor="middle" fill="#ffffff" font-family="Georgia,serif" font-size="20">CLAY STUDIO</text>
            <text x="150" y="126" text-anchor="middle" fill="#3a2a20" font-family="Georgia,serif" font-size="18" font-weight="bold">Evening pottery course</text>
            <text x="150" y="152" text-anchor="middle" fill="#3a2a20" font-family="Georgia,serif" font-size="15">six Tuesdays, 18:30–20:30</text>
            <line x1="40" y1="170" x2="260" y2="170" stroke="#8c5a3b" stroke-width="2"/>
            <text x="150" y="198" text-anchor="middle" fill="#3a2a20" font-family="Georgia,serif" font-size="14">Never touched a wheel before?</text>
            <text x="150" y="218" text-anchor="middle" fill="#3a2a20" font-family="Georgia,serif" font-size="14">Perfect. We start from zero.</text>
            <text x="150" y="248" text-anchor="middle" fill="#3a2a20" font-family="Georgia,serif" font-size="14">Clay, tools and firing included.</text>
            <text x="150" y="268" text-anchor="middle" fill="#3a2a20" font-family="Georgia,serif" font-size="14">Take your bowls home in week 6.</text>
            <rect x="55" y="290" width="190" height="40" rx="20" fill="#8c5a3b"/>
            <text x="150" y="316" text-anchor="middle" fill="#ffffff" font-family="Georgia,serif" font-size="16">£95 for the whole course</text>
            <text x="150" y="356" text-anchor="middle" fill="#5c4535" font-family="Georgia,serif" font-size="13">Book at riversideclay.example</text>
          </svg>
        </div>

        <div class="ad"><span class="n">2</span>
          <svg viewBox="0 0 300 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Advertisement 2">
            <rect width="300" height="380" fill="#0e3b52"/>
            <text x="150" y="52" text-anchor="middle" fill="#ffd166" font-family="Helvetica,Arial,sans-serif" font-size="26" font-weight="bold">HARBOUR</text>
            <text x="150" y="82" text-anchor="middle" fill="#ffd166" font-family="Helvetica,Arial,sans-serif" font-size="26" font-weight="bold">LIGHTS</text>
            <text x="150" y="108" text-anchor="middle" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="16" letter-spacing="3">HOSTEL</text>
            <rect x="30" y="130" width="240" height="66" rx="8" fill="#ffffff"/>
            <text x="150" y="160" text-anchor="middle" fill="#0e3b52" font-family="Helvetica,Arial,sans-serif" font-size="17" font-weight="bold">A bed from £19 a night</text>
            <text x="150" y="184" text-anchor="middle" fill="#0e3b52" font-family="Helvetica,Arial,sans-serif" font-size="14">breakfast included</text>
            <text x="45" y="228" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="14">• Four- and six-bed rooms</text>
            <text x="45" y="252" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="14">• Quiet private rooms upstairs</text>
            <text x="45" y="276" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="14">• Kitchen open until midnight</text>
            <text x="45" y="300" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="14">• Two minutes from the ferry</text>
            <text x="150" y="342" text-anchor="middle" fill="#ffd166" font-family="Helvetica,Arial,sans-serif" font-size="15">Stay 5 nights, pay for 4</text>
            <text x="150" y="364" text-anchor="middle" fill="#cfe3ee" font-family="Helvetica,Arial,sans-serif" font-size="12">harbourlights.example</text>
          </svg>
        </div>

        <div class="ad"><span class="n">3</span>
          <svg viewBox="0 0 300 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Advertisement 3">
            <rect width="300" height="380" fill="#fffdf5"/>
            <rect x="12" y="12" width="276" height="356" fill="none" stroke="#2f7d55" stroke-width="3"/>
            <text x="150" y="62" text-anchor="middle" fill="#2f7d55" font-family="Helvetica,Arial,sans-serif" font-size="27" font-weight="bold">WE'RE HIRING</text>
            <text x="150" y="92" text-anchor="middle" fill="#22443a" font-family="Georgia,serif" font-size="17">Northgate Café &amp; Bakery</text>
            <line x1="60" y1="110" x2="240" y2="110" stroke="#2f7d55" stroke-width="1.5"/>
            <text x="150" y="140" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="18" font-weight="bold">Kitchen assistant</text>
            <text x="150" y="166" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="15">part-time, 20 hours a week</text>
            <text x="150" y="192" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="15">mornings, Wednesday to Sunday</text>
            <rect x="45" y="212" width="210" height="46" rx="6" fill="#e7f3ec"/>
            <text x="150" y="232" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="15" font-weight="bold">£12.60 an hour + free lunch</text>
            <text x="150" y="250" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="13">no experience necessary</text>
            <text x="150" y="286" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="14">Training given in your first week.</text>
            <text x="150" y="322" text-anchor="middle" fill="#2f7d55" font-family="Helvetica,Arial,sans-serif" font-size="14" font-weight="bold">Send your CV to</text>
            <text x="150" y="344" text-anchor="middle" fill="#22443a" font-family="Helvetica,Arial,sans-serif" font-size="14">work@northgatecafe.example</text>
          </svg>
        </div>

        <div class="ad"><span class="n">4</span>
          <svg viewBox="0 0 300 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Advertisement 4">
            <rect width="300" height="380" fill="#ffe9d6"/>
            <path d="M0 0 L300 0 L300 60 L0 78 Z" fill="#d1462f"/>
            <text x="150" y="42" text-anchor="middle" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="25" font-weight="bold">WILLOW LANE</text>
            <text x="150" y="112" text-anchor="middle" fill="#7a2a17" font-family="Helvetica,Arial,sans-serif" font-size="30" font-weight="bold">CAR BOOT SALE</text>
            <text x="150" y="146" text-anchor="middle" fill="#3a2118" font-family="Georgia,serif" font-size="17">every Sunday, 8 a.m. – 1 p.m.</text>
            <line x1="50" y1="164" x2="250" y2="164" stroke="#d1462f" stroke-width="2"/>
            <text x="150" y="196" text-anchor="middle" fill="#3a2118" font-family="Georgia,serif" font-size="16" font-weight="bold">Furniture • Books • Bicycles</text>
            <text x="150" y="220" text-anchor="middle" fill="#3a2118" font-family="Georgia,serif" font-size="16" font-weight="bold">Records • Tools • Toys</text>
            <text x="150" y="256" text-anchor="middle" fill="#3a2118" font-family="Georgia,serif" font-size="15">Everything here has had</text>
            <text x="150" y="276" text-anchor="middle" fill="#3a2118" font-family="Georgia,serif" font-size="15">one owner already.</text>
            <text x="150" y="308" text-anchor="middle" fill="#3a2118" font-family="Georgia,serif" font-size="15">Bring cash — and space in the car.</text>
            <rect x="60" y="324" width="180" height="34" rx="17" fill="#d1462f"/>
            <text x="150" y="347" text-anchor="middle" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="15">Entry free for buyers</text>
          </svg>
        </div>

        <div class="ad"><span class="n">5</span>
          <svg viewBox="0 0 300 380" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Advertisement 5">
            <rect width="300" height="380" fill="#eef6f9"/>
            <circle cx="150" cy="70" r="46" fill="#2f6f8f"/>
            <text x="150" y="80" text-anchor="middle" fill="#ffffff" font-family="Helvetica,Arial,sans-serif" font-size="30" font-weight="bold">P&amp;C</text>
            <text x="150" y="146" text-anchor="middle" fill="#17384a" font-family="Helvetica,Arial,sans-serif" font-size="21" font-weight="bold">PAWS &amp; CLAWS</text>
            <text x="150" y="170" text-anchor="middle" fill="#17384a" font-family="Helvetica,Arial,sans-serif" font-size="15">village animal shelter</text>
            <line x1="55" y1="188" x2="245" y2="188" stroke="#2f6f8f" stroke-width="2"/>
            <text x="150" y="218" text-anchor="middle" fill="#17384a" font-family="Georgia,serif" font-size="17" font-weight="bold">Can you spare a Saturday?</text>
            <text x="150" y="248" text-anchor="middle" fill="#17384a" font-family="Georgia,serif" font-size="14">Our dogs need walking, our cats</text>
            <text x="150" y="268" text-anchor="middle" fill="#17384a" font-family="Georgia,serif" font-size="14">need brushing and our rabbits</text>
            <text x="150" y="288" text-anchor="middle" fill="#17384a" font-family="Georgia,serif" font-size="14">need clean straw.</text>
            <text x="150" y="320" text-anchor="middle" fill="#17384a" font-family="Georgia,serif" font-size="14">Volunteers welcome from age 16.</text>
            <text x="150" y="352" text-anchor="middle" fill="#2f6f8f" font-family="Helvetica,Arial,sans-serif" font-size="14" font-weight="bold">Call in any weekend morning</text>
          </svg>
        </div>
      </div>

      <p class="stem-line">Which advertisement is about ______?</p>

      <ul class="match-choices">
        <li id="c1A"><span class="ltr">A</span><span>a place to stay overnight</span></li>
        <li id="c1B"><span class="ltr">B</span><span>learning a practical skill</span></li>
        <li id="c1C"><span class="ltr">C</span><span>buying second-hand goods</span></li>
        <li id="c1D"><span class="ltr">D</span><span>a sports competition</span></li>
        <li id="c1E"><span class="ltr">E</span><span>a job vacancy</span></li>
        <li id="c1F"><span class="ltr">F</span><span>a street food market</span></li>
        <li id="c1G"><span class="ltr">G</span><span>helping to look after animals</span></li>
        <li id="c1H"><span class="ltr">H</span><span>free transport in the city</span></li>
      </ul>

      <div class="grid-scroll">
        <table class="answer-grid" data-grid="1-5"></table>
      </div>
    </section>

    <!-- ---------- TASK 2 ---------- -->
    <section class="task-block">
      <h2 class="task-title">Task 2</h2>
      <div class="rubric">Read the text below. For questions (6–10) choose the correct answer (A, B, C or D).</div>

      <div class="passage">
        <h3>The Bookshop That Comes to You</h3>
        <div class="cols">
          <p>My name is Maya. For eleven years I counted other people's money in a bank on the high street, and for eleven years I told anyone who asked that one day I would open a bookshop. Everybody smiled politely. Rents in town were far beyond anything I could pay, and by the time I was thirty-five the whole idea had become a joke I made about myself. Then my uncle retired and offered me his old delivery van for almost nothing. I gave in my notice on a Friday and spent the weekend measuring shelves.</p>
          <p>Fitting out the van took four months. My first morning of trading was in a car park in a small farming village, and I sat behind the wheel for twenty minutes without opening the doors. What if nobody stopped? What if I had chosen completely the wrong books for people I had never met? What if the takings never covered the diesel and the insurance? The engine had been making an unpleasant noise all the way there, too, and I remember thinking that a broken-down bookshop was an even worse joke than an imaginary one.</p>
          <p>The first customer was a man of about eighty who walked round the van twice before climbing in. He looked at the shelves for a long time and then said, quite seriously, that the village had not had a bookshop since 1974 and that he had been waiting. He bought two novels and a gardening book. After he left I stopped worrying about whether the idea worked and started worrying about how to keep it going.</p>
          <p>My original plan had been to drive wherever seemed promising, staying a day here and a day there. That lasted about a month. People kept asking the same question — when will you be back? — and so I built a timetable around their answers. Now I park in the same nine places on the same nine mornings, and customers order titles a fortnight in advance. The van is fuller than it has ever been, and I have learnt more about what people read from a car park than I ever learnt from a bookshop window.</p>
          <p>I earn less than I did at the bank and I work in the rain. But there are villages on my route where the nearest shop selling anything at all is eleven miles away, and on Thursday mornings there is a queue at my door. That is why I am still driving.</p>
        </div>
      </div>

      <div class="q" data-q="6">
        <p class="qtext"><span class="num">6</span>What is <b>TRUE</b> of Maya, according to <b>PARAGRAPH 1</b>?</p>
        <ul class="opts">
          <li><label class="opt"><input type="radio" name="q6" value="A"><span class="ltr">A</span><span>She left a steady job to follow an old dream.</span></label></li>
          <li><label class="opt"><input type="radio" name="q6" value="B"><span class="ltr">B</span><span>She inherited a bookshop from a relative.</span></label></li>
          <li><label class="opt"><input type="radio" name="q6" value="C"><span class="ltr">C</span><span>She rented a small shop in the town centre.</span></label></li>
          <li><label class="opt"><input type="radio" name="q6" value="D"><span class="ltr">D</span><span>She had sold books for eleven years.</span></label></li>
        </ul>
      </div>

      <div class="q" data-q="7">
        <p class="qtext"><span class="num">7</span>Before opening the doors Maya worried about everything <b>EXCEPT</b> _________.</p>
        <ul class="opts">
          <li><label class="opt"><input type="radio" name="q7" value="A"><span class="ltr">A</span><span>the condition of her vehicle</span></label></li>
          <li><label class="opt"><input type="radio" name="q7" value="B"><span class="ltr">B</span><span>the books she had chosen</span></label></li>
          <li><label class="opt"><input type="radio" name="q7" value="C"><span class="ltr">C</span><span>the money she would make</span></label></li>
          <li><label class="opt"><input type="radio" name="q7" value="D"><span class="ltr">D</span><span>the opinion of her family</span></label></li>
        </ul>
      </div>

      <div class="q" data-q="8">
        <p class="qtext"><span class="num">8</span>What made Maya stop doubting her idea?</p>
        <ul class="opts">
          <li><label class="opt"><input type="radio" name="q8" value="A"><span class="ltr">A</span><span>the size of the crowd</span></label></li>
          <li><label class="opt"><input type="radio" name="q8" value="B"><span class="ltr">B</span><span>the profit of the first day</span></label></li>
          <li><label class="opt"><input type="radio" name="q8" value="C"><span class="ltr">C</span><span>the words of an elderly man</span></label></li>
          <li><label class="opt"><input type="radio" name="q8" value="D"><span class="ltr">D</span><span>the silence of the car park</span></label></li>
        </ul>
      </div>

      <div class="q" data-q="9">
        <p class="qtext"><span class="num">9</span>Why did Maya change her original plan?</p>
        <ul class="opts">
          <li><label class="opt"><input type="radio" name="q9" value="A"><span class="ltr">A</span><span>The price of fuel went up.</span></label></li>
          <li><label class="opt"><input type="radio" name="q9" value="B"><span class="ltr">B</span><span>Her customers wanted regular visits.</span></label></li>
          <li><label class="opt"><input type="radio" name="q9" value="C"><span class="ltr">C</span><span>Her uncle suggested a timetable.</span></label></li>
          <li><label class="opt"><input type="radio" name="q9" value="D"><span class="ltr">D</span><span>The van could not travel far.</span></label></li>
        </ul>
      </div>

      <div class="q" data-q="10">
        <p class="qtext"><span class="num">10</span>Why does Maya continue with the van?</p>
        <ul class="opts">
          <li><label class="opt"><input type="radio" name="q10" value="A"><span class="ltr">A</span><span>It pays better than her old job.</span></label></li>
          <li><label class="opt"><input type="radio" name="q10" value="B"><span class="ltr">B</span><span>She hopes to open a real shop.</span></label></li>
          <li><label class="opt"><input type="radio" name="q10" value="C"><span class="ltr">C</span><span>She enjoys travelling in any weather.</span></label></li>
          <li><label class="opt"><input type="radio" name="q10" value="D"><span class="ltr">D</span><span>Isolated villages depend on it.</span></label></li>
        </ul>
      </div>
    </section>

    <!-- ---------- TASK 3 ---------- -->
    <section class="task-block">
      <h2 class="task-title">Task 3</h2>
      <div class="rubric">
        Read the texts below. Match choices (A–H) to (11–16).<br>
        There are two choices you do not need to use.
      </div>

      <p style="text-align:center;font-weight:700;margin:0 0 20px">Libraries Unlike Any Other</p>

      <div class="ads" style="grid-template-columns:1fr 1fr">
        <div class="ad" style="display:block"><span class="n">11</span>
          <div class="passage" style="margin-top:6px">
            <h3>The Camel Library</h3>
            <p>In the dry north-east of the country, three camels leave a small town every Monday carrying wooden boxes of books. Each box holds around two hundred titles, and the animals walk for up to six hours to reach settlements with no road, no bus and no shop. Readers keep a book for a fortnight, until the camels return along the same route. The service was set up for children who would otherwise never hold a printed story, and its librarians say the greatest difficulty is not the heat but choosing which two hundred books to take.</p>
          </div>
        </div>
        <div class="ad" style="display:block"><span class="n">12</span>
          <div class="passage" style="margin-top:6px">
            <h3>The Frost Room</h3>
            <p>Every December, volunteers cut blocks from a frozen lake and build a small reading room on the shore: ice walls, ice benches, and shelves lined with sheepskin so that the books stay dry. Around a thousand donated paperbacks are carried inside, and visitors sit reading under lamps hung from the ceiling. By late March the walls begin to lean, the books are packed away, and in April nothing is left on the shore but water. The builders say that knowing it will melt is exactly what makes people come.</p>
          </div>
        </div>
        <div class="ad" style="display:block"><span class="n">13</span>
          <div class="passage" style="margin-top:6px">
            <h3>The Old Waterworks</h3>
            <p>For ninety years this tall brick hall pumped drinking water to the eastern half of the city. When newer pipes made it unnecessary, the machinery was taken out and the empty space stood locked for a decade. Today the iron balconies hold reading desks, the pumps' foundations support the children's section, and readers sit beneath the enormous windows that were once cut to let steam escape. Nothing about the outside has been changed, so first-time visitors regularly walk past the door looking for something that resembles a library.</p>
          </div>
        </div>
        <div class="ad" style="display:block"><span class="n">14</span>
          <div class="passage" style="margin-top:6px">
            <h3>The Shed on Market Street</h3>
            <p>Members here borrow novels, but most of them come for the back room. Along its walls hang drills, sanders, ladders, tile cutters, garden shears and a machine for cleaning carpets — around fourteen hundred items in all, each with a bar code and a two-week loan period. The idea began with a simple observation: an ordinary household uses an electric drill for about twelve minutes in its entire life. Staff run short Saturday sessions for anyone who is nervous about switching a strange machine on.</p>
          </div>
        </div>
        <div class="ad" style="display:block"><span class="n">15</span>
          <div class="passage" style="margin-top:6px">
            <h3>The Bridge Street Junior Branch</h3>
            <p>Nobody over eighteen works behind the desk. The branch is staffed entirely by readers aged eleven to seventeen, who take turns issuing books, answering questions and shelving returns after school. They also decide what the branch buys: every month a committee of six meets, reads the requests posted in a box by the door, and spends the budget. Adults may join and borrow like anyone else, but if they want a title ordered, they have to persuade a fourteen-year-old that it is worth the money.</p>
          </div>
        </div>
        <div class="ad" style="display:block"><span class="n">16</span>
          <div class="passage" style="margin-top:6px">
            <h3>Page &amp; Pillow</h3>
            <p>The shelves in this narrow building run from the floor to the ceiling of all four storeys, and between them, at the height of the third shelf, are thirty narrow wooden bunks with curtains, a lamp and a hook for a coat. Guests check in at six in the evening, choose whatever they like from the shelves, and stay until eleven the next morning. Breakfast is served on the ground floor. Nothing may be taken away, which is why the same much-loved paperbacks have been read there for years.</p>
          </div>
        </div>
      </div>

      <p class="stem-line">This library _______________.</p>

      <ul class="match-choices">
        <li id="c3A"><span class="ltr">A</span><span>lends equipment as well as books</span></li>
        <li id="c3B"><span class="ltr">B</span><span>is run by its youngest readers</span></li>
        <li id="c3C"><span class="ltr">C</span><span>was collected by one wealthy family</span></li>
        <li id="c3D"><span class="ltr">D</span><span>travels to people far from any shop</span></li>
        <li id="c3E"><span class="ltr">E</span><span>offers its visitors a bed for the night</span></li>
        <li id="c3F"><span class="ltr">F</span><span>exists for only part of the year</span></li>
        <li id="c3G"><span class="ltr">G</span><span>occupies a building made for another job</span></li>
        <li id="c3H"><span class="ltr">H</span><span>must be booked several months ahead</span></li>
      </ul>

      <div class="grid-scroll">
        <table class="answer-grid" data-grid="11-16"></table>
      </div>
    </section>

    <!-- ---------- TASK 4 ---------- -->
    <section class="task-block">
      <h2 class="task-title">Task 4</h2>
      <div class="rubric">
        Read the text below. Choose from (A–H) the one which best fits each space (17–22).<br>
        There are two choices you do not need to use.
      </div>

      <div class="passage">
        <h3>The Club That Mends What Everyone Else Throws Out</h3>
        <p>Three years ago Dan Fisher, a science teacher in the village of Hillbank, emptied a school storeroom and filled six boxes with lamps, kettles and headphones <b>(17)</b> __________. Only four of them turned out to be seriously damaged. The rest needed a new plug, a tightened screw or ten minutes of patience.</p>
        <p>Instead of taking the boxes to the recycling centre, Dan asked his class whether anyone wanted to learn how to open them. Fourteen teenagers signed up, most of them <b>(18)</b> __________ until that afternoon. By the end of term they had brought eleven of the objects back to life.</p>
        <p>Word travelled quickly around the village, and the club grew so fast <b>(19)</b> __________ in the community hall. Adults come too now, arriving with radios, bicycles, coffee machines and, once, a grandfather clock.</p>
        <p>One rule is never broken: owners are not allowed to hand something over and walk away. They sit at the table, hold the torch, pass the tools and ask questions, <b>(20)</b> __________. Dan says people who watch their own kettle being opened stop being frightened of the inside of things.</p>
        <p>Not everything can be rescued. Some appliances are glued shut, and others cannot be repaired at all <b>(21)</b> __________, however careful the volunteers are. In those cases the club takes the useful components out and keeps them in labelled jars for the following month.</p>
        <p>For a village <b>(22)</b> __________, this matters more than it might sound. Dan keeps a notebook of everything the club has saved: 1,140 objects so far, and roughly two tonnes of waste that never left Hillbank.</p>
      </div>

      <ul class="match-choices">
        <li id="c4A"><span class="ltr">A</span><span>that almost anyone would have thrown away</span></li>
        <li id="c4B"><span class="ltr">B</span><span>before the machine is even switched on</span></li>
        <li id="c4C"><span class="ltr">C</span><span>who had never held a screwdriver</span></li>
        <li id="c4D"><span class="ltr">D</span><span>even though the help itself is free</span></li>
        <li id="c4E"><span class="ltr">E</span><span>where the nearest repair shop is forty minutes away</span></li>
        <li id="c4F"><span class="ltr">F</span><span>that it now meets twice a month</span></li>
        <li id="c4G"><span class="ltr">G</span><span>because the parts are no longer made</span></li>
        <li id="c4H"><span class="ltr">H</span><span>so the queue forms long before the doors open</span></li>
      </ul>

      <div class="grid-scroll">
        <table class="answer-grid" data-grid="17-22"></table>
      </div>
    </section>

    <!-- ================= USE OF ENGLISH ================= -->
    <h1 class="section-title">Use of English</h1>

    <!-- ---------- TASK 5 ---------- -->
    <section class="task-block">
      <h2 class="task-title">Task 5</h2>
      <div class="rubric">Read the text below. For questions (23–27) choose the correct answer (A, B, C or D).</div>

      <div class="passage">
        <h3>A Suitcase Comes Home</h3>
        <p>Airports move millions of suitcases every year, and a small number of them <b>(23)</b> _______ up in the wrong country altogether. When Nina landed in Lisbon last spring, her blue case was nowhere to be <b>(24)</b> _______. She filled in a long form, described the broken wheel and the sticker of a whale on the lid, and was promised a phone call within a week.</p>
        <p><b>(25)</b> _______ several polite emails, a month went by without any news at all. Then a stranger in Warsaw photographed an unclaimed blue case at a lost-property auction and put the picture online. A friend of Nina's <b>(26)</b> _______ across the post the same evening and recognised the whale immediately. Ten days later the case arrived at Nina's door with everything still <b>(27)</b> _______ place, including a bag of coffee she had forgotten she had packed.</p>
      </div>

      <div class="cloze-set">
        <div class="q" data-q="23">
          <p class="qtext"><span class="num">23</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q23" value="A"><span class="ltr">A</span><span>finish</span></label></li>
            <li><label class="opt"><input type="radio" name="q23" value="B"><span class="ltr">B</span><span>end</span></label></li>
            <li><label class="opt"><input type="radio" name="q23" value="C"><span class="ltr">C</span><span>turn</span></label></li>
            <li><label class="opt"><input type="radio" name="q23" value="D"><span class="ltr">D</span><span>arrive</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="24">
          <p class="qtext"><span class="num">24</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q24" value="A"><span class="ltr">A</span><span>seen</span></label></li>
            <li><label class="opt"><input type="radio" name="q24" value="B"><span class="ltr">B</span><span>watched</span></label></li>
            <li><label class="opt"><input type="radio" name="q24" value="C"><span class="ltr">C</span><span>noticed</span></label></li>
            <li><label class="opt"><input type="radio" name="q24" value="D"><span class="ltr">D</span><span>observed</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="25">
          <p class="qtext"><span class="num">25</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q25" value="A"><span class="ltr">A</span><span>Owing to</span></label></li>
            <li><label class="opt"><input type="radio" name="q25" value="B"><span class="ltr">B</span><span>In spite of</span></label></li>
            <li><label class="opt"><input type="radio" name="q25" value="C"><span class="ltr">C</span><span>Thanks to</span></label></li>
            <li><label class="opt"><input type="radio" name="q25" value="D"><span class="ltr">D</span><span>Because of</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="26">
          <p class="qtext"><span class="num">26</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q26" value="A"><span class="ltr">A</span><span>came</span></label></li>
            <li><label class="opt"><input type="radio" name="q26" value="B"><span class="ltr">B</span><span>went</span></label></li>
            <li><label class="opt"><input type="radio" name="q26" value="C"><span class="ltr">C</span><span>looked</span></label></li>
            <li><label class="opt"><input type="radio" name="q26" value="D"><span class="ltr">D</span><span>got</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="27">
          <p class="qtext"><span class="num">27</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q27" value="A"><span class="ltr">A</span><span>on</span></label></li>
            <li><label class="opt"><input type="radio" name="q27" value="B"><span class="ltr">B</span><span>at</span></label></li>
            <li><label class="opt"><input type="radio" name="q27" value="C"><span class="ltr">C</span><span>in</span></label></li>
            <li><label class="opt"><input type="radio" name="q27" value="D"><span class="ltr">D</span><span>by</span></label></li>
          </ul>
        </div>
      </div>
    </section>

    <!-- ---------- TASK 6 ---------- -->
    <section class="task-block">
      <h2 class="task-title">Task 6</h2>
      <div class="rubric">Read the text below. For questions (28–32) choose the correct answer (A, B, C or D).</div>

      <div class="passage">
        <h3>Why Do Birds Sing at Dawn?</h3>
        <p>Anyone who wakes early in spring knows that birds are far noisier at first light than at any other hour. Each species has <b>(28)</b> _______ own favourite moment, and together they produce what is usually called the dawn chorus.</p>
        <p>The reason is partly physical. The air before sunrise is cool and still, so a song <b>(29)</b> _______ travel up to twenty times further than the same song at noon. A call that <b>(30)</b> _______ at four in the morning can be heard across several gardens. <b>(31)</b> _______ the sun rises, the ground warms, the air begins to move, and sound is scattered long before it reaches anyone. Dawn is also a poor time for hunting insects, which <b>(32)</b> _______ it a sensible hour to do something else instead.</p>
      </div>

      <div class="cloze-set">
        <div class="q" data-q="28">
          <p class="qtext"><span class="num">28</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q28" value="A"><span class="ltr">A</span><span>its</span></label></li>
            <li><label class="opt"><input type="radio" name="q28" value="B"><span class="ltr">B</span><span>their</span></label></li>
            <li><label class="opt"><input type="radio" name="q28" value="C"><span class="ltr">C</span><span>whose</span></label></li>
            <li><label class="opt"><input type="radio" name="q28" value="D"><span class="ltr">D</span><span>theirs</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="29">
          <p class="qtext"><span class="num">29</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q29" value="A"><span class="ltr">A</span><span>need</span></label></li>
            <li><label class="opt"><input type="radio" name="q29" value="B"><span class="ltr">B</span><span>may</span></label></li>
            <li><label class="opt"><input type="radio" name="q29" value="C"><span class="ltr">C</span><span>ought</span></label></li>
            <li><label class="opt"><input type="radio" name="q29" value="D"><span class="ltr">D</span><span>have</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="30">
          <p class="qtext"><span class="num">30</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q30" value="A"><span class="ltr">A</span><span>sings</span></label></li>
            <li><label class="opt"><input type="radio" name="q30" value="B"><span class="ltr">B</span><span>singing</span></label></li>
            <li><label class="opt"><input type="radio" name="q30" value="C"><span class="ltr">C</span><span>is sung</span></label></li>
            <li><label class="opt"><input type="radio" name="q30" value="D"><span class="ltr">D</span><span>has sung</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="31">
          <p class="qtext"><span class="num">31</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q31" value="A"><span class="ltr">A</span><span>Until</span></label></li>
            <li><label class="opt"><input type="radio" name="q31" value="B"><span class="ltr">B</span><span>So</span></label></li>
            <li><label class="opt"><input type="radio" name="q31" value="C"><span class="ltr">C</span><span>Unless</span></label></li>
            <li><label class="opt"><input type="radio" name="q31" value="D"><span class="ltr">D</span><span>As</span></label></li>
          </ul>
        </div>
        <div class="q" data-q="32">
          <p class="qtext"><span class="num">32</span></p>
          <ul class="opts">
            <li><label class="opt"><input type="radio" name="q32" value="A"><span class="ltr">A</span><span>making</span></label></li>
            <li><label class="opt"><input type="radio" name="q32" value="B"><span class="ltr">B</span><span>makes</span></label></li>
            <li><label class="opt"><input type="radio" name="q32" value="C"><span class="ltr">C</span><span>make</span></label></li>
            <li><label class="opt"><input type="radio" name="q32" value="D"><span class="ltr">D</span><span>is making</span></label></li>
          </ul>
        </div>
      </div>
    </section>

    <div class="actions">
      <button class="btn-primary" id="checkBtn" type="button">Check Answers</button>
      <button class="btn-ghost" id="resetBtn" type="button">Start Again</button>
    </div>

    <div id="result" aria-live="polite">
      <div class="score-card">
        <h2>Your result</h2>
        <div class="score-big" id="scoreBig">0 / 32</div>
        <div class="score-pct" id="scorePct">0%</div>
        <div class="stats">
          <span class="s-ok" id="statOk">Correct: 0</span>
          <span class="s-bad" id="statBad">Incorrect: 0</span>
          <span id="statSkip">Unanswered: 0</span>
        </div>
        <div class="cefr">Estimated level: <b id="cefr">—</b></div>
      </div>
    </div>

    <footer class="paper">Practice material in the NMT format. Not an official examination paper.</footer>
  </div>
</div>

<script>
/* ---------- ANSWER KEY ---------- */
var ANSWERS = {
  1:"B", 2:"A", 3:"E", 4:"C", 5:"G",
  6:"A", 7:"D", 8:"C", 9:"B", 10:"D",
  11:"D", 12:"F", 13:"G", 14:"A", 15:"B", 16:"E",
  17:"A", 18:"C", 19:"F", 20:"D", 21:"G", 22:"E",
  23:"B", 24:"A", 25:"B", 26:"A", 27:"C",
  28:"A", 29:"B", 30:"C", 31:"D", 32:"B"
};
var LETTERS = ["A","B","C","D","E","F","G","H"];
var TOTAL = Object.keys(ANSWERS).length;

/* ---------- build A–H answer grids ---------- */
document.querySelectorAll("table.answer-grid").forEach(function(tbl){
  var range = tbl.dataset.grid.split("-");
  var from = parseInt(range[0],10), to = parseInt(range[1],10);
  var html = "<tr><th></th>";
  LETTERS.forEach(function(L){ html += "<th>"+L+"</th>"; });
  html += "</tr>";
  for(var n=from;n<=to;n++){
    html += '<tr data-q="'+n+'"><td class="rownum">'+n+"</td>";
    LETTERS.forEach(function(L){
      html += '<td><label class="cell"><input type="radio" name="q'+n+'" value="'+L+'" aria-label="Question '+n+', option '+L+'"></label></td>';
    });
    html += "</tr>";
  }
  tbl.innerHTML = html;
});

/* ---------- visual state of grid cells ---------- */
document.addEventListener("change", function(e){
  var input = e.target;
  if(input.type !== "radio") return;
  document.querySelectorAll('input[name="'+input.name+'"]').forEach(function(sib){
    var cell = sib.closest(".cell");
    if(cell) cell.classList.toggle("picked", sib.checked);
  });
});

/* ---------- checking ---------- */
function clearMarks(){
  document.querySelectorAll(".opt").forEach(function(el){ el.classList.remove("correct","wrong"); });
  document.querySelectorAll(".cell").forEach(function(el){ el.classList.remove("correct","wrong","key"); });
  document.querySelectorAll(".match-choices li").forEach(function(el){ el.classList.remove("correct"); });
}

function cefrFor(score){
  var p = score / TOTAL;
  if(p >= 0.90) return "B2+";
  if(p >= 0.75) return "B2";
  if(p >= 0.58) return "B1+";
  if(p >= 0.40) return "B1";
  if(p >= 0.25) return "A2+";
  return "A2";
}

document.getElementById("checkBtn").addEventListener("click", function(){
  clearMarks();
  var correct = 0, wrong = 0, blank = 0;

  for(var n=1;n<=TOTAL;n++){
    var key = ANSWERS[n];
    var picked = document.querySelector('input[name="q'+n+'"]:checked');
    var all = document.querySelectorAll('input[name="q'+n+'"]');
    if(!all.length) continue;

    if(!picked){ blank++; }
    else if(picked.value === key){ correct++; }
    else { wrong++; }

    all.forEach(function(inp){
      var cell = inp.closest(".cell");
      var opt  = inp.closest(".opt");
      var isKey = inp.value === key;
      var isPicked = inp.checked;
      if(cell){
        if(isPicked && isKey) cell.classList.add("correct");
        else if(isPicked && !isKey) cell.classList.add("wrong");
        else if(isKey && picked) cell.classList.add("key");
      }
      if(opt){
        if(isKey && picked) opt.classList.add("correct");
        else if(isPicked) opt.classList.add("wrong");
      }
    });
  }

  document.getElementById("scoreBig").textContent = correct + " / " + TOTAL;
  document.getElementById("scorePct").textContent = Math.round(correct / TOTAL * 100) + "%";
  document.getElementById("statOk").textContent = "Correct: " + correct;
  document.getElementById("statBad").textContent = "Incorrect: " + wrong;
  document.getElementById("statSkip").textContent = "Unanswered: " + blank;
  document.getElementById("cefr").textContent = cefrFor(correct);
  document.getElementById("result").classList.add("shown");
  document.getElementById("result").scrollIntoView({behavior:"smooth", block:"center"});
});

document.getElementById("resetBtn").addEventListener("click", function(){
  document.querySelectorAll('input[type="radio"]').forEach(function(i){ i.checked = false; });
  clearMarks();
  document.querySelectorAll(".cell").forEach(function(c){ c.classList.remove("picked"); });
  document.getElementById("result").classList.remove("shown");
  window.scrollTo({top:0, behavior:"smooth"});
});
</script>
</body>
</html>
```
