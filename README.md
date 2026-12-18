# Dernière Nuit — Survie

Jeu narratif sonore (pure audio) de survie en monde post-apocalyptique.

- **Interface, boutons, titres et texte de scénario : français.**
- **Voix du personnage, choix et doublage : allemand (allemand généré par synthèse vocale).**
- **Jouable à l’écoute :** l’essentiel de l’information passe par la voix allemande, les bruitages et l’ambiance ; l’écran sert seulement d’appui.

## Lancer le jeu

Ouvrez `index.html` dans un navigateur, puis activez le son.

```bash
# Ouvrir directement
open index.html      # macOS
xdg-open index.html  # Linux
```

## Structure

```
audio-survival/
├── index.html              # Jeu (interface française + voix allemande)
├── assets/
│   ├── mp3/
│   │   ├── intro.mp3       # Voix d’ouverture (allemand)
│   │   ├── ambience.mp3    # Ambiance des ruines (boucle)
│   │   ├── effects.mp3     # Bruitages
│   │   └── chunks/         # Lignes vocales allemandes découpées
├── README.md
└── LICENSE
```

## Bruitages et voix

Les voix et sons sont générés par synthèse audio. Le texte affiché reste en français ; la voix entendue est en allemand.

## Licence

Voir le fichier [LICENSE](LICENSE).
