# Kharcha: setup (one time, by the owner)

## 1. Google Sheet
1. Create a new Google Sheet. Keep it private; only the script needs it.
2. Extensions > Apps Script. Replace the code with `Code.gs`.
3. In `USERS`, give each person a name and their own long code. You are the one with `superUser: true`. Save.
4. Deploy > New deployment > Web app. Execute as: **Me**. Who has access: **Anyone**.
5. Approve the permissions and copy the URL ending in `/exec`.

After editing the script later: Deploy > Manage deployments > edit > New version.

## 2. Host the app (free, for example GitHub Pages)
1. In `index.html`, paste the URL into `const DEFAULT_API = '';`
2. Upload `index.html`, `manifest.webmanifest`, `sw.js` and both icons to a GitHub repository.
3. Settings > Pages > deploy from the main branch. Share the link.
Do not upload `Code.gs`: it holds your access code.

## 3. Each user
1. Open the link. Android (Chrome): menu > Add to Home screen. iPhone (Safari): Share > Add to Home Screen.
2. Open from the home screen icon, tap the gear, enter your own access code (once).

## Good to know
- Others see home expenses and their own entries. The super user sees everything, split into Home and Personal. Some items are for the super user only. Users edit or delete only their own; the super user can change any and set the budget.
- Give your brother's line `brother: true`. He and you see the Brother share page; only you record contributions.
- To remove someone, delete their line in `USERS` and deploy a new version.
- Demo entries made before connecting a sheet are not copied to it.
- Suited to a family or small team. Every sync reads the whole sheet, so it slows as rows and users grow.
  For hundreds of users or separate logins, move to Firebase or Supabase.
