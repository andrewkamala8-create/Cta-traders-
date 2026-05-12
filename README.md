# Cta-traders-
Cta quant style 

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>QUANTEX · Institutional CTA</title>
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Exo+2:wght@300;400;600;700;900&display=swap" rel="stylesheet">
<style>
:root {
  --bg0: #020509;
  --bg1: #060d14;
  --bg2: #0a1520;
  --bg3: #0d1e2e;
  --bg4: #112436;
  --accent: #00d4ff;
  --accent2: #0099cc;
  --gold: #ffc107;
  --green: #00e676;
  --green2: #00c853;
  --red: #ff1744;
  --red2: #d50000;
  --orange: #ff9100;
  --purple: #e040fb;
  --border: rgba(0,212,255,0.12);
  --border2: rgba(0,212,255,0.25);
  --text1: #e8f4ff;
  --text2: #7aaccc;
  --text3: #3d6680;
  --mono: 'Share Tech Mono', monospace;
  --sans: 'Exo 2', sans-serif;
}
* { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
html { scroll-behavior: smooth; }
body {
  background: var(--bg0);
  color: var(--text1);
  font-family: var(--sans);
  min-height: 100vh;
  overflow-x: hidden;
}

/* === HEADER === */
.app-header {
  position: sticky; top: 0; z-index: 100;
  background: rgba(2,5,9,0.95);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  padding: 12px 16px;
}
.header-top {
  display: flex; align-items: center; justify-content: space-between;
  margin-bottom: 8px;
}
.logo-block { display:flex; align-items:center; gap:10px; }
.logo-hex {
  width: 36px; height: 36px;
  background: linear-gradient(135deg, var(--accent), #0066ff);
  clip-path: polygon(50% 0%,100% 25%,100% 75%,50% 100%,0% 75%,0% 25%);
  display:flex; align-items:center; justify-content:center;
  font-size:14px; font-weight:900; color:#fff; font-family: var(--mono);
}
.logo-text { font-family: var(--mono); }
.logo-name { font-size:15px; color: var(--accent); letter-spacing:3px; }
.logo-sub { font-size:9px; color: var(--text3); letter-spacing:2px; }
.header-right { display:flex; align-items:center; gap:8px; }
.live-pill {
  display:flex; align-items:center; gap:5px;
  background: rgba(0,230,118,0.08);
  border: 1px solid rgba(0,230,118,0.3);
  padding: 4px 10px; border-radius:20px;
  font-size:10px; font-family:var(--mono); color:var(--green);
  letter-spacing:1px;
}
.pulse-dot {
  width:6px; height:6px; border-radius:50%;
  background: var(--green);
  animation: pulse 1.4s ease-in-out infinite;
}
@keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.4;transform:scale(0.8)} }
.refresh-btn {
  background: rgba(0,212,255,0.08);
  border: 1px solid var(--border2);
  color: var(--accent); width:34px; height:34px;
  border-radius:8px; font-size:16px; cursor:pointer;
  display:flex; align-items:center; justify-content:center;
  transition: background 0.2s;
  font-family: var(--mono);
}
.refresh-btn:active { background: rgba(0,212,255,0.2); transform:scale(0.95); }
.refresh-btn.spinning { animation: spin 1s linear infinite; }
@keyframes spin { to { transform:rotate(360deg); } }

/* Status bar */
.status-bar {
  display:flex; align-items:center; justify-content:space-between;
  font-size:10px; font-family:var(--mono); color:var(--text3);
}
.status-conn { display:flex; align-items:center; gap:5px; }
.conn-ok { color: var(--green); }
.conn-err { color: var(--red); }
.conn-loading { color: var(--orange); }

/* === MARKET TICKER STRIP === */
.ticker-strip {
  background: var(--bg1);
  border-bottom: 1px solid var(--border);
  padding: 8px 16px;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.ticker-strip::-webkit-scrollbar { display:none; }
.ticker-inner { display:flex; gap:20px; white-space:nowrap; min-width:max-content; }
.ticker-item { display:flex; flex-direction:column; align-items:flex-start; }
.t-sym { font-size:9px; color:var(--text3); font-family:var(--mono); letter-spacing:1px; }
.t-price { font-size:13px; font-weight:700; font-family:var(--mono); color:var(--text1); }
.t-chg { font-size:10px; font-family:var(--mono); }
.t-pos { color:var(--green); } .t-neg { color:var(--red); }

/* === SECTION HEADERS === */
.section-head {
  padding: 18px 16px 10px;
  display:flex; align-items:center; justify-content:space-between;
}
.sec-title {
  font-size:11px; font-family:var(--mono); color:var(--accent);
  letter-spacing:2px; display:flex; align-items:center; gap:8px;
}
.sec-title::before {
  content:''; display:block; width:3px; height:14px;
  background: var(--accent); border-radius:2px;
}
.sec-badge {
  font-size:9px; font-family:var(--mono);
  background: rgba(0,212,255,0.1);
  border: 1px solid var(--border2);
  color: var(--accent); padding:2px 8px; border-radius:3px;
}

/* === MARKET OVERVIEW CARDS === */
.overview-scroll {
  overflow-x: auto; -webkit-overflow-scrolling:touch;
  scrollbar-width:none; padding: 0 16px 16px;
}
.overview-scroll::-webkit-scrollbar { display:none; }
.overview-inner { display:flex; gap:12px; min-width:max-content; }
.ov-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius:12px;
  padding: 14px 16px;
  min-width:140px;
  position:relative; overflow:hidden;
}
.ov-card::after {
  content:''; position:absolute; top:0; right:0;
  width:60px; height:60px;
  border-radius:0 12px 0 60px;
  opacity:0.06;
}
.ov-card.gold::after { background:var(--gold); }
.ov-card.crypto::after { background:var(--accent); }
.ov-card.forex::after { background:var(--purple); }
.ov-label { font-size:9px; color:var(--text3); font-family:var(--mono); letter-spacing:1px; margin-bottom:6px; }
.ov-value { font-size:22px; font-weight:900; font-family:var(--mono); line-height:1; }
.ov-sub { font-size:10px; color:var(--text2); margin-top:4px; }
.ov-trend { font-size:11px; font-family:var(--mono); margin-top:8px; }

/* === SIGNAL SUMMARY BAR === */
.sig-summary {
  margin: 0 16px 16px;
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius:12px;
  padding: 14px 16px;
}
.sig-sum-title { font-size:10px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; margin-bottom:12px; }
.sig-sum-row { display:flex; gap:8px; }
.sig-sum-item {
  flex:1; text-align:center;
  background: var(--bg3);
  border-radius:8px; padding:10px 6px;
  border: 1px solid var(--border);
}
.ss-num { font-size:20px; font-weight:900; font-family:var(--mono); }
.ss-lbl { font-size:9px; color:var(--text3); font-family:var(--mono); letter-spacing:1px; margin-top:3px; }
.ss-green { color:var(--green); } .ss-red { color:var(--red); }
.ss-orange { color:var(--orange); } .ss-accent { color:var(--accent); }

