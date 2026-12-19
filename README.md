<!DOCTYPE html>
<html lang="ru"><head><meta charset="utf-8"><title>Shop Simulator</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, maximum-scale=1, user-scalable=no">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);--bg:#f3f1ec;--fg:#222;--btn:#fff}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1b1c20;--fg:#eee;--btn:#2c2e35}}
:root[data-theme="dark"]{--bg:#1b1c20;--fg:#eee;--btn:#2c2e35}
html,body{margin:0;background:var(--bg);color:var(--fg);font-family:system-ui,Arial,sans-serif}
body{display:flex;flex-direction:column;align-items:center;padding:8px}
h1{margin:6px 0;font-size:22px}
canvas#c{max-width:100%;height:auto;border-radius:8px;background:#87c4e8}
.ctl{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin-top:8px}
button{font-size:16px;padding:9px 13px;border:1px solid #888;border-radius:8px;background:var(--btn);color:var(--fg);touch-action:manipulation;cursor:pointer}
p{font-size:13px;margin:6px;text-align:center;opacity:.8}
#menu{position:fixed;inset:0;background:rgba(0,0,0,.65);display:flex;align-items:center;justify-content:center;z-index:5;padding:12px}
#menu .card{max-height:92vh;overflow:auto;background:var(--bg);border-radius:14px;padding:20px;max-width:420px;width:100%;text-align:center}
#menu h2{margin:0 0 4px;font-size:30px}
.row{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin:8px 0}
.sw{width:32px;height:32px;padding:0;border-radius:6px;border:2px solid #888}
.sw.on,.eb.on,#mt.on,#gt.on{outline:3px solid #3a86ff}
#start{font-size:20px;padding:12px 34px;background:#3a86ff;color:#fff;border-color:#3a86ff;margin-top:10px}
input{font-size:16px;padding:10px;border-radius:8px;border:1px solid #888;width:100%;box-sizing:border-box;margin:5px 0;background:var(--btn);color:var(--fg)}
#how .card{background:var(--bg);border-radius:14px;padding:20px;max-width:360px;width:100%;text-align:center}
#how h3{margin:0 0 8px;font-size:22px}
#how button{margin:4px 2px}
#wrap{position:relative;display:inline-block;max-width:100%;line-height:0}
canvas#c{touch-action:none}
.arr{position:absolute;bottom:14px;width:43px;height:32px;background:rgba(255,255,255,.28);border:1px solid rgba(255,255,255,.55);border-radius:6px;color:rgba(255,255,255,.9);font-size:14px;display:flex;align-items:center;justify-content:center;touch-action:none;user-select:none;-webkit-user-select:none;line-height:1;cursor:pointer}
#how .card{max-width:480px;text-align:left;max-height:88vh;overflow:auto}
#how h4{margin:12px 0 4px;font-size:15px}#how p,#how li{font-size:13px;margin:3px 0}#how ul{margin:4px 0;padding-left:18px}
.arr.edit{outline:2px dashed #fff;background:rgba(255,255,255,.5);cursor:move}
#achm .card,#cred .card,#altm .card,#setm .card,#hwCh .card,#debCh .card,#rivalIntro .card{background:var(--bg);border-radius:14px;padding:18px;max-width:440px;width:100%;max-height:88vh;overflow:auto}
#achm h3,#cred h3,#altm h3,#setm h3,#hwCh h3,#debCh h3,#rivalIntro h3{margin:0 0 6px;text-align:center;font-size:22px}#achm h4{margin:12px 0 4px;font-size:15px}
.ctl button{touch-action:none}
#skinm .card{background:var(--bg);border-radius:14px;padding:18px;max-width:440px;width:100%;max-height:90vh;overflow:auto;text-align:center}
#skinm h3{margin:0 0 6px;font-size:22px}
#skinm canvas#pv2{width:96px;height:96px}
#skinm .cat{font-weight:bold;border-width:2px}
#skinm .cat.on{outline:3px solid #3a86ff;outline-offset:1px}
#faceList{display:grid;grid-template-columns:repeat(auto-fill,minmax(84px,1fr));gap:8px;max-height:42vh;overflow:auto;margin:8px 0;padding:4px}
#faceList .fi{display:flex;flex-direction:column;align-items:center;gap:4px;padding:6px 2px;font-size:11px;line-height:1.15;word-break:break-word}
#faceList .fi canvas{width:56px;height:56px}
#faceList .fi.on{outline:3px solid #3a86ff}
#faceList .fi.lk canvas{opacity:.45}
#shopm .card{background:var(--bg);border-radius:14px;padding:18px;max-width:440px;width:100%;max-height:90vh;overflow:auto;text-align:center}
#shopm h3{margin:0 0 6px;font-size:22px}#shopm h4{margin:14px 0 6px;font-size:15px}
#dayGrid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}
#dayGrid .dc{border:1px solid #888;border-radius:8px;padding:5px 1px;font-size:10px;line-height:1.25;background:var(--btn);min-height:62px;display:flex;flex-direction:column;justify-content:center;gap:3px}
#dayGrid .dc b{font-size:11px}
#dayGrid .dc.cur{outline:3px solid #3a86ff}
#dayGrid .dc.done{background:#12a15040;border-color:#12a150}
#dayGrid .dc.miss{opacity:.45}
#chestRes{min-height:20px;font-size:14px;font-weight:bold;margin:6px 0;display:flex;flex-wrap:wrap;gap:8px;justify-content:center;align-items:flex-start}
#shopm .ofr{display:flex;flex-direction:column;align-items:center;gap:4px;margin:4px 0}
#shopm .ofr canvas{width:72px;height:72px}
#chestRes canvas{width:64px;height:64px;display:block;margin:4px auto}
#csStage{position:relative;height:215px;display:flex;align-items:flex-end;justify-content:center;margin:2px 0 6px}
#csSvg{display:block;overflow:visible}
#csStage.shake #csSvg{animation:csShake .65s ease-in-out}
@keyframes csShake{0%,100%{transform:rotate(0)}15%{transform:translateX(-6px) rotate(-4deg)}30%{transform:translateX(6px) rotate(4deg)}45%{transform:translateX(-5px) rotate(-3deg)}60%{transform:translateX(5px) rotate(3deg)}80%{transform:translateX(-2px) rotate(-1deg)}}
#csLid{transition:transform .45s cubic-bezier(.3,1.5,.5,1);transform-box:fill-box;transform-origin:50% 100%}
#csStage.open #csLid{transform:translateY(-34px) rotate(-7deg)}
#csGlow,#csPile{opacity:0;transition:opacity .4s}
#csStage.open #csGlow,#csStage.open #csPile{opacity:1}
.csCoin{position:absolute;left:50%;bottom:90px;font-size:22px;pointer-events:none;opacity:0;animation:csFly 1.3s ease-out forwards}
@keyframes csFly{0%{transform:translate(-50%,0) scale(.4);opacity:0}15%{opacity:1}50%{transform:translate(calc(-50% + var(--dx)),-100px) scale(1.1);opacity:1}100%{transform:translate(calc(-50% + var(--dx2)),-8px) scale(.9);opacity:0}}
.csSpark{position:absolute;left:50%;bottom:130px;font-size:16px;pointer-events:none;opacity:0;animation:csSp 1.2s ease-out forwards}
@keyframes csSp{0%{transform:translate(-50%,0) scale(.3);opacity:0}20%{opacity:1}100%{transform:translate(calc(-50% + var(--sx)),var(--sy)) scale(1.1);opacity:0}}
.csCard{width:98px;box-sizing:border-box;align-self:stretch;border:3px solid var(--c);border-radius:12px;padding:6px 4px;background:var(--btn);box-shadow:0 0 12px var(--c);font-size:12px;display:flex;flex-direction:column;align-items:center;gap:3px;animation:csCardIn .55s cubic-bezier(.2,1.4,.4,1)}
@keyframes csCardIn{from{transform:scale(.3) rotateY(90deg);opacity:0}to{transform:none;opacity:1}}
.csCard canvas.csIcon{width:64px;height:64px}
.csCard .csIcon{margin:2px 0}
.csTag{font-size:10px;font-weight:bold;color:var(--c);text-transform:uppercase;letter-spacing:.3px}
.csName{font-weight:bold;line-height:1.1}
.csNote{font-size:10px;opacity:.85}
.csCard button{font-size:11px;padding:2px 6px;margin-top:2px}

/* Соревновательный режим: окно настройки и заставка «VS» */
#pvpm, #pvpIntro { display: none; position: fixed; inset: 0; align-items: center; justify-content: center; padding: 12px; }
#pvpm { z-index: 7; background: rgba(0, 0, 0, .7); }
#pvpm .card { background: var(--bg); color: var(--fg); border-radius: 14px; padding: 18px; max-width: 440px; width: 100%; max-height: 90vh; overflow: auto; text-align: center; }
#pvpm h3 { margin: 0 0 6px; font-size: 22px; }
#pvpm .pvp-sub { font-size: 13px; margin: 4px 0 8px; }
#pvpm .pvp-rt { font-size: 16px; margin: 6px 0; }
#pvpm .pvp-hint { font-size: 12px; opacity: .7; margin: 2px 0 6px; }
#pvpm .pvp-sep { border-top: 1px solid #8886; margin-top: 10px; padding-top: 6px; font-size: 12px; opacity: .7; }
#pvpm .pvp-code { flex-wrap: nowrap; }
#pvpm .pvp-code input { text-align: center; letter-spacing: 4px; margin: 0; }
#pvpm .pvp-main { background: #3a86ff; color: #fff; border-color: #3a86ff; font-weight: bold; font-size: 20px; padding: 11px 34px; }
#pvpm .pvp-bot { background: linear-gradient(135deg, #ffeb3b, #ff6d00); color: #222; border-color: #ff6d00; font-weight: bold; }
#pvpm button.on { outline: 3px solid #3a86ff; }
#pvpm button:disabled, #menu button:disabled { opacity: .5; cursor: not-allowed; }
#pvpm .pvp-status { min-height: 18px; margin: 8px 0 2px; font-size: 14px; font-weight: bold; }
#pvpm .pvp-status.err { color: #e63946; }

#pvpIntro { z-index: 8; background: rgba(0, 0, 0, .85); flex-direction: column; color: #fff; text-align: center; }
#pvpIntro .pvp-it { font-size: 18px; opacity: .85; margin-bottom: 14px; }
#pvpIntro .pvp-vs { display: flex; align-items: center; justify-content: center; gap: 22px; }
#pvpIntro .pvp-pl { width: 130px; display: flex; flex-direction: column; align-items: center; animation: pvpIn .6s ease-out both; }
#pvpIntro .pvp-l { --from: -60px; }
#pvpIntro .pvp-rr { --from: 60px; }
#pvpIntro canvas { width: 96px; height: 96px; image-rendering: pixelated; }
#pvpIntro .pvp-n { font-size: 18px; font-weight: bold; margin-top: 8px; max-width: 130px; overflow-wrap: anywhere; }
#pvpIntro .pvp-r { font-size: 14px; color: #ffd23f; margin-top: 4px; }
#pvpIntro .pvp-x { font-size: 34px; font-weight: bold; color: #ff6d00; }
#pvpIntro .pvp-goal { margin-top: 18px; font-size: 14px; opacity: .9; }
#pvpIntro .pvp-note { margin-top: 6px; font-size: 13px; opacity: .75; }
#pvpIntro .pvp-count { margin-top: 14px; font-size: 56px; font-weight: bold; }
@keyframes pvpIn { from { opacity: 0; transform: translateX(var(--from)); } to { opacity: 1; transform: none; } }
</style>
</head><body>
<h1>Shop Simulator</h1>
<div id="wrap"><canvas id="c" width="900" height="420"></canvas><div class="arr" id="tl" style="left:10px">◀</div><div class="arr" id="tr" style="left:61px">▶</div><div class="arr" id="tj" style="display:none">⤒</div></div>
<button id="rv" style="display:none;font-size:20px;padding:12px 30px;background:#52b788;color:#fff;border-color:#52b788;margin-top:8px">✨ Возродиться — $500</button><button id="rs" style="display:none;font-size:18px;padding:10px 24px;margin-top:8px;margin-left:6px">🔄 Ресет (R)</button>
<div class="ctl">

<button data-k="1">🍎1</button><button data-k="2">🥕2</button><button data-k="3">🥛3</button><button data-k="4">🧀4</button><button data-k="5">🗡5</button><button data-k="6">📢6</button><button data-k="7">👟7</button><button data-k="8">⭐8</button><button data-k="9">🏁9</button><button id="be">E</button><button id="bf" style="display:none">🤢 F</button><button id="bx">✖ Отказать</button><button id="bm">☰ Меню</button>
</div>
<p>← → / A D — ходить, ↑ / W / Пробел — прыжок. 1–5 — купить (🍎 🥕 🥛 🧀 🗡; в правом магазине дешевле), 6 — реклама, 7 — скорость, 8 — +0.5 звезды, 9 — закончить игру (нужно 5 звёзд и $10000); 6–9 только в правом магазине. Левый магазин: E — продать, Q — отказать (3 отказа = −0.5★). Кликер (розовая комната за казино): прыгай и бей блок снизу, 10 ударов = $1. Дом магии (за кликером): E — случайное зелье за $100, 1 — выбрать эффект за $1000. Казино: 1/2/3 — ставка +10/+100/+1000, 6 — +1, 4 — всё, 5 — сброс, E — крутить. Проигрыш: 0 звёзд.</p>
<div id="menu"><div style="position:absolute;right:12px;bottom:8px;color:#fff;opacity:.85;font-size:13px">Версия 1.2</div><div class="card">
<h2>Shop Simulator</h2>
<canvas id="pv" width="96" height="96"></canvas>
<div class="row"><button id="colBtn" style="font-weight:bold">🎨 Цвета</button><button id="faceBtn" style="font-weight:bold">😀 Лица</button></div>
<button id="start">▶ Обычная игра</button>
<div id="nrec" style="font-size:13px;opacity:.85;margin-top:4px"></div>
<div class="row"><button id="nm" style="display:none">↻ Обычная игра</button></div>
<div class="row"><button id="pvpBtn" style="font-weight:bold">⚔ Соревновательный режим</button></div>
<div style="border-top:1px solid #8886;margin-top:10px;padding-top:6px;font-size:12px;opacity:.7">Режимы</div>
<div class="row"><button id="altBtn" style="font-weight:bold">🎭 Альтернативные режимы</button></div>
<div style="border-top:1px solid #8886;margin-top:10px;padding-top:6px;font-size:12px;opacity:.7">Магазин</div>
<div class="row"><button id="shopBtn" style="font-weight:bold">🛒 Магазин</button></div>
<div style="border-top:1px solid #8886;margin-top:10px;padding-top:6px;font-size:12px;opacity:.7">Справка и сервис</div>
<div class="row"><button id="achBtn">🏆 Достижения</button></div>
<div class="row"><button id="setBtn">⚙ Настройки</button></div>
<div class="row"><button id="howBtn">📖 Как играть</button></div>
<div style="border-top:1px solid #8886;margin-top:10px;padding-top:6px;font-size:12px;opacity:.7">О проекте</div>
<div class="row"><button id="credBtn">👥 Над игрой работали</button></div>
<div class="row"><a id="tgLink" href="https://t.me/Shop_Simulator" target="_blank" rel="noopener noreferrer" style="display:inline-block;font-size:16px;padding:9px 13px;border:1px solid #888;border-radius:8px;background:var(--btn);color:var(--fg);text-decoration:none;cursor:pointer">✈ Телеграм канал</a></div>
<div style="border-top:1px solid #8886;margin-top:10px;padding-top:6px;font-size:12px;opacity:.7">Коды</div>
<div class="row"><input id="codeIn" type="text" placeholder="Введи код" autocomplete="off" autocapitalize="off" spellcheck="false" style="max-width:220px"><button id="codeBtn">OK</button></div>
<div id="codeMsg" style="min-height:18px;font-size:13px;font-weight:bold"></div>
<div class="row"><button id="cheatBtn" style="display:none">🛠 Чит меню</button></div>
</div></div>
<div id="shopm" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card">
<h3>🛒 Магазин</h3>
<div id="shopCoins" style="font-weight:bold;font-size:18px"></div>
<h4>📅 Ежедневные награды</h4>
<div id="shopStreak" style="font-size:14px;font-weight:bold;margin-bottom:6px"></div>
<div id="dayGrid"></div>
<div class="row"><button id="dailyBtn" style="font-weight:bold"></button></div>
<h4>📦 Сундук</h4>
<div id="chestInfo" style="font-size:12px;opacity:.8"></div>
<div id="csStage"><svg id="csSvg" viewBox="0 0 160 130" width="170" height="138" aria-hidden="true">
<defs><radialGradient id="csG" cx="50%" cy="50%" r="50%"><stop offset="0" stop-color="#fff6b0"/><stop offset="1" stop-color="#ffd23f" stop-opacity="0"/></radialGradient></defs>
<ellipse cx="80" cy="122" rx="64" ry="7" fill="rgba(0,0,0,.25)"/>
<ellipse id="csGlow" cx="80" cy="58" rx="62" ry="30" fill="url(#csG)"/>
<g id="csBody" stroke-linejoin="round">
<rect x="24" y="62" width="112" height="56" rx="5" fill="#a8692a" stroke="#222" stroke-width="3"/>
<path d="M26 82H134M26 100H134" stroke="#7d4b19" stroke-width="2"/>
<rect x="25.5" y="63.5" width="109" height="9" fill="#2b1a08"/>
<ellipse id="csPile" cx="80" cy="67" rx="50" ry="6" fill="#ffd23f" stroke="#b8860b" stroke-width="1.5"/>
<rect x="36" y="72" width="12" height="46" fill="#d4a91f" stroke="#7a5a00" stroke-width="2"/>
<rect x="112" y="72" width="12" height="46" fill="#d4a91f" stroke="#7a5a00" stroke-width="2"/>
<rect x="68" y="70" width="24" height="22" rx="3" fill="#e8b923" stroke="#7a5a00" stroke-width="2.5"/>
<circle cx="80" cy="79" r="3" fill="#222"/><rect x="78.7" y="79" width="2.6" height="8" fill="#222"/>
</g>
<g id="csLid" stroke-linejoin="round">
<path d="M24 62V46Q24 20 80 20Q136 20 136 46V62Z" fill="#b97530" stroke="#222" stroke-width="3"/>
<path d="M32 42Q80 28 128 42" stroke="#d99a55" stroke-width="2" fill="none" opacity=".7"/>
<rect x="36" y="29" width="12" height="33" fill="#d4a91f" stroke="#7a5a00" stroke-width="2"/>
<rect x="112" y="29" width="12" height="33" fill="#d4a91f" stroke="#7a5a00" stroke-width="2"/>
<rect x="73" y="52" width="14" height="14" rx="2" fill="#e8b923" stroke="#7a5a00" stroke-width="2"/>
</g></svg><div id="csFx" style="position:absolute;inset:0;pointer-events:none"></div></div>
<div class="row"><button id="chestBtn" style="font-weight:bold"></button><button id="freeBtn" style="font-weight:bold"></button></div>
<div class="row"><button id="csSkip" style="display:none">⏭ Пропустить анимацию</button></div>
<div id="chestRes"></div>
<h4>💎 Лицо в магазине</h4>
<div id="offerBox"></div>
<div id="offerNote" style="font-size:13px;font-weight:bold;min-height:16px"></div>
<div id="offerTimer" style="font-size:12px;opacity:.8"></div>
<div class="row"><button id="shopX">← Назад</button></div>
</div></div>
<div id="skinm" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card">
<h3 id="skinT"></h3>
<canvas id="pv2" width="96" height="96"></canvas>
<div id="colPane">
<div><b>Цвет</b></div><div class="row" id="cols"></div>
<div class="row"><button id="gt"></button></div><div class="row" id="cols2"></div>
</div>
<div id="facePane">
<div class="row" id="cats"></div>
<div class="row" id="subcats"></div>
<div id="faceList"></div>
<div class="row"><button id="mt"></button></div>
</div>
<div id="lock" style="color:#e63946;min-height:18px;font-size:13px;font-weight:bold"></div>
<div class="row"><button id="skinX">← Назад</button></div>
</div></div>
<div id="how" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card">
<h3 style="text-align:center">📖 Как играть</h3>
<div id="howBody"><h4>🎯 Цель</h4><p>Зарабатывай деньги, доведи магазин до <b>5 звёзд</b>, накопи <b>$10000</b> и нажми <b>9</b> в правом магазине («Закончить игру»). Эти $10000 при этом списываются.</p>
<h4>🎮 Управление</h4><ul>
<li><b>Компьютер:</b> ← → или A D — ходить, ↑ / W / Пробел — прыжок.</li>
<li><b>Телефон:</b> белые стрелки ◀ ▶ на экране — ходить, нажатие на любое другое место экрана — прыжок. Во время ходьбы можно нажимать другие кнопки — игрок не остановится. Размер, прозрачность и положение кнопок, отдельную кнопку прыжка, всплывающие окна у магазинов, и старую графику можно менять в меню «⚙ Настройки».</li>
<li><b>E</b> — действие (продать, крутить барабан, сварить зелье), <b>Q</b> — отказать покупателю, <b>1–9</b> — покупки и выбор, <b>Esc</b> — меню, <b>R</b> — начать заново после проигрыша, <b>V</b> — возродиться (только в Детском режиме). Все эти действия есть и в виде кнопок под экраном.</li></ul>
<h4>🛒 Как зарабатывать</h4><ul>
<li><b>Правый магазин «Покупка»:</b> клавиши 1–5 покупают яблоко, морковку, молоко, сыр и меч. Вне магазина товары можно купить дороже (кроме Hard Mode).</li>
<li><b>Левый магазин «Продажа»:</b> когда приходит покупатель, смотри его заказ над магазином. Зайди внутрь и нажми <b>E</b>, чтобы продать. Покупатели приходят, только если у тебя есть товар.</li>
<li>Если покупатель ушёл, не дождавшись, магазин теряет 0,5 звезды. Три отказа (<b>Q</b>) тоже отнимают 0,5 звезды. Остались 0 звёзд — игра проиграна.</li>
<li>Чем больше звёзд, тем больше чаевых. Звёзды можно купить в правом магазине (<b>8</b>).</li></ul>
<h4>🏪 Правый магазин</h4><ul><li><b>6</b> — реклама: покупатели приходят чаще. <b>7</b> — скорость игрока. <b>8</b> — +0,5 звезды. <b>9</b> — закончить игру (нужны 5★ и $10000).</li></ul>
<h4>🎰 Казино (за правым магазином)</h4><ul><li>1 / 2 / 3 — ставка +$10 / +$100 / +$1000, 6 — +$1, 4 — вся сумма, 5 — сброс, <b>E</b> — крутить. Выпадет X-2 (теряешь ставку) или X2 (получаешь ставку). Ставка не больше баланса.</li></ul>
<h4>🟪 Кликер</h4><ul><li>Прыгай и бей блок снизу: за каждые 10 ударов дают $1.</li></ul>
<h4>🧙 Дом магии</h4><ul><li><b>E</b> — случайное зелье за $100, <b>1</b> — выбрать любой эффект за $1000. Эффекты действуют 1 минуту: увеличение, уменьшение, скорость, прибыль, анти-прибыль, удача (шансы на хорошее ×2) и неудача (шансы на плохое ×2). Зелье смерти сразу заканчивает игру!</li></ul>
<h4>💀 Проигрыш</h4><ul><li>Возродиться можно только в Детском режиме (бесплатно): <b>V</b> или кнопка под экраном. В остальных режимах после проигрыша нажми <b>R</b>, чтобы начать заново.</li></ul>
<h4>🔥 Hard Mode</h4><ul><li>25 минут на прохождение, покупатели ждут 1 секунду, цены выше, возрождения нет. Подробности — в «🎭 Альтернативные режимы». Награда — лицо Демона.</li></ul>
<h4>🎃 Хеллоуинский режим</h4><ul><li>Вместо денег конфеты, каждую минуту — случайный эффект зелья. Перед стартом выбираешь: без зелья смерти или с ним. Подробности — в «🎭 Альтернативные режимы».</li></ul>
<h4>🧒 Детский режим</h4><ul><li>Всё стоит 1 деньгу, клиенты ждут вечно, в казино только выигрыш. Подробности — в «🎭 Альтернативные режимы».</li></ul>
<h4>🌀 Режим с дебафами</h4><ul><li>Перед стартом выбираешь: 3 случайных дебафа каждую минуту или 10 случайных дебафов на всю игру. Нарушишь хоть один — проигрыш без возрождения. Подробности — в «🎭 Альтернативные режимы».</li></ul>
<h4>🏪 Уничтожь конкурентов</h4><ul><li>Рейтинг магазина вместо звёзд: доведи его от 500 до 0 (портя товар, отказывая клиентам или взорвав магазин за $20000). Подробности — в «🎭 Альтернативные режимы».</li></ul>
<h4>⚔ Соревновательный режим</h4><ul><li>Задай никнейм и жми «Играть»: игра найдёт другого игрока. Или введи одинаковый код из 5 цифр — вы попадёте в свою комнату. Кто первым купит «Конец игры», тот победил: <b>+5</b> к рейтингу, проигравший получает <b>−5</b> (старт 500, ниже 0 не бывает). Рейтинг хранится на этом устройстве. Если изменение рейтинга выключено у обоих игроков, рейтинг не меняется. Против бота Shopy рейтинг не меняется.</li></ul>
<h4>🎭 Лица</h4><ul><li>Часть лиц открывается за достижения (кнопка «🏆 Достижения» в меню). Выбранный скин и достижения сохраняются в этом браузере. Градиент открывается за достижение «Спасибо за поддержку» (нужно нажать «✈ Телеграм канал»), а альтернативные режимы — после прохождения обычного режима.</li></ul>
</div>
<div style="text-align:center;margin-top:10px"><button id="howX">Закрыть</button></div>
</div></div>
<div id="altm" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card">
<h3>🎭 Альтернативные режимы</h3><div style="text-align:center;font-size:13px;opacity:.8">Выбери режим — начнётся новая игра</div>
<div class="row"><button id="hm" style="background:#d62828;color:#fff;border-color:#d62828;font-weight:bold">🔥 Hard Mode</button><button id="hi" title="Что меняется в Hard Mode">ℹ</button></div>
<div id="hinfo" style="display:none;text-align:left;font-size:13px"><b>🔥 Hard Mode — что меняется:</b><div id="hrec" style="margin:4px 0;font-weight:bold"></div><ul id="hinfoL" style="margin:6px 0;padding-left:18px">
<li>Новая игра, на прохождение только <b>25 минут</b> (время вышло — проигрыш).</li>
<li>Цены в магазине как «с доставкой» ($8 / $55 / $110 / $550 / $1100 за меч), а доставки нет — товары только в правом магазине.</li>
<li>Покупатели ждут всего <b>1 секунду</b>. Чаевых нет.</li>
<li>Скорость стоит в 2 раза дороже. Реклама, звёзды и завершение режима ($10000 и 5 звёзд) — как в обычном режиме.</li>
<li><b>Один</b> отказ клиенту или один необслуженный клиент — все звёзды пропадают, игра окончена.</li>
<li>Казино: шанс проиграть в 2 раза больше (X-2 — 2/3, X2 — 1/3).</li>
<li>Кликер: $1 за 50 ударов вместо 10.</li>
<li>Дом магии: случайное зелье стоит $1000, выбрать зелье нельзя. Шанс смерти ×3, уменьшения и анти-прибыли ×2.</li>
<li>Возродиться нельзя — после смерти всё сначала.</li>
<li>Награда: лицо <b style="color:#ff2a2a">Демона</b>.</li></ul></div>
<div class="row"><button id="hwBtn" style="background:#7b2fd0;color:#fff;border-color:#7b2fd0;font-weight:bold">🎃 Хеллоуинский режим</button><button id="hwInfoBtn" title="Что меняется в Хеллоуинском режиме">ℹ</button></div>
<div id="hwInfo" style="display:none;text-align:left;font-size:13px"><b style="color:#b46bff">🎃 Хеллоуинский режим — что меняется:</b><div id="wrec" style="margin:4px 0;font-weight:bold"></div><ul id="hwInfoL" style="margin:6px 0;padding-left:18px">
<li>Вместо денег — <b>конфеты 🍬</b>. Цены и цель те же, что в обычном режиме.</li>
<li>Перед стартом выбираешь: <b>без зелья смерти</b> или <b>с зельем смерти</b> (оно может выпасть случайно).</li>
<li>Каждую минуту ты получаешь <b>случайный эффект зелья</b> (зелье смерти — только если выбран вариант «с зельем смерти»).</li>
<li>В доме магии можно ускорять получение эффектов: ур.1 — 30 с, ур.2 — 15 с, ур.3 — 10 с, ур.4 — 5 с, ур.5 — 1 с (клавиша 2).</li>
<li>Случайное зелье купить нельзя — только выбрать определённое за 100 конфет (клавиша 1).</li>
<li>Награды: достижения «Хеллоуинский режим» (лицо Волшебник) и «Настоящая ведьма» — пройти с зельем смерти (лицо Ведьма).</li></ul></div>
<div class="row"><button id="kidBtn" style="background:#4fc3f7;color:#00334d;border-color:#4fc3f7;font-weight:bold">🧒 Детский режим</button><button id="kidInfoBtn" title="Что меняется в Детском режиме">ℹ</button></div>
<div id="kidInfo" style="display:none;text-align:left;font-size:13px"><b style="color:#2a9fd8">🧒 Детский режим — что меняется:</b><div id="krec" style="margin:4px 0;font-weight:bold"></div><ul id="kidInfoL" style="margin:6px 0;padding-left:18px">
<li>Сразу есть все <b>5 звёзд</b>, скорость и реклама на максимальном уровне.</li>
<li>Всё, кроме завершения режима, стоит <b>1 деньгу</b>. Завершение — как в обычном режиме ($10000 и 5 звёзд).</li>
<li>Клиенты ждут вечно, отказывать можно сколько угодно — звёзды не снимаются.</li>
<li>Казино: можно только выиграть. Кликер: $1 за 1 удар.</li>
<li>Дом магии: случайные зелья только хорошие.</li>
<li>Возрождение после смерти бесплатное.</li>
<li>Награды: достижения «Детский режим» (лицо Младенец) и «Даже тут ты умер» (лицо Грустный).</li></ul></div>
<div class="row"><button id="debBtn" style="background:#0d9488;color:#fff;border-color:#0d9488;font-weight:bold">🌀 Режим с дебафами</button><button id="debInfoBtn" title="Что меняется в режиме с дебафами">ℹ</button></div>
<div id="debInfo" style="display:none;text-align:left;font-size:13px"><b style="color:#14b8a6">🌀 Режим с дебафами — что меняется:</b><div id="drec" style="margin:4px 0;font-weight:bold"></div><div id="erec" style="margin:4px 0;font-weight:bold"></div><ul id="debInfoL" style="margin:6px 0;padding-left:18px">
<li>Перед стартом выбираешь: <b>3 случайных дебафа каждую минуту</b> (с самого начала игры) или <b>10 случайных дебафов на всю игру</b>.</li>
<li>Дебафы в наборе не повторяются. Нарушил хотя бы один — <b>игра проиграна</b>, возрождения нет.</li>
<li>Дебаф «❓ Неизвестный» скрывает своё правило: это может быть любой другой дебаф. Когда он закончится (или игра закончится), ты узнаешь, какой именно.</li>
<li>Казино, кликер и дом магии тоже считаются магазинами (для дебафа «Боязнь магазинов»).</li>
<li>Цель и цены как в обычном режиме.</li>
<li>Награды: «Режим с дебафами с разнообразием» (3 в минуту, лицо Слеер) и «Режим с дебафами в 10'ти кратном размере» (10 на всю игру, лицо Череп).</li></ul>
<b>Все дебафы:</b><ol id="debAll" style="margin:4px 0;padding-left:22px;font-size:12px"></ol></div>
<div class="row"><button id="rivalBtn" style="background:#b45309;color:#fff;border-color:#b45309;font-weight:bold">🏪 Уничтожь конкурентов</button><button id="rivalInfoBtn" title="Что меняется в режиме «Уничтожь конкурентов»">ℹ</button></div>
<div id="rivalInfo" style="display:none;text-align:left;font-size:13px"><b style="color:#d97706">🏪 Уничтожь конкурентов — что меняется:</b><div id="rrec" style="margin:4px 0;font-weight:bold"></div><ul id="rivalInfoL" style="margin:6px 0;padding-left:18px">
<li>По сюжету владелец соседнего магазина (для тебя он конкурент) уезжает и просит тебя поработать в его магазине. А ты решил его обанкротить!</li>
<li>Вместо звёзд — <b>рейтинг магазина</b> (0–1000), старт — 500. Рейтинг <b>0</b> — ты выиграл, <b>1000</b> — проиграл.</li>
<li>Рейтинг сам растёт на <b>1 каждую секунду</b>, а обычные продажи его не меняют.</li>
<li>В правом магазине клавиша <b>8</b> включает режим порчи: клавишами 1–5 можно испортить купленный товар за 25% его цены. Испорченный товар продаётся клавишей <b>F</b> за 50% цены, но рейтинг падает (яблоко −1, морковка −5, молоко −10, сыр −25, меч −50).</li>
<li>Отказ клиенту — рейтинг −1, необслуженный клиент — рейтинг −25.</li>
<li>За $20000 можно купить <b>бомбу</b> (клавиша 9 в правом магазине) и взорвать магазин — режим пройден.</li>
<li>Звёзды и обычное завершение режима недоступны. Возрождения нет.</li>
<li>Награды: пять достижений за разные способы закончить режим (кнопка «🏆 Достижения»).</li></ul></div>
<div style="text-align:center;margin-top:8px"><button id="altX">Закрыть</button></div>
</div></div>
<div id="hwCh" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card" style="text-align:center"><h3>🎃 Хеллоуинский режим</h3><div style="font-size:13px;opacity:.8">Выбери вариант:</div>
<div class="row"><button id="hwNo" style="background:#7b2fd0;color:#fff;border-color:#7b2fd0;font-weight:bold">Без зелья смерти</button></div>
<div class="row"><button id="hwYes" style="background:#3a1a66;color:#fff;border-color:#3a1a66;font-weight:bold">С зельем смерти ☠</button></div>
<button id="hwChX">Назад</button></div></div>
<div id="debCh" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card" style="text-align:center"><h3>🌀 Режим с дебафами</h3><div style="font-size:13px;opacity:.8">Выбери вариант:</div>
<div class="row"><button id="debBtn1" style="background:#0d9488;color:#fff;border-color:#0d9488;font-weight:bold">🕐 3 случайных дебафа каждую минуту</button></div>
<div class="row"><button id="debBtn2" style="background:#0f766e;color:#fff;border-color:#0f766e;font-weight:bold">🔟 10 случайных дебафов на всю игру</button></div>
<button id="debChX">Назад</button></div></div>
<div id="setm" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card" style="text-align:center"><h3>⚙ Настройки</h3>
<div class="row"><button id="ctlBtn">🎮 Изменить движение</button></div>
<div class="row"><button id="popBtn"></button></div>
<div class="row"><button id="nickBtn"></button></div>
<div class="row"><button id="animBtn"></button></div>
<div class="row"><button id="setG"></button></div>
<button id="setX">Закрыть</button></div></div>
<div id="rivalIntro" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card" style="text-align:center"><h3>🏪 Уничтожь конкурентов</h3>
<p style="text-align:left;font-size:14px">Владелец магазина напротив — твой главный конкурент — уезжает по делам и просит тебя присмотреть за его магазином, пока его нет.</p>
<p style="text-align:left;font-size:14px">Он доверяет тебе, а зря: ты решил воспользоваться шансом и <b>обанкротить</b> его бизнес. Рейтинг магазина сейчас <b>500</b> из 1000. Доведи его до <b>0</b> — и конкурент разорён. Но если рейтинг дойдёт до <b>1000</b>, ты слишком хорошо работал, и магазин процветает.</p>
<div class="row"><button id="rivalGo" style="background:#b45309;color:#fff;border-color:#b45309;font-weight:bold;font-size:18px;padding:10px 24px">Приступить к работе</button></div>
<button id="rivalX">Назад</button></div></div>
<div id="achBar" style="display:none;position:fixed;top:calc(env(safe-area-inset-top,0px) + 8px);left:50%;transform:translateX(-50%) translateY(-20px);opacity:0;transition:opacity .35s,transform .35s;z-index:9;background:rgba(0,0,0,.9);color:#fff;padding:8px 14px;border-radius:12px;gap:10px;align-items:center;max-width:94vw;box-shadow:0 2px 12px rgba(0,0,0,.5);pointer-events:none"></div>
<div id="achm" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card">
<h3>🏆 Достижения</h3><div id="achCnt" style="text-align:center;font-size:13px;opacity:.8"></div>
<div id="achList"></div>
<div style="text-align:center;margin-top:10px"><button id="achX">Закрыть</button></div>
</div></div>
<div id="cred" style="display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px"><div class="card" style="text-align:center">
<h3>👥 Над игрой работали</h3>
<p style="font-size:16px;margin:12px 0"><b>Создатель:</b> KpunepTV55555</p>
<p style="font-size:16px;margin:12px 0"><b>Бета-тестеры:</b> 22GD, TonVon</p>
<p style="font-size:16px;margin:12px 0"><b>Помогали с лицами:</b> 22GD (22GD), kofoch (Слеер)</p>
<button id="credX">Закрыть</button>
</div></div>
<div id="ctlBar" style="display:none;position:fixed;top:8px;left:50%;transform:translateX(-50%);z-index:8;background:rgba(0,0,0,.85);color:#fff;padding:8px 12px;border-radius:12px;font-size:13px;align-items:center;gap:8px;flex-wrap:wrap;justify-content:center;max-width:96vw">
<label style="display:flex;align-items:center;gap:6px"><span>Размер ◀ ▶</span><input id="ctlR" type="range" min="0.5" max="3" step="0.1" value="1" style="width:100px;margin:0"><b id="ctlLab" style="min-width:34px;text-align:right">×1.0</b></label><label style="display:flex;align-items:center;gap:6px"><span>Прозрачность ◀ ▶</span><input id="ctlT" type="range" min="0" max="100" step="5" value="0" style="width:100px;margin:0"><b id="ctlTL" style="min-width:34px;text-align:right">0%</b></label><label style="display:flex;align-items:center;gap:6px"><span>Размер прыжка</span><input id="ctlRJ" type="range" min="0.5" max="3" step="0.1" value="1" style="width:100px;margin:0"><b id="ctlLabJ" style="min-width:34px;text-align:right">×1.0</b></label><label style="display:flex;align-items:center;gap:6px"><span>Прозрачность прыжка</span><input id="ctlTJ" type="range" min="0" max="100" step="5" value="0" style="width:100px;margin:0"><b id="ctlTLJ" style="min-width:34px;text-align:right">0%</b></label>
<button id="ctlJ">Прыжок: весь экран</button><button id="ctlReset">↺ По умолчанию</button><button id="ctlOk" style="background:#3a86ff;color:#fff;border-color:#3a86ff">✔ Готово</button>
<div style="width:100%;text-align:center;opacity:.8">Перетащи кнопки в нужное место</div></div>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
/*
 * Секретные коды и чит-меню.
 *
 * В исходнике нет самих кодов: хранятся только соль и «хэш от хэша». Код проходит
 * 20 000 раундов SHA-256 (медленный перебор), результат проверяется по второму хэшу.
 * Токен чит-меню (результат раундов) сохраняется на устройстве; подделать его, не зная
 * кода, нельзя: в исходнике лежит только хэш токена.
 *
 * Важно: браузерную игру нельзя защитить полностью. Кто умеет открыть консоль, может
 * вызвать grant(...) напрямую. Эти коды прячут секреты от случайного чтения исходника.
 */
(function () {
  'use strict';

  const SALT = 'shopsim-code-v1';
  const ROUNDS = 20000;
  const CODES = {
    hacker: '3d22bb649ee635fba803f09b929cb49fef223d48079ab73549aac297997d52ec',
    cheat: 'bd967b8742889ffd842373410c4d399cc5259d62bfc52e366309bb52803db849'
  };
  const KEY_TOKEN = 'shopck', KEY_FACES = 'shopcf', KEY_TRANSPORT = 'shoptransport', KEY_BADGE = 'shopbadge';
  // Публичный ключ Ed25519 для проверки золотой галочки (приватный выводится только из чит-кода).
  const BADGE_PUB = '2c9e44445fa37a2d0a57b25388b3dc8be1b3cbda39a38fe36ef1b0bc79c75df7';

  /*SHA-BEGIN*/
  const K = [0x428a2f98, 0x71374491, 0xb5c0fbcf, 0xe9b5dba5, 0x3956c25b, 0x59f111f1, 0x923f82a4, 0xab1c5ed5, 0xd807aa98, 0x12835b01, 0x243185be, 0x550c7dc3, 0x72be5d74, 0x80deb1fe, 0x9bdc06a7, 0xc19bf174, 0xe49b69c1, 0xefbe4786, 0x0fc19dc6, 0x240ca1cc, 0x2de92c6f, 0x4a7484aa, 0x5cb0a9dc, 0x76f988da, 0x983e5152, 0xa831c66d, 0xb00327c8, 0xbf597fc7, 0xc6e00bf3, 0xd5a79147, 0x06ca6351, 0x14292967, 0x27b70a85, 0x2e1b2138, 0x4d2c6dfc, 0x53380d13, 0x650a7354, 0x766a0abb, 0x81c2c92e, 0x92722c85, 0xa2bfe8a1, 0xa81a664b, 0xc24b8b70, 0xc76c51a3, 0xd192e819, 0xd6990624, 0xf40e3585, 0x106aa070, 0x19a4c116, 0x1e376c08, 0x2748774c, 0x34b0bcb5, 0x391c0cb3, 0x4ed8aa4a, 0x5b9cca4f, 0x682e6ff3, 0x748f82ee, 0x78a5636f, 0x84c87814, 0x8cc70208, 0x90befffa, 0xa4506ceb, 0xbef9a3f7, 0xc67178f2];
  const ror = (x, n) => (x >>> n) | (x << (32 - n));
  const W = new Uint32Array(64);
  /** SHA-256: Uint8Array -> Uint8Array(32). */
  function sha256(msg) {
    const l = msg.length, n = ((l + 9 + 63) >> 6) << 6;
    const b = new Uint8Array(n);
    b.set(msg); b[l] = 0x80;
    const dv = new DataView(b.buffer);
    dv.setUint32(n - 8, Math.floor(l * 8 / 0x100000000));
    dv.setUint32(n - 4, (l * 8) >>> 0);
    let h0 = 0x6a09e667, h1 = 0xbb67ae85, h2 = 0x3c6ef372, h3 = 0xa54ff53a, h4 = 0x510e527f, h5 = 0x9b05688c, h6 = 0x1f83d9ab, h7 = 0x5be0cd19;
    for (let o = 0; o < n; o += 64) {
      for (let i = 0; i < 16; i++) W[i] = dv.getUint32(o + i * 4);
      for (let i = 16; i < 64; i++) {
        const s0 = ror(W[i - 15], 7) ^ ror(W[i - 15], 18) ^ (W[i - 15] >>> 3);
        const s1 = ror(W[i - 2], 17) ^ ror(W[i - 2], 19) ^ (W[i - 2] >>> 10);
        W[i] = (W[i - 16] + s0 + W[i - 7] + s1) | 0;
      }
      let a = h0, bb = h1, c = h2, d = h3, e = h4, f = h5, g = h6, h = h7;
      for (let i = 0; i < 64; i++) {
        const S1 = ror(e, 6) ^ ror(e, 11) ^ ror(e, 25), ch = (e & f) ^ (~e & g);
        const t1 = (h + S1 + ch + K[i] + W[i]) | 0;
        const S0 = ror(a, 2) ^ ror(a, 13) ^ ror(a, 22), mj = (a & bb) ^ (a & c) ^ (bb & c);
        const t2 = (S0 + mj) | 0;
        h = g; g = f; f = e; e = (d + t1) | 0; d = c; c = bb; bb = a; a = (t1 + t2) | 0;
      }
      h0 = (h0 + a) | 0; h1 = (h1 + bb) | 0; h2 = (h2 + c) | 0; h3 = (h3 + d) | 0;
      h4 = (h4 + e) | 0; h5 = (h5 + f) | 0; h6 = (h6 + g) | 0; h7 = (h7 + h) | 0;
    }
    const out = new Uint8Array(32), ov = new DataView(out.buffer);
    [h0, h1, h2, h3, h4, h5, h6, h7].forEach((v, i) => ov.setUint32(i * 4, v));
    return out;
  }
  const hex = u8 => Array.from(u8, x => x.toString(16).padStart(2, '0')).join('');
  const utf8 = s => new TextEncoder().encode(s);
  /** Медленное производное от кода (токен). */
  function derive(code) {
    const key = utf8(SALT + code);
    let h = new Uint8Array(0);
    for (let i = 0; i < ROUNDS; i++) {
      const m = new Uint8Array(h.length + key.length);
      m.set(h); m.set(key, h.length);
      h = sha256(m);
    }
    return hex(h);
  }
  const check = token => hex(sha256(utf8(token)));
  /*SHA-END*/

  const $ = id => document.getElementById(id);
  const store = {
    get(k) { try { return localStorage.getItem(k); } catch (e) { return null; } },
    set(k, v) { try { localStorage.setItem(k, v); } catch (e) { /* ignore */ } },
    del(k) { try { localStorage.removeItem(k); } catch (e) { /* ignore */ } }
  };

  /* ---------- состояние чит-меню ---------- */
  let unlocked = check(store.get(KEY_TOKEN) || '') === CODES.cheat;
  const faces = new Set((() => { try { return JSON.parse(store.get(KEY_FACES)) || []; } catch (e) { return []; } })());

  /* ---------- золотая галочка ---------- */
  const unhex = s => Uint8Array.from(s.match(/../g) || [], h => parseInt(h, 16));
  const PKCS8 = unhex('302e020100300506032b657004220420');
  const ED = { name: 'Ed25519' };
  /** Подпись сообщения ключом чит-кода (Ed25519). Без разблокированного чит-меню отклоняется. */
  async function signBadge(m) {
    if (!unlocked) throw new Error('locked');
    const seed = unhex(store.get(KEY_TOKEN));
    const pk = new Uint8Array(PKCS8.length + seed.length);
    pk.set(PKCS8); pk.set(seed, PKCS8.length);
    const key = await crypto.subtle.importKey('pkcs8', pk, ED, false, ['sign']);
    return hex(new Uint8Array(await crypto.subtle.sign(ED, key, utf8(m))));
  }
  async function verifyBadge(m, sig) {
    try {
      if (typeof sig !== 'string' || !/^[0-9a-f]{128}$/.test(sig)) return false;
      const key = await crypto.subtle.importKey('raw', unhex(BADGE_PUB), ED, false, ['verify']);
      return await crypto.subtle.verify(ED, key, unhex(sig), utf8(m));
    } catch (e) { return false; }
  }
  /** Спрайт золотой галочки (рисуется кодом, а не текстом/эмодзи): печать с блеском и белой галочкой. */
  function drawBadge(g, cx, cy, r) {
    g.save();
    const gr = g.createLinearGradient(cx - r, cy - r, cx + r, cy + r);
    gr.addColorStop(0, '#fff3a6'); gr.addColorStop(0.5, '#ffc400'); gr.addColorStop(1, '#c98200');
    g.beginPath();
    for (let i = 0; i < 24; i++) {
      const a = i * Math.PI / 12, rr = i % 2 ? r * 0.86 : r;
      g[i ? 'lineTo' : 'moveTo'](cx + Math.cos(a) * rr, cy + Math.sin(a) * rr);
    }
    g.closePath();
    g.fillStyle = gr; g.fill();
    g.lineWidth = Math.max(1, r * 0.12); g.strokeStyle = '#9a6200'; g.stroke();
    g.strokeStyle = '#ffffff'; g.lineWidth = r * 0.3; g.lineCap = 'round'; g.lineJoin = 'round';
    g.beginPath();
    g.moveTo(cx - r * 0.42, cy + r * 0.02); g.lineTo(cx - r * 0.1, cy + r * 0.36); g.lineTo(cx + r * 0.44, cy - r * 0.32);
    g.stroke();
    g.restore();
  }
  /** <canvas> со спрайтом для DOM (заставка матча). */
  function badgeCanvas(px) {
    const c = document.createElement('canvas');
    c.width = c.height = px * 2;
    c.style.cssText = 'width:' + px + 'px;height:' + px + 'px;vertical-align:middle;margin-left:4px';
    drawBadge(c.getContext('2d'), px, px, px * 0.92);
    return c;
  }

  window.CHEAT = {
    badgeOn() { return unlocked && store.get(KEY_BADGE) === '1'; },
    signBadge, verifyBadge, drawBadge, badgeCanvas,
    /** Лицо выдано чит-меню (работает только при разблокированном чит-меню). */
    faceOk(e) { return unlocked && faces.has(e); },
    /** 'auto' | 'claude' | 'peerjs' — где работает мультиплеер. */
    transport() { return unlocked && ['claude', 'peerjs'].includes(store.get(KEY_TRANSPORT)) ? store.get(KEY_TRANSPORT) : 'auto'; }
  };

  /* ---------- ввод кода ---------- */
  const input = $('codeIn'), btn = $('codeBtn'), msg = $('codeMsg'), cheatBtn = $('cheatBtn');
  let lastTry = 0;
  const say = (t, ok) => { msg.textContent = t; msg.style.color = ok ? '#2a9d3f' : '#e63946'; };

  function submit() {
    const code = input.value.trim();
    if (!code) return;
    const now = Date.now();
    if (now - lastTry < 1500) { say('Не так быстро.'); return; }
    lastTry = now;
    if (code.toLowerCase() === 'shopsimulator') {
      input.value = '';
      if (shopD.codeUsed) { say('Этот код уже использован.'); return; }
      shopD.codeUsed = true; shopD.free += 1; shopSave(); menuRender();
      say('Код принят! +1 бесплатный сундук — открой его в магазине.', true);
      return;
    }
    const token = derive(code), h = check(token);
    input.value = '';
    if (h === CODES.hacker) {
      grant('hacker');
      say('Код принят!', true);
    } else if (h === CODES.cheat) {
      store.set(KEY_TOKEN, token);
      unlocked = true;
      refresh();
      say('Код принят! Появилась кнопка «Чит меню».', true);
    } else {
      say('Неверный код.');
    }
  }

  function refresh() { cheatBtn.style.display = unlocked ? 'inline-block' : 'none'; }

  input.addEventListener('keydown', e => { e.stopPropagation(); if (e.key === 'Enter') submit(); });
  input.addEventListener('keyup', e => e.stopPropagation());
  btn.onclick = submit;

  /* ---------- чит-меню ---------- */
  const modal = document.createElement('div');
  modal.style.cssText = 'display:none;position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:7;align-items:center;justify-content:center;padding:12px';
  modal.innerHTML =
    '<div class="card" style="text-align:center;max-height:90vh;overflow:auto">' +
    '<h3>🛠 Чит меню</h3>' +
    '<div><b>Достижение</b></div>' +
    '<div class="row"><select id="chAch"></select></div>' +
    '<div class="row"><button id="chAchGo">Выдать достижение</button><button id="chAchDel">Забрать достижение</button></div>' +
    '<div class="row"><button id="chAchAll">Выдать все</button><button id="chAchNone">Забрать все</button></div>' +
    '<div><b>Иконка (лицо)</b></div>' +
    '<div class="row"><select id="chFace"></select></div>' +
    '<div class="row"><button id="chFaceGo">Выдать иконку</button><button id="chFaceDel">Убрать иконку</button></div>' +
    '<div class="row"><button id="chShopAll">Выдать все магазинные лица</button><button id="chShopNone">Забрать все магазинные лица</button></div>' +
    '<div><b>Магазин</b></div>' +
    '<div class="row"><button id="chDay">+1 день к ежедневным наградам</button></div>' +
    '<div class="row"><input id="chCoins" type="number" min="0" step="1" style="width:110px;text-align:center"><button id="chCoinsSet">Изменить монеты</button></div>' +
    '<div class="row"><input id="chDia" type="number" min="0" step="1" style="width:110px;text-align:center"><button id="chDiaSet">Изменить алмазы</button></div>' +
    '<div class="row"><button id="chOffer">Новое лицо в магазине</button></div>' +
    '<div class="row"><input id="chFree" type="number" min="0" step="1" style="width:110px;text-align:center"><button id="chFreeSet">Бесплатные сундуки</button></div>' +
    '<div><b>Где работает мультиплеер</b></div>' +
    '<div class="row"><button data-t="auto">Авто</button><button data-t="claude">Claude</button><button data-t="peerjs">GitHub (PeerJS)</button></div>' +
    '<div><b>Золотая галочка у ника</b></div>' +
    '<div class="row"><button id="chBadge"></button></div>' +
    '<div id="chMsg" style="min-height:18px;font-size:13px;font-weight:bold"></div>' +
    '<button id="chClose">Закрыть</button></div>';
  document.body.appendChild(modal);
  const chMsg = text => { $('chMsg').textContent = text; };

  function openCheat() {
    if (!unlocked) return;
    const sa = $('chAch'), sf = $('chFace');
    if (!sa.options.length) {
      ACHS.forEach(a => sa.add(new Option(a.n, a.id)));
      EYES.forEach((n, i) => { if (i !== 6 && i !== 8) sf.add(new Option(n, String(i))); });
    }
    markTransport();
    markBadge();
    $('chCoins').value = shopD.coins;
    $('chFree').value = shopD.free;
    $('chDia').value = shopD.dia;
    chMsg('');
    modal.style.display = 'flex';
  }
  function markTransport() {
    const cur = window.CHEAT.transport();
    modal.querySelectorAll('[data-t]').forEach(b => { b.style.outline = b.dataset.t === cur ? '3px solid #3a86ff' : ''; });
  }

  function markBadge() { $('chBadge').textContent = 'Галочка для других игроков: ' + (window.CHEAT.badgeOn() ? 'вкл' : 'выкл'); }
  $('chBadge').onclick = () => {
    store.set(KEY_BADGE, window.CHEAT.badgeOn() ? '0' : '1');
    markBadge();
    chMsg('Галочка видна соперникам со следующего матча');
  };
  cheatBtn.onclick = openCheat;
  $('chClose').onclick = () => { modal.style.display = 'none'; };
  $('chAchGo').onclick = () => { const id = $('chAch').value; grant(id); chMsg('Выдано: ' + $('chAch').selectedOptions[0].text); };
  ['keydown', 'keyup'].forEach(ev => ['chCoins', 'chFree', 'chDia'].forEach(id => $(id).addEventListener(ev, e => e.stopPropagation())));
  $('chShopAll').onclick = () => {
    shopD.owned = SHOPF.slice(); shopSave(); menuRender();
    if ($('shopm').style.display === 'flex') shopRender();
    chMsg('Выданы все магазинные лица: ' + SHOPF.length);
  };
  $('chShopNone').onclick = () => {
    SHOPF.forEach(i => faces.delete(i));
    store.set(KEY_FACES, JSON.stringify(Array.from(faces)));
    shopD.owned = []; shopSave(); menuRender();
    if ($('shopm').style.display === 'flex') shopRender();
    chMsg('Все магазинные лица забраны');
  };
  $('chDay').onclick = () => {
    shopVisit();
    shopD.streak += 1; shopD.claimed = '';
    if ((shopD.streak - 1) % 7 === 0) shopD.got = [];
    shopSave(); menuRender(); if ($('shopm').style.display === 'flex') shopRender();
    chMsg('Дней подряд: ' + shopD.streak + '. Награда дня ' + dayNow() + ' снова доступна');
  };
  $('chDiaSet').onclick = () => {
    const v = Math.floor(Number($('chDia').value));
    if (!Number.isFinite(v) || v < 0 || v > 1e9) { chMsg('Введи число от 0 до 1 000 000 000'); return; }
    shopD.dia = v; shopSave(); menuRender(); if ($('shopm').style.display === 'flex') shopRender();
    chMsg('Алмазов теперь: ' + v);
  };
  $('chOffer').onclick = () => {
    rollOffer(shopD.offer.f); menuRender();
    if ($('shopm').style.display === 'flex') shopRender();
    chMsg(shopD.offer.f >= 0 ? 'В магазине теперь: «' + EYES[shopD.offer.f] + '»' : 'Все магазинные лица уже собраны');
  };
  $('chFreeSet').onclick = () => {
    const v = Math.floor(Number($('chFree').value));
    if (!Number.isFinite(v) || v < 0 || v > 1e6) { chMsg('Введи число от 0 до 1 000 000'); return; }
    shopD.free = v; shopSave(); menuRender(); if ($('shopm').style.display === 'flex') shopRender();
    chMsg('Бесплатных сундуков теперь: ' + v);
  };
  $('chCoinsSet').onclick = () => {
    const v = Math.floor(Number($('chCoins').value));
    if (!Number.isFinite(v) || v < 0 || v > 1e9) { chMsg('Введи число от 0 до 1 000 000 000'); return; }
    shopD.coins = v; shopSave(); menuRender(); if ($('shopm').style.display === 'flex') shopRender();
    chMsg('Монет теперь: ' + v);
  };
  $('chAchAll').onclick = () => { ACHS.forEach(a => grant(a.id)); chMsg('Выданы все достижения'); };
  /** Забрать достижение (и не дать ему вернуться из старых ключей localStorage). */
  function revoke(id) {
    if (!ach.has(id)) return false;
    ach.delete(id);
    if (id === 'normal') store.del('shopwon');
    if (id === 'hard') store.del('shophard');
    return true;
  }
  function afterRevoke() {
    saveAch();
    menuRender();                                   // снимает лицо, если оно больше недоступно
    if ($('achm').style.display === 'flex') achRender();
  }
  $('chAchDel').onclick = () => {
    const id = $('chAch').value, name = $('chAch').selectedOptions[0].text;
    chMsg(revoke(id) ? 'Забрано: ' + name : 'Этого достижения у тебя нет');
    afterRevoke();
  };
  $('chAchNone').onclick = () => { ACHS.forEach(a => revoke(a.id)); afterRevoke(); chMsg('Все достижения забраны'); };
  $('chFaceDel').onclick = () => {
    const i = +$('chFace').value, aid = FACE_ACH[i];
    let had = faces.delete(i);
    if (SHOPF.includes(i) && shopD.owned.includes(i)) { shopD.owned = shopD.owned.filter(x => x !== i); shopSave(); had = true; }
    if (had) store.set(KEY_FACES, JSON.stringify(Array.from(faces)));
    let text;
    if (aid && revoke(aid)) text = 'Иконка «' + EYES[i] + '» убрана вместе с достижением «' + ACHS.find(a => a.id === aid).n + '»';
    else if (had) text = 'Иконка «' + EYES[i] + '» убрана';
    else text = aid ? 'Этой иконки у тебя нет' : 'Эта иконка доступна всем, убрать её нельзя';
    afterRevoke();
    chMsg(text);
  };
  $('chFaceGo').onclick = () => {
    const i = +$('chFace').value;
    faces.add(i);
    store.set(KEY_FACES, JSON.stringify(Array.from(faces)));
    skin.e = i;
    menuRender();
    chMsg('Иконка выдана и надета: ' + EYES[i]);
  };
  modal.querySelectorAll('[data-t]').forEach(b => {
    b.onclick = () => { store.set(KEY_TRANSPORT, b.dataset.t); markTransport(); chMsg('Мультиплеер: ' + b.textContent + ' (действует со следующего поиска)'); };
  });
  ['keydown', 'keyup'].forEach(ev => modal.addEventListener(ev, e => {
    e.stopPropagation();
    if (ev === 'keydown' && e.key === 'Escape') modal.style.display = 'none';
  }));

  refresh();
})();
</script>
<script>
/*
 * Shopy — бот для соревновательного режима Shop Simulator.
 *
 * Чистая логика без DOM: все константы игры приходят через cfg
 * (см. botConfig() в multiplayer.js), поэтому бота можно гонять в Node:
 *   node test/bot-sim.js
 *
 * Бот играет как обычный игрок: ходит между магазинами, покупает товар,
 * улучшает рекламу / скорость / звёзды, продаёт покупателям и в конце
 * покупает «Конец игры». Сложность настраивается через DEFAULTS ниже.
 */
(function (root) {
  'use strict';

  /** Настройки поведения. Больше задержки / меньше carryMax = бот слабее. */
  const DEFAULTS = {
    reactMin: 0.9,      // с: минимальная задержка перед обслуживанием клиента
    reactMax: 1.9,      // с: максимальная задержка
    thinkMin: 0.8,      // с: пауза после входа в магазин покупки
    thinkMax: 1.6,
    buyPause: 0.55,     // с между двумя покупками
    carryMax: 6,        // сколько единиц товара бот держит на складе
    restockAt: 0,       // идти за товаром, когда на складе <= этого числа
    stockShare: 1,      // какую долю денег бот готов вложить в товар
    upgradeMargin: 4,   // улучшение покупается, когда денег >= цена * это число
    speedFactor: 0.85,  // множитель скорости ходьбы (1 = как у игрока)
    hopChance: 0.25,    // шанс в секунду «подпрыгнуть» при ходьбе (для вида)
    plan: null,         // свой порядок улучшений (см. PLAN)
    onWin: null         // колбэк: бот купил «Конец игры»
  };

  /** Порядок улучшений: star — +0.5★, ad — реклама, spd — скорость. */
  const PLAN = [
    'star', 'ad', 'ad', 'star', 'spd', 'ad', 'star', 'ad', 'star', 'spd',
    'ad', 'star', 'ad', 'star', 'spd', 'ad', 'star', 'ad', 'star'
  ];

  const rand = (a, b) => a + Math.random() * (b - a);

  class ShopyBot {
    /**
     * @param {object} cfg  константы игры: items, GAP, ADS, SPD, SP, TIPS,
     *                      GOAL, PAT, G, ROOF, L, R, startX
     * @param {object} [opts] переопределение DEFAULTS
     */
    constructor(cfg, opts) {
      this.c = cfg;
      this.o = Object.assign({}, DEFAULTS, opts || {});
      this.plan = this.o.plan || PLAN;
      this.name = 'Shopy';

      this.x = cfg.startX;
      this.y = cfg.G - 28;
      this.vy = 0;

      this.money = 10;
      this.inv = [0, 0, 0, 0, 0];
      this.ad = 0;
      this.spd = 0;
      this.stars = 1;
      this.sales = 0;
      this.cust = null;
      this.wait = cfg.GAP[0];

      this.mode = 'toR';   // toR → shop → toL → serve → toR …
      this.pause = 0;
      this.react = -1;
      this.step = 0;
      this.tier = null;
      this.time = 0;
      this.done = false;
    }

    /* ---------- публичный API ---------- */

    update(dt) {
      while (dt > 0 && !this.done) {
        const h = Math.min(dt, 0.05);
        this._tick(h);
        dt -= h;
      }
    }

    /* ---------- внутренняя логика ---------- */

    _stock() { return this.inv.reduce((a, b) => a + b, 0); }

    _targetL() { return this.c.L.x + this.c.L.w / 2 - 14; }
    _targetR() { return this.c.R.x + this.c.R.w / 2 - 14; }

    _tick(dt) {
      this.time += dt;
      this._customers(dt);
      this._body(dt);
      switch (this.mode) {
        case 'toR':
          if (this._walk(this._targetR(), dt)) {
            this.mode = 'shop';
            this.tier = null;
            this.pause = rand(this.o.thinkMin, this.o.thinkMax);
          }
          break;
        case 'shop':
          this.pause -= dt;
          if (this.pause <= 0) {
            if (this._buyStep()) this.pause = this.o.buyPause;
            else this.mode = 'toL';
          }
          break;
        case 'toL':
          if (this._walk(this._targetL(), dt)) { this.mode = 'serve'; this.react = -1; }
          break;
        case 'serve':
          this._serve(dt);
          break;
      }
    }

    /** Покупатели работают так же, как у игрока. */
    _customers(dt) {
      const c = this.c;
      if (this.cust) {
        this.cust.t -= dt;
        if (this.cust.t <= 0) {            // не дождался — минус пол-звезды
          this.cust = null;
          this.wait = c.GAP[this.ad];
          this.stars = Math.max(0.5, this.stars - 0.5); // бот не вылетает с 0★
        }
      } else if (this._stock() > 0) {
        this.wait -= dt;
        if (this.wait <= 0) {
          const own = [];
          this.inv.forEach((n, i) => { if (n > 0) own.push(i); });
          this.cust = { i: own[Math.floor(Math.random() * own.length)], t: c.PAT };
        }
      }
    }

    _body(dt) {
      const ground = this.c.G - 28, f = dt * 60;
      if (this.y < ground || this.vy < 0) {
        this.vy += 0.55 * f;
        this.y += this.vy * f;
        if (this.y >= ground) { this.y = ground; this.vy = 0; }
      }
    }

    _walk(tx, dt) {
      const sp = (4 + this.spd * 0.75) * 60 * this.o.speedFactor;
      const dx = tx - this.x, st = sp * dt;
      if (Math.abs(dx) <= st) { this.x = tx; return true; }
      this.x += Math.sign(dx) * st;
      if (this.y >= this.c.G - 28 && Math.random() < this.o.hopChance * dt) this.vy = -9.5;
      return false;
    }

    _serve(dt) {
      if (this.cust) {
        if (this.react < 0) this.react = rand(this.o.reactMin, this.o.reactMax);
        this.react -= dt;
        if (this.react <= 0) { this._sell(); this.react = -1; }
        return;
      }
      this.react = -1;
      if (this._wantsShop()) this.mode = 'toR';
    }

    _sell() {
      const c = this.c, i = this.cust.i, it = c.items[i];
      if (this.inv[i] > 0) {
        this.inv[i]--;
        const t = c.TIPS[Math.round(this.stars * 2)] || [0, 0];
        const pct = t[0] + Math.random() * (t[1] - t[0]);
        this.money += it.sell + Math.round(it.sell * pct / 100);
        this.sales++;
      }
      this.cust = null;
      this.wait = c.GAP[this.ad];
    }

    _cost(kind) {
      const c = this.c;
      if (kind === 'star') return this.stars >= 5 ? null : c.SP[Math.round(this.stars * 2) + 1];
      if (kind === 'ad') return this.ad >= c.ADS.length ? null : c.ADS[this.ad];
      if (kind === 'spd') return this.spd >= c.SPD.length ? null : c.SPD[this.spd];
      return null;
    }

    _canEnd() { return this.stars >= 5 && this.money >= this.c.GOAL; }

    /** Следующее запланированное улучшение, если на него хватает денег. */
    _planAction() {
      for (;;) {
        const kind = this.plan[this.step];
        if (!kind) return null;
        const cost = this._cost(kind);
        if (cost == null) { this.step++; continue; }  // уже максимум — пропускаем
        const reserve = this._stock() >= 2 ? 0 : 15;  // не остаться без денег на товар
        return this.money >= cost * this.o.upgradeMargin + reserve ? { kind, cost } : null;
      }
    }

    _wantsShop() {
      if (this._canEnd() || this._planAction()) return true;
      return this._stock() <= this.o.restockAt && this.money >= this.c.items[0].buy;
    }

    /** Одно действие в магазине. false — больше покупать нечего. */
    _buyStep() {
      const c = this.c;
      if (this._canEnd()) {
        this.money -= c.GOAL;
        this.done = true;
        if (this.o.onWin) this.o.onWin();
        return true;
      }
      const up = this._planAction();
      if (up) {
        this.money -= up.cost;
        if (up.kind === 'star') this.stars += 0.5;
        else if (up.kind === 'ad') { this.ad++; this.wait = c.GAP[this.ad]; }
        else this.spd++;
        this.step++;
        return true;
      }
      if (this.o.carryMax - this._stock() > 0) {
        const budget = this.money * this.o.stockShare;
        let best = -1;
        for (let i = c.items.length - 1; i >= 0; i--) {
          if (c.items[i].buy <= budget) { best = i; break; }
        }
        // за один заход не размениваемся на дешёвый товар, когда можно взять дорогой
        if (this.tier == null) this.tier = best;
        if (best >= 0 && best >= this.tier) {
          this.money -= c.items[best].buy;
          this.inv[best]++;
          return true;
        }
      }
      return false;
    }
  }

  ShopyBot.DEFAULTS = DEFAULTS;
  ShopyBot.PLAN = PLAN;
  root.ShopyBot = ShopyBot;
  if (typeof module !== 'undefined' && module.exports) module.exports = ShopyBot;
})(typeof window !== 'undefined' ? window : globalThis);
</script>
<script>
/*
 * Соревновательный режим Shop Simulator (PeerJS, P2P).
 *
 * Подключается ДО game.js и отдаёт игре объект window.PVP — набор хуков,
 * которые вызываются из game.js (reset, lose, act, draw, menuShow, restart).
 * Весь код обёрнут в IIFE: глобальные переменные игры (money, stars, over,
 * p, skin, …) используются только внутри функций, в момент вызова.
 *
 * Как это работает
 *  • Каждый игрок играет в своём магазине (одинаковые условия), а положение,
 *    звёзды и деньги соперника приходят по WebRTC и рисуются в том же мире.
 *  • Игрок, который покупает «Конец игры», сообщает об этом хосту матча;
 *    хост (тот, кто первым занял лобби) решает, кто был первым.
 *  • Поиск соперника без собственного сервера: лобби-слоты — это фиксированные
 *    PeerJS-id. Кто свободен — занимает слот и ждёт, остальные подключаются к нему.
 *  • Комната: слот-id строится из 5-значного кода.
 *  • Рейтинг хранится в localStorage на устройстве (ключ shoprating).
 */
(function () {
  'use strict';

  /* ===================== настройки ===================== */
  // Если делаешь форк — поменяй APP_ID, чтобы не пересекаться с чужими лобби.
  const APP_ID = 'shopsim-pvp-v1';
  const LOBBY_SLOTS = 4;
  // Публичный облачный сервер PeerJS. Свой сервер: window.PVP_PEER_OPTIONS = { host, port, path, secure } до подключения этого файла.
  const PEER_OPTS = Object.assign({ debug: 0 }, window.PVP_PEER_OPTIONS || {});
  const CONNECT_MS = 12000;             // WebRTC через TURN может подключаться несколько секунд
  const PROTO = 1;                      // версия сетевого протокола
  const RATING_START = 500;
  const RATING_STEP = 5;
  const NICK_MAX = 16;
  const SEND_MS = 50;                   // частота отправки состояния
  const INTRO_SECONDS = 2;
  const STALE_MS = 20000;               // нет данных от соперника → он вышел
  const BOT_SKIN = { c: '#ffeb3b', e: 5, m: true, g: '#ff6d00' }; // весёлое лицо, жёлтый→оранжевый
  const BOT_RATING = 500;

  const KEY_RATING = 'shoprating';
  const KEY_NICK = 'shopnick';
  const KEY_RATE_ON = 'shopratingon';
  const KEY_PENDING = 'shoppvppending';

  /* ===================== утилиты ===================== */
  const $ = id => document.getElementById(id);
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const store = {
    get(k, d) { try { const v = localStorage.getItem(k); return v === null ? d : v; } catch (e) { return d; } },
    set(k, v) { try { localStorage.setItem(k, v); } catch (e) { /* приватный режим */ } },
    del(k) { try { localStorage.removeItem(k); } catch (e) { /* ignore */ } }
  };

  /** Ник: только буквы, цифры, пробел и _ . ' - (без эмодзи и символов, чтобы галочку нельзя было «нарисовать» текстом). */
  const cleanNickText = s => String(s || '').normalize('NFKC').replace(/[^\p{L}\p{N} _.'-]/gu, '').replace(/\s+/g, ' ').trim().slice(0, NICK_MAX);
  const rndHex = () => Array.from(crypto.getRandomValues(new Uint8Array(8)), b => b.toString(16).padStart(2, '0')).join('');
  const myBadge = () => !!(window.CHEAT && window.CHEAT.badgeOn());

  /* ===================== профиль (хранится на устройстве) ===================== */
  let myRating = (() => {
    const n = parseInt(store.get(KEY_RATING, ''), 10);
    return Number.isFinite(n) ? Math.max(0, n) : RATING_START;
  })();
  let myNick = cleanNickText(store.get(KEY_NICK, ''));
  let ratingOn = store.get(KEY_RATE_ON, '1') !== '0';

  /** Рейтинг хранится на устройстве (localStorage). */
  function setRating(v) {
    myRating = Math.max(0, Math.round(v));          // ниже 0 не бывает
    store.set(KEY_RATING, String(myRating));
    refreshRatingLabels();
    if (myRating >= 1000 && typeof grant === 'function') grant('master');
  }

  // Если вкладку закрыли посреди матча с рейтингом — это сдача (−5).
  if (store.get(KEY_PENDING, '') === '1') {
    store.del(KEY_PENDING);
    setRating(myRating - RATING_STEP);
  }

  /* ===================== состояние матча ===================== */
  const S = {
    active: false,     // текущая игра — соревновательный матч (ставит reset('p'))
    mode: null,        // 'net' | 'bot'
    role: null,        // 'host' | 'guest'
    started: false,    // обратный отсчёт закончился
    settled: false,    // результат известен
    decided: false,    // хост принял решение
    pendingEv: null,   // моё событие, на которое ждём ответ: 'win' | 'dead'
    conn: null, hostPeer: null, peers: [],
    opp: null, ratingActive: false, result: null, deathWhy: '',
    bot: null, botLast: 0, room: null, roomUnsub: null, roomTimer: null,
    loop: null, introTimer: null, lastRx: 0
  };
  let searchId = 0;

  /* ===================== интерфейс ===================== */
  const modal = document.createElement('div');
  modal.id = 'pvpm';
  modal.innerHTML =
    '<div class="card">' +
    '<h3>⚔ Соревновательный режим</h3>' +
    '<p class="pvp-sub">Кто первым купит «Конец игры» — тот победил.<br>Победа: <b>+5</b> к рейтингу, поражение: <b>−5</b>.</p>' +
    '<div class="pvp-rt">🏆 Твой рейтинг: <b id="pvpRt">500</b></div>' +
    '<input id="pvpNick" type="text" maxlength="16" placeholder="Твой никнейм" autocomplete="off">' +
    '<div class="row"><button id="pvpRate"></button></div>' +
    '<div class="pvp-hint">Рейтинг не изменится, только если изменение выключено у обоих игроков.</div>' +
    '<div class="row"><button id="pvpPlay" class="pvp-main">▶ Играть</button></div>' +
    '<div class="pvp-sep">Своя комната</div>' +
    '<div class="row pvp-code"><input id="pvpCode" type="text" inputmode="numeric" maxlength="5" placeholder="Код из 5 цифр" autocomplete="off"><button id="pvpRand" title="Случайный код">🎲</button></div>' +
    '<div class="row"><button id="pvpRoom">🚪 Войти в комнату</button></div>' +
    '<div class="pvp-sep">Тренировка</div>' +
    '<div class="row"><button id="pvpBot" class="pvp-bot">🤖 Против бота Shopy</button></div>' +
    '<div id="pvpStatus" class="pvp-status"></div>' +
    '<div class="row"><button id="pvpCancel" style="display:none">✖ Отмена</button></div>' +
    '<button id="pvpClose">Назад</button>' +
    '</div>';
  document.body.appendChild(modal);

  const intro = document.createElement('div');
  intro.id = 'pvpIntro';
  intro.innerHTML =
    '<div class="pvp-it">⚔ Соревновательный режим</div>' +
    '<div class="pvp-vs">' +
    '<div class="pvp-pl pvp-l"><canvas width="96" height="96" id="pvpIc0"></canvas><div class="pvp-n" id="pvpIn0"></div><div class="pvp-r" id="pvpIr0"></div></div>' +
    '<div class="pvp-x">VS</div>' +
    '<div class="pvp-pl pvp-rr"><canvas width="96" height="96" id="pvpIc1"></canvas><div class="pvp-n" id="pvpIn1"></div><div class="pvp-r" id="pvpIr1"></div></div>' +
    '</div>' +
    '<div class="pvp-goal">Первым купи «Конец игры»: нужно ★5 и $10000</div>' +
    '<div class="pvp-note" id="pvpINote"></div>' +
    '<div class="pvp-count" id="pvpCount">3</div>';
  document.body.appendChild(intro);

  const leaveBtn = document.createElement('button');
  leaveBtn.id = 'pvpLeave';
  leaveBtn.style.display = 'none';
  leaveBtn.textContent = '🚪 Покинуть матч';
  $('start').insertAdjacentElement('afterend', leaveBtn);

  function refreshRatingLabels() {
    const el = $('pvpRt');
    if (el) el.textContent = String(myRating);
  }
  function refreshRateBtn() {
    $('pvpRate').textContent = '📈 Изменение рейтинга: ' + (ratingOn ? 'вкл' : 'выкл');
    $('pvpRate').classList.toggle('on', ratingOn);
  }
  function setStatus(text, kind) {
    const el = $('pvpStatus');
    el.textContent = text || '';
    el.className = 'pvp-status' + (kind ? ' ' + kind : '');
  }
  function setBusy(busy) {
    ['pvpPlay', 'pvpRoom', 'pvpBot', 'pvpRand', 'pvpRate', 'pvpNick', 'pvpCode'].forEach(id => { $(id).disabled = busy; });
    $('pvpCancel').style.display = busy ? 'inline-block' : 'none';
    $('pvpClose').style.display = busy ? 'none' : 'inline-block';
  }
  function openModal() {
    refreshRatingLabels();
    if (myRating >= 1000 && typeof grant === 'function') grant('master');
    refreshRateBtn();
    $('pvpNick').value = myNick;
    setStatus('');
    setBusy(false);
    modal.style.display = 'flex';
  }
  function closeModal() { modal.style.display = 'none'; }

  const NO_PEER = 'PeerJS не загрузился (нет интернета или заблокирован CDN). Игра с ботом доступна и без него.';

  /* ===================== профиль → сеть ===================== */
  function readNick() {
    let n = cleanNickText($('pvpNick').value);
    if (!n) n = 'Игрок' + (100 + Math.floor(Math.random() * 900));
    myNick = n;
    $('pvpNick').value = n;
    store.set(KEY_NICK, n);
    return n;
  }
  function myHi() {
    return { t: 'hi', v: PROTO, n: S.nonce, nick: myNick, rating: myRating, rOn: ratingOn,
      skin: { c: skin.c, e: skin.e, m: skin.m, g: skin.g } };
  }
  function cleanProfile(d) {
    if (!d || d.v !== PROTO) return null;
    const nick = cleanNickText(d.nick) || 'Игрок';
    const rating = Number.isFinite(d.rating) ? Math.max(0, Math.min(999999, Math.round(d.rating))) : RATING_START;
    const s = d.skin || {};
    return {
      nick, rating, rOn: d.rOn !== false, n: typeof d.n === 'string' && /^[0-9a-f]{16}$/.test(d.n) ? d.n : '',
      skin: {
        c: COLS.includes(s.c) ? s.c : '#ffffff',
        e: Number.isInteger(s.e) && s.e >= 0 && s.e < EYES.length ? s.e : 0,
        m: s.m !== false,
        g: COLS.includes(s.g) ? s.g : null
      }
    };
  }

  /* ===================== PeerJS: низкий уровень ===================== */
  function openPeer(id) {
    return new Promise((resolve, reject) => {
      const peer = id ? new Peer(id, PEER_OPTS) : new Peer(PEER_OPTS);
      peer._pend = new Map();     // id → функция «подключение не удалось»
      let ready = false;
      const timer = setTimeout(() => {
        if (!ready) { try { peer.destroy(); } catch (e) { /* ignore */ } reject({ type: 'timeout' }); }
      }, 12000);
      peer.on('open', () => { ready = true; clearTimeout(timer); resolve(peer); });
      peer.on('error', err => {
        if (!ready) { clearTimeout(timer); try { peer.destroy(); } catch (e) { /* ignore */ } reject(err); return; }
        if (err.type === 'peer-unavailable') {
          const m = String(err.message || '');
          peer._pend.forEach((fail, pid) => { if (m.indexOf(pid) !== -1) fail(); });
        } else if (peer.__onerror) peer.__onerror(err);
      });
    });
  }
  function trackPeer(p) { S.peers.push(p); return p; }
  function killPeer(p) {
    S.peers = S.peers.filter(q => q !== p);
    try { p.destroy(); } catch (e) { /* ignore */ }
  }

  function tryConnect(peer, id, ms) {
    return new Promise(resolve => {
      let done = false;
      const conn = peer.connect(id, { reliable: true, serialization: 'json' });
      if (!conn) { resolve(null); return; }       // PeerJS не создаёт соединение, если сокет к серверу оборван
      conn.__dir = 'out';
      const finish = ok => {
        if (done) return;
        done = true; clearTimeout(timer); peer._pend.delete(id);
        if (!ok) { try { conn.close(); } catch (e) { /* ignore */ } }
        resolve(ok ? conn : null);
      };
      const timer = setTimeout(() => finish(false), ms);
      peer._pend.set(id, () => finish(false));
      conn.on('data', d => route(conn, d));
      conn.on('open', () => finish(true));
      conn.on('error', () => finish(false));
      conn.on('close', () => { finish(false); if (conn.__hs) conn.__hs({ t: 'busy' }); });
    });
  }

  /** Пробуем подключиться ко всем слотам сразу, берём первый ответивший. */
  function scan(peer, slots, ms) {
    return new Promise(resolve => {
      let left = slots.length, won = false;
      slots.forEach(id => {
        tryConnect(peer, id, ms).then(c => {
          if (c) {
            if (!won) { won = true; resolve(c); } else { try { c.close(); } catch (e) { /* ignore */ } }
          }
          if (--left === 0 && !won) resolve(null);
        });
      });
    });
  }

  function guestHandshake(conn) {
    return new Promise(resolve => {
      let done = false;
      const end = prof => { if (done) return; done = true; clearTimeout(t); conn.__hs = null; resolve(prof); };
      const t = setTimeout(() => { end(null); try { conn.close(); } catch (e) { /* ignore */ } }, 10000);
      conn.__hs = d => {
        if (d.t === 'hi') end(cleanProfile(d));
        else if (d.t === 'busy') end(null);
      };
      try { conn.send(myHi()); } catch (e) { end(null); }
    });
  }

  /** Все входящие данные идут сюда: до рукопожатия — в handshake, после — в onData. */
  function route(conn, d) {
    if (!d || typeof d !== 'object') return;
    if (conn === S.conn) { onData(d); return; }
    if (conn.__dir === 'in') {                       // мы — хост лобби
      if (d.t !== 'hi') return;
      const prof = S.hostPeer && !S.conn ? cleanProfile(d) : null;
      if (!prof) {
        try { conn.send({ t: 'busy' }); } catch (e) { /* ignore */ }
        setTimeout(() => { try { conn.close(); } catch (e) { /* ignore */ } }, 300);
        return;
      }
      acceptConn(conn, 'host', prof);
    } else if (conn.__hs) conn.__hs(d);               // мы — подключившийся игрок
  }

  function acceptConn(conn, role, prof) {
    S.conn = conn; S.role = role; S.mode = 'net'; S.lastRx = performance.now();
    conn.on('close', () => onClose(conn));
    conn.on('error', () => onClose(conn));
    if (role === 'host') {
      try { conn.send(myHi()); } catch (e) { /* ignore */ }
      // освобождаем лобби-слот для других игроков; уже открытое соединение остаётся
      try { S.hostPeer.disconnect(); } catch (e) { /* ignore */ }
    }
    beginMatch(prof);
  }

  /* ===================== поиск соперника ===================== */
  function fail(e) {
    const t = e && e.type;
    const detail = (t || 'ошибка') + (e && e.message ? ': ' + e.message : '');
    let text = 'Не удалось подключиться к серверу PeerJS (' + detail + '). Проверь интернет, VPN и блокировщики.' +
      (roomWhy ? ' Комната Claude: ' + roomWhy + '.' : '');
    if (t === 'browser-incompatible') text = 'Этот браузер не поддерживает WebRTC.';
    if (S.room) text = 'Комната Claude: ошибка ' + detail + '. Открой игру заново.';
    resetNet();
    setBusy(false);
    setStatus(text, 'err');
  }

  /* ===================== Claude-комната (внутри артефакта) ===================== */
  // В артефакте PeerJS заблокирован, зато есть общая комната зрителей (capability "room").
  // Всё общение идёт через presence: лобби (q/to/hi), состояние (s) и очередь сообщений (e).
  let roomObj = null, roomWhy = '';
  async function getRoom() {
    if (roomObj) return roomObj;
    roomWhy = '';
    try {
      if (window.claude && typeof window.claude.use === 'function') {
        const r = await Promise.race([window.claude.use('room'), sleep(8000).then(() => 'timeout')]);
        if (r === 'timeout') roomWhy = 'комната Claude не ответила за 8 с';
        else if (!r) roomWhy = 'комната Claude недоступна для этого зрителя';
        else roomObj = r;
      }
    } catch (e) { roomWhy = 'ошибка комнаты Claude: ' + ((e && (e.code || e.message)) || e); }
    return roomObj;
  }

  /** Объект с интерфейсом PeerJS-соединения поверх presence комнаты. */
  function roomConn(room) {
    const h = {};
    let seq = 0, out = [], inSeq = 0, sk = 0, lastS = null, closed = false;
    const c = {
      open: true,
      on(ev, f) { (h[ev] = h[ev] || []).push(f); },
      emit(ev, d) { (h[ev] || []).slice().forEach(f => f(d)); },
      send(m) {
        if (closed || m.t === 'hi') return;
        if (m.t === 's') room.presence({ s: Object.assign({}, m, { k: ++sk }) }).catch(() => {});
        else { out = out.concat([[++seq, m]]).slice(-8); room.presence({ e: out }).catch(() => {}); }
      },
      close() { c.gone(); },
      gone() { if (!closed) { closed = true; c.open = false; c.emit('close'); } },
      feed(p) {                                   // presence соперника → события data
        const pr = p && p.presence;
        if (closed || !pr) return;
        if (Array.isArray(pr.e)) pr.e.forEach(en => { if (Array.isArray(en) && en[0] > inSeq) { inSeq = en[0]; c.emit('data', en[1]); } });
        if (pr.s && pr.s !== lastS) { lastS = pr.s; c.emit('data', pr.s); }
      }
    };
    return c;
  }

  function searchRoom(room, key, label, id) {
    S.room = room;
    setStatus(label + ' (комната Claude)');
    room.presence({ g: APP_ID, q: key, hi: myHi(), to: null, lock: null, s: null, e: null }).catch(() => {});
    let conn = null, partnerPeer = null, lastSet = { v: undefined, t: 0 };
    const setLock = v => {                           // одинаковое значение шлём не чаще раза в 600 мс
      const now = Date.now();
      if (lastSet.v === v && now - lastSet.t < 600) return;
      lastSet = { v, t: now };
      room.presence({ lock: v }).catch(() => {});
    };
    const startWith = p => {
      const prof = cleanProfile(p.presence.hi);
      if (!prof) return;
      partnerPeer = p.peer;
      conn = roomConn(room);
      conn.on('data', d => route(conn, d));
      acceptConn(conn, me_.peer < p.peer ? 'host' : 'guest', prof);
    };
    let me_ = null;
    const byId = (a, b) => (a.peer < b.peer ? -1 : 1);
    const evaluate = () => { try { evaluateInner(); } catch (e) { console.error('[room]', e); setStatus('Ошибка комнаты: ' + (e && e.message), 'err'); } };
    const evaluateInner = () => {
      const peers = room.peers();
      const me = peers.find(p => p.isMe && p.sameTab);
      if (!me) return;
      me_ = me;
      if (conn) {                                  // матч идёт: передаём данные соперника
        const p = peers.find(q => q.peer === partnerPeer);
        // соперник ушёл (закрыл вкладку или покинул матч) — его presence больше не указывает на нас
        if (p && p.presence && p.presence.lock === me.peer) conn.feed(p); else conn.gone();
        return;
      }
      if (id !== searchId) return;
      // sameTab — именно эта вкладка; isMe у ВСЕХ вкладок и устройств того же аккаунта, их отсеивать нельзя
      const inQ = peers.filter(p => p.kind === 'viewer' && p.presence && p.presence.g === APP_ID && p.presence.q === key);
      const others = inQ.filter(p => !p.sameTab);
      let myLock = me.presence.lock || null;
      // 1. Уже есть пара: ждём подтверждения второй стороны
      if (myLock) {
        const lp = others.find(p => p.peer === myLock);
        if (lp && (!lp.presence.lock || lp.presence.lock === me.peer)) {
          if (lp.presence.lock === me.peer) { startWith(lp); return; }   // оба подтвердили — начинаем
          setStatus('Соперник найден, подключаемся…');
          return;
        }
        setLock(null);                                       // соперник ушёл или занят другим
        myLock = null;
      }
      setStatus(label + ' (комната Claude, в очереди: ' + inQ.length + ')');
      // 2. Меня выбрал «ведущий» — подтверждаем сразу
      const chooser = others.filter(p => p.presence.lock === me.peer).sort(byId)[0];
      if (chooser) { setLock(chooser.peer); setStatus('Соперник найден, подключаемся…'); return; }
      // 3. Ведущий — игрок с наименьшим id среди свободных: выбирает наименьшего другого свободного
      const free = others.filter(p => !p.presence.lock).sort(byId);
      if (free.length && me.peer < free[0].peer) {
        setLock(free[0].peer);
        setStatus('Соперник найден, подключаемся…');
      }
    };
    S.roomUnsub = room.onPeers(evaluate, e => { if (id === searchId) fail({ type: (e && e.code) || 'room', message: e && e.message }); });
    clearInterval(S.roomTimer);
    S.roomTimer = setInterval(evaluate, 100);        // страховка: не ждём события onPeers после собственных изменений
    evaluate();
  }

  async function search(slots, label, key) {
    resetNet();
    S.nonce = rndHex();
    const id = ++searchId;
    setBusy(true);
    setStatus('Подключаемся…');
    // Транспорт: в артефакте Claude — комната, на GitHub — PeerJS (чит-меню может выбрать вручную)
    const mode = (window.CHEAT && window.CHEAT.transport()) || 'auto';
    const room = mode === 'peerjs' ? null : await getRoom();
    if (id !== searchId) return;
    if (room) { searchRoom(room, key, label, id); return; }
    if (mode === 'claude') { setBusy(false); setStatus('Режим «Claude»: комната артефакта здесь недоступна (открой игру в Claude как зритель артефакта).', 'err'); return; }
    if (typeof Peer === 'undefined') { setBusy(false); setStatus(NO_PEER, 'err'); return; }
    setStatus(label);
    let rot = 0, taken = 0, triedClaim = false;
    try {
      while (id === searchId) {
        // 0) комната из одного слота: сначала пробуем занять его (быстрее на один заход к серверу)
        if (slots.length === 1 && !triedClaim) {
          triedClaim = true;
          try {
            const hp0 = await openPeer(slots[0]);
            if (id !== searchId) { try { hp0.destroy(); } catch (e) { /* ignore */ } return; }
            trackPeer(hp0);
            hostWait(hp0, id);
            return;
          } catch (e) {
            if (!(e && e.type === 'unavailable-id')) throw e;   // слот занят — заходим к тому, кто там ждёт
          }
        }
        // 1) пробуем зайти к тому, кто уже ждёт
        setStatus(label + ' (подключаемся к серверу…)');
        const peer = trackPeer(await openPeer());
        if (id !== searchId) return;
        setStatus(label);
        const conn = await scan(peer, slots, CONNECT_MS);
        if (id !== searchId) return;
        if (conn) {
          const prof = await guestHandshake(conn);
          if (id !== searchId) return;
          if (prof) { acceptConn(conn, 'guest', prof); return; }
          try { conn.close(); } catch (e) { /* ignore */ }
        }
        killPeer(peer);
        // 2) никого нет — занимаем слот и ждём
        try {
          const hp = await openPeer(slots[rot % slots.length]);
          if (id !== searchId) { try { hp.destroy(); } catch (e) { /* ignore */ } return; }
          trackPeer(hp);
          hostWait(hp, id);
          return;
        } catch (e) {
          if (e && e.type === 'unavailable-id') {      // слот только что заняли — пробуем снова
            setStatus(label + ' — слот занят, но соединиться не удаётся (идёт повтор). Проверь VPN/сеть.');
            if (++taken >= 2) { rot++; taken = 0; }
            await sleep(250 + Math.random() * 450);
            continue;
          }
          throw e;
        }
      }
    } catch (e) {
      if (id === searchId) fail(e);
    }
  }

  function hostWait(hp, id) {
    S.hostPeer = hp;
    hp.__onerror = e => { if (id === searchId && !S.conn) fail(e); };
    hp.on('disconnected', () => {
      if (id === searchId && !S.conn) { try { hp.reconnect(); } catch (e) { /* ignore */ } }
    });
    hp.on('connection', conn => {
      conn.__dir = 'in';
      conn.on('data', d => route(conn, d));
    });
  }

  function startRandom() {
    readNick();
    const slots = [];
    for (let i = 0; i < LOBBY_SLOTS; i++) slots.push(APP_ID + '-q' + i);
    search(slots, 'Ищем соперника…', 'random');
  }
  function startRoom() {
    const code = $('pvpCode').value.trim();
    if (!/^\d{5}$/.test(code)) { setStatus('Код комнаты — ровно 5 цифр.', 'err'); return; }
    readNick();
    search([APP_ID + '-r' + code], 'Комната ' + code + ': ждём второго игрока…', 'room:' + code);
  }
  function startBot() {
    readNick();
    cleanupMatch();
    S.nonce = rndHex();
    S.mode = 'bot'; S.role = 'host';
    beginMatch({ nick: 'Shopy', rating: BOT_RATING, rOn: false, skin: BOT_SKIN, bot: true });
  }

  /* ===================== начало матча ===================== */
  function beginMatch(prof) {
    searchId++;                                        // поиск окончен
    closeModal();
    setBusy(false);
    const o = Object.assign({}, prof, { x: 330, y: 332, z: 1, dx: 330, dy: 332, dz: 1, stars: 1, money: 10, badge: false });
    S.opp = o;
    S.ratingActive = S.mode === 'net' && (ratingOn || prof.rOn);   // не меняется, только если выключено у обоих
    S.started = false; S.settled = false; S.decided = false;
    S.pendingEv = null; S.result = null; S.deathWhy = '';
    reset('p');                                        // новая обычная игра (хук NET.reset(true))
    [0, 1500, 4000].forEach(ms => setTimeout(() => sendBadge(o), ms));   // повторы: соперник мог ещё не войти в матч
    S.active = true;
    paused = true;                                     // стоим, пока идёт заставка
    $('menu').style.display = 'none';
    showIntro();
  }

  /** Подтверждение золотой галочки: подпись Ed25519 под одноразовыми значениями этого матча. */
  async function sendBadge(o) {
    const C = window.CHEAT;
    if (S.mode !== 'net' || S.opp !== o || !C || !C.badgeOn() || !o.n) return;
    try {
      const sig = await C.signBadge('shopsim-badge|' + o.n + '|' + S.nonce + '|' + myNick);
      if (S.opp === o && S.conn) send({ t: 'bd', sig });
    } catch (e) { /* Ed25519 не поддерживается браузером */ }
  }

  function refreshIntroBadges() {
    const C = window.CHEAT;
    [['pvpIn0', myBadge()], ['pvpIn1', !!(S.opp && S.opp.badge)]].forEach(([id, on]) => {
      const el = $(id), old = el.querySelector('canvas');
      el.style.color = on ? NICK_GOLD : (id === 'pvpIn0' ? NICK_ME : NICK_OPP);
      if (old) old.remove();
      if (on && C) el.appendChild(C.badgeCanvas(16));
    });
  }

  function drawIcon(cv, sk) {
    const g = cv.getContext('2d');
    g.clearRect(0, 0, 96, 96);
    g.save(); g.scale(3, 3);
    sq(g, 2, 2, sk.c, sk.e, sk.m, sk.g);
    g.restore();
  }

  function showIntro() {
    drawIcon($('pvpIc0'), skin);
    drawIcon($('pvpIc1'), S.opp.skin);
    $('pvpIn0').textContent = myNick;
    $('pvpIn1').textContent = S.opp.nick;
    refreshIntroBadges();
    $('pvpIr0').textContent = '🏆 Рейтинг: ' + myRating;
    $('pvpIr1').textContent = '🏆 Рейтинг: ' + S.opp.rating;
    $('pvpINote').textContent = S.mode === 'bot' ? '🤖 Матч с ботом — рейтинг не меняется'
      : S.ratingActive ? '📈 Победа +' + RATING_STEP + ' · поражение −' + RATING_STEP
        : '📈 Рейтинг не изменится (выключено у обоих)';
    let n = INTRO_SECONDS;
    $('pvpCount').textContent = String(n);
    intro.style.display = 'flex';
    clearInterval(S.introTimer);
    S.introTimer = setInterval(() => {
      n--;
      if (n > 0) { $('pvpCount').textContent = String(n); return; }
      clearInterval(S.introTimer);
      if (S.role === 'guest') {                        // ждём сигнал «go» от хоста
        $('pvpCount').textContent = '…';
      } else {
        if (S.mode === 'net') send({ t: 'go' });
        startGame();
      }
    }, 1000);
  }

  function startGame() {
    if (S.started || !S.active) return;
    clearInterval(S.introTimer);
    intro.style.display = 'none';
    S.started = true;
    S.lastRx = performance.now();
    paused = false;
    if (S.mode === 'net' && S.ratingActive) store.set(KEY_PENDING, '1');
    if (S.mode === 'bot') {
      S.bot = new ShopyBot(botConfig(), { onWin: () => hostDecide('win', 'opp') });
      S.botLast = performance.now();
    }
    clearInterval(S.loop);
    S.loop = setInterval(tick, SEND_MS);
  }

  function botConfig() {
    return { items, GAP, ADS, SPD, SP, TIPS, GOAL, PAT: 20, G, ROOF, L, R, startX: 330 };
  }

  /* ===================== игровой цикл матча ===================== */
  function tick() {
    if (!S.active || !S.started || S.settled) return;
    const now = performance.now();
    if (S.mode === 'bot') {
      let dt = (now - S.botLast) / 1000;
      S.botLast = now;
      if (paused || document.hidden) return;           // с ботом можно ставить на паузу
      S.bot.update(Math.min(dt, 1));
      const b = S.bot, o = S.opp;
      o.x = b.x; o.y = b.y; o.z = 1; o.stars = b.stars; o.money = b.money;
    } else if (S.conn && S.conn.open) {
      send({ t: 's', x: Math.round(p.x * 10) / 10, y: Math.round(p.y * 10) / 10, z: sc, st: stars, m: Math.floor(money) });
      if (now - S.lastRx > STALE_MS) settle('me', 'left');
    }
  }

  function send(msg) {
    try { if (S.conn && S.conn.open) S.conn.send(msg); } catch (e) { /* ignore */ }
  }

  function onData(d) {
    S.lastRx = performance.now();
    switch (d.t) {
      case 's': {
        const o = S.opp;
        if (!o) break;
        if (Number.isFinite(d.x)) o.x = Math.max(0, Math.min(WW, d.x));
        if (Number.isFinite(d.y)) o.y = Math.max(-200, Math.min(G, d.y));
        if (Number.isFinite(d.z)) o.z = Math.max(0.125, Math.min(8, d.z));
        if (Number.isFinite(d.st)) o.stars = Math.max(0, Math.min(5, d.st));
        if (Number.isFinite(d.m)) o.money = Math.max(0, d.m);
        break;
      }
      case 'go':
        if (S.role === 'guest') startGame();
        break;
      case 'bd': {
        const o = S.opp, C = window.CHEAT;
        if (!o || !o.n || o.badge || !C) break;
        C.verifyBadge('shopsim-badge|' + S.nonce + '|' + o.n + '|' + o.nick, d.sig).then(ok => {
          if (ok && S.opp === o) { o.badge = true; refreshIntroBadges(); }
        });
        break;
      }
      case 'ev':
        if (S.role === 'host') hostDecide(d.k === 'win' ? 'win' : 'dead', 'opp');
        break;
      case 'res':
        if (S.role === 'guest') settle(d.w === 'h' ? 'opp' : 'me', d.k === 'win' ? 'win' : 'dead');
        break;
      default: break;
    }
  }

  function onClose(conn) {
    if (conn !== S.conn || S.settled) return;
    if (!S.started) {                                  // соперник пропал на заставке
      cleanupMatch();
      menuShow(true);
      openModal();
      setStatus('Соперник отключился до начала игры.', 'err');
      return;
    }
    settle(S.pendingEv === 'dead' ? 'opp' : 'me', 'left');
  }

  /* ===================== результат ===================== */
  /** Моё событие: я купил «Конец игры» ('win') или проиграл ('dead'). */
  function sendEv(k) {
    S.pendingEv = k;
    if (S.mode === 'bot' || S.role === 'host') hostDecide(k, 'me');
    else send({ t: 'ev', k });
  }

  /** Только у хоста матча (или в матче с ботом): кто был первым. */
  function hostDecide(k, who) {
    if (S.decided || !S.started || S.settled) return;
    S.decided = true;
    const winner = k === 'win' ? who : (who === 'me' ? 'opp' : 'me');
    if (S.mode === 'net') send({ t: 'res', w: winner === 'me' ? 'h' : 'g', k });
    settle(winner, k);
  }

  function settle(winner, kind) {
    if (S.settled) return;
    S.settled = true; S.decided = true;
    store.del(KEY_PENDING);
    let delta = 0;
    if (S.ratingActive) {
      const before = myRating;
      setRating(before + (winner === 'me' ? RATING_STEP : -RATING_STEP));
      delta = myRating - before;
    }
    S.result = { winner, kind, delta, rating: myRating, myWhy: S.deathWhy };
    if (winner === 'me' && S.ratingActive) { try { addCoins(5); S.result.coins = 5; } catch (e) { /* ignore */ } }
    over = winner === 'me' ? 'win' : 'lose';
    if (over === 'lose' && !why) why = S.deathWhy || 'Соперник был быстрее';
    msgT = 0;
    // достижения
    if (winner === 'me') grant(S.mode === 'bot' ? 'shopymaster' : 'firstwin');
    else if (S.mode === 'bot') grant('shopylose');
  }

  /* ===================== уход из матча ===================== */
  function resetNet() {
    searchId++;
    clearInterval(S.introTimer);
    clearInterval(S.loop);
    S.loop = null;
    const ps = S.peers;
    S.peers = [];
    setTimeout(() => ps.forEach(q => { try { q.destroy(); } catch (e) { /* ignore */ } }), 400);
    clearInterval(S.roomTimer);
    if (S.roomUnsub) { try { S.roomUnsub(); } catch (e) { /* ignore */ } S.roomUnsub = null; }
    if (S.room) { try { S.room.presence({ q: null, to: null, lock: null, hi: null, s: null, e: null }).catch(() => {}); } catch (e) { /* ignore */ } S.room = null; }
    S.conn = null; S.hostPeer = null;
  }

  /** Полная очистка матча. Если ушли посреди матча с рейтингом — засчитываем поражение. */
  function cleanupMatch() {
    if (S.active && S.started && !S.settled && S.mode === 'net') {
      if (S.ratingActive) setRating(myRating - RATING_STEP);
      send({ t: 'bye' });
    }
    store.del(KEY_PENDING);
    resetNet();
    intro.style.display = 'none';
    S.active = false; S.started = false; S.settled = false; S.decided = false;
    S.pendingEv = null; S.opp = null; S.result = null; S.bot = null;
    S.mode = null; S.role = null;
    const rs = $('rs');
    if (rs) rs.textContent = '🔄 Ресет (R)';
  }

  /* ===================== рисование ===================== */
  function label(g, text, cx, y, color, badge) {
    g.save();
    g.textAlign = 'center';
    g.font = 'bold 11px system-ui';
    g.lineWidth = 3;
    g.strokeStyle = 'rgba(0,0,0,.65)';
    g.strokeText(text, cx, y);
    g.fillStyle = color;
    g.fillText(text, cx, y);
    if (badge && window.CHEAT) window.CHEAT.drawBadge(g, cx + g.measureText(text).width / 2 + 8, y - 4, 6.5);
    g.restore();
  }

  /** Цвета ников: соперник белый, ты зелёный, обладатель золотой галочки — золотой (виден всем). */
  const NICK_GOLD = '#ffcc1a', NICK_ME = '#4cff72', NICK_OPP = '#ffffff';
  const nickColor = o => (o.badge ? NICK_GOLD : NICK_OPP);
  const myNickColor = () => (myBadge() ? NICK_GOLD : NICK_ME);

  function drawOpp(g) {
    const o = S.opp;
    if (!o || !(S.started || S.settled)) return;
    o.dx += (o.x - o.dx) * 0.4;
    o.dy += (o.y - o.dy) * 0.4;
    o.dz += (o.z - o.dz) * 0.3;
    g.save();
    g.translate(o.dx, o.dy);
    g.scale(o.dz, o.dz);
    sq(g, 0, 0, o.skin.c, o.skin.e, o.skin.m, o.skin.g);
    g.restore();
    if (!noNicks) {
      label(g, o.nick, o.dx + 14 * o.dz, o.dy - 6, nickColor(o), o.badge);
      label(g, myNick, p.x + p.w / 2, p.y - 6, myNickColor(), myBadge());
    }
  }

  function drawHud(g) {
    const o = S.opp;
    if (!o || !(S.started || S.settled)) return;
    g.save();
    const x0 = 662, y0 = 6, w = 232, h = 46;
    g.fillStyle = 'rgba(0,0,0,.65)';
    g.fillRect(x0, y0, w, h);
    g.save(); g.translate(x0 + 8, y0 + 9); sq(g, 0, 0, o.skin.c, o.skin.e, o.skin.m, o.skin.g); g.restore();
    g.textAlign = 'left';
    g.font = 'bold 13px system-ui';
    g.fillStyle = nickColor(o);
    const nt = (o.bot ? '🤖 ' : '') + o.nick;
    g.fillText(nt, x0 + 44, y0 + 18);
    if (o.badge && window.CHEAT) window.CHEAT.drawBadge(g, x0 + 44 + g.measureText(nt).width + 10, y0 + 13, 7);
    g.font = '11.5px system-ui';
    g.fillStyle = '#fff';
    g.fillText('🏆 ' + o.rating + '   ★' + o.stars.toFixed(1) + '   💰 $' + Math.floor(o.money), x0 + 44, y0 + 36);
    // стрелка, если соперник за краем экрана
    const sx = o.dx + 14 * o.dz - cam;
    if (sx < 0 || sx > 900) {
      const left = sx < 0, txt = left ? '◀ ' + o.nick : o.nick + ' ▶';
      g.font = 'bold 12px system-ui';
      const tw = g.measureText(txt).width + 14;
      const bx = left ? 6 : 894 - tw;
      g.fillStyle = 'rgba(0,0,0,.65)';
      g.fillRect(bx, 300, tw, 22);
      g.fillStyle = '#ffd23f';
      g.fillText(txt, bx + 7, 315);
    }
    g.restore();
  }

  function signed(n) { return n > 0 ? '+' + n : n < 0 ? '−' + (-n) : '±0'; }

  function drawOver(g) {
    const r = S.result, o = S.opp;
    if (!r || !o) return;
    const win = r.winner === 'me';
    g.fillStyle = '#fff';
    g.textAlign = 'center';
    g.font = 'bold 36px system-ui';
    g.fillText(win ? '🏆 Ты победил!' : '💀 Ты проиграл', 450, 165);
    g.font = '16px system-ui';
    let reason;
    if (r.kind === 'win') reason = win ? 'Ты первым купил «Конец игры»!' : o.nick + ' первым купил «Конец игры»';
    else if (r.kind === 'left') reason = win ? o.nick + ' покинул игру' : 'Ты покинул игру';
    else reason = win ? o.nick + ' выбыл из игры' : 'Ты выбыл: ' + (r.myWhy || why);
    g.fillText(reason, 450, 205);
    let rt;
    if (S.mode === 'bot') rt = '🤖 Матч с ботом — рейтинг не меняется (🏆 ' + myRating + ')';
    else if (S.ratingActive) rt = '🏆 Рейтинг: ' + r.rating + ' (' + signed(r.delta) + ')';
    else rt = '📈 Рейтинг не изменился (выключен у обоих игроков)';
    g.fillText(rt, 450, 235);
    g.fillText('⏱ ' + Math.floor(tm / 60) + ':' + String(Math.floor(tm % 60)).padStart(2, '0'), 450, 262);
    let yy = 292;
    if (r.coins) { g.fillText('🪙 +' + r.coins + ' монет', 450, yy); yy += 30; }
    g.fillText('R или кнопка внизу — в меню', 450, yy);
    const rs = $('rs');
    if (rs) rs.textContent = '🚪 В меню (R)';
  }

  /* ===================== публичные хуки для game.js ===================== */
  window.PVP = {
    get active() { return S.active; },
    /** Игра идёт «вживую» по сети: пауза невозможна. */
    live() { return S.active && S.started && !S.settled && S.mode === 'net'; },
    /** Заставка «VS»: игра обязана стоять. */
    hold() { return S.active && !S.started && !S.settled; },
    /** Вызывается из reset(): flag === true — старт матча, иначе обычная игра. */
    reset(flag) {
      if (flag) { S.active = true; return; }
      if (S.active) cleanupMatch();
    },
    /** Вызывается из lose(): мой магазин закрылся. */
    onLose(r) {
      if (!S.active || !S.started || S.settled || S.pendingEv) return;
      S.deathWhy = r;
      sendEv('dead');
    },
    /** Клавиша 9 в правом магазине. */
    buyEnd() {
      if (!S.started || S.settled || S.pendingEv) return;
      if (stars >= 5 && money >= GOAL) {
        money -= GOAL;
        say('🏁 Покупаем «Конец игры»…');
        sendEv('win');
      } else {
        say('Чтобы закончить игру нужно ★5 и $' + GOAL + ' (сейчас ★' + stars.toFixed(1) + ', $' + Math.floor(money) + ')');
      }
    },
    /** R / «В меню» после конца матча. */
    toMenu() {
      if (!over) return;
      reset(false);
      menuShow(true);
    },
    /** Вызывается из menuShow(). */
    menu() {
      const inMatch = S.active && S.started && !S.settled;
      leaveBtn.style.display = inMatch ? 'inline-block' : 'none';
      if (inMatch) $('nm').style.display = 'none';
      $('altBtn').disabled = inMatch;
      $('pvpBtn').disabled = inMatch;
    },
    drawOpp, drawHud, drawOver
  };

  /* ===================== события интерфейса ===================== */
  $('pvpBtn').onclick = () => openModal();
  $('pvpClose').onclick = closeModal;
  $('pvpCancel').onclick = () => { resetNet(); setBusy(false); setStatus('Поиск отменён.'); };
  $('pvpRate').onclick = () => {
    ratingOn = !ratingOn;
    store.set(KEY_RATE_ON, ratingOn ? '1' : '0');
    refreshRateBtn();
  };
  $('pvpPlay').onclick = startRandom;
  $('pvpRoom').onclick = startRoom;
  $('pvpBot').onclick = startBot;
  $('pvpRand').onclick = () => { $('pvpCode').value = String(10000 + Math.floor(Math.random() * 90000)); };
  $('pvpCode').addEventListener('input', e => { e.target.value = e.target.value.replace(/\D/g, '').slice(0, 5); });
  leaveBtn.onclick = () => {
    const warn = S.mode === 'net' && S.ratingActive;
    if (warn && !confirm('Покинуть матч? Это засчитается как поражение (−' + RATING_STEP + ' к рейтингу).')) return;
    reset(false);
    menuShow(true);
  };

  // Клавиши внутри окна не должны доходить до игры (R, E, цифры, WASD…).
  ['keydown', 'keyup'].forEach(ev => modal.addEventListener(ev, e => {
    e.stopPropagation();
    if (ev === 'keydown') {
      if (e.key === 'Escape') {
        if ($('pvpCancel').style.display !== 'none') $('pvpCancel').click(); else closeModal();
      } else if (e.key === 'Enter') {
        if (e.target.id === 'pvpCode') startRoom(); else if (e.target.id === 'pvpNick') startRandom();
      }
    }
  }));

  refreshRatingLabels();
})();
</script>
<script>
const cv=document.getElementById('c'),x=cv.getContext('2d'),G=360;
const NET=window.PVP||null; /* соревновательный режим, см. js/multiplayer.js */
const items=[
 {n:'Яблоко',buy:5,out:8,sell:10,c:'#d62828'},
 {n:'Морковка',buy:50,out:55,sell:60,c:'#f77f00'},
 {n:'Молоко',buy:100,out:110,sell:125,c:'#dff3ff'},
 {n:'Сыр',buy:500,out:550,sell:600,c:'#ffd23f'},
 {n:'Меч',buy:1000,out:1100,sell:1250,c:'#b0c4de'}];
const GOAL=10000,SPD=[50,150,400,1000,2500],ADS=[20,50,100,200,400,800,1500,3000,6000,8000],GAP=[5,4.5,4,3.5,3,2.5,2,1.5,1,0.5,0];let PAT=20,hard=false,kid=false;
const inv=[0,0,0,0,0],bad=[0,0,0,0,0];let money=10,ad=0,stars=1,bet=0,spin=null,msg='',msgT=0,over=null,why='',paused=true;
let cust=null,wait=GAP[0],last=performance.now();
const L={x:30,w:250},R={x:620,w:250},C={x:930,w:250},K={x:1240,w:250},M={x:1550,w:250},ROOF=240,WW=1810;let cam=0,clicks=0,bump=0,tm=0,spd=0;const BLK={x:K.x+105,y:250,w:40,h:26};
const plats=[{x:L.x,y:ROOF,w:L.w},{x:R.x,y:ROOF,w:R.w},{x:C.x,y:ROOF,w:C.w},{x:K.x,y:ROOF,w:K.w},{x:M.x,y:ROOF,w:M.w}];
const p={x:330,y:G-28,w:28,h:28,vx:0,vy:0,on:false};
const keys={};
const COLS=['#ffffff','#ff595e','#ff1744','#ff924c','#ff6d00','#ffca3a','#ffeb3b','#c6ff00','#00ff00','#8ac926','#5aa84a','#00e676','#2ec4b6','#18ffff','#1982c4','#2979ff','#6a4c93','#d500f9','#ff7bbf','#f48fb1','#795548','#9aa0a6','#111111'];
const EYES=['Обычные','Большие','Сонные','Злые','Циклоп','Весёлые','Улыбка','Слеза','Удивлённые','Подмигивание','Влюблённые','Крестики','Крутой','Крипер','Пустое','Демон','Прямой рот','22GD','Волшебник','Ведьма','Младенец','Грустный','Слеер','Череп','Богатый','Зельевар','Звёзды в глазах','Перевёрнутое лицо','Подрывник','Угрюмый','Сонный','Добрый','Магазин','Робот','Мастер','Победитель','Хакер','Сундук','Шахматная фигура','Кот','Везунчик','Лудоман'];
let hardBeaten=false;
let beaten=false;
let skin={c:'#ffffff',e:0,m:true,g:null};

const G8=['########','#......#','#.#..#.#','#......#','#.#..#.#','#.####.#','#......#','########'];
function g8(c,px,py,mouth){G8.forEach((row,r)=>{for(let q=0;q<8;q++){if(row[q]!=='#')continue;const m=(r==4&&(q==2||q==5))||(r==5&&q>=2&&q<=5);if(m!==mouth)continue;c.fillRect(px+q*3.5-.25,py+r*3.5-.25,4,4)}})}
function chessPiece(c,px,py,col,mo,col2){
 let f=col;if(col2){const g=c.createLinearGradient(px,py,px+28,py+28);g.addColorStop(0,col);g.addColorStop(1,col2);f=g}
 const X=a=>px+a,Y=a=>py+a;
 const shapes=mo?[
  q=>q.rect(X(12.5),Y(2),3,6.5),q=>q.rect(X(10.3),Y(3.8),7.4,2.6),
  q=>q.ellipse(X(14),Y(12.5),7,5,0,0,7),q=>q.rect(X(8),Y(16.5),12,2.6),
  q=>{q.moveTo(X(9.5),Y(19));q.lineTo(X(18.5),Y(19));q.lineTo(X(22),Y(24));q.lineTo(X(6),Y(24));q.closePath()},
  q=>q.rect(X(4),Y(24),20,3)]
 :[
  q=>q.arc(X(14),Y(8),5,0,7),q=>q.rect(X(9),Y(12.5),10,3),
  q=>{q.moveTo(X(11),Y(15.5));q.lineTo(X(17),Y(15.5));q.lineTo(X(20.5),Y(24));q.lineTo(X(7.5),Y(24));q.closePath()},
  q=>q.rect(X(5),Y(24),18,3)];
 const paths=shapes.map(fn=>{const q=new Path2D();fn(q);return q});
 c.save();c.lineJoin='round';c.strokeStyle='#222';c.lineWidth=4;paths.forEach(q=>c.stroke(q));c.fillStyle=f;paths.forEach(q=>c.fill(q));c.restore()}
function sq(c,px,py,col,es,mo=true,col2=null){
 if(es==38){chessPiece(c,px,py,col,mo,col2);return}
 if(col2){const g=c.createLinearGradient(px,py,px+28,py+28);g.addColorStop(0,col);g.addColorStop(1,col2);c.fillStyle=g}else c.fillStyle=col;c.fillRect(px,py,28,28);c.strokeStyle='#222';c.lineWidth=2;c.strokeRect(px,py,28,28);
 const lum=q=>parseInt(q.slice(1,3),16)*.3+parseInt(q.slice(3,5),16)*.6+parseInt(q.slice(5,7),16)*.1;const h=col2?(lum(col)+lum(col2))/2:lum(col);
 const ec=h<90?'#fff':'#111';
 const X=a=>px+a,Y=a=>py+a,P=Math.PI;
 const arc=(cx,cy,r,a,b)=>{c.beginPath();c.arc(X(cx),Y(cy),r,a,b);c.stroke()};
 const heart=(cx,cy)=>{c.beginPath();c.moveTo(X(cx),Y(cy+4));c.bezierCurveTo(X(cx-7),Y(cy-2),X(cx-2),Y(cy-6),X(cx),Y(cy-1));c.bezierCurveTo(X(cx+2),Y(cy-6),X(cx+7),Y(cy-2),X(cx),Y(cy+4));c.fill()};
 const cr=(a,b,w,h2)=>c.fillRect(X(5+a*3.04),Y(5.8+b*3.04),w*3.04,h2*3.04);
 const ink=()=>{c.fillStyle=ec;c.strokeStyle=ec;c.lineWidth=2};
 const dots=()=>{c.fillRect(X(7),Y(8),4,6);c.fillRect(X(17),Y(8),4,6)};
 ink();
 if(es==0||es==6||es==7||es==16)dots();
 else if(es==1){[9,19].forEach(a=>{c.fillStyle='#fff';c.beginPath();c.arc(X(a),Y(11),4.5,0,7);c.fill();c.strokeStyle='#222';c.lineWidth=1;c.stroke();c.fillStyle='#111';c.beginPath();c.arc(X(a+1),Y(11),2,0,7);c.fill()})}
 else if(es==2){c.fillRect(X(6),Y(11),6,2);c.fillRect(X(16),Y(11),6,2)}
 else if(es==3){c.fillRect(X(7),Y(11),3,3);c.fillRect(X(18),Y(11),3,3);c.beginPath();c.moveTo(X(5),Y(6));c.lineTo(X(12),Y(9));c.moveTo(X(23),Y(6));c.lineTo(X(16),Y(9));c.stroke()}
 else if(es==4){c.fillStyle='#fff';c.beginPath();c.arc(X(14),Y(11),6,0,7);c.fill();c.strokeStyle='#222';c.lineWidth=1;c.stroke();c.fillStyle='#111';c.beginPath();c.arc(X(14),Y(11),3,0,7);c.fill()}
 else if(es==5){arc(9,13,3,P,0);arc(19,13,3,P,0)}
 else if(es==8){c.beginPath();c.arc(X(9),Y(9),3,0,7);c.stroke();c.beginPath();c.arc(X(19),Y(9),3,0,7);c.stroke()}
 else if(es==9){c.fillRect(X(7),Y(8),4,6);c.fillRect(X(16),Y(11),6,2)}
 else if(es==10){c.fillStyle='#e63946';heart(9,10);heart(19,10)}
 else if(es==11){[9,19].forEach(a=>{c.beginPath();c.moveTo(X(a-3),Y(7));c.lineTo(X(a+3),Y(13));c.moveTo(X(a+3),Y(7));c.lineTo(X(a-3),Y(13));c.stroke()})}
 else if(es==12){c.fillStyle='#111';c.fillRect(X(3),Y(7),10,7);c.fillRect(X(15),Y(7),10,7);c.fillRect(X(13),Y(9),2,2)}
 else if(es==15){c.fillStyle='#7a0000';c.beginPath();c.moveTo(X(1),Y(1));c.lineTo(X(8),Y(1));c.lineTo(X(1),Y(9));c.fill();c.beginPath();c.moveTo(X(27),Y(1));c.lineTo(X(20),Y(1));c.lineTo(X(27),Y(9));c.fill();
  c.fillStyle='#ff1f1f';c.beginPath();c.moveTo(X(4),Y(9));c.lineTo(X(12),Y(12));c.lineTo(X(11),Y(15));c.lineTo(X(5),Y(12));c.fill();c.beginPath();c.moveTo(X(24),Y(9));c.lineTo(X(16),Y(12));c.lineTo(X(17),Y(15));c.lineTo(X(23),Y(12));c.fill()}
 else if(es==17){c.fillStyle=ec;g8(c,px,py,false)}
 else if(es==18){c.fillStyle='#3a3aa8';c.beginPath();c.moveTo(X(14),Y(0));c.lineTo(X(5),Y(10));c.lineTo(X(23),Y(10));c.closePath();c.fill();c.fillStyle='#24246e';c.fillRect(X(3),Y(10),22,2.5);c.fillStyle='#ffd400';c.beginPath();c.arc(X(14),Y(6),1.6,0,7);c.fill();c.fillStyle=ec;c.fillRect(X(7),Y(14),4,4);c.fillRect(X(17),Y(14),4,4);c.fillStyle='#f4f4f4';c.beginPath();c.moveTo(X(5),Y(21));c.lineTo(X(23),Y(21));c.lineTo(X(14),Y(28));c.closePath();c.fill();c.strokeStyle='#999';c.lineWidth=1;c.stroke()}
 else if(es==19){c.fillStyle='#1c1c1c';c.beginPath();c.moveTo(X(14),Y(0));c.lineTo(X(6),Y(9));c.lineTo(X(22),Y(9));c.closePath();c.fill();c.fillRect(X(2),Y(9),24,2.5);c.fillStyle='#7a2fd0';c.fillRect(X(8),Y(7),12,2);c.fillStyle='#39ff14';c.fillRect(X(7),Y(13),4,4);c.fillRect(X(17),Y(13),4,4);c.fillStyle='#3a9a1a';c.beginPath();c.arc(X(19),Y(19),1.4,0,7);c.fill()}
 else if(es==20){[9,19].forEach(a=>{c.fillStyle='#fff';c.beginPath();c.arc(X(a),Y(12),4.5,0,7);c.fill();c.strokeStyle='#222';c.lineWidth=1;c.stroke();c.fillStyle='#111';c.beginPath();c.arc(X(a),Y(12.5),2.2,0,7);c.fill()});c.strokeStyle='#8a5a2b';c.lineWidth=2;c.beginPath();c.arc(X(14),Y(3),3,Math.PI*.2,Math.PI*1.7);c.stroke();c.fillStyle='#ff9ab0';c.beginPath();c.arc(X(4.5),Y(19),2.2,0,7);c.fill();c.beginPath();c.arc(X(23.5),Y(19),2.2,0,7);c.fill()}
 else if(es==21){c.fillRect(X(7),Y(10),4,5);c.fillRect(X(17),Y(10),4,5);c.lineWidth=2;c.beginPath();c.moveTo(X(5),Y(8));c.lineTo(X(11),Y(5.5));c.moveTo(X(23),Y(8));c.lineTo(X(17),Y(5.5));c.stroke();c.fillStyle='#4aa3ff';c.fillRect(X(7),Y(16),2,8);c.fillRect(X(19),Y(16),2,8);c.beginPath();c.arc(X(8),Y(25),1.6,0,7);c.fill();c.beginPath();c.arc(X(20),Y(25),1.6,0,7);c.fill()}
 else if(es==27){c.save();c.translate(px+14,py+14);c.rotate(Math.PI);c.translate(-(px+14),-(py+14));dots();c.restore()}
 else if(es==28){dots();c.fillStyle='#111';c.beginPath();c.arc(X(14),Y(5.2),3.2,0,7);c.fill();c.strokeStyle='#8a5a2b';c.lineWidth=1.2;c.beginPath();c.moveTo(X(15.6),Y(2.8));c.lineTo(X(18),Y(1.6));c.stroke();c.fillStyle='#ff8a00';c.beginPath();c.arc(X(18.3),Y(1.5),1.3,0,7);c.fill()}
 else if(es==29){c.fillRect(X(7),Y(11),4,3);c.fillRect(X(17),Y(11),4,3);c.lineWidth=2.4;c.beginPath();c.moveTo(X(5),Y(8));c.lineTo(X(12),Y(10));c.moveTo(X(23),Y(8));c.lineTo(X(16),Y(10));c.stroke()}
 else if(es==30){c.lineWidth=2;c.beginPath();c.arc(X(9),Y(11),3,.2,Math.PI-.2);c.stroke();c.beginPath();c.arc(X(19),Y(11),3,.2,Math.PI-.2);c.stroke();c.lineWidth=1.4;c.beginPath();c.moveTo(X(18),Y(3));c.lineTo(X(22),Y(3));c.lineTo(X(18),Y(6.5));c.lineTo(X(22),Y(6.5));c.stroke()}
 else if(es==31){c.lineWidth=2;c.beginPath();c.arc(X(9),Y(13),3,Math.PI,0);c.stroke();c.beginPath();c.arc(X(19),Y(13),3,Math.PI,0);c.stroke();c.strokeStyle='#ffd23f';c.lineWidth=1.6;c.beginPath();c.ellipse(X(14),Y(2.6),7,2,0,0,7);c.stroke();c.fillStyle='rgba(255,130,160,.6)';c.beginPath();c.arc(X(4.5),Y(17),2.2,0,7);c.fill();c.beginPath();c.arc(X(23.5),Y(17),2.2,0,7);c.fill()}
 else if(es==24){c.save();[9,19].forEach(a=>{c.fillStyle='#ffd23f';c.strokeStyle='#8a6a00';c.lineWidth=1;c.beginPath();c.arc(X(a),Y(11),4.8,0,7);c.fill();c.stroke();c.fillStyle='#7a5a00';c.font='bold 8px system-ui';c.textAlign='center';c.fillText('$',X(a),Y(13.8))});c.restore()}
 else if(es==25){c.save();c.fillStyle='#5a3a1a';c.fillRect(X(2),Y(9.6),24,2.2);[8.5,19.5].forEach(a=>{c.fillStyle='#7a4a1a';c.beginPath();c.arc(X(a),Y(11),5.2,0,7);c.fill();c.fillStyle='#7cfc00';c.beginPath();c.arc(X(a),Y(11),3.8,0,7);c.fill();c.fillStyle='rgba(255,255,255,.75)';c.beginPath();c.arc(X(a-1.2),Y(9.8),1.1,0,7);c.fill()});c.fillStyle='rgba(190,120,255,.9)';[[7,5,1.6],[11,2.8,1.1],[20,4.5,1.4]].forEach(([a,b,r])=>{c.beginPath();c.arc(X(a),Y(b),r,0,7);c.fill()});c.restore()}
 else if(es==26){c.save();c.fillStyle='#ffd23f';c.strokeStyle='#b8860b';c.lineWidth=1;[9,19].forEach(a=>{c.beginPath();for(let k=0;k<10;k++){const ang=-Math.PI/2+k*Math.PI/5,rad=k%2?2.2:5.4,xx=X(a)+Math.cos(ang)*rad,yy=Y(11)+Math.sin(ang)*rad;k?c.lineTo(xx,yy):c.moveTo(xx,yy)}c.closePath();c.fill();c.stroke()});c.fillStyle='#fff';[[4,5],[24,6]].forEach(([a,b])=>{c.fillRect(X(a)-.5,Y(b)-2.5,1,5);c.fillRect(X(a)-2.5,Y(b)-.5,5,1)});c.restore()}
 else if(es==23){c.fillStyle='#f4f4f0';c.strokeStyle='#222';c.lineWidth=1.2;c.beginPath();c.ellipse(X(14),Y(11.5),10,9.5,0,0,7);c.fill();c.stroke();c.fillStyle='#111';c.beginPath();c.ellipse(X(10),Y(11.5),2.8,3.2,0,0,7);c.fill();c.beginPath();c.ellipse(X(18),Y(11.5),2.8,3.2,0,0,7);c.fill();c.beginPath();c.moveTo(X(14),Y(14.5));c.lineTo(X(12.6),Y(17));c.lineTo(X(15.4),Y(17));c.closePath();c.fill()}
 else if(es==32){c.save();for(let k=0;k<6;k++){c.fillStyle=k%2?'#ffffff':'#e63946';c.fillRect(X(2+k*4),Y(2),4,5);c.beginPath();c.arc(X(4+k*4),Y(7),2,0,P);c.fill()}c.strokeStyle='#222';c.lineWidth=1;c.strokeRect(X(2),Y(2),24,5);c.fillStyle=ec;c.fillRect(X(8),Y(12),3,5);c.fillRect(X(17),Y(12),3,5);c.restore()}
 else if(es==33){c.save();c.fillStyle='#111';c.fillRect(X(5),Y(7),8,8);c.fillRect(X(15),Y(7),8,8);c.fillStyle='#4de1ff';c.fillRect(X(6),Y(8),6,6);c.fillRect(X(16),Y(8),6,6);c.fillStyle='#ffffff';c.fillRect(X(7),Y(9),2,2);c.fillRect(X(17),Y(9),2,2);c.strokeStyle='#555';c.lineWidth=1.5;c.beginPath();c.moveTo(X(14),Y(3.5));c.lineTo(X(14),Y(8));c.stroke();c.fillStyle='#ff3b3b';c.beginPath();c.arc(X(14),Y(2.4),1.9,0,7);c.fill();c.restore()}
 else if(es==34){c.save();c.fillStyle='#ffd23f';c.strokeStyle='#b8860b';c.lineWidth=1;c.beginPath();c.moveTo(X(4),Y(10));c.lineTo(X(4),Y(3));c.lineTo(X(9),Y(6.5));c.lineTo(X(14),Y(1));c.lineTo(X(19),Y(6.5));c.lineTo(X(24),Y(3));c.lineTo(X(24),Y(10));c.closePath();c.fill();c.stroke();c.fillStyle='#e63946';c.beginPath();c.arc(X(14),Y(7),1.3,0,7);c.fill();c.fillStyle=ec;c.fillRect(X(7),Y(13),4,4);c.fillRect(X(17),Y(13),4,4);c.restore()}
 else if(es==35){c.save();c.lineWidth=2;c.strokeStyle=ec;c.beginPath();c.arc(X(9),Y(15),3,P,0);c.stroke();c.beginPath();c.arc(X(19),Y(15),3,P,0);c.stroke();c.fillStyle='#ffd23f';c.strokeStyle='#b8860b';c.lineWidth=1;c.beginPath();c.moveTo(X(10),Y(1));c.lineTo(X(18),Y(1));c.lineTo(X(16.5),Y(6));c.lineTo(X(11.5),Y(6));c.closePath();c.fill();c.stroke();c.fillRect(X(13.2),Y(6),1.6,2.2);c.fillRect(X(11.5),Y(8.2),5,1.4);c.strokeRect(X(11.5),Y(8.2),5,1.4);c.restore()}
 else if(es==36){c.save();c.fillStyle='#111';c.fillRect(X(3),Y(8),22,8);c.fillStyle='#39ff14';c.fillRect(X(6),Y(10),4,4);c.fillRect(X(18),Y(10),4,4);c.fillStyle='#0a8f08';c.fillRect(X(11),Y(11.5),6,1);c.restore()}
 else if(es==22){const w2=col2||'#ffffff';
  if(mo){c.fillStyle=col;c.fillRect(px,py,28,28);c.strokeStyle='#222';c.lineWidth=2;c.strokeRect(px,py,28,28);c.fillStyle=w2;c.fillRect(px+6.6,py+6.5,14.9,14.9)}
  c.strokeStyle='#111';c.lineWidth=1.5;c.strokeRect(px+7.3,py+7.2,13.5,13.5);
  if(mo){c.fillStyle=w2;c.beginPath();if(c.roundRect)c.roundRect(px+10.4,py+10.3,7.4,7.4,1.6);else c.rect(px+10.4,py+10.3,7.4,7.4);c.fill();c.lineWidth=1.5;c.stroke()}}
 else if(es==37){c.save();c.fillStyle='#c9a227';c.strokeStyle='#7a5a00';c.lineWidth=1;[3,22].forEach(a=>{c.fillRect(X(a),Y(0),3,28);c.strokeRect(X(a),Y(0),3,28)});c.fillStyle='#3a2a10';c.fillRect(X(0),Y(12.6),28,1.8);c.fillStyle=ec;c.fillRect(X(9),Y(5),3,5);c.fillRect(X(16),Y(5),3,5);c.restore()}
 else if(es==39){c.save();c.lineJoin='round';[[2,11,3,1,11,5,4.6,8,4.8,3.8,8.2,5.5],[26,11,25,1,17,5,23.4,8,23.2,3.8,19.8,5.5]].forEach(t=>{c.fillStyle='rgba(0,0,0,.2)';c.strokeStyle='#222';c.lineWidth=1.2;c.beginPath();c.moveTo(X(t[0]),Y(t[1]));c.lineTo(X(t[2]),Y(t[3]));c.lineTo(X(t[4]),Y(t[5]));c.closePath();c.fill();c.stroke();c.fillStyle='#ff9ab0';c.beginPath();c.moveTo(X(t[6]),Y(t[7]));c.lineTo(X(t[8]),Y(t[9]));c.lineTo(X(t[10]),Y(t[11]));c.closePath();c.fill()});
  [9,19].forEach(a=>{c.fillStyle='#c6ff00';c.strokeStyle='#222';c.lineWidth=1;c.beginPath();c.ellipse(X(a),Y(13),3.4,3.8,0,0,7);c.fill();c.stroke();c.fillStyle='#111';c.beginPath();c.ellipse(X(a),Y(13),.9,3.2,0,0,7);c.fill()});
  c.fillStyle='#ff7bbf';c.beginPath();c.moveTo(X(12.3),Y(17.6));c.lineTo(X(15.7),Y(17.6));c.lineTo(X(14),Y(19.6));c.closePath();c.fill();
  c.strokeStyle=ec;c.lineWidth=1;c.beginPath();[[2,18,8,19],[2,22,8,21],[26,18,20,19],[26,22,20,21]].forEach(w=>{c.moveTo(X(w[0]),Y(w[1]));c.lineTo(X(w[2]),Y(w[3]))});c.stroke();c.restore()}
 else if(es==40){arc(9,14,3,P,0);arc(19,14,3,P,0);c.save();[[-2.1,0],[2.1,0],[0,-2.1],[0,2.1]].forEach(o=>{c.fillStyle='#2ecc40';c.strokeStyle='#0a6b1a';c.lineWidth=.8;c.beginPath();c.arc(X(14+o[0]),Y(4.6+o[1]),2.2,0,7);c.fill();c.stroke()});c.fillStyle='rgba(255,130,160,.6)';c.beginPath();c.arc(X(4.5),Y(18),2.2,0,7);c.fill();c.beginPath();c.arc(X(23.5),Y(18),2.2,0,7);c.fill();c.restore()}
 else if(es==41){c.save();[[4,6],[15,6]].forEach(d=>{c.fillStyle='#fff';c.strokeStyle='#222';c.lineWidth=1;c.fillRect(X(d[0]),Y(d[1]),9,9);c.strokeRect(X(d[0]),Y(d[1]),9,9);c.fillStyle='#111';[2,4.5,7].forEach(yy=>{[2.3,6.7].forEach(xx=>{c.beginPath();c.arc(X(d[0]+xx),Y(d[1]+yy),.85,0,7);c.fill()})})});c.restore()}
 else if(es==14){}
 else{cr(0,0,2,2);cr(4,0,2,2)}
 if(es==7){c.fillStyle='#4aa3ff';c.fillRect(X(6),Y(15),2,5)}
 if(!mo)return;
 ink();
 if(es==0)arc(14,18,4,.2,P-.2);
 else if(es==2){c.beginPath();c.ellipse(X(14),Y(21),2.5,3,0,0,7);c.fill()}
 else if(es==3||es==7)arc(14,25,5,P+.25,-.25);
 else if(es==4)arc(14,18,6,.2,P-.2);
 else if(es==5){c.beginPath();c.arc(X(14),Y(17),6,0,P);c.closePath();c.fill()}
 else if(es==6||es==9)arc(14,16,6,.15,P-.15);
 else if(es==1||es==8){c.beginPath();c.ellipse(X(14),Y(20),3,4,0,0,7);c.fill()}
 else if(es==10)arc(14,17,5,.15,P-.15);
 else if(es==11)c.fillRect(X(10),Y(20),8,2);
 else if(es==16)c.fillRect(X(8),Y(20),12,2);
 else if(es==12)arc(14,18,5,.15,P-.15);
 else if(es==15){c.fillStyle='#111';c.beginPath();c.moveTo(X(6),Y(19));c.lineTo(X(22),Y(19));c.lineTo(X(19),Y(25));c.lineTo(X(9),Y(25));c.fill();c.fillStyle='#fff';c.beginPath();c.moveTo(X(8),Y(19));c.lineTo(X(11.5),Y(19));c.lineTo(X(9.5),Y(23.5));c.fill();c.beginPath();c.moveTo(X(16.5),Y(19));c.lineTo(X(20),Y(19));c.lineTo(X(18.5),Y(23.5));c.fill()}
 else if(es==17)g8(c,px,py,true)
 else if(es==18)arc(14,19,3,.15,P-.15)
 else if(es==19){c.beginPath();c.moveTo(X(8),Y(21));c.lineTo(X(12),Y(23.5));c.lineTo(X(16),Y(21));c.lineTo(X(20),Y(23.5));c.stroke()}
 else if(es==20){c.fillStyle='#4fc3f7';c.beginPath();c.ellipse(X(14),Y(21),6,3.2,0,0,7);c.fill();c.fillStyle='#ff9ab0';c.beginPath();c.arc(X(14),Y(21),2.2,0,7);c.fill();c.strokeStyle='#ff7bbf';c.lineWidth=1.6;c.beginPath();c.arc(X(14),Y(25.2),2.2,0,7);c.stroke()}
 else if(es==21)arc(14,26,6,Math.PI+.25,-.25)
 else if(es==27){c.save();c.translate(px+14,py+14);c.rotate(Math.PI);c.translate(-(px+14),-(py+14));arc(14,18,4,.2,P-.2);c.restore()}
 else if(es==28)arc(14,17,5,.15,P-.15)
 else if(es==29)arc(14,25,5,P+.25,-.25)
 else if(es==30){c.beginPath();c.ellipse(X(14),Y(20),2,2.6,0,0,7);c.fill()}
 else if(es==31)arc(14,18,5,.2,P-.2)
 else if(es==24){c.beginPath();c.arc(X(14),Y(17),5.5,.15,Math.PI-.15);c.stroke();c.fillStyle='#ffd23f';c.fillRect(X(16.8),Y(20.6),2.4,2.6)}
 else if(es==25)arc(14,19,4,.2,P-.2)
 else if(es==26){c.beginPath();c.arc(X(14),Y(17),6,0,P);c.closePath();c.fill()}
 else if(es==23){c.fillStyle='#f4f4f0';c.strokeStyle='#222';c.lineWidth=1.2;c.fillRect(X(8),Y(18.5),12,6.5);c.strokeRect(X(8),Y(18.5),12,6.5);c.beginPath();for(let k=1;k<4;k++){c.moveTo(X(8+k*3),Y(18.5));c.lineTo(X(8+k*3),Y(25))}c.moveTo(X(8),Y(21.7));c.lineTo(X(20),Y(21.7));c.stroke()}
 else if(es==32)arc(14,21,4,.2,P-.2)
 else if(es==33){c.lineWidth=1.4;c.strokeRect(X(8),Y(19.5),12,5);c.beginPath();for(let k=1;k<4;k++){c.moveTo(X(8+k*3),Y(19.5));c.lineTo(X(8+k*3),Y(24.5))}c.stroke()}
 else if(es==34)arc(14,20,4.5,.2,P-.2)
 else if(es==35){c.beginPath();c.arc(X(14),Y(19),4.5,0,P);c.closePath();c.fill()}
 else if(es==36){c.lineWidth=1.6;c.beginPath();c.moveTo(X(9),Y(21));c.lineTo(X(17),Y(21));c.lineTo(X(20),Y(18.5));c.stroke()}
 else if(es==37){c.save();c.strokeStyle='#555';c.lineWidth=2;c.beginPath();c.arc(X(14),Y(18),3.2,P,0);c.stroke();c.fillStyle='#e8b923';c.strokeStyle='#7a5a00';c.lineWidth=1;c.fillRect(X(10),Y(18),8,7);c.strokeRect(X(10),Y(18),8,7);c.fillStyle='#222';c.beginPath();c.arc(X(14),Y(21),1.1,0,7);c.fill();c.fillRect(X(13.5),Y(21.4),1,2.4);c.restore()}
 else if(es==39){c.lineWidth=1.4;c.beginPath();c.moveTo(X(14),Y(19.6));c.lineTo(X(14),Y(21));c.stroke();c.beginPath();c.arc(X(11.8),Y(21),2.2,0,P);c.stroke();c.beginPath();c.arc(X(16.2),Y(21),2.2,0,P);c.stroke()}
 else if(es==40){c.beginPath();c.arc(X(14),Y(18),6,0,P);c.closePath();c.fill()}
 else if(es==41){c.fillStyle='#111';c.beginPath();c.ellipse(X(14),Y(19),6.5,4.5,0,0,P);c.closePath();c.fill();c.fillStyle='#fff';c.fillRect(X(8.5),Y(19),11,1.8);c.fillStyle='#ffd23f';c.fillRect(X(15),Y(19),2.6,2.4)}
 else if(es==22){}
 else if(es==14){}
 else{cr(2,2,2,1);cr(1,3,4,2);cr(1,5,1,1);cr(4,5,1,1)}}
const pv=document.getElementById('pv').getContext('2d');
function drawPv(cv){cv.clearRect(0,0,96,96);cv.save();cv.scale(3,3);sq(cv,2,2,skin.c,skin.e,skin.m,skin.g);cv.restore()}
const pv2=document.getElementById('pv2').getContext('2d');
function menuRender(){if(!canWear(skin.e)||skin.e==6||skin.e==8)skin.e=0;if(!hasAch('tg'))skin.g=null;drawPv(pv);drawPv(pv2);
 document.querySelectorAll('#cols .sw').forEach(b=>b.classList.toggle('on',b.dataset.c==skin.c));
 document.querySelectorAll('#cols2 .sw').forEach(b=>b.classList.toggle('on',b.dataset.c==skin.g));
 cols2.style.display=skin.g?'flex':'none';gt.textContent=(hasAch('tg')?'':'🔒 ')+'Градиент: '+(skin.g?'вкл (выбери 2-й цвет)':'выкл');altBtn.textContent=(hasAch('normal')?'':'🔒 ')+'🎭 Альтернативные режимы';gt.classList.toggle('on',!!skin.g);
 mt.textContent='Рот: '+(skin.m?'включён':'выключен');mt.classList.toggle('on',skin.m);shopBtn.textContent='🛒 Магазин'+((canClaim()||shopD.free>0||!shopD.first)?' 🎁':'')+' · 🪙 '+shopD.coins+' · 💎 '+shopD.dia;
 if(skinm.style.display==='flex'&&facePane.style.display!=='none')renderFaces();
 try{localStorage.setItem('shopskin',JSON.stringify(skin))}catch(e){}}
COLS.forEach(c=>{const b=document.createElement('button');b.className='sw';b.dataset.c=c;b.style.background=c;b.onclick=()=>{skin.c=c;menuRender()};cols.appendChild(b)});
COLS.forEach(c=>{const b=document.createElement('button');b.className='sw';b.dataset.c=c;b.style.background=c;b.onclick=()=>{skin.g=c;menuRender()};cols2.appendChild(b)});
const SHOPF=[37,38,39,40,41];
const SHOPR={39:'rare',40:'rare',41:'rare',37:'epic',38:'leg'};
const RAR={rare:{n:'Редкие',s:'Редкое',c:'#1fa84a',bg:'#2ecc40',fg:'#04200a',p:.25},epic:{n:'Эпические',s:'Эпическое',c:'#a855f7',bg:'#a855f7',fg:'#fff',p:.10},leg:{n:'Легендарные',s:'Легендарное',c:'#d4a017',bg:'linear-gradient(135deg,#ffe066,#d4a017)',fg:'#3a2a00',p:.01}};
const shopD={coins:0,dia:0,offer:{f:-1,t:0,b:false},owned:[],free:0,first:false,codeUsed:false,last:'',streak:0,claimed:'',got:[]};
try{const v=JSON.parse(localStorage.getItem('shopdata'));if(v){const n=x=>Number.isFinite(x)&&x>=0?Math.floor(x):0;shopD.coins=n(v.coins);shopD.free=n(v.free);shopD.streak=n(v.streak);shopD.first=v.first===true;shopD.codeUsed=v.codeUsed===true;shopD.dia=n(v.dia);
 if(v.offer&&typeof v.offer=='object'){const o=v.offer;shopD.offer={f:(o.f===-1||SHOPF.includes(o.f))?o.f:-1,t:Number.isFinite(o.t)?o.t:0,b:o.b===true}}
 if(Array.isArray(v.owned))shopD.owned=v.owned.filter(x=>SHOPF.includes(x));if(Array.isArray(v.got))shopD.got=v.got.filter(x=>Number.isInteger(x)&&x>=1&&x<=7);
 if(typeof v.last=='string')shopD.last=v.last;if(typeof v.claimed=='string')shopD.claimed=v.claimed}}catch(e){}
const FACE_ORDER=[0,14,1,2,3,4,7,9,10,16,5,12,11,17,20,21,24,31,32,33,36,13,18,25,26,27,28,29,30,35,15,19,22,23,34,39,40,41,37,38];
const FCATS=[['all','Все','#d4af37','#222'],['std','Стандартный','#4b6584','#fff'],['shop','Магазинные','#14b8a6','#04201c']];
const FSUBS={std:[['all','Все','#555','#fff'],['n','Обычные','#ffffff','#222'],['lt','Лёгкие','#3a86ff','#fff'],['md','Средние','#ffd400','#222'],['hd','Сложные','#ff2a2a','#fff']],
 shop:[['all','Все','#555','#fff']].concat(Object.keys(RAR).map(k=>[k,RAR[k].n,RAR[k].bg,RAR[k].fg]))};
const FCAT_LV={lt:0,md:1,hd:2};let faceCat='all',faceSub='all';
function faceIcon(e,r=2){const c=document.createElement('canvas');c.width=c.height=32*r;const g=c.getContext('2d');g.scale(r,r);e===22?sq(g,2,2,'#aaaaaa',e,skin.m,'#ffffff'):sq(g,2,2,'#ffffff',e,skin.m,null);return c}
function renderFaces(){
 document.querySelectorAll('#cats .cat').forEach(b=>b.classList.toggle('on',b.dataset.k==faceCat));
 document.querySelectorAll('#subcats .cat').forEach(b=>b.classList.toggle('on',b.dataset.k==faceSub));
 faceList.textContent='';
 const inCat=i=>{const a=FACE_ACH[i]&&ACHS.find(q=>q.id==FACE_ACH[i]),sh=SHOPF.includes(i);
  if(faceCat=='all')return true;
  if(faceCat=='shop')return sh&&(faceSub=='all'||SHOPR[i]==faceSub);
  if(sh)return false;if(faceSub=='all')return true;if(faceSub=='n')return !a;return !!a&&a.lv==FCAT_LV[faceSub]};
 FACE_ORDER.filter(inCat).forEach(i=>{
  const aid=FACE_ACH[i],a=aid&&ACHS.find(q=>q.id==aid),sh=SHOPF.includes(i),ok=canWear(i),b=document.createElement('button');
  b.className='fi'+(ok?'':' lk')+(skin.e==i?' on':'');b.appendChild(faceIcon(i));
  const t=document.createElement('div');t.textContent=(ok?'':'🔒 ')+(a&&a.secret&&!ok?'???':EYES[i]);if(a){t.style.color=LVC[a.lv];t.style.fontWeight='bold';if(a.lv==1)t.style.textShadow='0 0 2px #000,0 0 2px #000'}
  if(sh){const R=RAR[SHOPR[i]];t.style.color=R.c;t.style.fontWeight='bold';if(SHOPR[i]=='leg')t.style.textShadow='0 0 2px #000,0 0 2px #000'}b.appendChild(t);
  b.onclick=()=>{if(!ok&&sh){const R=RAR[SHOPR[i]];lock.textContent='Это лицо можно получить из сундука в магазине (редкость: '+R.n.toLowerCase()+', шанс '+Math.round(R.p*100)+'%)';return}if(a&&!ok){lock.textContent=a.secret?'Это лицо открывается секретным способом':'Чтобы надеть это лицо, получи достижение «'+a.n+'» ('+a.d.toLowerCase()+')';return}lock.textContent='';skin.e=i;menuRender()};
  faceList.appendChild(b)})}
function mkCat(host,k,n,bg,fg,fn){const b=document.createElement('button');b.className='cat';b.dataset.k=k;b.textContent=n;b.style.background=bg;b.style.color=fg;b.style.borderColor=bg.startsWith('#')?bg:'#b8860b';b.onclick=fn;host.appendChild(b)}
function buildSubs(){subcats.textContent='';(FSUBS[faceCat]||[]).forEach(([k,n,bg,fg])=>mkCat(subcats,k,n,bg,fg,()=>{faceSub=k;lock.textContent='';renderFaces()}));subcats.style.display=FSUBS[faceCat]?'flex':'none'}
function buildPicker(){
 FCATS.forEach(([k,n,bg,fg])=>mkCat(cats,k,n,bg,fg,()=>{faceCat=k;faceSub='all';lock.textContent='';buildSubs();renderFaces()}));buildSubs();
}
function openSkin(m){skinT.textContent=m=='c'?'🎨 Цвета':'😀 Лица';colPane.style.display=m=='c'?'block':'none';facePane.style.display=m=='c'?'none':'block';lock.textContent='';skinm.style.display='flex';menuRender()}
colBtn.onclick=()=>openSkin('c');faceBtn.onclick=()=>openSkin('f');skinX.onclick=()=>{skinm.style.display='none';menuRender()};
function menuShow(v){paused=(v&&!(NET&&NET.live()))||!!(NET&&NET.hold());menu.style.display=v?'flex':'none';const ip=tm>0.5&&!over;start.textContent=over?'↻ Обычная игра':ip?'▶ Продолжить':'▶ Обычная игра';nm.style.display=ip?'inline-block':'none';if(NET)NET.menu(v,ip);if(v)menuRender()}
/* ===== достижения (хранятся в этом браузере) ===== */
const ACHS=[
 {id:'tg',lv:0,n:'Спасибо за поддержку',d:'Нажми кнопку «Телеграм канал»',face:-1,rw:'градиент для скина'},
 {id:'play',lv:0,n:'Теперь я умею играть!',d:'Нажми кнопку «Как играть»',face:5},
 {id:'hardlose',lv:0,n:'Ну я хотя бы попробовал',d:'Проиграй в Hard Mode',face:12},
 {id:'fast',lv:0,n:'Я даже не успел понять, что произошло',d:'Умри за первые 10 секунд игры',face:11},
 {id:'normal',lv:1,n:'Обычный режим',d:'Пройди обычный режим',face:13},
 {id:'hard',lv:2,n:'Hard Mode',d:'Пройди Hard Mode',face:15},
 {id:'double',lv:0,n:'Double Do',d:'Выиграй в казино со ставкой 22 деньги в обычном режиме',face:17},
 {id:'hw',lv:1,n:'Хеллоуинский режим',d:'Пройди «Хеллоуинский режим»',face:18},
 {id:'witch',lv:2,n:'Настоящая ведьма',d:'Пройди «Хеллоуинский режим» с зельем смерти',face:19},
 {id:'kid',lv:0,n:'Детский режим',d:'Пройди «Детский режим»',face:20},
 {id:'kiddie',lv:0,n:'Даже тут ты умер',d:'Умри в «Детском режиме»',face:21},
 {id:'debuff',lv:2,n:'Режим с дебафами с разнообразием',d:'Пройди «Режим с дебафами», выбрав 3 случайных дебафа каждую минуту',face:22},
 {id:'debuff10',lv:2,n:"Режим с дебафами в 10'ти кратном размере",d:'Пройди «Режим с дебафами» с 10 случайными дебафами на всю игру',face:23},
 {id:'rich',lv:0,n:'Миллиардер',d:'Накопи 1 секстилион (число с 21 нулями)',face:24},
 {id:'potions',lv:1,n:'Любитель зелий',d:'Имей 15 действующих эффектов от зелий в обычном режиме',face:25},
 {id:'perfect',lv:1,n:'Перфекционист',d:'Пройди обычный режим так, чтобы после покупки конца игры осталось 0 денег',face:26},
 {id:'spoiledlover',lv:1,n:'Любитель испорченного',d:'Закончи режим «Уничтожь конкурентов» с помощью испорченного товара',face:27},
 {id:'boom',lv:1,n:'БАБАХ!',d:'Закончи режим «Уничтожь конкурентов» с помощью бомбы',face:28},
 {id:'nothere',lv:1,n:'Нет, вам тут не место',d:'Закончи режим «Уничтожь конкурентов» с помощью отказа покупателю',face:29},
 {id:'toolate',lv:1,n:'Ой я не успел',d:'Закончи режим «Уничтожь конкурентов» из-за того, что не успел обслужить покупателя',face:30},
 {id:'altruist',lv:0,n:'Альтруист',d:'Проиграй в режиме «Уничтожь конкурентов», когда рейтинг магазина станет 1000',face:31},
 {id:'shopymaster',lv:0,n:'Shopy Master',d:'Победи Shopy',face:32},
 {id:'shopylose',lv:0,n:'Ты же ему поддавался?',d:'Проиграй Shopy',face:33},
 {id:'hacker',lv:0,n:'Хакер',d:'Ввести в коды код "Hacker"',face:36},
 {id:'firstwin',lv:1,n:'Первая победа',d:'Победи в соревновательном режиме против игрока',face:35},
 {id:'master',lv:2,n:'Мастер',d:'Набери 1000 рейтинга',face:34}];
const LVC=['#3a86ff','#ffd400','#ff2a2a'],LVN=['Лёгкое','Среднее','Сложное'],LVE=['🔵','🟡','🔴'];
const FACE_ACH={};ACHS.forEach(a=>{if(a.face>=0)FACE_ACH[a.face]=a.id});
const ach=new Set();
try{const v=JSON.parse(localStorage.getItem('shopach'));if(Array.isArray(v))v.forEach(id=>{if(ACHS.some(a=>a.id==id))ach.add(id)});
 if(localStorage.getItem('shopwon')=='1')ach.add('normal');if(localStorage.getItem('shophard')=='1')ach.add('hard')}catch(e){}
const rec={n:0,h:0,w:0,k:0,d:0,e:0,r:0};let lastTime=0,newRec=false,lastBest=0;
try{const v=JSON.parse(localStorage.getItem('shoprec'));if(v)['n','h','w','k','d','e','r'].forEach(m=>{if(typeof v[m]=='number'&&v[m]>0)rec[m]=v[m]})}catch(e){}
const fmtT=t=>{const m=Math.floor(t/60),q=(t%60).toFixed(2);return m+':'+(q.length<5?'0':'')+q};
function recUI(){
 nrec.textContent='🏁 Рекорд: '+(rec.n>0?fmtT(rec.n):'—');
 hrec.textContent='🏁 Лучшее время: '+(rec.h>0?fmtT(rec.h):'—');
 wrec.textContent='🏁 Лучшее время: '+(rec.w>0?fmtT(rec.w):'—');
 krec.textContent='🏁 Лучшее время: '+(rec.k>0?fmtT(rec.k):'—');
 drec.textContent='🏁 Лучшее время (3 в минуту): '+(rec.d>0?fmtT(rec.d):'—');
 erec.textContent='🏁 Лучшее время (10 на всю игру): '+(rec.e>0?fmtT(rec.e):'—');
 rrec.textContent='🏁 Лучшее время: '+(rec.r>0?fmtT(rec.r):'—')}
function recWin(){
 const m=hard?'h':hw?'w':kid?'k':deb?(debMode==='all'?'e':'d'):rival?'r':'n';lastTime=tm;newRec=!(rec[m]>0)||tm<rec[m];
 if(newRec){rec[m]=tm;try{localStorage.setItem('shoprec',JSON.stringify(rec))}catch(e){}}
 lastBest=rec[m];recUI()}
const hasAch=id=>ach.has(id);
const canWear=e=>(SHOPF.includes(e)?shopD.owned.includes(e):(!FACE_ACH[e]||ach.has(FACE_ACH[e])))||!!(window.CHEAT&&window.CHEAT.faceOk(e));
function saveAch(){try{localStorage.setItem('shopach',JSON.stringify(Array.from(ach)))}catch(e){}}
function faceCv(e,size){const r=size>40?4:2,c=document.createElement('canvas');c.width=c.height=32*r;c.style.cssText='width:'+size+'px;height:'+size+'px;flex:none';const g=c.getContext('2d');g.scale(r,r);e===22?sq(g,2,2,'#aaaaaa',e,true,'#ffffff'):sq(g,2,2,'#ffffff',e,true,null);return c}
function gradCv(size){const c=document.createElement('canvas');c.width=c.height=size*2;c.style.cssText='width:'+size+'px;height:'+size+'px;flex:none';const g=c.getContext('2d'),gr=g.createLinearGradient(0,0,size*2,size*2);gr.addColorStop(0,'#ff595e');gr.addColorStop(1,'#2979ff');g.fillStyle=gr;g.fillRect(4,4,size*2-8,size*2-8);g.strokeStyle='#222';g.lineWidth=4;g.strokeRect(4,4,size*2-8,size*2-8);return c}
function trophyCv(size){const c=document.createElement('canvas');c.width=c.height=size*2;c.style.cssText='width:'+size+'px;height:'+size+'px;flex:none';const g=c.getContext('2d');g.font=(size*1.5)+'px system-ui';g.textAlign='center';g.textBaseline='middle';g.fillText('🏆',size,size+2);return c}
const iconCv=(a,s)=>a.face>=0?faceCv(a.face,s):a.id==='tg'?gradCv(s):trophyCv(s);
let achQ=[],achBusy=false;
function showAch(){
 if(achBusy||!achQ.length)return;achBusy=true;const a=achQ.shift();
 achBar.textContent='';
 const t=document.createElement('div'),l1=document.createElement('div'),l2=document.createElement('div'),l3=document.createElement('div');
 l1.textContent='🏆 Достижение выполнено!';l1.style.cssText='font-size:12px;opacity:.85';
 l2.textContent=LVE[a.lv]+' '+a.n;l2.style.cssText='font-weight:bold;font-size:15px;color:'+LVC[a.lv];
 l3.textContent='Сложность: '+LVN[a.lv]+(a.face>=0?' · Награда: лицо «'+EYES[a.face]+'»':' · Награда: '+a.rw);l3.style.cssText='font-size:12px';
 t.append(l1,l2,l3);achBar.append(iconCv(a,40),t);
 achBar.style.display='flex';
 requestAnimationFrame(()=>{achBar.style.opacity='1';achBar.style.transform='translateX(-50%) translateY(0)'});
 setTimeout(()=>{achBar.style.opacity='0';achBar.style.transform='translateX(-50%) translateY(-20px)';setTimeout(()=>{achBar.style.display='none';achBusy=false;showAch()},350)},4500)}
function achRender(){
 achList.textContent='';achCnt.textContent='Выполнено: '+ach.size+' из '+ACHS.length;
 [0,1,2].forEach(lv=>{
  const h=document.createElement('h4'),sh=lv==1?';text-shadow:0 0 2px #000,0 0 2px #000':'';
  h.textContent=LVE[lv]+' '+['Лёгкие','Средние','Сложные'][lv];h.style.cssText='color:'+LVC[lv]+sh;achList.appendChild(h);
  ACHS.filter(a=>a.lv==lv).forEach(a=>{
   const done=ach.has(a.id),row=document.createElement('div'),info=document.createElement('div'),n=document.createElement('div'),d=document.createElement('div'),r=document.createElement('div'),c=iconCv(a,36);
   row.style.cssText='display:flex;gap:10px;align-items:center;padding:6px 0;border-bottom:1px solid #8884';
   if(!done)c.style.opacity='.45';
   n.textContent=(done?'✅ ':'')+(a.secret&&!done?'???':a.n);n.style.cssText='font-weight:bold;font-size:14px;color:'+LVC[lv]+sh;
   d.textContent=a.secret&&!done?'Секретное достижение':a.d;d.style.fontSize='12px';
   r.textContent=a.secret&&!done?'Награда: ???':a.face>=0?'Награда: лицо «'+EYES[a.face]+'»':'Награда: '+a.rw;r.style.cssText='font-size:12px;font-weight:bold;color:'+LVC[lv]+sh;
   info.append(n,d,r);row.append(c,info);achList.appendChild(row)})})}
function grant(id){
 if(ach.has(id))return;ach.add(id);saveAch();newAch.push(id);
 const a=ACHS.find(q=>q.id==id);if(a){achQ.push(a);showAch()}
 if(achm.style.display==='flex')achRender();
 menuRender()}
function markWin(){recWin();if(rival)return;if(kid){grant('kid');return}if(deb){grant(debMode==='all'?'debuff10':'debuff');return}
 if(hw){grant('hw');if(hwDeath)grant('witch');return}
 try{localStorage.setItem(hard?'shophard':'shopwon','1')}catch(e){}grant(hard?'hard':'normal')}
function applySkin(sk){skin=sk&&COLS.includes(sk.c)&&sk.e>=0&&sk.e<EYES.length&&sk.e!=6&&sk.e!=8?{c:sk.c,e:sk.e,m:sk.m!==false,g:(hasAch('tg')&&COLS.includes(sk.g))?sk.g:null}:{c:'#ffffff',e:0,m:true,g:null};if(!canWear(skin.e))skin.e=0}
{let sv=null;try{sv=JSON.parse(localStorage.getItem('shopskin'))}catch(e){}applySkin(sv)}
achBtn.onclick=()=>{achRender();achm.style.display='flex'};achX.onclick=()=>{achm.style.display='none'};
credBtn.onclick=()=>{cred.style.display='flex'};credX.onclick=()=>{cred.style.display='none'};

/* ===== магазин ===== */
const DAILY=[{t:'5 🪙',c:5},{t:'10 🪙',c:10},{t:'15 🪙',c:15},{t:'20 🪙',c:20},{t:'25 🪙',c:25},{t:'🎁 Сундук',c:0,f:1},{t:'🎁 Сундук + 25 🪙',c:25,f:1}];
const CHEST_COST=50;let chestBusy=false,coinShown=null,diaShown=null;let chestSkipped=false,skipWake=null;
const sleep=ms=>new Promise(r=>{if(chestSkipped){r();return}const t=setTimeout(()=>{skipWake=null;r()},ms);skipWake=()=>{clearTimeout(t);skipWake=null;r()}});
function skipChest(){if(!chestBusy||chestSkipped)return;chestSkipped=true;csFx.textContent='';csStage.classList.remove('shake');csStage.classList.add('open');if(skipWake)skipWake();shopRender()}
function dayKey(d){return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0')}
function shopSave(){try{localStorage.setItem('shopdata',JSON.stringify(shopD))}catch(e){}}
const OFFER_MS=3600000,PRICE={rare:50,epic:250,leg:500};
function balText(){return '🪙 Монеты: '+(coinShown!==null?coinShown:shopD.coins)+'  ·  💎 Алмазы: '+(diaShown!==null?diaShown:shopD.dia)}
function rollOffer(excl){const pool=SHOPF.filter(x=>!shopD.owned.includes(x));let q=pool.filter(x=>x!==excl);if(!q.length)q=pool;
 shopD.offer={f:q.length?q[Math.floor(Math.random()*q.length)]:-1,t:Date.now(),b:false};shopSave()}
function offerCheck(){const o=shopD.offer,now=Date.now();
 if(!o||!o.t||now-o.t>=OFFER_MS||o.t>now+OFFER_MS)rollOffer(o&&o.f);
 else if(o.f===-1&&SHOPF.some(x=>!shopD.owned.includes(x)))rollOffer(-1)}
function buyOffer(){if(chestBusy)return;offerCheck();const o=shopD.offer;if(o.f<0||shopD.owned.includes(o.f))return;const pr=PRICE[SHOPR[o.f]];if(shopD.dia<pr)return;
 shopD.dia-=pr;shopD.owned.push(o.f);o.b=true;shopSave();shopRender();offerNote.textContent='✅ Куплено: «'+EYES[o.f]+'»!';menuRender()}
function offerRender(){offerCheck();const o=shopD.offer;offerBox.textContent='';
 if(o.f<0){offerBox.textContent='🎉 Ты собрал все магазинные лица!';offerTimer.textContent='';return}
 const rar=SHOPR[o.f],R=RAR[rar],pr=PRICE[rar],has=shopD.owned.includes(o.f),w=document.createElement('div');w.className='ofr';
 w.appendChild(faceIcon(o.f,3));
 const nm=document.createElement('div');nm.textContent=EYES[o.f]+' · '+R.s;nm.style.cssText='font-weight:bold;color:'+R.c+(rar=='leg'?';text-shadow:0 0 2px #000,0 0 2px #000':'');w.appendChild(nm);
 if(has){const t=document.createElement('div');t.textContent=o.b?'✅ Куплено':'✅ Уже есть у тебя';t.style.fontSize='13px';w.appendChild(t);
  const b=document.createElement('button');b.textContent='Надеть';b.onclick=()=>{skin.e=o.f;menuRender();b.textContent='Надето ✓'};w.appendChild(b)}
 else{const b=document.createElement('button');b.style.fontWeight='bold';b.textContent='Купить за '+pr+' 💎';b.disabled=chestBusy||shopD.dia<pr;b.onclick=buyOffer;w.appendChild(b)}
 offerBox.appendChild(w);offerTick()}
function offerTick(){const o=shopD.offer;if(o.f<0){offerTimer.textContent='';return}const left=Math.max(0,OFFER_MS-(Date.now()-o.t)),m=Math.floor(left/60000),sc=Math.floor(left/1000)%60;
 offerTimer.textContent='Новое лицо через '+String(m).padStart(2,'0')+':'+String(sc).padStart(2,'0')}
setInterval(()=>{if(shopm.style.display!=='flex')return;const o=shopD.offer;if(Date.now()-o.t>=OFFER_MS)shopRender();else offerTick()},1000);
function addCoins(n){shopD.coins+=n;shopSave();if(shopm.style.display==='flex')shopRender()}
function shopVisit(){const now=new Date(),t=dayKey(now);if(shopD.last===t)return;if(shopD.last&&shopD.last>t)return;
 const y=dayKey(new Date(now.getFullYear(),now.getMonth(),now.getDate()-1));
 shopD.streak=(shopD.last&&shopD.last===y)?shopD.streak+1:1;shopD.last=t;
 if((shopD.streak-1)%7===0)shopD.got=[];shopSave()}
const dayNow=()=>((Math.max(1,shopD.streak)-1)%7)+1;
function canClaim(){return shopD.claimed!==dayKey(new Date())}
function claimDaily(){if(chestBusy)return;shopVisit();if(!canClaim())return;const d=dayNow(),r=DAILY[d-1];
 shopD.claimed=dayKey(new Date());if(!shopD.got.includes(d))shopD.got.push(d);shopD.coins+=r.c;shopD.free+=r.f||0;shopSave();
 chestRes.textContent='Награда за день '+d+': '+r.t.replace('🎁 ','');shopRender()}
function csCard(tag,col,icon,name,note,face){
 const d=document.createElement('div');d.className='csCard';d.style.setProperty('--c',col);
 const t=document.createElement('div');t.className='csTag';t.textContent=tag;d.appendChild(t);
 icon.classList.add('csIcon');d.appendChild(icon);
 const nm=document.createElement('div');nm.className='csName';nm.textContent=name;d.appendChild(nm);
 if(note){const q=document.createElement('div');q.className='csNote';q.textContent=note;d.appendChild(q)}
 if(face!==undefined){const b=document.createElement('button');b.textContent='Надеть';b.onclick=()=>{skin.e=face;menuRender();b.textContent='Надето ✓'};d.appendChild(b)}
 chestRes.appendChild(d);return d}
function csSparks(n){if(chestSkipped)return;for(let i=0;i<n;i++){const sp=document.createElement('span'),ang=Math.PI*2*i/n+Math.random()*.4,d=70+Math.random()*60;sp.className='csSpark';sp.textContent=i%3==2?'⭐':'✨';sp.style.setProperty('--sx',Math.cos(ang)*d+'px');sp.style.setProperty('--sy',Math.sin(ang)*d*.8-30+'px');sp.style.animationDelay=(i*30)+'ms';csFx.appendChild(sp)}}
async function openChest(kind){
 if(chestBusy)return;
 if(kind=='free'){if(shopD.free<=0)return}else if(kind=='first'){if(shopD.first)return}else if(!shopD.first||shopD.coins<CHEST_COST)return;
 if(kind=='free')shopD.free--;else if(kind=='first')shopD.first=true;else shopD.coins-=CHEST_COST;
 const c=5*(1+Math.floor(Math.random()*5));
 const TOT=Object.values(RAR).reduce((a,r)=>a+r.p,0);
 const pickRar=()=>{const x=Math.random()*TOT;let acc=0;for(const k of ['leg','epic','rare']){acc+=RAR[k].p;if(x<acc)return k}return 'rare'};
 const n=Math.random()<TOT?1:0;
 const drops=[];
 for(let i=0;i<n;i++){const rar=pickRar(),pool=SHOPF.filter(x=>SHOPR[x]==rar),face=pool[Math.floor(Math.random()*pool.length)],dup=shopD.owned.includes(face);if(!dup)shopD.owned.push(face);drops.push({face,rar,dup})}
 const before=shopD.dia;shopD.dia+=c;shopSave();
 chestBusy=true;chestSkipped=noChestAnim;diaShown=before;chestRes.textContent='';csFx.textContent='';
 const wasOpen=csStage.classList.contains('open');csStage.classList.remove('open');shopRender();
 try{
  if(chestSkipped)csStage.classList.add('open');
  await sleep(wasOpen?500:80);
  csStage.classList.add('shake');await sleep(650);csStage.classList.remove('shake');
  csStage.classList.add('open');await sleep(450);
  if(!chestSkipped)for(let i=0;i<c/5+3;i++){const e=document.createElement('span');e.className='csCoin';e.textContent='💎';e.style.setProperty('--dx',(Math.random()*120-60)+'px');e.style.setProperty('--dx2',(Math.random()*160-80)+'px');e.style.animationDelay=(i*70)+'ms';csFx.appendChild(e)}
  csSparks(6);
  await sleep(1500);
  const ce=document.createElement('div');ce.textContent='💎';ce.style.fontSize='44px';ce.style.lineHeight='64px';
  csCard('Алмазы','#38bdf8',ce,'+'+c+' 💎','');
  const t0=performance.now();(function tick(now){const k=chestSkipped?1:Math.min(1,(now-t0)/800);diaShown=before+Math.round(c*k);shopCoins.textContent=balText();if(k<1)requestAnimationFrame(tick)})(t0);
  await sleep(900);
  for(const d of drops){const R=RAR[d.rar];csSparks({rare:5,epic:9,leg:16}[d.rar]);
   const card=csCard(R.s,d.rar=='leg'?'#ffc400':R.c,faceIcon(d.face,3),EYES[d.face],d.dup?'🔁 Повторная иконка':'✨ Новая иконка!',d.face);
   if(d.rar=='leg')card.querySelector('.csName').style.textShadow='0 0 6px #ffc400';
   await sleep(d.rar=='leg'?1400:1000)}
 }finally{chestBusy=false;chestSkipped=false;diaShown=null;shopRender()}}
function shopRender(){
 shopCoins.textContent=balText();offerNote.textContent='';
 shopStreak.textContent='🔥 Дней подряд в игре: '+shopD.streak;
 const d=dayNow();dayGrid.textContent='';
 DAILY.forEach((r,i)=>{const n=i+1,q=document.createElement('div'),got=shopD.got.includes(n);
  q.className='dc'+(n==d?' cur':'')+(got?' done':(n<d?' miss':''));
  q.innerHTML='<b>День '+n+'</b><span>'+(got?'✅':r.t)+'</span>';dayGrid.appendChild(q)});
 const cc=canClaim();dailyBtn.textContent=cc?'🎁 Забрать награду (день '+d+')':'✅ Награда за сегодня получена — приходи завтра';dailyBtn.disabled=!cc||chestBusy;
 chestBtn.textContent=shopD.first?'📦 Открыть сундук — '+CHEST_COST+' 🪙':'📦 Первый сундук — бесплатно!';chestBtn.disabled=chestBusy||(shopD.first&&shopD.coins<CHEST_COST);
 freeBtn.style.display=shopD.free>0?'inline-block':'none';freeBtn.disabled=chestBusy;csSkip.style.display=chestBusy&&!chestSkipped?'inline-block':'none';freeBtn.textContent='🎁 Бесплатный сундук ×'+shopD.free;
 chestInfo.textContent='Сундук стоит '+CHEST_COST+' 🪙, первый — бесплатно. В нём 5, 10, 15, 20 или 25 💎 и шанс на магазинные лица (собрано '+shopD.owned.length+' из '+SHOPF.length+'; лица могут выпасть повторно). Шансы: '+Object.keys(RAR).reverse().map(k=>RAR[k].n+' '+Math.round(RAR[k].p*100)+'%').join(' · ')+'. Монеты: +5 за победу в соревновательном режиме (на рейтинг) и ежедневные награды. Алмазы тратятся на лицо в магазине: '+Object.keys(RAR).reverse().map(k=>RAR[k].s.toLowerCase()+' — '+PRICE[k]).join(', ')+' 💎.';offerRender()}
shopBtn.onclick=()=>{shopVisit();if(!chestBusy){chestRes.textContent='';csFx.textContent='';csStage.classList.remove('open','shake')}shopRender();shopm.style.display='flex'};
shopX.onclick=()=>{shopm.style.display='none';menuRender()};
dailyBtn.onclick=claimDaily;chestBtn.onclick=()=>openChest(shopD.first?'paid':'first');freeBtn.onclick=()=>openChest('free');csSkip.onclick=skipChest;csStage.onclick=skipChest;
shopVisit();
buildPicker();recUI();tgLink.addEventListener('click',()=>grant('tg'));
howBtn.onclick=()=>{how.style.display='flex';grant('play')};howX.onclick=()=>{how.style.display='none'};
/* ===== настройки / кнопки движения ===== */
let ctl={s:1,tp:0,js:1,jt:0,l:null,r:null,j:null,jb:false},editing=false,drag=null;
let noPop=false;try{noPop=localStorage.getItem('shoppop')==='off'}catch(e){}
let noNicks=false;try{noNicks=localStorage.getItem('shopnicks')==='off'}catch(e){}
let noChestAnim=false;try{noChestAnim=localStorage.getItem('shopchestanim')==='off'}catch(e){}
try{const c0=JSON.parse(localStorage.getItem('shopctl'));if(c0){const cl=(v,a,b,d)=>typeof v=='number'?Math.max(a,Math.min(b,v)):d;
 const ok=p=>p&&typeof p.x=='number'&&typeof p.y=='number'?{x:Math.max(0,Math.min(1,p.x)),y:Math.max(0,Math.min(1,p.y))}:null;
 ctl.s=cl(c0.s,.5,3,1);ctl.tp=cl(c0.tp,0,100,0);ctl.js=cl(c0.js,.5,3,1);ctl.jt=cl(c0.jt,0,100,0);ctl.l=ok(c0.l);ctl.r=ok(c0.r);ctl.j=ok(c0.j);ctl.jb=!!c0.jb}}catch(e){}
function saveCtl(){try{localStorage.setItem('shopctl',JSON.stringify(ctl))}catch(e){}}
function applyCtl(){
 const W=wrap.clientWidth||900,H=wrap.clientHeight||420,w=43*ctl.s,h=32*ctl.s,q=64*ctl.js;
 const op=t=>editing?Math.max(.35,1-t/100):1-t/100;
 const place=(el,p,dx,ww,hh,fs,rad,o)=>{
  el.style.width=ww+'px';el.style.height=hh+'px';el.style.fontSize=fs+'px';el.style.borderRadius=rad+'px';el.style.opacity=o;
  if(p){el.style.left=Math.max(0,Math.min(W-ww,p.x*W))+'px';el.style.bottom=Math.max(0,Math.min(H-hh,p.y*H))+'px'}
  else{el.style.left=Math.max(0,dx)+'px';el.style.bottom='14px'}};
 place(tl,ctl.l,10,w,h,14*ctl.s,6*ctl.s,op(ctl.tp));place(tr,ctl.r,10+w+8,w,h,14*ctl.s,6*ctl.s,op(ctl.tp));
 place(tj,ctl.j,W-q-10,q,q,22*ctl.js,6*ctl.js,op(ctl.jt));
 tj.style.display=ctl.jb?'flex':'none'}
function ctlUI(){
 ctlR.value=ctl.s;ctlLab.textContent='×'+ctl.s.toFixed(1);ctlT.value=ctl.tp;ctlTL.textContent=ctl.tp+'%';
 ctlRJ.value=ctl.js;ctlLabJ.textContent='×'+ctl.js.toFixed(1);ctlTJ.value=ctl.jt;ctlTLJ.textContent=ctl.jt+'%'}
function finishCtl(){editing=false;ctlBar.style.display='none';[tl,tr,tj].forEach(q=>q.classList.remove('edit'));applyCtl();menuShow(true)}
ctlBtn.onclick=()=>{setm.style.display='none';editing=true;menu.style.display='none';ctlBar.style.display='flex';ctlUI();[tl,tr,tj].forEach(q=>q.classList.add('edit'));jLab();applyCtl()};
ctlR.oninput=()=>{ctl.s=+ctlR.value;ctlUI();applyCtl();saveCtl()};
ctlT.oninput=()=>{ctl.tp=+ctlT.value;ctlUI();applyCtl();saveCtl()};
ctlRJ.oninput=()=>{ctl.js=+ctlRJ.value;ctlUI();applyCtl();saveCtl()};
ctlTJ.oninput=()=>{ctl.jt=+ctlTJ.value;ctlUI();applyCtl();saveCtl()};
ctlReset.onclick=()=>{ctl={s:1,tp:0,js:1,jt:0,l:null,r:null,j:null,jb:false};ctlUI();jLab();applyCtl();saveCtl()};
ctlOk.onclick=finishCtl;
const jLab=()=>{ctlJ.textContent='Прыжок: '+(ctl.jb?'отдельная кнопка':'весь экран')};
ctlJ.onclick=()=>{ctl.jb=!ctl.jb;jLab();applyCtl();saveCtl()};
[[tl,'l'],[tr,'r'],[tj,'j']].forEach(([el,key])=>el.addEventListener('pointerdown',e=>{
 if(!editing)return;e.preventDefault();e.stopPropagation();
 const r=el.getBoundingClientRect();drag={el,key,ox:e.clientX-r.left,oy:r.bottom-e.clientY};try{el.setPointerCapture(e.pointerId)}catch(_){}}));
addEventListener('pointermove',e=>{
 if(!drag)return;
 const R=wrap.getBoundingClientRect(),W=R.width,H=R.height,w=drag.el.offsetWidth,h=drag.el.offsetHeight;
 const left=Math.max(0,Math.min(W-w,e.clientX-drag.ox-R.left)),bottom=Math.max(0,Math.min(H-h,R.bottom-e.clientY-drag.oy));
 ctl[drag.key]={x:left/W,y:bottom/H};applyCtl()});
addEventListener('pointerup',()=>{if(drag){drag=null;saveCtl()}});
addEventListener('resize',applyCtl);
/* --- окно «Настройки» --- */
function setLabels(){
 popBtn.textContent=noPop?'🪟 Показывать всплывающие окна у магазинов':'🪟 Убрать всплывающие окна у магазинов';
 nickBtn.textContent=noNicks?'🏷 Включить никнеймы игроков':'🏷 Выключить никнеймы игроков';
 animBtn.textContent=noChestAnim?'📦 Включить анимацию сундука':'📦 Выключить анимацию сундука';
 setG.textContent=gfxOld?'🎨 Включить новую графику':'🎨 Включить старую графику'}
setBtn.onclick=()=>{setLabels();setm.style.display='flex'};
setX.onclick=()=>{setm.style.display='none'};
popBtn.onclick=()=>{noPop=!noPop;try{localStorage.setItem('shoppop',noPop?'off':'on')}catch(e){}setLabels()};
nickBtn.onclick=()=>{noNicks=!noNicks;try{localStorage.setItem('shopnicks',noNicks?'off':'on')}catch(e){}setLabels()};
animBtn.onclick=()=>{noChestAnim=!noChestAnim;try{localStorage.setItem('shopchestanim',noChestAnim?'off':'on')}catch(e){}setLabels()};
setG.onclick=()=>{gfxOld=!gfxOld;try{localStorage.setItem('shopgfx',gfxOld?'old':'new')}catch(e){}setLabels()};
applyCtl();
gt.onclick=()=>{if(!hasAch('tg')){lock.textContent='Чтобы открыть градиент, получи достижение «Спасибо за поддержку» (нажми «✈ Телеграм канал»)';return}lock.textContent='';skin.g=skin.g?null:(skin.c=='#2979ff'?'#ff1744':'#2979ff');menuRender()};
mt.onclick=()=>{skin.m=!skin.m;menuRender()};
start.onclick=()=>{if(over)reset(false);menuShow(false)};
hm.onclick=()=>{reset(true);altm.style.display='none';menuShow(false)};hwBtn.onclick=()=>{hwCh.style.display='flex'};hwNo.onclick=()=>{hwChoice=false;reset('w');hwCh.style.display='none';altm.style.display='none';menuShow(false)};hwYes.onclick=()=>{hwChoice=true;reset('w');hwCh.style.display='none';altm.style.display='none';menuShow(false)};hwChX.onclick=()=>{hwCh.style.display='none'};hwInfoBtn.onclick=()=>{hwInfo.style.display=hwInfo.style.display=='none'?'block':'none'};altBtn.onclick=()=>{if(!hasAch('normal')){lock.textContent='Альтернативные режимы откроются после прохождения обычного режима';return}lock.textContent='';altm.style.display='flex'};altX.onclick=()=>{altm.style.display='none'};kidBtn.onclick=()=>{reset('k');altm.style.display='none';menuShow(false)};kidInfoBtn.onclick=()=>{kidInfo.style.display=kidInfo.style.display=='none'?'block':'none'};nm.onclick=()=>{reset(false);menuShow(false)};hi.onclick=()=>{hinfo.style.display=hinfo.style.display=='none'?'block':'none'};bm.onclick=()=>menuShow(true);
document.addEventListener('click',e=>{if(e.target.blur&&e.target.tagName!=='INPUT'&&e.target.tagName!=='SELECT')e.target.blur()});
function csq(c,px,py,col,m){
 c.fillStyle=col;c.fillRect(px,py,28,28);c.strokeStyle='#222';c.lineWidth=2;c.strokeRect(px,py,28,28);
 c.fillStyle='#111';c.fillRect(px+7,py+8,4,5);c.fillRect(px+17,py+8,4,5);c.lineWidth=2;c.beginPath();
 if(m==2)c.arc(px+14,py+16,5,.1,Math.PI-.1);
 else if(m==1){c.moveTo(px+9,py+21);c.lineTo(px+19,py+21)}
 else{c.arc(px+14,py+25,5,Math.PI+.2,-.2);c.moveTo(px+5,py+4);c.lineTo(px+12,py+7);c.moveTo(px+23,py+4);c.lineTo(px+16,py+7)}
 c.stroke()}
const FXN={grow:'⬆ Увеличение',shrink:'⬇ Уменьшение',speed:'👟 Скорость +1',profit:'💰 Прибыль +5%',anti:'📉 Анти-прибыль −5%',luck:'🍀 Удача (шансы ×2)',bad:'🌑 Неудача (шансы ×2)'};
{const ft=x.fillText.bind(x);x.fillText=function(t,...a){if(hw){t=String(t).replace(/💰 ?\$/g,'🍬 ').replace(/\$(?=\d)/g,'🍬').replace(/денег/g,'конфет').replace(/деньги/g,'конфеты')}return ft(t,...a)}}
let fx=[],sc=1,brewing=null,pmenu=false;
let hw=false,hwT=60,hwLvl=0,hwDeath=false,hwChoice=false,rvLast='';
let rival=false,rating=500,spoilOn=false,rivalT=0,sales=0,newAch=[];const HWI=[60,30,15,10,5,1],HWC=[50,100,200,400,800];
const cnt=k=>fx.filter(e=>e.k==k).length;
const net=()=>debActive(13)?3:debActive(14)?-3:Math.max(-3,Math.min(3,cnt('grow')-cnt('shrink')));
const spLvl=()=>Math.min(SPD.length,spd+cnt('speed'));
const tipBonus=()=>5*(cnt('profit')-cnt('anti'));
function applySize(){const ns=Math.pow(2,net());if(ns!=sc){const cx=p.x+p.w/2,b=p.y+p.h;sc=ns;p.w=p.h=28*ns;p.x=Math.max(0,Math.min(WW-p.w,cx-p.w/2));p.y=b-p.h}}
function brew(){if(over||paused||brewing)return;if(hw){say('В Хеллоуинском режиме случайное зелье купить нельзя');return}const cost=kid?1:hard?1000:100;if(money<cost){say('Нужно $'+cost+' на зелье!');return}money-=cost;if(kid){finishBrew();return}brewing={t:1.5};say('Варим зелье… −$'+cost)}
const canApply=r=>r==0?net()<3:r==1?net()>-3:r==2?spLvl()<SPD.length:true;
function choose(k){
 if(!canApply(k)){say('Этот эффект сейчас нельзя применить (лимит)');return}
 const cost=kid?1:hw?100:1000;
 if(money<cost){say('Нужно $'+cost+'!');pmenu=false;return}
 money-=cost;pmenu=false;finishBrew(k)}
function respawn(){
 if(over!=='lose')return;
 if(!kid){say('В этом режиме возродиться нельзя');return}
 const rc=kid?0:500;if(money<rc){say('Не хватает денег на возрождение — нужно $500');return}
 money-=rc;
 over=null;why='';if(stars<=0)stars=1;if(money<0)money=0;rej=0;cust=null;wait=GAP[ad];spin=null;say('✨ Ты возродился!')}
function finishBrew(rr){brewing=null;const r=rr===undefined?roll():rr,add=k=>fx.push({k,t:60});
 potCnt++;if(deb){if(debActive(10)){debFail(10);return}if(debActive(15)&&[0,2,3,5].includes(r)){debFail(15);return}if(debActive(13)&&r==1){debFail(13);return}if(debActive(14)&&r==0){debFail(14);return}}
 if(r==0){if(net()>=3)say('Размер уже ×8 — зелье пропало');else{add('grow');say('Зелье увеличения! ×2 на 1 минуту')}}
 else if(r==1){if(net()<=-3)say('Размер уже ×1/8 — зелье пропало');else{add('shrink');say('Зелье уменьшения! ÷2 на 1 минуту')}}
 else if(r==2){if(spLvl()>=SPD.length)say('Скорость уже максимальная — зелье пропало');else{add('speed');say('Зелье скорости! +1 уровень на 1 минуту')}}
 else if(r==3){add('profit');say('Зелье прибыли! Чаевые +5% на 1 минуту')}
 else if(r==4){add('anti');say('Зелье анти-прибыли! Чаевые −5% на 1 минуту')}
 else if(r==5){add('luck');say('Зелье удачи! Шансы на хорошее ×2 на 1 минуту')}
 else if(r==6){add('bad');say('Зелье неудачи! Шансы на плохое ×2 на 1 минуту')}
 else{lose('Зелье смерти!');say('☠ Зелье смерти!')}}
const cn=()=>kid?1:hard?50:10;
const mul=()=>hard?2:1,adP=()=>kid?1:ADS[ad],spP=()=>kid?1:SPD[spd]*mul(),goal=()=>GOAL;
const roll=()=>{const w=hard?[1,2,1,1,2,1,1,3]:[1,1,1,1,1,1,1,1],good=[0,2,3,5],gm=cnt('luck')?2:1,bm=cnt('bad')?2:1,ww=w.map((v,i)=>v*(good.includes(i)?gm:bm));if(hw&&!hwDeath)ww[7]=0;if(kid)[1,4,6,7].forEach(i=>{ww[i]=0});if(debActive(15))good.forEach(i=>{ww[i]=0});let r=Math.random()*ww.reduce((p,q)=>p+q,0),i=0;while(r>=ww[i]){r-=ww[i];i++}return i};
const fmt=t=>Math.floor(t/60)+':'+String(Math.floor(t%60)).padStart(2,'0');
const starTxt=()=>'★'.repeat(Math.floor(stars))+(stars%1?'½':'')+' '+stars.toFixed(1);
const SP={2:30,3:50,4:100,5:300,6:500,7:1000,8:1500,9:3000,10:5000},TIPS={1:[-5,0],2:[0,0],3:[0,3],4:[0,5],5:[3,5],6:[3,10],7:[5,10],8:[5,25],9:[10,25],10:[25,100]};
let rej=0;
const starPrice=()=>stars>=5?0:(kid?1:SP[Math.round(stars*2)+1]);
const tipRange=()=>TIPS[Math.round(stars*2)]||[0,0];
const tipPct=()=>{if(hard||rival||debActive(22))return 0;const t=tipRange();return t[0]+Math.random()*(t[1]-t[0])+tipBonus()};
function reset(h){hard=(h===true);hw=(h==='w');kid=(h==='k');deb=(h==='d');rival=(h==='r');sales=0;newAch=[];rating=500;rivalT=0;spoilOn=false;bad.fill(0);bf.style.display=rival?'inline-block':'none';debList=[];debReveal=null;debT=0;hwT=60;hwLvl=0;hwDeath=(h==='w')&&hwChoice;PAT=hard?1:kid?1e9:20;pmenu=false;fx=[];sc=1;p.w=p.h=28;brewing=null;spd=0;tm=0;rej=0;clicks=0;inv.fill(0);money=10;ad=0;stars=1;bet=0;spin=null;cust=null;wait=GAP[0];over=null;why='';msgT=0;p.x=330;p.y=G-28;p.vy=0;if(kid){stars=5;spd=SPD.length;ad=ADS.length;wait=GAP[ad]}if(deb)debPick();if(NET)NET.reset(h==='p')}
function lose(r){if(!over){over='lose';why=r;if(kid)grant('kiddie');if(hard)grant('hardlose');if(tm<=10)grant('fast');if(NET)NET.onLose(r)}}
function leave(t){if(rival){cust=null;wait=GAP[ad];say(t+' · рейтинг −25');ratingAdd(-25,'late');return}if(hard){cust=null;stars=0;say(t+' ★ все звёзды потеряны');lose('Клиент не обслужен — в Hard Mode это конец игры');return}
 cust=null;wait=GAP[ad];stars=Math.max(0,stars-0.5);say(t+' ★ −0.5');if(stars<=0)lose('Звёзды магазина закончились')}
function say(t){msg=t;msgT=110}
function inside(s){return p.x+p.w/2>s.x&&p.x+p.w/2<s.x+s.w&&p.y+p.h>ROOF+4}
const has=()=>inv.some((n,i)=>n>0||(rival&&bad[i]>0));
function pick(){const o=inv.map((n,i)=>(n>0||(rival&&bad[i]>0))?i:-1).filter(i=>i>=0);return o[Math.floor(Math.random()*o.length)]}
function sell(){
 if(!inside(L)||over||paused)return;
 if(!cust){say('Покупателя пока нет');return}
 const i=cust.i;
 if(rival){sellRival(false);return}
 if(inv[i]>0){sales++;inv[i]--;const tip=Math.round(items[i].sell*tipPct()/100);money+=items[i].sell+tip;say('Продано: '+items[i].n+' +$'+items[i].sell+(tip?(tip>0?' + чаевые $':' − штраф $')+Math.abs(tip):''));cust=null;wait=GAP[ad];if(deb&&debActive(18)){perfSales++;if(perfSales>=10)debFail(18)}}
 else say('У тебя нет: '+items[i].n)}
const RVAL=[1,5,10,25,50];
function ratingAdd(d,cause){
 if(over)return;
 rating=Math.max(0,Math.min(1000,rating+d));
 if(rating<=0)rivalWin(cause);
 else if(rating>=1000){lose('Рейтинг магазина достиг 1000');grant('altruist')}}
function rivalWin(cause){
 if(over)return;
 over='win';markWin();
 const m={spoiled:'spoiledlover',bomb:'boom',refuse:'nothere',late:'toolate'}[cause];if(m)grant(m)}
function spoil(ix){
 const it=items[ix],cost=Math.ceil(it.buy*.25);
 if(inv[ix]<=0){say('Нечего портить: сначала купи '+it.n);return}
 if(money<cost){say('Не хватает денег! Нужно $'+cost);return}
 money-=cost;inv[ix]--;bad[ix]++;say('🤢 Испорчено: '+it.n+' −$'+cost)}
function sellRival(forceBad){
 if(!inside(L)||over||paused)return;
 if(!cust){say('Покупателя пока нет');return}
 const i=cust.i,useBad=forceBad||(inv[i]<=0&&bad[i]>0);
 if(useBad){
  if(bad[i]<=0){say('Нет испорченного: '+items[i].n);return}
  sales++;bad[i]--;const g=Math.round(items[i].sell*.5);money+=g;cust=null;wait=GAP[ad];
  say('🤢 Продан испорченный: '+items[i].n+' +$'+g+' · рейтинг −'+RVAL[i]);ratingAdd(-RVAL[i],'spoiled')}
 else{
  if(inv[i]<=0){say('У тебя нет: '+items[i].n);return}
  sales++;inv[i]--;money+=items[i].sell;cust=null;wait=GAP[ad];
  say('Продано: '+items[i].n+' +$'+items[i].sell)}}
function sellBad(){if(rival)sellRival(true)}
function drawRating(){
 x.textAlign='center';x.font='bold 12px system-ui';x.fillStyle='#ffd23f';
 x.fillText('🏪 Рейтинг: '+rating+' / 1000  ·  🤢 🍎'+bad[0]+' 🥕'+bad[1]+' 🥛'+bad[2]+' 🧀'+bad[3]+' 🗡'+bad[4],450,62);
 x.fillStyle='rgba(255,255,255,.2)';x.fillRect(262,66,376,5);
 x.fillStyle=rating>700?'#e63946':rating>300?'#ffb703':'#52b788';x.fillRect(262,66,376*rating/1000,5)}
function restart(){if(NET&&NET.active){NET.toMenu();return}if(over)reset(hard?true:hw?'w':kid?'k':deb?'d':rival?'r':false)}
function reject(){
 if(pmenu&&inside(M)){pmenu=false;say('Меню закрыто');return}
 if(!inside(L)||over||paused)return;
 if(!cust){say('Отказывать некому');return}
 perfSales=0;
 if(rival){cust=null;wait=GAP[ad];say('Ты отказал покупателю · рейтинг −1');ratingAdd(-1,'refuse');return}
 if(kid){cust=null;wait=GAP[ad];say('Ты отказал покупателю (звёзды не теряются)');return}
 if(hard){cust=null;stars=0;say('Отказ! ★ все звёзды потеряны');lose('Отказ клиенту — в Hard Mode это конец игры');return}
 rej++;cust=null;wait=GAP[ad];if(rej>=3){rej=0;stars=Math.max(0,stars-0.5);say('Третий отказ подряд! ★ −0.5');if(stars<=0)lose('Звёзды магазина закончились')}else say('Ты отказал покупателю ('+rej+'/3)')}
function resolveSpin(){window.lastR=spin.r;const d=spin.r==2?spin.b:spin.r==-2?-spin.b:0;money+=d;if(spin.r===2&&spin.b===22&&!hard&&!hw&&!kid&&!deb)grant('double');if(spin.r===-2&&debActive(8))debFail(8);say(spin.r==0?'Выпало X0 — ничего':'Выпало X'+spin.r+'! '+(d>0?'+':'−')+'$'+Math.abs(d));spin=null}
function doSpin(){
 if(over||paused||spin)return;
 if(bet<=0){say('Сначала сделай ставку (1)');return}
 if(bet>money){bet=Math.max(0,Math.floor(money));say('Ставка уменьшена до баланса');return}
 {const wW=cnt('luck')?2:1,wL=(hard?2:1)*(cnt('bad')?2:1);spin={t:1.6,r:debActive(15)?-2:(kid||Math.random()<wW/(wW+wL))?2:-2,b:bet};casCnt++}if(kid)resolveSpin()}
function use(){if(inside(C))doSpin();else if(inside(M))brew();else sell()}
function addBet(n){if(bet+n>money)say('Ставка не может быть больше баланса ($'+Math.floor(money)+')');else bet+=n}
function act(k){
 if(over||paused)return;
 if(rival&&spoilOn&&inside(R)&&k<5){spoil(k);return}
 if(inside(M)){
  if(pmenu){if(k<(hw?7:8))choose(k);else say('Выбери эффект из списка (Q — отмена)')}
  else if(hw){
   if(k==0){if(money<100)say('Нужно $100!');else pmenu=true}
   else if(k==1){if(hwLvl>=5)say('Скорость эффектов уже максимальная');else if(money>=HWC[hwLvl]){money-=HWC[hwLvl];hwLvl++;hwT=Math.min(hwT,HWI[hwLvl]);say('Новый эффект каждые '+HWI[hwLvl]+' с!')}else say('Нужно $'+HWC[hwLvl])}
   
   else say('Дом магии: 1 — выбрать зелье ($100), 2 — ускорить эффекты')}
  else if(k==0){if(hard)say('Hard Mode: выбрать зелье нельзя');else if(money<(kid?1:1000))say('Нужно $'+(kid?1:1000)+'!');else pmenu=true}
  else say('В доме магии: E — случайное зелье ($100), 1 — выбрать эффект ($1000)');
  return}
 if(inside(C)){if(spin)return;if(k==0)addBet(10);else if(k==1)addBet(100);else if(k==2)addBet(1000);else if(k==3)bet=Math.max(0,Math.floor(money));else if(k==4)bet=0;else if(k==5)addBet(1);else say('В казино: 1/2/3 — +10/+100/+1000, 6 — +1, 4 — МАКС, 5 — сброс, E — крутить');return}
 if(k<5){const ix=k,it=items[ix];if(hard&&!inside(R)){say('Hard Mode: доставки нет — покупай в правом магазине');return}const pr=kid?1:hard?it.out:(inside(R)?it.buy:it.out);
  if(money>=pr){money-=pr;inv[ix]++;say('Куплено: '+it.n+' −$'+pr);debBuy(ix,it)}else say('Не хватает денег! Нужно $'+pr)}
 else if(!inside(R))say('Это можно купить только в правом магазине');
 else if(NET&&NET.active&&k==8)NET.buyEnd();
 else if(rival&&k==7){spoilOn=!spoilOn;say(spoilOn?'🤢 Режим порчи ВКЛ: жми 1–5, чтобы испортить товар':'Режим порчи выключен')}
 else if(rival&&k==8){if(money<20000)say('Бомба стоит $20000 — не хватает денег!');else{money-=20000;say('💣 БАБАХ!');rivalWin('bomb')}}
 else if(k==5){
  if(ad>=ADS.length)say('Реклама уже на максимуме!');
  else if(money>=adP()){money-=adP();ad++;wait=GAP[ad];say('Реклама! Покупатель каждые '+GAP[ad]+' с')}
  else say('Не хватает денег! Нужно $'+adP())}
 else if(k==8){if(stars>=5&&money>=goal()){money-=goal();over='win';markWin();if(!hard&&!hw&&!kid&&!deb&&money===0)grant('perfect')}else say('Чтобы закончить игру нужно ★5 и $'+goal()+' (сейчас ★'+stars.toFixed(1)+', $'+Math.floor(money)+')')}
 else if(k==6){if(spd>=SPD.length)say('Скорость уже максимальная!');else if(money>=spP()){money-=spP();spd++;say('Скорость ур.'+spd+'!')}else say('Не хватает денег! Нужно $'+spP())}
 else if(k==7){const pr=starPrice();if(stars>=5)say('Звёзд уже максимум!');else if(money>=pr){money-=pr;stars+=0.5;say('+0.5 звезды! Теперь '+stars.toFixed(1))}else say('Не хватает денег! Нужно $'+pr)}}
addEventListener('keydown',e=>{if(how.style.display==='flex'||skinm.style.display==='flex'||shopm.style.display==='flex'||achm.style.display==='flex'||cred.style.display==='flex'||altm.style.display==='flex'||setm.style.display==='flex'||hwCh.style.display==='flex'||debCh.style.display==='flex'||rivalIntro.style.display==='flex'){if(e.code=='Escape'){how.style.display='none';skinm.style.display='none';shopm.style.display='none';achm.style.display='none';cred.style.display='none';altm.style.display='none';setm.style.display='none';hwCh.style.display='none';debCh.style.display='none';rivalIntro.style.display='none'}return}
 if(editing){if(e.code=='Escape')finishCtl();return}
 keys[e.code]=true;
 if(['ArrowUp','ArrowLeft','ArrowRight','Space'].includes(e.code)&&!paused)e.preventDefault();
 if(e.repeat)return;
 if(e.code=='KeyE'||e.code=='Enter')use();
 if(e.code=='KeyR')restart();
 if(e.code=='KeyV')respawn();
 if(e.code=='KeyF')sellBad();
 if(e.code=='KeyQ'||e.code=='KeyX')reject();
 if(e.code=='Escape')menuShow(menu.style.display==='none');
 const m=e.code.match(/^(Digit|Numpad)([1-9])$/);if(m)act(+m[2]-1)});
addEventListener('keyup',e=>keys[e.code]=false);
const hold=(id,k)=>{const b=document.getElementById(id);
 b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true});
 ['pointerup','pointerleave','pointercancel'].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false))};
const arrP=new Map();
function arrSync(){let l=false,r=false;arrP.forEach(d=>{if(d==='l')l=true;if(d==='r')r=true});keys.TL=l;keys.TR=r}
function arrDir(e){
 const a=tl.getBoundingClientRect(),b=tr.getBoundingClientRect(),m=14,x0=e.clientX,y0=e.clientY;
 const near=r=>x0>=r.left-m&&x0<=r.right+m&&y0>=r.top-m&&y0<=r.bottom+m;
 const dl=near(a),dr=near(b);
 if(dl&&dr)return Math.abs(x0-(a.left+a.right)/2)<=Math.abs(x0-(b.left+b.right)/2)?'l':'r';
 return dl?'l':dr?'r':null}
[tl,tr].forEach(el=>el.addEventListener('pointerdown',e=>{if(editing)return;e.preventDefault();try{el.releasePointerCapture(e.pointerId)}catch(_){}arrP.set(e.pointerId,el===tl?'l':'r');arrSync()}));
addEventListener('pointermove',e=>{if(!arrP.has(e.pointerId))return;arrP.set(e.pointerId,arrDir(e));arrSync()});
['pointerup','pointercancel'].forEach(ev=>addEventListener(ev,e=>{if(arrP.delete(e.pointerId))arrSync()}));
hold('tj','TJ');
cv.addEventListener('pointerdown',e=>{if(ctl.jb)return;e.preventDefault();keys.TJ=true});
['pointerup','pointercancel','pointerleave'].forEach(ev=>cv.addEventListener(ev,()=>{keys.TJ=false}));
addEventListener('pointerup',()=>{keys.TJ=false});wrap.addEventListener('contextmenu',e=>e.preventDefault());
document.querySelectorAll('[data-k]').forEach(b=>b.addEventListener('click',()=>act(+b.dataset.k-1)));
rv.onclick=respawn;be.onclick=use;bx.onclick=reject;

function update(dt){
 applySize();
 const l=keys.ArrowLeft||keys.KeyA||keys.TL,r=keys.ArrowRight||keys.KeyD||keys.TR,j=keys.ArrowUp||keys.KeyW||keys.Space||keys.TJ;
 const sp=4+spLvl()*0.75;p.vx=(r?1:0)*sp-(l?1:0)*sp;
 if(j&&p.on){p.vy=-9.5*Math.pow(sc,1/3);p.on=false;if(debActive(16))debFail(16)}
 p.vy+=0.55;const py=p.y+p.h;
 p.x=Math.max(0,Math.min(WW-p.w,p.x+p.vx));p.y+=p.vy;p.on=false;
 if(p.vy<0&&!over&&p.x+p.w>BLK.x&&p.x<BLK.x+BLK.w&&py-p.h>=BLK.y+BLK.h&&p.y<BLK.y+BLK.h){p.y=BLK.y+BLK.h;p.vy=1;clicks++;bump=8;if(debActive(9))debFail(9);if(clicks%cn()==0){money+=1;say('Кликер: '+cn()+' ударов = +$1')}}
 for(const s of plats)
  if(p.vy>=0&&py<=s.y+1&&p.y+p.h>=s.y&&p.x+p.w>s.x&&p.x<s.x+s.w){p.y=s.y-p.h;p.vy=0;p.on=true}
 if(p.y+p.h>=G){p.y=G-p.h;p.vy=0;p.on=true}
 cam=Math.max(0,Math.min(WW-900,p.x+p.w/2-450));
 if(msgT>0)msgT--;
 if(bump>0)bump--;
 if(!over)tm+=dt;
 if(hard&&!over&&tm>=1500)lose('Время Hard Mode вышло!');
 if(over)return;
 if(pmenu&&!inside(M))pmenu=false;
 for(const e of fx)e.t-=dt;fx=fx.filter(e=>e.t>0);
 if(brewing){brewing.t-=dt;if(brewing.t<=0)finishBrew()}
 if(hw){hwT-=dt;if(hwT<=0){hwT=HWI[hwLvl];finishBrew(roll())}}
 if(deb)debTick(dt);
 if(rival&&!over){rivalT+=dt;while(rivalT>=1&&!over){rivalT-=1;ratingAdd(1,'tick')}}
 if(money>=1e21)grant('rich');
 if(!hard&&!hw&&!kid&&!deb&&fx.length>=15)grant('potions');
 if(spin){spin.t-=dt;if(spin.t<=0)resolveSpin()}
 if(money<0)lose('Баланс ушёл в минус');
 if(over)return;
 if(cust){cust.t-=dt;if(cust.t<=0)leave('Покупатель ушёл.')}
 else if(has()){wait-=dt;if(wait<=0)cust={i:pick(),t:PAT,col:'hsl('+Math.floor(Math.random()*360)+',60%,60%)'}}
}
function itemOld(i,px,py,s){x.fillStyle=items[i].c;x.strokeStyle='#0004';x.lineWidth=1;
 if(i==0){x.beginPath();x.arc(px,py,s,0,7);x.fill();x.stroke()}
 else if(i==1){x.beginPath();x.moveTo(px-s,py-s);x.lineTo(px+s,py-s);x.lineTo(px,py+s*1.4);x.fill();x.stroke()}
 else if(i==2){x.fillRect(px-s*.7,py-s,s*1.4,s*2);x.strokeRect(px-s*.7,py-s,s*1.4,s*2)}
 else if(i==4){x.fillRect(px-1.5,py-s*1.6,3,s*2.3);x.fillStyle='#8a5a2b';x.fillRect(px-s*.8,py+s*.7,s*1.6,2.5);x.fillRect(px-1.2,py+s*.7,2.4,s*.9)}
 else{x.beginPath();x.moveTo(px-s,py+s);x.lineTo(px+s,py+s);x.lineTo(px+s,py-s*.2);x.lineTo(px-s,py-s);x.closePath();x.fill();x.stroke()}}
function shop(s,name,col,cas){
 x.fillStyle=col;x.fillRect(s.x,ROOF,s.w,G-ROOF);
 if(cas!=='clk'&&cas!=='magic'){x.fillStyle='#0002';x.fillRect(s.x,ROOF+70,s.w,50);x.fillStyle='#8a5a2b';x.fillRect(s.x+s.w/2-40,G-40,s.w/2+40,40)}
 x.fillStyle='#6b3f1d';x.fillRect(s.x-8,ROOF-10,s.w+16,12);
 x.fillStyle='#fff';x.fillRect(s.x+50,ROOF-34,s.w-100,24);x.strokeStyle='#222';x.lineWidth=2;x.strokeRect(s.x+50,ROOF-34,s.w-100,24);
 x.fillStyle='#222';x.font='bold 15px system-ui';x.textAlign='center';x.fillText(name,s.x+s.w/2,ROOF-17);
 if(cas==='clk'||cas==='magic'){}
 else if(cas){for(let i=0;i<3;i++){x.fillStyle='#222';x.fillRect(s.x+14+i*30,ROOF+50,22,66);x.fillStyle='#ffd23f';x.font='bold 14px system-ui';x.textAlign='center';x.fillText('7',s.x+25+i*30,ROOF+78)}}
 else for(let i=0;i<5;i++)item(i,s.x+22+i*28,ROOF+60,7)}
function box(px,py,w,h){x.fillStyle='#000c';x.fillRect(px,py,w,h);x.fillStyle='#fff';x.textAlign='left'}
function buyPanel(){
 const w=240,h=127,px=R.x+5,py=79;box(px,py,w,h);
 x.font='bold 13px system-ui';x.fillText(rival&&spoilOn?'🤢 ПОРЧА (25% цены): жми 1–5':'Купить  (клиент раз в '+GAP[ad]+' с)',px+10,py+15);x.font='11.5px system-ui';
 const em=['🍎','🥕','🥛','🧀','🗡'],pc=i=>'$'+(kid?1:hard?items[i].out:items[i].buy)+'  (есть '+inv[i]+(rival?', 🤢'+bad[i]:'')+')';
 const rows=items.slice(0,5).map((it,i)=>[(i+1)+'. '+em[i]+' '+it.n,pc(i)]);
 rows.push(['6. 📢 Реклама'+(ad<ADS.length?' ур.'+(ad+1):''),ad<ADS.length?'$'+adP():'MAX']);
 rows.push(['7. 👟 Скорость ур.'+spd,spd>=SPD.length?'MAX':'$'+spP()]);
 if(rival){rows.push(['8. 🤢 Режим порчи: '+(spoilOn?'ВКЛ':'выкл'),'25% цены']);rows.push(['9. 💣 Бомба','$20000'])}
 else{rows.push(['8. ⭐ +0.5 звезды',stars>=5?'MAX':'$'+starPrice()]);
 rows.push(['9. 🏁 Закончить игру','5★ и $'+goal()])}
 rows.forEach((r,i)=>{const y=py+29+i*11.5;x.textAlign='left';x.fillText(r[0],px+10,y);x.textAlign='right';x.fillText(r[1],px+w-10,y)});x.textAlign='left'}
function sellPanel(){
 const w=240,h=120,px=L.x+5,py=82;box(px,py,w,h);
 x.font='bold 15px system-ui';x.fillText('Покупатель',px+12,py+22);x.font='14px system-ui';
 if(cust){const it=items[cust.i];
  x.fillText('Хочет: '+it.n+' (у тебя '+inv[cust.i]+(rival?', 🤢'+bad[cust.i]:'')+')',px+12,py+46);
  x.fillText('Заплатит: $'+it.sell+(rival?' (🤢 $'+Math.round(it.sell*.5)+')':''),px+12,py+66);
  x.fillStyle='#444';x.fillRect(px+12,py+78,w-24,8);x.fillStyle=cust.t<6?'#e63946':'#52b788';x.fillRect(px+12,py+78,(w-24)*cust.t/PAT,8);
  x.fillStyle='#bbb';x.font='12px system-ui';
  x.fillText(inside(L)?(rival?'E — продать, F — испорч., Q — отказ':'E — продать, Q — отказать'):'Зайди в магазин: E / Q',px+12,py+106)}
 else if(!has())x.fillText('Нет товара — клиентов нет',px+12,py+50);
 else x.fillText('Следующий через '+Math.max(0,wait).toFixed(1)+' с',px+12,py+50)}
function casinoPanel(){
 const w=240,h=124,px=C.x+5,py=82;box(px,py,w,h);
 x.font='bold 13px system-ui';x.fillText('🎰 Казино   Ставка: $'+bet,px+10,py+16);
 const v=spin?[-2,2][Math.floor(performance.now()/80)%2]:window.lastR;
 x.fillStyle='#222';x.fillRect(px+70,py+24,100,38);x.strokeStyle='#ffd23f';x.lineWidth=3;x.strokeRect(px+70,py+24,100,38);
 x.fillStyle=v==2?'#52b788':v==-2?'#e63946':'#ffd23f';x.font='bold 26px system-ui';x.textAlign='center';
 x.fillText(v===undefined?'X?':'X'+v,px+120,py+52);
 x.textAlign='left';x.fillStyle='#bbb';x.font='11px system-ui';
 x.fillText('1: +10  2: +100  3: +1000  6: +1',px+10,py+78);
 x.fillText('4: МАКС (всё)   5: сброс   E: крутить',px+10,py+92);
 x.fillText(kid?'Детский режим: только X2!':hard?'Hard: X-2 — 2/3 шанса, X2 — 1/3':'X-2: −ставка    X2: +ставка',px+10,py+106);
 x.fillText('Ставка не больше баланса',px+10,py+120)}
function clickPanel(){
 const w=240,h=110,px=K.x+5,py=82;box(px,py,w,h);
 x.font='bold 15px system-ui';x.fillText('🟪 Кликер',px+12,py+22);x.font='14px system-ui';
 x.fillText('Прыгай и бей блок снизу!',px+12,py+44);
 x.fillText('Ударов: '+clicks,px+12,py+64);
 x.fillStyle='#444';x.fillRect(px+12,py+74,w-24,8);x.fillStyle='#ffb703';x.fillRect(px+12,py+74,(w-24)*(clicks%cn())/cn(),8);
 x.fillStyle='#bbb';x.font='12px system-ui';x.fillText(cn()+' ударов = $1  ('+(clicks%cn())+'/'+cn()+')',px+12,py+100)}
function cauldron(){
 const cx=M.x+M.w/2,t=performance.now()/1000;
 x.fillStyle='#222';x.fillRect(cx-34,G-44,68,44);x.beginPath();x.ellipse(cx,G-44,38,9,0,0,7);x.fillStyle='#444';x.fill();
 x.beginPath();x.ellipse(cx,G-44,32,6,0,0,7);x.fillStyle=brewing?'#b455ff':'#7cfc00';x.fill();
 x.fillStyle='#fff9';for(let i=0;i<(brewing?6:2);i++){const a=(t*(brewing?1.6:.6)+i*.37)%1;x.beginPath();x.arc(cx-20+i*8+Math.sin(t*3+i)*3,G-48-a*(brewing?40:14),2+i%3,0,7);x.fill()}}
function magicPanel(){
 const w=240,h=126,px=M.x+5,py=82;box(px,py,w,h);
 x.font='bold 13px system-ui';
 if(pmenu){
  const n8=['1. ⬆ Увеличение','2. ⬇ Уменьшение','3. 👟 Скорость +1','4. 💰 Прибыль +5%','5. 📉 Анти-прибыль −5%','6. 🍀 Удача','7. 🌑 Неудача','8. ☠ Смерть'],list=hw?n8.slice(0,7):n8;
  x.fillText('Выбери эффект (−$'+(kid?1:hw?100:1000)+')',px+10,py+16);x.font='11.5px system-ui';
  list.forEach((t,i)=>x.fillText(t,px+10,py+31+i*11.5));
  x.fillStyle='#bbb';x.font='11px system-ui';x.fillText('Q — отмена',px+10,py+122);return}
 if(hw){
  x.fillText('🧙 Дом магии (Хеллоуин)',px+10,py+16);x.font='12px system-ui';
  x.fillText('1 — выбрать зелье ($100)',px+10,py+34);
  x.fillText(hwLvl<5?'2 — ускорить эффекты: ур.'+(hwLvl+1)+' ($'+HWC[hwLvl]+')':'2 — скорость эффектов: максимум',px+10,py+50);
  x.fillText(hwDeath?'☠ Зелье смерти: включено':'☠ Зелье смерти: выключено',px+10,py+66);
  x.fillStyle='#bbb';x.font='11px system-ui';
  x.fillText('Новый эффект каждые '+HWI[hwLvl]+' с (через '+Math.max(0,Math.ceil(hwT))+' с)',px+10,py+88);
  x.fillText('Случайное зелье купить нельзя',px+10,py+104);
  x.fillText('Зелья действуют 1 минуту',px+10,py+118);return}
 x.fillText('🧙 Дом магии',px+10,py+16);x.font='12px system-ui';
 x.fillText(brewing?'Варится зелье...':'E — случайное зелье ($'+(kid?1:hard?1000:100)+')',px+10,py+36);
 x.fillText(hard?'Выбор зелья недоступен (Hard)':'1 — выбрать эффект ($'+(kid?1:1000)+')',px+10,py+52);
 x.fillStyle='#bbb';x.font='11px system-ui';
 x.fillText('⬆ рост ⬇ уменьш. 👟 скор. 🍀 удача',px+10,py+72);
 x.fillText('💰 приб. 📉 анти 🌑 неудача ☠ смерть',px+10,py+86);
 x.fillText(hard?'Шанс: ☠ ×3, ⬇ и 📉 ×2':'Все зелья, кроме смерти — 1 минуту',px+10,py+102);
 x.fillText('Зелье смерти заканчивает игру!',px+10,py+116)}
function customer(){
 if(!cust)return;const cx=L.x+24;
 csq(x,cx,G-28,cust.col,cust.t/PAT>0.6?2:cust.t/PAT>0.3?1:0);
 x.fillStyle='#fff';x.beginPath();x.arc(cx+14,G-62,16,0,7);x.fill();
 item(cust.i,cx+14,G-62,7)}
/* ===== НОВАЯ ГРАФИКА ===== */
let gfxOld=false;try{gfxOld=localStorage.getItem('shopgfx')==='old'}catch(e){}
const mkC=(w,h)=>{const c=document.createElement('canvas');c.width=w;c.height=h;return c};
const rngF=seed=>{let a=seed>>>0;return()=>{a=(Math.imul(a,1664525)+1013904223)>>>0;return a/4294967296}};
const rr=(g,a,b,w,h,r)=>{g.beginPath();if(g.roundRect)g.roundRect(a,b,w,h,r);else g.rect(a,b,w,h)};
const inner=(g,s,f)=>{g.save();g.beginPath();g.rect(s.x,ROOF+10,s.w,G-ROOF-10);g.clip();f();g.restore()};
function itemG(g,i,px,py,s){
 g.save();g.lineJoin='round';
 if(i==0){g.fillStyle='#d62828';g.strokeStyle='#7a1010';g.lineWidth=1;g.beginPath();g.arc(px,py+s*.1,s,0,7);g.fill();g.stroke();
  g.fillStyle='#4caf50';g.beginPath();g.ellipse(px+s*.4,py-s*.95,s*.45,s*.22,-.6,0,7);g.fill();
  g.strokeStyle='#5a3a1a';g.lineWidth=1.3;g.beginPath();g.moveTo(px,py-s*.8);g.lineTo(px-s*.1,py-s*1.3);g.stroke();
  g.fillStyle='rgba(255,255,255,.5)';g.beginPath();g.arc(px-s*.4,py-s*.2,s*.22,0,7);g.fill()}
 else if(i==1){g.fillStyle='#ff8a1f';g.strokeStyle='#a84d00';g.lineWidth=1;g.beginPath();g.moveTo(px-s*.7,py-s*.7);g.lineTo(px+s*.7,py-s*.7);g.lineTo(px,py+s*1.4);g.closePath();g.fill();g.stroke();
  g.strokeStyle='#c96a10';g.beginPath();g.moveTo(px-s*.3,py-s*.1);g.lineTo(px+s*.1,py-s*.1);g.moveTo(px-s*.15,py+s*.5);g.lineTo(px+s*.2,py+s*.5);g.stroke();
  g.fillStyle='#3fae3f';[-.5,0,.5].forEach(d=>{g.beginPath();g.ellipse(px+d*s,py-s*1.1,s*.2,s*.5,d*.7,0,7);g.fill()})}
 else if(i==2){g.fillStyle='#fff';g.strokeStyle='#5c7a99';g.lineWidth=1;g.fillRect(px-s*.7,py-s*.8,s*1.4,s*1.8);g.strokeRect(px-s*.7,py-s*.8,s*1.4,s*1.8);
  g.fillStyle='#4aa3ff';g.fillRect(px-s*.7,py-s*.1,s*1.4,s*.7);
  g.fillStyle='#e8f3ff';g.beginPath();g.moveTo(px-s*.7,py-s*.8);g.lineTo(px,py-s*1.35);g.lineTo(px+s*.7,py-s*.8);g.closePath();g.fill();g.stroke()}
 else if(i==3){g.fillStyle='#ffd23f';g.strokeStyle='#b8860b';g.lineWidth=1;g.beginPath();g.moveTo(px-s,py+s*.7);g.lineTo(px+s,py+s*.7);g.lineTo(px+s,py-s*.3);g.lineTo(px-s,py-s*.9);g.closePath();g.fill();g.stroke();
  g.fillStyle='#e6a800';[[-.3,.2,.2],[.4,0,.15],[.45,.45,.12]].forEach(([a,b,r])=>{g.beginPath();g.arc(px+a*s,py+b*s,r*s,0,7);g.fill()})}
 else{g.strokeStyle='#0a6a8a';g.lineWidth=1;g.fillStyle='#4de1ff';g.beginPath();g.moveTo(px,py-s*1.5);g.lineTo(px+s*.32,py-s*1.1);g.lineTo(px+s*.32,py+s*.55);g.lineTo(px-s*.32,py+s*.55);g.lineTo(px-s*.32,py-s*1.1);g.closePath();g.fill();g.stroke();
  g.fillStyle='rgba(255,255,255,.6)';g.fillRect(px-s*.12,py-s*1.1,s*.12,s*1.5);
  g.fillStyle='#7a4a1a';g.fillRect(px-s*.8,py+s*.55,s*1.6,s*.28);g.fillRect(px-s*.14,py+s*.8,s*.28,s*.6)}
 g.restore()}
function item(i,px,py,s){if(gfxOld)itemOld(i,px,py,s);else itemG(x,i,px,py,s*1.15)}
function wallTile(base,b1,b2){const c=mkC(36,60),g=c.getContext('2d');g.fillStyle=base;g.fillRect(0,0,36,60);g.lineCap='round';
 [[10,b1,8],[27,b2,6]].forEach(([cx,col,w])=>{g.strokeStyle=col;g.lineWidth=w;g.beginPath();for(let y=-4;y<=64;y+=2){const xx=cx+4*Math.sin(y/60*Math.PI*2);y==-4?g.moveTo(xx,y):g.lineTo(xx,y)}g.stroke()});
 g.fillStyle='rgba(255,255,255,.55)';[[18,10],[3,40],[32,28]].forEach(([a,b])=>{g.beginPath();g.arc(a,b,1.6,0,7);g.fill()});return c}
function stoneRect(g,x0,y0,w,h,c1,c2,line,seed){
 const gr=g.createLinearGradient(0,y0,0,y0+h);gr.addColorStop(0,c1);gr.addColorStop(1,c2);g.fillStyle=gr;g.fillRect(x0,y0,w,h);
 const r=rngF(seed);g.strokeStyle=line;g.lineWidth=1;g.save();g.beginPath();g.rect(x0,y0,w,h);g.clip();
 for(let i=0;i<w/8;i++){const a=x0+r()*w,b=y0+r()*h;g.beginPath();g.moveTo(a,b);g.lineTo(a+6+r()*10,b+(r()-.5)*8);g.lineTo(a+10+r()*10,b+(r()-.5)*10);g.stroke()}g.restore()}
function cobble(g,x0,y0,w,h){
 g.save();g.beginPath();g.rect(x0,y0,w,h);g.clip();g.fillStyle='#2b2b30';g.fillRect(x0,y0,w,h);const r=rngF(x0+7);
 for(let row=0;row*9<h;row++){let xx=x0-(row%2?10:0);while(xx<x0+w){const ww=14+r()*10;g.fillStyle='hsl(240,4%,'+(27+r()*10)+'%)';rr(g,xx+1,y0+row*9+1,ww-2,7,3);g.fill();xx+=ww}}g.restore()}
function pillars(g,s,c1){const w=12;let gr=g.createLinearGradient(s.x,0,s.x+w,0);gr.addColorStop(0,c1);gr.addColorStop(1,'rgba(0,0,0,0)');g.fillStyle=gr;g.fillRect(s.x,ROOF+10,w,110);
 gr=g.createLinearGradient(s.x+s.w,0,s.x+s.w-w,0);gr.addColorStop(0,c1);gr.addColorStop(1,'rgba(0,0,0,0)');g.fillStyle=gr;g.fillRect(s.x+s.w-w,ROOF+10,w,110)}
function lamp(g,cx,y0,glow){
 g.strokeStyle='#1d1d1d';g.lineWidth=1.5;g.fillStyle='#e4e4e4';g.beginPath();g.moveTo(cx-15,y0);g.lineTo(cx+15,y0);g.lineTo(cx+10,y0+12);g.lineTo(cx-10,y0+12);g.closePath();g.fill();g.stroke();
 g.fillStyle='#fff';g.fillRect(cx-9,y0+8,18,3);
 const gr=g.createRadialGradient(cx,y0+12,2,cx,y0+12,52);gr.addColorStop(0,glow||'rgba(255,255,235,.5)');gr.addColorStop(1,'rgba(255,255,235,0)');g.fillStyle=gr;g.fillRect(cx-54,y0+8,108,96)}
function table(g,tx,gy){
 const w=140,ty=gy-36;g.fillStyle='rgba(0,0,0,.28)';g.fillRect(tx-3,gy-3,w+6,3);
 const gr=g.createLinearGradient(0,ty,0,gy);gr.addColorStop(0,'#dcdcdc');gr.addColorStop(1,'#9a9a9a');g.fillStyle=gr;g.fillRect(tx,ty+6,w,30);
 g.strokeStyle='#4a4a4a';g.lineWidth=2;g.strokeRect(tx,ty+6,w,30);
 for(let i=0;i<5;i++){g.fillStyle='#6a6a6a';g.fillRect(tx+6+i*27,ty+13,19,17);g.fillStyle='#c4c4c4';g.fillRect(tx+8+i*27,ty+15,15,13)}
 g.fillStyle='#ececec';g.fillRect(tx-4,ty,w+8,7);g.strokeRect(tx-4,ty,w+8,7);
 for(let i=0;i<5;i++)itemG(g,i,tx+14+i*28,ty-9,8)}
function counter(g,cx,gy){
 const w=64,top=gy-28;g.fillStyle='#f2f2f2';g.fillRect(cx,top,w,28);g.strokeStyle='#555';g.lineWidth=2;g.strokeRect(cx,top,w,28);
 g.fillStyle='#222';g.fillRect(cx-3,top-4,w+6,5);g.fillStyle='#8a8a8a';
 for(let i=0;i<5;i++){g.beginPath();g.moveTo(cx+28+i*8,top-4);g.lineTo(cx+34+i*8,top-4);g.lineTo(cx+30+i*8,top+1);g.lineTo(cx+24+i*8,top+1);g.fill()}
 g.fillStyle='#111';g.fillRect(cx+24,top-26,12,3);g.fillRect(cx+20,top-23,20,21);g.fillStyle='#ddd';g.fillRect(cx+25,top-16,10,3);g.fillStyle='#333';g.fillRect(cx+20,top-9,20,3)}
function ceilSlab(g,s,c1,c2,line,seed){stoneRect(g,s.x-8,ROOF-10,s.w+16,20,c1,c2,line,seed);g.fillStyle='rgba(0,0,0,.4)';g.fillRect(s.x-8,ROOF+8,s.w+16,2)}
function roofSign(g,s,name,c1,c2){
 const w=s.w-100,xx=s.x+50,yy=ROOF-34;g.fillStyle='#2b2b2b';g.fillRect(xx+8,yy+20,5,12);g.fillRect(xx+w-13,yy+20,5,12);
 const gr=g.createLinearGradient(0,yy,0,yy+24);gr.addColorStop(0,c1);gr.addColorStop(1,c2);g.fillStyle=gr;rr(g,xx,yy,w,24,6);g.fill();g.strokeStyle='#111';g.lineWidth=2;g.stroke();
 g.fillStyle='#fff';g.font='bold 14px system-ui';g.textAlign='center';g.shadowColor='#000';g.shadowBlur=3;g.fillText(name,s.x+s.w/2,yy+17);g.shadowBlur=0}
function drawBuy(g,s,nm){
 inner(g,s,()=>{g.fillStyle=g.createPattern(wallTile('#edf3ee','#c5d3c7','#abbcae'),'repeat');g.fillRect(s.x,ROOF+10,s.w,110);
  pillars(g,s,'#3a4a3f');cobble(g,s.x,G-16,s.w,16);lamp(g,s.x+62,ROOF+10);lamp(g,s.x+190,ROOF+10);counter(g,s.x+14,G);table(g,s.x+s.w-22-140,G)});
 ceilSlab(g,s,'#4a4a4e','#2c2c30','#1d1d20',11);roofSign(g,s,nm||'ПОКУПКА','#3fa66a','#1f6b3f')}
function drawSell(g,s,nm){
 inner(g,s,()=>{g.fillStyle=g.createPattern(wallTile('#f8f1e4','#e4d4b6','#ceb88f'),'repeat');g.fillRect(s.x,ROOF+10,s.w,110);
  pillars(g,s,'#52412e');cobble(g,s.x,G-16,s.w,16);lamp(g,s.x+80,ROOF+10,'rgba(255,225,170,.5)');lamp(g,s.x+200,ROOF+10,'rgba(255,225,170,.5)');
  g.fillStyle='#b3262e';g.fillRect(s.x+14,G-6,70,6);g.fillStyle='#e8c25a';for(let i=0;i<8;i++)g.fillRect(s.x+16+i*9,G-6,3,6);
  g.fillStyle='#7a4a1a';g.fillRect(s.x+26,ROOF+36,34,24);g.fillStyle='#bfe9ff';g.fillRect(s.x+29,ROOF+39,28,18);g.strokeStyle='#fff';g.lineWidth=1.5;g.beginPath();g.moveTo(s.x+43,ROOF+39);g.lineTo(s.x+43,ROOF+57);g.moveTo(s.x+29,ROOF+48);g.lineTo(s.x+57,ROOF+48);g.stroke();
  table(g,s.x+s.w-22-140,G)});
 ceilSlab(g,s,'#524a44','#2f2a26','#211d1a',23);roofSign(g,s,nm||'ПРОДАЖА','#e8892b','#a84f0a')}
function drawCasino(g,s){
 inner(g,s,()=>{for(let y=ROOF+10,k=0;y<G;y+=6,k++){g.fillStyle=k%2?'#f7f23a':'#fffb70';g.fillRect(s.x,y,s.w,6)}
  [s.x,s.x+s.w-14].forEach((xx,j)=>{g.fillStyle='#6b3b1a';g.fillRect(xx,ROOF+10,14,110);g.strokeStyle='#3d1f0a';g.lineWidth=1;for(let k=4;k<14;k+=5){g.beginPath();g.moveTo(xx+k,ROOF+10);g.lineTo(xx+k,G);g.stroke()}g.fillStyle='rgba(0,0,0,.28)';g.fillRect(xx+(j?0:10),ROOF+10,4,110)});
  g.fillStyle='#5a0a0a';g.fillRect(s.x,G-16,s.w,16);g.strokeStyle='#7d1a1a';g.lineWidth=1;for(let xx=s.x;xx<s.x+s.w;xx+=18){g.beginPath();g.moveTo(xx,G);g.lineTo(xx+9,G-14);g.lineTo(xx+18,G);g.stroke()}
  const cx=s.x+s.w/2;g.fillStyle='#ffff6a';g.strokeStyle='#000';g.lineWidth=2;g.beginPath();g.ellipse(cx,G-80,34,19,0,Math.PI,0);g.closePath();g.fill();g.stroke();
  g.beginPath();g.moveTo(cx,G-99);g.lineTo(cx,G-80);g.moveTo(cx-22,G-92);g.lineTo(cx-4,G-80);g.moveTo(cx+22,G-92);g.lineTo(cx+4,G-80);g.stroke();
  const gr=g.createRadialGradient(cx,G-45,6,cx,G-45,52);gr.addColorStop(0,'#ff1a1a');gr.addColorStop(1,'#8a0000');g.fillStyle=gr;g.fillRect(cx-34,G-80,68,80);g.strokeRect(cx-34,G-80,68,80);
  const sg=g.createLinearGradient(0,G-66,0,G-40);sg.addColorStop(0,'#fff');sg.addColorStop(1,'#cfcfcf');g.fillStyle=sg;g.fillRect(cx-26,G-66,52,26);g.lineWidth=2.5;g.strokeRect(cx-26,G-66,52,26);
  g.fillStyle='#ececec';g.fillRect(cx-20,G-30,40,10);g.lineWidth=2;g.strokeRect(cx-20,G-30,40,10)});
 g.fillStyle='#050505';g.fillRect(s.x-8,ROOF-10,s.w+16,20);g.fillStyle='#2a2a2a';g.fillRect(s.x-8,ROOF-10,s.w+16,2);roofSign(g,s,'КАЗИНО','#d4202a','#7a0a10')}
function pBar(g,x0,y0,w,h){const gr=g.createLinearGradient(0,y0,0,y0+h);gr.addColorStop(0,'#8a3cff');gr.addColorStop(1,'#5316d8');g.fillStyle=gr;g.fillRect(x0,y0,w,h);g.fillStyle='#c9a2ff';g.fillRect(x0,y0,w,1.5);g.fillStyle='#3a0fa8';for(let xx=x0+10;xx<x0+w-4;xx+=28){g.beginPath();g.ellipse(xx,y0+h/2,3,2,0,0,7);g.fill()}}
function wavyPillar(g,x0,w,c1,c2){g.fillStyle=c1;g.fillRect(x0,ROOF+10,w,110);g.strokeStyle=c2;g.lineWidth=3;g.beginPath();for(let y=ROOF+10;y<=G;y+=3){const xx=x0+w/2+3.2*Math.sin(y/9);y===ROOF+10?g.moveTo(xx,y):g.lineTo(xx,y)}g.stroke()}
function drawClick(g,s){
 inner(g,s,()=>{const cx=s.x+s.w/2,rg=g.createRadialGradient(cx,ROOF+70,8,cx,ROOF+70,160);rg.addColorStop(0,'#ff8cff');rg.addColorStop(1,'#ff10e8');g.fillStyle=rg;g.fillRect(s.x,ROOF+10,s.w,110);
  g.strokeStyle='rgba(255,255,255,.2)';g.lineWidth=1;for(let k=-120;k<s.w+120;k+=34){g.beginPath();g.moveTo(s.x+k,ROOF+10);g.lineTo(s.x+k+110,G);g.moveTo(s.x+k+110,ROOF+10);g.lineTo(s.x+k,G);g.stroke()}
  wavyPillar(g,s.x,14,'#6b1fe0','#b36bff');wavyPillar(g,s.x+s.w-14,14,'#6b1fe0','#b36bff');pBar(g,s.x,G-12,s.w,12)});
 pBar(g,s.x-8,ROOF-10,s.w+16,20);g.fillStyle='rgba(0,0,0,.35)';g.fillRect(s.x-8,ROOF+8,s.w+16,2);roofSign(g,s,'КЛИКЕР','#c026ff','#6a14c2')}
function bottle(g,bx,by,col){g.fillStyle=col;g.strokeStyle='rgba(0,0,0,.55)';g.lineWidth=1;rr(g,bx,by,9,14,3);g.fill();g.stroke();g.fillStyle='#d9c9a0';g.fillRect(bx+2.5,by-4,4,5);g.fillStyle='rgba(255,255,255,.5)';g.fillRect(bx+2,by+3,2,7)}
function orb(g,cx,cy){const gr=g.createRadialGradient(cx,cy,1,cx,cy,34);gr.addColorStop(0,'rgba(236,200,255,.95)');gr.addColorStop(.35,'rgba(176,96,255,.5)');gr.addColorStop(1,'rgba(176,96,255,0)');g.fillStyle=gr;g.fillRect(cx-36,cy-36,72,72);g.fillStyle='#fff';g.beginPath();g.arc(cx,cy,3,0,7);g.fill()}
function drawMagic(g,s){
 inner(g,s,()=>{const wg=g.createLinearGradient(0,ROOF+10,0,G);wg.addColorStop(0,'#2d1853');wg.addColorStop(1,'#170a30');g.fillStyle=wg;g.fillRect(s.x,ROOF+10,s.w,110);
  g.strokeStyle='rgba(180,107,255,.16)';g.lineWidth=1;for(let k=-120;k<s.w+120;k+=34){g.beginPath();g.moveTo(s.x+k,ROOF+10);g.lineTo(s.x+k+110,G);g.moveTo(s.x+k+110,ROOF+10);g.lineTo(s.x+k,G);g.stroke()}
  const r=rngF(5);for(let i=0;i<30;i++){g.fillStyle='rgba(235,205,255,'+(.3+r()*.6)+')';const a=s.x+16+r()*(s.w-32),b=ROOF+14+r()*70;g.fillRect(a,b,2,2);if(i%5==0){g.fillRect(a-2,b+.5,6,1);g.fillRect(a+.5,b-2,1,6)}}
  wavyPillar(g,s.x,14,'#3a1670','#7a3fd0');wavyPillar(g,s.x+s.w-14,14,'#3a1670','#7a3fd0');
  g.fillStyle='#120726';g.fillRect(s.x,G-14,s.w,14);g.strokeStyle='#3a1a66';g.lineWidth=1;for(let xx=s.x+6;xx<s.x+s.w;xx+=22){g.beginPath();g.moveTo(xx,G);g.lineTo(xx+5,G-6);g.lineTo(xx+2,G-13);g.stroke()}
  [[s.x+20,ROOF+56],[s.x+s.w-72,ROOF+56],[s.x+20,ROOF+86],[s.x+s.w-72,ROOF+86]].forEach(([a,b],i)=>{g.fillStyle='#3a2058';g.fillRect(a,b,52,4);g.fillStyle='#1d0e38';g.fillRect(a,b+4,52,2);
   [['#ff4d6d','#4dff88','#4da3ff'],['#ffd23f','#c06bff','#39ff14']][i%2].forEach((c,j)=>bottle(g,a+6+j*16,b-14,c))});
  orb(g,s.x+50,ROOF+30);orb(g,s.x+s.w-50,ROOF+30)});
 stoneRect(g,s.x-8,ROOF-10,s.w+16,20,'#2a1250','#12062a','#4a2a80',31);g.fillStyle='rgba(0,0,0,.4)';g.fillRect(s.x-8,ROOF+8,s.w+16,2);
 g.strokeStyle='#c58bff';g.lineWidth=1.2;for(let i=0;i<4;i++){const cx=s.x+32+i*62;g.beginPath();g.arc(cx,ROOF,4.5,0,7);g.moveTo(cx-6,ROOF);g.lineTo(cx+6,ROOF);g.moveTo(cx,ROOF-6);g.lineTo(cx,ROOF+6);g.stroke()}
 roofSign(g,s,'ДОМ МАГИИ','#6a2fb5','#2e1260')}
function lampPost(g,px){g.fillStyle='#2a2a2e';g.fillRect(px-2,G-78,4,78);g.fillRect(px-8,G-4,16,4);g.beginPath();g.moveTo(px-12,G-78);g.lineTo(px+12,G-78);g.lineTo(px+8,G-90);g.lineTo(px-8,G-90);g.closePath();g.fill();
 const gr=g.createRadialGradient(px,G-80,2,px,G-80,36);gr.addColorStop(0,'rgba(255,240,150,.75)');gr.addColorStop(1,'rgba(255,240,150,0)');g.fillStyle=gr;g.fillRect(px-38,G-118,76,76);g.fillStyle='#fff6b0';g.fillRect(px-6,G-80,12,3)}
function bushG(g,px,sc){[[-14,0,16],[0,-6,20],[14,0,16]].forEach(([a,b,r],i)=>{g.fillStyle=i==1?'#168a2c':'#0f6b22';g.beginPath();g.arc(px+a*sc,G-r*sc*.7+b*sc,r*sc,0,7);g.fill()});g.fillStyle='rgba(120,255,140,.25)';g.beginPath();g.arc(px-4*sc,G-22*sc,6*sc,0,7);g.fill()}
function buildWorld(){
 const c=mkC(WW,420),g=c.getContext('2d');
 const gg=g.createLinearGradient(0,G,0,420);gg.addColorStop(0,'#cdb482');gg.addColorStop(.5,'#9f8a5e');gg.addColorStop(1,'#5a4b33');g.fillStyle=gg;g.fillRect(0,G,WW,60);g.fillStyle='#e8d6a6';g.fillRect(0,G,WW,2);
 const r=rngF(99);g.strokeStyle='rgba(60,45,20,.3)';g.lineWidth=1.2;for(let i=0;i<WW/24;i++){const a=r()*WW,b=G+6+r()*48;g.beginPath();g.moveTo(a,b);g.lineTo(a+8+r()*14,b-6+r()*12);g.lineTo(a+18+r()*18,b-8+r()*16);g.stroke()}
 g.strokeStyle='rgba(60,45,20,.18)';for(let xx=0;xx<WW;xx+=64){g.beginPath();g.moveTo(xx,G+2);g.lineTo(xx-10,420);g.stroke()}
 [335,565,900,1210,1520].forEach(p=>lampPost(g,p));bushG(g,450,1);bushG(g,1790,1);
 g.fillStyle='#6b3f1d';g.fillRect(400,G-16,100,5);g.fillRect(404,G-11,5,11);g.fillRect(491,G-11,5,11);g.fillStyle='#8a5a2b';g.fillRect(400,G-30,100,4);
 drawBuy(g,L,'ПРОДАЖА');drawSell(g,R,'ПОКУПКА');drawCasino(g,C);drawClick(g,K);drawMagic(g,M);return c}
function cloud(g,cx,cy,s){[[0,5,40,11,'#dcf1ff'],[0,0,40,12,'#fff'],[-22,-5,22,10,'#fff'],[18,-8,26,12,'#fff'],[-4,-11,20,10,'#fff']].forEach(([a,b,rx,ry,col])=>{g.fillStyle=col;g.beginPath();g.ellipse(cx+a*s,cy+b*s,rx*s,ry*s,0,0,7);g.fill()})}
function buildCity(){
 const W=1400,c=mkC(W,420),g=c.getContext('2d'),r=rngF(20261017);
 const sky=g.createLinearGradient(0,0,0,360);sky.addColorStop(0,'#1fdaee');sky.addColorStop(1,'#92f8ff');g.fillStyle=sky;g.fillRect(0,0,W,420);
 for(let i=0;i<14;i++){const gx=r()*W,gy=r()*260,rg=g.createRadialGradient(gx,gy,0,gx,gy,80+r()*60);rg.addColorStop(0,'rgba(255,255,255,.2)');rg.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=rg;g.fillRect(gx-150,gy-150,300,300)}
 for(let i=0;i<14;i++)cloud(g,40+i*100+r()*40,24+r()*150,.65+r()*.7);
 const cols=[['#8aa0c4','#5d6f9c'],['#4f7fbf','#34569a'],['#7f94a6','#566177'],['#7fb0d6','#4f84ad'],['#9aa3c8','#6d759f']];
 let bx=-30;while(bx<W){const w=100+r()*90,h=150+r()*140,cc=cols[Math.floor(r()*cols.length)],top=352-h,wf=w*.72,ws=w-wf;
  g.fillStyle=cc[0];g.fillRect(bx,top,wf,h);g.fillStyle=cc[1];g.beginPath();g.moveTo(bx+wf,top);g.lineTo(bx+w,top+12);g.lineTo(bx+w,352);g.lineTo(bx+wf,352);g.closePath();g.fill();
  g.fillStyle='rgba(255,255,255,.15)';g.beginPath();g.moveTo(bx,top);g.lineTo(bx+wf,top);g.lineTo(bx+w,top+12);g.lineTo(bx+wf,top+4);g.closePath();g.fill();
  for(let cx=bx+8;cx<bx+wf-10;cx+=16)for(let cy=top+12;cy<340;cy+=26){g.fillStyle=r()<.2?'#6fdcee':'#a9f8ff';g.fillRect(cx,cy,8,14);g.fillStyle='rgba(255,255,255,.5)';g.fillRect(cx+1,cy+1,2,12)}
  bx+=w*.78+r()*30}
 g.fillStyle='#0b4f20';g.fillRect(0,352,W,12);
 for(let pass=0;pass<2;pass++)for(let xx=-10;xx<W+10;xx+=8+r()*8){const h=(pass?10:14)+r()*(pass?16:22),w=9+r()*6;g.fillStyle=pass?(r()<.5?'#0a7a1e':'#16a032'):'#0d5f27';g.beginPath();g.moveTo(xx,364);g.lineTo(xx+w/2,364-h);g.lineTo(xx+w,364);g.closePath();g.fill()}
 return c}
let cityCv=null,worldCv=null;try{cityCv=buildCity();worldCv=buildWorld()}catch(e){cityCv=worldCv=null}
function casinoScreen(){const cx=C.x+C.w/2,v=spin?[-2,2][Math.floor(performance.now()/80)%2]:window.lastR;x.font='bold 20px system-ui';x.textAlign='center';x.fillStyle=v===2?'#12a150':v===-2?'#e0202f':'#555';x.fillText(v===undefined?'X?':'X'+v,cx,G-47)}
function clickerFrac(){const b=BLK,by=b.y-(bump>0?4:0),cx=b.x+b.w+16,n=cn(),a=String(clicks%n);x.font='bold 13px system-ui';x.textAlign='center';x.lineWidth=3;x.strokeStyle='#000';x.fillStyle='#fff';
 x.strokeText(a,cx,by+12);x.fillText(a,cx,by+12);x.fillRect(cx-10,by+15,20,1.6);x.strokeText(String(n),cx,by+28);x.fillText(String(n),cx,by+28)}
function drawBlock(by){const b=BLK,g=x,bv=5;g.fillStyle='#d915ff';g.fillRect(b.x,by,b.w,b.h);
 const poly=(col,pts)=>{g.fillStyle=col;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p[0],p[1]):g.moveTo(p[0],p[1]));g.closePath();g.fill()};
 poly('#f27bff',[[b.x,by],[b.x+b.w,by],[b.x+b.w-bv,by+bv],[b.x+bv,by+bv]]);poly('#ff9bff',[[b.x,by],[b.x+bv,by+bv],[b.x+bv,by+b.h-bv],[b.x,by+b.h]]);
 poly('#8d00b3',[[b.x,by+b.h],[b.x+b.w,by+b.h],[b.x+b.w-bv,by+b.h-bv],[b.x+bv,by+b.h-bv]]);poly('#a600cf',[[b.x+b.w,by],[b.x+b.w,by+b.h],[b.x+b.w-bv,by+b.h-bv],[b.x+b.w-bv,by+bv]]);
 const rg=g.createRadialGradient(b.x+b.w/2,by+b.h/2,1,b.x+b.w/2,by+b.h/2,16);rg.addColorStop(0,'rgba(255,200,255,.5)');rg.addColorStop(1,'rgba(255,200,255,0)');g.fillStyle=rg;g.fillRect(b.x+bv,by+bv,b.w-2*bv,b.h-2*bv);
 g.strokeStyle='rgba(60,0,80,.8)';g.lineWidth=1.5;g.strokeRect(b.x,by,b.w,b.h)}
function cauldronNew(){
 const g=x,cx=M.x+M.w/2,t=performance.now()/1000,col1=brewing?'#c26bff':'#6dff3a',col2=brewing?'#7a1fd0':'#1fa81f';
 const f=g.createRadialGradient(cx,G-4,2,cx,G-4,50);f.addColorStop(0,'rgba(255,150,40,.6)');f.addColorStop(1,'rgba(255,100,0,0)');g.fillStyle=f;g.fillRect(cx-54,G-54,108,54);
 g.fillStyle='#0d0d10';g.fillRect(cx-28,G-10,7,10);g.fillRect(cx+21,G-10,7,10);
 const bg=g.createRadialGradient(cx-12,G-36,4,cx,G-28,44);bg.addColorStop(0,'#53535f');bg.addColorStop(1,'#14141a');g.fillStyle=bg;
 g.beginPath();g.moveTo(cx-36,G-46);g.bezierCurveTo(cx-46,G-10,cx-24,G-6,cx,G-6);g.bezierCurveTo(cx+24,G-6,cx+46,G-10,cx+36,G-46);g.closePath();g.fill();g.strokeStyle='#000';g.lineWidth=2;g.stroke();
 g.lineWidth=3;g.beginPath();g.arc(cx-40,G-38,6,Math.PI*.5,Math.PI*1.5);g.stroke();g.beginPath();g.arc(cx+40,G-38,6,-Math.PI*.5,Math.PI*.5);g.stroke();
 g.fillStyle='#2c2c36';g.beginPath();g.ellipse(cx,G-46,38,9,0,0,7);g.fill();g.lineWidth=2;g.stroke();
 const lg=g.createLinearGradient(0,G-52,0,G-40);lg.addColorStop(0,col1);lg.addColorStop(1,col2);g.fillStyle=lg;g.beginPath();g.ellipse(cx,G-46,32,6.5,0,0,7);g.fill();
 const n=brewing?7:3;for(let i=0;i<n;i++){const a=(t*(brewing?1.5:.55)+i*.31)%1;g.fillStyle='rgba(255,255,255,'+(.75*(1-a))+')';g.beginPath();g.arc(cx-22+i*7+Math.sin(t*3+i)*3,G-48-a*(brewing?44:18),1.8+i%3,0,7);g.fill()}
 for(let i=0;i<5;i++){const a=(t*.35+i*.2)%1,sx=cx-30+i*15+Math.sin(t*1.6+i*2)*5,sy=G-60-a*38;g.fillStyle='rgba(235,200,255,'+(.8*(1-a))+')';g.fillRect(sx-1,sy-3,2,6);g.fillRect(sx-3,sy-1,6,2)}}

/* ===== РЕЖИМ С ДЕБАФАМИ ===== */
let deb=false,debMode='min',debList=[],debReveal=null,debT=0,potCnt=0,casCnt=0,perfSales=0,outT=0,shopT=0,lookT=0;
const DEBN=['','Аллергия на воздух','Аллергия на яблоки','Аллергия на морковку','Аллергия на молоко','Аллергия на сыр','Боязнь орудий','Боязнь людей','Боязнь проиграть','Хрупкий череп','Аллергия на зелья','Пристрастный к зельям','Пристрастный к казино','Гигантизм','Карликовость','Неудачник','Толстый','Любитель яблок','Перфекционист','Любитель поесть','Всеминенавистник','Боязнь магазинов','Сегодня без чаевых','Призрак','Лентяй','Неизвестный дебаф'];
const DEBD=['','Нельзя быть вне зданий 3 с подряд','Нельзя покупать яблоки','Нельзя покупать морковку','Нельзя покупать молоко','Нельзя покупать сыр','Нельзя покупать меч','Не смотри на клиента дольше 3 с','Нельзя проигрывать в казино','Нельзя бить блок в кликере','Нельзя пить зелья','Выпей минимум 1 зелье за минуту','Сыграй в казино 1+ раз за минуту','Ты ×8 размера. Нельзя уменьшаться','Ты ×1/8 размера. Нельзя увеличиваться','Нет побед в казино и хороших зелий','Нельзя прыгать','Можно покупать только яблоки','Отказывай хотя бы раз в 10 продаж','25% что съешь купленный товар','Клиенты ждут всего 1 секунду','Нельзя быть в магазине дольше 3 с','Чаевых нет','Ты невидим','Товары — только с доставкой','Правило скрыто'];
const debActive=id=>deb&&debList.some(d=>d.real===id);
function debFail(id){if(over)return;const d=debList.find(q=>q.real===id);lose('Нарушен дебаф: '+DEBN[id]+(d&&d.unk?' (это был неизвестный дебаф!)':''));say('⚠ Дебаф нарушен!')}
function debBuy(ix,it){
 if(!deb)return;
 if(debActive(2+ix))debFail(2+ix);
 else if(debActive(17)&&ix!=0)debFail(17);
 else if(debActive(24)&&inside(R))debFail(24);
 else if(debActive(19)&&Math.random()<.25&&inv[ix]>0){inv[ix]--;say('🍴 Ты съел: '+it.n+'!')}}
function debPick(){
 const N=debMode==='all'?10:3;
 const okc=a=>{const h=i=>a.includes(i);return!((h(10)&&h(11))||(h(13)&&h(14))||(h(2)&&h(17))||(h(8)&&h(12)&&h(15))||(h(2)&&h(3)&&h(4)&&h(5)&&h(6)))};
 for(let tries=0;tries<500;tries++){
  const pool=[];for(let i=1;i<=25;i++)pool.push(i);const pick=[];
  while(pick.length<N)pick.push(pool.splice(Math.floor(Math.random()*pool.length),1)[0]);
  const real=pick.slice(),u=pick.indexOf(25);
  if(u>=0){const rest=[];for(let i=1;i<=24;i++)if(!pick.includes(i))rest.push(i);real[u]=rest[Math.floor(Math.random()*rest.length)]}
  if(okc(real)){debList=pick.map((id,k)=>({id,real:real[k],unk:id===25}));break}}
 potCnt=casCnt=perfSales=0;outT=shopT=lookT=0;PAT=debActive(20)?1:20}
function debTick(dt){
 debT+=dt;if(debReveal){debReveal.t-=dt;if(debReveal.t<=0)debReveal=null}
 const inAny=inside(L)||inside(R)||inside(C)||inside(K)||inside(M);
 outT=inAny?0:outT+dt;shopT=inAny?shopT+dt:0;lookT=(cust&&inside(L))?lookT+dt:0;
 if(debActive(1)&&outT>=3)debFail(1);
 if(debActive(21)&&shopT>=3)debFail(21);
 if(debActive(7)&&lookT>=3)debFail(7);
 if(debT>=60){debT-=60;if(debActive(11)&&potCnt==0)debFail(11);if(debActive(12)&&casCnt==0)debFail(12);
  if(!over){
   if(debMode==='min'){const un=debList.find(d=>d.unk);if(un)debReveal={t:8,txt:DEBN[un.real],d:DEBD[un.real]};debPick();say('🌀 Новые дебафы!'+(un?' Неизвестный был: '+DEBN[un.real]:''))}
   else{potCnt=casCnt=0;if(debActive(11)||debActive(12))say('🌀 Новая минута — проверка обязательств')}}}}
function debStat(r){
 if(r==1&&outT>.05)return 'на улице: '+outT.toFixed(1)+' / 3 с';
 if(r==21&&shopT>.05)return 'в магазине: '+shopT.toFixed(1)+' / 3 с';
 if(r==7&&lookT>.05)return 'смотришь на клиента: '+lookT.toFixed(1)+' / 3 с';
 if(r==11)return 'зелий за минуту: '+potCnt;
 if(r==12)return 'игр в казино за минуту: '+casCnt;
 if(r==18)return 'продаж без отказа: '+perfSales+' / 10';
 return''}
function debShort(r){
 if(r==1&&outT>.05)return outT.toFixed(1)+'/3';
 if(r==21&&shopT>.05)return shopT.toFixed(1)+'/3';
 if(r==7&&lookT>.05)return lookT.toFixed(1)+'/3';
 if(r==11)return String(potCnt);
 if(r==12)return String(casCnt);
 if(r==18)return perfSales+'/10';
 return''}
function drawDeb(){
 const w=232,x0=662,y0=6,cmp=debList.length>3,rh=cmp?15:30,h=24+debList.length*rh;
 x.fillStyle='#000b';x.fillRect(x0,y0,w,h);x.textAlign='left';x.font='bold 12px system-ui';x.fillStyle='#2dd4bf';
 x.fillText(debMode==='all'?'🌀 10 дебафов на всю игру':'🌀 Дебафы · новые через '+fmt(Math.max(0,Math.ceil(60-debT))),x0+8,y0+16);
 debList.forEach((d,i)=>{const yy=y0+24+i*rh,hid=d.unk&&!over,st=hid?'':(cmp?debShort(d.real):debStat(d.real));
  const nm=hid?'❓ '+DEBN[25]:(d.unk?'❓ '+DEBN[d.real]:DEBN[d.id]);
  if(cmp){x.font='bold 11px system-ui';x.fillStyle=st?'#ffcf70':'#fff';x.fillText(nm+(st?' · '+st:''),x0+8,yy+11)}
  else{x.font='bold 12px system-ui';x.fillStyle='#fff';x.fillText(nm,x0+8,yy+10);
   x.font='10.5px system-ui';x.fillStyle=st?'#ffcf70':'#bbb';x.fillText(st||(hid?'Правило скрыто — не нарушай его!':DEBD[d.unk?d.real:d.id]),x0+8,yy+23)}});
 if(debReveal){const ry=y0+h+6;x.fillStyle='#000b';x.fillRect(x0,ry,w,40);x.font='bold 12px system-ui';x.fillStyle='#ffd23f';x.fillText('❓ Неизвестный дебаф был:',x0+8,ry+15);x.fillStyle='#fff';x.fillText(debReveal.txt,x0+8,ry+31)}
 x.textAlign='center'}
function fillDebAll(){debAll.textContent='';for(let i=1;i<=25;i++){const li=document.createElement('li');li.textContent=DEBN[i]+' — '+(i==25?'это может быть любой другой дебаф, но ты не знаешь какой':DEBD[i]);debAll.appendChild(li)}}
fillDebAll();
debBtn.onclick=()=>{debCh.style.display='flex'};
debBtn1.onclick=()=>{debMode='min';reset('d');debCh.style.display='none';altm.style.display='none';menuShow(false)};
debBtn2.onclick=()=>{debMode='all';reset('d');debCh.style.display='none';altm.style.display='none';menuShow(false)};
debChX.onclick=()=>{debCh.style.display='none'};
debInfoBtn.onclick=()=>{debInfo.style.display=debInfo.style.display=='none'?'block':'none'};
rivalBtn.onclick=()=>{rivalIntro.style.display='flex'};
rivalGo.onclick=()=>{reset('r');rivalIntro.style.display='none';altm.style.display='none';menuShow(false)};
rivalX.onclick=()=>{rivalIntro.style.display='none'};
rivalInfoBtn.onclick=()=>{rivalInfo.style.display=rivalInfo.style.display=='none'?'block':'none'};
bf.onclick=sellBad;rs.onclick=restart;
setLabels();try{localStorage.removeItem('shoplang')}catch(e){}
const fmtM=n=>n>=1e15?n.toExponential(2).replace('e+','e'):String(n);
function draw(){
 {const rt=kid?'✨ Возродиться — бесплатно':'✨ Возродиться — $500';if(rvLast!==rt){rvLast=rt;rv.textContent=rt}}rv.style.display=over=='lose'&&kid?'inline-block':'none';rs.style.display=(over=='lose'||(over&&NET&&NET.active))?'inline-block':'none';tl.style.visibility=tr.style.visibility=tj.style.visibility=(over&&!editing)?'hidden':'visible';
 x.clearRect(0,0,900,420);
 const gn=!gfxOld&&cityCv&&worldCv;
 if(gn)x.drawImage(cityCv,-Math.round(cam*0.5),0);else{x.fillStyle='#87c4e8';x.fillRect(0,0,900,420)}
 x.save();x.translate(-Math.round(cam),0);
 if(gn){x.drawImage(worldCv,0,0);casinoScreen();clickerFrac();cauldronNew();customer()}else{
 x.fillStyle='#9aa0a6';x.fillRect(0,G,WW,60);
 x.fillStyle='#c9ced3';x.fillRect(L.x+L.w,G,R.x-L.x-L.w,60);x.fillRect(R.x+R.w,G,C.x-R.x-R.w,60);x.fillRect(C.x+C.w,G,K.x-C.x-C.w,60);x.fillRect(K.x+K.w,G,M.x-K.x-K.w,60);
 x.fillStyle='#fff8';for(let i=300;i<600;i+=40)x.fillRect(i,G+28,22,4);
 shop(L,'ПРОДАЖА','#d9a066');shop(R,'ПОКУПКА','#7fb685');shop(C,'КАЗИНО','#6a4c93',true);shop(K,'КЛИКЕР','#ff9ccf','clk');shop(M,'ДОМ МАГИИ','#5a3d8a','magic');cauldron();customer();}
 
 {const by=BLK.y-(bump>0?4:0);if(gn)drawBlock(by);else{x.fillStyle='#ffb703';x.fillRect(BLK.x,by,BLK.w,BLK.h);x.strokeStyle='#7a4a00';x.lineWidth=3;x.strokeRect(BLK.x,by,BLK.w,BLK.h);x.fillStyle='#7a4a00';x.font='bold 18px system-ui';x.textAlign='center';x.fillText('?',BLK.x+20,by+19)}}
 if(NET&&NET.active)NET.drawOpp(x);
 if(!debActive(23)){x.save();x.translate(p.x,p.y);x.scale(sc,sc);sq(x,0,0,skin.c,skin.e,skin.m,skin.g);x.restore()}
 if(!noPop){sellPanel();if(inside(R))buyPanel();if(inside(C))casinoPanel();if(inside(K))clickPanel();if(inside(M))magicPanel()}
 x.restore();
 x.fillStyle='#000a';x.fillRect(250,6,400,70);x.fillStyle='#fff';x.textAlign='center';x.font='bold 16px system-ui';
 x.fillText('💰 $'+fmtM(money)+(hard?'   🔥 осталось ⏱ '+fmt(Math.max(0,Math.ceil(1500-tm))):(hw?'   🎃 ⏱ ':kid?'   🧒 ⏱ ':deb?'   🌀 ⏱ ':rival?'   🏪 ⏱ ':'   ⏱ ')+fmt(tm))+'   🧾 '+sales,450,26);x.font='13px system-ui';
 x.fillText('🍎'+inv[0]+'  🥕'+inv[1]+'  🥛'+inv[2]+'  🧀'+inv[3]+'  🗡'+inv[4]+'   📢 ур.'+ad+'  👟 ур.'+spLvl(),450,44);
 x.textAlign='left';x.font='12px system-ui';fx.forEach((e,i)=>{x.fillStyle='#000a';x.fillRect(6,6+i*20,190,18);x.fillStyle='#fff';x.fillText(FXN[e.k]+'  '+fmt(Math.ceil(e.t)),12,19+i*20)});if(hw){const i=fx.length;x.fillStyle='#000a';x.fillRect(6,6+i*20,190,18);x.fillStyle='#ffb347';x.fillText('🎃 Новый эффект через '+fmt(Math.ceil(hwT)),12,19+i*20)}if(deb)drawDeb();x.textAlign='center';
 if(rival)drawRating();else{x.fillStyle='#ffd23f';x.fillText('Магазин: '+starTxt()+' | чаевые '+(hard?'нет':(tipRange()[0]+tipBonus())+'…'+(tipRange()[1]+tipBonus())+'%')+' | отказы '+(hard?'1 = конец':rej+'/3'),450,62);}
 if(NET&&NET.active)NET.drawHud(x);
 x.font='12px system-ui';x.fillStyle='#fff';x.fillText((hard?'Hard Mode: доставки нет, товары только в правом магазине':'Вне магазина дороже: 1–5 = $'+items.map(i=>i.out).join(' / $'))+'   |   ⭐8 справа: $'+starPrice(),450,G+50);
 if(msgT>0){x.font='bold 15px system-ui';x.fillStyle='#000a';x.fillRect(240,366,420,26);x.fillStyle='#fff';x.fillText(msg,450,385)}
 if(over){x.fillStyle='#000d';x.fillRect(0,0,900,420);x.fillStyle='#fff';x.textAlign='center';x.font='bold 36px system-ui';
  if(NET&&NET.active)NET.drawOver(x);else{x.fillText(over=='win'?'🏁 Ты купил конец игры!':'💀 Игра проиграна',450,190);x.font='16px system-ui';
  x.fillText((over=='win'?(hard?'Hard Mode пройден!'+(newAch.includes('hard')?' Демон разблокирован':''):hw?'Хеллоуинский режим пройден! 🎃':kid?'Детский режим пройден! 🧒':deb?'Режим с дебафами пройден! 🌀':rival?'Магазин конкурента обанкротился! 💥':'Победа!'+(newAch.includes('normal')?' Крипер разблокирован':'')):why)+'  ⏱ '+fmt(tm),450,225);x.fillText(over=='lose'?(!kid?'Возрождения в этом режиме нет — R или «Ресет», чтобы начать сначала':'R — начать заново   |   V / кнопка «Возродиться» — продолжить '+(kid?'бесплатно':'за $500')):'Нажми R, чтобы начать заново',450,255);
  if(over=='win'&&lastTime>0)x.fillText('⏱ '+fmtT(lastTime)+(newRec?'  —  новый рекорд! 🏆':'  —  рекорд: '+fmtT(lastBest)),450,285);
  if(over=='lose'&&msgT>0){x.fillStyle='#ff8080';x.fillText(msg,450,315)}
  }}}
(function loop(t){const dt=Math.min(.1,(t-last)/1000);last=t;if(!paused)update(dt);draw();requestAnimationFrame(loop)})(performance.now());
menuRender();
</script>
</body></html>
