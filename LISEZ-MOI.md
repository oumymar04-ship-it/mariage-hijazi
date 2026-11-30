# Invitation Mr & Mrs Hijazi : guide complet

## 1. Ce que contient le dossier

```
invitation-hijazi/
├── index.html              la page entière (HTML, CSS et JavaScript)
├── assets/
│   ├── affiche.jpg         l'affiche, affichée dans la page
│   └── mariee.mp4          (à ajouter) la vidéo d'entrée
├── outils/
│   └── photo-mains-pour-ia.jpg   photo sans texte, pour générer la vidéo
├── PROMPT-VIDEO.md         les prompts pour la vidéo IA
└── LISEZ-MOI.md            ce guide
```

Il n'y a rien à installer : un seul fichier `index.html`, sans framework.
Pour modifier, un éditeur de texte suffit (VS Code est le plus pratique).

## 2. Tester sur ton ordinateur

Double-clique sur `index.html`. La page s'ouvre dans ton navigateur.
Touche le sceau de l'enveloppe pour voir l'ouverture.

Pour tester le rendu téléphone : dans Chrome, touche F12, puis l'icône téléphone/tablette.

## 3. Modifier le contenu

Dans `index.html`, cherche `var CONFIG` (Ctrl+F). Tout ce qui change est dans ce bloc.

| Champ | À quoi il sert |
|---|---|
| `line1`, `line2`, `mono` | « Mr & Mrs », « Hijazi », lettre du sceau |
| `eyebrow` | Phrase au-dessus des noms |
| `startISO`, `endISO` | Début et fin de l'événement. Format `2026-12-13T16:00:00Z`. Le compte à rebours part de `startISO` |
| `dateLong`, `dateShort`, `day`, `month`, `dow` | Textes de la date affichés dans la page |
| `timeLine` | Heure affichée sous la date (ex. `"à 16h00"`). Vide : rien n'est affiché |
| `venue`, `address` | Nom et description du lieu |
| `message` | Le texte d'accueil |
| `blessings` | Les hadiths et versets (voir 3.2) |
| `contacts` | Le contact affiché : nom, rôle et numéro (un seul). Le numéro peut avoir des espaces et un « + » |
| `poster` | Chemin de l'affiche. Mets `""` pour ne pas l'afficher |
| `video` | Chemin de la vidéo d'entrée (déjà réglé sur `assets/mariee.mp4`). Mets `""` pour ne pas en avoir |
| `demo` | Mets `false` pour retirer l'encadré « Aperçu » en bas |

Important : l'heure du compte à rebours est dans `startISO`. Le Sénégal est à l'heure UTC (le `Z` à la fin), donc `16:00:00Z` donne 16h00 à Dakar.

### 3.1 La localisation

Trois niveaux, du plus simple au plus précis :

1. **Rien à faire** : `mapQuery` (« HLM 5, hôpital de la Corniche, Dakar ») sert de recherche Google Maps. Vérifie que le résultat tombe au bon endroit.
2. **Lien exact** : ouvre le lieu dans Google Maps, touche Partager, copie le lien et colle-le dans `mapUrl`. Le bouton « Voir l'itinéraire » ouvrira exactement ce lieu.
3. **Position précise** : dans Google Maps, appuie longtemps sur l'endroit exact. Les coordonnées apparaissent (ex. `14.6937, -17.4441`). Mets-les dans `lat` et `lng` (sans guillemets). Cela active aussi le bouton **Waze** et centre la carte sur le point.

La carte intégrée s'affiche quand `mapEmbed: true` (c'est déjà le cas dans ce dossier). Pour utiliser la carte officielle de Google : Partager > Intégrer une carte > copie ce qu'il y a dans `src="..."` et colle-le dans `mapEmbedUrl`.

### 3.2 Hadiths et versets

Chaque élément de `blessings` a trois champs : `ar` (texte arabe), `fr` (traduction), `src` (référence). Pour en retirer un, supprime son bloc `{ ... }`. Pour en ajouter, copie un bloc entier (sans oublier la virgule entre deux blocs).

Texte déjà présent :
- l'invocation pour les mariés (celle de ton affiche modèle), d'après un hadith rapporté par Abou Daoud et At-Tirmidhi
- Sourate Ar-Rûm, 30:21
- Sourate Al-Furqân, 25:74

