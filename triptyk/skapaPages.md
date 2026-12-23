Enkelt och robust blir det med **Jekyll**, som passar GitHub Pages och låter dig behålla kapitlen som Markdown. Jag kollade repot: det finns ännu inga egna layouter eller GitHub Actions-workflow för sidan, så du behöver lägga till sidans skal.

**Föreslagen struktur:**

```text
_data/triptyk.yml       # kapitelmenyn
_layouts/triptyk.html   # sidhuvud, meny, sökfält och innehåll
assets/triptyk.css      # layout och övergångar
assets/triptyk.js       # menyknapp och sökning
triptyk/kap1.md … kap8.md
```

Lägg Jekyll-front matter överst i varje kapitel, till exempel:

```yaml
---
layout: triptyk
title: Kapitel 1 – Grundregler
permalink: /triptyk/kap1/
---
```

Låt layouten hämta kapitelordningen från `_data/triptyk.yml`. Menyknappen bör vara en riktig knapp med `aria-controls` och `aria-expanded`; då går menyn att dölja och visa både med mus och tangentbord. På mobil kan den visas som en utdragbar sidopanel.

För **sökning i hela kapiteltexten** kan Jekyll generera en liten `search.json` med kapitelrubrik, URL och text. JavaScript kan söka i den lokalt i webbläsaren—för åtta kapitel behöver du ingen söktjänst eller backend. Om sökfältet bara ska filtrera kapitelnamnen räcker det att filtrera menylistan direkt.

För kapitelbyten kan du använda webbläsarens **View Transitions API** utan att bygga en egen SPA:

```css
@view-transition {
  navigation: auto;
}

main {
  view-transition-name: chapter-content;
}

::view-transition-old(chapter-content),
::view-transition-new(chapter-content) {
  animation-duration: 180ms;
}

@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(chapter-content),
  ::view-transition-new(chapter-content) {
    animation-duration: 0s;
  }
}
```

Det ger en kort övergång vid navigering mellan sidor på samma webbplats i webbläsare som stöder funktionen. I övriga webbläsare fungerar kapitellänkarna ändå som vanligt. När sidan är klar aktiverar du GitHub Pages under **Settings → Pages**, med `main` och repo-roten som källa.
