# 🔒 Portfolio SISR Cybersécurité - Yazid Brahmi

## 🚀 Nouveautés du Thème

### ✨ Animations JavaScript Avancées

#### 1. **Particules Réseau Interactives**
- 80 particules connectées simulant un réseau
- Connexions dynamiques entre particules proches
- Interaction avec le curseur (répulsion des particules)
- Animation fluide 60 FPS

#### 2. **Effet Matrix Background**
- Pluie de caractères Matrix (binaire + katakana japonais)
- Opacité subtile pour ne pas perturber le contenu
- Animation continue en arrière-plan

#### 3. **Effet Typing Dynamique**
- Texte qui s'écrit et s'efface automatiquement
- Rotation entre plusieurs messages
- Effet curseur clignotant

#### 4. **Scan Line Cybersécurité**
- Ligne de scan qui traverse l'écran verticalement
- Effet terminal/matrice
- Animation continue

#### 5. **Parallax Scroll**
- Header avec effet de profondeur au scroll
- Améliore l'immersion visuelle

#### 6. **Effets Hover 3D sur Cards**
- Rotation 3D des cartes au survol
- Effet de lumière suivant le curseur
- Animation de glow néon

#### 7. **Curseur Personnalisé**
- Curseur cybersécurité avec bordure néon
- Agrandissement sur les éléments cliquables
- Effet de glow vert

#### 8. **Scroll Reveal**
- Apparition progressive des éléments au scroll
- Animation de fade-in + slide-up
- Meilleure expérience utilisateur

#### 9. **Effet Glitch**
- Animation glitch sur le titre principal
- Se déclenche toutes les 5 secondes
- Effet cyberpunk authentique

### 🎨 Thème SISR Cybersécurité

#### Palette de Couleurs
- **Primaire** : `#00ff41` (vert Matrix)
- **Secondaire** : `#00d4ff` (cyan tech)
- **Accent** : `#ff00ff` (magenta cyberpunk)
- **Fond sombre** : `#0a0e27` et `#050814`

#### Effets Visuels
- Grille hexagonale animée en fond
- Bordures néon avec glow
- Dégradés animés sur les boutons
- Effets de glassmorphism (flou d'arrière-plan)
- Ombres néon sur hover

### 📁 Structure des Fichiers

```
portfolio/
├── index.html              # Page d'accueil
├── css/
│   ├── style.css          # Styles principaux + thème cyber
│   └── sections.css       # Styles des sections spécifiques
├── js/
│   └── animations.js      # Toutes les animations JavaScript
├── pages/
│   ├── competences.html
│   ├── attestations.html
│   ├── experiences.html
│   ├── formations.html
│   ├── projet.html
│   └── veille.html
└── documents/             # PDFs et fichiers Excel
```

### 🛠️ Technologies Utilisées

- **HTML5** : Structure sémantique
- **CSS3** : Animations, transitions, gradients
- **JavaScript ES6** : Classes, animations Canvas
- **Font Awesome 6** : Icônes
- **Google Fonts** : Police Poppins

### 🎯 Fonctionnalités Clés

1. **Canvas Animations** : Utilisation de l'API Canvas pour les particules et l'effet Matrix
2. **Performances Optimisées** : RequestAnimationFrame pour animations fluides
3. **Responsive Design** : Adaptatif mobile/tablette/desktop
4. **Interactions Riches** : Hover effects, 3D transforms, parallax
5. **Accessibilité** : Contraste élevé, lisibilité optimale

### 📱 Responsive

Le portfolio est entièrement responsive :
- **Desktop** : Toutes les animations actives
- **Tablette** : Animations adaptées
- **Mobile** : Navigation simplifiée, animations optimisées

### 🚀 Installation

1. Téléchargez tous les fichiers
2. Placez vos documents PDF dans le dossier `documents/`
3. Ouvrez `index.html` dans un navigateur moderne
4. Profitez des animations ! 🎉

### ⚡ Optimisations

- Animations GPU-accélérées (transform, opacity)
- Debounce sur les événements scroll
- Canvas optimisé avec clearRect
- Transitions CSS3 hardware-accelerated

### 🎨 Personnalisation

Pour modifier le thème, éditez les variables CSS dans `style.css` :

```css
:root {
    --primary: #00ff41;      /* Vert Matrix */
    --secondary: #00d4ff;    /* Cyan tech */
    --accent: #ff00ff;       /* Magenta */
    --dark: #0a0e27;         /* Fond sombre */
}
```

### 🔧 Configuration des Animations

Dans `animations.js`, vous pouvez ajuster :

```javascript
// Nombre de particules
this.particleCount = 80;

// Distance de connexion
this.connectionDistance = 150;

// Vitesse du typing
new TypingEffect(element, texts, 80);
```

### 📊 Performances

- **FPS** : 60 images/seconde
- **Particules** : 80 (ajustable selon performances)
- **Optimisation** : RequestAnimationFrame + Canvas

### 🎓 SISR - Solutions d'Infrastructure, Systèmes et Réseaux

Ce portfolio met en valeur les compétences SISR :
- Administration réseaux et systèmes
- Cybersécurité et sécurisation
- Infrastructure IT
- Virtualisation et cloud

---

**Développé avec 💚 par Yazid Brahmi**  
*BTS SIO SISR - Lycée Turgot Paris*

🔗 [LinkedIn](https://www.linkedin.com/in/yazid-brahmi-4281b333b/)  
📧 yazidbrahmi.pro@gmail.com
