# 2 Brothers Mobile Home Leveling — website mock-up

One file: `index.html`. No build step. Open it in a browser to preview.

## Things to fill in later
All in `index.html`:
- **Formspree:** at the bottom, in the script, replace `YOUR_FORM_ID` in `const FORMSPREE = "https://formspree.io/f/YOUR_FORM_ID";` with your form ID once Formspree is set up with your Google Workspace email. Until then the form shows a "preview only, nothing was sent" message.
- **Email:** set `const EMAIL = "";` to your new email address. It then shows in the contact section and footer.
- **Services:** edit the `SERVICES` list in the script to add, remove or reword services. The services section, the footer list and the form's dropdown all update from it.
- **Colors:** change the values at the top of the `<style>` block (`--yellow`, `--gold`, `--black`, etc.).
- **Logo:** search for `LOGO PLACEHOLDER` and swap the drawn "2B" badge for your logo image.
- **Photo:** search for `PHOTO PLACEHOLDER` and swap in a photo of Jonathan and Spencer.
- **Story and reviews:** the family story and the three reviews are placeholder text. Replace them with your own words and real customer reviews.

## Put it online (GitHub + Vercel)
1. Create a new repository on GitHub and upload `index.html` (and any logo/photo files) to it.
2. Sign in to Vercel with GitHub, choose **Add New → Project**, pick the repository, and click **Deploy**. No settings to change.
3. Later, add your own domain in the Vercel project's **Settings → Domains**.
