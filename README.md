import os, json, zipfile, textwrap, pathlib
root = pathlib.Path("/mnt/data/s3ika-jailbreak")
(root / "api").mkdir(parents=True, exist_ok=True)
files = {}

files["index.html"] = r'''<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
  <meta name="theme-color" content="#080a12">
  <meta name="description" content="S3IKA.JAILBREAK — mobile-first AI developer command center.">
  <title>S3IKA.JAILBREAK — Developer Command Center</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <div class="ambient ambient-a"></div><div class="ambient ambient-b"></div>
  <div id="authView" class="auth-shell">
    <div class="auth-top"><div class="brand-mark">S<span>3</span></div><div class="status"><i></i> SYSTEM ONLINE</div></div>
    <main class="auth-card">
      <div class="eyebrow">SECURE ACCESS GATE // 01</div>
      <h1>ENTER THE<br><span>COMMAND CENTER.</span></h1>
      <p class="muted">Authenticate to initialize your developer workspace.</p>
      <div class="auth-tabs"><button class="tab active" data-mode="login">LOGIN</button><button class="tab" data-mode="signup">CREATE ACCOUNT</button></div>
      <form id="authForm">
        <label>EMAIL ADDRESS<input id="email" type="email" autocomplete="email" placeholder="operator@domain.com" required></label>
        <label>PASSWORD<input id="password" type="password" autocomplete="current-password" minlength="8" placeholder="Minimum 8 characters" required></label>
        <button id="authSubmit" class="primary-btn" type="submit">AUTHENTICATE <span>↗</span></button>
      </form>
      <div id="authMessage" class="message" aria-live="polite"></div>
      <div class="auth-foot"><span>ENCRYPTED SESSION</span><span>BUILD 06.12.26</span></div>
    </main>
    <div class="auth-bottom">S3IKA CORE <span>•</span> MOBILE FIRST <span>•</span> PRIVATE WORKSPACE</div>
  </div>

  <div id="appView" class="app-shell hidden">
    <aside class="sidebar">
      <div class="side-brand"><div class="brand-mark small">S<span>3</span></div><div><b>S3IKA<span>.JAILBREAK</span></b><small>DEVELOPER OS / V.06</small></div></div>
      <div class="side-label">WORKSPACE</div>
      <button class="nav-item active" data-panel="studio"><span>⌘</span> AI STUDIO</button>
      <button class="nav-item" data-panel="snippets"><span>▤</span> SNIPPET VAULT</button>
      <button class="nav-item" data-panel="settings"><span>⚙</span> SYSTEM SETTINGS</button>
      <div class="side-spacer"></div>
      <div class="connection"><i></i><div><b id="providerStatus">AI PROVIDER</b><small id="providerName">Awaiting configuration</small></div></div>
      <button id="logoutBtn" class="logout">↗ LOG OUT</button>
      <div class="side-version">SESSION SECURE // 01.0.0</div>
    </aside>

    <main class="main-area">
      <header class="topbar">
        <button id="menuBtn" class="icon-btn mobile-only" aria-label="Open menu">☰</button>
        <div><div class="crumb">ROOT / <span id="crumbPanel">AI STUDIO</span></div><div class="page-title" id="pageTitle">AI COMMAND STUDIO</div></div>
        <div class="top-actions"><div class="live-pill"><i></i> LIVE</div><div class="avatar" id="avatar">OP</div></div>
      </header>

      <section id="studioPanel" class="panel">
        <div class="welcome-row"><div><div class="eyebrow">WELCOME BACK, OPERATOR</div><h2>What are we <span>building?</span></h2><p class="muted">Describe it. Generate it. Refine it. Ship it.</p></div><div class="orb-wrap"><div class="orb"><span>AI</span></div></div></div>
        <div class="studio-grid">
          <section class="work-card prompt-card">
            <div class="card-head"><div><span class="eyebrow">01 / INPUT</span><h3>Build request</h3></div><span class="tiny-tag">NATURAL LANGUAGE</span></div>
            <textarea id="promptInput" rows="5" placeholder="Build a responsive login page with a neon cyberpunk aesthetic..."></textarea>
            <div class="options-grid">
              <label>LANGUAGE / STACK<select id="language"><option>HTML / CSS / JavaScript</option><option>React</option><option>TypeScript</option><option>Python</option><option>Node.js</option><option>Roblox Luau</option><option>SQL</option><option>Other</option></select></label>
              <label>TASK MODE<select id="taskMode"><option>Generate code</option><option>Explain code</option><option>Debug code</option><option>Refactor code</option><option>Write tests</option><option>Review security</option></select></label>
              <label>OUTPUT SIZE<select id="outputSize"><option>Balanced</option><option>Detailed</option><option>Compact</option></select></label>
              <label>CREATIVITY<select id="creativity"><option value="0.3">Precise</option><option value="0.6" selected>Balanced</option><option value="0.9">Exploratory</option></select></label>
            </div>
            <label class="code-label">EXISTING CODE <span class="optional">OPTIONAL</span></label>
            <textarea id="sourceInput" class="source-input" rows="5" placeholder="Paste existing code here for debugging, refactoring, or review..."></textarea>
            <div class="prompt-bottom"><span id="charCount">0 / 8000</span><button id="generateBtn" class="primary-btn">GENERATE <span>✦</span></button></div>
          </section>

          <section class="work-card output-card">
            <div class="card-head"><div><span class="eyebrow">02 / OUTPUT</span><h3>Generation console</h3></div><div class="output-actions"><button id="copyBtn" class="mini-btn">COPY</button><button id="downloadBtn" class="mini-btn">DOWNLOAD</button></div></div>
            <div id="outputMeta" class="output-meta"><span class="pulse-dot"></span> READY FOR INPUT <span class="meta-right">AWAITING TASK</span></div>
            <pre class="code-output"><code id="outputCode">// Your generated code will appear here.
// Configure your AI provider to begin.</code></pre>
            <div id="outputMessage" class="output-message">S3IKA CORE IS STANDING BY.</div>
          </section>
        </div>
        <div class="bottom-grid">
          <section class="work-card quick-card"><div class="card-head"><div><span class="eyebrow">QUICK DEPLOY</span><h3>Start with a template</h3></div></div><div class="template-grid">
            <button class="template" data-template="Create a modern responsive landing page with hero section, feature cards, pricing, and footer. Use accessible HTML, CSS, and JavaScript."><b>▧</b><span>Landing page</span><small>HTML / CSS</small></button>
            <button class="template" data-template="Create a secure signup and login UI with form validation, responsive styling, and accessible error states."><b>⌑</b><span>Auth interface</span><small>FRONTEND</small></button>
            <button class="template" data-template="Create a reusable Roblox Luau module for a clean, server-authoritative player data system. Include comments and safe validation."><b>◈</b><span>Roblox system</span><small>LUAU</small></button>
            <button class="template" data-template="Review the following code for bugs, performance issues, and security concerns. Explain findings and provide a corrected version."><b>⌕</b><span>Code review</span><small>DEBUG / AUDIT</small></button>
          </div></section>
          <section class="work-card history-card"><div class="card-head"><div><span class="eyebrow">LOCAL SESSION</span><h3>Recent activity</h3></div><button id="clearHistory" class="text-btn">CLEAR</button></div><div id="historyList" class="history-list"><div class="empty-state">No generation history yet.</div></div></section>
        </div>
      </section>

      <section id="snippetsPanel" class="panel hidden">
        <div class="section-intro"><div class="eyebrow">PERSONAL LIBRARY / 02</div><h2>Snippet <span>vault.</span></h2><p class="muted">Save useful code locally on this device.</p></div>
        <div class="work-card"><div class="card-head"><div><span class="eyebrow">SAVE CURRENT OUTPUT</span><h3>Archive a snippet</h3></div></div><input id="snippetName" placeholder="Snippet name"><button id="saveSnippet" class="primary-btn compact-btn">SAVE TO VAULT ↗</button></div>
        <div id="snippetList" class="snippet-list"></div>
      </section>

      <section id="settingsPanel" class="panel hidden">
        <div class="section-intro"><div class="eyebrow">CONFIGURATION / 03</div><h2>System <span>settings.</span></h2><p class="muted">Manage your account and connection status.</p></div>
        <div class="settings-grid">
          <div class="work-card"><div class="eyebrow">AI CONNECTION</div><h3>Provider configuration</h3><p class="muted">The API key stays on the server. Configure it in your Vercel project environment variables.</p><div class="setting-row"><span>AI_PROVIDER</span><code>openai / openai-compatible</code></div><div class="setting-row"><span>AI_MODEL</span><code>Provider model ID</code></div><div class="setting-row"><span>AI_BASE_URL</span><code>Optional API base URL</code></div><div class="setting-row"><span>AI_API_KEY</span><code>Server-side secret only</code></div><div id="settingsProvider" class="message">Checking backend…</div></div>
          <div class="work-card"><div class="eyebrow">ACCOUNT</div><h3>Current operator</h3><p id="accountEmail" class="account-email"></p><button id="settingsLogout" class="danger-btn">END SESSION</button><div class="security-note">Never commit secrets, service-role keys, or private API tokens to GitHub.</div></div>
        </div>
      </section>
      <footer class="app-footer"><span>S3IKA.JAILBREAK // BUILT FOR THE CURIOUS</span><span>ALL SYSTEMS NOMINAL</span></footer>
    </main>
  </div>
  <div id="toast" class="toast"></div>
  <script type="module" src="app.js"></script>
</body>
</html>'''

