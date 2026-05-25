# 👥 Segmentation Client E-Commerce (Machine Learning - K-Means)

## 📌 Présentation du Projet
L'objectif de ce projet est d'analyser le comportement d'achat des clients d'un site de e-commerce afin de créer des segments marketing exploitables. En utilisant une approche **RFM** (Récence, Fréquence, Montant) et l'algorithme de clustering **K-Means**, nous avons identifié 4 groupes distincts de clients pour permettre à l'équipe marketing de cibler ses campagnes de manière optimale.

### 🛠️ Compétences Techniques Validées
* **Langage :** Python
* **Librairies Data :** Pandas, NumPy, Scikit-Learn (Machine Learning), Matplotlib (Data Viz)
* **Concepts clés :** Feature Engineering (RFM), Traitement de l'asymétrie (Log Transformation), Normalisation (`StandardScaler`), Clustering non-supervisé (K-Means).

---

## 📊 Méthodologie et Analyse des Clusters

Après avoir nettoyé les données et normalisé les variables, l'algorithme K-Means a structuré la base client de la manière suivante :

| Cluster | Profil Business | Récence Moyenne | Fréquence Moyenne | Montant Moyen | Stratégie Marketing Actionnable |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **0** | 📈 **Bons Clients** | 31 jours | 58 achats | 922 € | Proposer du cross-selling pour augmenter le panier. |
| **1** | ⚠️ **Clients à Risque (Churn)** | 278 jours | 93 achats | 1 770 € | Offres de réactivation agressives (ex: codes promos). |
| **2** | 👑 **Clients VIP (Champions)** | 28 jours | 423 achats | 10 092 € | Accès exclusif aux nouveautés, statut Premium. |
| **3** | 💤 **Clients Inactifs** | 387 jours | 16 achats | 282 € | Campagnes automatisées par email à bas coût. |

---

## 📉 Visualisation des Clusters en 3D

Voici la représentation géométrique des 4 groupes de clients générée avec Matplotlib :

![Segmentation Client 3D](images/segmentation_3d.png)

## 📈 Impact Business
Ce projet démontre une capacité à transformer des lignes de transactions brutes en une segmentation stratégique claire. Grâce à ces profils, l'entreprise peut optimiser ses coûts marketing en arrêtant de cibler les clients inactifs et en maximisant la valeur de ses clients VIP.