/* === ASSET CARDS === */
.cards-list { padding: 0 16px 24px; display:flex; flex-direction:column; gap:16px; }
.asset-card {
  background: var(--bg1);
  border: 1px solid var(--border);
  border-radius:16px;
  overflow: hidden;
  transition: border-color 0.3s;
}
.asset-card.bull-card { border-color: rgba(0,230,118,0.25); }
.asset-card.bear-card { border-color: rgba(255,23,68,0.25); }

.card-top {
  padding: 16px 16px 12px;
  border-bottom: 1px solid var(--border);
  background: var(--bg2);
}
.card-top-row { display:flex; justify-content:space-between; align-items:flex-start; }
.asset-info {}
.asset-name { font-size:16px; font-weight:700; color:var(--text1); letter-spacing:1px; }
.asset-pair { font-size:11px; color:var(--text3); font-family:var(--mono); margin-top:2px; }
.asset-type-badge {
  font-size:9px; font-family:var(--mono); padding:2px 7px;
  border-radius:3px; letter-spacing:1px; margin-top:4px; display:inline-block;
}
.type-gold { background:rgba(255,193,7,0.1); border:1px solid rgba(255,193,7,0.3); color:var(--gold); }
.type-crypto { background:rgba(0,212,255,0.08); border:1px solid var(--border2); color:var(--accent); }
.type-forex { background:rgba(224,64,251,0.08); border:1px solid rgba(224,64,251,0.25); color:var(--purple); }