files["styles.css"] = r''' :root{--bg:#080a12;--panel:#101521;--panel2:#0c111c;--line:#202b3b;--text:#e8edf7;--muted:#8290a6;--cyan:#68f0df;--purple:#a58aff;--pink:#ff6fbd;--mono:"DM Mono",monospace;--sans:"Space Grotesk",sans-serif}*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:var(--sans);min-height:100vh;overflow-x:hidden}button,input,textarea,select{font:inherit}button{cursor:pointer}.hidden{display:none!important}.ambient{position:fixed;width:420px;height:420px;border-radius:50%;filter:blur(110px);opacity:.12;pointer-events:none;z-index:-1}.ambient-a{background:#5c42ff;top:-180px;left:-140px}.ambient-b{background:#00d9c1;right:-190px;bottom:-180px}.auth-shell{min-height:100vh;display:flex;flex-direction:column;align-items:center;padding:30px 20px 22px}.auth-top{width:min(100%,1040px);display:flex;justify-content:space-between;align-items:center}.brand-mark{height:42px;width:42px;border:1px solid #426b78;color:var(--cyan);display:grid;place-items:center;font-weight:700;font-size:20px;box-shadow:0 0 25px #68f0df22;transform:rotate(-5deg)}.brand-mark span{color:var(--purple)}.status,.eyebrow,.auth-foot,.auth-bottom,.side-label,.side-version,.crumb,.tiny-tag,.output-meta,.code-label,.optional,.mini-btn,.text-btn,.logout,.app-footer,.setting-row{font-family:var(--mono);letter-spacing:.08em;font-size:10px}.status{color:#a5b5c8}.status i,.connection i,.live-pill i,.pulse-dot{display:inline-block;width:7px;height:7px;border-radius:50%;background:var(--cyan);box-shadow:0 0 12px var(--cyan);margin-right:8px}.auth-card{width:min(100%,480px);margin:auto;padding:clamp(24px,6vw,46px);border:1px solid #293649;background:linear-gradient(145deg,#121a29ed,#0c111bed);box-shadow:0 25px 100px #0008;position:relative;animation:rise .7s ease both}.auth-card:before{content:"";position:absolute;left:-1px;top:36px;height:70px;width:2px;background:var(--cyan);box-shadow:0 0 20px var(--cyan)}.eyebrow{color:var(--cyan)}h1{font-size:clamp(32px,8vw,48px);line-height:1.03;letter-spacing:-.055em;margin:18px 0 12px}h1 span,h2 span{color:var(--cyan)}.muted{color:var(--muted);font-size:13px;line-height:1.6}.auth-tabs{display:flex;gap:22px;border-bottom:1px solid var(--line);margin:32px 0 24px}.tab{background:none;border:0;color:#718096;padding:0 0 12px;font-family:var(--mono);font-size:10px;letter-spacing:.1em}.tab.active{color:var(--cyan);border-bottom:2px solid var(--cyan)}label{display:block;color:#aab7c9;font-family:var(--mono);font-size:10px;letter-spacing:.08em;margin-bottom:17px}input,textarea,select{width:100%;background:#080d17;border:1px solid #273449;color:var(--text);padding:13px 14px;margin-top:8px;outline:none;border-radius:2px;font-family:var(--sans);font-size:13px}input:focus,textarea:focus,select:focus{border-color:#68f0df99;box-shadow:0 0 0 3px #68f0df0c}input::placeholder,textarea::placeholder{color:#536176}.primary-btn{background:var(--cyan);color:#071013;border:0;padding:14px 18px;font-family:var(--mono);font-size:11px;font-weight:500;letter-spacing:.08em;display:flex;align-items:center;justify-content:space-between;gap:22px;transition:.2s}.primary-btn:hover{background:#a0fff4;box-shadow:0 0 24px #68f0df33;transform:translateY(-1px)}#authSubmit{width:100%;margin-top:8px}.message{font-size:12px;color:var(--muted);min-height:20px;margin-top:12px;line-height:1.5}.message.error{color:#ff829b}.message.success{color:var(--cyan)}.auth-foot{display:flex;justify-content:space-between;color:#65748a;border-top:1px solid var(--line);padding-top:18px;margin-top:28px}.auth-bottom{color:#59677b;margin-top:25px}.auth-bottom span{color:var(--cyan);padding:0 8px}.app-shell{min-height:100vh;display:grid;grid-template-columns:245px 1fr}.sidebar{background:#090d16;border-right:1px solid var(--line);padding:24px 17px;display:flex;flex-direction:column;min-height:100vh;position:sticky;top:0;height:100vh}.side-brand{display:flex;gap:12px;align-items:center;margin:0 0 48px 4px}.brand-mark.small{width:34px;height:34px;font-size:16px}.side-brand b{font-size:12px;letter-spacing:.06em}.side-brand b span{color:var(--cyan)}.side-brand small{display:block;color:#66768b;font:9px var(--mono);margin-top:5px}.side-label{color:#59677a;margin:0 0 12px 10px}.nav-item{border:1px solid transparent;background:transparent;color:#94a2b7;text-align:left;padding:13px 12px;font:10px var(--mono);letter-spacing:.08em;margin:3px 0}.nav-item span{color:var(--cyan);font-size:16px;margin-right:12px}.nav-item.active,.nav-item:hover{background:#111b29;border-color:#26394a;color:#eaf7f8}.side-spacer{flex:1}.connection{border:1px solid var(--line);padding:13px 10px;display:flex;align-items:center;margin-bottom:15px}.connection i{flex:none}.connection b{font:9px var(--mono);display:block}.connection small{color:var(--muted);font-size:10px;display:block;margin-top:4px}.logout{background:none;border:0;color:#8b9bb0;text-align:left;padding:12px}.side-version{color:#536176;margin:18px 5px 0;font-size:9px}.main-area{min-width:0;padding:0 34px;display:flex;flex-direction:column}.topbar{height:88px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between}.crumb{color:#66758a;font-size:9px}.crumb span{color:var(--cyan)}.page-title{font-weight:700;font-size:15px;letter-spacing:.04em;margin-top:5px}.top-actions{display:flex;align-items:center;gap:17px}.live-pill{font:9px var(--mono);color:#a7b6c8}.live-pill i{width:6px;height:6px}.avatar{width:34px;height:34px;border:1px solid #4c6673;display:grid;place-items:center;color:var(--cyan);font:11px var(--mono)}.panel{padding:30px 0;max-width:1500px;width:100%;margin:0 auto;animation:fade .35s ease}.welcome-row{display:flex;align-items:center;justify-content:space-between;margin-bottom:25px}.welcome-row h2,.section-intro h2{font-size:clamp(27px,4vw,39px);letter-spacing:-.05em;margin:9px 0 3px}.welcome-row p{margin:4px 0}.orb-wrap{width:120px;height:105px;display:grid;place-items:center}.orb{width:76px;height:76px;border:1px solid #5ce6d866;border-radius:50%;display:grid;place-items:center;position:relative;box-shadow:0 0 35px #68f0df22,inset 0 0 25px #68f0df13;animation:float 4s ease-in-out infinite}.orb:before,.orb:after{content:"";position:absolute;border:1px solid #a58aff88;border-radius:50%;inset:-9px;transform:rotateX(65deg) rotate(25deg)}.orb:after{inset:-17px;transform:rotateX(65deg) rotate(-35deg);border-color:#68f0df66}.orb span{font:12px var(--mono);color:var(--cyan)}.studio-grid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:16px}.work-card{background:linear-gradient(145deg,#111927,#0d131e);border:1px solid var(--line);padding:20px;min-width:0}.card-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;margin-bottom:17px}.card-head h3,.work-card h3{font-size:16px;margin:6px 0 0}.tiny-tag{color:#72839a;font-size:8px;border:1px solid #29384b;padding:6px}.prompt-card textarea{resize:vertical;min-height:116px;line-height:1.6}.options-grid{display:grid;grid-template-columns:1fr 1fr;gap:0 12px;margin-top:14px}.options-grid label{font-size:9px}.options-grid select{font-size:11px;padding:10px 8px}.code-label{display:block;color:#aab7c9;margin:3px 0 0}.optional{color:#68778d;margin-left:7px}.source-input{min-height:90px;font:11px var(--mono);resize:vertical}.prompt-bottom{display:flex;align-items:center;justify-content:space-between;margin-top:14px}.prompt-bottom>span{color:#65748a;font:9px var(--mono)}.output-card{display:flex;flex-direction:column;min-height:100%}.output-actions{display:flex;gap:6px}.mini-btn,.text-btn{background:#121e2b;border:1px solid #2b3a4d;color:#9aabc0;padding:8px 9px;font-size:8px}.mini-btn:hover,.text-btn:hover{border-color:var(--cyan);color:var(--cyan)}.output-meta{background:#080e18;padding:10px;color:#9bb0c2;font-size:9px}.meta-right{float:right;color:#64738a}.pulse-dot{width:6px;height:6px;margin-right:8px}.code-output{margin:12px 0 0;background:#080c14;border:1px solid #1c2939;padding:15px;flex:1;min-height:320px;max-height:520px;overflow:auto;white-space:pre-wrap;overflow-wrap:anywhere;color:#b5d7d4;font:11px/1.7 var(--mono)}.output-message{color:#61748a;font:9px var(--mono);padding-top:12px}.bottom-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:16px;margin-top:16px}.template-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:9px}.template{background:#0b111b;border:1px solid #243247;color:var(--text);padding:13px 10px;text-align:left;display:flex;flex-direction:column;gap:7px;transition:.2s}.template:hover{border-color:var(--cyan);transform:translateY(-2px)}.template b{color:var(--cyan);font-size:19px}.template span{font-size:11px}.template small{font:8px var(--mono);color:#73839a}.history-list{display:flex;flex-direction:column;gap:8px}.history-item{background:#0a111b;border:1px solid #202e40;padding:10px;font-size:11px;display:flex;justify-content:space-between;gap:10px}.history-item span{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.history-item button{background:none;border:0;color:var(--cyan);font:9px var(--mono)}.empty-state{color:#68788d;font-size:11px;padding:12px 0}.section-intro{margin:10px 0 25px}.section-intro p{margin:6px 0}.compact-btn{display:inline-flex;margin-top:8px}.snippet-list{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:12px;margin-top:15px}.snippet{background:#101824;border:1px solid var(--line);padding:15px}.snippet h4{margin:0 0 8px}.snippet pre{font:10px/1.5 var(--mono);color:#a6c9c6;max-height:110px;overflow:hidden;white-space:pre-wrap}.snippet button{background:none;border:0;color:var(--pink);font:9px var(--mono)}.settings-grid{display:grid;grid-template-columns:1.2fr .8fr;gap:15px}.settings-grid .work-card p{max-width:600px}.setting-row{display:flex;justify-content:space-between;gap:12px;border-top:1px solid var(--line);padding:13px 0;color:#8392a8}.setting-row code{color:var(--cyan);font:10px var(--mono);text-align:right}.account-email{color:var(--cyan);overflow-wrap:anywhere}.danger-btn{background:#25121b;color:#ff8ba5;border:1px solid #5d263b;padding:11px 14px;font:10px var(--mono)}.security-note{font-size:11px;color:#8593a7;line-height:1.6;border-top:1px solid var(--line);padding-top:15px;margin-top:22px}.app-footer{border-top:1px solid var(--line);padding:17px 0;color:#536176;display:flex;justify-content:space-between;margin-top:auto;font-size:8px}.toast{position:fixed;bottom:22px;left:50%;transform:translate(-50%,20px);opacity:0;pointer-events:none;background:#d8fff8;color:#071013;padding:12px 18px;font:11px var(--mono);z-index:20;transition:.25s;max-width:90vw;text-align:center}.toast.show{opacity:1;transform:translate(-50%,0)}.mobile-only{display:none}.icon-btn{background:none;color:var(--cyan);border:1px solid var(--line);padding:8px}.sidebar.open{transform:translateX(0)}@keyframes rise{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}}@keyframes fade{from{opacity:0}to{opacity:1}}@keyframes float{50%{transform:translateY(-7px)}}@media(max-width:1050px){.app-shell{grid-template-columns:210px 1fr}.main-area{padding:0 22px}.studio-grid{grid-template-columns:1fr}.output-card{min-height:450px}.bottom-grid{grid-template-columns:1fr}.template-grid{grid-template-columns:repeat(4,1fr)}}@media(max-width:700px){.app-shell{display:block}.sidebar{position:fixed;z-index:15;width:260px;left:0;top:0;transform:translateX(-105%);transition:.25s;box-shadow:20px 0 60px #0009}.main-area{padding:0 14px}.topbar{height:72px}.mobile-only{display:block}.topbar>div:nth-child(2){margin-right:auto;margin-left:12px}.page-title{font-size:12px}.live-pill{display:none}.panel{padding:23px 0}.welcome-row h2{font-size:29px}.orb-wrap{width:80px}.orb{width:56px;height:56px}.work-card{padding:15px}.options-grid{gap:0 8px}.options-grid select{font-size:10px}.template-grid{grid-template-columns:1fr 1fr}.settings-grid{grid-template-columns:1fr}.app-footer{font-size:7px;gap:12px}.output-card{min-height:410px}.code-output{min-height:270px}.auth-shell{padding:22px 16px}.auth-card{margin:auto 0}.auth-bottom{font-size:8px;text-align:center}.auth-foot{font-size:8px}}@media(prefers-reduced-motion:reduce){*,*:before,*:after{animation-duration:.01ms!important;transition-duration:.01ms!important;scroll-behavior:auto!important}}'''

