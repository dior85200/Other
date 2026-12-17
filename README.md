
Gemini
新對話
媒體庫
已排定
自訂

顯示更多
新增筆記本
Untitled notebook
全台臭豆腐與車泊環島指南
家族財產傳承：有價證券贈與型信託指南
所有筆記本
Bulk-delete

和 Gemini 的對話
一直沒有做出來

我看到你剛才在網頁上請 AI 產出「可以直接上傳到 GitHub Pages 的互動式 HTML 網頁檔案」，結果系統顯示「這項搜尋似乎沒有可用的回覆」。

我直接幫你把這份 2026/12/24–12/27 台中太平 ➔ 台東 Model Y 四天三夜全車宿行程與美食推薦，寫成一個完整的單一 HTML 網頁檔案！

使用方式：
點擊下方程式碼區塊右上角的 複製。

在電腦上開一個純文字檔，貼上後將檔名儲存為 index.html（編碼選 UTF-8）。

直接將這個 index.html 上傳到你的 GitHub Repository 並開啟 GitHub Pages，就能在手機上當成專屬的互動式旅遊手冊（支援每日行程分頁切換、餐點時段篩選、行前檢查清單勾選進度自動儲存，以及一鍵開啟 Google Maps 導航）。

HTML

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
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東真善居民宿">📍 真善居民宿</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">17:30 - 21:30</span>
        <h3>聖誕夜晚餐 ＆ 市區三大聖誕燈區巡禮</h3>
        <p>晚餐可選 Montes 蒙帝斯（需訂位）、回家食間（500盤台菜，需訂位）或逛微光集吃市集小吃；餐後串連<strong>鐵花村慢市集 ➔ 臺東縣政府廣場（「蘋平安安」聖誕樹）➔ 台東客家學堂 ➔ 臺東縣議會（「星願飛羊」聖誕燈會）</strong>。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鐵花村音樂聚落">📍 鐵花村/微光集</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東縣政府">📍 縣府聖誕樹</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東縣議會">📍 縣議會燈會</a>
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
        <p>開 10 分鐘至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%。泊點可選停回<strong>知本忠義堂廣場</strong>（隔早方便再泡晨湯）或開往台 11 線<strong>加路蘭遊憩區</strong>（聽海浪聲＋水廁乾淨有衛生紙）。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東縣太麻里外環路190號">⚡ 太麻里全聯超充</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=加路蘭遊憩區">📍 加路蘭遊憩區</a>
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
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=明奎早餐店+台東">📍 明奎早餐店</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=早點大王+台東">📍 早點大王</a>
        </div>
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
    </div>
  </div>

  <!-- SECTION 2: FOOD LIST -->
  <div id="food" class="section">
    <div class="day-pills">
      <button class="pill active" onclick="filterFood('all', this)">全部餐期</button>
      <button class="pill" onclick="filterFood('supper', this)">🌙 宵夜 (12/24-25)</button>
      <button class="pill" onclick="filterFood('breakfast', this)">☀️ 早餐/咖啡</button>
      <button class="pill" onclick="filterFood('lunch', this)">🌤️ 午餐小吃</button>
      <button class="pill" onclick="filterFood('dinner', this)">✨ 晚餐大餐</button>
    </div>

    <div class="food-grid" id="foodGrid">
      <!-- Supper -->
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

      <!-- Breakfast & Coffee -->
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

      <!-- Lunch -->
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

      <!-- Dinner -->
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
  function switchTab(tabId, btn) {
    document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
    document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btn.classList.add('active');
  }

  function filterDay(dayId, btn) {
    document.querySelectorAll('.day-content').forEach(d => d.style.display = 'none');
    document.querySelectorAll('#itinerary .pill').forEach(p => p.classList.remove('active'));
    document.getElementById(dayId).style.display = 'block';
    btn.classList.add('active');
  }

  function filterFood(cat, btn) {
    document.querySelectorAll('#food .pill').forEach(p => p.classList.remove('active'));
    btn.classList.add('active');
    document.querySelectorAll('.food-card').forEach(card => {
      card.style.display = (cat === 'all' || card.dataset.cat === cat) ? 'flex' : 'none';
    });
  }

  const items = [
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

  const container = document.getElementById('checklistContainer');
  const saved = JSON.parse(localStorage.getItem('taitung_camp_checks') || '{}');

  items.forEach((text, idx) => {
    const label = document.createElement('label');
    label.className = 'check-item' + (saved[idx] ? ' done' : '');
    const cb = document.createElement('input');
    cb.type = 'checkbox';
    cb.checked = !!saved[idx];
    cb.onchange = () => {
      saved[idx] = cb.checked;
      localStorage.setItem('taitung_camp_checks', JSON.stringify(saved));
      label.classList.toggle('done', cb.checked);
    };
    const span = document.createElement('span');
    span.textContent = text;
    label.appendChild(cb);
    label.appendChild(span);
    container.appendChild(label);
  });
</script>

</body>
</html>
如果還想在這個網頁裡加入「倒數計時器」、「自訂備註欄」或是調整配色風格，隨時跟我說！


分業沒動作

了解，你的問題是「點擊網頁上的分頁標籤（📅 每日行程、🍽️ 美食總表等）沒有反應」。

會出現這個情況，最常見有兩個原因：

複製程式碼時漏掉最後面的 <script> 區塊（或檔案結尾沒複製完整）。

直接用手機的「檔案 / LINE / 預覽器」點開 .html 檔（手機內建的檔案預覽器為了安全性，預設會封鎖 JavaScript 執行；必須上傳到 GitHub Pages 或用瀏覽器開啟才會動）。

為了確保萬無一失，我幫你重新整理一份把 JavaScript 綁定寫得更穩定的完整程式碼（也加上 type="button" 避免手機瀏覽器誤判）。請從頭到尾完整複製並覆蓋原本的 index.html：

HTML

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
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東真善居民宿">📍 真善居民宿</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
        </div>
      </div>
      <div class="timeline-item">
        <span class="time-tag">17:30 - 21:30</span>
        <h3>聖誕夜晚餐 ＆ 市區三大聖誕燈區巡禮</h3>
        <p>晚餐可選 Montes 蒙帝斯（需訂位）、回家食間（500盤台菜，需訂位）或逛微光集吃市集小吃；餐後串連<strong>鐵花村慢市集 ➔ 臺東縣政府廣場（「蘋平安安」聖誕樹）➔ 台東客家學堂 ➔ 臺東縣議會（「星願飛羊」聖誕燈會）</strong>。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鐵花村音樂聚落">📍 鐵花村/微光集</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東縣政府">📍 縣府聖誕樹</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東縣議會">📍 縣議會燈會</a>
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
        <p>開 10 分鐘至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%。泊點可選停回<strong>知本忠義堂廣場</strong>（隔早方便再泡晨湯）或開往台 11 線<strong>加路蘭遊憩區</strong>（聽海浪聲＋水廁乾淨有衛生紙）。</p>
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東縣太麻里外環路190號">⚡ 太麻里全聯超充</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=加路蘭遊憩區">📍 加路蘭遊憩區</a>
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
        <div class="nav-links">
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=明奎早餐店+台東">📍 明奎早餐店</a>
          <a class="map-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=早點大王+台東">📍 早點大王</a>
        </div>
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
    </div>
  </div>

  <!-- SECTION 2: FOOD LIST -->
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

    // 美食篩選
    document.querySelectorAll('.food-pill').forEach(function (btn) {
      btn.addEventListener('click', function () {
        var cat = this.getAttribute('data-cat');
        document.querySelectorAll('.food-pill').forEach(function (p) {
          p.classList.remove('active');
        });
        this.classList.add('active');
        document.querySelectorAll('.food-card').forEach(function (card) {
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
測試驗證方式：
貼上存檔時，請確認檔案最末尾有包含 </html>（確保沒有被截斷）。

在電腦上直接雙擊 index.html 用 Chrome 瀏覽器打開，點選「🍽️ 美食總表」或「⚡ 補電與澡點」，畫面應該會立刻切換；若在手機上測，請上傳到 GitHub Pages 後用 Safari 或 Chrome 開啟網址即可正常切換。


幫我先是選日期下一階 也要看到美食推薦

已將程式碼調整為：點選「📅 每日行程」並切換任一日期（12/24～12/27）後，畫面下方會直接連同顯示該日的「🍽️ 美食推薦清單」（不再需要跳到別的分頁尋找），同時保留頂部獨立的「美食總表」方便一次瀏覽全覽。

此外，已更新 2026 年台東聖誕最新活動資訊（包含 12/19 起太麻里「星河月映」5 米巨型月球與金崙 150 米星河大道燈區），可順路排入行程。請完整複製下方程式碼並覆蓋 index.html：

HTML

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

背景幫我改成有聖誕樹夜景飄雪的圖

已為你加上聖誕樹夜景與動態飄雪背景！

這次更新的視覺效果：
浪漫聖誕夜空漸層與繁星閃爍：將原本單調的深藍色背景升級為深邃的夜空漸層，並加上會自然閃爍的星星點綴。

動態飄雪粒子特效（HTML5 Canvas）：全螢幕覆蓋輕柔緩緩落下的雪花，並設有 pointer-events: none 穿透屬性，完全不會擋住你點擊分頁按鈕、導航連結或勾選清單。

發光聖誕樹夜景剪影：在畫面底部兩側與中央配置了帶暖黃色燈串與樹頂星星的聖誕樹夜景剪影（固定在背景層），滑動行程時會有立體景深感。

半透明毛玻璃卡片（Glassmorphism）：將行程卡片與分頁列微調為半透明深色毛玻璃質感，既能隱約透出後方的雪花與聖誕樹燈光，又能保持文字清晰好閱讀。

請完整複製下方程式碼並覆蓋 index.html：

HTML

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

  <!-- SECTION 2: FOOD LIST -->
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
    // 1. 飄雪動畫初始化
    var canvas = document.getElementById('snowCanvas');
    var ctx = canvas.getContext('2d');
    var flakes = [];
    var w = 0, h = 0;

    function resizeSnow() {
      w = canvas.width = window.innerWidth;
      h = canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resizeSnow);
    resizeSnow();

    var flakeCount = Math.min(75, Math.floor(w / 12));
    for (var i = 0; i < flakeCount; i++) {
      flakes.push({
        x: Math.random() * w,
        y: Math.random() * h,
        r: Math.random() * 2.6 + 1.1,
        speedY: Math.random() * 0.9 + 0.45,
        speedX: Math.random() * 0.6 - 0.3,
        opacity: Math.random() * 0.6 + 0.3
      });
    }

    function drawSnow() {
      ctx.clearRect(0, 0, w, h);
      for (var i = 0; i < flakes.length; i++) {
        var f = flakes[i];
        ctx.beginPath();
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
        ctx.fillStyle = 'rgba(255, 255, 255, ' + f.opacity + ')';
        ctx.fill();

        f.y += f.speedY;
        f.x += f.speedX + Math.sin(f.y * 0.015) * 0.25;

        if (f.y > h) {
          f.y = -5;
          f.x = Math.random() * w;
        }
        if (f.x > w) f.x = 0;
        if (f.x < 0) f.x = w;
      }
      requestAnimationFrame(drawSnow);
    }
    drawSnow();

    // 2. 主分頁切換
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

    // 3. 每日行程子分頁切換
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

    // 4. 美食總表篩選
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

    // 5. 行前清單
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

依造你對我的了解 幫我在整理一下更美更真實 達到一份精緻的私人旅行電子手冊的質感。

這份專屬手冊已根據你的駕駛習慣與旅行細節全面升級，採用「精品旅行雜誌 × 深夜聖誕暖光」的視覺語彙，打造出具備高質感閱讀體驗的私人數位旅遊手冊。

這次為你客製化的升級細節：
雜誌級排版與暖金夜景美學：使用 Noto Serif TC（思源宋體） 搭配無襯線內文，以深邃午夜藍（Midnight Navy）、香檳金（Champagne Gold）與聖誕酒紅為主色調，搭配動態飄雪與聖誕樹夜景，質感如同高級旅宿的迎賓手冊。

即時旅遊倒數計時器：頂部內建距離 2026/12/24 18:30 出發 的即時倒數天數與時分秒，打開網頁就能感受到出發前的期待感。

Model Y 專屬車宿與能源儀表板：

整合你常使用的 EVOASIS、Tesla Supercharger 與 全國特急電 離峰電價策略，標註目標電量（SoC %）與 CCS2 免轉接頭提醒。

內建「露營模式 22°C / 關閉哨兵模式 / 結露通風微縫」的標準車宿設定提示。

互動式隨手筆記與記帳備忘錄：在「行前與隨手記」分頁中，除了可自動儲存勾選進度的行李清單，還新增了「旅途隨手筆記本」（可隨時記下訂位編號、臨時想吃的店或花費，資料自動保存在手機瀏覽器中）。

每日行程與美食無縫整合：切換日期分頁時，下方直接連動該日的精選餐飲推薦（標註「僅收現金」、「附免費停車場」、「需提前訂位」等實用標籤），並提供一鍵開啟 Google Maps 導航。

請完整複製下方程式碼，儲存為 index.html（UTF-8 編碼）後上傳至 GitHub Pages 即可使用：

HTML

<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>2026 聖誕・台東山海慢活｜Model Y 四天三夜私人旅行手冊</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #060b14;
      --bg-mid: #0d172a;
      --card-bg: rgba(17, 26, 46, 0.76);
      --card-border: rgba(212, 175, 55, 0.22);
      --card-border-subtle: rgba(148, 163, 184, 0.18);
      --text-primary: #f8fafc;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --gold: #e6c27a;
      --gold-bright: #fde047;
      --xmas-red: #be123c;
      --xmas-rose: #fda4af;
      --ice-blue: #7dd3fc;
      --emerald: #34d399;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at 50% 0%, #172554 0%, #090f1d 55%, #04070d 100%);
      background-attachment: fixed;
      color: var(--text-primary);
      line-height: 1.68;
      padding-bottom: 130px;
      min-height: 100vh;
      overflow-x: hidden;
      position: relative;
      -webkit-font-smoothing: antialiased;
    }

    /* 背景夜景與聖誕樹剪影層 */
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
        radial-gradient(1.5px 1.5px at 12% 10%, rgba(255,255,255,0.9), transparent),
        radial-gradient(2px 2px at 28% 6%, rgba(253,224,71,0.85), transparent),
        radial-gradient(1.2px 1.2px at 45% 15%, rgba(255,255,255,0.8), transparent),
        radial-gradient(2px 2px at 67% 9%, rgba(186,230,253,0.9), transparent),
        radial-gradient(1.5px 1.5px at 84% 18%, rgba(255,255,255,0.85), transparent),
        radial-gradient(1.2px 1.2px at 18% 26%, rgba(253,224,71,0.7), transparent),
        radial-gradient(1.5px 1.5px at 74% 28%, rgba(255,255,255,0.75), transparent),
        radial-gradient(1px 1px at 91% 34%, rgba(255,255,255,0.7), transparent);
      animation: starTwinkle 5s ease-in-out infinite alternate;
    }

    @keyframes starTwinkle {
      0% { opacity: 0.45; }
      100% { opacity: 0.95; }
    }

    .moon {
      position: absolute;
      top: 32px;
      right: 8%;
      width: 48px;
      height: 48px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 35%, #fefce8 10%, #fde047 55%, rgba(253, 224, 71, 0) 100%);
      box-shadow: 0 0 40px rgba(253, 224, 71, 0.35);
      opacity: 0.85;
    }

    .xmas-horizon-svg {
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      min-width: 820px;
      max-width: 1500px;
      height: auto;
      opacity: 0.92;
    }

    .bulb {
      animation: bulbPulse 2.4s ease-in-out infinite alternate;
    }
    .bulb.b2 { animation-delay: 0.8s; }
    .bulb.b3 { animation-delay: 1.6s; }

    @keyframes bulbPulse {
      0% { opacity: 0.35; }
      100% { opacity: 1; }
    }

    #snowCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 25;
      pointer-events: none;
    }

    /* 雜誌封面式頁首 */
    header, .main-container {
      position: relative;
      z-index: 5;
    }

    header {
      padding: 36px 20px 26px;
      text-align: center;
      background: linear-gradient(180deg, rgba(6, 11, 20, 0.82) 0%, rgba(6, 11, 20, 0.25) 100%);
      border-bottom: 1px solid var(--card-border);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
    }

    .edition-tag {
      display: inline-block;
      font-size: 0.72rem;
      letter-spacing: 2.5px;
      text-transform: uppercase;
      color: var(--gold);
      border: 1px solid rgba(230, 194, 122, 0.45);
      padding: 3px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
      background: rgba(230, 194, 122, 0.08);
    }

    header h1 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.6rem;
      font-weight: 700;
      letter-spacing: 1px;
      color: #fff;
      margin-bottom: 6px;
      text-shadow: 0 2px 14px rgba(0, 0, 0, 0.75);
    }

    .subtitle {
      color: var(--text-secondary);
      font-size: 0.88rem;
      letter-spacing: 0.5px;
    }

    /* 倒數計時器條 */
    .countdown-bar {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      margin-top: 14px;
      padding: 6px 16px;
      border-radius: 999px;
      background: rgba(15, 23, 42, 0.75);
      border: 1px solid rgba(230, 194, 122, 0.3);
      font-size: 0.8rem;
      color: var(--gold);
    }

    .countdown-bar strong {
      font-variant-numeric: tabular-nums;
      color: #fff;
      font-weight: 600;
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
      padding: 4px 11px;
      border-radius: 6px;
      background: rgba(30, 41, 59, 0.7);
      border: 1px solid var(--card-border-subtle);
      color: var(--text-secondary);
    }

    .meta-pill.highlight-pill {
      border-color: rgba(244, 63, 94, 0.45);
      color: var(--xmas-rose);
      background: rgba(190, 18, 60, 0.18);
    }

    /* 主容器 */
    .main-container {
      max-width: 840px;
      margin: 0 auto;
      padding: 16px;
    }

    /* 置頂導覽分頁 */
    .nav-dock {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      position: sticky;
      top: 8px;
      z-index: 20;
      background: rgba(10, 16, 30, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      padding: 6px;
      border-radius: 14px;
      border: 1px solid var(--card-border);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);
      margin-bottom: 20px;
    }

    .nav-btn {
      background: transparent;
      border: none;
      color: var(--text-muted);
      padding: 10px 4px;
      border-radius: 10px;
      font-size: 0.86rem;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.22s ease;
      -webkit-tap-highlight-color: transparent;
    }

    .nav-btn.active {
      background: linear-gradient(135deg, #e6c27a 0%, #c59b48 100%);
      color: #090d16;
      font-weight: 700;
      box-shadow: 0 2px 10px rgba(230, 194, 122, 0.35);
    }

    .view-section { display: none; }
    .view-section.active {
      display: block;
      animation: pageReveal 0.3s cubic-bezier(0.16, 1, 0.3, 1);
    }

    @keyframes pageReveal {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* 日期與餐期膠囊選單 */
    .pill-scroller {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 8px;
      margin-bottom: 16px;
      scrollbar-width: none;
    }
    .pill-scroller::-webkit-scrollbar { display: none; }

    .sub-pill {
      background: rgba(17, 26, 46, 0.8);
      color: var(--text-secondary);
      border: 1px solid var(--card-border-subtle);
      padding: 8px 15px;
      border-radius: 999px;
      font-size: 0.84rem;
      white-space: nowrap;
      cursor: pointer;
      transition: all 0.2s;
      -webkit-tap-highlight-color: transparent;
    }

    .sub-pill.active {
      background: linear-gradient(135deg, #be123c 0%, #9f1239 100%);
      border-color: rgba(253, 164, 175, 0.5);
      color: #fff;
      font-weight: 600;
      box-shadow: 0 4px 12px rgba(190, 18, 60, 0.4);
    }

    /* 章節標題 */
    .chapter-header {
      margin-bottom: 16px;
      padding: 14px 16px;
      border-radius: 12px;
      background: linear-gradient(90deg, rgba(230, 194, 122, 0.14) 0%, rgba(17, 26, 46, 0.4) 100%);
      border-left: 3px solid var(--gold);
    }

    .chapter-header h2 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.18rem;
      color: var(--gold);
      margin-bottom: 2px;
    }

    .chapter-header p {
      font-size: 0.82rem;
      color: var(--text-secondary);
    }

    .section-divider-title {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.08rem;
      color: var(--ice-blue);
      margin: 26px 0 14px;
      padding-left: 12px;
      border-left: 3px solid var(--ice-blue);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    /* 時間軸卡片 */
    .timeline {
      position: relative;
      padding-left: 16px;
      border-left: 1px solid rgba(230, 194, 122, 0.28);
      margin-left: 6px;
    }

    .stop-card {
      position: relative;
      background: var(--card-bg);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid var(--card-border-subtle);
      border-radius: 14px;
      padding: 16px 18px;
      margin-bottom: 14px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.32);
    }

    .stop-card::before {
      content: "";
      position: absolute;
      left: -21px;
      top: 22px;
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: var(--gold);
      box-shadow: 0 0 8px var(--gold);
    }

    .stop-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
      gap: 8px;
    }

    .time-badge {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--gold);
      background: rgba(230, 194, 122, 0.14);
      padding: 2px 9px;
      border-radius: 6px;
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
      margin-bottom: 6px;
    }

    .stop-card p, .stop-card ul {
      font-size: 0.9rem;
      color: var(--text-secondary);
    }

    .stop-card ul {
      padding-left: 18px;
      margin-top: 6px;
    }

    .stop-card li { margin-bottom: 4px; }

    .ev-tip {
      margin-top: 10px;
      padding: 8px 12px;
      border-radius: 8px;
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.25);
      font-size: 0.83rem;
      color: #bae6fd;
    }

    .action-row {
      margin-top: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .nav-link-btn {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      padding: 5px 12px;
      border-radius: 8px;
      font-size: 0.8rem;
      font-weight: 500;
      text-decoration: none;
      color: #6ee7b7;
      background: rgba(16, 185, 129, 0.14);
      border: 1px solid rgba(52, 211, 153, 0.35);
      transition: background 0.2s;
    }

    .nav-link-btn:active {
      background: rgba(16, 185, 129, 0.28);
    }

    /* 美食卡片網格 */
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
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid var(--card-border-subtle);
      border-radius: 14px;
      padding: 15px 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.28);
    }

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
      padding: 2px 8px;
      border-radius: 6px;
      background: rgba(230, 194, 122, 0.15);
      color: var(--gold);
      white-space: nowrap;
    }

    .food-desc {
      font-size: 0.85rem;
      color: var(--text-secondary);
      margin-bottom: 10px;
    }

    .food-note {
      font-size: 0.78rem;
      color: var(--xmas-rose);
      margin-bottom: 10px;
      font-weight: 500;
    }

    /* 補電與澡點總覽卡片 */
    .panel-card {
      background: var(--card-bg);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border: 1px solid var(--card-border);
      border-radius: 14px;
      padding: 18px;
      margin-bottom: 16px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.32);
    }

    .panel-card h3 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.08rem;
      color: var(--gold);
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--card-border-subtle);
    }

    .night-block {
      padding: 12px 0;
      border-bottom: 1px solid var(--card-border-subtle);
      font-size: 0.9rem;
    }
    .night-block:last-child { border-bottom: none; padding-bottom: 0; }
    .night-block:first-of-type { padding-top: 2px; }

    .night-title {
      font-weight: 700;
      color: #fff;
      margin-bottom: 4px;
      display: flex;
      justify-content: space-between;
    }

    .soc-pill {
      font-size: 0.74rem;
      color: var(--emerald);
      background: rgba(16, 185, 129, 0.14);
      padding: 1px 8px;
      border-radius: 999px;
    }

    /* 清單與隨手筆記 */
    .check-row {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      background: var(--card-bg);
      backdrop-filter: blur(8px);
      border: 1px solid var(--card-border-subtle);
      padding: 13px 15px;
      border-radius: 12px;
      margin-bottom: 9px;
      cursor: pointer;
      transition: border-color 0.2s;
    }

    .check-row input {
      margin-top: 4px;
      width: 18px;
      height: 18px;
      accent-color: var(--gold);
      flex-shrink: 0;
    }

    .check-row.checked {
      opacity: 0.6;
    }

    .check-row.checked span {
      text-decoration: line-through;
      color: var(--text-muted);
    }

    .memo-box {
      width: 100%;
      min-height: 120px;
      background: rgba(9, 14, 26, 0.85);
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
  </style>
</head>
<body>

  <!-- 聖誕夜空與聖誕樹剪影背景 -->
  <div class="scenery-layer" aria-hidden="true">
    <div class="starfield"></div>
    <div class="moon"></div>
    <svg class="xmas-horizon-svg" viewBox="0 0 1200 320" preserveAspectRatio="xMidYMax slice">
      <defs>
        <radialGradient id="topStarAura" cx="50%" cy="50%" r="50%">
          <stop offset="0%" stop-color="#fef9c3" stop-opacity="1"/>
          <stop offset="45%" stop-color="#f59e0b" stop-opacity="0.45"/>
          <stop offset="100%" stop-color="#f59e0b" stop-opacity="0"/>
        </radialGradient>
        <linearGradient id="hillGrad" x1="0%" y1="0%" x2="0%" y2="100%">
          <stop offset="0%" stop-color="#131f38"/>
          <stop offset="100%" stop-color="#050811"/>
        </linearGradient>
      </defs>

      <!-- 遠山與雪坡剪影 -->
      <path d="M0,255 Q280,215 580,248 T1200,238 L1200,320 L0,320 Z" fill="#0b1324" opacity="0.9"/>
      <path d="M0,280 Q420,258 840,278 T1200,270 L1200,320 L0,320 Z" fill="url(#hillGrad)"/>

      <!-- 遠景針葉樹 -->
      <polygon points="270,195 242,258 298,258" fill="#0b2027"/>
      <polygon points="270,170 248,220 292,220" fill="#0e2830"/>
      <polygon points="955,190 924,258 986,258" fill="#0b2027"/>
      <polygon points="955,162 930,218 980,218" fill="#0e2830"/>

      <!-- 左側聖誕樹 -->
      <g transform="translate(125, 58)">
        <circle cx="0" cy="0" r="26" fill="url(#topStarAura)"/>
        <polygon points="0,-10 3,-3 11,-3 5,2 7,10 0,5 -7,10 -5,2 -11,-3 -3,-3" fill="#fef08a"/>
        <polygon points="0,8 -38,76 38,76" fill="#0d383a"/>
        <polygon points="0,48 -52,136 52,136" fill="#092c2e"/>
        <polygon points="0,95 -68,206 68,206" fill="#072224"/>
        <circle class="bulb" cx="-12" cy="52" r="2.8" fill="#fde047"/>
        <circle class="bulb b2" cx="15" cy="64" r="2.8" fill="#fda4af"/>
        <circle class="bulb b3" cx="-22" cy="105" r="3.2" fill="#7dd3fc"/>
        <circle class="bulb" cx="8" cy="116" r="3.2" fill="#fde047"/>
        <circle class="bulb b2" cx="28" cy="124" r="2.8" fill="#fda4af"/>
        <circle class="bulb b3" cx="-34" cy="166" r="3.2" fill="#fde047"/>
        <circle class="bulb" cx="-4" cy="178" r="3.2" fill="#fda4af"/>
        <circle class="bulb b2" cx="32" cy="186" r="3.2" fill="#7dd3fc"/>
      </g>

      <!-- 右側聖誕樹 -->
      <g transform="translate(1075, 48)">
        <circle cx="0" cy="0" r="28" fill="url(#topStarAura)"/>
        <polygon points="0,-11 3,-3 12,-3 5,2 7,11 0,6 -7,11 -5,2 -12,-3 -3,-3" fill="#fef08a"/>
        <polygon points="0,10 -42,82 42,82" fill="#0d383a"/>
        <polygon points="0,52 -58,148 58,148" fill="#092c2e"/>
        <polygon points="0,105 -76,220 76,220" fill="#072224"/>
        <circle class="bulb b2" cx="14" cy="55" r="2.8" fill="#fde047"/>
        <circle class="bulb" cx="-16" cy="68" r="2.8" fill="#7dd3fc"/>
        <circle class="bulb b3" cx="24" cy="112" r="3.2" fill="#fda4af"/>
        <circle class="bulb b2" cx="-10" cy="124" r="3.2" fill="#fde047"/>
        <circle class="bulb" cx="-32" cy="136" r="2.8" fill="#fda4af"/>
        <circle class="bulb b3" cx="38" cy="178" r="3.2" fill="#fde047"/>
        <circle class="bulb b2" cx="4" cy="190" r="3.2" fill="#7dd3fc"/>
        <circle class="bulb" cx="-36" cy="198" r="3.2" fill="#fda4af"/>
      </g>
    </svg>
  </div>

  <!-- 飄雪粒子層 -->
  <canvas id="snowCanvas" aria-hidden="true"></canvas>

  <!-- 封面頁首 -->
  <header>
    <div class="edition-tag">PRIVATE TRAVEL GUIDE · WINTER 2026</div>
    <h1>台東聖誕溫泉慢活・山海車宿手冊</h1>
    <p class="subtitle">2026.12.24 (Thu) 18:30 台中太平啟程 ➔ 12.27 (Sun) 滿電歸途</p>
    
    <div class="countdown-bar" id="countdownDisplay">
      <span>⏳ 距離太平出發：</span><strong id="cdText">計算中...</strong>
    </div>

    <div class="meta-pills">
      <span class="meta-pill">⚡ Tesla Model Y Long Range</span>
      <span class="meta-pill highlight-pill">🎄 聖誕雙人自駕</span>
      <span class="meta-pill">🏕️ 三晚免費海景泊點</span>
    </div>
  </header>

  <main class="main-container">
    <!-- 主導覽列 -->
    <nav class="nav-dock" aria-label="手冊章節導覽">
      <button type="button" class="nav-btn active" data-target="sec-itinerary">每日行程</button>
      <button type="button" class="nav-btn" data-target="sec-food">美食地圖</button>
      <button type="button" class="nav-btn" data-target="sec-ev">補電與泊點</button>
      <button type="button" class="nav-btn" data-target="sec-notes">清單與筆記</button>
    </nav>

    <!-- ================= CHAPTER 1: 每日行程 ================= -->
    <section id="sec-itinerary" class="view-section active">
      <div class="pill-scroller">
        <button type="button" class="sub-pill day-btn active" data-day="day-0">12/24 (四) 夜衝南州</button>
        <button type="button" class="sub-pill day-btn" data-day="day-1">12/25 (五) 聖誕燈夜</button>
        <button type="button" class="sub-pill day-btn" data-day="day-2">12/26 (六) 海景知本</button>
        <button type="button" class="sub-pill day-btn" data-day="day-3">12/27 (日) 日出歸途</button>
      </div>

      <!-- DAY 0 -->
      <div id="day-0" class="day-pane">
        <div class="chapter-header">
          <h2>Day 0｜12/24 (四) 平安夜南下・潮州宵夜與離峰快充</h2>
          <p>下班後從容出發，避開週五塞車潮，抵達屏東邊充電邊享用熱騰騰宵夜。</p>
        </div>

        <div class="timeline">
          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">18:30</span><span class="spot-type">起點 · 台中太平</span></div>
            <h3>台中太平在家洗好澡・滿電啟程</h3>
            <p>出發前在家梳洗完畢，電量充至 90%～100%。由台 74 線快速道路接國道 3 號一路往南（純車程約 2.5 小時）。</p>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">20:40 – 20:55</span><span class="spot-type">美食外帶 · 屏東潮州</span></div>
            <h3>潮州交流道順路外帶宵夜</h3>
            <p>下國道 3 號潮州交流道進市區外帶熱食（車程約 5～8 分鐘）。潮州宵夜老店皆僅收現金，記得先備好百元鈔。</p>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">21:05 – 21:30</span><span class="spot-type">離峰補電 · 屏東南州</span></div>
            <h3>全國特急電（南州站）離峰補電＋車上宵夜</h3>
            <p>享受平日離峰每度 <strong>NT$5.9</strong> 超值電價，在車上吹暖氣配剛買的宵夜。旁邊 7-11 約 23:00 打烊，可順便採買飲用水與明早點心。</p>
            <div class="ev-tip">⚡ <strong>充電策略：</strong>務必等 21:00 整點後再插槍，CCS2 免轉接頭補電至 85%～90%。</div>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=屏東縣南州鄉勝利路38-6號">⚡ 導航南州快充站</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">21:50</span><span class="spot-type">Night 1 · 免費車宿</span></div>
            <h3>進場屏東車宿泊點</h3>
            <ul>
              <li><strong>首選（安靜清幽）：</strong>枋寮漁港停車場（免費停車＋公廁）。</li>
              <li><strong>次選（離南迴更近）：</strong>枋山品味軒休息站（停靠海側車位，有 24H 全家與無障礙廁所）。</li>
            </ul>
            <div class="ev-tip">🏕️ <strong>車宿設定：</strong>開啟「露營模式」恆溫 22°C、關閉哨兵模式，車窗開極小縫隙防結露。</div>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=枋寮漁港停車場">📍 枋寮漁港停車場</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=枋山品味軒休息站">📍 品味軒休息站</a>
            </div>
          </div>
        </div>

        <h3 class="section-divider-title">🍽️ 12/24 (四) 潮州宵夜推薦清單</h3>
        <div class="food-grid">
          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">午夜快車宵夜店（潮州分店）</span><span class="food-badge">宵夜首選</span></div>
              <p class="food-desc">麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項齊全且附近好臨停。</p>
              <p class="food-note">⏰ 營業至 02:00 ｜ 💵 僅收現金</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=午夜快車宵夜店+潮州">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">潮州宵夜</span><span class="food-badge">在地老字號</span></div>
              <p class="food-desc">現烤流沙花生奶酥厚片、起司牛奶炒泡麵，帶到南州站邊充電邊吃超療癒。</p>
              <p class="food-note">⏰ 營業至 01:00 ｜ 💵 僅收現金</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州宵夜">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">潮州少年雞宵夜（總店）</span><span class="food-badge">酥脆蛋餅</span></div>
              <p class="food-desc">手工椰香蛋餅、薯餅蛋餅、唐揚雞與手打奶酥厚片，可搭配無糖豆漿解膩。</p>
              <p class="food-note">⏰ 週四營業至 01:00 ｜ 💵 僅收現金</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州少年雞宵夜">📍 開啟 Google Maps</a>
          </div>
        </div>
      </div>

      <!-- DAY 1 -->
      <div id="day-1" class="day-pane" style="display:none;">
        <div class="chapter-header">
          <h2>Day 1｜12/25 (五) 聖誕節・白天南迴看海與市區燈會夜</h2>
          <p>晨光中走南迴公路迎接太平洋，傍晚梳洗後漫步鐵花村與縣府聖誕燈海。</p>
        </div>

        <div class="timeline">
          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">07:30</span><span class="spot-type">景觀公路 · 南迴線</span></div>
            <h3>起床梳洗・走白天南迴進入台東</h3>
            <p>精神飽滿走台 9 線跨越南迴，中繼停靠「大武之心南迴驛」喝杯星巴克、上二樓觀景台看海；經過太麻里可順看「星河月映」5 米巨型月球裝置。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=大武之心南迴驛">📍 大武之心南迴驛</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=太麻里鄉公所">📍 太麻里月球燈區</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">09:30 – 11:30</span><span class="spot-type">看海咖啡 · 太麻里</span></div>
            <h3>華源海灣 ＆ 海癒小村咖啡店</h3>
            <p>欣賞漸層「華源藍」海景與蓄水池天空之鏡，接著步行至對面老宅喝一杯野薑花或土肉桂純露拿鐵。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=華源海灣">📍 華源海灣</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 海癒小村咖啡店</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">12:00 – 15:30</span><span class="spot-type">市區慢活 · 台東市</span></div>
            <h3>台東市區午餐 ＆ 午後咖啡館小憩</h3>
            <p>品嚐榕樹下米苔目（小滿雨生）或阿鋐炸雞，搭配叮哥茶飲（洛神寒天／紅烏龍鮮奶茶）；下午找間舒適咖啡廳吹冷氣補眠。</p>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">16:00 – 17:00</span><span class="spot-type">沐浴梳洗 · 2 選 1</span></div>
            <h3>傍晚洗澡整理（準備迎接聖誕夜）</h3>
            <ul>
              <li><strong>市區最省時：</strong>真善居民宿（純洗澡約 NT$100/人）。</li>
              <li><strong>順便泡溫泉：</strong>開 20 分鐘去知本「忠義堂」雙人湯屋（NT$200/40分，營業至 20:00）洗完回市區。</li>
            </ul>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東真善居民宿">📍 真善居民宿</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">17:30 – 21:30</span><span class="spot-type">聖誕夜主軸 · 台東市區</span></div>
            <h3>聖誕約會晚餐 ＆ 三大聖誕燈區巡禮</h3>
            <p>餐後沿著<strong>鐵花村慢市集 / 微光集 / 波浪屋 ➔ 臺東縣政府廣場聖誕樹 ➔ 臺東縣議會聖誕燈區</strong>散步拍照（週五晚間正氣路觀光夜市亦有營業）。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鐵花村音樂聚落">📍 鐵花村 / 微光集</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東縣政府">📍 臺東縣政府</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東觀光夜市">📍 正氣路夜市</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">22:00</span><span class="spot-type">Night 2 · 超充與車宿</span></div>
            <h3>娜路彎超充補電 ＆ 海濱公園車宿</h3>
            <p>先至「娜路彎大酒店 Tesla 超充」補電至 85% 以上；接著前往<strong>臺東海濱公園</strong>（停向陽樹前靠海側，避開公廁強光）或<strong>卑南利嘉林道入口</strong>（看市區夜景＋清潔廁所）開啟露營模式入睡。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東娜路彎大酒店">⚡ 娜路彎超充</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=臺東海濱公園">📍 臺東海濱公園</a>
            </div>
          </div>
        </div>

        <h3 class="section-divider-title">🍽️ 12/25 (五) 聖誕節精選餐飲推薦</h3>
        <div class="food-grid">
          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">海癒小村咖啡店</span><span class="food-badge">上午咖啡</span></div>
              <p class="food-desc">華源海灣對面老宅改建，必喝野薑花／土肉桂純露拿鐵配手作點心，海濱公園對面好停車。</p>
              <p class="food-note">📍 太麻里華源海灣對面</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">榕樹下米苔目 / 阿鋐炸雞</span><span class="food-badge">市區午餐</span></div>
              <p class="food-desc">柴魚香氣米苔目（小滿雨生）或現炸多汁台式炸雞，再配一杯叮哥洛神寒天或寶桑豆花。</p>
              <p class="food-note">📍 台東市區</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=榕樹下米苔目+台東">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">Montes 蒙帝斯異國餐廳</span><span class="food-badge">聖誕約會晚餐</span></div>
              <p class="food-desc">燈光有情調適合情侶約會，推德國豬腳、醬烤美式豬肋排、雙人分享餐與蒜苗五花燉飯。</p>
              <p class="food-note">⚠️ 聖誕節務必先透過 LINE (@momtes) 訂位</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Montes+蒙帝斯異國餐廳+台東">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">回家食間－台東拿手菜</span><span class="food-badge">500盤台菜</span></div>
              <p class="food-desc">獲選 2026 500 盤！招牌農村冬瓜燜五花肉、香煎黃魚，附設免費停車場對自駕超友善。</p>
              <p class="food-note">⚠️ 務必提前訂位 ｜ 🅿️ 附免費停車場</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=回家食間+台東">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">米達艾原味廚房 / 微光集</span><span class="food-badge">鐵花微醺夜</span></div>
              <p class="food-desc">波浪屋六號店馬告雞腿排風味餐＋調酒；或直接逛微光集與正氣路觀光夜市邊走邊吃。</p>
              <p class="food-note">⏰ 17:00 開張 ｜ 📍 鐵花新聚落</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=米達艾原味廚房">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">夜有食堂 / 長生塩人 台東</span><span class="food-badge">市區宵夜</span></div>
              <p class="food-desc">夜有食堂推青椒牛肉炒飯、魚子蛋炒飯（開到 00:00）；長生塩人主打暖胃鹽味拉麵。</p>
              <p class="food-note">⏰ 深夜營業 ｜ 📍 台東市區</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=夜有食堂+台東">📍 開啟 Google Maps</a>
          </div>
        </div>
      </div>

      <!-- DAY 2 -->
      <div id="day-2" class="day-pane" style="display:none;">
        <div class="chapter-header">
          <h2>Day 2｜12/26 (六) 台 11 線海景咖啡・知本溫泉暖湯夜</h2>
          <p>上午沿東海岸兜風看海，傍晚轉往知本泡美人湯、吃羊肉爐，享受冬日溫泉慢活。</p>
        </div>

        <div class="timeline">
          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">08:30 – 10:00</span><span class="spot-type">早安市區 · 台東市</span></div>
            <h3>看海起床 ＆ 市區質感早午餐</h3>
            <p>整理車內床鋪後前往市區吃「有時有慶」（千層酥皮蛋餅、雲朵豆漿紅茶）或「晧克早午餐」。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=有時有慶+台東">📍 有時有慶</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=晧克早午餐+台東">📍 晧克早午餐</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">10:30 – 14:30</span><span class="spot-type">東海岸線 · 都蘭/東河</span></div>
            <h3>台 11 線兜風 ＆ 海景第一排咖啡廳</h3>
            <p>沿途停加路蘭海岸拍照，接著到都蘭選間海景咖啡廳吹風：<strong>海玥咖啡廳</strong>（月亮鞦韆、大型免費停車場、可刷卡）或 <strong>藍色海灣 Bluebayou</strong>（直達沙灘階梯、僅收現金）。下午順逛都蘭新東糖廠或買東河包子。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳+都蘭">📍 海玥咖啡廳</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=藍色海灣+都蘭">📍 藍色海灣</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">16:30 – 18:30</span><span class="spot-type">溫泉療癒 · 卑南知本</span></div>
            <h3>知本溫泉雙人湯屋泡湯兼洗澡</h3>
            <ul>
              <li><strong>高 CP 值在地湯屋：</strong>知本忠義堂雙人湯屋（NT$200/40分，需自備盥洗用具與 10 元吹風機硬幣）。</li>
              <li><strong>度假設施完善：</strong>東遊季溫泉渡假村（雙人湯屋約 NT$350/50分 或戶外 SPA 養生池）。</li>
            </ul>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本忠義堂">📍 知本忠義堂</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=東遊季溫泉渡假村">📍 東遊季溫泉</a>
            </div>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">18:30 – 20:00</span><span class="spot-type">暖胃晚餐 · 知本溫泉區</span></div>
            <h3>知本溫泉區暖身晚餐</h3>
            <p>推薦「黑松羊肉爐」（僅收現金，建議 17:30 前到）、「岸站咖啡」（燉飯/披薩，僅收現金）或「猴區廚房」（脆皮烘烤雞，需訂位）。</p>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">20:30</span><span class="spot-type">Night 3 · 超充與車宿</span></div>
            <h3>太麻里超充補電 ＆ 海景/溫泉車宿</h3>
            <p>往南開 10 分鐘至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%（亦可順道看金崙車站 150 米星河燈大道）。</p>
            <ul>
              <li><strong>泊點 A（隔早再泡湯）：</strong>停回知本忠義堂廣場（免費停車）。</li>
              <li><strong>泊點 B（隔早看日出）：</strong>開往台 11 線加路蘭遊憩區（聽海浪聲＋水廁乾淨有衛生紙）。</li>
            </ul>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=台東縣太麻里外環路190號">⚡ 太麻里全聯超充</a>
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=加路蘭遊憩區">📍 加路蘭遊憩區</a>
            </div>
          </div>
        </div>

        <h3 class="section-divider-title">🍽️ 12/26 (六) 海岸與知本美食推薦</h3>
        <div class="food-grid">
          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">有時有慶 / 晧克早午餐</span><span class="food-badge">市區早午餐</span></div>
              <p class="food-desc">有時有慶推千層酥皮蛋餅、菜脯蛋漢堡與雲朵豆漿紅茶；晧克早午餐主打舒肥牛排與脆皮漢堡。</p>
              <p class="food-note">📍 台東市區</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=有時有慶+台東">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">海玥咖啡廳 / 藍色海灣</span><span class="food-badge">都蘭海景</span></div>
              <p class="food-desc">海玥有 180 度海景＋月亮鞦韆、大型免費停車場、可刷卡；藍色海灣有直達沙灘階梯（僅收現金）。</p>
              <p class="food-note">📍 台 11 線都蘭段</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳+都蘭">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">東河包子 / 都蘭糖廠點心</span><span class="food-badge">東海岸點心</span></div>
              <p class="food-desc">台 11 線順路買顆剛出爐肉包、酸菜包，搭配都蘭新東糖廠文創園區散步挖寶。</p>
              <p class="food-note">📍 台 11 線東河 / 都蘭</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=東河包子">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">黑松羊肉爐</span><span class="food-badge">知本必吃</span></div>
              <p class="food-desc">知本排隊名店，兩人點小份藥膳羊肉爐配乾麵線、炒山蘇，冬夜泡完湯吃完全身暖呼呼。</p>
              <p class="food-note">⏰ 營業至 20:00 (建議 17:30 前到) ｜ 💵 僅收現金</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本黑松羊肉爐">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">岸站咖啡 / 猴區廚房</span><span class="food-badge">知本晚餐</span></div>
              <p class="food-desc">岸站咖啡推鮮蝦/松露燉飯與紅烏龍披薩（附停車場、僅收現金）；猴區廚房主打脆皮烘烤雞（需訂位）。</p>
              <p class="food-note">🅿️ 皆附設免費停車場 ｜ 📍 知本溫泉區</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=岸站咖啡+知本">📍 開啟 Google Maps</a>
          </div>
        </div>
      </div>

      <!-- DAY 3 -->
      <div id="day-3" class="day-pane" style="display:none;">
        <div class="chapter-header">
          <h2>Day 3｜12/27 (日) 太平洋日出・伴手禮採買與滿電歸途</h2>
          <p>在太平洋第一道曙光中醒來，採買台東名產後避開午後車潮順暢北返台中太平。</p>
        </div>

        <div class="timeline">
          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">07:30 – 10:00</span><span class="spot-type">晨光早餐 · 台東市區</span></div>
            <h3>太平洋日出 ＆ 在地排隊傳統早餐</h3>
            <p>若昨晚停加路蘭，拉開車簾即可欣賞太平洋日出；整理車內床鋪後回市區吃「明奎早餐店」（煉乳法式吐司）或「早點大王」（燒餅油條）。</p>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">10:30 – 12:30</span><span class="spot-type">名產採買 · 市區巡禮</span></div>
            <h3>伴手禮一次買齊 ＆ 輕鬆午餐</h3>
            <p>採買青澤琪瑪酥、陳記麻糬、楊記家傳地瓜酥、當季大目釋迦與鹿野紅烏龍茶，中午在市區或順路往南吃午餐。</p>
          </div>

          <div class="stop-card">
            <div class="stop-top"><span class="time-badge">13:00</span><span class="spot-type">返程北上 · 台中太平</span></div>
            <h3>走南迴接國道 3 號返抵太平</h3>
            <p>趁週日下午最大波北返車潮前上台 9 線走南迴；回程可順路停靠<strong>全國特急電（南州站）</strong>（週日全天同享 <strong>NT$5.9/度</strong> 離峰價）補電 15 分鐘兼休息上廁所，晚間輕鬆回到台中太平。</p>
            <div class="action-row">
              <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=屏東縣南州鄉勝利路38-6號">⚡ 回程順停南州快充</a>
            </div>
          </div>
        </div>

        <h3 class="section-divider-title">🍽️ 12/27 (日) 早餐與返程午餐推薦</h3>
        <div class="food-grid">
          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">明奎早餐店 / 早點大王</span><span class="food-badge">市區傳統早餐</span></div>
              <p class="food-desc">台東在地超人氣老店，明奎必點煉乳法式吐司；早點大王推薦現烤燒餅油條配豆漿。</p>
              <p class="food-note">📍 台東市區 ｜ 💵 僅收現金</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=明奎早餐店+台東">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">客來吃樂 / 林家臭豆腐</span><span class="food-badge">市區午餐</span></div>
              <p class="food-desc">客來吃樂推大腸蚵仔麵線配綠豆蒜「一鹹一甜」組合；正氣路林家臭豆腐外酥內嫩配泡菜。</p>
              <p class="food-note">📍 台東市區正氣路 / 新生路</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=客來吃樂+台東">📍 開啟 Google Maps</a>
          </div>

          <div class="food-card">
            <div>
              <div class="food-head"><span class="food-title">鼎倫牛肉麵（金崙車站旁）</span><span class="food-badge">南迴順路午餐</span></div>
              <p class="food-desc">若中午直接出發走南迴，可順停太麻里金崙吃碗紅燒牛肉麵配特製辣榨菜與滷味再北上。</p>
              <p class="food-note">⏰ 11:00–14:15 ｜ 📍 台東太麻里金崙</p>
            </div>
            <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鼎倫牛肉麵">📍 開啟 Google Maps</a>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= CHAPTER 2: 美食總表 ================= -->
    <section id="sec-food" class="view-section">
      <div class="chapter-header">
        <h2>美食地圖｜四天三夜精選餐飲索引</h2>
        <p>依餐期一鍵篩選，內含營業時間、停車資訊與現金支付提醒。</p>
      </div>

      <div class="pill-scroller">
        <button type="button" class="sub-pill food-filter-btn active" data-filter="all">全部精選 (16)</button>
        <button type="button" class="sub-pill food-filter-btn" data-filter="supper">🌙 深夜宵夜</button>
        <button type="button" class="sub-pill food-filter-btn" data-filter="breakfast">☀️ 早餐與咖啡</button>
        <button type="button" class="sub-pill food-filter-btn" data-filter="lunch">🌤️ 午餐小吃</button>
        <button type="button" class="sub-pill food-filter-btn" data-filter="dinner">✨ 晚餐大餐</button>
      </div>

      <div class="food-grid" id="allFoodGrid">
        <!-- Supper -->
        <div class="food-card" data-category="supper">
          <div>
            <div class="food-head"><span class="food-title">午夜快車宵夜店（潮州分店）</span><span class="food-badge">12/24 潮州</span></div>
            <p class="food-desc">麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項超齊全且附近好臨停。</p>
            <p class="food-note">⏰ 營業至 02:00 ｜ 💵 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=午夜快車宵夜店+潮州">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="supper">
          <div>
            <div class="food-head"><span class="food-title">潮州宵夜</span><span class="food-badge">12/24 潮州</span></div>
            <p class="food-desc">在地老字號，招牌現烤流沙花生奶酥厚片、起司牛奶炒泡麵，帶去南州邊充電邊吃超療癒。</p>
            <p class="food-note">⏰ 營業至 01:00 ｜ 💵 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州宵夜">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="supper">
          <div>
            <div class="food-head"><span class="food-title">潮州少年雞宵夜（總店）</span><span class="food-badge">12/24 潮州</span></div>
            <p class="food-desc">主打手工椰香蛋餅、薯餅蛋餅、唐揚雞與手打奶酥厚片，可搭無糖豆漿解膩。</p>
            <p class="food-note">⏰ 週四營業至 01:00 ｜ 💵 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=潮州少年雞宵夜">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="supper">
          <div>
            <div class="food-head"><span class="food-title">夜有食堂 / 長生塩人 台東</span><span class="food-badge">12/25 台東市</span></div>
            <p class="food-desc">夜有食堂推青椒牛肉炒飯、魚子蛋炒飯（開到 00:00）；長生塩人主打暖胃鹽味拉麵。</p>
            <p class="food-note">⏰ 深夜營業 ｜ 📍 台東市區</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=夜有食堂+台東">📍 開啟 Google Maps</a>
        </div>

        <!-- Breakfast & Coffee -->
        <div class="food-card" data-category="breakfast">
          <div>
            <div class="food-head"><span class="food-title">海癒小村咖啡店</span><span class="food-badge">12/25 太麻里</span></div>
            <p class="food-desc">華源海灣對面老宅改建，必喝在地野薑花／土肉桂純露拿鐵配手作點心，海濱公園對面好停車。</p>
            <p class="food-note">📍 太麻里華源海灣對面</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海癒小村咖啡店">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="breakfast">
          <div>
            <div class="food-head"><span class="food-title">有時有慶 / 晧克早午餐</span><span class="food-badge">12/26 台東市</span></div>
            <p class="food-desc">有時有慶推千層酥皮蛋餅、菜脯蛋漢堡與雲朵豆漿紅茶；晧克早午餐主打舒肥牛排與脆皮漢堡。</p>
            <p class="food-note">📍 台東市區</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=有時有慶+台東">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="breakfast">
          <div>
            <div class="food-head"><span class="food-title">海玥咖啡廳 / 藍色海灣</span><span class="food-badge">12/26 都蘭</span></div>
            <p class="food-desc">海玥有 180 度海景＋月亮鞦韆、大型免費停車場、可刷卡；藍色海灣有直達沙灘階梯（僅收現金）。</p>
            <p class="food-note">📍 台 11 線都蘭段</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=海玥咖啡廳+都蘭">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="breakfast">
          <div>
            <div class="food-head"><span class="food-title">明奎早餐店 / 早點大王</span><span class="food-badge">12/27 台東市</span></div>
            <p class="food-desc">台東在地超人氣老店，明奎必點煉乳法式吐司；早點大王推薦現烤燒餅油條配豆漿。</p>
            <p class="food-note">📍 台東市區 ｜ 💵 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=明奎早餐店+台東">📍 開啟 Google Maps</a>
        </div>

        <!-- Lunch -->
        <div class="food-card" data-category="lunch">
          <div>
            <div class="food-head"><span class="food-title">榕樹下米苔目 / 阿鋐炸雞</span><span class="food-badge">12/25 台東市</span></div>
            <p class="food-desc">市區經典在地小吃，柴魚香氣米苔目或現炸多汁台式炸雞，再配一杯叮哥洛神寒天。</p>
            <p class="food-note">📍 台東市區</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=榕樹下米苔目+台東">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="lunch">
          <div>
            <div class="food-head"><span class="food-title">東河包子 / 都蘭糖廠點心</span><span class="food-badge">12/26 東海岸</span></div>
            <p class="food-desc">台 11 線順路買顆剛出爐肉包、酸菜包，搭配都蘭新東糖廠文創園區散步挖寶。</p>
            <p class="food-note">📍 台 11 線東河 / 都蘭</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=東河包子">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="lunch">
          <div>
            <div class="food-head"><span class="food-title">客來吃樂 / 鼎倫牛肉麵</span><span class="food-badge">12/27 返程</span></div>
            <p class="food-desc">市區吃麵線糊配綠豆蒜，或順路到金崙車站旁吃鼎倫紅燒牛肉麵配辣榨菜再走南迴。</p>
            <p class="food-note">📍 台東市區 / 太麻里金崙</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=鼎倫牛肉麵">📍 開啟 Google Maps</a>
        </div>

        <!-- Dinner -->
        <div class="food-card" data-category="dinner">
          <div>
            <div class="food-head"><span class="food-title">Montes 蒙帝斯異國餐廳</span><span class="food-badge">12/25 聖誕晚餐</span></div>
            <p class="food-desc">燈光有情調適合情侶約會，推德國豬腳、醬烤美式豬肋排、雙人分享餐與蒜苗五花燉飯。</p>
            <p class="food-note">⚠️ 連假務必先透過 LINE (@momtes) 訂位</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=Montes+蒙帝斯異國餐廳+台東">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="dinner">
          <div>
            <div class="food-head"><span class="food-title">回家食間－台東拿手菜</span><span class="food-badge">12/25 500盤</span></div>
            <p class="food-desc">獲選 2026 500 盤！招牌農村冬瓜燜五花肉、香煎黃魚，附設免費停車場對自駕超友善。</p>
            <p class="food-note">⚠️ 務必提前訂位 ｜ 🅿️ 附免費停車場</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=回家食間+台東">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="dinner">
          <div>
            <div class="food-head"><span class="food-title">米達艾原味廚房 / 微光集</span><span class="food-badge">12/25 鐵花村</span></div>
            <p class="food-desc">波浪屋六號店馬告雞腿排風味餐＋調酒；或直接逛微光集買烤飯糰、黃記蔥油餅邊聽駐唱。</p>
            <p class="food-note">⏰ 17:00 開張 ｜ 📍 鐵花新聚落</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=米達艾原味廚房">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="dinner">
          <div>
            <div class="food-head"><span class="food-title">黑松羊肉爐</span><span class="food-badge">12/26 知本</span></div>
            <p class="food-desc">知本排隊名店，兩人點小份藥膳羊肉爐配乾麵線、炒山蘇，冬夜泡完湯吃完全身暖呼呼。</p>
            <p class="food-note">⏰ 營業至 20:00 (建議 17:30 前到) ｜ 💵 僅收現金</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=知本黑松羊肉爐">📍 開啟 Google Maps</a>
        </div>

        <div class="food-card" data-category="dinner">
          <div>
            <div class="food-head"><span class="food-title">岸站咖啡 / 猴區廚房</span><span class="food-badge">12/26 知本</span></div>
            <p class="food-desc">岸站咖啡推鮮蝦/松露燉飯與紅烏龍披薩（附停車場、僅收現金）；猴區廚房主打脆皮烘烤雞（需訂位）。</p>
            <p class="food-note">🅿️ 皆附設免費停車場 ｜ 📍 知本溫泉區</p>
          </div>
          <a class="nav-link-btn" target="_blank" href="https://www.google.com/maps/search/?api=1&query=岸站咖啡+知本">📍 開啟 Google Maps</a>
        </div>
      </div>
    </section>

    <!-- ================= CHAPTER 3: 補電與澡點 ================= -->
    <section id="sec-ev" class="view-section">
      <div class="chapter-header">
        <h2>能源與車宿配置｜Model Y 黃金動線總覽</h2>
        <p>結合離峰電價時段、溫泉湯屋與免費景觀泊點的無縫節奏。</p>
      </div>

      <div class="panel-card">
        <h3>🌙 連續三晚「沐浴 ➔ 離峰補電 ➔ 免費泊點」</h3>
        
        <div class="night-block">
          <div class="night-title">
            <span>Night 1｜12/24 (四) 屏東段</span>
            <span class="soc-pill">目標電量 85%–90%</span>
          </div>
          <p>• <strong>沐浴：</strong>出發前於台中太平家中洗好再啟程。<br>
          • <strong>補電：</strong>POWER EXPRESS 全國特急電（南州站），務必 21:00 後插槍享離峰 NT$5.9/度。<br>
          • <strong>泊點：</strong>枋寮漁港停車場（靜謐）或品味軒休息站（靠海側、24H 全家與公廁）。</p>
        </div>

        <div class="night-block">
          <div class="night-title">
            <span>Night 2｜12/25 (五) 台東市區周邊</span>
            <span class="soc-pill">目標電量 85%+</span>
          </div>
          <p>• <strong>沐浴：</strong>市區「真善居民宿」純洗澡（NT$100/人）或知本「忠義堂」雙人湯屋（NT$200/40分）。<br>
          • <strong>補電：</strong>臺東－娜路彎大酒店 Tesla 超充（22:00 後離峰較省）。<br>
          • <strong>泊點：</strong>臺東海濱公園（停向陽樹前靠海側，避開公廁強光）或卑南利嘉林道入口。</p>
        </div>

        <div class="night-block">
          <div class="night-title">
            <span>Night 3｜12/26 (六) 知本溫泉或台 11 海線</span>
            <span class="soc-pill">目標電量 85%–90%</span>
          </div>
          <p>• <strong>沐浴：</strong>知本溫泉泡湯兼洗澡（忠義堂雙人湯屋 NT$200 或東遊季雙人湯屋 NT$350）。<br>
          • <strong>補電：</strong>臺東－太麻里全聯 Tesla 超充（22:00 後離峰 NT$6.0/度）。<br>
          • <strong>泊點：</strong>知本忠義堂廣場（隔早可再泡晨湯）或加路蘭遊憩區（水廁乾淨有衛生紙、醒來賞日出）。</p>
        </div>
      </div>

      <div class="panel-card">
        <h3>⚡ 沿線 CCS2 快充站點速查（皆免轉接頭）</h3>
        <div class="night-block">
          <strong>1. POWER EXPRESS 全國特急電（南州站）</strong><br>
          <span style="color:var(--text-secondary); font-size:0.85rem;">屏東縣南州鄉勝利路 38-6 號 ｜ 平日 21:00–15:00 及假日全天 NT$5.9/度</span>
        </div>
        <div class="night-block">
          <strong>2. 臺東－太麻里全聯 Tesla Supercharger</strong><br>
          <span style="color:var(--text-secondary); font-size:0.85rem;">台東縣太麻里外環路 190 號 ｜ 離峰 22:00–07:00 NT$6.0/度</span>
        </div>
        <div class="night-block">
          <strong>3. 臺東－娜路彎大酒店 Tesla Supercharger</strong><br>
          <span style="color:var(--text-secondary); font-size:0.85rem;">台東縣台東市連航路 66 號 ｜ 室外平面車位好停</span>
        </div>
        <div class="night-block">
          <strong>4. EVOASIS 台東桂田喜來登超充站</strong><br>
          <span style="color:var(--text-secondary); font-size:0.85rem;">台東縣台東市正氣路 316 號 ｜ 正市區美食圈備援站點</span>
        </div>
      </div>
    </section>

    <!-- ================= CHAPTER 4: 清單與筆記 ================= -->
    <section id="sec-notes" class="view-section">
      <div class="chapter-header">
        <h2>行前檢核與隨手筆記本</h2>
        <p>所有勾選進度與輸入的備忘內容皆會自動儲存於你的手機瀏覽器中。</p>
      </div>

      <div id="checklistBox"></div>

      <div class="panel-card" style="margin-top: 20px;">
        <h3>📝 旅途隨手筆記（訂位代號 / 臨時備忘 / 花費紀錄）</h3>
        <p style="font-size:0.82rem; color:var(--text-secondary);">可直接在此輸入餐廳訂位時間、想買的伴手禮數量或臨時變更的地點：</p>
        <textarea id="travelMemo" class="memo-box" placeholder="例如：&#10;• 12/25 18:00 Montes 蒙帝斯已訂位（2位）&#10;• 青澤琪瑪酥 4 盒、陳記麻糬 2 盒..."></textarea>
        <div class="save-status" id="memoStatus">✓ 自動儲存已就緒</div>
      </div>
    </section>
  </main>

  <script>
    document.addEventListener('DOMContentLoaded', function () {
      /* 1. 聖誕飄雪動畫 */
      var canvas = document.getElementById('snowCanvas');
      var ctx = canvas.getContext('2d');
      var width = 0, height = 0;
      var snowflakes = [];

      function updateCanvasSize() {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      }
      window.addEventListener('resize', updateCanvasSize);
      updateCanvasSize();

      var count = Math.min(70, Math.floor(width / 13));
      for (var i = 0; i < count; i++) {
        snowflakes.push({
          x: Math.random() * width,
          y: Math.random() * height,
          r: Math.random() * 2.4 + 0.9,
          vy: Math.random() * 0.75 + 0.35,
          vx: Math.random() * 0.5 - 0.25,
          alpha: Math.random() * 0.55 + 0.25
        });
      }

      function renderSnow() {
        ctx.clearRect(0, 0, width, height);
        for (var i = 0; i < snowflakes.length; i++) {
          var s = snowflakes[i];
          ctx.beginPath();
          ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
          ctx.fillStyle = 'rgba(255, 255, 255, ' + s.alpha + ')';
          ctx.fill();

          s.y += s.vy;
          s.x += s.vx + Math.sin(s.y * 0.012) * 0.2;

          if (s.y > height) { s.y = -5; s.x = Math.random() * width; }
          if (s.x > width) s.x = 0;
          if (s.x < 0) s.x = width;
        }
        requestAnimationFrame(renderSnow);
      }
      renderSnow();

      /* 2. 出發倒數計時器 (2026-12-24 18:30:00) */
      var targetDate = new Date('2026-12-24T18:30:00+08:00').getTime();
      var cdText = document.getElementById('cdText');

      function refreshCountdown() {
        var now = Date.now();
        var diff = targetDate - now;
        if (diff <= 0) {
          cdText.textContent = '旅程進行中！祝旅途愉快 🎄';
          return;
        }
        var days = Math.floor(diff / (1000 * 60 * 60 * 24));
        var hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
        var mins = Math.floor((diff / (1000 * 60)) % 60);
        cdText.textContent = days + ' 天 ' + hours + ' 小時 ' + mins + ' 分';
      }
      refreshCountdown();
      setInterval(refreshCountdown, 30000);

      /* 3. 主分頁切換 */
      document.querySelectorAll('.nav-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var target = this.getAttribute('data-target');
          document.querySelectorAll('.view-section').forEach(function (sec) {
            sec.classList.remove('active');
          });
          document.querySelectorAll('.nav-btn').forEach(function (b) {
            b.classList.remove('active');
          });
          document.getElementById(target).classList.add('active');
          this.classList.add('active');
          window.scrollTo({ top: 0, behavior: 'smooth' });
        });
      });

      /* 4. 每日行程切換 */
      document.querySelectorAll('.day-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var dayId = this.getAttribute('data-day');
          document.querySelectorAll('.day-pane').forEach(function (pane) {
            pane.style.display = 'none';
          });
          document.querySelectorAll('.day-btn').forEach(function (b) {
            b.classList.remove('active');
          });
          document.getElementById(dayId).style.display = 'block';
          this.classList.add('active');
        });
      });

      /* 5. 美食總表篩選 */
      document.querySelectorAll('.food-filter-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          var filter = this.getAttribute('data-filter');
          document.querySelectorAll('.food-filter-btn').forEach(function (b) {
            b.classList.remove('active');
          });
          this.classList.add('active');
          document.querySelectorAll('#allFoodGrid .food-card').forEach(function (card) {
            card.style.display = (filter === 'all' || card.getAttribute('data-category') === filter) ? 'flex' : 'none';
          });
        });
      });

      /* 6. 行前清單自動儲存 */
      var checklistItems = [
        "確認「全國特急電 App」與「EVOASIS App」帳號及信用卡綁定正常",
        "提前訂位：Montes 蒙帝斯 (12/25)、回家食間 (12/25)、猴區廚房 (12/26)",
        "Model Y 專用平整化床墊、雙人羽絨被、枕頭",
        "前擋＋四車窗＋全景天窗遮光簾（冬季保暖兼顧隱私）",
        "車窗通風網或晴雨窗（開極小縫隙減少雙人呼吸結露起霧）",
        "眼罩與耳塞（休息站或海邊過夜防燈光與車聲）",
        "隨身盥洗籃（洗髮精、沐浴乳、牙刷、快乾毛巾、拖鞋）",
        "備妥足夠「10 元硬幣」（知本湯屋投幣吹風機必備）",
        "備妥足夠「百元與千元現金」（潮州宵夜、藍色海灣、黑松羊肉爐、岸站咖啡僅收現金）",
        "防風厚外套（海邊與知本夜間溫差大）、車用垃圾袋與飲用水"
      ];

      var box = document.getElementById('checklistBox');
      var savedChecks = {};
      try {
        savedChecks = JSON.parse(localStorage.getItem('taitung_2026_checks') || '{}');
      } catch (e) {}

      checklistItems.forEach(function (text, index) {
        var row = document.createElement('label');
        row.className = 'check-row' + (savedChecks[index] ? ' checked' : '');
        var checkbox = document.createElement('input');
        checkbox.type = 'checkbox';
        checkbox.checked = !!savedChecks[index];

        checkbox.addEventListener('change', function () {
          savedChecks[index] = checkbox.checked;
          try {
            localStorage.setItem('taitung_2026_checks', JSON.stringify(savedChecks));
          } catch (e) {}
          row.classList.toggle('checked', checkbox.checked);
        });

        var labelText = document.createElement('span');
        labelText.textContent = text;
        row.appendChild(checkbox);
        row.appendChild(labelText);
        box.appendChild(row);
      });

      /* 7. 隨手筆記本自動儲存 */
      var memoEl = document.getElementById('travelMemo');
      var statusEl = document.getElementById('memoStatus');
      try {
        var savedMemo = localStorage.getItem('taitung_2026_memo');
        if (savedMemo !== null) memoEl.value = savedMemo;
      } catch (e) {}

      memoEl.addEventListener('input', function () {
        try {
          localStorage.setItem('taitung_2026_memo', memoEl.value);
          statusEl.textContent = '✓ 已自動儲存於本機 (' + new Date().toLocaleTimeString('zh-TW', { hour: '2-digit', minute: '2-digit' }) + ')';
        } catch (e) {}
      });
    });
  </script>
