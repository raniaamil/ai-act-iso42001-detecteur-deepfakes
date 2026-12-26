# 01 — Cadre et classification AI Act

Version 1.0 du 25/12/2026. Sources consultées le 11/12/2026 (liste à la fin).
Ce document est une analyse de conformité faite dans le cadre d'un portfolio. Ce n'est pas un avis juridique.

## 1. Le système

**DeepGuard** est une application web gratuite, présentée comme une démonstration technique, qui estime si le visage présent dans une image ou une vidéo a été manipulé (deepfake). Rania l'a développée, entraînée et mise en ligne : elle en est la fournisseuse.

| Élément | Description |
|---|---|
| Modèle | ConvNeXt-Base (réseau de neurones) affiné pour deux classes : « aucun signe de manipulation » et « signes possibles de manipulation » |
| Entrées | Image (JPEG, PNG, WebP, BMP) ou vidéo, envoyée par fichier ou par URL |
| Sorties | Verdict, niveau de confiance, carte d'attention (Grad-CAM) montrant les zones qui ont le plus pesé dans la décision ; pour la vidéo, chronologie et images signalées |
| Mise en ligne | Site : https://deep-guard.netlify.app — Code : https://github.com/raniaamil/DeepGuard |
| Données d'entraînement | Voir la fiche modèle (doc 02) |

**Usage prévu** (affiché sur le site) : illustrer la détection de deepfakes du visage dans des images et des vidéos. Le site précise que DeepGuard **n'est pas un outil de vérification**. Il est accessible à tous, sans public désigné.

**Usages non autorisés** (affichés au même endroit) : enquête policière, judiciaire ou privée ; preuve devant un tribunal ou une administration ; tout usage commercial. Le site et le README précisent aussi que DeepGuard ne doit pas être transformé en système d'IA à haut risque.

Chaque résultat est accompagné de l'avertissement : « Le modèle peut se tromper. Ce résultat n'est pas une preuve. »

## 2. Rôles et champ d'application

- **Système d'IA ?** Oui. DeepGuard est un modèle appris sur des données, qui déduit de l'image reçue une prédiction : il entre dans la définition de l'article 3(1).
- **Point ouvert : le règlement s'applique-t-il vraiment ?** Deux voies le déclenchent. La « mise à disposition sur le marché » suppose une activité commerciale, payante ou gratuite (art. 3(10)) : DeepGuard est gratuit et sans activité commerciale. La « mise en service » est une voie distincte : fournir le système directement à un déployeur pour une première utilisation, ou l'utiliser soi-même pour son usage prévu (art. 3(11)). **Choix de prudence : ce dossier raisonne comme si le règlement s'appliquait.**
- **Fournisseuse ?** Dans cette hypothèse, oui. Est fournisseur celui qui développe un système d'IA et le met sur le marché ou en service sous son nom, que ce soit contre paiement ou gratuitement (art. 3(3)).
- **Utilisateurs.** Les visiteurs qui essaient DeepGuard pour eux-mêmes ne sont pas des « déployeurs » : la définition exclut l'usage personnel non professionnel (art. 3(4)). Un partenaire qui intègre DeepGuard à son activité serait, lui, un déployeur.

## 3. Calendrier utile

| Date | Ce qui s'applique |
|---|---|
| 2 février 2025 | Pratiques interdites (art. 5), définitions, culture de l'IA (art. 4) |
| 27 juillet 2026 | Entrée en vigueur de l'omnibus IA, règlement (UE) 2026/1744 du 8 juillet 2026 (publié au JO le 24 juillet 2026), qui modifie notamment l'article 4 |
| 2 août 2026 | Obligations de transparence de l'article 50 |
| 2 décembre 2026 | Deux nouvelles interdictions ajoutées par l'omnibus (images intimes non consenties, contenus pédocriminels) ; marquage de l'article 50(2) pour les systèmes génératifs déjà sur le marché avant le 2 août 2026 |
| 2 décembre 2027 | Application des sections 1 à 3 du chapitre III (haut risque), sauf l'article 6(5), pour les systèmes de l'annexe III |
| 2 août 2028 | Application des sections 1 à 3 du chapitre III, sauf l'article 6(5), pour les systèmes de l'annexe I |

