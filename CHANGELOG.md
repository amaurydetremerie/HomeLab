# Changelog

## v2026.12.31-8d2e675

### Traefik
- Adresse dédiée par nœud pour AdGuard et Traefik

## v2026.12.30-924fe64

### Dépendances
- Open WebUI mis à jour en 0.14 (slim)
- HLabMonitor mis à jour en 0.0.23
- FlareSolverr épinglé

## v2026.12.30-093788d

### Dépendances
- Graylog mis à jour vers 7.2

## v2026.12.30-4a7e501

### Mises à jour

- Graylog 7.1

## v2026.12.30-2c19ce8

### Dépendances

- Graylog 7.0

## v2026.12.30-cf97843

### Dépendances

- MongoDB 8
- Graylog 6.3
- Grafana 13
- Vault 2.2

## v2026.12.30-2835613

### Correctifs

- **Monitoring** : rendu des CRDs Prometheus via Helm au lieu du plugin Vault

## v2026.12.30-b700a65

### Dépendances
- Mise à jour de toutes les dépendances sans contraintes de chemin de mise à niveau

## v2026.12.30-c950cd9

### Nouvelles fonctionnalités

- **Renovate** : suivi de tous les dépôts, mises à jour par étapes, alertes Discord
- **K3S** : arrêt gracieux des nœuds et désactivation du swap
- **Arr** : migration Jellyseerr → Seerr, limitation des logs Docker

### Corrections

- **TrueNAS** : adaptation à l'API v25.10 et v25.04, conservation du token Semaphore CI
- **LLDAP** : accès exclusif via WireGuard, réduction des logs
- **Ansible** : pinning des collections sur des tags GitHub exacts

## v2026.12.30-75f4cc0

### Réseau
- DNS public pour les clients WireGuard
- Traefik-Edge : équilibrage entre les tunnels (p2c)

### Stockage
- PBS : rétention déclarée, OpenIPMI désactivé
- NFS Proxmox épinglé à v4.2

### Infrastructure
- K3S : limitation de l'utilisation disque
- JellyGlance migré vers la nouvelle image
- Site.yml : snapshots TrueNAS et notifications Proxmox

### CI/CD
- Renovate : exécution Gitea-only avec token valide
- CI : validation multi-commits et correction du filtre Traefik

### Documentation
- Home Assistant : playbook en préparation

## v2026.12.29-56cfd50

### K3S
- Mise en conformité de CoreDNS et Prometheus avec la nouvelle topologie réseau
- Correction de la registry et StorageClass déployées

### Alerting & Monitoring
- Alertes par email pour les défaillances Proxmox et PBS
- Limitation de la taille et de la rétention des logs

### Réseau
- Basculement du trafic entre les tunnels Wasp et Flash sur le VPS
- Partage des IPs de passerelle entre les deux nœuds avec keepalived
- DNS : chaque AdGuard utilise les deux résolveurs Unbound
- Tailscale : forwarding de ports vers Hades avec iptables
- Suppression d'AdGuard et Unbound du VPS

### Traefik
- Nettoyage des configurations dynamiques absentes du dépôt

### Proxmox & PBS
- Token d'audit en lecture seule pour Proxmox
- Mise en conformité des définitions Flash et Wasp avec les guests en production
- Correction des commandes proxmox-backup-manager et permissions des tokens
- Provisionnement idempotent des LXC, ISO et stockage

### Gitea & Services
- Préservation des secrets générés lors du déploiement app.ini
- Correction du login JellyGlance et conservation des paramètres Prowlarr
- Source apt deb822 pour Jellyfin
- Authelia : historique de connexion de 30 jours et cache Basic Auth

### TrueNAS
- Gestion des partages, snapshots et réplication vers Hades

### Sécurité
- Suppression des règles UFW non déclarées en Ansible
- Activation des mises à jour Debian automatiques partout

### Ansible & Automation
- Réécriture du playbook de mise à jour
- Escalade de privilèges explicite
- Arrêt du déploiement automatique des playbooks Proxmox en CI

### Documentation
- Mise à jour des notes routeur, DNS et Tailscale

## v2026.12.04-0f38990

### Speedtest Exporter
- Ajout de cache pour les résultats

### Applications
- Ajout de Bazarr
- Ajout de LiteLLM

### Nextcloud
- Mise à jour de la configuration, du cron et du deployment

### LiteLLM
- Support Chat Completions API
- Support des fournisseurs LLM personnalisés
- Configuration des modèles (Groq, OpenRouter)
- Ajout d'un bypass d'authentification
- Adaptation des health checks

