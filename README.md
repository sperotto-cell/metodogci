[index (4) 197.html](https://github.com/user-attachments/files/29180060/index.4.197.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Método GCI — Gestão de Custos Inteligente</title>
<meta name="description" content="Aprenda a apurar o Lucro Real da sua empresa com quem viveu 40 anos no varejo. Método GCI — Gestão de Custos Inteligente para pequenas empresas.">

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-MNCQXQTSC9"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-MNCQXQTSC9');
</script>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Barlow:wght@300;400;500;600;700&family=Barlow+Condensed:wght@600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --azul-escuro: #071530;
    --azul-mid:    #0d2145;
    --azul-card:   #0f1e3a;
    --azul-border: #1a3260;
    --amarelo:        #f5d020;
    --amarelo-light:  #ffe55a;
    --amarelo-dim:    rgba(245,208,32,0.12);
    --amarelo-glow:   rgba(245,208,32,0.28);
    --cream:    #f5f0e8;
    --texto:    #dde6f5;
    --muted:    #6a84aa;
    --branco:   #ffffff;
    --radius:   6px;
  }

  *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    font-family: 'Barlow', sans-serif;
    background: var(--azul-escuro);
    color: var(--texto);
    overflow-x: hidden;
    line-height: 1.6;
  }

  /* TOPBAR */
  .topbar {
    background: var(--amarelo);
    text-align: center;
    padding: 10px 20px;
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--azul-escuro);
  }

  /* NAV */
  nav {
    position: sticky; top: 0; z-index: 100;
    background: rgba(7,21,48,0.96);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--azul-border);
    padding: 16px 40px;
    display: flex; align-items: center; justify-content: space-between; gap: 20px;
  }

  .nav-brand {
    font-family: 'Playfair Display', serif;
    font-size: 20px; font-weight: 900; color: var(--cream);
  }
  .nav-brand span { color: var(--amarelo); }

  .nav-cta {
    background: var(--amarelo);
    color: var(--azul-escuro);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 12px; font-weight: 800; letter-spacing: 2px; text-transform: uppercase;
    padding: 10px 22px; border-radius: var(--radius);
    text-decoration: none; transition: all 0.2s; white-space: nowrap;
  }
  .nav-cta:hover { background: var(--amarelo-light); transform: translateY(-1px); }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; flex-direction: column; justify-content: center;
    padding: 80px 60px;
    position: relative; overflow: hidden;
  }

  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 80% 60% at 70% 50%, rgba(245,208,32,0.07) 0%, transparent 60%),
      radial-gradient(ellipse 40% 40% at 10% 80%, rgba(13,33,69,0.9) 0%, transparent 60%);
    pointer-events: none;
  }

  .hero-content { position: relative; z-index: 1; max-width: 800px; }

  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 10px;
    background: var(--amarelo-dim);
    border: 1px solid rgba(245,208,32,0.3);
    color: var(--amarelo);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px; font-weight: 700; letter-spacing: 3px; text-transform: uppercase;
    padding: 7px 16px; border-radius: 30px; margin-bottom: 32px;
  }

  .hero-eyebrow::before {
    content: '';
    width: 6px; height: 6px;
    background: var(--amarelo); border-radius: 50%;
    box-shadow: 0 0 8px var(--amarelo);
    animation: pulse 2s ease-in-out infinite;
  }

  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(0.8)} }

  .hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(44px, 7vw, 88px);
    font-weight: 900; line-height: 0.95; letter-spacing: -2px;
    margin-bottom: 28px; color: var(--cream);
  }
  .hero h1 em { font-style: italic; color: var(--amarelo); display: block; }

  .hero-sub {
    font-size: 18px; font-weight: 300; color: var(--muted);
    max-width: 560px; line-height: 1.75; margin-bottom: 48px;
  }
  .hero-sub strong { color: var(--texto); font-weight: 500; }

  .hero-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 16px; margin-bottom: 64px; }

  .btn-primary {
    display: inline-block;
    background: var(--amarelo);
    color: var(--azul-escuro);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 15px; font-weight: 800; letter-spacing: 2px; text-transform: uppercase;
    padding: 18px 40px; border-radius: var(--radius);
    text-decoration: none; transition: all 0.25s;
    animation: glow 2.5s ease-in-out infinite;
  }

  @keyframes glow {
    0%,100% { box-shadow: 0 0 20px 0 var(--amarelo-glow); }
    50%      { box-shadow: 0 0 40px 8px var(--amarelo-glow); }
  }

  .btn-primary:hover { background: var(--amarelo-light); transform: translateY(-2px); }

  .btn-ghost {
    display: inline-block; color: var(--muted); font-size: 14px; font-weight: 500;
    text-decoration: none; border-bottom: 1px solid var(--azul-border); padding-bottom: 2px;
    transition: color 0.2s;
  }
  .btn-ghost:hover { color: var(--amarelo); border-color: var(--amarelo); }

  /* HERO STATS */
  .hero-stats {
    display: flex; flex-wrap: wrap;
    border: 1px solid var(--azul-border); border-radius: var(--radius);
    overflow: hidden; max-width: 600px;
  }

  .hero-stat {
    flex: 1; min-width: 120px;
    padding: 20px 24px;
    border-right: 1px solid var(--azul-border);
    background: var(--azul-card);
  }
  .hero-stat:last-child { border-right: none; }

  .stat-num {
    font-family: 'Playfair Display', serif;
    font-size: 34px; font-weight: 900; color: var(--amarelo); line-height: 1;
  }
  .stat-label { font-size: 11px; color: var(--muted); margin-top: 4px; font-weight: 500; }

  /* SEÇÕES */
  section { padding: 100px 60px; border-top: 1px solid var(--azul-border); }

  .section-eyebrow {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 10px; font-weight: 700; letter-spacing: 3px; text-transform: uppercase;
    color: var(--amarelo); margin-bottom: 20px;
    display: flex; align-items: center; gap: 10px;
  }
  .section-eyebrow::before { content: ''; width: 24px; height: 1px; background: var(--amarelo); }

  .section-title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(32px, 4vw, 52px); font-weight: 900;
    line-height: 1.05; letter-spacing: -1px;
    color: var(--cream); margin-bottom: 16px;
  }
  .section-title em { font-style: italic; color: var(--amarelo); }

  .section-desc {
    font-size: 16px; font-weight: 300; color: var(--muted);
    max-width: 600px; line-height: 1.8; margin-bottom: 60px;
  }

  /* DOR */
  .dor-grid {
    display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 1px; background: var(--azul-border);
    border: 1px solid var(--azul-border); border-radius: var(--radius); overflow: hidden;
  }

  .dor-item {
    background: var(--azul-card); padding: 32px;
    transition: background 0.2s;
  }
  .dor-item:hover { background: #132040; }

  .dor-icon { font-size: 28px; margin-bottom: 14px; }

  .dor-title {
    font-family: 'Playfair Display', serif;
    font-size: 18px; font-weight: 700; color: var(--cream);
    margin-bottom: 10px; line-height: 1.3;
  }
  .dor-desc { font-size: 13.5px; font-weight: 300; color: var(--muted); line-height: 1.7; }

  /* SOBRE */
  .sobre-grid {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 60px; align-items: center;
  }
  @media (max-width: 768px) { .sobre-grid { grid-template-columns: 1fr; } }

  .sobre-foto-frame {
    border: 2px solid var(--azul-border); border-radius: var(--radius);
    overflow: hidden; position: relative;
  }
  .sobre-foto-frame::after {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(to top, rgba(7,21,48,0.8) 0%, transparent 60%);
  }
  .sobre-foto-frame img { width: 100%; display: block; filter: grayscale(15%); }

  .sobre-badge {
    position: absolute; bottom: -20px; right: -20px;
    background: var(--amarelo); color: var(--azul-escuro);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px; font-weight: 800; letter-spacing: 1.5px; text-transform: uppercase;
    padding: 14px 18px; border-radius: var(--radius);
    text-align: center; line-height: 1.4;
  }
  .sobre-badge strong { display: block; font-size: 28px; letter-spacing: -1px; }

  .sobre-foto-wrap { position: relative; }

  .sobre-quote {
    font-family: 'Playfair Display', serif;
    font-size: 20px; font-style: italic; color: var(--cream); line-height: 1.5;
    border-left: 3px solid var(--amarelo); padding-left: 20px; margin-bottom: 24px;
  }
  .sobre-bio { font-size: 15px; font-weight: 300; color: var(--muted); line-height: 1.8; margin-bottom: 32px; }

  .sobre-conquistas { display: flex; flex-direction: column; gap: 12px; }

  .conquista {
    display: flex; align-items: center; gap: 12px;
    font-size: 14px; color: var(--texto);
  }
  .conquista::before {
    content: '✓';
    width: 22px; height: 22px;
    background: var(--amarelo-dim);
    border: 1px solid rgba(245,208,32,0.3);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    color: var(--amarelo); font-size: 11px; font-weight: 700; flex-shrink: 0;
  }

  /* APRENDER */
  .aprender-grid {
    display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 16px;
  }

  .aprender-item {
    background: var(--azul-card); border: 1px solid var(--azul-border);
    border-radius: var(--radius); padding: 28px;
    transition: border-color 0.2s, transform 0.2s;
  }
  .aprender-item:hover { border-color: var(--amarelo); transform: translateY(-3px); }

  .aprender-num {
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 11px; font-weight: 700; letter-spacing: 2px;
    color: var(--amarelo); margin-bottom: 12px;
  }
  .aprender-titulo {
    font-family: 'Playfair Display', serif;
    font-size: 19px; font-weight: 700; color: var(--cream);
    margin-bottom: 10px; line-height: 1.3;
  }
  .aprender-desc { font-size: 13.5px; font-weight: 300; color: var(--muted); line-height: 1.7; }

  /* PREÇO */
  .preco-wrap {
    display: grid; grid-template-columns: 1fr 1fr;
    gap: 1px; background: var(--azul-border);
    border: 1px solid var(--azul-border); border-radius: var(--radius); overflow: hidden;
    max-width: 900px; margin: 0 auto;
  }
  @media (max-width: 680px) { .preco-wrap { grid-template-columns: 1fr; } }

  .preco-info { background: var(--azul-card); padding: 48px; }

  .preco-label {
    font-size: 11px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase;
    color: var(--muted); margin-bottom: 20px;
  }
  .preco-valor {
    font-family: 'Playfair Display', serif;
    font-size: 64px; font-weight: 900; color: var(--amarelo); line-height: 1; margin-bottom: 8px;
  }
  .preco-parcela { font-size: 14px; color: var(--muted); margin-bottom: 32px; }

  .preco-lista { list-style: none; display: flex; flex-direction: column; gap: 12px; }
  .preco-lista li {
    display: flex; align-items: center; gap: 10px;
    font-size: 14px; color: var(--texto);
  }
  .preco-lista li::before { content: '→'; color: var(--amarelo); font-size: 14px; flex-shrink: 0; }

  .preco-cta {
    background: var(--azul-mid); padding: 48px;
    display: flex; flex-direction: column; justify-content: center;
    align-items: center; text-align: center; gap: 20px;
  }
  .preco-cta-titulo {
    font-family: 'Playfair Display', serif;
    font-size: 26px; font-weight: 700; color: var(--cream); line-height: 1.3;
  }
  .preco-cta-desc { font-size: 14px; color: var(--muted); line-height: 1.6; }

  .btn-comprar {
    display: block; width: 100%;
    background: var(--amarelo); color: var(--azul-escuro);
    font-family: 'Barlow Condensed', sans-serif;
    font-size: 15px; font-weight: 800; letter-spacing: 2px; text-transform: uppercase;
    padding: 18px 32px; border-radius: var(--radius);
    text-decoration: none; text-align: center; transition: all 0.2s;
  }
  .btn-comprar:hover { background: var(--amarelo-light); transform: translateY(-1px); }

  .garantia-badge {
    display: flex; align-items: center; gap: 10px;
    background: var(--amarelo-dim); border: 1px solid rgba(245,208,32,0.2);
    border-radius: var(--radius); padding: 12px 16px;
    font-size: 12px; color: var(--amarelo); font-weight: 500; text-align: left;
  }
  .garantia-badge .gi { font-size: 24px; flex-shrink: 0; }

  /* FAQ */
  .faq-list { display: flex; flex-direction: column; gap: 1px; max-width: 800px; }

  .faq-item {
    background: var(--azul-card); border: 1px solid var(--azul-border);
    border-radius: var(--radius); overflow: hidden;
  }

  .faq-btn {
    width: 100%; background: none; border: none;
    padding: 22px 28px;
    display: flex; align-items: center; justify-content: space-between; gap: 16px;
    cursor: pointer; text-align: left;
  }

  .faq-pergunta {
    font-family: 'Playfair Display', serif;
    font-size: 16px; font-weight: 700; color: var(--cream); line-height: 1.3;
  }

  .faq-arrow { color: var(--amarelo); font-size: 18px; flex-shrink: 0; transition: transform 0.3s; }
  .faq-item.open .faq-arrow { transform: rotate(45deg); }

  .faq-resposta { max-height: 0; overflow: hidden; transition: max-height 0.3s ease; }
  .faq-item.open .faq-resposta { max-height: 300px; }

  .faq-resposta-inner {
    padding: 18px 28px 22px;
    font-size: 14px; font-weight: 300; color: var(--muted); line-height: 1.75;
    border-top: 1px solid var(--azul-border);
  }

  /* CTA FINAL */
  .cta-final {
    text-align: center; padding: 120px 60px;
    background: var(--azul-mid);
    border-top: 1px solid var(--azul-border);
    position: relative; overflow: hidden;
  }
  .cta-final::before {
    content: ''; position: absolute; inset: 0;
    background: radial-gradient(ellipse 60% 60% at 50% 50%, rgba(245,208,32,0.07) 0%, transparent 70%);
  }
  .cta-final-content { position: relative; z-index: 1; max-width: 680px; margin: 0 auto; }

  .cta-final h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(34px, 5vw, 56px); font-weight: 900;
    line-height: 1.05; color: var(--cream); margin-bottom: 20px;
  }
  .cta-final h2 em { font-style: italic; color: var(--amarelo); }
  .cta-final p { font-size: 16px; font-weight: 300; color: var(--muted); margin-bottom: 40px; line-height: 1.7; }

  /* SEGURANÇA */
  .seguranca {
    display: flex; justify-content: center; flex-wrap: wrap; gap: 32px;
    padding: 40px 60px; border-top: 1px solid var(--azul-border);
  }
  .seg-item { display: flex; align-items: center; gap: 8px; font-size: 12px; color: var(--muted); font-weight: 500; }
  .seg-item span { font-size: 18px; }

  /* FOOTER */
  footer {
    background: var(--azul-escuro); border-top: 1px solid var(--azul-border);
    padding: 40px 60px;
    display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 16px;
  }
  .footer-brand { font-family: 'Playfair Display', serif; font-size: 18px; font-weight: 900; color: var(--cream); }
  .footer-brand span { color: var(--amarelo); }
  .footer-copy { font-size: 12px; color: var(--muted); }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    .hero, section { padding: 60px 28px; }
    .cta-final { padding: 80px 28px; }
    footer, .seguranca { padding: 32px 28px; }
    nav { padding: 14px 24px; }
    .sobre-badge { bottom: -10px; right: -10px; }
  }
