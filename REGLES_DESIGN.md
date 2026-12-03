# REGLES_DESIGN.md

> Ce fichier est lu par l'IA avant TOUTE génération d'interface (site public ET espace Admin).
> Aucune règle ne doit être contournée. En cas de doute, l'IA pose la question au lieu d'improviser.

## 1. Identité et ambiance
- Nom du portfolio : Abdou Khadre FAYE (The top maker)
- Titre affiché : Réalisateur · Directeur artistique · Photographe · Référent digital
- Public visé : recruteurs et visiteurs
- 3 mots qui décrivent l'ambiance : élégant, cinématographique, accueillant
- Objectif des 30 premières secondes : le visiteur voit le nom et la photo, et comprend la structure du site d'un coup d'œil
- Contenu : l'image (photos, designs, vidéos) passe avant le texte
- Inspirations (3 sites choisis par moi, principe retenu pour chacun) :
  1. https://www.awwwards.com/sites/daddy-yankee : ambiance sombre et immersive, mise en scène forte de l'image
  2. https://www.awwwards.com/sites/carter-ogunsola : navigation claire, portfolio moderne et soigné, hiérarchie visuelle nette
  3. https://www.behance.net/Moustapha-NIANG : présentation des travaux par catégories (graphisme, réalisation, motion), contexte professionnel local
  (À réviser après consultation personnelle des trois liens : ajuster les principes retenus si besoin.)
- Ce que je ne veux surtout pas : un site trop chargé, des couleurs criardes, des animations envahissantes, un texte difficile à lire, une ambiance froide ou intimidante

## 2. Couleurs (codes hexadécimaux)

### Mode sombre (par défaut)
- Couleur principale (fond) : #0A0A0A
- Couleur secondaire (surfaces, cartes) : #141414
- Couleur d'accent (boutons, liens, détails) : #F4C500
- Bordures : #262626
- Texte principal : #FFFFFF
- Texte secondaire : #A3A3A3

### Mode clair (bonus)
- Fond : #FFFFFF
- Surfaces : #F5F5F5
- Bordures : #E5E5E5
- Texte principal : #0A0A0A
- Texte secondaire : #525252
- Accent : #F4C500, utilisé UNIQUEMENT comme fond de bouton avec texte noir (#0A0A0A)

### Couleurs d'état
- Succès : #22C55E
- Erreur : #EF4444
- Avertissement : #F59E0B
- Un état ne se signale jamais par la couleur seule : toujours une icône et un texte.

