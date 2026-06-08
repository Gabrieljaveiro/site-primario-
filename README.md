<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover"/>
<title>Diego de Oliveira — Personal Trainer</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}

:root{
  --black:#080808;
  --white:#F5F0E8;
  --accent:#C8FF00;
  --dim:#1A1A1A;
  --muted:#888;
  --font-display:'Bebas Neue',sans-serif;
  --font-body:'DM Sans',sans-serif;
}

html,body{
  height:100%;
  overflow:hidden;
  background:var(--black);
  color:var(--white);
  font-family:var(--font-body);
  -webkit-tap-highlight-color:transparent;
  touch-action:none;
}

body{ cursor:none }
@media(max-width:768px){ body{ cursor:auto } }

/* CURSOR — desktop only */
#cursor{
  width:12px;height:12px;
  background:var(--accent);
  border-radius:50%;
  position:fixed;top:0;left:0;
  pointer-events:none;
  z-index:9999;
  transform:translate(-50%,-50%);
  transition:width .2s,height .2s;
  mix-blend-mode:difference;
  display:block;
}
#cursor.big{width:44px;height:44px}
@media(max-width:768px){#cursor{display:none}}

/* TRACK */
#track-wrapper{
  position:fixed;inset:0;
  overflow:hidden;
}
#track{
  display:flex;
  height:100%;
  width:100%;
  will-change:transform;
}

/* PANELS */
.panel{
  flex:none;
  width:100vw;
  height:100%;
  position:relative;
  overflow:hidden;
  display:flex;
  align-items:center;
  justify-content:center;
}

/* PROGRESS */
#progress{
  position:fixed;bottom:0;left:0;
  height:2px;background:var(--accent);
  width:0%;z-index:100;
  transition:width .6s cubic-bezier(.77,0,.175,1);
}

