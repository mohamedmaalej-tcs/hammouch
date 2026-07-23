<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Une question pour toi 💌</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,wght@0,300;0,500;0,600;1,500&family=Work+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-a:#FBEFE9;
    --bg-b:#F6E1DD;
    --plum:#43152A;
    --plum-soft:#6E3550;
    --rose:#D9718B;
    --rose-dark:#B8536F;
    --gold:#C79A54;
    --panel:#FFFCFB;
    --muted:#8C6B72;
    --whatsapp:#25D366;
    --whatsapp-dark:#1DA851;
    --shadow: 0 20px 50px -20px rgba(67,21,42,0.35);
  }
  *{box-sizing:border-box;}
  html,body{height:100%;}
  body{
    margin:0;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    font-family:'Work Sans', sans-serif;
    background:
      radial-gradient(circle at 15% 20%, var(--bg-b), transparent 55%),
      radial-gradient(circle at 85% 80%, var(--bg-b), transparent 55%),
      var(--bg-a);
    color:var(--plum);
    overflow:hidden;
    position:relative;
  }

  /* ambient floating hearts */
  .ambient{position:fixed; inset:0; pointer-events:none; z-index:0;}
  .ambient span{
    position:absolute;
    bottom:-40px;
    opacity:0.18;
    color:var(--rose);
    font-size:22px;
    animation:drift linear infinite;
  }
  @keyframes drift{
    0%{ transform:translateY(0) translateX(0) rotate(0deg); opacity:0; }
    10%{ opacity:0.2; }
    90%{ opacity:0.18; }
    100%{ transform:translateY(-110vh) translateX(20px) rotate(25deg); opacity:0; }
  }

  .card{
    position:relative;
    z-index:1;
    width:min(92vw, 460px);
    min-height:500px;
    background:var(--panel);
    border-radius:28px;
    box-shadow:var(--shadow);
    padding:38px 32px 32px;
    display:flex;
    flex-direction:column;
    border:1px solid rgba(199,154,84,0.25);
  }

  .dots{
    display:flex;
    gap:8px;
    justify-content:center;
    margin-bottom:26px;
  }
  .dots span{
    width:8px; height:8px; border-radius:50%;
    background:rgba(67,21,42,0.15);
    transition:background .3s, transform .3s;
  }
  .dots span.on{ background:var(--rose); transform:scale(1.2); }

  .screen{
    display:none;
    flex-direction:column;
    align-items:center;
    text-align:center;
    flex:1;
    position:relative;
    min-height:400px;
  }
  .screen.active{ display:flex; animation:fadeIn .5s ease; }
  @keyframes fadeIn{
    from{ opacity:0; transform:translateY(10px); }
    to{ opacity:1; transform:translateY(0); }
  }

  .eyebrow{
    font-family:'Work Sans', sans-serif;
    font-size:12px;
    letter-spacing:.14em;
    text-transform:uppercase;
    color:var(--gold);
    font-weight:600;
    margin-bottom:10px;
  }

  h1{
    font-family:'Fraunces', serif;
    font-weight:500;
    font-size:clamp(24px, 6vw, 30px);
    line-height:1.25;
    margin:0 0 12px;
    color:var(--plum);
  }
  h1 em{
    font-style:italic;
    color:var(--rose-dark);
  }

  p.sub{
    font-size:15px;
    color:var(--muted);
    margin:0 0 28px;
    line-height:1.5;
    max-width:34ch;
  }

  .btn-row{
    position:relative;
    width:100%;
    flex:1;
    min-height:180px;
  }

  .btn{
    font-family:'Work Sans', sans-serif;
    font-weight:600;
    font-size:15px;
    border:none;
    border-radius:999px;
    cursor:pointer;
    padding:14px 30px;
    transition: transform .15s ease, box-shadow .15s ease, background .2s ease;
  }
  .btn-yes{
    background:var(--rose);
    color:#fff;
    box-shadow:0 10px 25px -8px rgba(217,113,139,0.7);
    position:relative;
    z-index:2;
  }
  .btn-yes:hover{ transform:translateY(-2px) scale(1.03); background:var(--rose-dark); }

  .btn-no{
    position:absolute;
    background:transparent;
    color:var(--muted);
    border:1.5px solid rgba(140,107,114,0.35);
    padding:12px 24px;
    font-size:14px;
    top:70px;
    left:50%;
    transform:translateX(-50%);
    white-space:nowrap;
  }
  .btn-no:hover{ color:var(--plum-soft); }

  .yes-wrap{
    display:flex;
    justify-content:center;
    margin-top:8px;
  }

  .dodge-msg{
    position:absolute;
    bottom:6px;
    left:50%;
    transform:translateX(-50%);
    font-size:12.5px;
    color:var(--gold);
    font-weight:600;
    opacity:0;
    transition:opacity .3s;
    white-space:nowrap;
  }
  .dodge-msg.show{ opacity:1; }

  /* food grid */
  .food-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:12px;
    width:100%;
    margin-bottom:22px;
  }
  .food-card{
    background:var(--bg-a);
    border:1.5px solid rgba(199,154,84,0.3);
    border-radius:16px;
    padding:16px 10px;
    cursor:pointer;
    font-family:'Work Sans', sans-serif;
    font-weight:600;
    font-size:14px;
    color:var(--plum);
    transition:transform .15s ease, background .2s ease, border-color .2s ease;
  }
  .food-card .emoji{
    display:block;
    font-size:26px;
    margin-bottom:6px;
  }
  .food-card:hover{
    background:#fff;
    border-color:var(--rose);
    transform:translateY(-3px);
  }

  .heart-particle{
    position:absolute;
    pointer-events:none;
    font-size:16px;
    color:var(--rose);
    animation:pop .7s ease forwards;
    z-index:5;
  }
  @keyframes pop{
    0%{ opacity:1; transform:translateY(0) scale(1); }
    100%{ opacity:0; transform:translateY(-30px) scale(1.3); }
  }

  .final-emoji{
    font-size:54px;
    margin-bottom:6px;
    animation:bounceIn .6s ease;
  }
  @keyframes bounceIn{
    0%{ transform:scale(.4); opacity:0; }
    60%{ transform:scale(1.12); opacity:1; }
    100%{ transform:scale(1); }
  }

  .restart{
    margin-top:auto;
    background:none;
    border:none;
    color:var(--muted);
    font-size:12.5px;
    text-decoration:underline;
    cursor:pointer;
    padding-top:18px;
  }

  /* whatsapp send button */
  .btn-whatsapp{
    display:inline-flex;
    align-items:center;
    gap:10px;
    background:var(--whatsapp);
    color:#fff;
    font-family:'Work Sans', sans-serif;
    font-weight:600;
    font-size:15px;
    border:none;
    border-radius:999px;
    padding:14px 28px;
    cursor:pointer;
    box-shadow:0 10px 25px -8px rgba(37,211,102,0.6);
    transition: transform .15s ease, box-shadow .15s ease, background .2s ease;
    text-decoration:none;
  }
  .btn-whatsapp:hover{ transform:translateY(-2px) scale(1.03); background:var(--whatsapp-dark); }
  .btn-whatsapp svg{ width:20px; height:20px; flex-shrink:0; }

  .send-hint{
    font-size:12px;
    color:var(--muted);
    margin-top:12px;
    max-width:30ch;
    line-height:1.5;
  }

  .sent-tag{
    font-size:13px;
    color:var(--whatsapp-dark);
    font-weight:600;
    margin-top:10px;
    opacity:0;
    transition:opacity .3s;
  }
  .sent-tag.show{ opacity:1; }

  @media (max-width:420px){
    .card{ padding:30px 22px 26px; min-height:460px; }
  }