</style>
</head>
<body>

<div class="topbar">🔒 Pagamento 100% Seguro · Acesso Imediato · Garantia de 7 dias</div>

<nav>
  <div class="nav-brand">Método <span>GCI</span></div>
  <a href="https://pay.hotmart.com/B52717954K?off=0uoksdcg&hotfeature=51" class="nav-cta" target="_blank">Quero me inscrever</a>
</nav>

<div class="hero">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <div class="hero-eyebrow">Método GCI — Gestão de Custos Inteligente</div>
    <div style="display:inline-flex;align-items:center;gap:10px;background:rgba(255,255,255,0.08);border:1px solid rgba(255,255,255,0.2);padding:8px 16px;border-radius:30px;margin-bottom:20px;font-size:12px;font-weight:700;letter-spacing:1px;color:#fff;">
      🏅 HOMOLOGADO SEBRAE PR
    </div>
    <h1>Descubra o Lucro<br><em>Real da Sua Empresa</em></h1>
    <p style="font-family:'Playfair Display',serif;font-size:clamp(18px,2.5vw,28px);font-weight:600;font-style:italic;color:var(--amarelo-light);margin-bottom:16px;line-height:1.3;">Como aumentar o lucro e o faturamento com estratégias infalíveis</p>
    <p class="hero-sub">Aprenda a dominar os números do seu negócio com quem viveu <strong>40 anos no varejo brasileiro</strong> — sobreviveu a todos os planos econômicos e transformou essa experiência em método.</p>
    <div class="hero-actions">
      <a href="https://pay.hotmart.com/B52717954K?off=0uoksdcg&hotfeature=51" class="btn-primary" target="_blank">Quero começar agora →</a>
      <a href="#sobre" class="btn-ghost">Conhecer o método</a>
    </div>
    <div class="hero-stats">
      <div class="hero-stat"><div class="stat-num">40</div><div class="stat-label">Anos no varejo</div></div>
      <div class="hero-stat"><div class="stat-num" style="font-size:22px;text-decoration:line-through;opacity:0.5;">R$498</div><div class="stat-num" style="font-size:34px;">R$197</div><div class="stat-label">🔥 Oferta de lançamento</div></div>
      <div class="hero-stat"><div class="stat-num">7</div><div class="stat-label">Dias de garantia</div></div>
      <div class="hero-stat"><div class="stat-num">12x</div><div class="stat-label">No cartão</div></div>
    </div>
  </div>
