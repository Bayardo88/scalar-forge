# Workboard: build it from workboard-v2

**The foundation for every Workboard screen is the `workboard-v2` Figma file:**
`https://www.figma.com/design/mZ0cFiczRr3UCglYIO6Ot0/workboard-v2` (file key `mZ0cFiczRr3UCglYIO6Ot0`).
This **overrides** the earlier approach (a single grid with a Grid / Calendar / Timeline switch in Tier 3,
composed from the Storybook stories alone). Read the file with the Figma MCP first, then compose.

## How to read the file (the pages are large)

`get_design_context` on a whole frame returns only a sparse tree and `get_metadata` on a page overflows
the context. So:

1. `create_session` (file key above), then `get_metadata` with **no `nodeId`** to list the pages.
2. `get_screenshot` each frame you need (`maxDimension` 1600), `curl` the PNG into the scratchpad and `Read` it.
   The screenshot is the visual target.
3. For structure, save the `get_metadata` output and list only the **top-level** frames with a short script.
4. Page `00 · Read me` (node `19:4850`) is the changelog and the open decisions (D1 tone count, D2 16-step Status,
   D3 what is not built). Read it before building. A link with `node-id=19-4850` is this page, not a screen.

## Pages and frames

| Page | What is in it |
|---|---|
| `0:1` Workboard — Screens v2 | The screens below |
| `6:2` Workboard — Local Components | Action Tag (tones × urgencies), Due Pill, Action / Due Date / Empty cells |
| `19:4313` Workboard — Proposed Tokens | The Action Pill token set. Already in code as the Workflow tones (known gap 13): do not re-create |
| `35:196` Workboard — Modals | **Not built yet.** `35:197` New View · User Groups, `36:737` Colour and Calendar settings, `37:602` E-mail, report and documents |

| Frame | Id | Code (`apps/product/src/screens/prototypes/workboard/`) |
|---|---|---|
| Current Valuations (grid) | `8:6642` | `Grids.tsx` › `CurrentGrid` |
| Valuation dialog | `16:1513` | `ValuationDetail.tsx` (`ValuationModal`) |
| Actions panel open / v2 | `32:9267` / `38:10496` | `ActionsPanel.tsx` |
| Past Valuations | `25:4931` | `PastGrid` |
| Operations | `25:6359` | `OperationsGrid` (four counters, then the grid) |
| Models | `25:8079` | `ModelsGrid` |
| Calendar (month) | `26:6269` | `Views.tsx` › `CalendarView` |
| Timeline | `26:7123` | `TimelineView` |
| Leaderboard | `26:8091` | `Leaderboard` |
| Settings | `26:9145` | `SettingsModal.tsx` |
| Assignments (empty · project list · filled) | `38:8722` · `38:9272` · `38:9852` | `Assignments.tsx` |

## The chrome is not the product's

The Workboard is its own tool, reached from the **Tool switch**. Its three tiers:

- **Tier 1** Primary Menu: logo · **Workboard** · Companies picker · search · bell · tool switch · avatar.
  No Intelligence / Valuations / … items and no Measurement Date. `AppFrame area="workboard"` draws this and the
  Tool switch navigates between `routes.valuations` and `routes.workboard.current`.
- **Tier 2** `SecondaryMenu`: **Current Valuations · Past Valuations · Operations · Models · Assignments**, with a user
  selector at the right (`FilterSelect`). These are routes (`routes.workboard.*`), not states. There is no page title:
  `CompanyInfo name` is visually hidden (`scalar-visually-hidden`) so the page still has an `h1`.
  Pass it through `PageTemplate header={…}` (firm-level screens only).
- **Tier 3** `TertiaryMenu`: the saved view (`TertiaryMenuItem current menu` "Default ⋮" with `subNavAdd` for +) and, at the
  right, the **view tools** (Calendar · Grid · Timeline · Settings · Leaderboard, `ButtonIcon size="xs"`, `aria-pressed`)
  and "Total Valuations: N". Settings opens a modal, the others switch the body.

`dock={false}`: the Workboard has no Workspace drawer.

