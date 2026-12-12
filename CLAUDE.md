# juuul.github.io — werkafspraken

Lees eerst de hoofd-md `~/CLAUDE.md` (geldt voor alle projecten). Dit bestand vult aan met projectzaken.

Hoofdsite juliaan.eu (zie `README.md`). Lees die ook.

- Elke subsite (juliaan.eu/naam/) heeft een eigen repo `juuul/<naam>` met GitHub Pages aan. Wijzig een subsite in zijn eigen repo.
- Zet een subsite niet als map in deze repo. Toegestane uitzonderingen: `mocks/` (mockups, zie hoofd-md) en `scholen/` (mag later naar eigen repo).
- Deze site is openbaar. Privé-apps horen alleen in `~/projects/dashboard`.

## Bouwen en live zetten

- Live: GitHub Pages, branch `main`, hoofdmap. Push = live na ongeveer 1 minuut.
- Geen buildstap. Check vóór push: open de gewijzigde pagina lokaal (`python3 -m http.server 8000`) en controleer links en `<meta name="robots" content="noindex">` bij mocks.
- Pushen naar live: eerst vragen.
