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

Ce projet est documenté sous forme de journal de bord technique pour permettre la reproductibilité.

### Phase 1 : L'Électrocardiogramme (ECG) du Neurone ✅
Avant de connecter le cerveau au robot, nous avons validé le modèle biologique en simulation pure avec le framework **Nengo**. Nous avons stimulé un neurone LIF avec un courant constant et enregistré son activité.

![ECG Neurone LIF](ecg_neurone_lif.png)
*Figure 1 : Électrocardiogramme (ECG) du neurone artificiel. La ligne bleue montre le potentiel de membrane qui monte jusqu'au seuil (ligne rouge pointillée). À chaque seuil atteint, le neurone émet un Spike (traits noirs en bas) et se réinitialise.*

### Phase 2 : Le Système Nerveux (En cours 🚧)
*   **Objectif** : Interconnecter 15 neurones pour former le système nerveux complet.
*   **Architecture** : 5 Neurones Sensoriels (Encodage LiDAR) ➡️ 8 Interneurones (Traitement) ➡️ 2 Motoneurones (Commande des roues).
*   **Mécanisme** : Encodage par fréquence (plus l'obstacle est proche, plus le neurone sensoriel "crie" vite).

### Phase 3 : La Greffe sur ROS 2 (À venir 🔜)
*   Création du nœud `bio_brain_controller.py`.
*   Traduction des topics ROS (`/scan`) en courants électriques pour le SNN.
*   Traduction des spikes de sortie en commandes de vitesse (`/cmd_vel`).

### Phase 4 : Éveil dans Gazebo et Mission SAR (À venir 🔜)
*   Observation du comportement émergent (exploration, suivi de mur).
*   Connexion avec le module de vision (OpenCV) pour déclencher un "réflexe de prédation" lors de la détection d'une victime.

## ️ Stack Technique

- **Langage** : Python 3
- **Simulation SNN** : Nengo (Framework de neurosciences computationnelles)
- **Visualisation** : Matplotlib
- **Middleware Robotique** : ROS 2 (Humble)
- **Simulation 3D** : Gazebo
- **Hardware cible** : TurtleBot3 Waffle Pi

## 📂 Structure du Projet

```text
bio-inspired-snn-rover/
├── brain/
│   ├── lif_neuron.py          # Modèle du neurone unitaire
│   ├── snn_network.py         # Architecture du réseau complet (15 neurones)
│   └── encoders_decoders.py   # Traduction Capteurs <-> Spikes
├── ros2_integration/
│   └── bio_brain_controller.py # Nœud ROS 2 (À venir)
├── tests/
│   ── test_lif_neuron.py     # Script de validation de la Phase 1
└── README.md
```

## 📄 Licence

Distribué sous licence MIT. Voir `LICENSE` pour plus d'informations.

## 👨‍💻 Auteur

**Kalil** - *Projet de recherche en neuro-robotique réalisé en 2026.*
```

---

### ✅ ÉTAPE 4 : Sauvegarder
Descends tout en bas et clique sur le bouton vert **"Commit changes"**.

### Pourquoi ce README est parfait pour ce nouveau projet ?
1. **Il est autonome** : Il ne fait pas référence à l'ancien projet, il se suffit à lui-même.
2. **Il est orienté "Recherche"** : Le ton est plus scientifique, parfait pour attirer l'attention sur l'aspect innovant (SNN).
3. **Il montre la progression** : La section "Devlog" avec les émojis (✅, 🚧, 🔜) montre que le projet est vivant et que tu as une vision à long terme.

Dis-moi quand c'est en ligne ! Une fois ce nouveau dépôt bien installé, on pourra retourner dans notre terminal pour attaquer la **Phase 2 : Le Réseau de 15 Neurones** ! 🧠⚡
