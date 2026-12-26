# 04 — Un partenaire demande un autre usage de DeepGuard : qui décide, quand, sur quelles preuves

Version 1.0 du 25/12/2026. Ce document est une analyse de conformité faite dans le cadre d'un portfolio. Ce n'est pas un avis juridique.
**Cadre :** DeepGuard est un vrai outil, dont Rania est la fournisseuse. Le partenaire de ce document est **inventé**, comme toute sa demande : aucune demande réelle n'a été reçue. Le but est de montrer la méthode de décision, avec les preuves réelles du dossier (docs 01 à 03).

## En bref

- **Qui décide :** Rania, seule fournisseuse. Le partenaire ne décide de rien : il demande.
- **Quand :** la *demande* déclenche une revue, mais elle ne change rien. Le *changement effectif d'usage* a lieu si Rania change elle-même l'usage prévu qu'elle déclare (site, README, documentation), ou si le partenaire modifie l'usage prévu de DeepGuard *de telle manière qu'il devienne un système à haut risque* (art. 25(1)(c)). Une décision écrite est la règle de gouvernance de Rania ; juridiquement, ce qui compte est l'usage qu'elle déclare : notice, supports commerciaux ou promotionnels, documentation technique, y compris remis au seul partenaire (art. 3(12)).
- **Sur quelles preuves :** une description écrite de l'usage voulu, la preuve que les conditions des bases d'entraînement le permettent, et une mesure de fiabilité faite sur des données indépendantes de l'entraînement.
- **Décision pour le cas inventé :** refus en l'état, avec la liste de ce qui permettrait un réexamen. Les preuves manquent aujourd'hui, et ce n'est pas un détail : la fiabilité de DeepGuard sur des contenus nouveaux n'a pas été mesurée (voir section 5).

## 1. Le cas inventé

Une société de services (inventée) vérifie des images et des vidéos pour ses clients. Elle écrit à Rania : elle voudrait utiliser DeepGuard dans son travail, **contre rémunération**, et parfois pour des **enquêtes**. Deux variantes, reprises du doc 01 (section 6) :

| Variante | Usage voulu | Ce que dit le doc 01 |
|---|---|---|
| A | Clients payants ou enquêteur privé, sans lien avec une autorité répressive | Pas le point 6(c) de l'annexe III, mais contraire à l'usage prévu, et en tension avec la condition non lucrative des bases d'entraînement (effet à établir, doc 03, E17) |
| B | Le partenaire travaille pour une autorité répressive, ou celle-ci utilise ses résultats, afin d'évaluer la fiabilité d'une preuve dans une enquête ou des poursuites pénales | Annexe III, point 6(c) : haut risque, si l'outil est destiné à être utilisé par l'autorité ou pour son compte |

**Cas limite.** Le partenaire remet simplement son rapport à la police, sans mandat et sans que celle-ci utilise DeepGuard : le point 6(c) vise un système destiné à être utilisé par une autorité répressive ou pour son compte. Le seul destinataire du rapport ne suffit pas à conclure. La qualification reste ouverte et se fait pendant la revue, d'après le mandat et la finalité. L'exception de l'article 6(3) ne changerait pas le classement : dans la variante B, le verdict de DeepGuard servirait à apprécier la crédibilité d'une preuve et pourrait peser sur la décision de l'enquêteur, ce qui n'est pas une tâche étroite ou préparatoire (doc 01, étape 3).

Rappel de l'usage prévu affiché sur le site : démonstration technique de détection de deepfakes, qui n'est pas un outil de vérification. Usages non autorisés affichés : enquête policière, judiciaire ou privée ; preuve devant un tribunal ou une administration ; tout usage commercial. Le site et le README précisent aussi que DeepGuard ne doit pas être transformé en système d'IA à haut risque.

## 2. Qui décide, et à quel moment

**Qui.** Rania seule : elle est fournisseuse de DeepGuard (doc 01, section 2) et décide de chaque écart (doc 03, section 1). Le partenaire, lui, formule une demande. Il ne peut pas changer l'usage prévu de DeepGuard en l'écrivant dans un courriel.

**Quand.** La décision se prend en trois temps, et un seul change vraiment quelque chose :

