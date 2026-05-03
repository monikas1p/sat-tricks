<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8"/>  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>SAT Quick Tricks Guide</title>  
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@400;700;900&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet"/>  
<style>  
:root {  
  --math:#FF6B35; --math-light:#FFF0EB;  
  --rw:#7C3AED;   --rw-light:#F3EEFF;  
  --yellow:#FFD60A; --green:#06D6A0; --pink:#FF4D94; --blue:#0EA5E9;  
  --dark:#0F0F1A; --radius:20px;  
}  
*{margin:0;padding:0;box-sizing:border-box;}  
body{font-family:'DM Sans',sans-serif;background:#F7F5FF;color:var(--dark);overflow-x:hidden;}  
  
/* HERO */  
.hero{background:var(--dark);padding:60px 24px 80px;text-align:center;position:relative;overflow:hidden;}  
.hero::before{content:'';position:absolute;inset:0;  
  background:radial-gradient(ellipse at 20% 50%,#7C3AED44 0%,transparent 60%),  
             radial-gradient(ellipse at 80% 30%,#FF6B3544 0%,transparent 60%),  
             radial-gradient(ellipse at 50% 100%,#FFD60A22 0%,transparent 50%);}  
.hero-badge{display:inline-block;background:var(--yellow);color:var(--dark);font-family:'Unbounded',sans-serif;  
  font-size:11px;font-weight:700;letter-spacing:2px;padding:6px 18px;border-radius:50px;  
  margin-bottom:24px;position:relative;animation:bounceIn .6s ease;}  
.hero h1{font-family:'Unbounded',sans-serif;font-size:clamp(30px,6vw,60px);font-weight:900;  
  color:#fff;line-height:1.1;position:relative;animation:slideUp .7s ease .1s both;}  
.hero h1 .mc{color:var(--math);} .hero h1 .rc{color:#B78BFF;}  
.hero p{color:#aaa;font-size:16px;margin-top:16px;max-width:500px;margin:16px auto 0;  
  position:relative;animation:slideUp .7s ease .2s both;}  
.hero-stats{display:flex;justify-content:center;gap:32px;margin-top:40px;flex-wrap:wrap;  
  position:relative;animation:slideUp .7s ease .3s both;}  
.stat-num{font-family:'Unbounded',sans-serif;font-size:26px;font-weight:900;color:var(--yellow);}  
.stat-label{font-size:11px;color:#888;margin-top:2px;text-transform:uppercase;letter-spacing:1px;}  
  
/* TABS */  
.tabs-wrap{position:sticky;top:0;z-index:100;background:rgba(247,245,255,0.96);  
  backdrop-filter:blur(12px);border-bottom:2px solid #E8E4FF;padding:0 16px;}  
.tabs{display:flex;max-width:920px;margin:0 auto;}  
.tab-btn{flex:1;padding:14px 4px;border:none;background:none;font-family:'Unbounded',sans-serif;  
  font-size:10px;font-weight:700;cursor:pointer;color:#999;transition:all .25s;  
  border-bottom:3px solid transparent;margin-bottom:-2px;white-space:nowrap;}  
.tab-btn.math.active{color:var(--math);border-color:var(--math);}  
.tab-btn.rw.active{color:var(--rw);border-color:var(--rw);}  
.tab-btn.all.active{color:var(--dark);border-color:var(--dark);}  
.tab-btn.quiz-tab.active{color:var(--green);border-color:var(--green);}  
.tab-btn:hover:not(.active){color:var(--dark);}  
  
/* MAIN */  
.main{max-width:920px;margin:0 auto;padding:40px 20px 80px;}  
  
/* SEARCH */  
.search-wrap{margin-bottom:28px;position:relative;}  
.search-wrap input{width:100%;padding:15px 20px 15px 50px;border-radius:50px;border:2px solid #E8E4FF;  
  background:white;font-family:'DM Sans',sans-serif;font-size:15px;outline:none;transition:border-color .2s;color:var(--dark);}  
.search-wrap input:focus{border-color:var(--rw);}  
.si{position:absolute;left:18px;top:50%;transform:translateY(-50%);font-size:18px;pointer-events:none;}  
  
/* PROGRESS */  
.prog-wrap{background:white;border-radius:20px;padding:22px 26px;margin-bottom:32px;border:2px solid #E8E4FF;}  
.prog-wrap h3{font-family:'Unbounded',sans-serif;font-size:12px;margin-bottom:12px;}  
.prog-track{background:#F0EEF8;border-radius:50px;height:11px;overflow:hidden;margin-bottom:7px;}  
.prog-fill{height:100%;border-radius:50px;background:linear-gradient(90deg,var(--rw),var(--math));transition:width .6s ease;width:0%;}  
.prog-label{font-size:13px;color:#888;} .prog-label b{color:var(--dark);}  
  
/* SECTION HEADERS */  
.sec-hdr{display:flex;align-items:center;gap:14px;margin:48px 0 22px;}  
.sec-hdr:first-child{margin-top:0;}  
.sec-icon{width:46px;height:46px;border-radius:13px;display:flex;align-items:center;justify-content:center;font-size:21px;flex-shrink:0;}  
.mi{background:var(--math);} .ri{background:var(--rw);}  
.sec-title{font-family:'Unbounded',sans-serif;font-size:19px;font-weight:900;}  
.sec-sub{font-size:13px;color:#888;margin-top:3px;}  
  
/* ── FLASHCARD FLIP ── */  
.cards-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(255px,1fr));gap:16px;}  
  
.fc{height:215px;cursor:pointer;perspective:1000px;animation:fadeInUp .5s ease both;}  
.fc:nth-child(1){animation-delay:.04s} .fc:nth-child(2){animation-delay:.08s}  
.fc:nth-child(3){animation-delay:.12s} .fc:nth-child(4){animation-delay:.16s}  
.fc:nth-child(5){animation-delay:.20s} .fc:nth-child(6){animation-delay:.24s}  
.fc:nth-child(7){animation-delay:.28s} .fc:nth-child(8){animation-delay:.32s}  
.fc:nth-child(9){animation-delay:.36s} .fc:nth-child(10){animation-delay:.40s}  
.fc:nth-child(11){animation-delay:.44s} .fc:nth-child(12){animation-delay:.48s}  
.fc:nth-child(13){animation-delay:.52s}  
  
.fi{position:relative;width:100%;height:100%;transition:transform .5s cubic-bezier(.4,0,.2,1);transform-style:preserve-3d;}  
.fc.flipped .fi{transform:rotateY(180deg);}  
  
.ff,.fb{position:absolute;inset:0;border-radius:var(--radius);backface-visibility:hidden;  
  -webkit-backface-visibility:hidden;padding:20px;display:flex;flex-direction:column;  
  justify-content:space-between;border:2px solid transparent;overflow:hidden;}  
.ff{background:white;}  
.fb{transform:rotateY(180deg);}  
  
.ff::before,.fb::before{content:'';position:absolute;top:0;left:0;right:0;height:4px;border-radius:20px 20px 0 0;}  
.fc.math .ff::before,.fc.math .fb::before{background:linear-gradient(90deg,var(--math),var(--yellow));}  
.fc.rw   .ff::before,.fc.rw   .fb::before{background:linear-gradient(90deg,var(--rw),var(--pink));}  
.fc.math .fb{background:var(--math-light);}  
.fc.rw   .fb{background:var(--rw-light);}  
.fc:hover .ff{box-shadow:0 14px 30px rgba(0,0,0,.09);}  
.fc.math:hover .ff{border-color:var(--math);} .fc.rw:hover .ff{border-color:var(--rw);}  
  
.ctag{display:inline-flex;align-items:center;gap:4px;font-size:10px;font-weight:700;  
  text-transform:uppercase;letter-spacing:1px;padding:4px 10px;border-radius:50px;margin-bottom:9px;align-self:flex-start;}  
.fc.math .ctag{background:var(--math-light);color:var(--math);}  
.fc.rw   .ctag{background:var(--rw-light);color:var(--rw);}  
  
.ctitle{font-family:'Unbounded',sans-serif;font-size:13px;font-weight:700;line-height:1.35;flex:1;}  
.fhint{font-size:11px;color:#ccc;display:flex;align-items:center;gap:4px;margin-top:6px;}  
  
.blabel{font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:1.5px;margin-bottom:7px;}  
.fc.math .blabel{color:var(--math);} .fc.rw .blabel{color:var(--rw);}  
.btext{font-size:13px;color:#333;line-height:1.65;flex:1;overflow:auto;}  
.bexample{margin-top:9px;font-size:12px;font-style:italic;color:#666;}  
  
/* FORMULA STRIP */  
.fstrip{background:var(--dark);border-radius:20px;padding:26px;margin:38px 0 30px;overflow-x:auto;}  
.fstrip h3{font-family:'Unbounded',sans-serif;font-size:12px;color:var(--yellow);margin-bottom:16px;letter-spacing:1px;}  
.fpills{display:flex;gap:10px;flex-wrap:wrap;}  
.fp{background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.12);border-radius:11px;  
  padding:9px 14px;font-size:12px;color:#ddd;white-space:nowrap;}  
.fp span{color:var(--yellow);font-weight:700;}  
  
/* MEMORY AIDS */  
.mem-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:13px;margin-top:8px;}  
.mem-card{border-radius:15px;padding:18px;text-align:center;animation:fadeInUp .5s ease both;}  
.mem-card:nth-child(1){background:#FFF0EB;} .mem-card:nth-child(2){background:#F3EEFF;}  
.mem-card:nth-child(3){background:#ECFDF5;} .mem-card:nth-child(4){background:#FFF7E6;}  
.mem-emoji{font-size:30px;margin-bottom:9px;}  
.mem-title{font-family:'Unbounded',sans-serif;font-size:11px;font-weight:700;margin-bottom:5px;}  
.mem-text{font-size:12px;color:#555;line-height:1.5;}  
  
/* ══ QUIZ ══ */  
#quizSection{display:none;}  
#quizSection.active{display:block;}  
  
.quiz-hdr{text-align:center;margin-bottom:36px;}  
.quiz-hdr h2{font-family:'Unbounded',sans-serif;font-size:24px;font-weight:900;}  
.quiz-hdr p{color:#888;margin-top:8px;font-size:14px;}  
  
.qsetup{background:white;border-radius:22px;padding:34px;text-align:center;border:2px solid #E8E4FF;}  
.qsetup h3{font-family:'Unbounded',sans-serif;font-size:15px;margin-bottom:22px;}  
.qopts{display:flex;flex-wrap:wrap;gap:11px;justify-content:center;margin-bottom:26px;}  
.qopt{padding:11px 20px;border-radius:50px;border:2px solid #E8E4FF;background:white;  
  font-family:'DM Sans',sans-serif;font-size:14px;font-weight:600;cursor:pointer;transition:all .2s;}  
.qopt.sel.math{background:var(--math-light);border-color:var(--math);color:var(--math);}  
.qopt.sel.rw{background:var(--rw-light);border-color:var(--rw);color:var(--rw);}  
.qopt.sel.mixed{background:#FFFBE6;border-color:var(--yellow);color:#a07800;}  
.qopt:hover:not(.sel){border-color:#ccc;}  
.start-btn{padding:15px 42px;border-radius:50px;border:none;  
  background:linear-gradient(135deg,var(--rw),var(--math));color:white;  
  font-family:'Unbounded',sans-serif;font-size:13px;font-weight:700;cursor:pointer;transition:transform .2s,box-shadow .2s;}  
.start-btn:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(124,58,237,.35);}  
  
.qwrap{display:none;} .qwrap.active{display:block;animation:fadeInUp .4s ease;}  
.qprow{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;}  
.qnum{font-family:'Unbounded',sans-serif;font-size:12px;color:#888;}  
.qscore{background:var(--dark);color:var(--yellow);font-family:'Unbounded',sans-serif;  
  font-size:11px;font-weight:700;padding:6px 14px;border-radius:50px;}  
  
.qcard{background:white;border-radius:22px;padding:30px;min-height:210px;  
  border:2px solid #E8E4FF;margin-bottom:18px;position:relative;overflow:hidden;}  
.qcard::before{content:'';position:absolute;top:0;left:0;right:0;height:5px;border-radius:22px 22px 0 0;}  
.qcard.mq::before{background:linear-gradient(90deg,var(--math),var(--yellow));}  
.qcard.rq::before{background:linear-gradient(90deg,var(--rw),var(--pink));}  
  
.qstag{display:inline-block;font-size:10px;font-weight:700;text-transform:uppercase;  
  letter-spacing:1px;padding:4px 11px;border-radius:50px;margin-bottom:14px;}  
.mq .qstag{background:var(--math-light);color:var(--math);}  
.rq .qstag{background:var(--rw-light);color:var(--rw);}  
  
.qquestion{font-family:'Unbounded',sans-serif;font-size:15px;font-weight:700;line-height:1.45;margin-bottom:22px;}  
.qchoices{display:flex;flex-direction:column;gap:9px;}  
  
.cbtn{text-align:left;padding:13px 16px;border-radius:13px;border:2px solid #E8E4FF;background:white;  
  font-family:'DM Sans',sans-serif;font-size:13px;cursor:pointer;transition:all .18s;  
  display:flex;gap:11px;align-items:center;}  
.cbtn:hover:not(:disabled){border-color:#ccc;background:#FAFAFA;}  
.cletter{font-family:'Unbounded',sans-serif;font-size:11px;font-weight:700;color:#ccc;min-width:18px;}  
.cbtn.correct{background:#ECFDF5;border-color:var(--green);color:#065f46;}  
.cbtn.correct .cletter{color:var(--green);}  
.cbtn.wrong{background:#FFF0F0;border-color:#FF4444;color:#7f1d1d;}  
.cbtn.wrong .cletter{color:#FF4444;}  
.cbtn:disabled{cursor:default;}  
  
.qfb{margin-top:14px;padding:13px 16px;border-radius:13px;font-size:13px;line-height:1.6;display:none;}  
.qfb.show{display:block;animation:fadeIn .3s ease;}  
.qfb.cfb{background:#ECFDF5;color:#065f46;border:1px solid #6EE7B7;}  
.qfb.wfb{background:#FFF0F0;color:#7f1d1d;border:1px solid #FCA5A5;}  
  
.qnav{display:flex;justify-content:flex-end;}  
.nxt-btn{padding:13px 30px;border-radius:50px;border:none;background:var(--dark);color:var(--yellow);  
  font-family:'Unbounded',sans-serif;font-size:12px;font-weight:700;cursor:pointer;transition:transform .2s;display:none;}  
.nxt-btn.show{display:block;animation:fadeIn .3s ease;}  
.nxt-btn:hover{transform:translateY(-2px);}  
  
.qresults{display:none;text-align:center;background:white;border-radius:22px;  
  padding:46px 30px;border:2px solid #E8E4FF;}  
.qresults.show{display:block;animation:fadeInUp .5s ease;}  
.rscore{font-family:'Unbounded',sans-serif;font-size:62px;font-weight:900;  
  background:linear-gradient(135deg,var(--rw),var(--math));-webkit-background-clip:text;  
  -webkit-text-fill-color:transparent;background-clip:text;}  
.rlabel{font-size:15px;color:#888;margin-top:4px;margin-bottom:22px;}  
.rmsg{font-family:'Unbounded',sans-serif;font-size:17px;font-weight:700;margin-bottom:10px;}  
.rsub{font-size:13px;color:#888;margin-bottom:30px;}  
.retake-btn{padding:13px 34px;border-radius:50px;border:none;  
  background:linear-gradient(135deg,var(--rw),var(--math));color:white;  
  font-family:'Unbounded',sans-serif;font-size:12px;font-weight:700;cursor:pointer;transition:transform .2s;}  
.retake-btn:hover{transform:translateY(-2px);}  
  
.hidden{display:none!important;}  
  
/* FOOTER */  
.footer{text-align:center;padding:40px 20px;background:var(--dark);color:#666;font-size:13px;}  
.footer span{color:var(--yellow);}  
  
/* ANIMATIONS */  
@keyframes slideUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}  
@keyframes bounceIn{from{opacity:0;transform:scale(.8)}to{opacity:1;transform:scale(1)}}  
@keyframes fadeInUp{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:translateY(0)}}  
@keyframes fadeIn{from{opacity:0}to{opacity:1}}  
</style>  
</head>  
<body>  
  
<!-- HERO -->  
<div class="hero">  
  <div class="hero-badge">🎯 SAT PREP GUIDE</div>  
  <h1>Quick Tricks<br><span class="mc">Math</span> + <span class="rc">Reading</span></h1>  
  <p>Flip cards to learn tricks. Hit Quiz Mode to test yourself. Ace that SAT.</p>  
  <div class="hero-stats">  
    <div class="stat"><div class="stat-num">30+</div><div class="stat-label">Tricks</div></div>  
    <div class="stat"><div class="stat-num">2</div><div class="stat-label">Subjects</div></div>  
    <div class="stat"><div class="stat-num" id="heroBest">—</div><div class="stat-label">Quiz Best</div></div>  
  </div>  
</div>  
  
<!-- TABS -->  
<div class="tabs-wrap">  
  <div class="tabs">  
    <button class="tab-btn all active"  onclick="showGuide('all',this)">ALL</button>  
    <button class="tab-btn math"        onclick="showGuide('math',this)">📐 MATH</button>  
    <button class="tab-btn rw"          onclick="showGuide('rw',this)">📖 R&amp;W</button>  
    <button class="tab-btn quiz-tab"    onclick="showQuiz(this)">🧠 QUIZ</button>  
  </div>  
</div>  
  
<!-- MAIN -->  
<div class="main">  
  
<!-- GUIDE CONTENT -->  
<div id="gc">  
  
  <div class="search-wrap">  
    <span class="si">🔍</span>  
    <input type="text" id="searchInput" placeholder="Search tricks, topics, formulas…" oninput="searchCards()"/>  
  </div>  
  
  <div class="prog-wrap">  
    <h3>🃏 Cards Flipped</h3>  
    <div class="prog-track"><div class="prog-fill" id="progBar"></div></div>  
    <div class="prog-label">Flipped <b id="progCount">0</b> of <b id="progTotal">0</b> cards</div>  
  </div>  
  
  <!-- ════ MATH ════ -->  
  <div class="section" data-subject="math">  
    <div class="sec-hdr">  
      <div class="sec-icon mi">📐</div>  
      <div><div class="sec-title">Math Tricks</div><div class="sec-sub">Tap a card to flip it and reveal the trick</div></div>  
    </div>  
    <div class="cards-grid">  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">⚡ Algebra</div><div class="ctitle">Plug In Numbers</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Pick simple numbers (like 2 or 3) for variables, then test answer choices. Avoid 0 and 1 — they can make multiple answers look correct.</div><div class="bexample">💡 If x is even, plug x=2 and check which answer choice gives the right result.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">⚡ Algebra</div><div class="ctitle">Backsolve (Work Backwards)</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Plug answer choices into the equation. Start with B or C — if too big/small, you know which direction to go next.</div><div class="bexample">💡 3x+4=16: plug x=4 → 3(4)+4=16 ✓ Done instantly!</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📊 Data</div><div class="ctitle">Mean, Median & Skew</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Left skew → Mean &lt; Median. Right skew → Mean &gt; Median. The mean always chases the tail. Outliers move the mean but not the median.</div><div class="bexample">💡 Think: the tail drags the mean toward it.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📐 Geometry</div><div class="ctitle">Special Right Triangles</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">30-60-90: sides = x, x√3, 2x. 45-45-90: sides = x, x, x√2. Memorise these — they save you from using the Pythagorean theorem every time.</div><div class="bexample">💡 45-45-90 hypotenuse=8 → each leg = 4√2.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📈 Functions</div><div class="ctitle">Vertex Form Shortcut</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">y=a(x−h)²+k → vertex=(h,k). But h is inside the bracket so FLIP the sign: y=(x+3)²−5 → vertex=(−3,−5). No algebra needed.</div><div class="bexample">💡 The sign inside the bracket is always opposite the x-coordinate of the vertex.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">💡 Systems</div><div class="ctitle">No Solution vs. Infinite</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Same slope, different y-intercept → no solution (parallel lines). Same slope AND same intercept → infinite solutions (identical lines).</div><div class="bexample">💡 2x+4y=8 and x+2y=5 → same slope, different intercept → NO solution.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">⚙️ Exponents</div><div class="ctitle">Exponent Rules Fast</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">xᵃ·xᵇ=xᵃ⁺ᵇ | xᵃ÷xᵇ=xᵃ⁻ᵇ | (xᵃ)ᵇ=xᵃᵇ | x⁻ᵃ=1/xᵃ | x^(1/2)=√x. Negative exponent = flip. Fraction exponent = root.</div><div class="bexample">💡 8^(2/3) = (∛8)² = 2² = 4.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🔢 Percent</div><div class="ctitle">Percent Change Formula</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">% change = (New−Old)/Old × 100. For back-to-back percent changes, multiply the multipliers — never just add them.</div><div class="bexample">💡 +20% then −20%: 1.2×0.8=0.96 → net 4% loss, not 0%!</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🌀 Circles</div><div class="ctitle">Arc & Sector Proportions</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Arc length=(θ/360)×2πr. Sector area=(θ/360)×πr². Both are just a fraction of the full circle based on the central angle.</div><div class="bexample">💡 60° arc, r=6: arc=(60/360)×2π(6)=2π.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📉 Linear</div><div class="ctitle">Slope from Standard Form</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">For Ax+By=C, slope=−A/B and y-intercept=C/B. Or just rearrange to y=mx+b form — that's always the safest move.</div><div class="bexample">💡 2x+4y=8 → y=−½x+2. Slope=−½, y-int=2.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🔁 Ratios</div><div class="ctitle">Ratio & Proportion Trick</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">For ratio word problems, use a multiplier k: if ratio is 3:5, call them 3k and 5k, then use the total to find k. Works every time.</div><div class="bexample">💡 Boys:girls=3:5, total=40. 3k+5k=40 → k=5 → 15 boys, 25 girls.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📐 Triangles</div><div class="ctitle">Similar Triangle Ratios</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Similar triangles: all corresponding sides share the same ratio. Set up a proportion with two known sides to find the unknown. Check AA similarity.</div><div class="bexample">💡 Sides 3,4,5 and 6,?,10 → ratio=2 → missing side=8.</div></div>  
        </div>  
      </div>  
  
      <div class="fc math" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🧮 Counting</div><div class="ctitle">Fundamental Counting Principle</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Multiply choices at each step. Ordered arrangements: n!. Combinations (order doesn't matter): nCr=n!/(r!(n−r)!). Permutations: nPr=n!/(n−r)!</div><div class="bexample">💡 5 shirts × 3 pants = 15 outfits. Choose 2 from 4: 4!/(2!2!)=6.</div></div>  
        </div>  
      </div>  
  
    </div><!-- end math cards -->  
  
    <div class="fstrip">  
      <h3>⚡ MUST-KNOW FORMULAS</h3>  
      <div class="fpills">  
        <div class="fp">Slope: <span>(y₂−y₁)/(x₂−x₁)</span></div>  
        <div class="fp">Distance: <span>√((Δx)²+(Δy)²)</span></div>  
        <div class="fp">Midpoint: <span>((x₁+x₂)/2,(y₁+y₂)/2)</span></div>  
        <div class="fp">Quadratic: <span>(−b±√(b²−4ac))/2a</span></div>  
        <div class="fp">Circle: <span>(x−h)²+(y−k)²=r²</span></div>  
        <div class="fp">SOHCAHTOA: <span>sin=O/H cos=A/H tan=O/A</span></div>  
        <div class="fp">30-60-90: <span>x, x√3, 2x</span></div>  
        <div class="fp">Compound: <span>A=P(1+r/n)^(nt)</span></div>  
      </div>  
    </div>  
  </div><!-- end math section -->  
  
  <!-- ════ R&W ════ -->  
  <div class="section" data-subject="rw">  
    <div class="sec-hdr">  
      <div class="sec-icon ri">📖</div>  
      <div><div class="sec-title">Reading & Writing Tricks</div><div class="sec-sub">Tap a card to flip it and reveal the trick</div></div>  
    </div>  
    <div class="cards-grid">  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📌 Strategy</div><div class="ctitle">Read the Question FIRST</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Read the question before the passage. Your brain will automatically highlight relevant info as you read instead of absorbing everything blindly.</div><div class="bexample">💡 Saves 30–60 seconds per question — that adds up to minutes over the whole test.</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">✏️ Grammar</div><div class="ctitle">Concision is King</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">The shortest answer that preserves full meaning is almost always correct. SAT eliminates redundancy. If two choices are grammatically fine, pick shorter.</div><div class="bexample">💡 "was aware of the fact that" → just "knew".</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🔗 Punctuation</div><div class="ctitle">The FANBOYS Rule</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">For And Nor But Or Yet So join two independent clauses with a comma before them. Without FANBOYS use a semicolon or period — never a lone comma.</div><div class="bexample">💡 "I studied, but I was nervous." ✓ "I studied, I was nervous." ✗ (comma splice)</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🎯 Evidence</div><div class="ctitle">Evidence Must Be Direct</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">The correct evidence quote must explicitly state the claim — not just relate to it. SAT wants direct proof, not implied or thematic connections.</div><div class="bexample">💡 Claim: "scientists were surprised." Evidence must say "unexpected" — not just describe the finding.</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📝 Transitions</div><div class="ctitle">Transition Word Categories</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Contrast: however, although, despite. Addition: furthermore, additionally. Cause: therefore, thus. Example: for instance, such as. Decide: same or opposite direction?</div><div class="bexample">💡 Read the sentences before and after the blank, then match the transition category.</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📚 Vocab</div><div class="ctitle">Context Over Dictionary</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">SAT vocab tests precision in context, not definitions. "Critical" can mean important OR disapproving — the surrounding sentences tell you which one applies.</div><div class="bexample">💡 "Critical acclaim" = praise. "Critical of the policy" = disapproval. Same word!</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">✍️ Grammar</div><div class="ctitle">Subject-Verb Agreement Trap</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Cross out everything between subject and verb. "The box of chocolates [is/are]" → "The box… is." Don't be tricked by the noun closest to the verb.</div><div class="bexample">💡 "The group of students is studying." ✓ — group is singular.</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">📊 Data &amp; Text</div><div class="ctitle">Match Data to the Claim</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Correct answers must match BOTH the data AND the text. An answer matching only one is a trap. Always verify exact numbers before choosing.</div><div class="bexample">💡 Beware of approximate comparisons that look right but don't match the precise data.</div></div>  
        </div>  
      </div>  
  
      <div class="fc rw" onclick="flipCard(this)">  
        <div class="fi">  
          <div class="ff"><div><div class="ctag">🧵 Rhetoric</div><div class="ctitle">Purpose of the Sentence</div></div><div class="fhint">🔄 Tap to flip</div></div>  
          <div class="fb"><div class="blabel">The Trick</div><div class="btext">Ask: does this sentence introduce, contradict, support, or conclude? Read the sentence before and after to find its logical role in the argument.</div><div class="bexample">💡 "For example"=illustrates. "However"=contradicts. "In addition"=builds on.</div></div>  
        </div>  
      </div>  
  
    </div><!-- end rw cards -->  
  
    <div class="sec-hdr" style="margin-top:38px;">  
      <div><div class="sec-title">🧠 Memory Aids</div><div class="sec-sub">Quick mnemonics to lock in grammar rules</div></div>  
    </div>  
    <div class="mem-grid">  
      <div class="mem-card"><div class="mem-emoji">🎵</div><div class="mem-title">FANBOYS</div><div class="mem-text">For And Nor But Or Yet So — coordinating conjunctions</div></div>  
      <div class="mem-card"><div class="mem-emoji">👥</div><div class="mem-title">Pronoun Cases</div><div class="mem-text">Subject: I/he/she/they · Object: me/him/her/them</div></div>  
      <div class="mem-card"><div class="mem-emoji">🔀</div><div class="mem-title">It's vs. Its</div><div class="mem-text">"It's"=it is. "Its"=belonging to it. Apostrophe = contraction!</div></div>  
      <div class="mem-card"><div class="mem-emoji">📍</div><div class="mem-title">Who vs. Whom</div><div class="mem-text">He/she → who. Him/her → whom.</div></div>  
    </div>  
  
  </div><!-- end rw section -->  
  
</div><!-- end gc -->  
  
<!-- ══ QUIZ SECTION ══ -->  
<div id="quizSection">  
  
  <div class="quiz-hdr">  
    <h2>🧠 Quiz Mode</h2>  
    <p>Test yourself on SAT tricks — instant feedback on every answer.</p>  
  </div>  
  
  <div class="qsetup" id="qsetup">  
    <h3>Choose your quiz topic</h3>  
    <div class="qopts">  
      <button class="qopt math sel" data-topic="math" onclick="selTopic(this)">📐 Math Only</button>  
      <button class="qopt rw"       data-topic="rw"   onclick="selTopic(this)">📖 Reading &amp; Writing</button>  
      <button class="qopt mixed"    data-topic="mixed" onclick="selTopic(this)">🎯 Mixed (Both)</button>  
    </div>  
    <button class="start-btn" onclick="startQuiz()">Start Quiz →</button>  
  </div>  
  
  <div class="qwrap" id="qwrap">  
    <div class="qprow">  
      <div class="qnum" id="qnum">Question 1 of 10</div>  
      <div class="qscore">Score: <span id="liveScore">0</span></div>  
    </div>  
    <div class="qcard" id="qcard">  
      <div class="qstag" id="qstag"></div>  
      <div class="qquestion" id="qq"></div>  
      <div class="qchoices"  id="qc"></div>  
      <div class="qfb"       id="qfb"></div>  
    </div>  
    <div class="qnav"><button class="nxt-btn" id="nxtBtn" onclick="nextQ()">Next →</button></div>  
  </div>  
  
  <div class="qresults" id="qresults">  
    <div class="rscore" id="rscore"></div>  
    <div class="rlabel">Questions Correct</div>  
    <div class="rmsg"  id="rmsg"></div>  
    <div class="rsub"  id="rsub"></div>  
    <button class="retake-btn" onclick="retake()">Try Again →</button>  
  </div>  
  
</div><!-- end quiz -->  
  
</div><!-- end main -->  
  
<div class="footer">Made with 💛 for SAT success · <span>Good luck on test day!</span></div>  
  
<script>  
/* ── FLIP ── */  
const flipped=new Set();  
function flipCard(c){c.classList.toggle('flipped');flipped.add(c);updProg();}  
function updProg(){  
  const t=document.querySelectorAll('.fc').length;  
  document.getElementById('progCount').textContent=flipped.size;  
  document.getElementById('progTotal').textContent=t;  
  document.getElementById('progBar').style.width=(flipped.size/t*100)+'%';  
}  
window.addEventListener('DOMContentLoaded',()=>{  
  document.getElementById('progTotal').textContent=document.querySelectorAll('.fc').length;  
});  
  
/* ── TABS ── */  
function showGuide(sub,btn){  
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));  
  btn.classList.add('active');  
  document.getElementById('gc').classList.remove('hidden');  
  document.getElementById('quizSection').classList.remove('active');  
  document.querySelectorAll('.section').forEach(s=>{  
    s.classList.toggle('hidden',sub!=='all'&&s.dataset.subject!==sub);  
  });  
}  
function showQuiz(btn){  
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));  
  btn.classList.add('active');  
  document.getElementById('gc').classList.add('hidden');  
  document.getElementById('quizSection').classList.add('active');  
}  
  
/* ── SEARCH ── */  
function searchCards(){  
  const q=document.getElementById('searchInput').value.toLowerCase();  
  document.querySelectorAll('.fc').forEach(c=>{  
    c.style.display=(!q||c.textContent.toLowerCase().includes(q))?'':'none';  
  });  
}  
  
/* ── QUIZ DATA ── */  
const QS={  
  math:[  
    {q:"When using Plug In, which numbers should you AVOID?",ch:["2 and 3","0 and 1","5 and 10","Negative numbers"],a:1,  
     ex:"0 and 1 have special properties that can make multiple answers work, giving false positives."},  
    {q:"y = 2(x+3)² − 5. What is the vertex?",ch:["(3,−5)","(−3,5)","(−3,−5)","(3,5)"],a:2,  
     ex:"In vertex form y=a(x−h)²+k, vertex=(h,k). Inside the bracket x+3 means h=−3 (flip the sign). k=−5."},  
    {q:"Two lines have the same slope but different y-intercepts. How many solutions?",ch:["One","Two","None","Infinite"],a:2,  
     ex:"Same slope = parallel lines. Parallel lines never intersect → no solutions."},  
    {q:"What does 8^(2/3) equal?",ch:["4","2","16","6"],a:0,  
     ex:"8^(2/3)=(∛8)²=2²=4. Denominator of the fraction = root, numerator = power."},  
    {q:"In a right-skewed distribution, which is true?",ch:["Mean > Median","Mean < Median","Mean = Median","Cannot tell"],a:0,  
     ex:"The tail pulls the mean toward it. Right tail → mean gets pulled right, above the median."},  
    {q:"Arc length for a 90° arc in a circle with radius 4?",ch:["π","2π","4π","8π"],a:1,  
     ex:"Arc=(θ/360)×2πr=(90/360)×2π(4)=¼×8π=2π."},  
    {q:"Slope of the line 4x + 2y = 10 is:",ch:["4","2","−2","−4"],a:2,  
     ex:"Rearrange: 2y=−4x+10 → y=−2x+5. Slope=−2."},  
    {q:"45-45-90 triangle with legs of length 5. The hypotenuse is:",ch:["5√2","5√3","10","5"],a:0,  
     ex:"45-45-90 sides are x, x, x√2. Legs=5, so hypotenuse=5√2."},  
    {q:"Boys:girls = 3:5, total students = 40. How many boys?",ch:["15","24","20","12"],a:0,  
     ex:"Use multiplier: 3k+5k=40 → k=5. Boys=3×5=15."},  
    {q:"Which exponent rule is correct?",ch:["xᵃ·xᵇ = xᵃᵇ","(xᵃ)ᵇ = xᵃᵇ","xᵃ÷xᵇ = xᵃ⁺ᵇ","x⁻ᵃ = −xᵃ"],a:1,  
     ex:"(xᵃ)ᵇ=xᵃᵇ is correct. xᵃ·xᵇ=xᵃ⁺ᵇ (add, not multiply). xᵃ÷xᵇ=xᵃ⁻ᵇ. x⁻ᵃ=1/xᵃ."},  
  ],  
  rw:[  
    {q:"Two clauses joined by a FANBOYS word need what punctuation before it?",ch:["Semicolon","Comma","Colon","Period"],a:1,  
     ex:"Independent clause + comma + FANBOYS + independent clause. The comma goes BEFORE the conjunction."},  
    {q:"Two choices are both grammatically correct. How do you choose?",ch:["Pick the longer","Pick the shorter","Pick more detailed","Random"],a:1,  
     ex:"The SAT rewards concision. Shortest correct answer preserving full meaning wins."},  
    {q:"'It's raining.' The word 'It's' is a:",ch:["Possessive pronoun","Contraction of 'it is'","Adjective","Verb"],a:1,  
     ex:"It's = it is (contraction). Its = possessive. Apostrophe signals contraction, not possession."},  
    {q:"Best evidence for 'the researcher was surprised' would contain:",ch:["Description of the discovery","The word 'unexpected'","Statistics from the study","The researcher's name"],a:1,  
     ex:"Evidence must explicitly state the claim. If the claim says 'surprised,' the quote must say 'unexpected' or similar."},  
    {q:"'___, the new policy proved effective despite early doubts.' Best transition?",ch:["For instance","Ultimately","However","In addition"],a:1,  
     ex:"'Ultimately' signals a final result or conclusion, fitting a sentence about an outcome being proven over time."},  
    {q:"'Who/Whom should I contact?' Which is correct?",ch:["Who","Whom","Either works","Depends on formality"],a:1,  
     ex:"Replace with him → 'I should contact him' → use Whom. Replace with he → use Who."},  
    {q:"'Critical acclaim' — here 'critical' most likely means:",ch:["Negative","Fault-finding","Expert and approving","Urgent"],a:2,  
     ex:"Context matters. 'Critical acclaim' is a set phrase meaning expert praise — not negative criticism."},  
    {q:"'The team of researchers [was/were] awarded.' Correct?",ch:["Was","Were","Either fine","Depends"],a:0,  
     ex:"'Team' is the singular subject. Cross out 'of researchers' → 'The team was awarded.' Singular verb."},  
    {q:"For a sentence-function question, what should you read?",ch:["Only that sentence","Sentence before and after","The whole paragraph","First sentence only"],a:1,  
     ex:"A sentence's function (introduce, contradict, support, conclude) is revealed by how it relates to surrounding sentences."},  
    {q:"A graph shows Group A=75, Group B=80. Claim: 'B scored significantly higher.' This is:",ch:["Supported","Not supported — difference is small","Unsupported without stats","Supported if diff is 10+"],a:1,  
     ex:"A 5-point gap may not be 'significant.' SAT answers must match both the data AND the text's exact wording."},  
  ]  
};  
  
let topic='math', pool=[], curr=0, score=0, best=null;  
const TQ=10;  
  
function selTopic(btn){  
  document.querySelectorAll('.qopt').forEach(b=>b.classList.remove('sel'));  
  btn.classList.add('sel');  
  topic=btn.dataset.topic;  
}  
  
function startQuiz(){  
  let p=[];  
  if(topic==='math')  p=QS.math.map(q=>({...q,sub:'math'}));  
  if(topic==='rw')    p=QS.rw.map(q=>({...q,sub:'rw'}));  
  if(topic==='mixed') p=[...QS.math.map(q=>({...q,sub:'math'})),...QS.rw.map(q=>({...q,sub:'rw'}))];  
  pool=p.sort(()=>Math.random()-.5).slice(0,TQ);  
  curr=0; score=0;  
  document.getElementById('qsetup').style.display='none';  
  document.getElementById('qresults').classList.remove('show');  
  document.getElementById('liveScore').textContent=0;  
  document.getElementById('qwrap').classList.add('active');  
  renderQ();  
}  
  
function renderQ(){  
  const q=pool[curr];  
  document.getElementById('qnum').textContent=`Question ${curr+1} of ${TQ}`;  
  const card=document.getElementById('qcard');  
  card.className='qcard '+(q.sub==='math'?'mq':'rq');  
  document.getElementById('qstag').textContent=q.sub==='math'?'📐 Math':'📖 Reading & Writing';  
  document.getElementById('qq').textContent=q.q;  
  const cc=document.getElementById('qc'); cc.innerHTML='';  
  ['A','B','C','D'].forEach((l,i)=>{  
    const b=document.createElement('button');  
    b.className='cbtn';  
    b.innerHTML=`<span class="cletter">${l}</span>${q.ch[i]}`;  
    b.onclick=()=>pick(i,b);  
    cc.appendChild(b);  
  });  
  const fb=document.getElementById('qfb'); fb.className='qfb'; fb.textContent='';  
  document.getElementById('nxtBtn').classList.remove('show');  
}  
  
function pick(idx,btn){  
  const q=pool[curr];  
  document.querySelectorAll('.cbtn').forEach(b=>b.disabled=true);  
  const fb=document.getElementById('qfb');  
  if(idx===q.a){  
    score++; document.getElementById('liveScore').textContent=score;  
    btn.classList.add('correct');  
    fb.className='qfb cfb show'; fb.textContent='✅ Correct! '+q.ex;  
  } else {  
    btn.classList.add('wrong');  
    document.querySelectorAll('.cbtn')[q.a].classList.add('correct');  
    fb.className='qfb wfb show'; fb.textContent='❌ Not quite. '+q.ex;  
  }  
  document.getElementById('nxtBtn').classList.add('show');  
}  
  
function nextQ(){  
  curr++;  
  if(curr>=TQ){showResults();return;}  
  document.getElementById('nxtBtn').classList.remove('show');  
  renderQ();  
}  
  
function showResults(){  
  document.getElementById('qwrap').classList.remove('active');  
  const r=document.getElementById('qresults'); r.classList.add('show');  
  document.getElementById('rscore').textContent=`${score}/${TQ}`;  
  if(best===null||score>best){best=score; document.getElementById('heroBest').textContent=`${best}/${TQ}`;}  
  const pct=score/TQ;  
  let msg,sub;  
  if(pct===1)     {msg="Perfect Score! 🏆";sub="You're SAT-ready!";}  
  else if(pct>=.8){msg="Great work! 🎉";sub="Almost perfect — keep it up!";}  
  else if(pct>=.6){msg="Good effort! 📈";sub="Review the flip cards, then try again.";}  
  else            {msg="Keep practising! 💪";sub="Flip through the cards and retry.";}  
  document.getElementById('rmsg').textContent=msg;  
  document.getElementById('rsub').textContent=sub;  
}  
  
function retake(){  
  document.getElementById('qresults').classList.remove('show');  
  document.getElementById('qsetup').style.display='block';  
}  
</script>  
</body>  
</html>  
