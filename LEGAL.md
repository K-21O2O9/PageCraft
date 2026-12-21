# PageCraft — Legal information

**Project:** Browser-based adaptive PDF editor  
**Publisher/brand:** K210209 Studios  
**Rights scope:** Original materials only, to the extent owned by or properly licensed to the relevant rights holder.  
**Contact:** k210209.studios@gmail.com

> This notice is practical project information, not legal advice, a warranty, or a guarantee that every asset or dependency has been rights-cleared. It should be reviewed by a qualified Mauritius lawyer before being relied on as binding terms.

## 1. Terms of use

By accessing PageCraft, you agree to use it lawfully, respect third-party rights and licences, and not interfere with its security, availability, or other users. You must not misrepresent authorship, affiliation, endorsement, or the origin of any document or output.

PageCraft is provided as a browser-based editing utility. Keep independent backups of important source files and exported documents. Check exported files before relying on them. Do not use the tool as a substitute for legal, financial, medical, engineering, or other professional review.

Do not submit or process documents containing confidential, sensitive, privileged, or personal information unless you have authority to do so and have assessed the risks of using the browser, hosting provider, external CDNs, and any browser extensions installed.

The proprietary LICENSE applies only to original materials the relevant rights holder owns or is authorised to license. It does not restrict rights granted by third-party licences or rights that cannot lawfully be restricted.

## 2. Privacy and document handling

The repository README describes PageCraft as a browser-side application. The reviewed index.html loads application libraries, styles, and fonts from public CDNs. Those services and the hosting provider may receive ordinary connection information such as IP address, browser/device details, request time, and requested resources under their own terms.

The reviewed source also sends an ecosystem-presence heartbeat to a Supabase project. While the page is visible, it sends a generated session identifier and the app identifier "pagecraft" approximately every 25 seconds. The session identifier is stored in localStorage. The JSON body of this heartbeat does not include PDF bytes. The editor separately uses browser IndexedDB (database PageCraftDB) for session autosave, including PDF document data; this is browser-profile storage and may persist until cleared through the app or browser controls.

No PDF-document upload was identified in the reviewed heartbeat request. This is a source-level observation, not a guarantee about browser extensions, hosting/provider logs, future versions, or other network activity. Users should retain independent copies and avoid processing sensitive documents unless they accept the risks of local browser storage and third-party service connections.

## 3. Third-party software and assets

Known dependencies are listed in THIRD_PARTY_NOTICES.md. Their own licences govern those components. The inventory is based on the current HTML source and is not a complete software bill of materials, a transitive dependency audit, or proof of rights in every icon, image, font, template, or other asset.

The Tailwind and Google Fonts requests are not version-pinned in the source. The exact content served by those endpoints may change. Pin versions or self-host only after checking the exact package and font licence notices.

## 4. Disclaimer and liability

PageCraft is provided "AS IS" and "AS AVAILABLE" to the maximum extent permitted by applicable law. No guarantee is made that editing, OCR-like operations, formatting, rendering, conversion, downloads, or document compatibility will be error-free or uninterrupted. To the maximum extent permitted by law, the project author disclaims liability for indirect or consequential loss. Nothing in this notice excludes liability, statutory rights, or consumer protections that cannot lawfully be excluded or limited.

## 5. Copyright, rights reports, and updates

Original code, text, interface design, and other original materials remain with their respective lawful rights holders. Third-party materials remain with their own owners. A public GitHub repository does not place original materials in the public domain.

For a rights concern, identify the exact URL and file/path, describe the material, provide evidence of the rights you hold, and contact k210209.studios@gmail.com. Do not send passwords or unnecessary sensitive information.

Last reviewed: 21 December 2026.
