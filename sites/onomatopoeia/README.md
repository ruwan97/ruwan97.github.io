# Japanese Onomatopoeia web app (built files)

Built output of `webapp/` from the private repo ruwan97/Onomatopoeia-Japanese-App, deployed to the
second Firebase Hosting site **japanese-onomatopoeia** in project `ruwan-chamikara`
→ https://japanese-onomatopoeia.web.app

It lives here so it can reuse this repo's `FIREBASE_SERVICE_ACCOUNT` secret.
Workflow: `.github/workflows/deploy-onomatopoeia.yml` (runs when this folder changes, or manually).

To update: in the app repo run `cd webapp && npm run build`, then replace `public/` here with `webapp/dist/`.
This folder is not part of the portfolio site build.
