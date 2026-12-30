# MediXAI : expliquer et auditer un système de pré-diagnostic

Projet du module **Explainable Artificial Intelligence (XAI)**, niveau IA3, ENIAD Berkane, 2026–2027.
Encadré par **Mme Sajida MHAMMEDI**.

> Prototype pédagogique sur des données simulées. Ce n'est **pas** un outil de diagnostic médical.

## Objectif
Répondre à trois questions sur le module M2 d'une plateforme médicale intelligente :
pourquoi cette hypothèse, qu'est-ce qui compte en général, et peut-on croire l'explication ?

## Le système étudié
```
Symptôme (texte) → BM25 + recherche vectorielle → fusion RRF → présélection
                 → questions oui/non (gain d'information) → mise à jour de Bayes → hypothèses
```
La recherche vectorielle repose sur un hachage de mots et de trigrammes : elle compare la forme des textes, pas leur sens.

## Méthodes XAI
| Question | Méthodes |
|---|---|
| Pourquoi cette hypothèse ? | Cas voisins, Shapley (from scratch), SHAP, LIME, contrefactuels |
| Qu'est-ce qui compte en général ? | Log-rapports, PFI, ICE, PDP, ALE |
| Peut-on croire l'explication ? | Test de suppression, stabilité, calibration, test de fuite |

Deux modèles sont comparés : Naïve Bayes et régression logistique multiclasse.

## Structure
```
Projet_XAI_M2.ipynb   notebook principal, avec ses résultats
knowledge/            code du module M2 utilisé par le notebook
  diagnosis/          Bayes, choix des questions, arrêt, calibration
  retrieval/          BM25, vecteurs, fusion RRF
README.md
```

## Installation (Windows, Python 3.12)
```
git clone https://github.com/Meryem2005/Projet_XAI.git
cd Projet_XAI
py -3.12 -m venv venv
venv\Scripts\activate
pip install jupyter numpy pandas matplotlib shap lime openpyxl faiss-cpu django
jupyter notebook
```
Ouvrir `Projet_XAI_M2.ipynb`, puis **Kernel → Restart Kernel and Run All Cells**.

## Données
Le fichier `data/raw.xlsx` n'est pas publié.
- **Avec ce fichier :** 49 maladies, 205 questions, 4 588 cas (3 213 entraînement, 917 validation, 458 test).
- **Sans ce fichier :** le notebook utilise des cas synthétiques intégrés au code. Les résultats sont alors différents.

## Résultats principaux (avec le jeu complet)
| Modèle | Top-1 | Top-3 |
|---|---|---|
| Naïve Bayes | 96,9 % | 99,6 % |
| Régression logistique | 98,5 % | 99,8 % |

**Attention : ces scores sont optimistes.** Avec la seule liste des questions présentes dans chaque dossier, sans les réponses, on obtient déjà **98,5 %** en Top-1 (classe majoritaire : 1,7 %). C'est une fuite d'information liée à la construction du jeu de données. Ces scores ne mesurent pas non plus le service interactif, qui ne pose que quelques questions.

| Audit | Résultat |
|---|---|
| Suppression de la réponse principale (57 consultations) | 0,045 contre 0,022 en moyenne |
| Stabilité de LIME (5 graines, Jaccard) | 1,00 |
| Erreur de calibration | 0,068 → 0,031 |

## Limites
- Données simulées, sans validation médicale.
- Les explications décrivent le modèle, pas une causalité.
- Naïve Bayes suppose les réponses indépendantes.
- LIME explique la présélection textuelle, pas les questions suivantes.
- L'ALE/PDP porte sur un modèle auxiliaire d'analyse, hors du service.

## Équipe
- AIT SEKKOU Aicha
- AMZIL Mohammed
- BADDOU Meryem
- DJILLA Abdoulaye
- EL AIBOUDI Maryam