| Temps | Ce qui se passe | Effet sur DeepGuard et sur les rôles |
|---|---|---|
| 1. La demande | Le partenaire écrit. Rania enregistre la demande, sans rien promettre. | Aucun. L'usage prévu et les rôles restent ceux du doc 01. **Elle déclenche une revue.** |
| 2. La revue | Rania qualifie l'usage voulu, contrôle les preuves (section 4) et décide : refuser, reporter ou accepter sous conditions. | Aucun sur les documents publics tant que la décision n'est pas appliquée. |
| 3. Le changement effectif | Il a lieu dans l'un des deux cas ci-dessous. | **Les rôles peuvent changer.** |

**Calendrier.** Les obligations des systèmes à haut risque de l'annexe III s'appliquent à partir du 2 décembre 2027 (article 113, modifié par l'omnibus ; doc 01, section 3). L'article 113 fixe cette date pour les sections 1 à 3 du chapitre III, à l'exception de l'article 6(5) ; l'article 25 appartient à la section 3 (classement de la page du Service Desk). Ce document décrit le régime que Rania anticipe pour décider aujourd'hui.

**Les deux façons dont le changement devient effectif :**

1. **Rania accepte et change elle-même l'usage prévu** (site, README, documentation, supports). L'usage prévu est celui que le fournisseur indique dans sa notice, ses supports promotionnels et sa documentation technique (art. 3(12)). Elle reste fournisseuse, mais d'un système dont l'usage prévu est celui qu'elle a écrit : la classification se refait sur ce nouvel usage (art. 3(12) ; doc 01, étape 3). Pour la variante B, ce serait un système à haut risque.
2. **Le partenaire utilise DeepGuard pour un but que Rania n'a pas prévu.** Un usage hors consignes ne suffit pas à lui seul : il faut que ce changement fasse de DeepGuard un système à haut risque. Selon l'article 25(1)(c), celui qui modifie l'usage prévu d'un système qui n'était pas à haut risque et qui a déjà été mis sur le marché ou mis en service, de sorte qu'il le devient, devient fournisseur de ce système à haut risque. Ce préalable n'est pas acquis pour DeepGuard : le doc 01 (section 2) laisse ouverte sa mise sur le marché ou en service, puisqu'il est gratuit et sans activité commerciale. L'article 25(2) précise qu'une fois ce cas réalisé, le fournisseur initial n'est plus considéré comme fournisseur *de ce système précis*, mais doit coopérer avec le nouveau fournisseur (documentation technique, limites et modes de défaillance connus, accès technique pour tester). **Cette coopération n'est pas due si le fournisseur initial a clairement précisé que son système ne devait pas être transformé en système à haut risque.**

Dans la variante A, le point 6(c) ne s'applique pas : le cas 2 ne ferait pas du partenaire un fournisseur de haut risque par ce point. L'usage reste contraire à l'usage prévu affiché.

## 3. Ce qui se passe si le partenaire utilise le site sans réponse

Le site est public et sans authentification : Rania ne peut pas empêcher techniquement un tel usage (c'est aussi pourquoi CORS et la limite de débit ne sont pas présentés comme des protections, doc 03, E12 et E18). Ce qui protège, c'est ce qui est écrit et prouvable :

- l'usage prévu et les usages non autorisés affichés sur le site ;
- l'avertissement sous chaque résultat : « Le modèle peut se tromper. Ce résultat n'est pas une preuve. » ;
- une réponse écrite et datée au partenaire, qui rappelle ces limites.

**Coopération avec un nouveau fournisseur.** Le site et le README précisent : « DeepGuard ne doit pas être transformé en système d'IA à haut risque », avec l'exemple de l'évaluation d'une preuve pour une autorité répressive. Cette phrase reprend la précision prévue à l'article 25(2) : à notre lecture, Rania n'aurait pas à coopérer avec un partenaire qui détournerait ainsi DeepGuard. Cela ne rend pas le détournement impossible.

## 4. La revue : preuves attendues

Même mécanique que la revue de la mesure M1 dans P3 : pour chaque point, la preuve attendue, ce qui existe aujourd'hui, et ce qui se passe si elle manque.

| Point | Preuve attendue | Ce qui existe aujourd'hui | Si elle manque |
|---|---|---|---|
| Usage voulu | Description écrite par le partenaire : qui utilise l'outil, pour quels médias, qui reçoit les résultats (une autorité répressive ou non), avec quelle décision derrière | Rien : la demande est inventée | La demande est enregistrée, mais la revue reste suspendue : classification définitive impossible. Le refus en l'état est alors une décision de prudence |
| Classification | Doc 01 refait sur l'usage voulu : variante A ou B, autres points de l'annexe III, article 50 | Doc 01, qui couvre l'usage prévu actuel et signale la variante B comme haut risque | Pas d'accord tant que la classification n'est pas refaite |
| Conditions des bases d'entraînement | Pour chaque base utilisée, la preuve que ses conditions permettent un usage payant ou d'enquête d'un modèle entraîné avec elle | Un courriel d'accès à FaceForensics++ : il prouve l'accès, pas les conditions ni l'engagement. Les conditions publiques limitent l'usage de la base à la recherche non commerciale et à l'éducation. Celeb-DF : conditions non relues. L'effet de ces conditions sur un modèle entraîné n'est pas établi | Pas d'usage payant ni d'enquête sans cette preuve. Le motif retenu est l'absence de preuve, pas une interdiction établie |
| Droits sur les poids | Preuve de ce que Rania a le droit de faire avec les poids (licence du modèle de départ, conditions des bases) | Poids de départ : licence Apache-2.0. Pour le reste, droits « non établis » (doc 03, E17) | Pas d'accord |
| Fiabilité pour l'usage voulu | Taux de fausses alertes et de manipulations manquées mesurés sur des données **indépendantes de l'entraînement** et proches de celles du partenaire | Les scores affichés (exactitude 98,05 %) sont probablement surestimés (doc 03, section 2.2). Aucune mesure sur des contenus nouveaux | Pas d'accord : pour une enquête, une fausse alerte accuse un média authentique |
| Exigences du haut risque (variante B) | Dossier complet pour les exigences du haut risque (chapitre III), du fournisseur ou, dans le cas 2, du nouveau fournisseur avec la coopération prévue à l'article 25(2), sauf exception | Fiche modèle et écarts (docs 02 et 03) : une partie de la documentation technique seulement. Aucun dossier constitué pour ces exigences | Refus : dans l'état actuel, Rania seule ne peut pas porter ces obligations, qui s'appliquent à partir du 2 décembre 2027 (doc 01, section 3) |
| Contrat | Contrat écrit, que Rania exige comme condition de tout partenariat (règle de gouvernance) : qui est fournisseur, qui est déployeur, qui répond de quoi. L'article 25(4) (accord écrit avec le tiers qui fournit un système ou un outil au fournisseur d'un système à haut risque) ne s'applique que si DeepGuard est fourni pour être utilisé ou intégré dans un tel système : une simple consultation du site par un client ne suffit pas à l'établir. Il prévoit aussi une exception pour les outils, services, processus ou composants rendus accessibles au public sous licence libre et ouverte. Il faudrait donc identifier l'objet effectivement fourni : la licence MIT du code ne suffit pas à qualifier les poids privés ni le service hébergé | Aucun | Pas de partenariat. Si un partenaire devenait fournisseur de haut risque par l'article 25(1)(c), la coopération de l'article 25(2) serait due avec ou sans contrat, sauf l'exception décrite en section 2 |

## 5. Pourquoi la preuve de fiabilité pèse lourd

DeepGuard affiche une exactitude de 98,05 %. Ce chiffre ne suffit pas pour un partenaire, pour trois raisons :

- il est **probablement surestimé** ;
- il porte sur des **visages découpés**, alors que le site analyse une image entière (doc 03, E28) ;
- la fiabilité sur des **contenus nouveaux** n'a pas été mesurée (doc 03, E09).

Un usage d'enquête ou un usage payant demande une fiabilité mesurée dans ses propres conditions, avec les fausses alertes et les manipulations manquées. DeepGuard n'a pas cette mesure : il se présente donc comme une démonstration.

## 6. Les issues de la revue, appliquées au cas inventé

Trois issues sont possibles : **refuser**, **reporter** (rien ne change, la liste des preuves manquantes est transmise) ou **accepter sous conditions** (changement effectif de l'usage prévu, après décision écrite).

**Décision pour le cas inventé : refus en l'état, pour les deux variantes.**

| Variante | Motifs | Réexamen possible si |
|---|---|---|
| A (payant ou enquêteur privé) | Aucune preuve que les conditions des bases permettent l'usage demandé du modèle entraîné ; aucune mesure de fiabilité indépendante ; usage contraire à l'usage prévu affiché | Les détenteurs des bases confirment par écrit que l'usage est permis, et une mesure indépendante est faite dans les conditions du partenaire. Ces justificatifs rouvrent la revue ; Rania refait d'abord le doc 01 sur l'usage voulu, puis décide par écrit d'accepter ou non le changement |
| B (autorité répressive ou pour son compte) | Haut risque si le mandat et la finalité du point 6(c) sont établis (annexe III) ; mêmes manques que la variante A ; aucun dossier pour les exigences du haut risque | Les mêmes preuves, plus un dossier complet pour le haut risque et un contrat écrit. Dans les faits, cela suppose une organisation avec des moyens de conformité, ce que ne permet pas un projet porté par une seule personne |

La décision est consignée dans une fiche de revue datée (modèle ci-dessous). Le partenaire reçoit une réponse écrite qui cite l'usage prévu, les usages non autorisés et les preuves manquantes.

**La revue est aussi déclenchée par :** un changement des conditions d'une base d'entraînement ; une nouvelle version des lignes directrices de la Commission sur la classification ; un signalement d'erreur grave ; un nouvel écart de gravité élevée au doc 03.

### Modèle de fiche de revue (rempli pour le cas inventé)

| Champ | Contenu |
|---|---|
| Date et décisionnaire | 25/12/2026 (exemple) ; Rania, fournisseuse de DeepGuard |
| Demande | Utilisation de DeepGuard par une société de services (inventée), payante et pour des enquêtes |
| Usage voulu décrit par le partenaire | Variante A et variante B envisagées ; description écrite non fournie |
| Classification | Variante A : hors point 6(c), contraire à l'usage prévu. Variante B : haut risque si l'outil est destiné à être utilisé par l'autorité répressive ou pour son compte afin d'évaluer la fiabilité d'une preuve pénale ; la seule remise d'un rapport laisse la question ouverte |
| Preuves contrôlées | Preuve que les conditions des bases permettent l'usage demandé du modèle entraîné : absente ; droits sur les poids : non établis ; fiabilité indépendante : absente ; dossier haut risque : absent ; contrat : absent |
| Décision | Refus en l'état, pour les deux variantes : décision de prudence, classification définitive en attente de la description écrite |
| Conditions d'un réexamen | Voir section 6 |
| Effet sur l'usage prévu, le site, le README et le doc 01 | Aucun |

## 7. Limites

- Le partenaire et sa demande sont inventés. Les preuves « attendues » sont celles que le dossier jugerait nécessaires ; aucune n'a été testée face à un vrai partenaire.
- Ce n'est pas un avis juridique. Deux questions restent ouvertes : l'application du règlement à un outil gratuit sans activité commerciale (doc 01, section 2), et l'effet des conditions non commerciales des bases sur un modèle entraîné (doc 03, E17).
- L'article 25 est lu sur la page de l'AI Act Service Desk, qui signale des passages modifiés par l'omnibus et indique que le texte consolidé n'a pas de valeur juridique. Le texte officiel du règlement et de l'omnibus fait foi.
- Les lignes directrices de la Commission sur la classification sont consultées sur une version projet (doc 01, section 7).
- Les conditions de Celeb-DF n'ont pas été relues.

## Sources (consultées le 15/12/2026)

- AI Act Service Desk, article 25 (responsabilités le long de la chaîne de valeur) : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-25
- AI Act Service Desk, article 3 (définitions) : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3
- AI Act Service Desk, article 113 (application) : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-113
- AI Act Service Desk, annexe III, point 6(c) : https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3
- Les autres sources (règlement 2026/1744, article 3, lignes directrices sur la classification) sont listées dans le doc 01.
- Faits du dossier : doc 01 (cadre et classification), doc 02 (fiche modèle), doc 03 (écarts : E09, E12, E17, E18, E28).
