# SHIFU VPN v3.0.0 - Fast & Secure VPN Client

[![Version](https://img.shields.io/badge/Version-3.0.0-blue)]()
[![Flutter](https://img.shields.io/badge/Flutter-3.24+-02569B?logo=flutter)](https://flutter.dev)

**SHIFU VPN** est une application VPN professionnelle (SSH-Payload & SlowDNS) avec panel d'administration.

## Créateur / Support

- **WhatsApp** : +237654145540
- **Canal Telegram** : https://t.me/SHIFU_VPN2

## Nouveautés

1. **Import de token admin** : collez un token `shifu://config/...`, `ssh://...` ou JSON fourni par l'administrateur (menu ⋮ → Importer le token admin).
2. **Changement de langue** : Français / English (menu ⋮ → Langue / Couleur).
3. **Changement de couleur** : 6 thèmes (Rose, Bleu, Vert, Violet, Orange, Turquoise).
4. Activation par ID appareil via le Panel Admin (Firebase).
5. Notifications d'expiration, quota et broadcast GitHub.

## Build

### Android (Flutter)
```bash
flutter pub get
flutter build apk --release
```

### Web / Panel Admin (React + Vite)
```bash
npm install
npm run build
```

## Panel Admin

Voir `PROCEDURE_PANEL.md` pour la procédure complète de création du panel.

## Structure

- `lib/main.dart` — Application Flutter Android
- `src/` — Interface web + Panel Admin (React)
- `src/components/VpsAdminPanel.tsx` — Panel de gestion des clients
- `public/broadcast.json` — Notifications push via GitHub
- `public/app-update.json` — Détection de nouvelles versions
