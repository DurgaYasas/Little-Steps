# Little Steps — MVP website prototype

A responsive, static HTML/CSS/JavaScript prototype for a Sri Lankan multilingual motherhood and child-development knowledge platform.

## Run locally
- Open `index.html` in a browser, or
- Use VS Code Live Server for a local development server.

No build step or package installation is required.

## Deploy to Vercel
1. Create a GitHub repository and upload the contents of this folder (not the ZIP itself).
2. In Vercel, choose **Add New → Project** and import the repository.
3. Choose **Other** as the framework preset.
4. Leave Build Command and Install Command empty.
5. Set Output Directory to `.` if Vercel asks for one.
6. Deploy.

## Prototype interactions
- Browse by child stage.
- Filter by topic and stage.
- Search the sample FAQ content.
- Open a guide modal with source notes.
- Switch the visible homepage labels between English, Sinhala and Tamil.
- Sign-in and question submission are placeholders.

## Important content and localization note
This is a UX prototype, not a production medical resource. Sample answers are illustrative and have not been clinically reviewed. Do not publish them as medical advice. Sinhala and Tamil translations currently cover selected interface labels only; article content and most of the interface remain in English. Before public launch, commission professional translation and clinical review, verify every reference, and add clear emergency guidance.

## Files
- `index.html` — page structure and content
- `styles.css` — responsive visual design
- `script.js` — filtering, search, modal and language interactions
