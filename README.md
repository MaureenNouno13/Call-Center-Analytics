# 📊 Call Center Analytics – Power BI

**Analyse de la performance opérationnelle, de la qualité de service et de la rentabilité d'un centre d'appels.**

![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Data](https://img.shields.io/badge/Data-Anonymized-blue)
![Git](https://img.shields.io/badge/Version%20Control-GitHub-black?logo=github)

---

## 🎯 Objectif du projet

Ce projet consiste à concevoir un tableau de bord interactif avec **Microsoft Power BI**, destiné au directeur régional d'une entreprise spécialisée dans l'externalisation des services de centres d'appels.

L'objectif est de transformer des données opérationnelles en indicateurs de performance exploitables afin de :

- Évaluer la qualité du service client et le respect des engagements de service (SLA).
- Analyser les volumes d'appels et les temps de traitement.
- Mesurer et suivre les revenus générés par les appels.
- Comparer les performances des différents bureaux, équipes, managers et employés.
- Identifier les axes d'amélioration opérationnelle et commerciale.

L'analyse couvre les données d'appels de 2018 à 2021.

## 🛠️ Étapes réalisées

### 1. Exploration et compréhension des données
- Analyse des différentes tables : Call Data, Employees, Call Type et Call Charges.
- Identification des variables pertinentes et compréhension de leur signification métier.
- Vérification de la cohérence des données et recherche d'anomalies, de valeurs aberrantes et d'éventuelles erreurs.

### 2. Transformation et préparation des données
Réalisation des transformations dans Power Query :

- Suppression de la colonne `Call Abandoned`, conformément aux consignes de l'étude.
- Création de la colonne conditionnelle `SLA Compliance` :
  - `Within SLA` : temps d'attente inférieur à 35 secondes.
  - `Outside SLA` : temps d'attente supérieur ou égal à 35 secondes.
- Nettoyage et harmonisation des données.
- Préparation des dimensions temporelles et organisation des données pour l'analyse.

### 3. Modélisation des données
- Construction d'un modèle relationnel dans Power BI.
- Organisation des tables de faits et de dimensions.
- Mise en place des relations entre les appels, les employés, les types d'appels et les tarifs.
- Prise en compte de la correspondance entre le type d'appel, l'année et le tarif applicable afin de garantir la fiabilité du calcul des revenus.

### 4. Création des indicateurs et visualisations
Développement d'indicateurs et de mesures DAX pour analyser les performances opérationnelles et financières.

Conception de trois pages analytiques :

**Page 1 – Vue globale du service client**
![Dashboard](images/dashboard.png)
- Nombre total d'appels.
- Répartition des appels selon leur conformité SLA.
- Taux de respect des SLA.
- Temps d'attente moyen.
- Durée moyenne des appels.
- Comparaison des performances par secteur et bureau.

**Page 2 – Analyse des revenus**
- Évolution des revenus dans le temps.
- Comparaison des revenus d'une année à l'autre.
- Analyse des revenus par type d'appel.
- Répartition des revenus par bureau et secteur.
- Identification des principaux contributeurs au chiffre d'affaires.

**Page 3 – Performance des managers et employés**
- Analyse des performances individuelles.
- Comparaison des résultats entre managers et équipes.
- Analyse des temps d'attente par employé.
- Identification des écarts de performance.
- Évaluation de la qualité de service par équipe.

## 💡 Quelques insights clés

Le tableau de bord permet notamment d'explorer les problématiques suivantes :

- **Qualité de service :** quelle proportion des appels est traitée dans le délai cible de 35 secondes ?
- **Performance opérationnelle :** quels bureaux et quelles équipes présentent les meilleurs niveaux de service ?
- **Rentabilité :** quels types d'appels génèrent le plus de revenus ?
- **Évolution temporelle :** comment les revenus et les volumes d'appels évoluent-ils d'une année à l'autre ?
- **Performance managériale :** quels managers et quelles équipes présentent les meilleurs résultats ?
- **Efficacité individuelle :** quels employés affichent des temps d'attente particulièrement élevés ?

Ces analyses permettent de passer d'une simple observation des volumes d'appels à une compréhension plus globale de la performance du centre de contacts.

## 🚀 Recommandations métier

À partir des indicateurs observés, plusieurs axes d'amélioration peuvent être envisagés :

1. **Améliorer le respect des SLA :** identifier les équipes et les périodes présentant les taux de non-conformité les plus élevés afin de mettre en place des actions correctives.
2. **Optimiser la répartition des ressources :** adapter les effectifs aux périodes de forte activité pour limiter les temps d'attente.
3. **Renforcer l'accompagnement des équipes :** analyser les écarts de performance entre employés afin de cibler les besoins en formation et en coaching.
4. **Piloter la rentabilité :** suivre les revenus par type d'appel et par bureau pour identifier les principaux leviers de croissance.
5. **Améliorer le pilotage managérial :** mettre en place un suivi régulier des KPI par manager et par équipe.

## 🧰 Outils et technologies

| Outil | Utilisation |
|---|---|
| Microsoft Power BI | Analyse et visualisation des données |
| Power Query | Nettoyage et transformation des données |
| DAX | Création des mesures et indicateurs |
| Git | Gestion des versions du projet |
| GitHub | Hébergement et suivi des évolutions |

## 📁 Structure du projet

```text
Call-Center-Analytics/
│
├── Call-Center-Analytics.pbip
│
├── Call-Center-Analytics.Report/
│
├── Call-Center-Analytics.SemanticModel/
│
├── Data/
│
├── Documentation/
│
├── Images/
│
├── README.md
│
└── .gitignore
```

*La structure exacte peut varier selon l'organisation du projet PBIP.*

## 📈 Résultat attendu

Un rapport Power BI interactif permettant à la direction régionale de disposer d'une vision synthétique et détaillée de la performance du centre d'appels, de suivre les principaux indicateurs opérationnels et financiers et d'orienter ses décisions stratégiques.

## 👤 Auteur

**Maureen Nouno**

Projet réalisé dans le cadre d'une étude de cas pour illustrer l'utilisation de Power BI pour transformer des données opérationnelles en outils d'aide à la décision
