# 05 — Correspondance avec ISO/IEC 42001

Version 1.0 du 25/12/2026. Ce document est une analyse de conformité faite dans le cadre d'un portfolio. Ce n'est pas un avis juridique ni un audit.

## 1. Ce que ce document fait, et ne fait pas

ISO/IEC 42001 est la norme des **systèmes de management de l'IA** : elle s'applique à une organisation, pas à un seul modèle. DeepGuard est porté par une personne seule. Ce document ne revendique donc **ni conformité ni certification**, et il ne vaut pas preuve de conformité à l'AI Act (voir le doc 01 pour l'AI Act).

Il prend des thèmes de la norme retenus pour ce portfolio, sans avoir déterminé l'applicabilité de tout le référentiel, et montre pour chacun **la preuve que le projet fournit** et **l'écart qui reste**, avec renvoi au doc 03. La norme en vigueur en Europe en 2026, EN ISO/IEC 42001:2026, est identique à l'ISO/IEC 42001:2023 (BSI, relevé du 11/12/2026).

Légende : **Couvert** = une preuve existe pour le thème retenu et aucun écart n'est connu, ce qui ne vaut pas démonstration de conformité à toute la clause ; **Partiel** = une preuve existe, un écart est connu ; **Non couvert** = pas de preuve.

## 2. Tableau de correspondance

