# sweseamk
### Software Engineering Course Project
### SEAMK Automation Engineering

# Background
This is the course assignment focused on learning how to use Git, GitHub, and Agile/Scrum project management.

> "The first thing you should do when you install Git is to set your user name and email address. This is important because every Git commit uses this information, and it’s immutably baked into the commits you start creating:
> 
> `$ git config --global user.name "John Doe"`
> 
> `$ git config --global user.email johndoe@example.com`"

# Introduction
The publication of the Guide to the Software Engineering Body of Knowledge (SWEBOK Guide V4.0) structures software engineering into 18 distinct Knowledge Areas (KAs):
1. Software Requirements
2. Software Architecture
3. Software Design
4. Software Construction
5. Software Testing
6. Software Operations
7. Software Maintenance
8. Configuration Management
9. Engineering Management
10. Software Process
11. Models and Methods
12. Software Quality
13. Software Security
14. Professional Practice
15. Software Economics
16. Computing Foundations
17. Mathematical Foundations
18. Engineering Foundations

# Dictionary
* **GM (Game Master):** A person who is managing the gaming session.
* **Dice Throw:** A function that generates a random number between 1 and 6 (or 1 and 10 depending on session setup).

# Requirements
To interact between our local code editor and the GitHub web interface:
1. An active email account connected to GitHub.
2. Git installed on PCs/Laptops.
3. Every step should be updated locally, provided a clear commit message, committed, and synced/pushed to the repository.

---

# Scrum Project Management

## 📋 Product Backlog
*The master list of all user stories for the project, ordered by priority.*

1. **[High]** As a GM, I want to be able to use the software in a modern web browser, because they are easy to use and easily available.
2. **[High]** As a player, I want to be able to give my character a name, because I want to be immersed into the game.
3. **[High]** As a player, I want to be able to throw a dice, because the result of the throw determines if I succeed or not in whatever I am trying to do.
4. **[Medium]** As a player, I want to be able to set my target number, so I can compare it with the result of my dice throw.
5. **[Medium]** As a player, I want to be able to choose a style and role for my character, so I can remember them.
6. **[Medium]** As a GM, I want to be able to throw a dice, so I can create a random adventure.
7. **[Low]** As a player, I want the software to save my information (number, name, style and role), so I can use them in multiple playing sessions.

## 🏃‍♂️ Sprint 1 Backlog (MVP Selection)
*Target features to create a Minimum Viable Product during this development sprint (~135 min).*

*   **(Not started)** As a GM, I want to be able to use the software in a modern web browser, because they are easy to use and easily available.
*   **(Not started)** As a player, I want to be able to give my character a name, because I want to be immersed into the game.
*   **(Not started)** As a player, I want to be able to throw a dice, because the result of the throw determines if I succeed or not in whatever I am trying to do.

---

# Data Structure
*   **Result:** Result from the latest dice throw. The value is an integer (1, 2, 3, 4, 5, or 6).
*   **Character Name:** Cool space name string (e.g., "Jim Powers").
*   **Character Style:** One of: Alien, Android, Heroic, Hot-Shot, Intrepid, or Savvy.
*   **Character Role:** One of: Doctor, Envoy, Engineer, Explorer, Pilot, Scientist, or Soldier.
---

# Software Requirements (SWEBOK V4, Chapter 01)

## 4. Requirements Specification