Fais relire l'arabe (diacritiques compris) par quelqu'un de compétent avant d'envoyer l'invitation. Copie toujours le texte depuis une source fiable, ne le retape pas.

Pour retirer la section entière : mets `blessings: [],`.

## 4. La vidéo d'entrée

1. Génère la vidéo avec les prompts de `PROMPT-VIDEO.md`.
2. Compresse-la si elle dépasse 5 Mo (voir la commande dans `PROMPT-VIDEO.md`).
3. Mets le fichier dans `assets/` sous le nom `mariee.mp4`.
4. Dans `CONFIG`, écris `video: "assets/mariee.mp4",`
5. Teste : ouvre la page, touche le sceau. La vidéo se lance après l'ouverture de l'enveloppe. « Passer » permet de l'ignorer.

Si la vidéo ne démarre pas avec le son, elle se lance sans son. C'est une règle des navigateurs.

## 5. Déployer sur Vercel

### Méthode A : avec GitHub (sans rien installer, possible depuis un téléphone)

1. Crée un compte sur https://github.com et un compte sur https://vercel.com (connecte-toi avec GitHub).
2. Sur GitHub : « New repository », nom `mariage-hijazi`, public ou privé, puis « Create ».
3. Dans le dépôt : « Add file » > « Upload files ». Glisse **le contenu du dossier** (`index.html`, `assets`, etc.), puis « Commit changes ».
4. Sur Vercel : « Add New » > « Project », choisis le dépôt `mariage-hijazi`, « Import ».
5. Laisse tout par défaut (Framework Preset : « Other », pas de commande de build), puis « Deploy ».
6. Après environ une minute, tu obtiens un lien du type `https://mariage-hijazi.vercel.app`.

Pour mettre à jour : modifie le fichier sur GitHub (ou remets-le avec « Upload files »). Vercel redéploie tout seul.

### Méthode B : avec la ligne de commande

1. Installe Node.js (version LTS) : https://nodejs.org
2. Ouvre un terminal dans le dossier du site, puis :
   ```
   npm install -g vercel
   vercel login
   vercel
   ```
3. Réponds aux questions : « Set up and deploy » Yes, ton compte, « Link to existing project » No, nom du projet `mariage-hijazi`, dossier `./`, et No pour modifier les réglages.
4. Cette première commande crée un déploiement d'essai. Lance ensuite :
   ```
   vercel --prod
   ```
   C'est ce lien de production qu'il faut partager : les liens d'essai peuvent demander une connexion Vercel.
5. Pour mettre à jour : modifie les fichiers, puis relance `vercel --prod`.

### Après le premier déploiement : l'aperçu WhatsApp

Quand tu envoies le lien sur WhatsApp, une image d'aperçu apparaît si l'adresse complète est renseignée. Dans `index.html`, en haut, remplace :

```
https://TON-SITE.vercel.app/assets/affiche.jpg
```

par ton vrai lien, par exemple `https://mariage-hijazi.vercel.app/assets/affiche.jpg`, puis redéploie. L'aperçu WhatsApp garde parfois l'ancienne version quelques heures.

### Nom du lien

Le nom du projet donne l'adresse (`nom-du-projet.vercel.app`). Tu peux le changer dans Vercel : Settings > Domains. Un nom de domaine à toi (ex. `hijazi-mariage.com`) est payant, mais pas obligatoire.

### À savoir

Le plan gratuit de Vercel (Hobby) est prévu pour un usage personnel et non commercial. C'est adapté à une invitation de famille. Si tu veux plus tard vendre des invitations, relis leurs conditions ou utilise une autre plateforme (Netlify, Cloudflare Pages).

## 6. Liste de contrôle avant d'envoyer

- [ ] L'heure et `startISO` sont corrects
- [ ] Le numéro de contact est le vrai
- [ ] Le bouton « Voir l'itinéraire » ouvre le bon endroit
- [ ] L'arabe a été relu
- [ ] `demo: false` pour retirer l'encadré « Aperçu »
- [ ] La page est testée sur iPhone et sur Android
- [ ] Le lien WhatsApp affiche bien l'aperçu

## 7. Limites actuelles

- Pas de fichier calendrier pour iPhone, seulement Google Agenda.
