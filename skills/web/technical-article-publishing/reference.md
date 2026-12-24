# Technical Article Publishing — Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative only — load-bearing lines; replace `<...>` placeholders.

## Responsive diagram with lightbox link

```html
<figure class="article-figure">
  <a href="/img/<slug>/fig-1.svg" class="lightbox-trigger">
    <picture>
      <source media="(max-width: 640px)" srcset="/img/<slug>/fig-1-phone.svg">
      <img src="/img/<slug>/fig-1.svg" width="960" height="540" alt="<What the diagram shows>">
    </picture>
  </a>
  <figcaption>Figure 1. <Caption></figcaption>
</figure>
```

Swap point: a 960-wide canvas whose smallest label is 14 px drops below 11 px when the column is narrower than 960 × 11 / 14 ≈ 754 px, so swap at or above that width.

## Dialog lightbox

```html
<dialog id="lightbox"><button type="button" class="lightbox-close">Close</button><img alt=""></dialog>
```

```js
// ...
trigger.addEventListener('click', function (e) {
  e.preventDefault();
  img.src = trigger.href; img.alt = trigger.querySelector('img').alt;
  lastTrigger = trigger; dialog.showModal(); closeBtn.focus();
});
dialog.addEventListener('click', function (e) { if (e.target === dialog) dialog.close(); }); // backdrop
dialog.addEventListener('close', function () { if (lastTrigger) lastTrigger.focus(); });   // Esc closes natively
```

The empty `alt` on the dialog image is intentional, so exclude it from any "every image loaded" check.

## Table to cards on phones

```css
@media (max-width: 640px) {
  .article-table thead { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); }
  .article-table tr { display: block; margin-bottom: 1rem; }
  .article-table th[scope="row"] { display: block; font-weight: 700; }
  .article-table td { display: block; }
  .article-table td::before { content: attr(data-label) ": "; font-weight: 600; }
}
```

## Image spec

| Image | Size | Safe area / rules | Format, cap |
|---|---|---|---|
| Desktop diagram | 960 wide | Labels ≥ 14 px | SVG, < 200 KB |
| Phone diagram | 384 wide | Labels ≥ 12 px, recomposed (not scaled) | SVG, < 150 KB |
| Hero | 1600×900 | Logo ≥ 64 px from edges; subject in central 80% | JPG, < 400 KB |
| Social | 1200×630 | Content in central 1080×560; solid background | JPG, < 600 KB |

One distinct hero and social image per part of a series.

## Pre-commit scan and image proof

```bash
grep -rniE '<!--|private|handover|draft|<provisional-year>' <site>/insights/ || echo clean
curl -s https://www.<domain>/img/<slug>/hero.jpg | sha256sum; sha256sum <source>/hero.jpg
```
