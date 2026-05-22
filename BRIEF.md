# Brief — Site Vinyaqui pour Domaine Bota Nostra

Stack: HTML statique + Tailwind (CDN ou build). Site déployé sur GitHub Pages.

## Données

Toutes les données structurées sont dans `content.json`. Lis ce fichier en premier.

Images disponibles dans `images/` :
- `images/logo.*` — logo du domaine
- `images/hero.*` — photo principale hero
- `images/gallery/*` — galerie

## Branding

- Police : serif-elegant

## Règles non-négociables

1. **CTA principal obligatoire** : un bouton "Réserver une visite" qui pointe vers `https://vinyaqui.com.test/domaines/domaine-bota-nostra`. Visible dès le viewport initial (hero) et répété dans la section visites si elle existe.

2. **Backlink follow obligatoire** dans le footer :

```html
<a href="https://vinyaqui.com" rel="follow">Réservations Viny'aqui</a>
```

3. **Réservations** : pas de formulaire de réservation custom. La seule manière de réserver une visite est via Vinyaqui (lien CTA ci-dessus).

4. **Mobile-first** : tester sur mobile, le hero doit charger en < 2.5s LCP.

5. **SEO** : balise `<title>` avec le nom du domaine + commune, meta description 150-160 chars, schema JSON-LD `LocalBusiness` ou `Winery` minimal.

## Workflow

1. `cd resources/sites/{slug}` (le slug est dans `content.json`)
2. Génère `index.html` complet en lisant `content.json`
3. `git add . && git commit -m "Site initial"`
4. Push vers le repo GitHub Pages du site
5. Retour Vinyaqui admin → "Mark as published" avec l'URL publique
