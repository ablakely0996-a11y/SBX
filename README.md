index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>SpiritBox Pro II</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0f1216;
    --panel:#171b21;
    --panel-2:#1d232b;
    --line:#2a3038;
    --accent:#5b8fc9;
    --accent-dim:#2e4763;
    --ok:#4f9d78;
    --ok-dim:#274a38;
    --danger:#c65b64;
    --text:#d6dae0;
    --text-dim:#7b8494;
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;background:var(--bg);color:var(--text);
    font-family:'IBM Plex Sans',sans-serif;overflow-x:hidden;}
  body{padding-bottom:24px;}
  .app{max-width:520px;margin:0 auto;padding:14px 14px 0;}

  /* header */
  header{display:flex;align-items:center;justify-content:space-between;padding:6px 2px 14px;
    border-bottom:1px solid var(--line);margin-bottom:14px;}
  .brand{display:flex;flex-direction:column;}
  .brand .name{font-size:17px;font-weight:600;letter-spacing:0.3px;color:var(--text);}
  .brand .sub{font-size:10.5px;letter-spacing:1.2px;color:var(--text-dim);text-transform:uppercase;margin-top:3px;}
  .mode-dot{display:inline-block;width:6px;height:6px;border-radius:50%;margin-left:6px;
    vertical-align:middle;background:#5b8fc9;transition:background .5s ease;}
  .app{transition:background .6s ease;}
  .app.mode-prank{--accent:#8a4b52;--accent-dim:#3f2226;--line:#2e2224;--panel:#161113;--panel-2:#1c1517;}
  .app.mode-prank::before{content:'';position:fixed;inset:0;pointer-events:none;z-index:-1;
    background:radial-gradient(ellipse at 50% 15%, rgba(80,20,26,0.10), transparent 65%);}
  .status-dot{width:8px;height:8px;border-radius:50%;background:#3a3f47;transition:all .3s;}
  .status-dot.live{background:var(--ok);}
  .status-dot.hit{background:var(--danger);}
  .status-wrap{display:flex;align-items:center;gap:8px;font-size:11px;color:var(--text-dim);
    letter-spacing:0.5px;text-transform:uppercase;}

  /* dial */
  .dial{background:var(--panel);border:1px solid var(--line);border-radius:10px;padding:18px 16px 14px;
    position:relative;}
  .freq-readout{font-family:'IBM Plex Mono',monospace;font-weight:600;font-size:44px;text-align:center;
    color:var(--text);letter-spacing:0.5px;line-height:1;}
  .freq-readout span{font-size:16px;font-weight:400;color:var(--text-dim);margin-left:6px;}
  .band-strip{position:relative;height:46px;margin-top:14px;border-top:1px solid var(--line);
    border-bottom:1px solid var(--line);}
  .band-ticks{position:absolute;inset:0;display:flex;justify-content:space-between;align-items:flex-end;
    padding:0 2px;}
  .band-ticks div{width:1px;height:8px;background:var(--line);}
  .band-ticks div.major{height:16px;background:#3a4048;}
  .needle{position:absolute;top:0;bottom:0;width:2px;background:var(--accent);left:0%;
    transition:left .05s linear;}
  .needle::after{content:'';position:absolute;top:-4px;left:-4px;width:10px;height:10px;border-radius:50%;
    background:var(--accent);}
  .band-labels{display:flex;justify-content:space-between;font-size:10px;color:var(--text-dim);
    margin-top:6px;font-family:'IBM Plex Mono',monospace;}

  /* canvases */
  .scopes{display:flex;gap:10px;margin-top:10px;}
  .scope-box{flex:1;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px;}
  .scope-box .label{font-size:9px;letter-spacing:1.2px;color:var(--text-dim);text-transform:uppercase;
    margin-bottom:4px;}
  canvas{width:100%;display:block;border-radius:4px;background:#0a0c0f;}

  /* controls */
  .controls{margin-top:12px;display:grid;grid-template-columns:1fr 1fr;gap:8px;}
  .controls .full{grid-column:1/3;}
  button{font-family:'IBM Plex Sans',sans-serif;font-weight:600;font-size:13px;letter-spacing:.2px;
    border:1px solid var(--line);background:var(--panel-2);color:var(--text);border-radius:8px;
    padding:13px 10px;cursor:pointer;transition:all .15s;}
  button:active{transform:scale(0.98);}
  button.primary{background:var(--accent-dim);border-color:var(--accent);color:#eaf2fb;}
  button.on{background:var(--danger);border-color:var(--danger);color:#fff;}
  button.idle-on{background:var(--ok-dim);border-color:var(--ok);color:#eafff2;}
  button:disabled{opacity:0.4;cursor:not-allowed;}

  .sliders{margin-top:10px;background:var(--panel);border:1px solid var(--line);border-radius:8px;
    padding:10px 12px;}
  .slider-row{display:flex;align-items:center;gap:10px;margin:6px 0;}
  .slider-row label{font-size:10px;color:var(--text-dim);width:78px;text-transform:uppercase;letter-spacing:0.8px;}
  input[type=range]{flex:1;accent-color:var(--accent);}
  .slider-row .val{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--accent);width:34px;text-align:right;}

  /* caption */
  .caption{margin-top:12px;min-height:38px;background:var(--panel);border:1px solid var(--line);
    border-radius:8px;padding:10px 12px;font-size:14px;color:var(--text);font-family:'IBM Plex Mono',monospace;}
  .caption.empty{color:var(--text-dim);}

  /* log */
  .log-head{display:flex;justify-content:space-between;align-items:center;margin:16px 2px 8px;}
  .log-head h2{font-size:11px;letter-spacing:1.2px;text-transform:uppercase;color:var(--text-dim);margin:0;font-weight:600;}
  .log-head .actions{display:flex;gap:8px;}
  .log-head button{padding:6px 10px;font-size:11px;border-radius:6px;}
  .log{background:var(--panel);border:1px solid var(--line);border-radius:8px;max-height:280px;
    overflow-y:auto;padding:4px 0;}
  .entry{display:flex;gap:10px;padding:8px 12px;border-bottom:1px solid var(--line);font-size:12px;}
  .entry:last-child{border-bottom:none;}
  .entry .t{font-family:'IBM Plex Mono',monospace;color:var(--text-dim);white-space:nowrap;}
  .entry .f{font-family:'IBM Plex Mono',monospace;color:var(--text-dim);white-space:nowrap;}
  .entry .m{color:var(--text);flex:1;}
  .entry.kind-anomaly .m{color:var(--danger);}
  .entry.kind-speech .m{color:var(--accent);}
  .entry.kind-flag .m{color:#c9a24d;}
  .entry.kind-system .m{color:var(--text-dim);}
  .empty-log{padding:20px;text-align:center;color:var(--text-dim);font-size:12px;}

  .footnote{margin-top:14px;font-size:10.5px;color:var(--text-dim);line-height:1.5;padding:0 4px;}
  .mode-note{font-size:10px;color:var(--text-dim);margin-top:6px;padding:0 2px;}
  .entry.kind-prank .m{color:#c9a24d;font-weight:600;}

  /* title + stats */
  .title-row{margin-top:10px;display:flex;align-items:center;gap:8px;}
  .title-row input{flex:1;background:var(--panel);border:1px solid var(--line);border-radius:8px;
    color:var(--text);font-family:'IBM Plex Sans',sans-serif;font-size:13px;padding:9px 10px;}
  .stats-strip{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:8px;}
  .stat{background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:8px 6px;text-align:center;}
  .stat .v{font-family:'IBM Plex Mono',monospace;font-weight:600;font-size:15px;color:var(--text);}
  .stat .l{font-size:8.5px;letter-spacing:0.8px;color:var(--text-dim);text-transform:uppercase;margin-top:2px;}

  .entry .thumb{width:64px;height:20px;border-radius:3px;border:1px solid var(--line);object-fit:cover;
    display:block;margin-top:4px;cursor:pointer;}

  /* past sessions */
  .sessions{background:var(--panel);border:1px solid var(--line);border-radius:8px;
    max-height:220px;overflow-y:auto;padding:4px 0;}
  .session-row{display:flex;align-items:center;gap:8px;padding:9px 12px;border-bottom:1px solid var(--line);}
  .session-row:last-child{border-bottom:none;}
  .session-row .info{flex:1;min-width:0;}
  .session-row .info .st{font-size:12.5px;color:var(--text);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
  .session-row .info .sm{font-size:10px;color:var(--text-dim);font-family:'IBM Plex Mono',monospace;margin-top:2px;}
  .session-row button{padding:6px 9px;font-size:10.5px;border-radius:6px;}
  .banner{background:var(--panel-2);border:1px solid var(--accent-dim);color:var(--accent);
    border-radius:8px;padding:8px 10px;font-size:11.5px;margin-top:10px;display:flex;justify-content:space-between;align-items:center;}

  /* mode rows: band / direction / pause-step-evp */
  .mode-row{display:flex;gap:8px;margin-top:8px;}
  .mode-row button{flex:1;padding:9px 4px;font-size:11.5px;}
  .mode-group{flex:1;display:flex;border:1px solid var(--line);border-radius:8px;overflow:hidden;}
  .mode-group .mode-btn{flex:1;border:none;border-right:1px solid var(--line);border-radius:0;
    background:var(--panel-2);color:var(--text-dim);font-size:11.5px;padding:9px 4px;}
  .mode-group .mode-btn:last-child{border-right:none;}
  .mode-group .mode-btn.active{background:var(--accent-dim);color:#eaf2fb;}
  #dirGroup .mode-btn.active{background:var(--accent-dim);color:#eaf2fb;}
  #btnEvp.on{background:var(--danger);border-color:var(--danger);color:#fff;}
  #btnPause.on{background:#5b6472;border-color:#5b6472;color:#fff;}

  .err-tag{font-family:'IBM Plex Mono',monospace;font-size:10.5px;font-weight:600;color:#0f1216;
    background:var(--danger);border-radius:4px;padding:1px 5px;margin-right:4px;letter-spacing:.3px;}

  details.err-ref{margin-top:14px;background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:2px 4px;}
  details.err-ref summary{padding:10px 8px;font-size:11px;letter-spacing:0.8px;text-transform:uppercase;color:var(--text-dim);
    cursor:pointer;list-style:none;font-weight:600;}
  details.err-ref summary::-webkit-details-marker{display:none;}
  details.err-ref summary::before{content:'▸ ';color:var(--accent);}
  details.err-ref[open] summary::before{content:'▾ ';}
  .err-row{padding:8px 10px;border-top:1px solid var(--line);}
  .err-code{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--danger);font-weight:600;}
  .err-title{font-size:12px;color:var(--text);margin-left:8px;}
  .err-detail{font-size:11px;color:var(--text-dim);margin-top:3px;line-height:1.4;}
</style>
</head>
<body>
<div class="app">

  <header>
    <div class="brand">
      <div class="name">SpiritBox Pro II</div>
      <div class="sub">Acoustic Anomaly Scanner<span class="mode-dot" id="modeDot"></span></div>
    </div>
    <div class="status-wrap">
      <span id="statusText">idle</span>
      <div class="status-dot" id="statusDot"></div>
    </div>
  </header>

  <div class="title-row">
    <input type="text" id="sessionTitle" value="Session — untitled" maxlength="60">
  </div>
  <div class="stats-strip">
    <div class="stat"><div class="v" id="statDuration">00:00</div><div class="l">Duration</div></div>
    <div class="stat"><div class="v" id="statSweeps">0</div><div class="l">Sweeps</div></div>
    <div class="stat"><div class="v" id="statPeak">—</div><div class="l">Peak dB</div></div>
    <div class="stat"><div class="v" id="statFlags">0</div><div class="l">Flags</div></div>
  </div>

  <div class="dial">
    <div class="freq-readout" id="freqReadout">87.5<span>MHz</span></div>
    <div class="band-strip">
      <div class="band-ticks" id="ticks"></div>
      <div class="needle" id="needle" style="left:0%"></div>
    </div>
    <div class="band-labels" id="bandLabels"><span>87.5</span><span>96.0</span><span>108.0</span></div>
  </div>

  <div class="scopes">
    <div class="scope-box">
      <div class="label">Waveform</div>
      <canvas id="waveCanvas" width="240" height="70"></canvas>
    </div>
    <div class="scope-box">
      <div class="label">Spectrum</div>
      <canvas id="specCanvas" width="240" height="70"></canvas>
    </div>
  </div>

  <div class="controls">
    <button id="btnPower" class="primary full">Power On</button>
    <button id="btnScan" disabled>Start Scan</button>
    <button id="btnIdle" disabled>Idle Scan: Off</button>
    <button id="btnRecord" disabled>Record Session</button>
    <button id="btnFlag" disabled>Flag Moment</button>
    <button id="btnSnapshot" disabled>Snapshot</button>
  </div>

  <div class="mode-row">
    <div class="mode-group" id="bandGroup">
      <button data-band="FM" class="mode-btn active" disabled>FM</button>
      <button data-band="AM" class="mode-btn" disabled>AM</button>
    </div>
    <div class="mode-group" id="dirGroup">
      <button data-dir="reverse" class="mode-btn" disabled>Reverse</button>
      <button data-dir="forward" class="mode-btn active" disabled>Forward</button>
      <button data-dir="random" class="mode-btn" disabled>Random</button>
    </div>
  </div>

  <div class="mode-row">
    <button id="btnPause" disabled>Pause</button>
    <button id="btnStepBack" disabled>◀ Station</button>
    <button id="btnStepFwd" disabled>Station ▶</button>
    <button id="btnEvp" disabled>EVP Mode</button>
  </div>

  <div class="sliders">
    <div class="slider-row">
      <label>Sweep speed</label>
      <input type="range" id="sweepSpeed" min="1" max="10" value="4">
      <span class="val" id="sweepSpeedVal">4</span>
    </div>
    <div class="slider-row">
      <label>Sensitivity</label>
      <input type="range" id="sensitivity" min="1" max="10" value="6">
      <span class="val" id="sensitivityVal">6</span>
    </div>
  </div>

  <div class="caption empty" id="caption">Live transcription will appear here…</div>

  <div class="log-head">
    <h2>Session Log</h2>
    <div class="actions">
      <button id="btnExportReport">Report</button>
      <button id="btnExport">Text</button>
      <button id="btnClear">Clear</button>
    </div>
  </div>
  <div class="log" id="log">
    <div class="empty-log">No entries yet. Power on to begin a session.</div>
  </div>

  <div class="banner" id="viewBanner" style="display:none;">
    <span id="viewBannerText">Viewing a past session (read-only)</span>
    <button id="btnBackToLive" style="padding:5px 9px;font-size:10.5px;">Back to live</button>
  </div>

  <div class="log-head">
    <h2>Past Sessions</h2>
  </div>
  <div class="sessions" id="sessions">
    <div class="empty-log">No saved sessions yet.</div>
  </div>

  <details class="err-ref">
    <summary>Error Code Reference (SBX-###)</summary>
    <div id="errorRefBody"></div>
  </details>

  <div class="footnote">
    Note: this scans a synthesized static sweep (mobile browsers can't tune real radio hardware) — the same auditory-ambiguity principle real spirit boxes use. Direction runs one-way and loops, like actual sweep hardware, with Forward/Reverse/Random modes, FM/AM band choice, station-by-station pause/step, and an EVP mode that silences the sweep for pure mic recording. Idle Scan keeps sweeping and listening unattended, auto-logging spikes and recognized speech with the frequency at that moment. Review every flagged entry critically; auto-detected "hits" are pattern matches, not verified phenomena.
  </div>

</div>

<script>
(function(){
  const $ = id => document.getElementById(id);
  const freqReadout = $('freqReadout'), needle = $('needle'), ticksEl = $('ticks');
  const statusDot = $('statusDot'), statusText = $('statusText');
  const btnPower = $('btnPower'), btnScan = $('btnScan'), btnIdle = $('btnIdle'),
        btnRecord = $('btnRecord'), btnFlag = $('btnFlag'), btnExport = $('btnExport'), btnClear = $('btnClear');
  const btnSnapshot = $('btnSnapshot'), btnExportReport = $('btnExportReport');
  const sessionTitleInput = $('sessionTitle');
  const statDuration = $('statDuration'), statSweeps = $('statSweeps'), statPeak = $('statPeak'), statFlags = $('statFlags');
  const sessionsEl = $('sessions'), viewBanner = $('viewBanner'), viewBannerText = $('viewBannerText'), btnBackToLive = $('btnBackToLive');
  const bandGroup = $('bandGroup'), dirGroup = $('dirGroup');
  const btnPause = $('btnPause'), btnStepBack = $('btnStepBack'), btnStepFwd = $('btnStepFwd'), btnEvp = $('btnEvp');
  const bandLabels = $('bandLabels');
  const sweepSpeedSlider = $('sweepSpeed'), sensitivitySlider = $('sensitivity');
  const sweepSpeedVal = $('sweepSpeedVal'), sensitivityVal = $('sensitivityVal');
  const captionEl = $('caption');
  const logEl = $('log');
  const waveCanvas = $('waveCanvas'), specCanvas = $('specCanvas');
  const waveCtx = waveCanvas.getContext('2d'), specCtx = specCanvas.getContext('2d');

  const FREQ_MIN = 87.5, FREQ_MAX = 108.0; // legacy default (FM), superseded by BANDS below
  const BANDS = {
    FM: {min:87.5, max:108.0, unit:'MHz', decimals:1, step:0.2, filterMin:300, filterMax:3500, burstFreqMult:1},
    AM: {min:530, max:1700, unit:'kHz', decimals:0, step:10, filterMin:150, filterMax:1800, burstFreqMult:1.6}
  };
  const STORAGE_KEY = 'spiritbox_sessions_v1';
  const MAX_SAVED_SESSIONS = 20;

  let currentLogEntries = [];
  let sessionStartTime = null, durationTimer = null;
  let sweepCount = 0, peakDB = null, flagCount = 0;
  let viewingPastId = null;
  let band = 'FM', sweepMode = 'forward', paused = false, evpMode = false;
  let resultMode = 'simple';
  let prankTimer = null;
  let speechActive = false, speechActiveTimeout = null;

  const MODE_NOTES = {
    simple: 'Detected events show short, plain alerts.',
    complex: 'Detected events show full sensor detail — dB, RMS, and threshold data.',
    prank: 'Detected events show scripted, clearly fictional ghost phrases for entertainment. Live voice transcription is unaffected and stays real.'
  };

  const PRANK_PHRASES = [
    "someone's here", 'not empty', "it's listening", 'closer now', 'can you hear it',
    'still moving', 'not alone in this room', 'something shifted', "it's aware", 'waiting',
    'just breathing', 'watching', 'near the door', 'under the static', 'still counting',
    'it knows you\'re here', 'quiet now', 'behind the wall', 'been here a while', 'so still',
    'almost close enough', 'not gone', 'listening back', 'in the corner', 'holding still'
  ];
  function randomPrankPhrase(){
    return '"' + PRANK_PHRASES[Math.floor(Math.random()*PRANK_PHRASES.length)] + '"';
  }
  function oneOf(arr){ return arr[Math.floor(Math.random()*arr.length)]; }
  function looksLikeQuestion(text){
    const s = text.trim().toLowerCase();
    if(s.endsWith('?')) return true;
    return /^(who|what|when|where|why|how|is|are|do|does|can|could|will|would|did)\b/.test(s);
  }
  function pickPrankResponse(text){
    const t = text.toLowerCase();
    if(/\b(who|your name|are you)\b/.test(t)) return oneOf(['hard to say','not important','just listening',"you wouldn't know me"]);
    if(/\b(here|there|room|around|close|near)\b/.test(t)) return oneOf(['closer now','not far','near the door','right here','under the static']);
    if(/\b(when|how long|time)\b/.test(t)) return oneOf(['a while now','not long','time moves strange here','soon']);
    if(/\b(why|how)\b/.test(t)) return oneOf(['hard to explain','you already know','it just is']);
    if(/\b(is|are|do|does|can|will|did)\b/.test(t)) return oneOf(['maybe','not always','sometimes','hard to tell']);
    return null;
  }

  function markSpeechActive(){
    speechActive = true;
    clearTimeout(speechActiveTimeout);
    speechActiveTimeout = setTimeout(()=>{ speechActive = false; }, 500);
  }

  function prankLoop(){
    if(!(scanning||idleScan) || resultMode!=='prank'){ prankTimer = null; return; }
    const delay = 25000 + Math.random()*45000;
    prankTimer = setTimeout(()=>{
      if((scanning||idleScan) && resultMode==='prank' && Math.random() < 0.65){
        log('prank', randomPrankPhrase());
        flashHit();
      }
      prankLoop();
    }, delay);
  }
  function stopPrankLoop(){
    if(prankTimer){ clearTimeout(prankTimer); prankTimer = null; }
  }

  const ERROR_CODES = {
    101:{title:'Insecure context', detail:'Page not loaded over https:// or localhost, so the browser blocks microphone access entirely. Opening the file directly (file://) always triggers this.'},
    102:{title:'Media API unavailable', detail:'navigator.mediaDevices.getUserMedia does not exist in this browser context.'},
    103:{title:'Mic permission denied', detail:'The browser or OS denied microphone access. Check Chrome\'s site permission (tap the lock icon) and Android Settings → Apps → Chrome → Permissions → Microphone.'},
    104:{title:'No microphone found', detail:'No audio input device was detected on this device.'},
    105:{title:'Microphone busy', detail:'Another app is currently using the microphone.'},
    106:{title:'Microphone error (other)', detail:'getUserMedia failed for a reason not covered by the codes above — the raw browser error is included.'},
    110:{title:'Audio engine failed to start', detail:'The Web Audio API failed to initialize (AudioContext could not be created), so no sweep audio or analysis is possible this session.'},
    201:{title:'Speech recognition unsupported', detail:'This browser does not implement the Web Speech API (SpeechRecognition). Live transcription is disabled; other features are unaffected.'},
    203:{title:'Speech recognition: audio capture failed', detail:'The recognizer could not read from the microphone, even though mic access was granted.'},
    204:{title:'Speech recognition: permission denied', detail:'Microphone access specifically for speech recognition was denied.'},
    205:{title:'Speech recognition: network error', detail:'Speech recognition sends audio to a network service for processing, and that request failed.'},
    206:{title:'Speech recognition error (other)', detail:'An unlisted recognizer error occurred — the raw browser error is included.'},
    301:{title:'Recorder failed to initialize', detail:'MediaRecorder could not be created from the microphone stream, so session audio can\'t be recorded (live listening/detection still works).'},
    302:{title:'Recording save failed', detail:'The finished recording could not be converted to a file and downloaded.'},
    401:{title:'Storage nearly full', detail:'Saved the session without image snapshots to fit within the browser\'s on-device storage limit.'},
    402:{title:'Storage save failed', detail:'The session could not be saved to on-device storage at all (storage full, disabled, or in a private/incognito tab).'},
    403:{title:'Saved session data unreadable', detail:'Previously saved session data on this device was corrupted or unreadable and was skipped.'}
  };

  function logErr(code, extra){
    const info = ERROR_CODES[code] || {title:'Unknown error', detail:''};
    const msg = '<span class="err-tag">SBX-'+code+'</span> '+info.title + (extra ? ' — '+extra : '');
    log('system', msg, false);
  }

  function renderErrorReference(){
    const el = document.getElementById('errorRefBody');
    if(!el) return;
    el.innerHTML = Object.keys(ERROR_CODES).sort((a,b)=>a-b).map(code=>{
      const info = ERROR_CODES[code];
      return `<div class="err-row"><span class="err-code">SBX-${code}</span><span class="err-title">${info.title}</span><div class="err-detail">${info.detail}</div></div>`;
    }).join('');
  }

  // build tick marks
  for(let i=0;i<=42;i++){
    const d=document.createElement('div');
    if(i%6===0) d.className='major';
    ticksEl.appendChild(d);
  }

  let audioCtx=null, noiseSource=null, bandpass=null, noiseGain=null, noiseAnalyser=null;
  let micStream=null, micSource=null, micAnalyser=null, mediaRecorder=null, recordedChunks=[];
  let recognition=null, recognitionActive=false;
  let scanning=false, idleScan=false, powered=false, recording=false;
  let currentFreq = BANDS[band].min;
  let sweepDir = 1;
  let rafId=null;
  let ampAvg=0, ampVariance=0, lastHitTime=0;
  const HIT_COOLDOWN_MS = 2500;

  function log(kind, msg, includeFreq=true, thumb=null){
    if(viewingPastId){ backToLive(false); } // any new live event kicks us out of read-only view
    const t = Date.now();
    const entryData = {t, freq: includeFreq ? currentFreq : null, kind, msg, thumb};
    currentLogEntries.unshift(entryData);
    renderLogEntry(entryData, true);
    if(kind==='flag'){ flagCount++; statFlags.textContent = flagCount; }
  }

  function renderLogEntry(e, prepend){
    const entry = document.createElement('div');
    entry.className = 'entry kind-'+e.kind;
    const t = new Date(e.t).toLocaleTimeString([], {hour12:false});
    entry.innerHTML = `<span class="t">${t}</span>` +
      (e.freq!=null ? `<span class="f">${e.freq.toFixed(1)}</span>` : '') +
      `<span class="m">${e.msg}${e.thumb ? `<br><img class="thumb" src="${e.thumb}">` : ''}</span>`;
    const empty = logEl.querySelector('.empty-log');
    if(empty) empty.remove();
    if(prepend) logEl.insertBefore(entry, logEl.firstChild); else logEl.appendChild(entry);
  }

  function renderFullLog(entries){
    logEl.innerHTML = '';
    if(entries.length===0){ logEl.innerHTML = '<div class="empty-log">No entries yet. Power on to begin a session.</div>'; return; }
    entries.forEach(e => renderLogEntry(e, true));
  }

  function formatDuration(sec){
    const m = Math.floor(sec/60).toString().padStart(2,'0');
    const s = Math.floor(sec%60).toString().padStart(2,'0');
    return m+':'+s;
  }

  function startDurationTimer(){
    sessionStartTime = Date.now();
    durationTimer = setInterval(()=>{
      statDuration.textContent = formatDuration((Date.now()-sessionStartTime)/1000);
    }, 1000);
  }
  function stopDurationTimer(){
    if(durationTimer) clearInterval(durationTimer);
  }

  function resetStats(){
    currentLogEntries = [];
    sweepCount = 0; peakDB = null; flagCount = 0;
    statSweeps.textContent = '0';
    statPeak.textContent = '—';
    statFlags.textContent = '0';
    statDuration.textContent = '00:00';
  }

  function setStatus(text, mode){
    statusText.textContent = text;
    statusDot.className = 'status-dot' + (mode ? ' '+mode : '');
  }

  function flashHit(){
    setStatus('hit detected','hit');
    setTimeout(()=>{ if(powered) setStatus(idleScan? 'idle scanning':(scanning?'scanning':'live'), scanning||idleScan?'live':''); }, 900);
  }

  function b(){ return BANDS[band]; }

  function updateFreqUI(){
    const cfg = b();
    freqReadout.innerHTML = currentFreq.toFixed(cfg.decimals) + '<span>' + cfg.unit + '</span>';
    const pct = (currentFreq - cfg.min) / (cfg.max - cfg.min) * 100;
    needle.style.left = pct + '%';
    if(bandpass){
      const mapped = cfg.filterMin + (pct/100) * (cfg.filterMax - cfg.filterMin);
      bandpass.frequency.setTargetAtTime(mapped, audioCtx.currentTime, 0.05);
    }
  }

  async function initAudio(){
    try{
      audioCtx = new (window.AudioContext||window.webkitAudioContext)();
    }catch(e){
      logErr(110, e.message);
      return;
    }

    // synthesized static noise chain
    const bufferSize = 2 * audioCtx.sampleRate;
    const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
    const data = buffer.getChannelData(0);
    for(let i=0;i<bufferSize;i++) data[i] = Math.random()*2-1;
    noiseSource = audioCtx.createBufferSource();
    noiseSource.buffer = buffer;
    noiseSource.loop = true;

    bandpass = audioCtx.createBiquadFilter();
    bandpass.type = 'bandpass';
    bandpass.Q.value = 1.1;

    noiseGain = audioCtx.createGain();
    noiseGain.gain.value = 0.0; // starts silent until scan begins

    noiseAnalyser = audioCtx.createAnalyser();
    noiseAnalyser.fftSize = 1024;

    noiseSource.connect(bandpass);
    bandpass.connect(noiseGain);
    noiseGain.connect(noiseAnalyser);
    noiseAnalyser.connect(audioCtx.destination);
    noiseSource.start();

    // random static "bursts" as if crossing stations
    burstLoop();

    // mic input for room audio (anomaly detection + speech + recording)
    if(!window.isSecureContext){
      logErr(101, 'current URL is "'+location.protocol+'//"');
    } else if(!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia){
      logErr(102);
    } else {
      try{
        micStream = await navigator.mediaDevices.getUserMedia({audio:true});
        micSource = audioCtx.createMediaStreamSource(micStream);
        micAnalyser = audioCtx.createAnalyser();
        micAnalyser.fftSize = 1024;
        micSource.connect(micAnalyser);

        try{
          mediaRecorder = new MediaRecorder(micStream);
          mediaRecorder.ondataavailable = e => { if(e.data.size>0) recordedChunks.push(e.data); };
          mediaRecorder.onstop = saveRecording;
        }catch(recErr){
          logErr(301, recErr.message);
        }
      }catch(err){
        if(err.name==='NotAllowedError') logErr(103);
        else if(err.name==='NotFoundError') logErr(104);
        else if(err.name==='NotReadableError') logErr(105);
        else logErr(106, err.name+': '+err.message);
      }
    }
  }

  function burstLoop(){
    if(!noiseGain) return;
    const cfg = b();
    const delay = (400 + Math.random()*1400) / cfg.burstFreqMult;
    setTimeout(()=>{
      if((scanning||idleScan) && !evpMode){
        const g = 0.05 + Math.random()*0.18;
        noiseGain.gain.setTargetAtTime(g, audioCtx.currentTime, 0.02);
        setTimeout(()=>{ if(noiseGain) noiseGain.gain.setTargetAtTime(0.04, audioCtx.currentTime, 0.05); }, 90+Math.random()*160);
      }
      burstLoop();
    }, delay);
  }

  function stepFrequency(dir){
    const cfg = b();
    currentFreq += dir * cfg.step;
    if(currentFreq > cfg.max) currentFreq = cfg.min;
    if(currentFreq < cfg.min) currentFreq = cfg.max;
    updateFreqUI();
  }

  function sweepStep(){
    if((scanning||idleScan) && !paused){
      const cfg = b();
      const speed = parseFloat(sweepSpeedSlider.value);
      const inc = (cfg.step * speed) / 4;

      if(sweepMode === 'random'){
        // real hardware "random station" mode hops rather than glides
        if(Math.random() < 0.12){
          currentFreq = cfg.min + Math.random() * (cfg.max - cfg.min);
          sweepCount++; statSweeps.textContent = sweepCount;
        }
      } else {
        const dir = sweepMode === 'reverse' ? -1 : 1;
        currentFreq += dir * inc;
        // one-way repeating sweep: hit the end, jump back to the start (no bounce)
        if(dir > 0 && currentFreq >= cfg.max){ currentFreq = cfg.min; sweepCount++; statSweeps.textContent = sweepCount; }
        if(dir < 0 && currentFreq <= cfg.min){ currentFreq = cfg.max; sweepCount++; statSweeps.textContent = sweepCount; }
      }
      updateFreqUI();
    }
  }
  let sweepInterval=null;

  function drawScopes(){
    rafId = requestAnimationFrame(drawScopes);
    const src = (micAnalyser) ? micAnalyser : noiseAnalyser;
    if(!src) return;

    // waveform
    const timeData = new Uint8Array(src.fftSize);
    src.getByteTimeDomainData(timeData);
    waveCtx.clearRect(0,0,waveCanvas.width,waveCanvas.height);
    const waveColors = {simple:'#5b8fc9', complex:'#5b9fab', prank:'#8a4b52'};
    const waveActiveColors = {simple:'#8fc1ee', complex:'#8fe0ea', prank:'#c97a83'};
    waveCtx.lineWidth = speechActive ? 3 : 2;
    waveCtx.strokeStyle = speechActive ? waveActiveColors[resultMode] : waveColors[resultMode];
    waveCtx.beginPath();
    const slice = waveCanvas.width / timeData.length;
    for(let i=0;i<timeData.length;i++){
      const v = timeData[i]/128.0;
      const y = v * waveCanvas.height/2;
      i===0 ? waveCtx.moveTo(0,y) : waveCtx.lineTo(i*slice,y);
    }
    waveCtx.stroke();
    if(speechActive){
      waveCtx.fillStyle = waveActiveColors[resultMode];
      waveCtx.font = '9px IBM Plex Mono';
      waveCtx.fillText('VOICE', 4, 11);
    }

    // spectrum
    const freqData = new Uint8Array(src.frequencyBinCount);
    src.getByteFrequencyData(freqData);
    specCtx.clearRect(0,0,specCanvas.width,specCanvas.height);
    const bars = 32;
    const step = Math.floor(freqData.length/bars);
    const barW = specCanvas.width/bars;
    for(let i=0;i<bars;i++){
      const v = freqData[i*step]/255;
      const h = v * specCanvas.height;
      const barColors = {simple:'#5b8fc9', complex:'#5b9fab', prank:'#8a4b52'};
      specCtx.fillStyle = v>0.75 ? '#c65b64' : barColors[resultMode];
      specCtx.fillRect(i*barW+1, specCanvas.height-h, barW-2, h);
    }

    // anomaly detection off mic amplitude
    if(micAnalyser && (idleScan||scanning)){
      let sum=0;
      for(let i=0;i<timeData.length;i++){ const d=(timeData[i]-128)/128; sum += d*d; }
      const rms = Math.sqrt(sum/timeData.length);
      const db = 20*Math.log10(rms || 0.0001);
      if(peakDB===null || db>peakDB){ peakDB = db; statPeak.textContent = db.toFixed(0); }
      ampAvg = ampAvg*0.95 + rms*0.05;
      const dev = Math.abs(rms-ampAvg);
      ampVariance = ampVariance*0.95 + dev*0.05;
      const sensitivity = parseInt(sensitivitySlider.value,10); // 1(loose)-10(strict)
      const threshold = ampAvg + (ampVariance * (11-sensitivity) * 3) + 0.02;
      const now = Date.now();
      if(rms > threshold && now-lastHitTime > HIT_COOLDOWN_MS){
        lastHitTime = now;
        if(resultMode==='complex'){
          log('anomaly', `Amplitude spike — ${db.toFixed(1)}dB, RMS ${rms.toFixed(3)}, threshold exceeded by ${(rms/threshold).toFixed(2)}x`);
        } else if(resultMode==='prank'){
          if(Math.random() < 0.5) log('prank', randomPrankPhrase());
        } else {
          log('anomaly', 'Possible response detected');
        }
        flashHit();
      }
    }
  }

  function setupRecognition(){
    const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
    if(!SR){
      logErr(201);
      return;
    }
    recognition = new SR();
    recognition.continuous = true;
    recognition.interimResults = true;
    recognition.lang = 'en-US';

    recognition.onresult = (e) => {
      let interim='', final='';
      for(let i=e.resultIndex;i<e.results.length;i++){
        const t = e.results[i][0].transcript;
        if(e.results[i].isFinal) final += t; else interim += t;
      }
      if(interim.trim()){
        captionEl.textContent = interim;
        captionEl.classList.remove('empty');
        markSpeechActive();
      }
      if(final.trim()){
        captionEl.textContent = final;
        captionEl.classList.remove('empty');
        markSpeechActive();
        if(resultMode==='complex'){
          const res = e.results[e.resultIndex];
          const conf = res && res[0] && res[0].confidence;
          log('speech', '"'+final.trim()+'"' + (conf ? ' — confidence '+(conf*100).toFixed(0)+'%' : ''));
        } else {
          log('speech', '"'+final.trim()+'"');
        }
        flashHit();
        if(resultMode==='prank' && looksLikeQuestion(final) && Math.random() < 0.55){
          const resp = pickPrankResponse(final) || PRANK_PHRASES[Math.floor(Math.random()*PRANK_PHRASES.length)];
          const respDelay = 1500 + Math.random()*3000;
          setTimeout(()=>{
            if(resultMode==='prank'){ log('prank', '"'+resp+'"'); flashHit(); }
          }, respDelay);
        }
      }
    };
    recognition.onerror = (e) => {
      if(e.error==='no-speech') return;
      if(e.error==='audio-capture') logErr(203);
      else if(e.error==='not-allowed') logErr(204);
      else if(e.error==='network') logErr(205);
      else logErr(206, e.error);
    };
    recognition.onend = () => {
      recognitionActive = false;
      if(scanning || idleScan){
        try{ recognition.start(); recognitionActive=true; }catch(_e){}
      }
    };
  }

  function startRecognition(){
    if(!recognition) return;
    if(!recognitionActive){
      try{ recognition.start(); recognitionActive = true; }catch(_e){}
    }
  }
  function stopRecognition(){
    if(recognition && recognitionActive){
      recognition.onend = null;
      recognition.stop();
      recognitionActive = false;
      setupRecognition(); // rebind onend for next time
    }
  }

  function saveRecording(){
    try{
      const blob = new Blob(recordedChunks, {type:'audio/webm'});
      recordedChunks = [];
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'spiritbox-session-'+Date.now()+'.webm';
      document.body.appendChild(a);
      a.click();
      a.remove();
      log('system', 'Recording saved and downloaded', false);
    }catch(e){
      logErr(302, e.message);
    }
  }

  // --- button handlers ---
  btnPower.addEventListener('click', async () => {
    if(!powered){
      btnPower.textContent = 'Starting…';
      btnPower.disabled = true;
      await initAudio();
      setupRecognition();
      powered = true;
      btnPower.textContent = 'Power Off';
      btnPower.disabled = false;
      btnPower.classList.remove('primary');
      [btnScan, btnIdle, btnRecord, btnFlag, btnSnapshot, btnPause, btnStepBack, btnStepFwd, btnEvp].forEach(el=>el.disabled=false);
      bandGroup.querySelectorAll('.mode-btn').forEach(el=>el.disabled=false);
      dirGroup.querySelectorAll('.mode-btn').forEach(el=>el.disabled=false);
      btnStepBack.disabled = true; btnStepFwd.disabled = true; // only active while paused
      resetStats();
      renderFullLog([]);
      startDurationTimer();
      if(!sessionTitleInput.value.trim() || sessionTitleInput.value==='Session — untitled'){
        sessionTitleInput.value = 'Session — ' + new Date().toLocaleString([], {dateStyle:'medium', timeStyle:'short'});
      }
      setStatus('powered','');
      log('system', 'Session started', false);
      drawScopes();
    } else {
      // power off everything
      scanning=false; idleScan=false;
      if(sweepInterval) clearInterval(sweepInterval);
      if(noiseGain) noiseGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.05);
      stopRecognition();
      stopPrankLoop();
      if(recording){ mediaRecorder.stop(); recording=false; btnRecord.textContent='Record Session'; btnRecord.classList.remove('on'); }
      if(rafId) cancelAnimationFrame(rafId);
      if(audioCtx) audioCtx.close();
      if(micStream) micStream.getTracks().forEach(t=>t.stop());
      stopDurationTimer();
      saveSessionToStorage();
      powered = false;
      btnPower.textContent = 'Power On';
      btnPower.classList.add('primary');
      [btnScan, btnIdle, btnRecord, btnFlag, btnSnapshot, btnPause, btnStepBack, btnStepFwd, btnEvp].forEach(el=>el.disabled=true);
      bandGroup.querySelectorAll('.mode-btn').forEach(el=>el.disabled=true);
      dirGroup.querySelectorAll('.mode-btn').forEach(el=>el.disabled=true);
      paused = false; btnPause.textContent = 'Pause'; btnPause.classList.remove('on');
      evpMode = false; btnEvp.textContent = 'EVP Mode'; btnEvp.classList.remove('on');
      btnScan.textContent='Start Scan'; btnScan.classList.remove('on');
      btnIdle.textContent='Idle Scan: Off'; btnIdle.classList.remove('idle-on');
      setStatus('idle','');
      log('system', 'Session ended', false);
    }
  });

  btnScan.addEventListener('click', () => {
    if(idleScan) return; // idle mode already covers scanning
    scanning = !scanning;
    if(scanning){
      audioCtx.resume();
      noiseGain.gain.setTargetAtTime(0.04, audioCtx.currentTime, 0.1);
      sweepInterval = setInterval(sweepStep, 40);
      startRecognition();
      btnScan.textContent = 'Stop Scan';
      btnScan.classList.add('on');
      setStatus('scanning','live');
      log('system','Manual scan started', false);
      if(resultMode==='prank') prankLoop();
    } else {
      clearInterval(sweepInterval);
      noiseGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.1);
      stopRecognition();
      stopPrankLoop();
      btnScan.textContent = 'Start Scan';
      btnScan.classList.remove('on');
      setStatus('powered','');
      log('system','Manual scan stopped', false);
    }
  });

  btnIdle.addEventListener('click', () => {
    idleScan = !idleScan;
    if(idleScan){
      if(scanning){ scanning=false; btnScan.textContent='Start Scan'; btnScan.classList.remove('on'); clearInterval(sweepInterval); }
      audioCtx.resume();
      noiseGain.gain.setTargetAtTime(0.04, audioCtx.currentTime, 0.1);
      sweepInterval = setInterval(sweepStep, 40);
      startRecognition();
      btnIdle.textContent = 'Idle Scan: On';
      btnIdle.classList.add('idle-on');
      btnScan.disabled = true;
      setStatus('idle scanning','live');
      log('system','Idle scan engaged — unattended sweep + auto-log active', false);
      if(resultMode==='prank') prankLoop();
    } else {
      clearInterval(sweepInterval);
      noiseGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.1);
      stopRecognition();
      stopPrankLoop();
      btnIdle.textContent = 'Idle Scan: Off';
      btnIdle.classList.remove('idle-on');
      btnScan.disabled = false;
      setStatus('powered','');
      log('system','Idle scan stopped', false);
    }
  });

  btnRecord.addEventListener('click', () => {
    if(!mediaRecorder) return;
    recording = !recording;
    if(recording){
      recordedChunks = [];
      mediaRecorder.start();
      btnRecord.textContent = 'Stop Recording';
      btnRecord.classList.add('on');
      log('system','Recording started', false);
    } else {
      mediaRecorder.stop();
      btnRecord.textContent = 'Record Session';
      btnRecord.classList.remove('on');
    }
  });

  btnFlag.addEventListener('click', () => {
    log('flag', 'Marked by investigator');
    flashHit();
  });

  btnSnapshot.addEventListener('click', () => {
    const combo = document.createElement('canvas');
    combo.width = waveCanvas.width + specCanvas.width + 8;
    combo.height = Math.max(waveCanvas.height, specCanvas.height);
    const ctx = combo.getContext('2d');
    ctx.fillStyle = '#0a0c0f'; ctx.fillRect(0,0,combo.width,combo.height);
    ctx.drawImage(waveCanvas, 0, 0);
    ctx.drawImage(specCanvas, waveCanvas.width+8, 0);
    const dataUrl = combo.toDataURL('image/png');
    log('flag', 'Waveform snapshot captured', true, dataUrl);
    flashHit();
  });

  // --- band, direction, pause/step, EVP mode ---
  function setBandLabels(){
    const cfg = b();
    bandLabels.innerHTML = `<span>${cfg.min}</span><span>${((cfg.min+cfg.max)/2).toFixed(cfg.decimals)}</span><span>${cfg.max}</span>`;
  }

  bandGroup.querySelectorAll('.mode-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      band = btn.dataset.band;
      bandGroup.querySelectorAll('.mode-btn').forEach(x=>x.classList.toggle('active', x===btn));
      currentFreq = b().min;
      setBandLabels();
      updateFreqUI();
      log('system', 'Switched to '+band+' band', false);
    });
  });

  dirGroup.querySelectorAll('.mode-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      sweepMode = btn.dataset.dir;
      dirGroup.querySelectorAll('.mode-btn').forEach(x=>x.classList.toggle('active', x===btn));
      log('system', 'Sweep mode: '+sweepMode, false);
    });
  });

  const resultModeGroup = null;
  let longPressTimer = null;
  const modeOrder = ['simple','complex','prank'];
  const brandEl = document.querySelector('.brand');
  const appEl = document.querySelector('.app');
  const modeDot = $('modeDot');
  const MODE_DOT_COLORS = {simple:'#5b8fc9', complex:'#5b9fab', prank:'#8a4b52'};
  brandEl.style.userSelect = 'none';
  brandEl.style.webkitUserSelect = 'none';
  function applyModeVisuals(){
    modeDot.style.background = MODE_DOT_COLORS[resultMode];
    appEl.classList.toggle('mode-prank', resultMode==='prank');
  }
  function cycleResultMode(){
    const idx = modeOrder.indexOf(resultMode);
    resultMode = modeOrder[(idx+1)%modeOrder.length];
    applyModeVisuals();
    if(resultMode==='prank' && (scanning||idleScan) && !prankTimer){ prankLoop(); }
    if(resultMode!=='prank'){ stopPrankLoop(); }
  }
  function startLongPress(){ longPressTimer = setTimeout(cycleResultMode, 700); }
  function cancelLongPress(){ clearTimeout(longPressTimer); }
  brandEl.addEventListener('touchstart', startLongPress, {passive:true});
  brandEl.addEventListener('touchend', cancelLongPress);
  brandEl.addEventListener('touchcancel', cancelLongPress);
  brandEl.addEventListener('mousedown', startLongPress);
  brandEl.addEventListener('mouseup', cancelLongPress);
  brandEl.addEventListener('mouseleave', cancelLongPress);

  let lastDotTap = 0;
  statusDot.addEventListener('click', ()=>{
    const now = Date.now();
    if(now - lastDotTap < 400){
      const prev = statusText.textContent;
      statusText.textContent = resultMode;
      setTimeout(()=>{ statusText.textContent = prev; }, 1200);
    }
    lastDotTap = now;
  });
  applyModeVisuals();

  btnPause.addEventListener('click', () => {
    paused = !paused;
    btnPause.textContent = paused ? 'Resume' : 'Pause';
    btnPause.classList.toggle('on', paused);
    btnStepBack.disabled = !paused || !powered;
    btnStepFwd.disabled = !paused || !powered;
    log('system', paused ? 'Sweep paused — holding station' : 'Sweep resumed', false);
  });

  btnStepBack.addEventListener('click', () => stepFrequency(-1));
  btnStepFwd.addEventListener('click', () => stepFrequency(1));

  btnEvp.addEventListener('click', () => {
    evpMode = !evpMode;
    btnEvp.textContent = evpMode ? 'EVP Mode: On' : 'EVP Mode';
    btnEvp.classList.toggle('on', evpMode);
    if(noiseGain) noiseGain.gain.setTargetAtTime(evpMode ? 0 : 0.04, audioCtx.currentTime, 0.1);
    log('system', evpMode ? 'EVP mode on — sweep silenced, mic still listening' : 'EVP mode off — sweep audio resumed', false);
  });

  // --- localStorage sessions ---
  function loadSessionsFromStorage(){
    try{
      return JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
    }catch(_e){
      logErr(403);
      return [];
    }
  }

  function saveSessionToStorage(){
    if(currentLogEntries.length===0) return;
    const sessions = loadSessionsFromStorage();
    const durationSec = sessionStartTime ? (Date.now()-sessionStartTime)/1000 : 0;
    const record = {
      id: 'sess_'+Date.now(),
      title: sessionTitleInput.value.trim() || 'Untitled session',
      endedAt: Date.now(),
      durationSec, sweeps: sweepCount, peakDB, flags: flagCount,
      entries: currentLogEntries.slice(0, 300) // cap entries to keep storage sane
    };
    sessions.unshift(record);
    while(sessions.length > MAX_SAVED_SESSIONS) sessions.pop();
    try{
      localStorage.setItem(STORAGE_KEY, JSON.stringify(sessions));
    }catch(_e){
      // storage full — drop thumbnails and retry once
      sessions.forEach(s => s.entries.forEach(e => delete e.thumb));
      try{
        localStorage.setItem(STORAGE_KEY, JSON.stringify(sessions));
        logErr(401);
      }catch(_e2){
        logErr(402);
      }
    }
    renderSessionsList();
  }

  function renderSessionsList(){
    const sessions = loadSessionsFromStorage();
    sessionsEl.innerHTML = '';
    if(sessions.length===0){
      sessionsEl.innerHTML = '<div class="empty-log">No saved sessions yet.</div>';
      return;
    }
    sessions.forEach(s => {
      const row = document.createElement('div');
      row.className = 'session-row';
      const date = new Date(s.endedAt).toLocaleString([], {dateStyle:'medium', timeStyle:'short'});
      row.innerHTML = `<div class="info">
          <div class="st">${s.title}</div>
          <div class="sm">${date} · ${formatDuration(s.durationSec)} · ${s.sweeps} sweeps · ${s.flags} flags</div>
        </div>
        <button data-act="load">Load</button>
        <button data-act="del">Del</button>`;
      row.querySelector('[data-act="load"]').addEventListener('click', ()=>loadSession(s.id));
      row.querySelector('[data-act="del"]').addEventListener('click', ()=>deleteSession(s.id));
      sessionsEl.appendChild(row);
    });
  }

  function loadSession(id){
    const sessions = loadSessionsFromStorage();
    const s = sessions.find(x=>x.id===id);
    if(!s) return;
    viewingPastId = id;
    viewBannerText.textContent = 'Viewing "'+s.title+'" (read-only)';
    viewBanner.style.display = 'flex';
    renderFullLog(s.entries.slice().reverse());
    statDuration.textContent = formatDuration(s.durationSec);
    statSweeps.textContent = s.sweeps;
    statPeak.textContent = s.peakDB!=null ? s.peakDB.toFixed(0) : '—';
    statFlags.textContent = s.flags;
  }

  function backToLive(rerenderStats){
    viewingPastId = null;
    viewBanner.style.display = 'none';
    renderFullLog(currentLogEntries.slice().reverse());
    if(rerenderStats!==false){
      statSweeps.textContent = sweepCount;
      statPeak.textContent = peakDB!=null ? peakDB.toFixed(0) : '—';
      statFlags.textContent = flagCount;
      if(sessionStartTime) statDuration.textContent = formatDuration((Date.now()-sessionStartTime)/1000);
    }
  }
  btnBackToLive.addEventListener('click', ()=>backToLive(true));

  function deleteSession(id){
    let sessions = loadSessionsFromStorage();
    sessions = sessions.filter(x=>x.id!==id);
    localStorage.setItem(STORAGE_KEY, JSON.stringify(sessions));
    if(viewingPastId===id) backToLive(true);
    renderSessionsList();
  }

  btnExportReport.addEventListener('click', () => {
    const entries = (viewingPastId ? (loadSessionsFromStorage().find(x=>x.id===viewingPastId)?.entries||[]) : currentLogEntries);
    if(entries.length===0) return;
    const title = sessionTitleInput.value.trim() || 'SpiritBox session';
    const rows = entries.slice().map(e => {
      const t = new Date(e.t).toLocaleTimeString([], {hour12:false});
      const f = e.freq!=null ? e.freq.toFixed(1)+' MHz' : '';
      const img = e.thumb ? `<br><img src="${e.thumb}" style="width:220px;border-radius:4px;margin-top:4px;">` : '';
      return `<div style="padding:10px 0;border-bottom:1px solid #2a3038;">
        <span style="font-family:monospace;color:#7b8494;">${t}</span>
        <span style="font-family:monospace;color:#7b8494;margin-left:8px;">${f}</span>
        <div style="color:#d6dae0;margin-top:2px;">${e.msg}${img}</div>
      </div>`;
    }).join('');
    const html = `<!DOCTYPE html><html><head><meta charset="UTF-8"><title>${title}</title>
      <style>body{background:#0f1216;color:#d6dae0;font-family:sans-serif;max-width:600px;margin:20px auto;padding:0 16px;}
      h1{color:#d6dae0;font-size:20px;} .stats{display:flex;gap:16px;margin:14px 0;font-size:13px;color:#7b8494;}</style>
      </head><body>
      <h1>${title}</h1>
      <div class="stats">
        <span>Duration: ${statDuration.textContent}</span>
        <span>Sweeps: ${statSweeps.textContent}</span>
        <span>Peak dB: ${statPeak.textContent}</span>
        <span>Flags: ${statFlags.textContent}</span>
      </div>
      <p style="font-size:11px;color:#7b8494;">Generated by SpiritBox Pro II. This report contains the session log and any captured snapshots — no raw audio is included.</p>
      ${rows}
      </body></html>`;
    const blob = new Blob([html], {type:'text/html'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'spiritbox-report-'+Date.now()+'.html';
    document.body.appendChild(a); a.click(); a.remove();
  });

  btnExport.addEventListener('click', () => {
    const entries = Array.from(logEl.querySelectorAll('.entry')).reverse().map(e=>e.textContent.trim());
    if(entries.length===0){ return; }
    const text = 'SpiritBox Pro II — Session Log\n'+new Date().toString()+'\n\n'+entries.join('\n');
    const blob = new Blob([text], {type:'text/plain'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = 'spiritbox-log-'+Date.now()+'.txt';
    document.body.appendChild(a); a.click(); a.remove();
  });

  btnClear.addEventListener('click', () => {
    if(viewingPastId) return; // don't clear while viewing a past session
    currentLogEntries = [];
    logEl.innerHTML = '<div class="empty-log">No entries yet. Power on to begin a session.</div>';
  });

  sweepSpeedSlider.addEventListener('input', () => sweepSpeedVal.textContent = sweepSpeedSlider.value);
  sensitivitySlider.addEventListener('input', () => sensitivityVal.textContent = sensitivitySlider.value);

  updateFreqUI();
  setBandLabels();
  renderSessionsList();
  renderErrorReference();
})();
</script>
</body>
</html>
