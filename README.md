# jalgraves.com

A static résumé and project site for Jonny Graves. The homepage uses the supplied illustration at `public/images/welcome-jalgraves-landscape.png`.

## Development

```sh
npm ci
npm run dev
```

Edit `index.html` to update the résumé or links and `src/index.css` to change the styling. The page includes a print stylesheet.

## Production

```sh
npm run build
npm run preview
```

Publish the contents of `dist/` to the static host for `jalgraves.com` with `index.html` as the default document. The homepage, robots file, and sitemap already reference the production domain.
