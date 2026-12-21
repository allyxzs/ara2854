# Contributing to ARA 2854 — Heritage Guide · Navigations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent. Content, translations, tests and accessibility fixes are welcome.

## Principles
- **Local-first:** opening `index.html` must keep working with no build step, account or server — essential on a quay with no signal. No trackers or network calls sending visitor notes anywhere.
- **Honest interpretation:** distinguish evidence, tradition and speculation; never invent dates or quotations; name colonisation and enslavement plainly and centre descendant communities.
- **Trilingual parity:** every user-facing string, prompt and document exists in EN, PT (pt-BR) and ES. Update all three in the same PR, or mark missing translations clearly.
- **Access and safety:** routes and scripts consider mobility, tides, weather and community protocols; practical details must be verified with official sources.

## Development
1. Clone and open `index.html`; nothing to install.
2. Small, focused commits with clear messages.
3. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   They check page structure, the three language blocks, required files (`docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`) and the CI/Pages workflows. CI runs the same command on push and pull request.
4. Check interface changes in EN, PT and ES, at mobile width and with keyboard only.

## Content
- Scenarios in `examples/scenarios.md`: situation, prompt, good-answer criteria, PT/ES summaries.
- Guide improvements in `docs/guide.md`, keeping language sections in parity.
- Cite sources for historical claims and credit communities and repositories.

## Pull requests
Describe the change, note translation gaps, confirm `node tests/run.mjs` passes. Contributions are licensed under the repository's MIT license.

## Português (resumo)
Mantenha o caráter local-first, a paridade trilíngue EN/PT/ES e a interpretação honesta e acessível. Rode `node tests/run.mjs` antes de enviar.

## Español (resumen)
Mantén el carácter local-first, la paridad trilingüe EN/PT/ES y la interpretación honesta y accesible. Ejecuta `node tests/run.mjs` antes de enviar.
