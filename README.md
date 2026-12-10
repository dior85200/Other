這份專屬手冊已根據你的駕駛習慣與旅行細節全面升級，採用「精品旅行雜誌 × 深夜聖誕暖光」的視覺語彙，打造出具備高質感閱讀體驗的私人數位旅遊手冊。

### 這次為你客製化的升級細節：

1. **雜誌級排版與暖金夜景美學**：使用 **Noto Serif TC（思源宋體）** 搭配無襯線內文，以深邃午夜藍（Midnight Navy）、香檳金（Champagne Gold）與聖誕酒紅為主色調，搭配動態飄雪與聖誕樹夜景，質感如同高級旅宿的迎賓手冊。
2. **即時旅遊倒數計時器**：頂部內建距離 **2026/12/24 18:30 出發** 的即時倒數天數與時分秒，打開網頁就能感受到出發前的期待感。
3. **Model Y 專屬車宿與能源儀表板**：
* 整合你常使用的 **EVOASIS**、**Tesla Supercharger** 與 **全國特急電** 離峰電價策略，標註目標電量（SoC %）與 CCS2 免轉接頭提醒。
* 內建「露營模式 22°C / 關閉哨兵模式 / 結露通風微縫」的標準車宿設定提示。


4. **互動式隨手筆記與記帳備忘錄**：在「行前與隨手記」分頁中，除了可自動儲存勾選進度的行李清單，還新增了「旅途隨手筆記本」（可隨時記下訂位編號、臨時想吃的店或花費，資料自動保存在手機瀏覽器中）。
5. **每日行程與美食無縫整合**：切換日期分頁時，下方直接連動該日的精選餐飲推薦（標註「僅收現金」、「附免費停車場」、「需提前訂位」等實用標籤），並提供一鍵開啟 Google Maps 導航。

請完整複製下方程式碼，儲存為 **`index.html`**（UTF-8 編碼）後上傳至 GitHub Pages 即可使用：

```html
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

```
