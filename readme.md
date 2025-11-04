# Awesome Media Server

Serveur multimédia complet utilisant Docker Compose avec Jellyfin, Jackett et Deluge.

## Description

Ce projet configure un serveur multimédia automatisé avec :
- **Jellyfin** : Serveur multimédia pour diffuser vos films et séries
- **Jackett** : Proxy pour les trackers de torrents
- **Deluge** : Client BitTorrent

## Prérequis

- Docker et Docker Compose installés
- Ports 8096, 8112, 9117 disponibles

## Installation

1. Clone ou télécharge ce projet dans le dossier `/projects` de ta VM vagrant
2. Lance / provisionne ta VM vagrant et positionne-toi dans setup
3. Lance les services :
   ```bash
   docker-compose up -d
   ```

## Accès aux services

- **Jellyfin** : http://<IP_VM_VAGRANT>:8096
- **Deluge** : http://<IP_VM_VAGRANT>:8112
- **Jackett** : http://<IP_VM_VAGRANT>:9117

## Configuration

Les fichiers de configuration et les médias sont stockés dans :
- `./jellyfin/config/` - Configuration Jellyfin
- `./jellyfin/cache/` - Cache Jellyfin
- `./jackett/config/` - Configuration Jackett
- `./media/` - Dossier des médias téléchargés

## Utilisation

1. Configure Jackett avec tes trackers préférés
2. Configure Deluge pour télécharger dans le dossier `/downloads`
3. Ajoute le dossier `/media` comme bibliothèque dans Jellyfin
4. Profite de tes médias !

## Tips de Joachim

- Pense à regarder les images de config (dans `./config-images`)
- Lance chaque service 1 à 1
- Modifie le rafraichissement des répertoires via : `./jellyfin/config/ScheduledTasks`
- N'oublie pas de :

```bash
vagrant up
vagrant provision
```

## Arrêt des services

```bash
docker compose down
```