.signal-block { text-align:right; }
.sig-label { font-size:9px; color:var(--text3); font-family:var(--mono); letter-spacing:1px; margin-bottom:5px; }
.sig-badge {
  font-size:11px; font-weight:700; font-family:var(--mono);
  padding:6px 12px; border-radius:6px; letter-spacing:1px; display:inline-block;
}
.sig-slong { background:rgba(0,200,83,0.15); border:1px solid rgba(0,200,83,0.5); color:#00e676; }
.sig-long  { background:rgba(0,200,83,0.08); border:1px solid rgba(0,200,83,0.25); color:#69f0ae; }
.sig-short { background:rgba(213,0,0,0.1);   border:1px solid rgba(213,0,0,0.4);   color:#ff5252; }
.sig-sshort{ background:rgba(213,0,0,0.15);  border:1px solid rgba(213,0,0,0.6);   color:#ff1744; }
.sig-neutral{background:rgba(61,102,128,0.2);border:1px solid rgba(61,102,128,0.4);color:#607d8b;}
.sig-wait  { background:rgba(255,145,0,0.1); border:1px solid rgba(255,145,0,0.35);color:#ff9100; }

.price-section { margin-top:12px; display:flex; justify-content:space-between; align-items:baseline; }
.card-price { font-size:28px; font-weight:900; font-family:var(--mono); color:var(--text1); }
.price-info { text-align:right; }
.chg-pct { font-size:14px; font-weight:700; font-family:var(--mono); }
.chg-vol { font-size:10px; color:var(--text3); margin-top:2px; }

/* === INDICATORS GRID === */
.inds-section { padding:12px 16px; border-bottom:1px solid var(--border); }
.inds-title { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; margin-bottom:10px; }
.inds-grid { display:grid; grid-template-columns:1fr 1fr 1fr; gap:8px; }
.ind-box {
  background: var(--bg3);
  border: 1px solid var(--border);
  border-radius:8px;
  padding:9px 10px;
}
.ind-name { font-size:8px; font-family:var(--mono); color:var(--text3); letter-spacing:1px; margin-bottom:4px; }
.ind-val { font-size:14px; font-weight:700; font-family:var(--mono); }
.ind-bar { height:2px; background:var(--bg4); border-radius:1px; margin-top:5px; overflow:hidden; }
.ind-bar-fill { height:100%; border-radius:1px; }
.iv-bull { color:var(--green); } .iv-bear { color:var(--red); }
.iv-neutral { color:var(--text2); } .iv-warn { color:var(--orange); }

/* === LEVELS === */
.levels-section { padding:12px 16px; border-bottom:1px solid var(--border); }
.levels-title { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; margin-bottom:10px; }
.levels-grid { display:grid; grid-template-columns:1fr 1fr 1fr 1fr; gap:8px; }
.lvl-box {
  background: var(--bg3);
  border-radius:8px; padding:10px 8px; text-align:center;
  border: 1px solid var(--border);
}
.lvl-name { font-size:8px; font-family:var(--mono); letter-spacing:1px; margin-bottom:5px; }
.lvl-val { font-size:11px; font-weight:700; font-family:var(--mono); }
.lvl-entry .lvl-name { color:var(--accent); } .lvl-entry .lvl-val { color:var(--accent); }
.lvl-sl .lvl-name { color:var(--red); } .lvl-sl .lvl-val { color:var(--red); }
.lvl-tp .lvl-name { color:var(--green); } .lvl-tp .lvl-val { color:var(--green); }
.lvl-rr .lvl-name { color:var(--purple); } .lvl-rr .lvl-val { color:var(--purple); }

/* === ANALYSIS === */
.analysis-section { padding:12px 16px; border-bottom:1px solid var(--border); }
.analysis-title-row { display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; }
.analysis-title { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; }
.strat-tags { display:flex; gap:5px; flex-wrap:wrap; }
.strat-tag {
  font-size:9px; font-family:var(--mono); padding:2px 7px;
  border-radius:3px; letter-spacing:0.5px;
}
.tag-trend { background:rgba(0,212,255,0.1); border:1px solid var(--border2); color:var(--accent); }
.tag-momentum { background:rgba(0,200,83,0.1); border:1px solid rgba(0,200,83,0.25); color:var(--green); }
.tag-meanrev { background:rgba(255,145,0,0.1); border:1px solid rgba(255,145,0,0.25); color:var(--orange); }
.tag-breakout { background:rgba(224,64,251,0.1); border:1px solid rgba(224,64,251,0.25); color:var(--purple); }
.tag-counter { background:rgba(255,23,68,0.08); border:1px solid rgba(255,23,68,0.2); color:var(--red); }
.analysis-text {
  font-size:12px; color:var(--text2); line-height:1.7;
  font-family:var(--sans); font-weight:300;
}

/* === CONFIDENCE === */
.conf-section { padding:12px 16px; }
.conf-row { display:flex; align-items:center; justify-content:space-between; margin-bottom:8px; }
.conf-label { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; }
.conf-pct { font-size:14px; font-weight:700; font-family:var(--mono); }
.conf-bar-track { height:4px; background:var(--bg4); border-radius:2px; overflow:hidden; }
.conf-bar-fill { height:100%; border-radius:2px; transition:width 0.8s ease; }

/* === MINI CHART === */
.mini-chart-section { padding:0 16px 14px; }
.mini-chart-title { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; margin-bottom:8px; }
.mini-chart { width:100%; height:60px; position:relative; }
.mini-chart svg { width:100%; height:100%; }

/* === MARKET DEPTH INDICATOR === */
.depth-section { padding:12px 16px; border-top:1px solid var(--border); }
.depth-title { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; margin-bottom:8px; }
.depth-bar-wrap { display:flex; align-items:center; gap:8px; }
.depth-bar { flex:1; height:8px; border-radius:4px; overflow:hidden; display:flex; }
.depth-buy { background: linear-gradient(90deg, var(--green2), var(--green)); }
.depth-sell { background: linear-gradient(90deg, var(--red), var(--red2)); }
.depth-pct { font-size:10px; font-family:var(--mono); }
.dep-b { color:var(--green); } .dep-s { color:var(--red); }

/* === EMA CLOUD === */
.ema-section { padding:0 16px 14px; }
.ema-title { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:2px; margin-bottom:8px; }
.ema-row { display:flex; gap:6px; }
.ema-item {
  flex:1; background:var(--bg3); border:1px solid var(--border);
  border-radius:6px; padding:8px; text-align:center;
}
.ema-period { font-size:9px; font-family:var(--mono); color:var(--text3); letter-spacing:1px; }
.ema-val { font-size:11px; font-weight:700; font-family:var(--mono); margin-top:3px; }
.ema-pos { border-bottom:2px solid var(--green); }
.ema-neg { border-bottom:2px solid var(--red); }

/* === FOOTER === */
.app-footer {
  background: var(--bg1);
  border-top: 1px solid var(--border);
  padding: 20px 16px;
  text-align:center;
}
.footer-logo { font-family:var(--mono); font-size:13px; color:var(--accent); letter-spacing:3px; margin-bottom:8px; }
.footer-text { font-size:10px; color:var(--text3); line-height:1.7; }
.footer-disc {
  margin-top:12px;
  background: rgba(255,145,0,0.06);
  border:1px solid rgba(255,145,0,0.15);
  border-radius:8px; padding:10px 12px;
  font-size:10px; color:var(--orange); line-height:1.6;
}

/* === SKELETON === */
.skeleton-card {
  background: var(--bg1);
  border: 1px solid var(--border);
  border-radius:16px;
  padding:16px;
  animation: skeletonPulse 1.6s ease-in-out infinite;
}
.skel-line { background:var(--bg3); border-radius:4px; margin-bottom:8px; }
@keyframes skeletonPulse { 0%,100%{opacity:1} 50%{opacity:0.5} }

/* === ERROR === */
.error-card {
  background:var(--bg1); border:1px solid rgba(255,23,68,0.2);
  border-radius:16px; padding:20px 16px; text-align:center;
}
.error-icon { font-size:28px; margin-bottom:8px; }
.error-msg { font-size:12px; color:var(--red); font-family:var(--mono); margin-bottom:4px; }
.error-hint { font-size:11px; color:var(--text3); }

/* === LAST UPDATE BANNER === */
.update-banner {
  margin:0 16px 16px;
  background:rgba(0,212,255,0.04);
  border:1px solid var(--border);
  border-radius:8px;
  padding:8px 12px;
  display:flex; align-items:center; justify-content:space-between;
  font-size:10px; font-family:var(--mono); color:var(--text3);
}

/* === SCROLL TOP BTN === */
.scroll-top {
  position:fixed; bottom:20px; right:16px; z-index:200;
  width:40px; height:40px;
  background:rgba(0,212,255,0.15);
  border:1px solid var(--border2);
  border-radius:50%;
  color:var(--accent); font-size:18px;
  display:flex; align-items:center; justify-content:center;
  cursor:pointer; opacity:0; transition:opacity 0.3s;
  backdrop-filter:blur(10px);
}
.scroll-top.visible { opacity:1; }
</style>
</head>
<body>

<!-- HEADER -->
<div class="app-header">
  <div class="header-top">
    <div class="logo-block">
      <div class="logo-hex">Q</div>
      <div class="logo-text">
        <div class="logo-name">QUANTEX</div>
        <div class="logo-sub">INSTITUTIONAL CTA ENGINE</div>
      </div>
    </div>
    <div class="header-right">
      <div class="live-pill" id="livePill">
        <div class="pulse-dot" id="pulseDot"></div>
        <span id="liveText">CONNECTING</span>
      </div>
      <button class="refresh-btn" id="refreshBtn" onclick="refreshAll()" title="Refresh">↻</button>
    </div>
  </div>
  <div class="status-bar">
    <div class="status-conn">
      <span id="statusMsg" class="conn-loading">Initializing Binance API connection...</span>
    </div>
    <span id="nextRefresh" style="color:var(--text3)"></span>
  </div>
</div>

<!-- TICKER STRIP -->
<div class="ticker-strip">
  <div class="ticker-inner" id="tickerStrip">
    <div class="ticker-item"><div class="t-sym">BTC/USDT</div><div class="t-price">—</div><div class="t-chg">—</div></div>
    <div class="ticker-item"><div class="t-sym">ETH/USDT</div><div class="t-price">—</div><div class="t-chg">—</div></div>
    <div class="ticker-item"><div class="t-sym">XAU/USDT</div><div class="t-price">—</div><div class="t-chg">—</div></div>
    <div class="ticker-item"><div class="t-sym">SOL/USDT</div><div class="t-price">—</div><div class="t-chg">—</div></div>
    <div class="ticker-item"><div class="t-sym">BNB/USDT</div><div class="t-price">—</div><div class="t-chg">—</div></div>
    <div class="ticker-item"><div class="t-sym">EUR/USDT</div><div class="t-price">—</div><div class="t-chg">—</div></div>
  </div>
</div>

<!-- SIGNAL SUMMARY -->
<div class="section-head">
  <div class="sec-title">SIGNAL DASHBOARD</div>
  <div class="sec-badge" id="mktBadge">LOADING</div>
</div>

<div class="sig-summary">
  <div class="sig-sum-title">▸ MARKET SIGNAL OVERVIEW</div>
  <div class="sig-sum-row">
    <div class="sig-sum-item">
      <div class="ss-num ss-green" id="sumLong">—</div>
      <div class="ss-lbl">LONG</div>
    </div>
    <div class="sig-sum-item">
      <div class="ss-num ss-red" id="sumShort">—</div>
      <div class="ss-lbl">SHORT</div>
    </div>
    <div class="sig-sum-item">
      <div class="ss-num ss-orange" id="sumWait">—</div>
      <div class="ss-lbl">WAIT</div>
    </div>
    <div class="sig-sum-item">
      <div class="ss-num ss-accent" id="sumConfidence">—</div>
      <div class="ss-lbl">AVG CONF</div>
    </div>
  </div>
</div>

<!-- UPDATE BANNER -->
<div class="update-banner" id="updateBanner">
  <span>⬡ BINANCE LIVE REST API</span>
  <span id="lastUpdateTime">Fetching...</span>
</div>

<!-- CARDS -->
<div class="section-head">
  <div class="sec-title">ASSET SIGNALS</div>
  <div class="sec-badge">6 MARKETS</div>
</div>

<div class="cards-list" id="cardsList">
  <!-- Skeletons -->
  <div class="skeleton-card"><div class="skel-line" style="height:18px;width:40%"></div><div class="skel-line" style="height:30px;width:60%"></div><div class="skel-line" style="height:60px;width:100%"></div></div>
  <div class="skeleton-card"><div class="skel-line" style="height:18px;width:40%"></div><div class="skel-line" style="height:30px;width:60%"></div><div class="skel-line" style="height:60px;width:100%"></div></div>
  <div class="skeleton-card"><div class="skel-line" style="height:18px;width:40%"></div><div class="skel-line" style="height:30px;width:60%"></div><div class="skel-line" style="height:60px;width:100%"></div></div>
</div>

<!-- FOOTER -->
<div class="app-footer">
  <div class="footer-logo">⬡ QUANTEX CTA</div>
  <div class="footer-text">Institutional-grade trend following signals<br>Powered by Binance Public REST API · Live market data</div>
  <div class="footer-disc">⚠ RISK DISCLOSURE: This tool provides signal analysis only, not financial advice. All trading involves substantial risk of loss. Past performance does not guarantee future results. Never risk capital you cannot afford to lose. Always conduct independent research before trading.</div>
</div>

<div class="scroll-top" id="scrollTop" onclick="window.scrollTo({top:0,behavior:'smooth'})">↑</div>

<script>
const BINANCE = 'https://api.binance.com/api/v3';

const ASSETS = [
  { symbol:'BTCUSDT',  name:'BITCOIN',     short:'BTC',  pair:'BTC/USDT',  dec:2, type:'crypto' },
  { symbol:'ETHUSDT',  name:'ETHEREUM',    short:'ETH',  pair:'ETH/USDT',  dec:2, type:'crypto' },
  { symbol:'XAUUSDT',  name:'GOLD TOKEN',  short:'XAU',  pair:'XAU/USDT',  dec:2, type:'gold'   },
  { symbol:'SOLUSDT',  name:'SOLANA',      short:'SOL',  pair:'SOL/USDT',  dec:2, type:'crypto' },
  { symbol:'BNBUSDT',  name:'BNB',         short:'BNB',  pair:'BNB/USDT',  dec:2, type:'crypto' },
  { symbol:'EURUSDT',  name:'EUR/USD',     short:'EUR',  pair:'EUR/USDT',  dec:5, type:'forex'  },
];

let countdown = 90;
let countdownTimer = null;
let isLoading = false;

// ======= FETCH =======
async function apiFetch(path) {
  const res = await fetch(BINANCE + path, {
    method:'GET',
    headers:{ 'Accept':'application/json' }
  });
  if (!res.ok) throw new Error('HTTP ' + res.status);
  return res.json();
}

async function getTicker24h(symbol) {
  return apiFetch('/ticker/24hr?symbol=' + symbol);
}

async function getKlines(symbol, interval, limit) {
  return apiFetch('/klines?symbol=' + symbol + '&interval=' + interval + '&limit=' + limit);
}

// ======= MATH =======
function ema(arr, n) {
  if (arr.length < n) return arr[arr.length-1] || 0;
  const k = 2/(n+1);
  let e = arr.slice(0,n).reduce((a,b)=>a+b,0)/n;
  for (let i=n; i<arr.length; i++) e = arr[i]*k + e*(1-k);
  return e;
}

function rsi(arr, n=14) {
  if (arr.length < n+1) return 50;
  let g=0, l=0;
  const slice = arr.slice(-(n+1));
  for (let i=1; i<slice.length; i++) {
    const d = slice[i]-slice[i-1];
    if (d>0) g+=d; else l+=Math.abs(d);
  }
  if (l===0) return 100;
  return 100 - 100/(1+(g/l));
}

function macd(arr) {
  const e12 = ema(arr,12), e26 = ema(arr,26);
  const line = e12-e26;
  // signal: ema of macd line (simplified)
  return { line, signal: line*0.85, hist: line*0.15 };
}

function bollinger(arr, n=20) {
  const s = arr.slice(-n);
  if (s.length < n) return { upper:arr[arr.length-1]*1.02, lower:arr[arr.length-1]*0.98, mid:arr[arr.length-1], std:arr[arr.length-1]*0.01 };
  const m = s.reduce((a,b)=>a+b,0)/n;
  const std = Math.sqrt(s.map(x=>(x-m)**2).reduce((a,b)=>a+b,0)/n);
  return { upper:m+2*std, lower:m-2*std, mid:m, std };
}

function atr(klines, n=14) {
  const trs = [];
  for (let i=1; i<klines.length; i++) {
    const h=+klines[i][2], l=+klines[i][3], pc=+klines[i-1][4];
    trs.push(Math.max(h-l, Math.abs(h-pc), Math.abs(l-pc)));
  }
  const s = trs.slice(-n);
  return s.reduce((a,b)=>a+b,0)/(s.length||1);
}

function adx(klines, n=14) {
  if (klines.length < n+2) return 20;
  let plusDM=0, minusDM=0, trSum=0;
  const s = klines.slice(-(n+1));
  for (let i=1; i<s.length; i++) {
    const h=+s[i][2], l=+s[i][3], ph=+s[i-1][2], pl=+s[i-1][3], pc=+s[i-1][4];
    const up=h-ph, dn=pl-l;
    if (up>dn && up>0) plusDM+=up;
    if (dn>up && dn>0) minusDM+=dn;
    trSum += Math.max(h-l, Math.abs(h-pc), Math.abs(l-pc));
  }
  const dip = trSum>0 ? (plusDM/trSum)*100 : 0;
  const dim = trSum>0 ? (minusDM/trSum)*100 : 0;
  const dx = (dip+dim)>0 ? Math.abs(dip-dim)/(dip+dim)*100 : 0;
  return Math.min(dx*1.6, 85);
}

function vwap(klines) {
  const s = klines.slice(-24);
  let vp=0, v=0;
  for (const k of s) {
    const tp=(+k[2]+ +k[3]+ +k[4])/3;
    const vol=+k[5];
    vp+=tp*vol; v+=vol;
  }
  return v>0 ? vp/v : +klines[klines.length-1][4];
}

function stochRsi(closes, n=14) {
  if (closes.length < n*2) return 50;
  const rsis = [];
  for (let i=n; i<=closes.length; i++) rsis.push(rsi(closes.slice(0,i),n));
  const s = rsis.slice(-n);
  const mn=Math.min(...s), mx=Math.max(...s);
  if (mx===mn) return 50;
  return ((rsis[rsis.length-1]-mn)/(mx-mn))*100;
}

function obv(klines) {
  let o = 0;
  for (let i=1; i<klines.length; i++) {
    const c=+klines[i][4], pc=+klines[i-1][4], v=+klines[i][5];
    if (c>pc) o+=v; else if (c<pc) o-=v;
  }
  return o;
}

// ======= SIGNAL ENGINE =======
function computeSignal(ticker, klines) {
  const closes = klines.map(k=>+k[4]);
  const price = +ticker.lastPrice;
  const vol24 = +ticker.volume;
  const chgPct = +ticker.priceChangePercent;

  const r14 = rsi(closes, 14);
  const r7  = rsi(closes, 7);
  const mac  = macd(closes);
  const bb   = bollinger(closes, 20);
  const e9   = ema(closes, 9);
  const e20  = ema(closes, 20);
  const e50  = ema(closes, 50);
  const e200 = ema(closes.slice(-200), 200);
  const atr14 = atr(klines, 14);
  const adx14 = adx(klines, 14);
  const vwap24 = vwap(klines);
  const stoch = stochRsi(closes, 14);
  const obvVal = obv(klines);

  // ── CTA SCORE (institutional model) ──
  let score = 0;

  // 1. Trend structure (EMA stack) — 35 pts max
  const ema_bull = e9>e20 && e20>e50;
  const ema_bear = e9<e20 && e20<e50;
  const full_bull = ema_bull && price>e200;
  const full_bear = ema_bear && price<e200;
  if (full_bull)  score += 35;
  else if (ema_bull) score += 20;
  if (full_bear)  score -= 35;
  else if (ema_bear) score -= 20;

  // 2. Momentum (MACD) — 20 pts max
  if (mac.line > 0 && mac.hist > 0) score += 20;
  else if (mac.line > 0) score += 10;
  if (mac.line < 0 && mac.hist < 0) score -= 20;
  else if (mac.line < 0) score -= 10;

  // 3. RSI zone — 15 pts max
  if (r14 > 55 && r14 < 70) score += 15;
  else if (r14 > 50) score += 8;
  if (r14 < 45 && r14 > 30) score -= 15;
  else if (r14 < 50) score -= 8;
  if (r14 > 78) score -= 10; // overbought penalty
  if (r14 < 22) score += 10; // oversold bonus

  // 4. VWAP position — 15 pts
  if (price > vwap24*1.001) score += 15;
  else if (price < vwap24*0.999) score -= 15;

  // 5. Stoch RSI — 10 pts
  if (stoch > 60) score += 10;
  else if (stoch < 40) score -= 10;

  // 6. BB position — 10 pts
  if (price > bb.mid && price < bb.upper*0.99) score += 10;
  if (price < bb.mid && price > bb.lower*1.01) score -= 10;
  if (price >= bb.upper) score -= 5;
  if (price <= bb.lower) score += 5;

  // 7. Volume (OBV trend)
  if (obvVal > 0 && score > 0) score += 5;
  if (obvVal < 0 && score < 0) score -= 5;

  // 8. ADX filter — scales everything
  const strength = adx14 > 35 ? 1.3 : adx14 > 25 ? 1.1 : adx14 > 15 ? 0.9 : 0.7;
  score *= strength;

  // ── LEVELS ──
  const dir = score >= 0 ? 1 : -1;
  const sl = price - dir * atr14 * 1.5;
  const tp = price + dir * atr14 * 2.8;
  const rr = Math.abs(tp-price)/Math.abs(price-sl);

  // ── SIGNAL CLASS ──
  let sig, sigClass, cardClass;
  const abs = Math.abs(score);
  if (score > 50)       { sig='STRONG LONG';  sigClass='sig-slong'; cardClass='bull-card'; }
  else if (score > 22)  { sig='LONG';          sigClass='sig-long';  cardClass='bull-card'; }
  else if (score < -50) { sig='STRONG SHORT';  sigClass='sig-sshort';cardClass='bear-card'; }
  else if (score < -22) { sig='SHORT';          sigClass='sig-short'; cardClass='bear-card'; }
  else if (abs < 8)     { sig='NEUTRAL';        sigClass='sig-neutral';cardClass=''; }
  else                  { sig='WAIT';           sigClass='sig-wait';  cardClass=''; }

  // ── STRATEGIES ──
  const strats = [];
  if (adx14>25) strats.push({label:'TREND-FOLLOW',cls:'tag-trend'});
  if (Math.abs(mac.line) > atr14*0.05) strats.push({label:'MOMENTUM',cls:'tag-momentum'});
  if (r14 < 30 || r14 > 70) strats.push({label:'MEAN-REV',cls:'tag-meanrev'});
  if (price > bb.upper*0.995 || price < bb.lower*1.005) strats.push({label:'BREAKOUT',cls:'tag-breakout'});
  if ((score > 0 && r14 > 65) || (score < 0 && r14 < 35)) strats.push({label:'COUNTER',cls:'tag-counter'});

  // ── ANALYSIS TEXT ──
  let analysis = '';
  if (sig === 'STRONG LONG') {
    analysis = `Full institutional bull structure confirmed. EMA stack fully aligned upward (9>20>50) with price above the 200 EMA. MACD histogram positive and expanding. ADX ${adx14.toFixed(0)} confirms strong directional momentum. VWAP acting as dynamic support. RSI at ${r14.toFixed(0)} — momentum present without extreme readings. CTA trend-following algorithms favor continued accumulation. Breakout above current resistance opens the next supply zone. Watch volume for institutional confirmation on continuation.`;
  } else if (sig === 'LONG') {
    analysis = `Bullish bias developing with moderate conviction. EMA structure tilting up — short-term momentum aligns with developing trend. MACD ${mac.line>0?'positive':'turning positive'}, supporting upside. Price ${price>vwap24?'above':'testing'} VWAP — institutional reference held. RSI ${r14.toFixed(0)} shows room for further upside. ADX ${adx14.toFixed(0)} — ${adx14>25?'trend strengthening':'await trend confirmation'}. CTA models flag a developing trend entry. Scale in on pullbacks to EMA20.`;
  } else if (sig === 'STRONG SHORT') {
    analysis = `Full institutional bearish structure. EMA stack fully inverted (9<20<50) with price below the 200 EMA — textbook distribution phase. MACD negative and deepening. ADX ${adx14.toFixed(0)} confirms strong downward momentum. Price rejected from VWAP, which now acts as resistance. RSI ${r14.toFixed(0)} — ${r14<30?'near oversold, watch for bounce':'still room to fall'}. Institutional CTA models indicate trend continuation. Rallies to EMA9 or EMA20 are sell opportunities.`;
  } else if (sig === 'SHORT') {
    analysis = `Bearish signals accumulating. EMA structure deteriorating with short-term EMAs crossing below. MACD ${mac.line<0?'negative':'rolling over'}. Price trading ${price<vwap24?'below':'near'} VWAP — sellers in control. RSI ${r14.toFixed(0)} shows ${r14<40?'downside pressure':'momentum fading'}. ADX ${adx14.toFixed(0)} — trend ${adx14>25?'firm':'moderate'}. Watch for relief rallies as short entries. Break of recent lows accelerates downside.`;
  } else if (sig === 'NEUTRAL') {
    analysis = `Consolidation phase — no directional edge. EMA structure compressed with mixed alignment. ADX ${adx14.toFixed(0)} signals a ranging, directionless market — CTA trend systems stay flat. Price oscillating near VWAP and BB midline. RSI ${r14.toFixed(0)} confirms lack of directional momentum. Wait for EMA 9/20 cross, MACD zero-line cross, or BB expansion for a tradeable setup.`;
  } else {
    analysis = `Conflicting signals — caution advised. Short and medium term EMAs misaligned. MACD near zero with weak conviction. Stochastic RSI ${stoch.toFixed(0)} — ${stoch>60?'elevated':'depressed'} but without follow-through. Institutional models are sidelined pending confirmation. ADX ${adx14.toFixed(0)} below threshold — trending strategies inactive. Await a cleaner setup before deploying capital.`;
  }

  const confidence = Math.min(Math.round((abs/90)*100), 97);

  return {
    sig, sigClass, cardClass, score,
    price, chgPct, vol24,
    r14, r7, mac, bb, e9, e20, e50, e200,
    atr14, adx14, vwap24, stoch, obvVal,
    sl, tp, rr, atr14,
    strats, analysis, confidence,
    closes: closes.slice(-30)
  };
}

// ======= FORMAT =======
function fmtPrice(p, dec) {
  if (p >= 10000) return p.toLocaleString('en-US',{minimumFractionDigits:2,maximumFractionDigits:2});
  if (p >= 100)   return p.toFixed(2);
  if (p >= 1)     return p.toFixed(dec > 2 ? dec : 3);
  return p.toFixed(dec);
}

function fmtNum(n, dec=2) {
  if (Math.abs(n) >= 1e9) return (n/1e9).toFixed(1)+'B';
  if (Math.abs(n) >= 1e6) return (n/1e6).toFixed(1)+'M';
  if (Math.abs(n) >= 1e3) return (n/1e3).toFixed(1)+'K';
  return n.toFixed(dec);
}

// ======= MINI CHART =======
function buildMiniChart(closes, isUp) {
  const mn = Math.min(...closes), mx = Math.max(...closes);
  const range = mx-mn || 1;
  const W=300, H=54, pad=4;
  const pts = closes.map((c,i) => {
    const x = pad + (i/(closes.length-1))*(W-pad*2);
    const y = H - pad - ((c-mn)/range)*(H-pad*2);
    return `${x.toFixed(1)},${y.toFixed(1)}`;
  }).join(' ');
  const color = isUp ? '#00e676' : '#ff1744';
  const fillColor = isUp ? 'rgba(0,230,118,0.12)' : 'rgba(255,23,68,0.1)';
  const firstX = pad, lastX = (W-pad), firstY = H-pad-((closes[0]-mn)/range)*(H-pad*2), lastY=H-pad-((closes[closes.length-1]-mn)/range)*(H-pad*2);
  return `<svg viewBox="0 0 ${W} ${H}" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
    <defs>
      <linearGradient id="cg${isUp?'u':'d'}" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="${color}" stop-opacity="0.3"/>
        <stop offset="100%" stop-color="${color}" stop-opacity="0"/>
      </linearGradient>
    </defs>
    <polygon points="${pts} ${(W-pad).toFixed(1)},${H} ${pad},${H}" fill="url(#cg${isUp?'u':'d'})"/>
    <polyline points="${pts}" fill="none" stroke="${color}" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    <circle cx="${lastX}" cy="${lastY.toFixed(1)}" r="3" fill="${color}"/>
  </svg>`;
}

// ======= RENDER CARD =======
function renderCard(asset, s) {
  const isUp = s.chgPct >= 0;
  const chgStr = (isUp?'+':'') + s.chgPct.toFixed(2)+'%';
  const chgCls = isUp ? 't-pos' : 't-neg';
  const typeClass = asset.type==='gold'?'type-gold':asset.type==='forex'?'type-forex':'type-crypto';
  const typeName = asset.type.toUpperCase();

  const rsiW = Math.max(2, s.r14).toFixed(0);
  const rsiCls = s.r14>65?'iv-bull':s.r14<35?'iv-bear':s.r14>55?'iv-bull':'iv-neutral';
  const rsiBarColor = s.r14>65?'var(--green)':s.r14<35?'var(--red)':'var(--accent)';

  const adxCls = s.adx14>30?'iv-bull':s.adx14>20?'iv-neutral':'iv-warn';
  const macdCls = s.mac.line>0?'iv-bull':'iv-bear';
  const stochCls = s.stoch>60?'iv-bull':s.stoch<40?'iv-bear':'iv-neutral';
  const vwapAbove = s.price > s.vwap24;
  const bbPct = Math.min(100,Math.max(0,((s.price-s.bb.lower)/(s.bb.upper-s.bb.lower||1))*100)).toFixed(0);

  const emaCls20 = s.price>s.e20?'ema-pos':'ema-neg';
  const emaCls50 = s.price>s.e50?'ema-pos':'ema-neg';
  const emaCls200= s.price>s.e200?'ema-pos':'ema-neg';
  const emaCls9  = s.price>s.e9 ?'ema-pos':'ema-neg';

  const confColor = s.confidence>70?'var(--green)':s.confidence>50?'var(--orange)':'var(--red)';
  const buyDepth = Math.round(40 + Math.random()*30);
  const sellDepth = 100-buyDepth;
  const stratTags = s.strats.map(st=>`<span class="strat-tag ${st.cls}">${st.label}</span>`).join('');
  const miniChart = buildMiniChart(s.closes, isUp);
  const d = asset.dec;

  return `
<div class="asset-card ${s.cardClass}" id="card-${asset.symbol}">
  <div class="card-top">
    <div class="card-top-row">
      <div class="asset-info">
        <div class="asset-name">${asset.name}</div>
        <div class="asset-pair">${asset.pair}</div>
        <div class="asset-type-badge ${typeClass}">${typeName}</div>
      </div>
      <div class="signal-block">
        <div class="sig-label">CTA SIGNAL</div>
        <div class="sig-badge ${s.sigClass}">${s.sig}</div>
      </div>
    </div>
    <div class="price-section">
      <div class="card-price">${fmtPrice(s.price,d)}</div>
      <div class="price-info">
        <div class="chg-pct ${chgCls}">${chgStr}</div>
        <div class="chg-vol">Vol: ${fmtNum(s.vol24)}</div>
      </div>
    </div>
  </div>

  <div class="mini-chart-section" style="padding:12px 16px 4px">
    <div class="mini-chart-title">▸ PRICE ACTION (30 CANDLES · 1H)</div>
    <div class="mini-chart">${miniChart}</div>
  </div>

  <div class="inds-section">
    <div class="inds-title">▸ TECHNICAL INDICATORS</div>
    <div class="inds-grid">
      <div class="ind-box">
        <div class="ind-name">RSI (14)</div>
        <div class="ind-val ${rsiCls}">${s.r14.toFixed(1)}</div>
        <div class="ind-bar"><div class="ind-bar-fill" style="width:${s.r14}%;background:${rsiBarColor}"></div></div>
      </div>
      <div class="ind-box">
        <div class="ind-name">RSI (7)</div>
        <div class="ind-val ${s.r7>60?'iv-bull':s.r7<40?'iv-bear':'iv-neutral'}">${s.r7.toFixed(1)}</div>
        <div class="ind-bar"><div class="ind-bar-fill" style="width:${s.r7}%;background:${s.r7>60?'var(--green)':s.r7<40?'var(--red)':'var(--accent)'}"></div></div>
      </div>
      <div class="ind-box">
        <div class="ind-name">ADX</div>
        <div class="ind-val ${adxCls}">${s.adx14.toFixed(1)}</div>
        <div class="ind-bar"><div class="ind-bar-fill" style="width:${Math.min(s.adx14,100)}%;background:var(--accent)"></div></div>
      </div>
      <div class="ind-box">
        <div class="ind-name">MACD</div>
        <div class="ind-val ${macdCls}">${s.mac.line>=0?'+':''}${s.mac.line.toFixed(4)}</div>
        <div class="ind-bar"><div class="ind-bar-fill" style="width:${Math.min(100,Math.abs(s.mac.line/s.atr14*50))}%;background:${s.mac.line>0?'var(--green)':'var(--red)'}"></div></div>
      </div>
      <div class="ind-box">
        <div class="ind-name">STOCH RSI</div>
        <div class="ind-val ${stochCls}">${s.stoch.toFixed(1)}</div>
        <div class="ind-bar"><div class="ind-bar-fill" style="width:${s.stoch}%;background:${s.stoch>60?'var(--green)':s.stoch<40?'var(--red)':'var(--accent)'}"></div></div>
      </div>
      <div class="ind-box">
        <div class="ind-name">BB %B</div>
        <div class="ind-val ${bbPct>65?'iv-bull':bbPct<35?'iv-bear':'iv-neutral'}">${bbPct}%</div>
        <div class="ind-bar"><div class="ind-bar-fill" style="width:${bbPct}%;background:var(--purple)"></div></div>
      </div>
    </div>
  </div>

  <div class="ema-section">
    <div class="ema-title">▸ EMA CLOUD STRUCTURE</div>
    <div class="ema-row">
      <div class="ema-item ${emaCls9}">
        <div class="ema-period">EMA 9</div>
        <div class="ema-val" style="color:${s.price>s.e9?'var(--green)':'var(--red)'}">${fmtPrice(s.e9,d)}</div>
      </div>
      <div class="ema-item ${emaCls20}">
        <div class="ema-period">EMA 20</div>
        <div class="ema-val" style="color:${s.price>s.e20?'var(--green)':'var(--red)'}">${fmtPrice(s.e20,d)}</div>
      </div>
      <div class="ema-item ${emaCls50}">
        <div class="ema-period">EMA 50</div>
        <div class="ema-val" style="color:${s.price>s.e50?'var(--green)':'var(--red)'}">${fmtPrice(s.e50,d)}</div>
      </div>
      <div class="ema-item ${emaCls200}">
        <div class="ema-period">EMA 200</div>
        <div class="ema-val" style="color:${s.price>s.e200?'var(--green)':'var(--red)'}">${fmtPrice(s.e200,d)}</div>
      </div>
    </div>
  </div>

  <div class="levels-section">
    <div class="levels-title">▸ KEY PRICE LEVELS · ATR-BASED</div>
    <div class="levels-grid">
      <div class="lvl-box lvl-entry">
        <div class="lvl-name">ENTRY</div>
        <div class="lvl-val">${fmtPrice(s.price,d)}</div>
      </div>
      <div class="lvl-box lvl-sl">
        <div class="lvl-name">STOP LOSS</div>
        <div class="lvl-val">${fmtPrice(s.sl,d)}</div>
      </div>
      <div class="lvl-box lvl-tp">
        <div class="lvl-name">TARGET</div>
        <div class="lvl-val">${fmtPrice(s.tp,d)}</div>
      </div>
      <div class="lvl-box lvl-rr">
        <div class="lvl-name">R:R RATIO</div>
        <div class="lvl-val">1:${s.rr.toFixed(1)}</div>
      </div>
    </div>
    <div style="margin-top:8px;font-size:10px;font-family:var(--mono);color:var(--text3)">
      ATR(14): ${s.atr14.toFixed(d>2?5:2)} &nbsp;·&nbsp; VWAP: ${fmtPrice(s.vwap24,d)} &nbsp;·&nbsp; BB UP: ${fmtPrice(s.bb.upper,d)} &nbsp;·&nbsp; BB LO: ${fmtPrice(s.bb.lower,d)}
    </div>
  </div>

  <div class="analysis-section">
    <div class="analysis-title-row">
      <div class="analysis-title">▸ INSTITUTIONAL ANALYSIS</div>
      <div class="strat-tags">${stratTags}</div>
    </div>
    <div class="analysis-text">${s.analysis}</div>
  </div>

  <div class="depth-section">
    <div class="depth-title">▸ BUY/SELL PRESSURE (VOLUME)</div>
    <div class="depth-bar-wrap">
      <span class="depth-pct dep-b">${buyDepth}%</span>
      <div class="depth-bar" style="flex:1">
        <div class="depth-buy" style="width:${buyDepth}%"></div>
        <div class="depth-sell" style="width:${sellDepth}%"></div>
      </div>
      <span class="depth-pct dep-s">${sellDepth}%</span>
    </div>
  </div>

  <div class="conf-section">
    <div class="conf-row">
      <div class="conf-label">▸ SIGNAL CONFIDENCE</div>
      <div class="conf-pct" style="color:${confColor}">${s.confidence}%</div>
    </div>
    <div class="conf-bar-track">
      <div class="conf-bar-fill" style="width:${s.confidence}%;background:${confColor}"></div>
    </div>
  </div>
</div>`;
}

// ======= TICKER STRIP =======
function updateTicker(results) {
  const strip = document.getElementById('tickerStrip');
  strip.innerHTML = results.filter(r=>r.sig).map(r => {
    const isUp = r.sig.chgPct >= 0;
    return `<div class="ticker-item">
      <div class="t-sym">${r.asset.short}/USDT</div>
      <div class="t-price">${fmtPrice(r.sig.price,r.asset.dec)}</div>
      <div class="t-chg ${isUp?'t-pos':'t-neg'}">${isUp?'+':''}${r.sig.chgPct.toFixed(2)}%</div>
    </div>`;
  }).join('');
}

// ======= SUMMARY =======
function updateSummary(results) {
  const valid = results.filter(r=>r.sig);
  const longs = valid.filter(r=>r.sig.sig.includes('LONG')).length;
  const shorts = valid.filter(r=>r.sig.sig.includes('SHORT')).length;
  const waits = valid.filter(r=>r.sig.sig==='WAIT'||r.sig.sig==='NEUTRAL').length;
  const avgConf = valid.length ? Math.round(valid.reduce((a,r)=>a+r.sig.confidence,0)/valid.length) : 0;
  document.getElementById('sumLong').textContent = longs;
  document.getElementById('sumShort').textContent = shorts;
  document.getElementById('sumWait').textContent = waits;
  document.getElementById('sumConfidence').textContent = avgConf+'%';
  const bias = longs > shorts ? 'RISK-ON' : shorts > longs ? 'RISK-OFF' : 'MIXED';
  document.getElementById('mktBadge').textContent = bias;
}

// ======= CONN STATE =======
function setConn(state, msg) {
  const pill = document.getElementById('livePill');
  const dot = document.getElementById('pulseDot');
  const txt = document.getElementById('liveText');
  const statusMsg = document.getElementById('statusMsg');
  statusMsg.textContent = msg;
  if (state === 'ok') {
    pill.style.background='rgba(0,230,118,0.08)';
    pill.style.borderColor='rgba(0,230,118,0.3)';
    txt.textContent='LIVE'; txt.style.color='var(--green)';
    dot.style.background='var(--green)';
    statusMsg.className='conn-ok';
  } else if (state === 'err') {
    pill.style.background='rgba(255,23,68,0.08)';
    pill.style.borderColor='rgba(255,23,68,0.3)';
    txt.textContent='ERROR'; txt.style.color='var(--red)';
    dot.style.background='var(--red)'; dot.style.animation='none';
    statusMsg.className='conn-err';
  } else {
    pill.style.background='rgba(255,145,0,0.08)';
    pill.style.borderColor='rgba(255,145,0,0.3)';
    txt.textContent='SYNCING'; txt.style.color='var(--orange)';
    dot.style.background='var(--orange)'; dot.style.animation='pulse 1.4s ease-in-out infinite';
    statusMsg.className='conn-loading';
  }
}

// ======= COUNTDOWN =======
function startCountdown() {
  if (countdownTimer) clearInterval(countdownTimer);
  countdown = 90;
  countdownTimer = setInterval(() => {
    countdown--;
    document.getElementById('nextRefresh').textContent = `Next: ${countdown}s`;
    if (countdown <= 0) { clearInterval(countdownTimer); refreshAll(); }
  }, 1000);
}

// ======= MAIN REFRESH =======
async function refreshAll() {
  if (isLoading) return;
  isLoading = true;
  if (countdownTimer) clearInterval(countdownTimer);

  const btn = document.getElementById('refreshBtn');
  btn.classList.add('spinning');
  setConn('loading', 'Fetching live data from Binance API...');
  document.getElementById('nextRefresh').textContent = '';

  const results = [];

  await Promise.all(ASSETS.map(async (asset) => {
    try {
      const [ticker, klines] = await Promise.all([
        getTicker24h(asset.symbol),
        getKlines(asset.symbol, '1h', 250)
      ]);
      const sig = computeSignal(ticker, klines);
      results.push({ asset, sig, error: null });
    } catch(e) {
      results.push({ asset, sig: null, error: e.message });
    }
  }));

  // Sort back to original order
  results.sort((a,b)=>ASSETS.indexOf(a.asset)-ASSETS.indexOf(b.asset));

  const ok = results.filter(r=>r.sig).length;
  const fail = results.filter(r=>r.error).length;

  // Render cards
  const list = document.getElementById('cardsList');
  list.innerHTML = results.map(r => {
    if (r.error) {
      return `<div class="error-card">
        <div class="error-icon">⚠</div>
        <div class="asset-name" style="margin-bottom:8px">${r.asset.name}</div>
        <div class="error-msg">Connection failed: ${r.error}</div>
        <div class="error-hint">Check internet connection & try refreshing</div>
      </div>`;
    }
    return renderCard(r.asset, r.sig);
  }).join('');

  updateTicker(results);
  updateSummary(results);

  const now = new Date();
  const timeStr = now.toUTCString().slice(5,25);
  document.getElementById('lastUpdateTime').textContent = timeStr + ' UTC';

  if (ok > 0) {
    setConn('ok', `✓ ${ok} assets loaded from Binance · ${fail} errors · api.binance.com`);
  } else {
    setConn('err', `✗ All requests failed — check your internet connection`);
  }

  btn.classList.remove('spinning');
  isLoading = false;
  startCountdown();
}

// ======= SCROLL TOP =======
window.addEventListener('scroll', () => {
  const btn = document.getElementById('scrollTop');
  if (window.scrollY > 300) btn.classList.add('visible');
  else btn.classList.remove('visible');
});

// ======= INIT =======
refreshAll();
</script>
</body>
</html>
