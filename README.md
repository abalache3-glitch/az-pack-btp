<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pack Architecte & BTP — Algérie 2026 | AZ Architecture et Urbanisme</title>
<meta name="description" content="15 modèles professionnels prêts à l'emploi pour devis, métrés, chantier et présentation. Conçus par AZ Architecture et Urbanisme, à partir de 5 ans d'expérience terrain en BTP en Algérie.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Marcellus&family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#182238;
    --ink-2:#212D48;
    --ink-3:#0F1626;
    --line:#D8CDB4;
    --line-dim:#8A93A8;
    --paper:#F6F1E6;
    --paper-2:#ECE3CC;
    --text-dark:#1C2233;
    --text-dim:#565F72;
    --gold:#C79A4B;
    --gold-dark:#9E7A34;
    --gold-light:#E4C57E;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Montserrat',sans-serif;
    color:var(--text-dark);
    background:var(--paper);
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3{
    font-family:'Marcellus',serif;
    font-weight:400;
    letter-spacing:0.01em;
    line-height:1.08;
  }
  .eyebrow{
    font-family:'Montserrat',sans-serif; font-weight:600; font-size:11.5px;
    letter-spacing:0.18em; text-transform:uppercase;
  }
  a{color:inherit;text-decoration:none;}
  img{max-width:100%;display:block;}
  .wrap{max-width:1120px;margin:0 auto;padding:0 24px;}
  a:focus-visible, button:focus-visible{outline:3px solid var(--gold);outline-offset:2px;}
  @media (prefers-reduced-motion: reduce){ *{animation-duration:0.001ms !important; transition-duration:0.001ms !important;} }

  /* ---------- LOGO MARK ---------- */
  .logo-mark{display:flex; align-items:center; gap:10px;}
  .logo-mark svg{flex:none;}
  .logo-word{font-family:'Marcellus',serif; letter-spacing:0.08em; text-transform:uppercase; line-height:1.15;}
  .logo-word .l1{display:block; font-size:15px;}
  .logo-word .l2{display:block; font-size:9px; color:var(--gold); letter-spacing:0.24em; margin-top:1px;}

  /* ---------- NAV ---------- */
  header.nav{position:sticky; top:0; z-index:50; background:var(--ink-3); border-bottom:1px solid rgba(199,154,75,0.25);}
  .nav-inner{display:flex; align-items:center; justify-content:space-between; padding:16px 24px; max-width:1120px; margin:0 auto;}
  .nav .logo-word{color:#F3EEDF;}
  .nav-cta{background:var(--gold); color:#1C1406; font-weight:700; font-size:12.5px; padding:10px 20px; letter-spacing:0.1em; text-transform:uppercase;}
  .nav-cta:hover{background:var(--gold-light);}

  /* ---------- HERO ---------- */
  .hero{
    background:
      radial-gradient(1100px 500px at 85% -10%, rgba(199,154,75,0.16), transparent 60%),
      linear-gradient(165deg, var(--ink-3) 0%, var(--ink) 60%, var(--ink-2) 100%);
    color:#EDE7D6;
    padding:88px 0 0 0;
    position:relative;
    overflow:hidden;
  }
  .hero-grid{display:grid; grid-template-columns:1.05fr 0.95fr; gap:56px; align-items:center; padding-bottom:56px;}
  .hero .eyebrow{color:var(--gold); margin-bottom:22px; display:flex; align-items:center; gap:12px;}
  .hero .eyebrow::before{content:"";width:26px;height:1px;background:var(--gold);}
  .hero h1{font-size:clamp(38px, 5.2vw, 60px); color:#fff; margin-bottom:22px; max-width:14ch;}
  .hero h1 em{font-style:normal; color:var(--gold-light);}
  .hero p.lede{font-size:16.5px; color:#D9D2BE; max-width:44ch; line-height:1.65; margin-bottom:34px;}
  .hero-actions{display:flex; gap:14px; flex-wrap:wrap;}
  .btn{display:inline-flex; align-items:center; gap:10px; padding:15px 26px; font-weight:600; font-size:13px; letter-spacing:0.08em; text-transform:uppercase; border:1px solid transparent; transition:transform .15s ease, background .15s ease;}
  .btn-gold{background:var(--gold); color:#1C1406;}
  .btn-gold:hover{background:var(--gold-light); transform:translateY(-1px);}
  .btn-ghost{border-color:rgba(237,231,214,0.4); color:#EDE7D6;}
  .btn-ghost:hover{border-color:#EDE7D6; background:rgba(237,231,214,0.06);}

  .hero-plate{
    background:linear-gradient(155deg, #0C1120 0%, #171F33 100%);
    border:1px solid rgba(199,154,75,0.35);
    padding:52px 40px;
    text-align:center;
    box-shadow:0 30px 60px -24px rgba(0,0,0,0.6);
  }
  .hero-plate .word{font-family:'Marcellus',serif; text-transform:uppercase; letter-spacing:0.1em; font-size:26px; color:#F3EEDF; margin-top:22px;}
  .hero-plate .tag{font-size:10.5px; letter-spacing:0.28em; color:var(--gold); text-transform:uppercase; margin-top:8px;}
  .hero-plate hr{border:none; border-top:1px solid rgba(199,154,75,0.3); margin:26px 0;}
  .hero-plate .prod{font-family:'Marcellus',serif; font-size:19px; color:#EDE7D6; margin-bottom:6px;}
  .hero-plate .sub{font-size:12px; color:#9BA3B8; letter-spacing:0.04em;}

  .hero-strip{margin-
