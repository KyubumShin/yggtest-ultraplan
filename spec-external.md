# Yggdrasil — External Specification (Experiment Handoff)

> Scope: **user-facing features only**. Internal implementation detail (data model, AI pipelines, RAG internals, model tier selection, token budgets, cost estimates, weekly roadmap) is intentionally omitted.
>
> Constraint: LLM provider MUST be **Google Gemini** (BYOK). Framework / language / data store / architecture choices are fully delegated to the implementing agent.

---

## 1. What This Is

**Yggdrasil** is a desktop-native AI-powered editor for writing fiction-based web novels, targeting the short chapter-based serialization format.

### Problem it solves

Web novel authors manually track characters, world settings, timelines, and narrative consistency across hundreds of chapters. As a story grows, maintaining coherent character behavior, avoiding contradictions with established lore, and preventing accidental spoiler leaks becomes increasingly difficult.

### Five capabilities the user gets

| Capability | What the user experiences |
|------------|---------------------------|
| **Organize** | AI auto-extracts entities, relationships, and glossary terms from each chapter |
| **Revise** | AI detects consistency conflicts with established settings and past events |
| **Suggest** | AI generates persona-consistent dialogue and action alternatives |
| **Generate** | AI produces story drafts via multi-character roleplay |
| **Protect** | Author controls spoiler visibility; AI respects per-character knowledge scope |

### Target users

- Web novel authors writing serialized fiction (primary: Korean web novel authors)
- Authors managing complex worlds with many characters, locations, and plot threads
- Writers who want AI assistance without losing data ownership or privacy

---

## 2. Core UX Concept — Infinite Canvas

**The editor is an infinite canvas, not a traditional document editor.** Authors think spatially; Yggdrasil externalizes that mental model onto a zoomable, pannable infinite canvas where every piece of the story exists as a card.

**Metaphor:** Zoom's whiteboard meets a novel editor. Write chapters on cards, pin character sheets nearby, draw connections between plot points, zoom out to see the entire story structure.

### Canvas primitives

| Primitive | Description |
|-----------|-------------|
| **Writing Card** | Rich text editing area for chapter content — the primary writing surface |
| **Entity Card** | Read/write card for story objects: characters, locations, events, glossary terms, world settings, facts |
| **Connection** | Visual line/arrow between any two cards representing relationships, causality, or references |
| **Group** | Freeform boundary that visually groups related cards (e.g., "Volume 1", "Battle Arc") |
| **Memo** | Lightweight sticky note for freeform ideas, TODOs, plot notes |

### Two zoom levels

| Level | What you see | What you do |
|-------|--------------|-------------|
| **Writing** (zoomed in) | Single writing card fills the view, entity cards visible in periphery | Write chapters, edit text, review AI suggestions |
| **Storyboard** (zoomed out) | All cards visible as thumbnails with connections and groups | Plan story structure, arrange plot flow, manage entities |

Spatial arrangement is saved per project — **the layout IS the author's mental model**.

---

## 3. Canvas Behavior

| Behavior | Description |
|----------|-------------|
| Pan | Click-drag on empty space, middle-mouse drag, or two-finger trackpad |
| Zoom | Scroll wheel / pinch — continuous zoom from storyboard to single-card focus |
| Minimap | Corner overlay showing viewport position relative to full canvas content |
| Grid snap | Optional alignment grid (toggle on/off) |
| Spatial persistence | Card positions, zoom level, and viewport position saved per project |
| Viewport culling | Only cards within / near the visible viewport render; off-screen cards virtualize |

### Navigation shortcuts

| Action | Shortcut |
|--------|----------|
| Zoom to fit all cards | `Cmd/Ctrl + 0` |
| Zoom to selected card | `Cmd/Ctrl + 1` |
| Toggle storyboard ↔ writing zoom | `Cmd/Ctrl + Shift + S` |
| Jump to chapter N | `Cmd/Ctrl + G` → enter number |
| Entity search | `Cmd/Ctrl + K` |

