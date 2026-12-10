# AI WILD West 2028

Site de la deuxième édition du workshop, à partir du thème et du logo de 2026. La page d’accueil est dans `index.md` et le menu dans `_config.yml`.

## Publier dans WildWestWorkshop

1. Dans GitHub Desktop, connecte-toi avec ton compte personnel. Choisis **File → Add Local Repository…** et sélectionne ce dossier `2028`.
2. Clique sur **Publish repository**. Garde le nom `2028`, choisis **WildWestWorkshop** dans **Organization** et décoche **Keep this code private** si tu utilises GitHub Free.
3. Ouvre le dépôt dans GitHub. Va dans **Settings → Pages**, sélectionne **Deploy from a branch**, puis `main` et `/ (root)`. Clique sur **Save**.
4. Quand le déploiement est terminé, clique sur **Visit site**. L’adresse par défaut sera `https://wildwestworkshop.github.io/2028/`.

GitHub exécute Jekyll sur ses serveurs. Tu peux modifier les fichiers Markdown directement sur GitHub avec l’icône du crayon, puis cliquer sur **Commit changes** pour déclencher un nouveau déploiement. [Documentation GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Compléter l’édition 2028

- Mets à jour les dates et le lieu dans `index.md` quand ils sont confirmés.
- Les pages `program.md`, `abstract.md`, `registration.md`, `venue.md` et `organizingcommittee.md` sont prêtes à compléter. Pour afficher une page, retire `published: false` de son en-tête et ajoute son lien sous `navbar-links` dans `_config.yml`. Par exemple, ajoute `Program: "program.html"` pour le programme.
