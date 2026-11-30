Ce qui fait la qualité d'un café : analyse de 207 cafés arabica
Mini-projet de groupe (Groupe 11, filière Informatique Décisionnelle et Intelligence Artificielle, École Supérieure de Technologie).

Auteures : Salma El Mir, Wissal El Mir, Leila El Badaoui

Contexte
Nous jouons le rôle de data analysts pour une coopérative qui exporte du café. Chaque lot reçoit un score de qualité sur 100 (Total Cup Points) de la part de dégustateurs professionnels. La coopérative veut savoir quelles caractéristiques influencent ce score : l'altitude de culture, la méthode de traitement ou le pays d'origine.

Données
Source : Coffee Quality Database du Coffee Quality Institute (CQI), disponible sur Kaggle
Fichier : df_arabica_clean.csv
Contenu : 207 cafés arabica de 22 pays, 41 colonnes (pays, altitude, méthode de traitement, notes de dégustation, défauts, score total, etc.)
Contenu du dépôt
Fichier	Description
projet_cafe.ipynb	Notebook Jupyter : chargement, nettoyage, statistiques et graphiques
df_arabica_clean.csv	Jeu de données utilisé
graphique1.png à graphique5.png	Graphiques générés par le notebook
Compte-rendu.pdf	Compte-rendu du projet
Démarche
Exploration du jeu de données
Conversion de la colonne Altitude (texte, par exemple 1700-1930) en nombre : moyenne des bornes, colonne altitude_m
Détection des valeurs manquantes, doublons et valeurs suspectes (4 altitudes supérieures à 3000 m, probablement en pieds, mises de côté)
Statistiques descriptives (moyenne, écart-type, corrélations, comparaisons par pays, méthode et tranche d'altitude)
Graphiques et recommandations
Résultats principaux
Score moyen : 83,71 (écart-type 1,73), les scores vont de 78 à 89,33
Altitude : corrélation faible avec le score (0,18), mais les cafés cultivés au-dessus de 1800 m ont un score moyen de 85,3, contre 83,4 à 83,7 pour les autres (seulement 22 cafés dans cette tranche)
Méthode de traitement : presque aucun effet (Natural 83,70, Washed 83,65, Pulped natural 83,55)
Pays : 3,4 points d'écart entre le meilleur (Éthiopie, 84,96) et le dernier (El Salvador, 81,53), parmi les pays ayant au moins 5 cafés
Défauts : les grains défectueux (Quakers, -0,32) et les défauts de catégorie 2 (-0,31) sont les facteurs les plus liés à une baisse du score
Recommandations
Privilégier les parcelles les plus hautes (au-dessus de 1800 m) pour l'export haut de gamme
Trier soigneusement les grains pour réduire les défauts
Ne pas changer de méthode de traitement dans l'espoir de gagner des points
Limites : seulement 207 cafés, dont 61 de Taïwan. Une corrélation ne prouve pas une cause : l'altitude va souvent avec d'autres facteurs (climat, variété, sol).

Outils utilisés
Python
Pandas, NumPy, Matplotlib, Seaborn
Jupyter Notebook
Lancer le projet
Cloner le dépôt :
git clone https://github.com/salmaelmir/Groupe11-mini-projet-cafe.git
cd Group11-mini-projet-cafe
Installer les bibliothèques :
pip install pandas numpy matplotlib seaborn jupyter
Ouvrir le notebook (le fichier df_arabica_clean.csv doit rester dans le même dossier) :
jupyter notebook projet_cafe.ipynb
