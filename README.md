# MerQato Digital site

Static HTML, CSS, JavaScript, and media for the MerQato Digital studio website.

Live site: https://merqato-digital-site.vercel.app

Open `index.html` in a browser for a quick preview, or serve this directory with any static HTTP server. The project has no package dependencies or build step. Deploy the repository root as a static site on Vercel.

To deploy updates with the authenticated Vercel CLI:

```sh
vercel link --yes --project merqato-digital-site --scope palawancollective
vercel deploy --prod --yes --scope palawancollective
```

The inquiry form prepares an email draft in the visitor's email application; it does not submit data to a server.
