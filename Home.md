// Variables used by Scriptable.
// These must be at the very top of the file. Do not edit.
// icon-color: purple; icon-glyph: magic;
from pathlib import Path
import shutil, zipfile, textwrap

out = Path("/mnt/data/noorizoneai_site")
out.mkdir(exist_ok=True)

# Use the AI-generated hero artwork created in this conversation.
src = Path("/mnt/data/a_sleek_dark_cinematic_high_end_personal_brand.png")
if src.exists():
    shutil.copy2(src, out / "hero-brand.png")

html = r'''<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>NooriZoneAI | AI Creator</title>
<meta name="description" content="NooriZoneAI by Mohammad Zahoor Noori. AI creation, intelligent systems, automation and technology for real-world impact.">
<meta name="theme-color" content="#070707">
<style>
:root{--bg:#070707;--panel:#0d0e10;--line:#292a2d;--gold:#e7b84b;--white:#f6f4ef;--muted:#a7a5a0}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--white);font-family:Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;line-height:1.5}
a{color:inherit;text-decoration:none}.wrap{max-width:1200px;margin:auto;padding:0 28px}
nav{position:fixed;top:0;left:0;right:0;z-index:10;background:rgba(7,7,7,.72);backdrop-filter:blur(18px);border-bottom:1px solid rgba(255,255,255,.08)}
.nav{height:78px;display:flex;align-items:center;justify-content:space-between}.brand{font-weight:800;font-size:21px;letter-spacing:-.04em}.brand span{color:var(--gold)}.links{display:flex;gap:28px;font-size:13px;color:#ddd}.pill{border:1px solid #b78d31;border-radius:999px;padding:10px 16px;color:#f5cf76;font-size:12px}
.hero{min-height:92vh;display:flex;align-items:center;position:relative;overflow:hidden;background:linear-gradient(90deg,rgba(7,7,7,.98) 0%,rgba(7,7,7,.82) 42%,rgba(7,7,7,.22) 100%),url("hero-brand.png") center/cover no-repeat}
.hero:after{content:"";position:absolute;inset:auto 0 0;height:180px;background:linear-gradient(transparent,var(--bg))}
.hero .content{position:relative;z-index:1;max-width:650px;padding:150px 0 110px}.eyebrow{color:var(--gold);letter-spacing:.42em;text-transform:uppercase;font-size:12px;font-weight:700}.hero h1{font-size:clamp(48px,7vw,86px);line-height:.98;letter-spacing:-.06em;margin:20px 0}.hero h1 span{color:var(--gold)}.hero p{max-width:590px;color:#d0cfca;font-size:18px}.actions{display:flex;gap:14px;flex-wrap:wrap;margin-top:32px}.btn{display:inline-flex;align-items:center;gap:9px;padding:14px 21px;border-radius:10px;font-weight:750;font-size:14px;border:1px solid #555}.primary{background:var(--gold);color:#111;border-color:var(--gold)}
section{padding:105px 0;border-top:1px solid #17181a}.kicker{color:var(--gold);font-size:11px;letter-spacing:.3em;text-transform:uppercase;font-weight:800}.title{font-size:clamp(32px,4vw,54px);line-height:1.05;letter-spacing:-.045em;margin:12px 0 18px}.sub{color:var(--muted);max-width:700px}
.grid{display:grid;grid-template-columns:repeat(5,1fr);gap:12px;margin-top:42px}.card{background:linear-gradient(145deg,#111214,#090a0b);border:1px solid var(--line);border-radius:16px;padding:25px;min-height:190px}.card b{display:block;margin:18px 0 8px}.icon{color:var(--gold);font-size:24px}.card p{font-size:13px;color:var(--muted)}
.about{display:grid;grid-template-columns:1fr 1.3fr;gap:70px;align-items:center}.quote{border-left:2px solid var(--gold);padding-left:24px;color:#ddd;font-size:21px;font-style:italic}.stats{display:flex;gap:40px;margin-top:28px}.stat strong{display:block;color:var(--gold);font-size:28px}.stat small{color:var(--muted)}
.mission{background:radial-gradient(circle at 75% 35%,rgba(231,184,75,.12),transparent 35%),#0a0a0a}.contact{display:grid;grid-template-columns:1.3fr 1fr;gap:60px}.contactbox{border:1px solid var(--line);border-radius:18px;padding:30px;background:#0d0e10}
footer{padding:45px 0;color:#85837e;border-top:1px solid #1b1c1e;font-size:12px}.foot{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap}
@media(max-width:850px){.links{display:none}.grid{grid-template-columns:1fr 1fr}.about,.contact{grid-template-columns:1fr}.hero{min-height:88vh}.hero p{font-size:16px}}
@media(max-width:520px){.grid{grid-template-columns:1fr}.wrap{padding:0 20px}.hero .content{padding-top:125px}.stats{gap:22px}.stat strong{font-size:23px}}
</style>
</head>
<body>
<nav><div class="wrap nav">
<a class="brand" href="#">NooriZone<span>AI</span></a>
<div class="links"><a href="#about">About</a><a href="#solutions">Solutions</a><a href="#mission">Vision</a><a href="#contact">Contact</a></div>
<div class="pill">● DOMAIN LAUNCHING SOON</div>
</div></nav>

<header class="hero"><div class="wrap"><div class="content">
<div class="eyebrow">AI CREATOR</div>
<h1>Building a <span>Smarter</span><br>Future with AI.</h1>
<p>I'm Mohammad Zahoor Noori, an AI creator, engineer and entrepreneur building intelligent systems that turn complex problems into practical opportunities.</p>
<div class="actions"><a class="btn primary" href="#solutions">Explore My Work →</a><a class="btn" href="#contact">Start a Conversation</a></div>
</div></div></header>

<section id="about"><div class="wrap about">
<div><div class="kicker">About Me</div><h2 class="title">Experience. Innovation. Purpose.</h2>
<p class="sub">NooriZoneAI is my independent technology brand for building AI-powered products, automation and digital systems. The focus is simple: create useful technology, make difficult processes easier, and turn ideas into working products.</p>
<div class="stats"><div class="stat"><strong>15+</strong><small>Years experience</small></div><div class="stat"><strong>10+</strong><small>International projects</small></div><div class="stat"><strong>AI</strong><small>Creator mindset</small></div></div></div>
<div class="quote">“Technology becomes powerful when it creates real opportunities for people.”<br><br><small>— Mohammad Zahoor Noori</small></div>
</div></section>

<section id="solutions"><div class="wrap"><div class="kicker">NooriZoneAI Studio</div><h2 class="title">AI-Powered Ideas, Built for Reality.</h2><p class="sub">A growing portfolio of concepts and products across AI, automation, documentation, intelligence and decision support.</p>
<div class="grid">
<div class="card"><div class="icon">✦</div><b>NooriIntelligence</b><p>AI-assisted intelligence for smarter decisions and structured research.</p></div>
<div class="card"><div class="icon">◉</div><b>NooriWatch™</b><p>Monitor, analyze and surface important signals from complex information.</p></div>
<div class="card"><div class="icon">▣</div><b>NooriDocs™</b><p>Intelligent document organization, extraction and workflow support.</p></div>
<div class="card"><div class="icon">◷</div><b>NooriTimeline™</b><p>Turn scattered events and records into clear, navigable timelines.</p></div>
<div class="card"><div class="icon">◇</div><b>NooriAudit™</b><p>AI-assisted review, traceability and transparency for digital workflows.</p></div>
</div></div></section>

<section id="mission" class="mission"><div class="wrap"><div class="kicker">The Vision</div><h2 class="title">From Afghanistan to the World.</h2><p class="sub">NooriZoneAI is being developed around a broader belief: advanced technology should not be limited to the people who already have access to it. The long-term vision is to build practical AI tools for entrepreneurs, communities and humanitarian use cases.</p><div class="actions"><a class="btn primary" href="#contact">Collaborate →</a></div></div></section>

<section id="contact"><div class="wrap contact"><div><div class="kicker">Contact</div><h2 class="title">Have an idea worth building?</h2><p class="sub">For partnerships, technology projects, AI product development or collaboration, connect with NooriZoneAI.</p></div>
<div class="contactbox"><b style="font-size:20px">NooriZoneAI</b><p style="color:var(--muted)">AI Creator · Technology · Innovation</p><a class="btn primary" href="mailto:zzcc.zahoor@gmail.com">Email Me →</a></div>
</div></section>

<footer><div class="wrap foot"><div>© 2026 NooriZoneAI. All rights reserved.</div><div>AI for a smarter, more inclusive world.</div></div></footer>
</body></html>'''

(out/"index.html").write_text(html, encoding="utf-8")

readme = """# NooriZoneAI — AI Creator Landing Page

Static, responsive landing page prepared for noorizoneai.com.

## Publish
Upload the contents of this folder to any static host such as GitHub Pages, Netlify, Vercel, Cloudflare Pages, or your existing hosting provider. Then point `noorizoneai.com` DNS to that host.

## Files
- index.html
- hero-brand.png
"""
(out/"README.md").write_text(readme, encoding="utf-8")

zip_path = Path("/mnt/data/noorizoneai-billionaire-landing-page.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in out.iterdir():
        z.write(p, p.name)

print(f"Created: {zip_path}")
