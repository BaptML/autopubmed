# Tri de pertinence hybride (voisins + profil Rocchio)

Session du 11/12/2026. Tout est sur la branche `claude/zealous-heisenberg-6hshem`,
en un seul commit : `git revert <commit>` remet l'ancien moteur.

## Ce qui change

1. **Profil Rocchio** (`app/relevance.py`, `Model.rocchio`). C'est le « retour
   de pertinence » des moteurs de recherche : on construit un profil moyen des
   articles notés 3 et un autre des articles notés 1-2. Un nouvel article
   reçoit un bonus s'il ressemble plus au premier qu'au second, et un malus
   dans le cas inverse (écart entre -1 et +1, multiplié par `ROCCHIO_WEIGHT`).
   Ce bonus s'ajoute au score des plus proches voisins. Les voisins captent les
   ressemblances précises (un article proche d'un autre), le profil capte la
   tendance d'ensemble (les thèmes qui plaisent en général).
2. **Sujet inédit jamais masqué** (point 1 de `TODO.md`). Un article dont le
   voisin noté le plus proche est sous `SIMILARITY_FLOOR` (0,05) n'est plus
   prédit : il reste visible au lieu de recevoir la moyenne de la requête.
   Dans la liste, il porte un badge « ≈ ? » (sujet inédit) pour qu'on
   distingue ce cas d'un modèle pas encore prêt, où aucun badge n'apparaît.
3. **Plafond `MAX_PREDICTED = 2,99`** : une vraie note 3 passe toujours devant
   une prédiction.

Revenir à l'ancien comportement sans git : `ROCCHIO_WEIGHT = 0` et
`SIMILARITY_FLOOR = 0`.

## Sources

- Rocchio (1971), algorithme de retour de pertinence ; « BM25 + Rocchio » reste
  une référence (PMC11686017, tableau 2).
- arXiv 2210.10695 : combiner les plus proches voisins et un retour de
  pertinence à la BM25 gagne environ 2,6 % par rapport à BM25 seul.

## Comment vérifier sur tes vraies notes

```bash
uv run python -m app.relevance --id N
```

Compare « erreur absolue moyenne » à la « référence (moyenne seule) ». Puis
essaie `ROCCHIO_WEIGHT = 0` pour mesurer le gain du profil. Je n'avais pas ta
base ici, donc le gain réel n'est **pas encore mesuré**.

## Journal des erreurs de la session

- `test_le_tri_pertinence_suit_la_note_puis_la_prediction` a échoué : avec le
  bonus Rocchio, une prédiction pouvait atteindre 3,0 et passer devant une
  vraie note 3. Corrigé par le plafond `MAX_PREDICTED`.
- Quatre tests vérifiaient l'ancien comportement voulu (un article sans
  voisin reçoit la moyenne). Ils ont été réécrits pour la nouvelle règle
  (`test_un_sujet_inedit_n_est_pas_predit`), et deux tests Rocchio ont été
  ajoutés, dont un qui vérifie que le leave-one-out retire bien l'article
  du profil.
- Avertissement sans conséquence : `UV_NATIVE_TLS` est obsolète dans
  l'environnement cloud (pas dans le projet).

## Pistes suivantes (non faites)

- Pondération BM25 (saturation de la fréquence d'un terme) à la place du
  TF-IDF : peu d'effet attendu sur des titres courts.
- Type de publication comme terme (point 3 de `TODO.md`, migration nécessaire).
- Régler `ROCCHIO_WEIGHT` en testant plusieurs valeurs avec le leave-one-out.
