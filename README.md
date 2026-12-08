Djup legal pages

Privacy policy and terms of use for the Djup app (iOS and Android).
Served via GitHub Pages at https://dfrostar.github.io/djup-legal/

Source of truth

`terms.md` and `privacy.md` are the sources. `terms.html` and `index.html` are
generated from them:

    python3 build.py

Edit the .md, never the .html. The Djup app bundles both .md files verbatim
(`assets/legal/` in the app repo), so one edit serves the website, the in-app
reader and the first-launch acceptance screen. After changing the Terms, bump
the `terms-version` comment on line 1 of `terms.md`; the app compares it with
its own `TermsAssent.documentVersion` and asks every user to accept again when
they differ.

Placeholders

Values written as `{{NAME}}` are filled in before release:
`EFFECTIVE_DATE`, `LEGAL_EMAIL`, `LEGAL_ADDRESS`, `COUNTY`, `SITE_URL`.
They depend on the operating company being formed and the domain being bought
(see docs/LEGAL-ENTITY-AND-RELEASE-GATE.md in the app repo). The release gate
includes: `grep -n '{{' terms.md privacy.md` must print nothing.