</style>
</head>
<body>

<div class="ambient" id="ambient"></div>

<div class="card">
  <div class="dots" id="dots">
    <span class="on" data-step="1"></span>
    <span data-step="2"></span>
    <span data-step="3"></span>
  </div>

  <!-- Étape 1 : intro -->
  <div class="screen active" data-screen="intro">
    <div class="eyebrow">Une petite question</div>
    <h1>Ma belle , j'ai quelque chose <em>d'important</em> à te demander</h1>
    <p class="sub">Ça prend 30 secondes, promis. Enfin... si tu réponds du premier coup 😏</p>
    <div class="yes-wrap">
      <button class="btn btn-yes" onclick="goTo('q1')">Je t'écoute</button>
    </div>
  </div>

  <!-- Étape 2 : question 1 -->
  <div class="screen" data-screen="q1">
    <div class="eyebrow">Question n°1</div>
    <h1>Ya Kattousa, tu es <em>libre</em> aujourd'hui ?</h1>
    <p class="sub">Prends ton temps... enfin non, pas trop.</p>
    <div class="btn-row" id="row-q1">
      <div class="yes-wrap"><button class="btn btn-yes" onclick="goTo('q2')">Oui, je suis libre</button></div>
      <button class="btn btn-no" id="no-q1">Non, désolée</button>
      <div class="dodge-msg" id="msg-q1"></div>
    </div>
  </div>

  <!-- Étape 3 : question 2 -->
  <div class="screen" data-screen="q2">
    <div class="eyebrow">Question n°2</div>
    <h1>Ya Kattousa, un date rien que <em>nous deux</em>, ça te tente ?</h1>
    <p class="sub">Petit indice : la bonne réponse est à gauche.</p>
    <div class="btn-row" id="row-q2">
      <div class="yes-wrap"><button class="btn btn-yes" onclick="goTo('food')">Oui, avec plaisir</button></div>
      <button class="btn btn-no" id="no-q2">Non merci</button>
      <div class="dodge-msg" id="msg-q2"></div>
    </div>
  </div>

  <!-- Étape 4 : choix repas -->
  <div class="screen" data-screen="food">
    <div class="eyebrow">Dernière étape</div>
    <h1>On mange <em>quoi</em> ?</h1>
    <p class="sub">Choisis, et le rendez-vous est officiellement casé.</p>
    <div class="food-grid" id="food-grid"></div>
    <div class="btn-row" id="row-food" style="min-height:90px;">
      <button class="btn btn-no" id="no-food" style="top:8px;">Je ne veux pas choisir 😅</button>
      <div class="dodge-msg" id="msg-food"></div>
    </div>
  </div>

  <!-- Étape 5 : confirmation -->
  <div class="screen" data-screen="final">
    <div class="final-emoji" id="final-emoji">🎉</div>
    <div class="eyebrow">C'est officiel</div>
    <h1>Rendez-vous pris pour du <em id="final-food">...</em></h1>
    <p class="sub" id="final-msg">On se voit aujourd'hui. J'ai hâte 💕</p>

    <a class="btn-whatsapp" id="sendWhatsapp" href="#" target="_blank" rel="noopener">
      <svg viewBox="0 0 24 24" fill="currentColor"><path d="M17.6 6.32A8.86 8.86 0 0 0 12.05 4c-4.9 0-8.9 4-8.9 8.9 0 1.57.4 3.1 1.18 4.44L3 21l3.77-1.28a8.9 8.9 0 0 0 4.27 1.09h.01c4.9 0 8.9-4 8.9-8.9a8.86 8.86 0 0 0-2.35-5.59zM12.05 19.4h-.01a7.4 7.4 0 0 1-3.77-1.03l-.27-.16-2.24.76.75-2.18-.18-.28a7.4 7.4 0 0 1-1.14-3.94c0-4.09 3.33-7.42 7.43-7.42a7.37 7.37 0 0 1 5.25 2.18 7.37 7.37 0 0 1 2.17 5.25c0 4.09-3.33 7.42-7.42 7.42zm4.07-5.56c-.22-.11-1.31-.65-1.51-.72-.2-.07-.35-.11-.5.11-.15.22-.58.72-.71.87-.13.15-.26.16-.48.05-.22-.11-.94-.35-1.79-1.11-.66-.59-1.11-1.32-1.24-1.54-.13-.22-.01-.34.1-.45.1-.1.22-.26.33-.39.11-.13.15-.22.22-.37.07-.15.04-.28-.02-.39-.06-.11-.5-1.2-.68-1.65-.18-.43-.36-.37-.5-.38-.13-.01-.28-.01-.43-.01a.83.83 0 0 0-.6.28c-.2.22-.79.77-.79 1.87 0 1.1.81 2.17.92 2.32.11.15 1.6 2.44 3.87 3.42.54.23.96.37 1.29.48.54.17 1.03.15 1.42.09.43-.06 1.31-.53 1.5-1.05.18-.51.18-.95.13-1.05-.05-.1-.2-.16-.42-.27z"/></svg>
      Envoyer ma réponse
    </a>
    <div class="sent-tag" id="sentTag">💌 WhatsApp s'ouvre... il ne te reste qu'à appuyer sur envoyer !</div>

    <button class="restart" onclick="goTo('intro', true)">Recommencer</button>
  </div>