## 4. Classification, étape par étape

### Étape 1 — Pratique interdite (article 5) ?
**Non.** DeepGuard ne manipule pas les personnes, ne les note pas, ne les identifie pas et ne reconnaît pas leurs émotions. Il ne génère aucun contenu : les deux nouvelles interdictions de l'omnibus, qui visent la *création* d'images intimes non consenties et de contenus pédocriminels, ne le concernent pas.

### Étape 2 — Haut risque par l'annexe I (produits réglementés) ?
**Non.** DeepGuard n'est ni un produit couvert par la législation d'harmonisation de l'annexe I ni un composant de sécurité d'un tel produit.

### Étape 3 — Haut risque par l'annexe III ?
- **Point 1 (biométrie) : non.** Pour la vidéo, DeepGuard détecte les visages afin de les recadrer, mais il n'identifie personne, ne classe pas les personnes selon des caractéristiques sensibles et ne reconnaît pas les émotions.
- **Point 6(c) (forces de l'ordre) : c'est le point décisif.** Il vise les systèmes utilisés par les autorités répressives, ou pour leur compte, pour évaluer la fiabilité des preuves dans une enquête ou des poursuites pénales. Les lignes directrices de la Commission citent précisément, parmi les exemples couverts, l'analyse criminalistique d'images et de vidéos qui détecte une manipulation, y compris la recherche de deepfakes dans des photos saisies ou des enregistrements de vidéosurveillance ou de smartphone.

**La technique de DeepGuard est donc exactement celle que vise le point 6(c).** Ce qui le place en dehors, c'est son **usage prévu**. La classification dépend de l'usage voulu par le fournisseur, tel qu'il le décrit dans ses informations et sa documentation (art. 3(12)). Or DeepGuard est présenté comme une démonstration, qui n'est pas un outil de vérification, et l'enquête comme la preuve sont expressément interdites.

L'exception de l'article 6(3) n'est pas en jeu : elle ne concerne que les systèmes relevant de l'annexe III. Si DeepGuard y entrait (variante B, section 6), elle ne le sauverait pas : son verdict servirait directement à apprécier la fiabilité d'une pièce et pourrait influencer matériellement l'enquête. Ce n'est ni une tâche procédurale étroite ni une simple tâche préparatoire (art. 6(3) ; exemples des lignes directrices sur les preuves pénales).

### Étape 4 — Obligations de transparence (article 50) ?
**Aucune, selon mon analyse.**
- **50(1), interaction directe avec une personne :** les lignes directrices exigent un vrai échange dans les deux sens. Avec DeepGuard, l'utilisateur dépose un fichier et reçoit une analyse automatique ; il n'y a pas d'échange dans les deux sens. De toute façon, le site présente clairement l'outil comme un modèle d'IA.
- **50(2), marquage des contenus générés :** il vise les systèmes qui génèrent des sons, images, vidéos ou textes de synthèse. DeepGuard n'en génère pas. La carte d'attention est une visualisation, posée sur l'image envoyée, des zones qui ont le plus contribué au score : elle ne crée pas de nouveau contenu.
- **50(3), reconnaissance des émotions et catégorisation biométrique :** non.
- **50(4), diffusion de deepfakes :** DeepGuard les détecte, il n'en diffuse pas.

### Étape 5 — Culture de l'IA (article 4)
C'est la seule obligation générale qui reste. Depuis l'omnibus, fournisseurs et déployeurs doivent prendre des mesures pour soutenir la culture de l'IA de leur personnel et des personnes qui font fonctionner ou utilisent le système pour leur compte, sans garantir un niveau donné. Elle ne vise pas les visiteurs du site.
- **Qui est concerné :** Rania travaille seule ; personne d'autre ne fait fonctionner DeepGuard pour son compte.
- **Ce qui le montre :** la fiche modèle (doc 02) documente sa compréhension des limites du modèle.
- **À part :** l'avertissement affiché à côté de chaque résultat informe les visiteurs. C'est une bonne pratique, pas une preuve au titre de l'article 4.
- Un partenaire déployeur aurait sa propre obligation envers son personnel.

## 5. Conclusion

**Pour l'usage de démonstration décrit, et en raisonnant comme si le règlement s'appliquait, DeepGuard ne relève d'aucune pratique interdite (art. 5) ni d'aucun cas de haut risque (art. 6), et, selon l'analyse ci-dessus, d'aucune obligation de transparence (art. 50).** Seul l'article 4 s'applique. C'est ce qu'on appelle couramment le « risque minimal ».

**Une demande visant à évaluer la fiabilité d'une preuve pénale pour le compte d'une autorité répressive déclencherait une nouvelle analyse avant toute décision de déploiement.**

Cette conclusion repose sur trois preuves :
1. l'usage prévu et les usages non autorisés affichés sur le site ;
2. l'avertissement présent sous chaque résultat ;
3. le README et la fiche modèle, qui disent la même chose (doc 02).

## 6. Ce qui ferait changer la classe

| Changement | Conséquence | Où c'est traité |
|---|---|---|
| DeepGuard est destiné, ou son usage prévu est modifié pour qu'il soit destiné, à être utilisé par une autorité répressive ou pour son compte afin d'apprécier la fiabilité d'une preuve | Annexe III, point 6(c) : **haut risque**, avec les obligations du chapitre III à partir du 2 décembre 2027. Celui qui modifie l'usage prévu d'un système déjà mis sur le marché ou mis en service, de sorte qu'il devient à haut risque, devient lui-même fournisseur (art. 25(1)(c)). Le fournisseur initial doit en principe coopérer et transmettre sa documentation, sauf s'il a clairement précisé que son système ne devait pas être transformé en système à haut risque (art. 25(2)). Les usages non autorisés affichés posent directement cette question. Le doc 04 distingue la *demande* du partenaire, qui déclenche la revue, du *changement effectif* d'usage, qui peut modifier les rôles | Doc 04 |
| Un enquêteur privé, ou un client payant, sans lien avec une autorité répressive | Pas le point 6(c), mais contraire à l'usage prévu ; la condition non lucrative des bases d'entraînement rend le droit d'autoriser cet usage non établi (doc 03, E17) | Doc 04 |
| Ajout d'une fonction qui identifie les personnes | Annexe III, point 1, voire article 5 : à réévaluer avant toute mise en ligne | — |
| Ajout d'une fonction qui génère ou modifie des images | À réexaminer : article 50(2), selon la sortie produite et les exceptions applicables | — |

## 7. Limites de cette analyse

- Ce n'est pas un avis juridique.
- Les lignes directrices de la Commission sur la classification sont consultées sur l'AI Act Service Desk, qui renvoie à une version projet. Leur contenu peut encore évoluer.
- Pour l'omnibus, les dates viennent du Parlement européen, de la fiche EUR-Lex et de l'AI Act Service Desk, recoupées avec des analyses de cabinets d'avocats. Le texte consolidé n'a pas été relu article par article.
- La question de l'application du règlement à un outil gratuit sans activité commerciale reste ouverte (section 2).

## Sources (consultées le 11/12/2026)

- Règlement (UE) 2026/1744 (omnibus IA), fiche EUR-Lex : https://eur-lex.europa.eu/eli/reg/2026/1744/oj
- Parlement européen, Legislative Train, « Digital Omnibus on AI » : https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai
- AI Act Service Desk (Commission européenne), texte du règlement :
  - article 3 : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-3
  - article 4 : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-4
  - article 6 : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6
  - article 25 : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-25
  - annexe III : https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3
- AI Act Service Desk, lignes directrices sur la classification, page « Law Enforcement » : https://ai-act-service-desk.ec.europa.eu/fr/node/466
- AI Act Service Desk, principes généraux de classification (usage prévu) : https://ai-act-service-desk.ec.europa.eu/fr/node/471
- Commission européenne, FAQ sur l'article 50 : https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act
- AI Act Service Desk, FAQ (dates d'application) : https://ai-act-service-desk.ec.europa.eu/en/faq
