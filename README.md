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
