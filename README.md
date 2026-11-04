# Dipankar Maiti — Portfolio

An ivory and white responsive portfolio with a real WebGL 3D sculpture, drag rotation, motion controls, and reduced-motion support. Three.js is bundled locally. Google Fonts is optional; system fonts work offline.

## Preview

Use Node.js 18 or newer and run `npm run dev`. Open http://127.0.0.1:3000. No dependency installation is required.

## Deploy on Vercel

Upload this folder to your own GitHub repository and import it into Vercel. Select **Other** as the framework, use `npm run build` as the build command, and `dist` as the output directory. The included vercel.json sets the output directory. No environment variables or backend are required. Alternatively, run the Vercel CLI from this folder.

## Content and verification

- GitHub profile and public repositories checked on 4 November 2026 via the GitHub API.
- One public repository found: https://github.com/dipankarmaiti881-tech/issue-of-civic . The repository contains a project description; no working application or live demo was available. The illustration is explicitly labeled a concept visual, and described capabilities are attributed to the project description.
- About text is based on the public GitHub bio. 8.6 first-year SGPA was supplied by the owner.
- Three course titles were transcribed from the supplied certificates. Certificate files are excluded from the published assets.
- LinkedIn returned HTTP 999, so its education, work history, and other profile fields could not be verified or extracted. The site links to the supplied profile without inventing those details.

Edit `dist/index.html` for content, `dist/styles.css` for presentation, and `dist/app.js` for 3D behavior. Hosting metadata under `.openai` applies only to the separate Sites preview; Vercel uses vercel.json.

## Third-party license

Three.js v0.160.1 is distributed under the MIT License; see dist/vendor/THREE-LICENSE.txt.
