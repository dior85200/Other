<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>2026 聖誕・台東山海慢活｜Model Y 四天三夜互動旅行手冊</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      color-scheme: light;
      --paper: #f5f2eb;
      --surface: #fffdf8;
      --ink: #233c39;
      --muted: #586a63;
      --line: #d8d9ce;
      --accent: #a34f36;
      --sage: #e4ebe2;
      --serif: 'Noto Serif TC', 'Songti TC', Georgia, serif;
      --sans: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font-family: var(--sans);
      font-size: 15px;
      line-height: 1.7;
      -webkit-font-smoothing: antialiased;
      padding-bottom: 72px;
    }
    button, textarea { font: inherit; }
    button, a { -webkit-tap-highlight-color: transparent; }
    button { cursor: pointer; }
    a { color: inherit; }
    :focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; }
    .scenery-layer { display: none; }
    header {
      position: relative;
      overflow: hidden;
      background: #e8e5d9;
      border-bottom: 1px solid #bfc9ba;
    }
    .hero-inner {
      position: relative;
      max-width: 1200px;
      min-height: 390px;
      margin: auto;
      padding: 44px clamp(22px, 5vw, 70px) 34px;
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      justify-content: center;
    }
    .hero-art {
      position: absolute;
      inset: 0 0 0 auto;
      width: 65%;
      height: 100%;
      pointer-events: none;
    }
    .hero-art svg { width: 100%; height: 100%; display: block; }
    .hero-inner > :not(.hero-art) { position: relative; z-index: 1; }
    .edition-tag, .dashboard-kicker {
      font-family: Georgia, serif;
      letter-spacing: .19em;
      font-size: .72rem;
      font-weight: 700;
      text-transform: uppercase;
    }
    .edition-tag {
      color: var(--accent);
      border-top: 2px solid var(--accent);
      padding-top: 8px;
      margin-bottom: 17px;
    }
    header h1 {
      font-family: var(--serif);
      font-size: clamp(2rem, 4.8vw, 3.65rem);
      font-weight: 700;
      letter-spacing: .025em;
      line-height: 1.3;
      margin: 0 0 9px;
      color: var(--ink);
    }
    .subtitle { margin: 0; color: #465d55; font-size: clamp(.9rem, 1.5vw, 1.07rem); }
    .countdown-bar {
      display: inline-flex;
      gap: 6px;
      align-items: center;
      margin-top: 22px;
      padding: 6px 12px;
      border: 1px solid #b9c5b7;
      background: rgba(255,253,248,.76);
      border-radius: 5px;
      color: var(--muted);
      font-size: .8rem;
    }
    .countdown-bar strong { color: var(--ink); font-variant-numeric: tabular-nums; }
    .meta-pills { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 13px; max-width: 560px; }
    .meta-pill {
      padding: 4px 9px;
      border: 1px solid #bbc6b7;
      border-radius: 4px;
      background: rgba(245,242,235,.8);
      color: #40564e;
      font-size: .72rem;
    }
    .highlight-pill { color: #843e2c; border-color: #c9a18e; }
    .main-container { max-width: 1020px; padding: 20px 20px 40px; margin: auto; }
    .nav-dock {
      display: grid;
      grid-template-columns: repeat(4, minmax(0,1fr));
      position: sticky;
      top: 8px;
      z-index: 10;
      padding: 5px;
      margin-bottom: 22px;
      border: 1px solid var(--line);
      border-radius: 10px;
      background: rgba(255,253,248,.96);
      box-shadow: 0 5px 18px #233c3910;
      backdrop-filter: blur(12px);
    }
    .nav-btn, .sub-pill {
      border: 0;
      background: transparent;
      color: var(--muted);
      font-weight: 500;
      padding: 10px 5px;
      border-radius: 6px;
      font-size: .9rem;
    }
    .nav-btn.active { background: var(--ink); color: #fffdf8; font-weight: 700; }
    .dashboard, .panel-card {
      border: 1px solid var(--line);
      border-radius: 12px;
      background: var(--surface);
      padding: 20px 22px;
      margin-bottom: 20px;
    }
    .dashboard { border-top: 3px solid #859985; }
    .dashboard-top, .progress-head, .food-head, .night-title, .stop-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }
    .dashboard-top { flex-wrap: wrap; margin-bottom: 15px; }
    .dashboard-kicker { color: var(--accent); margin-bottom: 3px; }
    .dashboard-title, .chapter-header h2, .panel-card h3 {
      font-family: var(--serif);
      font-weight: 700;
      color: var(--ink);
    }
    .dashboard-title { font-size: 1.2rem; }
    .print-action-btn, .stop-done-toggle {
      border: 1px solid var(--line);
      border-radius: 6px;
      background: transparent;
      color: var(--ink);
      padding: 6px 11px;
      font-size: .8rem;
    }
    .dashboard-grid { display: grid; grid-template-columns: repeat(3,minmax(0,1fr)); gap: 8px; }
    .dash-stat { padding: 10px 5px; background: #edf0e7; border-radius: 7px; text-align: center; }
    .dash-stat strong { display: block; font-family: Georgia, var(--serif); font-size: 1.15rem; }
    .dash-stat span, .progress-head { font-size: .76rem; color: var(--muted); }
    .progress-head { margin: 14px 0 6px; }
    .progress-track { height: 6px; background: #e4e5da; border-radius: 10px; overflow: hidden; }
    .progress-fill { height: 100%; width: 0; background: #66846e; transition: width .2s; }
    .view-section, .day-group { display: none; }
    .view-section.active, .day-group.active { display: block; }
    .pill-scroller {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding: 2px 1px 9px;
      margin-bottom: 8px;
      scrollbar-width: thin;
    }
    .sub-pill {
      white-space: nowrap;
      border: 1px solid var(--line);
      border-radius: 30px;
      background: var(--surface);
      padding: 7px 14px;
      font-size: .82rem;
    }
    .sub-pill.active { background: var(--ink); border-color: var(--ink); color: white; }
    .chapter-header {
      position: relative;
      padding: 19px 0 14px;
      border-top: 1px solid #aebbac;
      margin: 12px 0 4px;
    }
    .chapter-header h2 { font-size: clamp(1.2rem, 2.7vw, 1.65rem); line-height: 1.45; margin: 0 0 5px; }
    .chapter-header p { color: var(--muted); margin: 0; font-size: .85rem; }
    .daily-map-links {
      border: 1px solid #cbd6c8;
      background: var(--sage);
      padding: 12px 15px;
      border-radius: 8px;
      margin: 0 0 15px;
    }
    .daily-map-links strong { font-size: .88rem; color: var(--ink); }
    .daily-map-actions, .action-row { display: flex; flex-wrap: wrap; gap: 7px; align-items: center; }
    .daily-map-actions { margin: 7px 0 4px; }
    .daily-map-links small { color: var(--muted); font-size: .73rem; }
    .timeline { padding-left: 17px; border-left: 1px solid #b9c6b7; margin: 0 0 28px 5px; }
    .stop-card, .food-card {
      position: relative;
      border: 1px solid var(--line);
      background: var(--surface);
      border-radius: 10px;
      padding: 16px 18px;
      margin-bottom: 12px;
      box-shadow: 0 3px 9px #233c3908;
    }
    .stop-card::before {
      content: '';
      position: absolute;
      left: -22px;
      top: 21px;
      width: 8px;
      height: 8px;
      background: #708875;
      border: 2px solid var(--paper);
      border-radius: 50%;
    }
    .stop-card.completed { background: #edf3e9; border-color: #9bb39d; }
    .stop-top { margin-bottom: 5px; }
    .time-badge, .food-badge, .soc-pill {
      border-radius: 4px;
      padding: 2px 8px;
      background: #e7ece2;
      color: #3e5846;
      font-size: .73rem;
      font-weight: 600;
    }
    .time-badge { font-family: Georgia, var(--sans); font-size: .86rem; font-variant-numeric: tabular-nums; }
    .spot-type { color: var(--accent); font-size: .75rem; }
    .stop-card h3, .food-title, .night-title {
      color: var(--ink);
      font-weight: 700;
      font-size: 1.04rem;
      margin: 0 0 5px;
    }
    .stop-card p, .food-desc, .night-block p { margin: 0; color: #43564e; font-size: .9rem; }
    .ev-tip {
      margin-top: 9px;
      padding: 7px 10px;
      border-left: 3px solid #9aab94;
      background: #edf0e7;
      color: #455d4b;
      font-size: .8rem;
      border-radius: 0 5px 5px 0;
    }
    .action-row { margin-top: 11px; }
    .nav-link-btn {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      text-decoration: none;
      border: 1px solid #bccbbb;
      background: #f6f8f1;
      color: #365540;
      border-radius: 6px;
      padding: 5px 10px;
      font-size: .78rem;
      font-weight: 600;
    }
    .nav-link-btn:hover, .print-action-btn:hover, .stop-done-toggle:hover { background: #e3eadf; }
    .stop-done-toggle.is-done { background: var(--ink); border-color: var(--ink); color: white; }
    .food-grid { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 12px; }
    .food-card { display: flex; flex-direction: column; align-items: flex-start; justify-content: space-between; margin: 0; }
    .food-card.hidden { display: none; }
    .food-head { align-items: flex-start; flex-wrap: wrap; }
    .food-note { color: var(--accent); font-size: .78rem; margin: 8px 0; }
    .panel-card h3 { font-size: 1.15rem; margin: 0 0 12px; padding-bottom: 8px; border-bottom: 1px solid var(--line); }
    .night-block { padding: 11px 0; border-bottom: 1px solid var(--line); }
    .night-block:last-child { border-bottom: 0; padding-bottom: 0; }
    .night-title { flex-wrap: wrap; }
    .check-group-title { font-weight: 700; color: var(--accent); font-size: .88rem; margin: 16px 0 7px; }
    .check-row {
      display: flex;
      align-items: flex-start;
      gap: 9px;
      padding: 9px 11px;
      border: 1px solid var(--line);
      border-radius: 7px;
      background: #f8f7f0;
      margin-bottom: 6px;
      cursor: pointer;
      font-size: .88rem;
    }
    .check-row input { accent-color: var(--ink); width: 17px; height: 17px; flex-shrink: 0; margin-top: 3px; }
    .check-row.checked span { text-decoration: line-through; color: var(--muted); }
    .memo-box {
      width: 100%;
      min-height: 120px;
      padding: 11px;
      border: 1px solid var(--line);
      border-radius: 7px;
      background: #f8f7f0;
      color: var(--ink);
      resize: vertical;
    }
    .save-status { text-align: right; color: var(--muted); font-size: .75rem; }
    .top-button {
      position: fixed;
      right: 16px;
      bottom: 18px;
      width: 43px;
      height: 43px;
      border-radius: 50%;
      border: 1px solid #8da38f;
      background: var(--ink);
      color: white;
      box-shadow: 0 4px 12px #233c3925;
      z-index: 12;
    }
    @media (max-width: 680px) {
      .hero-inner { min-height: 0; padding: 26px 20px 172px; justify-content: flex-start; }
      .hero-art { inset: auto 0 0; width: 100%; height: 165px; }
      .edition-tag { margin-bottom: 11px; }
      .countdown-bar { margin-top: 13px; }
      .meta-pills { margin-top: 9px; }
      .main-container { padding: 13px 12px 28px; }
      .nav-dock { top: 4px; margin-bottom: 13px; }
      .nav-btn { font-size: .77rem; padding: 9px 2px; }
      .dashboard, .panel-card { padding: 14px; }
      .dash-stat strong { font-size: .96rem; }
      .dash-stat span { font-size: .67rem; }
      .food-grid { grid-template-columns: 1fr; }
      .stop-card { padding: 13px; }
    }
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after { transition-duration: .01ms !important; animation-duration: .01ms !important; }
    }
    @media print {
      body { background: white; padding: 0; }
      .hero-art, .nav-dock, .pill-scroller, .top-button, .print-action-btn, .stop-done-toggle { display: none !important; }
      .hero-inner { min-height: 0; padding: 16px; }
      .view-section, .day-group { display: block !important; }
      .stop-card, .food-card, .panel-card { break-inside: avoid; box-shadow: none; }
      .main-container { max-width: none; }
    }
  </style>
</head>
<body>

  <div class="scenery-layer" aria-hidden="true">
    <div class="starfield"></div>
  </div>

  <header>
    <div class="hero-inner">
      <div class="hero-art" aria-hidden="true">
        <svg viewBox="0 0 760 400" preserveAspectRatio="xMaxYMid slice" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="sky" x2="0" y2="1"><stop stop-color="#c6d3c6"/><stop offset=".58" stop-color="#e8d7b7"/><stop offset="1" stop-color="#d9b591"/></linearGradient>
            <linearGradient id="fade"><stop stop-color="#e8e5d9"/><stop offset=".34" stop-color="#e8e5d9" stop-opacity=".12"/><stop offset=".58" stop-color="#e8e5d9" stop-opacity="0"/></linearGradient>
            <linearGradient id="sea" x2=".2" y2="1"><stop stop-color="#8caeaa"/><stop offset="1" stop-color="#426b68"/></linearGradient>
            <clipPath id="ridge"><path d="M0 269 L75 224 124 231 185 178 230 202 305 139 342 157 391 119 427 154 474 165 538 219 590 229 656 274 760 290 760 400 0 400Z"/></clipPath>
            <filter id="grain"><feTurbulence type="fractalNoise" baseFrequency=".72" numOctaves="3" stitchTiles="stitch"/></filter>
          </defs>
          <path fill="url(#sky)" d="M0 0H760V400H0z"/>
          <circle cx="567" cy="91" r="36" fill="#f4dfaa" opacity=".95"/>
          <circle cx="567" cy="91" r="43" fill="none" stroke="#f1dfb9" stroke-width="1" opacity=".8"/>
          <path d="M0 241 L74 207 115 215 183 165 227 187 288 147 332 161 387 131 425 157 488 169 548 214 599 225 657 250 760 257 V400H0Z" fill="#a7b5a3"/>
          <path d="M0 269 L75 224 124 231 185 178 230 202 305 139 342 157 391 119 427 154 474 165 538 219 590 229 656 274 760 290 760 400 0 400Z" fill="#688776"/>
          <g clip-path="url(#ridge)" fill="none" stroke="#c0cdb2" stroke-width="1" opacity=".38">
            <path d="M-25 229 Q75 174 142 208 T290 162 T427 145 Q490 158 555 221 T785 274"/>
            <path d="M-25 237 Q75 182 142 215 T290 170 T427 153 Q490 166 555 228 T785 281"/>
            <path d="M-25 245 Q75 190 142 222 T290 178 T427 161 Q490 174 555 235 T785 288"/>
            <path d="M-25 253 Q75 198 142 229 T290 186 T427 169 Q490 182 555 242 T785 295"/>
            <path d="M-25 261 Q75 206 142 236 T290 194 T427 177 Q490 190 555 249 T785 302"/>
            <path d="M-25 269 Q75 214 142 243 T290 202 T427 185 Q490 198 555 256 T785 309"/>
            <path d="M-25 277 Q75 222 142 250 T290 210 T427 193 Q490 206 555 263 T785 316"/>
            <path d="M-25 285 Q75 230 142 257 T290 218 T427 201 Q490 214 555 270 T785 323"/>
            <path d="M-25 293 Q75 238 142 264 T290 226 T427 209 Q490 222 555 277 T785 330"/>
            <path d="M-25 301 Q75 246 142 271 T290 234 T427 217 Q490 230 555 284 T785 337"/>
            <path d="M-25 309 Q75 254 142 278 T290 242 T427 225 Q490 238 555 291 T785 344"/>
            <path d="M-25 317 Q75 262 142 285 T290 250 T427 233 Q490 246 555 298 T785 351"/>
            <path d="M-25 325 Q75 270 142 292 T290 258 T427 241 Q490 254 555 305 T785 358"/>
            <path d="M-25 333 Q75 278 142 299 T290 266 T427 249 Q490 262 555 312 T785 365"/>
            <path d="M-25 341 Q75 286 142 306 T290 274 T427 257 Q490 270 555 319 T785 372"/>
          </g>
          <path d="M0 305 Q135 247 217 258 T378 236 Q424 247 477 273 T591 303 L760 310 V400H0Z" fill="#42675a"/>
          <path d="M0 340 Q161 296 276 300 Q405 284 512 298 Q624 309 760 284 V400H0Z" fill="url(#sea)"/>
          <path d="M0 353 Q160 309 278 310 Q408 297 511 305" fill="none" stroke="#d4d3b6" stroke-width="2" opacity=".8"/>
          <g fill="none" stroke="#c0d3c7" stroke-width="1" opacity=".46">
            <path d="M240 326 Q390 313 520 323 T790 302"/>
            <path d="M223 336 Q390 324 520 333 T790 315"/>
            <path d="M206 346 Q390 335 520 343 T790 328"/>
            <path d="M189 356 Q390 346 520 353 T790 341"/>
            <path d="M172 366 Q390 357 520 363 T790 354"/>
            <path d="M155 376 Q390 368 520 373 T790 367"/>
            <path d="M138 386 Q390 379 520 383 T790 380"/>
            <path d="M121 396 Q390 390 520 393 T790 393"/>
          </g>
          <path d="M0 0H760V400H0z" filter="url(#grain)" opacity=".055"/>
          <path d="M0 0H760V400H0z" fill="url(#fade)"/>
          <g fill="#f8f5e8" text-anchor="end" font-family="Georgia, serif"><text x="731" y="361" font-size="17" letter-spacing="3">TAITUNG</text><text x="731" y="382" font-size="10" letter-spacing="2">EAST COAST · TAIWAN</text></g>
        </svg>
      </div>
    <div class="edition-tag">Travel Journal · Taiwan / Vol. 01</div>
    <h1>2026 聖誕・台東山海慢活</h1>
    <p class="subtitle">Tesla Model Y 四天三夜全車宿互動旅行手冊</p>
    <div class="countdown-bar">
      <span>距離啟程：</span>
      <strong id="countdownText">計算中...</strong>
    </div>
    <div class="meta-pills">
      <span class="meta-pill">12/24 (四) 18:30 台中太平出發</span>
      <span class="meta-pill">12/27 (日) 滿電返程</span>
      <span class="meta-pill highlight-pill">🎄 聖誕燈飾 × 知本溫泉 × 免費車宿</span>
    </div>
    </div>
  </header>

  <main class="main-container">
    <nav class="nav-dock" aria-label="主導覽">
      <button type="button" class="nav-btn active" data-tab="itinerary">每日行程</button>
      <button type="button" class="nav-btn" data-tab="food">美食總覽</button>
      <button type="button" class="nav-btn" data-tab="ev">補電與澡點</button>
      <button type="button" class="nav-btn" data-tab="checklist">清單與筆記</button>
    </nav>

    <section class="dashboard">
      <div class="dashboard-top">
        <div>
          <div class="dashboard-kicker">TRIP PROGRESS</div>
          <div class="dashboard-title">四天三夜行程進度追蹤</div>
        </div>
        <button type="button" class="print-action-btn" onclick="window.print()">🖨️ 列印 / 另存 PDF</button>
      </div>
      <div class="dashboard-grid">
        <div class="dash-stat"><strong>4 天 3 夜</strong><span>12/24 – 12/27</span></div>
        <div class="dash-stat"><strong id="doneStopsCount">0 / 16</strong><span>已完成行程站點</span></div>
        <div class="dash-stat"><strong id="doneChecksCount">0 / 16</strong><span>已打包必帶物品</span></div>
      </div>
      <div class="progress-head">
        <span>整體完成度</span>
        <span id="progressPercent">0%</span>
      </div>
      <div class="progress-track">
        <div class="progress-fill" id="progressFill"></div>
      </div>
    </section>

    <section id="tab-itinerary" class="view-section active">
      <div class="pill-scroller" aria-label="選擇天數">
        <button type="button" class="sub-pill active" data-day="all">全部總覽</button>
        <button type="button" class="sub-pill" data-day="day0">Day 0 · 12/24</button>
        <button type="button" class="sub-pill" data-day="day1">Day 1 · 12/25</button>
        <button type="button" class="sub-pill" data-day="day2">Day 2 · 12/26</button>
        <button type="button" class="sub-pill" data-day="day3">Day 3 · 12/27</button>
      </div>

      <div class="day-group active" data-day-group="day0">
        <div class="chapter-header">
          <h2>Day 0｜12/24 (四) 平安夜南下・潮州宵夜與離峰快充</h2>
          <p>Night 1 車宿：枋寮漁港停車場（首選）／ 品味軒休息站（備案）</p>
        </div>
        <div class="daily-map-links">
          <strong>📍 Google Maps 每日開車路線</strong>
          <div class="daily-map-actions">
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E5%8F%B0%E4%B8%AD%E5%B8%82%E5%A4%AA%E5%B9%B3%E5%8D%80&amp;destination=%E6%9E%8B%E5%AF%AE%E6%BC%81%E6%B8%AF%E5%81%9C%E8%BB%8A%E5%A0%B4&amp;waypoints=%E6%BD%AE%E5%B7%9E%E5%B0%91%E5%B9%B4%E9%9B%9E%E5%AE%B5%E5%A4%9C%7C%E5%85%A8%E5%9C%8B%E7%89%B9%E6%80%A5%E9%9B%BB%20%E5%8D%97%E5%B7%9E%E7%AB%99">台中太平 → 枋寮漁港 ↗</a>
          </div>
          <small>路線採用主要行程，備案可使用下方各景點地圖連結。</small>
        </div>
        <div class="timeline">
          <article class="stop-card" data-stop-id="d0-1">
            <div class="stop-top"><span class="time-badge">18:30</span><span class="spot-type">出發</span></div>
            <h3>台中太平在家洗好澡・滿電啟程</h3>
            <p>出發前梳洗完畢，電量充至 90%～100%；走台 74 線接國道 3 號一路往南（純車程約 2.5 小時）。</p>
            <div class="action-row">
              <button type="button" class="stop-done-toggle" data-toggle-stop="d0-1">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d0-2">
            <div class="stop-top"><span class="time-badge">20:40 – 20:55</span><span class="spot-type">宵夜外帶</span></div>
            <h3>潮州交流道順路外帶宵夜</h3>
            <p>下國道 3 號潮州交流道進市區外帶熱食（皆僅收現金）；建議提前確認取餐時間，避免帶去充電時冷掉。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=潮州宵夜">📍 導航潮州</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d0-2">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d0-3">
            <div class="stop-top"><span class="time-badge">21:05 – 21:30</span><span class="spot-type">CCS2 快充</span></div>
            <h3>全國特急電（南州站）離峰補電＋車上吃宵夜</h3>
            <p>務必等 21:00 後再插槍，享平日離峰每度 NT$5.9，CCS2 免轉接頭充至 85%～90%。旁邊 7-11 約 23:00 打烊，可順買飲水與隔早零食。</p>
            <div class="ev-tip">⚡ 屏東縣南州鄉勝利路 38-6 號｜平日 21:00–15:00 與假日全天離峰</div>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=屏東縣南州鄉勝利路38-6號">📍 導航南州站</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d0-3">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d0-4">
            <div class="stop-top"><span class="time-badge">21:50</span><span class="spot-type">免費車宿</span></div>
            <h3>進場休息：枋寮漁港 / 品味軒休息站</h3>
            <p>首選枋寮漁港停車場（安靜＋公廁）；若遇滿位或風大，改停品味軒休息站（停靠海側車位，有 24H 全家與無障礙廁所）。</p>
            <div class="ev-tip">🌙 開啟「露營模式」恆溫 22°C、關閉「哨兵模式」省電；前窗開 1～2 公分微縫搭通風網減少結露。</div>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=枋寮漁港停車場">📍 枋寮漁港</a>
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=品味軒休息站">📍 品味軒</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d0-4">✓ 標記完成</button>
            </div>
          </article>
        </div>
      </div>

      <div class="day-group active" data-day-group="day1">
        <div class="chapter-header">
          <h2>Day 1｜12/25 (五) 聖誕節・白天南迴看海與市區燈會夜</h2>
          <p>Night 2 車宿：臺東海濱公園（向陽樹前靠海側）／ 卑南利嘉林道入口</p>
        </div>
        <div class="daily-map-links">
          <strong>📍 Google Maps 每日開車路線</strong>
          <div class="daily-map-actions">
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E6%9E%8B%E5%AF%AE%E6%BC%81%E6%B8%AF%E5%81%9C%E8%BB%8A%E5%A0%B4&amp;destination=%E6%B5%B7%E7%99%92%E5%B0%8F%E6%9D%91%E5%92%96%E5%95%A1%E5%BA%97&amp;waypoints=%E5%A4%A7%E6%AD%A6%E4%B9%8B%E5%BF%83%E5%8D%97%E8%BF%B4%E9%A9%9B%7C%E6%98%9F%E6%B2%B3%E6%9C%88%E6%98%A0%20%E5%A4%AA%E9%BA%BB%E9%87%8C%7C%E8%8F%AF%E6%BA%90%E6%B5%B7%E7%81%A3">枋寮 → 華源海灣 ↗</a>
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E6%B5%B7%E7%99%92%E5%B0%8F%E6%9D%91%E5%92%96%E5%95%A1%E5%BA%97&amp;destination=%E8%87%BA%E6%9D%B1%E7%B8%A3%E8%AD%B0%E6%9C%83&amp;waypoints=%E7%9C%9F%E5%96%84%E5%B1%85%E6%B0%91%E5%AE%BF%20%E5%8F%B0%E6%9D%B1%7C%E9%90%B5%E8%8A%B1%E6%96%B0%E8%81%9A%E8%90%BD%7C%E8%87%BA%E6%9D%B1%E7%B8%A3%E6%94%BF%E5%BA%9C">華源 → 台東市區 ↗</a>
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E8%87%BA%E6%9D%B1%E7%B8%A3%E8%AD%B0%E6%9C%83&amp;destination=%E8%87%BA%E6%9D%B1%E6%B5%B7%E6%BF%B1%E5%85%AC%E5%9C%92&amp;waypoints=%E5%A8%9C%E8%B7%AF%E5%BD%8E%E5%A4%A7%E9%85%92%E5%BA%97%20Tesla%20%E8%B6%85%E5%85%85">市區 → 補電與車宿 ↗</a>
          </div>
          <small>路線採用主要行程，備案可使用下方各景點地圖連結。</small>
        </div>
        <div class="timeline">
          <article class="stop-card" data-stop-id="d1-1">
            <div class="stop-top"><span class="time-badge">07:30</span><span class="spot-type">南迴公路</span></div>
            <h3>起床梳洗・走白天南迴進台東</h3>
            <p>走台 9 線進入台東，中繼可停「大武之心南迴驛」買星巴克、看二樓海景；經太麻里可順看「星河月映」巨型月球裝置。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=大武之心南迴驛">📍 大武之心</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d1-1">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d1-2">
            <div class="stop-top"><span class="time-badge">09:30 – 11:30</span><span class="spot-type">海景咖啡</span></div>
            <h3>華源海灣 ＆ 海癒小村咖啡店</h3>
            <p>欣賞漸層「華源藍」海景與天空之鏡，接著到對面老宅喝野薑花或土肉桂純露拿鐵。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 海癒小村</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d1-2">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d1-3">
            <div class="stop-top"><span class="time-badge">12:00 – 15:30</span><span class="spot-type">市區慢活</span></div>
            <h3>台東市區午餐 ＆ 午後咖啡廳補眠</h3>
            <p>吃市區小吃配叮哥茶飲（洛神寒天／紅烏龍鮮奶茶），下午找間咖啡廳吹冷氣休息補眠。</p>
            <div class="action-row">
              <button type="button" class="stop-done-toggle" data-toggle-stop="d1-3">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d1-4">
            <div class="stop-top"><span class="time-badge">16:00 – 17:00</span><span class="spot-type">沐浴梳洗</span></div>
            <h3>傍晚洗澡梳洗（2 選 1）</h3>
            <p>市區「真善居民宿」純洗澡（約 NT$100/人）；或開 20 分鐘去知本「忠義堂」雙人湯屋（NT$200/40分，營業至 20:00）洗完回市區。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d1-4">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d1-5">
            <div class="stop-top"><span class="time-badge">17:30 – 21:30</span><span class="spot-type">聖誕夜</span></div>
            <h3>聖誕夜晚餐 ＆ 市區聖誕燈區巡禮</h3>
            <p>12/25 節日人潮較多，建議預留候位與停車緩衝。餐後依體力逛鐵花村慢市集 / 微光集 / 波浪屋 ➔ 臺東縣政府廣場聖誕樹 ➔ 臺東縣議會聖誕燈區（週五正氣路夜市有營業）。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=臺東鐵花新聚落">📍 鐵花新聚落</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d1-5">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d1-6">
            <div class="stop-top"><span class="time-badge">22:00</span><span class="spot-type">補電與車宿</span></div>
            <h3>娜路彎超充補電 ＆ 海濱公園車宿</h3>
            <p>先至「娜路彎大酒店 Tesla 超充」補電至 85% 以上，再停臺東海濱公園（避開公廁強光）或卑南利嘉林道入口開啟露營模式。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=娜路彎大酒店+Tesla+超充">📍 娜路彎超充</a>
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=臺東海濱公園">📍 海濱公園</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d1-6">✓ 標記完成</button>
            </div>
          </article>
        </div>
      </div>

      <div class="day-group active" data-day-group="day2">
        <div class="chapter-header">
          <h2>Day 2｜12/26 (六) 台 11 線海景咖啡・知本溫泉暖湯夜</h2>
          <p>Night 3 車宿：知本忠義堂廣場 ／ 加路蘭遊憩區</p>
        </div>
        <div class="daily-map-links">
          <strong>📍 Google Maps 每日開車路線</strong>
          <div class="daily-map-actions">
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E8%87%BA%E6%9D%B1%E6%B5%B7%E6%BF%B1%E5%85%AC%E5%9C%92&amp;destination=%E9%83%BD%E8%98%AD%E6%96%B0%E6%9D%B1%E7%B3%96%E5%BB%A0&amp;waypoints=%E6%9C%89%E6%99%82%E6%9C%89%E6%85%B6%20%E5%8F%B0%E6%9D%B1%7C%E5%8A%A0%E8%B7%AF%E8%98%AD%E9%81%8A%E6%86%A9%E5%8D%80%7C%E6%B5%B7%E7%8E%A5%E5%92%96%E5%95%A1%E5%BB%B3">市區 → 都蘭 ↗</a>
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E9%83%BD%E8%98%AD%E6%96%B0%E6%9D%B1%E7%B3%96%E5%BB%A0&amp;destination=%E7%9F%A5%E6%9C%AC%E5%BF%A0%E7%BE%A9%E5%A0%82&amp;waypoints=%E7%9F%A5%E6%9C%AC%E9%BB%91%E6%9D%BE%E7%BE%8A%E8%82%89%E7%88%90">都蘭 → 知本 ↗</a>
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E7%9F%A5%E6%9C%AC%E5%BF%A0%E7%BE%A9%E5%A0%82&amp;destination=%E5%A4%AA%E9%BA%BB%E9%87%8C%E5%85%A8%E8%81%AF%20Tesla%20%E8%B6%85%E5%85%85">知本 → 太麻里補電 ↗</a>
          </div>
          <small>路線採用主要行程，備案可使用下方各景點地圖連結。</small>
        </div>
        <div class="timeline">
          <article class="stop-card" data-stop-id="d2-1">
            <div class="stop-top"><span class="time-badge">08:30 – 10:00</span><span class="spot-type">早午餐</span></div>
            <h3>看海起床 ＆ 市區人氣早午餐</h3>
            <p>整理床鋪後前往市區吃「有時有慶」（千層酥皮蛋餅、雲朵豆漿紅茶）或「晧克早午餐」。</p>
            <div class="action-row">
              <button type="button" class="stop-done-toggle" data-toggle-stop="d2-1">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d2-2">
            <div class="stop-top"><span class="time-badge">10:30 – 14:30</span><span class="spot-type">台 11 線</span></div>
            <h3>海景第一排咖啡廳 ＆ 都蘭糖廠散步</h3>
            <p>停加路蘭拍照，再到都蘭吹海風：海玥咖啡廳（月亮鞦韆、大型免費停車場、可刷卡）或藍色海灣（直達沙灘階梯、僅收現金）；下午逛都蘭新東糖廠或買東河包子。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳">📍 海玥咖啡</a>
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=都蘭新東糖廠">📍 都蘭糖廠</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d2-2">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d2-3">
            <div class="stop-top"><span class="time-badge">16:30 – 19:45</span><span class="spot-type">溫泉與晚餐</span></div>
            <h3>知本溫泉泡湯 ＆ 暖胃晚餐（彈性順序）</h3>
            <p>若想吃「黑松羊肉爐」，建議 17:15 前先吃再泡湯，避開週六晚間排隊；若先泡湯（忠義堂 NT$200/40分 或東遊季），餐後可吃岸站咖啡（僅收現金）或猴區廚房（需訂位）。</p>
            <div class="ev-tip">💰 忠義堂需自備盥洗用具與 10 元吹風機硬幣。</div>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=知本黑松羊肉爐">📍 黑松羊肉爐</a>
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=東遊季溫泉渡假村">📍 東遊季</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d2-3">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d2-4">
            <div class="stop-top"><span class="time-badge">20:30</span><span class="spot-type">補電與車宿</span></div>
            <h3>太麻里超充補電 ＆ 知本／加路蘭車宿</h3>
            <p>至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%，可順看金崙 150 米星河燈大道。泊點可選知本忠義堂廣場或加路蘭遊憩區。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=太麻里全聯+Tesla+超充">📍 太麻里超充</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d2-4">✓ 標記完成</button>
            </div>
          </article>
        </div>
      </div>

      <div class="day-group active" data-day-group="day3">
        <div class="chapter-header">
          <h2>Day 3｜12/27 (日) 太平洋日出・伴手禮採買與滿電歸途</h2>
          <p>下午 13:00 錯峰走南迴北返台中太平</p>
        </div>
        <div class="daily-map-links">
          <strong>📍 Google Maps 每日開車路線</strong>
          <div class="daily-map-actions">
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E5%8A%A0%E8%B7%AF%E8%98%AD%E9%81%8A%E6%86%A9%E5%8D%80&amp;destination=%E6%A5%8A%E8%A8%98%E5%AE%B6%E5%82%B3%E5%9C%B0%E7%93%9C%E9%85%A5%20%E5%8F%B0%E6%9D%B1&amp;waypoints=%E5%8F%B0%E6%9D%B1%E6%98%8E%E5%A5%8E%E6%97%A9%E9%A4%90%E5%BA%97%7C%E9%99%B3%E8%A8%98%E9%BA%BB%E7%B3%AC%20%E5%8F%B0%E6%9D%B1">加路蘭 → 市區採買 ↗</a>
            <a class="nav-link-btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/dir/?api=1&amp;travelmode=driving&amp;origin=%E5%8F%B0%E6%9D%B1%E5%B8%82&amp;destination=%E5%8F%B0%E4%B8%AD%E5%B8%82%E5%A4%AA%E5%B9%B3%E5%8D%80&amp;waypoints=%E9%BC%8E%E5%80%AB%E7%89%9B%E8%82%89%E9%BA%B5%20%E9%87%91%E5%B4%99%7C%E5%85%A8%E5%9C%8B%E7%89%B9%E6%80%A5%E9%9B%BB%20%E5%8D%97%E5%B7%9E%E7%AB%99">台東 → 台中太平 ↗</a>
          </div>
          <small>路線採用主要行程，備案可使用下方各景點地圖連結。</small>
        </div>
        <div class="timeline">
          <article class="stop-card" data-stop-id="d3-1">
            <div class="stop-top"><span class="time-badge">07:30 – 10:00</span><span class="spot-type">日出早餐</span></div>
            <h3>太平洋日出 ＆ 在地傳統早餐</h3>
            <p>若停加路蘭可直接看日出；整理車鋪後回市區吃「明奎早餐店」（煉乳法式吐司）或「早點大王」（燒餅油條）。</p>
            <div class="action-row">
              <button type="button" class="stop-done-toggle" data-toggle-stop="d3-1">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d3-2">
            <div class="stop-top"><span class="time-badge">10:30 – 12:30</span><span class="spot-type">採買午餐</span></div>
            <h3>伴手禮一次買齊 ＆ 輕鬆午餐</h3>
            <p>採買青澤琪瑪酥、陳記麻糬、楊記家傳地瓜酥、大目釋迦與鹿野紅烏龍茶，中午吃頓輕鬆午餐。</p>
            <div class="action-row">
              <button type="button" class="stop-done-toggle" data-toggle-stop="d3-2">✓ 標記完成</button>
            </div>
          </article>

          <article class="stop-card" data-stop-id="d3-3">
            <div class="stop-top"><span class="time-badge">13:00</span><span class="spot-type">滿電返程</span></div>
            <h3>走南迴北返台中太平</h3>
            <p>趁週日下午連假最大波車潮前走台 9 線接國道 3 號；回程順停全國特急電南州站（週日全天 NT$5.9/度）補電 15 分鐘兼休息，晚間返抵太平。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=屏東縣南州鄉勝利路38-6號">📍 南州站</a>
              <button type="button" class="stop-done-toggle" data-toggle-stop="d3-3">✓ 標記完成</button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="tab-food" class="view-section">
      <div class="pill-scroller" aria-label="篩選美食天數">
        <button type="button" class="sub-pill active" data-food-filter="all">全部美食</button>
        <button type="button" class="sub-pill" data-food-filter="d0">12/24 潮州宵夜</button>
        <button type="button" class="sub-pill" data-food-filter="d1">12/25 聖誕節</button>
        <button type="button" class="sub-pill" data-food-filter="d2">12/26 海岸與知本</button>
        <button type="button" class="sub-pill" data-food-filter="d3">12/27 早餐與返程</button>
      </div>

      <div class="food-grid">
        <article class="food-card" data-food-day="d0">
          <div>
            <div class="food-head"><span class="food-title">午夜快車宵夜店（潮州分店）</span><span class="food-badge">12/24 宵夜</span></div>
            <p class="food-desc">麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項齊全好臨停。</p>
            <p class="food-note">營業至 02:00 ｜ 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=午夜快車宵夜店+潮州">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d0">
          <div>
            <div class="food-head"><span class="food-title">潮州宵夜 / 少年雞宵夜</span><span class="food-badge">12/24 宵夜</span></div>
            <p class="food-desc">現烤流沙花生奶酥厚片、起司牛奶炒泡麵、手工椰香蛋餅與唐揚雞，帶去南州邊充電邊吃。</p>
            <p class="food-note">週四至 01:00 ｜ 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=潮州少年雞宵夜">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d1">
          <div>
            <div class="food-head"><span class="food-title">海癒小村咖啡店</span><span class="food-badge">12/25 上午</span></div>
            <p class="food-desc">野薑花／土肉桂純露拿鐵與手作點心，華源海灣對面老宅好停車。</p>
            <p class="food-note">上午看海咖啡時段</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d1">
          <div>
            <div class="food-head"><span class="food-title">Montes 蒙帝斯異國餐廳</span><span class="food-badge">12/25 晚餐</span></div>
            <p class="food-desc">德國豬腳、醬烤美式豬肋排、雙人分享餐、蒜苗五花燉飯。</p>
            <p class="food-note">🎄 聖誕節務必提前 LINE 訂位</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=Montes+蒙帝斯異國餐廳+台東">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d1">
          <div>
            <div class="food-head"><span class="food-title">回家食間－台東拿手菜</span><span class="food-badge">12/25 晚餐</span></div>
            <p class="food-desc">農村冬瓜燜五花肉、香煎黃魚，附設免費停車場。</p>
            <p class="food-note">務必提前訂位</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=回家食間+台東">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d1">
          <div>
            <div class="food-head"><span class="food-title">米達艾原味廚房 / 微光集</span><span class="food-badge">12/25 備案</span></div>
            <p class="food-desc">波浪屋馬告雞腿排風味餐＋調酒，或免訂位直接逛微光集與夜市小吃。</p>
            <p class="food-note">17:00 開張 ｜ 鐵花新聚落</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=米達艾原味廚房+台東">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d2">
          <div>
            <div class="food-head"><span class="food-title">海玥咖啡廳 / 藍色海灣</span><span class="food-badge">12/26 海景</span></div>
            <p class="food-desc">180 度海景＋月亮鞦韆（海玥可刷卡、有停車場）；藍色海灣直達沙灘。</p>
            <p class="food-note">藍色海灣僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d2">
          <div>
            <div class="food-head"><span class="food-title">黑松羊肉爐</span><span class="food-badge">12/26 晚餐</span></div>
            <p class="food-desc">藥膳羊肉爐配乾麵線、炒山蘇，冬夜暖身首選。</p>
            <p class="food-note">僅收現金 ｜ 建議 17:15 前先吃</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=知本黑松羊肉爐">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d2">
          <div>
            <div class="food-head"><span class="food-title">岸站咖啡 / 猴區廚房</span><span class="food-badge">12/26 晚餐</span></div>
            <p class="food-desc">岸站推燉飯與紅烏龍披薩（僅收現金）；猴區推脆皮烘烤雞（需訂位），皆好停車。</p>
            <p class="food-note">知本泡湯後晚餐備案</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=知本岸站咖啡">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d3">
          <div>
            <div class="food-head"><span class="food-title">明奎早餐店 / 早點大王</span><span class="food-badge">12/27 早餐</span></div>
            <p class="food-desc">煉乳法式吐司或現烤燒餅油條配豆漿，台東在地經典早餐。</p>
            <p class="food-note">僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=台東明奎早餐店">📍 開啟地圖</a>
        </article>

        <article class="food-card" data-food-day="d3">
          <div>
            <div class="food-head"><span class="food-title">鼎倫牛肉麵（金崙車站旁）</span><span class="food-badge">12/27 午餐</span></div>
            <p class="food-desc">紅燒牛肉麵配特製辣榨菜與滷味，走南迴北返順路吃。</p>
            <p class="food-note">11:00–14:15 ｜ 太麻里金崙</p>
          </div>
          <a class="nav-link-btn" target="_blank" rel="noopener" href="https://www.google.com/maps/search/?api=1&query=鼎倫牛肉麵">📍 開啟地圖</a>
        </article>
      </div>
    </section>

    <section id="tab-ev" class="view-section">
      <div class="panel-card">
        <h3>⚡ 沿線 CCS2 快充站點（皆免轉接頭）</h3>
        <div class="night-block">
          <div class="night-title"><span>全國特急電 南州站</span><span class="soc-pill">離峰 NT$5.9/度</span></div>
          <p>屏東縣南州鄉勝利路 38-6 號。平日 21:00–15:00 及假日全天皆享離峰價，旁有 7-11。</p>
        </div>
        <div class="night-block">
          <div class="night-title"><span>太麻里全聯 Tesla 超充</span><span class="soc-pill">離峰 NT$6.0/度</span></div>
          <p>台東縣太麻里外環路 190 號。離峰時段 22:00–07:00，適合 Day 2 補電。</p>
        </div>
        <div class="night-block">
          <div class="night-title"><span>娜路彎大酒店 Tesla 超充</span><span class="soc-pill">室外好停</span></div>
          <p>台東縣台東市連航路 66 號。Day 1 晚間逛完聖誕燈區後補電首選。</p>
        </div>
        <div class="night-block">
          <div class="night-title"><span>EVOASIS 台東桂田喜來登站</span><span class="soc-pill">市區備用</span></div>
          <p>台東縣台東市正氣路 316 號。正市區備用快充站點。</p>
        </div>
      </div>

      <div class="panel-card">
        <h3>🛁 三晚沐浴與車宿泊點總覽</h3>
        <div class="night-block">
          <div class="night-title"><span>Night 1｜12/24 (四) 屏東枋寮</span><span class="soc-pill">在家洗好澡</span></div>
          <p>首選枋寮漁港停車場（安靜＋公廁）；備案品味軒休息站（海側車位，有 24H 全家與無障礙廁所）。</p>
        </div>
        <div class="night-block">
          <div class="night-title"><span>Night 2｜12/25 (五) 台東市區</span><span class="soc-pill">民宿洗澡 / 湯屋</span></div>
          <p>真善居民宿純洗澡（約 NT$100/人）或知本忠義堂泡湯。夜宿臺東海濱公園（避開強光）或利嘉林道入口。</p>
        </div>
        <div class="night-block">
          <div class="night-title"><span>Night 3｜12/26 (六) 知本 / 加路蘭</span><span class="soc-pill">溫泉泡湯夜</span></div>
          <p>知本忠義堂雙人湯屋（NT$200/40分）或東遊季溫泉渡假村。夜宿忠義堂廣場或加路蘭遊憩區看日出。</p>
        </div>
      </div>
    </section>

    <section id="tab-checklist" class="view-section">
      <div class="panel-card">
        <h3>🎒 行前必帶物品檢核表（自動儲存勾選狀態）</h3>

        <div class="check-group-title">🚗 車輛與車宿裝備</div>
        <label class="check-row"><input type="checkbox" data-check-id="c1"><span>Model Y 平整化床墊、羽絨被、枕頭</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c2"><span>前後擋＋四窗＋天窗全遮光簾</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c3"><span>車窗通風網／晴雨窗（開微縫防夜間結露）</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c4"><span>車用掛勾、小型頭燈或露營燈</span></label>

        <div class="check-group-title">💳 充電與現金支付</div>
        <label class="check-row"><input type="checkbox" data-check-id="c5"><span>全國特急電 App 與綁定信用卡</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c6"><span>EVOASIS App 與綁定信用卡</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c7"><span>10 元硬幣至少 10～15 枚（湯屋吹風機必備）</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c8"><span>現金約 NT$3,000～5,000（潮州宵夜、藍色海灣、黑松羊肉爐、岸站咖啡僅收現金）</span></label>

        <div class="check-group-title">🧥 個人衣物與盥洗</div>
        <label class="check-row"><input type="checkbox" data-check-id="c9"><span>防風厚外套（海邊與知本夜間溫差大）</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c10"><span>保暖睡衣、替換貼身衣物與襪子</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c11"><span>隨身盥洗籃（洗髮精、沐浴乳、牙刷、快乾毛巾、拖鞋）</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c12"><span>泡湯備用袋（裝濕毛巾與換洗衣物）</span></label>

        <div class="check-group-title">🪪 休息、證件與緊急備品</div>
        <label class="check-row"><input type="checkbox" data-check-id="c13"><span>眼罩、耳塞（休息站與海邊防燈光車聲）</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c14"><span>保溫瓶、飲用水、濕紙巾、車用垃圾袋</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c15"><span>身分證、駕照、健保卡、行動電源與充電線</span></label>
        <label class="check-row"><input type="checkbox" data-check-id="c16"><span>摺疊傘、簡易常備藥／防蚊液</span></label>
      </div>

      <div class="panel-card">
        <h3>📝 隨手筆記（自動儲存在本機瀏覽器）</h3>
        <textarea id="travelMemo" class="memo-box" placeholder="記錄訂位代號、想買的伴手禮、或臨時調整的景點..."></textarea>
        <div class="save-status" id="saveStatus">自動儲存已就緒</div>
      </div>
    </section>
  </main>

  <button type="button" class="top-button" id="backToTop" title="回到頂部">↑</button>

  <script>
    (function () {
      const STORAGE_STOPS = 'taitung2026_stops';
      const STORAGE_CHECKS = 'taitung2026_checks';
      const STORAGE_MEMO = 'taitung2026_memo';

      const targetTime = new Date('2026-12-24T18:30:00+08:00').getTime();
      const countdownEl = document.getElementById('countdownText');
      function updateCountdown() {
        const diff = targetTime - Date.now();
        if (diff <= 0) {
          countdownEl.textContent = '旅程已啟程，祝台東慢活愉快！';
          return;
        }
        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
        const mins = Math.floor((diff / (1000 * 60)) % 60);
        countdownEl.textContent = `${days} 天 ${hours} 時 ${mins} 分`;
      }
      updateCountdown();
      setInterval(updateCountdown, 30000);

      const navBtns = document.querySelectorAll('.nav-btn');
      const viewSections = document.querySelectorAll('.view-section');
      navBtns.forEach(btn => {
        btn.addEventListener('click', () => {
          navBtns.forEach(b => b.classList.remove('active'));
          viewSections.forEach(s => s.classList.remove('active'));
          btn.classList.add('active');
          document.getElementById('tab-' + btn.dataset.tab).classList.add('active');
          window.scrollTo({ top: 0, behavior: 'smooth' });
        });
      });

      const dayPills = document.querySelectorAll('[data-day]');
      const dayGroups = document.querySelectorAll('[data-day-group]');
      dayPills.forEach(pill => {
        pill.addEventListener('click', () => {
          dayPills.forEach(p => p.classList.remove('active'));
          pill.classList.add('active');
          const day = pill.dataset.day;
          dayGroups.forEach(g => {
            if (day === 'all' || g.dataset.dayGroup === day) {
              g.classList.add('active');
            } else {
              g.classList.remove('active');
            }
          });
        });
      });

      const foodPills = document.querySelectorAll('[data-food-filter]');
      const foodCards = document.querySelectorAll('[data-food-day]');
      foodPills.forEach(pill => {
        pill.addEventListener('click', () => {
          foodPills.forEach(p => p.classList.remove('active'));
          pill.classList.add('active');
          const filter = pill.dataset.foodFilter;
          foodCards.forEach(card => {
            if (filter === 'all' || card.dataset.foodDay === filter) {
              card.classList.remove('hidden');
            } else {
              card.classList.add('hidden');
            }
          });
        });
      });

      let doneStops = {};
      let doneChecks = {};
      try { doneStops = JSON.parse(localStorage.getItem(STORAGE_STOPS) || '{}'); } catch (e) {}
      try { doneChecks = JSON.parse(localStorage.getItem(STORAGE_CHECKS) || '{}'); } catch (e) {}

      const stopToggleBtns = document.querySelectorAll('[data-toggle-stop]');
      const checkInputs = document.querySelectorAll('[data-check-id]');

      function refreshProgress() {
        const totalStops = stopToggleBtns.length;
        const totalChecks = checkInputs.length;
        const stopCount = stopToggleBtns.length
          ? Array.from(stopToggleBtns).filter(b => !!doneStops[b.dataset.toggleStop]).length
          : 0;
        const checkCount = Array.from(checkInputs).filter(i => !!doneChecks[i.dataset.checkId]).length;

        document.getElementById('doneStopsCount').textContent = `${stopCount} / ${totalStops}`;
        document.getElementById('doneChecksCount').textContent = `${checkCount} / ${totalChecks}`;

        const overallTotal = totalStops + totalChecks;
        const overallDone = stopCount + checkCount;
        const pct = overallTotal ? Math.round((overallDone / overallTotal) * 100) : 0;
        document.getElementById('progressPercent').textContent = `${pct}%`;
        document.getElementById('progressFill').style.width = `${pct}%`;
      }

      stopToggleBtns.forEach(btn => {
        const id = btn.dataset.toggleStop;
        const card = btn.closest('.stop-card');
        if (doneStops[id]) {
          btn.classList.add('is-done');
          btn.textContent = '已完成 ✓';
          card.classList.add('completed');
        }
        btn.addEventListener('click', () => {
          doneStops[id] = !doneStops[id];
          if (doneStops[id]) {
            btn.classList.add('is-done');
            btn.textContent = '已完成 ✓';
            card.classList.add('completed');
          } else {
            btn.classList.remove('is-done');
            btn.textContent = '✓ 標記完成';
            card.classList.remove('completed');
          }
          try { localStorage.setItem(STORAGE_STOPS, JSON.stringify(doneStops)); } catch (e) {}
          refreshProgress();
        });
      });

      checkInputs.forEach(input => {
        const id = input.dataset.checkId;
        const row = input.closest('.check-row');
        if (doneChecks[id]) {
          input.checked = true;
          row.classList.add('checked');
        }
        input.addEventListener('change', () => {
          doneChecks[id] = input.checked;
          row.classList.toggle('checked', input.checked);
          try { localStorage.setItem(STORAGE_CHECKS, JSON.stringify(doneChecks)); } catch (e) {}
          refreshProgress();
        });
      });

      refreshProgress();

      const memoEl = document.getElementById('travelMemo');
      const saveStatus = document.getElementById('saveStatus');
      try {
        memoEl.value = localStorage.getItem(STORAGE_MEMO) || '';
      } catch (e) {}

      let memoTimer;
      memoEl.addEventListener('input', () => {
        saveStatus.textContent = '儲存中...';
        clearTimeout(memoTimer);
        memoTimer = setTimeout(() => {
          try { localStorage.setItem(STORAGE_MEMO, memoEl.value); } catch (e) {}
          saveStatus.textContent = '已自動儲存';
        }, 400);
      });

      document.getElementById('backToTop').addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    })();
  </script>
</body>
</html>
