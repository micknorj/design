# Shared styles

`src/base.css` supplies system typography, spacing, controls, keyboard focus, motion preferences and the About dialog. `src/tools.css` adds the charcoal palette and utility layouts for Mick’s Tools. Tarot uses only the foundations. The workspace’s `design.md` describes the design decisions.

Keep this repository beside each consumer. Static pages link to `../design/src/base.css` and, for tools, `../design/src/tools.css`. Open the static pages directly or serve just the public site and these CSS paths at their sibling mounts. Hopper and MTcord describe their development commands in their READMEs. MTcord bundles the CSS at package time.

Publish the repository root on GitHub Pages before publishing consumers. Check [base.css](https://micknorj.github.io/design/src/base.css) and [tools.css](https://micknorj.github.io/design/src/tools.css) return CSS. The websites use these live files without a fallback. GitHub Pages may process ordinary connection information. These styles load no external resources.

Before each update, preview all five consumers. Check narrow and wide layouts, keyboard focus, About dismissal, increased text size, reduced motion and blocked CSS. Rebuild the extension and check the recorded CSS hashes. No install or build is needed here.

[MIT License](LICENSE)
