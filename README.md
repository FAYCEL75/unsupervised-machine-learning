Link to github [project](https://github.com/FAYCEL75/unsupervised-machine-learning)

# NLP Product Recommendation & Topic Modeling

## Analyse du catalogue e-commerce *The North Face*

### Contexte

Dans un contexte e-commerce, les descriptions produits constituent une source clé de valeur pour :

* améliorer la navigation,
* augmenter le taux de conversion,
* proposer des recommandations pertinentes.

Ce projet démontre comment le **traitement automatique du langage (NLP)** peut être utilisé pour **structurer un catalogue produit** et **alimenter un système de recommandation**, à partir des seules descriptions textuelles.

---

## Objectifs du projet

Deux objectifs business principaux :

1. **Système de recommandation de produits**
   Recommander automatiquement des produits similaires à partir de la description textuelle d’un produit consulté.

2. **Topic Modeling / Structuration du catalogue**
   Identifier des thématiques latentes (ex. *waterproof*, *merino*, *base layers*, *bags*) afin :

   * de challenger les catégories existantes,
   * d’améliorer la navigation et le moteur de recherche interne.

---

## Données

* **Source** : catalogue e-commerce (descriptions produits)
* **Format** : CSV
* **Variables** :

  * `id` : identifiant unique du produit
  * `description` : description textuelle (anglais)

Aucune donnée utilisateur ou transactionnelle n’est utilisée (approche **content-based**).

---

## Approche & Méthodologie

### 1️ Exploration & Qualité des données (EDA)

* Analyse des longueurs de descriptions (mots / caractères)
* Détection et suppression des doublons
* Vérification des valeurs manquantes

### 2️ Préprocessing NLP

* Nettoyage via **regex** (conservation chiffres et tirets, utiles en outdoor)
* Suppression des stopwords (`sklearn.ENGLISH_STOP_WORDS`)
* Liste de stopwords métier personnalisée
* Contrôles qualité (textes vides, longueurs post-nettoyage)

### 3️ Vectorisation TF-IDF

* Unigrams + bigrams
* Pondération TF-IDF pour capter les termes discriminants
* Distance **cosine** (standard en NLP)

### 4️ Clustering (KMeans)

* Test de plusieurs valeurs de `k`
* Sélection du nombre optimal de clusters via **silhouette score**
* Analyse des clusters :

  * taille,
  * top termes TF-IDF,
  * exemples de produits.

### 5️ Système de recommandation

* Similarité **cosine** entre produits (TF-IDF)
* Recommandations prioritaires intra-cluster
* Fallback global si cluster peu peuplé
* Démonstration qualitative sur plusieurs produits

### 6️ Topic Modeling (LSA)

* **TruncatedSVD (LSA)** appliqué à TF-IDF
* Extraction de topics robustes (poids absolus)
* Attribution du topic principal par produit
* Analyse qualitative des thématiques

---

## Résultats clés

* **Clusters cohérents** correspondant à de vraies familles produits :

  * vêtements imperméables,
  * couches thermiques / mérinos,
  * t-shirts lifestyle,
  * sacs & accessoires, etc.
* **Système de recommandation fonctionnel**, sans données utilisateurs.
* **Topics interprétables**, exploitables pour :

  * filtres de navigation,
  * pages catégories dynamiques,
  * amélioration du search interne.

---

## Stack technique

* **Langage** : Python
* **Data** : pandas, numpy
* **NLP / ML** :

  * scikit-learn (TF-IDF, KMeans, Silhouette, TruncatedSVD)
* **Visualisation** : matplotlib
* **Environnement** : Jupyter Notebook / VSCode

Aucune dépendance lourde (spaCy, modèles externes) → **reproductibilité maximale**.

---

## Comment exécuter le projet

1. Cloner le repository

```bash
git clone https://github.com/FAYCEL75/unsupervised-machine-learning.git
cd unsupervised-machine-learning
```

2. Installer les dépendances

```bash
pip install -r requirements.txt
```

3. Lancer le notebook

```bash
jupyter notebook the_north_face_ecommerce.ipynb
```

4. Exécuter **Run All**
   Le notebook est conçu pour s’exécuter sans erreur.

---

## Limites

* Approche **100 % content-based** :

  * pas de clics, achats ou historique utilisateur.
* Texte uniquement :

  * pas de prix,
  * pas d’images,
  * pas de catégories existantes.
* LSA est une méthode linéaire (pas de compréhension contextuelle fine).

---

## Pistes d’amélioration

* Intégration de **métadonnées produits** (prix, catégorie, saison)
* Passage à des **embeddings modernes** (BERT, Sentence Transformers)
* Hybridation content-based + comportement utilisateur
* Déploiement via **API de recommandation**
* Tests A/B sur pages produits

---

## Cas d’usage métier

* Bloc *“Vous pourriez aussi aimer”*
* Cross-sell / up-sell automatique
* Restructuration du catalogue
* Amélioration de l’expérience utilisateur
* Support à la stratégie marketing produit
