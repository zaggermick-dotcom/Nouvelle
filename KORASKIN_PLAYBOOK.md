# 📘 KORASKIN — PLAYBOOK COMPLET (à garder et réutiliser)

> **À quoi sert ce document ?**
> Je ne garde **aucune mémoire entre deux sessions** (l'environnement est remis à zéro à chaque fois).
> Ce fichier est ta **mémoire portable** : garde-le, et au démarrage de ta nouvelle boutique Dawn,
> colle-le (ou son contenu) dans le chat. Tu retrouveras : la marque, tous les prompts, et le code de tes thèmes.

---

## 1) 🌿 LA MARQUE — synthèse des 35 docs

> ⚠️ Honnêteté : ceci est **ma synthèse** de tes 35 documents de référence, pas une copie mot à mot.
> Les 35 docs originaux restent ta source officielle (garde-les sur Google Drive / Notion).

**Nom :** KORASKIN
**Catégorie :** Soin capillaire naturel (sérum cuir chevelu + kit d'activation)
**Promesse :** « Repars de la racine. » — cuir chevelu sain → cheveux visiblement plus denses, 2 min/jour.
**Ton :** honnête, doux, premium accessible, tutoiement, zéro fausse promesse, zéro faux avis.

**Piliers produit**
- 100 % naturel / vegan / clean / cruelty-free
- Routine de 2 min/jour, sans rinçage, non gras
- Essai 60 jours satisfait ou remboursé
- Actifs : Romarin, Ricin, Biotine, Jojoba & Argan

**Produits & prix**
| Produit | Variante | Prix | Prix barré |
|---|---|---|---|
| Sérum croissance | 1 flacon | 39,99 $ | 59,99 $ |
| Sérum croissance | 2 flacons (cure 2 mois) | 69,99 $ | 119,98 $ |
| Sérum croissance | 3 flacons (cure complète) | 94,99 $ | 179,97 $ |
| Routine Complète (Kit + Sérum) | — | 64,99 $ | 109,98 $ |

**Codes promo :** `KORA10` (−10 % 1re commande)
**Réassurance standard :** 🔒 Paiement sécurisé · 🚚 Livraison gratuite dès 50 $ · ↩️ Essai 60 jours

**Charte couleurs (à réutiliser sur Dawn)**
- Vert forêt (primaire / boutons) : `#1F4D36`
- Or / accent : `#C9A86A`
- Fond crème : `#F7F5EF`
- Vert foncé texte : `#143024`

**Règles éditoriales clés (issues des docs)**
- Doc « avis » : **jamais de faux témoignage** → carrousel honnête tant qu'il n'y a pas de vrais avis.
- Bénéfices toujours formulés « apparence de » / « visiblement » (pas de promesse médicale).
- Résultats annoncés : 8 à 12 semaines avec constance.

---

## 2) 🧱 LES PROMPTS (réutilisables sur la nouvelle boutique Dawn)

Copie-colle ces prompts un par un dans ta nouvelle session.

### Prompt 0 — Contexte (toujours en premier)
```
Voici ma marque KORASKIN. [colle la section 1 de ce playbook]
Boutique sous thème Dawn. Langue FR (français canadien, $). Tutoiement.
Respecte la charte couleurs et les règles éditoriales (zéro faux avis, zéro promesse médicale).
```

### Prompt 1 — Page produit qui convertit
```
Construis la page produit du Sérum sous Dawn avec, dans l'ordre :
hero (galerie + buy box), réassurance 4 colonnes, problème→solution,
ingrédients (4 actifs), routine en 3 étapes, upsell bundle, carrousel d'avis,
comparatif KORASKIN vs autres, garantie 60 jours, FAQ, CTA final.
Couleurs de marque. Textes honnêtes.
```

### Prompt 2 — Sélecteur de pack (priorité conversion)
```
Ajoute sous la buy box un « Sélecteur de pack » : cartes 1/2/3 flacons,
prix barrés + économies, badges « LE PLUS POPULAIRE » et « MEILLEURE VALEUR »,
ajout au panier en 1 clic. Présélectionne le pack 2 flacons.
(Code fourni en section 3 de ce playbook — adapte-le à Dawn.)
```

### Prompt 3 — Carrousel d'avis (honnête)
```
Ajoute un carrousel d'avis SANS faux avis : état « Sois le premier » tant
qu'il n'y a pas de vrai avis, puis blocs d'avis (note ★, texte, prénom, ville,
✓ vérifié) que j'ajouterai moi-même.
(Code fourni en section 3.)
```

### Prompt 4 — Page d'accueil
```
Page d'accueil Dawn : hero « Repars de la racine », réassurance, best-sellers,
routine 3 étapes, carrousel d'avis, garantie, CTA final code KORA10.
```

### Prompt 5 — Réglages globaux
```
Applique la charte : vert #1F4D36 (boutons), or #C9A86A (accents),
fond crème #F7F5EF. Typo premium. Définis les color schemes 1 à 5.
```

---

## 3) 💾 LE CODE DE MES THÈMES

> Ces 2 sections ont été créées pour **Horizon**. Elles fonctionnent **quasi telles quelles sur Dawn**.
> **Seule adaptation Dawn** : retirer la ligne `style="{% render 'spacing-style'... %}"` (ce snippet
> n'existe pas dans Dawn) et la remplacer par `style="padding-top:{{ section.settings.padding-block-start }}px;padding-bottom:{{ section.settings.padding-block-end }}px;"`.
> Le reste (`{% stylesheet %}`, `{% schema %}`, classes `color-{{ scheme }}`) est compatible Dawn.

### 3.1 — `sections/pack-selector.liquid`
```liquid
{%- comment -%}
  KORASKIN — Sélecteur de pack. Cartes de packs + ajout panier AJAX (/cart/add.js).
  Chaque pack = un bloc avec son variant_id.
{%- endcomment -%}

<div class="section-background color-{{ section.settings.color_scheme }}"></div>
<div
  id="pack-{{ section.id }}"
  class="pack-section section section--{{ section.settings.section_width }} color-{{ section.settings.color_scheme }}"
  style="padding-top:{{ section.settings.padding-block-start }}px;padding-bottom:{{ section.settings.padding-block-end }}px;"
>
  {%- if section.settings.heading != blank -%}
    <h2 class="pack-heading">{{ section.settings.heading }}</h2>
  {%- endif -%}
  {%- if section.settings.subheading != blank -%}
    <p class="pack-subheading">{{ section.settings.subheading }}</p>
  {%- endif -%}

  <div class="pack-grid">
    {%- for block in section.blocks -%}
      <label
        class="pack-card{% if block.settings.highlight %} pack-card--featured{% endif %}"
        data-variant="{{ block.settings.variant_id }}"
        data-default="{{ block.settings.default }}"
        {{ block.shopify_attributes }}
      >
        {%- if block.settings.badge != blank -%}
          <span class="pack-badge">{{ block.settings.badge }}</span>
        {%- endif -%}
        <span class="pack-radio" aria-hidden="true"></span>
        <span class="pack-info">
          <span class="pack-title">{{ block.settings.title }}</span>
          {%- if block.settings.subtitle != blank -%}
            <span class="pack-sub">{{ block.settings.subtitle }}</span>
          {%- endif -%}
        </span>
        <span class="pack-prices">
          <span class="pack-price">{{ block.settings.price }}</span>
          {%- if block.settings.compare_at != blank -%}
            <span class="pack-compare">{{ block.settings.compare_at }}</span>
          {%- endif -%}
          {%- if block.settings.savings != blank -%}
            <span class="pack-savings">{{ block.settings.savings }}</span>
          {%- endif -%}
        </span>
      </label>
    {%- endfor -%}
  </div>

  <button type="button" class="pack-add button">{{ section.settings.button_label | default: 'Ajouter au panier' }}</button>
  {%- if section.settings.reassurance != blank -%}
    <p class="pack-reassurance">{{ section.settings.reassurance }}</p>
  {%- endif -%}
</div>

{% stylesheet %}
  .pack-section { text-align: center; }
  .pack-heading { margin: 0 0 6px; }
  .pack-subheading { margin: 0 auto 24px; max-width: 540px; opacity: .8; }
  .pack-grid { display: flex; flex-direction: column; gap: 14px; max-width: 560px; margin: 0 auto; }
  .pack-card {
    position: relative; display: flex; align-items: center; gap: 14px;
    padding: 18px 20px; border: 2px solid rgb(var(--color-foreground-rgb, 20 48 36) / .14);
    border-radius: 16px; background: var(--color-background); cursor: pointer;
    transition: border-color .15s ease, box-shadow .15s ease, transform .15s ease; text-align: left;
  }
  .pack-card:hover { border-color: #C9A86A; }
  .pack-card.is-selected { border-color: #1F4D36; box-shadow: 0 8px 26px rgb(20 48 36 / .12); }
  .pack-card--featured { border-color: #C9A86A; }
  .pack-badge {
    position: absolute; top: -11px; left: 20px; background: #C9A86A; color: #143024;
    font-size: .68rem; font-weight: 700; letter-spacing: .04em; text-transform: uppercase;
    padding: 4px 10px; border-radius: 999px;
  }
  .pack-radio {
    flex: 0 0 auto; width: 22px; height: 22px; border-radius: 50%;
    border: 2px solid rgb(var(--color-foreground-rgb, 20 48 36) / .3); position: relative; transition: border-color .15s;
  }
  .pack-card.is-selected .pack-radio { border-color: #1F4D36; }
  .pack-card.is-selected .pack-radio::after {
    content: ''; position: absolute; inset: 3px; border-radius: 50%; background: #1F4D36;
  }
  .pack-info { flex: 1 1 auto; display: flex; flex-direction: column; }
  .pack-title { font-weight: 600; }
  .pack-sub { font-size: .85rem; opacity: .75; }
  .pack-prices { display: flex; flex-direction: column; align-items: flex-end; line-height: 1.25; }
  .pack-price { font-weight: 700; }
  .pack-compare { font-size: .85rem; opacity: .55; text-decoration: line-through; }
  .pack-savings { font-size: .78rem; font-weight: 700; color: #1F4D36; }
  .pack-add {
    margin: 22px auto 0; min-width: 280px; max-width: 100%;
    background: #1F4D36; color: #F7F5EF; border: none; border-radius: 30px;
    padding: 16px 28px; font-size: 1rem; font-weight: 600; cursor: pointer;
    transition: transform .15s ease, box-shadow .2s ease;
  }
  .pack-add:hover { transform: translateY(-2px); box-shadow: 0 10px 24px rgb(20 48 36 / .25); }
  .pack-add[disabled] { opacity: .7; cursor: wait; }
  .pack-reassurance { margin: 14px 0 0; font-size: .82rem; opacity: .75; }
{% endstylesheet %}

<script>
  (function () {
    var root = document.getElementById('pack-{{ section.id }}');
    if (!root) return;
    var cards = Array.prototype.slice.call(root.querySelectorAll('.pack-card'));
    var btn = root.querySelector('.pack-add');
    var selected = null;
    function select(card) {
      cards.forEach(function (c) { c.classList.remove('is-selected'); });
      card.classList.add('is-selected');
      selected = card;
    }
    var def = root.querySelector('.pack-card[data-default="true"]') || cards[0];
    if (def) select(def);
    cards.forEach(function (c) { c.addEventListener('click', function () { select(c); }); });
    if (btn) btn.addEventListener('click', function () {
      if (!selected) return;
      var id = selected.getAttribute('data-variant');
      if (!id) return;
      var label = btn.textContent;
      btn.disabled = true; btn.textContent = 'Ajout en cours…';
      fetch('/cart/add.js', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
        body: JSON.stringify({ items: [{ id: Number(id), quantity: 1 }] })
      }).then(function (r) { return r.json(); })
        .then(function () { window.location.href = '/cart'; })
        .catch(function () { btn.disabled = false; btn.textContent = label; });
    });
  })();
</script>

{% schema %}
{
  "name": "Sélecteur de pack",
  "tag": "section",
  "class": "pack-section-wrapper",
  "settings": [
    { "type": "text", "id": "heading", "label": "Titre", "default": "Choisis ton format" },
    { "type": "text", "id": "subheading", "label": "Sous-titre", "default": "Plus tu prends, plus tu économises." },
    { "type": "text", "id": "button_label", "label": "Texte du bouton", "default": "Ajouter au panier" },
    { "type": "text", "id": "reassurance", "label": "Réassurance", "default": "Paiement sécurisé · Livraison gratuite dès 50 $ · Essai 60 jours" },
    {
      "type": "select", "id": "section_width", "label": "Largeur",
      "options": [ { "value": "page-width", "label": "Page" }, { "value": "full-width", "label": "Pleine largeur" } ],
      "default": "page-width"
    },
    { "type": "color_scheme", "id": "color_scheme", "label": "Schéma de couleurs", "default": "scheme-1" },
    { "type": "header", "content": "Marges" },
    { "type": "range", "id": "padding-block-start", "label": "Haut", "min": 0, "max": 100, "step": 2, "unit": "px", "default": 48 },
    { "type": "range", "id": "padding-block-end", "label": "Bas", "min": 0, "max": 100, "step": 2, "unit": "px", "default": 48 }
  ],
  "blocks": [
    {
      "type": "pack",
      "name": "Pack",
      "settings": [
        { "type": "text", "id": "title", "label": "Titre", "default": "1 flacon" },
        { "type": "text", "id": "subtitle", "label": "Sous-titre", "default": "Essai 1 mois" },
        { "type": "text", "id": "variant_id", "label": "ID de variante" },
        { "type": "text", "id": "price", "label": "Prix affiché", "default": "39,99 $" },
        { "type": "text", "id": "compare_at", "label": "Prix barré" },
        { "type": "text", "id": "savings", "label": "Économie" },
        { "type": "text", "id": "badge", "label": "Badge" },
        { "type": "checkbox", "id": "highlight", "label": "Mettre en avant", "default": false },
        { "type": "checkbox", "id": "default", "label": "Sélectionné par défaut", "default": false }
      ]
    }
  ],
  "presets": [ { "name": "Sélecteur de pack" } ]
}
{% endschema %}
```

**Blocs à configurer (Sérum KORASKIN) :**
| Bloc | variant_id | prix | barré | économie | badge | sélectionné |
|---|---|---|---|---|---|---|
| 1 flacon | `48378167656662` | 39,99 $ | 59,99 $ | — | — | non |
| 2 flacons | `48378167689430` | 69,99 $ | 119,98 $ | Économise 49,99 $ | LE PLUS POPULAIRE | **oui** |
| 3 flacons | `48378167722198` | 94,99 $ | 179,97 $ | Économise 84,98 $ | MEILLEURE VALEUR | non |

> ⚠️ Sur une **nouvelle boutique**, les `variant_id` seront **différents**. Récupère les nouveaux IDs
> dans Admin → Produits → (variante) → l'URL contient l'ID, ou via l'API.

---

### 3.2 — `sections/avis-carousel.liquid`
```liquid
{%- comment -%}
  KORASKIN — Carrousel d'avis. Aucun faux avis : tu ajoutes tes VRAIS avis en blocs.
  Vide = état honnête « sois le premier ».
{%- endcomment -%}

<div class="section-background color-{{ section.settings.color_scheme }}"></div>
<div
  id="avis-{{ section.id }}"
  class="avis-section section section--{{ section.settings.section_width }} color-{{ section.settings.color_scheme }}"
  style="padding-top:{{ section.settings.padding-block-start }}px;padding-bottom:{{ section.settings.padding-block-end }}px;"
>
  {%- if section.settings.heading != blank -%}
    <h2 class="avis-heading">{{ section.settings.heading }}</h2>
  {%- endif -%}
  {%- if section.settings.subheading != blank -%}
    <p class="avis-subheading">{{ section.settings.subheading }}</p>
  {%- endif -%}

  {%- if section.blocks.size > 0 -%}
    <div class="avis-track-wrap">
      <button type="button" class="avis-nav avis-prev" aria-label="Précédent">‹</button>
      <div class="avis-track">
        {%- for block in section.blocks -%}
          {%- assign r = block.settings.rating | default: 5 -%}
          <article class="avis-card" {{ block.shopify_attributes }}>
            <div class="avis-stars" aria-label="{{ r }} sur 5">
              {%- for i in (1..5) -%}{%- if i <= r -%}★{%- else -%}☆{%- endif -%}{%- endfor -%}
            </div>
            <p class="avis-text">{{ block.settings.text }}</p>
            <p class="avis-author">
              <strong>{{ block.settings.author }}</strong>
              {%- if block.settings.location != blank -%}<span> · {{ block.settings.location }}</span>{%- endif -%}
              {%- if block.settings.verified -%}<span class="avis-verified"> ✓ vérifié</span>{%- endif -%}
            </p>
          </article>
        {%- endfor -%}
      </div>
      <button type="button" class="avis-nav avis-next" aria-label="Suivant">›</button>
    </div>
  {%- else -%}
    <div class="avis-empty">
      <p class="avis-empty-emoji">💚</p>
      <p class="avis-empty-title">{{ section.settings.empty_title | default: 'Sois le premier à partager ton expérience' }}</p>
      <p class="avis-empty-text">{{ section.settings.empty_text | default: 'KORASKIN vient de lancer. Essaie la routine, puis laisse ton avis honnête — on les met en avant ici.' }}</p>
    </div>
  {%- endif -%}
</div>

{% stylesheet %}
  .avis-section { text-align: center; }
  .avis-heading { margin: 0 0 6px; }
  .avis-subheading { margin: 0 auto 28px; max-width: 540px; opacity: .8; }
  .avis-track-wrap { position: relative; display: flex; align-items: center; gap: 8px; }
  .avis-track {
    display: flex; gap: 18px; overflow-x: auto; scroll-snap-type: x mandatory;
    scroll-behavior: smooth; padding: 6px 4px 14px; flex: 1 1 auto;
    -ms-overflow-style: none; scrollbar-width: none;
  }
  .avis-track::-webkit-scrollbar { display: none; }
  .avis-card {
    scroll-snap-align: center; flex: 0 0 320px; max-width: 86vw;
    background: var(--color-background); border: 1px solid rgb(var(--color-foreground-rgb, 20 48 36) / .12);
    border-radius: 18px; padding: 24px; text-align: left; box-shadow: 0 10px 30px rgb(20 48 36 / .05);
  }
  .avis-stars { color: #C9A86A; letter-spacing: 2px; font-size: 1rem; margin-bottom: 10px; }
  .avis-text { margin: 0 0 14px; line-height: 1.5; }
  .avis-author { margin: 0; font-size: .9rem; }
  .avis-verified { color: #1F4D36; font-weight: 600; }
  .avis-nav {
    flex: 0 0 auto; width: 42px; height: 42px; border-radius: 50%;
    border: 1px solid rgb(var(--color-foreground-rgb, 20 48 36) / .25); background: var(--color-background);
    color: var(--color-foreground); font-size: 1.4rem; line-height: 1; cursor: pointer;
    display: flex; align-items: center; justify-content: center; transition: background .15s, border-color .15s;
  }
  .avis-nav:hover { border-color: #1F4D36; }
  @media screen and (max-width: 749px) { .avis-nav { display: none; } }
  .avis-empty {
    max-width: 540px; margin: 0 auto; padding: 36px 24px;
    border: 1px dashed rgb(var(--color-foreground-rgb, 20 48 36) / .3); border-radius: 18px;
  }
  .avis-empty-emoji { font-size: 2rem; margin: 0 0 6px; }
  .avis-empty-title { font-weight: 600; margin: 0 0 6px; }
  .avis-empty-text { margin: 0; opacity: .8; }
{% endstylesheet %}

<script>
  (function () {
    var root = document.getElementById('avis-{{ section.id }}');
    if (!root) return;
    var track = root.querySelector('.avis-track');
    if (!track) return;
    var prev = root.querySelector('.avis-prev');
    var next = root.querySelector('.avis-next');
    function step() { var c = track.querySelector('.avis-card'); return c ? c.offsetWidth + 18 : 320; }
    if (prev) prev.addEventListener('click', function () { track.scrollBy({ left: -step(), behavior: 'smooth' }); });
    if (next) next.addEventListener('click', function () { track.scrollBy({ left: step(), behavior: 'smooth' }); });
  })();
</script>

{% schema %}
{
  "name": "Carrousel d'avis",
  "tag": "section",
  "class": "avis-section-wrapper",
  "settings": [
    { "type": "text", "id": "heading", "label": "Titre", "default": "Ils repartent de la racine" },
    { "type": "text", "id": "subheading", "label": "Sous-titre", "default": "De vrais avis de la communauté KORASKIN." },
    { "type": "text", "id": "empty_title", "label": "Titre (aucun avis)", "default": "Sois le premier à partager ton expérience" },
    { "type": "textarea", "id": "empty_text", "label": "Texte (aucun avis)", "default": "KORASKIN vient de lancer. Essaie la routine, puis laisse ton avis honnête — on les met en avant ici." },
    {
      "type": "select", "id": "section_width", "label": "Largeur",
      "options": [ { "value": "page-width", "label": "Page" }, { "value": "full-width", "label": "Pleine largeur" } ],
      "default": "page-width"
    },
    { "type": "color_scheme", "id": "color_scheme", "label": "Schéma de couleurs", "default": "scheme-2" },
    { "type": "header", "content": "Marges" },
    { "type": "range", "id": "padding-block-start", "label": "Haut", "min": 0, "max": 100, "step": 2, "unit": "px", "default": 56 },
    { "type": "range", "id": "padding-block-end", "label": "Bas", "min": 0, "max": 100, "step": 2, "unit": "px", "default": 56 }
  ],
  "blocks": [
    {
      "type": "review",
      "name": "Avis",
      "settings": [
        { "type": "range", "id": "rating", "label": "Note (étoiles)", "min": 1, "max": 5, "step": 1, "default": 5 },
        { "type": "textarea", "id": "text", "label": "Avis", "default": "Partage ici l'avis réel de ta cliente." },
        { "type": "text", "id": "author", "label": "Auteur", "default": "Prénom N." },
        { "type": "text", "id": "location", "label": "Ville / pays" },
        { "type": "checkbox", "id": "verified", "label": "Achat vérifié", "default": false }
      ]
    }
  ],
  "presets": [ { "name": "Carrousel d'avis" } ]
}
{% endschema %}
```

---

## 4) 🧩 STRUCTURE DES TEMPLATES (ordre des sections)

**`templates/index.json` (accueil)**
`hero_band → reassurance → featured (best-sellers) → how_title → how_cols → avis_carousel → guarantee → cta_final`

**`templates/product.koraskin.json` (page Sérum)**
`main (galerie+buybox) → pack_selector → reassurance → problem_solution → ingredients_title → ingredients_cols → how_title → how_cols → bundle_upsell → reviews → comparison_title → comparison_cols → guarantee → faq_title → faq → cta_final → product_recommendations`

> Sous Dawn, recrée chaque bloc via une section `rich-text` / `multicolumn` / `collapsible-content` (FAQ),
> ou via des sections custom. Les 2 sections custom ci-dessus (pack-selector, avis-carousel) se collent telles quelles.

---

## 5) ✅ CHECKLIST nouvelle boutique Dawn
- [ ] Créer les color schemes 1→5 avec la charte (#1F4D36 / #C9A86A / #F7F5EF / #143024)
- [ ] Créer les produits + variantes, **noter les nouveaux variant_id**
- [ ] Coller `sections/pack-selector.liquid` et `sections/avis-carousel.liquid`
- [ ] Ajouter les sections via l'éditeur, configurer blocs (packs + avis réels)
- [ ] Vérifier l'ajout panier du sélecteur de pack (AJAX → /cart)
- [ ] Page produit + accueil dans l'ordre ci-dessus
- [ ] Codes promo (KORA10) + livraison gratuite dès 50 $

---
*Document généré pour KORASKIN — garde-le précieusement et réutilise-le à chaque nouvelle session.*