</div>

<script>
  // ⚠️ Numéro WhatsApp du destinataire (indicatif Tunisie +216 supposé — à corriger si besoin)
  const WHATSAPP_NUMBER = '21656101815';

  const stepMap = { intro:1, q1:1, q2:2, food:3, final:3 };
  let chosenFoodLabel = null;

  function goTo(screen, reset){
    document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
    document.querySelector(`[data-screen="${screen}"]`).classList.add('active');
    const step = stepMap[screen] || 1;
    document.querySelectorAll('#dots span').forEach(d=>{
      d.classList.toggle('on', Number(d.dataset.step) <= step);
    });
    if(reset){
      dodgeCounts = {};
      Object.keys(msgEls).forEach(k=> msgEls[k].classList.remove('show'));
      resetButtonPositions();
      document.getElementById('sentTag').classList.remove('show');
      chosenFoodLabel = null;
    }
  }

  // ---- runaway button logic ----
  const dodgeMessages = [
    "Pas si vite 😏",
    "Trop lent(e) !",
    "Tu ne m'auras pas comme ça",
    "Allez, insiste encore un peu",
    "Sérieusement ? 😅",
    "Ok tu es tenace...",
    "Bon d'accord, essaie encore"
  ];

  let dodgeCounts = {};
  const msgEls = {
    q1: document.getElementById('msg-q1'),
    q2: document.getElementById('msg-q2'),
    food: document.getElementById('msg-food'),
  };

  function setupDodge(btnId, rowId, msgKey){
    const btn = document.getElementById(btnId);
    const row = document.getElementById(rowId);
    let dodging = false;

    function dodge(e){
      e.preventDefault();
      if(dodging) return;
      dodging = true;

      const rowRect = row.getBoundingClientRect();
      const btnRect = btn.getBoundingClientRect();
      const maxX = Math.max(rowRect.width - btnRect.width, 10);
      const maxY = Math.max(rowRect.height - btnRect.height, 10);

      const newX = Math.random() * maxX;
      const newY = Math.random() * maxY;

      const oldLeft = btn.offsetLeft;
      const oldTop = btn.offsetTop;
      spawnHeart(row, oldLeft + btnRect.width/2, oldTop);

      btn.style.position = 'absolute';
      btn.style.transform = 'none';
      btn.style.left = newX + 'px';
      btn.style.top = newY + 'px';

      dodgeCounts[msgKey] = (dodgeCounts[msgKey]||0) + 1;
      const msgEl = msgEls[msgKey];
      const idx = Math.min(dodgeCounts[msgKey]-1, dodgeMessages.length-1);
      msgEl.textContent = dodgeMessages[idx];
      msgEl.classList.add('show');

      setTimeout(()=>{ dodging = false; }, 120);
    }

    btn.addEventListener('pointerenter', dodge);
    btn.addEventListener('click', dodge);
    btn.addEventListener('touchstart', dodge, {passive:false});
  }

  function spawnHeart(container, x, y){
    const h = document.createElement('span');
    h.className = 'heart-particle';
    h.textContent = '💗';
    h.style.left = x + 'px';
    h.style.top = y + 'px';
    container.appendChild(h);
    setTimeout(()=> h.remove(), 700);
  }

  function resetButtonPositions(){
    ['no-q1','no-q2'].forEach(id=>{
      const b = document.getElementById(id);
      b.style.position='absolute';
      b.style.left='50%';
      b.style.top='70px';
      b.style.transform='translateX(-50%)';
    });
    const nf = document.getElementById('no-food');
    nf.style.position='absolute';
    nf.style.left='50%';
    nf.style.top='8px';
    nf.style.transform='translateX(-50%)';
  }

  setupDodge('no-q1','row-q1','q1');
  setupDodge('no-q2','row-q2','q2');
  setupDodge('no-food','row-food','food');

  // ---- food choices ----
  const foods = [
    {emoji:'🍕', label:'Pizza'},
    {emoji:'🍣', label:'Sushi'},
    {emoji:'🍔', label:'Burger'},
    {emoji:'🌮', label:'Tacos'},
    {emoji:'🍝', label:'Pâtes'},
    {emoji:'🎲', label:'Surprise-moi'},
  ];
  const grid = document.getElementById('food-grid');
  foods.forEach(f=>{
    const card = document.createElement('button');
    card.className = 'food-card';
    card.innerHTML = `<span class="emoji">${f.emoji}</span>${f.label}`;
    card.onclick = ()=> chooseFood(f);
    grid.appendChild(card);
  });

  function chooseFood(f){
    chosenFoodLabel = f.label;
    document.getElementById('final-emoji').textContent = f.emoji;
    document.getElementById('final-food').textContent = f.label.toLowerCase();
    const msgs = {
      'Pizza':"J'apporte le parmesan, tu apportes le sourire 🍕",
      'Sushi':"Baguettes prêtes, cœur aussi 🍣",
      'Burger':"Ça va être juteux... comme cette histoire 🍔",
      'Tacos':"On va se salir les mains et rire beaucoup 🌮",
      'Pâtes':"Un peu comme dans Belle et le Clochard, non ? 🍝",
      'Surprise-moi':"Parfait, laisse-moi m'occuper de tout 🎲",
    };
    document.getElementById('final-msg').textContent = msgs[f.label] + " On se voit aujourd'hui Ya mezyena💕";
    setupWhatsappLink(f);
    goTo('final');
  }

  function setupWhatsappLink(f){
    const message = `Oui c'est validé ! 💕 On se voit aujourd'hui et j'ai choisi : ${f.emoji} ${f.label} !`;
    const encoded = encodeURIComponent(message);
    const link = document.getElementById('sendWhatsapp');
    link.href = `https://wa.me/${WHATSAPP_NUMBER}?text=${encoded}`;
    link.addEventListener('click', ()=>{
      document.getElementById('sentTag').classList.add('show');
    });
  }

  // ambient hearts
  const ambient = document.getElementById('ambient');
  const heartChars = ['💗','💓','💕'];
  for(let i=0;i<10;i++){
    const s = document.createElement('span');
    s.textContent = heartChars[Math.floor(Math.random()*heartChars.length)];
    s.style.left = Math.random()*100 + 'vw';
    s.style.animationDuration = (10 + Math.random()*10) + 's';
    s.style.animationDelay = (Math.random()*10) + 's';
    s.style.fontSize = (14 + Math.random()*14) + 'px';
    ambient.appendChild(s);
  }
</script>

</body>
</html>
