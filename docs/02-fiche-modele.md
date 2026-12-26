# 02 — Fiche modèle de DeepGuard

Version 1.0 du 25/12/2026. Elle décrit DeepGuard **tel qu'il est en ligne** à cette date. Ce n'est pas un avis juridique.

## 1. Identité

| Élément | Valeur |
|---|---|
| Nom | DeepGuard |
| Fournisseuse | Rania Amil (développement, entraînement, mise en ligne) |
| Nature | Démonstration technique de détection de deepfakes du visage, dans des images et des vidéos |
| Modèle | ConvNeXt-Base (bibliothèque timm), préentraîné sur ImageNet (`convnext_base.fb_in22k_ft_in1k`), puis entraîné à distinguer « réel » et « faux » |
| Poids | Fichier `best_convnext_deepguard_v3.pth` (1,06 Go), dans un dépôt Hugging Face privé |
| Code | Dépôt public `raniaamil/DeepGuard`, licence MIT |
| Contact | Formulaire « Contact » du site, sujet « Erreur de détection » |

## 2. Usage prévu

Illustrer la détection de deepfakes. DeepGuard **n'est pas un outil de vérification**.

**Usages non autorisés :** enquête policière, judiciaire ou privée ; preuve devant un tribunal ou une administration ; tout usage commercial. Le site et le README précisent aussi que DeepGuard ne doit pas être transformé en système d'IA à haut risque.

La classification AI Act qui découle de l'usage prévu est dans le doc 01.

## 3. Fonctionnement (lu dans le code)

**Image.** L'image entière est convertie en RGB, redimensionnée en 224 × 224, normalisée, puis classée. **Aucun visage n'est détecté ni recadré** : un verdict est rendu même pour une image sans visage.

**Vidéo.** Jusqu'à 30 images par défaut (60 au plus) sont analysées : une sur 15 pour une vidéo courte, réparties sur toute la durée au-delà. Sur chacune, MTCNN découpe **un seul visage**, sans suivre la même personne d'une image à l'autre. Chaque classe reçoit un score (confiance moyenne × proportion d'images) et le plus élevé donne le verdict. Sans aucun visage détecté, aucun verdict n'est rendu.

**Résultat.** Un verdict binaire, sans zone « indéterminé », et un score de confiance **non calibré**. Pour une vidéo dont les images se contredisent, ce score peut passer sous 50 %.

**Carte d'attention (Grad-CAM).** Pour les images seulement. Elle montre les zones qui ont pesé dans la décision ; elle ne prouve pas l'emplacement d'une manipulation.

## 4. Données d'entraînement

| Base | Contenu | Conditions |
|---|---|---|
| FaceForensics++ | Vidéos originales et quatre méthodes : Deepfakes, Face2Face, FaceSwap, NeuralTextures | Accès sur formulaire ; usage de recherche et d'enseignement non commercial |
| Celeb-DF v2 | Vidéos réelles et deepfakes | Accès sur formulaire ; conditions non relues |

Plus de 28 000 images de visages. Le détail de la préparation et de l'entraînement n'est pas repris dans cette fiche. Les droits d'utiliser et de diffuser les poids obtenus ne sont pas établis (doc 03, E17).

## 5. Performance

Scores affichés par DeepGuard, obtenus sur le jeu de test de la fournisseuse :

| Exactitude | Précision | Rappel | F1 | AUC-ROC |
|---|---|---|---|---|
| 98,05 % | 98,21 % | 98,84 % | 98,52 % | 0,9928 |

Ces scores sont **probablement surestimés**. Ils portent sur des visages découpés, pas sur l'analyse d'une image entière telle que le site la fait. La fiabilité sur des contenus nouveaux n'a pas été mesurée.

**Non évalué :** performance par type de manipulation ; images compressées ou recadrées ; générateurs récents ; écarts entre groupes de personnes (âge, sexe, couleur de peau) ; calibration ; résistance aux modifications faites pour tromper le détecteur.

## 6. Limites connues

- Un résultat **n'est pas une preuve** ni d'une manipulation ni d'une authenticité.
- Image sans visage : un verdict est tout de même rendu.
- Vidéo à plusieurs personnes : le verdict peut venir d'un visage autre que celui que l'utilisateur regarde.
- Vidéo très courte : le verdict peut reposer sur très peu d'images, sans que le résultat le souligne.
- Les bases couvrent des échanges et des réanimations de visage ; rien ne montre que DeepGuard reconnaît les images produites par les générateurs actuels.
- La section « Analyse technique » affiche des points fixes selon le verdict : ce ne sont pas des contrôles réellement effectués (doc 03, E07).

