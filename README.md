# Bot Fencive — Landing page vocale

Page web statique (un seul fichier `index.html`) avec un bouton **« Tester le bot »** qui ouvre un mode vocal type ChatGPT : une orbe animée qui écoute, transcrit, et lit la réponse à voix haute.

Le front appelle ton webhook n8n existant :
`POST http://localhost:5678/webhook/voice-bot-fencive` → renvoie `{ transcription, reponse, audio_base64 }`.

---

## 1. Tester en local (le plus simple)

Un navigateur bloque le micro sur un fichier ouvert en `file://`. Sers la page via un petit serveur local :

```bash
cd bot-fencive
python -m http.server 8000
```

Puis ouvre **http://localhost:8000** dans Chrome. Comme la page ET n8n sont en `localhost`, aucun souci de CORS ni de HTTPS.

> Astuce : `localhost` est considéré « sécurisé » par Chrome, donc le micro fonctionne même en HTTP.

---

## 2. Héberger sur GitHub Pages

1. Crée un dépôt GitHub (ex. `bot-fencive-front`).
2. Ajoute le fichier `index.html` à la racine.
3. Dépôt → **Settings → Pages** → *Source* = `Deploy from a branch` → branche `main`, dossier `/ (root)` → **Save**.
4. Au bout d'une minute, ta page est en ligne sur `https://<ton-pseudo>.github.io/bot-fencive-front/`.

### ⚠️ Important : localhost + HTTPS

La page GitHub Pages est servie en **HTTPS**, mais ton bot tourne en `http://localhost:5678`. Conséquences :

- **Ça ne marche que sur TA machine** (celle où n8n tourne). Chrome autorise `http://localhost` depuis une page HTTPS — un visiteur lambda n'a pas ton n8n, donc ça ne marchera pas pour lui.
- Il faut **activer le CORS** sur le webhook n8n (voir §3).

Pour ouvrir le bot au public, il faudrait exposer n8n derrière un domaine/tunnel **HTTPS** (ex. Cloudflare Tunnel, ngrok, ou un n8n hébergé), puis coller cette URL via le bouton **⚙︎ Configurer** de la page (mémorisé dans le navigateur).

---

## 3. Activer le CORS sur le webhook n8n

Sans ça, le navigateur bloque la lecture de la réponse (`Connexion impossible`).

1. Ouvre le workflow **« Bot Fencive - Voix (entrée vocale) »**.
2. Ouvre le nœud **Webhook** → section **Options** → **Add option** → **Allow Origins (CORS)**.
3. Mets `*` (tout autoriser, pratique en démo) ou ton origine exacte, p. ex. `https://<ton-pseudo>.github.io`.
4. **Publie** le workflow.

n8n gère alors automatiquement la requête de pré-vérification (OPTIONS) et ajoute l'en-tête `Access-Control-Allow-Origin` à la réponse.

---

## 4. Configurer l'URL du webhook depuis la page

Bouton **⚙︎ Configurer** (en haut à droite ou dans le mode vocal) : colle l'URL de ton webhook. Elle est enregistrée dans le navigateur (`localStorage`). Valeur par défaut : `http://localhost:5678/webhook/voice-bot-fencive`.

---

## 5. Notes techniques

- **Enregistrement** : le navigateur capture en `audio/webm` (Opus). Le service Whisper (via ffmpeg) le transcode sans problème. Si jamais la transcription échoue, on pourra ajouter une conversion WAV côté navigateur.
- **Détection de fin de parole** : automatique (silence ~1,1 s après le début de la parole). Bouton **« J'ai fini de parler »** pour envoyer manuellement.
- **Lecture** : `audio_base64` (WAV) est décodé et joué ; l'orbe pulse au rythme de la voix.
- **Aucune dépendance externe** : tout est dans `index.html` (HTML + CSS + JS), idéal pour GitHub Pages.

---

## Personnalisation rapide

- Couleurs : variables CSS en haut du fichier (`--primary`, `--primary-2`, `--bg`…).
- Textes : section `hero` et `features` dans le HTML.
- Réglages de détection vocale : constantes `SILENCE_MS`, `SPEECH_THRESH`, `MAX_LISTEN_MS` dans le `<script>`.
