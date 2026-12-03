# SYNTAXE


## Fondamentaux et Anatomie du Code

Le HTML (HyperText Markup Language) n'est pas un langage de programmation (il ne fait pas de calculs ou de conditions), mais un langage de balisage. Son unique rôle est de donner du sens et une structure au contenu.

### 1.1 L'élément HTML complet

Un élément HTML est l'unité de base d'une page. Il se décompose ainsi :
```
<a href="https://exemple.com" title="Aller sur le site" target="_blank">Visiter le site</a>
```
Utilisez le code avec précaution.  
- <a ...> (Balise ouvrante) : Indique le début de l'élément et sa nature (ici a pour anchor / lien).  
- href="..." (Attribut obligatoire) : Modifie ou configure le comportement de la balise. Syntaxe stricte : nom="valeur".  
- title="..." (Attribut optionnel) : Ajoute une info-bulle au survol.  
- Visiter le site (Contenu) : Le texte ou les autres balises imbriquées.  
- `</a>`  (Balise fermante) : Indique la fin de l'élément grâce au slash /.

### 1.2 Les éléments vides (auto-fermants)

Certains éléments ne peuvent pas contenir de texte ou d'autres balises. Ils n'ont pas de balise fermante :
```
<meta charset="UTF-8">
<img src="logo.png" alt="Logo de l'entreprise">
<input type="text" placeholder="Votre nom">
<br> <!-- Retour à la ligne forcé -->
<hr> <!-- Rupture thématique (ligne horizontale) -->
```

### 1.3 Les attributs universels et booléens

Attributs globaux (utilisables sur presque toutes les balises) :
- id="unique" : Identifiant unique dans toute la page (pour le CSS, le JS ou les ancres).
- class="carte primaire" : Permet de regrouper plusieurs éléments sous un même style (séparés par des espaces).
- data-*="valeur" : Stocke des données personnalisées pour JavaScript (ex: data-user-id="42").
- Attributs booléens : Leur simple présence vaut "vrai" (pas besoin de ="true").  
    ```<input type="email" required disabled>```


## Architecture d'un Document HTML5

Chaque fichier .html doit respecter une structure stricte pour être compris correctement par les navigateurs et les moteurs de recherche.
```
<!DOCTYPE html>
<html lang="fr">
<head>
    <!-- 1. Encodage et affichage mobile (indispensables) -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- 2. Métadonnées SEO -->
    <title>Titre précis de la page | Nom du Site</title>
    <meta name="description" content="Résumé de 150 caractères affiché dans Google.">
    
    <!-- 3. Ressources externes -->
    <link rel="icon" href="favicon.ico" type="image/x-icon">
    <link rel="stylesheet" href="style.css">
    <script src="app.js" defer></script>
</head>
<body>
    <!-- Contenu visible de la page -->
</body>
</html>
```

Décryptage technique :

- `<!DOCTYPE html>` : Active le mode standard du navigateur (évite le mode quirks des anciens navigateurs).
- `<meta charset="UTF-8">` : Garantit l'affichage correct des accents (é, à), symboles (€) et emojis.
- `viewport` : Indique aux smartphones de ne pas dézoomer la page comme un écran d'ordinateur.
- `defere` sur `<script>` : Télécharge le JavaScript en parallèle et l'exécute uniquement une fois tout le HTML analysé.

## Structuration Sémantique (HTML5)

La sémantique consiste à choisir la balise qui décrit le mieux le rôle du contenu, plutôt que son apparence visuelle.
```
<body>
    <header>
        <nav aria-label="Navigation principale">
            <ul>
                <li><a href="/">Accueil</a></li>
                <li><a href="/articles">Articles</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <header>
                <h1>Titre principal de l'article</h1>
                <p>Publié le <time datetime="2026-12-03">3 décembre 2026</time></p>
            </header>
            
            <section>
                <h2>Première sous-partie</h2>
                <p>Contenu détaillé...</p>
            </section>
        </article>

        <aside>
            <h3>À lire aussi</h3>
            <!-- Contenu secondaire ou barre latérale -->
        </aside>
    </main>

    <footer>
        <p>&copy; 2026 - Tous droits réservés</p>
    </footer>
</body>
```

Balise	Usage précis	Règle d'or

- `<main>`	: Cœur unique du contenu de la page.	Un seul `<main>` visible par page.  
- `<article>` : Contenu indépendant et réutilisable (post, produit, commentaire). Doit avoir du sens même extrait de la page.  
- `<section>` : Regroupement thématique au sein d'une page ou d'un article.	Doit presque toujours contenir un titre `(<h2>-<h6>)`.  
- `<div>` / `<span>` : Conteneurs neutres (bloc / en ligne) sans aucun sens sémantique. À utiliser uniquement pour la mise en page CSS.


## Texte, Listes et Typographie Sémantique


### 4.1 Hiérarchie des titres

Les titres `(<h1> à <h6>)` créent la table des matières de la page :
• Ne sautez jamais de niveau (ne passez pas de `<h1>` directement à `<h4>`).
• Ne choisissez jamais un titre pour sa taille de police (le CSS gère la taille).

### 4.2 Nuances sémantiques dans le texte


- `<strong>`: Importance forte, urgence ou sérieux.	Rendu Gras  
- `<b>`: Mise en évidence visuelle sans importance accrue (mot-clé). Rendu Gras
- `<em>` : Accentuation qui change le sens de la phrase (emphase). Rendu Italique
- `<i>`	: Terme technique, mot étranger, pensée, nom de navire.	Italique
- `<mark>` : Texte surligné pour sa pertinence dans le contexte actuel.	Surligné jaune
- `<code>` : Extrait de code informatique en ligne.	Police à chasse fixe
- `<pre>` : Bloc de texte préformaté (conserve espaces et retours à la ligne).	Police à chasse fixe

