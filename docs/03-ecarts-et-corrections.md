# 03 — Registre des écarts de DeepGuard

Version du 25/12/2026. Ce document recense les écarts de DeepGuard **tel qu'il est en ligne** et décide de leur sort. Ce n'est pas un avis juridique.

**État audité.** Branche `main` du dépôt DeepGuard. Constat fait par lecture du code et des textes du site en trois langues, consultation des routes `/health` et `/info` et de la page d'accueil ; aucune analyse de média n'a été lancée pour ce constat. Les relevés détaillés restent dans un dossier privé.

## 1. Méthode

**Qui décide.** Rania est seule fournisseuse de DeepGuard : elle décide de chaque écart. Tout changement qui touche à l'usage prévu relève du doc 04.

**Gravité** (selon l'effet sur une personne qui utilise le site, sur une personne dont le visage est analysé, ou sur la confiance qu'on peut accorder au résultat) :
- **Élevée** : peut induire en erreur sur un résultat, ou affaiblit une garantie sur laquelle repose le dossier.
- **Moyenne** : affaiblit la traçabilité, la confidentialité ou la robustesse sans effet direct immédiat sur un résultat.
- **Faible** : cohérence ou confort.

**Statuts.**
- *Corrigé* : la correction est en ligne et a été vérifiée ; la ligne dit ce qui reste.
- *Non corrigé, risque accepté* : la fournisseuse décide de ne pas corriger ; la ligne dit le risque qui subsiste et, au besoin, ce qui ferait réexaminer.
- *Accepté* : limite connue et assumée.

**Règle de correction.** Aucune correction ne doit mettre en risque le fonctionnement du site. Les corrections de l'interface et de la documentation se font sans reconstruire le serveur d'analyse.

**Présentation du projet.** La fournisseuse présente DeepGuard, dans son CV et son portfolio, comme une **démonstration** et non comme un outil de vérification. Pour un service utilisé par des tiers, les écarts E16 et E28 devraient être corrigés ou le service retiré.

## 2. Registre

### 2.1 Information des utilisateurs

