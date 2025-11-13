// generate_cosmic_brewery_V3.js
// Final, Feature-Rich Generator for the "Cosmic Brewery" static site.
// Features: 150 Articles, Real Images (requires internet), GA4, Disqus.
// Usage: node generate_cosmic_brewery_V3.js

const fs = require('fs');
const path = require('path');
const https = require('https'); 

const ARTICLE_COUNT = 150;
const IMAGE_COUNT = 30; // 30 unique images
const GA4_ID = 'G-XXXXXXXXXX'; // REPLACE with your actual GA4 ID
const DISQUS_SHORTNAME = 'cosmic-brewery-demo'; // REPLACE with your actual Disqus shortname

const OUT = path.join(__dirname, 'cosmic_brewery_site');
if (!fs.existsSync(OUT)) fs.mkdirSync(OUT, { recursive: true });

const IMG_DIR = path.join(OUT, 'images');
if (!fs.existsSync(IMG_DIR)) fs.mkdirSync(IMG_DIR, { recursive: true });

// ----- Utilities -----
function safe(text) {
  return (text || '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}
function write(p, content) {
  fs.writeFileSync(path.join(OUT, p), content, 'utf8');
}
function writeRaw(fp, content) {
  fs.writeFileSync(fp, content, 'utf8');
}

// ----- Image Fetching Utility -----
function fetchAndSaveImage(url, filePath) {
  return new Promise((resolve, reject) => {
    https.get(url, (response) => {
      if (response.statusCode >= 300 && response.statusCode < 400 && response.headers.location) {
        return fetchAndSaveImage(response.headers.location, filePath).then(resolve).catch(reject);
      }
      if (response.statusCode !== 200) {
        return reject(new Error(`Failed to fetch image. Status Code: ${response.statusCode}`));
      }
      const fileStream = fs.createWriteStream(filePath);
      response.pipe(fileStream);
      
      fileStream.on('finish', () => {
        fileStream.close();
        resolve(filePath);
      });
      fileStream.on('error', (err) => {
        fs.unlink(filePath, () => {});
        reject(err);
      });
    }).on('error', (err) => {
      reject(err);
    });
  });
}

// ----- 1) Create Real Placeholder Hero Images (JPEG) -----
const IMAGE_PROMISE = [];
for (let i = 1; i <= IMAGE_COUNT; i++) {
  const fname = `hero_${String(i).padStart(3, '0')}.jpg`;
  const filePath = path.join(IMG_DIR, fname);
  const unsplashUrl = `https://source.unsplash.com/random/1400x700/?cosmology,nebula,galaxy&sig=${i}`; 
  console.log(`- Fetching image ${i}/${IMAGE_COUNT}...`);
  IMAGE_PROMISE.push(fetchAndSaveImage(unsplashUrl, filePath));
}

// Async wrapper for site generation
async function generateSite() {
  try {
    await Promise.all(IMAGE_PROMISE);
    console.log(`Successfully downloaded ${IMAGE_COUNT} real JPEG images.`);
  } catch (error) {
    console.error(`\nERROR: Could not fetch all images. Proceeding (check internet connection):\n`, error.message);
  }
  
  // ----- 2) Titles / topics list (150 items) -----
  const baseTopics = [
    "JWST early massive galaxies","Fuzzy dark matter implications","Primordial black holes revisited","Population III star signatures",
    "Resolving the Hubble Tension","Multiverse scenarios and testability","Loop quantum cosmology models","Primordial gravitational waves searches",
    "Large-scale cosmic web mapping","Dark energy dynamics and equation of state","Galaxy formation in overdense regions","Supermassive black hole seeds",
    "Reionization timeline constraints","21-cm cosmology prospects","Cosmic microwave background anomalies","Modified gravity vs dark matter",
    "Axion dark matter detection strategies","Neutrino masses and cosmology","High-redshift quasar formation","Cosmic voids as cosmological probes",
    "Early black hole growth mechanisms","Starburst galaxies in the early universe","Dust formation at high redshift","Metal enrichment of the intergalactic medium",
    "Gravitational lensing systematics","Galaxy merger rates over cosmic time","Simulating baryonic feedback","Dark sector interactions",
    "Primordial non-gaussianity constraints","Cosmic birefringence searches","Small-scale structure problems","Warm dark matter constraints",
    "Galaxy rotation curves at high z","High-energy transients and cosmology","Cosmic-ray feedback in galaxies","Formation of globular clusters early",
    "Hydrodynamic instabilities in protogalaxies","Exotic inflationary scenarios","String cosmology phenomenology","Brane-world cosmologies",
    "Entropy production in the early universe","Thermal histories and decoupling","Dark radiation constraints","Phase transitions in the early universe",
    "Topological defects and observables","Spectral distortions of the CMB","Black hole - galaxy coevolution","Interstellar medium at z>6",
    "Tidal disruption events at high redshift","Feedback-regulated star formation","Cosmological parameter degeneracies","Cross-correlation cosmology",
    "Machine learning in cosmology","Citizen science projects in astronomy","Multi-messenger cosmology","Galaxy cluster mass calibration",
    "Sunyaev–Zel'dovich effect mapping","Fast radio bursts as cosmological probes","Intergalactic magnetic fields","Cosmic dawn observational strategies",
    "Neutral hydrogen tomography","Chemical tagging of early stars","High-z supernova rates","Spectroscopy of faint galaxies","Photometric redshift challenges",
  ];

  const titles = [];
  let counter = 1;
  while (titles.length < ARTICLE_COUNT) {
    const base = baseTopics[(counter-1) % baseTopics.length];
    titles.push(`${base.charAt(0).toUpperCase()+base.slice(1)} — Deep Analysis #${counter}`);
    counter++;
  }

  // Content generation pools
  const theoryPool = [
    "Exploring the $\\Lambda$CDM Model: Deviations and Refinements",
    "The Case for $\\lambda$: Investigating Dark Energy Candidates",
    "Non-Gaussianities: Signatures of Exotic Inflationary Potentials",
    "Alternative Gravity: Tensor-Scalar Theories and Screening Mechanisms",
    "Primordial Magnetic Fields: Generation and Cosmological Effects",
    "String-Inspired Compactifications and Dimensionality in the Early Universe"
  ];
  const observationPool = [
    "New Constraints from Planck and ACT Data",
    "Telescope Survey Results: Deep Field Statistics and Completeness",
    "High-Redshift Quasars as Probes of Reionization",
    "Gravitational Wave Events and the Hubble Constant Measurement",
    "Cosmic Voids and the Limits of the Standard Model"
  ];
  const sentencePool = [
    "Observational campaigns have produced high signal-to-noise datasets that constrain competing models.",
    "Spectroscopic follow-up provides critical redshift confirmation and chemical composition details.",
    "Cross-correlation with lensing and photometric catalogs isolates systematics and strengthens results.",
    "Simulations with refined baryonic physics begin to reproduce some of the surprising features.",
    "Alternative dark-matter candidates can alter small-scale structure and early collapse rates.",
    "Instrumental calibrations and pipeline reproducibility remain essential to validate high-redshift results.",
    "Joint analyses across telescopes reduce degeneracies and highlight emergent patterns in the data.",
    "Theoretical exploration of non-standard inflationary dynamics offers several testable signatures.",
    "Population III star yields inform early chemical enrichment and later stellar population formation.",
    "Next-generation surveys will decisively improve constraints across several open questions."
  ];

  function pick(arr, n) {
    const out = [];
    for (let i=0;i<n;i++) out.push(arr[Math.floor(Math.random()*arr.length)]);
    return out.join(' ');
  }
  function pickHead(arr) {
    return arr[Math.floor(Math.random()*arr.length)];
  }

  // ----- 3) Build 150 article pages -----
  const categories = ["Observations","Theory","Dark Matter","Early Universe","Black Holes","Large-Scale Structure","Instrumentation","Data & Methods","Cosmology Puzzles","Simulations"];
  const articlesMeta = [];

  for (let i=0;i<ARTICLE_COUNT;i++) {
    const id = `a${String(i+1).padStart(3,'0')}`;
    const title = titles[i];
    const category = categories[i % categories.length];
    const img = `images/hero_${String(((i % IMAGE_COUNT)+1)).padStart(3,'0')}.jpg`;
    const excerpt = title.replace(/\s*—.+$/,'') + " — concise expert analysis and summary.";

    // Compose enhanced multi-section article
    const summary = `<p><strong>Summary:</strong> ${safe(title)} — this piece examines recent observations, competing theoretical interpretations, and the evidence that will inform next-generation tests of cosmological models.</p>`;
    const section1 = `<h2>${pickHead(observationPool)}</h2><p>${pick(sentencePool, 3)} Observations are tightening the allowed parameter space for dark energy and dark matter dynamics, pointing to potential cracks in the standard model.</p>`;
    const section2 = `<h2>${pickHead(theoryPool)}</h2><p>${pick(sentencePool, 4)} Theoretical models suggest that a non-zero neutrino mass or a dynamical dark energy component could explain the observed large-scale structure clustering statistics.</p>`;
    const section3 = `<h2>Implications for Future Missions</h2><p>${pick(sentencePool, 3)} Confirmation of these interpretations would restructure formation timelines for galaxies, modify parameter constraints, and guide future instrument design and mission profiles.</p>`;
    const further = `<p><strong>Further reading:</strong> Selected reviews and survey papers are recommended for readers wishing deeper technical detail.</p>`;
    const refs = `<p><em>References:</em> Primary literature (ApJ, MNRAS, A&A), preprints (arXiv), and major survey technical papers.</p>`;

    const articleBody = [summary, section1, section2, section3, further, refs].join('\n');

    // Article HTML with Disqus container
    const pageHtml = `
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>${safe(title)} — Cosmic Brewery</title>
  <meta property="og:title" content="${safe(title)}" />
  <meta property="og:description" content="${safe(excerpt)}" />
  <meta property="og:image" content="/${img}" />
  <meta property="og:url" content="${baseUrlPlaceholder}${id}.html" />
  <meta name="twitter:card" content="summary_large_image" />
  <link rel="stylesheet" href="/styles.css">
  <script async src="https://www.googletagmanager.com/gtag/js?id=${GA4_ID}"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', '${GA4_ID}');
  </script>
</head>
<body>
  <header class="masthead">
    <div class="container">
      <div class="brand"><h1>Cosmic Brewery</h1><p class="tagline">Latest cosmology news, theory & deep analysis</p></div>
    </div>
  </header>
  <main class="container">
    <article class="article">
      <h1>${safe(title)}</h1>
      <div class="meta">${safe(category)} • Curated • ${id}</div>
      <figure class="hero"><img src="/${img}" alt="${safe(title)}"></figure>
      <section class="article-body">${articleBody}</section>
      <hr>
      <p class="byline">© Cosmic Brewery • Curated content</p>
    </article>
    
    <div id="disqus_thread" class="comments-section"></div>
    <script>
        /**
        * RECOMMENDED CONFIGURATION VARIABLES: EDIT AND UNCOMMENT THE SECTION BELOW TO INSERT DYNAMIC VALUES FROM YOUR PLATFORM OR CMS.
        * LEARN WHY DEFINING THESE VARIABLES IS IMPORTANT: https://disqus.com/admin/universalcode/#configuration-variables    */
        var disqus_config = function () {
            this.page.url = '${baseUrlPlaceholder}article_${id}.html';  // Replace PAGE_URL with your page's canonical URL variable
            this.page.identifier = '${id}'; // Replace PAGE_IDENTIFIER with your page's unique identifier variable
        };
        (function() { // DON'T EDIT BELOW THIS LINE
        var d = document, s = d.createElement('script');
        s.src = 'https://${DISQUS_SHORTNAME}.disqus.com/embed.js';
        s.setAttribute('data-timestamp', +new Date());
        (d.head || d.body).appendChild(s);
        })();
    </script>
    <noscript>Please enable JavaScript to view the <a href="https://disqus.com/?ref_noscript">comments powered by Disqus.</a></noscript>
    <nav style="margin-top:20px;"><a href="/index.html">← Back to home</a></nav>
  </main>
  <footer class="site-footer"><div class="container">Cosmic Brewery — Professional cosmology coverage</div></footer>
  <script src="/app.js"></script>
</body>
</html>
    `.trim();

    const filename = `article_${id}.html`;
    write(filename, pageHtml);

    articlesMeta.push({ id, title, category, excerpt, url: filename, img });
  }

  // ----- 4) Create styles.css (Enhanced with comments style) -----
  const styles = `
:root{--accent:#c62828;--brand:#0b2b45;--muted:#6b7280;--maxW:1100px}
*{box-sizing:border-box}
body{font-family:Inter,Arial,Helvetica,sans-serif;margin:0;background:#f5f6f8;color:#111}
.container{max-width:var(--maxW);margin:0 auto;padding:16px}
.masthead{background:#fff;border-bottom:6px solid var(--accent)}
.brand{display:flex;align-items:flex-end;gap:14px;padding:18px 0}
.brand h1{margin:0;font-family:Georgia,serif;color:var(--brand);font-size:28px}
.tagline{margin:0;color:var(--muted)}
.main-grid{display:grid;grid-template-columns:1fr 320px;gap:20px;margin-top:18px}
.article{background:#fff;padding:22px;border-radius:6px;box-shadow:0 6px 18px rgba(10,15,25,0.06)}
.article h1{font-family:Georgia,serif;color:var(--brand)}
.meta{color:var(--muted);margin-bottom:12px}
.hero img{width:100%;height:auto;border-radius:6px;margin:12px 0; max-height: 400px; object-fit: cover;}
.article-body p{margin:12px 0;line-height:1.66}
.article-body h2{font-family:Georgia,serif; color: var(--accent); margin-top: 24px;}
.comments-section{background:#fff;padding:22px;border-radius:6px;box-shadow:0 6px 18px rgba(10,15,25,0.06);margin-top:20px;}
.site-footer{padding:18px;text-align:center;color:var(--muted);margin-top:20px;border-top:1px solid #eee}
@media(max-width:940px){.main-grid{grid-template-columns:1fr}.brand{flex-direction:column;align-items:flex-start}}
`;

  // write styles.css at root of site
  write('styles.css', styles);

  // ----- 5) Build index.html (home) -----
  const indexHeader = `
<!doctype html>
<html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Cosmic Brewery — Home</title>
<meta property="og:title" content="Cosmic Brewery — Home" />
<meta property="og:description" content="Cosmic Brewery: professional cosmology news, deep analysis, and theory" />
<link rel="stylesheet" href="/styles.css">
<script async src="https://www.googletagmanager.com/gtag/js?id=${GA4_ID}"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', '${GA4_ID}');
</script>
</head><body>
<header class="masthead"><div class="container"><div class="brand"><h1>Cosmic Brewery</h1><p class="tagline">Professional cosmology news & deep analysis</p></div></div></header>
<main class="container">
  <section style="margin-top:18px">
    <div style="display:flex;gap:12px;align-items:center">
      <input id="siteSearch" placeholder="Search articles, theories, topics..." style="flex:1;padding:10px;border-radius:6px;border:1px solid #ddd">
      <button id="searchBtn" style="padding:10px 12px;border-radius:6px;border:none;background:var(--brand);color:white">Search</button>
    </div>
  </section>

  <section class="main-grid" style="margin-top:18px">
    <div>
      <h2>Latest & Featured (${ARTICLE_COUNT} Articles)</h2>
      <div id="listings">
`;

  // create listing HTML for featured (first 12)
  let listingsHtml = '';
  for (let i=0;i<12;i++) {
    const a = articlesMeta[i];
    listingsHtml += `
    <article style="display:flex;gap:12px;padding:12px 0;border-bottom:1px solid #eee">
      <div style="min-width:160px"><a href="${a.url}"><img src="${a.img}" style="width:160px;height:100px;object-fit:cover;border-radius:6px"></a></div>
      <div>
        <h3 style="margin:0;font-family:Georgia,serif"><a href="${a.url}" style="color:var(--brand);text-decoration:none">${safe(a.title)}</a></h3>
        <div style="color:var(--muted);font-size:0.9em;margin-top:6px">${safe(a.excerpt)}</div>
      </div>
    </article>
    `;
  }

  const indexSidebarStart = `
      </div>
    </div>
    <aside>
      <div style="background:#fff;padding:16px;border-radius:6px;box-shadow:0 6px 18px rgba(10,15,25,0.04)">
        <h3 style="margin-top:0">Browse by category</h3>
        <ul id="categoryList" style="padding-left:16px"></ul>
      </div>
      <div style="height:16px"></div>
      <div style="background:#fff;padding:16px;border-radius:6px;box-shadow:0 6px 18px rgba(10,15,25,0.04)">
        <h3 style="margin-top:0">Quick links</h3>
        <ul style="padding-left:16px">
          <li><a href="index.html">Home</a></li>
          <li><a href="sitemap.xml">Sitemap</a></li>
          <li><a href="robots.txt">Robots</a></li>
        </ul>
      </div>
    </aside>
  </section>
  <section style="margin-top:18px">
    <h3>All articles</h3>
    <div id="allList">
`;

  // all articles list (compact)
  let allListHtml = '<ul style="list-style:none;padding-left:0">';
  for (let a of articlesMeta) {
    allListHtml += `<li style="padding:6px 0"><a href="${a.url}">${safe(a.title)}</a> <span style="color:var(--muted)">— ${safe(a.category)}</span></li>`;
  }
  allListHtml += '</ul>';

  const indexFooter = `
    </div>
  </section>
</main>
<footer class="site-footer"><div class="container">Cosmic Brewery — © ${new Date().getFullYear()} • Curated cosmology coverage</div></footer>
<script src="/app.js"></script>
</body></html>
`;

  // write index.html
  write('index.html', indexHeader + listingsHtml + indexSidebarStart + allListHtml + indexFooter);

  // ----- 6) app.js: client-side features -----
  const appjs = `
// app.js — client-side features for Cosmic Brewery
(function(){
  // Note: LaTeX in article content is for illustration. Rendering requires MathJax/Katex, which is not included here for simplicity.
  const articles = ${JSON.stringify(articlesMeta, null, 2)};

  // Populate categories
  const cats = Array.from(new Set(articles.map(a=>a.category)));
  const catList = document.getElementById('categoryList');
  if (catList) {
    cats.forEach(c=>{
      const li = document.createElement('li');
      li.innerHTML = '<a href="#" data-cat="'+c+'">'+c+'</a>';
      catList.appendChild(li);
    });
    catList.addEventListener('click', e=>{
      if(e.target && e.target.matches('a[data-cat]')) {
        e.preventDefault();
        const cat = e.target.getAttribute('data-cat');
        const allList = document.getElementById('allList');
        if(allList){
          const filtered = articles.filter(x=>x.category===cat);
          allList.innerHTML = '<ul style="list-style:none;padding-left:0">'+filtered.map(a=>'<li style="padding:6px 0"><a href="'+a.url+'">'+a.title+'</a></li>').join('')+'</ul>';
        }
      }
    });
  }

  // Simple site search (client-side)
  const searchBtn = document.getElementById('searchBtn');
  const searchInput = document.getElementById('siteSearch');
  if(searchBtn && searchInput){
    searchBtn.addEventListener('click', ()=>{
      const q = searchInput.value.trim().toLowerCase();
      if(!q) return alert('Type search text first');
      const results = articles.filter(a => (a.title + ' ' + a.excerpt + ' ' + a.category).toLowerCase().includes(q));
      const allList = document.getElementById('allList');
      if(allList){
        if(results.length===0) allList.innerHTML = '<p>No results found for "'+q+'"</p>';
        else allList.innerHTML = '<ul style="list-style:none;padding-left:0">'+results.map(a=>'<li style="padding:6px 0"><a href="'+a.url+'">'+a.title+'</a><div style="color:#6b7280;font-size:0.9em">'+a.excerpt+'</div></li>').join('')+'</ul>';
      }
    });
    searchInput.addEventListener('keydown', (e)=>{ if(e.key==='Enter') searchBtn.click(); });
  }
})();
`;
  write('app.js', appjs);

  // ----- 7) search.json for programmatic index -----
  write('search.json', JSON.stringify(articlesMeta, null, 2));

  // ----- 8) sitemap.xml and robots.txt -----
  const baseUrlPlaceholder = 'https://<your-username>.github.io/<repo-name>/'; // Must be replaced post-deploy
  let sitemap = '<?xml version="1.0" encoding="UTF-8"?>\n<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">\n';
  const staticPages = ['index.html'];
  for (let p of staticPages) {
    sitemap += `  <url><loc>${baseUrlPlaceholder}${p}</loc></url>\n`;
  }
  for (let a of articlesMeta) {
    sitemap += `  <url><loc>${baseUrlPlaceholder}${a.url}</loc></url>\n`;
  }
  sitemap += '</urlset>';
  write('sitemap.xml', sitemap);

  write('robots.txt', `User-agent: *\nAllow: /\nSitemap: ${baseUrlPlaceholder}sitemap.xml\n`);

  // ----- 9) README.md with deployment instructions -----
  const readme = `
# Cosmic Brewery — Static Site (Generated)

This folder contains a complete, feature-rich static website for *Cosmic Brewery* (${ARTICLE_COUNT} articles, real images, Analytics, Comments).

## Key Features Added
* **Content:** ${ARTICLE_COUNT} articles and ${IMAGE_COUNT} real JPEGs.
* **Analytics:** Integrated Google Analytics 4 (GA4) with ID: \`${GA4_ID}\`.
* **Comments:** Integrated Disqus comment section with Shortname: \`${DISQUS_SHORTNAME}\`.

## 🚀 One-Click Deployment via GitHub Actions (Recommended)

1.  **Commit the Site:** Commit the entire \`cosmic_brewery_site\` folder to your GitHub repository root.
2.  **Add Workflow:** Create a file named \`./.github/workflows/deploy.yml\` in your repo root and paste the content from the **Deployment Workflow** section below.
3.  **Enable Pages:** In your GitHub repo **Settings → Pages**, select **Deploy from a branch**, choose branch: **gh-pages**, and folder: **/** (root). Save.
4.  **Push:** Push the workflow file and the site folder to your repo. The site will deploy automatically!

## Notes & Customization
- **Replace Placeholders:** You MUST replace \`${GA4_ID}\` and \`${DISQUS_SHORTNAME}\` in the script/HTML pages with your actual IDs for those features to work.
- **Update Base URL:** You MUST replace the placeholder URL \`https://<your-username>.github.io/<repo-name>/\` in \`sitemap.xml\` and \`robots.txt\` with your live site URL.

Generated on: ${new Date().toISOString()}
`;
  write('README.md', readme.trim());

  // ----- 10) Final console summary -----
  console.log('✅ Done — Site generated in folder:', OUT);
  console.log(`- Articles: ${ARTICLE_COUNT} | Unique Images: ${IMAGE_COUNT}`);
  console.log('- Features: GA4 (Enabled), Disqus (Enabled).');
  console.log('\n--- NEXT STEP (The "Upload Button") ---');
  console.log('1. Read the deployment instructions below.');
  console.log('2. **Copy the GitHub Actions Workflow file.**');
  console.log('3. Run: **node generate_cosmic_brewery_V3.js**');
}

// Execute the main generation function
generateSite();
