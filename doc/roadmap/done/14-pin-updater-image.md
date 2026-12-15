---
plan:
  id: "14"
  name: 14-pin-updater-image.md
  link: https://github.com/Exe64/excalidraw-unchained/blob/main/doc/roadmap/done/14-pin-updater-image.md
status: done
date: 2026-12-15
description: >
  Permettre d'épingler l'image du service updater (UPDATER_IMAGE) et recommander
  l'épinglage par digest dans le README.
priority: medium
complexity: XS
intent: null
issue:
  id: 14
  url: https://github.com/Exe64/excalidraw-unchained/issues/14
---

# [📌] Plan #14 - Pin Updater Image

## Objectif

Le service `updater` détient le socket Docker et tournait sur `latest` : qui publie
une image `latest` obtient la machine au prochain `docker compose pull`. Permettre
de l'épingler, sans rien changer pour les installations existantes.

## Périmètre

### Inclus

- `docker-compose.yml` : `image: ${UPDATER_IMAGE:-ghcr.io/exe64/excalidraw-unchained:latest}`.
- README : recommander l'épinglage par digest, distinguer `UPDATER_IMAGE` de `UPDATE_IMAGE`.

### Hors scope

- Image de l'application (mise à jour par l'updater).
- Mettre à jour le digest à chaque version publiée (choix de Ju, 2026-12-15 : variable et doc plutôt qu'un digest figé dans le dépôt).

## Étapes

- [x] Étape 1 — Compose et README (XS · standard → Sonnet)
- [x] 🧪 Tests — Rédiger et exécuter la procédure de test (avant-dernière étape, obligatoire)
- [x] ✅ Validation — Vérifier les résultats des tests et clôturer (dernière étape, obligatoire)

## Tests

| Date | Test | Attendu | Observé | Verdict |
|------|------|---------|---------|---------|
| 2026-12-15 | T1 — Compose par défaut | `docker compose config -q` sans erreur ; updater sur `latest` | Aucune erreur ; image par défaut inchangée | ✅ |
| 2026-12-15 | T2 — Variable | `UPDATER_IMAGE=x/y:z@sha256:abc COMPOSE_PROFILES=updater docker compose config` : l'updater prend la valeur, l'application non | updater `x/y:z@sha256:abc`, application `…:latest` | ✅ |
| 2026-12-15 | T3 — En production | vps-ovh-apps : updater sur `1.0.1@sha256:140b1eeb…`, `GET /status` sans jeton = 401 | Constaté par le plan #30 d'infra-vps (Compose local, même effet) | ✅ |
