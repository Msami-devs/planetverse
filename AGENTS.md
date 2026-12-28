# Planetverse project guide

## Project context

Planetverse is a single-page informational landing site about the Sun and the eight planets that orbit it. The audience is a general visitor exploring our solar system. Keep the content clear, approachable, scientifically grounded, and easy to scan.

## Scope and content

- Cover the Sun and exactly these eight planets: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, and Neptune.
- Include useful planet properties such as classification, orbital period, distance from the Sun, diameter, and moon count, plus key facts about the Sun.
- Classify the inner four planets as terrestrial/rocky, Jupiter and Saturn as gas giants, and Uranus and Neptune as ice giants.
- Do not add dwarf planets, exoplanets, moons, or other objects as planets in the main lineup. The page may mention these only to clarify the scope.
- Treat numerical astronomy facts as approximate where appropriate. Moon counts and other changing discoveries should be described as known/approximate and can change; verify them against a reliable source before updating.

## Implementation and design

- The site currently lives in `index.html`; its HTML, CSS, and JavaScript are intentionally kept together in that one file. Preserve this setup unless the project requirements explicitly change.
- Whenever the user or an agent changes code, update this `AGENTS.md` in the same work to reflect any resulting changes to the site structure, behavior, conventions, or validation. Keep the guidance accurate without adding a change log for routine edits.
- There is no separate build system or dependency manifest. Avoid adding frameworks, packages, or extra files for simple page changes.
- Preserve the existing dark, space-inspired visual style, responsive layout, orbital illustration, and accessible motion/hover behavior.
- Keep the planet navigation anchors aligned with the corresponding planet section IDs.
- The planet classification filters are interactive: when changing planet cards or classification labels, keep the filter categories and `data-class` values consistent.
- Maintain semantic HTML, keyboard-accessible controls, useful accessible names, and the reduced-motion preference.
- Keep smooth motion subtle and CSS-led: reveal sections with IntersectionObserver, preserve hover depth and 3D tilt only for fine pointers, and disable decorative motion under `prefers-reduced-motion`.
- Keep edits focused on the request; do not rewrite unrelated content or introduce external assets/dependencies without a clear need.

## Validation

- For content or layout changes, check that all eight planets and the Sun remain represented and that page navigation targets still exist.
- For JavaScript changes, verify the related interaction (especially classification filters) and check for syntax errors.
- Since there is no configured test/build command, use a browser/manual check when available and otherwise perform focused static checks.