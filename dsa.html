<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cab Allocation System</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #0d0f0e;
      --surface: #161918;
      --surface2: #1e2220;
      --border: #2a2f2d;
      --border2: #374039;
      --accent: #b5f0a5;
      --accent-dim: #4a7a3e;
      --accent-glow: rgba(181, 240, 165, 0.12);
      --text: #e8ede8;
      --text-muted: #7a8a7a;
      --text-dim: #4a5a4a;
      --red: #ff6b6b;
      --amber: #f0c060;
      --blue: #7ab8f5;
      --font-display: 'Syne', sans-serif;
      --font-mono: 'DM Mono', monospace;
      --radius: 10px;
      --radius-sm: 6px;
    }

    body {
      font-family: var(--font-mono);
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      padding: 2rem 1rem;
    }

    /* subtle grid bg */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(var(--border) 1px, transparent 1px),
        linear-gradient(90deg, var(--border) 1px, transparent 1px);
      background-size: 40px 40px;
      opacity: 0.3;
      pointer-events: none;
      z-index: 0;
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
      position: relative;
      z-index: 1;
    }

    /* Header */
    .header {
      margin-bottom: 2.5rem;
      animation: fadeUp 0.5s ease both;
    }
    .header-top {
      display: flex;
      align-items: center;
      gap: 14px;
      margin-bottom: 6px;
    }
    .cab-icon {
      width: 40px;
      height: 40px;
      background: var(--accent);
      border-radius: var(--radius-sm);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
    }
    .header h1 {
      font-family: var(--font-display);
      font-size: 28px;
      font-weight: 800;
      color: var(--text);
      letter-spacing: -0.5px;
    }
    .header p {
      font-size: 13px;
      color: var(--text-muted);
      margin-left: 54px;
    }
    .status-dot {
      display: inline-block;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--accent);
      margin-right: 6px;
      animation: pulse 2s infinite;
    }

    /* Metrics row */
    .metrics {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
      margin-bottom: 2rem;
      animation: fadeUp 0.5s 0.1s ease both;
    }
    .metric-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 1rem 1.25rem;
    }
    .metric-label {
      font-size: 11px;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 6px;
    }
    .metric-val {
      font-family: var(--font-display);
      font-size: 32px;
      font-weight: 700;
      color: var(--accent);
      line-height: 1;
    }
    .metric-val.amber { color: var(--amber); }
    .metric-val.blue { color: var(--blue); }
    .metric-val.red { color: var(--red); }

    /* Main layout */
    .main-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-bottom: 16px;
    }

    .panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      animation: fadeUp 0.5s 0.2s ease both;
    }
    .panel-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      background: var(--surface2);
    }
    .panel-title {
      font-family: var(--font-display);
      font-size: 13px;
      font-weight: 600;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.1em;
    }
    .count-badge {
      font-size: 11px;
      font-weight: 500;
      background: var(--accent-glow);
      color: var(--accent);
      border: 1px solid var(--accent-dim);
      border-radius: 20px;
      padding: 2px 8px;
    }
    .panel-body { padding: 14px; }

    /* Add form */
    .add-form {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      margin-bottom: 16px;
      animation: fadeUp 0.5s 0.15s ease both;
    }
    .form-row {
      display: flex;
      gap: 10px;
      align-items: flex-end;
    }
    .form-group { flex: 1; }
    .form-group label {
      display: block;
      font-size: 11px;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.07em;
      margin-bottom: 6px;
    }
    input[type="text"], select {
      width: 100%;
      background: var(--surface2);
      border: 1px solid var(--border2);
      border-radius: var(--radius-sm);
      color: var(--text);
      font-family: var(--font-mono);
      font-size: 14px;
      padding: 9px 12px;
      outline: none;
      transition: border-color 0.2s;
    }
    input[type="text"]:focus, select:focus {
      border-color: var(--accent-dim);
      box-shadow: 0 0 0 3px var(--accent-glow);
    }
    input::placeholder { color: var(--text-dim); }

    select option { background: var(--surface2); color: var(--text); }

    .btn {
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 500;
      padding: 9px 18px;
      border-radius: var(--radius-sm);
      border: none;
      cursor: pointer;
      transition: all 0.15s;
      white-space: nowrap;
    }
    .btn-primary {
      background: var(--accent);
      color: #0d1a0d;
    }
    .btn-primary:hover { background: #c8f5b8; transform: translateY(-1px); }
    .btn-primary:active { transform: translateY(0); }
    .btn-dispatch {
      background: var(--amber);
      color: #1a1200;
      width: 100%;
      padding: 11px;
      margin-top: 12px;
      font-size: 14px;
    }
    .btn-dispatch:hover { background: #f5d080; transform: translateY(-1px); }
    .btn-dispatch:disabled { background: var(--surface2); color: var(--text-dim); cursor: not-allowed; transform: none; }
    .btn-clear {
      background: transparent;
      color: var(--red);
      border: 1px solid var(--red);
      font-size: 12px;
      padding: 6px 12px;
    }
    .btn-clear:hover { background: rgba(255,107,107,0.1); }

    /* Queue list */
    .queue-items { display: flex; flex-direction: column; gap: 6px; min-height: 60px; }

    .queue-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      background: var(--surface2);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      transition: all 0.3s;
      animation: slideIn 0.3s ease both;
    }
    .queue-item:first-child {
      border-color: var(--accent-dim);
      background: rgba(181, 240, 165, 0.05);
    }
    .pos-badge {
      width: 26px;
      height: 26px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 500;
      flex-shrink: 0;
      background: var(--border2);
      color: var(--text-muted);
    }
    .queue-item:first-child .pos-badge {
      background: var(--accent);
      color: #0d1a0d;
    }
    .q-name { flex: 1; font-size: 14px; color: var(--text); }
    .q-dest { font-size: 12px; color: var(--text-muted); background: var(--border); padding: 2px 7px; border-radius: 4px; }
    .q-time { font-size: 11px; color: var(--text-dim); }

    /* Priority badge */
    .priority-badge {
      font-size: 10px;
      padding: 2px 6px;
      border-radius: 4px;
      font-weight: 500;
    }
    .prio-vip { background: rgba(240,192,96,0.15); color: var(--amber); border: 1px solid rgba(240,192,96,0.3); }
    .prio-std { background: var(--border); color: var(--text-muted); }

    /* Dispatched list */
    .dispatched-items { display: flex; flex-direction: column; gap: 6px; min-height: 60px; }
    .dispatch-item {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 10px 12px;
      background: var(--surface2);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      animation: slideIn 0.3s ease both;
    }
    .cab-badge {
      font-size: 11px;
      font-weight: 500;
      padding: 3px 8px;
      border-radius: 4px;
      background: rgba(122,184,245,0.12);
      color: var(--blue);
      border: 1px solid rgba(122,184,245,0.25);
      white-space: nowrap;
    }
    .d-name { flex: 1; font-size: 14px; color: var(--text); }
    .d-dest { font-size: 12px; color: var(--text-muted); }
    .d-time { font-size: 11px; color: var(--text-dim); }

    /* Empty state */
    .empty {
      text-align: center;
      font-size: 13px;
      color: var(--text-dim);
      padding: 24px 0;
      font-style: italic;
    }

    /* Log panel */
    .log-panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      animation: fadeUp 0.5s 0.3s ease both;
    }
    .log-body {
      padding: 14px;
      max-height: 180px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .log-body::-webkit-scrollbar { width: 4px; }
    .log-body::-webkit-scrollbar-track { background: transparent; }
    .log-body::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 2px; }
    .log-line {
      font-size: 12px;
      color: var(--text-muted);
      display: flex;
      gap: 10px;
    }
    .log-ts { color: var(--text-dim); flex-shrink: 0; }
    .log-line.enqueue .log-msg { color: var(--blue); }
    .log-line.dispatch .log-msg { color: var(--accent); }
    .log-line.reject .log-msg { color: var(--red); }
    .log-line.system .log-msg { color: var(--amber); }

    /* Queue visualizer */
    .queue-viz {
      display: flex;
      align-items: center;
      gap: 0;
      overflow-x: auto;
      padding: 14px;
      min-height: 60px;
    }
    .viz-node {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      animation: slideIn 0.3s ease both;
    }
    .viz-box {
      width: 70px;
      height: 44px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 11px;
      font-weight: 500;
      border: 1px solid var(--border2);
      border-radius: var(--radius-sm);
      background: var(--surface2);
      color: var(--text);
      text-align: center;
      padding: 4px;
    }
    .viz-node:first-child .viz-box {
      border-color: var(--accent-dim);
      background: rgba(181,240,165,0.08);
      color: var(--accent);
    }
    .viz-label { font-size: 10px; color: var(--text-dim); }
    .viz-arrow {
      font-size: 16px;
      color: var(--border2);
      margin: 0 2px;
      padding-bottom: 14px;
      flex-shrink: 0;
    }
    .viz-empty { font-size: 12px; color: var(--text-dim); padding: 0 14px; }
    .viz-ends {
      display: flex;
      justify-content: space-between;
      padding: 0 14px 10px;
      font-size: 11px;
    }
    .viz-front { color: var(--accent); }
    .viz-rear { color: var(--text-dim); }

    /* Animations */
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(12px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateX(-8px); }
      to { opacity: 1; transform: translateX(0); }
    }
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.4; }
    }

    @media (max-width: 680px) {
      .main-grid { grid-template-columns: 1fr; }
      .metrics { grid-template-columns: repeat(2, 1fr); }
      .form-row { flex-direction: column; }
    }
  </style>
