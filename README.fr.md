# Page musicale météo (Open‑Meteo)

[中文](README.md) | [English](README.en.md) | [Español](README.es.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

Page statique simple utilisant les données météo d'Open‑Meteo.
La page change l'image de fond selon la météo actuelle (ensoleillé/nuageux/pluvieux/neigeux/nuit) et affiche la température/l'humidité/vitesse du vent, avec un lecteur de musique intégré.

## Exécution

### 1) Ouvrir `index.html` directement
Double-cliquez sur `index.html` dans l'explorateur de fichiers (si votre navigateur autorise l'accès aux fichiers locaux).

### 2) Utiliser un serveur local (recommandé)
Depuis le dossier du projet:

```powershell
python -m http.server 8000
```

Puis ouvrez:

```
http://localhost:8000
```

## Fichiers

- `index.html`: Page principale
- `api.txt`: Données mock locales (pour tests hors ligne)
- `wallhaven-*.jpg/png`: Images de fond (une par thème météo)

## Sources des images

Les images de fond proviennent de wallhaven.cc (`wallhaven-*.jpg/png`); respectez leurs conditions d'utilisation ou remplacez-les.

## Source de la musique

Le lecteur intégré est un lien externe vers NetEase Cloud Music (music.163.com); respectez les droits d'auteur et conditions associées.

## Notes

- Les données météo proviennent d'Open‑Meteo (sans clé API requise).
- La page récupère les données en temps réel et change de thème selon la température/l'humidité/l'heure.
