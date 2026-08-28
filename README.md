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

### Phase 2 : Le Système Nerveux (Modèle Central Complex) ✅

Maintenant que le neurone unitaire est validé, nous devons interconnecter 15 neurones pour former un système nerveux capable de prendre une décision. Nous avons implémenté un modèle simplifié du **Complexe Central (Central Complex)**, le circuit de navigation utilisé par les insectes.

#### 1. Le Concept : Le Circuit "Push-Pull"
Pour éviter un obstacle, le cerveau de l'insecte utilise un réflexe d'inhibition/excitation croisée (décrit dans la littérature scientifique, ex: *Webb, 2004*) :
*   Si un obstacle est détecté à **gauche**, le circuit **inhibe** (freine) le moteur gauche et **excite** (accélère) le moteur droit.
*   Résultat : Le robot tourne à droite pour éviter le mur, sans avoir besoin de calculer une carte complexe.

#### 2. Le Script de Validation
Nous avons créé `central_complex_model.py`. Ce script ne se contente pas de connecter des neurones au hasard. Il injecte une matrice de poids synaptiques (`W_sensory_to_hidden` et `W_hidden_to_motor`) spécifiquement calibrée pour reproduire ce réflexe biologique.
*   **Entrée** : 5 neurones sensoriels (simulant un LiDAR à 5 zones).
*   **Traitement** : 8 interneurones (le cerveau qui traite l'information).
*   **Sortie** : 2 motoneurones (contrôle des roues gauche et droite).

#### 3. Résultat et Analyse (Le Raster Plot)
![Raster Plot Central Complex](raster_plot_central_complex.png)
*Figure 2 : Raster Plot montrant la propagation de l'information. À t=0.4s (ligne rouge), un obstacle apparaît à gauche.*

**Explication du graphique :**
*   **Sensoriels (Haut)** : Le neurone N0 (Extrême Gauche) se met à spiker frénétiquement dès l'apparition de l'obstacle.
*   **Interneurones (Milieu)** : L'information traverse le réseau. Les neurones d'inhibition (N0) et d'excitation (N4) s'activent en cascade.
*   **Motoneurones (Bas)** : C'est la décision finale. Le moteur gauche (N13) est inhibé (presque aucun spike = freinage), tandis que le moteur droit (N14) est fortement excité (beaucoup de spikes = accélération). 

✅ **Validation de la Phase 2 :** Le cerveau bio-inspiré prend la bonne décision motrice face à un stimulus sensoriel. Nous pouvons maintenant passer à l'étape suivante : connecter ce cerveau au robot réel via ROS 2.
### Phase 3 : La Greffe sur ROS 2 (À venir 🔜)
*   Création du nœud `bio_brain_controller.py`.
*   Traduction des topics ROS (`/scan`) en courants électriques pour le SNN.
*(Détails à suivre...)*
### Phase 3 : La Greffe sur ROS 2 et Navigation en Temps Réel ✅

Le cerveau SNN a été intégré avec succès au middleware robotique ROS 2, permettant une boucle de perception-décision-action en temps réel.

#### 1. Architecture du Pont Neuronal (Neural Bridge)
Le nœud ROS 2 `bio_brain_controller.py` assure la traduction bidirectionnelle entre le monde physique et le cerveau numérique :
*   **Encodage Sensoriel** : Les données brutes du LiDAR (`/scan`) sont divisées en 5 zones. La distance la plus proche dans chaque zone est convertie en un courant d'entrée (0.0 à 3.0) injecté dans les neurones sensoriels.
*   **Traitement Central** : Le réseau "Central Complex" (15 neurones) traite ces signaux via des connexions excitatrices et inhibitrices (circuit Push-Pull).
*   **Décodage Moteur** : L'activité de population des neurones moteurs est décodée en une valeur continue (lissée) et mappée vers les commandes de vitesse linéaire et angulaire (`/cmd_vel`).

#### 2. Défis Techniques Surmontés
*   **Latence et Temps Réel** : Le simulateur Nengo exécute 50 pas de temps (50ms) à chaque boucle de contrôle ROS (100ms) pour garantir que les neurones LIF aient le temps de charger leur potentiel et de générer des spikes réalistes.
*   **Stabilité du Signal** : L'utilisation d'un décodage de population sur un ensemble de neurones moteurs (plutôt que le comptage brut de spikes) élimine les tremblements et assure des mouvements fluides.
*   **Sécurité Hardware** : Implémentation de zones mortes (dead zones) et de limites de vitesse (clamping) pour respecter les contraintes physiques du TurtleBot3 (max 0.22 m/s).

#### 3. Démonstration en Simulation
Voici le robot en action dans l'environnement Gazebo. On peut observer le comportement d'exploration et le réflexe d'évitement d'obstacles déclenché par le SNN.

![Navigation SNN dans Gazebo](gazebo_snn_navigation.png)
*Figure 3 : Le robot TurtleBot3 naviguant dans l'environnement simulé.*

<video width="100%" controls>
  <source src="demo_navigation_snn.mp4" type="video/mp4">
  Votre navigateur ne supporte pas la balise vidéo.
</video>
*Vidéo 1 : Démonstration du réflexe d'évitement bio-inspiré en temps réel.*

✅ **Validation de la Phase 3 :** Le système nerveux artificiel contrôle avec succès la locomotion du robot de manière autonome et réactive.
```

---
