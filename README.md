https://github.com/user-attachments/assets/d08cb2a2-4a5a-48fc-9122-8e6e5a97cdd3

# Lab 21 — Capteurs Embarqués Android

> **Cours :** Programmation Mobile — Android avec Java

---

## Objectif général

Développer progressivement une application Android permettant d'exploiter les capteurs embarqués d'un smartphone : afficher les capteurs disponibles, lire leurs caractéristiques techniques, visualiser les mesures sous forme de graphes et exploiter les capteurs de mouvement pour une reconnaissance simple d'activité.

---

## Compétences visées

- Comprendre le rôle de `SensorManager` dans Android
- Lister les capteurs disponibles sur un dispositif
- Lire les propriétés techniques d'un capteur
- Exploiter `SensorEventListener` pour recevoir des mesures en temps réel
- Afficher l'évolution d'un capteur sous forme de graphe
- Utiliser l'accéléromètre, le gyroscope, le magnétomètre, le capteur de proximité et le compteur de pas
- Mettre en place une logique simple de reconnaissance d'activité

---

## Structure du projet

```
app/src/main/java/nom/package/application/
│
├── MainActivity.java
├── fragments/
│   ├── SensorsListFragment.java
│   ├── SensorGraphFragment.java
│   ├── MotionSensorFragment.java
│   ├── StepCounterFragment.java
│   ├── CompassFragment.java
│   └── ActivityRecognitionFragment.java
│
├── utils/
│   └── SensorFormatter.java
│
└── views/
    └── LineChartView.java
```

| Package | Rôle |
|---|---|
| `fragments/` | Écrans de l'application (un par capteur) |
| `utils/` | Classes utilitaires (formatage, calculs) |
| `views/` | Composants graphiques personnalisés |

---

## Prérequis

- Android Studio installé
- SDK Android ≥ API 21
- Émulateur Android ou téléphone physique
- Projet de base `Sensor` téléchargé et ouvert dans Android Studio

---

## Lancer l'application

1. Ouvrir le projet dans **Android Studio**
2. Connecter un appareil ou lancer un **émulateur Android**
3. Cliquer sur **Run ▶**
4. Naviguer via le menu latéral pour accéder aux différents capteurs

> **Note émulateur :** L'émulateur Android propose un panneau de capteurs virtuels permettant de simuler l'accéléromètre, le magnétomètre, la température ambiante, la proximité, la lumière, etc.

---

## Parties du lab

### Partie 1 — Préparation du projet

Création des packages `fragments`, `utils` et `views` pour organiser le code de façon professionnelle.

### Partie 2 — Liste des capteurs disponibles

Affichage de tous les capteurs du dispositif avec leurs caractéristiques techniques :

| Propriété | Méthode Android |
|---|---|
| Nom | `getName()` |
| Fabricant | `getVendor()` |
| Version | `getVersion()` |
| Type textuel | `getStringType()` |
| Int Type | `getType()` |
| Résolution | `getResolution()` |
| Consommation | `getPower()` en mA |
| Plage max | `getMaximumRange()` |
| Délai min | `getMinDelay()` en µs |

### Partie 3 — Composant graphique `LineChartView`

Vue personnalisée (sans bibliothèque externe) qui trace une courbe en temps réel à partir des valeurs du capteur. Utilise `Canvas` et `Path` pour dessiner les axes et la courbe.

### Partie 4 — Température, Humidité, Proximité, Champ magnétique

Fragment réutilisable `SensorGraphFragment` capable de lire n'importe quel capteur simple et d'afficher ses valeurs dans le graphe.

| Menu | Capteur | Mode |
|---|---|---|
| Température | `TYPE_AMBIENT_TEMPERATURE` | `FIRST_VALUE` |
| Humidité | `TYPE_RELATIVE_HUMIDITY` | `FIRST_VALUE` |
| Proximité | `TYPE_PROXIMITY` | `FIRST_VALUE` |
| Champ magnétique | `TYPE_MAGNETIC_FIELD` | `MAGNITUDE` |

> Pour le champ magnétique, la **norme** est calculée : `sqrt(x² + y² + z²)`

Si un capteur est absent du dispositif, une **simulation** est activée automatiquement.

### Partie 5 — Accéléromètre, Gravité et Gyroscope

Fragment `MotionSensorFragment` qui lit les capteurs à trois axes (x, y, z) et trace la norme du vecteur résultant.

| Menu | Capteur | Unité |
|---|---|---|
| Accéléromètre | `TYPE_ACCELEROMETER` | m/s² (inclut la gravité) |
| Gravité | `TYPE_GRAVITY` | m/s² (composante gravitationnelle uniquement) |
| Gyroscope | `TYPE_GYROSCOPE` | rad/s |

**Résultat attendu :**
- Téléphone posé à plat → accéléromètre affiche ≈ 9,81 m/s²
- Téléphone incliné → les axes x, y, z varient
- Gyroscope → détecte la rotation en radians par seconde

---

## Comportement en cas de capteur absent

Lorsqu'un capteur n'est pas disponible sur le dispositif ou l'émulateur :
- Un message **"Capteur indisponible. Simulation activée."** s'affiche
- Une simulation mathématique prend le relais (sinusoïde, alternance, etc.)
- Le graphe continue de s'animer normalement

---

## Points techniques importants

- `SensorManager.registerListener()` doit être appelé dans `onResume()`
- `SensorManager.unregisterListener()` doit être appelé dans `onPause()` pour économiser la batterie
- `SensorEventListener` reçoit les événements via `onSensorChanged()` et `onAccuracyChanged()`
- `invalidate()` demande à Android de redessiner une vue personnalisée

---

## Auteur

Lab réalisé dans le cadre du cours **Programmation Mobile : Android avec Java**.


