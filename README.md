# Tiny Tyohaar SEO School

A beginner-friendly SEO learning website using Tiny Tyohaar kidswear as the example. It covers keyword research, product-page optimization, content ideas, technical SEO and Google Analytics 4.

## Publish on GitHub Pages

1. Sign in at https://github.com.
2. Click **+ → New repository**.
3. Name it `tiny-tyohaar-seo-guide`, choose **Public**, then create it.
4. Extract this ZIP file.
5. In the repository choose **Add file → Upload files**.
6. Upload `index.html` and `README.md` from this folder.
7. Click **Commit changes**.
8. Go to **Settings → Pages**.
9. Under **Build and deployment**, select **Deploy from a branch**.
10. Select branch `main` and folder `/ (root)`, then click **Save**.
11. Your URL will look like `https://YOUR-GITHUB-USERNAME.github.io/tiny-tyohaar-seo-guide/`.

## Add Google Analytics 4 (GA4)

1. Visit https://analytics.google.com/ and sign in.
2. Open **Admin** and create an Analytics account/property if needed. Name the property Tiny Tyohaar.
3. Open **Data streams → Web**. Enter the published GitHub Pages URL and create the stream.
4. Copy the **Measurement ID**, which looks like `G-XXXXXXXXXX`.
5. Open the Web stream's **View tag instructions** / **Install manually** and copy the Google tag snippet.
6. In your GitHub repository, open `index.html` and click the pencil icon.
7. Find the `<head>` section near the top. Paste the snippet inside `<head>`, preferably before `</head>`.
8. Replace both placeholder Measurement ID values with your actual ID, then **Commit changes**.
9. Wait for GitHub Pages to publish. Open your live site and check **Google Analytics → Reports → Realtime**.

Typical example (use the exact snippet from your Analytics account if it differs):

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

If no visit appears, check the ID, code placement, latest published commit, browser extensions, tracking protection and consent settings. Realtime can take a short time.

## SEO practice
- Research keywords matching real Tiny Tyohaar products and customer searches.
- Write unique product titles and descriptions.
- Add accurate size, fabric, fit and care information.
- Publish useful festival, occasion-wear and size-guide articles.
- Connect Google Search Console to monitor indexing and search performance.

## Privacy
Use Analytics in line with applicable privacy requirements and Google's policies. Provide an appropriate privacy notice and configure consent where required. Do not collect children's personal information through this learning site.
