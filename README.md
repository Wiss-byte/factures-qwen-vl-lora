# Extraction de factures avec Qwen2.5-VL

[Notebook](Factures.ipynb) · Adaptation locale du TP de Mohamed Youssfi (ENSET Mohammedia).

Le modèle Qwen2.5-VL-3B-Instruct lit une image et produit un objet JSON contenant les parties, les articles et les totaux. Le notebook compare le modèle initial et son adaptation LoRA sur le même jeu de test.

## Installation locale

Depuis la racine du dépôt sous PowerShell, avec Python 3.11 et un GPU NVIDIA recommandé pour l’entraînement, préparer un environnement dédié.

    py -3.11 -m venv .venv
    .\.venv\Scripts\python -m pip install -r requirements.txt
    .\.venv\Scripts\python -m jupyter lab Factures.ipynb

Sur une nouvelle machine, extraire factures.zip à la racine. Le dossier factures doit contenir images/, train.jsonl, validation.jsonl et test.jsonl. Le premier chargement télécharge les poids depuis Hugging Face. RAPIDE limite le traitement à 8 exemples d’entraînement, 2 de validation et 2 de test.

## Protocole

Les 242 lignes d’entraînement correspondent à 240 images. Deux répétitions identiques sont éliminées en mémoire. La validation et le test comportent chacun 30 images distinctes. La perte de validation sert à sélectionner le meilleur adaptateur. Une réponse JSON invalide reste dans le dénominateur des scores.

Les cellules prévoient de sauvegarder les prédictions, l’historique, l’adaptateur et la comparaison en CSV et PNG dans resultats/ ou resultats_essai/. Les données et sorties restent locales. Le notebook est livré sans exécution ni résultats mesurés.
