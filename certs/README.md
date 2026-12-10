# certs/

Drop certificate images here. The `Certificates` section of the root `README.md`
references them with relative paths (`certs/<file>.png`), which works both when the
README is viewed on github.com and when the repo is served through GitHub Pages.

## Conventions used by the README section

- One image per certificate.
- Landscape orientation, roughly 1200x850 px, so all cards line up. If your
  certificates are different sizes, set an explicit `width` per `<img>` tag
  (they already each carry `width="300"`, which keeps rows even).
- PNG or JPG both work. Keep each file under ~1 MB so the page stays fast.
- Name files after the certificate, e.g. `deeplearning-ai-rag.png`.

## To add a certificate

1. Put the image in this folder and commit it.
2. Open `README.md`, find the `### Certificates` section.
3. Copy one `<td>...</td>` block and edit: the `href` (verification link, or
   remove the `<a>` if there is none), the `src` file name, `alt`, the bold
   name, and the `Issuer · Year` line.
4. Two `<td>` blocks per `<tr>` row; add another `<tr>` when you need more.

Note: GitHub Pages currently serves this repo's README at the site root because
there is no `index.html`. If you later add one, the README stops being the site
root page — the `certs/` images stay reachable either way.