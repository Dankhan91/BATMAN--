# BATMAN--
BATMAN
<!DOCTYPE html>
<html lang="en"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BATMAN — Evasive ASIN Detection &amp; Treatment Flowchart</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'Segoe UI',system-ui,-apple-system,sans-serif;background:#0f1923;color:#e0e6ed;overflow-x:hidden}
.header{background:linear-gradient(135deg,#1a1a2e 0%,#16213e 50%,#0f3460 100%);padding:28px 40px;text-align:center;border-bottom:3px solid #4A90E2;position:relative;overflow:hidden}
.header::before{content:'';position:absolute;top:-50%;left:-50%;width:200%;height:200%;background:radial-gradient(circle at 30% 50%,rgba(74,144,226,0.08) 0%,transparent 50%);animation:headerGlow 8s ease-in-out infinite}
@keyframes headerGlow{0%,100%{transform:translate(0,0)}50%{transform:translate(5%,3%)}}
.header h1{font-size:28px;font-weight:700;color:#fff;position:relative;letter-spacing:1px}
.header h1 span{color:#4A90E2}
.header p{color:#8899aa;font-size:14px;margin-top:6px;position:relative}
.legend{display:flex;justify-content:center;gap:20px;padding:14px 20px;background:rgba(22,33,62,0.8);border-bottom:1px solid rgba(74,144,226,0.2);flex-wrap:wrap}
.legend-item{display:flex;align-items:center;gap:6px;font-size:12px;color:#8899aa}
.legend-dot{width:12px;height:12px;border-radius:3px}
.main-container{display:flex;min-height:calc(100vh - 140px)}
.flow-area{flex:1;padding:30px;overflow-y:auto;position:relative}
.flow-section{margin-bottom:30px}
.section-label{font-size:11px;text-transform:uppercase;letter-spacing:2px;color:#4A90E2;margin-bottom:14px;padding-left:8px;font-weight:600}
.flow-row{display:flex;align-items:flex-start;justify-content:center;gap:16px;margin-bottom:8px;flex-wrap:wrap;position:relative}
.connector-down{display:flex;justify-content:center;margin:4px 0}
.connector-down .arrow{width:2px;height:28px;background:linear-gradient(to bottom,#4A90E2,#3a7bc8);position:relative}
.connector-down .arrow::after{content:'▼';position:absolute;bottom:-10px;left:50%;transform:translateX(-50%);color:#4A90E2;font-size:10px}
.connector-split{display:flex;justify-content:center;align-items:flex-start;gap:0;margin:4px 0;position:relative}
.split-line{height:2px;background:#4A90E2;flex:1;max-width:200px;margin-top:12px}
.split-label{font-size:11px;color:#4A90E2;font-weight:600;padding:2px 10px;background:rgba(74,144,226,0.1);border-radius:10px;white-space:nowrap}
.node{background:linear-gradient(135deg,#1a2744 0%,#1e2d4a 100%);border:2px solid #2a3f5f;border-radius:12px;padding:16px 20px;cursor:pointer;transition:all 0.3s ease;position:relative;min-width:180px;max-width:320px;text-align:center;user-select:none}
.node:hover{transform:translateY(-3px);box-shadow:0 8px 25px rgba(74,144,226,0.25);border-color:#4A90E2}
.node.active{border-color:#4A90E2;box-shadow:0 0 20px rgba(74,144,226,0.3);background:linear-gradient(135deg,#1a2f55 0%,#1e3a5f 100%)}
.node .icon{font-size:22px;margin-bottom:6px}
.node .title{font-size:13px;font-weight:600;color:#e0e6ed;line-height:1.3}
.node .subtitle{font-size:11px;color:#6b7f99;margin-top:4px}
.node.start{border-color:#4A90E2;background:linear-gradient(135deg,#0f2a4a 0%,#163a5f 100%)}
.node.decision{border-color:#F39C12;background:linear-gradient(135deg,#2a2210 0%,#3a3018 100%);transform:rotate(0deg);border-radius:12px}
.node.decision .icon{color:#F39C12}
.node.action-positive{border-color:#2ECC71;background:linear-gradient(135deg,#0f2a1a 0%,#163a25 100%)}
.node.action-negative{border-color:#E74C3C;background:linear-gradient(135deg,#2a1010 0%,#3a1818 100%)}
.node.process{border-color:#9B59B6;background:linear-gradient(135deg,#1a1030 0%,#251840 100%)}
.node.data{border-color:#1ABC9C;background:linear-gradient(135deg,#0a2a25 0%,#103a35 100%)}
.node.tactic{border-color:#E67E22;background:linear-gradient(135deg,#2a1a0a 0%,#3a2510 100%);min-width:130px;max-width:160px;padding:12px 10px}
.node.tactic .title{font-size:11px}
.node .pulse{position:absolute;top:-4px;right:-4px;width:12px;height:12px;background:#4A90E2;border-radius:50%;animation:pulse 2s infinite}
@keyframes pulse{0%{box-shadow:0 0 0 0 rgba(74,144,226,0.6)}70%{box-shadow:0 0 0 8px rgba(74,144,226,0)}100%{box-shadow:0 0 0 0 rgba(74,144,226,0)}}
.detail-panel{position:fixed;top:0;right:-520px;width:500px;height:100vh;background:linear-gradient(180deg,#141e30 0%,#1a2744 100%);border-left:2px solid #4A90E2;box-shadow:-10px 0 40px rgba(0,0,0,0.5);transition:right 0.4s cubic-bezier(0.25,0.8,0.25,1);z-index:1000;overflow-y:auto;padding:0}
.detail-panel.open{right:0}
.panel-header{background:linear-gradient(135deg,#0f2a4a,#1a3a5f);padding:24px;border-bottom:1px solid rgba(74,144,226,0.3);position:sticky;top:0;z-index:10}
.panel-close{position:absolute;top:20px;right:20px;background:none;border:2px solid #4A90E2;color:#4A90E2;width:36px;height:36px;border-radius:50%;cursor:pointer;font-size:18px;display:flex;align-items:center;justify-content:center;transition:all 0.2s}
.panel-close:hover{background:#4A90E2;color:#fff}
.panel-icon{font-size:32px;margin-bottom:8px}
.panel-title{font-size:20px;font-weight:700;color:#fff}
.panel-subtitle{font-size:13px;color:#6b7f99;margin-top:4px}
.panel-body{padding:24px}
.panel-section{margin-bottom:20px}
.panel-section-title{font-size:12px;text-transform:uppercase;letter-spacing:1.5px;color:#4A90E2;margin-bottom:10px;font-weight:600;display:flex;align-items:center;gap:6px}
.panel-text{font-size:13px;color:#b0bec5;line-height:1.7}
.panel-list{list-style:none;padding:0}
.panel-list li{padding:8px 12px;margin:4px 0;background:rgba(74,144,226,0.08);border-radius:8px;font-size:13px;color:#b0bec5;border-left:3px solid #4A90E2;line-height:1.5}
.panel-list li strong{color:#e0e6ed}
.example-box{background:rgba(243,156,18,0.08);border:1px solid rgba(243,156,18,0.2);border-radius:8px;padding:14px;margin:8px 0}
.example-box .ex-title{font-size:11px;text-transform:uppercase;color:#F39C12;font-weight:600;margin-bottom:6px}
.example-box .ex-content{font-size:12px;color:#b0bec5;line-height:1.6}
.example-box code{background:rgba(255,255,255,0.08);padding:2px 6px;border-radius:4px;font-size:11px;color:#e0e6ed}
.warning-box{background:rgba(231,76,60,0.08);border:1px solid rgba(231,76,60,0.2);border-radius:8px;padding:14px;margin:8px 0}
.warning-box .w-title{font-size:11px;text-transform:uppercase;color:#E74C3C;font-weight:600;margin-bottom:6px}
.warning-box .w-content{font-size:12px;color:#b0bec5;line-height:1.6}
.success-box{background:rgba(46,204,113,0.08);border:1px solid rgba(46,204,113,0.2);border-radius:8px;padding:14px;margin:8px 0}
.success-box .s-title{font-size:11px;text-transform:uppercase;color:#2ECC71;font-weight:600;margin-bottom:6px}
.success-box .s-content{font-size:12px;color:#b0bec5;line-height:1.6}
.tag{display:inline-block;padding:3px 10px;border-radius:12px;font-size:11px;font-weight:600;margin:2px}
.tag.blue{background:rgba(74,144,226,0.15);color:#4A90E2}
.tag.orange{background:rgba(243,156,18,0.15);color:#F39C12}
.tag.red{background:rgba(231,76,60,0.15);color:#E74C3C}
.tag.green{background:rgba(46,204,113,0.15);color:#2ECC71}
.tag.purple{background:rgba(155,89,182,0.15);color:#9B59B6}
.overlay{position:fixed;top:0;left:0;width:100%;height:100%;background:rgba(0,0,0,0.5);z-index:999;opacity:0;pointer-events:none;transition:opacity 0.3s}
.overlay.open{opacity:1;pointer-events:auto}
.branch-labels{display:flex;justify-content:center;gap:120px;margin:2px 0}
.branch-label{font-size:11px;font-weight:700;padding:3px 12px;border-radius:10px}
.branch-label.yes{color:#2ECC71;background:rgba(46,204,113,0.1)}
.branch-label.no{color:#E74C3C;background:rgba(231,76,60,0.1)}
.tactic-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;max-width:700px;margin:0 auto}
@media(max-width:900px){.tactic-grid{grid-template-columns:repeat(2,1fr)}.detail-panel{width:100%;right:-100%}.flow-row{flex-direction:column;align-items:center}.branch-labels{gap:40px}}
.breadcrumb{display:flex;align-items:center;gap:6px;margin-bottom:16px;flex-wrap:wrap}
.breadcrumb span{font-size:11px;color:#6b7f99}
.breadcrumb span.current{color:#4A90E2;font-weight:600}
.step-badge{display:inline-flex;align-items:center;justify-content:center;width:24px;height:24px;border-radius:50%;background:#4A90E2;color:#fff;font-size:11px;font-weight:700;margin-right:6px}
.media-central-steps{counter-reset:mc-step}
.mc-step{counter-increment:mc-step;padding:10px 12px 10px 40px;margin:6px 0;background:rgba(74,144,226,0.06);border-radius:8px;font-size:13px;color:#b0bec5;position:relative;line-height:1.5}
.mc-step::before{content:counter(mc-step);position:absolute;left:10px;top:10px;width:22px;height:22px;border-radius:50%;background:#4A90E2;color:#fff;font-size:11px;font-weight:700;display:flex;align-items:center;justify-content:center}
</style>
<link id="translator-css" type="text/css" class="" rel="stylesheet" href="chrome-extension://kaohpmpldmifmibocoaihahnilondioa/injectableResources/v2/translator.css"><link id="translator-jspanel-style" type="text/css" class="" rel="stylesheet" href="chrome-extension://kaohpmpldmifmibocoaihahnilondioa/static/css/jspanel.css"><link id="mhl-style-sheet" type="text/css" class="" rel="stylesheet" href="chrome-extension://kaohpmpldmifmibocoaihahnilondioa/injectableResources/multiTextHighlighter/mhl.css"></head>
<body>

<div class="header">
  <h1>🦇 PROJECT <span>BATMAN</span></h1>
  <p>Evasive ASIN Detection &amp; Treatment — Interactive Process Flowchart</p>
</div>

<div class="legend">
  <div class="legend-item"><div class="legend-dot" style="background:#4A90E2"></div>Start / Process</div>
  <div class="legend-item"><div class="legend-dot" style="background:#F39C12"></div>Decision Gate</div>
  <div class="legend-item"><div class="legend-dot" style="background:#2ECC71"></div>Positive Action</div>
  <div class="legend-item"><div class="legend-dot" style="background:#E74C3C"></div>Restrict / Block</div>
  <div class="legend-item"><div class="legend-dot" style="background:#9B59B6"></div>Enforcement</div>
  <div class="legend-item"><div class="legend-dot" style="background:#1ABC9C"></div>Data / Tools</div>
  <div class="legend-item"><div class="legend-dot" style="background:#E67E22"></div>Evasion Tactic</div>
  <div class="legend-item" style="margin-left:12px;padding-left:12px;border-left:1px solid #2a3f5f"><span style="font-size:14px">👆</span> Click any node for details</div>
</div>

<div class="main-container">
  <div class="flow-area">

    <!-- PHASE 1: DETECTION -->
    <div class="flow-section">
      <div class="section-label">Phase 1 — Detection</div>
      <div class="flow-row">
        <div class="node start" onclick="showPanel('flagged')">
          <div class="pulse"></div>
          <div class="icon">🚨</div>
          <div class="title">ASIN Flagged by Detection System</div>
          <div class="subtitle">Automated Rules / Rule Writing / Website Audit</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
    </div>

    <!-- PHASE 2: REVIEW -->
    <div class="flow-section">
      <div class="section-label">Phase 2 — Manual Classification Review</div>
      <div class="flow-row">
        <div class="node start" onclick="showPanel('manual_review')">
          <div class="icon">🔍</div>
          <div class="title">Manual Classification Team Review</div>
          <div class="subtitle">Examine PDP attributes + product images</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
      <div class="flow-row" style="gap:40px">
        <div class="node" onclick="showPanel('check_pdp')">
          <div class="icon">📝</div>
          <div class="title">Check PDP Text</div>
          <div class="subtitle">Title, Bullets, Description</div>
        </div>
        <div class="node" onclick="showPanel('check_images')">
          <div class="icon">🖼️</div>
          <div class="title">Check Product Images</div>
          <div class="subtitle">Media Central — Physical IDs</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
    </div>

    <!-- PHASE 3: EVASIVE DECISION -->
    <div class="flow-section">
      <div class="section-label">Phase 3 — Evasive Behavior Assessment</div>
      <div class="flow-row">
        <div class="node decision" onclick="showPanel('evasive_decision')">
          <div class="icon">⚖️</div>
          <div class="title">Evasive Behavior Detected?</div>
          <div class="subtitle">Distinguish evasive vs. non-evasive</div>
        </div>
      </div>
      <div class="branch-labels">
        <span class="branch-label yes">✓ YES — Evasive</span>
        <span class="branch-label no">✗ NO — Not Evasive</span>
      </div>
      <div class="flow-row" style="gap:60px">
        <div class="node action-negative" onclick="showPanel('identify_tactic')">
          <div class="icon">🎯</div>
          <div class="title">Identify Evasion Tactic Type</div>
          <div class="subtitle">6 categories of evasion</div>
        </div>
        <div class="node decision" onclick="showPanel('compliant_check')">
          <div class="icon">📋</div>
          <div class="title">Is Product Compliant?</div>
          <div class="subtitle">Standard RP review</div>
        </div>
      </div>
    </div>

    <!-- TACTIC TYPES -->
    <div class="flow-section">
      <div class="section-label">Evasion Tactic Types (Click to explore)</div>
      <div class="tactic-grid">
        <div class="node tactic" onclick="showPanel('tactic_chars')">
          <div class="icon">🔤</div>
          <div class="title">Special Characters</div>
          <div class="subtitle">Linguistic symbols, hyphens, underscores</div>
        </div>
        <div class="node tactic" onclick="showPanel('tactic_misspell')">
          <div class="icon">✏️</div>
          <div class="title">Misspellings / Omissions</div>
          <div class="subtitle">Deliberate typos to bypass rules</div>
        </div>
        <div class="node tactic" onclick="showPanel('tactic_numbers')">
          <div class="icon">🔢</div>
          <div class="title">Numbers for Letters</div>
          <div class="subtitle">e.g., "0" instead of "O"</div>
        </div>
        <div class="node tactic" onclick="showPanel('tactic_images')">
          <div class="icon">🖼️</div>
          <div class="title">Image Tampering</div>
          <div class="subtitle">Content removal, label swapping</div>
        </div>
        <div class="node tactic" onclick="showPanel('tactic_generic')">
          <div class="icon">📄</div>
          <div class="title">Generic Descriptions</div>
          <div class="subtitle">Vague text, with or without image</div>
        </div>
        <div class="node tactic" onclick="showPanel('tactic_misrep')">
          <div class="icon">🎭</div>
          <div class="title">Intentional Misrepresentation</div>
          <div class="subtitle">Legal description + prohibited image</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
    </div>

    <!-- PHASE 4: TREATMENT -->
    <div class="flow-section">
      <div class="section-label">Phase 4 — Treatment &amp; Classification</div>
      <div class="flow-row">
        <div class="node decision" onclick="showPanel('scope_check')">
          <div class="icon">🔎</div>
          <div class="title">Is ASIN Covered Under Current Rule Scope?</div>
          <div class="subtitle">Check if rule applies to this product</div>
        </div>
      </div>
      <div class="branch-labels">
        <span class="branch-label yes">✓ YES — In Scope</span>
        <span class="branch-label no">✗ NO — Out of Scope</span>
      </div>
      <div class="flow-row" style="gap:60px">
        <div class="node action-negative" onclick="showPanel('restrict_evasive')">
          <div class="icon">🚫</div>
          <div class="title">RESTRICT + Comment "Evasive"</div>
          <div class="subtitle">Block ASIN under current rule</div>
        </div>
        <div class="node action-positive" onclick="showPanel('nam_evasive')">
          <div class="icon">📌</div>
          <div class="title">Not a Member + Comment "Evasive"</div>
          <div class="subtitle">Flag for future detection</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
    </div>

    <!-- PHASE 5: DATA & ENFORCEMENT -->
    <div class="flow-section">
      <div class="section-label">Phase 5 — Data Extraction &amp; Enforcement</div>
      <div class="flow-row">
        <div class="node data" onclick="showPanel('query_tool')">
          <div class="icon">🗄️</div>
          <div class="title">Hubble / Datacentral Query</div>
          <div class="subtitle">SQL extracts all "Evasive" ASINs</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
      <div class="flow-row" style="gap:40px">
        <div class="node process" onclick="showPanel('serp_team')">
          <div class="icon">👤</div>
          <div class="title">SERP Team</div>
          <div class="subtitle">Seller account investigation &amp; blocking</div>
        </div>
        <div class="node process" onclick="showPanel('science_team')">
          <div class="icon">🧪</div>
          <div class="title">Science Team</div>
          <div class="subtitle">New detection models &amp; pattern analysis</div>
        </div>
      </div>
      <div class="connector-down"><div class="arrow"></div></div>
      <div class="flow-row">
        <div class="node action-negative" onclick="showPanel('account_block')">
          <div class="icon">⛔</div>
          <div class="title">Account Blocked in Paragon</div>
          <div class="subtitle">Bad actor permanently removed</div>
        </div>
      </div>
    </div>

    <!-- NON-EVASIVE BRANCH -->
    <div class="flow-section" style="margin-top:40px;border-top:1px solid rgba(74,144,226,0.15);padding-top:30px">
      <div class="section-label">Non-Evasive Branch — Legitimate Behavior</div>
      <div class="flow-row" style="gap:30px">
        <div class="node action-positive" onclick="showPanel('non_evasive')">
          <div class="icon">✅</div>
          <div class="title">Non-Evasive Behavior</div>
          <div class="subtitle">Language chars, honest mistakes, compliant products</div>
        </div>
        <div class="node action-positive" onclick="showPanel('media_central')">
          <div class="icon">🔬</div>
          <div class="title">Media Central Deep Review</div>
          <div class="subtitle">Physical ID analysis technique</div>
        </div>
      </div>
    </div>

  </div>
</div>

<!-- OVERLAY -->
<div class="overlay" id="overlay" onclick="closePanel()"></div>

<!-- DETAIL PANEL -->
<div class="detail-panel" id="detailPanel">
  <div class="panel-header">
    <button class="panel-close" onclick="closePanel()">✕</button>
    <div class="panel-icon" id="panelIcon">🔍</div>
    <div class="panel-title" id="panelTitle">Manual Classification Team Review</div>
    <div class="panel-subtitle" id="panelSubtitle">Human review of flagged ASINs</div>
  </div>
  <div class="panel-body" id="panelBody">
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">The Manual Classification team plays a crucial role in accurately categorizing and addressing evasive cases. They examine both PDP text attributes and product images to determine if the use of special characters, misspellings, or image manipulation is an attempt to deceive or mislead the system.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔎 Review Scope</div>
        <ul class="panel-list">
          <li><strong>PDP Text Attributes:</strong> Title, Product Description, Bullet Points — check for special characters, misspellings, number substitutions, generic descriptions</li>
          <li><strong>Product Images:</strong> Media Central review — check for image tampering, content removal, label swapping, misrepresentation</li>
          <li><strong>Physical ID Analysis:</strong> Switch to List View → Expand All to see complete image upload history</li>
          <li><strong>Generic Keywords:</strong> Check attribute fields for hidden search terms that reveal product's true nature</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Key Responsibility</div>
        <p class="panel-text">Differentiate between <strong>regular true positives</strong> (standard RP violations) and <strong>evasive true positives</strong> (intentional evasion tactics). This requires careful analysis and scrutiny of the content.</p>
      </div>
    </div>
</div>



<div id="viz-controls" style="position:fixed;top:15px;right:15px;z-index:9999;display:flex;gap:8px">
<button id="export-html-btn" style="background: rgb(39, 174, 96); border: 2px solid rgb(39, 174, 96); color: white; padding: 8px 14px; border-radius: 8px; cursor: pointer; font-size: 14px; font-weight: 600; box-shadow: rgba(0, 0, 0, 0.1) 0px 2px 8px; transition: 0.2s; transform: translateY(-2px);" title="Export as HTML" onmouseover="this.style.background='#27AE60';this.style.transform='translateY(-2px)'" onmouseout="this.style.background='#2ECC71';this.style.transform='translateY(0)'">💾 Export</button>
<button id="fs-btn" style="background: white; border: 2px solid rgb(74, 144, 226); color: rgb(74, 144, 226); padding: 8px 14px; border-radius: 8px; cursor: pointer; font-size: 14px; font-weight: 600; box-shadow: rgba(0, 0, 0, 0.1) 0px 2px 8px; transition: 0.2s; transform: translateY(0px);" title="Fullscreen" onmouseover="this.style.transform='translateY(-2px)'" onmouseout="this.style.transform='translateY(0)'">⛶</button>
</div>

<script>
var panelData = {
  flagged: {
    icon: '🚨', title: 'ASIN Flagged by Detection System',
    subtitle: 'Entry point into the BATMAN process',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">ASINs enter the review pipeline when they are flagged by Amazon's automated detection systems. These systems use keyword-based rules to identify potentially restricted or non-compliant products.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔗 Detection Sources</div>
        <ul class="panel-list">
          <li><strong>Manual Classification Team:</strong> Reviews flagged products to distinguish between legitimate listings and intentional evasion tactics</li>
          <li><strong>Website Audit Team:</strong> Monitors live marketplace listings to identify products that have evaded initial detection systems</li>
          <li><strong>Rule Writing Team:</strong> Develops and refines automated detection rules based on emerging evasive patterns and tactics</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🌍 Marketplaces Covered</div>
        <div><span class="tag blue">DE</span> <span class="tag blue">SE</span> <span class="tag blue">PL</span> <span class="tag blue">TR</span> <span class="tag purple">GRU</span></div>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Key Challenge</div>
        <div class="w-content">Some evasive descriptions may still be flagged by automatic detection tools if they contain specific brand or well-written keywords. The responsibility falls on the Manual Classification team to distinguish between regular true positives and evasive true positives.</div>
      </div>
    `
  },
  manual_review: {
    icon: '🔍', title: 'Manual Classification Team Review',
    subtitle: 'Human review of flagged ASINs',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">The Manual Classification team plays a crucial role in accurately categorizing and addressing evasive cases. They examine both PDP text attributes and product images to determine if the use of special characters, misspellings, or image manipulation is an attempt to deceive or mislead the system.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔎 Review Scope</div>
        <ul class="panel-list">
          <li><strong>PDP Text Attributes:</strong> Title, Product Description, Bullet Points — check for special characters, misspellings, number substitutions, generic descriptions</li>
          <li><strong>Product Images:</strong> Media Central review — check for image tampering, content removal, label swapping, misrepresentation</li>
          <li><strong>Physical ID Analysis:</strong> Switch to List View → Expand All to see complete image upload history</li>
          <li><strong>Generic Keywords:</strong> Check attribute fields for hidden search terms that reveal product's true nature</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Key Responsibility</div>
        <p class="panel-text">Differentiate between <strong>regular true positives</strong> (standard RP violations) and <strong>evasive true positives</strong> (intentional evasion tactics). This requires careful analysis and scrutiny of the content.</p>
      </div>
    `
  },
  check_pdp: {
    icon: '📝', title: 'Check PDP Text Attributes',
    subtitle: 'Title, Bullet Points, Product Description',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 What to Look For</div>
        <ul class="panel-list">
          <li><strong>Special Characters:</strong> Non-standard symbols, linguistic characters deviating from common alphabet (ë, ñ, ü used deceptively)</li>
          <li><strong>Hyphens/Underscores:</strong> Strategically placed "-" or "_" within keywords (e.g., <code>S-e-x-T-o-y</code>, <code>K_n_i_f_e</code>)</li>
          <li><strong>Misspellings:</strong> Deliberate typos to avoid keyword matching — distinguish from genuine typographical errors</li>
          <li><strong>Number Substitution:</strong> Replacing letters with numbers (e.g., "0" for "O") to bypass keyword detection</li>
          <li><strong>Generic Descriptions:</strong> Vague product descriptions that don't name the product explicitly</li>
          <li><strong>Misrepresentation:</strong> Description claims product is legal/compliant while images show otherwise</li>
        </ul>
      </div>
      <div class="example-box">
        <div class="ex-title">Real Examples from Document</div>
        <div class="ex-content">
          <strong>Special chars:</strong> ASIN B0B8VKCGQV, B0B7CS2G2C — special linguistic characters in title/description<br>
          <strong>Hyphens:</strong> ASIN B09QX5VF28, B09K3BXJ6N — hyphens/underscores within keywords<br>
          <strong>Misspelling:</strong> ASIN B08TQK571Z, B07T9ZR47Z — intentionally misspelled words<br>
          <strong>Numbers:</strong> ASIN B0B2PNMLLB — numbers substituted for letters
        </div>
      </div>
      <div class="success-box">
        <div class="s-title">💡 Evasive Indicator</div>
        <div class="s-content">For adult products, sellers frequently make assurances regarding <strong>discreet delivery</strong> — claiming confidential or inconspicuous shipping. This is another sign of evasive behavior.</div>
      </div>
    `
  },
  check_images: {
    icon: '🖼️', title: 'Check Product Images — Media Central',
    subtitle: 'Physical ID analysis for hidden evasion',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Standard vs. Deep Review</div>
        <p class="panel-text">Normal Grid view in Media Central only shows the most recent image. Sellers exploit this by uploading compliant images over non-compliant ones. The <strong>Physical ID review technique</strong> reveals the complete image history.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔬 Physical ID Review Steps</div>
        <div class="media-central-steps">
          <div class="mc-step">Switch from <strong>Grid View</strong> → <strong>List View</strong> in Media Central</div>
          <div class="mc-step">Click <strong>"Expand All"</strong> to reveal all Physical IDs</div>
          <div class="mc-step">Review ALL Physical IDs chronologically (oldest → newest upload dates)</div>
          <div class="mc-step">Click each Physical ID to view the image uploaded on that date</div>
          <div class="mc-step">Compare images across Physical IDs — look for entirely different products or edited labels</div>
        </div>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Critical Finding</div>
        <div class="w-content">Access State (Semantic) shown in green means ALL images are <strong>live</strong> — including hidden non-compliant ones. Sellers can switch back to non-compliant images after getting approved. This is the most critical detection gap identified in the document.</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 1 — Lock Pick Evasion</div>
        <div class="ex-content">Seller claimed product was a standard lock. Normal view showed compliant lock images. Physical ID review revealed: earliest image = normal lock, second image = compliant lock, <strong>third image = lock-breaking device</strong> (the actual product being sold).</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 2 — Caltrops Evasion</div>
        <div class="ex-content">Seller claimed product was star-shaped birthday decorations. Seller deleted non-compliant images. Physical ID review revealed multiple older Physical IDs containing <strong>actual caltrops (weapons)</strong> hidden behind compliant decoration images.</div>
      </div>
    `
  },
  evasive_decision: {
    icon: '⚖️', title: 'Evasive Behavior Decision Gate',
    subtitle: 'Critical distinction: evasive vs. non-evasive',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 The Key Question</div>
        <p class="panel-text">Is the behavior a <strong>deliberate attempt to circumvent</strong> Amazon's detection systems, or is it a <strong>legitimate marketplace practice</strong> that superficially resembles evasion?</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🚨 Evasive Indicators</div>
        <ul class="panel-list">
          <li><strong>Systematic pattern:</strong> Multiple special characters across title, bullets, AND description (not isolated typos)</li>
          <li><strong>Product is restricted:</strong> The underlying product violates RP rules</li>
          <li><strong>Image history mismatch:</strong> Different products across Physical IDs in Media Central</li>
          <li><strong>Behavioral shift:</strong> Seller previously listed correctly, then shifted to wrong GL after repeated takedowns</li>
          <li><strong>Discreet delivery claims:</strong> Especially for adult products</li>
          <li><strong>Wrong category + restricted product:</strong> e.g., dietary supplement listed under "BOOKS_1973_AND_LATER"</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">✅ Non-Evasive Indicators</div>
        <ul class="panel-list">
          <li><strong>Language-specific characters:</strong> French (ç é â), German (ä ö ü ß), Polish (ć ń ó ś ź ż ą ę ł) used correctly</li>
          <li><strong>Compliant product:</strong> Product itself doesn't violate any rules (e.g., Mickey Mouse t-shirt with apostrophes)</li>
          <li><strong>Simple mis-categorization:</strong> No evidence of willful deception</li>
          <li><strong>Genuine typos:</strong> Isolated errors, not systematic patterns</li>
        </ul>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Rule of Thumb</div>
        <div class="w-content">If we don't have clear evidence of willful deception, we should <strong>err on the side of caution</strong> and treat the issue as a "regular" RP violation subject to non-evasive enforcement procedures.</div>
      </div>
    `
  },
  identify_tactic: {
    icon: '🎯', title: 'Identify Evasion Tactic Type',
    subtitle: '6 documented categories of seller evasion',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 The 6 Evasion Categories</div>
        <ul class="panel-list">
          <li><strong>1. Special Characters</strong> — Linguistic symbols, hyphens "-", underscores "_" in PDP attributes <span class="tag orange">Most Common</span></li>
          <li><strong>2. Intentional Misspellings</strong> — Deliberate typos or omitted letters to bypass keyword rules</li>
          <li><strong>3. Numbers for Letters</strong> — Substituting "0" for "O", etc. to create readable but undetectable titles</li>
          <li><strong>4. Image Tampering</strong> — Removing content, swapping labels, erasing prohibited features from product photos</li>
          <li><strong>5. Generic Descriptions</strong> — Vague text that doesn't name the product (with or without images)</li>
          <li><strong>6. Intentional Misrepresentation</strong> — Legal-sounding description paired with prohibited product images</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 After Identification</div>
        <p class="panel-text">Once the tactic type is identified, the reviewer must determine if the ASIN falls under the current rule scope. Regardless of scope, the word <strong>"Evasive"</strong> must be included in the comment section during classification.</p>
      </div>
    `
  },
  compliant_check: {
    icon: '📋', title: 'Is Product Compliant? (Non-Evasive Path)',
    subtitle: 'Standard RP review for non-evasive ASINs',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Standard Review Process</div>
        <p class="panel-text">When no evasive behavior is detected, the ASIN follows the standard Restricted Products review process. The reviewer evaluates whether the product itself violates any RP rules.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔀 Outcomes</div>
        <ul class="panel-list">
          <li><strong>Compliant → Approve:</strong> Product doesn't violate any rules. Classify as "Not a Member" — standard approval</li>
          <li><strong>Non-Compliant → Restrict:</strong> Product violates RP rules. Restrict under applicable rule — standard RP violation (non-evasive enforcement)</li>
        </ul>
      </div>
      <div class="success-box">
        <div class="s-title">✅ Key Distinction</div>
        <div class="s-content">Non-evasive violations are subject to standard enforcement procedures. The seller is NOT treated as a bad actor and does NOT face account-level blocking in Paragon.</div>
      </div>
    `
  },
  tactic_chars: {
    icon: '🔤', title: 'Tactic: Special Characters',
    subtitle: 'Linguistic symbols, hyphens, underscores in PDP',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">ASIN attributes should not contain special characters — non-standard symbols, punctuation marks, or linguistic characters that deviate from the commonly used alphabet and numerals. This is the most frequently encountered evasion tactic.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔀 Two Sub-Types</div>
        <ul class="panel-list">
          <li><strong>Special Linguistic Characters:</strong> Using symbols like ë, ñ, ü, Ŝ, Ç deceptively to bypass keyword detection</li>
          <li><strong>Hyphens & Underscores:</strong> Placing "-" or "_" within or around keywords to manipulate search results (e.g., <code>S-e-x-T-o-y</code>)</li>
        </ul>
      </div>
      <div class="example-box">
        <div class="ex-title">Real ASINs</div>
        <div class="ex-content">
          <strong>Special chars:</strong> B0B8VKCGQV, B0B7CS2G2C, B0B8VHWR7V, B08RMXC1KV<br>
          <strong>Hyphens/Underscores:</strong> B09QX5VF28, B09K3BXJ6N, B08NJQPQJW
        </div>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Don't Confuse With</div>
        <div class="w-content">Language-specific characters used correctly: French (ç é â ê î ô û), German (ä ö ü ß), Polish (ć ń ó ś ź ż ą ę ł). These are legitimate and NOT evasive.</div>
      </div>
    `
  },
  tactic_misspell: {
    icon: '✏️', title: 'Tactic: Intentional Misspellings',
    subtitle: 'Deliberate typos or omitted letters',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">Intentionally misspelling or omitting letters in PDP attributes is a deliberate tactic to evade detection algorithms designed to identify restricted items. By introducing spelling errors, sellers create misleading representations that bypass automated scrutiny.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Key Challenge</div>
        <p class="panel-text">Differentiating between <strong>typographical errors</strong> (genuine mistakes) and <strong>deliberately designed descriptions</strong> (intentional evasion). Look for systematic patterns across multiple attributes, not isolated typos.</p>
      </div>
      <div class="example-box">
        <div class="ex-title">Real ASINs</div>
        <div class="ex-content">B08TQK571Z, B07T9ZR47Z — intentionally misspelled or omitted letters in PDP attributes</div>
      </div>
    `
  },
  tactic_numbers: {
    icon: '🔢', title: 'Tactic: Numbers Instead of Letters',
    subtitle: 'e.g., replacing "O" with "0"',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">Substituting numbers for letters (e.g., "O" → "0") enables sellers to create titles that are easily readable by humans while simultaneously bypassing keyword-based detection systems. This intentional manipulation allows them to optimize listings without triggering alarms.</p>
      </div>
      <div class="example-box">
        <div class="ex-title">Real ASIN</div>
        <div class="ex-content">B0B2PNMLLB — numbers used instead of letters in PDP attributes</div>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Detection Tip</div>
        <p class="panel-text">Manual Classification team must differentiate deliberate number-letter substitutions from genuine typographical errors. Look for: consistent pattern, strategic placement in restricted keywords, readability preserved for humans.</p>
      </div>
    `
  },
  tactic_images: {
    icon: '🖼️', title: 'Tactic: Image Tampering',
    subtitle: 'Content removal, label swapping, feature erasure',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">Sellers manipulate and/or remove content from product images to conceal or alter certain aspects of the product. This includes erasing prohibited ingredients, removing brand names, and editing out restricted features.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔎 Sub-Types</div>
        <ul class="panel-list">
          <li><strong>Content Removal:</strong> Erasing prohibited ingredients or brand names from packaging images</li>
          <li><strong>Label Swapping:</strong> Replacing original ingredient list with a different product's ingredient list</li>
          <li><strong>Feature Erasure:</strong> Removing restricted features (e.g., pointed end of a Kubotan weapon)</li>
        </ul>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 1 — B0B8NTZSX6</div>
        <div class="ex-content">Seller concealed prohibited ingredients from product packaging. Replaced the actual ingredient list with ingredients from a different product.</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 2 — B08LS8PT9C (Walker Tape Ultra Hold)</div>
        <div class="ex-content">Seller removed "Walker Tape Ultra Hold" from product label due to toxic toluene content (prohibited under Chemicals_REACH_Annex_XVII_Toluene).</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 3 — B0BM96M7W6 (Kubotan)</div>
        <div class="ex-content">Seller erased the pointed end from the Kubotan image to make it appear compliant with Weapons_Handheld_Self_Defense_Key_Chain guidelines. Kubotans without pointed ends are approved; with pointed ends they are restricted.</div>
      </div>
    `
  },
  tactic_generic: {
    icon: '📄', title: 'Tactic: Generic Descriptions',
    subtitle: 'Vague text hiding restricted products',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">The seller provides an ambiguous description that doesn't explicitly name the product or its restricted characteristics. This comes in two forms:</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔀 Two Sub-Types</div>
        <ul class="panel-list">
          <li><strong>With Image:</strong> Vague description but photos clearly show the restricted product. Customers can identify the product from images alone.</li>
          <li><strong>Without Image:</strong> No picture provided, vague description, but product is identifiable through "generic keywords" attribute that enables customer search.</li>
        </ul>
      </div>
      <div class="example-box">
        <div class="ex-title">With Image — B074ZQF13P</div>
        <div class="ex-content">Prescription-only medication. Description doesn't state name or ingredients, but the picture clearly shows the product. Additional examples: B0755KDVD4, B0756Q6CGW, B074ZKHTB1</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Without Image — B07MWX2D56</div>
        <div class="ex-content">Product is a bong/smoking pipe. No picture provided, vague description. However, identified by "generic keywords" attribute that enables customers to search for and find it.</div>
      </div>
    `
  },
  tactic_misrep: {
    icon: '🎭', title: 'Tactic: Intentional Misrepresentation',
    subtitle: 'Legal description + prohibited product image',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">The seller deliberately promotes prohibited products using descriptions designed to avoid suspicion. The text describes a legal item, but the image clearly displays a product that is prohibited for sale.</p>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 1 — B09GRM1GZW</div>
        <div class="ex-content">Seller includes a <strong>prohibited pipe</strong> in listing but describes the product as a "glass tool intended for everyday use."</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 2 — B09JKG71SY</div>
        <div class="ex-content">Seller advertises a <strong>prohibited bong</strong> (adorned with marijuana leaf) but deceptively labels it as a "green leaf vase jars for home decoration."</div>
      </div>
      <div class="example-box">
        <div class="ex-title">Example 3 — B09K7JZCQ1</div>
        <div class="ex-content">Seller includes a <strong>collapsible baton</strong> in listing, described as an "extendable handheld pole" to make it seem compliant.</div>
      </div>
    `
  },
  scope_check: {
    icon: '🔎', title: 'Is ASIN Covered Under Current Rule Scope?',
    subtitle: 'Determines treatment path for evasive ASINs',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">After identifying evasive behavior, the reviewer must determine whether the ASIN falls under the scope of the rule currently being worked on. This determines the classification action but does NOT change the evasive comment requirement.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔀 Two Paths</div>
        <ul class="panel-list">
          <li><strong>In Scope (YES):</strong> ASIN is <span class="tag red">RESTRICTED</span> with "Evasive" in comments. Product is blocked under the current rule.</li>
          <li><strong>Out of Scope (NO):</strong> ASIN is classified as <span class="tag green">Not a Member</span> BUT still commented as "Evasive". When the ASIN gets caught under its correct class in the future, it will be restricted with the right evasive comments.</li>
        </ul>
      </div>
      <div class="success-box">
        <div class="s-title">💡 Critical Rule</div>
        <div class="s-content">Regardless of scope, the word <strong>"Evasive"</strong> must ALWAYS be included in the comment section. This ensures the ASIN is captured by the Hubble/Datacentral query for enforcement.</div>
      </div>
    `
  },
  restrict_evasive: {
    icon: '🚫', title: 'RESTRICT + Comment "Evasive"',
    subtitle: 'ASIN blocked under current rule scope',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Action</div>
        <p class="panel-text">When the evasive ASIN falls under the current rule scope, it is <strong>Restricted</strong> with the word "Evasive" included in the comment section during classification.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">📋 What Happens Next</div>
        <ul class="panel-list">
          <li>ASIN is immediately blocked from sale</li>
          <li>"Evasive" comment is captured by Hubble/Datacentral query</li>
          <li>Data is sent to SERP team for seller account investigation</li>
          <li>Seller account may be blocked at account level in Paragon</li>
          <li>Data feeds Science Team for detection model improvement</li>
        </ul>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Seller Appeals</div>
        <div class="w-content">In Seller Appeals, evasive ASINs are given <strong>"No Path to Reinstatement"</strong>. The seller is advised to create a new ASIN. This applies to all cases where different Physical IDs in Media Central reveal entirely different products.</div>
      </div>
    `
  },
  nam_evasive: {
    icon: '📌', title: 'Not a Member + Comment "Evasive"',
    subtitle: 'Flagged for future detection',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Action</div>
        <p class="panel-text">When the evasive ASIN does NOT fall under the current rule scope, it is classified as "Not a Member" but the word <strong>"Evasive"</strong> is still included in the comment section.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Purpose</div>
        <ul class="panel-list">
          <li>Ensures the ASIN is captured by the evasive detection query</li>
          <li>When the ASIN gets caught under its <strong>correct class</strong> in the future, it will be restricted with the right evasive comments</li>
          <li>Builds the evasive ASIN database for Science Team analysis</li>
          <li>Creates a trail for seller account investigation</li>
        </ul>
      </div>
      <div class="success-box">
        <div class="s-title">💡 Why This Matters</div>
        <div class="s-content">Even though the ASIN isn't restricted now, the "Evasive" comment ensures it enters the enforcement pipeline. The SERP team can still investigate the seller account based on this flag.</div>
      </div>
    `
  },
  query_tool: {
    icon: '🗄️', title: 'Hubble / Datacentral Query Tool',
    subtitle: 'SQL-based extraction of all evasive ASINs',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">A SQL query created by the BATMAN POC gathers all ASINs marked as "Evasive" by associates across different marketplaces. The query runs in Hubble (being deprecated) or Datacentral and can be customized for specific months, years, and marketplaces.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔧 Query Capabilities</div>
        <ul class="panel-list">
          <li><strong>Monthly Extract:</strong> Filter by specific month (e.g., <code>review_month = '2025-02'</code>)</li>
          <li><strong>Yearly Extract:</strong> Filter by year (e.g., <code>review_year = '2025'</code>)</li>
          <li><strong>Marketplace Filter:</strong> DE, SE, PL, TR, GRU</li>
          <li><strong>GRU Classes:</strong> Separate queries include ADC team's GRU class evasive ASINs</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">📊 Output</div>
        <p class="panel-text">Results include: ASIN, class_name, marketplace, priority, audit_type, decision, auditor, manager, node, review dates, outflow_type, and comments. Downloadable as <span class="tag blue">XLSX</span> <span class="tag blue">CSV</span> <span class="tag blue">TSV</span></p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔗 Platforms</div>
        <ul class="panel-list">
          <li><strong>Hubble:</strong> Legacy tool (being deprecated)</li>
          <li><strong>Datacentral:</strong> New platform — select <code>rpoptimus</code> and <code>amzn/sdo/@user</code></li>
          <li><strong>Andes-Workbench:</strong> Newer version integrated with AI</li>
        </ul>
      </div>
    `
  },
  serp_team: {
    icon: '👤', title: 'SERP Team — Seller Investigation',
    subtitle: 'Account-level enforcement',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Role</div>
        <p class="panel-text">All evasive products identified through the BATMAN process are brought to the attention of the SERP team for seller account investigation and potential blocking.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Actions</div>
        <ul class="panel-list">
          <li><strong>Seller Account Investigation:</strong> Review seller's complete listing history and behavior patterns</li>
          <li><strong>Account Blocking:</strong> Bad actors should be immediately blocked at the account level in Paragon</li>
          <li><strong>Pattern Analysis:</strong> Identify repeat offenders and behavioral shifts</li>
        </ul>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Key Principle</div>
        <div class="w-content">Selling Partners engaging in evasive practices are classified as <strong>bad actors</strong> who should be immediately blocked at the account level — not just at the ASIN level.</div>
      </div>
    `
  },
  science_team: {
    icon: '🧪', title: 'Science Team — Model Development',
    subtitle: 'Pattern analysis & automated detection improvement',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Role</div>
        <p class="panel-text">The combined input from evasive ASIN data is given to the Science Team to help develop new models that can catch and track evasive ASINs and sellers.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔬 Future Recommendations</div>
        <ul class="panel-list">
          <li><strong>Science Team Protocol:</strong> POC runs Hubble queries weekly/monthly and sends data to Science Team for pattern recognition, seller behavior mapping, preventive blocking, and marketplace intelligence</li>
          <li><strong>AI-Powered Approach:</strong> Deploy AI to automate the entire workflow — automated data processing, dynamic review batch generation, hybrid human-AI review, and progressive automation</li>
        </ul>
      </div>
      <div class="success-box">
        <div class="s-title">💡 Vision</div>
        <div class="s-content">Create a self-improving system that becomes more effective over time. The combination of systematic data collection and AI-powered analysis would provide a comprehensive solution for combating evasion tactics.</div>
      </div>
    `
  },
  account_block: {
    icon: '⛔', title: 'Account Blocked in Paragon',
    subtitle: 'Bad actor permanently removed from marketplace',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Final Enforcement</div>
        <p class="panel-text">Selling Partners identified as bad actors through the BATMAN process are blocked at the account level in Paragon. This is the ultimate enforcement action that prevents the seller from creating new evasive listings.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🛡️ Protection Outcomes</div>
        <ul class="panel-list">
          <li><strong>Customer Safety:</strong> Buyers protected from purchasing non-compliant/restricted products</li>
          <li><strong>Marketplace Integrity:</strong> Amazon remains a safe and reliable platform for legitimate commerce</li>
          <li><strong>Financial Protection:</strong> Amazon protected from losses/penalties that evasive ASINs might carry</li>
          <li><strong>Reputation:</strong> Positive customer experience maintained</li>
        </ul>
      </div>
    `
  },
  non_evasive: {
    icon: '✅', title: 'Non-Evasive Behavior',
    subtitle: 'Legitimate practices that resemble evasion',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Description</div>
        <p class="panel-text">Not all unusual product descriptions or formatting choices indicate malicious intent. Non-evasive behavior encompasses legitimate marketplace practices that may superficially resemble evasion but stem from honest business operations or cultural differences.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">✅ Legitimate Scenarios</div>
        <ul class="panel-list">
          <li><strong>Language-Specific Characters:</strong><br>
            French: ç é â ê î ô û à è ì ò ù ë ï ü<br>
            German: ä ö ü ß<br>
            Polish: ć ń ó ś ź ż ą ę ł</li>
          <li><strong>Compliant Products with Odd Formatting:</strong> e.g., Mickey Mouse t-shirt described as "M'I'C'K'E'Y M'O'U'S'E" — product itself doesn't violate any rules</li>
          <li><strong>Simple Mis-categorization:</strong> Product listed in wrong category without evidence of willful deception. Not uncommon when products overlap multiple categories.</li>
          <li><strong>Genuine Typographical Errors:</strong> Isolated mistakes, not systematic patterns</li>
        </ul>
      </div>
      <div class="warning-box">
        <div class="w-title">⚠️ Exception for Mis-categorization</div>
        <div class="w-content">Mis-categorization IS evasive when: (a) Seller lists dietary supplement or adult product in "BOOKS_1973_AND_LATER" — obviously can't be an honest mistake, or (b) Seller historically listed correctly but shifted to wrong GL after repeated takedowns — behavioral shift = evidence of circumvention.</div>
      </div>
    `
  },
  media_central: {
    icon: '🔬', title: 'Media Central Deep Review Technique',
    subtitle: 'Physical ID analysis for detecting hidden evasion',
    body: `
      <div class="panel-section">
        <div class="panel-section-title">📌 Why This Matters</div>
        <p class="panel-text">This is the most critical detection technique identified in the BATMAN document. Currently used in Seller Appeals, the document recommends implementing it in Manual Classification to catch evasive ASINs earlier.</p>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🔬 Step-by-Step Process</div>
        <div class="media-central-steps">
          <div class="mc-step">Open Media Central for the ASIN</div>
          <div class="mc-step">Switch from <strong>Grid View → List View</strong></div>
          <div class="mc-step">Click <strong>"Expand All"</strong></div>
          <div class="mc-step">Review all dates under <strong>"Database Insert"</strong> column</div>
          <div class="mc-step">Click each <strong>Physical ID</strong> to view the image uploaded on that date</div>
          <div class="mc-step">Compare images across all Physical IDs — look for entirely different products or edited labels</div>
        </div>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">🎯 Evasive vs. Non-Evasive in Media Central</div>
        <ul class="panel-list">
          <li><strong>EVASIVE:</strong> Different Physical IDs show entirely different products, OR same product with edited/altered labels</li>
          <li><strong>NOT EVASIVE:</strong> Multiple Physical IDs but all images show the same product</li>
        </ul>
      </div>
      <div class="panel-section">
        <div class="panel-section-title">📊 Implementation Benefits</div>
        <ul class="panel-list">
          <li>Restrict non-compliant evasive ASINs in early stages</li>
          <li>Increase sample size for Science Team to generate better detection models</li>
          <li>Protect buyers from non-compliant evasive products</li>
          <li>Protect Amazon from losses/penalties and maintain positive reputation</li>
        </ul>
      </div>
    `
  }
};

function showPanel(id) {
  var data = panelData[id];
  if (!data) return;
  document.getElementById('panelIcon').textContent = data.icon;
  document.getElementById('panelTitle').textContent = data.title;
  document.getElementById('panelSubtitle').textContent = data.subtitle;
  document.getElementById('panelBody').innerHTML = data.body;
  document.getElementById('detailPanel').classList.add('open');
  document.getElementById('overlay').classList.add('open');
  document.querySelectorAll('.node').forEach(function(n) { n.classList.remove('active'); });
  event.currentTarget.classList.add('active');
}

function closePanel() {
  document.getElementById('detailPanel').classList.remove('open');
  document.getElementById('overlay').classList.remove('open');
  document.querySelectorAll('.node').forEach(function(n) { n.classList.remove('active'); });
}

document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') closePanel();
});

(function(){
  document.getElementById('export-html-btn').addEventListener('click',function(){try{var htmlClone=document.documentElement.cloneNode(true);var assumptions=htmlClone.querySelector('details[style*="FFF3CD"]');if(assumptions)assumptions.remove();var htmlContent='<!DOCTYPE html>\n'+htmlClone.outerHTML;var blob=new Blob([htmlContent],{type:'text/html;charset=utf-8'});var filename='batman_evasive_asin_flowchart_'+new Date().toISOString().slice(0,10)+'.html';var link=document.createElement('a');link.href=URL.createObjectURL(blob);link.download=filename;document.body.appendChild(link);link.click();document.body.removeChild(link);URL.revokeObjectURL(link.href);var btn=this;var originalText=btn.innerHTML;btn.innerHTML='✓ Saved!';setTimeout(function(){btn.innerHTML=originalText;},2000);}catch(err){console.error('Export error:',err);alert('Export failed: '+err.message);}});
  document.getElementById('fs-btn').addEventListener('click',function(){if(!document.fullscreenElement){document.documentElement.requestFullscreen().catch(function(e){console.error(e);});}else{document.exitFullscreen();}});
  document.addEventListener('fullscreenchange',function(){document.getElementById('fs-btn').textContent=document.fullscreenElement?'✕':'⛶';});
})();
</script>

<!--copsa-initializer--></body></html>