| Thème retenu (ISO/IEC 42001) | Preuve du projet | État et écarts |
|---|---|---|
| **4.1 à 4.4, contexte et périmètre** du système de management | Doc 01 : le système, ses entrées, ses sorties, la fournisseuse, les utilisateurs. Doc 02, sections 1 et 2 | **Partiel.** Le périmètre est décrit pour le système, pas pour un système de management : aucun n'existe |
| **5.2 et A.2.2, politique de l'IA** | Usage prévu, usages non autorisés et exclusion du haut risque affichés sur le site et dans le README ; avertissement sous chaque résultat | **Partiel.** La notice fixe les limites d'usage. Elle ne formule ni engagements de gouvernance ni objectifs pour l'IA |
| **5.3 et A.3.2, rôles et responsabilités** | Doc 01, section 2 : Rania est fournisseuse. Doc 04 : qui décide d'un changement d'usage, et à quel moment | **Partiel.** Les rôles sont attribués par écrit, mais une seule personne les cumule, sans vérification par une autre |
| **6.1.2 à 6.1.3, évaluation et traitement des risques** | Doc 03 : chaque écart classé par gravité, avec une décision (corrigé, non corrigé avec risque accepté, ou accepté) | **Partiel.** Le doc 03 joue le rôle d'un registre des risques, mais il part des écarts constatés, pas d'une analyse de risques construite à l'avance |
| **6.1.4, 8.4 et A.5, évaluation de l'impact** sur les personnes | Annexe A de la fiche modèle (doc 02) : personnes touchées, effet possible de chaque type d'erreur, ce qui le limite, circonstances de réexamen | **Partiel.** Analyse écrite par la fournisseuse seule : aucune mesure de l'impact réel, aucune consultation des personnes concernées ; équité entre groupes non évaluée (doc 02, section 5) |
| **7.2 et 7.3, compétence et sensibilisation** | Doc 01, étape 5 (article 4 de l'AI Act) : Rania travaille seule ; la fiche modèle documente les limites du modèle | **Partiel.** La fiche montre que les limites sont connues. Le dossier ne définit pas les compétences nécessaires au rôle et ne cite aucune preuve (formation, certification, expérience) |
| **7.5, informations documentées** | Docs 01 à 05, README, historique Git, relevés conservés en privé | **Partiel.** Notebooks d'entraînement hors du dépôt (E10) ; dossier `docs/` du dépôt sans l'usage prévu (E02) ; copie du README sur le Space non mise à jour (E19) |
| **8.1, maîtrise opérationnelle ; A.6.2.5, déploiement** | Interface publiée depuis la branche principale ; déploiement automatique du serveur désactivé ; corrections vérifiées en ligne (doc 03) | **Partiel.** Poids chargés sans révision figée et avec `weights_only=False` (E16) ; dépendances en grande partie non figées (E23) ; CORS et limite de débit sans effet en ligne (E12, E18) |
| **A.6.2.4, vérification et validation** | Scores obtenus sur un jeu de test de la fournisseuse (doc 03, section 2.2) | **Partiel.** Scores probablement surestimés ; fiabilité non mesurée sur des contenus nouveaux (E09) ; image entière analysée sans détection de visage (E28) |
| **A.6.2.3 et A.6.2.7, documentation de conception et technique** | Doc 02 (fiche modèle), avec le fonctionnement lu dans le code | **Partiel.** Entraînement non reproductible aujourd'hui (E10) ; préparation des données non détaillée dans le dossier |
| **A.6.2.8, journaux d'événements** | Le serveur journalise les requêtes et les erreurs | **Partiel.** Journaux trop détaillés : noms de fichiers, URL complètes, traces d'erreur (E05) ; durée de conservation chez l'hébergeur inconnue (E15) |
| **A.7.2 à A.7.6, données** (acquisition, qualité, provenance, préparation) | Doc 02, section 4 : bases nommées (FaceForensics++, Celeb-DF v2), mode d'accès, plus de 28 000 images | **Partiel.** Droit d'utiliser et de diffuser les poids obtenus non établi, conditions de Celeb-DF non relues (E17) ; qualité et représentativité des données non évaluées |
| **A.8.2 et A.9.4, information des utilisateurs, usage prévu** | Usage prévu, usages non autorisés, avertissement, limites affichées, note de confidentialité, en trois langues | **Partiel.** Verdict binaire sans zone « indéterminé » (E11) ; affichages sans base (E07) ; verdict rendu sur une image sans visage (E28) ; aucune restriction d'usage du modèle signalée avec la licence (E08) |
| **A.3.3 et A.8.3, signalement des problèmes** | Formulaire « Contact » du site, sujet « Erreur de détection », réception vérifiée par un message test ; procédure de traitement dans l'annexe A de la fiche modèle | **Partiel.** Aucun cas réel traité ; délai de réponse visé sans garantie |
| **A.8.4, communication des incidents** aux utilisateurs | Aucune. La procédure prévoit de répondre à la personne qui signale, pas d'informer l'ensemble des utilisateurs | **Non couvert** : pas de plan de communication en cas d'incident |
| **A.10.2 à A.10.4, fournisseurs et clients** | Doc 04 : revue d'un changement d'usage demandé par un partenaire, preuves attendues, décision. Poids de départ sous Apache-2.0. Hébergements décrits (doc 02, section 8) | **Partiel.** Hébergement aux États-Unis (E15) ; droits sur les poids non établis (E17) |
| **9.2 et 9.3, audit interne et revue de direction** | Aucune. Le doc 03 est une auto-évaluation | **Non couvert** : ni audit interne ni revue de direction n'ont été réalisés. L'audit demande un processus objectif et impartial, qu'une auto-évaluation ne garantit pas ; une revue de direction pourrait être tenue et documentée par une seule personne, elle ne l'a pas été |
| **10.2, non-conformité et action corrective** | Doc 03 : constat, décision, correction, vérification en ligne, ce qui reste | **Partiel.** La cause de chaque écart et la recherche d'écarts semblables ne sont pas documentées |

## 3. Ce que ce tableau montre

**Les points forts.** Les limites d'usage sont écrites et visibles. Chaque écart connu a une gravité et une décision, y compris quand la décision est de ne pas corriger. L'impact des erreurs sur les personnes est décrit, et un signalement peut être envoyé depuis le site.

**Les écarts qui comptent le plus.**
- La fiabilité n'est pas mesurée sur des contenus nouveaux, ni dans les conditions du site (E09, E28).
- Le droit d'utiliser et de diffuser le modèle n'est pas établi, et l'entraînement n'est pas reproductible (E10, E17).
- Deux risques techniques sont acceptés sans correction : le chargement des poids (E16) et les journaux (E05).

**Ce qui n'a pas été fait.** Un audit interne objectif, une revue de direction, une vérification des rôles par une autre personne. Ces trois points restent possibles pour un projet à une personne : une relecture par un tiers apporterait l'impartialité, et la revue peut être tenue seule. Ils sont notés ici et non réalisés.

## 4. Limites

- Ce document met en correspondance des **thèmes**, pas le texte de la norme : la norme est payante et son texte n'a pas été lu. Les intitulés des chapitres viennent du sommaire publié par le DIN. Les intitulés de l'annexe A viennent d'une page tierce (Modulos) qui reprend les 38 contrôles de la norme : ils n'ont pas été comparés au texte officiel.
- La correspondance est choisie pour ce portfolio : elle ne couvre pas toutes les exigences de la norme. L'annexe A de la norme contient des mesures de référence à examiner dans le traitement des risques ; l'applicabilité de chacune n'a pas été déterminée.
- Aucune évaluation par un organisme tiers n'a été faite.

## Sources (consultées le 15/12/2026)

- DIN, sommaire de l'ISO/IEC 42001:2023-12 : https://www.din.de/de/mitwirken/normenausschuesse/nia/veroeffentlichungen/wdc-beuth:din21:376160445/toc-3516210/download
- Modulos, ISO/IEC 42001:2023, annexes A à D (liste des 38 contrôles, page tierce) : https://docs.modulos.ai/frameworks/iso-42001/annexes-a-d
- Équivalence EN ISO/IEC 42001:2026 et ISO/IEC 42001:2023 : BSI (relevé du 11/12/2026).
- Faits du projet : docs 01 à 04.