## 7. Mesures en place

| Mesure | Où elle se voit |
|---|---|
| Mention « démonstration technique » et usages non autorisés | Site (EN, FR, ES), README |
| Avertissement sous chaque résultat ; réserve sous les scores | Site |
| Signalement d'erreur par formulaire, avec notification par e-mail | Site, Netlify |
| Note de confidentialité, accessible avant tout envoi de fichier | Site |
| URL fournies contrôlées (http et https seulement, adresses internes refusées, redirections revalidées) | Code (`url_guard.py`) |
| Fichiers contrôlés (taille, type, dimensions) ; vidéo temporaire supprimée après l'analyse | Code |

La limite de débit et le CORS présents dans le code sont sans effet en ligne : ils ne sont pas comptés comme des protections.

## 8. Exploitation

| Élément | Valeur |
|---|---|
| Interface | https://deep-guard.netlify.app (Netlify, mise à jour à chaque envoi sur la branche principale) |
| Serveur d'analyse | Space Hugging Face, processeur seul. Son déploiement automatique est **désactivé** : le modifier demande une réactivation volontaire |
| Hébergement | États-Unis ; durée de conservation des journaux inconnue |
| Limites d'entrée | Image : 10 Mo, de 50 × 50 à 4096 × 4096 pixels. Vidéo : 50 Mo. Aucune limite de durée |
| Dépendances | Seules `torch` et `torchvision` sont figées |

Les écarts connus et les décisions associées sont dans le doc 03.

## Annexe A — Impact sur les personnes et signalements

### A.1 Qui peut être touché

- La personne dont le visage est analysé, souvent absente : elle n'a pas choisi l'analyse.
- La personne qui envoie le média et s'appuie sur le résultat.
- Un tiers à qui le résultat est montré.

### A.2 Ce que les erreurs peuvent causer

| Erreur | Effet possible | Ce qui limite l'effet | Ce qui reste |
|---|---|---|---|
| Média authentique signalé comme faux | Discréditer une personne, l'accuser d'avoir fabriqué une image ou un propos | Avertissement, mention « démonstration », usages non autorisés | Fréquence inconnue sur des contenus nouveaux |
| Média fabriqué jugé authentique | Un faux paraît vrai et sert à attribuer des actes ou des propos | Avertissement sous le résultat | Fréquence inconnue ; générateurs récents non testés |
| Verdict attribué à la mauvaise personne | Une personne est mise en cause à tort | Limite écrite dans cette fiche | Un seul visage par image de vidéo, sans suivi |
| Verdict sur une image sans visage | Faux sentiment d'avoir vérifié quelque chose | Avertissement sous le résultat | Aucune abstention |
| Traitement du média lui-même | Des données de visage passent par un hébergeur hors de l'Union européenne | Média non conservé par l'application ; note de confidentialité | Journaux de l'hébergeur |

**Réexamen :** à chaque changement d'une fonction ; après un signalement de gravité élevée ; à toute demande d'un partenaire visant un usage d'enquête ou rémunéré (doc 04).

### A.3 Traiter un signalement

1. **Recevoir** par le formulaire du site. L'inscrire dans un registre privé sans nom ni média : date, mode (image ou vidéo), verdict affiché.
2. **Accuser réception.** Cible : sous 7 jours, sans garantie pour un projet gratuit.
3. **Évaluer la gravité.** *Élevée* : le verdict peut peser sur une personne ou l'erreur se répète. *Moyenne* : erreur isolée sans effet connu. *Faible* : question ou suggestion.
4. **Vérifier** si possible : reproduire le verdict en local avec la version en ligne. Un média n'est demandé que si la description ne suffit pas ; il est supprimé à la clôture.
5. **Décider et consigner** la date et le motif : aucune suite, limite ajoutée, correction (doc 03) ou retrait de la fonction. En gravité élevée, « aucune suite » n'est pas permis.
6. **Répondre** à la personne. Rappeler que le résultat ne prouve ni la fabrication ni l'authenticité, et qu'il faut vérifier la source.

Les messages et les e-mails reçus sont supprimés au plus tard 6 mois après le dernier échange.
