# Plan d'action : effet batch dans l'AE

## Objectif

Réduire l'effet technique (batch = technologie) dans l'apprentissage de l'autoencodeur, sans fuite de données, et comparer honnêtement l'AE à la PCA.

Constat à la base : après preprocessing, le type cellulaire explique environ 17 % de la variance, contre environ 2,3 % pour le batch. Il reste un petit effet batch à type fixé (excès d'environ 0,015 à 0,03). L'AE reçoit ces données brutes et peut coder le batch dans `z` à la place de la biologie.

## Règles à respecter

- Le type cellulaire ne doit jamais entrer dans le modèle (ni entrée, ni décodeur). Il sert uniquement à l'évaluation (ARI, R² par type).
- Tout ce qui utilise le batch est une **variante étiquetée**, séparée du pipeline de référence.
- Les critères de décision sont fixés **avant** les essais et écrits dans le notebook.
- Le jeu de test n'est lu qu'une seule fois, pour la configuration retenue.

## Étapes

1. **Vérifier le split** dans `Scripts/1-Prepocessing.ipynb`.
   - Toutes les technologies (`batch`) doivent être présentes dans train.
   - Le split doit être stratifié par `batch` et, si possible, par `celltype`.
   - Corriger le split si ce n'est pas le cas, puis relancer les notebooks en aval.

2. **Établir la référence** : AE actuel (sans batch) et PCA, sur val.
   - Mesurer MSE val, R² batch sur `z` (excès par rapport au hasard) et ARI.

3. **Variante A (principale) : biais par batch dans le décodeur.**
   - Ajouter à la sortie du décodeur un vecteur appris par batch (`nn.Embedding(n_batch, n)`).
   - Le décodeur reste linéaire en `z` : la sortie est `W·z + b_batch`.
   - Le batch est connu pour train, val et test.

4. **Variante B (référence simple) : correction linéaire par batch.**
   - Estimer moyenne (et éventuellement écart-type) par batch **sur train uniquement**.
   - Appliquer ces paramètres à train, val et test.
   - Appliquer la même correction à la PCA, pour une comparaison équitable.

5. **Sélection sur val avec un critère défini à l'avance**
   - Critère principal : R² batch sur `z` à côté de l'ARI. La MSE seule ne sert pas à choisir, car elle baisse presque toujours avec un décodeur qui connaît le batch.
   - Si des réglages d'hyperparamètres sont faits sur val, les noter explicitement dans le notebook.

6. **Test final**
   - Une seule lecture, pour la configuration retenue, par variante.
   - Résultats rapportés à part, avec la mention « AE avec métadonnée batch » pour la variante A.

7. **Rédaction**
   - Pour chaque figure : ce qu'elle montre, ce qu'elle ne montre pas, le biais possible.
   - Limites à citer : un seul jeu, un seul tissu, gènes variables choisis avant le découpage, MSE non biologique, ARI dépendant de K, batch non appliquable à une technologie inconnue.

## Hors périmètre

- Harmony, Scanorama ou ComBat : changeraient le sujet et invalideraient les comparaisons. À citer comme limite.
- VAE, ZINB et autres modèles génératifs.
- Réglage d'hyperparamètres sur le test.

## Fini quand

- Le split est vérifié et documenté.
- Référence, variante A et variante B sont comparées sur val avec les mêmes critères.
- Le test est lu une seule fois, et chaque variante a une conclusion chiffrée et des limites.