---

## 4. Card System

### Writing Card (Chapter)

One card per chapter — the primary writing surface.

| Element | Description |
|---------|-------------|
| Header | Chapter number + title + status badge (`draft` / `uploaded` / `processing` / `reviewed` / `published`) |
| Body | Rich text editor — bold, italic, underline, headings, lists, blockquotes. Auto-save with debounce. |
| Footer | Word count, dialogue/description ratio, last saved timestamp |
| Annotation lines | Lines starting with `//` render dimmed — author-only notes, excluded from AI/export/word count |
| Resize | Drag edges; content reflows |
| Focus mode | Double-click header or `Enter` on selected card → card expands to fill viewport |
| AI indicators | Badges for extraction status, consistency issue count, pending suggestions |

**Zoomed-out appearance:** Title + word count + status color.

### Entity Card

Visual representation of a story object. Subtypes share a common card frame.

| Subtype | Key fields shown | Color |
|---------|------------------|-------|
| Character | Name, role badge, affiliation, persona traits summary, relationship count | Blue |
| Location | Name, type badge, parent location, description excerpt | Green |
| Event | Summary, chapter link, timeline (relative + absolute), participant avatars | Orange |
| Glossary | Term, category badge, definition excerpt, aliases | Purple |
| World Setting | Category, key, value excerpt | Teal |
| Fact | Content excerpt, visibility badge, entity link | Gray |

**Common behaviors:**
- Click → side panel shows full detail for editing
- Double-click → inline edit mode on the card
- Drag to reposition
- Visibility badge overlay: `PUBLIC` (green) / `REVEAL_LATER` (yellow) / `SECRET` (red) / `REDACTED` (dark)

### Memo Note

Lightweight freeform sticky note — plain text, optional color tag, small fixed size, drag to reposition. Not stored as an entity — purely spatial.

### Connections

Visual edges between any two cards.

| Property | Description |
|----------|-------------|
| Creation | Drag from card edge handle to another card |
| Label | Optional text label (e.g., "ally", "caused by", "foreshadows") |
| Style | Solid (confirmed), dashed (speculative/planned), colored by type |
| Auto-connections | When AI extraction detects relationships, connections auto-appear (author can approve/remove) |
| Directionality | Arrow direction for causal/directional relationships; undirected for symmetric |

### Groups

Freeform visual boundary around multiple cards.

| Property | Description |
|----------|-------------|
| Creation | Draw rectangle around cards, or multi-select → "Group" |
| Label | Editable group title (e.g., "Volume 1", "Battle Arc", "Villain Faction") |
| Color | Customizable background tint |
| Collapse | Toggle to collapse group into a single compact card |
| Nesting | Groups can contain other groups |

---

## 5. Writing Experience

### Writing card focus mode

When an author focuses on a single writing card, the canvas becomes a distraction-free writing environment:

- Canvas background fades to subtle, non-distracting tone
- Nearby entity cards remain visible at reduced opacity in periphery — quick reference without mode switch
- AI review panel slides in from right edge if the chapter has pending reviews
- Bottom status bar shows word count, save status, AI connection status, dialogue/description ratio

### Entity quick reference (while writing)

No mode switching required to check entity details:

| Pattern | Description |
|---------|-------------|
| `@` mention | Type `@` → autocomplete dropdown for entity names → creates linked reference |
| Hover card | Hover over a recognized entity name → floating summary card (persona, definition, location type) |
| Click-through | Click hover card → canvas pans to that entity's card |
| Peripheral cards | Entity cards near the writing card stay visible at the current zoom level |

### Entity search panel

Quick-lookup panel that searches across ALL entity types in a single query.

| Property | Description |
|----------|-------------|
| Trigger | `Cmd/Ctrl+K` or search icon |
| Scope | Characters (name, role, traits), Locations (name, type), Glossary (term, aliases), World Settings (key, value), Events (description, participants), Facts (content) |
| Results | Grouped by entity type with type badges and preview cards |
| Actions | Click to pan canvas to entity card, or insert `@mention` reference |
| Fuzzy matching | Tolerant of typos and partial names |