/* DOTS nav — mobile */
#dots{
  position:fixed;
  bottom:1.4rem;left:50%;
  transform:translateX(-50%);
  display:none;
  gap:6px;
  z-index:100;
  align-items:center;
}
@media(max-width:768px){#dots{display:flex}}
.dot{
  width:5px;height:5px;
  border-radius:50%;
  background:var(--muted);
  transition:background .3s,transform .3s;
}
.dot.active{background:var(--accent);transform:scale(1.4)}

/* PANEL COUNT — desktop */
#panel-count{
  position:fixed;bottom:2.5rem;left:3rem;
  z-index:50;font-size:.65rem;
  letter-spacing:.2em;color:var(--muted);
}
@media(max-width:768px){#panel-count{display:none}}

/* NAV */
nav{
  position:fixed;top:0;left:0;width:100%;
  padding:1.4rem 1.6rem;
  display:flex;justify-content:space-between;align-items:center;
  z-index:50;
  mix-blend-mode:difference;
}
.logo{
  font-family:var(--font-display);
  font-size:1.3rem;letter-spacing:.15em;color:var(--white);
}
.nav-hint{
  font-size:.65rem;color:var(--muted);
  letter-spacing:.2em;text-transform:uppercase;font-weight:300;
}
@media(max-width:768px){
  nav{padding:1.2rem 1.4rem}
  .nav-hint{display:none}
}

/* SCROLL HINT */
#scroll-hint{
  position:fixed;bottom:2.5rem;right:3rem;
  z-index:50;display:flex;flex-direction:column;
  align-items:center;gap:.6rem;
  opacity:1;transition:opacity .5s;
}
#scroll-hint span{
  font-size:.6rem;letter-spacing:.25em;
  text-transform:uppercase;color:var(--muted);
  writing-mode:vertical-rl;
}
#scroll-hint .line{width:1px;height:50px;background:var(--muted);position:relative;overflow:hidden}
#scroll-hint .line::after{
  content:'';position:absolute;top:-100%;left:0;
  width:1px;height:100%;background:var(--accent);
  animation:scrollLine 1.6s ease-in-out infinite;
}
@keyframes scrollLine{to{top:200%}}
@media(max-width:768px){#scroll-hint{display:none}}

/* REVEAL */
.reveal{opacity:0;transform:translateY(24px);transition:opacity .65s ease,transform .65s ease}
.reveal.visible{opacity:1;transform:translateY(0)}
.reveal-delay-1{transition-delay:.12s}
.reveal-delay-2{transition-delay:.24s}
.reveal-delay-3{transition-delay:.36s}
.reveal-delay-4{transition-delay:.48s}

/* NOISE */
body::after{
  content:'';position:fixed;inset:0;pointer-events:none;z-index:200;opacity:.025;
  background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

/* ===================== PANEL 1 — HERO ===================== */
#p1{background:var(--black)}
.hero-bg{position:absolute;inset:0;background:radial-gradient(ellipse 70% 80% at 65% 50%,#1c1c1c 0%,var(--black) 100%)}

.hero-img-block{
  position:absolute;inset:0;
  overflow:hidden;
}
.hero-img-block img{
  width:100%;height:100%;object-fit:cover;object-position:center 20%;
  filter:grayscale(25%) contrast(1.05);
  transform:scale(1.04);
  transition:transform 8s ease;
}
.hero-img-block::after{
  content:'';
  position:absolute;inset:0;
  background:
    linear-gradient(to right, rgba(8,8,8,.92) 0%, rgba(8,8,8,.55) 55%, rgba(8,8,8,.15) 100%),
    linear-gradient(to top, rgba(8,8,8,.7) 0%, transparent 40%);
}

.hero-content{
  position:relative;z-index:2;
  padding:0 5rem;
  max-width:700px;
  width:100%;
  align-self:center;
  margin-top:auto;
  margin-bottom:auto;
}
.hero-tag{
  font-size:.7rem;letter-spacing:.35em;text-transform:uppercase;
  color:var(--accent);margin-bottom:1.2rem;font-weight:500;
}
.hero-title{
  font-family:var(--font-display);
  font-size:clamp(4.5rem,10vw,9.5rem);
  line-height:.9;letter-spacing:.02em;color:var(--white);margin-bottom:1.5rem;
}
.hero-title em{font-style:normal;color:var(--accent);display:block}
.hero-sub{
  font-size:.95rem;color:var(--muted);font-weight:300;
  line-height:1.7;max-width:32ch;margin-bottom:2rem;
}
.btn{
  display:inline-flex;align-items:center;gap:.8rem;
  padding:.85rem 1.8rem;border:1px solid var(--accent);
  color:var(--accent);font-family:var(--font-body);
  font-size:.75rem;letter-spacing:.2em;text-transform:uppercase;
  text-decoration:none;transition:background .25s,color .25s,transform .25s;cursor:none;
}
.btn:hover{background:var(--accent);color:var(--black);transform:translateX(4px)}
.btn svg{transition:transform .25s}
.btn:hover svg{transform:translateX(4px)}

/* HERO — MOBILE */
@media(max-width:768px){
  .hero-img-block{
    width:100%;
    opacity:1;
  }
  .hero-img-block::after{
    background:
      linear-gradient(to bottom, rgba(8,8,8,.3) 0%, rgba(8,8,8,.75) 60%, rgba(8,8,8,.95) 100%),
      linear-gradient(to right, rgba(8,8,8,.6) 0%, transparent 100%);
  }
  .hero-content{
    padding:5rem 1.6rem 4rem;
    max-width:100%;
    display:flex;flex-direction:column;align-items:flex-start;
  }
  .hero-title{font-size:clamp(4.2rem,18vw,6rem)}
  .hero-sub{font-size:.88rem;max-width:100%}
  .btn{cursor:auto}
}

/* ===================== PANEL 2 — ABOUT ===================== */
#p2{background:var(--white);color:var(--black)}
.about-grid{display:grid;grid-template-columns:1fr 1fr;height:100%;width:100%}
.about-left{
  padding:5rem 4rem;display:flex;flex-direction:column;
  justify-content:center;border-right:1px solid #ddd;
}
.section-num{font-size:.62rem;letter-spacing:.3em;text-transform:uppercase;color:var(--muted);margin-bottom:.9rem}
.section-title{
  font-family:var(--font-display);
  font-size:clamp(2.6rem,5.5vw,5rem);
  line-height:.92;letter-spacing:.03em;margin-bottom:1.8rem;
}
.about-text{font-size:.9rem;line-height:1.85;color:#444;font-weight:300;max-width:38ch}
.about-text strong{font-weight:500;color:var(--black)}
.about-right{display:grid;grid-template-rows:1fr 1fr}
.stat-box{
  padding:2.5rem;display:flex;flex-direction:column;justify-content:flex-end;
  border-bottom:1px solid #ddd;transition:background .3s;
}
.stat-box:last-child{border-bottom:none}
.stat-box:hover{background:#eeead8}
.stat-number{font-family:var(--font-display);font-size:clamp(3.5rem,7vw,6.5rem);line-height:1;color:var(--black)}
.stat-label{font-size:.7rem;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);margin-top:.4rem}

@media(max-width:768px){
  .about-grid{grid-template-columns:1fr;grid-template-rows:auto auto}
  .about-left{padding:5rem 1.6rem 2rem;border-right:none;border-bottom:1px solid #ddd}
  .about-right{grid-template-rows:auto;grid-template-columns:1fr 1fr}
  .stat-box{padding:1.8rem 1.4rem;border-bottom:none}
  .stat-box:first-child{border-right:1px solid #ddd}
  .about-text{max-width:100%}
}

/* ===================== PANEL 3 — TRAJETÓRIA ===================== */
#p3{background:var(--dim)}
.traj-inner{width:100%;padding:4rem 5rem;display:flex;flex-direction:column;justify-content:center;height:100%}
.traj-header{
  display:flex;justify-content:space-between;align-items:flex-end;
  margin-bottom:3rem;border-bottom:1px solid #333;padding-bottom:1.8rem;
}
.traj-items{display:grid;grid-template-columns:repeat(3,1fr)}
.traj-item{
  padding:2rem 2.5rem 2rem 0;border-right:1px solid #333;
  transition:background .3s;
}
.traj-item:last-child{border-right:none;padding-right:0;padding-left:2.5rem}
.traj-item:nth-child(2){padding-left:2.5rem}
.traj-item:hover{background:rgba(200,255,0,.04)}
.traj-year{font-size:.6rem;letter-spacing:.3em;text-transform:uppercase;color:var(--accent);margin-bottom:.8rem}
.traj-place{font-family:var(--font-display);font-size:2rem;letter-spacing:.05em;margin-bottom:.6rem;line-height:1;color:var(--white)}
.traj-desc{font-size:.82rem;color:var(--muted);line-height:1.7;font-weight:300}

@media(max-width:768px){
  .traj-inner{padding:5rem 1.6rem 2rem;overflow-y:auto;justify-content:flex-start}
  .traj-header{flex-direction:column;align-items:flex-start;gap:.8rem}
  .traj-header p{text-align:left;max-width:100%}
  .traj-items{grid-template-columns:1fr;gap:0}
  .traj-item{
    padding:1.6rem 0;border-right:none;border-bottom:1px solid #333;
  }
  .traj-item:last-child{border-bottom:none;padding-left:0}
  .traj-item:nth-child(2){padding-left:0}
  .traj-place{font-size:2.4rem}
}

/* ===================== PANEL 4 — SERVIÇOS ===================== */
#p4{background:var(--black)}
.serv-wrap{width:100%;padding:4rem 5rem;display:grid;grid-template-columns:.9fr 1fr;gap:5rem;align-items:center}
.serv-intro{font-size:.88rem;color:var(--muted);line-height:1.8;font-weight:300;max-width:34ch}
.serv-list{display:flex;flex-direction:column}
.serv-item{
  padding:1.4rem 0;border-bottom:1px solid #1f1f1f;
  display:flex;justify-content:space-between;align-items:center;
  transition:padding-left .3s;
}
.serv-item:hover{padding-left:.7rem}
.serv-item:hover .serv-name{color:var(--accent)}
.serv-item:hover .serv-arrow{opacity:1;transform:translateX(0)}
.serv-name{
  font-family:var(--font-display);font-size:1.8rem;
  letter-spacing:.05em;color:var(--white);transition:color .3s;
}
.serv-arrow{
  opacity:0;transform:translateX(-6px);
  transition:opacity .3s,transform .3s;color:var(--accent);font-size:1.2rem;
}

@media(max-width:768px){
  .serv-wrap{
    grid-template-columns:1fr;gap:2rem;
    padding:5rem 1.6rem 2rem;align-items:flex-start;
  }
  .serv-intro{max-width:100%}
  .serv-name{font-size:2rem}
  .serv-arrow{opacity:1;transform:none}
}

/* ===================== PANEL 5 — CONTATO ===================== */
#p5{background:var(--accent);color:var(--black)}
.contact-inner{
  width:100%;padding:4rem 5rem;
  display:grid;grid-template-columns:1fr 1fr;gap:5rem;align-items:center;
}
#p5 .section-num{color:rgba(0,0,0,.4)}
.contact-tagline{font-size:.95rem;font-weight:300;line-height:1.7;max-width:36ch;color:rgba(0,0,0,.65)}
.contact-form{display:flex;flex-direction:column;gap:1rem}
.form-field{display:flex;flex-direction:column;gap:.35rem}
.form-field label{font-size:.62rem;letter-spacing:.25em;text-transform:uppercase;font-weight:500;color:rgba(0,0,0,.45)}
.form-field input,.form-field textarea{
  background:rgba(0,0,0,.08);border:1px solid rgba(0,0,0,.12);
  padding:.75rem .9rem;font-family:var(--font-body);font-size:.9rem;color:var(--black);
  outline:none;resize:none;transition:border-color .25s,background .25s;
}
.form-field input:focus,.form-field textarea:focus{border-color:var(--black);background:rgba(0,0,0,.12)}
.form-field input::placeholder,.form-field textarea::placeholder{color:rgba(0,0,0,.3)}
.btn-dark{
  display:flex;align-items:center;justify-content:space-between;
  padding:.9rem 1.4rem;background:var(--black);color:var(--accent);
  border:none;font-family:var(--font-body);font-size:.75rem;
  letter-spacing:.2em;text-transform:uppercase;
  cursor:pointer;transition:opacity .25s;margin-top:.4rem;width:100%;
}
.btn-dark:hover{opacity:.85}
.ig-link{
  display:inline-flex;align-items:center;gap:.6rem;margin-top:1.4rem;
  text-decoration:none;color:rgba(0,0,0,.55);font-size:.78rem;
  letter-spacing:.15em;text-transform:uppercase;font-weight:500;
  transition:color .25s,gap .25s;
}
.ig-link:hover{color:var(--black);gap:1rem}
.success-msg{
  display:none;background:var(--black);color:var(--accent);
  padding:.7rem 1rem;font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;margin-top:.4rem;
}

@media(max-width:768px){
  .contact-inner{
    grid-template-columns:1fr;gap:2rem;
    padding:5rem 1.6rem 3rem;align-items:flex-start;
    overflow-y:auto;
  }
  .contact-tagline{max-width:100%}
  #p5 .section-title{font-size:clamp(2.8rem,12vw,4rem)}
}
</style>
</head>
<body>

<div id="cursor"></div>

<nav>
  <div class="logo">DIEGOPERSONAL</div>
  <span class="nav-hint">Deslize para explorar &rarr;</span>
</nav>

<div id="track-wrapper">
  <div id="track">

    <!-- P1 HERO -->
    <section class="panel" id="p1">
      <div class="hero-bg"></div>
      <div class="hero-img-block">
        <img
          src="data:image/png;base64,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"
          alt="Diego Oliver Personal Trainer"
          onerror="this.style.display='none'"
        />
      </div>
      <div class="hero-content">
        <p class="hero-tag reveal">Personal Trainer &bull; São Paulo</p>
        <h1 class="hero-title reveal reveal-delay-1">Diego<em>de Oliveira</em></h1>
        <p class="hero-sub reveal reveal-delay-2">
          Transformação real começa com método, consistência e alguém que acredita no seu potencial antes de você.
        </p>
        <a href="https://www.instagram.com/o.diegoliver/" target="_blank" rel="noopener" class="btn reveal reveal-delay-3">
          Ver no Instagram
          <svg width="13" height="13" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.5"><line x1="1" y1="7" x2="13" y2="7"/><polyline points="8,2 13,7 8,12"/></svg>
        </a>
      </div>
    </section>

    <!-- P2 ABOUT -->
    <section class="panel" id="p2">
      <div class="about-grid">
        <div class="about-left">
          <p class="section-num reveal">01 / Quem sou</p>
          <h2 class="section-title reveal reveal-delay-1">Método.<br/>Resultado.<br/>Evolução.</h2>
          <p class="about-text reveal reveal-delay-2">
            Diego de Oliveira é um personal trainer com trajetória construída no chão das melhores academias de São Paulo.
            Sua abordagem combina <strong>ciência do movimento</strong> com escuta ativa — porque cada corpo tem uma
            história e cada treino precisa respeitá-la.<br/><br/>
            Hoje atua no <strong>Studio Mormaii Pinheiros</strong> como <strong>Coordenador Técnico e Professor</strong>, liderando equipes e levando sua expertise para alunos que buscam resultados sérios com qualidade de vida.
          </p>
        </div>
        <div class="about-right">
          <div class="stat-box reveal">
            <span class="stat-number">5+</span>
            <span class="stat-label">Anos de experiência</span>
          </div>
          <div class="stat-box reveal reveal-delay-1">
            <span class="stat-number">3</span>
            <span class="stat-label">Ambientes de atuação</span>
          </div>
        </div>
      </div>
    </section>

    <!-- P3 TRAJETÓRIA -->
    <section class="panel" id="p3">
      <div class="traj-inner">
        <div class="traj-header">
          <div>
            <p class="section-num">02 / Trajetória</p>
            <h2 class="section-title reveal" style="color:var(--white)">De onde<br/>vim.</h2>
          </div>
          <p style="font-size:.8rem;color:var(--muted);max-width:28ch;text-align:right;font-weight:300;line-height:1.7">
            Cada etapa moldou um profissional mais completo.
          </p>
        </div>
        <div class="traj-items">
          <div class="traj-item reveal">
            <p class="traj-year">Início de carreira</p>
            <h3 class="traj-place">Clube<br/>Guapira</h3>
            <p class="traj-desc">Primeiros passos como personal trainer, desenvolvendo metodologia e relacionamento com alunos.</p>
          </div>
          <div class="traj-item reveal reveal-delay-1">
            <p class="traj-year">Fase intermediária</p>
            <h3 class="traj-place">Academia<br/>Agit</h3>
            <p class="traj-desc">Aprofundamento em musculação e treino funcional, atendendo uma diversidade de perfis.</p>
          </div>
          <div class="traj-item reveal reveal-delay-2">
            <p class="traj-year">Atuação atual</p>
            <h3 class="traj-place">Studio Mormaii<br/>Pinheiros</h3>
            <p class="traj-desc">Coordenador Técnico e Professor numa das estruturas mais completas de São Paulo. Lidera a equipe e orienta alunos com método, presença e excelência.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- P4 SERVIÇOS -->
    <section class="panel" id="p4">
      <div class="serv-wrap">
        <div class="serv-left">
          <p class="section-num reveal" style="color:var(--accent)">03 / Serviços</p>
          <h2 class="section-title reveal reveal-delay-1" style="color:var(--white)">O que<br/>ofereço.</h2>
          <p class="serv-intro reveal reveal-delay-2">Cada modalidade é aplicada com avaliação prévia, periodização e acompanhamento contínuo. Sem atalhos.</p>
        </div>
        <div class="serv-list">
          <div class="serv-item reveal"><span class="serv-name">Personal Training</span><span class="serv-arrow">&#8594;</span></div>
          <div class="serv-item reveal reveal-delay-1"><span class="serv-name">Musculação</span><span class="serv-arrow">&#8594;</span></div>
          <div class="serv-item reveal reveal-delay-2"><span class="serv-name">Treino Funcional</span><span class="serv-arrow">&#8594;</span></div>
          <div class="serv-item reveal reveal-delay-3"><span class="serv-name">Emagrecimento</span><span class="serv-arrow">&#8594;</span></div>
          <div class="serv-item reveal reveal-delay-4"><span class="serv-name">Condicionamento</span><span class="serv-arrow">&#8594;</span></div>
        </div>
      </div>
    </section>

    <!-- P5 CONTATO -->
    <section class="panel" id="p5">
      <div class="contact-inner">
        <div>
          <p class="section-num">04 / Contato</p>
          <h2 class="section-title reveal" style="color:var(--black);font-size:clamp(2.8rem,6vw,5rem)">Pronto para<br/>começar?</h2>
          <p class="contact-tagline reveal reveal-delay-1">Dê o primeiro passo. Manda uma mensagem e Diego vai te responder pessoalmente.</p>
          <a class="ig-link reveal reveal-delay-2" href="https://www.instagram.com/o.diegoliver/" target="_blank" rel="noopener">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="5"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>
            @o.diegoliver
          </a>
        </div>
        <div>
          <form class="contact-form" onsubmit="handleSubmit(event)">
            <div class="form-field reveal">
              <label>Nome completo</label>
              <input type="text" placeholder="Seu nome" required autocomplete="name"/>
            </div>
            <div class="form-field reveal reveal-delay-1">
              <label>WhatsApp / E-mail</label>
              <input type="text" placeholder="Como prefere ser contactado?" autocomplete="off"/>
            </div>
            <div class="form-field reveal reveal-delay-2">
              <label>Objetivo</label>
              <textarea rows="3" placeholder="Emagrecimento, hipertrofia, saúde…"></textarea>
            </div>
            <button type="submit" class="btn-dark reveal reveal-delay-3">Enviar mensagem <span>&#8594;</span></button>
            <div class="success-msg" id="success-msg">Mensagem enviada! Diego entrará em contato.</div>
          </form>
        </div>
      </div>
    </section>

  </div>
</div>

<div id="progress"></div>
<div id="panel-count">01 / 05</div>
<div id="dots"></div>
<div id="scroll-hint">
  <span>Role</span>
  <div class="line"></div>
</div>

<script>
const track       = document.getElementById('track');
const panels      = document.querySelectorAll('.panel');
const progressBar = document.getElementById('progress');
const panelCount  = document.getElementById('panel-count');
const scrollHint  = document.getElementById('scroll-hint');
const cursor      = document.getElementById('cursor');
const dotsWrap    = document.getElementById('dots');
const TOTAL       = panels.length;

/* ---- DOTS (mobile) ---- */
const dots = [];
panels.forEach((_,i) => {
  const d = document.createElement('div');
  d.className = 'dot' + (i===0?' active':'');
  d.addEventListener('click', () => goToPanel(i));
  dotsWrap.appendChild(d);
  dots.push(d);
});

/* ---- CURSOR ---- */
document.addEventListener('mousemove', e => {
  cursor.style.left = e.clientX + 'px';
  cursor.style.top  = e.clientY + 'px';
});
document.querySelectorAll('a,button,.stat-box,.serv-item,.traj-item,.form-field input,.form-field textarea')
  .forEach(el => {
    el.addEventListener('mouseenter', () => cursor.classList.add('big'));
    el.addEventListener('mouseleave', () => cursor.classList.remove('big'));
  });

/* ---- STATE ---- */
let currentPanel = 0;
let isAnimating  = false;

/* ---- UPDATE UI ---- */
function updateUI(idx) {
  const pct = idx / (TOTAL - 1) * 100;
  progressBar.style.width = pct + '%';
  panelCount.textContent  = String(idx+1).padStart(2,'0') + ' / ' + String(TOTAL).padStart(2,'0');
  scrollHint.style.opacity = idx === 0 ? '1' : '0';
  dots.forEach((d,i) => d.classList.toggle('active', i===idx));
}

/* ---- GO TO PANEL ---- */
function goToPanel(idx) {
  if (idx < 0 || idx >= TOTAL || isAnimating) return;
  isAnimating  = true;
  currentPanel = idx;
  track.style.transition = 'transform .85s cubic-bezier(.77,0,.175,1)';
  track.style.transform  = `translateX(${-idx * 100}vw)`;
  updateUI(idx);
  panels[idx].querySelectorAll('.reveal').forEach(el => el.classList.add('visible'));
  setTimeout(() => { isAnimating = false; }, 900);
}

/* ---- WHEEL (desktop) ---- */
let accumulated = 0;
let wheelTimer;
window.addEventListener('wheel', e => {
  e.preventDefault();
  accumulated += Math.abs(e.deltaY) > Math.abs(e.deltaX) ? e.deltaY : e.deltaX;
  clearTimeout(wheelTimer);
  wheelTimer = setTimeout(() => { accumulated = 0; }, 180);
  if (Math.abs(accumulated) >= 80 && !isAnimating) {
    goToPanel(currentPanel + (accumulated > 0 ? 1 : -1));
    accumulated = 0;
  }
}, { passive: false });

/* ---- TOUCH (mobile) — follow finger + snap ---- */
let touchStartX = 0;
let touchStartY = 0;
let touchCurrentX = 0;
let isDragging = false;

window.addEventListener('touchstart', e => {
  if (isAnimating) return;
  touchStartX   = e.touches[0].clientX;
  touchStartY   = e.touches[0].clientY;
  touchCurrentX = touchStartX;
  isDragging    = true;
  track.style.transition = 'none';
}, { passive: true });

window.addEventListener('touchmove', e => {
  if (!isDragging || isAnimating) return;
  const dx = e.touches[0].clientX - touchStartX;
  const dy = e.touches[0].clientY - touchStartY;
  if (Math.abs(dy) > Math.abs(dx) && Math.abs(dy) > 8) { isDragging = false; return; }
  touchCurrentX = e.touches[0].clientX;
  const base = -currentPanel * window.innerWidth;
  const drag = Math.max(-window.innerWidth*.35, Math.min(window.innerWidth*.35, dx));
  track.style.transform = `translateX(${base + drag}px)`;
}, { passive: true });

window.addEventListener('touchend', e => {
  if (!isDragging) return;
  isDragging = false;
  const dx = touchCurrentX - touchStartX;
  if (Math.abs(dx) > 55) {
    goToPanel(currentPanel + (dx < 0 ? 1 : -1));
  } else {
    track.style.transition = 'transform .5s cubic-bezier(.77,0,.175,1)';
    track.style.transform  = `translateX(${-currentPanel * 100}vw)`;
  }
}, { passive: true });

/* ---- KEYBOARD ---- */
window.addEventListener('keydown', e => {
  if (['ArrowRight','ArrowDown'].includes(e.key)) { e.preventDefault(); goToPanel(currentPanel+1); }
  if (['ArrowLeft','ArrowUp'].includes(e.key))    { e.preventDefault(); goToPanel(currentPanel-1); }
  if (e.code === 'Space') { e.preventDefault(); goToPanel(currentPanel+1); }
});

/* ---- RESIZE ---- */
window.addEventListener('resize', () => {
  track.style.transition = 'none';
  track.style.transform  = `translateX(${-currentPanel * 100}vw)`;
});

/* ---- INIT ---- */
panels[0].querySelectorAll('.reveal').forEach(el => el.classList.add('visible'));
updateUI(0);
// Subtle Ken Burns on hero image
const heroImg = document.querySelector('.hero-img-block img');
if (heroImg) { setTimeout(() => { heroImg.style.transform = 'scale(1)'; }, 100); }

/* ---- FORM ---- */
function handleSubmit(e) {
  e.preventDefault();
  const msg = document.getElementById('success-msg');
  msg.style.display = 'block';
  e.target.reset();
  setTimeout(() => { msg.style.display = 'none'; }, 4000);
}
</script>
</body>
</html>
