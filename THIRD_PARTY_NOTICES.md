# Third-Party Notices — PageCraft

This inventory was prepared from the current repository index.html on 21 December 2026. It is a source-level inventory, not a complete software bill of materials, a transitive dependency audit, or legal certification. Upstream licences control each component; this file does not relicense K210209 Studios original materials.

| Component | Version in source | Licence | Upstream licence / terms |
|---|---:|---|---|
| Tailwind CSS CDN | Unpinned | MIT | https://github.com/tailwindlabs/tailwindcss/blob/v3.4.17/LICENSE |
| Font Awesome Free | 6.4.0 | Code: MIT; icons: CC BY 4.0; web fonts: SIL OFL 1.1 | https://github.com/FortAwesome/Font-Awesome/blob/6.4.0/LICENSE.txt |
| PDF.js | 3.11.174 | Apache-2.0 | https://github.com/mozilla/pdf.js/blob/v3.11.174/LICENSE |
| Fabric.js | 5.3.1 | MIT | https://github.com/fabricjs/fabric.js/blob/v5.3.1/LICENSE |
| pdf-lib | 1.17.1 | MIT | https://github.com/Hopding/pdf-lib/blob/v1.17.1/LICENSE.md |
| downloadjs | 1.4.7 package metadata | MIT declared in published package metadata | https://unpkg.com/downloadjs@1.4.7/package.json |
| Dancing Script | Google Fonts | SIL OFL 1.1 | https://github.com/google/fonts/blob/main/ofl/dancingscript/OFL.txt |
| Inter | Google Fonts | SIL OFL 1.1 | https://github.com/google/fonts/blob/main/ofl/inter/OFL.txt |
| JetBrains Mono | Google Fonts | SIL OFL 1.1 | https://github.com/JetBrains/JetBrainsMono/blob/master/OFL.txt |

## Important compliance notes

- Preserve upstream copyright notices, licence files, attribution, and NOTICE files when copying, bundling, modifying, or redistributing the relevant components.
- Font Awesome has separate licence terms for code, icon artwork, and font files. Do not treat these as interchangeable.
- Tailwind is loaded from an unpinned CDN endpoint. The versioned upstream link is a licence reference, not proof that the CDN served that exact version on every page load.
- Google Fonts family-specific OFL notices apply to the font software. The font licence does not grant rights to unrelated project code, logos, or brand assets.
- The downloadjs 1.4.7 package metadata declares MIT, but the fetched JavaScript header identifies itself as v4.2. A separate LICENSE file was not available at the checked package path, so the package-version/source provenance is not fully reconciled. Verify the exact delivered asset and preserve its attribution before bundling or redistributing it.
- The source review does not clear every image, icon, template, document sample, font binary, or user-supplied asset, and does not inspect all transitive dependencies.
- Before producing an offline/self-contained bundle, record exact dependency versions and include all corresponding licence and attribution files.

The central downloadable collection is maintained at:
https://k210209-studios.online/legal/THIRD_PARTY_LICENSES.md
