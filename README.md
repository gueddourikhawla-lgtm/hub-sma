# Hub SMA — Ressource interactive sur les Systèmes Multi-Agents

Dashboard web pédagogique consacré aux **systèmes multi-agents (SMA)** et à l'**intelligence artificielle distribuée** : concepts fondamentaux, types d'agents, plateforme JADE, communication entre agents et IA agentique.

**Site en ligne :** https://hub-sma.vercel.app
**Projet associé :** [Hub RL](https://hub-rl.vercel.app) — Reinforcement Learning.

## Concept

Centraliser des ressources claires et structurées sur les SMA dans une plateforme visuelle et interactive, utilisable comme référence personnelle et partageable avec d'autres étudiants.

## Fonctionnalités

- 6 chapitres complets sur les concepts essentiels des SMA.
- Schémas et visualisations interactifs.
- Interface sombre moderne, responsive.
- Navigation par menu entre les chapitres.

## Contenu

| Chapitre | Thème | Sujets |
|---|---|---|
| I | Introduction | IA distribuée, évolution de l'IA, définition des SMA, applications |
| II | Agents | Autonomie, perception, action, communication, modèle EIO |
| III | Types d'agents | Agents réactifs, agents avec état, agents cognitifs (BDI) |
| IV | JADE | Architecture, AMS et DF, communication ACL/FIPA |
| V | Communication | Stigmergie, télémétrie, FIPA-ACL |
| VI | Agentic AI | IA générative, prompt engineering, RAG, ReAct, LangChain vs LangGraph, MCP |

## Technologies

- React 18 et Vite 5
- Tailwind CSS 3
- Lucide React (icônes)
- Déploiement : Vercel

## Structure du dépôt

```text
hub-sma/
├── index.html
├── public/
├── src/
│   ├── App.jsx
│   ├── components/
│   ├── main.jsx
│   └── index.css
├── package.json
├── vercel.json
└── vite.config.js
```

## Installation et lancement

Prérequis : Node.js et npm.

```bash
git clone https://github.com/gueddourikhawla-lgtm/hub-sma.git
cd hub-sma
npm install
npm run dev
```

Autres scripts disponibles : `npm run build` et `npm run preview`.

## Limites

- Ressource pédagogique de présentation des concepts ; le dépôt ne contient pas d'implémentation JADE ou multi-agents exécutable.
- Les sujets d'IA agentique évoluent vite : vérifier les documentations officielles pour les versions récentes.

## Auteure

Khawla Gueddouri — élève ingénieure en Robotique et Objets Connectés (ENIAD, Berkane).
