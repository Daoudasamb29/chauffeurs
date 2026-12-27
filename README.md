# Chauffeurs — Application chauffeur VTC 🚗

> Espace chauffeur : inscription, mise en ligne, réception des demandes de course, suivi sur carte, historique et revenus.

## ✨ Fonctionnalités

- 🔐 Inscription / connexion chauffeur (session JWT en cookie)
- 🟢 Statut en ligne / hors ligne (`StatusToggle`)
- 🚕 Demandes de course et suivi des courses
- 🗺️ Carte temps réel (Leaflet / React-Leaflet)
- 💰 Compteur de revenus et historique des courses
- 🔌 API typée **tRPC** : auth, chauffeur, courses, revenus
- ☁️ Upload de fichiers via URL présignées S3
- 🐳 Dockerfile fourni

## 🧱 Stack

React · TypeScript · Vite · Tailwind CSS · shadcn/ui · TanStack Query · tRPC · Hono · Drizzle ORM · MySQL · Leaflet · Zod · Vitest

## 🚀 Installation

```bash
git clone https://github.com/Daoudasamb29/chauffeurs.git
cd chauffeurs
npm install
cp .env.example .env      # base de données, JWT, S3, Supabase…
npm run db:push           # schéma Drizzle
npm run dev               # front + API
```

Build et démarrage en production :

```bash
npm run build
npm start
```

## 📁 Structure

```
api/            → serveurs Hono + routeurs tRPC (auth, driver, ride, earnings)
contracts/      → types partagés front/back
db/             → schéma et migrations Drizzle
src/components/ → MapView, RideRequest, RideHistory, EarningsCounter, DriverRegister…
src/pages/      → écrans de l'application chauffeur
```

## 👤 Auteur

**Papa Daouda Samb** — [Portfolio](https://daoudasamb29.github.io/Portfolio/) · devosamb@gmail.com
