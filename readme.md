<h1>Documentation technique:</h1>
<h2>Analyse des infrastructures pour la coupe du monde 2030</h2>

Table des matières

- [À propos](#-à-propos)
- [Fonctionnalités](#-fonctionnalités)
- [Démonstration] (#-demonstration)


## À propos
Ce projet a été développé dans le cadre du module **"Bases de données relationnelles et systèmes d'information"**.Il vise à créer une architecture de données complète pour suivre et analyser la préparation des infrastructures de la Coupe du Monde 2030, co-organisée par le Maroc, l'Espagne et le Portugal.

### Problématique

Le succès du Mondial 2030 repose sur une maîtrise rigoureuse de la donnée. Les données relatives aux infrastructures (stades, investissements, emplois) sont dispersées sur différentes sources. Ce projet propose une solution automatisée pour :

- Collecter les données en temps réel.
- Transformer et nettoyer les informations.
- Stocker dans une base structurée.
- Visualiser via des dashboards interactifs.

### Objectifs

- Développer un pipeline ETL automatisé et évolutif.
- Modéliser une base de données en schéma en étoile.
- Créer des tableaux de bord complets pour le pilotage.
- Offrir une vision à 360° de la préparation des trois pays hôtes.

## Fonctionnalités

### Pipeline ETL Automatisé
- Web scraping pour la collecte des données en temps réel.
- Nettoyage et normalisation de 240+ stades.
- Validation d'intégrité des données.
- Chargement automatique dans MySQL.

### Base de Données Optimisée
- Modélisation en schéma en étoile.
- Tables de faits et de dimensions.
- Optimisation des requêtes analytiques.
- Contraintes d'intégrité référentielle.

### Visualisation Interactive
- **Power BI** : 4 pages de storytelling interactif.
- **QlikView** : Centre de contrôle avec moteur associatif.
- KPIs en temps réel (avancement, investissements, emplois)
- Navigation fluide et filtres dynamiques.

### Infrastructure Conteneurisée
- Image Docker.
- Déploiement reproductible.
- Portabilité totale.
- Gestion simplifiée.

## Démonstration
### Visualisation des données | Power BI
- Page 1:
 La première page du tableau de bord Power BI, intitulée "La géolocalisation des pays hôtes", offre une vue d'ensemble stratégique de la préparation pour la Coupe du Monde 2030. Elle met en avant une carte interactive soulignant la coopération intercontinentale entre le Maroc, l'Espagne et le Portugal. Cette interface intuitive intègre une navigation fluide grâce à un menu de boutons numérotés en bas de page et une flèche de transition en haut à droite, permettant d'explorer les détails techniques et financiers des pages suivantes. La légende dynamique identifie clairement les capitales (Rabat, Madrid et Lisbonne), posant ainsi le contexte géographique essentiel avant d'analyser les indicateurs de performance (KPIs) du pipeline ETL.
![alt text](image.png)
- Page 2: La deuxième page, intitulée "KPIs générales à propos des pays", constitue le cœur analytique du dashboard. Elle présente un tableau de bord consolidé regroupant les indicateurs clés de performance par nation : investissements totaux, pourcentage d'avancement des travaux et création d'emplois. Cette vue est enrichie par des visualisations dynamiques, notamment un graphique en aires pour la population et des graphiques en anneau (donut charts) illustrant la répartition de la superficie et des données démographiques entre le Maroc, l'Espagne et le Portugal. Grâce aux boutons de navigation "Précédent" et "Suivant" intégrés en haut de page, l'utilisateur peut facilement mettre en perspective ces données macro-économiques avec la géolocalisation de la page précédente ou les détails techniques des pages suivantes.
![alt text](image-1.png)
- Page 3: La troisième page du dashboard approfondit l'analyse en corrélant l'effort financier à la réalité démographique de chaque pays. Elle se divise en deux zones majeures : à gauche, une carte choroplèthe interactive visualise la répartition géographique des investissements en USD, mettant en évidence l'engagement massif du Maroc et de l'Espagne. À droite, un graphique combiné (barres et lignes) permet de confronter directement la somme des investissements au volume de population par nation. Cette visualisation critique permet de mesurer l'impact relatif des dépenses par habitant, offrant ainsi une lecture plus nuancée de la stratégie budgétaire de chaque pays hôte. Comme sur les pages précédentes, la navigation reste intuitive grâce aux boutons de transition et au sélecteur de page actif en bas de l'écran. 
![alt text](image-2.png)
- Page 4:  La quatrième et dernière page du dashboard est consacrée à la performance opérationnelle et à l'héritage socio-économique du tournoi. Elle met en lumière la capacité d'accueil globale, confirmant la domination de l'Espagne avec plus de 2 millions de places (50,92 % du total), suivie de près par le Maroc et le Portugal. Un accent particulier est mis sur la création d'emplois, où le Maroc se distingue comme le premier moteur social avec 15 000 postes générés. Un graphique Treemap innovant vient compléter cette analyse en croisant la superficie par continent avec les volumes d'investissement, illustrant ainsi la puissance économique déployée en Europe et en Afrique. Cette page finale synthétise l'ampleur du défi logistique et humain, offrant une conclusion chiffrée et percutante à l'ensemble du processus de préparation.
![alt text](image-3.png)
- Page 5: Cette cinquième page du tableau de bord Power BI présente un bilan synthétique de l'activité, mettant en évidence la création de 28 000 emplois (principalement localisés au Maroc selon la carte interactive) et un état d'avancement global des travaux de 48,3%. L'interface est épurée, utilisant une navigation par onglets en bas de page et des indicateurs visuels clairs en bleu pour faciliter la lecture rapide des performances clés du projet.
![alt text](image-5.png)

### Visualisation des données | QlikView
- Page 1:  La première page du tableau de bord QlikView, intitulée "Statistiques et KPIs général des pays", est conçue comme un centre de contrôle interactif. Elle se distingue par une barre de navigation rouge vive facilitant l'accès rapide aux fonctions de tri par continent et par année (2024-2030). Cette page permet une analyse granulaire grâce à des objets de sélection multi-critères (capacité, avancement, investissement) qui filtrent instantanément l'ensemble du rapport. Les visualisations clés, telles que l'histogramme de capacité par pays et le graphique en anneau 3D de la population, offrent une lecture immédiate des disparités entre l'Espagne, le Maroc et le Portugal. L'intégration de boutons d'action ergonomiques ("Aller à la page 2", "Supprimer tout") garantit une exploration fluide et personnalisée des données issues du pipeline ETL.
![alt text](image-6.png)
- Page 2 : La deuxième page du tableau de bord QlikView est dédiée à l'analyse budgétaire et à la croissance opérationnelle. Le graphique principal, "Les investissements de chaque pays", permet de comparer visuellement les budgets massifs injectés, confirmant la position du Maroc avec un investissement de 2 milliards USD. En parallèle, le graphique "Évolution de création d'emploi" trace l'impact social du projet à travers le temps, permettant de corréler les phases de construction avec les opportunités de travail générées. Cette page utilise la puissance du moteur associatif de QlikView pour filtrer ces données par année ou par continent, offrant une transparence totale sur l'utilisation des ressources financières.
![alt text](image-7.png)
![alt text](image-8.png)

<h2>Le premier "release" du premier sprint est terminé, nous avons hâte d'entâmer le 2'éme sprint quui concernera les travaux publiques! 
</h2>
<b>Laissez une étoile pour nous encouragez! <br>
Merci à Monsieur Achraf Chakir Baraka pour son encadrement et son suivi exceptionnel!</b>