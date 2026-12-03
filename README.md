# TP 6 - Application de vote UM6P

Application Vue 3/Vite et Firebase pour l'authentification des étudiants, l'affichage en direct des événements et le vote unique Oui/Non.

## Installation

1. Créez un projet dans la [console Firebase](https://console.firebase.google.com/), activez **Authentication > Email/Password** et créez une base **Cloud Firestore**.
2. Copiez `.env.example` vers `.env`, puis renseignez les valeurs de la configuration Web Firebase et le domaine universitaire accepté.
3. Installez et démarrez :

```bash
npm install
npm run dev
```

## Données Firestore

Ajoutez des documents dans `events` avec, par exemple :

```js
{
  title: "Concert de fin d'année",
  description: "Un concert pour célébrer la fin de l'année universitaire.",
  date: Timestamp.fromDate(new Date("2026-07-01T18:00:00Z")),
  img: "https://images.unsplash.com/...",
  isFree: true,
  price: 0,
  yesVotes: 0,
  noVotes: 0,
  createdAt: serverTimestamp(),
  updatedAt: serverTimestamp()
}
```

Chaque vote est créé dans la sous-collection `events/{eventId}/votes` sous l'identifiant de l'étudiant. Le client utilise une transaction Firestore pour créer ce vote et incrémenter le compteur concerné. Les règles empêchent toute modification ou suppression d'un vote existant.

## Déploiement Firebase

```bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy --only firestore:rules
npm run deploy
```

Les règles jointes lient l'incrémentation d'un compteur au nouveau vote créé dans la même transaction Firestore : un étudiant ne peut donc pas modifier librement les scores ni voter deux fois.
## Lien du Site Web 
https://tp6-f441a.web.app
