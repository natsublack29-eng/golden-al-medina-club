# Golden AL MEDINA CLUB

Bilingual academy website (Arabic RTL / English LTR), built with HTML, CSS and JavaScript. No build step or package installation is required.

## Run locally

Extract the ZIP and open `index.html` in a browser. Alternatively, from the extracted folder run `python -m http.server 8000` and open `http://localhost:8000`.

## Publish the demonstration on GitHub Pages

1. Create a public GitHub repository named `golden-al-medina-club`.
2. Open the repository, choose **Add file → Upload files** (or **uploading an existing file** for a new empty repository), and upload the extracted contents, including the `assets` folder. `index.html` must be at the repository root, not inside another folder.
3. Commit the files to `main`.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select `main` and `/(root)`, then **Save**.
5. When GitHub finishes deployment, open the URL shown under Pages: `https://YOUR-USERNAME.github.io/golden-al-medina-club/`.

## Website structure

- `index.html`: entry point
- `styles.css`: responsive design, colors and typography
- `app.js`: bilingual content, program data, navigation, forms and interactions
- `assets/logo.webp`: supplied club logo
- `assets/*.svg`: local visual fallbacks for photographs and location illustration
- `.nojekyll`: disables Jekyll processing (optional for this plain static site)

## Replace photographs

The stock photo references are centralized in `app.js`. The `imgUrl(id,w)` function returns a Pexels image URL. To replace images with academy photographs, add the new photos to `assets/` and change the function to use a local mapping, for example:

```js
const localPhotos = {8941573:'football.webp',7045599:'karate.webp'};
const imgUrl = (id,w=1000) => localPhotos[id]
  ? 'assets/'+localPhotos[id]
  : `https://images.pexels.com/photos/${id}/pexels-photo-${id}.jpeg?auto=compress&cs=tinysrgb&w=${w}`;
```

The stock photographs load from Pexels when an internet connection is available. Local illustrated backgrounds display if remote photographs fail. Photo source links are available in the website footer. Video links open the original stock video page.

## Update information

Edit `programs`, `packages`, `faqItems`, `WA` and `MAP` in `app.js`. Arabic and English content is maintained together. The colors and spacing are in the `:root` section of `styles.css`.

## Production checklist

Confirm program ages, package details, coaches, location, competition schedule and approved copy; replace stock imagery with authorized academy media. Confirm the location pin and contact details. The interest form prepares a WhatsApp message containing program preferences only; it does not store applications or send personal information. The administration page operates on sample records in memory. Add a secure backend, access controls, consent process and applicable privacy notices before collecting live enrollment data. Use production hosting and a custom domain for commercial use.
