# Vonex.AI Design Workflow: every task ships as a working prototype, built 100% in Claude Code

**Case study · Vonex Telecom, allocated to Vonex.AI · Feb 2026 – present · the design workflow the whole team follows today**

Vonex.AI is the in-house AI startup of Vonex Telecom, a Brazilian carrier. Its product is an omnichannel marketing and customer communication platform: campaigns and journeys over **SMS, RCS, WhatsApp, email and voice**, with link-click and reply tracking for marketing strategists, plus human and AI-agent customer service. I am the **only senior designer** and I coordinate design. I created the workflow the design team uses today. It runs **100% in Claude Code**: each product task becomes a working prototype in a React + TypeScript monorepo on GitHub, with the business rules in code and every screen state. Product reviews it, and then it goes to engineering together with the Figma screens. The workflow sits on a **28-component design system in code**, Claude Code **skills and rules files** that keep AI-generated UI on that design system, and **Figma automation** driven from the production code.

> The code lives in private repositories owned by Vonex Telecom. This repo documents my contribution, with numbers taken from my project notes and from the repositories' history.

---

## The problem

- The product is large, about **975 features across 10 modules**, and changes every sprint. Text specs from product owners left gaps: which columns, which dropdown values, what the empty state says, what happens on error.
- **Figma and the production front end (Angular + Bootstrap 5) had drifted apart.** Redrawing screens by hand was slow and introduced new mismatches.
- Static mockups couldn't show **business rules or state changes**, so edge cases came back from QA as bugs.
- When AI tools generated UI, they invented colors, fonts and components, and the result didn't look like the product.
- Prototypes started out as separate projects, each with its own copy of the design system, so a token fix in one never reached the others.

## What I built

### 1. Spec → working prototype → review → engineering

| Step | What happens |
|---|---|
| **Read first** | Claude Code reads the whole spec. It turns the acceptance criteria into a checklist and the API contract into a TypeScript types file that keeps the JSON field names, so the real API plugs in later with no renaming. It asks for the Figma links of earlier screens before it draws anything. |
| **Scaffold** | One command creates a new app for the task inside the monorepo, already wired to the shared design system. |
| **Implement** | Business rules go in **pure functions outside React** (filters, status derivation, formatting), so anyone can read them next to the spec. Mock data is **deterministic** (no random values, no "today"), so a review never changes between reloads. Every screen has a **state switcher (loading · empty · error · success)**, so product sees the empty and error states before development starts. |
| **Iterate** | I review the running screen and send corrections. When a correction contradicts the spec, the prototype follows the review and the README records the difference. A correction that comes up in two tasks becomes a design-system change. |
| **Document** | Each task has a README with a **"Decisions worth recording"** section. It explains, in prose, every ambiguity the prototype resolved, so engineering can tell a decision from an accident. |
| **Hand off** | Engineering gets three things: (1) a **self-contained package** that opens with a double click, with no server or Node needed, for PO and QA; (2) a **frozen link** to the approved build, because the shared design system keeps evolving; (3) the **Figma file** with the full screens. |

### 2. A design system in code, shared by every prototype

- **28 components** (app shell, data table, drawer, modal, queue tree, status pill, toast, tooltip, segmented control, skeleton and more) in a shared package that every app imports. Nothing gets copied.
- **Token names match the production front end's variables.** A color in a prototype maps one-to-one to the variable engineering already uses.
- One token fix updates **every prototype at once**, which is why the monorepo exists. The flip side is that design-system changes affect approved screens, so every app has to build cleanly before a change counts as done.
- A **showcase app** puts the whole product shell together (table, modal, tooltip, queue tree, toast). New screens start from it, not from a blank page.

### 3. Claude Code skills and rules that keep AI on the design system

The workflow is encoded in **versioned Claude Code skills** that live in the repository, so everyone on the team runs the same process. Here are the rules they enforce, paraphrased:

- **Fidelity:** the product typeface only, never the tool's default; colors only from tokens; icons only from the design system's icon set; fixed corner radii for buttons, fields and modals; button labels, modal titles and validation messages copied **word for word** from the spec.
- **Reuse before build:** check the component list before writing a screen. Rebuilding a table or modal that already exists is the most common way to lose time.
- **Structure:** the same folder layout in every app (contract → logic → screens → mocks), so prototypes can be read side by side.
- **Gates:** the build has to pass before anything counts as "ready". Publishing a preview needs my explicit OK and is never automatic.
- **Figma is a mirror of the prototype, not a reinterpretation.** Deliver **full screens**, not component crops. Clone an existing screen from the file instead of redrawing the app's frame. Take every measurement from the code, never by eye. Before handoff, run an automatic font audit and recolor icons safely.

### 4. Figma automation from the production code (Feb – Apr 2026)

