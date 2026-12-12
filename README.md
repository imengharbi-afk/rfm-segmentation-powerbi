# Segmentation RFM des clients d'une boutique en ligne

Projet du cours « Conception de tableaux de bord et scoring » (Polytech Sousse), démarche GIMSI.

## Décision à éclairer
Quels clients relancer, lesquels récompenser ?

## Données
Online Retail II (UCI Machine Learning Repository, licence CC BY 4.0), feuille « Year 2010-2011 ». Le nom Fnac sert uniquement de contexte fictif : les données ne proviennent pas de Fnac.

## Méthode
- Nettoyage dans Power Query (541 910 lignes brutes, 534 130 lignes propres).
- Modèle de données : Fait_Lignes et Clients_RFM.
- Scores RFM par quintiles, 5 segments : Champions, Fidèles, À risque, Perdus, Occasionnels.
- Mesures DAX : chiffre d'affaires, panier moyen, taux d'annulation, part de clients récurrents.

## Résultats
- 4 338 clients identifiés, 10,64 M£ de chiffre d'affaires.
- Les Champions réalisent environ 55 % du chiffre d'affaires.
- 746 clients « À risque » à relancer en priorité.
- Taux d'annulation : 16,12 %.
![Tableau de bord Power BI](dashboard.png)

## Contenu
- `Groupe7_DS1.pdf` : rapport complet
- `projet_rfm_groupe7.pbix` : tableau de bord Power BI

## Équipe
Eya Issa, Chaima Hamida, Nedia Ben Aicha, Imen Gharbi.
Mon rôle : réalisation du tableau de bord Power BI (modèle de données, mesures DAX et visuels).
