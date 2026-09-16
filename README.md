# Status Radar — Public Legal Pages

This directory contains the public Privacy Policy and Terms of Service pages for **Status Radar**, hosted via GitHub Pages.

The App Store requires these to be **publicly accessible URLs** that Apple reviewers can load during submission.

## Files

| File | URL after GitHub Pages is enabled |
|------|-----------------------------------|
| `privacy.md` (renamed to `privacy.md` for Jekyll-rendered Pages) | `https://[YOUR-GITHUB-USERNAME].github.io/[REPO-NAME]/privacy` |
| `terms.md` | `https://[YOUR-GITHUB-USERNAME].github.io/[REPO-NAME]/terms` |
| `index.md` | `https://[YOUR-GITHUB-USERNAME].github.io/[REPO-NAME]/` |

## Deploy Steps

### One-time setup

1. Create a **new GitHub repository** named something like `status-radar-legal`. Keep it public.
   - **Suggested name:** `status-radar-legal`
   - **Visibility:** Public
   - **Do NOT** initialize with README / license / .gitignore (we'll push our own)
2. Push the contents of this directory to the repository's **`gh-pages`** branch.
3. In repo Settings → Pages → Source, choose `gh-pages` branch.
4. Wait 1–2 minutes for Pages to publish.

### Concrete commands

```bash
# Inside this directory
git init
git checkout -b gh-pages
git add .
git commit -m "Initial: Privacy, Terms, index"

# Replace [YOUR-GITHUB-USERNAME] and status-radar-legal
git remote add origin git@github.com:[YOUR-GITHUB-USERNAME]/status-radar-legal.git
git push -u origin gh-pages
```

After pushing, your URLs will be:

- **Privacy:** `https://[YOUR-GITHUB-USERNAME].github.io/status-radar-legal/privacy`
- **Terms:** `https://[YOUR-GITHUB-USERNAME].github.io/status-radar-legal/terms`

### Updating later

Just edit `privacy.md` / `terms.md`, commit, and push to `gh-pages`. Changes go live within ~60 seconds.

## Before Submitting to App Store

Before submission, replace these two placeholders in both `privacy.md` and `terms.md`:

- `[TODO: your-email@example.com]` → your real email address (Apple will mail-test this)

Then update `Status Radar` app's `LegalLinksStore`:

```bash
# Add these to UserDefaults in Xcode console / via Settings screen (when built) or via TestFlight
defaults write -app StatusRadar legal.privacyPolicyURL "https://[YOUR-GITHUB-USERNAME].github.io/status-radar-legal/privacy"
defaults write -app StatusRadar legal.termsOfServiceURL "https://[YOUR-GITHUB-USERNAME].github.io/status-radar-legal/terms"
```

The in-app `Manage → Privacy Policy` and `Terms of Service` rows (added in v1.6.4) will then open these URLs in-app via `SFSafariViewController`.

## App Store Connect

In App Store Connect → App Information, paste these URLs into:

- **Privacy Policy URL:** `https://[YOUR-GITHUB-USERNAME].github.io/status-radar-legal/privacy`

That's the only URL field Apple requires for the submission form. (Terms URL is included for completeness in the App and in this hosting set, but Apple doesn't ask for it in App Store Connect.)
