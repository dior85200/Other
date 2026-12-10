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
      -webkit-tap-highlight-color: transparent;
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
      -webkit-tap-highlight-color: transparent;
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
    .sub-section-title {
      font-size: 1.08rem;
      color: var(--accent);
      margin: 22px 0 12px;
      padding-left: 10px;
      border-left: 4px solid var(--accent);
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .timeline-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
      margin-bottom: 12px;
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
    }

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
    <button type="button" class="tab-btn active" data-tab="itinerary">📅 每日行程</button>
    <button type="button" class="tab-btn" data-tab="food">🍽️ 美食總表</button>
    <button type="button" class="tab-btn" data-tab="camp">⚡ 補電與澡點</button>
    <button type="button" class="tab-btn" data-tab="checklist">🎒 行前清單</button>
  </div>

  <!-- SECTION 1: ITINERARY (包含該日專屬美食推薦) -->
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
          <div>
            <div class="food-header"><span class="food-name">海癒小村咖啡店</span><span class="food-tag">上午咖啡</span></div>
            <p class="food-desc">華源海灣對面老宅改建，必喝野薑花／土肉桂純露拿鐵配手作點心，海濱公園對面好停車。</p>
            <p class="food-meta">📍 太麻里華源海灣對面</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">榕樹下米苔目 / 阿鋐炸雞</span><span class="food-tag">市區午餐</span></div>
            <p class="food-desc">柴魚香氣米苔目（小滿雨生）或現炸多汁台式炸雞，再配一杯叮哥洛神寒天或寶桑豆花。</p>
            <p class="food-meta">📍 台東市區</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=榕樹下米苔目+台東">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">Montes 蒙帝斯異國餐廳</span><span class="food-tag">聖誕約會晚餐</span></div>
            <p class="food-desc">燈光有情調適合情侶約會，推德國豬腳、醬烤美式豬肋排、雙人分享餐與蒜苗五花燉飯。</p>
            <p class="food-meta">⚠️ 連假務必先透過 LINE (@momtes) 訂位</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Montes+蒙帝斯異國餐廳+台東">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">回家食間－台東拿手菜</span><span class="food-tag">500盤台菜晚餐</span></div>
            <p class="food-desc">獲選 2026 500 盤！招牌農村冬瓜燜五花肉、香煎黃魚，附設免費停車場對自駕超友善。</p>
            <p class="food-meta">⚠️ 務必提前訂位 ｜ 🅿️ 附免費停車場</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=回家食間+台東">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">米達艾原味廚房 / 微光集</span><span class="food-tag">鐵花晚餐</span></div>
            <p class="food-desc">波浪屋六號店馬告雞腿排風味餐＋調酒；或直接逛微光集與正氣路觀光夜市邊走邊吃。</p>
            <p class="food-meta">⏰ 17:00 開張 ｜ 📍 鐵花新聚落</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=米達艾原味廚房">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">夜有食堂 / 長生塩人 台東</span><span class="food-tag">市區宵夜</span></div>
            <p class="food-desc">夜有食堂推青椒牛肉炒飯、魚子蛋炒飯（開到 00:00）；長生塩人主打暖胃鹽味拉麵。</p>
            <p class="food-meta">⏰ 深夜營業 ｜ 📍 台東市區</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=夜有食堂+台東">📍 Google Maps 導航</a>
        </div>
      </div>
    </div>

    <!-- DAY 2 -->
    <div id="day2" class="day-content" style="display:none;">
      <h2 class="day-title">Day 2｜12/26 (六) 東海岸秘境咖啡 ➔ 知本溫泉泡湯</h2>
      <div class="timeline-item">
        <span class="time-tag">08:30 - 10:00</span>
        <h3>看海起床 ＆ 市區人氣早午餐</h3>
        <p>整理床鋪後前往市區吃「有時有慶」（千層酥皮蛋餅、雲朵豆漿紅茶）或「晧克早午餐」。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=有時有慶+台東">📍 有時有慶</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=晧克早午餐+台東">📍 晧克早午餐</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">10:30 - 14:30</span>
        <h3>台 11 線兜風 ＆ 海景第一排秘境咖啡</h3>
        <p>沿途停加路蘭海岸拍照，接著到都蘭選間海景咖啡廳吹風：<strong>海玥咖啡廳</strong>（月亮鞦韆、大型免費停車場、可刷卡）或 <strong>藍色海灣 Bluebayou</strong>（直達沙灘階梯、僅收現金）。下午順逛都蘭新東糖廠或買東河包子。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳+都蘭">📍 海玥咖啡廳</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=藍色海灣+都蘭">📍 藍色海灣</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">16:30 - 18:30</span>
        <h3>知本溫泉泡湯兼洗澡</h3>
        <ul>
          <li><strong>高 CP 值：</strong>知本忠義堂雙人湯屋（NT$200/40分，需自備盥洗用具與 10 元吹風機硬幣）。</li>
          <li><strong>設施完善：</strong>東遊季溫泉渡假村（雙人湯屋約 NT$350/50分 或戶外 SPA 池）。</li>
        </ul>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=東遊季溫泉渡假村">📍 東遊季溫泉</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">18:30 - 20:00</span>
        <h3>知本溫泉區暖胃晚餐</h3>
        <p>推薦「黑松羊肉爐」（僅收現金，建議 17:30 前到）、「岸站咖啡」（燉飯/披薩，僅收現金）或「猴區廚房」（脆皮烘烤雞，需訂位）。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">20:30</span>
        <h3>睡前超充補電 ＆ 車宿（Night 3）</h3>
        <p>開 10 分鐘至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%（亦可順道看金崙車站 150 米星河燈大道）。泊點可選停回<strong>知本忠義堂廣場</strong>（隔早方便再泡晨湯）或開往台 11 線<strong>加路蘭遊憩區</strong>（聽海浪聲＋水廁乾淨有衛生紙）。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東縣太麻里外環路190號">⚡ 太麻里全聯超充</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=加路蘭遊憩區">📍 加路蘭遊憩區</a>
        </div>
      </div>

      <h3 class="sub-section-title">🍽️ 12/26 (六) 沿途美食推薦（早午餐・海景咖啡・知本晚餐）</h3>
      <div class="food-grid">
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">有時有慶 / 晧克早午餐</span><span class="food-tag">市區早午餐</span></div>
            <p class="food-desc">有時有慶推千層酥皮蛋餅、菜脯蛋漢堡與雲朵豆漿紅茶；晧克早午餐主打舒肥牛排與脆皮漢堡。</p>
            <p class="food-meta">📍 台東市區</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=有時有慶+台東">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">海玥咖啡廳 / 藍色海灣</span><span class="food-tag">都蘭海景咖啡</span></div>
            <p class="food-desc">海玥有 180 度海景＋月亮鞦韆、大型免費停車場、可刷卡；藍色海灣有直達沙灘階梯（僅收現金）。</p>
            <p class="food-meta">📍 台 11 線都蘭段</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳+都蘭">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">東河包子 / 都蘭糖廠點心</span><span class="food-tag">東海岸點心</span></div>
            <p class="food-desc">台 11 線順路買顆剛出爐肉包、酸菜包，搭配都蘭新東糖廠文創園區散步挖寶。</p>
            <p class="food-meta">📍 台 11 線東河/都蘭</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=東河包子">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">黑松羊肉爐</span><span class="food-tag">知本晚餐</span></div>
            <p class="food-desc">知本排隊名店，兩人點小份藥膳羊肉爐配乾麵線、炒山蘇，冬夜泡完湯吃完全身暖呼呼。</p>
            <p class="food-meta">⏰ 營業至 20:00 (建議 17:30 前到) ｜ 💵 僅收現金</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本黑松羊肉爐">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">岸站咖啡 / 猴區廚房</span><span class="food-tag">知本晚餐</span></div>
            <p class="food-desc">岸站咖啡推鮮蝦/松露燉飯與紅烏龍披薩（附停車場、僅收現金）；猴區廚房主打脆皮烘烤雞（需訂位）。</p>
            <p class="food-meta">🅿️ 皆附設免費停車場 ｜ 📍 知本溫泉區</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=岸站咖啡+知本">📍 Google Maps 導航</a>
        </div>
      </div>
    </div>

    <!-- DAY 3 -->
    <div id="day3" class="day-content" style="display:none;">
      <h2 class="day-title">Day 3｜12/27 (日) 海景日出 ➔ 伴手禮採買 ➔ 滿電返程</h2>
      <div class="timeline-item">
        <span class="time-tag">07:30 - 10:00</span>
        <h3>太平洋日出 ＆ 在地傳統早餐</h3>
        <p>若睡加路蘭，拉開車簾直接看日出；整理車內床鋪後回市區吃「明奎早餐店」（法式吐司）或「早點大王」（燒餅油條）。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">10:30 - 12:30</span>
        <h3>伴手禮一次買齊 ＆ 市區午餐</h3>
        <p>採買青澤琪瑪酥、陳記麻糬、楊記家傳地瓜酥、當季大目釋迦與鹿野紅烏龍茶，中午在市區吃頓輕鬆午餐。</p>
      </div>
      <div class="timeline-item">
        <span class="time-tag">13:00</span>
        <h3>走南迴北返台中太平</h3>
        <p>趁週日下午連假最大波車潮前上台 9 線走南迴接國道 3 號；中途可在太麻里超充或回程順路停<strong>全國特急電南州站</strong>（週日全天同享 <span class="highlight">NT$5.9/度</span>）補電 15 分鐘兼上廁所，晚間輕鬆返抵太平。</p>
      </div>

      <h3 class="sub-section-title">🍽️ 12/27 (日) 沿途美食推薦（傳統早餐・返程午餐）</h3>
      <div class="food-grid">
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">明奎早餐店 / 早點大王</span><span class="food-tag">市區傳統早餐</span></div>
            <p class="food-desc">台東在地超人氣老店，明奎必點煉乳法式吐司；早點大王推薦現烤燒餅油條配豆漿。</p>
            <p class="food-meta">📍 台東市區 ｜ 💵 僅收現金</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=明奎早餐店+台東">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">客來吃樂 / 林家臭豆腐</span><span class="food-tag">返程前午餐</span></div>
            <p class="food-desc">客來吃樂推大腸蚵仔麵線配綠豆蒜「一鹹一甜」組合；正氣路林家臭豆腐外酥內嫩配泡菜。</p>
            <p class="food-meta">📍 台東市區正氣路/新生路</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=客來吃樂+台東">📍 Google Maps 導航</a>
        </div>
        <div class="food-card">
          <div>
            <div class="food-header"><span class="food-name">鼎倫牛肉麵（金崙車站旁）</span><span class="food-tag">南迴回程午餐</span></div>
            <p class="food-desc">若中午直接出發走南迴，可順停太麻里金崙吃碗紅燒牛肉麵配特製辣榨菜與滷味再北上。</p>
            <p class="food-meta">⏰ 11:00–14:15 ｜ 📍 台東太麻里金崙</p>
          </div>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鼎倫牛肉麵">📍 Google Maps 導航</a>
        </div>
      </div>
    </div>
  </div>

  <!-- SECTION 2: FOOD LIST (全行程總覽與篩選) -->
  <div id="food" class="section">
    <div class="day-pills">
      <button type="button" class="pill food-pill active" data-cat="all">全部餐期</button>
      <button type="button" class="pill food-pill" data-cat="supper">🌙 宵夜 (12/24-25)</button>
      <button type="button" class="pill food-pill" data-cat="breakfast">☀️ 早餐/咖啡</button>
      <button type="button" class="pill food-pill" data-cat="lunch">🌤️ 午餐小吃</button>
      <button type="button" class="pill food-pill" data-cat="dinner">✨ 晚餐大餐</button>
    </div>

    <div class="food-grid" id="foodGrid">
      <div class="food-card" data-cat="supper">
        <div>
          <div class="food-header"><span class="food-name">午夜快車宵夜店（潮州分店）</span><span class="food-tag">12/24 潮州宵夜</span></div>
          <p class="food-desc">麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項超齊全且附近好臨停。</p>
          <p class="food-meta">⏰ 營業至 02:00 ｜ 💵 僅收現金</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=午夜快車宵夜店+潮州">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="supper">
        <div>
          <div class="food-header"><span class="food-name">潮州宵夜</span><span class="food-tag">12/24 潮州宵夜</span></div>
          <p class="food-desc">在地老字號，招牌現烤流沙花生奶酥厚片、起司牛奶炒泡麵，帶去南州邊充電邊吃超療癒。</p>
          <p class="food-meta">⏰ 營業至 01:00 ｜ 💵 僅收現金</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州宵夜">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="supper">
        <div>
          <div class="food-header"><span class="food-name">潮州少年雞宵夜（總店）</span><span class="food-tag">12/24 潮州宵夜</span></div>
          <p class="food-desc">主打手工椰香蛋餅、薯餅蛋餅、唐揚雞與手打奶酥厚片，可搭無糖豆漿解膩。</p>
          <p class="food-meta">⏰ 週四營業至 01:00 ｜ 💵 僅收現金</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州少年雞宵夜">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="supper">
        <div>
          <div class="food-header"><span class="food-name">夜有食堂 / 長生塩人 台東</span><span class="food-tag">12/25 台東宵夜</span></div>
          <p class="food-desc">夜有食堂推青椒牛肉炒飯、魚子蛋炒飯（開到 00:00）；長生塩人主打暖胃鹽味拉麵。</p>
          <p class="food-meta">⏰ 深夜營業 ｜ 📍 台東市區</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=夜有食堂+台東">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="breakfast">
        <div>
          <div class="food-header"><span class="food-name">海癒小村咖啡店</span><span class="food-tag">12/25 太麻里咖啡</span></div>
          <p class="food-desc">華源海灣對面老宅改建，必喝在地野薑花／土肉桂純露拿鐵配手作點心，海濱公園對面好停車。</p>
          <p class="food-meta">📍 太麻里華源海灣對面</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="breakfast">
        <div>
          <div class="food-header"><span class="food-name">有時有慶 / 晧克早午餐</span><span class="food-tag">12/26 市區早午餐</span></div>
          <p class="food-desc">有時有慶推千層酥皮蛋餅、菜脯蛋漢堡與雲朵豆漿紅茶；晧克早午餐主打舒肥牛排與脆皮漢堡。</p>
          <p class="food-meta">📍 台東市區</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=有時有慶+台東">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="breakfast">
        <div>
          <div class="food-header"><span class="food-name">海玥咖啡廳 / 藍色海灣</span><span class="food-tag">12/26 都蘭海景</span></div>
          <p class="food-desc">海玥有 180 度海景＋月亮鞦韆、大型免費停車場、可刷卡；藍色海灣有直達沙灘階梯（僅收現金）。</p>
          <p class="food-meta">📍 台 11 線都蘭段</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳+都蘭">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="breakfast">
        <div>
          <div class="food-header"><span class="food-name">明奎早餐店 / 早點大王</span><span class="food-tag">12/27 傳統早餐</span></div>
          <p class="food-desc">台東在地超人氣老店，明奎必點煉乳法式吐司；早點大王推薦現烤燒餅油條配豆漿。</p>
          <p class="food-meta">📍 台東市區 ｜ 💵 僅收現金</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=明奎早餐店+台東">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="lunch">
        <div>
          <div class="food-header"><span class="food-name">榕樹下米苔目 / 阿鋐炸雞</span><span class="food-tag">12/25 市區午餐</span></div>
          <p class="food-desc">市區經典在地小吃，柴魚香氣米苔目或現炸多汁台式炸雞，再配一杯叮哥洛神寒天。</p>
          <p class="food-meta">📍 台東市區</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=榕樹下米苔目+台東">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="lunch">
        <div>
          <div class="food-header"><span class="food-name">東河包子 / 都蘭糖廠點心</span><span class="food-tag">12/26 東海岸午餐</span></div>
          <p class="food-desc">台 11 線順路買顆剛出爐肉包、酸菜包，搭配都蘭新東糖廠文創園區散步挖寶。</p>
          <p class="food-meta">📍 台 11 線東河/都蘭</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=東河包子">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="lunch">
        <div>
          <div class="food-header"><span class="food-name">客來吃樂 / 鼎倫牛肉麵</span><span class="food-tag">12/27 返程午餐</span></div>
          <p class="food-desc">市區吃麵線糊配綠豆蒜，或順路到金崙車站旁吃鼎倫紅燒牛肉麵配辣榨菜再走南迴。</p>
          <p class="food-meta">📍 台東市區 / 太麻里金崙</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鼎倫牛肉麵">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="dinner">
        <div>
          <div class="food-header"><span class="food-name">Montes 蒙帝斯異國餐廳</span><span class="food-tag">12/25 聖誕約會餐酒</span></div>
          <p class="food-desc">燈光有情調適合情侶約會，推德國豬腳、醬烤美式豬肋排、雙人分享餐與蒜苗五花燉飯。</p>
          <p class="food-meta">⚠️ 連假務必先透過 LINE (@momtes) 訂位</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Montes+蒙帝斯異國餐廳+台東">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="dinner">
        <div>
          <div class="food-header"><span class="food-name">回家食間－台東拿手菜</span><span class="food-tag">12/25 500盤台菜</span></div>
          <p class="food-desc">獲選 2026 500 盤！招牌農村冬瓜燜五花肉、香煎黃魚，附設免費停車場對自駕超友善。</p>
          <p class="food-meta">⚠️ 務必提前訂位 ｜ 🅿️ 附免費停車場</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=回家食間+台東">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="dinner">
        <div>
          <div class="food-header"><span class="food-name">米達艾原味廚房 / 微光集</span><span class="food-tag">12/25 鐵花聖誕夜</span></div>
          <p class="food-desc">波浪屋六號店馬告雞腿排風味餐＋調酒；或直接逛微光集買烤飯糰、黃記蔥油餅邊聽駐唱。</p>
          <p class="food-meta">⏰ 17:00 開張 ｜ 📍 鐵花新聚落</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=米達艾原味廚房">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="dinner">
        <div>
          <div class="food-header"><span class="food-name">黑松羊肉爐</span><span class="food-tag">12/26 知本泡湯夜</span></div>
          <p class="food-desc">知本排隊名店，兩人點小份藥膳羊肉爐配乾麵線、炒山蘇，冬夜泡完湯吃完全身暖呼呼。</p>
          <p class="food-meta">⏰ 營業至 20:00 (建議 17:30 前到) ｜ 💵 僅收現金</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本黑松羊肉爐">📍 Google Maps 導航</a>
      </div>

      <div class="food-card" data-cat="dinner">
        <div>
          <div class="food-header"><span class="food-name">岸站咖啡 / 猴區廚房</span><span class="food-tag">12/26 知本泡湯夜</span></div>
          <p class="food-desc">岸站咖啡推鮮蝦/松露燉飯與紅烏龍披薩（附停車場、僅收現金）；猴區廚房主打脆皮烘烤雞（需訂位）。</p>
          <p class="food-meta">🅿️ 皆附設免費停車場 ｜ 📍 知本溫泉區</p>
        </div>
        <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=岸站咖啡+知本">📍 Google Maps 導航</a>
      </div>
    </div>
  </div>

  <!-- SECTION 3: CAMP & CHARGE -->
  <div id="camp" class="section">
    <div class="info-box">
      <h3>🌙 連續 3 晚「洗澡 ➔ 補電 ➔ 免費車宿」黃金配置</h3>
      <div class="info-row">
        <strong>Night 1｜12/24 (四) 屏東段</strong><br>
        • <strong>洗澡：</strong>出發前在台中太平家裡洗好再上路。<br>
        • <strong>補電：</strong><span class="highlight">全國特急電（南州站）</span>，務必 21:00 後插槍享離峰 NT$5.9/度（CCS2 免轉接頭，充至 85% 以上）。<br>
        • <strong>泊點：</strong>枋寮漁港停車場（安靜）或品味軒休息站（靠海側、有 24H 全家與公廁）。
      </div>
      <div class="info-row">
        <strong>Night 2｜12/25 (五) 台東市區周邊</strong><br>
        • <strong>洗澡：</strong>市區「真善居民宿」純洗澡（NT$100/人）或先去知本「忠義堂」泡雙人湯屋（NT$200/40分）。<br>
        • <strong>補電：</strong><span class="highlight">娜路彎大酒店 Tesla 超充</span>（22:00 後離峰較省，充至 85% 以上）。<br>
        • <strong>泊點：</strong>臺東海濱公園（停向陽樹前靠海側，避開公廁強光）或卑南利嘉林道入口（夜景＋清潔廁所）。
      </div>
      <div class="info-row">
        <strong>Night 3｜12/26 (六) 知本或海線</strong><br>
        • <strong>洗澡：</strong>知本溫泉泡湯兼洗澡（忠義堂雙人湯屋 NT$200 或東遊季雙人湯屋 NT$350）。<br>
        • <strong>補電：</strong><span class="highlight">太麻里全聯 Tesla 超充</span>（22:00 後離峰 NT$6.0/度，充至 85%～90%）。<br>
        • <strong>泊點：</strong>知本忠義堂廣場（免費停車、隔早可再泡晨湯）或台 11 線加路蘭遊憩區（水廁乾淨有衛生紙、醒來直接看日出）。
      </div>
    </div>

    <div class="info-box">
      <h3>⚡ 沿線 CCS2 快充站點速查</h3>
      <div class="info-row">1. <strong>POWER EXPRESS 全國特急電（南州站）</strong>：屏東縣南州鄉勝利路 38-6 號（平日 21:00–15:00 及假日全天 NT$5.9/度）。</div>
      <div class="info-row">2. <strong>臺東－太麻里全聯 Tesla 超充</strong>：台東縣太麻里外環路 190 號（離峰 22:00–07:00 NT$6.0/度）。</div>
      <div class="info-row">3. <strong>臺東－娜路彎大酒店 Tesla 超充</strong>：台東縣台東市連航路 66 號（室外好停）。</div>
      <div class="info-row">4. <strong>EVOASIS 台東桂田喜來登超充站</strong>：台東縣台東市正氣路 316 號（正市區備用）。</div>
    </div>
  </div>

  <!-- SECTION 4: CHECKLIST -->
  <div id="checklist" class="section">
    <p style="color: var(--muted); font-size: 0.86rem; margin-bottom: 12px;">💡 點擊項目可打勾，瀏覽器會自動幫你記住勾選進度！</p>
    <div id="checklistContainer"></div>
  </div>