</body>
</html>

後來有再修正成下方資訊

先幫我做一個PDF黨的手冊

還想要加入記得要攜帶的東西

還有什麼建議增加嗎?

先給我看PDF黨再來討論

先處麗









<!DOCTYPE html>

<html lang="zh-TW">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />

<title>2026 聖誕・台東山海慢活｜Model Y 四天三夜私人旅行手冊</title>

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@600;700&display=swap" rel="stylesheet">

<style>

:root {

--bg-deep: #060b14;

--bg-mid: #0d172a;

--card-bg: rgba(17, 26, 46, 0.76);

--card-border: rgba(212, 175, 55, 0.22);

--card-border-subtle: rgba(148, 163, 184, 0.18);

--text-primary: #f8fafc;

--text-secondary: #cbd5e1;

--text-muted: #94a3b8;

--gold: #e6c27a;

--gold-bright: #fde047;

--xmas-red: #be123c;

--xmas-rose: #fda4af;

--ice-blue: #7dd3fc;

--emerald: #34d399;

}



{ box-sizing: border-box; margin: 0; padding: 0; }


body {

font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;

background: radial-gradient(circle at 50% 0%, #172554 0%, #090f1d 55%, #04070d 100%);

background-attachment: fixed;

color: var(--text-primary);

line-height: 1.68;

padding-bottom: 130px;

min-height: 100vh;

overflow-x: hidden;

position: relative;

-webkit-font-smoothing: antialiased;

}



/* 背景夜景與聖誕樹剪影層 */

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

radial-gradient(1.5px 1.5px at 12% 10%, rgba(255,255,255,0.9), transparent),

radial-gradient(2px 2px at 28% 6%, rgba(253,224,71,0.85), transparent),

radial-gradient(1.2px 1.2px at 45% 15%, rgba(255,255,255,0.8), transparent),

radial-gradient(2px 2px at 67% 9%, rgba(186,230,253,0.9), transparent),

radial-gradient(1.5px 1.5px at 84% 18%, rgba(255,255,255,0.85), transparent),

radial-gradient(1.2px 1.2px at 18% 26%, rgba(253,224,71,0.7), transparent),

radial-gradient(1.5px 1.5px at 74% 28%, rgba(255,255,255,0.75), transparent),

radial-gradient(1px 1px at 91% 34%, rgba(255,255,255,0.7), transparent);

animation: starTwinkle 5s ease-in-out infinite alternate;

}