---

## 6. Storyboard Mode

When zoomed out, the canvas becomes a visual storyboard for story planning and entity management.

### Card appearance at storyboard level

| Card Type | Thumbnail |
|-----------|-----------|
| Writing Card | Title + word count + status color strip |
| Character Card | Name + role icon + small avatar area |
| Location Card | Name + type icon |
| Event Card | Summary (truncated) + significance badge |
| Glossary Card | Term + category icon |
| Memo | Color + first line of text |

### Storyboard interactions

| Action | Description |
|--------|-------------|
| Drag reorder | Drag chapter cards to change story order |
| Batch operations | Multi-select cards → group, delete, change status, assign to volume |
| Filter | Toggle visibility of card types (show only chapters, only characters, etc.) |
| Color coding | By status, entity type, visibility level, or custom tags |
| Timeline lane | Optional horizontal lane where cards auto-arrange chronologically |
| Relationship view | Highlight all connections from a selected card |

### Layout presets

| Preset | Description |
|--------|-------------|
| Freeform | Default — author arranges cards freely |
| Chapter flow | Chapters in reading order, entities clustered nearby |
| Timeline | Cards arranged chronologically |
| Entity cluster | Auto-group by entity type |
| Auto-layout | Force-directed graph layout based on connections |

---

## 7. Content Management Features

| Feature | Description |
|---------|-------------|
| Chapter CRUD | Create, read, update, delete chapters with ordering and status tracking |
| Volume / Season structure | Chapters grouped into volumes/seasons/arcs via canvas Groups — the spatial grouping IS the structure |
| File Import | `.md` / `.txt` / `.docx` import, creates chapter cards on canvas |
| Entity Management | Manual CRUD for all entity types (characters, locations, events, glossary, world settings, facts) |
| World Export / Import | Portable JSON export of all world-building data |
| Global Search | Full-text search across chapters and all entity fields |
| Chapter Version Control | Named snapshots, diff view, A/B draft branches, visual timeline |
| Annotation Paragraphs | Lines starting with `//` — author-only notes, excluded from AI/export |
| Writing Statistics | Word count goals, writing speed trends, dialogue/description ratio |
| Auto-Backup | Daily snapshot saved locally |
| Project Manager | Folder-based project CRUD, recent projects list |

---

## 8. AI Feature UX (User-Facing Behavior)

The user never sees model names, pipelines, or embeddings — only the following behaviors.

### Organization review

When AI extraction completes for a chapter, **review cards appear near the triggering writing card** on the canvas.

| Element | Behavior |
|---------|----------|
| Review card | One per extracted entity change — approve / edit / reject actions |
| Visibility selector | `PUBLIC` / `REVEAL_LATER` / `SECRET` / `REDACTED` per extracted entity |
| Reveal trigger config | Chapter ≥ N / Event ID / Relationship Threshold / Manual |
| Batch approve | Select multiple review cards → approve all |
| Auto mode | Optional: skip review, apply immediately + show change log |

### Consistency checking

| Element | Behavior |
|---------|----------|
| Conflict badges | On writing cards — count of issues (Critical / Warning / Info) |
| Side panel | Opens when clicking a conflict badge — details + revision suggestions |
| Editor highlights | Offending sentences highlighted inline in the writing card |
| Two-level display | Safe summary (default) + Private detail (Author Mode toggle) |

### Suggestion

| Element | Behavior |
|---------|----------|
| Trigger | Select text in writing card → "Suggest alternatives" |
| Overlay | 3 alternatives with tone badges (formal / aggressive / humorous) |
| Diff highlight | Differences from the original highlighted per alternative |
| Character Creator | Conversational interview → 2-3 proposals → mix-and-match → register as entity card on canvas |

