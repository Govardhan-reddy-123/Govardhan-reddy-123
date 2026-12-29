<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Govardhan Reddy | Aspiring Data Analyst</title>
<meta name="description" content="Govardhan Reddy, final-year B.Sc. Artificial Intelligence student building data analytics projects with Python, SQL and Power BI.">
<meta property="og:title" content="Govardhan Reddy | Aspiring Data Analyst">
<meta property="og:description" content="Data analytics projects with Python, SQL and Power BI.">
<meta property="og:type" content="profile">
<meta name="twitter:card" content="summary">
<script type="application/ld+json">{"@context":"https://schema.org","@type":"Person","name":"Govardhan Reddy Mandireddy","sameAs":["https://github.com/Govardhan-reddy-123","https://www.linkedin.com/in/govardhan-reddy-mandireddy-770603334/"]}</script>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,700;12..96,800&display=swap" rel="stylesheet">
<style>
:root{--bg:#fffdf3;--ink:#1d1a05;--sun:#ffd21f;--line:#e8dc9a;--link:#705600;color-scheme:light}
:root[data-theme=dark]{--bg:#17150a;--ink:#fbf6dc;--line:#4a431c;--link:#ffd21f;color-scheme:dark}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#17150a;--ink:#fbf6dc;--line:#4a431c;--link:#ffd21f;color-scheme:dark}}
*{box-sizing:border-box;margin:0}
body{background:var(--bg);color:var(--ink);font:17px/1.65 'Bricolage Grotesque',system-ui,sans-serif}
.wrap{max-width:880px;margin:auto;padding:0 20px}
a{color:var(--link)}
a:focus-visible,select:focus-visible{outline:3px solid var(--link);outline-offset:3px}
header{background:var(--sun);color:#1d1a05;padding:20px 0 64px}
header a{color:#1d1a05}
nav{display:flex;flex-wrap:wrap;gap:16px;align-items:center;margin-bottom:56px}
nav select{margin-left:auto;font:inherit;background:#fffdf3;color:#1d1a05;border:2px solid #1d1a05;border-radius:6px;padding:4px 8px}
h1{font-size:clamp(2.6rem,9vw,5.4rem);line-height:.98;font-weight:800;letter-spacing:-.02em}
header p{max-width:34em;margin:20px 0 28px;font-size:1.15rem}
.btn{display:inline-block;padding:10px 20px;border:2px solid #1d1a05;border-radius:6px;font-weight:700;text-decoration:none;margin:0 8px 8px 0}
.btn.main{background:#1d1a05;color:#ffd21f}
section{padding:48px 0;border-bottom:1px solid var(--line)}
h2{font-size:1.8rem;margin-bottom:18px}
h3{font-size:1.25rem}
p{max-width:65ch}
dl{display:grid;grid-template-columns:minmax(100px,180px) 1fr;gap:12px 20px}
dt{font-weight:700}
.project{border-left:6px solid var(--sun);padding-left:20px;margin-bottom:32px}
footer{padding:32px 0}
</style>
</head>
<body>
<header><div class="wrap">
<nav aria-label="Main">
<a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#contact">Contact</a>
<select id="theme" aria-label="Colour theme"><option value="system">System</option><option value="light">Light</option><option value="dark">Dark</option></select>
</nav>
<h1>Govardhan Reddy</h1>
<p>Aspiring data analyst and final-year B.Sc. Artificial Intelligence student. I turn data into answers to real business questions.</p>
<a class="btn main" href="#projects">See my projects</a>
<a class="btn" href="mailto:r.govardan393@gmail.com">Email me</a>
</div></header>
<main class="wrap">
<section id="about">
<h2>About me</h2>
<p>I study at Krishna Veni Degree College (Autonomous), with a minor program in AI and Data Science through an IIT Indore course. My focus is data analytics, with a growing interest in AI and machine learning. I learn by building, combining coursework with regular SQL and Python practice. I’m open to entry-level data roles: Data Analyst, Business Analyst, AI/ML Engineer and Data Scientist.</p>
</section>
<section id="skills">
<h2>Skills I’m learning and applying</h2>
<dl>
<dt>Programming</dt><dd>Python, SQL</dd>
<dt>Analysis</dt><dd>Pandas, NumPy, Excel, Power BI</dd>
<dt>Databases</dt><dd>MySQL, MS SQL Server, PostgreSQL</dd>
<dt>Tools</dt><dd>Git, GitHub, Jupyter</dd>
<dt>Exploring</dt><dd>Machine learning</dd>
</dl>
</section>
<section id="projects">
<h2>Projects</h2>
<article class="project">
<h3>Customer Shopping Behavior Analysis</h3>
<p>End-to-end analysis of roughly 3,900 retail transactions to understand purchasing patterns, using Python and Pandas for analysis, MySQL for querying and Power BI for an interactive dashboard.</p>
<a href="https://github.com/Govardhan-reddy-123/customer_behaviour_analysis_mgr">View the analysis repository</a>
</article>
<article class="project">
<h3>SQL Daily Practice</h3>
<p>A growing collection of SQL problems covering joins, aggregations, subqueries, window functions and CTEs.</p>
<a href="https://github.com/Govardhan-reddy-123/SQL_DAILY-PRACTICE">View the SQL repository</a>
</article>
</section>
</main>
<footer class="wrap" id="contact">
<h2>Let’s connect</h2>
<p><a href="mailto:r.govardan393@gmail.com">r.govardan393@gmail.com</a><br>
<a href="https://www.linkedin.com/in/govardhan-reddy-mandireddy-770603334/">LinkedIn</a><br>
<a href="https://github.com/Govardhan-reddy-123">GitHub</a></p>
</footer>
<script>
const s=document.getElementById('theme'),r=document.documentElement;
const apply=v=>{v==='system'?delete r.dataset.theme:r.dataset.theme=v;s.value=v};
try{apply(localStorage.getItem('theme')||'system')}catch(e){}
s.onchange=()=>{apply(s.value);try{localStorage.setItem('theme',s.value)}catch(e){}};
</script>
</body>
</html>
