# Midnight at BMSIT – Cartoon Escape Adventure

## About the Project

Midnight at BMSIT is a spooky, cartoon-style campus escape adventure game developed as a Web Technology Mini Project. The game takes place on a fictional BMSIT campus after midnight, where players must explore different locations, collect useful objects, solve puzzles, avoid zombies, and find a way to escape.

The game provides an interactive and entertaining experience with animated environments, randomized puzzles, sound effects, and multiple difficulty levels.

## Features

- **Six-Stage Adventure:** Explore the Classroom Block, Central Library, Robotics & Maker Lab, Canteen, Auditorium, and Main Gate.
- **Randomized Puzzles:** Codes, clues, and object sequences change with each new game.
- **Inventory System:** Collect and use useful objects such as keys, torch, fuse, map, and access-card fragments.
- **Zombie Encounters:** Avoid zombies, manage noise, hide, and use distractions.
- **Multiple Difficulty Levels:** Choose Relaxed, Normal, or Quick mode.
- **Timer and Scoring:** Complete the adventure within the available time.
- **Progress Saving:** Best scores, completion count, and preferences are stored using browser local storage.
- **Sound Effects:** Interactive audio and ambient sound effects.
- **Animations:** Cartoon-style scenes and animated game elements.

## Technologies Used

- React 19
- TypeScript
- Vite
- Tailwind CSS 4
- Lucide React
- Motion

## Installation and Setup

### Prerequisites

- Node.js
- npm
- Web browser

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
```

### Step 2: Navigate to the Project Folder

```bash
cd WEBTECH-MINI-PROJECT
```

### Step 3: Install Dependencies

```bash
npm install
```

### Step 4: Run the Development Server

```bash
npm run dev
```

Open the local URL displayed in the terminal to play the game.

## Available Commands

| Command | Description |
|---|---|
| npm run dev | Starts the development server |
| npm run build | Creates the production build |
| npm run preview | Previews the production build |
| npm run lint | Checks TypeScript errors |

## How to Play

1. Open the game and select a difficulty level.
2. Start your adventure on the BMSIT campus.
3. Explore different locations and interact with objects.
4. Collect useful items and clues.
5. Solve puzzles to unlock new locations.
6. Avoid zombies using hiding places and distractions.
7. Manage your time and complete all six stages.
8. Escape through the Main Gate or an available alternate route.

## Project Structure

```text
WEBTECH-MINI-PROJECT/
│
├── public/
│   └── assets/
│
├── src/
│   ├── assets/
│   │   └── images/
│   │
│   ├── components/
│   │   ├── AdventureHud.tsx
│   │   ├── AdventureModals.tsx
│   │   ├── AdventureTitleScreen.tsx
│   │   ├── CartoonScene.tsx
│   │   └── ...
│   │
│   ├── game/
│   │   ├── adventureAudio.ts
│   │   ├── adventureData.ts
│   │   ├── adventureTypes.ts
│   │   └── ...
│   │
│   ├── App.tsx
│   ├── index.css
│   └── main.tsx
│
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Deployment

The project can be deployed using platforms such as Vercel or Netlify.

### Vercel Deployment

1. Push the project to GitHub.
2. Open Vercel and import the GitHub repository.
3. Select Vite as the framework.
4. Set the build command to `npm run build`.
5. Set the output directory to `dist`.
6. Click Deploy.

## Data Storage

The game uses browser Local Storage to save selected progress, best scores, completion count, and sound preferences. Saved information is specific to the browser and device.

## Conclusion

Midnight at BMSIT combines web technologies, interactive gameplay, animations, puzzles, and sound effects to create an engaging campus escape adventure. The project demonstrates the practical application of modern frontend development technologies.

## Project Type

Web Technology Mini Project

**Project Name:** Midnight at BMSIT – Cartoon Escape Adventure