</div>

<section>
  <div class="section-eyebrow">Você se identifica?</div>
  <h2 class="section-title">Seu negócio fatura,<br>mas o <em>lucro some?</em></h2>
  <p class="section-desc">Essa é a realidade de milhares de pequenos empresários no Brasil. O problema não é vender — é não saber o que fica no bolso depois que tudo é pago.</p>
  <div class="dor-grid">
    <div class="dor-item"><div class="dor-icon">💸</div><div class="dor-title">Você não sabe seu lucro real</div><div class="dor-desc">Olha o faturamento e acha que está bem, mas no fim do mês o dinheiro não aparece. Algo está errado — mas o quê?</div></div>
    <div class="dor-item"><div class="dor-icon">📊</div><div class="dor-title">Seus custos estão fora de controle</div><div class="dor-desc">Você sente que gasta muito, mas não consegue identificar onde o dinheiro está indo. Tomar decisões assim é navegar no escuro.</div></div>
    <div class="dor-item"><div class="dor-icon">🏷️</div><div class="dor-title">Você precifica no feeling</div><div class="dor-desc">Define preço olhando a concorrência ou na intuição — sem saber se está vendendo com lucro ou prejuízo embutido.</div></div>
    <div class="dor-item"><div class="dor-icon">🎯</div><div class="dor-title">Você não sabe seu ponto de equilíbrio</div><div class="dor-desc">Não sabe o mínimo que precisa vender para não ter prejuízo. Cada mês é uma surpresa — e nem sempre boa.</div></div>
  </div>
