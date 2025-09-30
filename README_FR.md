# 🧘 Guide de Respiration Personnalisé

> **Concept Central**: Personnalisez votre rythme de respiration profonde

[![中文](https://img.shields.io/badge/语言-中文-red.svg)](README.md)
[![English](https://img.shields.io/badge/Language-English-blue.svg)](README_EN.md)
[![日本語](https://img.shields.io/badge/言語-日本語-green.svg)](README_JP.md)
[![한국어](https://img.shields.io/badge/언어-한국어-yellow.svg)](README_KR.md)
[![Français](https://img.shields.io/badge/Langue-Français-purple.svg)](README_FR.md)

## 🌟 Contexte du Projet

La plupart des applications de guidage respiratoire sur le marché utilisent des paramètres temporels fixes (par exemple, 4 secondes d'inspiration uniforme, 6 secondes d'expiration). Cette approche "taille unique" ignore les énormes différences individuelles en capacité pulmonaire, profondeur respiratoire et confort chez les utilisateurs.

Le **Guide de Respiration Personnalisé** est né pour résoudre ce problème. Il fournit un processus scientifique de test du temps respiratoire qui permet aux utilisateurs de calculer des temps d'**"inspiration profonde" et "expiration longue"** personnalisés basés sur leurs limites physiologiques, et de les appliquer aux méthodes respiratoires classiques, obtenant ainsi des expériences de relaxation et de concentration plus scientifiques et efficaces.

## ✨ Points Forts du Projet

### 🎯 Innovation Centrale
- **Test Unique de Temps Respiratoire Personnalisé**: À travers deux tours de tests guidés, mesurer précisément le temps réel que les utilisateurs passent dans les phases d'"inspiration profonde unique", "double inspiration" et "expiration longue", générant des paramètres respiratoires exclusifs à vous

### 🚀 Fonctionnalités Principales
- **Guidage Respiratoire Multi-modes**: Quatre modes respiratoires classiques scientifiquement validés intégrés
- **Personnalisation des Paramètres et Gestion des Données**: Support pour l'édition manuelle et l'import/export des données de test
- **Interface Amicale et Belle**: Interface simple et douce construite avec Tailwind CSS

### 🧘‍♀️ Modes Respiratoires
1. **Soupir Physiologique** (Physiological Sigh) - Soulagement rapide du stress et de l'anxiété
2. **Respiration en Boîte** (Box Breathing) - Calme rapide et amélioration de la concentration
3. **Respiration 4-7-8** - Relaxation profonde et aide au sommeil
4. **Respiration de Résonance** (Resonance Breathing) - Stabilité émotionnelle, amélioration de la variabilité du rythme cardiaque (HRV)

## 🛠️ Détails des Modules

### 1. Test de Temps Respiratoire (breath-test.html)
C'est l'innovation centrale de l'application, conçue pour remplacer les paramètres universels et obtenir votre rythme respiratoire exclusif.

| Tour de Test | Objectif | Processus de Test | Application du Résultat |
|--------------|----------|-------------------|------------------------|
| **Tour 1** | Mesurer le temps de respiration profonde unique | Inspiration profonde par le nez (essayer de remplir les poumons) + expiration naturelle par la bouche (pas besoin de vider complètement), répéter 4 fois | Obtenir les temps moyens d'inspiration et d'expiration de base |
| **Tour 2** | Mesurer le temps de double inspiration profonde | Double inspiration (d'abord une inspiration profonde, puis une inspiration supplémentaire pour remplir les poumons) + expiration longue, répéter 4 fois | Obtenir les temps de double inspiration pour le soupir physiologique et le temps d'expiration longue correspondant |

> 💡 **Après le test**, le système calculera les moyennes et appliquera ces paramètres personnalisés aux modes pertinents de la page de guidage respiratoire.

### 2. Page d'Accueil du Guidage Respiratoire (index.html)
La page d'accueil fournit un cercle de guidage visuel et un minuteur, permettant aux utilisateurs de choisir différents modes respiratoires pour la pratique.

| Mode Respiratoire | Rythme par Défaut (Exemple) | Application Personnalisée |
|-------------------|----------------------------|---------------------------|
| **Soupir Physiologique** (sigh) | Inspiration 0.8s → Ré-inspiration 0.8s → Expiration 3.5s | Remplacer les temps d'inspiration/expiration par défaut par vos temps personnalisés mesurés dans le test du Tour 2 |
| **Respiration en Boîte** (box) | Inspiration 4s → Rétention 4s → Expiration 4s → Rétention 4s | Le rythme reste inchangé, mais les utilisateurs peuvent remplacer les phases d'inspiration/expiration par des paramètres personnalisés ou testés via les paramètres |
| **Respiration de Résonance** (resonance) | Inspiration 5.5s → Expiration 5.5s | Le rythme reste inchangé, mais les utilisateurs peuvent remplacer les phases d'inspiration/expiration par des paramètres personnalisés ou testés via les paramètres |

> ✨ **Notification de Personnalisation**: Lorsque les modes appliquent vos données personnalisées, la page affichera la notification **"Ajustement personnalisé basé sur vos données de test"**.

## ⚙️ Stack Technologique

Il s'agit d'une application frontend pure qui ne nécessite aucun service backend et est facile à déployer et exécuter.

- **Langages Centraux**: HTML5, JavaScript
- **Framework de Style**: Tailwind CSS (via CDN)
- **Bibliothèque d'Icônes**: Font Awesome (via CDN)

## 🚀 Comment Exécuter

Ce projet peut s'exécuter directement dans un navigateur sans configuration d'installation complexe.

### 📥 Étapes d'Installation
1. Télécharger ou cloner tous les fichiers du projet
2. Trouver les fichiers `index.html` et `breath-test.html` dans votre système de fichiers local
3. Ouvrir le fichier `index.html` avec n'importe quel navigateur moderne (Chrome, Edge, Safari, Firefox)

### 🧘‍♀️ Étapes de Pratique

1. **Commencer le Test**
   - Ouvrir `index.html`
   - Cliquer sur les liens de navigation ou boutons pour entrer dans la page **Test de Temps Respiratoire** (`breath-test.html`)

2. **Terminer le Test**
   - Cliquer sur le bouton "Commencer le Test"
   - Suivre les instructions popup pour compléter les mesures de temps respiratoire du Tour 1 et Tour 2
   - Après le test, exporter les données ou enregistrer les moyennes

3. **Appliquer les Paramètres Personnalisés**
   - Retourner à la page d'accueil (`index.html`), cliquer sur le bouton "Paramètres" en haut à droite
   - Importer les résultats de test ou les saisir manuellement dans la modal **Paramètres de Respiration Personnalisés**
   - Sélectionner votre mode respiratoire souhaité et appliquer les paramètres personnalisés

4. **Commencer la Pratique**
   - Choisir le mode respiratoire, cliquer sur le bouton "Commencer"
   - Suivre le guidage visuel pour pratiquer avec votre rythme respiratoire exclusif

---

**Retrouvez la paix intérieure par des méthodes scientifiques** 🌸