files["app.js"] = r'''import { createClient } from "https://esm.sh/@supabase/supabase-js@2";

const $ = (id) => document.getElementById(id);
const authView = $("authView"), appView = $("appView");
let supabase = null, authMode = "login", currentUser = null, latestCode = "";
const localKey = "s3ika_local_v1";

function toast(message){const el=$("toast");el.textContent=message;el.classList.add("show");setTimeout(()=>el.classList.remove("show"),2400)}
function config(){return window.S3IKA_CONFIG || {}}
function getStore(){try{return JSON.parse(localStorage.getItem(localKey)||'{"history":[],"snippets":[]}')}catch{return {history:[],snippets:[]}}}
function saveStore(data){localStorage.setItem(localKey,JSON.stringify(data))}
function initSupabase(){const c=config();if(c.supabaseUrl&&c.supabaseAnonKey&&!c.supabaseUrl.includes("YOUR_")){supabase=createClient(c.supabaseUrl,c.supabaseAnonKey);return true}return false}
function showAuth(){authView.classList.remove("hidden");appView.classList.add("hidden")}
function showApp(user){currentUser=user;authView.classList.add("hidden");appView.classList.remove("hidden");$("avatar").textContent=(user.email||"OP").slice(0,2).toUpperCase();$("accountEmail").textContent=user.email||"Authenticated operator";$("providerName").textContent="Checking connection…";checkHealth();renderHistory();renderSnippets()}
function authMessage(msg,type=""){const el=$("authMessage");el.textContent=msg;el.className="message "+type}
function setAuthMode(mode){authMode=mode;document.querySelectorAll(".tab").forEach(t=>t.classList.toggle("active",t.dataset.mode===mode));$("authSubmit").innerHTML=mode==="login"?'AUTHENTICATE <span>↗</span>':'CREATE ACCOUNT <span>↗</span>';authMessage("");$("password").autocomplete=mode==="login"?"current-password":"new-password"}
document.querySelectorAll(".tab").forEach(t=>t.addEventListener("click",()=>setAuthMode(t.dataset.mode)));
$("authForm").addEventListener("submit",async e=>{e.preventDefault();const email=$("email").value.trim(),password=$("password").value;const btn=$("authSubmit");btn.disabled=true;btn.textContent="VERIFYING…";try{if(!supabase)throw new Error("Authentication is not configured yet. Add your Supabase URL and anon key in config.js.");const result=authMode==="login"?await supabase.auth.signInWithPassword({email,password}):await supabase.auth.signUp({email,password});if(result.error)throw result.error;if(authMode==="signup"&&!result.data.session){authMessage("Account created. Check your email to confirm, then log in.","success")}else{showApp(result.data.user);toast("ACCESS GRANTED")}}catch(err){authMessage(err.message||"Authentication failed.","error")}finally{btn.disabled=false;setAuthMode(authMode)}});
async function logout(){if(supabase)await supabase.auth.signOut();currentUser=null;showAuth();toast("SESSION TERMINATED")}
$("logoutBtn").addEventListener("click",logout);$("settingsLogout").addEventListener("click",logout);
function switchPanel(name){["studio","snippets","settings"].forEach(p=>$(p+"Panel").classList.toggle("hidden",p!==name));document.querySelectorAll(".nav-item").forEach(n=>n.classList.toggle("active",n.dataset.panel===name));const labels={studio:"AI STUDIO",snippets:"SNIPPET VAULT",settings:"SYSTEM SETTINGS"};$("crumbPanel").textContent=labels[name];$("pageTitle").textContent={studio:"AI COMMAND STUDIO",snippets:"SNIPPET VAULT",settings:"SYSTEM SETTINGS"}[name];document.querySelector(".sidebar").classList.remove("open")}
document.querySelectorAll(".nav-item").forEach(n=>n.addEventListener("click",()=>switchPanel(n.dataset.panel)));
$("menuBtn").addEventListener("click",()=>document.querySelector(".sidebar").classList.toggle("open"));
$("promptInput").addEventListener("input",()=>{$("charCount").textContent=$("promptInput").value.length+" / 8000"});
document.querySelectorAll(".template").forEach(b=>b.addEventListener("click",()=>{$("promptInput").value=b.dataset.template;$("charCount").textContent=$("promptInput").value.length+" / 8000";$("promptInput").focus()}));
function setOutput(text,meta="GENERATION COMPLETE"){latestCode=text;$("outputCode").textContent=text;$("outputMeta").innerHTML='<span class="pulse-dot"></span> '+meta+' <span class="meta-right">S3IKA CORE</span>';$("outputMessage").textContent="OUTPUT READY // REVIEW BEFORE DEPLOYMENT"}
$("generateBtn").addEventListener("click",async()=>{const prompt=$("promptInput").value.trim();if(!prompt){toast("Enter a build request first.");return}if(prompt.length>8000){toast("Prompt is too long.");return}const payload={prompt,language:$("language").value,mode:$("taskMode").value,outputSize:$("outputSize").value,creativity:Number($("creativity").value),source:$("sourceInput").value};const btn=$("generateBtn");btn.disabled=true;btn.textContent="GENERATING…";$("outputMeta").textContent="CONNECTING TO AI PROVIDER…";$("outputCode").textContent="// Processing your request…";$("outputMessage").textContent="PLEASE WAIT";try{const headers={"Content-Type":"application/json"};if(supabase){const {data}=await supabase.auth.getSession();if(data.session?.access_token)headers.Authorization="Bearer "+data.session.access_token}const res=await fetch("/api/generate",{method:"POST",headers,body:JSON.stringify(payload)});const data=await res.json().catch(()=>({error:"Invalid server response"}));if(!res.ok)throw new Error(data.error||"Generation failed");setOutput(data.code||data.text||"No code returned.");addHistory(prompt,data.code||data.text||"");toast("GENERATION COMPLETE")}catch(err){setOutput("// ERROR\n"+err.message,"CONNECTION ERROR");$("outputMessage").textContent="CHECK VERCEL FUNCTION AND AI ENVIRONMENT VARIABLES";toast(err.message)}finally{btn.disabled=false;btn.innerHTML='GENERATE <span>✦</span>'}});
$("copyBtn").addEventListener("click",async()=>{if(!latestCode){toast("Nothing to copy.");return}try{await navigator.clipboard.writeText(latestCode);toast("COPIED TO CLIPBOARD")}catch{toast("Clipboard unavailable in this browser.")}});
$("downloadBtn").addEventListener("click",()=>{if(!latestCode){toast("Nothing to download.");return}const blob=new Blob([latestCode],{type:"text/plain"}),url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download="s3ika-generated-code.txt";a.click();URL.revokeObjectURL(url);toast("FILE EXPORTED")});
function addHistory(prompt,code){const s=getStore();s.history.unshift({prompt,code,time:new Date().toLocaleString()});s.history=s.history.slice(0,8);saveStore(s);renderHistory()}
function renderHistory(){const list=$("historyList"),items=getStore().history;list.innerHTML="";if(!items.length){list.innerHTML='<div class="empty-state">No generation history yet.</div>';return}items.forEach((it,i)=>{const row=document.createElement("div");row.className="history-item";const span=document.createElement("span");span.textContent=it.prompt;const b=document.createElement("button");b.textContent="LOAD";b.onclick=()=>{setOutput(it.code);$("promptInput").value=it.prompt;switchPanel("studio")};row.append(span,b);list.append(row)})}
$("clearHistory").addEventListener("click",()=>{const s=getStore();s.history=[];saveStore(s);renderHistory();toast("HISTORY CLEARED")});
$("saveSnippet").addEventListener("click",()=>{if(!latestCode){toast("Generate code first.");return}const name=$("snippetName").value.trim()||"Untitled snippet",s=getStore();s.snippets.unshift({name,code:latestCode});saveStore(s);$("snippetName").value="";renderSnippets();toast("SNIPPET SAVED")});
function renderSnippets(){const list=$("snippetList");if(!list)return;list.innerHTML="";const items=getStore().snippets;if(!items.length){list.innerHTML='<div class="empty-state">Your vault is empty. Save generated code from the AI Studio.</div>';return}items.forEach((it,i)=>{const card=document.createElement("article");card.className="snippet";const h=document.createElement("h4");h.textContent=it.name;const pre=document.createElement("pre");pre.textContent=it.code;const load=document.createElement("button");load.textContent="LOAD INTO CONSOLE";load.onclick=()=>{setOutput(it.code);switchPanel("studio")};const del=document.createElement("button");del.textContent="DELETE";del.style.marginLeft="12px";del.onclick=()=>{const s=getStore();s.snippets.splice(i,1);saveStore(s);renderSnippets()};card.append(h,pre,load,del);list.append(card)})}
async function checkHealth(){try{const r=await fetch("/api/health");const d=await r.json();$("providerName").textContent=d.configured?d.model:"Not configured";$("providerStatus").textContent=d.configured?"AI CONNECTED":"AI NOT CONFIGURED";$("settingsProvider").textContent=d.configured?"Backend is configured for "+d.model+".":"Backend is reachable, but AI_API_KEY / AI_MODEL is not configured."; }catch{$("providerName").textContent="Backend unavailable";$("settingsProvider").textContent="Could not reach /api/health. Deploy on Vercel or run the included server."}}
if(initSupabase()){supabase.auth.getSession().then(({data})=>data.session?showApp(data.session.user):showAuth());supabase.auth.onAuthStateChange((_event,session)=>{if(session&&!currentUser)showApp(session.user);else if(!session&&currentUser){currentUser=null;showAuth()}})}else{showAuth();authMessage("Setup required: configure Supabase in config.js before signing in.","error")}
'''

