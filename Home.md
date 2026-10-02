## 🐶 NEXUS-9: ESCAPE LABORATORY

### *A Educational 2D Programming Escape Room Game*

![STATUS](https://img.shields.io/badge/STATUS-IN%20DEVELOPMENT-brightgreen)  ![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter) ![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart) ![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js) ![Express](https://img.shields.io/badge/Express.js-REST-000000?logo=express) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql) ![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github) ![Jira](https://img.shields.io/badge/Jira-Project-0052CC?logo=jira) ![Figma](https://img.shields.io/badge/Figma-UX%2FUI-F24E1E?logo=figma)

### 🐶 Escape • Think • Solve • Win

### 📖 About the Project
NEXUS-9: Escape Laboratory is an academic software engineering project developed by students of the Analysis and Software Development (ADSO) program at SENA – Centro de Diseño Tecnológico e Innovación (CDTI).

The objective is to create an educational 2D Escape Room where players solve programming challenges, conditional puzzles, and logical sequences while cooperating to escape before time runs out.

The project follows the Scrum Framework, uses Jira Software for project management, Git & GitHub for version control, and GitHub as the official project documentation platform.


### 👥 Development Team
Juan Felipe Marín Restrepo — Scrum Master

Dylan Yesid Cardona Posada — Developer

Juan David Vinasco Pérez — Developer

Karen Daniela Tamayo — Developer

### 🎮 Game Overview
Story
A brave female Jack Russell Terrier named K-9 wakes up trapped inside a mysterious high-tech laboratory filled with programming puzzles, encrypted terminals, and logical challenges.

Every solved puzzle unlocks a new area.

Every room teaches programming concepts.

Time is running out...

Can you escape?

Main Features
🐶 Female Jack Russell main character (K-9).

🎮 2D Educational gameplay focused on click/tap interactions, inventory, and panels.

🧩 Programming & Logic Puzzles featuring conditional statements (if/else), sequences, and code validation.

🚪 Multi-level MVP structure including Control Room and logical challenges.

### 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Frontend | Flutter / Dart |
| Backend | Node.js / Express |
| Base de datos | PostgreSQL |
| API | REST |
| Diseño | Figma / Canva |
| Gestión | Jira Software |
| Control de versiones | Git / GitHub |
| Pruebas API | Postman |
| IDE | Visual Studio Code / Android Studio |

### 🔗 Project Links
- **🎨 Figma Workspace:** [View UI/UX Designs Here](https://www.figma.com/design/fAZwuiqL1dUvo6aENScdpN/Sin-t%C3%ADtulo?node-id=0-1&t=v0tUPjcIQVgs12Ty-1)
- **📋 Jira Board:** [View Project Management Here](https://juanfelipemarinrestepo.atlassian.net/jira/software/projects/KAN/boards/1?filter=&groupBy=none&atlOrigin=eyJpIjoiY2JlMTAxN2M0NzZlNGM4NGI2NmIwMDZlOWVkMjRmMDIiLCJwIjoiaiJ9)


### 📌 System Diagrams

| General Architecture | Components Diagram (Frontend / Backend) |
| :---: | :---: |
|<img width="400" height="400" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/ade6b1a0-7140-4d61-9ca4-b3111b43a574" />| <img width="400" height="400" alt="Diagrama de Componentes drawio" src="https://github.com/user-attachments/assets/521c79db-5df3-48f1-9fa3-757cfb405bf2" />|
| **Class Diagram** | **Deployment Diagram (Client - Server - DB)** |
|<img width="400" height="400" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/c79dbfe9-cc23-41a5-91e1-116d7ca99493" />| <img width="400" height="400" alt="Diagrama de despliegue drawio" src="https://github.com/user-attachments/assets/54b2fcad-3076-4dd6-bbf6-a726b677a8e0" />|
| **Activity Diagram** | |
|<img width="400" height="400" alt="diagrama de actividades2 drawio" src="https://github.com/user-attachments/assets/d3973b84-7b86-407b-be0f-9f3c98699b49" />| |


### 🎨 UI/UX Mockups and Prototypes

| Main Level Dashboard | First Puzzle Panel (Selection) |
| :---: | :---: |
| ![Main Level Dashboard](https://github.com/user-attachments/assets/dc563787-e2d6-4f3d-a10b-30e6077477d7) | ![First Puzzle Panel (Selection)](https://github.com/user-attachments/assets/93663780-1570-4ea2-b41c-e1d583be007f) |
| **First Puzzle Panel (Solved)** | **First Puzzle Panel (Transition / Next)** |
| ![First Puzzle Panel (Solved)](https://github.com/user-attachments/assets/23ebaa55-ed16-40b3-ab5d-c23a8ad5132d) | ![First Puzzle Panel (Transition / Next)](https://github.com/user-attachments/assets/a49ee497-a813-4fa9-abb3-3352587a02d6) |
| **Second Puzzle Panel (Conditions)** | **Second Puzzle Panel (Validated / Next)** |
| ![Second Puzzle Panel (Conditions)](https://github.com/user-attachments/assets/c6d746b8-f822-424a-99bc-4f10d69e0f00) | ![Second Puzzle Panel (Validated / Next)](https://github.com/user-attachments/assets/ca752e20-17fe-43e4-8f7f-f12cc347839e) |
| **Third Puzzle Panel (Code Keypad)** | **Level Victory Screen** |
| ![Third Puzzle Panel (Code Keypad)](https://github.com/user-attachments/assets/c864389b-6664-4733-b96b-9fe987a7df05) | ![Level Victory Screen](https://github.com/user-attachments/assets/e4ded0b8-b8fc-4c87-bc53-330e05204cd5) |
| **Level Reward Screen (Key Obtained)** | **Level 3 Summary / Transition Screen** |
| ![Level Reward Screen (Key Obtained)](https://github.com/user-attachments/assets/25d99d3a-5d8b-4ed2-a38a-c105b90685a9) | ![Level 3 Summary / Transition Screen](https://github.com/user-attachments/assets/9813be28-457b-4645-b22e-41f90bd04268) |

### 🏗️General structure Level 2

```text
escaperoom/
└── frontend/
    └── lib/
        ├── screens/
        │   └── level_select_screen.dart           
        └── levels/
            └── level_02/
                ├── models/                        
                │   └── level_02_state.dart
                ├── logic/                         
                │   ├── puzzle_1_logic.dart
                │   ├── puzzle_2_logic.dart
                │   └── puzzle_3_logic.dart
                ├── screens/                       
                │   ├── level_02_screen.dart
                │   ├── puzzle_1_screen.dart
                │   ├── puzzle_2_screen.dart
                │   ├── puzzle_3_screen.dart
                │   ├── level_3_transition_screen.dart
                │   └── victory_screen.dart
                └── widgets/                       
                    ├── condition_row.dart
                    ├── door_card.dart
                    ├── keypad.dart
                    ├── level2_window.dart
                    └── pixel_ui.dart
```


### ⚡ Development Workflow
The team implements an agile framework to organize and track project deliveries:

Product Backlog Planning

Sprint Planning

Daily Standup & Tracking

Sprint Review

Retrospective & Continuous Improvement

All tasks and assignments are managed through Jira Software.

### 📊 Current Project Status
🟢 Planning & Analysis ✔️
🟢 Active Development 🔄
🟡 Testing & QA ⏳
🟣 MVP Deployment 🔜


### 📜 License & Academic Notes
This repository was created exclusively for academic purposes.

Developed for the ADSO program at SENA.

© 2026 NEXUS-9 Team
