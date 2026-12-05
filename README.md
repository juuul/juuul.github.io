# juliaan.eu

Deze repo is de hoofdsite: juliaan.eu (zie `CNAME`). Hier staan alleen de startpagina en losse pagina's die bij de hoofdsite horen.

## Subsites: elke subsite een eigen repo

Zo werk ik voor alle subsites (juliaan.eu/naam/):

- Elke subsite heeft een **eigen repo** onder `juuul`, met de naam van het pad. Repo `badkamer` wordt juliaan.eu/badkamer/.
- In die repo staat **GitHub Pages aan** (Settings → Pages → branch `main`, map `/ (root)`).
- GitHub zet de subsite dan vanzelf onder juliaan.eu, omdat deze repo het domein heeft.
- Zet een subsite **niet** als map in deze repo. Anders zijn er twee versies en raakt er één verouderd.

Bestaande subsites met een eigen repo:

| Pad | Repo |
| --- | --- |
| juliaan.eu/badkamer/ | `juuul/badkamer` |
| juliaan.eu/verbouwing/ | `juuul/verbouwing` |
| juliaan.eu/koken/ | `juuul/koken` |

Nog als map in deze repo: `scholen/`. Die kan later ook naar een eigen repo.

## Nieuwe subsite maken

1. Maak een repo `juuul/<naam>` met een `index.html` in de hoofdmap.
2. Zet GitHub Pages aan op `main`, map `/ (root)`.
3. Na een paar minuten staat hij op juliaan.eu/<naam>/.

Wijzig je een subsite, doe dat dan in de eigen repo van die subsite, niet hier.
