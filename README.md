# Content hub

One place for articles (from request to published on WordPress), Instagram carousels and stories, monthly analytics, and how-to guides for new interns.

The site has five sections: **Overview**, **Articles**, **Instagram**, **Analytics** and **Guides & settings**.

People sign in with any email (personal is fine) and their own password. To join, they also need the **team password**, which the database itself checks. Everything they add is signed with their name.

The site is plain files hosted free on **GitHub Pages**. The data and the logins live in **Firebase** (Google), on the free plan. No credit card is needed.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website |
| `config.js` | Your Firebase keys and the owner's email (you edit this) |
| `firestore.rules` | The security rules that keep the data private (you paste these into Firebase) |
| `guides/` folder | The how-to PDFs for new interns (optional, see below) |

Until `config.js` is filled in, the site runs in **demo mode**. In demo mode it saves to your own browser only, and the starter team password is `tmagazine`.

---

## Setup (about 20 minutes, once)

### 1. Create the Firebase project
1. Go to <https://console.firebase.google.com> and sign in with any Google account, including your personal one. Your team never needs a Google account, and you can add your editor to the project later so it stays with the team after your internship.
2. **Create a project.** Name it something like `content-hub`. You can turn Google Analytics off.

### 2. Turn on email sign-in
1. In the left menu, open **Build → Authentication → Get started**.
2. Under **Sign-in method**, enable **Email/Password**. Leave "Email link" off, then save.

### 3. Create the database
1. Open **Build → Firestore Database → Create database**.
2. Pick a location close to Dubai, such as a Middle East or Europe region. This can't be changed later.
3. Start in **production mode**.
4. Open the **Rules** tab and delete what's there. Paste in the whole of `firestore.rules`.
5. In the pasted rules, replace `you@example.com` with **your** email, then click **Publish**.

### 4. Connect the website to Firebase
1. Go to **Project settings** (the gear icon) **→ General → Your apps** and click the **Web** icon (`</>`). Register an app with any nickname. You don't need Firebase Hosting.
2. Firebase shows a `firebaseConfig = { ... }` block. Copy its values into `config.js`.
3. In `config.js`, set `ownerEmail` to the same email you put in the rules.

### 5. Put it on GitHub Pages
1. On GitHub, create a new repository (for example `content-hub`).
2. Click **Add file → Upload files** and drag in `index.html`, `config.js` and `README.md`, then commit.
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/content-hub/`.
5. Back in Firebase, go to **Authentication → Settings → Authorized domains** and add `YOUR-USERNAME.github.io`.

### 6. First sign-in (you)
1. Open the site and choose **Create account**. Use your owner email, your name and a password. Leave the team password empty, because you're the owner.
   **Do this right away,** before sharing anything, so nobody else can register your owner email first.
2. Go to **Guides & settings → Team password** and set one.
3. Share the link and the team password with the team. Each person chooses **Create account**, then enters their name, their own email and password, and the team password.

### 7. Bring in your Excel sheets
In **Guides & settings → Import from Excel**, download each current sheet as `.xlsx` or `.csv` and import it. Choose "Articles" for the two request sheets and "Instagram posts" for the carousel plan. For old work that's already out, tick **This is past work** so every row comes in as Published. The hub shows how it matched your columns before it adds anything, and the dates in the sheet decide which month each row lands in.

### 8. Add the guides (whenever they're ready)
In the GitHub repository, create a folder called `guides`. Upload the PDFs with exactly these names:

| Guide | File name |
|---|---|
| How to create a carousel | `guides/how-to-create-a-carousel.pdf` |
| How to draft an article | `guides/how-to-draft-an-article.pdf` |
| How to create a story | `guides/how-to-create-a-story.pdf` |

Once a file is there, its **Open guide** button appears in Guides & settings. Until then it says "Guide not added yet". To replace a guide later, upload a new PDF with the same name.

---

## Running it day to day

- **Months:** Articles, Instagram and Analytics open on the current month. Pick a year and click any month to jump to it. Unfinished work shows whatever month it's from, so nothing open gets hidden. Loading one month at a time keeps the hub inside Firebase's free daily allowance, however many years of content build up.
- **Stages:** articles go Requested → Drafting → Waiting for review → Ready → Published. Instagram posts go Drafting → Waiting for review → Ready → Published. Change the stage from the dropdown on each row, or inside the item. A message with **Undo** confirms every move.
- **Requested by:** every article records who sourced and requested it, which is separate from the author. Each person in the lineup has their own Articles page (click their name next to the months) listing what they've requested, grouped by stage. Add or remove people under **Guides & settings → Requested by**. Removing someone doesn't delete their articles.
- **Drafted by:** each article also records who picked up the request and is drafting it, chosen from a menu. Edit that list under **Guides & settings → Drafted by**. It starts with Hania and Tala.
- **Colours:** every stage has its own colour, shown on each row's left edge and on its stage dropdown: grey for Requested, orange for Drafting, amber for Waiting for review, blue for Ready and green for Published.
- **Urgent:** the flag button on a row (or the Urgent checkbox inside an item) pins it to the top and lists it under **Needs attention** on the Overview.
- **Deleting:** deleting anything shows a message with **Undo** for 8 seconds.

- **Who's in:** the owner and any admins see everyone under **Guides & settings → Who's in the hub**. From there they can remove people or make them admins.
- **Changing the team password** stops new people joining with the old one. It doesn't lock out people already in; remove those individually.
- **Forgotten password:** on the sign-in screen, type your email and tap **Forgot your password?**. Firebase emails a reset link, which sometimes lands in spam.
- **Editing the site later:** change `index.html` on GitHub and commit. The data in Firebase is untouched.
- **Backups:** use **Copy as table** on the Articles and Instagram pages to paste everything into Excel.

## Is it safe that the keys are public?

Yes. A Firebase web config is meant to sit in public website code; it only identifies the project. What protects the data is `firestore.rules`:

- Only signed-in people who joined with the correct team password (or the owner) can read or write anything.
- Nobody can read the team password from the website. The database checks it on the server.
- Only admins can change the team password or remove people.

Note that a free GitHub Pages site needs a public repository, so the site's **code** is visible to anyone. The **data** is not.

Before moving real company material in, check with your editor that using Firebase and GitHub this way is fine under the company's policies.

## Updating the live site without losing anything

Your articles and posts live in Firebase, not in the website files. Replacing `index.html` on GitHub with a new version changes how the site looks and works, but it doesn't touch the data. Everything people have added is still there when the new version loads.

Things to be careful with:
- **Keep `config.js` the same.** If you swap in a different Firebase project's keys, the site connects to a different, empty database. Your data isn't deleted, but you won't see it until you put the original keys back.
- **Only change `firestore.rules` if you mean to.** A mistake there can stop people from reading or saving, but it doesn't delete anything.
- **Back up before big changes:** use **Copy as table** on Articles and Instagram and paste the result into Excel.
- **Undoing a change:** GitHub keeps every earlier version of each file, so you can always go back to the previous `index.html`.
