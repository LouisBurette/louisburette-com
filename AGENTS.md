# louisburette-com

Landing personnelle de Louis Burette, product builder freelance. Trois langues
(FR par défaut, EN, ES) et un agent conversationnel branché sur n8n. En
production sur louisburette.com, hébergé par Vercel.

vault: ../../../../brain/autorise/projects/louisburette-com.md

## Stack

Next 15.5.20 (App Router, Turbopack), React 19.1.0, TypeScript. `next-intl`
pour l'i18n par sous-chemin (`/`, `/en`, `/es`).

## Pièges

- **Pas de Tailwind dans ce dépôt.** Les styles sont en inline styles et dans
  `app/globals.css` (keyframes, classes d'interaction, media queries). Ne pas
  introduire de classes utilitaires par réflexe.
- Une couleur critique à l'UI s'écrit `style={{ backgroundColor: '#hex' }}`.
  Les classes de couleur custom ne se génèrent pas fiablement en JSX.

## Ne pas toucher

Les URL de webhook n8n. Elles vivent dans `.env`, leurs noms dans
`.env.example`.
