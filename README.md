# Adam Torabi scientific biography

Static site, no dependencies, database, build process or secrets. Open `index.html` locally to preview.

## Deploy
1. Create a new GitHub repository `adam-torabi-bio`. Upload the contents of this folder, not the enclosing folder. `index.html` should be at repository root.
2. In Render choose New > Static Site, connect this repository, use no build command (or `echo Ready` if required), and publish directory `.`. Deploy and open the assigned onrender.com URL.
3. In the static site's Settings > Custom Domains add `bio.adamtorabi.com`. Copy the DNS target that Render gives you.
4. In the authoritative DNS provider (Namecheap if it manages DNS), add a CNAME with host `bio` and target the Render hostname, without `https://` or path. Do not change other records or nameservers. If `bio` already exists, inspect it before replacing it. Verify in Render and wait for HTTPS provisioning.
5. Test the HTTPS URL and optionally submit sitemap.xml in Google Search Console.

Official instructions: https://render.com/docs/static-sites and https://render.com/docs/custom-domains

## Review before publishing
- Review the CV-based biography, especially employment dates, conference role and publication metadata. IEEE chair dates use the supplied certificate.
- Citation counts omitted pending reconciliation. Unconfirmed author matches excluded. No full CV, original certificate photos, contact info, or confidential algorithm details included. Cropped award images are included; inspect before publishing.
- The website is personal, not independent Wikipedia evidence.

## Version 1.1
Added continuing education and Coursera tutoring section, career transition timeline entry, and LinkedIn link. Course details are self-reported pending review. Corrected duplicated publication markup in the section heading.
