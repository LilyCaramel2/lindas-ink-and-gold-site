# Gold Wanted bilingual Journal template

## Purpose

Use this template for every new English or Afrikaans Gold Wanted Journal guide. Keep the English and Afrikaans routes paired, reviewed and linked as one content unit. The site remains plain HTML5, shared CSS and vanilla JavaScript.

## Route pair

```text
English: /<english-slug>.html
Afrikaans: /af/<afrikaans-slug>.html
Index: /blog.html ↔ /af/blog.html when the Afrikaans Journal index is published
```

A new Afrikaans article remains a planned route until the full copy receives independent native-speaker review. Do not publish a machine-translated or memory-based version.

## Required page record

```yaml
language: en | af
regional_variant: en-ZA | af-ZA
reviewer: name or pending
review_status: draft | native-review | approved | published
english_route: /example.html
afrikaans_route: /af/voorbeeld.html
primary_intent: one natural local search intent
primary_keyword: one approved phrase
supporting_terms: []
matched_image: path or pending
```

## Page structure

1. **Head metadata**: unique title, description, canonical URL, Open Graph title/description/image and matching `hreflang` links.
2. **Shared header**: route-correct home link, service links, Journal active state, language switch, Audio guides where relevant, light/dark control and the prominent WhatsApp action.
3. **Article header**: one H1, short local eyebrow, clear summary and matching article image with useful alt text.
4. **Article body**: short sections with meaningful H2 headings, approved facts, practical guidance and no unsupported stock, price, ranking or review claims.
5. **Internal links**: link to the relevant service page, one related Journal guide and Contact or WhatsApp. Keep links language-consistent.
6. **Next action**: a clear, honest route such as sending a cartridge photo, checking availability or visiting the Fish Hoek shop.
7. **Footer**: shared site links, location, privacy route and genuine social/review destinations.

## Bilingual linking rules

- English pages link to English pages. Afrikaans pages link to Afrikaans pages.
- Use `hreflang="en-ZA"` and `hreflang="af-ZA"` only when both reviewed route equivalents exist.
- Add the reciprocal language link only after both routes resolve.
- Use `inkpatroon` for an ink cartridge in Afrikaans.
- Keep WhatsApp prompts, form labels, privacy wording, audio labels and calls to action in the page language.
- Add each published route to `sitemap.xml` and update the matching Journal index card.
- Keep navigation simple. The Journal index should be a clear list of useful guides, not a second utility menu.

## Internal-link matrix

| Source | Required destination types |
|---|---|
| Home | Ink & Toner, Sell Jewellery, Journal, Contact |
| Ink & Toner | relevant printer guide, Contact/WhatsApp |
| Sell Jewellery | jewellery guide, Contact |
| Journal index | every published guide, service routes |
| Printer guide | Ink & Toner, related printer guide, Contact/WhatsApp |
| Jewellery guide | Sell Jewellery, related jewellery guide, Contact |
| Contact | Home, services, Journal where useful |

## Editorial and SEO gate

Before publication, confirm the primary intent, local accuracy, spelling, language review, title, description, H1, canonical, Open Graph, `hreflang`, image alt text, internal links, outbound-link purpose and sitemap entry. The SEO agent owns keyword research and backlink outreach. The site agent implements only approved changes on a review branch.