## Rules

1. **Compose, don't redraw.** Every grid is `DataGrid` on `ColumnHeader` (R16), every row shown (R15), trailing `AddColumn`.
   Next step is `ActionPill` + `StepMenu`; due date is `DueDatePill`; people are `Avatar size="xs"` + name.
2. **Tones.** Per the file's D1, Settings offers only Brand · AI · Yellow (`brand` · `ai` · `warning`) plus the shared
   overdue red (urgency, not a tone). Overdue and today are carried by weight and the pill's own text as well as colour.
   Never use PRISM tokens for a step (R11) and never a hand-set colour: Settings' free-hex picker was replaced by the tone select.
3. **Chips** for Model Status (Draft default · Review warning · In-Process USA negative · In-Process ARG info · Final ai ·
   Complete positive), Team (ARG ai · SLC info), Flags (Rush negative · Waiting warning), Deal Stage (Complete deal positive ·
   Cancelled negative · In service info). Status is never carried by colour alone: the chip carries the word.
4. **The Valuation dialog** is `ValuationModal` (see the *Valuation Modal spec*). The **Actions** button sits left of
   "Status:" and opens the design system's **`ActionsPanel`** (+ `ActionsPanelButton`), built pixel-for-pixel from
   workboard-v2 `38:10496` (three variants: remaining · in progress · recurrent and other). Never rebuild it from
   `Checkbox` / `Switch` / `Button`: their 44px fields and 24px `xs` size change the frame's row heights
   (Step 30, Recurrent / Switch rows 36, buttons 20; known gap 17). Cancel Engagement shows the "can not be
   undone" `Alert` above the footer. A model with no support shows the `EmptyState` + "Create Model Support".
   Close the dialog with its **Close** text button (top right) or a click outside it.
   The dialog itself is a copy of `16:1888` (1308 × 797): compose it with `compact` on `AssigneeCard` / `NoteCard` /
   `DealCard`, `Button size="m"` for the 40px action and `size="xs"` for the 20px text buttons, the default (filled)
   `SegmentedControl`, and `FigureList` for five tiles. Story *Workboard/Valuation Dialog v2*.
5. **Not built:** the Modals page (35:196), nested company rows (the grid draws parents with children; code is flat), the
   16-step read-only Status chip (D2). Say so in the hand-off; don't invent them.
6. Fees, dates, names are illustrative prototype data (`data.ts`). No valuation maths.

## Verify

`npm run verify:product`, then render every frame at 1440 and compare to its screenshot. The body must scroll under the
three tiers and the document must not (`document.scrollingElement.scrollHeight === innerHeight`).

## The Actions dropdown logic

`apps/product/src/screens/prototypes/workboard/actionsFlow.ts` is the contract: unstarted → next action "Send Onboarding to Client"
with a **Pending** chip; choosing an action plays the Action Pill's tick on the header button, then shows the next action in line;
chip is Pending / In progress / Complete; one way of assigning the model skips the other two. The checklist state lives in
`ValuationDetail` and is shared by the header, the chip and the panel, so they never disagree. Reuse the pill's keyframes
(`scalar-action-settle`, `scalar-action-strike`, `scalar-action-arrive`), never new ones.

## Emails from the Workboard

"Start Onboarding Email" (Valuation dialog) and "Onboarding Email" (Actions dropdown) open `OnboardingEmail.tsx`, the workboard-v2 **Draft Onboarding Email**
modal (Figma `37:602`; also the Follow-up, Draft Final Report and Copy-to-date frames). Layout: contact select + the portal builder's request list on the left (Template select, requests grouped and numbered by category, include checkboxes), the AI chip
"Draft Onboarding Email" on the right, Copy Email / Send Email in the footer (disabled until drafted). The email is written by the same AI step the request
portal uses for "Draft email": `AiOutline` + "Scalar AI is writing the email…" (~1.4s), then the Suggested email preview with the AI tone chips
(Proofread · Rewrite · Concise · Friendly · Professional). Header uses `Modal textClose`. Any other Workboard email uses the same pattern; never invent a new layout.
