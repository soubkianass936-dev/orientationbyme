# 🧠 Test de Personnalité Professionnelle

Un site web professionnel et structuré pour aider les étudiants à découvrir leur carrière idéale grâce à un test de personnalité scientifique.

## 🎯 Objectif

Créer un outil d'orientation professionnelle qui permet aux étudiants de :
- Découvrir leur profil de personnalité
- Obtenir des recommandations de postes adaptées
- Comprendre leurs forces et axes de développement
- Exporter leurs résultats

## 📁 Structure du Projet

```
projet-persoo/
├── index.html              # Page d'accueil
├── test.html               # Page du test (40 questions)
├── resultats.html          # Page des résultats
├── styles/
│   └── style.css          # Styles CSS principaux
├── scripts/
│   ├── main.js            # Logique globale et navigation
│   ├── test.js            # Gestion du test de personnalité
│   └── results.js         # Affichage des résultats
├── assets/                # Images, logos, icônes (à venir)
└── README.md              # Documentation
```

## 🚀 Fonctionnalités

### 📄 Page d'Accueil (`index.html`)
- **Titre** : "Test de Personnalité Professionnelle"
- **Description** : Objectif et public visé (étudiants)
- **Bouton principal** : "Passer le test" → redirection vers `test.html`
- **Design** : Professionnel (blanc, vert, gris)
- **Statistiques** : 15 minutes, 100% gratuit, 5 dimensions

### 🧪 Page du Test (`test.html`)
- **40 questions** avec 4 options de réponse chacune
- **Navigation** : Questions une par une avec "Suivant" et "Précédent"
- **Barre de progression** : "Question X sur 40"
- **Sauvegarde** : LocalStorage automatique
- **Validation** : Impossible de continuer sans répondre
- **Écran de chargement** : 3 secondes avant les résultats
- **Redirection** : Vers `resultats.html` après analyse

### 📊 Page des Résultats (`resultats.html`)
- **Profil de personnalité** : "Tu es plutôt créatif/leader/analytique/communicateur"
- **Graphique** : 5 dimensions de personnalité avec scores
- **Recommandations** : Top 5 postes avec scores de compatibilité
- **Analyse** : Forces et axes de développement
- **Actions** : Export PDF, refaire le test, retour accueil

## 🎨 Design System

### Couleurs
- **Primaire** : `#2ecc71` (vert)
- **Secondaire** : `#34495e` (gris foncé)
- **Accent** : `#3498db` (bleu)
- **Background** : `#ffffff` (blanc)
- **Background Alt** : `#f4f4f4` (gris clair)

### Typographie
- **Titres** : Poppins (400, 500, 600, 700)
- **Contenu** : Inter (300, 400, 500, 600, 700)

### Composants
- **Boutons** : Primary (vert), Secondary (blanc)
- **Cartes** : Ombres subtiles, bordures arrondies
- **Navigation** : Navbar fixe avec logo
- **Formulaires** : Questions avec options radio

## 🧠 Modèle de Personnalité

### Dimensions Big Five
1. **Ouverture à l'Expérience** - Curiosité, créativité, ouverture aux nouvelles idées
2. **Conscienciosité** - Organisation, discipline, sens du devoir
3. **Extraversion** - Sociabilité, énergie, recherche de stimulation
4. **Agréabilité** - Coopération, confiance, empathie
5. **Stabilité Émotionnelle** - Calme, résistance au stress

### Types de Personnalité
- **Créatif** : Ouverture + Extraversion élevées
- **Leader** : Extraversion + Conscienciosité élevées
- **Analytique** : Conscienciosité + Ouverture élevées
- **Communicateur** : Agréabilité + Extraversion élevées
- **Équilibré** : Profil équilibré sur toutes les dimensions

## 💼 Base de Données des Postes

### Postes Disponibles
- Directeur Général
- Manager d'Équipe
- Analyste de Données
- Développeur Logiciel
- Designer UX/UI
- Responsable Marketing
- Commercial
- Consultant
- Chef de Projet
- Chercheur

### Algorithme de Matching
Chaque poste est associé à un profil de personnalité idéal avec des poids pour chaque dimension. L'algorithme calcule la compatibilité en fonction des scores de l'utilisateur.

## 🔧 Architecture Technique

### Frontend
- **HTML5** sémantique et accessible
- **CSS3** moderne avec Grid, Flexbox et Custom Properties
- **JavaScript ES6** vanilla avec architecture modulaire
- **LocalStorage** pour la persistance des données

### Structure Modulaire
- **main.js** : Navigation, utilitaires, gestion globale
- **test.js** : Logique du test, validation, sauvegarde
- **results.js** : Affichage des résultats, export, recommandations

### Performance
- **Lighthouse** : Score > 90
- **Responsive** : Mobile-first design
- **Accessibilité** : WCAG AA
- **Animations** : CSS transforms pour les performances

## 🚀 Utilisation

### Installation
1. Cloner ou télécharger les fichiers
2. Ouvrir `index.html` dans un navigateur web
3. Aucune installation supplémentaire requise

### Navigation
1. **Page d'accueil** : Cliquer sur "Passer le test"
2. **Page de test** : Répondre aux 40 questions
3. **Page de résultats** : Consulter le profil et les recommandations

### Fonctionnalités Avancées
- **Sauvegarde automatique** : Les réponses sont sauvegardées localement
- **Reprise du test** : Possibilité de continuer où on s'est arrêté
- **Export des résultats** : Téléchargement du rapport en format texte
- **Design responsive** : Optimisé pour tous les appareils

## 📱 Responsive Design

### Breakpoints
- **Desktop** : > 1024px
- **Tablet** : 768px - 1024px
- **Mobile** : 480px - 768px
- **Small Mobile** : < 480px

### Optimisations Mobile
- Navigation simplifiée
- Boutons pleine largeur
- Texte adaptatif
- Espacement optimisé
- Interactions tactiles

## ♿ Accessibilité

### Standards WCAG AA
- **Contraste** : Ratios de contraste conformes
- **Navigation** : Navigation au clavier supportée
- **Focus** : Indicateurs de focus visibles
- **Sémantique** : Structure HTML sémantique
- **Alt text** : Textes alternatifs pour les images

### Fonctionnalités d'Accessibilité
- Navigation au clavier
- Lecteurs d'écran compatibles
- Réduction des animations (prefers-reduced-motion)
- Focus management
- ARIA labels

## 🔮 Évolutions Futures

### Fonctionnalités Potentielles
- **Base de données** : Stockage des résultats en base
- **Analytics** : Suivi des performances du test
- **Personnalisation** : Thèmes et couleurs personnalisables
- **Multilingue** : Support de plusieurs langues
- **API** : Intégration avec des systèmes externes

### Améliorations Techniques
- **PWA** : Application web progressive
- **Offline** : Fonctionnement hors ligne
- **Push notifications** : Rappels de reprise du test
- **Social sharing** : Partage des résultats

## 📄 Licence

Ce projet est développé à des fins éducatives. Libre d'utilisation et de modification.

## 👥 Contribution

### Comment Contribuer
1. Fork le projet
2. Créer une branche feature
3. Commiter les changements
4. Push vers la branche
5. Ouvrir une Pull Request

### Guidelines
- Code propre et commenté
- Tests avant soumission
- Respect des standards d'accessibilité
- Documentation des nouvelles fonctionnalités

---

**Développé avec ❤️ pour aider les étudiants à découvrir leur carrière idéale**