- I made the **production Angular code the source of truth**. Claude Code read each component's inputs (which became variants) and its styles, then generated Figma Scripter scripts that build component sets already bound to Figma variables and icons: **39 components** in about a week.
- I mapped the product in an **84-screen inventory** (routes, components, categories) and wrote **7 Claude Code slash commands** for a spec-driven flow: analyze the task → propose the affected screens → generate **one script per frame** → verify the script against written rules (must-fix / should-fix). The flow had two human approval stops.
- **Then I inverted the flow.** Keeping generated scripts up to date cost too much. From Aug–Sep 2026 the feature is born as a coded prototype, gets validated, and only then is mirrored into Figma through the official Figma MCP. That inverted flow is the standard process today.

## Results / numbers

- **The whole design team uses the workflow** today. The process lives in the repository as Claude Code skills, together with a written agreement for working in pairs.
- **Prototyping system with a 28-component design system**, hosting **18 task prototypes** on Dec 10, 2026 (the team keeps adding more; see the table below).
- The **same workflow was reused on two other Vonex Telecom products**, the billing ERP and the SMS platform with its network-operations admin, where I committed nearly all the work myself (79 and 35 commits).
- **39 Figma components** generated from the production code, an **84-screen inventory** and **7 slash commands** in the Figma automation phase.
- Prototypes carry the **API contract, business rules and all screen states**, so PO and QA validate behavior **before** development starts.

## Evidence from the private repositories

Numbers from the GitHub API on Dec 19, 2026 (default branch). The team works with direct commits on `main`, so there are no pull requests to show.

| Repository (private) | What it is | My commits | Period (my commits) |
|---|---|---|---|
| Vonex.AI prototypes monorepo | One app per product task plus the shared design-system package and the versioned skills; 29 app folders today (team total) | **21** of 117 (the other designer did most of the task apps; I built the monorepo, the design system base, the showcase and the skills) | Sep 9 – Nov 17, 2026 |
| Billing-ERP prototypes monorepo (Vonex Telecom) | Same workflow on the company's billing ERP redesign; 40 app folders plus epic packages | **79** of 93 | Aug 20 – Nov 5, 2026 |
| SMS platform + NOC prototypes (Vonex Telecom) | Same workflow on the SMS marketing platform and its operations admin; 12 tasks | **35** of 36 | Sep 25 – Nov 30, 2026 |
| Design system v2.0.0 bundle | The product design system documented as `DESIGN.md`, with tokens taken from the production front end | **1** (initial bundle) | May 11, 2026 |
| A/B test campaign prototype | An earlier single-project prototype (campaign A/B test journeys, results and report screens) | **5** of 5 | Jul 14 – 17, 2026 |

**Languages (GitHub):** TypeScript and CSS in the monorepos; HTML/JavaScript in the earlier single-file prototypes.

**Representative commits** (paraphrased in English, task codes removed):

- *Monorepo for all Vonex.AI prototypes*
- *Project skills now live in the repository*
- *Working agreement for two designers sharing the repo*
- *Send cadence per campaign: prototype, then the multi-channel screens in Figma*
- *Contact management prototype*
- *Date and time on API-monitoring requests*
- *Send format in OAuth authentication: "None" option after product-owner review, plus the Figma link*
- *Voice queue with voice product, hold music and scenarios*
- *Billing-cycle epic: one prototype for the whole epic, then one slice per task, each with its Figma screens*
- *Handoff script builds the package on macOS/Linux and finds the frozen deploy automatically*

## Prototypes built with this workflow

Working prototypes of Vonex.AI tasks, built in Claude Code on the coded design system (the same screens shown in my [portfolio](https://paulo.lebtag.com)).

| | |
|---|---|
| ![Journey monitoring prototype](images/prototype-2.png) | ![Prototype](images/prototype-3.png) |
| ![Prototype](images/prototype-4.png) | ![Prototype](images/prototype-5.png) |
| ![Prototype](images/prototype-6.png) | ![Prototype](images/prototype-7.png) |

## Stack

- **Prototypes:** React 19, TypeScript (strict), Vite 7, plain CSS with design tokens, monorepo with a shared package, Git/GitHub
- **Design system:** 28 components in code; tokens named after the production Angular + Bootstrap 5 variables; Phosphor icons
- **AI:** Claude Code (skills, rules files, slash commands), official Figma MCP
- **Figma:** Figma Scripter scripts generated from the Angular code, Figma variables, Notes for handoff
- **Product:** acceptance criteria, API contracts, BDD/Gherkin scenarios for some modules

---

Code is private and owned by Vonex Telecom; this repository documents my contribution. — Paulo Lebtag · [paulo.lebtag.com](https://paulo.lebtag.com) · [linkedin.com/in/paulolebtag](https://linkedin.com/in/paulolebtag)
