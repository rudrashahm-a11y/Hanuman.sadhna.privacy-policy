# Hanuman Sadhana: Bhakti, Google Play documents

These files cover the Play Console for the Android app `org.hanumansadhana.app`, version 1.0.1 (version code 2). They were checked against Google's help pages on 28 December 2026.

| File | What it is for |
| --- | --- |
| [index.html](index.html) | The privacy policy as a web page, in English and Hindi. Google needs its public address |
| [console-answers.md](console-answers.md) | The answer to every declaration on the App content page |
| [store-listing.md](store-listing.md) | Name, descriptions, category and pictures, ready to paste |
| [release-steps.md](release-steps.md) | Uploading, the closed test, and applying for production |

Only `index.html` has to be on GitHub. The other three are for reading while you fill in the Console. They hold no passwords or personal details, so they may be public too.

## Put the privacy policy online

1. On GitHub, create a new **public** repository, for example `hanuman-sadhana-privacy`. On a free account GitHub Pages works only for public repositories.
2. Choose **Add file**, then **Upload files**. Drag in the files from inside the `github-upload` folder, not the folder itself, and commit. `index.html` must sit at the top level.
3. Open **Settings**, then **Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`. Save.
4. Wait a few minutes. The address is `https://<your-github-name>.github.io/hanuman-sadhana-privacy/`.
5. Open it in a private browser window. If the policy appears without signing in, paste that address into the Play Console under **App content**, **Privacy policy**.

Use the `github.io` address. A link to the file on `github.com` shows the code, not the page.

**Do not drag the whole project folder onto GitHub.** It contains `android/upload-key.jks`, the key that signs the app. The project's `.gitignore` keeps that file out when you use Git, but it does not protect a drag-and-drop upload.

## Keeping it correct

The page is made from `src/features/privacy/policy.ts`, the same words the app shows under Settings. To change it, edit that file and its date, run `npm run privacy`, upload the new `index.html`, and release a new version of the app so that both say the same.

Change the policy and the Data safety answers **before** adding advertising, analytics, accounts or the shared chanting counter. Each of those sends data, and today every document here says that the app sends none.
