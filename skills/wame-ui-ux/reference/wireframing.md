# Wireframing

`SKILL_DIR` below is the skill directory whose resolved path SKILL.md section 6 shows.

## Contents
- What a wireframe is for
- Calm, airy screens (default)
- Separators and callouts
- Output folder and files
- Page skeleton
- Kit classes
- Annotations
- Export to PNG
- AI-look check on wireframes
- Checklist

## What a wireframe is for

It decides structure, content, flow and states before anyone argues about colour. Grayscale,
the kit's system font, no brand colours, no icons beyond simple glyphs. Real labels and real
data shapes — a wireframe with lorem ipsum hides every hard decision.

Draw at the fidelity the question needs: a flow question needs boxes and arrows; a layout
question needs the real fields, columns and actions. Default: mid-fidelity screens (real
content, kit components, no styling).

## Calm, airy screens (default)

A screen must never look complicated or like a heap of information. The product owner rejected
a correct but dense set (2026-11-02: "viac vzdušné, moderné UI/UX, nesmie to vyzerať
komplikovane"). Draw every screen this way unless the brief asks for a dense expert view:

- **One job, one primary button.** Each screen answers one question or finishes one step.
  Secondary actions are quiet (link or ghost button); destructive ones sit apart.
- **Summary first, details on demand.** Show one plain sentence and at most 1–3 key numbers.
  Tables per group, row-level errors, logs and anomaly lists go behind "Zobraziť podrobnosti",
  into a drawer or onto a second screen. Draw both the collapsed and the expanded frame.
- **At most 5–7 visible items per block.** More rows means a summary plus a link to the full
  list or a downloadable report, never a wall of table.
- **Whitespace is structure.** Content column about 720–840 px centred in the content area,
  generous padding, soft dividers instead of boxes inside boxes, rounded cards, a clear type
  scale (one large title, one short lead sentence).
- **Light progress.** A wizard shows "Krok X z N: Názov" with a thin progress bar, not a heavy
  stepper with every label boxed.
- **Status in words.** A short word with a small glyph ("Hotovo", "Čaká", "Chyba"), not piles
  of badges; colour is never the only signal.
- **Plain, friendly copy.** Second person plural ("Nahrajte…", "Skontrolujte…"), no jargon or
  internal codes in the visible layer — technical identifiers only inside the expanded detail
  where the user needs them (e.g. the Excel sheet and row to fix).

Before exporting, look at each frame and ask: could a non-technical client tell in five seconds
what this screen wants from them? If not, cut or fold until they can.

## Separators and callouts

Two hard rules, no exceptions in a wireframe (SKILL.md section 3, rule 11). The product owner
had both removed from a finished set on 2026-11-30, the dots not for the first time.

- **No middle dot ` · ` as a separator** — not in the page title, the table of contents, frame
  captions (`wf-state`), breadcrumbs, the top bar, meta lines under a name, table cells,
  toasts, dialog titles or the notes. Instead:
  - two facts about one thing: a line break (`Zmluva 102` / `od 1. 1. 2019` in a `x-sub`
    line) or a comma (`Zmluva 102, od 1. 1. 2019`);
  - a label and its value: `Label: value`;
  - a list of names: commas (`Elektrina, voda, teplo`);
  - a frame caption: `C. Detail predpisu: náklady a tabuľka`;
  - a bulleted note: a real `<ul>` with list bullets, never a `·` glyph.
- **No thick left border on a callout, notice, alert or card** (`border-left: 3px`,
  `border-left-width`, Tailwind `border-l-4`). A notice is the kit's `wf-alert` or an even
  1 px border all round with a glyph and a bold first sentence; an error is `wf-alert--error`
  (2 px all round). A 1 px left border as a divider between segments of a control is fine.

When the project already has wireframes, reuse their layout and data, **not** these two
habits — older sets in WAME projects contain both. The export script checks the HTML and exits
4 when it finds either (see "Export to PNG").

## Output folder and files

Use the project's existing wireframe folder if there is one (search for `*wireframe*` folders
and `*.html` mock-ups first); otherwise always `docs/wireframes/<feature>/`, never the
repository root.

```
docs/wireframes/<feature>/
  wireframe-kit.css          copied once from SKILL_DIR/assets/ with cp — never read it
  README.md                  who / task / done, flow, screen list, open questions
  01-<screen>.html           one file per screen; its states side by side as frames
  01-<screen>.png            exported by the script
```

`SKILL_DIR/assets/wireframe-template.html` is a complete example (desktop list +
mobile empty state + notes). Copy it as a starting point only when its layout fits; otherwise
write the screen from the skeleton below.

## Page skeleton

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="wf-size" content="1820x1180">  <!-- canvas W x H for the PNG export -->
<title>Screen — state (wireframe)</title>
<link rel="stylesheet" href="wireframe-kit.css">
</head>
<body>
<div class="wf-frames">
  <div class="wf-frame">
    <div class="wf-state">Desktop — default</div>
    <div class="wf-page"> … </div>
  </div>
  <div class="wf-frame">
    <div class="wf-state">Desktop — empty</div>
    <div class="wf-page"> … </div>
  </div>
