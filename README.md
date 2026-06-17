# Projet Deep Learning — EMSI 2025–2026 (Datasets Différents)

## Vue d'ensemble

Projet de fin de module Deep Learning — version avec **datasets différents** de la version originale.

---

## Structure

```
nouveau_projet/
├── Partie1_MLP_Diabetes.ipynb       # MLP — Pima Indians Diabetes (données tabulaires)
├── Partie2_CNN_CIFAR10.ipynb        # CNN — CIFAR-10 (images couleur 32×32)
├── Partie3_RNN_SpaEng.ipynb         # RNN/LSTM/GRU + Seq2Seq — Anglais→Espagnol
├── Partie4_Synthese.ipynb           # Synthèse comparative
├── Rapport_DeepLearning.tex         # Rapport LaTeX (compiler sur Overleaf)
└── README.md
```

---

## Datasets (différents de la version originale)

| Partie | Dataset original | **Nouveau dataset** | Différence |
|--------|-----------------|---------------------|------------|
| I — MLP | Heart Disease (303 ind., 13 vars) | **Pima Indians Diabetes (768 ind., 8 vars)** | Plus d'individus, variables médicales différentes, zéros manquants |
| II — CNN | Fashion-MNIST (28×28, N&B) | **CIFAR-10 (32×32, RGB, 10 classes)** | 3 canaux couleur, arrière-plans variés, bien plus difficile |
| III — Seq2Seq | Corpus fra-eng (français→anglais) | **Corpus ang-esp (anglais→espagnol)** | Vocabulaire différent, même structure |

---

## Résultats attendus

| Partie | Modèle | Métrique | Résultat attendu |
|--------|--------|----------|-----------------|
| I | MLP (128-64-32, Xavier, BatchNorm) | Accuracy test | ~0.80 |
| I | — | F1-score | ~0.73 |
| II | CNN baseline (32-64, pad=1) | Accuracy test | ~0.60 |
| II | CNN plus filtres (64-128) | Accuracy test | ~0.62 |
| II | MLP image aplatie | Accuracy test | ~0.43 |
| III | GRU (modèle de langue) | Val loss | ~0.50 |
| III | Seq2Seq GRU (greedy) | BLEU-2 | ~0.94 |
| III | Seq2Seq GRU (beam=3) | BLEU-2 | ~0.98 |

---

## Compiler le rapport LaTeX (Overleaf)

1. Aller sur [overleaf.com](https://www.overleaf.com)
2. Créer un nouveau projet → "Upload Project" → uploader `Rapport_DeepLearning.tex`
3. Compiler avec **pdfLaTeX** (compilateur par défaut)
4. Le rapport est prêt en PDF

**Packages requis** (tous disponibles sur Overleaf) :
`amsmath`, `amssymb`, `graphicx`, `booktabs`, `listings`, `hyperref`, `tikz`, `babel`

---

## Exécution des notebooks

```bash
pip install torch torchvision numpy pandas matplotlib seaborn scikit-learn
jupyter notebook Partie1_MLP_Diabetes.ipynb
```

*EMSI 2025–2026 — Module Deep Learning*
