# Plan de procédé — mise en œuvre des objectifs 

---

## Carte des fichiers

```
projet_DEA/
├── PLAN.md                              ← ce document
├── README.md                            ← à remplir (phase 9) : description + ordre d'exécution
├── requirements.txt                     ← à compléter (+ gseapy, phase 7)
├── data/                                ← sur la VM, exclu du transfert
│   ├── preprocessed.h5ad                ← entrée (16 382 × 2 000)
│   ├── train.h5ad / val.h5ad            ← produits par 1-Prepocessing
│   └── Note-comparaison-AE-PCA.md       ← note de synthèse, à mettre à jour (phase 9)
└── Scripts/
    ├── 1-Prepocessing.ipynb             ← existant, + sauvegarde du découpage
    ├── 2-EA.ipynb                       ← existant, LE notebook d'entraînement de l'AE
    ├── 3-PCA.ipynb                      ← existant, PCA + choix de D
    ├── 4-Clustering.ipynb               ← existant, brouillon Colab, absorbé dans le 6
    ├── 5-Comparaison-AE-PCA.ipynb       ← existant, comparaison des reconstructions
    ├── 6-Projection-Clustering.ipynb    ← À CRÉER
    ├── 7-Biologie.ipynb                 ← À CRÉER
    ├── 8-Synthese.ipynb                 ← À CRÉER
    ├── projection.py                    ← À CRÉER
    ├── evaluation.py                    ← À CRÉER
    ├── run_experiences.py               ← À CRÉER (optionnel)
    └── results/                         ← artefacts .npz / .csv consommés par les notebooks
```

