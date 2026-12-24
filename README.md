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
      --bg-deep: #07111d;
      --bg-mid: #102338;
      --card-bg: rgba(16, 33, 52, 0.86);
      --card-soft: rgba(23, 46, 71, 0.72);
      --card-border: rgba(226, 190, 115, 0.28);
      --card-border-subtle: rgba(148, 163, 184, 0.2);
      --text-primary: #f8fafc;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --gold: #edcc8c;
      --gold-bright: #ffe7ad;
      --xmas-red: #be123c;
      --xmas-rose: #fda4af;
      --ice-blue: #9bdcf0;
      --emerald: #69dfb0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
      background:
        radial-gradient(ellipse at 50% -10%, rgba(38, 91, 116, 0.48), transparent 46%),
        radial-gradient(ellipse at 100% 45%, rgba(139, 91, 55, 0.14), transparent 36%),
        linear-gradient(160deg, #07111d 0%, #0b1928 48%, #050b13 100%);
      background-attachment: fixed;
      color: var(--text-primary);
      line-height: 1.66;
      min-height: 100vh;
      padding-bottom: 84px;
      -webkit-font-smoothing: antialiased;
    }

    .scenery-layer {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
    }

    .starfield {
      position: absolute;
      inset: 0;
      background-image:
        radial-gradient(1.5px 1.5px at 12% 10%, rgba(255,255,255,0.85), transparent),
        radial-gradient(2px 2px at 28% 6%, rgba(255,231,173,0.8), transparent),
        radial-gradient(1.2px 1.2px at 45% 15%, rgba(255,255,255,0.75), transparent),
        radial-gradient(2px 2px at 67% 9%, rgba(186,230,253,0.85), transparent),
        radial-gradient(1.5px 1.5px at 84% 18%, rgba(255,255,255,0.8), transparent),
        radial-gradient(1.2px 1.2px at 18% 26%, rgba(255,231,173,0.65), transparent),
        radial-gradient(1.5px 1.5px at 74% 28%, rgba(255,255,255,0.7), transparent),
        radial-gradient(1px 1px at 91% 34%, rgba(255,255,255,0.65), transparent);
      animation: starTwinkle 5s ease-in-out infinite alternate;
    }

    @keyframes starTwinkle {
      0% { opacity: 0.45; }
      100% { opacity: 0.92; }
    }

    header, .main-container {
      position: relative;
      z-index: 5;
    }

    header {
      padding: 42px 18px 28px;
      text-align: center;
      background: linear-gradient(180deg, rgba(5, 13, 23, 0.9) 0%, rgba(5, 13, 23, 0.4) 100%);
      border-bottom: 1px solid rgba(237, 204, 140, 0.3);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
    }

    .edition-tag {
      display: inline-block;
      font-size: 0.72rem;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      color: var(--gold);
      border: 1px solid rgba(237, 204, 140, 0.45);
      padding: 4px 14px;
      border-radius: 999px;
      margin-bottom: 12px;
      background: rgba(237, 204, 140, 0.08);
    }

    header h1 {
      font-family: 'Noto Serif TC', serif;
      font-size: clamp(1.55rem, 4.8vw, 2.25rem);
      font-weight: 700;
      letter-spacing: 1.5px;
      line-height: 1.38;
      background: linear-gradient(110deg, #fff8e8 12%, #edcc8c 52%, #ffffff 88%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin-bottom: 6px;
    }

    .subtitle {
      color: var(--text-secondary);
      font-size: 0.9rem;
    }

    .countdown-bar {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      margin-top: 16px;
      padding: 8px 18px;
      border-radius: 999px;
      background: rgba(12, 24, 40, 0.85);
      border: 1px solid rgba(237, 204, 140, 0.34);
      font-size: 0.84rem;
      color: var(--gold);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.28);
    }

    .countdown-bar strong {
      font-variant-numeric: tabular-nums;
      color: #fff;
    }

    .meta-pills {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 14px;
    }

    .meta-pill {
      font-size: 0.76rem;
      padding: 5px 12px;
      border-radius: 999px;
      background: rgba(24, 43, 66, 0.72);
      border: 1px solid var(--card-border-subtle);
      color: var(--text-secondary);
    }

    .meta-pill.highlight-pill {
      border-color: rgba(253, 164, 175, 0.45);
      color: var(--xmas-rose);
      background: rgba(190, 18, 60, 0.2);
    }

    .main-container {
      max-width: 880px;
      margin: 0 auto;
      padding: 16px 14px 36px;
    }

    .nav-dock {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      position: sticky;
      top: 8px;
      z-index: 25;
      background: rgba(7, 17, 29, 0.92);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      padding: 6px;
      border-radius: 14px;
      border: 1px solid var(--card-border);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.42);
      margin-bottom: 18px;
    }

    .nav-btn {
      background: transparent;
      border: none;
      color: var(--text-muted);
      padding: 10px 4px;
      border-radius: 10px;
      font-size: 0.86rem;
      font-weight: 500;
      font-family: inherit;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .nav-btn.active {
      background: linear-gradient(135deg, #f2d69c 0%, #c69b55 100%);
      color: #07111d;
      font-weight: 700;
      box-shadow: 0 4px 14px rgba(198, 155, 85, 0.3);
    }

    .dashboard {
      margin-bottom: 18px;
      padding: 16px 18px;
      border: 1px solid var(--card-border);
      border-radius: 16px;
      background: linear-gradient(135deg, rgba(24, 48, 65, 0.9), rgba(10, 22, 36, 0.94));
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.28);
    }

    .dashboard-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 12px;
    }

    .dashboard-kicker {
      color: var(--gold);
      font-size: 0.7rem;
      letter-spacing: 2px;
      font-weight: 700;
    }

    .dashboard-title {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.12rem;
      color: #fff;
    }

    .print-action-btn {
      background: rgba(237, 204, 140, 0.14);
      border: 1px solid rgba(237, 204, 140, 0.45);
      color: var(--gold);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-family: inherit;
      cursor: pointer;
      transition: background 0.2s;
    }

    .print-action-btn:hover {
      background: rgba(237, 204, 140, 0.24);
    }

    .dashboard-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .dash-stat {
      padding: 10px 8px;
      text-align: center;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .dash-stat strong {
      display: block;
      color: var(--gold-bright);
      font-size: 1.08rem;
    }

    .dash-stat span {
      color: var(--text-muted);
      font-size: 0.72rem;
    }

    .progress-head {
      display: flex;
      justify-content: space-between;
      margin: 14px 0 6px;
      font-size: 0.8rem;
      color: var(--text-secondary);
    }

    .progress-track {
      height: 8px;
      border-radius: 99px;
      background: rgba(255, 255, 255, 0.1);
      overflow: hidden;
    }

    .progress-fill {
      width: 0%;
      height: 100%;
      border-radius: 99px;
      background: linear-gradient(90deg, #69dfb0, #edcc8c);
      transition: width 0.25s ease;
    }

    .view-section { display: none; }
    .view-section.active {
      display: block;
      animation: pageReveal 0.28s ease;
    }

    @keyframes pageReveal {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .pill-scroller {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 8px;
      margin-bottom: 14px;
      scrollbar-width: none;
    }
    .pill-scroller::-webkit-scrollbar { display: none; }

    .sub-pill {
      background: rgba(16, 33, 52, 0.85);
      color: var(--text-secondary);
      border: 1px solid var(--card-border-subtle);
      padding: 8px 15px;
      border-radius: 999px;
      font-size: 0.84rem;
      font-family: inherit;
      white-space: nowrap;
      cursor: pointer;
      transition: all 0.2s;
    }

    .sub-pill.active {
      background: linear-gradient(135deg, #be123c 0%, #9f1239 100%);
      border-color: rgba(253, 164, 175, 0.5);
      color: #fff;
      font-weight: 600;
      box-shadow: 0 4px 12px rgba(190, 18, 60, 0.38);
    }

    .chapter-header {
      margin: 10px 0 14px;
      padding: 14px 16px;
      border-radius: 13px;
      background: linear-gradient(110deg, rgba(237, 204, 140, 0.16), rgba(18, 42, 61, 0.52));
      border: 1px solid rgba(237, 204, 140, 0.14);
      border-left: 4px solid var(--gold);
    }

    .chapter-header h2 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.15rem;
      color: var(--gold);
      margin-bottom: 2px;
    }

    .chapter-header p {
      font-size: 0.83rem;
      color: var(--text-secondary);
    }

    .day-group { display: none; }
    .day-group.active { display: block; }

    .daily-map-links {
      margin: 0 0 16px;
      padding: 12px 15px;
      border: 1px solid var(--card-border-subtle);
      border-radius: 13px;
      background: var(--card-soft);
    }
    .daily-map-links strong { color: var(--gold); font-size: 0.92rem; }
    .daily-map-actions { display: flex; flex-wrap: wrap; gap: 8px; margin: 8px 0 5px; }
    .daily-map-links small { color: var(--text-muted); font-size: 0.76rem; }

    .timeline {
      position: relative;
      padding-left: 18px;
      border-left: 1px solid rgba(237, 204, 140, 0.3);
      margin-left: 6px;
      margin-bottom: 22px;
    }

    .stop-card {
      position: relative;
      background: var(--card-bg);
      border: 1px solid var(--card-border-subtle);
      border-radius: 15px;
      padding: 16px 17px;
      margin-bottom: 13px;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.28);
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .stop-card::before {
      content: "";
      position: absolute;
      left: -23px;
      top: 22px;
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 8px var(--gold);
    }

    .stop-card.completed {
      border-color: rgba(105, 223, 176, 0.48);
      background: linear-gradient(145deg, rgba(17, 55, 53, 0.82), rgba(10, 29, 38, 0.9));
    }

    .stop-card.completed::before {
      background: var(--emerald);
      box-shadow: 0 0 8px var(--emerald);
    }

    .stop-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
      gap: 8px;
    }

    .time-badge {
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--gold);
      background: rgba(237, 204, 140, 0.14);
      padding: 3px 10px;
      border-radius: 999px;
      font-variant-numeric: tabular-nums;
    }

    .spot-type {
      font-size: 0.74rem;
      color: var(--text-muted);
    }

    .stop-card h3 {
      font-size: 1.04rem;
      font-weight: 700;
      color: #fff;
      margin-bottom: 5px;
    }

    .stop-card p {
      font-size: 0.89rem;
      color: var(--text-secondary);
    }

    .ev-tip {
      margin-top: 9px;
      padding: 8px 12px;
      border-radius: 9px;
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.25);
      font-size: 0.82rem;
      color: #bae6fd;
    }

    .action-row {
      margin-top: 12px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .nav-link-btn {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 500;
      text-decoration: none;
      color: #8ce8c4;
      background: rgba(16, 185, 129, 0.12);
      border: 1px solid rgba(105, 223, 176, 0.34);
    }

    .nav-link-btn:hover {
      background: rgba(16, 185, 129, 0.22);
    }

    .stop-done-toggle {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      border: 1px solid rgba(237, 204, 140, 0.35);
      border-radius: 999px;
      padding: 6px 12px;
      color: var(--gold);
      background: rgba(237, 204, 140, 0.08);
      font-family: inherit;
      font-size: 0.78rem;
      cursor: pointer;
    }

    .stop-done-toggle.is-done {
      color: #061b16;
      background: var(--emerald);
      border-color: var(--emerald);
      font-weight: 700;
    }

    .food-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
    }
    @media (min-width: 640px) {
      .food-grid { grid-template-columns: 1fr 1fr; }
    }

    .food-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border-subtle);
      border-radius: 15px;
      padding: 15px 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.26);
    }

    .food-card.hidden { display: none; }

    .food-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
      margin-bottom: 6px;
    }

    .food-title {
      font-weight: 700;
      font-size: 0.98rem;
      color: #fff;
    }

    .food-badge {
      font-size: 0.72rem;
      padding: 2px 9px;
      border-radius: 999px;
      background: rgba(237, 204, 140, 0.14);
      color: var(--gold);
      white-space: nowrap;
    }

    .food-desc {
      font-size: 0.85rem;
      color: var(--text-secondary);
      margin-bottom: 8px;
    }

    .food-note {
      font-size: 0.78rem;
      color: var(--xmas-rose);
      font-weight: 500;
      margin-bottom: 10px;
    }

    .panel-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 15px;
      padding: 17px 18px;
      margin-bottom: 15px;
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.28);
    }

    .panel-card h3 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.06rem;
      color: var(--gold);
      margin-bottom: 10px;
      padding-bottom: 7px;
      border-bottom: 1px solid var(--card-border-subtle);
    }

    .night-block {
      padding: 11px 0;
      border-bottom: 1px solid var(--card-border-subtle);
      font-size: 0.89rem;
      color: var(--text-secondary);
    }
    .night-block:last-child { border-bottom: none; padding-bottom: 0; }
    .night-block:first-of-type { padding-top: 2px; }

    .night-title {
      font-weight: 700;
      color: #fff;
      margin-bottom: 4px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }

    .soc-pill {
      font-size: 0.72rem;
      color: var(--emerald);
      background: rgba(16, 185, 129, 0.14);
      padding: 2px 9px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .check-group-title {
      font-size: 0.88rem;
      font-weight: 700;
      color: var(--ice-blue);
      margin: 14px 0 8px;
    }

    .check-row {
      display: flex;
      align-items: flex-start;
      gap: 11px;
      background: var(--card-soft);
      border: 1px solid var(--card-border-subtle);
      padding: 11px 14px;
      border-radius: 12px;
      margin-bottom: 8px;
      cursor: pointer;
      transition: border-color 0.2s, opacity 0.2s;
      font-size: 0.88rem;
      color: var(--text-secondary);
    }

    .check-row input {
      margin-top: 3px;
      width: 17px;
      height: 17px;
      accent-color: var(--gold);
      flex-shrink: 0;
    }

    .check-row.checked {
      opacity: 0.58;
    }

    .check-row.checked span {
      text-decoration: line-through;
      color: var(--text-muted);
    }

    .memo-box {
      width: 100%;
      min-height: 120px;
      background: rgba(7, 15, 27, 0.9);
      border: 1px solid var(--card-border);
      border-radius: 12px;
      padding: 12px 14px;
      color: var(--text-primary);
      font-family: inherit;
      font-size: 0.9rem;
      line-height: 1.6;
      resize: vertical;
      margin-top: 8px;
    }

    .memo-box:focus {
      outline: none;
      border-color: var(--gold);
    }

    .save-status {
      font-size: 0.76rem;
      color: var(--emerald);
      margin-top: 6px;
      text-align: right;
    }

    .top-button {
      position: fixed;
      right: 16px;
      bottom: 20px;
      z-index: 30;
      width: 44px;
      height: 44px;
      border: 1px solid rgba(237, 204, 140, 0.5);
      border-radius: 50%;
      background: rgba(9, 24, 38, 0.92);
      color: var(--gold);
      font-size: 1.1rem;
      box-shadow: 0 8px 22px rgba(0, 0, 0, 0.35);
      cursor: pointer;
    }

    @media (max-width: 480px) {
      .nav-btn { font-size: 0.78rem; padding: 10px 2px; }
      .dash-stat strong { font-size: 0.98rem; }
      .dashboard { padding: 14px; }
    }

    @media print {
      .scenery-layer, .nav-dock, .pill-scroller, .top-button, .print-action-btn, .stop-done-toggle {
        display: none !important;
      }
      body {
        background: #07111d !important;
        padding-bottom: 0;
      }
      .view-section, .day-group {
        display: block !important;
      }
      .stop-card, .food-card, .panel-card {
        break-inside: avoid;
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body>

  <div class="scenery-layer" aria-hidden="true">
    <div class="starfield"></div>
  </div>

  <header>
    <div class="edition-tag">Private Travel Handbook · Winter 2026</div>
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
