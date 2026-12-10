<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>🎄 2026 台東聖誕溫泉慢活・Model Y 四天三夜全車宿手冊</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-hover: #273549;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --xmas: #f43f5e;
      --gold: #fbbf24;
      --green: #10b981;
      --border: #334155;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans TC", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding-bottom: 60px;
    }
    header {
      background: linear-gradient(135deg, #1e1b4b 0%, #0f172a 50%, #31102f 100%);
      padding: 28px 20px 22px;
      text-align: center;
      border-bottom: 1px solid var(--border);
    }
    header h1 { font-size: 1.45rem; margin-bottom: 6px; letter-spacing: 0.5px; }
    header p { color: var(--muted); font-size: 0.9rem; }
    .badges {
      display: flex; justify-content: center; flex-wrap: wrap; gap: 8px; margin-top: 12px;
    }
    .badge {
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.3);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 600;
    }
    .badge.xmas {
      background: rgba(244, 63, 94, 0.15);
      color: #fda4af;
      border-color: rgba(244, 63, 94, 0.35);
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
      background: var(--bg);
      padding: 10px 0;
      z-index: 10;
    }
    .tab-btn {
      background: var(--card);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 10px 6px;
      border-radius: 10px;
      font-size: 0.88rem;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }
    .tab-btn.active {
      background: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
    }
    .section { display: none; }
    .section.active { display: block; animation: fadeIn 0.25s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

    /* Sub-tabs for Days */
    .day-pills {
      display: flex; gap: 8px; overflow-x: auto; padding-bottom: 8px; margin-bottom: 14px;
    }
    .pill {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      white-space: nowrap;
      cursor: pointer;
    }
    .pill.active {
      background: var(--xmas);
      border-color: var(--xmas);
      color: #fff;
      font-weight: 600;
    }

    /* Timeline Cards */
    .day-title {
      font-size: 1.15rem;
      color: var(--gold);
      margin-bottom: 12px;
      padding-left: 10px;
      border-left: 4px solid var(--gold);
    }
    .timeline-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
      margin-bottom: 12px;
      position: relative;
    }
    .time-tag {
      display: inline-block;
      background: rgba(251, 191, 36, 0.15);
      color: var(--gold);
      font-weight: 700;
      font-size: 0.82rem;
      padding: 2px 8px;
      border-radius: 6px;
      margin-bottom: 6px;
    }
    .timeline-item h3 { font-size: 1.02rem; margin-bottom: 6px; color: #fff; }
    .timeline-item p, .timeline-item ul { font-size: 0.9rem; color: #cbd5e1; }
    .timeline-item ul { padding-left: 18px; margin-top: 4px; }
    .timeline-item li { margin-bottom: 4px; }
    .nav-links { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 8px; }
    .map-btn {
      display: inline-flex; align-items: center; gap: 4px;
      background: rgba(16, 185, 129, 0.15);
      color: #6ee7b7;
      border: 1px solid rgba(16, 185, 129, 0.35);
      text-decoration: none;
      font-size: 0.8rem;
      padding: 4px 10px;
      border-radius: 6px;
      transition: background 0.2s;
    }
    .map-btn:hover { background: rgba(16, 185, 129, 0.28); }

    /* Food Cards */
    .food-grid { display: grid; grid-template-columns: 1fr; gap: 12px; }
    @media (min-width: 640px) { .food-grid { grid-template-columns: 1fr 1fr; } }
    .food-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      display: flex; flex-direction: column; justify-content: space-between;
    }
    .food-header { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; margin-bottom: 6px; }
    .food-name { font-weight: 700; font-size: 1rem; color: #fff; }
    .food-tag { font-size: 0.75rem; padding: 2px 8px; border-radius: 6px; background: #334155; color: var(--accent); white-space: nowrap; }
    .food-desc { font-size: 0.86rem; color: #cbd5e1; margin-bottom: 8px; }
    .food-meta { font-size: 0.8rem; color: var(--gold); margin-bottom: 8px; }

    /* Charge & Camp Overview */
    .info-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 16px;
      margin-bottom: 14px;
    }
    .info-box h3 { color: var(--accent); font-size: 1.02rem; margin-bottom: 8px; }
    .info-row { border-top: 1px solid var(--border); padding: 10px 0; font-size: 0.9rem; }
    .info-row:first-of-type { border-top: none; padding-top: 4px; }
    .highlight { color: var(--gold); font-weight: 600; }

    /* Checklist */
    .check-item {
      display: flex; align-items: flex-start; gap: 10px;
      background: var(--card);
      border: 1px solid var(--border);
      padding: 12px 14px;
      border-radius: 10px;
      margin-bottom: 8px;
      cursor: pointer;
    }
    .check-item input { margin-top: 4px; width: 18px; height: 18px; accent-color: var(--green); }
    .check-item.done span { text-decoration: line-through; color: var(--muted); }
  </style>
</head>
<body>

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
    <button class="tab-btn active" onclick="switchTab('itinerary', this)">📅 每日行程</button>
    <button class="tab-btn" onclick="switchTab('food', this)">🍽️ 美食總表</button>
    <button class="tab-btn" onclick="switchTab('camp', this)">⚡ 補電與澡點</button>
    <button class="tab-btn" onclick="switchTab('checklist', this)">🎒 行前清單</button>
  </div>

  <!-- SECTION 1: ITINERARY -->
  <div id="itinerary" class="section active">
    <div class="day-pills">
      <button class="pill active" onclick="filterDay('day0', this)">12/24 (四) 夜衝屏東</button>
      <button class="pill" onclick="filterDay('day1', this)">12/25 (五) 聖誕燈會</button>
      <button class="pill" onclick="filterDay('day2', this)">12/26 (六) 海景溫泉</button>
      <button class="pill" onclick="filterDay('day3', this)">12/27 (日) 日出返程</button>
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
        <p>下國道 3 號潮州交流道進市區外帶熱食（車程 5～8 分鐘，店家皆只收現金，詳細清單見「美食總表」）。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=午夜快車宵夜店+潮州">📍 午夜快車宵夜</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州宵夜">📍 潮州宵夜</a>
        </div>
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
    </div>

    <!-- DAY 1 -->
    <div id="day1" class="day-content" style="display:none;">
      <h2 class="day-title">Day 1｜12/25 (五) 白天南迴看海 ➔ 市區美食 ➔ 聖誕燈飾夜</h2>
      <div class="timeline-item">
        <span class="time-tag">07:30</span>
        <h3>起床梳洗・走白天南迴公路</h3>
        <p>精神飽滿走台 9 線進入台東，中繼可停「大武之心南迴驛」買星巴克、看二樓海景平台。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=大武之心南迴驛">📍 大武之心南迴驛</a>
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
        <p>午餐可選榕樹下米苔目、阿鋐炸雞或藍蜻蜓，搭配叮哥茶飲（洛神寒天／紅烏龍鮮奶茶）；下午找間有插座的咖啡廳吹冷氣補眠。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">16:00 - 17:00</span>
        <h3>傍晚洗澡梳洗（2 選 1）</h3>
        <ul>
          <li><strong>市區最省時：</strong>真善居民宿（純洗澡約 NT$100/人）。</li>
          <li><strong>順便泡溫泉：</strong>開 20 分鐘去知本「忠義堂」雙人湯屋（NT$200/40分，營業至 20:00）洗完回市區。</li>
        </ul>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href
