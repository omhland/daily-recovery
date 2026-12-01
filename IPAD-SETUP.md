# iPad setup and source checkout

## Install the app for daily use

1. First publish the page at one stable HTTPS address. GitHub Pages sites are public unless you have an eligible Enterprise private-site setup; a private repository alone does not restrict site visitors.
2. On the iPad, open that HTTPS address in Safari.
3. Tap **Share → Add to Home Screen** and add it. Launch the new Home Screen icon. The page uses the iPad's local time for its night/day appearance.
4. Log entries in that same installed app. They are stored in browser storage on that iPad, not in GitHub or the hosting account.
5. In the page, open **Data & backup → Download backup** occasionally. Save the JSON in a private Files/iCloud Drive folder. To restore, use **Restore backup** and select that file. Matching dates are replaced; dates that are only on the iPad remain.

Use the same app address and Home Screen app after code updates. Refresh it after a published update; ordinary code changes at the same address keep the saved entries. Removing the app, clearing Safari website data, changing addresses, or switching browser contexts can make that local copy unavailable. The backup is not encrypted.

## Check out the private source on the iPad

1. Install **Working Copy** from the App Store and sign in to GitHub in the app.
2. In Working Copy, choose **Clone repository**, then select `daily-recovery` from your private repositories.
3. For edits, open the repository's `index.html` in an HTML-capable editor, then return to Working Copy to review, commit, and push.
4. After the change is published, refresh the installed Safari app at its existing HTTPS address.

The Working Copy checkout is the source code. For daily logging, use the installed Safari app; opening a raw local `index.html` from Files is only a preview and does not provide the stable HTTPS app address needed for installable/offline use.

## First setup on the Mac

This project is already initialized and committed locally. After GitHub sign-in is restored, run these commands from this project folder:

```sh
gh auth login --hostname github.com --web
gh repo create daily-recovery --private --source=. --remote=origin --push
```

GitHub sign-in currently needs to be restored on this Mac. The `gh auth login` step opens a browser sign-in. Do not add exported recovery backup files to Git.
