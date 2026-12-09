1. Feuille de style introuvable : dans index.html, le lien pointait vers style/main.css au lieu de styles/main.css. J'ai ajouté le s. » Puis fais Ctrl+S pour enregistrer. <video controls src="20261209-0921-54.7401672.mp4" title="Title"></video>

2. La couleur de typo du bouton ne va pas, Le hero ne contient aucun autre lien, et la règle .ctastylise déjà le bouton .hero a {
   color: #7c3aed;
   font-weight: 600;
   }
   <video controls src="20261209-0928-39.6371870.mp4" title="Title"></video>

3. Le contenu s'étend d'un bord à l'autre : donner au conteneur une largeur maximale.

```css
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
}
```

<video controls src="20261209-0932-55.7799246.mp4" title="Title"></video>

4. Les cartes et les champs dépassent sur la droite. remettre la ligne dans le reset. _,
   _::before,
   \*::after {
   box-sizing: border-box;
   margin: 0;
   padding: 0;
   }
   <video controls src="20261209-0940-07.9479530.mp4" title="Title"></video>

5. La carte du formulaire au mauvais cadre. la règle .-waitlistrm fields écrite bordr au lieu de border. Le panneau Styles affiche la déclaration barrée avec une icône d'avertissement, et le <fieldset>conserve la bordure groovegrise des styles par défaut du navigateur. .waitlist-form fieldset {
   padding: 1.5rem;
   margin-bottom: 1rem;
   background-color: #ffffff;
   border: 1px solid #e3e4ef;
   border-radius: 12px;
   }
   <video controls src="20261209-0953-50.8600818.mp4" title="Title"></video>

6. La case à cocher de consentement s'éloigne de sa phrase. .waitlist-form input donne width: 100% à chaque <input>formulaire, case à cocher incluse. La case à cocher devient une boîte aussi grande que le formulaire, avec le petit carré dessiné en son milieu.

Cause :

```css
.waitlist-form .consent input {
  width: 100%;
}
```

Solution :

```css
.waitlist-form .consent input {
  width: auto;
}
```

7. Le focus clavier est invisible. \*:focus { outline: none; } supprimez l'anneau de focus de chaque élément, sans rien pour le remplacer.a:focus-visible,

Cause :
Le focus clavier est invisible.

\*:focus { outline: none; }

Solution :

```css
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
button:focus-visible {
  outline: 3px solid #7c3aed;
  outline-offset: 2px;
}
```
