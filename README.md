# RECHERCHE-OSINT-ET-INVESTIGATION-NUMERIQUE

Projet de travail `OSINT-CI-2026` consacre a la recherche OSINT et a l'investigation numerique sur des sujets ivoiriens, en s'appuyant uniquement sur des sources publiques et dans le respect des regles et des lois de protection des donnees.

Deux cas de depart :
- Djibril Ouattara, ministre de la Transition numerique et de l'Innovation technologique (nomme fin janv. 2026)
- Air Cote d'Ivoire, cyberattaque (fevr. 2026)

## Objectifs
- Illustrer une demarche OSINT professionnelle : collecte, verification croisee, timelines, synthese.
- Produire des elements exploitables pour des acteurs juridiques et cyber (cabinet, notaire, conformite).
- Rester 100 % ethique : uniquement des sources ouvertes, pas d'intrusion, pas de donnees personnelles sensibles.

## Structure
```
cases/
  djibril-ouattara/
  air-cote-divoire-ransom/
data/
notebooks/
tools/
```

## Demarrage rapide
1. Python 3.11 recommande.
2. `pip install -r tools/requirements.txt`
3. Complete `cases/*/sources.csv` avec de nouvelles URLs + notes.
4. Lance les notebooks : `jupyter notebook` puis ouvre `notebooks/01_collect_osint.ipynb`.
5. Ajoute tes propres sorties (PDF, captures, hash) dans `data/` si besoin.

## Workflow
- Collecte : recenser les articles recents, communiques officiels, blogs specialises.
- Verification : croiser dates / chiffres / acteurs ; reperer biais ou doublons.
- Timeline : inscrire chaque evenement date (fichier `timeline.md`).
- Synthese : 5 a 10 bullet points par cas (`summary.md`).
- Hypotheses : distinguer "verifie" vs "a confirmer" (`findings.md`).

## Ethique et perimetre
- Sources publiques uniquement (pas de scraping de donnees privees / login / leak).
- Respect de `robots.txt` ; limiter la charge sur les sites.
- Pas de PII non necessaire ; anonymiser quand possible.
- Objectif : veille, comprehension, sensibilisation, pas d'exploitation offensive.

## TODO rapides
- Enrichir les timelines avec de nouvelles sources 2026.
- Ajouter des IOC publics si disponibles pour l'incident Air Cote d'Ivoire.
- Creer une courte note "implications juridiques" pour chaque cas (CNDP / RGPD local, obligations de notification).

## Licence
MIT