| Id | Écart constaté | Gravité | Risque et décision |
|---|---|---|---|
| E02 | **Aucun usage prévu ni usage non autorisé affiché**, ni sur le site (EN, FR, ES), ni dans le README, ni dans `docs/`. Aucun public désigné. Absence aussi de la phrase excluant le haut risque (ancien E30) | Élevée | **Corrigé** : le site (EN, FR, ES) et le README présentent une démonstration technique, qui n'est pas un outil de vérification, les usages non autorisés, et précisent que DeepGuard ne doit pas devenir un système à haut risque. **Reste :** aucun public désigné ; `docs/` du dépôt non modifié |
| E03 | **Pas d'avertissement près des résultats.** Verdicts catégoriques, sans zone « indéterminé ». Scores affichés sans réserve | Élevée | **Corrigé** : avertissement sous chaque résultat et réserve sous les scores. **Reste :** verdicts catégoriques, sans zone « indéterminé » (risque accepté) |
| E04 | **Aucun moyen de signaler une erreur de détection.** Le formulaire « Me contacter » n'envoie rien : le code affiche « ✓ Sent! » sans rien transmettre. Aucune adresse e-mail affichée | Moyenne | **Corrigé** : le formulaire transmet les messages (Netlify Forms), avec un sujet « Erreur de détection » ; réception vérifiée par un message test |
| E06 | **Aucune note de confidentialité.** Pas de cookie ; la langue est gardée dans le navigateur (`localStorage`) ; polices chargées depuis Google Fonts (l'adresse IP du visiteur est transmise à Google) ; analyse hébergée aux États-Unis (E15) | Moyenne | **Corrigé** : note de confidentialité en EN, FR et ES, avec un lien avant tout envoi de fichier. La note indique la base légale, la durée de conservation des messages et le droit de réclamation auprès de la CNIL. **Reste :** durée de conservation des journaux de l'hébergeur inconnue (E15) |
| E07 | **Affichages sans base.** Section « Analyse technique » (listes de contrôles fixes selon le verdict) ; « <300ms » (non mesuré) ; barres de démonstration 96,8 % / 3,2 % non marquées comme fictives | Moyenne | **Risque :** faire croire que des contrôles ont été faits. **Décision :** non corrigé, risque accepté. **Réexamen :** toute publication |
| E31 | **Procédure de signalement écrite mais inutilisable depuis le site** : l'annexe A du doc 02 décrit six étapes, mais le point d'entrée (E04) n'existe pas en ligne | Moyenne | **Corrigé** : le point d'entrée existe (E04) et l'annexe A du doc 02 est à jour |

### 2.2 Performance et fonctionnement de l'analyse

**Scores affichés par DeepGuard**, obtenus sur le jeu de test de la fournisseuse :

| Exactitude | Précision | Rappel | F1 | AUC-ROC |
|---|---|---|---|---|
| 98,05 % | 98,21 % | 98,84 % | 98,52 % | 0,9928 |

Ces scores sont **probablement surestimés**. Ils portent sur des visages découpés, pas sur l'analyse d'une image entière telle que le site la fait (E28). La fiabilité sur des contenus nouveaux n'a pas été mesurée.

| Id | Écart constaté en ligne | Gravité | Risque et décision |
|---|---|---|---|
| E28 (avec E20) | **L'analyse d'image traite l'image entière, sans détecter ni recadrer le visage, et rend un verdict même s'il n'y a aucun visage.** Le modèle a été entraîné sur des visages découpés (MTCNN). En vidéo, un seul visage est retenu par image, sans suivre la même personne (E20) | Élevée | **Risque :** un verdict sur une image sans visage, ou attribué à la mauvaise personne. **Décision :** non corrigé, risque accepté. **Réexamen :** tout signalement ; toute publication ; toute demande de partenaire |
| E09, E10, E11 | Scores probablement surestimés et non vérifiés sur des contenus nouveaux (E09) ; entraînement non reproductible aujourd'hui (E10) ; confiance non calibrée (E11) | Élevée / Élevée / Moyenne | **Accepté** |

### 2.3 Sécurité et données

| Id | Écart constaté en ligne | Gravité | Risque et décision |
|---|---|---|---|
| E05 | **Journaux détaillés** : noms de fichiers, URL complètes, traces d'erreur ; la taille pour la vidéo par URL ; adresse IP dans le journal d'accès du serveur (actif par défaut ; les journaux de l'hébergeur n'ont pas été consultés). La documentation dit « pas de stockage persistant », ce que les journaux contredisent | Moyenne | **Risque :** des noms de fichiers ou des URL personnelles restent dans les journaux de l'hébergeur. **Décision :** non corrigé, risque accepté : la correction demande de reconstruire le serveur d'analyse |
| E16 | **Poids chargés sans révision figée et avec `weights_only=False`** : le fichier de poids peut exécuter du code au chargement | Élevée | **Risque :** si le dépôt de poids (privé) était compromis, du code arbitraire s'exécuterait sur le serveur. **Décision :** non corrigé, risque accepté ; seule atténuation : dépôt privé. **Réexamen :** tout partage ou changement d'accès du dépôt de poids |
| E21 | **Texte brut d'exceptions renvoyé au client** pour la vidéo, par image et pour Grad-CAM ; les erreurs 500 restent génériques | Moyenne | **Risque :** divulguer des détails internes. **Décision :** non corrigé, risque accepté |
| E26 | **`video_path` renvoyé même en cas de succès** : chemin d'un fichier temporaire du serveur | Faible | **Décision :** non corrigé, risque accepté (information sans effet connu) |
| E12, E13, E18, E22, E25 | CORS restreint dans le code mais sans effet en ligne (E12) ; `/metrics` public (E13) ; limite de requêtes sans effet en ligne (E18) ; nouvelle résolution du nom après validation d'une URL (E22) ; formats acceptés par l'interface mais refusés par le serveur (E25) | Faible à moyenne | **Accepté**. La limite de débit et le CORS ne sont pas cités comme protections |
| E23 | **Dépendances en grande partie non figées** : seules `torch` et `torchvision` le sont | Moyenne | **Risque :** une nouvelle version peut casser le site à la prochaine reconstruction du serveur. **Décision :** accepté |
| E14, E15, E17 | Notebook sous licence non commerciale dans l'historique public (E14) ; hébergement aux États-Unis, durée de conservation des journaux inconnue (E15) ; droits sur les poids et conditions des bases non établis, conditions de Celeb-DF non relues (E17) | Moyenne / Faible / Élevée | **Accepté**. E08 (licences) est regroupé ici : le site et le README ne signalent aucune restriction d'usage du modèle |

### 2.4 Documentation et cohérence

| Id | Écart constaté en ligne | Gravité | Risque et décision |
|---|---|---|---|
| E19 | **Taille des poids erronée** : le README et `docs/architecture.md` annoncent « ~350 MB » ; le fichier chargé fait 1,06 Go | Moyenne | **Corrigé** : « ~1.06 GB » dans le README et `docs/architecture.md`. **Reste :** la copie du README sur le Space Hugging Face n'est pas mise à jour |
| E34 | **Liens et adresses erronés** : des liens GitHub visent le compte `rania-amil` alors que le dépôt est sous `raniaamil` ; la documentation écrit `deepguard.netlify.app` au lieu de `deep-guard.netlify.app` | Faible | **Corrigé** : compte GitHub `raniaamil` et domaine `deep-guard.netlify.app` |
| E35 | **Textes d'interface incohérents** : le résultat vidéo dit « This image appears… » ; le bloc « Limitations » manque dans l'onglet vidéo | Faible | **Corrigé** : texte propre au résultat vidéo et bloc « Limitations » dans l'onglet vidéo |
| E36 | **Adresse Gmail dans 61 commits de l'historique public du dépôt DeepGuard** | Moyenne | **Risque :** adresse exposée et collectable. **Décision :** non corrigé, risque accepté : la correction demande de réécrire l'historique public, sans retour possible |

Regroupements : E08 dans E17, E30 dans E02, E20 dans E28.

**Totaux.** 30 identifiants. **8 corrigés** (E02, E03, E04, E06, E19, E31, E34, E35). **7 non corrigés, risque accepté** (E05, E07, E16, E21, E26, E28, E36). **12 acceptés** (E09 à E15, E17, E18, E22, E23, E25). **3 regroupés** (E08, E20, E30).

## 3. Suivi

- Une correction passe au statut *Corrigé* seulement après vérification en ligne.
- Un nouvel écart prend un nouvel identifiant.