</section>

<section id="depoimento">
  <div class="section-eyebrow">Prova social</div>
  <h2 class="section-title">Veja o que fala quem já<br><em>colocou em prática</em></h2>
  <p class="section-desc">Resultado real de quem aplicou o Método GCI no próprio negócio.</p>
  <div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;border-radius:var(--radius);border:1px solid var(--azul-border);max-width:860px;margin:0 auto;">
    <iframe
      src="https://www.youtube.com/embed/UHg4NkCnPfE"
      title="Depoimento — Método GCI"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      style="position:absolute;top:0;left:0;width:100%;height:100%;">
    </iframe>
  </div>
</section>

<section id="video">
  <div class="section-eyebrow">Assista antes de decidir</div>
  <h2 class="section-title">Veja o que o<br><em>Método GCI</em> entrega</h2>
  <p class="section-desc">Em poucos minutos você vai entender por que esse método é diferente de tudo que você já viu sobre gestão financeira para pequenas empresas.</p>
  <div style="position:relative;padding-bottom:56.25%;height:0;overflow:hidden;border-radius:var(--radius);border:1px solid var(--azul-border);max-width:860px;margin:0 auto;">
    <iframe
      src="https://www.youtube.com/embed/4RLjGpQLX_k"
      title="Método GCI — Pitch de Vendas"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
      style="position:absolute;top:0;left:0;width:100%;height:100%;">
    </iframe>
  </div>