### Infrastructure
- Correction du support multi-origin
- Adaptation de l'entrypoint
- Mise à jour de MySQL 9.7.4
- Mise à jour du cron

## v2026.08.25-4fa4dd7

### Nouvelles applications
- Jellyglance ajouté au stack ARR avec configuration Traefik et Docker Compose

## v2026.07.14-9c1d846

### Monitoring

- Mise à jour des cibles de scrape Prometheus : ajustement des adresses IP des appareils (APC, P1, Shelly)
- Ajout de Hue dans le monitoring Prometheus

## v2026.07.14-1794e90

### Nettoyage

- Suppression d'une configuration relabel oubliée dans Prometheus

## v2026.07.14-f0c1803

### Infrastructure Proxmox
- Mise à jour des configurations Flash et Wasp
- Améliorations de la provisioning des VMs/LXC

### Services *arr (Sonarr/Radarr/Lidarr)
- Nouveau stack complet : playbook `arr.yml`, host_vars, et configuration Docker Compose
- Intégration Traefik pour exposition externe
- Templates : config homer, routeur ebook, worker KCC

### Qualité de service
- Amélioration configuration qBittorrent (Ansible + Traefik)
- Mise à jour de la configuration Authelia

### Monitoring & Observabilité
- Reconfiguration scrapes Prometheus
- Mise à jour HLabMonitor

### Cleanup K3S
- Suppression application Prowlarr (migré vers stack ARR)

### Infrastructure générale
- Ajout requirements Ansible manquants
- Mise à jour .gitignore
- Documentation mise à jour (NEXT_STEPS.md)

## v2026.06.13-0f9cf5c

### Déprécations
- Webhook déprécié

### Suppressions
- Dossier `script/` supprimé

## v2026.06.13-544df48

### Infrastructure
- GPU retiré du nœud Flash
- Ollama supprimé

## v2026.06.07-e885705

### Outils K3S
- Mise à jour de la version Termix

## v2026.06.07-9aa9f3e

### Infrastructure K3S

- Ajout de Termix avec deployment, ingress, et volumes persistants

## v2026.06.07-d699a97

### VPS & Réseau
- Mise à jour du nouveau VPS
- Ajout d'un watchdog pour le VPN

### Monitoring
- Mise à jour des configurations de monitoring

### Applications
- Désactivation de l'application de synchronisation

### Tâches planifiées
- Ajustement du spacing des tâches cron

## v2026.05.25-0f9cb29

### Monitoring

- Suppression des targets Prometheus redondantes ou inutilisées (ollama, k3s publiques, pve local, adguard VPS, prowlarr, hlabmonitor)
- Simplification des ingress : HLabMonitor et Prowlarr au seul domaine `.k3s.wiserisk.home` (suppression des `.k3s.wiserisk.be`)
- Retrait du target `pve-local` dans HLabMonitor

### Observabilité

- Ajustement des timeouts Blackbox

### Documentation

- Mise à jour du CLAUDE.md

## v2026.05.25-52e2b39

### CI/CD

- Amélioration du système de détection des changements dans les workflows Gitea Actions pour inclure les playbooks Ansible Traefik

### Infrastructure

- Ajout des dépendances `iptables` et `iptables-persistent` au playbook Traefik
- Correction de la sauvegarde des règles iptables avec création préalable du répertoire `/etc/iptables`

## v2026.05.25-5d82dc7

### Réseau Traefik
- Ajout de la règle MASQUERADE iptables (10.100.0.0/24 → 10.0.0.0/24) pour les nœuds gateway
- Sauvegarde automatique des règles iptables

### Monitoring
- Suppression du mode `hostNetwork` pour Blackbox Exporter

## v2026.05.25-b36fac5

### DNS

- Préparation du forwarder DNS pour AdGuard Flash (configuration commentée prête pour le déploiement)

## v2026.05.25-af6292a

### Monitoring

- CoreDNS : mise à jour du serveur DNS forwarder (10.0.0.181)
- Blackbox Exporter : activation du mode `hostNetwork` pour accès réseau direct

## v2026.05.25-2e3310d

### Applications
- Déploiement de it-tools dans K3S (application, service, ingress et ArgoCD)

### Infrastructure
- Mise à jour Prometheus scrape configuration
- Ajustements ingress it-tools

### CI/CD
- Correction de l'utilisation de `event.before` pour diff complet dans monitoring-check
- Optimisation des workflows Gitea Actions (changelog.yml)
- Mise à jour de l'action claude-prompt

Généré automatiquement à chaque push sur `main` via Gitea Actions + Claude.