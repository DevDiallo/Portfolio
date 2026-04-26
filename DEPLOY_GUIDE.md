# Guide de Déploiement - Portfolio Aliou Diallo sur Vercel

## Étape 1 : Préparer le projet localement

Avant de déployer, il faut que le fichier principal s'appelle **`index.html`** (c'est la page d'accueil par défaut des serveurs web).

**Renomme le fichier :**

```bash
cd /Users/diallo/Documents/ISOSET/Portfolio
mv "generated-page (1).html" index.html
```

**Vérifie que ton image est bien référencée :**
Dans `index.html`, la balise image doit pointer vers `image.jpeg` (ce qui est déjà le cas).

---

## Étape 2 : Créer un dépôt GitHub

### 2.1. Vérifie que Git est installé

```bash
git --version
```

Si ce n'est pas installé : https://git-scm.com/downloads

### 2.2. Initialise un dépôt Git dans ton dossier

```bash
cd /Users/diallo/Documents/ISOSET/Portfolio
git init
```

### 2.3. Crée un fichier `.gitignore`

```bash
touch .gitignore
```

Ajoute dedans :

```
.DS_Store
TODO.md
```

### 2.4. Fais ton premier commit

```bash
git add .
git commit -m "Initial commit - Portfolio Aliou Diallo"
```

### 2.5. Crée un repository sur GitHub

1. Va sur https://github.com et connecte-toi
2. Clique sur le bouton vert **"New"** (Nouveau repository)
3. Nomme-le : `portfolio` (ou `aliou-diallo-portfolio`)
4. Garde-le **Public** (gratuit pour Vercel)
5. Ne coche PAS "Initialize this repository with a README"
6. Clique sur **"Create repository"**

### 2.6. Lie ton dossier local au repo GitHub

Copie les commandes affichées par GitHub (section **"…or push an existing repository from the command line"**) :

```bash
git remote add origin https://github.com/DevDiallo/portfolio.git
git branch -M main
git push -u origin main
```

---

## Étape 3 : Déployer sur Vercel

### Méthode A : Via le site Vercel (la plus simple)

1. Va sur https://vercel.com et connecte-toi avec ton compte **GitHub**
2. Clique sur **"Add New Project"**
3. Sélectionne ton repository `portfolio` dans la liste
4. Vercel détecte automatiquement que c'est un site statique (HTML)
5. Clique sur **"Deploy"**
6. Attends 10-30 secondes... et c'est en ligne !

### Méthode B : Via la CLI Vercel (plus rapide pour les updates)

**Installe Vercel CLI :**

```bash
npm i -g vercel
```

**Déploie :**

```bash
cd /Users/diallo/Documents/ISOSET/Portfolio
vercel
```

Réponds aux questions :

- **Set up and deploy?** → `Y`
- **Which scope?** → Ton compte (appuie sur Entrée)
- **Link to existing project?** → `N` (la première fois)
- **What's your project name?** → `portfolio` (ou autre)
- **In which directory is your code located?** → `./` (appuie sur Entrée)

Vercel te donne immédiatement une URL du type :

```
https://portfolio-xyz123.vercel.app
```

---

## Étape 4 : Mettre à jour après modification

À chaque fois que tu modifies ton portfolio :

```bash
cd /Users/diallo/Documents/ISOSET/Portfolio
git add .
git commit -m "Mise à jour du portfolio"
git push origin main
```

Si tu as utilisé la **Méthode A** (GitHub + Vercel) : le déploiement est **automatique** à chaque `git push`.

Si tu as utilisé la **Méthode B** (CLI) :

```bash
vercel --prod
```

---

## Récapitulatif des commandes complètes

```bash
# 1. Préparation
cd /Users/diallo/Documents/ISOSET/Portfolio
mv "generated-page (1).html" index.html

# 2. Git
git init
echo -e ".DS_Store\nTODO.md" > .gitignore
git add .
git commit -m "Initial commit"

# 3. GitHub (crée le repo sur github.com d'abord, puis)
git remote add origin https://github.com/DevDiallo/portfolio.git
git branch -M main
git push -u origin main

# 4. Vercel CLI (optionnel mais rapide)
npm i -g vercel
vercel --prod
```

---

## Conseils importants

| Problème                             | Solution                                                                |
| ------------------------------------ | ----------------------------------------------------------------------- |
| L'image ne s'affiche pas             | Vérifie que `image.jpeg` est bien dans le repo (`git add image.jpeg`)   |
| Le nom de domaine est moche          | Sur Vercel → Settings → Domains → tu peux ajouter un domaine perso      |
| Les modifications ne s'affichent pas | Vide le cache du navigateur (Ctrl+F5 ou Cmd+Shift+R)                    |
| Tu veux un domaine personnalisé      | Achète un nom de domaine chez OVH/Namecheap et configure-le dans Vercel |

---

## Architecture du projet final

```
Portfolio/
├── index.html          # Page principale (renommée depuis generated-page (1).html)
├── image.jpeg          # Ta photo de profil
├── cv.pdf              # Ton CV téléchargeable
├── .gitignore          # Fichiers à ignorer par Git
├── DEPLOY_GUIDE.md     # Ce guide
└── README.md           # Description du projet (optionnel)
```

---

Bonne chance pour ton déploiement ! 🚀
