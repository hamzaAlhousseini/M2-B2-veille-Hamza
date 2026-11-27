# Fiche de veille — détection de données personnelles

**Date :** 26/11/2026 · **Requêtes et lieux de recherche :** documentation et pages de versions officielles (sites des projets, GitHub et PyPI); recherches ciblées sur la détection/anonymisation de texte CSV, le traitement local, les licences et les dernières versions.

## Solutions recensées (au moins cinq)

| Solution | Approche | Français | Licence (code et modèle) | Dernière mise à jour | Local | Taille | Source et date de consultation |
|---|---|---|---|---|---|---|---|
| Microsoft Presidio | Détection de DCP par règles et NLP, puis masquage/anonymisation de texte et de données structurées. | Dépend du modèle NLP et des recognizers configurés; français à valider. | MIT pour le code; modèles NLP externes et leurs licences à choisir séparément. | 2.2.366 — 27/10/2026. | Oui, après installation des dépendances et modèles nécessaires. | Variable selon les dépendances et le modèle NLP; pas de modèle unique inclus. | [Dépôt officiel](https://github.com/data-privacy-stack/presidio), [version 2.2.366](https://github.com/data-privacy-stack/presidio/releases/tag/2.2.366) — consultés le 25/11/2026. |
| scrubadub | Bibliothèque Python qui repère et remplace des informations dans du texte (noms, courriels, téléphones, etc.); détecteurs extensibles. À appliquer cellule par cellule au CSV. | Localisation disponible, mais couverture des noms et adresses dépend des détecteurs et ressources complémentaires; français à tester. | Dépôt v2.0.1 sous Apache-2.0; métadonnées PyPI indiquent MIT, divergence à clarifier avant réutilisation. | 2.0.1 — dernière version consultée le 26/11/2026. | Oui, après installation des bibliothèques et modèles optionnels nécessaires. | Variable selon les détecteurs et dépendances sélectionnés. | [Documentation](https://scrubadub.readthedocs.io/en/stable/), [dépôt et licence](https://github.com/LeapBeyond/scrubadub), [version 2.0.1](https://github.com/LeapBeyond/scrubadub/releases/tag/v2.0.1) — consultés le 26/11/2026. |
| GLiNER | Modèle NER léger et local, utilisable pour extraire des catégories d’entités choisies; renvoie des intervalles, mais le masquage CSV doit être ajouté en Python. | Des modèles multilingues existent; la qualité en français dépend du modèle et doit être évaluée sur le corpus. | Code Apache-2.0; licence et conditions des poids dépendent du modèle choisi. | Package 0.2.30 — dernière version consultée le 26/11/2026. | Oui après téléchargement local des poids; l’inférence n’exige pas l’envoi des textes à un service distant. | Dépend du modèle téléchargé et du runtime Python. | [Dépôt officiel](https://github.com/urchade/GLiNER), [package et modèles](https://pypi.org/project/gliner/), [version 0.2.30](https://github.com/urchade/GLiNER/releases/tag/v0.2.30) — consultés le 26/11/2026. |
| ARX | Anonymisation de données tabulaires par k-anonymat, l-diversité, t-closeness, généralisation et suppression; interface graphique et API Java. | Interface en français non confirmée. | Apache-2.0; pas de modèle d’IA requis. | 3.9.2 — 21/09/2025. | Oui, application autonome et multiplateforme. | Environ 56,6 Mo pour le JAR Linux GTK 64 bits; varie selon la distribution. | [Présentation](https://arx.deidentifier.org/overview/), [téléchargements et licence](https://arx.deidentifier.org/downloads/) — consultés le 25/11/2026. |
| Amnesia | Anonymisation tabulaire, notamment k-anonymat et Km-anonymat, par généralisation et suppression; API REST disponible. | Interface en français non confirmée. | Le site indique que le logiciel est open source; licence précise non indiquée sur les pages consultées. | 1.4.0 annoncée sur le site; le MSI téléchargé indique 1.3.5 dans ses métadonnées. | Oui, fonctionne sur site sans transmettre les données sur Internet. | MSI Windows 64 bits : 105,3 Mio. | [Téléchargement officiel](https://amnesia.openaire.eu/using-amnesia/download.html), [à propos et traitement sur site](https://amnesia.openaire.eu/about/what-is-amnesia.html), [logiciel libre](https://amnesia.openaire.eu/about/why-amnesia.html) — consultés le 25/11/2026. |

## Comparaison des fonctionnalités

| Solution | Lecture CSV | Détection de DCP | Anonymisation | Fonctionnement hors ligne |
|---|---|---|---|---|
| Microsoft Presidio | Oui, via Python | Oui | Oui | Oui |
| scrubadub | Oui, via Python | Oui, selon les détecteurs configurés | Oui, remplacement de texte | Oui, après installation des détecteurs/modèles |
| GLiNER | Oui, via Python | Oui, extraction d’entités par modèle | À ajouter (remplacement des intervalles) | Oui, une fois les poids téléchargés |
| ARX | Oui | Non dans le texte libre; anonymise des colonnes tabulaires déclarées | Oui, tabulaire | Oui |
| Amnesia | Oui | Non dans le texte libre; anonymise des colonnes tabulaires déclarées | Oui, tabulaire | Oui |

## Fiabilité des sources


## Les trois solutions retenues pour une comparaison directe avec Presidio

Pour comparer des outils sur les mêmes textes CSV et les mêmes intervalles d’entités, les trois retenus sont **Microsoft Presidio, scrubadub et GLiNER**. Ils peuvent traiter les cellules de texte localement et leurs résultats de détection peuvent être convertis en intervalles à évaluer sur la même vérité terrain. Cette sélection documentaire ne préjuge pas de leurs performances en français; elles devront être mesurées sur le corpus. Les critères sont :

1. **Adéquation au besoin (priorité principale)** : détecter les catégories présentes dans les avis et permettre de les masquer.
2. **Confidentialité** : pouvoir traiter les textes localement, sans les transmettre à un service externe.
3. **Qualité en français** : vérifier les détections sur les exemples français et les pièges du jeu de données.
4. **Praticité** : installation, intégration Python, licence et maintenance.

- **Microsoft Presidio** est retenu pour le benchmark, car il réunit détection et anonymisation de texte. La prise en charge effective du français dépendra du modèle NLP et des recognizers configurés et devra être mesurée.
- **scrubadub** est retenu comme bibliothèque de détection et de remplacement de données personnelles dans du texte. Les détecteurs optionnels, la couverture française et la divergence de licence doivent être vérifiés.
- **GLiNER** est retenu pour comparer une approche NER par modèle local. Il fournit les entités et intervalles; le remplacement et l’export CSV restent à implémenter autour du modèle.

**ARX** et **Amnesia** restent recensés comme outils complémentaires d’anonymisation de colonnes tabulaires par généralisation et suppression. Ils ne détectent pas les DCP dans le texte libre et leurs résultats ne sont donc pas comparables au rappel textuel de Presidio; ils nécessitent un protocole tabulaire séparé.

## Difficultés d'installation


