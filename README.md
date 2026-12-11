# HEVEA — Suivi Mensuel (synchronisé entre appareils)

Suivi des ventes et charges de l'hévéa, saisi mois par mois : une ou plusieurs ventes dans le mois (date, quantité en kg, prix au kg), totaux et prix moyen pondéré calculés automatiquement, charges du mois, marge calculée automatiquement.

## Onglets
- **📅 Suivi mensuel** : un mois à la fois via le sélecteur, avec quantité/prix/charges et les totaux calculés
- **💰 Caisse** : cumul depuis le début, marge du mois affiché, graphiques (ventes en FCFA + quantité en kg sur 12 mois), export/import JSON
- **📜 Historique** : tous les mois renseignés, du plus récent au plus ancien

## Déploiement
```bash
git init
git add .
git commit -m "Premier envoi app hevea"
git branch -M main
git remote add origin https://github.com/isaackoussa/hevea.git
git push -u origin main
```
Puis sur https://app.netlify.com : **Add new project → Import an existing project → GitHub** → choisis le dépôt `hevea`.

## Variables d'environnement à ajouter sur Netlify (indispensable pour la synchro)
Dans **Project configuration → Environment variables** :
- `NETLIFY_SITE_ID` : Site configuration → Site details → Site ID
- `NETLIFY_AUTH_TOKEN` : avatar → User settings → Applications → New access token

Redéploie ensuite (Deploys → Trigger deploy).