### Generation

| Element | Behavior |
|---------|----------|
| Setup | Select character cards + location card + event card on canvas for generation context |
| Controls | POV scope and reader reveal level |
| Output | New writing card created on canvas with the generated draft |
| Review | Author edits the generated text directly on the card |

### Information-hiding the user observes

- Visibility badges (`PUBLIC` / `REVEAL_LATER` / `SECRET` / `REDACTED`) on every entity/fact
- Reveal triggers: chapter threshold, event occurrence, relationship threshold, manual
- When AI generates text, it respects what each character knows — secrets don't leak into a character's dialogue or POV
- Redaction filter catches accidental spoiler leaks before drafts reach the author

---

## 9. Onboarding

| Step | Content |
|------|---------|
| Welcome | Brief intro to Yggdrasil's canvas-based workflow |
| Project Setup | Create or open project with genre/tone presets |
| Sample Project | Optional: load sample project with pre-populated cards on canvas |
| API Key Guide | Visual walkthrough for Gemini API key setup |
| Canvas Tour | Guided highlight of writing cards, entity cards, connections, zoom levels |

### Empty state

When canvas is empty (new project):
- Central prompt: "Start writing" → creates first chapter card
- Or: "Import chapters" → file import dialog
- Quick-start suggestions for entity card creation

---

## 10. Design System

| Principle | Description |
|-----------|-------------|
| Canvas-first | Every UI element lives on or near the canvas. Minimize modal dialogs. |
| Peripheral awareness | Entity info stays visible in periphery while writing — no mode switching |
| Progressive disclosure | Storyboard shows thumbnails, zoom in reveals full detail |
| Spatial memory | Card positions persist — authors build spatial familiarity with their story layout |

### Theme

- Dark / light theme with system preference detection
- Canvas background: subtle texture distinguishing it from card surfaces
- Card surfaces: elevated with subtle shadow
- Consistent color system for entity types, visibility levels, and status badges

### Responsiveness

| Viewport | Behavior |
|----------|----------|
| Large (1440px+) | Full canvas with minimap |
| Medium (1024px) | Canvas with collapsible side panels |
| Minimum (800px) | Canvas only, panels as overlays |

---

## 11. Product Constraints

| Constraint | Rationale |
|------------|-----------|
| Desktop-native | Zero server cost, local data ownership, offline capability (except LLM calls) |
| Local-first | All data on user's machine. Only external network calls: LLM API + license check |
| LLM-optional | Core editor + entity management work fully without AI. AI features are additive. |
| BYOK (Bring Your Own Key) | User provides own Gemini API key, controls their own AI costs |
| **LLM provider = Google Gemini** | All AI features must use Gemini. Abstract the LLM client behind an interface — Gemini is the concrete implementation. API key stored in the OS keychain. |
| Dark / Light theme, i18n (ko / en) | Primary audience is Korean web novel authors |

### LLM dependency tiers (what breaks when the key is missing)

| Tier | Features | Requires LLM |
|------|----------|--------------|
| Core | Canvas, editor, chapter management, entity CRUD, storyboard, export/import | No |
| AI Organization | Auto-extraction, review cards, spoiler detection | Yes (Gemini) |
| AI Revision | Consistency checking | Yes (Gemini) |
| AI Suggestion | Dialogue alternatives, character creation assistant | Yes (Gemini) |
| AI Generation | Multi-agent story generation | Yes (Gemini) |

---

## 12. Implementation Freedom (Explicit)

The following are **NOT specified** and are delegated entirely to the implementing agent:

- Programming language(s)
- UI framework
- Desktop shell technology
- State management library
- Rich text editor library
- Data storage technology and schema
- Search implementation
- Vector / retrieval strategy
- Specific Gemini model selection per feature
- Agent orchestration architecture
- Token budgeting strategy
- Context assembly algorithm

Pick the most rational stack for each layer. The spec constrains **what** and **how it feels to use**, not **how it's built**.
