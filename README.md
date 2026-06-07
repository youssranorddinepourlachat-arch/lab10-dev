# NavigationDrawer Demo 📱

Application Android moderne démontrant l’utilisation d’un Navigation Drawer (menu latéral) pour passer facilement d’un fragment à un autre, avec une interface réactive et soignée.

Analyste : Youssra Norddine

# 🚀 Fonctionnalités

## 📂 Navigation Drawer (Menu latéral)

Permet de naviguer entre :

- Fragment 1 : écran d’accueil simple
- Fragment 2 : second écran avec mise en page épurée
- Fragment List : liste dynamique affichant des éléments numérotés (Item 1, Item 2, etc.)

## 🎨 Barre d’outils personnalisée

- Titre de l’application défini dans la Toolbar
- Icône de menu « hamburger » pour ouvrir le drawer

## ➕ Floating Action Button (FAB)

- Bouton d’action flottant affichant une Snackbar

## 🔄 Gestion des fragments

- Navigation fluide via supportFragmentManager
- Pas de rechargement complet de l’activité

## 🌈 Thème personnalisé

- Palette de couleurs basée sur un bleu profond (#3F51B5)

# 🛠 Technologies utilisées

- Langage : Kotlin 2.0.21
- Build System : Gradle KTS (Kotlin Script)
- Android Gradle Plugin (AGP) : 9.0.1

## 🧩 Architecture

- Fragments
- View Binding

## 📦 Composants UI

- DrawerLayout
- NavigationView
- CoordinatorLayout
- FloatingActionButton
- ListFragment
- Material Design 3

# 📁 Structure du projet

app/src/main/java/com/example/navigationdrawerdemo/
├── MainActivity.kt      # Activité principale gérant le Drawer et la navigation
├── BlankFragment.kt     # Fragment d’accueil
├── BlankFragment2.kt    # Second fragment de démonstration
├── FragmentList.kt      # Fragment affichant une liste dynamique
└── ui/                  # Composants UI additionnels

app/src/main/res/
├── layout/              # Fichiers XML des interfaces
├── menu/                # Menus du Navigation Drawer et de la Toolbar
└── values/              # Couleurs, thèmes et chaînes de caractères

⚙️ Configuration requise

- Android Studio : Jellyfish ou version plus récente
- SDK minimum : API 24 (Android 7.0)
- SDK cible : API 36

🛠 Installation

1. Clonez le dépôt ou téléchargez les fichiers du projet.
2. Ouvrez le projet dans Android Studio.
3. Patientez pendant la synchronisation Gradle.
4. Branchez un appareil Android ou lancez un émulateur.
5. Cliquez sur Run 'app' pour lancer l’application.

📱 Aperçu

Cette application est un bon exemple pour découvrir :

- la navigation avec un Navigation Drawer,
- la gestion de fragments,
- l’utilisation des composants Material Design,
- la création d’interfaces Android modernes en Kotlin.


<img width="413" height="820" alt="Screenshot 2026-05-08 180739" src="https://github.com/user-attachments/assets/53fc00bd-7723-4e2d-8190-f157add96d26" />

<img width="368" height="823" alt="Screenshot 2026-05-08 182151" src="https://github.com/user-attachments/assets/bc6df29a-bd6d-4c3a-abf7-91c95e7da9fb" />

<img width="444" height="934" alt="Screenshot 2026-05-08 182938" src="https://github.com/user-attachments/assets/c9ceb8e0-0f4a-4286-a049-a84018e018f2" />








