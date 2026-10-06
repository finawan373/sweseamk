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