</section>

<section id="sobre">
  <div class="section-eyebrow">Quem criou o método</div>
  <div class="sobre-grid">
    <div class="sobre-foto-wrap">
      <div class="sobre-foto-frame">
        <img src="FOTO_LUIZ.jpg" alt="Luiz Gonzaga Sperotto">
      </div>
      <div class="sobre-badge"><strong>40</strong>anos de<br>varejo real</div>
    </div>
    <div class="sobre-text">
      <div class="sobre-quote">"Comecei aos 16 anos no varejo. Vi empresas prosperar e vi empresas fechar. Aprendi a diferença entre as duas."</div>
      <p class="sobre-bio"><strong style="color:var(--cream)">Luiz Gonzaga Sperotto</strong> construiu sua carreira no varejo brasileiro passando por todos os planos econômicos — Cruzado, Collor, Real — e por múltiplas crises. Manteve sua empresa viva quando a maioria fechava. Hoje, como proprietário de imóveis comerciais, acompanha diariamente a saúde financeira de lojistas e consegue prever o futuro de uma empresa antes que o próprio dono perceba.</p>
      <div class="sobre-conquistas">
        <div class="conquista">40 anos de varejo real — não de sala de aula</div>
        <div class="conquista">Sobreviveu a todos os planos econômicos do Brasil</div>
        <div class="conquista">Criador do Método GCI — Gestão de Custos Inteligente</div>
        <div class="conquista">Conselheiro ativo de micro e pequenos empresários</div>
        <div class="conquista">Linguagem direta, sem jargões, resultado no caixa</div>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="section-eyebrow">Conteúdo do curso</div>
  <h2 class="section-title">O que você vai<br><em>dominar</em></h2>
  <p class="section-desc">Módulos práticos pensados para o empresário que vive a rotina da loja. Sem teoria desnecessária — só o que você precisa para tomar decisões melhores.</p>
  <div class="aprender-grid">
    <div class="aprender-item"><div class="aprender-num">Módulo 01</div><div class="aprender-titulo">Apuração do Lucro Real</div><div class="aprender-desc">Aprenda a calcular o lucro verdadeiro da sua empresa, considerando todos os custos — inclusive os que a maioria esquece.</div></div>
    <div class="aprender-item"><div class="aprender-num">Módulo 02</div><div class="aprender-titulo">Ponto de Equilíbrio</div><div class="aprender-desc">Descubra o mínimo que sua empresa precisa faturar para não ter prejuízo — e use isso como meta de gestão mensal.</div></div>
    <div class="aprender-item"><div class="aprender-num">Módulo 03</div><div class="aprender-titulo">Controle e Redução de Custos</div><div class="aprender-desc">Identifique onde o dinheiro está vazando e reduza custos sem comprometer a operação e a qualidade da loja.</div></div>
    <div class="aprender-item"><div class="aprender-num">Módulo 04</div><div class="aprender-titulo">Formação de Preço de Vendas</div><div class="aprender-desc">Forme preços que vendem e que lucram — com base em custo real, não em achismo ou cópia da concorrência.</div></div>
    <div class="aprender-item"><div class="aprender-num">Módulo 05</div><div class="aprender-titulo">Saldo de Caixa x Lucro</div><div class="aprender-desc">Aprenda a diferença entre saldo de caixa e lucro. Muitos pequenos empresários tomam decisões erradas por achar que saldo de caixa é lucro — esse erro é crucial e acaba com a saúde financeira da empresa.</div></div>
  </div>