@keyframes starTwinkle {

0% { opacity: 0.45; }

100% { opacity: 0.95; }

}



.moon {

position: absolute;

top: 32px;

right: 8%;

width: 48px;

height: 48px;

border-radius: 50%;

background: radial-gradient(circle at 35% 35%, #fefce8 10%, #fde047 55%, rgba(253, 224, 71, 0) 100%);

box-shadow: 0 0 40px rgba(253, 224, 71, 0.35);

opacity: 0.85;

}



.xmas-horizon-svg {

position: absolute;

bottom: 0;

left: 50%;

transform: translateX(-50%);

width: 100%;

min-width: 820px;

max-width: 1500px;

height: auto;

opacity: 0.92;

}



.bulb {

animation: bulbPulse 2.4s ease-in-out infinite alternate;

}

.bulb.b2 { animation-delay: 0.8s; }

.bulb.b3 { animation-delay: 1.6s; }



@keyframes bulbPulse {

0% { opacity: 0.35; }

100% { opacity: 1; }

}



#snowCanvas {

position: fixed;

inset: 0;

width: 100%;

height: 100%;

z-index: 25;

pointer-events: none;

}



/* 雜誌封面式頁首 */

header, .main-container {

position: relative;

z-index: 5;

}



header {

padding: 36px 20px 26px;

text-align: center;

background: linear-gradient(180deg, rgba(6, 11, 20, 0.82) 0%, rgba(6, 11, 20, 0.25) 100%);

border-bottom: 1px solid var(--card-border);

backdrop-filter: blur(8px);

-webkit-backdrop-filter: blur(8px);

}



