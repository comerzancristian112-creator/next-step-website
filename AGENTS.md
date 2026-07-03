# AGENTS.md

## Project

This repository is for the NEXT STEP personal brand website.

Brand: NEXT STEP  
Owner: Comerzan Cristian  
Language: Romanian  
Tone: direct, professional, athletic, clean.  
Use Romanian diacritics everywhere.

## Tech stack

Use:
- Next.js App Router
- TypeScript
- Tailwind CSS
- Next/Image
- Lucide React
- React Hook Form
- Zod
- Framer Motion only for subtle animations

Avoid:
- Heavy backend
- Paid services
- Hardcoded secrets
- Payment processing
- Generic placeholder copy
- Guaranteed result claims

## Working rules

Before editing:
1. Inspect the existing repo structure.
2. Read package.json.
3. Inspect public assets.
4. Reuse the existing structure when possible.
5. Explain the implementation plan before large changes.

While editing:
1. Keep content editable through data files where useful.
2. Do not invent asset names.
3. Use branded placeholders when images are missing.
4. Use semantic HTML.
5. Use one H1 per page.
6. Use accessible labels and alt text.
7. Keep layout responsive.
8. Keep the site production-ready for Vercel.

Contact form:
1. Do not store sensitive health data.
2. Do not require API secrets.
3. Use Zod validation.
4. Keep user input after validation errors.
5. Provide mailto and WhatsApp fallback after successful validation.
6. Add /api/contact only as a prepared future endpoint. It must validate and return success but not store data.

Legal:
1. Do not claim guaranteed results.
2. Include medical disclaimer.
3. Include results disclaimer.
4. Include privacy note near contact form.
5. External links must use rel="noopener noreferrer".

Quality gates:
1. Run lint.
2. Run build.
3. Fix all TypeScript, lint, and build errors.
4. Summarize changed files after each major phase.