</section>

<section id="preco">
  <div class="section-eyebrow">Investimento</div>
  <h2 class="section-title" style="text-align:center;margin:0 auto 16px">Comece hoje<br><em>mesmo</em></h2>
  <p class="section-desc" style="text-align:center;margin:0 auto 60px">Um investimento que se paga na primeira decisão financeira certa que você tomar.</p>
  <div class="preco-wrap">
    <div class="preco-info">
      <div class="preco-label">Acesso completo ao Método GCI</div>
      <div style="font-size:20px;color:#e05a5a;text-decoration:line-through;font-weight:700;margin-bottom:4px;">De R$ 498,00</div>
      <div style="display:inline-block;background:var(--amarelo);color:var(--azul-escuro);font-family:'Barlow Condensed',sans-serif;font-size:11px;font-weight:800;letter-spacing:2px;text-transform:uppercase;padding:4px 12px;border-radius:4px;margin-bottom:10px;">🔥 Oferta de Lançamento</div>
      <div style="margin-bottom:4px;font-size:13px;font-weight:600;color:#6a84aa;letter-spacing:1px;text-transform:uppercase;">12 vezes de</div>
      <div class="preco-valor" style="font-size:72px;line-height:1;">R$ 20,37</div>
      <div style="font-size:15px;color:var(--amarelo);font-weight:600;margin-bottom:4px;">no cartão</div>
      <div style="font-size:13px;color:#6a84aa;margin-bottom:32px;">ou R$ 197,00 à vista</div>
      <ul class="preco-lista">
        <li>5 módulos com aulas práticas</li>
        <li>Planilhas editáveis prontas para usar</li>
        <li>Checklists de custo e fluxo de caixa</li>
        <li>12 vezes de R$ 20,37 no cartão</li>
        <li>Certificado de conclusão digital</li>
        <li>Suporte por e-mail</li>
      </ul>

      <div style="margin-top:24px;background:linear-gradient(135deg,rgba(245,208,32,0.15),rgba(245,208,32,0.05));border:2px solid var(--amarelo);border-radius:8px;padding:20px 24px;text-align:center;">
        <div style="font-size:28px;margin-bottom:8px;">🎁</div>
        <div style="font-family:'Barlow Condensed',sans-serif;font-size:10px;font-weight:800;letter-spacing:2px;text-transform:uppercase;color:var(--amarelo);margin-bottom:6px;">Bônus Exclusivo</div>
        <div style="font-family:'Playfair Display',serif;font-size:18px;font-weight:700;color:#f5f0e8;line-height:1.3;">2 horas de Mentoria Online<br>com Luiz Sperotto</div>
        <div style="font-size:12px;color:#6a84aa;margin-top:8px;">Sessão ao vivo · Exclusivo para alunos do curso</div>
      </div>
    </div>
    <div class="preco-cta">
      <div class="preco-cta-titulo">Garanta agora por apenas 12x de R$ 20,37!</div>
      <p class="preco-cta-desc">⚠️ Preço de lançamento por tempo limitado. Após esse período o valor voltará a R$ 498,00. Acesso imediato após confirmação do pagamento.</p>
      <a href="https://pay.hotmart.com/B52717954K?off=0uoksdcg&hotfeature=51" class="btn-comprar" target="_blank">Quero me inscrever agora</a>
      <div class="garantia-badge">
        <span class="gi">🛡️</span>
        <div><strong style="color:var(--amarelo);display:block">Garantia de 7 dias</strong>Seu dinheiro de volta sem perguntas caso não fique satisfeito.</div>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="section-eyebrow">Dúvidas frequentes</div>
  <h2 class="section-title" style="margin-bottom:40px">Perguntas<br><em>frequentes</em></h2>
  <div class="faq-list">
    <div class="faq-item">
      <button class="faq-btn" onclick="toggleFaq(this)">
        <span class="faq-pergunta">Como funciona a garantia de 7 dias?</span>
        <span class="faq-arrow">+</span>
      </button>
      <div class="faq-resposta"><div class="faq-resposta-inner">Você tem até 7 dias após a compra para pedir o reembolso integral, sem precisar dar nenhuma explicação. É seu direito garantido.</div></div>
    </div>
    <div class="faq-item">
      <button class="faq-btn" onclick="toggleFaq(this)">
        <span class="faq-pergunta">Como acesso o curso após a compra?</span>
        <span class="faq-arrow">+</span>
      </button>
      <div class="faq-resposta"><div class="faq-resposta-inner">Você receberá o acesso por e-mail imediatamente após a confirmação do pagamento. O curso fica disponível na plataforma Hotmart, acessível por computador, celular ou tablet.</div></div>
    </div>
    <div class="faq-item">
      <button class="faq-btn" onclick="toggleFaq(this)">
        <span class="faq-pergunta">O curso tem certificado de conclusão?</span>
        <span class="faq-arrow">+</span>
      </button>
      <div class="faq-resposta"><div class="faq-resposta-inner">Sim! Ao concluir o curso você recebe um certificado digital que pode ser compartilhado no LinkedIn e incluído no seu currículo.</div></div>
    </div>
    <div class="faq-item">
      <button class="faq-btn" onclick="toggleFaq(this)">
        <span class="faq-pergunta">Preciso ter conhecimento prévio em finanças?</span>
        <span class="faq-arrow">+</span>
      </button>
      <div class="faq-resposta"><div class="faq-resposta-inner">Não. O Método GCI foi criado para empresários que estão na rotina da loja — sem conhecimento técnico em finanças. A linguagem é direta e prática, sem jargões complicados.</div></div>
    </div>
    <div class="faq-item">
      <button class="faq-btn" onclick="toggleFaq(this)">
        <span class="faq-pergunta">Por quanto tempo tenho acesso ao conteúdo?</span>
        <span class="faq-arrow">+</span>
      </button>
      <div class="faq-resposta"><div class="faq-resposta-inner">O acesso é vitalício. Você pode assistir as aulas quantas vezes quiser, no seu ritmo, quando e onde preferir.</div></div>
    </div>
  </div>
