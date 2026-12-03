<div align="center">

# Study Aura

**AI-powered learning ecosystem**

[Repository](https://github.com/ImNatHarvey/Study-Aura) · [Quick start](QUICKSTART.md) · [Local setup](docs/LOCAL_SETUP.md)

</div>

## Overview

Study Aura turns learning sources into structured, personalized study materials. It combines a React web interface, AI generation workflows, Supabase and gamified learning to make studying more interactive.

## 👥 Collaborators

<div align="center">
  
<table>
  <tr>
    <td align="center"><a href="https://github.com/ImNatHarvey"><img src="https://github.com/ImNatHarvey.png" width="76" alt="@ImNatHarvey"/><br/><sub><b>@ImNatHarvey</b></sub></a></td>
    <td align="center"><a href="https://github.com/rewisPage"><img src="https://github.com/rewisPage.png" width="76" alt="@rewisPage"/><br/><sub><b>@rewisPage</b></sub></a></td>
    <td align="center"><a href="https://github.com/Lamar101214"><img src="https://github.com/Lamar101214.png" width="76" alt="@Lamar101214"/><br/><sub><b>@Lamar101214</b></sub></a></td>
    <td align="center"><a href="https://github.com/xtyannn"><img src="https://github.com/xtyannn.png" width="76" alt="@xtyannn"/><br/><sub><b>@xtyannn</b></sub></a></td>
    <td align="center"><a href="https://github.com/n4viii"><img src="https://github.com/n4viii.png" width="76" alt="@n4viii"/><br/><sub><b>@n4viii</b></sub></a></td>
  </tr>
</table>

</div>

## 🏆 Recognition

**2nd Runner-Up — iSITE National AI Hackathon**, hosted by Hexcore Labs Philippines, April 2026. The team competed against 30+ institutions.

<img width="2000" height="1545" alt="ISITE Team Certificate - HexCore" src="https://github.com/user-attachments/assets/419f2ca8-4776-456b-905a-a11de77d7282" />
<img width="2200" height="1700" alt="ISITE Team Certificate" src="https://github.com/user-attachments/assets/70699010-bfb4-4ad5-941c-da398f8f823d" />

## Project preview

<!-- INSERT PROJECT COVER HERE: Study Aura banner. Drag the image onto a blank line below this comment in the GitHub editor. -->
<img width="1866" height="912" alt="StudyAura_Banner" src="https://github.com/user-attachments/assets/4cb93e8f-0a46-4e85-ad9d-1d2f4abd9c56" />
<img width="1866" height="908" alt="StudyAura_Interface" src="https://github.com/user-attachments/assets/e911d2cd-de55-4aa0-8e0c-b266a06ab750" />
<img width="1868" height="911" alt="StudyAura_Module" src="https://github.com/user-attachments/assets/3a33ce53-03d0-44d7-af70-e92340d2f556" />
<!-- ADD OR REPLACE GALLERY IMAGES: Study Aura interface; Study Aura module; iSITE team certificate; Hexcore team certificate. Keep only distinct, privacy-cleared images. -->

## Features

| Module | Capabilities |
| --- | --- |
| Source management | Collect text, PDFs, images, websites and other supported learning sources |
| AI Studio | Generate quizzes, flashcards, mind maps, tables, slides and audio overviews |
| AI assistant | Learning conversations and web search integration |
| Learning modules | Organize sources and generated materials |
| Gamification | XP, titles, progression and activity tracking |
| Personalization | Account management and learning preferences |

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS |
| Data and identity | Supabase |
| Automation | n8n, Docker |
| AI | Gemini AI through automation workflows |
| Documents | jsPDF |

## Architecture

```mermaid
flowchart LR
    A[Learning sources] --> B[React frontend]
    B --> C[n8n workflows]
    C --> D[Gemini AI]
    C --> B
    B --> E[Supabase]
```

The frontend organizes learning modules and generated content; n8n handles source extraction and generation pipelines. Supabase supports account and application data. AI credentials belong in the workflow environment, not frontend bundles.

## Getting started

**Requirements:** A Node.js release compatible with Vite 8 (20.19+ or 22.12+), npm, a Supabase project, n8n instance and Gemini API access. Docker is useful for local services.

```bash
git clone https://github.com/ImNatHarvey/Study-Aura.git
cd Study-Aura/frontend
npm install
```

1. Configure the frontend `.env` using `.env.example` and the setup guide.
2. Configure Supabase authentication, database tables and appropriate row-level security.
3. Import and activate the workflows in `n8n-workflows/`.
4. Configure Gemini credentials inside n8n. Configure the frontend webhook URLs for source reading, chat, flashcards, mind maps, quizzes, slides, tables, audio and web search.

```bash
npm run dev
```

Open `http://localhost:5173`. From `frontend/`, `npm run build` creates the production build and `npm run lint` runs the configured linter.

## Documentation and limitations

- [Quick start](QUICKSTART.md)
- [Local setup](docs/LOCAL_SETUP.md)
- `frontend/` — user interface and application logic
- `n8n-workflows/` — automation pipelines

The project requires configured services to generate live AI content. Generated learning materials may contain errors and should be reviewed; do not treat output as guaranteed accurate. Keep privileged Supabase and AI credentials out of the frontend.
