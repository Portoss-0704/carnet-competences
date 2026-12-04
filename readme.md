# Carnet de compétences – Paul Florindo

Site web de mon carnet de compétences, réalisé pour l'**étape 1 du Projet Personnel et Professionnel (PPP)** en 4<sup>e</sup> année du cycle ingénieur informatique à l'**ESAIP Angers** (S7, 2026-2027).

🔗 **Voir le site : [portoss-0704.github.io/carnet-competences](https://portoss-0704.github.io/carnet-competences/)**

## Contenu

Le site tient sur une seule page, organisée en six parties accessibles depuis le menu :

| Partie | Ce qu'on y trouve |
|---|---|
| **Qui je suis** | Mon portrait, ma formation (ESAIP, Erasmus à VILNIUS TECH, échange prévu à Málaga) et mon parcours de 2023 à 2027, dessiné sous forme de route |
| **Expériences** | L'analyse de trois expériences : un projet de machine learning (dépistage du cancer du sein), un job d'été d'animateur à Tenerife et un stage chez Tours Déménagements. Pour chacune : contexte, missions, difficulté rencontrée, savoirs, savoir-faire, savoir-être et lien avec mon projet professionnel |
| **Compétences** | Un tableau qui croise mes compétences et mes expériences, avec trois niveaux (mobilisée, développée, acquise), suivi de mes points forts et de mes axes de progrès |
| **Métier visé** | Le métier d'ingénieur data : ses missions, les compétences attendues comparées à mon niveau actuel, et mon plan d'action jusqu'à l'alternance de septembre 2027 |
| **Engagements** | Mes engagements bénévoles : BDE de l'ESAIP, don du sang (EFS), Ride & Beach et une collecte pour les Restos du Cœur au lycée |
| **CV** | Mon CV à jour |

## Structure du dépôt

```
carnet-competences/
├── index.html   # toute la page : contenu, styles et scripts
├── cv.png       # capture de mon CV, affichée dans la partie CV
└── README.md
```

## Technologies

- **HTML, CSS et JavaScript**, sans framework ni bibliothèque : le site n'a besoin d'aucune installation ni d'aucune étape de compilation.
- **SVG** pour la route du parcours. Elle est recalculée à chaque changement de taille de la fenêtre (`ResizeObserver`), pour que les étapes et leurs étiquettes restent bien placées sur tous les écrans.
- **Responsive** : sous 720 px de large, la route devient verticale ; sous 600 px, les tableaux s'affichent en cartes, une ligne par carte.
- **Polices** : Titillium Web pour les titres et Inter pour le texte, chargées depuis Google Fonts.
- **Hébergement** : GitHub Pages, directement depuis la branche `main`.

## Charte graphique

| Couleur | Code | Utilisation |
|---|---|---|
| Gris foncé | `#212428` | Fond de la page |
| Blanc | `#ffffff` | Texte, compétences mobilisées |
| Bleu foncé | `#0202ac` | Intitulés, dates de la route, compétences développées |
| Bleu clair | `#09f7ff` | Dates, titres de parties, compétences acquises, survol du menu |

## Consulter le site en local

Il suffit d'ouvrir `index.html` dans un navigateur. Pour un rendu identique à la version en ligne, on peut aussi lancer un petit serveur local depuis le dossier du dépôt :

```bash
python -m http.server 8000
```

puis ouvrir [http://localhost:8000](http://localhost:8000).

## Mettre à jour le site

1. Modifier `index.html`, ou remplacer `cv.png` par un nouvel export PNG du CV (même nom de fichier).
2. Envoyer les fichiers sur la branche `main` (**Add file > Upload files** sur GitHub, ou `git push`).
3. GitHub Pages republie le site automatiquement en une à deux minutes.

## Sources

- Compétences attendues du métier de data engineer : [fiche métier Data Engineer de l'Apec](https://www.apec.fr/tous-nos-metiers/informatique/data-engineer.html)

## Auteur

**Paul Florindo**, élève ingénieur informatique à l'ESAIP Angers, à la recherche d'une alternance en data et intelligence artificielle à partir de septembre 2027.

- LinkedIn : [linkedin.com/in/paul-florindo](https://www.linkedin.com/in/paul-florindo)
- GitHub : [Portoss-0704](https://github.com/Portoss-0704)
