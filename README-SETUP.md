# Publish Bipplo's privacy policy on GitHub Pages (free)

This is a standalone website for the Chrome Web Store Privacy practices field. It contains no Bipplo extension source code and requires no Hostinger backend.

## IMPORTANT: Before publishing

1. Open `index.html` in a text editor and replace every instance of `REPLACE_WITH_REAL_CONTACT_EMAIL` with a working email address that you monitor. This is a required publisher action.
2. Review every statement against the actual v1.0.0 extension. Check particularly: third-party AI data handling, optional EEO/disability answers, log retention, payment and analytics being disabled, and the uninstall feedback integration.
3. If `github.com/abhishek6966` is not the intended public publisher link, edit or remove the `header > a` link in `index.html`.
4. The privacy policy and Chrome Web Store Data usage selections must match. Seek legal review if required for your distribution jurisdictions.

## GitHub Pages instructions

1. Sign in to GitHub and create a **new public** repository called `bipplo-privacy`. Keep your extension source repository **private**; only put this static website in the new public repository.
2. Upload only `index.html`, `bipplo-logo.png`, and `icon.png` into the **root** of the new repository. Do not upload this README if you don't want to.
3. In the repository select **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**. Set **Branch: main**, **Folder: /(root)**, then **Save**.
5. Use the actual URL shown under GitHub Pages in Settings. For the GitHub username `abhishek6966` and a repository named `bipplo-privacy`, the EXPECTED URL is:
   `https://abhishek6966.github.io/bipplo-privacy/`
   **This URL is NOT live until you publish the repository and enable Pages.**
6. Open that URL in a signed-out/incognito browser. Confirm the page loads and that the contact email, every logo, and all policy sections work.
7. Paste that **working** URL into **Chrome Web Store Developer Dashboard > Bipplo > Privacy practices > Privacy policy URL** and click **Save draft**.

## Option: publish on your existing website later

When a page at `https://bipplo.com/privacy` actually exists, you can publish the same content there and switch the Chrome Web Store listing URL. You do not need this for the initial launch.

## Do not claim a live URL until tested

The ZIP is a ready-to-customize draft and does not itself publish a website. No accounts, databases, API keys, or subscription services are included.
