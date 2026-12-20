# Zukhraf Portfolio / premium update

This update uses a dark charcoal, lime and restrained red design.

## Upload to your existing GitHub Desktop repository
1. Extract the **UPDATE** ZIP.
2. Choose Repository > Show in Explorer in GitHub Desktop.
3. Copy **the contents** of the extracted update into the repository root. Replace matching files and keep the existing assets folder.
4. Commit the changes and click Push origin.
5. Open https://minajv06.github.io/Zukhraf/ and hard refresh with Ctrl + Shift + R.

## Enable Send message and the thank-you page
The form works with Formspree, but delivery is NOT activated until you connect your own Formspree form.
1. Create a free form at https://formspree.io and verify its receiving email address.
2. Copy just the ID from the endpoint, e.g. https://formspree.io/f/xyzabcde means `xyzabcde`.
3. Open `site-config.js` and set `formspreeId: 'xyzabcde',` using your real ID. Do not put API secret keys in this public repository.
4. Commit and push that change.
5. Submit a real test message. A successful Formspree response opens `thank-you.html`. A failed submission stays on the form with an error.

Until Formspree is connected, Send message opens an email draft. It does NOT display a fake sent confirmation.

## Content
- The second About photo is restored to the provided smiling snake photo.
- The yellow-shirt photo stays excluded.
- Course program cards are explicitly styled and skills tags use contrast-safe colors.
- The Contact, Certificates and Resume sections remain intact.
- All navigation requires explicit user click.
- No real-world campaign results were invented.
