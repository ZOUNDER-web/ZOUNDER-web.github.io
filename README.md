# ZOUNDER-web.github.io
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHEATCALAF_DUTY</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Rajdhani:wght@500;600;700&family=Space+Grotesk:wght@400;500&family=Vazirmatn:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-0: #06080a;
    --bg-1: #0c1210;
    --panel: rgba(20,26,22,0.72);
    --panel-border: rgba(255,255,255,0.07);
    --line: #232b26;
    --olive: #7c8f52;
    --olive-bright: #b9d17f;
    --amber: #ffb020;
    --text: #eeecdf;
    --text-dim: #7d8478;
    --mono: 'Space Grotesk', 'Vazirmatn', sans-serif;
  }
  *{ box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  html{ scroll-behavior:smooth; }
  body{
    margin:0;
    min-height:100vh;
    background:
      radial-gradient(ellipse 70% 45% at 50% -8%, rgba(124,143,82,0.16), transparent 60%),
      radial-gradient(ellipse 60% 40% at 85% 100%, rgba(255,176,32,0.05), transparent 60%),
      var(--bg-0);
    color:var(--text);
    font-family:'Vazirmatn', sans-serif;
    display:flex;
    justify-content:center;
    padding:56px 18px 48px;
    position:relative;
    overflow-x:hidden;
  }
  body::before{
    content:"";
    position:fixed; inset:0;
    background-image: repeating-linear-gradient(0deg, rgba(255,255,255,0.012) 0px, rgba(255,255,255,0.012) 1px, transparent 1px, transparent 3px);
    pointer-events:none;
  }
  body::after{
    content:"";
    position:fixed; inset:0;
    box-shadow: inset 0 0 160px rgba(0,0,0,0.75);
    pointer-events:none;
  }

  .wrap{ width:100%; max-width:400px; position:relative; z-index:1; }

  .fade-up{
    opacity:0; transform:translateY(10px);
    animation: fadeUp .6s cubic-bezier(.2,.7,.2,1) forwards;
  }
  @keyframes fadeUp{ to{ opacity:1; transform:translateY(0); } }

  .hud-top{
    display:flex; justify-content:space-between; align-items:center;
    font-family:var(--mono); font-size:10.5px; letter-spacing:0.06em;
    color:var(--text-dim); text-transform:uppercase;
    padding-bottom:14px; margin-bottom:32px;
    border-bottom:1px solid var(--line);
    animation-delay:.02s;
  }
  .hud-top .status{ display:flex; align-items:center; gap:6px; color:var(--olive-bright); }
  .hud-top .status i{
    width:6px; height:6px; border-radius:50%;
    background:var(--olive-bright); box-shadow:0 0 10px var(--olive-bright);
    animation:blink 2s ease-in-out infinite;
  }
  @keyframes blink{ 0%,100%{opacity:1;} 50%{opacity:0.3;} }

  /* ---- signature: orbiting reticle ---- */
  .reticle-box{
    position:relative; width:96px; height:96px; margin:2px auto 26px;
    animation-delay:.08s;
  }
  .reticle-box svg{ width:100%; height:100%; display:block; overflow:visible; }
  .r-ring{ fill:none; stroke:var(--olive); stroke-width:1; opacity:.5; }
  .r-ring.outer{ stroke-dasharray:3 7; animation:spin 22s linear infinite; transform-origin:48px 48px; }
  .r-ring.mid{ opacity:.28; }
  .r-cross{ stroke:var(--olive-bright); stroke-width:1.3; }
  .r-core{ fill:var(--bg-1); stroke:var(--amber); stroke-width:1.4; }
  .r-dot{ fill:var(--amber); }
  .sweep{ transform-origin:48px 48px; animation:spin 4s linear infinite; }
  @keyframes spin{ from{transform:rotate(0)} to{transform:rotate(360deg)} }

  h1{
    font-family:'Rajdhani', 'Vazirmatn', sans-serif;
    font-weight:700; font-size:28px; letter-spacing:0.03em;
    text-align:center; margin:0 0 6px; line-height:1;
    animation-delay:.12s;
  }
  h1 .accent{ color:var(--olive-bright); }

  .subtitle{
    text-align:center; font-family:var(--mono); font-size:11px;
    color:var(--text-dim); letter-spacing:0.12em; text-transform:uppercase;
    margin-bottom:38px; animation-delay:.16s;
  }
  .subtitle::before, .subtitle::after{ content:"—"; margin:0 8px; opacity:.4; }

  .channels{ display:flex; flex-direction:column; gap:12px; }

  .channel{
    position:relative; display:flex; align-items:center; gap:14px;
    padding:15px 16px;
    background:var(--panel);
    backdrop-filter: blur(6px);
    border:1px solid var(--panel-border);
    border-radius:10px;
    text-decoration:none; color:var(--text);
    transition: border-color .2s ease, transform .2s ease, background .2s ease, box-shadow .2s ease;
    animation-delay: calc(.2s + var(--i, 0) * .07s);
  }
  .channel::before{
    content:""; position:absolute; inset-inline-start:0; top:12%; bottom:12%;
    width:2.5px; border-radius:2px;
    background:var(--olive); opacity:.55;
    transition: background .2s ease, opacity .2s ease;
  }
  .channel:hover, .channel:focus-visible{
    border-color: rgba(185,209,127,0.35);
    background: rgba(28,36,28,0.85);
    transform: translateY(-2px);
    box-shadow: 0 10px 24px -12px rgba(0,0,0,0.6), 0 0 0 1px rgba(185,209,127,0.06);
    outline:none;
  }
  .channel:hover::before, .channel:focus-visible::before{ background:var(--amber); opacity:1; }
  .channel:focus-visible{ box-shadow: 0 0 0 2px var(--amber); }
  .channel:active{ transform: translateY(0) scale(.99); }

  .ch-icon{
    flex:0 0 auto; width:42px; height:42px; border-radius:9px;
    display:flex; align-items:center; justify-content:center;
    background: linear-gradient(155deg, #151b14, #0c100c);
    border:1px solid var(--line);
  }
  .ch-icon svg{ width:20px; height:20px; }

  .ch-body{ flex:1; min-width:0; }
  .ch-label{
    font-family:var(--mono); font-size:9.5px; color:var(--text-dim);
    letter-spacing:0.14em; text-transform:uppercase; margin-bottom:3px;
  }
  .ch-name{
    font-weight:600; font-size:15px; color:var(--text);
    white-space:nowrap; overflow:hidden; text-overflow:ellipsis;
  }
  .ch-arrow{ flex:0 0 auto; color:var(--olive-bright); opacity:.75; transition: transform .2s ease; }
  .channel:hover .ch-arrow{ transform: translateX(-3px); opacity:1; }

  footer{
    text-align:center; margin-top:38px;
    font-family:var(--mono); font-size:9.5px; letter-spacing:0.14em;
    text-transform:uppercase; color:#454b40;
    animation-delay:.5s;
  }
  footer .dash{ opacity:.5; margin:0 6px; }

  @media (prefers-reduced-motion: reduce){
    .fade-up{ animation:none; opacity:1; transform:none; }
    .sweep, .r-ring.outer, .hud-top .status i{ animation:none; }
  }
</style>
</head>
<body>
  <div class="wrap">

    <div class="hud-top fade-up">
      <span>CHANNEL // LINK</span>
      <span class="status"><i></i>آنلاین</span>
    </div>

    <div class="reticle-box fade-up" aria-hidden="true">
      <svg viewBox="0 0 96 96">
        <circle class="r-ring outer" cx="48" cy="48" r="43"/>
        <circle class="r-ring mid" cx="48" cy="48" r="32"/>
        <g class="sweep">
          <path d="M48,48 L48,8 A40,40 0 0,1 76,19 Z" fill="var(--olive)" opacity="0.16"/>
        </g>
        <g class="r-cross">
          <line x1="48" y1="4" x2="48" y2="18"/>
          <line x1="48" y1="78" x2="48" y2="92"/>
          <line x1="4" y1="48" x2="18" y2="48"/>
          <line x1="78" y1="48" x2="92" y2="48"/>
        </g>
        <circle class="r-core" cx="48" cy="48" r="13"/>
        <circle class="r-dot" cx="48" cy="48" r="2.6"/>
      </svg>
    </div>

    <h1 class="fade-up">CHEATCALAF<span class="accent">_DUTY</span></h1>
    <div class="subtitle fade-up">انتخاب کانال ارتباطی</div>

    <div class="channels">

      <a class="channel fade-up" style="--i:0" href="https://www.instagram.com/cheatcalaf_duty?igsh=dmo1cHA3azMycmx2&utm_source=qr" target="_blank" rel="noopener">
        <span class="ch-icon">
          <svg viewBox="0 0 24 24" fill="none">
            <defs>
              <linearGradient id="igGrad" x1="0" y1="24" x2="24" y2="0">
                <stop offset="0%" stop-color="#FFC24A"/>
                <stop offset="45%" stop-color="#E0507A"/>
                <stop offset="100%" stop-color="#8A3AB9"/>
              </linearGradient>
            </defs>
            <rect x="3" y="3" width="18" height="18" rx="5.5" stroke="url(#igGrad)" stroke-width="1.7"/>
            <circle cx="12" cy="12" r="4" stroke="url(#igGrad)" stroke-width="1.7"/>
            <circle cx="17.3" cy="6.7" r="1.15" fill="#E0507A"/>
          </svg>
        </span>
        <span class="ch-body">
          <span class="ch-label">Instagram</span>
          <span class="ch-name">cheatcalaf_duty@</span>
        </span>
        <span class="ch-arrow">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg>
        </span>
      </a>

      <a class="channel fade-up" style="--i:1" href="https://t.me/cheatcalaf_duty" target="_blank" rel="noopener">
        <span class="ch-icon">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M21.4 4.2 2.8 11.6c-1 .4-1 1.5.1 1.8l4.6 1.5 1.8 5.6c.3.9 1.4 1.1 2 .4l2.6-2.8 4.7 3.5c.8.6 1.9.1 2.1-.8l3-16.3c.2-1-.7-1.8-1.6-1.4Z" stroke="#4FA8E0" stroke-width="1.5" stroke-linejoin="round"/>
            <path d="M7.5 14.9 18 7.4 9.9 15.6" stroke="#4FA8E0" stroke-width="1.3" stroke-linejoin="round"/>
          </svg>
        </span>
        <span class="ch-body">
          <span class="ch-label">Telegram</span>
          <span class="ch-name">cheatcalaf_duty@</span>
        </span>
        <span class="ch-arrow">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg>
        </span>
      </a>

      <a class="channel fade-up" style="--i:2" href="https://rubika.ir/CHEATCALAF" target="_blank" rel="noopener">
        <span class="ch-icon">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M4 4h9.5L20 10.5V20H4Z" stroke="var(--olive-bright)" stroke-width="1.6" stroke-linejoin="round"/>
            <path d="M13.5 4v6.5H20" stroke="var(--olive-bright)" stroke-width="1.6" stroke-linejoin="round"/>
          </svg>
        </span>
        <span class="ch-body">
          <span class="ch-label">Rubika</span>
          <span class="ch-name">CHEATCALAF</span>
        </span>
        <span class="ch-arrow">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 6l6 6-6 6"/></svg>
        </span>
      </a>

    </div>

    <footer class="fade-up">ALL SYSTEMS<span class="dash">/</span>LINKED</footer>
  </div>
</body>
</html>