</head>
<body>
<div class="container">

  <!-- Header -->
  <div class="header">
    <div class="header-top">
      <div class="cab-icon">🚖</div>
      <h1>Cab Allocation System</h1>
    </div>
    <p><span class="status-dot"></span>Queue-based dispatch engine — FIFO order</p>
  </div>

  <!-- Metrics -->
  <div class="metrics">
    <div class="metric-card">
      <div class="metric-label">In Queue</div>
      <div class="metric-val" id="m-queue">0</div>
    </div>
    <div class="metric-card">
      <div class="metric-label">Dispatched</div>
      <div class="metric-val blue" id="m-dispatched">0</div>
    </div>
    <div class="metric-card">
      <div class="metric-label">Total Requests</div>
      <div class="metric-val amber" id="m-total">0</div>
    </div>
    <div class="metric-card">
      <div class="metric-label">Avg Wait</div>
      <div class="metric-val" id="m-wait">—</div>
    </div>
  </div>

  <!-- Add form -->
  <div class="add-form">
    <div class="form-row">
      <div class="form-group">
        <label>Customer Name</label>
        <input type="text" id="nameInput" placeholder="e.g. Rohan Mehta" maxlength="28" />
      </div>
      <div class="form-group" style="max-width:180px">
        <label>Destination</label>
        <input type="text" id="destInput" placeholder="e.g. Airport" maxlength="20" />
      </div>
      <div class="form-group" style="max-width:130px">
        <label>Priority</label>
        <select id="prioSelect">
          <option value="std">Standard</option>
          <option value="vip">VIP</option>
        </select>
      </div>
      <button class="btn btn-primary" onclick="enqueue()">+ Enqueue</button>
    </div>
  </div>

  <!-- Main panels -->
  <div class="main-grid">
    <!-- Queue -->
    <div class="panel">
      <div class="panel-header">
        <span class="panel-title">Request Queue</span>
        <span class="count-badge" id="q-badge">0 waiting</span>
      </div>
      <div class="panel-body">
        <div class="queue-items" id="queueList">
          <div class="empty">Queue is empty. Add a request above.</div>
        </div>
        <button class="btn btn-dispatch" id="dispatchBtn" onclick="dispatch()" disabled>
          ⚡ Dispatch Next Cab
        </button>
      </div>
    </div>

    <!-- Dispatched -->
    <div class="panel">
      <div class="panel-header">
        <span class="panel-title">Dispatched Cabs</span>
        <button class="btn btn-clear" onclick="clearDispatched()">Clear</button>
      </div>
      <div class="panel-body">
        <div class="dispatched-items" id="dispatchList">
          <div class="empty">No cabs dispatched yet.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Queue Visualizer -->
  <div class="log-panel" style="margin-bottom:16px">
    <div class="panel-header">
      <span class="panel-title">Queue Visualizer</span>
      <span style="font-size:11px;color:var(--text-dim)">FRONT → REAR</span>
    </div>
    <div class="viz-ends">
      <span class="viz-front">FRONT (next to dispatch)</span>
      <span class="viz-rear">REAR (last enqueued)</span>
    </div>
    <div class="queue-viz" id="vizRow">
      <span class="viz-empty">Queue is empty</span>
    </div>
  </div>

  <!-- Log -->
  <div class="log-panel">
    <div class="panel-header">
      <span class="panel-title">Activity Log</span>
      <button class="btn btn-clear" onclick="clearLog()">Clear</button>
    </div>
    <div class="log-body" id="logBody">
      <div class="log-line system"><span class="log-ts">--:--:--</span><span class="log-msg">System initialised. Queue ready.</span></div>
    </div>
  </div>

