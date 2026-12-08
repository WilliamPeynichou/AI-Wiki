---
name: "front-anti-slop-ia"
description: "À utiliser pour toute création ou refonte de front (site, landing, UI, composant) : interdit les 20 signes du design « slop IA » et audite le code avant livraison."
---

# Front anti-slop IA

Objectif : qu'aucun front livré ne puisse être identifié comme « fait par l'IA ». Les 20 signes ci-dessous sont **interdits par défaut**, même un seul. Ce skill s'applique en plus de tout autre skill front ou design, et il prime sur eux pour ces 20 points.

Seule exception : l'utilisateur demande explicitement l'un de ces éléments (par exemple, sa charte impose un fond crème ou Instrument Serif). Dans ce cas, on l'applique et on le signale dans le rapport final.

## Les 20 interdits

| # | Signe | Interdit | À faire à la place |
|---|---|---|---|
| 1 | Flèches | `→`, `↗`, ArrowRight/ArrowUpRight dans les boutons, liens et CTA (« Commencer → ») | Un verbe explicite seul (« Demander un devis »). Les flèches restent permises sur les contrôles purement fonctionnels : carrousel, pagination, retour, tri, chevron de select |
| 2 | Petits points | Fond en grille de points, motifs de points ou de grille, séparateurs `·`, bordures pointillées décoratives | Fond uni. Pour séparer des éléments : un espacement, une virgule ou un retour à la ligne |
| 3 | Surtitres | Petit label en majuscules espacées au-dessus d'un titre (« À PROPOS », « — NOS SERVICES ») | Le titre se suffit. La hiérarchie passe par la taille et la graisse |
| 4 | Fonds crème | Beige, crème, ivoire, blanc cassé chaud (#FAF7F2, #F5F0E8, stone-50, amber-50…) | Couleurs tirées de la marque. Sinon, un blanc ou un sombre franc, ou une couleur assumée |
| 5 | Un mot en italique | Un mot du titre mis en italique ou en serif (« Créez *mieux* ») | Titre dans une seule police et un seul style. Les variantes du même procédé sont aussi interdites : un mot en dégradé, surligné ou souligné à la main |
| 6 | Étincelles | ✨, icônes Sparkles ou Wand, étoiles pour signaler « IA » ou « nouveau » | Nommer la fonction en texte, sans pictogramme magique |
| 7 | Tout en cartes | Chaque section ou contenu enfermé dans une carte arrondie avec bordure et ombre | Contenu posé directement sur la page, structuré par l'espacement, les titres et les alignements. Une carte n'est permise que pour un objet réellement manipulable (produit, article d'une liste), sans le combo grand radius + bordure + ombre |
| 8 | Le mot « simple » | simple, simplement, simplicité, simplifier, facile, en un clic, sans effort, seamless, effortless | Décrire concrètement ce que fait le produit ou le service |
| 9 | Sections numérotées | « 01 / 02 / 03 », « 01. », grands numéros décoratifs devant les sections | Des titres de section porteurs de sens. Une numérotation n'est permise que pour une vraie procédure à étapes, en liste `<ol>` sobre |
| 10 | Le rond vert | Pastille verte (souvent pulsante) « Disponible », « All systems operational », animate-ping | Supprimer. Si un statut est réellement utile, l'écrire en texte |
| 11 | Le halo flou | Blobs de dégradé flous, aurora, mesh gradients, glow derrière le hero ou les boutons, ombres lumineuses colorées | Fond net. Mettre en avant une image ou un contenu réel |
| 12 | Instrument Serif | Instrument Serif, ainsi que ses clones de tendance pour les titres (Fraunces, Playfair Display, DM Serif Display, Newsreader) | Une famille choisie pour la marque, justifiée en une phrase (police de la charte, police système bien réglée, ou sans-serif au caractère affirmé) |
| 13 | Bordures à gauche | Barre d'accent colorée à gauche des cartes, citations, callouts et éléments de nav (border-left: 4px) | Citation traitée par la typographie (taille, retrait). Callout traité par le fond ou par le texte |
| 14 | Trois blocs | Grille de 3 colonnes « icône + titre + texte » (grid-cols-3) pour des features, valeurs ou étapes | Mise en page dictée par le contenu : liste, tableau comparatif, alternance texte/visuel, paragraphe rédigé |
| 15 | Des pastilles | Badges et pills décoratifs (« Nouveau » au-dessus du hero, tags arrondis, chips d'étiquette) | Supprimer, ou écrire l'info dans la phrase. Les chips de filtre réellement interactifs sont permis |
| 16 | Le mot « vrai » | vrai, vraiment, réel, authentique, real, genuine (« de vrais résultats », « des gens réels ») | Remplacer l'adjectif par le fait qui le prouve |
| 17 | Chiffres inventés | Toute statistique, note, compteur, nombre de clients, %, « x3 », logo client ou témoignage non fourni par l'utilisateur | Utiliser uniquement les données fournies. Sinon, supprimer la section ou demander les vrais chiffres. Ne jamais inventer |
| 18 | Phrases de 2 mots | Fragments en staccato (« Rapide. Fiable. Local. », « Moins de bruit. Plus d'impact. ») | Des phrases complètes, avec sujet et verbe, y compris dans les titres |
| 19 | Apparition au scroll | Fade-in, slide-up, reveals en cascade, compteurs animés au scroll (whileInView, AOS, ScrollTrigger, IntersectionObserver décoratif) | Contenu visible immédiatement. Seules les micro-interactions fonctionnelles sont permises (hover, focus, changement d'état), avec respect de prefers-reduced-motion |
| 20 | L'effet pixel | Effets pixelisés ou dithering, shaders pixel, polices pixel (Pixelify, Press Start, VT323, Silkscreen), transitions de reveal en pixels | Supprimer. Images nettes, typographie standard |

## Méthode

### 1. Avant de coder
- Partir du contenu et de la marque de l'utilisateur, jamais d'un template mental de landing page. Demander ou récupérer le logo, les couleurs, la police et les vrais textes et chiffres quand ils manquent.
- Ne pas remplacer un cliché par un autre. La bonne réponse à « pas de fond crème » est la couleur de la marque, pas un autre pastel à la mode.

### 2. Pendant
- Rédiger le texte en respectant les points 8, 16, 17 et 18 dès le premier jet.
- Pas de bibliothèque d'animation au scroll. Pas de composant « Badge », « Sparkles », « DotPattern », « Spotlight » ou « BlurBlob » importé par réflexe depuis une lib UI.

### 3. Avant de livrer : audit obligatoire
Lancer le script ci-dessous à la racine du projet, examiner chaque résultat et corriger. Un résultat peut être un faux positif (un `0.5px`, un mot « simple » dans du code non affiché) : vérifier, ne pas ignorer en bloc.

```bash
#!/usr/bin/env bash
# audit-slop.sh, usage : bash audit-slop.sh [dossier]
DIR="${1:-.}"
FOUND=0
INC="--include=*.html --include=*.css --include=*.scss --include=*.js --include=*.jsx --include=*.ts --include=*.tsx --include=*.vue --include=*.svelte --include=*.astro --include=*.twig --include=*.php --include=*.mdx --include=*.json"
EXC="--exclude-dir=node_modules --exclude-dir=.next --exclude-dir=dist --exclude-dir=build --exclude-dir=.git --exclude-dir=vendor --exclude=package-lock.json --exclude=*.lock"
check() { # $1 libellé, $2 regex, $3 option de casse (défaut -i)
  local CASE=${3--i}
  local out
  out=$(grep -rEnI $CASE $INC $EXC -e "$2" "$DIR" 2>/dev/null | head -20)
  if [ -n "$out" ]; then FOUND=1; printf '\n### %s\n%s\n' "$1" "$out"; fi
}
check "01 Flèches" '→|➔|➜|↗|&rarr;|ArrowRight|ArrowUpRight|arrow-right'
check "02 Petits points" 'radial-gradient\([^)]*1px|dot-?pattern|dot-?grid|bg-dots|grid-pattern|·|dotted'
check "03 Surtitres" 'eyebrow|kicker|overline|tracking-(wide|wider|widest|\[0\.[0-9]+em\])|letter-spacing: *0\.[1-9]'
check "04 Fonds crème" 'cream|crème|beige|ivory|ivoire|stone-50|amber-50|orange-50|#(faf7f2|f5f0e8|fdfbf7|faf9f6|f7f3ec|fbf8f3|f5f1e8|fdf8f0|f9f6f0|f4efe6)'
check "05 Mot en italique" '<(em|i)>|italic|font-style: *italic|bg-clip-text'
check "06 Étincelles" '✨|sparkle|WandSparkles|Wand2'
check "07 Tout en cartes" '<Card|rounded-(xl|2xl|3xl)[^"]*(border|shadow)'
check "08 Simple" '\bsimples?\b|simplement|simplicité|simplifi|\bsimply\b|\bfacile|en un clic|sans effort|seamless|effortless'
check "09 Sections numérotées" '(^|[^0-9.,])0[1-9] *[/—–.·]|>0[1-9]<|"0[1-9]"'
check "10 Rond vert" 'animate-ping|animate-pulse|(green|emerald|lime)-[3-6]00[^"]*rounded-full|rounded-full[^"]*(green|emerald|lime)-[3-6]00|disponible|available for|operational'
check "11 Halo flou" 'blur-(xl|2xl|3xl)|blur\([2-9][0-9]px\)|blur\([1-9][0-9]{2}px\)|glow|halo|blob|aurora|mesh-gradient|Spotlight'
check "12 Instrument Serif" 'Instrument[ _+-]?Serif|Fraunces|Playfair|DM[ _+-]?Serif|Newsreader'
check "13 Bordures à gauche" 'border-l-([2-8]|\[)|border-left: *[2-9]px|border-inline-start: *[2-9]px'
check "14 Trois blocs" 'grid-cols-3|repeat\(3,|columns: *3'
check "15 Pastilles" 'rounded-full[^"]*(px-[1-4]|text-xs)|(px-[1-4]|text-xs)[^"]*rounded-full|<Badge|badge|\bpill|\bchip|border-radius: *(999|9999)px'
check "16 Vrai" '\bvrai(e|s|es)?\b|\bvraiment\b|\bréel(le|s|les)?\b|\breal\b|\breally\b|authenti|genuine'
check "17 Chiffres" '[0-9]+([.,][0-9]+)? *[kKM]\+|[0-9]+ *%|\b[0-9]+x\b|×[0-9]|\+ *de *[0-9]+|[0-9]+\+|rating|étoiles|testimonial|témoignage'
check "18 Phrases de 2 mots" '(^|[>"])[A-ZÀ-Ý][^ .<"]* [^ .<"]+\. [A-ZÀ-Ý]|\b[A-ZÀ-Ý][a-zà-ÿ]+\. [A-ZÀ-Ý][a-zà-ÿ]+\. [A-ZÀ-Ý]' ''
check "19 Apparition au scroll" 'whileInView|useInView|IntersectionObserver|data-aos|AOS\.init|ScrollTrigger|ScrollReveal|scroll-reveal|fade-?in-?up|animate-fade|animation-timeline: *view'
check "20 Effet pixel" 'pixelat|dither|Pixelify|Press ?Start|VT323|Silkscreen|image-rendering: *pixelated|PixelTransition'
[ "$FOUND" -eq 0 ] && echo "Aucun signe détecté."
```

Le script ne voit que le code. Il faut donc aussi :
- relire tout le texte visible pour les points 8, 16, 17 et 18 (la regex du point 18 est approximative) ;
- regarder le rendu (capture d'écran ou navigateur) pour les points 4, 7, 11 et 14, qui se jugent à l'œil ;
- vérifier qu'aucune lib UI importée n'injecte elle-même l'un des 20 signes.

### 4. Rapport final
Terminer la livraison par une ligne : « Audit anti-slop : 0/20 », ou la liste des signes présents avec la raison (demande explicite de l'utilisateur ou charte). Ne jamais déclarer 0/20 sans avoir lancé le script et relu le texte.