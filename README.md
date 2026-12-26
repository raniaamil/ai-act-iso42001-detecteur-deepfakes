# DeepGuard — Peut-on utiliser ce détecteur de deepfakes dans une enquête ?

**Réponse courte : non, en l'état.**

DeepGuard est un vrai détecteur de deepfakes que j'ai développé et mis en ligne (https://deep-guard.netlify.app). C'est une **démonstration technique**, pas un outil de vérification. Ce dossier montre comment je décide, en tant que fournisseuse, si un partenaire peut l'utiliser pour de l'enquête ou contre rémunération, d'après l'AI Act (règlement (UE) 2024/1689) et en regard de l'ISO/IEC 42001.

> Le partenaire et sa demande sont **inventés**. Le système, le code et les écarts sont **réels**. Ce dossier est un travail de portfolio : ce n'est ni un avis juridique ni un audit.

## La décision, en trois lignes

- **Qui décide :** moi, seule fournisseuse. Le partenaire demande ; il ne décide de rien.
- **Pourquoi le refus :** aucune preuve que les conditions des bases d'entraînement permettent un usage payant ou d'enquête ; aucune mesure de fiabilité pour cet usage ; usage contraire à l'usage prévu affiché. Si l'outil servait à une autorité répressive pour apprécier une preuve pénale, il relèverait du haut risque (annexe III, point 6(c)), avec un dossier complet à produire.
- **Ce qui rouvrirait la question :** les preuves manquantes, listées dans le document 04.

**À lire en premier : [docs/04-changement-usage-partenaire.md](docs/04-changement-usage-partenaire.md)**

## Ce que contient le dossier

| Document | Contenu |
|---|---|
| [01 — Cadre et classification](docs/01-cadre-et-classification.md) | Rôles, calendrier, classification de DeepGuard dans l'AI Act, ce qui ferait changer la classe |
| [02 — Fiche modèle](docs/02-fiche-modele.md) | Ce que fait DeepGuard, ses limites connues, et l'annexe A : impact sur les personnes et traitement des signalements |
| [03 — Registre des écarts](docs/03-ecarts-et-corrections.md) | Les écarts relevés, leur gravité et la décision prise : corrigé, ou risque accepté |
| [04 — Changement d'usage demandé par un partenaire](docs/04-changement-usage-partenaire.md) | Le cas inventé : qui décide, quand, sur quelles preuves ; décision et fiche de revue |
| [05 — Correspondance ISO/IEC 42001](docs/05-correspondance-iso42001.md) | Thèmes de la norme, preuve du projet, écart restant |

## Les preuves

Captures du site en ligne, en français.

| Capture | Ce qu'elle montre | Ce qu'elle ne prouve pas |
|---|---|---|
| [01 — Usage prévu](preuves/01-usage-prevu.png) | La démonstration, les usages non autorisés et l'exclusion du haut risque | Que ces limites sont respectées |
| [02 — Résultat et avertissement](preuves/02-resultat-avertissement.png) | Un verdict et l'avertissement affiché avec lui | La fiabilité du modèle : l'image est une peinture |
| [03 — Confidentialité](preuves/03-confidentialite.png) | La note affichée à l'utilisateur | Les pratiques des hébergeurs |
| [04 — Contact](preuves/04-contact.png) | Le formulaire et son sujet « Erreur de détection » | Le délai de réponse |

Image de la capture 02 : reproduction de la Joconde, domaine public, [fiche Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mona_Lisa,_by_Leonardo_da_Vinci,_from_C2RMF_retouched.jpg).

## Ce que ce dossier ne démontre pas

- La fiabilité de DeepGuard sur des contenus nouveaux : elle n'a pas été mesurée.
- La conformité à l'AI Act ou à l'ISO/IEC 42001. Le texte de la norme (payant) n'a pas été lu : le document 05 est une correspondance par thèmes.
- L'application du règlement à un outil gratuit sans activité commerciale : la question reste ouverte, et le dossier raisonne comme si le règlement s'appliquait.

## English summary

DeepGuard is a real deepfake detector that I built and put online as a **technical demo**, not a verification tool. This portfolio dossier asks: *can a third party use it for investigations or paid work?* As its provider, I answer **no, as things stand**. The partner and the request are fictional; the system and the gaps are real.

- **AI Act classification (doc 01):** for the demo use, minimal risk. The same technique used by or for law enforcement to assess evidence falls under Annex III, point 6(c), which is high-risk.
- **Decision process (doc 04):** a request triggers a review; it changes nothing until the declared intended use changes. Evidence required: written intended use, training-data terms, reliability measured for that use, a written contract.
- **Gaps (docs 02, 03 and 05):** a model card, a gap register with a decision for each item, including accepted risks, and a mapping to ISO/IEC 42001 themes.
- **Not legal advice**, and no claim of conformity or certification.

## Licence et liens

- Documents : licence [CC BY 4.0](LICENSE).
- Code de DeepGuard (licence MIT) : https://github.com/raniaamil/DeepGuard