</div>

<script>
  // --- State ---
  const queue = [];   // { id, name, dest, prio, enqueuedAt }
  let cabCounter = 1;
  let requestCounter = 1;
  let totalDispatched = 0;
  let totalRequested = 0;
  const dispatchedList = []; // for display

  // --- Helpers ---
  function ts() {
    return new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
  }

  function elapsed(from) {
    const s = Math.round((Date.now() - from) / 1000);
    if (s < 60) return s + 's';
    return Math.floor(s / 60) + 'm ' + (s % 60) + 's';
  }

  function avgWait() {
    if (queue.length === 0) return '—';
    const now = Date.now();
    const avg = queue.reduce((a, b) => a + (now - b.enqueuedAt), 0) / queue.length;
    const s = Math.round(avg / 1000);
    if (s < 60) return s + 's';
    return Math.floor(s / 60) + 'm';
  }

  function cabId() {
    return 'CAB-' + String(cabCounter++).padStart(3, '0');
  }

  // --- Log ---
  function log(msg, type = '') {
    const body = document.getElementById('logBody');
    const line = document.createElement('div');
    line.className = 'log-line ' + type;
    line.innerHTML = `<span class="log-ts">${ts()}</span><span class="log-msg">${msg}</span>`;
    body.prepend(line);
    if (body.children.length > 80) body.lastChild.remove();
  }

  function clearLog() {
    document.getElementById('logBody').innerHTML = '';
    log('Log cleared.', 'system');
  }

  // --- Metrics ---
  function updateMetrics() {
    document.getElementById('m-queue').textContent = queue.length;
    document.getElementById('m-dispatched').textContent = totalDispatched;
    document.getElementById('m-total').textContent = totalRequested;
    document.getElementById('m-wait').textContent = avgWait();
    document.getElementById('q-badge').textContent = queue.length + ' waiting';
    document.getElementById('dispatchBtn').disabled = queue.length === 0;
  }

  // --- Render Queue ---
  function renderQueue() {
    const list = document.getElementById('queueList');
    list.innerHTML = '';
    if (queue.length === 0) {
      list.innerHTML = '<div class="empty">Queue is empty. Add a request above.</div>';
      renderViz();
      return;
    }
    queue.forEach((item, i) => {
      const div = document.createElement('div');
      div.className = 'queue-item';
      div.innerHTML = `
        <div class="pos-badge">${i + 1}</div>
        <span class="q-name">${esc(item.name)}</span>
        <span class="q-dest">${esc(item.dest || '—')}</span>
        <span class="priority-badge ${item.prio === 'vip' ? 'prio-vip' : 'prio-std'}">${item.prio === 'vip' ? 'VIP' : 'STD'}</span>
        <span class="q-time">${elapsed(item.enqueuedAt)}</span>
      `;
      list.appendChild(div);
    });
    renderViz();
  }

  // --- Render Visualizer ---
  function renderViz() {
    const row = document.getElementById('vizRow');
    row.innerHTML = '';
    if (queue.length === 0) {
      row.innerHTML = '<span class="viz-empty">Queue is empty</span>';
      return;
    }
    queue.forEach((item, i) => {
      if (i > 0) {
        const arrow = document.createElement('div');
        arrow.className = 'viz-arrow';
        arrow.textContent = '→';
        row.appendChild(arrow);
      }
      const node = document.createElement('div');
      node.className = 'viz-node';
      node.innerHTML = `
        <div class="viz-box">${esc(item.name.split(' ')[0])}</div>
        <div class="viz-label">#${item.id}</div>
      `;
      row.appendChild(node);
    });
  }

  // --- Render Dispatched ---
  function renderDispatched() {
    const list = document.getElementById('dispatchList');
    list.innerHTML = '';
    if (dispatchedList.length === 0) {
      list.innerHTML = '<div class="empty">No cabs dispatched yet.</div>';
      return;
    }
    [...dispatchedList].reverse().forEach(item => {
      const div = document.createElement('div');
      div.className = 'dispatch-item';
      div.innerHTML = `
        <span class="cab-badge">${item.cab}</span>
        <span class="d-name">${esc(item.name)}</span>
        <span class="d-dest">${esc(item.dest || '—')}</span>
        <span class="d-time">${item.time}</span>
      `;
      list.appendChild(div);
    });
  }

  function clearDispatched() {
    dispatchedList.length = 0;
    renderDispatched();
    log('Dispatched log cleared.', 'system');
  }

  // --- Enqueue ---
  function enqueue() {
    const nameEl = document.getElementById('nameInput');
    const destEl = document.getElementById('destInput');
    const prioEl = document.getElementById('prioSelect');
    const name = nameEl.value.trim();
    const dest = destEl.value.trim() || 'Not specified';
    const prio = prioEl.value;
    if (!name) { nameEl.focus(); nameEl.style.borderColor = 'var(--red)'; setTimeout(() => nameEl.style.borderColor = '', 1000); return; }
    const item = { id: requestCounter++, name, dest, prio, enqueuedAt: Date.now() };
    queue.push(item);
    totalRequested++;
    nameEl.value = '';
    destEl.value = '';
    nameEl.focus();
    renderQueue();
    updateMetrics();
    log(`Request #${item.id} — ${name} → ${dest} [${prio.toUpperCase()}] added to queue`, 'enqueue');
  }

  // --- Dispatch ---
  function dispatch() {
    if (queue.length === 0) return;
    const customer = queue.shift();
    const cab = cabId();
    totalDispatched++;
    dispatchedList.push({ cab, name: customer.name, dest: customer.dest, time: ts() });
    renderQueue();
    renderDispatched();
    updateMetrics();
    log(`${cab} dispatched → ${customer.name} (${customer.dest}) after ${elapsed(customer.enqueuedAt)} wait`, 'dispatch');
  }

  // --- Escape HTML ---
  function esc(s) {
    return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }

  // --- Keyboard ---
  document.addEventListener('keydown', e => {
    if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') dispatch();
  });

  document.getElementById('nameInput').addEventListener('keydown', e => {
    if (e.key === 'Enter') {
      const dest = document.getElementById('destInput');
      if (!dest.value.trim()) dest.focus();
      else enqueue();
    }
  });
  document.getElementById('destInput').addEventListener('keydown', e => {
    if (e.key === 'Enter') enqueue();
  });

  // --- Live wait timer ---
  setInterval(() => {
    if (queue.length > 0) {
      document.getElementById('m-wait').textContent = avgWait();
      renderQueue(); // refresh elapsed times
    }
  }, 5000);

  updateMetrics();
</script>
</body>
</html>