### Functional Requirements
* **FR-1 (Web Browser Access):** The application shall run directly in a modern web browser (Chrome, Firefox, Edge, Safari) with no installation or build step required.
* **FR-2 (Character Name):** The application shall let a player enter and update a character name string (e.g., `"Jim Powers"`).
* **FR-3 (Player Dice Throw):** The application shall generate a pseudo-random integer in the range `1` to `6` when the player triggers a dice throw and display the latest `Result`.
* **FR-4 (Target Number — Backlog #4):** The application shall let a player set a target integer and compare it against the latest dice throw result.
* **FR-5 (Character Style & Role — Backlog #5):** The application shall restrict Character Style to `{Alien, Android, Heroic, Hot-Shot, Intrepid, Savvy}` and Character Role to `{Doctor, Envoy, Engineer, Explorer, Pilot, Scientist, Soldier}`.
* **FR-6 (GM Dice Throw — Backlog #6):** The application shall allow the GM to trigger a dice throw (`1–6`, or `1–10` when configured for session setup).
* **FR-7 (Persistence — Backlog #7):** The application shall save character name, target number, style, and role across sessions (e.g., via browser `localStorage`).

### Non-Functional Requirements
* **NFR-1 (Usability):** Core Sprint 1 controls (character name input and dice throw button) shall be visible on a single screen without scrolling on desktop viewports.
* **NFR-2 (Performance):** Each dice throw shall compute and render its result in under `100 ms`.
* **NFR-3 (Portability):** The MVP shall use standard HTML, CSS, and client-side JavaScript so it opens locally or via GitHub Pages.

### Sprint 1 User Stories & Acceptance Criteria (Confirmation)
Following the 3Cs (*Card, Conversation, Confirmation*), each Sprint 1 story pairs its card with testable confirmation criteria:

1. **Browser Access (Product Backlog #1 — High)**
   * *Card:* As a GM, I want to be able to use the software in a modern web browser, because they are easy to use and easily available.
   * *Confirmation:* Opening `index.html` in a current desktop browser renders the title, character name input, and dice throw control with zero console errors.
2. **Character Name (Product Backlog #2 — High)**
   * *Card:* As a player, I want to be able to give my character a name, because I want to be immersed into the game.
   * *Confirmation:* Typing `"Jim Powers"` and confirming updates the displayed active character name immediately; blank input falls back to a clear prompt or default label.
3. **Player Dice Throw (Product Backlog #3 — High)**
   * *Card:* As a player, I want to be able to throw a dice, because the result of the throw determines if I succeed or not in whatever I am trying to do.
   * *Confirmation:* Clicking the throw button sets `Result` to an integer from `1` through `6` (`1 <= Result <= 6`) and updates the UI on every click.

## 5. Requirements Validation

| Check | Method | Pass Criteria |
| --- | --- | --- |
| Dictionary consistency | Cross-check terms against `# Dictionary` and `# Data Structure` | `GM`, `Dice Throw`, `Result`, and `Character Name` match exact spelling and value ranges (`1–6` integer for Sprint 1). |
| Ambiguity review | Check each requirement for measurable output | Every Sprint 1 item has a binary pass/fail check in Acceptance Criteria. |
| Feasibility within Sprint 1 | Compare scope to the `~135 min` Sprint 1 budget | Only Backlog items #1–#3 are included in Sprint 1; #4–#7 stay queued. |
| Stakeholder walkthrough | Test `index.html` in browser as both player and GM | Name entry and repeated dice throws work without page reload. |

## 6. Requirements Management Activities
* **Unique IDs & Traceability:** Every requirement (`FR-1` to `FR-7`, `NFR-1` to `NFR-3`) maps directly to a numbered Product Backlog item (`#1`–`#7`).
* **Change Control via Git:** Any requirement edit is made locally, committed with a descriptive message referencing the requirement or backlog ID (e.g., `docs: specify FR-1..FR-7 and Sprint 1 acceptance criteria`), and pushed to `https://github.com/finawan373/sweseamk.git`.
* **Prioritization & Status Tracking:** Backlog items stay ordered `High` -> `Medium` -> `Low`, and Sprint 1 statuses move from `(Not started)` -> `(In progress)` -> `(Done)` as commits land.
* **Baseline Versioning:** Each completed sprint is tagged or committed cleanly so prior requirement states stay auditable in Git history.

## 🏃‍♂️ Sprint 1 Backlog (MVP Selection)
*Target features to create a Minimum Viable Product during this development sprint (~135 min).*

* **(Done)** As a GM, I want to be able to use the software in a modern web browser, because they are easy to use and easily available.
* **(Done)** As a player, I want to be able to give my character a name, because I want to be immersed into the game.
* **(Done)** As a player, I want to be able to throw a dice, because the result of the throw determines if I succeed or not in whatever I am trying to do.

---

# Software Architecture (SWEBOK V4, Chapter 02)
* **Fundamentals:** Single-page client-side web application with no backend server or build pipeline, keeping deployment compatible with GitHub Pages.
* **Description:** Three logical layers inside `index.html`:
  * **Presentation (HTML/CSS):** Character name input, dice throw button, and live status panel.
  * **Interaction/Logic (JavaScript):** Input listener updating the active character name and click handler computing `Math.floor(Math.random() * 6) + 1`.
  * **State (In-memory DOM):** Holds `Character Name` and latest integer `Result` (`1–6`) during the session.
* **Process:** Designed incrementally for the Sprint 1 MVP (`#1`–`#3`), leaving target number comparison (`#4`), style/role selectors (`#5`), GM dice (`#6`), and `localStorage` persistence (`#7`) extensible for later sprints.

## 🏃‍♂️ Sprint 2 Backlog (Publishable Release)
*Remaining Product Backlog user stories selected for Sprint 2 (deadline Mon, 19th Oct at 10am).*

* **(Not started)** As a player, I want to be able to set my target number, so I can compare it with the result of my dice throw.
* **(Not started)** As a player, I want to be able to choose a style and role for my character, so I can remember them.
* **(Not started)** As a GM, I want to be able to throw a dice, so I can create a random adventure.
* **(Not started)** As a player, I want the software to save my information (number, name, style and role), so I can use them in multiple playing sessions.
## 🏃‍♂️ Sprint 2 Backlog (Publishable Release)
*Remaining Product Backlog user stories selected for Sprint 2 (deadline Mon, 19th Oct at 10am).*

* **(Done)** As a player, I want to be able to set my target number, so I can compare it with the result of my dice throw.
* **(Done)** As a player, I want to be able to choose a style and role for my character, so I can remember them.
* **(Done)** As a GM, I want to be able to throw a dice, so I can create a random adventure.
* **(Done)** As a player, I want the software to save my information (number, name, style and role), so I can use them in multiple playing sessions.

---

# Software Design & Construction (SWEBOK V4, Chapters 03 & 04)
* **Design (Ch. 03):** Separated pure dice generation (`rollDice(sides)`), state persistence (`saveCharacter()` / `loadCharacter()`), and DOM rendering (`renderSummary()`) inside `index.html`.
* **Construction (Ch. 04):** Built with vanilla HTML, CSS, and JavaScript using semantic form elements, bounded numeric input (`min="1" max="6"`), guarded JSON parsing around `localStorage`, and direct deployment via GitHub Pages.
