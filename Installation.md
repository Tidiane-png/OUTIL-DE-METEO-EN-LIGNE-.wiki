# ⚙️ Installation — WeatherOnline

Ce guide explique comment installer et lancer **WeatherOnline**, votre outil de météo en ligne, en local ou en production.

---

## 🧰 Prérequis

Avant de commencer, assurez-vous d’avoir :

- **Node.js** (version 18+ recommandée)  
  👉 https://nodejs.org  
- **npm** ou **yarn**  
- Une **clé API météo** (ex : OpenWeatherMap)  
  👉 https://openweathermap.org/api

---

## 📥 1. Cloner le projet

```bash
git clone https://github.com/user/repo.git
cd repo
```

---

## 📦 2. Installer les dépendances

```bash
npm install
```

ou

```bash
yarn install
```

---

## 🔑 3. Ajouter votre clé API

Créez un fichier **.env** à la racine du projet :

```
API_KEY=VOTRE_CLE_API_ICI
BASE_URL=https://api.openweathermap.org/data/2.5
```

> 💡 **IMPORTANT** : Ne partagez jamais votre clé API sur GitHub.  
> Ajoutez `.env` dans votre `.gitignore`.

---

## ▶️ 4. Lancer le projet

### Mode développement :

```bash
npm run dev
```

### Mode production :

```bash
npm run build
npm start
```

---

## 🌍 5. Accéder à l'application

Une fois lancé :

👉 Ouvrez votre navigateur à l’adresse :  
**http://localhost:3000**

---

## ❓ Problèmes courants

| Erreur | Solution |
|-------|----------|
| `API key invalid` | Vérifiez votre fichier `.env` |
| `Cannot fetch weather data` | Vérifiez votre connexion ou l’URL de l’API |
| `npm: command not found` | Installez Node.js / npm |

---

## 🎉 Installation terminée !

Vous pouvez maintenant commencer à utiliser **WeatherOnline** ou poursuivre avec :

➡️ [Configuration](Configuration)  
➡️ [Getting Started](Getting-Started)
