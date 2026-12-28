<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#fff2f4">
<title>모아 — 나만의 단어장</title>
<style>
:root{
  --bg:#fff7f8;--paper:#fff;--ink:#3b272d;--muted:#967780;--line:#f7e3e7;
  --purple:#eb7a92;--purple-dark:#d45b76;--lav:#ffecef;--pink:#ffe4ea;
  --mint:#e5f6ef;--yellow:#fff4d8;--shadow:0 12px 35px rgba(145,74,90,.08);
  --radius:22px;
}
*{box-sizing:border-box}
html{min-height:100%;background:var(--bg)}
body{margin:0;color:var(--ink);font-family:-apple-system,BlinkMacSystemFont,"Apple SD Gothic Neo","Noto Sans KR",sans-serif;background:linear-gradient(160deg,#fff6f7 0%,#fff9fa 52%,#ffeff3 100%);min-height:100vh}
button,input,textarea,select{font:inherit}
button{cursor:pointer;-webkit-tap-highlight-color:transparent}

.screen-edge-glow{
  --edge-red:0;
  --edge-green:0;
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:15;
  display:none;
}
body.learning-active .screen-edge-glow{
  display:block;
}
.screen-edge-glow::before{
  content:"";
  position:absolute;
  inset:0;
  opacity:calc(var(--edge-red) * .95);
  background:radial-gradient(ellipse 38% 100% at 0% 50%, rgba(255, 64, 90, .42) 0%, rgba(255, 102, 124, .18) 45%, rgba(255, 102, 124, 0) 100%);
  transition:opacity .05s linear;
}
.screen-edge-glow::after{
  content:"";
  position:absolute;
  inset:0;
  opacity:calc(var(--edge-green) * .95);
  background:radial-gradient(ellipse 38% 100% at 100% 50%, rgba(42, 204, 132, .42) 0%, rgba(86, 222, 162, .18) 45%, rgba(86, 222, 162, 0) 100%);
  transition:opacity .05s linear;
}

.app{max-width:1160px;margin:0 auto;padding:env(safe-area-inset-top) 22px calc(28px + env(safe-area-inset-bottom))}
header{height:82px;display:flex;align-items:center;justify-content:space-between;gap:14px}
.brand{display:flex;align-items:center;gap:11px;font-size:23px;font-weight:850;letter-spacing:-1px}
.logo{width:39px;height:39px;border-radius:14px;background:linear-gradient(145deg,#ffa2b5,#eb7a92);display:grid;place-items:center;color:white;font-size:21px;box-shadow:0 7px 17px #eb7a9244}
.header-right{display:flex;gap:8px;align-items:center}
.pill{background:#fff;border:1px solid var(--line);border-radius:999px;padding:9px 13px;color:var(--muted);font-size:12px}
main{padding-top:8px}
.view{display:none}.view.active{display:block}
.hero{display:flex;align-items:flex-end;justify-content:space-between;gap:18px;margin:16px 0 24px}
.eyebrow{font-size:12px;color:var(--purple-dark);font-weight:800;letter-spacing:.7px;margin-bottom:8px}
h1{font-size:clamp(25px,4vw,34px);letter-spacing:-1.4px;margin:0 0 8px}
.sub{color:var(--muted);font-size:14px;line-height:1.6;margin:0}
.btn{border:0;border-radius:14px;padding:12px 17px;font-weight:750;transition:.16s;display:inline-flex;align-items:center;justify-content:center;gap:7px}
.btn:active{transform:scale(.98)}
.primary{background:var(--purple);color:#fff;box-shadow:0 7px 16px #eb7a9238}
.primary:hover{background:var(--purple-dark)}
.soft{background:var(--lav);color:var(--purple-dark)}
.white{background:#fff;border:1px solid var(--line);color:var(--ink)}
.danger{background:#ffe8ec;color:#b8485d}
.small{padding:9px 12px;font-size:13px;border-radius:12px}
.tiny-erase{width:28px;height:28px;padding:0;border-radius:9px;font-size:12px;flex:0 0 auto}
.grid{display:grid;grid-template-columns:repeat(12,1fr);gap:16px}
.panel{background:rgba(255,255,255,.92);border:1px solid var(--line);border-radius:var(--radius);box-shadow:var(--shadow);padding:21px}
.stats{grid-column:span 12;display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
.stat{padding:17px;border-radius:18px;background:#fff2f5}
.stat:nth-child(2){background:#fff6f2}
.stat .label{font-size:12px;color:var(--muted)}.stat strong{display:block;font-size:26px;margin-top:6px;letter-spacing:-1px}
.section-head{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:26px 0 13px;flex-wrap:wrap}
.section-head h2{font-size:18px;margin:0;letter-spacing:-.5px}
.deck-grid{grid-column:span 12;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:14px}
.deck-card{background:#fff;border:1px solid var(--line);border-radius:20px;padding:18px;min-height:156px;display:flex;flex-direction:column;gap:10px;box-shadow:0 6px 22px #914a5a0d;cursor:pointer;transition:.15s}
.deck-card:hover{border-color:#f3b8c5;transform:translateY(-2px)}
.deck-top{display:flex;justify-content:space-between;align-items:flex-start;gap:8px}
.deck-top-left{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.deck-icon{width:39px;height:39px;border-radius:13px;display:grid;place-items:center;font-size:19px;background:var(--lav)}
.lang-badge{font-size:11px;font-weight:750;color:var(--purple-dark);background:var(--lav);border-radius:999px;padding:4px 9px}
.part-chip{display:inline-flex;align-items:center;gap:6px;font-size:11px;font-weight:750;color:#8a4959;background:#fff0f3;border-radius:999px;padding:3px 8px}
.acc-chip{display:inline-flex;align-items:center;font-size:11px;font-weight:750;color:#9e4255;background:#ffe5ea;border-radius:999px;padding:3px 8px}
.acc-chip.good{color:#287456;background:var(--mint)}
.deck-card h3{font-size:17px;margin:2px 0 0;letter-spacing:-.4px}
.deck-card p{font-size:12px;color:var(--muted);margin:0}
.deck-bottom{margin-top:auto;display:flex;align-items:center;justify-content:space-between;gap:8px;font-size:12px;color:var(--purple-dark);font-weight:750}
.deck-actions{display:flex;gap:6px}
.text-btn{border:0;background:transparent;color:var(--muted);padding:6px;font-size:12px}
.empty{grid-column:span 12;text-align:center;padding:38px 20px;color:var(--muted);background:#fff;border:1px dashed #f2ced6;border-radius:20px}
.empty b{display:block;color:var(--ink);font-size:16px;margin-bottom:8px}
.study-layout{max-width:760px;margin:0 auto}
.study-layout.with-practice{max-width:1120px}
.study-split{display:grid;grid-template-columns:1fr;gap:18px;align-items:start}
.study-layout.with-practice .study-split{grid-template-columns:minmax(0,1.15fr) minmax(320px,.85fr)}
.backline{display:flex;align-items:center;justify-content:space-between;margin:8px 0 18px;gap:8px;flex-wrap:wrap}
.back{border:0;background:transparent;color:var(--muted);padding:8px 0;font-weight:700}
.progress-track{height:7px;background:#fae4e9;border-radius:20px;overflow:hidden;margin:14px 0 22px}
.progress-fill{height:100%;background:linear-gradient(90deg,#ffa2b5,#eb7a92);width:0%;transition:width .25s}

.peach-stage{
  position:relative;
  width:min(368px,100%);
  margin:10px auto 0;
}
.peach-card-shadow{
  width:100%;
}
.flashcard{
  width:100%;
  aspect-ratio:1 / 0.95;
  background:linear-gradient(120deg, #ffece2 0%, #ffd0da 48%, #f89cb0 100%);
  clip-path:url(#peachClip);
  padding:36px 32px 28px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  text-align:center;
  position:relative;
  user-select:none;
  -webkit-user-select:none;
  -webkit-touch-callout:none;
  touch-action:none;
  cursor:grab;
  transition:filter .16s ease;
}
.flashcard:active{cursor:grabbing}
.card-tag{position:relative;z-index:1;font-size:11px;font-weight:800;letter-spacing:.8px;color:#8e364c;background:rgba(255,252,250,.82);border-radius:999px;padding:5px 11px}
.card-main{position:relative;z-index:1;font-size:clamp(26px,5.5vw,42px);font-weight:850;color:#3b272d;letter-spacing:-1px;line-height:1.25;margin:12px 0 8px;word-break:break-word;max-width:90%}
.card-sub{position:relative;z-index:1;font-size:15px;font-weight:750;color:#6c3341;background:rgba(255,252,250,.82);border-radius:14px;padding:7px 14px;margin-top:6px;line-height:1.5;white-space:pre-wrap;max-width:86%;word-break:break-word}

.card-controls{display:flex;gap:10px;justify-content:center;margin:16px 0 0;flex-wrap:wrap}
.card-controls .btn{min-width:124px}
.counter{text-align:center;color:var(--muted);font-size:12px;margin-top:12px}
.practice-panel{background:#fff;border:1px solid var(--line);border-radius:24px;box-shadow:var(--shadow);padding:18px;display:none;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
.practice-panel.open{display:block}
.practice-head{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:10px;flex-wrap:wrap}
.practice-head b{font-size:14px}
.tool-switch{display:inline-flex;gap:4px;background:#fff5f7;padding:3px;border-radius:11px;border:1px solid var(--line)}
.tool-btn{border:0;background:transparent;color:var(--muted);font-size:12px;font-weight:750;padding:5px 10px;border-radius:8px}
.tool-btn.active{background:var(--purple);color:#fff}
.pencil-canvas{width:100%;height:260px;border:1.5px solid #f5dce2;border-radius:16px;background:#fffdfd;touch-action:none;display:block;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;cursor:crosshair}
.quiz-card{background:#fff;border:1px solid var(--line);border-radius:26px;box-shadow:var(--shadow);padding:28px}
.quiz-prompt{text-align:center;padding:16px 8px 24px}
.quiz-prompt .card-main{margin:16px auto 8px}
.input-row{display:flex;gap:6px;align-items:center}
.input-row .answer-input,.input-row input,.input-row textarea{flex:1;min-width:0}
.answer-input{width:100%;border:1.5px solid #f4dce2;border-radius:16px;padding:16px;font-size:18px;outline:none;background:#fffcfd;color:var(--ink)}
.answer-input:focus{border-color:var(--purple);box-shadow:0 0 0 4px #eb7a9222}
.helper{font-size:12px;color:var(--muted);line-height:1.5;margin:9px 2px}
.feedback{border-radius:16px;padding:15px;margin-top:14px;line-height:1.55;font-size:14px;display:none}
.feedback.good{display:block;background:var(--mint);color:#287456}
.feedback.bad{display:block;background:#fff0f1;color:#a64d5b}
.feedback strong{display:block;margin-bottom:4px}
.quiz-actions{display:flex;gap:9px;margin-top:14px}.quiz-actions .btn{flex:1}
.quiz-done{text-align:center;padding:24px 10px}
.done-badge{display:inline-block;background:var(--mint);color:#1f6b4d;font-weight:850;font-size:13px;padding:7px 14px;border-radius:999px;margin-bottom:12px}
.quiz-done h2{margin:0 0 8px;font-size:26px;letter-spacing:-.8px}
.quiz-done p{margin:0 0 20px;color:var(--muted);font-size:14px;line-height:1.6}
.deck-inner-bar{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px}
.part-zones{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px;margin-top:8px}
.part-zone{border:1.5px solid var(--line);border-radius:16px;padding:13px 14px;background:#fffcfd;transition:.15s;cursor:pointer;display:flex;flex-direction:column;gap:8px}
.part-zone:hover{border-color:#f2b6c3}
.part-zone.selected{border-color:var(--purple);background:#fff1f4;box-shadow:0 0 0 3px #eb7a9221}
.part-zone-top{display:flex;align-items:center;justify-content:space-between;gap:6px}
.part-zone-name{font-size:14px;font-weight:800;color:var(--ink)}
.part-zone-meta{font-size:12px;color:var(--muted)}
.part-zone-actions{display:flex;gap:4px;margin-top:2px}
.part-selector-list{display:flex;flex-direction:column;gap:8px;margin-top:8px}
.part-check-row{display:flex;align-items:center;justify-content:space-between;gap:10px;border:1px solid var(--line);border-radius:14px;padding:12px 14px;background:#fffcfd;cursor:pointer}
.part-check-row input{width:18px;height:18px;accent-color:var(--purple);flex:0 0 auto}
.part-check-info{flex:1;min-width:0}
.part-check-info b{display:block;font-size:14px}
.part-check-info small{display:block;color:var(--muted);font-size:12px;margin-top:2px}
.quiz-type-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:8px}
.quiz-type-option{border:1.5px solid var(--line);border-radius:14px;padding:12px;background:#fffcfd;cursor:pointer;display:flex;align-items:center;gap:8px;font-size:13px;font-weight:750}
.quiz-type-option input{width:17px;height:17px;accent-color:var(--purple)}
.condition-box{margin-top:12px;padding:12px 14px;border-radius:14px;background:#fff5f7;border:1px solid #f7dce2}
.condition-box label{display:flex;align-items:center;gap:8px;font-size:13px;font-weight:750;color:var(--ink);cursor:pointer}
.condition-box input{width:17px;height:17px;accent-color:var(--purple)}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:13px}
.field{display:flex;flex-direction:column;gap:7px}.field.full{grid-column:1/-1}
.field label{font-size:12px;font-weight:750;color:#7a5b64}
.field input,.field textarea,.field select{width:100%;border:1px solid #f4dce2;background:#fffcfd;border-radius:13px;padding:12px 13px;outline:none;color:var(--ink);min-width:0}
.field input:focus,.field textarea:focus,.field select:focus{border-color:var(--purple)}
.field textarea{min-height:76px;resize:vertical;line-height:1.55}
.modal-backdrop{position:fixed;inset:0;background:#47252f66;display:none;align-items:center;justify-content:center;padding:18px;z-index:20;user-select:none;-webkit-user-select:none}
.modal-backdrop.open{display:flex}
.modal{width:min(680px,100%);max-height:90vh;overflow:auto;background:#fff;border-radius:24px;padding:22px;box-shadow:0 24px 70px #421c2744}
.modal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:17px}
.modal-head h2{margin:0;font-size:20px}
.close{border:0;background:#fff0f3;border-radius:11px;width:36px;height:36px;font-size:20px;color:var(--muted)}
.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:17px;flex-wrap:wrap}
.note{background:#fff6f8;border-radius:13px;padding:12px 14px;font-size:12px;color:var(--muted);line-height:1.6;margin-top:12px}
.card-list{display:flex;flex-direction:column;gap:8px;margin-top:13px}
.item-row{display:flex;align-items:center;justify-content:space-between;gap:10px;border:1px solid var(--line);border-radius:13px;padding:11px 13px}
.item-row .words{min-width:0;overflow-wrap:anywhere}.item-row b{font-size:14px}.item-row small{display:block;color:var(--muted);margin-top:3px}
.draw-box{margin-top:8px;border:1.5px solid #f4dce2;border-radius:18px;background:#fff8fa;padding:12px;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}
.draw-box-top{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:8px;flex-wrap:wrap}
.draw-box-top b{font-size:13px;color:var(--purple-dark)}
.hw-canvas{width:100%;height:190px;border:1.5px solid #f4dce2;border-radius:14px;background:#fff;touch-action:none;display:block;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;cursor:crosshair}
.hw-candidates{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px;min-height:32px}
.hw-status{font-size:12px;color:var(--muted)}
.toast{position:fixed;left:50%;bottom:calc(22px + env(safe-area-inset-bottom));transform:translate(-50%,20px);opacity:0;pointer-events:none;background:#3b272d;color:#fff;padding:12px 17px;border-radius:99px;font-size:13px;z-index:40;transition:.22s;max-width:90%;text-align:center}
.toast.show{opacity:1;transform:translate(-50%,0)}
.footer{text-align:center;color:#c2a4ad;font-size:11px;padding:30px 0 8px}
@media(max-width:900px){
  .study-layout.with-practice{max-width:760px}
  .study-layout.with-practice .study-split{grid-template-columns:1fr}
}
@media(max-width:760px){.app{padding-left:15px;padding-right:15px}.deck-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.hero{align-items:flex-start;flex-direction:column}.stats{gap:8px}.stat{padding:13px}.stat strong{font-size:22px}.panel{padding:17px}}
@media(max-width:500px){header{height:70px}.brand{font-size:20px}.pill{display:none}.deck-grid{grid-template-columns:1fr}.deck-card{min-height:140px}.form-grid{grid-template-columns:1fr}.field.full{grid-column:auto}.quiz-type-grid{grid-template-columns:1fr}.peach-stage{width:min(314px,100%)}.flashcard{padding:30px 22px 22px}.quiz-card{padding:19px}.card-controls .btn{flex:1}.stats{grid-template-columns:repeat(2,1fr)}.stat .label{font-size:11px}}
</style>
</head>
<body>
<div class="screen-edge-glow" id="screenEdgeGlow" aria-hidden="true"></div>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <clipPath id="peachClip" clipPathUnits="objectBoundingBox">
      <path d="M0.495,0.135 C0.415,0.030 0.145,0.025 0.045,0.265 C-0.035,0.455 0.060,0.745 0.275,0.910 C0.365,0.975 0.445,0.992 0.495,0.992 C0.555,0.992 0.640,0.972 0.735,0.902 C0.945,0.740 1.035,0.445 0.955,0.235 C0.865,0.020 0.595,0.035 0.495,0.135 Z"/>
    </clipPath>
  </defs>
</svg>

<div class="app">
<header>
  <div class="brand"><div class="logo">✦</div>모아 <span style="font-size:12px;color:#c2a4ad;font-weight:600;letter-spacing:0">MY STUDY SPACE</span></div>
  <div class="header-right"><span class="pill">☁ 내 기기 안에 자동 저장</span><button class="btn white small" id="backupBtn">백업 / 복원</button></div>
</header>
<main>
<section class="view active" id="homeView">
  <div class="hero">
    <div>
      <div class="eyebrow">TODAY'S STUDY</div>
      <h1>차곡차곡, 나만의 공부를 모아봐요.</h1>
      <p class="sub">덱을 눌러 안으로 들어간 뒤 파트 나누기, 카드 추가, 학습과 퀴즈를 진행해 보세요.</p>
    </div>
    <button class="btn primary" id="newDeckBtn">＋ 새 덱 만들기</button>
  </div>
  <div class="grid">
    <div class="stats">
      <div class="stat"><span class="label">내 덱</span><strong id="statDecks">0</strong></div>
      <div class="stat"><span class="label">전체 카드</span><strong id="statCards">0</strong></div>
    </div>
    <div class="section-head" style="grid-column:span 12"><h2>내 학습 덱</h2><span class="sub" id="deckCount">0개의 덱</span></div>
    <div class="deck-grid" id="deckGrid"></div>
  </div>
</section>

<section class="view" id="studyView">
  <div class="study-layout" id="studyLayout">
    <div class="backline"><button class="back" id="studyBack">← 덱 안으로</button><span class="pill" id="studyDeckName"></span></div>
    <div class="eyebrow" id="studyModeLabel">CARD LEARNING</div>
    <div class="progress-track"><div class="progress-fill" id="studyProgress"></div></div>
    <div class="study-split">
      <div>
        <div class="peach-stage" id="peachStage">
          <div class="peach-card-shadow" id="peachCardShadow">
            <div class="flashcard" id="flashcard">
              <span class="card-tag" id="flashTag">QUESTION</span>
              <div class="card-main" id="flashFront"></div>
              <div class="card-sub" id="flashBack" style="display:none"></div>
            </div>
          </div>
        </div>
        <div class="card-controls" id="learnControls">
          <button type="button" class="btn soft" id="toggleAnswerBtn">정답보기</button>
          <button type="button" class="btn white" id="togglePracticeBtn">연습장</button>
        </div>
        <div class="card-controls" id="learnDoneControls" style="display:none">
          <button type="button" class="btn white" id="learnRetryBtn">다시 학습하기</button>
          <button type="button" class="btn primary" id="learnDoneDeckBtn">덱 안으로</button>
        </div>
        <div class="counter" id="studyCounter"></div>
      </div>

      <div class="practice-panel" id="practicePanel">
        <div class="practice-head">
          <div class="tool-switch" id="practiceToolSwitch">
            <button type="button" class="tool-btn active" data-practice-tool="pencil">연필</button>
            <button type="button" class="tool-btn" data-practice-tool="brush">붓</button>
          </div>
          <div class="deck-actions">
            <button type="button" class="btn white small" id="pencilUndoBtn">획 되돌리기</button>
            <button type="button" class="btn danger small" id="pencilClearBtn">지우기</button>
          </div>
        </div>
        <canvas class="pencil-canvas" id="pencilCanvas" width="520" height="260"></canvas>
        <div class="helper">옆에 적으면서 단어를 외워 보세요.</div>
      </div>
    </div>
  </div>
</section>

<section class="view" id="quizView">
  <div class="study-layout">
    <div class="backline"><button class="back" id="quizBack">← 덱 안으로</button><span class="pill" id="quizDeckName"></span></div>
    <div class="eyebrow" id="quizModeLabel">TYPED QUIZ</div>
    <div class="progress-track"><div class="progress-fill" id="quizProgress"></div></div>
    <div class="quiz-card" id="quizActiveBox">
      <div class="quiz-prompt"><span class="card-tag" id="quizPartTag">WRITE YOUR ANSWER</span><div class="card-main" id="quizPrompt"></div><div class="card-sub" id="quizPromptSub"></div></div>
      <div class="input-row">
        <input class="answer-input" id="answerInput" type="text" autocomplete="off" autocapitalize="off" spellcheck="false" placeholder="정답을 입력하세요">
        <button type="button" class="btn danger tiny-erase" data-erase-for="answerInput" aria-label="한 글자 지우기">⌫</button>
      </div>
      <div class="draw-box" id="quizDrawBox">
        <div class="draw-box-top">
          <b id="quizDrawLangLabel">그려서 입력 · 언어: 영어</b>
          <div class="deck-actions">
            <span class="hw-status" id="quizDrawStatus"></span>
            <button type="button" class="btn white small" id="quizDrawUndo">획 되돌리기</button>
            <button type="button" class="btn white small" id="quizDrawClear">지우기</button>
          </div>
        </div>
        <canvas class="hw-canvas" id="quizDrawCanvas" width="560" height="190"></canvas>
        <div class="hw-candidates" id="quizDrawCandidates"></div>
      </div>
      <div class="feedback" id="quizFeedback" aria-live="polite"></div>
      <div class="quiz-actions"><button type="button" class="btn soft" id="skipQuiz">모르겠어요</button><button type="button" class="btn primary" id="checkAnswer">정답 확인</button><button type="button" class="btn primary" id="quizNext" style="display:none">다음 문제 →</button></div>
    </div>
    <div class="quiz-card quiz-done" id="quizDoneBox" style="display:none">
      <div class="done-badge">완료!</div>
      <h2 id="quizDoneTitle">퀴즈를 모두 풀었어요!</h2>
      <p id="quizDoneSummary"></p>
      <div class="card-controls">
        <button type="button" class="btn soft" id="quizRetryBtn">다시 풀기</button>
        <button type="button" class="btn primary" id="quizDoneDeckBtn">덱 안으로</button>
      </div>
    </div>
    <div class="counter" id="quizCounter"></div>
  </div>
</section>

<section class="view" id="manageView">
  <div class="study-layout">
    <div class="backline"><button class="back" id="manageBack">← 덱 목록으로</button><span class="pill" id="selectedPartPill">선택된 파트: 1파트</span></div>
    <div class="hero" style="margin-top:0">
      <div>
        <div class="eyebrow">DECK WORKSPACE</div>
        <h1 id="manageTitle">덱 이름</h1>
        <p class="sub">파트 구역을 선택한 뒤 카드를 추가하거나, 이 덱에서 바로 학습·퀴즈를 시작하세요.</p>
      </div>
      <button class="btn primary" id="addCardBtn">＋ 카드 추가</button>
    </div>
    <div class="deck-inner-bar">
      <button type="button" class="btn soft" id="innerLearnBtn">카드 학습</button>
      <button type="button" class="btn primary" id="innerQuizBtn">퀴즈 시작</button>
    </div>
    <div class="panel">
      <div class="section-head" style="margin-top:0">
        <h2>파트 구역</h2>
        <button type="button" class="btn soft small" id="addPartBtn">＋ 파트 추가</button>
      </div>
      <div id="manageParts" class="part-zones"></div>
    </div>
    <div style="height:16px"></div>
    <div class="panel">
      <div class="section-head" style="margin-top:0">
        <h2 id="manageCardListTitle">카드 목록</h2>
        <div class="deck-actions">
          <select id="filterPartSelect" aria-label="파트 필터" style="border:1px solid #f4dce2;background:#fffcfd;border-radius:10px;padding:7px 10px;font-size:12px"></select>
          <span class="sub" id="manageCount"></span>
        </div>
      </div>
      <div id="manageCards" class="card-list"></div>
    </div>
  </div>
</section>
</main>
<div class="footer">모아 · 나만의 학습 공간 · 데이터는 이 브라우저에 저장됩니다.</div>
</div>

<div class="modal-backdrop" id="modalBackdrop">
  <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="modal-head"><h2 id="modalTitle">새 덱 만들기</h2><button class="close" id="closeModal" aria-label="닫기">×</button></div>
    <div id="modalBody"></div>
    <div class="modal-actions" id="modalActions"></div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
(() => {
  "use strict";
  const DB_NAME = "moa-study-db", DB_VERSION = 1, STORE = "app";
  const LANG_LABELS = {
    "en": "영어 (English)",
    "ja": "일본어 (가나 · 한자)",
    "zh-Hant": "중국어 번체",
    "zh-Hans": "중국어 간체"
  };

  let db, decks = [], activeDeckId = null, selectedPartId = null;
  let studyCards = [], studyIndex = 0, answerShown = false, studySelectedPartIds = [];
  let unknownSessionCards = [];
  let quizCards = [], quizIndex = 0, quizAnswered = false, quizCorrectCount = 0, quizSelectedPartIds = [], quizLowAccOnly = false, quizAskType = "meaning";
  let currentView = "home", editingCardId = null, modalMode = null, toastTimer = null;

  let practiceTool = "pencil";
  let pencilStrokes = [];
  let pencilCurrentStroke = null;
  let pencilDrawing = false;
  let pencilRafId = null;

  let cardSwipeStartX = 0, cardSwipeDeltaX = 0, cardSwiping = false, cardSwipeMoved = false;

  const drawPads = {};

  const $ = id => document.getElementById(id);
  const uid = () => (crypto && crypto.randomUUID) ? crypto.randomUUID() : "id-" + Date.now() + "-" + Math.random().toString(16).slice(2);
  const esc = value => String(value ?? "").replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
  const normalize = value => String(value ?? "").normalize("NFKC").trim().replace(/\s+/gu, " ").toLocaleLowerCase();
  const getDeckLangLabel = lang => LANG_LABELS[lang] || LANG_LABELS["en"];
  const shuffleArray = arr => {
    const copy = [...arr];
    for (let i = copy.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }
    return copy;
  };

  function getCardAccuracy(card){
    const attempts = Number(card.attempts || 0);
    const correctCount = Number(card.correctCount || 0);
    if (!attempts) return null;
    return Math.round((correctCount / attempts) * 100);
  }

  function isLowAccuracyCard(card){
    const attempts = Number(card.attempts || 0);
    const correctCount = Number(card.correctCount || 0);
    if (!attempts) return false;
    return (correctCount / attempts) < 0.5;
  }

  function ensureDeckParts(deck){
    if (!Array.isArray(deck.parts) || !deck.parts.length) {
      deck.parts = [{ id: uid(), name: "1파트" }];
    }
    const defaultPartId = deck.parts[0].id;
    deck.cards = (deck.cards || []).map(c => {
      const validPart = deck.parts.some(p => p.id === c.partId);
      const known = !!c.known;
      const attempts = typeof c.attempts === "number" ? c.attempts : (known ? 1 : 0);
      const correctCount = typeof c.correctCount === "number" ? c.correctCount : (known ? 1 : 0);
      return {
        ...c,
        partId: validPart ? c.partId : defaultPartId,
        accepted: c.accepted || [],
        known,
        attempts,
        correctCount
      };
    });
    return deck;
  }

  function getPartName(deck, partId){
    const p = deck?.parts?.find(x => x.id === partId);
    return p ? p.name : (deck?.parts?.[0]?.name || "1파트");
  }

  function openDB(){
    return new Promise((resolve,reject)=>{
      const req = indexedDB.open(DB_NAME,DB_VERSION);
      req.onupgradeneeded = () => { const d=req.result; if(!d.objectStoreNames.contains(STORE)) d.createObjectStore(STORE,{keyPath:"key"}); };
      req.onsuccess=()=>resolve(req.result); req.onerror=()=>reject(req.error);
    });
  }
  function dbGet(key){
    return new Promise((resolve,reject)=>{
      if(!db) return resolve(undefined);
      const tx=db.transaction(STORE,"readonly");const r=tx.objectStore(STORE).get(key);
      r.onsuccess=()=>resolve(r.result?.value);r.onerror=()=>reject(r.error);
    });
  }
  function dbPut(key,value){
    return new Promise((resolve,reject)=>{
      if(!db) return resolve();
      const tx=db.transaction(STORE,"readwrite");tx.objectStore(STORE).put({key,value});
      tx.oncomplete=resolve;tx.onerror=()=>reject(tx.error);
    });
  }
  async function save(){
    try { await dbPut("decks",decks); }
    catch(err){ console.warn("저장 오류:", err); }
  }
  async function load(){
    decks=(await dbGet("decks")) || [];
    decks=decks.map(d=>ensureDeckParts({
      ...d,
      lang: d.lang && LANG_LABELS[d.lang] ? d.lang : "en"
    }));
    renderHome();
  }

  function toast(message){
    const el=$("toast");el.textContent=message;el.classList.add("show");clearTimeout(toastTimer);toastTimer=setTimeout(()=>el.classList.remove("show"),2300);
  }
  function showView(name){
    document.querySelectorAll(".view").forEach(v=>v.classList.remove("active"));
    $(name+"View").classList.add("active");
    document.body.classList.toggle("learning-active", name === "study");
    if (name !== "study") resetFlashcardSwipeVisual();
    currentView=name;window.scrollTo({top:0,behavior:"smooth"});
  }
  function renderHome(){
    const cards=decks.flatMap(d=>d.cards);
    $("statDecks").textContent=decks.length;
    $("statCards").textContent=cards.length;
    $("deckCount").textContent=decks.length+"개의 덱";
    const grid=$("deckGrid");
    if(!decks.length){grid.innerHTML='<div class="empty"><b>아직 만든 덱이 없어요.</b>첫 덱을 만들고 나만의 카드 학습을 시작해 보세요.</div>';return;}
    grid.innerHTML=decks.map(d=>`<article class="deck-card" data-open-deck="${esc(d.id)}">
      <div class="deck-top">
        <div class="deck-top-left">
          <div class="deck-icon">${esc(d.emoji||"✦")}</div>
          <span class="lang-badge">${esc(getDeckLangLabel(d.lang))}</span>
          <span class="part-chip">${d.parts.length}개 파트</span>
        </div>
        <div class="deck-actions"><button type="button" class="text-btn" data-action="editdeck" data-id="${esc(d.id)}">수정</button><button type="button" class="text-btn" data-action="deletedeck" data-id="${esc(d.id)}">삭제</button></div>
      </div>
      <h3>${esc(d.name)}</h3><p>${d.cards.length}개 카드</p>
      <div class="deck-bottom"><span>덱 열기 →</span></div>
    </article>`).join("");
  }
  function getDeck(id=activeDeckId){const d=decks.find(x=>x.id===id);return d?ensureDeckParts(d):null;}
  function openModal(title,body,actions){
    $("modalTitle").textContent=title;$("modalBody").innerHTML=body;$("modalActions").innerHTML=actions;$("modalBackdrop").classList.add("open");
    bindEraseButtons($("modalBody"));
  }
  function closeModal(){
    $("modalBackdrop").classList.remove("open");
    modalMode=null;
    editingCardId=null;
    if (drawPads["modal"]?.timer) clearTimeout(drawPads["modal"].timer);
    delete drawPads["modal"];
  }
  $("closeModal").addEventListener("click",closeModal);
  $("modalBackdrop").addEventListener("click",e=>{if(e.target===$("modalBackdrop"))closeModal();});

  document.addEventListener("selectstart", e => {
    if (e.target && e.target.closest && e.target.closest("#pencilCanvas, .hw-canvas, #flashcard, .practice-panel, .draw-box, .modal-backdrop.open")) {
      e.preventDefault();
    }
  }, { capture: true });

  function seededNoise(x, y){
    const n = Math.sin(x * 12.9898 + y * 78.233) * 43758.5453;
    return n - Math.floor(n);
  }

  function makeSoftStamp(size, colorFn){
    const c = document.createElement("canvas");
    c.width = size;
    c.height = size;
    const g = c.getContext("2d");
    const r = size / 2;
    const grad = g.createRadialGradient(r, r, r * 0.08, r, r, r);
    colorFn(grad);
    g.fillStyle = grad;
    g.fillRect(0, 0, size, size);
    return c;
  }

  const brushInkStamp = makeSoftStamp(64, grad => {
    grad.addColorStop(0, "rgba(34, 26, 29, 0.92)");
    grad.addColorStop(0.68, "rgba(44, 34, 38, 0.72)");
    grad.addColorStop(1, "rgba(44, 34, 38, 0)");
  });

  const brushBleedStamp = makeSoftStamp(96, grad => {
    grad.addColorStop(0, "rgba(46, 36, 40, 0.24)");
    grad.addColorStop(0.65, "rgba(56, 44, 48, 0.11)");
    grad.addColorStop(1, "rgba(56, 44, 48, 0)");
  });

  const practiceBleedCanvas = document.createElement("canvas");
  practiceBleedCanvas.width = 520;
  practiceBleedCanvas.height = 260;
  const practiceBleedCtx = practiceBleedCanvas.getContext("2d");

  function drawPencilSegment(ctx, p1, p2){
    const dx = p2.x - p1.x;
    const dy = p2.y - p1.y;
    const dist = Math.hypot(dx, dy);
    const steps = Math.max(1, Math.ceil(dist * 0.95));
    for (let i = 0; i <= steps; i++) {
      const t = i / steps;
      const cx = p1.x + dx * t;
      const cy = p1.y + dy * t;
      for (let g = 0; g < 7; g++) {
        const angle = seededNoise(cx + g * 3.1, cy - g * 1.7) * Math.PI * 2;
        const radius = Math.pow(seededNoise(g * 5.7, cx + cy), 0.7) * 3.1;
        const px = cx + Math.cos(angle) * radius;
        const py = cy + Math.sin(angle) * radius;
        const edgeFactor = Math.max(0.14, 1 - radius / 3.4);
        const alpha = (0.14 + seededNoise(px, py) * 0.24) * edgeFactor;
        ctx.fillStyle = `rgba(110, 62, 74, ${alpha.toFixed(3)})`;
        ctx.fillRect(px, py, 1.4, 1.4);
      }
    }
  }

  function appendBrushFlickTail(stroke){
    const pts = stroke.pts;
    if (pts.length < 2) return;
    const lookBack = Math.min(4, pts.length - 1);
    let vx = 0, vy = 0;
    for (let i = pts.length - lookBack; i < pts.length; i++) {
      const w = i - (pts.length - lookBack) + 1;
      vx += (pts[i].x - pts[i - 1].x) * w;
      vy += (pts[i].y - pts[i - 1].y) * w;
    }
    const len = Math.hypot(vx, vy);
    if (len < 0.8) return;
    const dirX = vx / len;
    const dirY = vy / len;
    const last = pts[pts.length - 1];
    const prev = pts[pts.length - 2];
    const dt = Math.max(8, last.t - prev.t);
    const speed = Math.hypot(last.x - prev.x, last.y - prev.y) / dt;
    const flickLen = Math.max(10, Math.min(26, 11 + speed * 13));
    const liftAngle = (dirX >= 0 ? -1 : 1) * 0.14;
    const cosA = Math.cos(liftAngle);
    const sinA = Math.sin(liftAngle);
    const tailX = dirX * cosA - dirY * sinA;
    const tailY = dirX * sinA + dirY * cosA;
    const steps = 5;
    for (let s = 1; s <= steps; s++) {
      const ratio = s / steps;
      const easeOut = 1 - Math.pow(1 - ratio, 2);
      pts.push({
        x: last.x + tailX * flickLen * easeOut,
        y: last.y + tailY * flickLen * easeOut,
        t: last.t + s * 9,
        p: Math.max(0.06, last.p * Math.pow(1 - ratio, 1.7)),
        flick: true,
        taper: 1 - ratio * 0.88
      });
    }
  }

  function drawBrushSegment(mainCtx, bCtx, a, b, prevWidth){
    const dt = Math.max(8, b.t - a.t);
    const dist = Math.hypot(b.x - a.x, b.y - a.y);
    const speed = dist / dt;
    const speedFactor = Math.max(0.22, Math.min(1, 1.12 - speed * 0.58));
    const combined = speedFactor * (0.55 + b.p * 0.85);

    let targetWidth = 3.2 + combined * 13.5;
    if (b.flick && typeof b.taper === "number") {
      targetWidth = Math.max(1.2, (prevWidth || targetWidth) * b.taper);
    }
    const width = prevWidth == null
      ? targetWidth
      : (b.flick ? targetWidth * 0.75 + prevWidth * 0.25 : prevWidth * 0.65 + targetWidth * 0.35);

    const taperBoost = b.flick ? (0.45 + (b.taper || 0.2) * 0.55) : 1;
    const alpha = Math.max(0.14, Math.min(0.85, (0.26 + combined * 0.45) * taperBoost));

    const dx = b.x - a.x;
    const dy = b.y - a.y;
    const stepGap = Math.max(1.8, width * 0.24);
    const steps = Math.max(1, Math.ceil(dist / stepGap));
    const coreSize = Math.max(1.8, width * 0.92);
    const bleedSize = Math.max(4, width * (1.55 + (1 - Math.min(1, speed)) * 0.65));

    for (let i = 0; i <= steps; i++) {
      const t = i / steps;
      const cx = a.x + dx * t;
      const cy = a.y + dy * t;

      bCtx.save();
      bCtx.globalAlpha = Math.min(0.85, alpha * 0.95);
      bCtx.drawImage(brushBleedStamp, cx - bleedSize / 2, cy - bleedSize / 2, bleedSize, bleedSize);
      bCtx.restore();

      if (i % 2 === 0) {
        const n1 = seededNoise(cx * 1.3, cy * 0.7);
        const n2 = seededNoise(cy * 1.1, cx * 0.9);
        if (n1 > 0.35) {
          bCtx.fillStyle = `rgba(45, 35, 38, ${(alpha * 0.14 * n2).toFixed(3)})`;
          bCtx.fillRect(cx + (n1 - 0.5) * bleedSize * 0.9, cy + (n2 - 0.5) * bleedSize * 0.6, 2.2, 1.1);
        }
      }

      mainCtx.save();
      mainCtx.globalAlpha = Math.min(0.95, alpha * 1.05);
      mainCtx.drawImage(brushInkStamp, cx - coreSize / 2, cy - coreSize / 2, coreSize, coreSize);
      mainCtx.restore();
    }

    return width;
  }

  function redrawPencilCanvas(){
    const canvas = $("pencilCanvas");
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    practiceBleedCtx.clearRect(0, 0, practiceBleedCanvas.width, practiceBleedCanvas.height);

    let hasBrush = false;
    for (const stroke of pencilStrokes) {
      if (!stroke.pts.length) continue;
      if (stroke.tool === "brush") {
        hasBrush = true;
        let prevW = null;
        if (stroke.pts.length === 1) {
          drawBrushSegment(ctx, practiceBleedCtx, stroke.pts[0], stroke.pts[0], null);
        } else {
          for (let i = 1; i < stroke.pts.length; i++) {
            prevW = drawBrushSegment(ctx, practiceBleedCtx, stroke.pts[i - 1], stroke.pts[i], prevW);
          }
        }
      } else {
        if (stroke.pts.length === 1) drawPencilSegment(ctx, stroke.pts[0], stroke.pts[0]);
        else {
          for (let i = 1; i < stroke.pts.length; i++) {
            drawPencilSegment(ctx, stroke.pts[i - 1], stroke.pts[i]);
          }
        }
      }
    }

    if (hasBrush) {
      ctx.save();
      ctx.globalCompositeOperation = "multiply";
      ctx.globalAlpha = 0.85;
      ctx.drawImage(practiceBleedCanvas, 0, 0);
      ctx.restore();
    }
  }

  function schedulePencilRedraw(){
    if (pencilRafId != null) return;
    pencilRafId = requestAnimationFrame(() => {
      pencilRafId = null;
      redrawPencilCanvas();
    });
  }

  function getPencilPoint(e){
    const canvas = $("pencilCanvas");
    const rect = canvas.getBoundingClientRect();
    const pressure = (e.pointerType === "mouse")
      ? 0.55
      : (e.pressure && e.pressure > 0 ? Math.min(1, Math.max(0.15, e.pressure)) : 0.55);
    return {
      x: Math.max(0, Math.min(canvas.width, (e.clientX - rect.left) * (canvas.width / rect.width))),
      y: Math.max(0, Math.min(canvas.height, (e.clientY - rect.top) * (canvas.height / rect.height))),
      t: performance.now(),
      p: pressure,
      flick: false
    };
  }

  function syncPracticeToolButtons(){
    document.querySelectorAll("#practiceToolSwitch [data-practice-tool]").forEach(btn => {
      btn.classList.toggle("active", btn.dataset.practiceTool === practiceTool);
    });
  }

  (function initPencilPad(){
    const canvas = $("pencilCanvas");
    document.querySelectorAll("#practiceToolSwitch [data-practice-tool]").forEach(btn => {
      btn.addEventListener("click", () => {
        practiceTool = btn.dataset.practiceTool;
        syncPracticeToolButtons();
      });
    });

    canvas.addEventListener("pointerdown", e => {
      e.preventDefault();
      try { window.getSelection()?.removeAllRanges(); } catch (_) {}
      pencilDrawing = true;
      pencilCurrentStroke = { tool: practiceTool, pts: [getPencilPoint(e)] };
      pencilStrokes.push(pencilCurrentStroke);
      schedulePencilRedraw();
    }, { passive: false });
    window.addEventListener("pointermove", e => {
      if (!pencilDrawing || !pencilCurrentStroke) return;
      e.preventDefault();
      try { window.getSelection()?.removeAllRanges(); } catch (_) {}
      const events = typeof e.getCoalescedEvents === "function" ? e.getCoalescedEvents() : [e];
      events.forEach(ev => pencilCurrentStroke.pts.push(getPencilPoint(ev)));
      schedulePencilRedraw();
    }, { passive: false });
    const endPencil = () => {
      if (pencilDrawing && pencilCurrentStroke && pencilCurrentStroke.tool === "brush") {
        appendBrushFlickTail(pencilCurrentStroke);
      }
      pencilDrawing = false;
      pencilCurrentStroke = null;
      if (pencilRafId != null) {
        cancelAnimationFrame(pencilRafId);
        pencilRafId = null;
      }
      redrawPencilCanvas();
    };
    window.addEventListener("pointerup", endPencil);
    window.addEventListener("pointercancel", endPencil);

    $("togglePracticeBtn").addEventListener("click", () => {
      const opened = $("practicePanel").classList.toggle("open");
      $("studyLayout").classList.toggle("with-practice", opened);
    });
    $("pencilUndoBtn").addEventListener("click", () => {
      pencilStrokes.pop();
      schedulePencilRedraw();
    });
    $("pencilClearBtn").addEventListener("click", () => {
      pencilStrokes = [];
      pencilCurrentStroke = null;
      pencilDrawing = false;
      schedulePencilRedraw();
    });
  })();

  function eraseLastChar(el){
    if (!el || el.disabled) return;
    el.value = Array.from(el.value || "").slice(0, -1).join("");
    el.dispatchEvent(new Event("input", { bubbles: true }));
  }

  function bindEraseButtons(container = document){
    container.querySelectorAll("[data-erase-for]").forEach(btn => {
      if (btn.dataset.eraseBound === "1") return;
      btn.dataset.eraseBound = "1";
      btn.addEventListener("click", () => eraseLastChar($(btn.dataset.eraseFor)));
    });
  }

  function getDrawPoint(canvas, e, timeOffset = 0){
    const rect = canvas.getBoundingClientRect();
    const rawX = (e.clientX - rect.left) * (canvas.width / Math.max(1, rect.width));
    const rawY = (e.clientY - rect.top) * (canvas.height / Math.max(1, rect.height));
    return {
      x: Math.max(0, Math.min(canvas.width, Math.round(rawX))),
      y: Math.max(0, Math.min(canvas.height, Math.round(rawY))),
      t: Date.now() + timeOffset
    };
  }

  function appendInterpolatedPoint(stroke, pt){
    const prev = stroke[stroke.length - 1];
    if (!prev) {
      stroke.push(pt);
      return;
    }
    const dx = pt.x - prev.x;
    const dy = pt.y - prev.y;
    const dist = Math.hypot(dx, dy);
    if (dist > 14) {
      const steps = Math.min(10, Math.ceil(dist / 10));
      for (let i = 1; i < steps; i++) {
        const ratio = i / steps;
        stroke.push({
          x: Math.round(prev.x + dx * ratio),
          y: Math.round(prev.y + dy * ratio),
          t: Math.round(prev.t + (pt.t - prev.t) * ratio)
        });
      }
    }
    stroke.push(pt);
  }

  function redrawDrawPad(pad){
    const canvas = pad.canvas;
    const ctx = canvas.getContext("2d");
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.lineWidth = 6;
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.strokeStyle = "#3b272d";
    for (const stroke of pad.strokes) {
      if (!stroke.length) continue;
      ctx.beginPath();
      ctx.moveTo(stroke[0].x, stroke[0].y);
      for (let i = 1; i < stroke.length; i++) ctx.lineTo(stroke[i].x, stroke[i].y);
      ctx.stroke();
    }
  }

  function clearDrawPad(pad){
    if (!pad) return;
    if (pad.timer) { clearTimeout(pad.timer); pad.timer = null; }
    pad.strokes = [];
    pad.currentStroke = null;
    pad.drawing = false;
    if (pad.statusEl) pad.statusEl.textContent = "";
    if (pad.candidatesEl) pad.candidatesEl.innerHTML = "";
    redrawDrawPad(pad);
  }

  async function recognizeStrokes(strokes, lang, width = 560, height = 190){
    const ink = strokes.map(stroke => [
      stroke.map(p => p.x),
      stroke.map(p => p.y),
      stroke.map(p => p.t)
    ]);
    const itc = lang === "en" ? "en-t-i0-handwrit"
              : lang === "ja" ? "ja-t-i0-handwrit"
              : lang === "zh-Hant" ? "zh-hant-t-i0-handwrit"
              : "zh-hans-t-i0-handwrit";

    const url = "https://inputtools.google.com/request?itc=" + encodeURIComponent(itc) + "&app=translate";
    const body = JSON.stringify({
      options: "enable_pre_space",
      requests: [{
        writing_guide: { writing_area_width: width, writing_area_height: height },
        ink,
        language: lang
      }]
    });

    const res = await fetch(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body
    });
    if (!res.ok) throw new Error("network");
    const data = await res.json();
    const list = data?.[1]?.[0]?.[1];
    return Array.isArray(list) ? [...new Set(list.filter(Boolean))] : [];
  }

  async function runAutoRecognize(pad){
    if (!pad || !pad.strokes.length) return;
    if (pad.targetEl && pad.targetEl.disabled) return;
    const seq = ++pad.reqSeq;
    if (pad.statusEl) pad.statusEl.textContent = "인식 중...";
    try {
      const candidates = await recognizeStrokes(pad.strokes, pad.lang, pad.canvas.width, pad.canvas.height);
      if (seq !== pad.reqSeq || !pad.candidatesEl) return;
      pad.candidatesEl.innerHTML = "";
      if (!candidates.length) {
        if (pad.statusEl) pad.statusEl.textContent = "";
        return;
      }
      if (pad.statusEl) pad.statusEl.textContent = "";
      candidates.forEach(ch => {
        const chip = document.createElement("button");
        chip.type = "button";
        chip.className = "btn soft small";
        chip.textContent = ch;
        chip.addEventListener("click", () => {
          if (pad.targetEl && !pad.targetEl.disabled) {
            pad.targetEl.value = (pad.targetEl.value || "") + ch;
            pad.targetEl.dispatchEvent(new Event("input", { bubbles: true }));
          }
          clearDrawPad(pad);
        });
        pad.candidatesEl.appendChild(chip);
      });
    } catch (err) {
      if (seq === pad.reqSeq && pad.statusEl) pad.statusEl.textContent = "";
      console.error(err);
    }
  }

  function scheduleAutoRecognize(pad){
    if (!pad || !pad.strokes.length) return;
    if (pad.timer) clearTimeout(pad.timer);
    pad.timer = setTimeout(() => {
      pad.timer = null;
      runAutoRecognize(pad);
    }, 350);
  }

  function setupDrawPad(key, opts){
    if (drawPads[key]?.timer) clearTimeout(drawPads[key].timer);
    const canvas = $(opts.canvasId);
    if (!canvas) return null;
    const pad = {
      key,
      canvas,
      targetEl: $(opts.targetId),
      candidatesEl: $(opts.candidatesId),
      statusEl: opts.statusId ? $(opts.statusId) : null,
      langLabelEl: opts.langLabelId ? $(opts.langLabelId) : null,
      lang: opts.lang || "en",
      strokes: [],
      currentStroke: null,
      drawing: false,
      timer: null,
      reqSeq: 0
    };
    drawPads[key] = pad;

    if (pad.langLabelEl) {
      pad.langLabelEl.textContent = "그려서 입력 · 언어: " + getDeckLangLabel(pad.lang);
    }

    canvas.addEventListener("pointerdown", e => {
      if (pad.targetEl && pad.targetEl.disabled) return;
      e.preventDefault();
      try { window.getSelection()?.removeAllRanges(); } catch (_) {}
      if (pad.timer) { clearTimeout(pad.timer); pad.timer = null; }
      pad.drawing = true;
      pad.currentStroke = [getDrawPoint(canvas, e)];
      pad.strokes.push(pad.currentStroke);
      redrawDrawPad(pad);
    }, { passive: false });

    $(opts.undoId).addEventListener("click", () => {
      if (pad.timer) { clearTimeout(pad.timer); pad.timer = null; }
      pad.strokes.pop();
      if (pad.candidatesEl) pad.candidatesEl.innerHTML = "";
      redrawDrawPad(pad);
      if (pad.strokes.length) scheduleAutoRecognize(pad);
      else if (pad.statusEl) pad.statusEl.textContent = "";
    });

    $(opts.clearId).addEventListener("click", () => {
      clearDrawPad(pad);
    });

    redrawDrawPad(pad);
    return pad;
  }

  window.addEventListener("pointermove", e => {
    Object.values(drawPads).forEach(pad => {
      if (!pad || !pad.drawing || !pad.currentStroke) return;
      e.preventDefault();
      try { window.getSelection()?.removeAllRanges(); } catch (_) {}
      const events = typeof e.getCoalescedEvents === "function" ? e.getCoalescedEvents() : [e];
      events.forEach((ev, idx) => {
        appendInterpolatedPoint(pad.currentStroke, getDrawPoint(pad.canvas, ev, idx));
      });
      redrawDrawPad(pad);
    });
  }, { passive: false });

  const finishAllDrawPads = () => {
    Object.values(drawPads).forEach(pad => {
      if (!pad) return;
      const wasDrawing = pad.drawing;
      pad.drawing = false;
      pad.currentStroke = null;
      if (wasDrawing && pad.strokes.length) {
        scheduleAutoRecognize(pad);
      }
    });
  };
  window.addEventListener("pointerup", finishAllDrawPads);
  window.addEventListener("pointercancel", finishAllDrawPads);

  function openPartSelector(deck, mode){
    activeDeckId = deck.id;
    ensureDeckParts(deck);
    modalMode = "partselect";
    const rows = deck.parts.map(p => {
      const partCards = deck.cards.filter(c => c.partId === p.id);
      const weakCnt = partCards.filter(isLowAccuracyCard).length;
      const checked = selectedPartId ? p.id === selectedPartId : true;
      return `<label class="part-check-row">
        <input type="checkbox" name="selectedPart" value="${esc(p.id)}" ${checked ? "checked" : ""}>
        <div class="part-check-info">
          <b>${esc(p.name)}</b>
          <small>${partCards.length}개 카드 · 정답률 50% 미만 ${weakCnt}개</small>
        </div>
      </label>`;
    }).join("");

    const quizConditionHtml = mode === "quiz"
      ? `<div style="margin-top:12px">
           <div class="field"><label>시험 조건</label></div>
           <div class="quiz-type-grid">
             <label class="quiz-type-option">
               <input type="radio" name="quizAskType" value="meaning" ${quizAskType === "meaning" ? "checked" : ""}>
               <span>단어 보고 뜻 시험보기</span>
             </label>
             <label class="quiz-type-option">
               <input type="radio" name="quizAskType" value="word" ${quizAskType === "word" ? "checked" : ""}>
               <span>뜻 보고 단어 시험보기</span>
             </label>
           </div>
         </div>
         <div class="condition-box">
           <label>
             <input type="checkbox" id="weakAccuracyOnly">
             <span>정답률 50% 미만만 시험 보기</span>
           </label>
         </div>`
      : "";

    openModal(
      mode === "quiz" ? "퀴즈 조건 및 파트 선택" : "학습할 파트 선택",
      `<p class="sub" style="margin-bottom:10px">한 파트를 고르거나 여러 파트를 체크해 합쳐서 볼 수 있어요.</p>
       <div class="part-selector-list">${rows}</div>
       ${quizConditionHtml}`,
      `<button type="button" class="btn white small" id="toggleAllParts">전체 선택/해제</button>
       <button type="button" class="btn primary small" id="confirmPartSelect">${mode === "quiz" ? "퀴즈 시작" : "학습 시작"}</button>`
    );
    $("toggleAllParts").onclick = () => {
      const boxes = [...document.querySelectorAll('input[name="selectedPart"]')];
      const allChecked = boxes.every(b => b.checked);
      boxes.forEach(b => { b.checked = !allChecked; });
    };
    $("confirmPartSelect").onclick = () => {
      const chosen = [...document.querySelectorAll('input[name="selectedPart"]:checked')].map(b => b.value);
      if (!chosen.length) {
        toast("최소 한 개 이상의 파트를 선택해 주세요.");
        return;
      }
      let pool = deck.cards.filter(c => chosen.includes(c.partId));
      const lowAccOnly = mode === "quiz" && !!$("weakAccuracyOnly")?.checked;
      const askType = mode === "quiz"
        ? (document.querySelector('input[name="quizAskType"]:checked')?.value || "meaning")
        : "meaning";
      if (lowAccOnly) {
        pool = pool.filter(isLowAccuracyCard);
        if (!pool.length) {
          toast("선택한 파트에 정답률 50% 미만인 단어가 없어요.");
          return;
        }
      }
      if (!pool.length) {
        toast("선택한 파트에 카드가 없어요. 카드를 먼저 추가해 주세요.");
        return;
      }
      closeModal();
      if (mode === "quiz") runQuizWithCards(deck, pool, chosen, lowAccOnly, askType);
      else runLearnWithCards(deck, pool, chosen);
    };
  }

  function addPartModal(){
    const deck = getDeck();
    if (!deck) return;
    modalMode = "addpart";
    const nextNum = deck.parts.length + 1;
    openModal(
      "새 파트 추가",
      `<div class="field full">
         <label for="newPartName">파트 이름</label>
         <input id="newPartName" maxlength="30" placeholder="예: ${nextNum}파트 · 동사">
       </div>`,
      `<button type="button" class="btn white" id="cancelModal">취소</button>
       <button type="button" class="btn primary" id="savePartBtn">추가</button>`
    );
    $("cancelModal").onclick = closeModal;
    $("savePartBtn").onclick = async () => {
      const name = $("newPartName").value.trim() || `${nextNum}파트`;
      const created = { id: uid(), name };
      deck.parts.push(created);
      selectedPartId = created.id;
      await save();
      closeModal();
      openManage(deck.id);
      toast(`'${name}' 파트를 추가하고 선택했어요.`);
    };
  }

  function renamePartModal(partId){
    const deck = getDeck();
    const part = deck?.parts?.find(p => p.id === partId);
    if (!deck || !part) return;
    modalMode = "renamepart";
    openModal(
      "파트 이름 수정",
      `<div class="field full">
         <label for="editPartName">파트 이름</label>
         <input id="editPartName" maxlength="30">
       </div>`,
      `<button type="button" class="btn white" id="cancelModal">취소</button>
       <button type="button" class="btn primary" id="saveRenamePartBtn">저장</button>`
    );
    $("editPartName").value = part.name;
    $("cancelModal").onclick = closeModal;
    $("saveRenamePartBtn").onclick = async () => {
      const name = $("editPartName").value.trim();
      if (!name) { toast("파트 이름을 입력해 주세요."); return; }
      part.name = name;
      await save();
      closeModal();
      openManage(deck.id);
      toast("파트 이름을 수정했어요.");
    };
  }

  function deckForm(deck=null){
    modalMode=deck?"editdeck":"newdeck";
    openModal(deck?"덱 수정":"새 덱 만들기",`
      <div class="form-grid">
        <div class="field full"><label for="deckName">덱 이름</label><input id="deckName" maxlength="50" placeholder="예: 일본어 기초 단어"></div>
        <div class="field"><label for="deckLang">인식 언어</label>
          <select id="deckLang">
            <option value="en">영어 (English)</option>
            <option value="ja">일본어 (가나 · 한자)</option>
            <option value="zh-Hant">중국어 번체</option>
            <option value="zh-Hans">중국어 간체</option>
          </select>
        </div>
        <div class="field"><label for="deckEmoji">아이콘 (이모지)</label><input id="deckEmoji" maxlength="4" value="✦" placeholder="✦"></div>
        <div class="field full"><label for="deckNote">메모 (선택)</label><input id="deckNote" maxlength="80" placeholder="예: 1과 필수 표현"></div>
      </div>`, `<button type="button" class="btn white" id="cancelModal">취소</button><button type="button" class="btn primary" id="saveDeck">저장</button>`);
    if(deck){
      $("deckName").value=deck.name;
      $("deckLang").value=deck.lang||"en";
      $("deckEmoji").value=deck.emoji||"✦";
      $("deckNote").value=deck.note||"";
    }
    $("cancelModal").onclick=closeModal;
    $("saveDeck").onclick=async()=>{
      const name=$("deckName").value.trim();if(!name){toast("덱 이름을 입력해 주세요.");$("deckName").focus();return;}
      const lang=$("deckLang").value||"en";
      const emoji=$("deckEmoji").value.trim()||"✦";
      const note=$("deckNote").value.trim();
      if(deck){deck.name=name;deck.lang=lang;deck.emoji=emoji;deck.note=note;ensureDeckParts(deck);}
      else decks.unshift(ensureDeckParts({id:uid(),name,lang,emoji,note,parts:[{id:uid(),name:"1파트"}],cards:[],createdAt:Date.now()}));
      await save();closeModal();renderHome();toast(deck?"덱을 수정했어요.":"새 덱을 만들었어요.");
    };
  }

  function renderManageCardsList(deck){
    const selectedFilter = $("filterPartSelect").value || "all";
    const list = selectedFilter === "all" ? deck.cards : deck.cards.filter(c => c.partId === selectedFilter);
    $("manageCardListTitle").textContent = selectedFilter === "all" ? "전체 카드 목록" : `${getPartName(deck, selectedFilter)} 카드 목록`;
    $("manageCount").textContent = list.length + "개";
    $("manageCards").innerHTML = list.length
      ? list.map(c => {
          const acc = getCardAccuracy(c);
          const accBadge = acc === null
            ? `<span class="part-chip">미응시</span>`
            : `<span class="acc-chip ${acc >= 50 ? "good" : ""}">정답률 ${acc}% (${c.correctCount}/${c.attempts})</span>`;
          return `<div class="item-row">
            <div class="words">
              <span class="part-chip">${esc(getPartName(deck, c.partId))}</span>
              ${accBadge}
              <b style="margin-left:6px">${esc(c.front)}</b>
              <small>${esc(c.answer)}</small>
            </div>
            <div class="deck-actions">
              <button type="button" class="btn white small" data-action="editcard" data-id="${esc(c.id)}">수정</button>
              <button type="button" class="btn danger small" data-action="deletecard" data-id="${esc(c.id)}">삭제</button>
            </div>
          </div>`;
        }).join("")
      : '<div class="empty"><b>이 구역에 아직 카드가 없어요.</b>위에서 파트를 선택한 뒤 <b>＋ 카드 추가</b>를 눌러 보세요.</div>';
  }

  function openManage(id){
    activeDeckId=id;const d=getDeck();if(!d)return;
    if (!selectedPartId || !d.parts.some(p => p.id === selectedPartId)) {
      selectedPartId = d.parts[0].id;
    }
    $("manageTitle").textContent=d.name;
    $("selectedPartPill").textContent="선택된 파트: " + getPartName(d, selectedPartId);

    $("manageParts").innerHTML = d.parts.map(p => {
      const partCards = d.cards.filter(c => c.partId === p.id);
      const cnt = partCards.length;
      const weakCnt = partCards.filter(isLowAccuracyCard).length;
      const isSelected = p.id === selectedPartId;
      const delBtn = d.parts.length > 1
        ? `<button type="button" class="btn danger small" data-part-action="delete" data-part-id="${esc(p.id)}">삭제</button>`
        : "";
      return `<div class="part-zone ${isSelected ? "selected" : ""}" data-select-part="${esc(p.id)}">
        <div class="part-zone-top">
          <span class="part-zone-name">${esc(p.name)}</span>
          <span class="part-chip">${isSelected ? "선택됨" : `${cnt}개`}</span>
        </div>
        <div class="part-zone-meta">${cnt}개 단어 · 정답률 50% 미만 ${weakCnt}개</div>
        <div class="part-zone-actions">
          <button type="button" class="btn white small" data-part-action="rename" data-part-id="${esc(p.id)}">이름 변경</button>
          ${delBtn}
        </div>
      </div>`;
    }).join("");

    $("filterPartSelect").innerHTML = `<option value="all">전체 보기 (${d.cards.length})</option>` +
      d.parts.map(p => `<option value="${esc(p.id)}">${esc(p.name)} (${d.cards.filter(c=>c.partId===p.id).length})</option>`).join("");
    $("filterPartSelect").value = selectedPartId;
    renderManageCardsList(d);
    showView("manage");
  }

  $("filterPartSelect").addEventListener("change", () => {
    const d = getDeck();
    if (!d) return;
    if ($("filterPartSelect").value !== "all") {
      selectedPartId = $("filterPartSelect").value;
      $("selectedPartPill").textContent = "선택된 파트: " + getPartName(d, selectedPartId);
      document.querySelectorAll("[data-select-part]").forEach(el => {
        const active = el.dataset.selectPart === selectedPartId;
        el.classList.toggle("selected", active);
        const chip = el.querySelector(".part-zone-top .part-chip");
        const cnt = d.cards.filter(c => c.partId === el.dataset.selectPart).length;
        if (chip) chip.textContent = active ? "선택됨" : `${cnt}개`;
      });
    }
    renderManageCardsList(d);
  });

  $("manageParts").addEventListener("click", async e => {
    const actionBtn = e.target.closest("[data-part-action]");
    const deck = getDeck();
    if (!deck) return;

    if (actionBtn) {
      e.stopPropagation();
      const { partAction, partId } = actionBtn.dataset;
      if (partAction === "rename") renamePartModal(partId);
      if (partAction === "delete") {
        if (deck.parts.length <= 1) { toast("최소 1개 파트는 남겨두어야 해요."); return; }
        const targetPart = deck.parts.find(p => p.id === partId);
        if (!confirm(`'${targetPart?.name || "파트"}'를 삭제할까요? 안의 카드는 첫 파트로 옮겨집니다.`)) return;
        deck.parts = deck.parts.filter(p => p.id !== partId);
        const fallbackId = deck.parts[0].id;
        deck.cards.forEach(c => { if (c.partId === partId) c.partId = fallbackId; });
        if (selectedPartId === partId) selectedPartId = fallbackId;
        await save();
        openManage(deck.id);
        renderHome();
        toast("파트를 삭제했어요.");
      }
      return;
    }

    const zone = e.target.closest("[data-select-part]");
    if (!zone) return;
    selectedPartId = zone.dataset.selectPart;
    $("selectedPartPill").textContent = "선택된 파트: " + getPartName(deck, selectedPartId);
    document.querySelectorAll("[data-select-part]").forEach(el => {
      const active = el.dataset.selectPart === selectedPartId;
      el.classList.toggle("selected", active);
      const chip = el.querySelector(".part-zone-top .part-chip");
      const cnt = d.cards.filter(c => c.partId === el.dataset.selectPart).length;
      if (chip) chip.textContent = active ? "선택됨" : `${cnt}개`;
    });
    $("filterPartSelect").value = selectedPartId;
    renderManageCardsList(deck);
    toast(`'${getPartName(deck, selectedPartId)}' 구역을 선택했어요.`);
  });

  function cardForm(card=null){
    editingCardId=card?.id||null;modalMode="card";
    const deck=getDeck();
    if(!deck) return;
    const langText=getDeckLangLabel(deck.lang||"en");
    const targetPartId = card?.partId || selectedPartId || deck.parts[0].id;
    const targetPartName = getPartName(deck, targetPartId);
    openModal(card?"카드 수정":`${targetPartName}에 카드 추가`,`
      <div class="form-grid">
        <div class="field full">
          <label for="frontText">단어 (앞면 · ${esc(langText)})</label>
          <div class="input-row">
            <textarea id="frontText" placeholder="아래에 그려서 인식하거나 글자를 넣으세요"></textarea>
            <button type="button" class="btn danger tiny-erase" data-erase-for="frontText" aria-label="한 글자 지우기">⌫</button>
          </div>
          <div class="draw-box" id="modalDrawBox">
            <div class="draw-box-top">
              <b>그려서 입력 · ${esc(langText)}</b>
              <div class="deck-actions">
                <span class="hw-status" id="modalDrawStatus"></span>
                <button type="button" class="btn white small" id="modalDrawUndo">획 되돌리기</button>
                <button type="button" class="btn white small" id="modalDrawClear">지우기</button>
              </div>
            </div>
            <canvas class="hw-canvas" id="modalDrawCanvas" width="560" height="190"></canvas>
            <div class="hw-candidates" id="modalDrawCandidates"></div>
          </div>
        </div>
        <div class="field full">
          <label for="answerText">뜻 (뒷면 · 기본 정답)</label>
          <textarea id="answerText" placeholder="뜻을 입력하세요"></textarea>
        </div>
        <div class="field full">
          <label for="acceptedText">추가로 인정할 정답 (선택)</label>
          <textarea id="acceptedText" placeholder="정답을 줄바꿈으로 구분해 입력"></textarea>
        </div>
      </div>`,
      `<button type="button" class="btn white" id="cancelModal">취소</button><button type="button" class="btn primary" id="saveCard">저장</button>`);
    if(card){$("frontText").value=card.front;$("answerText").value=card.answer;$("acceptedText").value=(card.accepted||[]).join("\n");}
    setupDrawPad("modal", {
      canvasId: "modalDrawCanvas",
      targetId: "frontText",
      candidatesId: "modalDrawCandidates",
      statusId: "modalDrawStatus",
      undoId: "modalDrawUndo",
      clearId: "modalDrawClear",
      lang: deck.lang || "en"
    });
    $("cancelModal").onclick=closeModal;
    $("saveCard").onclick=async()=>{
      const front=$("frontText").value.trim(),answer=$("answerText").value.trim();
      if(!front||!answer){toast("단어와 뜻을 모두 입력해 주세요.");return;}
      const accepted=[...new Set($("acceptedText").value.split(/\r?\n/).map(x=>x.trim()).filter(Boolean))].filter(x=>normalize(x)!==normalize(answer));
      if(card){card.front=front;card.answer=answer;card.accepted=accepted;}
      else deck.cards.push({id:uid(),partId:targetPartId,front,answer,accepted,known:false,attempts:0,correctCount:0});
      await save();closeModal();openManage(activeDeckId);renderHome();toast(`${targetPartName}에 카드를 저장했어요.`);
    };
  }

  function syncAnswerToggleButton(){
    $("toggleAnswerBtn").textContent = answerShown ? "정답끄기" : "정답보기";
    $("toggleAnswerBtn").className = answerShown ? "btn primary" : "btn soft";
  }

  function resetFlashcardSwipeVisual(){
    const shadowEl = $("peachCardShadow");
    const glowEl = $("screenEdgeGlow");
    if (shadowEl) shadowEl.style.transform = "";
    if (glowEl) {
      glowEl.style.setProperty("--edge-red", "0");
      glowEl.style.setProperty("--edge-green", "0");
    }
  }

  function runLearnWithCards(deck, cards, partIds){
    studyCards=[...cards];
    studyIndex=0;
    answerShown=false;
    unknownSessionCards=[];
    studySelectedPartIds = partIds || deck.parts.map(p => p.id);
    pencilStrokes = [];
    redrawPencilCanvas();
    syncAnswerToggleButton();
    resetFlashcardSwipeVisual();
    $("learnControls").style.display="flex";
    $("learnDoneControls").style.display="none";
    $("studyDeckName").textContent=deck.name;
    $("studyModeLabel").textContent="CARD LEARNING";
    showView("study");
    renderLearn();
  }

  function startLearn(id=activeDeckId){
    activeDeckId=id;const d=getDeck();if(!d||!d.cards.length){toast("먼저 카드를 추가해 주세요.");return;}
    if (d.parts.length > 1) openPartSelector(d, "learn");
    else runLearnWithCards(d, d.cards, d.parts.map(p => p.id));
  }

  function renderLearn(){
    const c=studyCards[studyIndex];if(!c)return;
    const deck=getDeck();
    resetFlashcardSwipeVisual();
    syncAnswerToggleButton();
    $("flashFront").textContent=c.front;
    $("flashBack").textContent=c.answer;
    $("flashBack").style.display=answerShown?"block":"none";
    $("flashTag").textContent=answerShown?`ANSWER · ${getPartName(deck, c.partId)}`:`QUESTION · ${getPartName(deck, c.partId)}`;
    $("studyProgress").style.width=((studyIndex+1)/studyCards.length*100)+"%";
    $("studyCounter").textContent=`${studyIndex+1}/${studyCards.length}`;
  }

  function advanceStudyCard(){
    if(studyIndex < studyCards.length - 1){
      studyIndex++;
      renderLearn();
      return;
    }
    if (unknownSessionCards.length > 0) {
      studyCards = shuffleArray(unknownSessionCards);
      unknownSessionCards = [];
      studyIndex = 0;
      toast("모른 단어를 섞어서 다시 시작해요!");
      renderLearn();
      return;
    }
    showLearnCompleted();
  }

  async function markSwipeResult(isKnown){
    const c=studyCards[studyIndex];
    if(!c)return;
    const deck=getDeck();
    const original=deck?.cards?.find(x=>x.id===c.id);
    if(original){
      original.known=isKnown;
      await save();
      renderHome();
    }
    if(!isKnown && !unknownSessionCards.some(x=>x.id===c.id)){
      unknownSessionCards.push(c);
    }
    advanceStudyCard();
  }

  function showLearnCompleted(){
    resetFlashcardSwipeVisual();
    $("learnControls").style.display="none";
    $("learnDoneControls").style.display="flex";
    $("flashTag").textContent="LEARNING COMPLETE";
    $("flashFront").textContent="학습 완료!";
    $("flashBack").style.display="block";
    $("flashBack").textContent="모른 단어가 남지 않아 학습이 끝났어요!";
    $("studyProgress").style.width="100%";
    $("studyCounter").textContent=`${studyCards.length}/${studyCards.length}`;
  }

  $("toggleAnswerBtn").addEventListener("click", () => {
    answerShown = !answerShown;
    if ($("learnControls").style.display !== "none") renderLearn();
    else syncAnswerToggleButton();
  });

  $("learnRetryBtn").onclick=()=>{
    const d=getDeck();
    if(!d) return;
    const pool=d.cards.filter(c=>studySelectedPartIds.includes(c.partId));
    runLearnWithCards(d, pool.length ? pool : d.cards, studySelectedPartIds);
  };
  $("learnDoneDeckBtn").onclick=()=>{openManage(activeDeckId);};

  (function initCardSwipe(){
    const cardEl = $("flashcard");
    const shadowEl = $("peachCardShadow");
    const glowEl = $("screenEdgeGlow");
    cardEl.addEventListener("pointerdown", e => {
      if ($("learnControls").style.display === "none") return;
      cardSwiping = true;
      cardSwipeMoved = false;
      cardSwipeStartX = e.clientX;
      cardSwipeDeltaX = 0;
    });
    window.addEventListener("pointermove", e => {
      if (!cardSwiping) return;
      cardSwipeDeltaX = e.clientX - cardSwipeStartX;
      if (Math.abs(cardSwipeDeltaX) > 8) {
        cardSwipeMoved = true;
        e.preventDefault();
      }
      const clamped = Math.max(-150, Math.min(150, cardSwipeDeltaX));
      if (shadowEl) shadowEl.style.transform = `translateX(${clamped}px) rotate(${clamped * 0.035}deg)`;
      const redStrength = clamped < 0 ? Math.min(1, Math.abs(clamped) / 95) : 0;
      const greenStrength = clamped > 0 ? Math.min(1, clamped / 95) : 0;
      if (glowEl) {
        glowEl.style.setProperty("--edge-red", redStrength.toFixed(3));
        glowEl.style.setProperty("--edge-green", greenStrength.toFixed(3));
      }
    }, { passive: false });
    const finishSwipe = () => {
      if (!cardSwiping) return;
      cardSwiping = false;
      const dx = cardSwipeDeltaX;
      cardSwipeDeltaX = 0;
      if (dx <= -55) {
        markSwipeResult(false);
        return;
      }
      if (dx >= 55) {
        markSwipeResult(true);
        return;
      }
      resetFlashcardSwipeVisual();
      if (!cardSwipeMoved) {
        answerShown = !answerShown;
        renderLearn();
      }
    };
    window.addEventListener("pointerup", finishSwipe);
    window.addEventListener("pointercancel", () => {
      cardSwiping = false;
      cardSwipeDeltaX = 0;
      resetFlashcardSwipeVisual();
    });
  })();

  function getQuizExpectedList(card){
    if (quizAskType === "word") {
      return [card.front, ...(card.accepted || [])].map(normalize).filter(Boolean);
    }
    return [card.answer].map(normalize).filter(Boolean);
  }

  function getQuizDisplayAnswer(card){
    if (quizAskType === "word") {
      const extra = (card.accepted || []).length ? `<br>인정 답안: ${card.accepted.map(esc).join(" / ")}` : "";
      return `정답 단어: <b>${esc(card.front)}</b>${extra}`;
    }
    return `정답 뜻: <b>${esc(card.answer)}</b>`;
  }

  function runQuizWithCards(deck, cards, partIds, lowAccOnly = false, askType = "meaning"){
    quizCards=shuffleArray(cards);
    quizIndex=0;quizAnswered=false;quizCorrectCount=0;
    quizSelectedPartIds = partIds || deck.parts.map(p => p.id);
    quizLowAccOnly = !!lowAccOnly;
    quizAskType = askType === "word" ? "word" : "meaning";
    const chosenNames = deck.parts.filter(p => quizSelectedPartIds.includes(p.id)).map(p => p.name);
    const condLabel = quizLowAccOnly ? " · 정답률 50% 미만" : "";
    const typeLabel = quizAskType === "word" ? "단어 시험" : "뜻 시험";
    $("quizModeLabel").textContent = quizAskType === "word" ? "WORD QUIZ" : "MEANING QUIZ";
    $("quizDeckName").textContent=`${deck.name} · ${typeLabel} · ${chosenNames.join(" + ")}${condLabel}`;
    $("quizActiveBox").style.display="block";
    $("quizDoneBox").style.display="none";
    showView("quiz");
    setupDrawPad("quiz", {
      canvasId: "quizDrawCanvas",
      targetId: "answerInput",
      candidatesId: "quizDrawCandidates",
      statusId: "quizDrawStatus",
      langLabelId: "quizDrawLangLabel",
      undoId: "quizDrawUndo",
      clearId: "quizDrawClear",
      lang: deck.lang || "en"
    });
    renderQuiz();
  }

  function startQuiz(id=activeDeckId){
    activeDeckId=id;const d=getDeck();if(!d||!d.cards.length){toast("먼저 카드를 추가해 주세요.");return;}
    openPartSelector(d, "quiz");
  }

  function showQuizCompleted(){
    $("quizActiveBox").style.display="none";
    $("quizDoneBox").style.display="block";
    $("quizProgress").style.width="100%";
    $("quizCounter").textContent=`${quizCards.length}/${quizCards.length}`;
    $("quizDoneTitle").textContent="퀴즈 완료!";
    $("quizDoneSummary").textContent=`총 ${quizCards.length}문제 중 ${quizCorrectCount}문제를 맞혔어요.`;
  }

  function renderQuiz(){
    const c=quizCards[quizIndex];
    const deck=getDeck();
    const acc = getCardAccuracy(c);
    const accSuffix = acc === null ? "" : ` · 정답률 ${acc}%`;
    const isWordQuiz = quizAskType === "word";
    $("quizPartTag").textContent=`${isWordQuiz ? "단어 시험" : "뜻 시험"} · ${getPartName(deck, c.partId)}${accSuffix}`;
    $("quizPrompt").textContent = isWordQuiz ? c.answer : c.front;
    $("quizPromptSub").textContent="";
    $("answerInput").value="";
    $("answerInput").disabled=false;
    $("answerInput").placeholder = isWordQuiz ? "단어를 입력하거나 아래에 그려서 인식하세요" : "뜻을 입력하세요";
    $("quizDrawBox").style.display = isWordQuiz ? "block" : "none";
    clearDrawPad(drawPads["quiz"]);
    $("quizFeedback").className="feedback";$("quizFeedback").innerHTML="";
    $("checkAnswer").style.display="inline-flex";$("quizNext").style.display="none";$("skipQuiz").style.display="inline-flex";
    $("quizProgress").style.width=((quizIndex)/quizCards.length*100)+"%";
    $("quizCounter").textContent=`${quizIndex+1}/${quizCards.length}`;
    quizAnswered=false;
  }

  function recordCardQuizResult(cardId, isCorrect){
    const deck = getDeck();
    const original = deck?.cards?.find(x => x.id === cardId);
    if (!original) return;
    original.attempts = Number(original.attempts || 0) + 1;
    if (isCorrect) {
      original.correctCount = Number(original.correctCount || 0) + 1;
      original.known = true;
    }
  }

  function judgeAnswer(){
    if(quizAnswered)return;
    const userAnswer=$("answerInput").value;
    if(!normalize(userAnswer)){toast("정답을 입력해 주세요.");return;}
    const c=quizCards[quizIndex];
    const validAnswers=getQuizExpectedList(c);
    const correct=validAnswers.includes(normalize(userAnswer));
    quizAnswered=true;$("answerInput").disabled=true;
    recordCardQuizResult(c.id, correct);
    const fb=$("quizFeedback");
    if(correct){
      quizCorrectCount++;
      fb.className="feedback good";fb.innerHTML="<strong>정답이에요! ✨</strong>잘 기억했어요.";
    }else{
      fb.className="feedback bad";fb.innerHTML=`<strong>아쉽지만 정답과 달라요.</strong>${getQuizDisplayAnswer(c)}`;
    }
    $("checkAnswer").style.display="none";$("skipQuiz").style.display="none";$("quizNext").style.display="inline-flex";
    save();renderHome();
  }

  $("checkAnswer").onclick=judgeAnswer;
  $("answerInput").addEventListener("keydown",e=>{if(e.key==="Enter"&&!e.isComposing&&!e.nativeEvent?.isComposing){e.preventDefault();judgeAnswer();}});
  $("quizNext").onclick=()=>{
    if(quizIndex<quizCards.length-1){quizIndex++;renderQuiz();}
    else showQuizCompleted();
  };
  $("skipQuiz").onclick=()=>{
    const c=quizCards[quizIndex];const fb=$("quizFeedback");quizAnswered=true;$("answerInput").disabled=true;
    recordCardQuizResult(c.id, false);
    fb.className="feedback bad";fb.innerHTML=`<strong>이번 문제의 정답</strong>${getQuizDisplayAnswer(c)}`;
    $("checkAnswer").style.display="none";$("skipQuiz").style.display="none";$("quizNext").style.display="inline-flex";
    save();renderHome();
  };
  $("quizRetryBtn").onclick=()=>{
    const d=getDeck();
    if(!d) return;
    let pool=d.cards.filter(c=>quizSelectedPartIds.includes(c.partId));
    if (quizLowAccOnly) pool = pool.filter(isLowAccuracyCard);
    runQuizWithCards(d, pool.length ? pool : d.cards, quizSelectedPartIds, quizLowAccOnly, quizAskType);
  };
  $("quizDoneDeckBtn").onclick=()=>{openManage(activeDeckId);};

  $("deckGrid").addEventListener("click",async e=>{
    const actionBtn=e.target.closest("[data-action]");
    if(actionBtn){
      e.stopPropagation();
      const {action,id}=actionBtn.dataset,d=getDeck(id);if(!d)return;
      if(action==="editdeck")deckForm(d);
      if(action==="deletedeck"){
        if(confirm(`'${d.name}' 덱과 안의 카드 ${d.cards.length}개를 삭제할까요?`)){
          decks=decks.filter(x=>x.id!==id);
          if(activeDeckId===id){activeDeckId=null;selectedPartId=null;}
          await save();renderHome();toast("덱을 삭제했어요.");
        }
      }
      return;
    }
    const card=e.target.closest("[data-open-deck]");
    if(!card)return;
    openManage(card.dataset.openDeck);
  });

  $("manageCards").addEventListener("click",async e=>{
    const b=e.target.closest("[data-action]");if(!b)return;const d=getDeck(),c=d.cards.find(x=>x.id===b.dataset.id);if(!c)return;
    if(b.dataset.action==="editcard")cardForm(c);
    if(b.dataset.action==="deletecard"&&confirm("이 카드를 삭제할까요?")){d.cards=d.cards.filter(x=>x.id!==c.id);await save();openManage(activeDeckId);renderHome();toast("카드를 삭제했어요.");}
  });
  $("newDeckBtn").onclick=()=>deckForm();
  $("addCardBtn").onclick=()=>cardForm();
  $("addPartBtn").onclick=()=>addPartModal();
  $("innerLearnBtn").onclick=()=>startLearn(activeDeckId);
  $("innerQuizBtn").onclick=()=>startQuiz(activeDeckId);
  $("studyBack").onclick=$("quizBack").onclick=()=>{openManage(activeDeckId);};
  $("manageBack").onclick=()=>{showView("home");renderHome();};

  function backup(){
    const payload={app:"moa-study",version:3,exportedAt:new Date().toISOString(),decks};
    const blob=new Blob([JSON.stringify(payload,null,2)],{type:"application/json"});
    const url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download="moa-study-backup.json";a.click();URL.revokeObjectURL(url);toast("백업 파일을 만들었어요.");
  }
  function backupModal(){
    openModal("백업 / 복원",`
      <div class="panel" style="box-shadow:none;background:#fff5f7;padding:16px"><b>현재 데이터 백업</b><p class="sub" style="margin:7px 0 12px">덱과 파트, 카드, 학습·정답률 기록을 JSON 파일로 저장해요.</p><button type="button" class="btn soft" id="exportData">JSON 백업 다운로드</button></div>
      <div style="height:14px"></div>
      <div class="field"><label for="importFile">백업 파일 복원</label><input id="importFile" type="file" accept="application/json,.json"></div>
      <div class="note">복원하면 현재 덱을 백업 파일의 내용으로 교체합니다. 기존 데이터가 필요하다면 먼저 백업해 주세요.</div>`,
      `<button type="button" class="btn white" id="closeBackup">닫기</button><button type="button" class="btn primary" id="restoreData">백업 복원하기</button>`);
    $("exportData").onclick=backup;$("closeBackup").onclick=closeModal;
    $("restoreData").onclick=async()=>{
      const file=$("importFile").files[0];if(!file){toast("복원할 JSON 파일을 선택해 주세요.");return;}
      try{
        const data=JSON.parse(await file.text());const imported=Array.isArray(data)?data:data.decks;
        if(!Array.isArray(imported))throw new Error("invalid");
        const valid=imported.every(d=>d&&typeof d.name==="string"&&Array.isArray(d.cards));
        if(!valid)throw new Error("invalid");
        if(!confirm("현재 덱을 백업 파일의 데이터로 교체할까요?"))return;
        decks=imported.map(d=>ensureDeckParts({
          ...d,
          id:d.id||uid(),
          lang:d.lang&&LANG_LABELS[d.lang]?d.lang:"en",
          parts:Array.isArray(d.parts)&&d.parts.length?d.parts:[{id:uid(),name:"1파트"}],
          cards:d.cards.map(c=>({...c,id:c.id||uid(),front:String(c.front||""),answer:String(c.answer||""),accepted:Array.isArray(c.accepted)?c.accepted:[],known:!!c.known,attempts:Number(c.attempts||0),correctCount:Number(c.correctCount||0)}))
        }));
        await save();closeModal();renderHome();toast("백업 데이터를 복원했어요.");
      }catch(err){toast("올바른 모아 백업 JSON 파일이 아니에요.");}
    };
  }
  $("backupBtn").onclick=backupModal;

  async function init(){
    bindEraseButtons(document);
    try{db=await openDB();}
    catch(err){console.error(err);toast("브라우저 저장소를 열지 못해 임시 모드로 실행해요.");}
    await load();
  }
  init();
})();
</script>
</body>
</html>