.edition-tag {

display: inline-block;

font-size: 0.72rem;

letter-spacing: 2.5px;

text-transform: uppercase;

color: var(--gold);

border: 1px solid rgba(230, 194, 122, 0.45);

padding: 3px 12px;

border-radius: 999px;

margin-bottom: 10px;

background: rgba(230, 194, 122, 0.08);

}



header h1 {

font-family: 'Noto Serif TC', serif;

font-size: 1.6rem;

font-weight: 700;

letter-spacing: 1px;

color: #fff;

margin-bottom: 6px;

text-shadow: 0 2px 14px rgba(0, 0, 0, 0.75);

}



.subtitle {

color: var(--text-secondary);

font-size: 0.88rem;

letter-spacing: 0.5px;

}



/* 倒數計時器條 */

.countdown-bar {

display: inline-flex;

align-items: center;

gap: 10px;

margin-top: 14px;

padding: 6px 16px;

border-radius: 999px;

background: rgba(15, 23, 42, 0.75);

border: 1px solid rgba(230, 194, 122, 0.3);

font-size: 0.8rem;

color: var(--gold);

}



.countdown-bar strong {

font-variant-numeric: tabular-nums;

color: #fff;

font-weight: 600;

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

padding: 4px 11px;

border-radius: 6px;

background: rgba(30, 41, 59, 0.7);

border: 1px solid var(--card-border-subtle);

color: var(--text-secondary);

}



.meta-pill.highlight-pill {

border-color: rgba(244, 63, 94, 0.45);

color: var(--xmas-rose);

background: rgba(190, 18, 60, 0.18);

}



/* 主容器 */

.main-container {

max-width: 840px;

margin: 0 auto;

padding: 16px;

}



/* 置頂導覽分頁 */

.nav-dock {

display: grid;

grid-template-columns: repeat(4, 1fr);

gap: 6px;

position: sticky;

top: 8px;

z-index: 20;

background: rgba(10, 16, 30, 0.88);

backdrop-filter: blur(14px);

-webkit-backdrop-filter: blur(14px);

padding: 6px;

border-radius: 14px;

border: 1px solid var(--card-border);

box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);

margin-bottom: 20px;

}



.nav-btn {

background: transparent;

border: none;

color: var(--text-muted);

padding: 10px 4px;

border-radius: 10px;

font-size: 0.86rem;

font-weight: 500;

cursor: pointer;

transition: all 0.22s ease;

-webkit-tap-highlight-color: transparent;

}



.nav-btn.active {

background: linear-gradient(135deg, #e6c27a 0%, #c59b48 100%);

color: #090d16;

font-weight: 700;

box-shadow: 0 2px 10px rgba(230, 194, 122, 0.35);

}



.view-section { display: none; }

.view-section.active {

display: block;

animation: pageReveal 0.3s cubic-bezier(0.16, 1, 0.3, 1);

}



@keyframes pageReveal {

from { opacity: 0; transform: translateY(6px); }

to { opacity: 1; transform: translateY(0); }

}



/* 日期與餐期膠囊選單 */

.pill-scroller {

display: flex;

gap: 8px;

overflow-x: auto;

padding-bottom: 8px;

margin-bottom: 16px;

scrollbar-width: none;

}

.pill-scroller::-webkit-scrollbar { display: none; }



.sub-pill {

background: rgba(17, 26, 46, 0.8);

color: var(--text-secondary);

border: 1px solid var(--card-border-subtle);

padding: 8px 15px;

border-radius: 999px;

font-size: 0.84rem;

white-space: nowrap;

cursor: pointer;

transition: all 0.2s;

-webkit-tap-highlight-color: transparent;

}



.sub-pill.active {

background: linear-gradient(135deg, #be123c 0%, #9f1239 100%);

border-color: rgba(253, 164, 175, 0.5);

color: #fff;

font-weight: 600;

box-shadow: 0 4px 12px rgba(190, 18, 60, 0.4);

}



/* 章節標題 */

.chapter-header {

margin-bottom: 16px;

padding: 14px 16px;

border-radius: 12px;

background: linear-gradient(90deg, rgba(230, 194, 122, 0.14) 0%, rgba(17, 26, 46, 0.4) 100%);

border-left: 3px solid var(--gold);

}



.chapter-header h2 {

font-family: 'Noto Serif TC', serif;

font-size: 1.18rem;

color: var(--gold);

margin-bottom: 2px;

}



.chapter-header p {

font-size: 0.82rem;

color: var(--text-secondary);

}



.section-divider-title {

font-family: 'Noto Serif TC', serif;

font-size: 1.08rem;

color: var(--ice-blue);

margin: 26px 0 14px;

padding-left: 12px;

border-left: 3px solid var(--ice-blue);

display: flex;

align-items: center;

gap: 8px;

}



/* 時間軸卡片 */

.timeline {

position: relative;

padding-left: 16px;

border-left: 1px solid rgba(230, 194, 122, 0.28);

margin-left: 6px;

}



.stop-card {

position: relative;

background: var(--card-bg);

backdrop-filter: blur(10px);

-webkit-backdrop-filter: blur(10px);

border: 1px solid var(--card-border-subtle);

border-radius: 14px;

padding: 16px 18px;

margin-bottom: 14px;

box-shadow: 0 6px 20px rgba(0, 0, 0, 0.32);

}



.stop-card::before {

content: "";

position: absolute;

left: -21px;

top: 22px;

width: 9px;

height: 9px;

border-radius: 50%;

background: var(--gold);

box-shadow: 0 0 8px var(--gold);

}



.stop-top {

display: flex;

justify-content: space-between;

align-items: center;

margin-bottom: 6px;

gap: 8px;

}



.time-badge {

font-size: 0.8rem;

font-weight: 700;

color: var(--gold);

background: rgba(230, 194, 122, 0.14);

padding: 2px 9px;

border-radius: 6px;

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

margin-bottom: 6px;

}



.stop-card p, .stop-card ul {

font-size: 0.9rem;

color: var(--text-secondary);

}



.stop-card ul {

padding-left: 18px;

margin-top: 6px;

}



.stop-card li { margin-bottom: 4px; }



.ev-tip {

margin-top: 10px;

padding: 8px 12px;

border-radius: 8px;

background: rgba(56, 189, 248, 0.1);

border: 1px solid rgba(56, 189, 248, 0.25);

font-size: 0.83rem;

color: #bae6fd;

}



.action-row {

margin-top: 12px;

display: flex;

flex-wrap: wrap;

gap: 8px;

}



.nav-link-btn {

display: inline-flex;

align-items: center;

gap: 5px;

padding: 5px 12px;

border-radius: 8px;

font-size: 0.8rem;

font-weight: 500;

text-decoration: none;

color: #6ee7b7;

background: rgba(16, 185, 129, 0.14);

border: 1px solid rgba(52, 211, 153, 0.35);

transition: background 0.2s;

}



.nav-link-btn:active {

background: rgba(16, 185, 129, 0.28);

}



/* 美食卡片網格 */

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

backdrop-filter: blur(10px);

-webkit-backdrop-filter: blur(10px);

border: 1px solid var(--card-border-subtle);

border-radius: 14px;

padding: 15px 16px;

display: flex;

flex-direction: column;

justify-content: space-between;

box-shadow: 0 6px 20px rgba(0, 0, 0, 0.28);

}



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

padding: 2px 8px;

border-radius: 6px;

background: rgba(230, 194, 122, 0.15);

color: var(--gold);

white-space: nowrap;

}



.food-desc {

font-size: 0.85rem;

color: var(--text-secondary);

margin-bottom: 10px;

}



.food-note {

font-size: 0.78rem;

color: var(--xmas-rose);

margin-bottom: 10px;

font-weight: 500;

}



/* 補電與澡點總覽卡片 */

.panel-card {

background: var(--card-bg);

backdrop-filter: blur(10px);

-webkit-backdrop-filter: blur(10px);

border: 1px solid var(--card-border);

border-radius: 14px;

padding: 18px;

margin-bottom: 16px;

box-shadow: 0 6px 20px rgba(0, 0, 0, 0.32);

}



.panel-card h3 {

font-family: 'Noto Serif TC', serif;

font-size: 1.08rem;

color: var(--gold);

margin-bottom: 12px;

padding-bottom: 8px;

border-bottom: 1px solid var(--card-border-subtle);

}



.night-block {

padding: 12px 0;

border-bottom: 1px solid var(--card-border-subtle);

font-size: 0.9rem;

}

.night-block:last-child { border-bottom: none; padding-bottom: 0; }

.night-block:first-of-type { padding-top: 2px; }



.night-title {

font-weight: 700;

color: #fff;

margin-bottom: 4px;

display: flex;

justify-content: space-between;

}



.soc-pill {

font-size: 0.74rem;

color: var(--emerald);

background: rgba(16, 185, 129, 0.14);

padding: 1px 8px;

border-radius: 999px;

}



/* 清單與隨手筆記 */

.check-row {

display: flex;

align-items: flex-start;

gap: 12px;

background: var(--card-bg);

backdrop-filter: blur(8px);

border: 1px solid var(--card-border-subtle);

padding: 13px 15px;

border-radius: 12px;

margin-bottom: 9px;

cursor: pointer;

transition: border-color 0.2s;

}



.check-row input {

margin-top: 4px;

width: 18px;

height: 18px;

accent-color: var(--gold);

flex-shrink: 0;

}



.check-row.checked {

opacity: 0.6;

}



.check-row.checked span {

text-decoration: line-through;

color: var(--text-muted);

}