</div>
<section class="wf-notes"><h2>Notes</h2><ol><li>…</li></ol></section>
</body>
</html>
```

Size: a desktop frame is 1280×800 and a phone frame 390×844, with 32 px gaps and 32 px body
padding. Two desktop frames side by side need about `2660x1100`; one desktop + one phone
about `1820x1180`. Put several states under each other by using one `.wf-frames` per row.

## Kit classes

| Group | Classes |
|---|---|
| Frames | `wf-frames`, `wf-frame`, `wf-state` (frame caption), `wf-page` (1280×800 desktop), `wf-phone` (390×844) |
| Admin layout | `wf-shell` (sidebar + main grid), `wf-sidebar`, `wf-nav-group`, `wf-nav-item`, `wf-nav-item--active`, `wf-main`, `wf-topbar` |
| Layout helpers | `wf-row`, `wf-col`, `wf-between`, `wf-grow`, `wf-grid-2`, `wf-grid-3` |
| Text | `wf-h1`, `wf-h2`, `wf-text`, `wf-muted`, `wf-label`, `wf-help`, `wf-error`, `wf-num` (tabular, right-aligned), `wf-line` / `wf-line--short` / `wf-line--mid` (text placeholder bars — only where the text truly does not matter) |
| Controls | `wf-btn`, `wf-btn--primary`, `wf-btn--danger`, `wf-btn--ghost`, `wf-btn--icon`, `wf-field` (label + control + help), `wf-input`, `wf-input--error`, `wf-textarea` (add to `wf-input`), `wf-select`, `wf-check`, `wf-chip` (removable filter), `wf-badge`, `wf-badge--strong` |
| Messages and links | `wf-alert` (banner with a `strong` title), `wf-alert--error`, `wf-alert--success`, `wf-link` (underlined text link) |
| Containers | `wf-card`, `wf-tabs`, `wf-tab`, `wf-tab--active`, `wf-table` (plain `th`/`td`), `wf-empty`, `wf-img` (crossed placeholder), `wf-chart` |
| Overlays | `wf-backdrop` (inside a frame), `wf-modal`, `wf-toast`, `wf-sheet` (mobile bottom sheet) |
| Mobile | `wf-statusbar`, `wf-navbar` (large title + search), `wf-content`, `wf-list`, `wf-list-item`, `wf-tabbar` with `span` items and `wf-tab--active` |
| Notes | `wf-note` with `data-n="1"` (numbered marker), `wf-note--pin` (absolutely positioned marker; set `left`/`top`), `wf-notes` (numbered list under the frames) |

Never read or edit `wireframe-kit.css`, the template or the export script — the class list
above is all you need. A component the kit lacks goes into a short `<style>` block in the
screen's own HTML, with an `x-` class prefix.

Primary vs secondary vs destructive is shown by `wf-btn--primary` (filled), `wf-btn` (outlined)
and `wf-btn--danger` (thick outline). Status is a text badge, never colour.

## Annotations

- Number every decision a developer or the client could get wrong; explain it in `wf-notes`
  in one sentence each: behaviour, rule, source of the data, reachability.
- Always note: how the screen is reached (menu entry, parent tab, link), what each state
  shows, what happens on the primary action, validation rules, permissions.
- Open questions go into `README.md`, not into the picture.

## Export to PNG

```bash
SKILL_DIR/scripts/wireframe-png.sh docs/wireframes/<feature>/01-<screen>.html
```

The script prints the PNG path. It uses headless Chrome with a throw-away profile, so it never
touches the user's browser. Exit 2 (no Chrome) or 3 (Chrome wrote nothing): open
`file://<abs path>` with the chrome-devtools MCP — `new_page` with `background: true`, then
`take_screenshot` with `fullPage: true` and `filePath` set to the PNG path, then `close_page`.
Look at every PNG before handing it over — clipped frames or notes mean the `wf-size` is too
small; raise it and export again.

Exit 4: the PNG was written, but the HTML contains a ` · ` separator or a thick left-border
callout. The script lists the lines on stderr. Fix them (section "Separators and callouts")
and export again — never hand over a set that exits 4.

## AI-look check on wireframes

Wireframes have no colour or type yet, and the kit itself is grayscale by design. Check the
Layout, Dashboards and Content sections of `ai-design-tells.md` — for example a reflex
KPI-tile row, three identical cards, or invented data. Two items from the other sections
always apply, because they are content, not colour: ` · ` joins and stripe callouts
(section "Separators and callouts").

## Checklist

- [ ] README with who / task / done, flow, screen list, open questions.
- [ ] Every screen shows the states listed in SKILL.md section 1, or marks them n/a with a reason.
- [ ] Real labels and data shapes, including the longest value and an empty value.
- [ ] Reachability annotated for every new screen.
- [ ] Calm and airy: one primary action per screen, summary first, details folded, at most 5–7 visible items per block.
- [ ] No ` · ` separators and no thick left-border callouts; the export script exited 0, not 4.
- [ ] PNG exported and checked; nothing clipped.
