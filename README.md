# Little Steps — revised MVP prototype

A static UX prototype exploring a stage-first entry experience for a Sri Lankan motherhood and child-development knowledge platform.

## What's changed
- The entry experience asks whether the visitor is pregnant or has a child.
- Pregnancy visitors can choose a trimester; caregivers can choose a child age range.
- A stage-aware panel appears with relevant starter questions and an easy stage-change action.
- Search is available independently on the same page, so users can search without onboarding or signing in.
- Topic categories and popular questions remain available to everyone.

## Run locally
Open `index.html` in a browser, or use VS Code Live Server. No build step or package installation is required.

## Deploy to Vercel
Import this repository into Vercel. Choose **Other** as the framework preset. Leave Build Command and Install Command empty; set Output Directory to `.`.

## Prototype limitations
- The age/trimester selection is local demo state, not a saved account profile.
- Search only matches the small sample question set bundled in `script.js`.
- Language selector is a visual placeholder; content is currently English.
- All sample health answers are illustrative and are not clinically reviewed. They must not be published as medical advice. Before launch, replace them with content based on authoritative sources and reviewed by qualified Sri Lankan healthcare professionals, with proper Sinhala and Tamil translation review.
- Sign-in is a placeholder; there is no authentication, CMS or database.