.memo-box {

width: 100%;

min-height: 120px;

background: rgba(9, 14, 26, 0.85);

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


/* ===== PIIN JEN 個人風格升級：旅行雜誌 × 夜色金箔 ===== */

:root {

--bg-deep:#07111d; --bg-mid:#102338;

--card-bg:rgba(15,31,48,.82);

--card-border:rgba(226,190,115,.30);

--gold:#edcc8c; --gold-bright:#ffe7ad;

--ice-blue:#9bdcf0; --emerald:#69dfb0;

}

body {

background:

radial-gradient(ellipse at 50% -8%, rgba(38,91,116,.42), transparent 42%),

radial-gradient(ellipse at 100% 45%, rgba(139,91,55,.10), transparent 35%),

linear-gradient(160deg,#07111d 0%,#0b1928 48%,#050b13 100%);

letter-spacing:.01em;

}

header {

padding:48px 18px 34px;

background:linear-gradient(180deg,rgba(5,13,23,.94),rgba(5,13,23,.48));

border-bottom:1px solid rgba(237,204,140,.35);

}

.edition-tag { letter-spacing:3px; padding:6px 15px; }

header h1 {

font-size:clamp(1.65rem,5vw,2.35rem);

line-height:1.4; letter-spacing:2px;

background:linear-gradient(110deg,#fff8e8 12%,#edcc8c 52%,#fff 88%);

-webkit-background-clip:text; background-clip:text; color:transparent;

text-shadow:none;

}

.subtitle { line-height:1.9; }

.countdown-bar {

padding:9px 18px; margin-top:18px;

box-shadow:0 8px 28px rgba(0,0,0,.24);

}

.meta-pill { padding:6px 12px; border-radius:999px; }

.main-container { max-width:900px; padding:16px 15px 40px; }

.nav-dock {

top:7px; gap:5px; padding:7px;

background:rgba(7,17,29,.92);

border:1px solid rgba(237,204,140,.28);

box-shadow:0 12px 32px rgba(0,0,0,.42);

}

.nav-btn { padding:12px 3px; font-size:.84rem; }

.nav-btn.active {

background:linear-gradient(135deg,#f2d69c,#c69b55);

box-shadow:0 5px 16px rgba(198,155,85,.25);

}

.sub-pill { padding:9px 16px; }

.chapter-header {

padding:18px 18px; border-radius:15px;

background:linear-gradient(110deg,rgba(237,204,140,.16),rgba(18,42,61,.52));

border:1px solid rgba(237,204,140,.13);

border-left:4px solid var(--gold);

}

.chapter-header h2 { font-size:1.22rem; line-height:1.55; }

.stop-card,.food-card,.panel-card {

border-color:rgba(185,205,218,.18);

background:linear-gradient(145deg,rgba(20,43,62,.91),rgba(10,23,37,.88));

box-shadow:0 12px 28px rgba(0,0,0,.25),inset 0 1px 0 rgba(255,255,255,.035);

transition:transform .2s ease,border-color .2s ease,box-shadow .2s ease;

}

.stop-card { padding:18px 18px 17px; border-radius:17px; }

.stop-card:has(.stop-done-toggle.is-done) {

border-color:rgba(105,223,176,.5);

background:linear-gradient(145deg,rgba(17,55,53,.84),rgba(10,29,38,.9));

}

.stop-card h3 { font-size:1.08rem; line-height:1.55; }

.time-badge { padding:4px 11px; border-radius:999px; }

.spot-type { text-align:right; }

.ev-tip {

border-radius:11px; padding:10px 13px;

background:rgba(56,189,248,.09);

}

.nav-link-btn {

padding:8px 13px; border-radius:999px;

background:rgba(16,185,129,.12);

}

.food-card { border-radius:16px; min-height:160px; }

.food-badge { border-radius:999px; padding:4px 10px; }

.panel-card { border-radius:17px; }

.check-row { border-radius:14px; padding:15px; }

.memo-box { border-radius:14px; }

.dashboard {

margin:0 0 18px; padding:18px;

border:1px solid rgba(237,204,140,.30); border-radius:18px;

background:linear-gradient(135deg,rgba(24,48,65,.92),rgba(10,22,36,.94));

box-shadow:0 14px 32px rgba(0,0,0,.28);

}

.dashboard-kicker { color:var(--gold); font-size:.72rem; letter-spacing:2px; font-weight:700; }

.dashboard-title { margin:4px 0 12px; font-family:'Noto Serif TC',serif; font-size:1.18rem; }

.dashboard-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }

.dash-stat {

padding:11px 8px; text-align:center; border-radius:12px;

background:rgba(255,255,255,.045); border:1px solid rgba(255,255,255,.08);

}

.dash-stat strong { display:block; color:var(--gold-bright); font-size:1.15rem; }

.dash-stat span { color:var(--text-muted); font-size:.72rem; }

.progress-head { display:flex; justify-content:space-between; gap:10px; margin:15px 0 7px; font-size:.8rem; color:var(--text-secondary); }

.progress-track { height:8px; border-radius:99px; background:rgba(255,255,255,.10); overflow:hidden; }

.progress-fill { width:0%; height:100%; border-radius:99px; background:linear-gradient(90deg,#6edbb1,#edcc8c); transition:width .25s ease; }

.stop-done-toggle {

margin-top:12px; display:inline-flex; align-items:center; gap:7px;

border:1px solid rgba(105,223,176,.34); border-radius:999px;

padding:7px 12px; color:#8ce8c4; background:rgba(16,185,129,.09);

font:inherit; font-size:.78rem; cursor:pointer;

}

.stop-done-toggle.is-done { color:#061b16; background:#78ddb5; border-color:#78ddb5; font-weight:700; }

.stop-done-toggle:focus-visible,.nav-btn:focus-visible,.sub-pill:focus-visible,.nav-link-btn:focus-visible {

outline:2px solid var(--gold-bright); outline-offset:3px;

}

.top-button {

position:fixed; right:15px; bottom:18px; z-index:30;

width:46px; height:46px; border:1px solid rgba(237,204,140,.5);

border-radius:50%; background:rgba(9,24,38,.92); color:var(--gold);

font-size:1.1rem; box-shadow:0 8px 22px rgba(0,0,0,.35); cursor:pointer;

}

@media(max-width:480px) {

header { padding:38px 14px 26px; }

.main-container { padding:12px 11px 34px; }

.nav-btn { font-size:.77rem; padding:11px 2px; }

.stop-card { padding:15px 14px; }

.dashboard { padding:15px; }

.dash-stat strong { font-size:1.05rem; }

.spot-type { font-size:.68rem; }

}

@media(prefers-reduced-motion:reduce) {

*,*::before,*::after { animation-duration:.01ms!important; animation-iteration-count:1!important; scroll-behavior:auto!important; transition-duration:.01ms!important; }

#snowCanvas { display:none; }

}




/* ===== 高級電影感底圖：台東聖誕海岸夜景（圖片已內嵌，單一 HTML 即可使用） ===== */

body {

background-color:#06111f;

background-image:

linear-gradient(180deg, rgba(3,10,20,.50) 0%, rgba(4,13,25,.68) 48%, rgba(3,9,17,.86) 100%),

url("data:image/webp;base64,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

已依照你最新提供的行程、美食與車宿資訊，整理出一份專為 PDF 匯出 / 列印排版的單一 HTML 手冊檔（包含「記得要攜帶的東西」完整清單，並已將每一天的行程與當日美食放在同一區塊方便閱讀）。

轉存成 PDF 檔案的方法：
將下方程式碼完整複製，存成 台東2026聖誕車宿手冊_PDF版.html（編碼 UTF-8）。

用電腦或手機瀏覽器開啟該檔案後，點擊畫面右上角的 「🖨️ 儲存 / 列印 PDF」（或按 Ctrl + P / Cmd + P），在印表機 / 目的端選擇 「另存為 PDF」，即可得到一份排版整齊、分頁清楚的 PDF 手冊。

HTML

<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2026 聖誕・台東山海慢活｜Model Y 四天三夜私人旅行手冊（PDF 版）</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #07111d;
      --bg-mid: #102338;
      --card-bg: #12253a;
      --card-soft: #18304a;
      --border-gold: #d7b46a;
      --border-subtle: #2b4460;
      --text-main: #f8fafc;
      --text-sub: #cbd5e1;
      --text-muted: #94a3b8;
      --gold: #e8c782;
      --rose: #fda4af;
      --ice: #9bdcf0;
      --mint: #69dfb0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
    }

    @page {
      size: A4 portrait;
      margin: 14mm 13mm 15mm 13mm;
    }

    body {
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
      background: #07111d;
      color: var(--text-main);
      line-height: 1.62;
      font-size: 9.8pt;
    }

    .print-toolbar {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(7, 17, 29, 0.96);
      border-bottom: 1px solid rgba(232, 199, 130, 0.35);
      padding: 10px 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .print-toolbar .tip {
      font-size: 0.85rem;
      color: var(--text-sub);
    }

    .print-btn {
      background: linear-gradient(135deg, #f2d69c, #c69b55);
      color: #07111d;
      border: none;
      border-radius: 999px;
      padding: 8px 18px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    @media print {
      .print-toolbar {
        display: none !important;
      }
      body {
        background: #07111d !important;
        font-size: 9.3pt;
      }
      .page-break {
        page-break-before: always;
        break-before: page;
      }
      .avoid-break {
        page-break-inside: avoid;
        break-inside: avoid;
      }
    }

    .handbook-wrap {
      max-width: 820px;
      margin: 0 auto;
      padding: 18px 16px 40px;
    }

    .cover-banner {
      background: linear-gradient(145deg, #132942 0%, #0b1828 60%, #1b172c 100%);
      border: 1.5px solid var(--border-gold);
      border-radius: 16px;
      padding: 24px 24px 20px;
      margin-bottom: 16px;
    }

    .kicker {
      display: inline-block;
      font-size: 0.72rem;
      letter-spacing: 2.5px;
      color: var(--gold);
      border: 1px solid rgba(232, 199, 130, 0.45);
      padding: 3px 12px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .cover-banner h1 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.65rem;
      color: #fff8e8;
      letter-spacing: 1px;
      margin-bottom: 4px;
    }

    .cover-sub {
      color: var(--text-sub);
      font-size: 0.9rem;
      margin-bottom: 14px;
    }

    .summary-strip {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .summary-cell {
      background: rgba(7, 17, 29, 0.75);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 8px 10px;
      text-align: center;
    }

    .summary-cell strong {
      display: block;
      color: var(--gold);
      font-size: 0.92rem;
    }

    .summary-cell span {
      font-size: 0.74rem;
      color: var(--text-muted);
    }

    .sec-title {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.15rem;
      color: var(--gold);
      border-left: 4px solid var(--gold);
      padding-left: 10px;
      margin: 18px 0 10px;
    }

    .day-card {
      background: var(--card-bg);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 15px 17px;
      margin-bottom: 14px;
    }

    .day-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 7px;
      margin-bottom: 10px;
      gap: 10px;
    }

    .day-header h3 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.05rem;
      color: var(--gold);
    }

    .day-header .tag {
      font-size: 0.75rem;
      color: var(--rose);
      white-space: nowrap;
    }

    .sched-row {
      display: grid;
      grid-template-columns: 94px 1fr;
      gap: 10px;
      padding: 6px 0;
      border-bottom: 1px dashed rgba(148, 163, 184, 0.22);
    }

    .sched-row:last-child {
      border-bottom: none;
    }

    .time-col {
      font-weight: 700;
      color: var(--ice);
      font-size: 0.86rem;
    }

    .detail-col strong {
      color: #fff;
    }

    .detail-col p {
      color: var(--text-sub);
      font-size: 0.87rem;
      margin-top: 2px;
    }

    .food-mini-box {
      margin-top: 10px;
      background: var(--card-soft);
      border: 1px solid rgba(232, 199, 130, 0.28);
      border-radius: 10px;
      padding: 10px 12px;
    }

    .food-mini-box .f-head {
      font-size: 0.84rem;
      font-weight: 700;
      color: var(--gold);
      margin-bottom: 6px;
    }

    .food-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.83rem;
    }

    .food-table th {
      text-align: left;
      color: var(--ice);
      border-bottom: 1px solid var(--border-subtle);
      padding: 5px 6px;
    }

    .food-table td {
      padding: 5px 6px;
      border-bottom: 1px solid rgba(148, 163, 184, 0.16);
      color: var(--text-sub);
      vertical-align: top;
    }

    .food-table td:first-child {
      color: #fff;
      font-weight: 600;
      width: 28%;
    }

    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    @media (max-width: 640px) {
      .summary-strip { grid-template-columns: repeat(2, 1fr); }
      .two-col { grid-template-columns: 1fr; }
      .sched-row { grid-template-columns: 1fr; gap: 2px; }
    }

    .info-panel {
      background: var(--card-bg);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 13px 15px;
      margin-bottom: 12px;
    }

    .info-panel h4 {
      color: var(--gold);
      font-size: 0.95rem;
      margin-bottom: 7px;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 4px;
    }

    .info-panel li {
      font-size: 0.84rem;
      color: var(--text-sub);
      margin-bottom: 4px;
    }

    .info-panel ul {
      padding-left: 16px;
    }

    .badge-mint {
      color: var(--mint);
      font-weight: 600;
    }

    .badge-rose {
      color: var(--rose);
      font-weight: 600;
    }

    .footer-note {
      margin-top: 16px;
      text-align: center;
      font-size: 0.78rem;
      color: var(--text-muted);
      border-top: 1px solid var(--border-subtle);
      padding-top: 10px;
    }
  </style>
</head>
<body>

  <div class="print-toolbar">
    <span class="tip">📄 按右側「儲存 / 列印 PDF」（或 Ctrl+P / Cmd+P），目的端選「另存為 PDF」即可存檔。</span>
    <button type="button" class="print-btn" onclick="window.print()">🖨️ 儲存 / 列印 PDF</button>
  </div>

  <div class="handbook-wrap">
    <header class="cover-banner avoid-break">
      <div class="kicker">PRIVATE TRAVEL HANDBOOK · WINTER 2026</div>
      <h1>台東聖誕溫泉慢活・Model Y 四天三夜全車宿手冊</h1>
      <p class="cover-sub">2026/12/24 (四) 18:30 台中太平啟程 ➔ 12/27 (日) 滿電返程</p>
      <div class="summary-strip">
        <div class="summary-cell">
          <strong>4 天 3 夜</strong>
          <span>12/24 – 12/27</span>
        </div>
        <div class="summary-cell">
          <strong>Tesla Model Y</strong>
          <span>CCS2 離峰補電</span>
        </div>
        <div class="summary-cell">
          <strong>3 晚免費車宿</strong>
          <span>海景 / 山林 / 溫泉</span>
        </div>
        <div class="summary-cell">
          <strong>聖誕 × 溫泉</strong>
          <span>燈飾巡禮 × 暖湯</span>
        </div>
      </div>
    </header>

    <h2 class="sec-title">每日行程與當日美食推薦</h2>

    <article class="day-card avoid-break">
      <div class="day-header">
        <h3>Day 0｜12/24 (四) 平安夜南下・潮州宵夜與離峰快充</h3>
        <span class="tag">Night 1 車宿：枋寮漁港 / 品味軒</span>
      </div>
      <div class="sched-row">
        <div class="time-col">18:30</div>
        <div class="detail-col">
          <strong>台中太平在家洗好澡・滿電啟程</strong>
          <p>出發前梳洗完畢，電量充至 90%～100%；走台 74 線接國道 3 號一路往南（純車程約 2.5 小時）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">20:40 – 20:55</div>
        <div class="detail-col">
          <strong>潮州交流道順路外帶宵夜</strong>
          <p>下國道 3 號潮州交流道進市區外帶熱食（車程約 5～8 分鐘），店家皆只收現金。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">21:05 – 21:30</div>
        <div class="detail-col">
          <strong>全國特急電（南州站）離峰補電＋車上吃宵夜</strong>
          <p>務必等 <strong>21:00 後</strong>再插槍，享平日離峰每度 <span class="badge-mint">NT$5.9</span>，CCS2 免轉接頭充至 85%～90%。旁邊 7-11 約 23:00 打烊，可順買飲水與隔早零食。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">21:50</div>
        <div class="detail-col">
          <strong>進場免費車宿</strong>
          <p>首選<strong>枋寮漁港停車場</strong>（安靜＋公廁）；次選<strong>品味軒休息站</strong>（停靠海側車位，有 24H 全家與無障礙廁所）。開啟「露營模式」恆溫 22°C、關閉哨兵模式。</p>
        </div>
      </div>

      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/24 (四) 潮州宵夜外帶推薦</div>
        <table class="food-table">
          <thead>
            <tr><th>店家名稱</th><th>推薦品項與重點</th><th>營業 / 付款</th></tr>
          </thead>
          <tbody>
            <tr><td>午夜快車宵夜店（潮州分店）</td><td>麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項齊全好臨停。</td><td>至 02:00 ｜ 僅收現金</td></tr>
            <tr><td>潮州宵夜</td><td>現烤流沙花生奶酥厚片、起司牛奶炒泡麵，帶去南州邊充電邊吃超療癒。</td><td>至 01:00 ｜ 僅收現金</td></tr>
            <tr><td>潮州少年雞宵夜（總店）</td><td>手工椰香蛋餅、薯餅蛋餅、唐揚雞與手打奶酥厚片，可搭無糖豆漿解膩。</td><td>週四至 01:00 ｜ 僅收現金</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <article class="day-card page-break avoid-break">
      <div class="day-header">
        <h3>Day 1｜12/25 (五) 聖誕節・白天南迴看海與市區燈會夜</h3>
        <span class="tag">Night 2 車宿：臺東海濱公園 / 利嘉林道</span>
      </div>
      <div class="sched-row">
        <div class="time-col">07:30</div>
        <div class="detail-col">
          <strong>起床梳洗・走白天南迴公路</strong>
          <p>走台 9 線進入台東，中繼可停「大武之心南迴驛」買星巴克、看二樓海景；經過太麻里可順看「星河月映」5 米巨型月球裝置。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">09:30 – 11:30</div>
        <div class="detail-col">
          <strong>華源海灣 ＆ 海癒小村咖啡店</strong>
          <p>看漸層「華源藍」海景與天空之鏡，接著到對面老宅喝野薑花或土肉桂純露拿鐵。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">12:00 – 15:30</div>
        <div class="detail-col">
          <strong>台東市區午餐 ＆ 午後咖啡廳補眠</strong>
          <p>吃市區小吃配叮哥茶飲（洛神寒天／紅烏龍鮮奶茶），下午找間咖啡廳吹冷氣休息補眠。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">16:00 – 17:00</div>
        <div class="detail-col">
          <strong>傍晚洗澡梳洗（2 選 1）</strong>
          <p>市區「真善居民宿」純洗澡（約 NT$100/人）；或開 20 分鐘去知本「忠義堂」雙人湯屋（NT$200/40分，營業至 20:00）洗完回市區。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">17:30 – 21:30</div>
        <div class="detail-col">
          <strong>聖誕夜晚餐 ＆ 市區聖誕燈區巡禮</strong>
          <p>餐後逛<strong>鐵花村慢市集 / 微光集 / 波浪屋 ➔ 臺東縣政府廣場聖誕樹 ➔ 臺東縣議會聖誕燈區</strong>（週五晚上正氣路觀光夜市亦有營業）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">22:00</div>
        <div class="detail-col">
          <strong>娜路彎超充補電 ＆ 海濱公園車宿</strong>
          <p>先至「娜路彎大酒店 Tesla 超充」補電至 85% 以上；再停<strong>臺東海濱公園</strong>（向陽樹前靠海側，避開公廁強光）或<strong>卑南利嘉林道入口</strong>開啟露營模式。</p>
        </div>
      </div>

      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/25 (五) 聖誕節餐飲推薦</div>
        <table class="food-table">
          <thead>
            <tr><th>店家名稱</th><th>推薦品項與重點</th><th>提醒 / 特色</th></tr>
          </thead>
          <tbody>
            <tr><td>海癒小村咖啡店</td><td>野薑花／土肉桂純露拿鐵與手作點心，華源海灣對面好停車。</td><td>上午咖啡時段</td></tr>
            <tr><td>榕樹下米苔目 / 阿鋐炸雞</td><td>柴魚米苔目（小滿雨生）或現炸台式炸雞，配叮哥洛神寒天。</td><td>市區午餐</td></tr>
            <tr><td>Montes 蒙帝斯異國餐廳</td><td>德國豬腳、醬烤美式豬肋排、雙人分享餐、蒜苗五花燉飯。</td><td><span class="badge-rose">聖誕節務必提前 LINE 訂位</span></td></tr>
            <tr><td>回家食間－台東拿手菜</td><td>2026 500 盤入選！農村冬瓜燜五花肉、香煎黃魚。</td><td><span class="badge-rose">務必提前訂位</span> ｜ 附免費停車場</td></tr>
            <tr><td>米達艾原味廚房 / 微光集</td><td>波浪屋馬告雞腿排風味餐＋調酒，或逛微光集與夜市小吃。</td><td>17:00 開張 ｜ 鐵花新聚落</td></tr>
            <tr><td>夜有食堂 / 長生塩人 台東</td><td>青椒牛肉炒飯、魚子蛋炒飯（至 00:00）或暖胃鹽味拉麵。</td><td>市區深夜宵夜</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <article class="day-card page-break avoid-break">
      <div class="day-header">
        <h3>Day 2｜12/26 (六) 台 11 線海景咖啡・知本溫泉暖湯夜</h3>
        <span class="tag">Night 3 車宿：知本忠義堂 / 加路蘭</span>
      </div>
      <div class="sched-row">
        <div class="time-col">08:30 – 10:00</div>
        <div class="detail-col">
          <strong>看海起床 ＆ 市區人氣早午餐</strong>
          <p>整理床鋪後前往市區吃「有時有慶」（千層酥皮蛋餅、雲朵豆漿紅茶）或「晧克早午餐」。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">10:30 – 14:30</div>
        <div class="detail-col">
          <strong>台 11 線兜風 ＆ 海景第一排咖啡廳</strong>
          <p>停加路蘭拍照，再到都蘭吹海風：<strong>海玥咖啡廳</strong>（月亮鞦韆、大型免費停車場、可刷卡）或 <strong>藍色海灣</strong>（直達沙灘階梯、僅收現金）；下午逛都蘭新東糖廠或買東河包子。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">16:30 – 18:30</div>
        <div class="detail-col">
          <strong>知本溫泉泡湯兼洗澡</strong>
          <p><strong>知本忠義堂</strong>雙人湯屋（NT$200/40分，需自備盥洗用具與 10 元吹風機硬幣）；或<strong>東遊季溫泉渡假村</strong>（雙人湯屋約 NT$350/50分 或戶外 SPA 池）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">18:30 – 20:00</div>
        <div class="detail-col">
          <strong>知本溫泉區暖胃晚餐</strong>
          <p>推薦「黑松羊肉爐」（僅收現金，建議 17:30 前到）、「岸站咖啡」（燉飯/披薩，僅收現金）或「猴區廚房」（脆皮烘烤雞，需訂位）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">20:30</div>
        <div class="detail-col">
          <strong>太麻里超充補電 ＆ 車宿</strong>
          <p>至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%（可順看金崙 150 米星河燈大道）。泊點可選<strong>知本忠義堂廣場</strong>或<strong>加路蘭遊憩區</strong>。</p>
        </div>
      </div>

      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/26 (六) 海岸與知本餐飲推薦</div>
        <table class="food-table">
          <thead>
            <tr><th>店家名稱</th><th>推薦品項與重點</th><th>提醒 / 特色</th></tr>
          </thead>
          <tbody>
            <tr><td>有時有慶 / 晧克早午餐</td><td>千層酥皮蛋餅、雲朵豆漿紅茶，或舒肥牛排與脆皮漢堡。</td><td>市區早午餐</td></tr>
            <tr><td>海玥咖啡廳 / 藍色海灣</td><td>180 度海景＋月亮鞦韆（海玥可刷卡、有停車場）；藍色海灣直達沙灘。</td><td>藍色海灣僅收現金</td></tr>
            <tr><td>東河包子 / 都蘭糖廠點心</td><td>剛出爐肉包、酸菜包，搭配都蘭新東糖廠散步。</td><td>台 11 線東海岸點心</td></tr>
            <tr><td>黑松羊肉爐</td><td>藥膳羊肉爐配乾麵線、炒山蘇，冬夜泡湯後暖身首選。</td><td><span class="badge-rose">僅收現金</span> ｜ 建議 17:30 前到</td></tr>
            <tr><td>岸站咖啡 / 猴區廚房</td><td>岸站推燉飯與紅烏龍披薩（僅收現金）；猴區推脆皮烘烤雞（需訂位）。</td><td>皆附設免費停車場</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <article class="day-card avoid-break">
      <div class="day-header">
        <h3>Day 3｜12/27 (日) 太平洋日出・伴手禮採買與滿電歸途</h3>
        <span class="tag">下午 13:00 錯峰北返台中太平</span>
      </div>
      <div class="sched-row">
        <div class="time-col">07:30 – 10:00</div>
        <div class="detail-col">
          <strong>太平洋日出 ＆ 在地傳統早餐</strong>
          <p>若停加路蘭可直接看日出；整理車鋪後回市區吃「明奎早餐店」（煉乳法式吐司）或「早點大王」（燒餅油條）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">10:30 – 12:30</div>
        <div class="detail-col">
          <strong>伴手禮一次買齊 ＆ 輕鬆午餐</strong>
          <p>採買青澤琪瑪酥、陳記麻糬、楊記家傳地瓜酥、大目釋迦與鹿野紅烏龍茶，中午吃頓輕鬆午餐。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">13:00</div>
        <div class="detail-col">
          <strong>走南迴北返台中太平</strong>
          <p>趁週日下午連假最大波車潮前上台 9 線走南迴接國道 3 號；回程可順停<strong>全國特急電南州站</strong>（週日全天同享 <span class="badge-mint">NT$5.9/度</span>）補電 15 分鐘兼休息上廁所，晚間返抵太平。</p>
        </div>
      </div>

      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/27 (日) 早餐與返程午餐推薦</div>
        <table class="food-table">
          <thead>
            <tr><th>店家名稱</th><th>推薦品項與重點</th><th>提醒 / 特色</th></tr>
          </thead>
          <tbody>
            <tr><td>明奎早餐店 / 早點大王</td><td>煉乳法式吐司或現烤燒餅油條配豆漿。</td><td>市區傳統早餐 ｜ 僅收現金</td></tr>
            <tr><td>客來吃樂 / 林家臭豆腐</td><td>大腸蚵仔麵線配綠豆蒜「一鹹一甜」，或酥脆臭豆腐配泡菜。</td><td>市區午餐</td></tr>
            <tr><td>鼎倫牛肉麵（金崙車站旁）</td><td>紅燒牛肉麵配特製辣榨菜與滷味，走南迴順路吃。</td><td>11:00–14:15 ｜ 太麻里金崙</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <h2 class="sec-title page-break">補電站點、溫泉澡點與必帶物品清單</h2>

    <div class="two-col avoid-break">
      <div class="info-panel">
        <h4>⚡ 沿線 CCS2 快充站點（皆免轉接頭）</h4>
        <ul>
          <li><strong>全國特急電 南州站</strong>：屏東縣南州鄉勝利路 38-6 號（平日 21:00–15:00 及假日全天 NT$5.9/度）。</li>
          <li><strong>太麻里全聯 Tesla 超充</strong>：台東縣太麻里外環路 190 號（離峰 22:00–07:00 NT$6.0/度）。</li>
          <li><strong>娜路彎大酒店 Tesla 超充</strong>：台東縣台東市連航路 66 號（室外好停）。</li>
          <li><strong>EVOASIS 台東桂田喜來登超充站</strong>：台東縣台東市正氣路 316 號（正市區備用）。</li>
        </ul>
      </div>

      <div class="info-panel">
        <h4>🛁 三晚沐浴與車宿重點</h4>
        <ul>
          <li><strong>Night 1 (12/24)：</strong>太平家中洗好澡 ➔ 南州補電 ➔ 枋寮漁港 / 品味軒車宿。</li>
          <li><strong>Night 2 (12/25)：</strong>真善居民宿洗澡（NT$100/人）或知本忠義堂泡湯 ➔ 娜路彎超充 ➔ 海濱公園 / 利嘉林道車宿。</li>
          <li><strong>Night 3 (12/26)：</strong>知本忠義堂（NT$200/40分）或東遊季泡湯兼洗澡 ➔ 太麻里超充 ➔ 忠義堂 / 加路蘭車宿。</li>
        </ul>
      </div>
    </div>

    <div class="info-panel avoid-break">
      <h4>🎒 記得要攜帶的東西（行前必檢核）</h4>
      <div class="two-col">
        <ul>
          <li><strong>車輛與車宿裝備：</strong>Model Y 平整化床墊、雙人羽絨被與枕頭、前後擋＋四窗＋天窗遮光簾、車窗通風網／晴雨窗（開微縫防結露）。</li>
          <li><strong>充電與支付工具：</strong>「全國特急電 App」與「EVOASIS App」及信用卡、<strong>充足 10 元硬幣</strong>（湯屋投幣吹風機必備）、<strong>百元與千元現鈔</strong>（潮州宵夜、藍色海灣、黑松羊肉爐、岸站咖啡僅收現金）。</li>
        </ul>
        <ul>
          <li><strong>個人衣物與盥洗：</strong>防風厚外套（海邊與知本夜間溫差大）、保暖睡衣、隨身盥洗籃（洗髮精、沐浴乳、牙刷、快乾毛巾、拖鞋）。</li>
          <li><strong>休息與旅途備品：</strong>眼罩與耳塞（停休息站或海邊防燈光與車聲）、保溫瓶／飲用水、濕紙巾與車用垃圾袋、身分證與駕照。</li>
        </ul>
      </div>
    </div>

    <div class="footer-note">
      2026 台東聖誕溫泉慢活・Model Y 四天三夜私人旅行手冊 ｜ 建議出發前再次確認各餐廳連假訂位與營業時間
    </div>
  </div>

</body>
</html>
等你存好 PDF 看完後，我們再來討論還有哪些想加入或調整的細節！


下面是請CHATGPT幫你修改的你覺得哪裡可以改的更好?







<!DOCTYPE html>

<html lang="zh-TW">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />

<title>2026 聖誕・台東山海慢活｜Model Y 四天三夜私人旅行手冊</title>

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@600;700&display=swap" rel="stylesheet">

<style>

:root {

--bg-deep: #060b14;

--bg-mid: #0d172a;

--card-bg: rgba(17, 26, 46, 0.76);

--card-border: rgba(212, 175, 55, 0.22);

--card-border-subtle: rgba(148, 163, 184, 0.18);

--text-primary: #f8fafc;

--text-secondary: #cbd5e1;

--text-muted: #94a3b8;

--gold: #e6c27a;

--gold-bright: #fde047;

--xmas-red: #be123c;

--xmas-rose: #fda4af;

--ice-blue: #7dd3fc;

--emerald: #34d399;

}



{ box-sizing: border-box; margin: 0; padding: 0; }


body {

font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;

background: radial-gradient(circle at 50% 0%, #172554 0%, #090f1d 55%, #04070d 100%);

background-attachment: fixed;

color: var(--text-primary);

line-height: 1.68;

padding-bottom: 130px;

min-height: 100vh;

overflow-x: hidden;

position: relative;

-webkit-font-smoothing: antialiased;

}



/* 背景夜景與聖誕樹剪影層 */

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

radial-gradient(1.5px 1.5px at 12% 10%, rgba(255,255,255,0.9), transparent),

radial-gradient(2px 2px at 28% 6%, rgba(253,224,71,0.85), transparent),

radial-gradient(1.2px 1.2px at 45% 15%, rgba(255,255,255,0.8), transparent),

radial-gradient(2px 2px at 67% 9%, rgba(186,230,253,0.9), transparent),

radial-gradient(1.5px 1.5px at 84% 18%, rgba(255,255,255,0.85), transparent),

radial-gradient(1.2px 1.2px at 18% 26%, rgba(253,224,71,0.7), transparent),

radial-gradient(1.5px 1.5px at 74% 28%, rgba(255,255,255,0.75), transparent),

radial-gradient(1px 1px at 91% 34%, rgba(255,255,255,0.7), transparent);

animation: starTwinkle 5s ease-in-out infinite alternate;

}



@keyframes starTwinkle {

0% { opacity: 0.45; }

100% { opacity: 0.95; }

}



.moon {

position: absolute;

top: 32px;

right: 8%;

width: 48px;

height: 48px;

border-radius: 50%;

background: radial-gradient(circle at 35% 35%, #fefce8 10%, #fde047 55%, rgba(253, 224, 71, 0) 100%);

box-shadow: 0 0 40px rgba(253, 224, 71, 0.35);

opacity: 0.85;

}



.xmas-horizon-svg {

position: absolute;

bottom: 0;

left: 50%;

transform: translateX(-50%);

width: 100%;

min-width: 820px;

max-width: 1500px;

height: auto;

opacity: 0.92;

}



.bulb {

animation: bulbPulse 2.4s ease-in-out infinite alternate;

}

.bulb.b2 { animation-delay: 0.8s; }

.bulb.b3 { animation-delay: 1.6s; }



@keyframes bulbPulse {

0% { opacity: 0.35; }

100% { opacity: 1; }

}



#snowCanvas {

position: fixed;

inset: 0;

width: 100%;

height: 100%;

z-index: 25;

pointer-events: none;

}



/* 雜誌封面式頁首 */

header, .main-container {

position: relative;

z-index: 5;

}



header {

padding: 36px 20px 26px;

text-align: center;

background: linear-gradient(180deg, rgba(6, 11, 20, 0.82) 0%, rgba(6, 11, 20, 0.25) 100%);

border-bottom: 1px solid var(--card-border);

backdrop-filter: blur(8px);

-webkit-backdrop-filter: blur(8px);

}



.edition-tag {

display: inline-block;

font-size: 0.72rem;

letter-spacing: 2.5px;

text-transform: uppercase;

color: var(--gold);

border: 1px solid rgba(230, 194, 122, 0.45);

padding: 3px 12px;

border-radius: 999px;

margin-bottom: 10px;

background: rgba(230, 194, 122, 0.08);

}



header h1 {

font-family: 'Noto Serif TC', serif;

font-size: 1.6rem;

font-weight: 700;

letter-spacing: 1px;

color: #fff;

margin-bottom: 6px;

text-shadow: 0 2px 14px rgba(0, 0, 0, 0.75);

}



.subtitle {

color: var(--text-secondary);

font-size: 0.88rem;

letter-spacing: 0.5px;

}



/* 倒數計時器條 */

.countdown-bar {

display: inline-flex;

align-items: center;

gap: 10px;

margin-top: 14px;

padding: 6px 16px;

border-radius: 999px;

background: rgba(15, 23, 42, 0.75);

border: 1px solid rgba(230, 194, 122, 0.3);

font-size: 0.8rem;

color: var(--gold);

}



.countdown-bar strong {

font-variant-numeric: tabular-nums;

color: #fff;

font-weight: 600;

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

padding: 4px 11px;

border-radius: 6px;

background: rgba(30, 41, 59, 0.7);

border: 1px solid var(--card-border-subtle);

color: var(--text-secondary);

}



.meta-pill.highlight-pill {

border-color: rgba(244, 63, 94, 0.45);

color: var(--xmas-rose);

background: rgba(190, 18, 60, 0.18);

}



/* 主容器 */

.main-container {

max-width: 840px;

margin: 0 auto;

padding: 16px;

}



/* 置頂導覽分頁 */

.nav-dock {

display: grid;

grid-template-columns: repeat(4, 1fr);

gap: 6px;

position: sticky;

top: 8px;

z-index: 20;

background: rgba(10, 16, 30, 0.88);

backdrop-filter: blur(14px);

-webkit-backdrop-filter: blur(14px);

padding: 6px;

border-radius: 14px;

border: 1px solid var(--card-border);

box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);

margin-bottom: 20px;

}



.nav-btn {

background: transparent;

border: none;

color: var(--text-muted);

padding: 10px 4px;

border-radius: 10px;

font-size: 0.86rem;

font-weight: 500;

cursor: pointer;

transition: all 0.22s ease;

-webkit-tap-highlight-color: transparent;

}



.nav-btn.active {

background: linear-gradient(135deg, #e6c27a 0%, #c59b48 100%);

color: #090d16;

font-weight: 700;

box-shadow: 0 2px 10px rgba(230, 194, 122, 0.35);

}



.view-section { display: none; }

.view-section.active {

display: block;

animation: pageReveal 0.3s cubic-bezier(0.16, 1, 0.3, 1);

}



@keyframes pageReveal {

from { opacity: 0; transform: translateY(6px); }

to { opacity: 1; transform: translateY(0); }

}



/* 日期與餐期膠囊選單 */

.pill-scroller {

display: flex;

gap: 8px;

overflow-x: auto;

padding-bottom: 8px;

margin-bottom: 16px;

scrollbar-width: none;

}

.pill-scroller::-webkit-scrollbar { display: none; }



.sub-pill {

background: rgba(17, 26, 46, 0.8);

color: var(--text-secondary);

border: 1px solid var(--card-border-subtle);

padding: 8px 15px;

border-radius: 999px;

font-size: 0.84rem;

white-space: nowrap;

cursor: pointer;

transition: all 0.2s;

-webkit-tap-highlight-color: transparent;

}



.sub-pill.active {

background: linear-gradient(135deg, #be123c 0%, #9f1239 100%);

border-color: rgba(253, 164, 175, 0.5);

color: #fff;

font-weight: 600;

box-shadow: 0 4px 12px rgba(190, 18, 60, 0.4);

}



/* 章節標題 */

.chapter-header {

margin-bottom: 16px;

padding: 14px 16px;

border-radius: 12px;

background: linear-gradient(90deg, rgba(230, 194, 122, 0.14) 0%, rgba(17, 26, 46, 0.4) 100%);

border-left: 3px solid var(--gold);

}



.chapter-header h2 {

font-family: 'Noto Serif TC', serif;

font-size: 1.18rem;

color: var(--gold);

margin-bottom: 2px;

}



.chapter-header p {

font-size: 0.82rem;

color: var(--text-secondary);

}



.section-divider-title {

font-family: 'Noto Serif TC', serif;

font-size: 1.08rem;

color: var(--ice-blue);

margin: 26px 0 14px;

padding-left: 12px;

border-left: 3px solid var(--ice-blue);

display: flex;

align-items: center;

gap: 8px;

}



/* 時間軸卡片 */

.timeline {

position: relative;

padding-left: 16px;

border-left: 1px solid rgba(230, 194, 122, 0.28);

margin-left: 6px;

}



.stop-card {

position: relative;

background: var(--card-bg);

backdrop-filter: blur(10px);

-webkit-backdrop-filter: blur(10px);

border: 1px solid var(--card-border-subtle);

border-radius: 14px;

padding: 16px 18px;

margin-bottom: 14px;

box-shadow: 0 6px 20px rgba(0, 0, 0, 0.32);

}



.stop-card::before {

content: "";

position: absolute;

left: -21px;

top: 22px;

width: 9px;

height: 9px;

border-radius: 50%;

background: var(--gold);

box-shadow: 0 0 8px var(--gold);

}



.stop-top {

display: flex;

justify-content: space-between;

align-items: center;

margin-bottom: 6px;

gap: 8px;

}



.time-badge {

font-size: 0.8rem;

font-weight: 700;

color: var(--gold);

background: rgba(230, 194, 122, 0.14);

padding: 2px 9px;

border-radius: 6px;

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

margin-bottom: 6px;

}



.stop-card p, .stop-card ul {

font-size: 0.9rem;

color: var(--text-secondary);

}



.stop-card ul {

padding-left: 18px;

margin-top: 6px;

}



.stop-card li { margin-bottom: 4px; }



.ev-tip {

margin-top: 10px;

padding: 8px 12px;

border-radius: 8px;

background: rgba(56, 189, 248, 0.1);

border: 1px solid rgba(56, 189, 248, 0.25);

font-size: 0.83rem;

color: #bae6fd;

}



.action-row {

margin-top: 12px;

display: flex;

flex-wrap: wrap;

gap: 8px;

}



.nav-link-btn {

display: inline-flex;

align-items: center;

gap: 5px;

padding: 5px 12px;

border-radius: 8px;

font-size: 0.8rem;

font-weight: 500;

text-decoration: none;

color: #6ee7b7;

background: rgba(16, 185, 129, 0.14);

border: 1px solid rgba(52, 211, 153, 0.35);

transition: background 0.2s;

}



.nav-link-btn:active {

background: rgba(16, 185, 129, 0.28);

}



/* 美食卡片網格 */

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

backdrop-filter: blur(10px);

-webkit-backdrop-filter: blur(10px);

border: 1px solid var(--card-border-subtle);

border-radius: 14px;

padding: 15px 16px;

display: flex;

flex-direction: column;

justify-content: space-between;

box-shadow: 0 6px 20px rgba(0, 0, 0, 0.28);

}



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

padding: 2px 8px;

border-radius: 6px;

background: rgba(230, 194, 122, 0.15);

color: var(--gold);

white-space: nowrap;

}



.food-desc {

font-size: 0.85rem;

color: var(--text-secondary);

margin-bottom: 10px;

}



.food-note {

font-size: 0.78rem;

color: var(--xmas-rose);

margin-bottom: 10px;

font-weight: 500;

}



/* 補電與澡點總覽卡片 */

.panel-card {

background: var(--card-bg);

backdrop-filter: blur(10px);

-webkit-backdrop-filter: blur(10px);

border: 1px solid var(--card-border);

border-radius: 14px;

padding: 18px;

margin-bottom: 16px;

box-shadow: 0 6px 20px rgba(0, 0, 0, 0.32);

}



.panel-card h3 {

font-family: 'Noto Serif TC', serif;

font-size: 1.08rem;

color: var(--gold);

margin-bottom: 12px;

padding-bottom: 8px;

border-bottom: 1px solid var(--card-border-subtle);

}



.night-block {

padding: 12px 0;

border-bottom: 1px solid var(--card-border-subtle);

font-size: 0.9rem;

}

.night-block:last-child { border-bottom: none; padding-bottom: 0; }

.night-block:first-of-type { padding-top: 2px; }



.night-title {

font-weight: 700;

color: #fff;

margin-bottom: 4px;

display: flex;

justify-content: space-between;

}



.soc-pill {

font-size: 0.74rem;

color: var(--emerald);

background: rgba(16, 185, 129, 0.14);

padding: 1px 8px;

border-radius: 999px;

}



/* 清單與隨手筆記 */

.check-row {

display: flex;

align-items: flex-start;

gap: 12px;

background: var(--card-bg);

backdrop-filter: blur(8px);

border: 1px solid var(--card-border-subtle);

padding: 13px 15px;

border-radius: 12px;

margin-bottom: 9px;

cursor: pointer;

transition: border-color 0.2s;

}



.check-row input {

margin-top: 4px;

width: 18px;

height: 18px;

accent-color: var(--gold);

flex-shrink: 0;

}



.check-row.checked {

opacity: 0.6;

}



.check-row.checked span {

text-decoration: line-through;

color: var(--text-muted);

}



.memo-box {

width: 100%;

min-height: 120px;

background: rgba(9, 14, 26, 0.85);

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


/* ===== PIIN JEN 個人風格升級：旅行雜誌 × 夜色金箔 ===== */

:root {

--bg-deep:#07111d; --bg-mid:#102338;

--card-bg:rgba(15,31,48,.82);

--card-border:rgba(226,190,115,.30);

--gold:#edcc8c; --gold-bright:#ffe7ad;

--ice-blue:#9bdcf0; --emerald:#69dfb0;

}

body {

background:

radial-gradient(ellipse at 50% -8%, rgba(38,91,116,.42), transparent 42%),

radial-gradient(ellipse at 100% 45%, rgba(139,91,55,.10), transparent 35%),

linear-gradient(160deg,#07111d 0%,#0b1928 48%,#050b13 100%);

letter-spacing:.01em;

}

header {

padding:48px 18px 34px;

background:linear-gradient(180deg,rgba(5,13,23,.94),rgba(5,13,23,.48));

border-bottom:1px solid rgba(237,204,140,.35);

}

.edition-tag { letter-spacing:3px; padding:6px 15px; }

header h1 {

font-size:clamp(1.65rem,5vw,2.35rem);

line-height:1.4; letter-spacing:2px;

background:linear-gradient(110deg,#fff8e8 12%,#edcc8c 52%,#fff 88%);

-webkit-background-clip:text; background-clip:text; color:transparent;

text-shadow:none;

}

.subtitle { line-height:1.9; }

.countdown-bar {

padding:9px 18px; margin-top:18px;

box-shadow:0 8px 28px rgba(0,0,0,.24);

}

.meta-pill { padding:6px 12px; border-radius:999px; }

.main-container { max-width:900px; padding:16px 15px 40px; }

.nav-dock {

top:7px; gap:5px; padding:7px;

background:rgba(7,17,29,.92);

border:1px solid rgba(237,204,140,.28);

box-shadow:0 12px 32px rgba(0,0,0,.42);

}

.nav-btn { padding:12px 3px; font-size:.84rem; }

.nav-btn.active {

background:linear-gradient(135deg,#f2d69c,#c69b55);

box-shadow:0 5px 16px rgba(198,155,85,.25);

}

.sub-pill { padding:9px 16px; }

.chapter-header {

padding:18px 18px; border-radius:15px;

background:linear-gradient(110deg,rgba(237,204,140,.16),rgba(18,42,61,.52));

border:1px solid rgba(237,204,140,.13);

border-left:4px solid var(--gold);

}

.chapter-header h2 { font-size:1.22rem; line-height:1.55; }

.stop-card,.food-card,.panel-card {

border-color:rgba(185,205,218,.18);

background:linear-gradient(145deg,rgba(20,43,62,.91),rgba(10,23,37,.88));

box-shadow:0 12px 28px rgba(0,0,0,.25),inset 0 1px 0 rgba(255,255,255,.035);

transition:transform .2s ease,border-color .2s ease,box-shadow .2s ease;

}

.stop-card { padding:18px 18px 17px; border-radius:17px; }

.stop-card:has(.stop-done-toggle.is-done) {

border-color:rgba(105,223,176,.5);

background:linear-gradient(145deg,rgba(17,55,53,.84),rgba(10,29,38,.9));

}

.stop-card h3 { font-size:1.08rem; line-height:1.55; }

.time-badge { padding:4px 11px; border-radius:999px; }

.spot-type { text-align:right; }

.ev-tip {

border-radius:11px; padding:10px 13px;

background:rgba(56,189,248,.09);

}

.nav-link-btn {

padding:8px 13px; border-radius:999px;

background:rgba(16,185,129,.12);

}

.food-card { border-radius:16px; min-height:160px; }

.food-badge { border-radius:999px; padding:4px 10px; }

.panel-card { border-radius:17px; }

.check-row { border-radius:14px; padding:15px; }

.memo-box { border-radius:14px; }

.dashboard {

margin:0 0 18px; padding:18px;

border:1px solid rgba(237,204,140,.30); border-radius:18px;

background:linear-gradient(135deg,rgba(24,48,65,.92),rgba(10,22,36,.94));

box-shadow:0 14px 32px rgba(0,0,0,.28);

}

.dashboard-kicker { color:var(--gold); font-size:.72rem; letter-spacing:2px; font-weight:700; }

.dashboard-title { margin:4px 0 12px; font-family:'Noto Serif TC',serif; font-size:1.18rem; }

.dashboard-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:8px; }

.dash-stat {

padding:11px 8px; text-align:center; border-radius:12px;

background:rgba(255,255,255,.045); border:1px solid rgba(255,255,255,.08);

}

.dash-stat strong { display:block; color:var(--gold-bright); font-size:1.15rem; }

.dash-stat span { color:var(--text-muted); font-size:.72rem; }

.progress-head { display:flex; justify-content:space-between; gap:10px; margin:15px 0 7px; font-size:.8rem; color:var(--text-secondary); }

.progress-track { height:8px; border-radius:99px; background:rgba(255,255,255,.10); overflow:hidden; }

.progress-fill { width:0%; height:100%; border-radius:99px; background:linear-gradient(90deg,#6edbb1,#edcc8c); transition:width .25s ease; }

.stop-done-toggle {

margin-top:12px; display:inline-flex; align-items:center; gap:7px;

border:1px solid rgba(105,223,176,.34); border-radius:999px;

padding:7px 12px; color:#8ce8c4; background:rgba(16,185,129,.09);

font:inherit; font-size:.78rem; cursor:pointer;

}

.stop-done-toggle.is-done { color:#061b16; background:#78ddb5; border-color:#78ddb5; font-weight:700; }

.stop-done-toggle:focus-visible,.nav-btn:focus-visible,.sub-pill:focus-visible,.nav-link-btn:focus-visible {

outline:2px solid var(--gold-bright); outline-offset:3px;

}

.top-button {

position:fixed; right:15px; bottom:18px; z-index:30;

width:46px; height:46px; border:1px solid rgba(237,204,140,.5);

border-radius:50%; background:rgba(9,24,38,.92); color:var(--gold);

font-size:1.1rem; box-shadow:0 8px 22px rgba(0,0,0,.35); cursor:pointer;

}

@media(max-width:480px) {

header { padding:38px 14px 26px; }

.main-container { padding:12px 11px 34px; }

.nav-btn { font-size:.77rem; padding:11px 2px; }

.stop-card { padding:15px 14px; }

.dashboard { padding:15px; }

.dash-stat strong { font-size:1.05rem; }

.spot-type { font-size:.68rem; }

}

@media(prefers-reduced-motion:reduce) {

*,*::before,*::after { animation-duration:.01ms!important; animation-iteration-count:1!important; scroll-behavior:auto!important; transition-duration:.01ms!important; }

#snowCanvas { display:none; }

}




/* ===== 高級電影感底圖：台東聖誕海岸夜景（圖片已內嵌，單一 HTML 即可使用） ===== */

body {

background-color:#06111f;

background-image:

linear-gradient(180deg, rgba(3,10,20,.50) 0%, rgba(4,13,25,.68) 48%, rgba(3,9,17,.86) 100%),

url("data:image/webp;base64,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

這份版本保留了原本的聖誕夜景、金色卡片與互動功能，但從實際車宿體驗、行程動線與程式碼品質來看，還有幾個很值得再精修的地方：

1. 程式碼與細節小 Bug
CSS 語法筆誤：樣式開頭出現 - { box-sizing: border-box; ... }（少了 *），這會讓整段重置樣式失效，建議改回 * { box-sizing: border-box; margin: 0; padding: 0; }。

底圖內嵌的體積與載入：目前 body 的 background-image 塞了很長一段 Base64 WebP 字串，雖然單檔離線可用，但會讓檔案變得很肥大、編輯或複製時也容易誤刪；若改用純 CSS 漸層＋星光／聖誕剪影（或外部圖檔），檔案會乾淨很多。

2. Model Y 車宿與聖誕行程動線
Day 0 宵夜與快充順序：20:40 進潮州外帶、21:05 到南州離峰充電很順，但建議特別提醒先確認宵夜取餐時間，避免食物在車上放太久冷掉；另外 12 月底南迴與海岸夜間偏涼，除了「露營模式 22°C」，也可以補充「防結露／通風小技巧」與「備用車宿點」（例如遇到熱門車位滿位或風大時的替代方案）。

Day 1 聖誕節（12/25）步調：白天排了華源海灣、海癒小村、市區午餐、下午咖啡廳補眠、傍晚洗澡、晚上逛鐵花村／微光集／波浪屋＋縣府與議會聖誕燈區，還要再去娜路彎超充與海濱公園車宿。12/25 又是聖誕節，餐廳與熱門燈區人潮會比平常多，建議把「訂位與候位備案」跟「燈區停留時間上限」寫得更彈性，才不會整天都在趕場。

Day 2 知本泡湯與晚餐銜接：16:30～18:30 泡湯、18:30～20:00 吃晚餐、20:30 去太麻里超充。若選擇知本忠義堂雙人湯屋（40 分鐘）加上排隊與吹頭髮，實際離開可能接近 18:00，建議把「黑松羊肉爐（17:30 前建議到）」與「泡湯時間」的先後順序微調，或標註「若晚到改吃岸站咖啡／市區晚餐」會更貼近真實狀況。

3. 資訊呈現與閱讀體驗
行程與美食分散：這份 HTML 維持了原本的分頁／卡片架構，但看行程時還要切分頁或往下翻找美食與補電澡點；若在「每日行程」裡直接把當日三餐／宵夜與當晚補電澡點做成精簡摘要卡，出發前或旅途中用手機單手滑會更直覺。

「記得要攜帶的東西」可再細分：目前攜帶清單偏精簡，若能加上「證件與緊急備品（胎壓偵測/急救包/雨具）」以及「現金與 10 元硬幣建議準備額度」，行前打包會更安心。

如果你想要，我可以幫你把上面這些建議直接整合進一版乾淨、無 CSS 筆誤、動線更順、且攜帶清單更完整的 HTML（或同時保留一鍵存 PDF 的版面）。你希望先針對哪一塊調整？


那改給我看看

這版已經把前面提到的三個重點全部優化完畢，並維持單一 HTML 檔直接存 PDF 的設計：

修正 CSS 與程式碼品質：修正了原本開頭 - { ... } 的語法筆誤，移除冗長的 Base64 底圖字串，改用輕量乾淨的深藍夜色與金箔漸層排版，開啟與列印速度更快、檔案更好維護。

微調真實動線與彈性提醒：

Day 0 補上南州充電前先確認取餐時間、防結露微縫通風與備用泊點提醒。

Day 1（12/25 聖誕節） 加上人潮尖峰彈性緩衝與候位備案，避免整天趕場。

Day 2（12/26 知本溫泉） 把泡湯與黑松羊肉爐的先後順序理順（建議先吃或 17:30 前到，或晚到改吃岸站咖啡／猴區廚房），更貼近實際現場節奏。

擴充「記得要攜帶的東西」：細分成 車宿裝備、充電與現金硬幣（含建議金額）、衣物盥洗、休息與緊急備品 四大類，並附上勾選方框，印出來也能直接打勾核對。

使用方式
將下方程式碼存成 台東2026聖誕車宿手冊_精修版.html，用瀏覽器打開後點擊右上角 「🖨️ 儲存 / 列印 PDF」（或按 Ctrl+P / Cmd+P），目的端選 「另存為 PDF」 即可。

HTML

<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>2026 聖誕・台東山海慢活｜Model Y 四天三夜私人旅行手冊（精修 PDF 版）</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&family=Noto+Serif+TC:wght@600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #07111d;
      --bg-mid: #102338;
      --card-bg: #112236;
      --card-soft: #172e47;
      --border-gold: #d7b46a;
      --border-subtle: #29415c;
      --text-main: #f8fafc;
      --text-sub: #cbd5e1;
      --text-muted: #94a3b8;
      --gold: #e8c782;
      --rose: #fda4af;
      --ice: #9bdcf0;
      --mint: #69dfb0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-print-color-adjust: exact !important;
      print-color-adjust: exact !important;
    }

    @page {
      size: A4 portrait;
      margin: 13mm 12mm 14mm 12mm;
    }

    body {
      font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at 50% 0%, #152b47 0%, #07111d 55%, #050b13 100%);
      color: var(--text-main);
      line-height: 1.62;
      font-size: 9.6pt;
    }

    .print-toolbar {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(7, 17, 29, 0.96);
      border-bottom: 1px solid rgba(232, 199, 130, 0.35);
      padding: 10px 18px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .print-toolbar .tip {
      font-size: 0.85rem;
      color: var(--text-sub);
    }

    .print-btn {
      background: linear-gradient(135deg, #f2d69c, #c69b55);
      color: #07111d;
      border: none;
      border-radius: 999px;
      padding: 8px 18px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
    }

    @media print {
      .print-toolbar { display: none !important; }
      body { background: #07111d !important; font-size: 9.1pt; }
      .page-break { page-break-before: always; break-before: page; }
      .avoid-break { page-break-inside: avoid; break-inside: avoid; }
    }

    .handbook-wrap {
      max-width: 820px;
      margin: 0 auto;
      padding: 16px 14px 36px;
    }

    .cover-banner {
      background: linear-gradient(145deg, #132942 0%, #0b1828 60%, #1d182d 100%);
      border: 1.5px solid var(--border-gold);
      border-radius: 16px;
      padding: 22px 24px 18px;
      margin-bottom: 14px;
    }

    .kicker {
      display: inline-block;
      font-size: 0.7rem;
      letter-spacing: 2.5px;
      color: var(--gold);
      border: 1px solid rgba(232, 199, 130, 0.45);
      padding: 2px 12px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    .cover-banner h1 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.6rem;
      color: #fff8e8;
      letter-spacing: 1px;
      margin-bottom: 4px;
    }

    .cover-sub {
      color: var(--text-sub);
      font-size: 0.88rem;
      margin-bottom: 12px;
    }

    .summary-strip {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .summary-cell {
      background: rgba(7, 17, 29, 0.72);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 8px 10px;
      text-align: center;
    }

    .summary-cell strong {
      display: block;
      color: var(--gold);
      font-size: 0.9rem;
    }

    .summary-cell span {
      font-size: 0.72rem;
      color: var(--text-muted);
    }

    .sec-title {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.12rem;
      color: var(--gold);
      border-left: 4px solid var(--gold);
      padding-left: 10px;
      margin: 16px 0 10px;
    }

    .day-card {
      background: var(--card-bg);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 14px 16px;
      margin-bottom: 13px;
    }

    .day-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 6px;
      margin-bottom: 9px;
      gap: 10px;
    }

    .day-header h3 {
      font-family: 'Noto Serif TC', serif;
      font-size: 1.03rem;
      color: var(--gold);
    }

    .day-header .tag {
      font-size: 0.74rem;
      color: var(--rose);
      white-space: nowrap;
    }

    .sched-row {
      display: grid;
      grid-template-columns: 92px 1fr;
      gap: 10px;
      padding: 5px 0;
      border-bottom: 1px dashed rgba(148, 163, 184, 0.2);
    }

    .sched-row:last-of-type { border-bottom: none; }

    .time-col {
      font-weight: 700;
      color: var(--ice);
      font-size: 0.84rem;
    }

    .detail-col strong { color: #fff; }

    .detail-col p {
      color: var(--text-sub);
      font-size: 0.85rem;
      margin-top: 2px;
    }

    .tip-strip {
      margin-top: 8px;
      padding: 7px 11px;
      border-radius: 8px;
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.26);
      font-size: 0.8rem;
      color: #bae6fd;
    }

    .food-mini-box {
      margin-top: 9px;
      background: var(--card-soft);
      border: 1px solid rgba(232, 199, 130, 0.26);
      border-radius: 10px;
      padding: 9px 11px;
    }

    .food-mini-box .f-head {
      font-size: 0.82rem;
      font-weight: 700;
      color: var(--gold);
      margin-bottom: 5px;
    }

    .food-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.81rem;
    }

    .food-table th {
      text-align: left;
      color: var(--ice);
      border-bottom: 1px solid var(--border-subtle);
      padding: 4px 6px;
    }

    .food-table td {
      padding: 4px 6px;
      border-bottom: 1px solid rgba(148, 163, 184, 0.15);
      color: var(--text-sub);
      vertical-align: top;
    }

    .food-table td:first-child {
      color: #fff;
      font-weight: 600;
      width: 28%;
    }

    .two-col {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 11px;
    }

    .info-panel {
      background: var(--card-bg);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 11px;
    }

    .info-panel h4 {
      color: var(--gold);
      font-size: 0.92rem;
      margin-bottom: 7px;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 4px;
    }

    .info-panel li {
      font-size: 0.82rem;
      color: var(--text-sub);
      margin-bottom: 4px;
      list-style: none;
    }

    .info-panel ul.bullets li {
      list-style: disc;
      margin-left: 16px;
    }

    .chk-box {
      display: inline-block;
      width: 12px;
      height: 12px;
      border: 1.4px solid var(--gold);
      border-radius: 3px;
      margin-right: 7px;
      vertical-align: -1px;
    }

    .badge-mint { color: var(--mint); font-weight: 600; }
    .badge-rose { color: var(--rose); font-weight: 600; }

    .footer-note {
      margin-top: 14px;
      text-align: center;
      font-size: 0.76rem;
      color: var(--text-muted);
      border-top: 1px solid var(--border-subtle);
      padding-top: 9px;
    }

    @media (max-width: 640px) {
      .summary-strip { grid-template-columns: repeat(2, 1fr); }
      .two-col { grid-template-columns: 1fr; }
      .sched-row { grid-template-columns: 1fr; gap: 2px; }
    }
  </style>
</head>
<body>

  <div class="print-toolbar">
    <span class="tip">📄 精修版：已修正語法、優化聖誕與泡湯動線，按右側按鈕「另存為 PDF」即可存檔。</span>
    <button type="button" class="print-btn" onclick="window.print()">🖨️ 儲存 / 列印 PDF</button>
  </div>

  <div class="handbook-wrap">
    <!-- 封面 -->
    <header class="cover-banner avoid-break">
      <div class="kicker">PRIVATE TRAVEL HANDBOOK · WINTER 2026</div>
      <h1>台東聖誕溫泉慢活・Model Y 四天三夜全車宿手冊</h1>
      <p class="cover-sub">2026/12/24 (四) 18:30 台中太平啟程 ➔ 12/27 (日) 滿電返程</p>
      <div class="summary-strip">
        <div class="summary-cell"><strong>4 天 3 夜</strong><span>12/24 – 12/27</span></div>
        <div class="summary-cell"><strong>Tesla Model Y</strong><span>CCS2 離峰補電</span></div>
        <div class="summary-cell"><strong>3 晚免費車宿</strong><span>海景 / 山林 / 溫泉</span></div>
        <div class="summary-cell"><strong>聖誕 × 溫泉</strong><span>燈飾巡禮 × 暖湯</span></div>
      </div>
    </header>

    <h2 class="sec-title">每日行程與當日美食摘要</h2>

    <!-- Day 0 -->
    <article class="day-card avoid-break">
      <div class="day-header">
        <h3>Day 0｜12/24 (四) 平安夜南下・潮州宵夜與離峰快充</h3>
        <span class="tag">Night 1 車宿：枋寮漁港 / 品味軒</span>
      </div>
      <div class="sched-row">
        <div class="time-col">18:30</div>
        <div class="detail-col">
          <strong>台中太平在家洗好澡・滿電啟程</strong>
          <p>出發前梳洗完畢，電量充至 90%～100%；走台 74 線接國道 3 號南下（純車程約 2.5 小時）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">20:40 – 20:55</div>
        <div class="detail-col">
          <strong>潮州交流道順路外帶宵夜</strong>
          <p>下國道 3 號潮州交流道進市區外帶熱食（皆僅收現金）；建議提前電話或確認現場取餐時間，避免食物放涼。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">21:05 – 21:30</div>
        <div class="detail-col">
          <strong>全國特急電（南州站）離峰補電＋車上吃宵夜</strong>
          <p>務必等 <strong>21:00 後</strong>插槍，享平日離峰每度 <span class="badge-mint">NT$5.9</span>，CCS2 免轉接頭充至 85%～90%。旁邊 7-11 約 23:00 打烊，順買隔日飲水與零食。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">21:50</div>
        <div class="detail-col">
          <strong>進場免費車宿</strong>
          <p>首選<strong>枋寮漁港停車場</strong>（安靜＋公廁）；若遇滿位或海風過大，改停次選<strong>品味軒休息站</strong>（海側車位，有 24H 全家與無障礙廁所）。</p>
        </div>
      </div>
      <div class="tip-strip">
        ⚡ <strong>車宿小提醒：</strong>開啟「露營模式」恆溫 22°C、關閉「哨兵模式」省電；前窗開 1～2 公分微縫搭通風網，可大幅減少夜間車內起霧結露。
      </div>
      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/24 (四) 潮州宵夜外帶推薦（皆僅收現金）</div>
        <table class="food-table">
          <thead><tr><th>店家名稱</th><th>推薦品項與重點</th><th>營業資訊</th></tr></thead>
          <tbody>
            <tr><td>午夜快車宵夜店（潮州分店）</td><td>麻辣鍋燒意麵、皮蛋炒泡麵、椒麻豬總匯吐司、鹹酥雞，品項齊全好臨停。</td><td>至 02:00</td></tr>
            <tr><td>潮州宵夜</td><td>現烤流沙花生奶酥厚片、起司牛奶炒泡麵，帶去南州邊充電邊吃超療癒。</td><td>至 01:00</td></tr>
            <tr><td>潮州少年雞宵夜（總店）</td><td>手工椰香蛋餅、薯餅蛋餅、唐揚雞與手打奶酥厚片，可搭無糖豆漿解膩。</td><td>週四至 01:00</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <!-- Day 1 -->
    <article class="day-card page-break avoid-break">
      <div class="day-header">
        <h3>Day 1｜12/25 (五) 聖誕節・白天南迴看海與市區燈會夜</h3>
        <span class="tag">Night 2 車宿：臺東海濱公園 / 利嘉林道</span>
      </div>
      <div class="sched-row">
        <div class="time-col">07:30</div>
        <div class="detail-col">
          <strong>起床梳洗・走白天南迴公路</strong>
          <p>走台 9 線進台東，中繼停「大武之心南迴驛」買星巴克、看二樓海景；經太麻里可順看「星河月映」巨型月球裝置。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">09:30 – 11:30</div>
        <div class="detail-col">
          <strong>華源海灣 ＆ 海癒小村咖啡店</strong>
          <p>看漸層「華源藍」海景與天空之鏡，接著到對面老宅喝野薑花或土肉桂純露拿鐵。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">12:00 – 15:30</div>
        <div class="detail-col">
          <strong>台東市區午餐 ＆ 午後咖啡廳補眠</strong>
          <p>吃市區小吃配叮哥茶飲（洛神寒天／紅烏龍鮮奶茶），下午找間舒適咖啡廳吹冷氣補眠。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">16:00 – 17:00</div>
        <div class="detail-col">
          <strong>傍晚洗澡梳洗（2 選 1）</strong>
          <p>市區「真善居民宿」純洗澡（約 NT$100/人）；或開 20 分鐘去知本「忠義堂」雙人湯屋（NT$200/40分，營業至 20:00）洗完回市區。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">17:30 – 21:30</div>
        <div class="detail-col">
          <strong>聖誕夜晚餐 ＆ 市區聖誕燈區巡禮</strong>
          <p>12/25 節日人潮多，建議預留候位與停車緩衝。餐後依體力逛<strong>鐵花村慢市集 / 微光集 / 波浪屋 ➔ 臺東縣政府廣場聖誕樹 ➔ 臺東縣議會聖誕燈區</strong>（週五正氣路夜市有開）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">22:00</div>
        <div class="detail-col">
          <strong>娜路彎超充補電 ＆ 海濱公園車宿</strong>
          <p>至「娜路彎大酒店 Tesla 超充」補電至 85% 以上；再停<strong>臺東海濱公園</strong>（向陽樹前靠海側，避開公廁強光）或<strong>卑南利嘉林道入口</strong>開啟露營模式。</p>
        </div>
      </div>
      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/25 (五) 聖誕節餐飲與備案推薦</div>
        <table class="food-table">
          <thead><tr><th>店家名稱</th><th>推薦品項與重點</th><th>提醒 / 備案</th></tr></thead>
          <tbody>
            <tr><td>海癒小村咖啡店</td><td>野薑花／土肉桂純露拿鐵與手作點心，華源海灣對面好停車。</td><td>上午咖啡時段</td></tr>
            <tr><td>榕樹下米苔目 / 阿鋐炸雞</td><td>柴魚米苔目（小滿雨生）或現炸台式炸雞，配叮哥洛神寒天。</td><td>市區午餐</td></tr>
            <tr><td>Montes 蒙帝斯異國餐廳</td><td>德國豬腳、醬烤美式豬肋排、雙人分享餐、蒜苗五花燉飯。</td><td><span class="badge-rose">聖誕節務必提前 LINE 訂位</span></td></tr>
            <tr><td>回家食間－台東拿手菜</td><td>農村冬瓜燜五花肉、香煎黃魚（附免費停車場）。</td><td><span class="badge-rose">務必提前訂位</span></td></tr>
            <tr><td>米達艾原味廚房 / 微光集</td><td>波浪屋馬告雞腿排風味餐＋調酒，或彈性改逛微光集與夜市小吃。</td><td>17:00 開張 ｜ 免訂位備案</td></tr>
            <tr><td>夜有食堂 / 長生塩人 台東</td><td>青椒牛肉炒飯、魚子蛋炒飯（至 00:00）或暖胃鹽味拉麵。</td><td>市區深夜宵夜</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <!-- Day 2 -->
    <article class="day-card page-break avoid-break">
      <div class="day-header">
        <h3>Day 2｜12/26 (六) 台 11 線海景咖啡・知本溫泉暖湯夜</h3>
        <span class="tag">Night 3 車宿：知本忠義堂 / 加路蘭</span>
      </div>
      <div class="sched-row">
        <div class="time-col">08:30 – 10:00</div>
        <div class="detail-col">
          <strong>看海起床 ＆ 市區人氣早午餐</strong>
          <p>整理床鋪後前往市區吃「有時有慶」（千層酥皮蛋餅、雲朵豆漿紅茶）或「晧克早午餐」。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">10:30 – 14:30</div>
        <div class="detail-col">
          <strong>台 11 線兜風 ＆ 海景第一排咖啡廳</strong>
          <p>停加路蘭拍照，再到都蘭吹海風：<strong>海玥咖啡廳</strong>（月亮鞦韆、大型免費停車場、可刷卡）或 <strong>藍色海灣</strong>（直達沙灘階梯、僅收現金）；下午逛都蘭新東糖廠或買東河包子。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">16:30 – 18:10</div>
        <div class="detail-col">
          <strong>知本溫泉泡湯兼洗澡（彈性順序提醒）</strong>
          <p><strong>知本忠義堂</strong>雙人湯屋（NT$200/40分，自備盥洗與 10 元吹風機硬幣）或<strong>東遊季溫泉渡假村</strong>。若想吃「黑松羊肉爐」，建議 <strong>17:15 前先吃晚餐再泡湯</strong>，避免週六晚間排隊久候。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">18:15 – 19:45</div>
        <div class="detail-col">
          <strong>知本溫泉區暖胃晚餐</strong>
          <p>泡完湯可直接吃「岸站咖啡」（燉飯/披薩，僅收現金）或「猴區廚房」（脆皮烘烤雞，需訂位）；若提前吃過羊肉爐則可悠閒去太麻里看燈。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">20:30</div>
        <div class="detail-col">
          <strong>太麻里超充補電 ＆ 車宿</strong>
          <p>至「太麻里全聯 Tesla 超充」（22:00 後離峰 NT$6.0/度）充至 85%～90%（順看金崙 150 米星河燈大道）。泊點可選<strong>知本忠義堂廣場</strong>或<strong>加路蘭遊憩區</strong>。</p>
        </div>
      </div>
      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/26 (六) 海岸與知本餐飲推薦</div>
        <table class="food-table">
          <thead><tr><th>店家名稱</th><th>推薦品項與重點</th><th>提醒 / 特色</th></tr></thead>
          <tbody>
            <tr><td>有時有慶 / 晧克早午餐</td><td>千層酥皮蛋餅、雲朵豆漿紅茶，或舒肥牛排與脆皮漢堡。</td><td>市區早午餐</td></tr>
            <tr><td>海玥咖啡廳 / 藍色海灣</td><td>180 度海景＋月亮鞦韆（海玥可刷卡、有停車場）；藍色海灣直達沙灘。</td><td>藍色海灣僅收現金</td></tr>
            <tr><td>東河包子 / 都蘭糖廠點心</td><td>剛出爐肉包、酸菜包，搭配都蘭新東糖廠散步。</td><td>台 11 線東海岸點心</td></tr>
            <tr><td>黑松羊肉爐</td><td>藥膳羊肉爐配乾麵線、炒山蘇，冬夜暖身首選。</td><td><span class="badge-rose">僅收現金</span> ｜ 建議 17:15 前到</td></tr>
            <tr><td>岸站咖啡 / 猴區廚房</td><td>岸站推燉飯與紅烏龍披薩（僅收現金）；猴區推脆皮烘烤雞（需訂位）。</td><td>皆附設免費停車場</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <!-- Day 3 -->
    <article class="day-card avoid-break">
      <div class="day-header">
        <h3>Day 3｜12/27 (日) 太平洋日出・伴手禮採買與滿電歸途</h3>
        <span class="tag">下午 13:00 錯峰北返台中太平</span>
      </div>
      <div class="sched-row">
        <div class="time-col">07:30 – 10:00</div>
        <div class="detail-col">
          <strong>太平洋日出 ＆ 在地傳統早餐</strong>
          <p>若停加路蘭可直接看日出；整理車鋪後回市區吃「明奎早餐店」（煉乳法式吐司）或「早點大王」（燒餅油條）。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">10:30 – 12:30</div>
        <div class="detail-col">
          <strong>伴手禮一次買齊 ＆ 輕鬆午餐</strong>
          <p>採買青澤琪瑪酥、陳記麻糬、楊記家傳地瓜酥、大目釋迦與鹿野紅烏龍茶，中午吃頓輕鬆午餐。</p>
        </div>
      </div>
      <div class="sched-row">
        <div class="time-col">13:00</div>
        <div class="detail-col">
          <strong>走南迴北返台中太平</strong>
          <p>趁週日下午連假最大波車潮前走南迴接國道 3 號；回程順停<strong>全國特急電南州站</strong>（週日全天 <span class="badge-mint">NT$5.9/度</span>）補電 15 分鐘兼休息，晚間返抵太平。</p>
        </div>
      </div>
      <div class="food-mini-box">
        <div class="f-head">🍽️ 12/27 (日) 早餐與返程午餐推薦</div>
        <table class="food-table">
          <thead><tr><th>店家名稱</th><th>推薦品項與重點</th><th>提醒 / 特色</th></tr></thead>
          <tbody>
            <tr><td>明奎早餐店 / 早點大王</td><td>煉乳法式吐司或現烤燒餅油條配豆漿。</td><td>市區傳統早餐 ｜ 僅收現金</td></tr>
            <tr><td>客來吃樂 / 林家臭豆腐</td><td>大腸蚵仔麵線配綠豆蒜「一鹹一甜」，或酥脆臭豆腐配泡菜。</td><td>市區午餐</td></tr>
            <tr><td>鼎倫牛肉麵（金崙車站旁）</td><td>紅燒牛肉麵配特製辣榨菜與滷味，走南迴順路吃。</td><td>11:00–14:15 ｜ 太麻里金崙</td></tr>
          </tbody>
        </table>
      </div>
    </article>

    <!-- 補電、澡點與詳細攜帶清單 -->
    <h2 class="sec-title page-break">補電站點、溫泉澡點與行前必帶檢核表</h2>

    <div class="two-col avoid-break">
      <div class="info-panel">
        <h4>⚡ 沿線 CCS2 快充站點（皆免轉接頭）</h4>
        <ul class="bullets">
          <li><strong>全國特急電 南州站</strong>：屏東縣南州鄉勝利路 38-6 號（平日 21:00–15:00 及假日全天 NT$5.9/度）。</li>
          <li><strong>太麻里全聯 Tesla 超充</strong>：台東縣太麻里外環路 190 號（離峰 22:00–07:00 NT$6.0/度）。</li>
          <li><strong>娜路彎大酒店 Tesla 超充</strong>：台東縣台東市連航路 66 號（室外好停）。</li>
          <li><strong>EVOASIS 台東桂田喜來登站</strong>：台東縣台東市正氣路 316 號（正市區備用）。</li>
        </ul>
      </div>

      <div class="info-panel">
        <h4>🛁 三晚沐浴與車宿備案</h4>
        <ul class="bullets">
          <li><strong>Night 1 (12/24)：</strong>太平家中洗好澡 ➔ 南州補電 ➔ 枋寮漁港 / 品味軒車宿。</li>
          <li><strong>Night 2 (12/25)：</strong>真善居民宿洗澡（NT$100/人）或知本忠義堂 ➔ 娜路彎超充 ➔ 海濱公園 / 利嘉林道。</li>
          <li><strong>Night 3 (12/26)：</strong>知本忠義堂（NT$200/40分）或東遊季 ➔ 太麻里超充 ➔ 忠義堂 / 加路蘭。</li>
        </ul>
      </div>
    </div>

    <div class="info-panel avoid-break">
      <h4>🎒 記得要攜帶的東西（印出可直接打勾）</h4>
      <div class="two-col">
        <ul>
          <li><strong>【車輛與車宿裝備】</strong></li>
          <li><span class="chk-box"></span>Model Y 平整化床墊、羽絨被、枕頭</li>
          <li><span class="chk-box"></span>前後擋＋四窗＋天窗全遮光簾</li>
          <li><span class="chk-box"></span>車窗通風網／晴雨窗（夜間防結露）</li>
          <li><span class="chk-box"></span>車用掛勾、小型頭燈或露營燈</li>
          <li style="margin-top:8px;"><strong>【充電與支付工具】</strong></li>
          <li><span class="chk-box"></span>全國特急電 App、EVOASIS App 與綁定信用卡</li>
          <li><span class="chk-box"></span><strong>10 元硬幣至少 10～15 枚</strong>（湯屋吹風機必備）</li>
          <li><span class="chk-box"></span><strong>現金約 NT$3,000～5,000</strong>（潮州宵夜、藍色海灣、黑松羊肉爐、岸站咖啡僅收現金）</li>
        </ul>
        <ul>
          <li><strong>【個人衣物與盥洗】</strong></li>
          <li><span class="chk-box"></span>防風厚外套（海邊與知本夜間溫差大）</li>
          <li><span class="chk-box"></span>保暖睡衣、替換貼身衣物與襪子</li>
          <li><span class="chk-box"></span>隨身盥洗籃（洗髮精、沐浴乳、牙刷、快乾毛巾、拖鞋）</li>
          <li style="margin-top:8px;"><strong>【休息、證件與緊急備品】</strong></li>
          <li><span class="chk-box"></span>眼罩、耳塞（休息站與海邊防燈光車聲）</li>
          <li><span class="chk-box"></span>保溫瓶、飲用水、濕紙巾、車用垃圾袋</li>
          <li><span class="chk-box"></span>身分證、駕照、健保卡、行動電源與充電線</li>
          <li><span class="chk-box"></span>摺疊傘、簡易常備藥／防蚊液</li>
        </ul>
      </div>
    </div>

    <div class="footer-note">
      2026 台東聖誕溫泉慢活・Model Y 四天三夜私人旅行手冊（精修 PDF 版）｜ 出發前請再確認各餐廳連假訂位與營業時間
    </div>
  </div>

</body>
</html>
存出來看完後，如果還想加預算試算表、伴手禮採買勾選清單或Google 地圖導航連結總整理，隨時告訴我！


也幫我寫一個互動網頁版

Your HTML file is ready

「HTML」圖示
taitung_2026_xmas_interactive
 HTML 
這份 taitung_2026_xmas_interactive.html 是單一 HTML 檔，直接用手機或電腦瀏覽器打開就能使用，已包含以下互動功能：

啟程倒數計時：自動倒數至 2026/12/24 18:30 出發時間。

四大導覽分頁：每日行程、美食總覽、補電與澡點、清單與筆記，並支援依天數快速篩選。

進度追蹤與自動儲存（localStorage）：每個行程站點都能按「✓ 標記完成」、打包清單可逐項打勾，隨手筆記也會自動儲存在瀏覽器本機，並即時更新整體完成度進度條。

Google 地圖一鍵導航：各景點、充電站、泊點與餐廳都已附上直接開啟地圖的按鈕。

修正語法與輕量化：移除原本肥大的 Base64 底圖與 CSS 筆誤，改用乾淨的夜色金箔漸層與星空背景，並保留 「🖨️ 列印 / 另存 PDF」 按鈕，隨時也能印成紙本或存檔。

打開後如果有想再微調的文字、顏色或新增功能（例如預算紀錄、伴手禮清單），再跟我說！



想要更深入的解析嗎？
升級至 Google AI Plus，解鎖進階模型！輕鬆剖析複雜難題，獲得更詳盡的分析。




傳送訊息給 Gemini
Gemini 是 AI，有時可能會出錯。

正在分析

也幫我寫一個互動網頁版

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

    /* 背景星空層 */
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

    /* 封面頁首 */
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

    /* 主容器 */
    .main-container {
      max-width: 880px;
      margin: 0 auto;
      padding: 16px 14px 36px;
    }

    /* 置頂導覽分頁 */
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

    /* 行程儀表板 */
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

    /* 分頁顯示控制 */
    .view-section { display: none; }
    .view-section.active {
      display: block;
      animation: pageReveal 0.28s ease;
    }

    @keyframes pageReveal {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* 膠囊選單 */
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

    /* 章節標題 */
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

    /* 時間軸卡片 */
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

    /* 美食卡片網格 */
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

    /* 資訊面板 */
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

    /* 清單與筆記 */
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

    /* 回到頂部按鈕 */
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
    <!-- 置頂分頁導覽 -->
    <nav class="nav-dock" aria-label="主導覽">
      <button type="button" class="nav-btn active" data-tab="itinerary">每日行程</button>
      <button type="button" class="nav-btn" data-tab="food">美食總覽</button>
      <button type="button" class="nav-btn" data-tab="ev">補電與澡點</button>
      <button type="button" class="nav-btn" data-tab="checklist">清單與筆記</button>
    </nav>

    <!-- 儀表板 -->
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

    <!-- 分頁 1：每日行程 -->
    <section id="tab-itinerary" class="view-section active">
      <div class="pill-scroller" aria-label="選擇天數">
        <button type="button" class="sub-pill active" data-day="all">全部總覽</button>
        <button type="button" class="sub-pill" data-day="day0">Day 0 · 12/24</button>
        <button type="button" class="sub-pill" data-day="day1">Day 1 · 12/25</button>
        <button type="button" class="sub-pill" data-day="day2">Day 2 · 12/26</button>
        <button type="button" class="sub-pill" data-day="day3">Day 3 · 12/27</button>
      </div>

      <!-- Day 0 -->
      <div class="day-group active" data-day-group="day0">
        <div class="chapter-header">
          <h2>Day 0｜12/24 (四) 平安夜南下・潮州宵夜與離峰快充</h2>
          <p>Night 1 車宿：枋寮漁港停車場（首選）／ 品味軒休息站（備案）</p>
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

      <!-- Day 1 -->
      <div class="day-group active" data-day-group="day1">
        <div class="chapter-header">
          <h2>Day 1｜12/25 (五) 聖誕節・白天南迴看海與市區燈會夜</h2>
          <p>Night 2 車宿：臺東海濱公園（向陽樹前靠海側）／ 卑南利嘉林道入口</p>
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

      <!-- Day 2 -->
      <div class="day-group active" data-day-group="day2">
        <div class="chapter-header">
          <h2>Day 2｜12/26 (六) 台 11 線海景咖啡・知本溫泉暖湯夜</h2>
          <p>Night 3 車宿：知本忠義堂廣場 ／ 加路蘭遊憩區</p>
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

      <!-- Day 3 -->
      <div class="day-group active" data-day-group="day3">
        <div class="chapter-header">
          <h2>Day 3｜12/27 (日) 太平洋日出・伴手禮採買與滿電歸途</h2>
          <p>下午 13:00 錯峰走南迴北返台中太平</p>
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

    <!-- 分頁 2：美食總覽 -->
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

    <!-- 分頁 3：補電與澡點 -->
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

    <!-- 分頁 4：清單與筆記 -->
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

      // 倒數計時器：2026/12/24 18:30 (GMT+8)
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

      // 主分頁切換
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

      // 每日行程天數篩選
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

      // 美食天數篩選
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

      // 讀取與儲存行程完成狀態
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

      // 隨手筆記自動儲存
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

      // 回到頂部
      document.getElementById('backToTop').addEventListener('click', () => {
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });
    })();
  </script>
</body>
</html>
taitung_2026_xmas_interactive.html
目前顯示的是「taitung_2026_xmas_interactive.html」。
你的聊天庫


固定

醒目提示

記住
