HEALTHCARE AEO GUIDES: GITHUB PAGES KIT
By Nayananjalee Rajarathna (Queen of AEO)

WHAT IS IN THIS FOLDER
- index.html: home page listing all 8 guides, with an About section
- 8 guide pages (.html), each with links back to nayananjalee.com
- style.css: shared design (navy, cream, gold, coral)
- images/: one 1200 x 630 graphic per page, with EXIF, IPTC and XMP data
  (creator Nayananjalee Rajarathna, credit Queen of AEO, copyright 2026 Queen of AEO, source nayananjalee.com)
- llms.txt, sitemap.xml, robots.txt, .nojekyll

THE SITE ADDRESS
The files are built for this address:
  https://nayananjalee-seo.github.io/healthcare-aeo-guides/
If you use a different repository name, the address changes. Ask Claude to rebuild
the kit for the new name, because sitemap.xml, llms.txt, robots.txt and the schema
in every page contain the full address.

UPLOAD STEPS (WINDOWS, NO SOFTWARE NEEDED)
1. Unzip this file on your PC (right-click the zip > Extract All).
2. Sign in at https://github.com as nayananjalee-seo.
3. Click the + at the top right > New repository.
   Name: healthcare-aeo-guides   Visibility: Public   Click Create repository.
4. On the new repository page click "uploading an existing file".
5. Open the unzipped folder, select everything inside it (Ctrl + A), including the
   images folder, and drag it onto the GitHub page. Click Commit changes.
   Note: Windows hides files starting with a dot. If .nojekyll did not upload,
   click Add file > Create new file, name it .nojekyll, leave it empty and commit.
6. Go to Settings > Pages. Under "Build and deployment", Source: Deploy from a branch,
   Branch: main, folder: / (root). Click Save.
7. Wait 1 to 3 minutes, then open https://nayananjalee-seo.github.io/healthcare-aeo-guides/

AFTER PUBLISHING
- Open a few pages and click the links to nayananjalee.com to check they work.
  The links are normal links with no rel="nofollow".
- Search Console: add a new URL-prefix property for
  https://nayananjalee-seo.github.io/healthcare-aeo-guides/
  Verify it with the HTML file method (upload Google's file to the same repository),
  then go to Sitemaps and submit: sitemap.xml
- Then use URL Inspection > Request indexing for the home page and the 8 guides.
- robots.txt is only read when it sits at the root of a domain. For this address,
  GitHub's own robots rules apply, which allow crawling. If you later use a
  repository named nayananjalee-seo.github.io or a custom domain, the included
  robots.txt (allowing GPTBot, ClaudeBot, PerplexityBot, Google-Extended and others)
  takes effect.
