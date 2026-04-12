# OSINT-CI-2026

Enquêtes OSINT orientées numérique / juridique sur des sujets ivoiriens en 2026. Deux cas de départ :
- Djibril Ouattara, ministre de la Transition numérique et de l’Innovation technologique (nommé fin janv. 2026)
- Air Côte d’Ivoire, cyberattaque (févr. 2026)

## Objectifs
- Illustrer une démarche OSINT professionnelle : collecte, vérification croisée, timelines, synthèse.
- Produire des éléments exploitables pour des acteurs juridiques et cyber (cabinet, notaire, conformité).
- Rester 100 % éthique : uniquement des sources ouvertes, pas d’intrusion, pas de données personnelles sensibles.

## Structure
```
cases/
  djibril-ouattara/
  air-cote-divoire-ransom/
data/
notebooks/
tools/
```

## Démarrage rapide
1. Python 3.11 recommandé.
2. `pip install -r tools/requirements.txt`
3. Complète `cases/*/sources.csv` avec de nouvelles URLs + notes.
4. Lance les notebooks : `jupyter notebook` puis ouvre `notebooks/01_collect_osint.ipynb`.
5. Ajoute tes propres sorties (PDF, captures, hash) dans `data/` si besoin.

## Workflow (concis)
- Collecte : recenser les articles récents, communiqués officiels, blogs spécialisés.
- Vérification : croiser dates / chiffres / acteurs ; repérer biais ou doublons.
- Timeline : inscrire chaque événement daté (fichier `timeline.md`).
- Synthèse : 5–10 bullet points par cas (`summary.md`).
- Hypothèses : distinguer « vérifié » vs « à confirmer » (`findings.md`).

## Éthique & périmètre
- Sources publiques uniquement (no scraping de données privées / login / leak).
- Respect robots.txt ; limiter la charge sur les sites.
- Pas de PII non nécessaire ; anonymiser quand possible.
- Objectif : veille, compréhension, sensibilisation — pas d’exploitation offensive.

## TODO rapides
- Enrichir les timelines avec nouvelles sources 2026.
- Ajouter IOC publics si disponibles pour l’incident Air Côte d’Ivoire.
- Créer une courte note « implications juridiques » pour chaque cas (CNDP/RGPD local, obligations de notification).

## Licence
MIT