### Règles de contraste
- Le texte doit rester lisible sur chaque fond : 4,5:1 minimum (3:1 pour les très grands titres).
- Le jaune #F4C500 n'est JAMAIS une couleur de texte sur fond blanc ou clair (contraste d'environ 1,6:1).
- Sur fond sombre, le jaune peut servir de couleur de texte (contraste d'environ 12,8:1).
- Le jaune couvre au maximum environ 10 % d'un écran : il guide l'œil, il ne remplit pas.
- Texte noir sur fond jaune pour les boutons principaux.

## 3. Typographie
- Police unique du site : Outfit (Google Fonts, chargée via next/font).
- Police des titres : Outfit
- Police du texte : Outfit
- Aucune autre police n'est autorisée. Repli système : sans-serif.
- Hiérarchie obtenue par les graisses et les tailles, pas par une seconde police.
- Tailles :
  - Titre 1 : clamp(2.75rem, 7vw, 5.5rem)
  - Titre 2 : clamp(2rem, 4.5vw, 3.25rem)
  - Titre 3 : 1.5rem (24 px)
  - Texte : 1rem (16 px) minimum
  - Texte d'introduction : 1.25rem (20 px)
  - Petit texte : 0.875rem (14 px), jamais en dessous
- Graisses autorisées :
  - Titre 1 et Titre 2 : 700, interlettrage -0.02em
  - Titre 3 et sous-titres : 600
  - Libellés, boutons, navigation : 500
  - Texte courant : 400
  - 300 uniquement pour le texte d'introduction de 20 px et plus (trop fin en dessous, surtout sur fond sombre)
- Hauteur de ligne : 1,1 pour les titres, 1,6 pour le texte
- Longueur maximale d'une ligne de texte : 65 caractères (65ch)
- Les titres en majuscules sont autorisés pour les étiquettes courtes uniquement (avec interlettrage +0.08em).

## 4. Espacements et grille
- Unité d'espacement de base : 8 px (tous les espaces sont des multiples de 8)
- Largeur maximale du contenu : 1200 px (les images et vidéos peuvent aller jusqu'au bord de l'écran)
- Marges latérales : 16 px sur mobile, 32 px sur tablette, 48 px sur ordinateur
- Espace entre sections : 64 px sur mobile, 96 px sur ordinateur
- Grille : 4 colonnes sur mobile, 8 sur tablette, 12 sur ordinateur
- Points de rupture réactifs : 640 px, 768 px, 1024 px, 1280 px
- Conception mobile d'abord.
- Les mises en page doivent résister aux textes français, environ 20 % plus longs que les textes anglais.

## 5. Composants
- Boutons :
  - Principal : fond #F4C500, texte #0A0A0A, poids 500, coins arrondis 4 px, hauteur minimale 48 px
  - Secondaire : fond transparent, bordure 1 px blanche (ou #0A0A0A en mode clair), texte du même ton
  - Texte : lien souligné au survol, couleur d'accent sur fond sombre
  - États : survol (jaune légèrement éclairci), clic (jaune légèrement assombri), désactivé (opacité 40 %, curseur interdit), focus (contour jaune de 2 px, décalé de 2 px)
- Cartes de projet :
  - Image au format 16:9, titre, description courte, technologies ou outils, liens
  - Fond #141414, bordure 1 px #262626, coins arrondis 4 px, aucune ombre lourde
  - Au survol : bordure en jaune et légère montée de l'image (zoom de 3 % maximum)
- Regroupement des projets : trois blocs distincts, Photos, Design et Vidéos, dans cet ordre, chacun avec son titre
- Compétences :
  - Regroupées en trois catégories distinctes, dans le même ordre que les projets : Photos, Design, Vidéos, chacune avec son titre et son icône Lucide
  - Chaque compétence : nom (FR et EN), icône Lucide, niveau affiché par une barre fine de 4 px (jaune sur fond #262626) accompagnée du pourcentage ou d'un libellé, jamais par la couleur seule
  - Les compétences de la catégorie Design (direction artistique, identité visuelle, graphisme, etc.) ont le même traitement visuel que les autres : aucune catégorie n'est mise en avant au détriment d'une autre
  - Chaque catégorie peut être ouverte ou repliée sur mobile
  - Catégories, compétences, niveaux et ordre sont entièrement modifiables depuis l'Admin
- Formulaires : étiquette visible au-dessus de chaque champ (pas de placeholder seul), champ de 48 px de haut, message d'erreur en #EF4444 avec icône, sous le champ, en langage simple
- Navigation : fixe en haut, fond #0A0A0A légèrement transparent ; sur mobile, menu hamburger plein écran, zones tactiles de 48 px minimum ; sélecteur de langue FR/EN toujours visible
- Pied de page : fond #0A0A0A, nom, liens de navigation, réseaux sociaux, sélecteur de langue, mention de droits
- Logo « THE TOP MAKER » (mot-symbole en lettres noires très grasses et condensées) :
  - Placé dans la navigation et dans le pied de page, 28 px de haut sur mobile et sur ordinateur
  - Deux versions : blanche (pour le fond sombre, par défaut) et noire (pour le mode clair)
  - Fichiers recadrés au plus près des lettres (format d'environ 8:1), SVG de préférence, sinon PNG à fond transparent d'au moins 1200 px de large
  - Jamais en jaune, jamais étiré, déformé ni recoloré
  - Espace libre autour : au moins la hauteur de la lettre « T »
  - Le logo est une image, pas une police : il fait exception à la règle « Outfit uniquement »
  - Texte alternatif : « The Top Maker »
  - Admin : deux champs d'envoi (logo pour fond sombre, logo pour fond clair), avec les mêmes limites de type et de poids que les autres images
- Espace Admin : mêmes couleurs, même police, mêmes composants que le site public

## 6. Images et icônes
- Style des images : photos sobres et cinématographiques, jamais déformées, jamais étirées ; vidéos intégrées depuis YouTube ou Vimeo
- Rapport largeur/hauteur des images de projet : 16:9 pour les cartes ; la page de détail peut afficher l'image au format d'origine
- Formats acceptés à l'envoi : JPG, PNG, WebP uniquement
- Poids d'une image : 5 Mo maximum à l'envoi ; 400 Ko maximum à l'affichage grâce à l'optimisation automatique
- Bibliothèque d'icônes unique : Lucide
- Textes alternatifs obligatoires pour chaque image (champ requis dans l'Admin, en FR et en EN)
- Les vidéos intégrées ont un titre accessible et ne se lancent jamais automatiquement avec du son.

## 7. Animations et interactions
- Animations autorisées : apparition douce (fondu avec montée de 16 px maximum), survol des cartes et boutons
- Durée maximale : 600 ms
- Accélération : ease-out
- Respect de la préférence « réduire les animations » : toute animation est désactivée si le visiteur l'a demandé
- Interdits : effets qui bougent en continu, défilement détourné, éléments clignotants, lecture automatique avec son

## 8. Accessibilité et performance
- Contraste minimal à respecter : 4,5:1 pour le texte, 3:1 pour les très grands titres et les éléments d'interface
- Navigation au clavier complète et focus visible sur tous les éléments interactifs
- Zones tactiles : 48 px minimum
- Langue de la page déclarée correctement (fr ou en) et mise à jour au changement de langue
- Poids maximal d'une image à l'affichage : 400 Ko
- Score Lighthouse minimal visé : 90 en accessibilité et en bonnes pratiques ; 85 en performance et en SEO
- Page 404 personnalisée, aux couleurs du site, avec un bouton de retour à l'accueil

## 9. Ton éditorial
- Langues du site : français et anglais, disponibles dès le départ ; chaque texte modifiable existe dans les deux langues
- Ton des textes : chaleureux et professionnel, simple, sans jargon inutile
- Personne utilisée : « je »
- Adresse au visiteur en français : vouvoiement
- Phrases courtes, paragraphes de 3 lignes maximum sur mobile
- Boutons d'action en verbes courts (« Voir mes projets », « Me contacter » / « View my work », « Contact me »)

## 10. Interdits
L'IA n'a PAS le droit de :
- ajouter une couleur hors palette
- utiliser une autre police qu'Outfit
- utiliser du jaune comme couleur de texte sur fond clair
- afficher le logo noir sur fond sombre ou le logo blanc sur fond clair, ou le recolorer
- dépasser une animation de 600 ms
- ajouter une bibliothèque d'icônes autre que Lucide
- créer un composant sans respecter les règles ci-dessus
- écrire un texte directement dans le code : tout contenu visible vient de la base de données, en FR et en EN
- utiliser un placeholder comme seule étiquette d'un champ
- modifier le design d'un module en travaillant sur un autre
- changer une règle de ce fichier sans ma validation explicite
