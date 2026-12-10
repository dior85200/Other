
/* =========================================
   TAITUNG WINTER ESCAPE
   Premium Travel UI Redesign
   ========================================= */

:root {
  --bg: #09121c;
  --card: rgba(20, 34, 47, 0.88);
  --text: #f4f0e7;
  --muted: #b7c0c4;
  --accent: #b9a078;
  --xmas: #a45d59;
  --gold: #d6bb86;
  --green: #7da18d;
  --border: rgba(214, 187, 134, .20);
}

body {
  background:
    radial-gradient(ellipse at 50% 0%, #25394a 0%, transparent 55%),
    linear-gradient(180deg, #0b1722, #09121c 65%, #060d14);
  font-family: "Noto Sans TC", "Microsoft JhengHei", sans-serif;
  letter-spacing: .025em;
  line-height: 1.8;
}

/* 夜景背景 */
.xmas-bg-layer {
  opacity: .65;
}

.xmas-trees-svg {
  opacity: .48;
}

.stars {
  opacity: .45;
}

#snowCanvas {
  z-index: 4;
  opacity: .55;
}

/* 首頁主視覺 */
header {
  padding: 62px 20px 42px;
  background:
    linear-gradient(180deg,
      rgba(8, 18, 29, .38),
      rgba(8, 18, 29, .92));
  border-bottom: 1px solid rgba(214,187,134,.25);
  backdrop-filter: blur(12px);
}

header::before {
  content: "TAITUNG  /  WINTER ESCAPE  /  2026";
  display: block;
  color: var(--gold);
  font-size: 10px;
  letter-spacing: .32em;
  margin-bottom: 20px;
}

header h1 {
  font-size: clamp(23px, 5vw, 34px);
  font-weight: 700;
  letter-spacing: .09em;
  line-height: 1.5;
  color: #f5ead7;
  text-shadow: 0 4px 25px rgba(0,0,0,.5);
}

header p {
  color: #c4cbd0;
  font-size: 13px;
  letter-spacing: .08em;
  margin-top: 12px;
}

.badge {
  background: rgba(185,160,120,.10);
  border: 1px solid rgba(214,187,134,.32);
  color: #e2c99d;
  font-size: 11px;
  letter-spacing: .05em;
  padding: 6px 13px;
}

.badge.xmas {
  background: rgba(164,93,89,.17);
  color: #e8b9ac;
  border-color: rgba(164,93,89,.45);
}

/* 主要內容 */
.container {
  max-width: 900px;
  padding: 22px 16px 80px;
}

/* 主分頁 */
.main-tabs {
  top: 0;
  border: 1px solid var(--border);
  border-radius: 15px;
  background: rgba(8,18,29,.94);
  padding: 9px;
  box-shadow: 0 12px 35px rgba(0,0,0,.28);
}

.tab-btn {
  background: transparent;
  border: 1px solid transparent;
  color: #aeb9c1;
  border-radius: 10px;
  font-size: 13px;
  transition: .25s;
}

.tab-btn.active {
  background: linear-gradient(135deg,#d6bb86,#ad9062);
  color: #15202a;
  border-color: transparent;
  box-shadow: 0 4px 18px rgba(214,187,134,.2);
}

/* 日期按鈕 */
.day-pills {
  padding: 8px 0 14px;
  scrollbar-width: thin;
}

.pill {
  background: rgba(255,255,255,.035);
  border: 1px solid var(--border);
  color: #d5d8d6;
  padding: 9px 16px;
}

.pill.active {
  background: rgba(185,160,120,.2);
  color: #f1d6a2;
  border-color: var(--gold);
  box-shadow: none;
}

/* 日期標題 */
.day-title {
  color: var(--gold);
  font-size: 19px;
  line-height: 1.6;
  border-left: 3px solid var(--gold);
  padding: 5px 0 5px 14px;
  text-shadow: none;
}

/* 行程卡片 */
.timeline-item,
.food-card,
.info-box {
  background: linear-gradient(
    145deg,
    rgba(29,46,60,.94),
    rgba(17,30,42,.96)
  );
  border: 1px solid rgba(214,187,134,.16);
  border-radius: 15px;
  box-shadow: 0 8px 25px rgba(0,0,0,.22);
  backdrop-filter: blur(12px);
  padding: 18px;
  transition: transform .25s, border-color .25s;
}

.timeline-item:hover,
.food-card:hover {
  border-color: rgba(214,187,134,.48);
  transform: translateY(-2px);
}

.time-tag {
  background: rgba(214,187,134,.13);
  color: #e4c995;
  border: 1px solid rgba(214,187,134,.25);
  padding: 4px 11px;
  border-radius: 5px;
  letter-spacing: .06em;
}

.timeline-item h3 {
  font-size: 16px;
  color: #f3e9d9;
  margin-top: 5px;
  line-height: 1.6;
}

.timeline-item p,
.timeline-item li {
  color: #c4cdd1;
  font-size: 14px;
  line-height: 1.85;
}

.highlight {
  color: #e8c98c;
}

/* 小標題 */
.sub-section-title {
  color: #d8c49e;
  border-left: 3px solid var(--accent);
  font-size: 17px;
  padding-left: 13px;
  text-shadow: none;
}

/* 美食卡片 */
.food-grid {
  gap: 14px;
}

.food-name {
  color: #f0e6d5;
  font-size: 15px;
  line-height: 1.6;
}

.food-tag {
  background: rgba(125,161,141,.13);
  color: #a7c8b1;
  border: 1px solid rgba(125,161,141,.2);
  font-size: 11px;
}

.food-desc {
  color: #c4cdd1;
  line-height: 1.8;
}

.food-meta {
  color: #d6bb86;
  line-height: 1.7;
}

/* 導航按鈕 */
.map-btn {
  background: rgba(125,161,141,.10);
  border: 1px solid rgba(125,161,141,.35);
  color: #a9cbb5;
  padding: 7px 12px;
  border-radius: 7px;
  font-size: 12px;
  transition: .2s;
}

.map-btn:hover {
  background: rgba(125,161,141,.22);
  color: #e1f2e5;
}

/* 資訊區 */
.info-box h3 {
  color: #dfc795;
  font-size: 16px;
}

.info-row {
  border-color: rgba(214,187,134,.13);
  color: #c7d0d3;
  line-height: 1.9;
}

/* 行前清單 */
.check-item {
  background: rgba(24,40,53,.92);
  border: 1px solid rgba(214,187,134,.17);
  border-radius: 12px;
  padding: 15px;
  color: #e4e5df;
  line-height: 1.7;
  font-size: 14px;
}

.check-item input {
  width: 21px;
  height: 21px;
  accent-color: #b9a078;
}

/* 手機版優化 */
@media (max-width: 480px) {
  header {
    padding: 48px 15px 30px;
  }

  header h1 {
    font-size: 23px;
  }

  .container {
    padding: 14px 12px 60px;
  }

  .main-tabs {
    gap: 5px;
    padding: 7px 5px;
  }

  .tab-btn {
    font-size: 11px;
    padding: 10px 2px;
  }

  .timeline-item,
  .food-card,
  .info-box {
    padding: 15px;
    border-radius: 12px;
  }

  .day-title {
    font-size: 17px;
  }

  .map-btn {
    min-height: 36px;
    align-items: center;
  }
}

/* 尊重使用者減少動畫的設定 */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation: none !important;
    transition: none !important;
    scroll-behavior: auto !important;
  }
}
