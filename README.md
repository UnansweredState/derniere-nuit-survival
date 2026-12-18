# Dernière Nuit — Survie

Jeu narratif sonore (pure audio) de survie en monde post-apocalyptique.

- **Interface, boutons, titres et texte de scénario : français.**
- **Voix du personnage, choix et doublage : allemand (allemand généré par synthèse vocale).**
- **Jouable à l’écoute :** l’essentiel de l’information passe par la voix allemande, les bruitages et l’ambiance ; l’écran sert seulement d’appui.

## Lancer le jeu

Ouvrez `index.html` dans un navigateur, puis activez le son.

**Démo en ligne (GitHub Pages) :** https://unansweredstate.github.io/derniere-nuit-survival/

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

## Donner un retour (même sans taper)

Les personnes qui ont du mal à taper peuvent signaler un problème **par la voix** :

1. Ouvrez l’onglet [Issues](https://github.com/UnansweredState/derniere-nuit-survival/issues) et cliquez sur **New issue** ;
2. Choisissez le modèle **« 🎙️ Retour vocal / Audiofeedback »** ;
3. Dans la description, utilisez la **dictée vocale** du téléphone, ou enregistrez un audio et **glissez le fichier** dans le champ (mp3, m4a, wav, ogg…).

Un compte GitHub est nécessaire pour envoyer un retour.

## Licence

Voir le fichier [LICENSE](LICENSE).