</section>

<div class="cta-final">
  <div class="cta-final-content">
    <h2>Seu lucro real<br><em>começa aqui</em></h2>
    <p>Pare de gerir sua empresa no escuro. Com o Método GCI você vai saber exatamente onde seu dinheiro está — e tomar decisões com segurança a partir de hoje.</p>
    <a href="https://pay.hotmart.com/B52717954K?off=0uoksdcg&hotfeature=51" class="btn-primary" target="_blank" style="display:inline-block">Quero me inscrever agora →</a>
  </div>
</div>

<div class="seguranca">
  <div class="seg-item"><span>🔒</span> Compra 100% segura</div>
  <div class="seg-item"><span>⚡</span> Acesso imediato</div>
  <div class="seg-item"><span>🛡️</span> Garantia de 7 dias</div>
  <div class="seg-item"><span>📱</span> Acesso em qualquer dispositivo</div>
  <div class="seg-item"><span>🔐</span> Dados protegidos</div>
</div>

<div style="background:#0d2145;border-top:1px solid #1a3260;border-bottom:1px solid #1a3260;padding:48px 60px;text-align:center;">
  <p style="font-family:'Playfair Display',serif;font-size:26px;font-weight:700;color:#f5f0e8;margin-bottom:8px;">Ainda está em dúvida?</p>
  <p style="font-size:15px;color:#6a84aa;margin-bottom:24px;">Converse com nossa equipe agora mesmo pelo WhatsApp</p>
  <a href="https://wa.me/5527998801964?text=Ol%C3%A1%21+Tenho+d%C3%BAvidas+sobre+o+M%C3%A9todo+GCI+e+gostaria+de+saber+mais." target="_blank"
    style="display:inline-flex;align-items:center;gap:12px;background:#25d366;color:#fff;font-family:'Barlow Condensed',sans-serif;font-size:16px;font-weight:800;letter-spacing:2px;text-transform:uppercase;padding:18px 36px;border-radius:6px;text-decoration:none;transition:all 0.2s;">
    <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" fill="white" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
    Falar no WhatsApp
  </a>
</div>

<footer>
  <div class="footer-brand">Método <span>GCI</span></div>
  <div class="footer-copy">© 2025 Luiz Gonzaga Sperotto · Todos os direitos reservados</div>
</footer>

<script>
  function toggleFaq(btn) {
    const item = btn.closest('.faq-item');
    const isOpen = item.classList.contains('open');
    document.querySelectorAll('.faq-item.open').forEach(el => el.classList.remove('open'));
    if (!isOpen) item.classList.add('open');
  }
</script>
</body>
</html>