| Fichier | Statut | Ce qu'il contient | Phases |
|---|---|---|---|
| `Scripts/1-Prepocessing.ipynb` | existant, à compléter | split stratifié, normalisation CP10k + `log1p`, HVG, écriture de `train.h5ad` / `val.h5ad`. **À ajouter** : sauvegarde du découpage (`idx_train`, `idx_val`) dans `results/decoupage.npz`, pour que tous les notebooks partagent exactement les mêmes cellules | préalable |
| `Scripts/2-EA.ipynb` | existant, à réorganiser | **le** notebook d'entraînement de l'AE : cellule de configuration unique, architectures, boucle d'apprentissage, courbes, export des latents. Il accueille aussi les variantes de loss / d'architecture et les runs par dimension | 2, 1 (MSE par D), 6 |
| `Scripts/3-PCA.ipynb` | existant | PCA ajustée sur le train, `inverse_transform`, MSE train/val. **À ajouter** : scree plot et variance expliquée cumulée (justification du choix de D) | 1 |
| `Scripts/4-Clustering.ipynb` | existant, **remplacé** | brouillon Colab (`Google Drive`, chemin en dur, `nx` et `kneighbors_graph` jamais importés, `KMeans.fit_predict(adata)` au lieu d'une matrice, K=4 figé). La matière utile (KMeans, Leiden, balayage de résolution, UMAP) est reprise proprement dans le 6 ; le fichier peut rester en archive | 3 (absorbé) |
| `Scripts/5-Comparaison-AE-PCA.ipynb` | existant, à compléter | comparaison des reconstructions : MSE train/val, référence « moyenne par gène », projections 2D. **À ajouter** : section de justification mathématique (Eckart–Young), figure MSE vs D, tableaux multi-seeds | 1 |
| `Scripts/6-Projection-Clustering.ipynb` | **à créer** | le pipeline complet : composition `g∘f`, forward pass illustrée, clustering du latent (K=14 + balayage), assignation des cellules de validation, accuracy appariée / ARI / NMI, rappel et pureté par type, matrice de confusion, diagnostic par type cellulaire, projections PCA / t-SNE / UMAP | 3, 4, 5, 8 |
| `Scripts/7-Biologie.ipynb` | **à créer** | gènes marqueurs par cluster, enrichissement GO, nommage des clusters, sondage du décodeur | 7 |
| `Scripts/8-Synthese.ipynb` | **à créer** | ne calcule rien : assemble les sorties des autres notebooks, récit en cinq temps, limites, grille d'auto-évaluation critique, décision finale | 9 |
| `Scripts/projection.py` | **à créer** | `Autoencodeur`, `AutoencodeurProfond`, `entrainer()`, `projeter()` (PCA ou encodeur), `encoder` / `decoder`, sauvegarde et chargement. Supprime la duplication entre 2 et 5 | 2, 3, 6 |
| `Scripts/evaluation.py` | **à créer** | métriques de clustering : appariement hongrois, accuracy appariée, ARI, NMI, rappel et pureté par type, assignation de la validation aux centroïdes, test de permutation et corrélation de Spearman | 4, 5 |
| `Scripts/run_experiences.py` | **à créer (optionnel)** | grille {modèle × D × seed × loss} en batch, une ligne de métriques par run dans `results/manifeste.csv`. Devient utile dès qu'on enchaîne les runs des phases 1 et 6 | 1, 6 |
| `Scripts/results/` | existant | `resultats_PCA.npz` et `resultats_AE.npz` (déjà produits par 3 et 2), plus `decoupage.npz`, `grille_D.csv`, `comparaison_pipelines.csv`, `diagnostic_par_type.csv`, `variantes_loss.csv` | toutes |
| `requirements.txt` | existant, à compléter | ajouter `gseapy` pour la phase 7 (`anndata`, `scanpy`, `torch`, `scikit-learn` y sont déjà) | 7 |
| `README.md` | existant mais **vide** | à remplir en phase 9 : à quoi sert le projet, dans quel ordre lancer les notebooks, où sont les résultats | 9 |
| `data/Note-comparaison-AE-PCA.md` | existant | note de synthèse PCA vs AE : à mettre à jour avec les résultats définitifs (et à corriger sur les notebooks 3 et 4, voir plus bas) | 9 |

**Ordre de création** (chaque fichier n'est écrit qu'une fois celui dont il dépend stabilisé) :

1. `projection.py` (phase 2) — tout le reste en dépend.
2. `1-Prepocessing.ipynb` : ajout de `decoupage.npz`.
3. `evaluation.py` (phase 4) — s'écrit avant le notebook qui l'utilise.
4. `6-Projection-Clustering.ipynb` (phases 3, 4, 5, 8).
5. `7-Biologie.ipynb` (phase 7) + `requirements.txt`.
6. `run_experiences.py` (phases 1 et 6), seulement si la grille devient pénible à lancer à la main.
7. `8-Synthese.ipynb`, `README.md`, `data/Note-comparaison-AE-PCA.md` (phase 9).

**Deux corrections à porter dans la note existante**, vérifiées dans le code : `3-PCA.ipynb` **importe
bien `os`** (la note l'accuse à tort), et `4-Clustering.ipynb` n'utilise pas `os` du tout (c'est un
brouillon Colab). En revanche `5-Comparaison-AE-PCA.ipynb` appelle `os.getcwd()` deux fois **sans
`import os`** — il ne tourne que parce que `os` est déjà dans le noyau ; un « Restart & Run All »
plante. C'est un correctif d'une ligne, à faire en phase 1.

---

## Phase 1 — Trancher la question de la PCA, mathématiquement

> *« Justifier pourquoi faire une PCA (mathématiquement fondé comparé à l'AE) »*
> *« Si PCA meilleur que AE, ne surtout pas utiliser l'AE »*

**Fichier(s)** : `5-Comparaison-AE-PCA.ipynb` (justification mathématique + figure MSE vs D + tableaux
multi-seeds), `3-PCA.ipynb` (scree plot, variance expliquée cumulée → choix de D), `2-EA.ipynb` (MSE par
dimension), `run_experiences.py` et `results/manifeste.csv` pour la grille seeds × D. Correctif d'une
ligne à passer ici : `import os` manquant dans le 5.

**Procédé**

1. Écrire le fondement, pas l'intuition : la PCA résout `min ‖X − XWWᵀ‖²` sous `WᵀW = I`. Elle est donc
   **optimale parmi toutes les projections linéaires** de dimension D (Eckart–Young). Un autoencodeur
   ne peut la battre que par la non-linéarité, et seulement si le gain dépasse le coût de l'estimation
   (~100 000 paramètres contre 2 000×50) et de la non-convexité.
2. Poser les conditions qui rendent la comparaison valide : même D, mêmes cellules d'entraînement, même
   matrice cible, MSE sur train **et** validation, plus la référence « moyenne par gène » pour que les
   chiffres soient interprétables. (Acquis par le notebook 5 — c'est le socle, pas à refaire.)
3. Rendre le verdict robuste avant de l'énoncer : un écart de 0,015 (0,6132 vs 0,6284) sur **une seule
   graine** n'autorise aucune conclusion. Répéter sur plusieurs seeds et plusieurs D, et tracer la
   **courbe MSE validation vs dimension** : c'est elle qui montre *où* la non-linéarité commence à payer.
4. Écrire la règle de décision **avant** de voir les résultats : si la PCA reste devant à dimension
   égale, c'est elle qui sert de projection pour toutes les phases suivantes, et l'AE reste uniquement
   comme objet de comparaison. Choisir après coup la conclusion est exactement le biais que la dernière
   ligne de tes objectifs demande d'éviter.

**Livrable** : une section de justification mathématique, une figure MSE vs D, une phrase de décision.
**Fini quand** : on peut répondre « pourquoi une PCA » sans invoquer la mode des autoencodeurs, et
savoir si l'AE a le droit d'exister dans la suite du travail.

---

## Phase 2 — Isoler le notebook d'entraînement de l'AE

> *« FAIRE UN NOTEBOOK POUR L'ENTRAINEMENT DE L'AE »*

**Fichier(s)** : `2-EA.ipynb` (réorganisé : c'est lui, le notebook d'entraînement), `projection.py`
(**à créer** : architectures, boucle, export), `results/resultats_AE.npz` (artefact déjà produit ici).

**Procédé**

1. Délimiter strictement : ce notebook charge train/val, définit l'architecture, entraîne, trace les
   courbes, sauve (poids, latents, MSE, noms de cellules). **Rien d'autre** — aucun clustering, aucune
   comparaison, aucune figure d'analyse.
2. Rendre l'entraînement paramétrable depuis une cellule de configuration unique (D, couches, loss,
   epochs, seed), parce que les phases 1, 3 et 6 vont le rappeler avec d'autres réglages.
3. Sauvegarder l'encodeur et le décodeur distinctement : le clustering et les figures n'ont besoin que
   de l'encodeur, l'interprétation (phase 7) a besoin des deux.

**Fini quand** : changer D ou la loss ne demande aucune édition du corps du code, et le notebook 5 peut
consommer ses artefacts sans que l'entraînement soit dupliqué dedans.

---

## Phase 3 — Construire le modèle « projection + clustering »

> *« Appliquer algo de clustering dans l'espace latent »* · *« Modèle = projection + clustering »*
> *« Faire une forward pass dans l'AE »* · *« CLuster : projeter espace latent et mettre des couleurs
> en fonction des types »* · *« Autant de clusters que de types cellulaires »*

**Fichier(s)** : `6-Projection-Clustering.ipynb` (**à créer**, tout le pipeline), `projection.py`
(projection PCA ou encodeur), `evaluation.py` (**à créer**, assignation des cellules de validation),
`4-Clustering.ipynb` (absorbé, conservé en archive).

**Procédé**

1. Écrire le pipeline comme une composition explicite : `X (2 000 gènes) → f (PCA ou encodeur) → Z (50)
   → g (clustering) → labels`. Le « modèle » dont on parle ensuite est `g∘f`, pas l'AE seul — c'est ce
   qui rend l'évaluation honnête : un bon décodeur ne garantit pas un bon groupement.
2. Faire la forward pass de bout en bout pour **ancrer la MSE dans du concret** : choisir une cellule
   représentative par type, afficher son profil original contre son profil reconstruit. C'est la
   différence entre « MSE = 0,61 » et « voilà ce qui est perdu ».
3. Clustériser dans `Z_train` avec `K` = nombre de types observés (**14**), et balayer `K` autour de 14 :
   l'objectif « autant de clusters que de types » doit être **testé**, pas supposé. Il y a 5 types à
   moins de 80 cellules (dont `t_cell` = 7) sur 13 105 : K=14 ne peut pas tous les loger.
4. Comparer plusieurs algorithmes (KMeans, GMM, Leiden sur le graphe des kNN du latent) : « clustering »
   n'est pas un algorithme unique, et le choix doit être argumenté, pas hérité.
5. Assigner les cellules de **validation** au plus proche centroïde dans `Z` : le pipeline doit
   projeter des cellules jamais vues, sinon on ne fait que du clustering descriptif sur des données
   déjà vues.
6. Produire la figure demandée : `Z` projeté en 2D, un panneau colorié par **type cellulaire**, un
   panneau colorié par **cluster**, côte à côte. C'est la confrontation visuelle cluster/type.

**Livrable** : un schéma du modèle, la figure latent colorié (type vs cluster), un tableau cluster × type.
**Fini quand** : on peut montrer où chaque type cellulaire atterrit dans les clusters, et pourquoi K=14
est (ou n'est pas) le bon choix.

---

## Phase 4 — Évaluer avec la vérité terrain

> *« Accuracy → vérité terrain obligatoire »* · *« Chercher à savoir si le modèle est bon sur tous les
> types cellulaires ? »* · *« Objectif d'avoir toutes les cellules d'un type dans le même cluster »*
> *« PCA + clustering »* · *« AE + clustering »*

**Fichier(s)** : `evaluation.py` (**à créer** : hongrois, ARI, NMI, rappel/pureté, centroïdes),
`6-Projection-Clustering.ipynb` (tableaux et figures), `results/comparaison_pipelines.csv` (tableau
consolidé).

**Procédé**

1. Une accuracy **brute sur des labels de cluster n'a aucun sens** (leur numérotation est arbitraire) :
   elle ne se calcule qu'après appariement cluster ↔ type (problème d'affectation linéaire / hongrois).
   Écrire cette étape dans le notebook, pas seulement dans le code. Compléter par ARI et NMI, qui ne
   dépendent d'aucun appariement.
2. Traduire l'objectif « toutes les cellules d'un type dans le même cluster » en métrique explicite :
   **rappel par type** (part du type dans son cluster majoritaire). Le symétrique — **pureté du cluster**
   — est indispensable en plus, car un cluster très pur peut avoir éclaté un type en trois morceaux. Les
   deux, jamais une seule.
3. Tableau par type : effectif, rappel, pureté, cluster majoritaire. C'est le tableau que le jury lira
   en premier.
4. Ajouter deux baselines sans lesquelles le résultat ne prouve rien : clustering **directement sur les
   2 000 gènes** (la réduction sert-elle à quelque chose ?) et clustering sur les labels de la PCA
   scanpy standard (se situe-t-on au niveau de l'état de l'art du domaine ?).
5. Évaluer **les deux pipelines demandés** — `PCA + clustering` et `AE + clustering` — avec le même
   protocole, et rapporter le temps de calcul de chacun : l'écart de performance se juge à coût comparable.

**Fini quand** : on dispose de 4 métriques (accuracy appariée, ARI, NMI, rappel/pureté par type) pour
chaque pipeline et chaque baseline.

---

## Phase 5 — Diagnostiquer les classes qui échouent

> *« Certaines classes majoritairement prédites, ... »* · *« Analyse statistiques → pourquoi une classe
> ça va pas, pourquoi moins prédites, ... »*

**Fichier(s)** : `6-Projection-Clustering.ipynb` (matrice de confusion, rappel vs effectif, croisement
type × technologie, MSE par cellule), `evaluation.py` (permutation, Spearman),
`results/diagnostic_par_type.csv`.

**Procédé**

1. Matrice de confusion normalisée **en ligne** (rappel : qui est retrouvé) et **en colonne** (pureté :
   qui absorbe qui). Deux lectures différentes du même tableau, souvent confondues : identifier les
   classes-puits (elles avalent) et les classes-éclatées (elles se dispersent).
2. Tester statistiquement le lien avec l'effectif : rappel en fonction de l'effectif (échelle log),
   corrélation de Spearman, et **test de permutation** (labels mélangés) pour obtenir la distribution
   nulle — sans lui, « les classes rares marchent moins bien » n'est qu'une impression.
3. Départager les trois causes possibles, chacune avec sa preuve :
   - **biologique** : les confusions suivent-elles les proximités transcriptionnelles attendues
     (alpha/beta/delta/gamma = endocrines ; acinar/ductal/activated_stellate = exocrines/canaux) ?
     Une confusion *structurée* n'est pas un bug du modèle.
   - **technique** : le jeu mélange **9 technologies** (`celseq`, `celseq2`, `fluidigmc1`,
     `inDrop1-4`, `smarter`, `smartseq2`). Croiser type × technologie et regarder si les confusions
     sont majoritairement intra-technologie. Attention au piège : type et batch sont partiellement
     confondus, il faut le dire au lieu de trancher arbitrairement.
   - **qualité de reconstruction** : MSE par type et par cellule, en fonction de la densité locale
     (distance aux k plus proches voisins). C'est le pont entre la MSE de la phase 1 et l'échec du
     clustering : si le modèle reconstruit moins bien les cellules rares, l'échec du clustering n'est
     pas un problème d'algorithme mais d'apprentissage.
4. Conclure type par type : cause retenue + preuve chiffrée. Pas de conclusion globale du type « le
   modèle est moyen » — la valeur du travail est dans le détail.

**Fini quand** : chaque type qui échoue a une cause nommée et une preuve, et chaque type qui réussit a
une explication aussi.

---

## Phase 6 — Traiter le déséquilibre : loss puis architecture

> *« Jouer sur la loss en plus de l'architecture par exemple »*
> *« Quand données sous-représentées, modèle prédit moins bien → prendre en compte le déséquilibre dans
> la loss »* · *« Si cluster marche mais pas AE → problématique car pas savoir gérer les données
> d'entrée »*

**Fichier(s)** : `projection.py` (loss pondérée, Huber, options d'architecture), `2-EA.ipynb`
(l'expérience contrôlée : une variable à la fois, courbes et export), `run_experiences.py` (grille de
runs), `results/variantes_loss.csv` ; la lecture du compromis se fait dans
`6-Projection-Clustering.ipynb`.

**Procédé**

1. Nommer le déséquilibre dont on parle, car il y en a **deux** et ils n'ont pas le même statut : entre
   types cellulaires (labels, utilisables seulement en évaluation) et entre gènes (expression, sans
   vérité terrain). Écrire lequel on traite et pourquoi.
2. Séparer deux variantes, jamais mélangées :
   - **non supervisée**, utilisable dans le pipeline : pondération par gène (inverse variance ou
     fréquence) ou par cellule (densité kNN) ;
   - **« oracle »**, pondération par type cellulaire : elle utilise la vérité terrain, donc elle sort du
     cadre non supervisé. À présenter explicitement comme une borne supérieure (« voici le gain *si* on
     connaissait les types »), pas comme une amélioration du modèle.
3. Expérience contrôlée, **une variable à la fois** : (a) architecture fixe, loss variable (MSE,
   Huber/MAE, pondérée) ; (b) loss fixe, architecture variable (latent 50 → 100, couches, dropout,
   `weight_decay`). Sinon on ne sait pas ce qui a agi, et l'objectif « loss **en plus de**
   l'architecture » devient invérifiable.
4. Tableau de synthèse : MSE validation, ARI, rappel des classes rares, temps. Le résultat attendu est
   un **compromis** (améliorer les rares dégrade le global), à montrer comme tel plutôt qu'en
   annonçant une amélioration uniforme.
5. Utiliser la règle de diagnostic contenue dans ton objectif : reconstruction bonne mais clustering
   mauvais → le problème est la représentation, pas le réseau ; reconstruction mauvaise → le modèle ne
   sait pas encoder les données d'entrée, et aucune amélioration du clustering n'est interprétable.

**Fini quand** : on sait dire si le déséquilibre explique l'échec, de combien, et à quel prix.

---

## Phase 7 — Comprendre le modèle par la biologie

> *« Envoie données dedans et essayer de comprendre le modèle »*
> *« Utilisant outil d'enrichissement de cluster de gène → GO, ... »*

**Fichier(s)** : `7-Biologie.ipynb` (**à créer**), `requirements.txt` (**à compléter** : `gseapy`).
Les marqueurs se calculent avec `scanpy` sur les 2 000 gènes, donc aucune nouvelle dépendance n'est
nécessaire pour cette étape.

**Procédé**

1. Gènes marqueurs par cluster (Wilcoxon) calculés sur **l'espace gène original** (les 2 000 HVG), pas
   sur le latent : une coordonnée latente n'est pas interprétable biologiquement.
2. Enrichissement GO de ces marqueurs, table des termes par cluster.
3. Nommer les clusters à partir de marqueurs connus (INS, GCG, SST, PRSS1, KRT19, PECAM1…) : c'est une
   validation **indépendante de la MSE**, sur un autre plan que les chiffres de reconstruction.
4. Sonder le décodeur : faire varier une direction du latent et observer quels gènes répondent. C'est
   la démonstration concrète de ce que l'AE capture de non linéaire, là où la PCA ne peut suivre que des
   directions linéaires — et l'argument qui décide si la complexité de l'AE était justifiée.

**Fini quand** : chaque cluster a un nom biologique et une justification, ou est déclaré « non identifié ».

---

## Phase 8 — Multiplier les projections pour la visualisation

> *« Utiliser plusieurs méthodes de projection : t-SNE, UMAP »*
> *« CLuster : projeter espace latent et mettre des couleurs en fonction des types »*

**Fichier(s)** : `6-Projection-Clustering.ipynb` (figures t-SNE / UMAP / PCA 2D), `projection.py`
(projection du latent). Rien de nouveau à créer : cette phase est une section du notebook 6.

**Procédé**

1. Pour chaque représentation (PCA, AE simple, AE profond), projeter `Z` en 2D par PCA, t-SNE et UMAP, et
   colorier par type puis par cluster : 6 figures par représentation, ou 2 figures à 3 panneaux.
2. Statuer explicitement sur leur rôle, parce que c'est un piège classique : t-SNE et UMAP sont **non
   paramétriques** (impossible de projeter les cellules de validation) et ne conservent pas les
   distances globales. Ils servent à **voir** et à illustrer — jamais à calculer un ARI ni à clustériser
   quantitativement. Écrit noir sur blanc, c'est une preuve de maîtrise ; laissé implicite, c'est une
   faiblesse que le jury relèvera.
3. Confronter les figures aux chiffres : si l'UMAP sépare parfaitement les types alors que l'ARI est
   faible, c'est une illusion visuelle (densités locales) — le noter plutôt que de garder la plus jolie
   figure.

**Fini quand** : chaque figure a une légende qui dit ce qu'elle montre **et** ce qu'elle ne prouve pas.

---

## Phase 9 — Récit final, déontologie, auto-évaluation critique

> *« Convaincre à quel point le modèle est bon ou à quel point il est mauvais »* · *« Problème de
> déontologie »* · *« Faire un petit story-telling, raconter l'histoire finale »* · *« Évaluation →
> qualité de l'analyse des performances. Plus intéressant est de savoir à quel point on est capable
> d'avoir un esprit critique »*

**Fichier(s)** : `8-Synthese.ipynb` (**à créer** : ne calcule rien, assemble les sorties),
`README.md` (**à remplir**, il est vide), `data/Note-comparaison-AE-PCA.md` (mise à jour des résultats
définitifs).

**Procédé**

1. **Fil narratif en cinq temps**, qui est exactement l'enchaînement des phases précédentes : la
   question posée → le choix de réduction justifié (phase 1) → la qualité de reconstruction → l'utilité
   pour le groupement (phases 3-4) → là où ça échoue et pourquoi (phase 5). « On est parti de là et on
   arrive à ça » doit pouvoir se dire en trois phrases, chiffres à l'appui.
2. **Règles de déontologie à inscrire dans le notebook**, pas à garder en tête :
   - aucun réglage sur la validation (seule exception acceptable : l'early stopping, et elle est écrite) ;
   - toute variante utilisant les labels est étiquetée « oracle » et sortie du pipeline principal ;
   - la règle de décision PCA/AE est écrite avant les résultats, pas après ;
   - les limites sont listées avec leur effet attendu, pas reléguées en note de bas de page : un seul
     jeu, un seul tissu (pancréas), labels de référence jamais évalués eux-mêmes, gènes variables
     choisis avant le découpage, aucune correction de batch alors que 9 technologies cohabitent, MSE
     qui n'est pas une métrique d'intérêt biologique, ARI qui dépend de K et de l'algorithme.
3. **Grille d'auto-évaluation critique** — c'est l'objectif le plus explicite de ta liste, et le plus
   facile à rater : pour chaque figure, écrire trois lignes : (a) ce qu'elle montre, (b) ce qu'elle ne
   montre pas, (c) le biais possible. La qualité du travail se juge là, pas sur l'ARI.
4. **Verdict situé** : le modèle est bon *pour quoi*, mauvais *pour quoi*. Jamais « bon » ou « mauvais »
   en général.
5. Terminer par la décision assumée : si la PCA reste devant et suffit au clustering, l'AE n'est pas
   utilisé — et on dit ce qu'il aurait fallu (plus de données, structure non linéaire réelle, loss
   adaptée aux comptages bruts, validation externe) pour qu'il gagne.

**Fini quand** : chaque affirmation du récit a un chiffre derrière, et chaque chiffre a une limite
associée.

---

## Ordre, dépendances

| Phase | Dépend de | Fichier principal | Produit pour la suite |
|---|---|---|---|
| 1. Justifier / trancher PCA | — | `5-Comparaison-AE-PCA.ipynb`, `3-PCA.ipynb` | la projection retenue |
| 2. Notebook d'entraînement AE | 1 (pour D et la loss) | `2-EA.ipynb` + `projection.py` | encodeur + latents réutilisables |
| 3. Projection + clustering | 1, 2 | `6-Projection-Clustering.ipynb` | labels de cluster, figure latent |
| 4. Évaluation supervisée | 3 | `evaluation.py` + notebook 6 | tableau de métriques |
| 5. Diagnostic par type | 4 | `6-Projection-Clustering.ipynb` | causes identifiées |
| 6. Loss / architecture | 4 (et 5 pour la cible à améliorer) | `2-EA.ipynb` + `projection.py` | variantes comparées |
| 7. Biologie / GO | 3 | `7-Biologie.ipynb` | noms de clusters, interprétation |
| 8. t-SNE / UMAP | 3 | `6-Projection-Clustering.ipynb` | figures de visualisation |
| 9. Récit + déontologie | toutes | `8-Synthese.ipynb` | le rendu final |

Un même fichier porte donc plusieurs phases (le 6 en porte quatre), et une même phase peut toucher deux
fichiers (phase 4 : `evaluation.py` pour le calcul, notebook 6 pour l'affichage). Les colonnes ci-dessus
donnent le fichier **principal** ; la répartition complète, y compris les artefacts produits, est dans la
carte des fichiers en tête de document et dans la ligne `Fichier(s)` de chaque phase.

Les phases 5, 6, 7 et 8 sont parallélisables une fois la phase 4 faite.
**Ordre de priorité si le temps manque** : 1 → 3 → 4 → 5 → 9 → 8 → 2 → 6 → 7. Les cinq premières
suffisent à une analyse défendable ; la 6 est la plus risquée (gain probablement faible) ; la 7 est un
bonus biologique.

## Traçabilité — chaque objectif, et où il est traité

| Objectif (citation) | Phase |
|---|---|
| Justifier pourquoi faire une PCA, mathématiquement fondé | 1 |
| Si PCA meilleur que AE, ne surtout pas utiliser l'AE | 1 (+ verdict en 9) |
| Faire un notebook pour l'entraînement de l'AE | 2 |
| Appliquer un algo de clustering dans l'espace latent | 3 |
| Modèle = projection + clustering | 3 |
| Faire une forward pass dans l'AE | 3 |
| Projeter l'espace latent, couleurs selon les types dans le cluster | 3, 8 |
| Autant de clusters que de types cellulaires | 3 |
| Accuracy → vérité terrain obligatoire | 4 |
| Objectif d'avoir toutes les cellules d'un type dans le même cluster | 4 |
| Le modèle est-il bon sur tous les types cellulaires ? | 4, 5 |
| Certaines classes majoritairement prédites | 5 |
| Analyse statistique → pourquoi une classe va mal | 5 |
| Prendre en compte le déséquilibre dans la loss | 6 |
| Jouer sur la loss en plus de l'architecture | 6 |
| Si le cluster marche mais pas l'AE → problème d'entrée de données | 6 (règle de diagnostic) |
| Envoyer les données dedans et essayer de comprendre le modèle | 7 |
| Enrichissement de clusters de gènes → GO | 7 |
| Utiliser plusieurs méthodes de projection : t-SNE, UMAP | 8 |
| Convaincre à quel point le modèle est bon ou mauvais | 9 |
| Problème de déontologie | 9 |
| Storytelling, raconter l'histoire finale | 9 |
| Évaluation de la qualité de l'analyse, esprit critique | 9 |
| PCA + clustering / AE + clustering | 4 |

## Ce que le procédé exclut volontairement

- **Correction de batch** (Harmony, Scanorama) : changerait le sujet et invaliderait les comparaisons
  déjà faites. À citer comme limite en phase 9, pas à implémenter.
- **VAE, ZINB, modèles génératifs** : nouveau modèle, nouvelles métriques, plusieurs jours, et aucun
  espoir raisonnable de battre une PCA sur 13 105 cellules. Hors du périmètre « PCA vs AE ».
- **Réglage d'hyperparamètres sur la validation** : transforme le jeu de validation en jeu
  d'entraînement et détruit l'argument central du notebook 5.
