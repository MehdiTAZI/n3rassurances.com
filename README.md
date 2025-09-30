# N3R Assurances Landing Page

Version statique et autonome de la page d'atterrissage bilingue (FR/AR) pour le courtier marocain **N3R Assurances**. Le projet repose sur un unique fichier `index.html` avec styles et scripts embarqués, conforme aux exigences UX, accessibilité (WCAG 2.1 AA) et SEO.

## Fonctionnalités principales
- Navigation collante avec ancrages : Offres, Devis, Sinistres, Entreprise, Partenaires, FAQ, Blog, Contact.
- Section héros persuasive (FR/AR), appels à l'action « Obtenir un devis » et « Être rappelé », badges de réassurance.
- Grille d'offres couvrant auto, santé, habitation, voyage, moto, entreprise, vie, takaful (prix indicatifs, CTA par carte).
- Formulaire comparateur avec validation côté client, stockage localStorage (`leads`), fallback `mailto` et widget d'estimation dynamique.
- Module sinistres (guides étape par étape + formulaire de déclaration simulé).
- Présentation entreprise, chiffres clés, équipe, partenaires, témoignages (carrousel), FAQ, blog, contact (carte Google, rappel 15 min).
- Bilinguisme FR/AR : bascule de langue (persistée en localStorage) qui ajuste contenus, direction (`dir="rtl"`) et placeholders.
- Conformité légale : disclaimer courtier, note vie privée, bannière cookies (accepter/refuser/personnaliser), schéma JSON-LD `InsuranceAgency`.
- Optimisations UX : images lazy-load, SVG inline, CTA WhatsApp mobile, toasts de succès/erreur, scroll fluide, gestion `prefers-reduced-motion`.

## Structure du projet
```
.
├── assets/
│   └── .gitkeep
├── index.html
└── README.md
```
- `index.html` : contient l'intégralité du markup, des styles (via `<style>`) et des scripts (via `<script defer>`).
- `assets/` : emplacement prévu pour futures ressources (logos optimisés, visuels propriétaires). Le dossier est conservé vide via `.gitkeep`.

## Prise en main
1. Cloner ou télécharger ce dépôt.
2. Ouvrir `index.html` dans n'importe quel navigateur moderne (Chrome, Edge, Firefox, Safari).
3. Tester la bascule FR/AR depuis l'entête ; la préférence est mémorisée via `localStorage`.
4. Les formulaires stockent les données localement (aucun envoi serveur). Un fallback `mailto:` est prêt pour l'intégration future.

## Personnalisation rapide
- **Branding** : ajuster les couleurs ou la typographie dans `:root` (début du `<style>`).
- **Contenus FR/AR** : éditer l'objet `messages` situé en bas de fichier pour mettre à jour textes, CTA, placeholders.
- **Images** : remplacer les URLs Unsplash/Pexels par vos visuels hébergés dans `assets/` et référencés via chemins relatifs.
- **Formulaires** : brancher une API en remplaçant la logique `localStorage` dans `handleFormSubmit`. Prévoir recaptcha/optin si nécessaire.
- **Bannière cookies** : connecter un gestionnaire CMP si obligation CNDP renforcée ; remplacer l'alerte « Personnaliser » par un panneau dédié.

## Accessibilité & Performance
- Navigation clavier : focus visibles, lien « Skip to content », ARIA sur carrousel/bannière cookies.
- Couleurs testées pour contraste AA, polices système (chargement instantané), animations désactivables via `prefers-reduced-motion`.
- Aucune dépendance externe (hors iframe Google Maps). Scripts différés, images lazy-load, HTML manageable (~900 lignes).

## Aller plus loin
- Prévoir un script de build (minification, optimisation images) si déploiement en production massive.
- Mettre en place des tests Lighthouse / axe pour valider accessibilité continue.
- Ajouter un backend (Firebase, Supabase, API custom) pour stocker leads/sinistres/requêtes rappel.

## Licence
Projet livré tel quel, libre de modification pour les besoins de N3R Assurances. Ajouter une licence explicite si diffusion publique.
