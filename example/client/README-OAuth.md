# Configuration OAuth GitHub (Week 3 Day 1 Exercise)

## Fichiers de configuration

- **settings-code.js** : utilisé par l’exemple "Auth code login" (Authorization Code).
- **settings-implicit.js** : utilisé par l’exemple "Implicit grant login".

Ils sont des copies de `settings.sample.js` avec l’URL d’autorisation GitHub déjà renseignée.

## Configurer le Client ID

1. Aller sur https://github.com/settings/developers
2. "New OAuth App" :
   - **Application name** : `m5-w3-d1-demo` (ou autre)
   - **Homepage URL** : `http://localhost:1234/`
   - **Authorization callback URL** : `http://localhost:1234/`
3. Récupérer le **Client ID** et le coller dans les deux fichiers :
   - `src/settings-code.js` → `export const clientId = 'VOTRE_CLIENT_ID';`
   - `src/settings-implicit.js` → idem

## Lancer le client

```bash
cd example/client
npm install
npm start
```

Ouvrir http://localhost:1234/ et cliquer sur un des boutons : une fenêtre GitHub demandera d’autoriser l’application.

## Auth Code (optionnel : serveur)

Pour que "Auth code login" échange le code contre un token, lancer le serveur avec les variables d’environnement GitHub (Client ID, Client Secret, etc.) :

```bash
cd example/server
npm install
OAUTH_TOKEN_URL=https://github.com/login/oauth/access_token OAUTH_CLIENT_ID=... OAUTH_CLIENT_SECRET=... OAUTH_REDIRECT_URI=http://localhost:1234/ node index.js
```

## Soumission

Publier le lien du dépôt GitHub sur **GAP Week 3 Day 1 Exercise** (avant 22h30 PT).