4.3 Les trois types de listes
```
<!-- 1. Liste non ordonnée (l'ordre n'a pas d'importance) -->
<ul>
    <li>Farine</li>
    <li>Œufs</li>
</ul>

<!-- 2. Liste ordonnée (étapes, classement) -->
<ol start="1">
    <li>Préchauffer le four</li>
    <li>Mélanger les ingrédients</li>
</ol>

<!-- 3. Liste de descriptions (glossaire, métadonnées) -->
<dl>
    <dt>HTML</dt>
    <dd>Langage de balisage pour structurer le web.</dd>
</dl>
```

## Liens, Chemins et Médias


### 5.1 Gestion des chemins (href et src)

- Chemin absolu : Adresse complète vers un site externe (https://site.com).
- Chemin relatif : Par rapport au fichier actuel :
	- style.css : Dans le même dossier.
	- images/photo.jpg : Dans le sous-dossier images.
	- ../index.html : Remonte d'un dossier parent.

### 5.2 Liens spécialisés

```
<a href="#section-contact">Aller vers l'ancre sur la même page</a>
<a href="mailto:contact@exemple.com">Envoyer un email</a>
<a href="tel:+261340000000">Appeler</a>
<a href="document.pdf" download="Guide_HTML.pdf">Télécharger le PDF</a>
```

5.3 Images et Médias accessibles

```
<figure>
    <img src="graphique.webp" 
         alt="Évolution des ventes en hausse de 20% en 2026" 
         width="800" 
         height="450" 
         loading="lazy">
    <figcaption>Figure 1 : Bilan annuel des ventes.</figcaption>
</figure>
```
- alt : Obligatoire. Décrit l'image pour les personnes aveugles (lecteurs d'écran) et Google. Laisser vide (alt="") si l'image est purement décorative.
- width et height : Évitent que la page ne "saute" pendant le chargement de l'image.
- loading="lazy" : Diffère le chargement de l'image tant que l'utilisateur ne scrolle pas jusqu'à elle.

## Tableaux de Données `(<table>)`

Un tableau sert exclusivement à présenter des données tabulaires (jamais pour la mise en page).
```
<table>
    <caption>Tarifs des abonnements 2026</caption>
    <thead>
        <tr>
            <th scope="col">Offre</th>
            <th scope="col">Stockage</th>
            <th scope="col">Prix</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Basique</th>
            <td>50 Go</td>
            <td>5 € / mois</td>
        </tr>
        <tr>
            <th scope="row">Pro</th>
            <td>500 Go</td>
            <td>15 € / mois</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="3">Tous les prix sont exprimés TTC.</td>
        </tr>
    </tfoot>
</table>
```
- scope="col" / scope="row" : Associe explicitement chaque en-tête à sa colonne ou sa ligne pour l'accessibilité.
- colspan / rowspan : Permet de fusionner des cellules horizontalement ou verticalement.

## Formulaires Interactifs et Validation Native

Les formulaires permettent à l'utilisateur d'envoyer des données vers un serveur.
```
<form action="/traitement" method="POST">
    <fieldset>
        <legend>Informations personnelles</legend>

        <!-- Liaison stricte label <-> input via for et id -->
        <div>
            <label for="nom">Nom complet *</label>
            <input type="text" id="nom" name="user_name" required minlength="2" autocomplete="name">
        </div>

        <div>
            <label for="email">Adresse email *</label>
            <input type="email" id="email" name="user_email" required placeholder="nom@domaine.com">
        </div>

        <div>
            <label for="pays">Pays</label>
            <select id="pays" name="user_country">
                <option value="">-- Choisissez un pays --</option>
                <option value="mg">Madagascar</option>
                <option value="fr">France</option>
            </select>
        </div>

        <div>
            <label for="message">Message</label>
            <textarea id="message" name="user_message" rows="4"></textarea>
        </div>
    </fieldset>

    <button type="submit">Envoyer le formulaire</button>
</form>
```

Points clés des formulaires :

1. name : Indispensable sur chaque champ. C'est la clé utilisée par le serveur pour récupérer la valeur saisie.
2. `** : Rend le texte cliquable pour activer le champ et rend le formulaire utilisable par les lecteurs d'écran.
3. Validation native : required, minlength, maxlength, min, max, pattern="[0-9]{5}" permettent de bloquer les erreurs avant même d'utiliser JavaScript.

## Règles de Syntaxe et Bonnes Pratiques

1. Modèle de contenu (Block vs Inline) :
	- Une balise de type bloc `(<p>, <div>, <h1>)` occupe toute la largeur disponible et crée un retour à la ligne.
	- Une balise en ligne `(<span>, <a>, <strong>)` s'insère dans le flux du texte.
	- Règle absolue : Ne mettez jamais un élément bloc à l'intérieur d'un élément en ligne (exception notable en HTML5 : `<a>` peut entourer un bloc). Ne mettez jamais un `<div>` ou `<ul>` dans un `<p>`.
2. Entités HTML (Caractères spéciaux) :
Pour afficher des caractères réservés par la syntaxe HTML :
	- < s'écrit `&lt`;
	- > s'écrit `&gt`;
	- & s'écrit `&amp`;
	- Espace insécable : `&nbsp`;
3. Validation W3C : Testez toujours votre code sur le validateur officiel du W3C (validator.w3.org) pour repérer les balises mal fermées ou les attributs obsolètes.