</div>

<script>
  document.addEventListener('DOMContentLoaded', function () {
    // 主分頁切換
    document.querySelectorAll('.tab-btn').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var targetId = this.getAttribute('data-tab');
        document.querySelectorAll('.section').forEach(function (sec) {
          sec.classList.remove('active');
        });
        document.querySelectorAll('.tab-btn').forEach(function (b) {
          b.classList.remove('active');
        });
        document.getElementById(targetId).classList.add('active');
        this.classList.add('active');
      });
    });

    // 每日行程子分頁切換
    document.querySelectorAll('.day-pill').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var dayId = this.getAttribute('data-day');
        document.querySelectorAll('.day-content').forEach(function (d) {
          d.style.display = 'none';
        });
        document.querySelectorAll('.day-pill').forEach(function (p) {
          p.classList.remove('active');
        });
        document.getElementById(dayId).style.display = 'block';
        this.classList.add('active');
      });
    });

    // 美食總表篩選
    document.querySelectorAll('.food-pill').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var cat = this.getAttribute('data-cat');
        document.querySelectorAll('.food-pill').forEach(function (p) {
          p.classList.remove('active');
        });
        this.classList.add('active');
        document.querySelectorAll('#foodGrid .food-card').forEach(function (card) {
          card.style.display = (cat === 'all' || card.getAttribute('data-cat') === cat) ? 'flex' : 'none';
        });
      });
    });

    // 行前清單
    var items = [
      "提前註冊並測試「全國特急電 App」與「EVOASIS App」，確認信用卡綁定正常",
      "提前訂位：Montes 蒙帝斯 (12/25)、回家食間 (12/25)、猴區廚房 (12/26)",
      "Model Y 專用平整化床墊、雙人羽絨被、枕頭",
      "前擋＋四車窗＋全景天窗遮光簾（冬季保溫兼防隱私曝光）",
      "車窗通風網或晴雨窗（開極小縫隙減少雙人呼吸結露起霧）",
      "眼罩與耳塞（停休息站或海邊防車聲與路燈光線）",
      "隨身盥洗籃（洗髮精、沐浴乳、牙刷、快乾毛巾、拖鞋）",
      "準備足夠「10 元硬幣」（湯屋投幣吹風機必備）",
      "準備足夠「百元鈔與千元現金」（潮州宵夜、藍色海灣、黑松羊肉爐、岸站咖啡皆僅收現金）",
      "防風厚外套（海邊與知本夜間溫差大）、車用垃圾袋與飲用水"
    ];

    var container = document.getElementById('checklistContainer');
    var saved = {};
    try {
      saved = JSON.parse(localStorage.getItem('taitung_camp_checks') || '{}');
    } catch (e) {}

    items.forEach(function (text, idx) {
      var label = document.createElement('label');
      label.className = 'check-item' + (saved[idx] ? ' done' : '');
      var cb = document.createElement('input');
      cb.type = 'checkbox';
      cb.checked = !!saved[idx];
      cb.addEventListener('change', function () {
        saved[idx] = cb.checked;
        try {
          localStorage.setItem('taitung_camp_checks', JSON.stringify(saved));
        } catch (e) {}
        label.classList.toggle('done', cb.checked);
      });
      var span = document.createElement('span');
      span.textContent = text;
      label.appendChild(cb);
      label.appendChild(span);
      container.appendChild(label);
    });
  });
</script>

</body>
</html>
