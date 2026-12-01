# Daily Recovery

A static, iPad-friendly daily checklist. No account or server-side database is used for your entries. Daily logs are saved in browser storage on the device. They are not written to this repository or sent to the site host.

## Data stays with the app address

Keep using the same HTTPS app address and browser/Home Screen app when updating the page. That keeps the browser storage origin stable, so normal code updates do not replace your entries. Use **Data & backup → Download backup** regularly. The JSON file contains your logged days and appearance setting. Keep that file somewhere private. **Restore backup** merges dates into the current device and replaces dates that already exist there.

If you clear Safari website data, remove the Home Screen app, switch browsers, or use a different app address, the local data may no longer be available in that app context. Restore from a downloaded backup in that case. The backup file is not encrypted.

## iPad setup

1. Put this repository on GitHub as a **private** repository. Do not commit any downloaded backup files.
2. GitHub Pages needs a hosting plan that supports Pages from a private repository. A private source repository does **not** make its Pages website private: on ordinary personal plans, the published site is public. Do not publish this recovery page at a public address unless you are comfortable with the exercise plan and page content being visible to anyone who finds the URL. Private Pages access is an Enterprise feature.
3. Once an HTTPS app address is available, open it in Safari on the iPad, tap **Share → Add to Home Screen**, then launch it from the Home Screen. The page defaults to night mode and follows the iPad clock in Auto mode.
4. Open **Data & backup → Download backup** periodically. Store the downloaded JSON in a private iCloud Drive folder or another place you control.

For detailed iPad checkout and install steps, see [IPAD-SETUP.md](IPAD-SETUP.md).

## First push from this Mac

This project is initialized and committed locally. Once GitHub sign-in is restored, create the private remote and push it:

```sh
gh auth login --hostname github.com --web
gh repo create daily-recovery --private --source=. --remote=origin --push
```

After pushing, GitHub's repository **Settings → Pages** can be used to configure hosting if the account plan supports it and you accept the public-site visibility described above.
