# REGLES_DESIGN.md

> Document de référence visuelle du portfolio. Toute interface créée ou modifiée doit respecter ces règles. Toute modification de ces règles doit être décidée et validée avant d'être appliquée.

## 1. Identité et ambiance

- **Nom du portfolio :** Abdou Khadre FAYE — Portfolio
- **Profil présenté :** designer spécialisé en design graphique, UI/UX design et création de contenu audiovisuel.
- **Public visé :** recruteurs, agences, entreprises, institutions, entrepreneurs et clients potentiels.
- **Ambiance :** créative, moderne, professionnelle.
- **Inspirations :**
  - Lusion : inspiration pour l'expressivité visuelle et les expériences créatives.
  - Brittany Chiang : inspiration pour la hiérarchie, la lisibilité et la présentation d'un portfolio personnel.
  - Linear : inspiration pour la sobriété, la précision de l'interface et la cohérence des composants.
- **À éviter :** interface surchargée, animations excessives, couleurs criardes, effets décoratifs qui nuisent à la lecture, typographies trop nombreuses.

## 2. Couleurs

| Rôle | Couleur | Utilisation |
|---|---|---|
| Fond principal | `#101014` | Fond sombre principal |
| Fond secondaire | `#25252D` | Cartes, panneaux et surfaces secondaires |
| Accent | `#FF6B35` | Boutons principaux, liens importants et détails |
| Texte principal | `#FFFFFF` | Titres et textes sur fond sombre |
| Texte secondaire | `#A1A1AA` | Descriptions et métadonnées |
| Fond clair / contraste | `#F4F0E8` | Sections ou surfaces claires, si nécessaire |
| Succès | À définir et vérifier | Messages de confirmation accessibles |
| Erreur | À définir et vérifier | Messages d'erreur accessibles |
| Avertissement | À définir et vérifier | Alertes non bloquantes |

- Ne pas introduire de nouvelle couleur décorative sans validation.
- Vérifier le contraste de chaque combinaison texte/fond.
- La couleur ne doit jamais être le seul moyen de transmettre une information.

## 3. Typographie

- **Police des titres :** Space Grotesk.
- **Police du corps :** Inter.
- **Hiérarchie indicative :**
  - H1 : 48 à 72 px sur grand écran, adaptation mobile obligatoire.
  - H2 : 32 à 48 px.
  - H3 : 22 à 28 px.
  - Texte courant : 16 à 18 px.
  - Petit texte : 12 à 14 px.
- **Graisses autorisées :** 400, 500, 600 et 700.
- **Interlignage :** confortable, environ 1.5 pour les paragraphes.
- Limiter la longueur des lignes de texte pour préserver le confort de lecture.
- Ne pas utiliser d'autres polices sans validation.

## 4. Espacements et grille

- **Unité de base :** 8 px.
- **Largeur maximale du contenu :** 1200 px.
- Utiliser des espacements cohérents basés sur des multiples de 8 lorsque cela est pertinent.
- Prévoir des marges latérales adaptées aux petits écrans.
- Construire une grille responsive :
  - mobile : 1 colonne ;
  - tablette : 2 colonnes lorsque le contenu le permet ;
  - ordinateur : jusqu'à 12 colonnes de grille.
- Points de rupture indicatifs : 640 px, 768 px, 1024 px et 1280 px.
- Éviter le débordement horizontal.

## 5. Composants

### Boutons
- Bouton principal : fond accent `#FF6B35`, texte sombre ou blanc selon le contraste vérifié.
- Bouton secondaire : fond transparent ou surface secondaire, contour discret.
- Bouton texte : sans fond, accent utilisé avec modération.
- Prévoir les états normal, survol, focus, actif et désactivé.
- Les zones cliquables doivent être confortables sur mobile.

### Cartes de projet
- Image en ratio 4:3.
- Coins modérément arrondis.
- Fond secondaire ou surface adaptée au thème.
- Titre, description courte et catégories clairement hiérarchisés.
- Toute la carte peut être cliquable si son comportement est évident et accessible.

### Formulaires
- Chaque champ possède un libellé visible.
- Les erreurs sont expliquées en texte.
- Les champs obligatoires sont identifiés.
- Les états focus, erreur et désactivé sont visibles.

### Navigation
- Navigation claire et adaptée au mobile.
- Le menu mobile doit être utilisable au clavier et au tactile.
- Indiquer la page ou section active lorsque c'est pertinent.

### Pied de page
- Sobre, lisible et cohérent avec la palette.
- Contenir les liens utiles et les réseaux sociaux disponibles.

## 6. Images et icônes

- Privilégier les images authentiques des projets.
- Ne pas déformer les visuels d'origine.
- Optimiser les images pour le web sans dégrader inutilement leur qualité.
- Utiliser des textes alternatifs descriptifs pour les images informatives.
- Les images décoratives doivent être ignorées par les lecteurs d'écran.
- **Bibliothèque d'icônes :** Lucide.
- Ne pas mélanger plusieurs bibliothèques d'icônes.

## 7. Animations et interactions

- Animations discrètes : apparition douce, transitions de couleur ou de position légères.
- Éviter les animations longues, répétitives ou distrayantes.
- Les transitions doivent rester rapides et fluides.
- Respecter `prefers-reduced-motion`.
- Ne jamais rendre une information essentielle accessible uniquement par une animation.

## 8. Accessibilité et performance

- Viser les critères WCAG niveau AA.
- Contraste du texte courant : viser au minimum 4.5:1.
- Contraste des grands textes et composants graphiques : viser au minimum 3:1 lorsque le critère s'applique.
- Navigation complète au clavier.
- Focus visible sur tous les éléments interactifs.
- Structure sémantique correcte des titres et régions.
- Images optimisées et dimensions adaptées.
- Charger les médias lourds de manière différée lorsque cela est approprié.
- **Objectif Lighthouse :** viser au moins 90 en accessibilité et bonnes pratiques, conformément au cahier des charges. Documenter les résultats réels.

## 9. Ton éditorial

- **Langue principale :** français.
- **Ton :** professionnel, direct, humain et créatif.
- **Personne utilisée :** première personne du singulier (« je »).
- Privilégier les phrases claires et concrètes.
- Éviter les affirmations exagérées et les résultats non vérifiables.

## 10. Interdits

L'IA ne doit pas :
- ajouter une couleur ou une police non autorisée ;
- modifier l'identité visuelle sans demande explicite ;
- créer des animations excessives ;
- déformer ou remplacer les visuels réels sans instruction ;
- rendre les textes difficiles à lire ;
- sacrifier l'accessibilité au profit de l'esthétique ;
- modifier des composants ou sections non concernés par la tâche ;
- inventer des expériences, diplômes, clients, résultats ou compétences ;
- utiliser des images ou contenus dont les droits d'utilisation ne sont pas établis.

## 11. Règle de validation

Avant de considérer une interface comme terminée :
1. vérifier les couleurs et les polices ;
2. vérifier la cohérence des espacements ;
3. tester sur mobile et ordinateur ;
4. vérifier les états interactifs ;
5. vérifier les contrastes et le clavier ;
6. demander une explication des changements réalisés.
