<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>🎄 2026 台東聖誕溫泉慢活・Model Y 四天三夜全車宿手冊</title>
  <style>
    :root {
      --bg: #070d19;
      --card: rgba(22, 33, 56, 0.78);
      --text: #f8fafc;
      --muted: #cbd5e1;
      --accent: #38bdf8;
      --xmas: #f43f5e;
      --gold: #fbbf24;
      --green: #10b981;
      --border: rgba(148, 163, 184, 0.25);
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans TC", sans-serif;
      background: radial-gradient(ellipse at top, #162447 0%, #0b132b 55%, #050811 100%);
      background-attachment: fixed;
      color: var(--text);
      line-height: 1.6;
      padding-bottom: 120px;
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
    }

    /* 固定夜景聖誕樹與星空背景層 */
    .xmas-bg-layer {
      position: fixed;
      inset: 0;
      z-index: 0;
      pointer-events: none;
      overflow: hidden;
    }
    .stars {
      position: absolute;
      inset: 0;
      background-image: 
        radial-gradient(1.5px 1.5px at 15% 12%, #fff, transparent),
        radial-gradient(2px 2px at 32% 8%, #fef08a, transparent),
        radial-gradient(1.5px 1.5px at 58% 18%, #fff, transparent),
        radial-gradient(2px 2px at 78% 10%, #bae6fd, transparent),
        radial-gradient(1.5px 1.5px at 88% 25%, #fff, transparent),
        radial-gradient(1px 1px at 42% 28%, #fff, transparent),
        radial-gradient(1.5px 1.5px at 12% 35%, #fef08a, transparent),
        radial-gradient(1.5px 1.5px at 68% 32%, #fff, transparent);
      opacity: 0.75;
      animation: twinkle 4s ease-in-out infinite alternate;
    }
    @keyframes twinkle {
      0% { opacity: 0.45; }
      100% { opacity: 0.9; }
    }
    .moon-glow {
      position: absolute;
      top: 36px;
      right: 10%;
      width: 54px;
      height: 54px;
      border-radius: 50%;
      background: radial-gradient(circle, #fef9c3 15%, #fde047 60%, rgba(253, 224, 71, 0) 100%);
      box-shadow: 0 0 35px rgba(253, 224, 71, 0.45);
      opacity: 0.85;
    }
    .xmas-trees-svg {
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      min-width: 760px;
      max-width: 1400px;
      height: auto;
      opacity: 0.92;
    }
    .tree-light {
      animation: bulbGlow 2.2s ease-in-out infinite alternate;
    }
    .tree-light.alt {
      animation-delay: 1.1s;
    }
    @keyframes bulbGlow {
      0% { opacity: 0.45; transform: scale(0.95); }
      100% { opacity: 1; transform: scale(1.1); }
    }

    /* 飄雪畫布 */
    #snowCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 20;
      pointer-events: none;
    }

    /* 內容層級在背景之上 */
    header, .container {
      position: relative;
      z-index: 5;
    }

    header {
      background: linear-gradient(180deg, rgba(15, 23, 42, 0.72) 0%, rgba(15, 23, 42, 0.35) 100%);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      padding: 28px 20px 22px;
      text-align: center;
      border-bottom: 1px solid var(--border);
    }
    header h1 {
      font-size: 1.45rem;
      margin-bottom: 6px;
      letter-spacing: 0.5px;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.6);
    }
    header p { color: var(--muted); font-size: 0.9rem; }
    .badges {
      display: flex; justify-content: center; flex-wrap: wrap; gap: 8px; margin-top: 12px;
    }
    .badge {
      background: rgba(56, 189, 248, 0.18);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.38);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
      backdrop-filter: blur(4px);
    }
    .badge.xmas {
      background: rgba(244, 63, 94, 0.22);
      color: #fecdd3;
      border-color: rgba(244, 63, 94, 0.45);
    }
    .container { max-width: 820px; margin: 0 auto; padding: 16px; }
    
    /* Main Navigation Tabs */
    .main-tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      margin-bottom: 18px;
      position: sticky;
      top: 0;
      background: rgba(9, 15, 30, 0.85);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      padding: 10px 6px;
      border-radius: 12px;
      z-index: 15;
    }
    .tab-btn {
      background: rgba(30, 41, 59, 0.82);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 10px 6px;
      border-radius: 10px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
      -webkit-tap-highlight-color: transparent;
    }
    .tab-btn.active {
      background: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
      box-shadow: 0 0 12px rgba(56, 189, 248, 0.4);
    }
    .section { display: none; }
    .section.active { display: block; animation: fadeIn 0.25s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

    /* Sub-tabs for Days */
    .day-pills {
      display: flex; gap: 8px; overflow-x: auto; padding-bottom: 8px; margin-bottom: 14px;
    }
    .pill {
      background: rgba(30, 41, 59, 0.82);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      white-space: nowrap;
      cursor: pointer;
      backdrop-filter: blur(6px);
      -webkit-tap-highlight-color: transparent;
    }
    .pill.active {
      background: var(--xmas);
      border-color: var(--xmas);
      color: #fff;
      font-weight: 600;
      box-shadow: 0 0 12px rgba(244, 63, 94, 0.45);
    }

    /* Timeline Cards */
    .day-title {
      font-size: 1.15rem;
      color: var(--gold);
      margin-bottom: 12px;
      padding-left: 10px;
      border-left: 4px solid var(--gold);
      text-shadow: 0 2px 6px rgba(0, 0, 0, 0.7);
    }
    .sub-section-title {
      font-size: 1.08rem;
      color: var(--accent);
      margin: 22px 0 12px;
      padding-left: 10px;
      border-left: 4px solid var(--accent);
      display: flex;
      align-items: center;
      gap: 6px;
      text-shadow: 0 2px 6px rgba(0, 0, 0, 0.7);
    }
    .timeline-item {
      background: var(--card);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
      margin-bottom: 12px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.28);
    }
    .time-tag {
      display: inline-block;
      background: rgba(251, 191, 36, 0.18);
      color: var(--gold);
      font-weight: 700;
      font-size: 0.82rem;
      padding: 2px 8px;
      border-radius: 6px;
      margin-bottom: 6px;
    }
    .timeline-item h3 { font-size: 1.02rem; margin-bottom: 6px; color: #fff; }
    .timeline-item p, .timeline-item ul { font-size: 0.9rem; color: #e2e8f0; }
    .timeline-item ul { padding-left: 18px; margin-top: 4px; }
    .timeline-item li { margin-bottom: 4px; }
    .nav-links { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 8px; }
    .map-btn {
      display: inline-flex; align-items: center; gap: 4px;
      background: rgba(16, 185, 129, 0.2);
      color: #6ee7b7;
      border: 1px solid rgba(16, 185, 129, 0.4);
      text-decoration: none;
      font-size: 0.8rem;
      padding: 4px 10px;
      border-radius: 6px;
    }

    /* Food Cards */
    .food-grid { display: grid; grid-template-columns: 1fr; gap: 12px; }
    @media (min-width: 640px) { .food-grid { grid-template-columns: 1fr 1fr; } }
    .food-card {
      background: var(--card);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      display: flex; flex-direction: column; justify-content: space-between;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.28);
    }
    .food-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; margin-bottom: 6px; }
    .food-name { font-weight: 700; font-size: 1rem; color: #fff; }
    .food-tag { font-size: 0.75rem; padding: 2px 8px; border-radius: 6px; background: rgba(51, 65, 85, 0.9); color: var(--accent); white-space: nowrap; }
    .food-desc { font-size: 0.86rem; color: #e2e8f0; margin-bottom: 8px; }
    .food-meta { font-size: 0.8rem; color: var(--gold); margin-bottom: 8px; }

    /* Charge & Camp Overview */
    .info-box {
      background: var(--card);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.28);
    }
    .info-box h3 { color: var(--accent); font-size: 1.02rem; margin-bottom: 8px; }
    .info-row { border-top: 1px solid var(--border); padding: 10px 0; font-size: 0.9rem; }
    .info-row:first-of-type { border-top: none; padding-top: 4px; }
    .highlight { color: var(--gold); font-weight: 600; }

    /* Checklist */
    .check-item {
      display: flex; align-items: flex-start; gap: 10px;
      background: var(--card);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      border: 1px solid var(--border);
      padding: 12px 14px;
      border-radius: 10px;
      margin-bottom: 8px;
      cursor: pointer;
    }
    .check-item input { margin-top: 4px; width: 18px; height: 18px; accent-color: var(--green); }
    .check-item.done span { text-decoration: line-through; color: #94a3b8; }
  </style>
</head>
<body>

<!-- 聖誕樹夜景背景層 -->
<div class="xmas-bg-layer" aria-hidden="true">
  <div class="stars"></div>
  <div class="moon-glow"></div>
  <svg class="xmas-trees-svg" viewBox="0 0 1200 320" preserveAspectRatio="xMidYMax slice">
    <defs>
      <radialGradient id="starGlow" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#fef08a" stop-opacity="1"/>
        <stop offset="50%" stop-color="#f59e0b" stop-opacity="0.5"/>
        <stop offset="100%" stop-color="#f59e0b" stop-opacity="0"/>
      </radialGradient>
      <linearGradient id="snowGround" x1="0%" y1="0%" x2="0%" y2="100%">
        <stop offset="0%" stop-color="#1e293b"/>
        <stop offset="100%" stop-color="#090d16"/>
      </linearGradient>
    </defs>

    <!-- 遠景山丘與雪地 -->
    <path d="M0,250 Q300,210 600,245 T1200,235 L1200,320 L0,320 Z" fill="#0b1528" opacity="0.85"/>
    <path d="M0,275 Q400,255 800,275 T1200,268 L1200,320 L0,320 Z" fill="url(#snowGround)"/>

    <!-- 遠景小聖誕樹剪影 -->
    <polygon points="280,190 250,255 310,255" fill="#0d2329"/>
    <polygon points="280,165 256,218 304,218" fill="#102a30"/>
    <polygon points="940,185 908,255 972,255" fill="#0d2329"/>
    <polygon points="940,158 914,215 966,215" fill="#102a30"/>

    <!-- 左側主聖誕樹（帶暖黃燈串與樹頂星） -->
    <g transform="translate(130, 55)">
      <circle cx="0" cy="0" r="24" fill="url(#starGlow)"/>
      <polygon points="0,-10 3,-3 11,-3 5,2 7,10 0,5 -7,10 -5,2 -11,-3 -3,-3" fill="#fde047"/>
      <polygon points="0,8 -38,75 38,75" fill="#0f3d3e"/>
      <polygon points="0,48 -52,135 52,135" fill="#0b3133"/>
      <polygon points="0,95 -68,205 68,205" fill="#082628"/>
      <!-- 聖誕燈飾 -->
      <circle class="tree-light" cx="-12" cy="52" r="3" fill="#fde047"/>
      <circle class="tree-light alt" cx="15" cy="64" r="3" fill="#fb7185"/>
      <circle class="tree-light" cx="-22" cy="105" r="3.5" fill="#38bdf8"/>
      <circle class="tree-light alt" cx="8" cy="115" r="3.5" fill="#fde047"/>
      <circle class="tree-light" cx="28" cy="124" r="3" fill="#fb7185"/>
      <circle class="tree-light alt" cx="-34" cy="165" r="3.5" fill="#fde047"/>
      <circle class="tree-light" cx="-5" cy="178" r="3.5" fill="#fb7185"/>
      <circle class="tree-light alt" cx="32" cy="185" r="3.5" fill="#38bdf8"/>
    </g>

    <!-- 右側主聖誕樹（帶暖黃燈串與樹頂星） -->
    <g transform="translate(1065, 45)">
      <circle cx="0" cy="0" r="26" fill="url(#starGlow)"/>
      <polygon points="0,-11 3,-3 12,-3 5,2 7,11 0,6 -7,11 -5,2 -12,-3 -3,-3" fill="#fde047"/>
      <polygon points="0,10 -42,82 42,82" fill="#0f3d3e"/>
      <polygon points="0,52 -58,148 58,148" fill="#0b3133"/>
      <polygon points="0,105 -76,220 76,220" fill="#082628"/>
      <!-- 聖誕燈飾 -->
      <circle class="tree-light alt" cx="14" cy="55" r="3" fill="#fde047"/>
      <circle class="tree-light" cx="-16" cy="68" r="3" fill="#38bdf8"/>
      <circle class="tree-light alt" cx="24" cy="112" r="3.5" fill="#fb7185"/>
      <circle class="tree-light" cx="-10" cy="124" r="3.5" fill="#fde047"/>
      <circle class="tree-light alt" cx="-32" cy="136" r="3" fill="#fb7185"/>
      <circle class="tree-light" cx="38" cy="178" r="3.5" fill="#fde047"/>
      <circle class="tree-light alt" cx="4" cy="190" r="3.5" fill="#38bdf8"/>
      <circle class="tree-light" cx="-36" cy="198" r="3.5" fill="#fb7185"/>
    </g>
  </svg>
</div>

<!-- 飄雪畫布 -->
<canvas id="snowCanvas" aria-hidden="true"></canvas>

<header>
  <h1>🎄 台東聖誕溫泉・Model Y 四天三夜全車宿</h1>
  <p>2026/12/24 (四) 18:30 台中太平出發 ➔ 12/27 (日) 返程</p>
  <div class="badges">
    <span class="badge">⚡ Tesla Model Y</span>
    <span class="badge xmas">🎅 情侶聖誕自駕</span>
    <span class="badge">🏕️ 連續 3 晚免費車宿</span>
  </div>
</header>

<div class="container">
  <div class="main-tabs">
    <button type="button" class="tab-btn active" data-tab="itinerary">📅 每日行程</button>
    <button type="button" class="tab-btn" data-tab="food">🍽️ 美食總表</button>
    <button type="button" class="tab-btn" data-tab="camp">⚡ 補電與澡點</button>
    <button type="button" class="tab-btn" data-tab="checklist">🎒 行前清單</button>
  </div>

  <!-- SECTION 1: ITINERARY -->
  <div id="itinerary" class="section active">
    <div class="day-pills">
      <button type="button" class="pill day-pill active" data-day="day0">12/24 (四) 夜衝屏東</button>
      <button type="button" class="pill day-pill" data-day="day1">12/25 (五) 聖誕燈會</button>
      <button type="button" class="pill day-pill" data-day="day2">12/26 (六) 海景溫泉</button>
      <button type="button" class="pill day-pill" data-day="day3">12/27 (日) 日出返程</button>
    </div>

    <!-- DAY 0 -->
    <div id="day0" class="day-content">
      <h2 class="day-title">Day 0｜12/24 (四) 太平出發 ➔ 潮州宵夜 ➔ 南州離峰補電</h2>
      <div class="timeline-item">
        <span class="time-tag">18:30</span>
        <h3>台中太平從容出發</h3>
        <p>在家洗好澡、電量充至 90%～100% 再上路；走台 74 線接國道 3 號一路往南（純車程約 2.5 小時）。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">20:40 - 20:55</span>
        <h3>潮州交流道順路外帶宵夜</h3>
        <p>下國道 3 號潮州交流道進市區外帶熱食（車程 5～8 分鐘，店家皆只收現金，詳細推薦見下方清單）。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">21:05 - 21:30</span>
        <h3>全國特急電（屏東南州站）離峰補電＋車上吃宵夜</h3>
        <p><strong>務必 21:00 後再插槍！</strong>享平日離峰每度 <span class="highlight">NT$5.9</span>，CCS2 免轉接頭充至 85%～90%。旁邊 7-11 約 23:00 打烊，記得順便買飲水與隔早零食。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=屏東縣南州鄉勝利路38-6號">⚡ 導航南州站</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">21:50</span>
        <h3>進場免費車宿（Night 1）</h3>
        <ul>
          <li><strong>首選（安靜清幽）：</strong>枋寮漁港停車場（免費停車＋公廁）。</li>
          <li><strong>次選（離南迴更近）：</strong>品味軒休息站（停靠海側車位，有 24H 全家＋無障礙公廁）。</li>
          <li>睡前設定：開啟「露營模式」恆溫 22°C、關閉哨兵模式。</li>
        </ul>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=枋寮漁港停車場">📍 枋寮漁港停車場</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=枋山品味軒休息站">📍 品味軒休息站</a>
        </div>
      </div>

      <h3 class="sub-section-title">🍽️ 12/24 (四) 沿途美食推薦（潮州宵夜外帶）</h3>
      <div class="food-grid">
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">午夜快車宵夜店（潮州分店）</span><span class="food-tag">潮州宵夜</span></div>
            <p class="food-desc">麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項超齊全且附近好臨停。</p>
            <p class="food-meta">⏰ 營業至 02:00 ｜ 💵 僅收現金</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=午夜快車宵夜店+潮州">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">潮州宵夜</span><span class="food-tag">潮州宵夜</span></div>
            <p class="food-desc">在地老字號，招牌現烤流沙花生奶酥厚片、起司牛奶炒泡麵，帶去南州邊充電邊吃超療癒。</p>
            <p class="food-meta">⏰ 營業至 01:00 ｜ 💵 僅收現金</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州宵夜">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">潮州少年雞宵夜（總店）</span><span class="food-tag">潮州宵夜</span></div>
            <p class="food-desc">主打手工椰香蛋餅、薯餅蛋餅、唐揚雞與手打奶酥厚片，可搭無糖豆漿解膩。</p>
            <p class="food-meta">⏰ 週四營業至 01:00 ｜ 💵 僅收現金</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州少年雞宵夜">📍 Google Maps 導航</a>
        </div>
      </div>
    </div>

    <!-- DAY 1 -->
    <div id="day1" class="day-content" style="display:none;">
      <h2 class="day-title">Day 1｜12/25 (五) 白天南迴看海 ➔ 市區美食 ➔ 聖誕燈飾夜</h2>
      <div class="timeline-item">
        <span class="time-tag">07:30</span>
        <h3>起床梳洗・走白天南迴公路</h3>
        <p>精神飽滿走台 9 線進入台東，中繼可停「大武之心南迴驛」買星巴克、看二樓海景平台；經過太麻里也可順看「星河月映」5 米巨型月球裝置。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=大武之心南迴驛">📍 大武之心南迴驛</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=太麻里鄉公所">📍 太麻里鄉公所燈區</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">09:30 - 11:30</span>
        <h3>華源海灣 ＆ 海癒小村咖啡店</h3>
        <p>欣賞漸層「華源藍」海景與天空之鏡倒影，接著到對面老宅喝野薑花／土肉桂純露拿鐵。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=華源海灣">📍 華源海灣</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 海癒小村咖啡店</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">12:00 - 15:30</span>
        <h3>台東市區午餐 ＆ 午後咖啡廳補眠</h3>
        <p>午餐可選榕樹下米苔目（小滿雨生）、阿鋐炸雞或藍蜻蜓，搭配叮哥茶飲（洛神寒天／紅烏龍鮮奶茶）；下午找間咖啡廳吹冷氣補眠。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">16:00 - 17:00</span>
        <h3>傍晚洗澡梳洗（2 選 1）</h3>
        <ul>
          <li><strong>市區最省時：</strong>真善居民宿（純洗澡約 NT$100/人）。</li>
          <li><strong>順便泡溫泉：</strong>開 20 分鐘去知本「忠義堂」雙人湯屋（NT$200/40分，營業至 20:00）洗完回市區。</li>
        </ul>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東真善居民宿">📍 真善居民宿</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">17:30 - 21:30</span>
        <h3>聖誕夜晚餐 ＆ 市區聖誕燈區巡禮</h3>
        <p>餐後串連<strong>鐵花村慢市集 / 微光集 / 波浪屋 ➔ 臺東縣政府廣場聖誕樹 ➔ 臺東縣議會聖誕燈區</strong>（週五晚上正氣路觀光夜市亦有營業）。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鐵花村音樂聚落">📍 鐵花村/微光集</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東縣政府">📍 臺東縣政府</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東觀光夜市">📍 正氣路夜市</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">22:00</span>
        <h3>睡前超充補電 ＆ 車宿（Night 2）</h3>
        <p>先至「娜路彎大酒店 Tesla 超充」補電至 85% 以上；接著開往<strong>臺東海濱公園</strong>（停向陽樹前靠海側，避開公廁強光）或<strong>卑南利嘉林道入口</strong>（看夜景＋清潔廁所）開啟露營模式入睡。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東娜路彎大酒店">⚡ 娜路彎超充</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東海濱公園">📍 臺東海濱公園</a>
        </div>
      </div>

      <h3 class="sub-section-title">🍽️ 12/25 (五) 沿途美食推薦（咖啡・午餐・聖誕晚餐・宵夜）</h3>
      <div class="food-grid">
        <div class="food-card">
