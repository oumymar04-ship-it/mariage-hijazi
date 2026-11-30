# Prompts pour la vidéo d'entrée

La vidéo se lance quand l'enveloppe s'ouvre. Il faut un format **vertical (9:16)**, de **5 à 10 secondes**.

Les outils d'IA vidéo (Veo via Gemini ou Flow, Kling, Runway, Hailuo, Luma, Pika…) proposent chacun des essais gratuits ou des crédits limités. Cela change souvent, vérifie sur place. Les prompts marchent mieux en anglais.

## Prompt A (recommandé) : animer ta photo

Utilise l'option « image vers vidéo » (image-to-video) avec le fichier `outils/photo-mains-pour-ia.jpg` (la photo des mains de l'affiche, sans texte). Les mains et les alliances restent celles de la photo, ce qui évite un visage inventé.

```
Animate this photo into a cinematic wedding intro, vertical 9:16, 8 seconds.
Keep the hands, the wedding rings, the red rose and the lace exactly as in the photo.
Camera: very slow, smooth push-in toward the wedding rings, no shake.
Motion: tiny golden sparkles and soft bokeh lights drift upward in the background, warm light flares glide across the gold rings and the dark marble, the small white flowers and the rose petals sway very slightly.
Mood: luxurious, romantic, elegant, warm golden light, shallow depth of field, high-end film look.
End on a soft golden glow.
No text, no letters, no logos, no extra fingers, no extra hands.
```

La photo est horizontale. Si l'outil propose un cadrage, choisis 9:16 et laisse-le compléter le haut et le bas. Sinon, génère en 16:9 : la page recadre la vidéo pour remplir l'écran.

## Prompt B : une mariée de dos (texte vers vidéo)

Comme dans la vidéo modèle : un couple de dos qui avance. Adapte les mots entre crochets.

```
Cinematic vertical 9:16 video, 8 seconds, wedding intro.
A bride in an elegant ivory and gold embroidered wedding gown with a long flowing veil, seen from behind, walks slowly hand in hand with the groom in a [cream and gold embroidered outfit] along a path covered with white roses, toward a grand white palace at golden hour.
Warm sunset light, soft lens flare, floating petals, a gentle breeze moves the veil.
Slow, smooth camera follow from behind, shallow depth of field, luxurious, romantic, high-end wedding film look.
No text, no logos, no close-up of faces, no distorted hands.
```

Pour un voile qui couvre les cheveux, ajoute : `the bride wears a pearl-embroidered veil covering her hair`.

## Conseils

- Génère 2 ou 3 versions et garde la meilleure.
- N'écris pas de texte dans la vidéo : les IA déforment les lettres. Les noms et la date sont déjà dans la page.
- Demande une vidéo sans son, ou coupe-le. Tu peux ajouter une musique douce plus tard avec CapCut (gratuit).
- Une fin douce (fondu doré ou fondu au noir) rend la transition plus propre vers la page.

## Compresser la vidéo (moins de 5 Mo)

Avec ffmpeg :

```
ffmpeg -i video-ia.mp4 -vf "scale=720:-2" -c:v libx264 -crf 28 -preset veryfast -movflags +faststart -c:a aac -b:a 96k mariee.mp4
```

Sans ffmpeg : l'appli HandBrake (gratuite) ou un compresseur en ligne, en visant 720p. Mets ensuite `mariee.mp4` dans `assets/`.