files["config.js"] = r'''// Public Supabase project settings only. This file is safe to commit.
// NEVER place an AI provider key or Supabase service-role key here.
window.S3IKA_CONFIG = {
  supabaseUrl: "YOUR_SUPABASE_PROJECT_URL",
  supabaseAnonKey: "YOUR_SUPABASE_ANON_PUBLIC_KEY"
};
'''
files["api/health.js"] = r'''export default function handler(_req, res) {
  const configured = Boolean(process.env.AI_API_KEY && process.env.AI_MODEL);
  res.setHeader("Cache-Control", "no-store");
  return res.status(200).json({
    configured,
    model: process.env.AI_MODEL || "Not configured",
    provider: process.env.AI_PROVIDER || "openai-compatible"
  });
}
'''
files["api/generate.js"] = r'''const MAX_PROMPT = 8000;
const MAX_SOURCE = 20000;

export default async function handler(req, res) {
  res.setHeader("Cache-Control", "no-store");
  if (req.method !== "POST") return res.status(405).json({ error: "Method not allowed." });
  const { prompt, language = "HTML / CSS / JavaScript", mode = "Generate code", outputSize = "Balanced", creativity = 0.6, source = "" } = req.body || {};
  if (typeof prompt !== "string" || !prompt.trim()) return res.status(400).json({ error: "A build request is required." });
  if (prompt.length > MAX_PROMPT || typeof source !== "string" || source.length > MAX_SOURCE) return res.status(413).json({ error: "Input is too large." });
  const apiKey = process.env.AI_API_KEY;
  const model = process.env.AI_MODEL;
  const base = (process.env.AI_BASE_URL || "https://api.openai.com/v1").replace(/\/+$/, "");
  if (!apiKey || !model) return res.status(503).json({ error: "AI backend is not configured. Add AI_API_KEY and AI_MODEL in Vercel environment variables." });

  const system = `You are S3IKA.JAILBREAK, a careful senior software engineering assistant. Help with ${language}. Task mode: ${mode}. Output preference: ${outputSize}. Produce accurate, maintainable code. Explain assumptions briefly when needed. For security reviews, prioritize defensive guidance and never provide credential theft, account compromise, malware, stealth, or unauthorized access instructions. Do not claim code was tested unless it was. If returning code, use fenced code blocks only when explanation is also useful; otherwise return code directly.`;
  const user = `REQUEST:\n${prompt}\n\nEXISTING CODE (may be empty):\n${source || "(none supplied)"}`;
  try {
    const response = await fetch(`${base}/chat/completions`, {
      method: "POST",
      headers: { "Authorization": `Bearer ${apiKey}`, "Content-Type": "application/json" },
      body: JSON.stringify({
        model,
        temperature: Math.max(0, Math.min(1, Number(creativity) || 0.6)),
        messages: [{ role: "system", content: system }, { role: "user", content: user }]
      })
    });
    const data = await response.json().catch(() => ({}));
    if (!response.ok) {
      const detail = data?.error?.message || `AI provider returned HTTP ${response.status}.`;
      return res.status(502).json({ error: detail });
    }
    const code = data?.choices?.[0]?.message?.content;
    if (!code) return res.status(502).json({ error: "The AI provider returned an empty response." });
    return res.status(200).json({ code, model });
  } catch (_error) {
    return res.status(502).json({ error: "Could not connect to the AI provider. Check AI_BASE_URL and provider availability." });
  }
}
'''
files["vercel.json"] = r'''{
  "functions": {
    "api/*.js": {
      "maxDuration": 60
    }
  }
}
'''
files["package.json"] = r'''{
  "name": "s3ika-jailbreak",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "description": "S3IKA.JAILBREAK mobile-first AI developer command center",
  "scripts": {
    "dev": "vercel dev"
  },
  "dependencies": {},
  "devDependencies": {
    "vercel": "^39.2.0"
  }
}
'''
files[".env.example"] = r'''# Set these in Vercel Project Settings > Environment Variables.
# Never commit a real API key.
AI_PROVIDER=openai-compatible
AI_BASE_URL=https://api.openai.com/v1
AI_MODEL=YOUR_MODEL_ID
AI_API_KEY=YOUR_SECRET_API_KEY
'''
files[".gitignore"] = r'''node_modules/
.vercel/
.env
.env.*
!.env.example
.DS_Store
'''
files["README.md"] = r'''# S3IKA.JAILBREAK

A mobile-first, GitHub-ready AI developer command center with a Supabase login/signup gate and a server-side OpenAI-compatible AI endpoint.

## Features

- Responsive cyber-terminal interface with motion effects and mobile navigation
- Supabase email/password authentication
- AI code generation, explanation, debugging, refactoring, test-writing, and defensive code review
- Selectable language/stack, task mode, output size, and creativity
- Copy and download generated output
- Local generation history and snippet vault
- Server-side AI key handling through Vercel Functions
- OpenAI-compatible provider support

## Deploy from your phone

1. Create a GitHub repository and upload all project files, keeping the `api` folder.
2. Create a Supabase project.
3. In Supabase Authentication settings, enable Email provider. Configure your site's URL and allowed redirect URLs to your deployed Vercel domain.
4. Open `config.js` in GitHub and replace `YOUR_SUPABASE_PROJECT_URL` and `YOUR_SUPABASE_ANON_PUBLIC_KEY` with your Supabase Project URL and anon/public key. These are public browser credentials; do not use the service-role key.
5. Import the GitHub repository into Vercel. Framework preset: **Other**. Build command: leave empty. Output directory: `.`.
6. In Vercel → Project → Settings → Environment Variables, add:
   - `AI_API_KEY` = your provider API key
   - `AI_MODEL` = model identifier supported by your provider
   - `AI_BASE_URL` = API base URL (optional; defaults to `https://api.openai.com/v1`)
   - `AI_PROVIDER` = label only (optional)
7. Redeploy after setting environment variables.
8. Open the Vercel URL. Signup/login is the first screen.

## AI provider examples

**OpenAI**
```env
AI_BASE_URL=https://api.openai.com/v1
AI_MODEL=gpt-4.1-mini
AI_API_KEY=your_key
```

**OpenRouter**
```env
AI_BASE_URL=https://openrouter.ai/api/v1
AI_MODEL=provider/model-id
AI_API_KEY=your_key
```

**Groq**
```env
AI_BASE_URL=https://api.groq.com/openai/v1
AI_MODEL=your-supported-model-id
AI_API_KEY=your_key
```

**Local Ollama**
The endpoint must be reachable by the deployed server. A localhost Ollama URL on your phone/computer will not be reachable from Vercel. For a hosted deployment, use a provider with a reachable HTTPS API or deploy your own secured model endpoint.

## Run locally (optional)

Requires Node.js and Vercel CLI:
```bash
npm install
npx vercel dev
```
Then open the local URL printed by Vercel.

## Security notes

- Never put AI API keys in `app.js`, `config.js`, HTML, or any public GitHub file.
- Never use a Supabase service-role key in the browser.
- The AI endpoint is intended for personal/small-project use. Before public launch, add authenticated-user verification in the serverless function, rate limiting, usage quotas, and abuse monitoring. The current browser client sends the Supabase access token but the endpoint does not yet validate it server-side.
- Supabase auth protects the UI route, but the API endpoint should not be treated as private until server-side token verification and rate limiting are added.
- Local history/snippets are stored in the current browser's localStorage, not synced between devices.
- Review generated code before running or deploying it.

## Project structure

```text
.
├── index.html
├── styles.css
├── app.js
├── config.js
├── api/
│   ├── generate.js
│   └── health.js
├── vercel.json
├── package.json
├── .env.example
└── README.md
```
'''
files[".nojekyll"] = ""

for name, content in files.items():
    p = root / name
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content, encoding="utf-8")

zip_path = pathlib.Path("/mnt/data/S3IKA_JAILBREAK_GITHUB_V1.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))
print(f"Created {zip_path} ({zip_path.stat().st_size:,} bytes) with {len(files)} files.")
