# 📖 API Reference — WeatherOnline

Voici la liste des routes disponibles pour récupérer les données météo depuis WeatherOnline.

---

## 🌤️ GET /weather

Récupère la météo d’une ville.

### ▶️ Requête
```
/weather?city={ville}
```

### Paramètre
| Nom | Type | Obligatoire | Description |
|-----|------|-------------|-------------|
| `city` | string | ✔️ | Nom de la ville recherchée |

### Exemple
```
/weather?city=Paris
```

---

## 📥 Exemple de réponse
```json
{
  "city": "Paris",
  "temperature": 12.4,
  "description": "couvert",
  "humidity": 72,
  "wind_speed": 4.2
}
```

---

## ❗ Codes d’erreur

| Code | Description |
|------|-------------|
| 400 | Paramètre `city` manquant |
| 404 | Ville introuvable |
| 500 | Erreur interne |

---

## 🔗 Icône météo
Les icônes correspondent à celles d’OpenWeather :

```
https://openweathermap.org/img/wn/{icon}.png
```

---

C’est tout pour l’API !  
➡️ Continue avec : [Configuration](Configuration) ou [Getting Started](Getting-Started)