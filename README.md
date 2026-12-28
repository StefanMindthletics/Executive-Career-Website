# Executive portfolio — private review

This Astro project restores the rendered editorial review archive to editable files.
Use Node 24, npm ci and npm run dev. Open /Executive-Career-Website/ on the indicated local server.
Run npm run build and npm run preview to review production output.

## Editing

- src/data/site.json controls the navigation and draft status. Keep both approval flags false during review.
- introductions.json and home.json contain hero and mandate text. capabilities.html and flow.html contain the two editorial exhibits.
- The other page JSON files hold entries in reading order. Keep sector, domain and case identifiers stable.
- case-studies.json maps the index to trusted, complete article fragments in src/data/cases. Only use reviewed HTML without scripts. Changes to slugs must propagate to all related links.
- visuals.json lists selected sources in src/assets. Visual.astro handles responsive images and full-size diagram links. Directory.astro and Browse.astro use the visual and scene fields. The main route handles individual case diagrams, profile, home and AI placements.
- The private review manifest does not confer public rights. Before clearing visuals, review every illustration, portrait and diagram for rights, attribution, accuracy and confidentiality. Separately approve case disclosures and career content. Do not share source or preview archives publicly.

No remote source, private evidence documents or account credentials are required to build.
