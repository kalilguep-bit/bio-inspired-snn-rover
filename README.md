```markdown
#  Bio-Rover: Spiking Neural Network for Autonomous Navigation

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://www.python.org/)
[![Nengo](https://img.shields.io/badge/Framework-Nengo-orange)](https://www.nengo.ai/)
[![ROS 2](https://img.shields.io/badge/ROS_2-Humble-blue)](https://docs.ros.org/en/humble/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

> **Projet de Neuro-Robotique** : Développement d'un système de navigation autonome bio-inspiré pour un robot de recherche et de sauvetage (SAR). Ce projet remplace les algorithmes classiques par des **Réseaux de Neurones à Impulsions (SNN - Spiking Neural Networks)** pour imiter le comportement réactif et économe en énergie des insectes.

## 🎯 Contexte et Motivation

Les robots autonomes classiques (utilisant Nav2, A*, ou des réseaux de neurones profonds) sont performants mais rigides et gourmands en calcul. Dans un environnement de catastrophe (décombres, maison effondrée), la réactivité et la robustesse sont cruciales.

Ce projet explore une alternative bio-inspirée : **injecter un "cerveau d'insecte" simplifié dans un robot**. En utilisant des Spiking Neural Networks (SNN), le robot ne traite pas des données en continu, mais réagit à des impulsions électriques (spikes), exactement comme un organisme vivant.

## 🧬 Théorie : Le Neurone LIF (Leaky Integrate-and-Fire)

Au cœur de ce projet se trouve le modèle de neurone **LIF**. Pour vulgariser son fonctionnement, nous utilisons l'analogie du "seau percé" :

1. **Integrate (Intégration)** : Le neurone reçoit du courant (l'eau monte dans le seau).
2. **Leaky (Fuite)** : Le neurone perd naturellement de l'énergie s'il n'est pas stimulé (le seau fuit).
3. **Fire (Décharge)** : Quand le potentiel atteint un seuil critique, le neurone émet une impulsion (**Spike**) et se réinitialise.
4. **Refractory (Réfraction)** : Une brève période de repos où le neurone est insensible aux nouvelles stimulations.

## 🚀 État d'Avancement (Devlog)
```markdown
## 🚀 Journal de Bord Technique (Devlog)

Ce projet est documenté sous forme de tutoriel technique pour permettre à quiconque de reproduire les étapes.

### Phase 1 : L'Électrocardiogramme (ECG) du Neurone ✅

Avant de connecter un cerveau complet au robot, nous devons valider que notre modèle de neurone biologique fonctionne correctement en simulation pure.

#### 1. Installation de l'environnement
Pour simuler des réseaux de neurones à impulsions (SNN), nous utilisons **Nengo**, le framework de référence en neurosciences computationnelles. Pour visualiser l'activité électrique, nous utilisons **Matplotlib**.

```bash
# Création d'un environnement virtuel isolé (bonne pratique)
python -m venv venv
.\venv\Scripts\activate

# Installation des librairies
pip install nengo matplotlib
```
*Pourquoi ? Nengo gère les mathématiques complexes des neurones LIF (Leaky Integrate-and-Fire) en arrière-plan, tandis que Matplotlib nous permet de "voir" l'activité du cerveau sous forme de graphique.*

#### 2. Le Script de Validation
Nous avons créé un script `test_lif_neuron.py` qui initialise un seul neurone LIF et lui envoie un courant électrique constant (1.5) pendant 1 seconde. Le script enregistre le voltage interne du neurone et les moments précis où il émet des impulsions (spikes).

#### 3. Résultat et Analyse (L'ECG)
![ECG Neurone LIF](ecg_neurone_lif.png)

**Explication du graphique :**
*   **Ligne bleue (Potentiel de membrane)** : Le "seau" du neurone se remplit d'électricité.
*   **Ligne rouge pointillée (Seuil)** : Le bord du seau (valeur 1.0).
*   **Traits noirs en bas (Spikes)** : À chaque fois que la ligne bleue touche la ligne rouge, le neurone "décharge" (Fire) une impulsion électrique, et le voltage retombe instantanément à 0.
*   **Le petit temps plat en bas** : La période réfractaire. Le neurone est "fatigué" et ne peut pas recevoir de nouveau courant pendant quelques millisecondes.

✅ **Validation de la Phase 1 :** Le modèle biologique réagit exactement comme un vrai neurone. Nous pouvons maintenant passer à l'étape suivante.

---

### Phase 2 : Le Système Nerveux (En cours 🚧)
*   **Objectif** : Interconnecter 15 neurones pour former le système nerveux complet.
*   **Architecture** : 5 Neurones Sensoriels (Encodage LiDAR) ➡️ 8 Interneurones (Traitement) ➡️ 2 Motoneurones (Commande des roues).
*   **Mécanisme** : Encodage par fréquence (plus l'obstacle est proche, plus le neurone sensoriel envoie de spikes).
*(Cette section sera détaillée avec les commandes d'installation et les graphiques une fois la phase terminée...)*

### Phase 3 : La Greffe sur ROS 2 (À venir 🔜)
*   Création du nœud `bio_brain_controller.py`.
*   Traduction des topics ROS (`/scan`) en courants électriques pour le SNN.
*(Détails à suivre...)*

### Phase 4 : Éveil dans Gazebo et Mission SAR (À venir 🔜)
*   Observation du comportement émergent (exploration, suivi de mur).
*   Connexion avec le module de vision (OpenCV) pour déclencher un "réflexe de prédation" lors de la détection d'une victime.
*(Détails à suivre...)*
```

---
