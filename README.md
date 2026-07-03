<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Enterprise Ledger · Simple</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background: #0b0e14;
      padding: 16px;
      color: #eef2f6;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    .app {
      max-width: 1300px;
      width: 100%;
    }

    /* Header */
    .header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
      gap: 12px;
    }

    .header h1 {
      font-size: 26px;
      font-weight: 600;
      color: #f0f4fc;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .header h1 small {
      font-size: 14px;
      font-weight: 400;
      color: #8b9bb5;
    }

    .db-status {
      background: #141b24;
      padding: 6px 16px;
      border-radius: 30px;
      border: 1px solid #2b3542;
      font-size: 13px;
      color: #8b9bb5;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .db-status .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #22c55e;
      display: inline-block;
    }

    /* Notification Zone */
    .notif-zone {
      background: #141b24;
      border-radius: 14px;
      padding: 14px 20px;
      margin-bottom: 20px;
      border: 1px solid #2b3542;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .notif-group {
      display: flex;
      flex-wrap: wrap;
      gap: 10px 18px;
    }

    .notif-tag {
      background: #1f2a36;
      padding: 4px 14px 4px 12px;
      border-radius: 30px;
      font-size: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
      border-left: 3px solid #3b82f6;
    }

    .notif-tag.credit { border-left-color: #22c55e; background: #14221c; }
    .notif-tag.deadline { border-left-color: #f97316; background: #221e16; }

    .notif-tag .val { font-weight: 700; color: #fff; }
    .notif-tag .val.green { color: #86efac; }
    .notif-tag .val.orange { color: #fdba74; }

    .notif-enterprise {
      background: #0d1a2b;
      padding: 4px 16px;
      border-radius: 30px;
      border: 1px solid #2f4b6e;
      font-size: 13px;
      color: #b6ccf0;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .notif-enterprise strong { color: #7aa9ff; }
    .notif-enterprise .badge {
      background: #1f3b5c;
      padding: 1px 12px;
      border-radius: 30px;
      font-size: 11px;
      color: #aac2f0;
    }

    /* Dashboard Cards */
    .dashboard {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }

    .card {
      background: #131b24;
      padding: 14px 18px;
      border-radius: 12px;
      border: 1px solid #262f3b;
    }

    .card .label {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #8899b3;
    }

    .card .value {
      font-size: 24px;
      font-weight: 700;
      color: #eaf0fa;
      margin-top: 2px;
    }

    .card .value.negative { color: #f87171; }
    .card .value.positive { color: #6fcf97; }

    /* Layout */
    .two-col {
      display: grid;
      grid-template-columns: 340px 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 780px) {
      .two-col { grid-template-columns: 1fr; }
    }

    /* Panel */
    .panel {
      background: #131b24;
      border-radius: 14px;
      padding: 20px;
      border: 1px solid #26303d;
    }

    .panel h3 {
      font-size: 15px;
      color: #e6edf6;
      margin-bottom: 14px;
      border-bottom: 1px solid #26303d;
      padding-bottom: 10px;
      font-weight: 500;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 12px;
      font-weight: 500;
      color: #b4c6df;
      margin-bottom: 4px;
    }

    .form-group input,
    .form-group select {
      width: 100%;
      padding: 8px 12px;
      background: #0e151e;
      border: 1px solid #2b3646;
      border-radius: 8px;
      font-size: 14px;
      color: #eef3fc;
      transition: 0.2s;
    }

    .form-group input:focus,
    .form-group select:focus {
      outline: none;
      border-color: #3b82f6;
      box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
    }

    .btn {
      width: 100%;
      padding: 10px;
      background: #1f3a6b;
      border: none;
      border-radius: 8px;
      font-weight: 600;
      font-size: 14px;
      color: white;
      cursor: pointer;
      transition: 0.2s;
      margin-top: 2px;
    }

    .btn:hover { background: #2a4a82; }

    .btn-danger {
      background: #7f2a2e;
    }
    .btn-danger:hover { background: #a13338; }

    .btn-outline {
      background: transparent;
      color: #b0c9f0;
      border: 1.5px solid #2f4a6e;
    }
    .btn-outline:hover { background: #1d2a3b; }

    .btn-sm {
      width: auto;
      padding: 6px 16px;
      font-size: 12px;
    }

    hr {
      border-color: #26303d;
      margin: 16px 0;
    }

    .btn-group {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn-group .btn {
      width: auto;
      flex: 1;
      min-width: 100px;
    }

    /* Ledger */
    .ledger-wrap {
      background: #131b24;
      border-radius: 14px;
      border: 1px solid #26303d;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .ledger-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 18px;
      background: #101820;
      border-bottom: 1px solid #26303d;
      flex-wrap: wrap;
      gap: 8px;
    }

    .ledger-header h3 {
      color: #e0eaf5;
      font-weight: 500;
      font-size: 15px;
    }

    .ledger-header .badge {
      font-size: 12px;
      background: #1d2a3a;
      color: #9bb4d9;
      padding: 3px 14px;
      border-radius: 30px;
    }

    .filter-bar {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      align-items: center;
      padding: 10px 16px 4px 16px;
    }

    .filter-bar input,
    .filter-bar select {
      padding: 5px 12px;
      background: #0e151e;
      border: 1px solid #2b3646;
      border-radius: 6px;
      color: #d6e2f5;
      font-size: 13px;
    }

    .filter-bar input::placeholder { color: #5f738f; }
    .filter-bar .count {
      font-size: 12px;
      color: #7f93b3;
      margin-left: auto;
    }

    .table-scroll {
      overflow-x: auto;
      padding: 0 4px 4px 4px;
      flex: 1;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th {
      text-align: left;
      padding: 10px 14px;
      background: #0d1621;
      color: #b8cce5;
      font-weight: 600;
      border-bottom: 2px solid #1f2b39;
      white-space: nowrap;
    }

    td {
      padding: 9px 14px;
      border-bottom: 1px solid #1f2b39;
      vertical-align: middle;
      color: #e3ecf7;
    }

    tr:hover td { background: #1a2533; }

    .tag {
      display: inline-block;
      padding: 1px 12px;
      border-radius: 30px;
      font-size: 11px;
      font-weight: 600;
    }
    .tag-debit { background: #1a2c44; color: #7bb3ff; }
    .tag-credit { background: #1a3428; color: #6fcf97; }

    .text-right { text-align: right; }
    .fw-bold { font-weight: 700; }

    .delete-btn {
      background: none;
      border: none;
      color: #b45a5a;
      font-size: 17px;
      cursor: pointer;
      padding: 0 4px;
      opacity: 0.5;
      transition: 0.2s;
    }
    .delete-btn:hover { opacity: 1; color: #f87171; }

    .empty-state {
      text-align: center;
      padding: 40px 20px;
      color: #6f85a5;
    }
    .empty-state span { font-size: 36px; display: block; margin-bottom: 8px; }

    .footer-actions {
      display: flex;
      gap: 10px;
      padding: 12px 18px;
      border-top: 1px solid #1f2b39;
      flex-wrap: wrap;
      align-items: center;
    }

    .footer-actions .btn { width: auto; padding: 6px 16px; font-size: 12px; }
    .footer-actions .info {
      font-size: 12px;
      color: #7f93b3;
      flex: 1;
    }

    /* ---- NEW: Site Footer ---- */
    .site-footer {
      margin-top: 28px;
      padding: 16px 20px;
      background: #0d1621;
      border-radius: 12px;
      border: 1px solid #1f2b39;
      text-align: center;
      color: #7f93b3;
      font-size: 14px;
      letter-spacing: 0.3px;
    }

    .site-footer .powered {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .site-footer .powered .sepa {
      font-weight: 700;
      color: #7aa9ff;
      background: #0d1a2b;
      padding: 2px 16px;
      border-radius: 30px;
      border: 1px solid #1f3b5c;
      font-size: 15px;
      letter-spacing: 0.5px;
    }

    .site-footer .powered .sepa span {
      color: #86efac;
    }

    .site-footer .powered .divider {
      color: #2b3542;
      font-size: 18px;
    }

    .site-footer .version {
      font-size: 11px;
      color: #5f738f;
      margin-top: 4px;
    }
  </style>
</head>
<body>

<div class="app" id="app">
  <!-- Header -->
  <div class="header">
    <h1>📒 Ledger <small>simple · double-entry</small></h1>
    <div class="db-status">
      <span class="dot"></span>
      <span id="dbInfo">0 records</span>
    </div>
  </div>

  <!-- Notification Zone -->
  <div class="notif-zone">
    <div class="notif-group">
      <span class="notif-tag credit">
        🏦 Enterprise credit
        <span class="val green" id="notifCredit">$0.00</span>
      </span>
      <span class="notif-tag deadline">
        ⏳ Deadline
        <span class="val orange" id="notifDeadline">—</span>
      </span>
    </div>
    <div class="notif-enterprise">
      🏢 <strong>Enterprise</strong>
      <span class="badge">priority</span>
      <span id="notifCount">0 entries</span>
    </div>
  </div>

  <!-- Dashboard -->
  <div class="dashboard">
    <div class="card"><div class="label">Total Debits</div><div class="value positive" id="totalDebits">$0</div></div>
    <div class="card"><div class="label">Total Credits</div><div class="value positive" id="totalCredits">$0</div></div>
    <div class="card"><div class="label">Net Balance</div><div class="value" id="netBalance">$0</div></div>
    <div class="card"><div class="label">Entries</div><div class="value" id="entryCount">0</div></div>
  </div>

  <!-- Two Column -->
  <div class="two-col">
    <!-- Left: Form -->
    <div class="panel">
      <h3>➕ Add Entry</h3>
      <form id="entryForm">
        <div class="form-group">
          <label>Date</label>
          <input type="date" id="entryDate" required />
        </div>
        <div class="form-group">
          <label>Description</label>
          <input type="text" id="entryDesc" placeholder="What's this for?" required />
        </div>
        <div class="form-group">
          <label>Debit Account</label>
          <select id="debitAccount">
            <option value="Business Checking">Business Checking</option>
            <option value="Accounts Receivable">Accounts Receivable</option>
            <option value="Equipment">Equipment</option>
            <option value="Rent Expense">Rent Expense</option>
            <option value="Payroll Expense">Payroll Expense</option>
            <option value="Marketing Expense">Marketing Expense</option>
            <option value="Software">Software</option>
          </select>
        </div>
        <div class="form-group">
          <label>Credit Account</label>
          <select id="creditAccount">
            <option value="Owner’s Equity">Owner’s Equity</option>
            <option value="Consulting Revenue">Consulting Revenue</option>
            <option value="Accounts Payable">Accounts Payable</option>
            <option value="Line of Credit">Line of Credit</option>
            <option value="Business Checking">Business Checking</option>
          </select>
        </div>
        <div class="form-group">
          <label>Amount ($)</label>
          <input type="number" id="entryAmount" placeholder="0.00" step="0.01" min="0.01" required />
        </div>
        <button type="submit" class="btn">➕ Record</button>
      </form>

      <hr />

      <div class="btn-group">
        <button class="btn btn-danger" id="clearBtn">🗑️ Clear All</button>
        <button class="btn btn-outline" id="demoBtn">📥 Load Demo</button>
      </div>
    </div>

    <!-- Right: Ledger -->
    <div class="ledger-wrap">
      <div class="ledger-header">
        <h3>📋 Ledger</h3>
        <span class="badge" id="balanceStatus">✅ Balanced</span>
      </div>

      <div class="filter-bar">
        <input type="text" id="filterInput" placeholder="🔍 Filter..." />
        <select id="accountFilter"><option value="all">All Accounts</option></select>
        <span class="count" id="filterCount"></span>
      </div>

      <div class="table-scroll">
        <table>
          <thead>
            <tr><th>#</th><th>Date</th><th>Description</th><th>Debit</th><th>Credit</th><th class="text-right">Amount</th><th></th></tr>
          </thead>
          <tbody id="ledgerBody">
            <tr><td colspan="7" class="empty-state"><span>📭</span>No entries yet.<br />Add one above or load demo.</td></tr>
          </tbody>
        </table>
      </div>

      <div class="footer-actions">
        <span class="info">💾 Auto-saved</span>
        <button class="btn btn-outline" id="exportBtn">📤 Export CSV</button>
      </div>
    </div>
  </div>

  <!-- ===== NEW FOOTER: Powered by SEPA Team ===== -->
  <footer class="site-footer">
    <div class="powered">
      <span>⚡</span>
      <span>Powered by</span>
      <span class="sepa"><span>SEPA</span> Team</span>
      <span class="divider">|</span>
      <span style="font-size:13px; color:#6f85a5;">Enterprise Ledger v2.0</span>
    </div>
    <div class="version">Built with ❤️ · secure &amp; private · data stored locally</div>
  </footer>
</div>

<script>
  // ============================================================
  //  ENTERPRISE LEDGER – Simple JavaScript + Database
  //  Everything in one file, no training needed.
  //  Database: localStorage (built-in browser storage)
  //  Powered by SEPA Team
  // ============================================================

  // ----- DATABASE (simple CRUD) -----
  const DB = {
    _key: 'enterpriseLedger',

    _load() {
      const raw = localStorage.getItem(this._key);
      if (!raw) return { entries: [], nextId: 1 };
      try {
        const data = JSON.parse(raw);
        if (!data.entries || !Array.isArray(data.entries)) data.entries = [];
        if (typeof data.nextId !== 'number') data.nextId = 1;
        return data;
      } catch { return { entries: [], nextId: 1 }; }
    },

    _save(state) {
      localStorage.setItem(this._key, JSON.stringify(state));
    },

    // Get all entries
    getAll() {
      return this._load().entries;
    },

    // Get next ID
    getNextId() {
      return this._load().nextId;
    },

    // Add one entry
    add(entry) {
      const state = this._load();
      entry.id = state.nextId++;
      state.entries.push(entry);
      this._save(state);
      return entry;
    },

    // Delete by ID
    delete(id) {
      const state = this._load();
      state.entries = state.entries.filter(e => e.id !== id);
      this._save(state);
    },

    // Clear all
    clear() {
      this._save({ entries: [], nextId: 1 });
    },

    // Replace with demo data
    seed(demoData) {
      const state = { entries: [], nextId: 1 };
      demoData.forEach(e => {
        e.id = state.nextId++;
        state.entries.push(e);
      });
      this._save(state);
      return state.entries;
    },

    // Count
    count() {
      return this._load().entries.length;
    }
  };

  // ----- APP STATE (cached) -----
  let entries = [];
  let nextId = 1;

  // ----- LOAD from DB -----
  function loadFromDB() {
    const state = DB._load();
    entries = state.entries;
    nextId = state.nextId;
  }

  // ----- SAVE to DB (full sync) -----
  function saveToDB() {
    DB._save({ entries, nextId });
  }

  // ----- HELPERS -----
  function fmt(n) {
    return '$' + Number(n).toFixed(2);
  }

  function getAccountList() {
    const set = new Set();
    entries.forEach(e => { set.add(e.debit); set.add(e.credit); });
    return ['all', ...Array.from(set).sort()];
  }

  // ----- COMPUTED: notification data -----
  function getNotifData() {
    let enterpriseCredit = 0;
    let deadlineEntries = [];
    const today = new Date();
    const future = new Date(today);
    future.setDate(today.getDate() + 14);

    entries.forEach(e => {
      const cu = e.credit.toUpperCase();
      if (cu.includes('REVENUE') || cu.includes('EQUITY') || cu.includes('CONSULTING')) {
        enterpriseCredit += e.amount;
      }
      const ed = new Date(e.date);
      if (ed >= today && ed <= future) {
        deadlineEntries.push(e);
      }
    });

    let closest = null;
    if (deadlineEntries.length > 0) {
      deadlineEntries.sort((a, b) => new Date(a.date) - new Date(b.date));
      closest = deadlineEntries[0].date;
    }
    return { enterpriseCredit, closest };
  }

  // ----- RENDER UI -----
  function render() {
    const tbody = document.getElementById('ledgerBody');
    const filterText = document.getElementById('filterInput').value.toLowerCase();
    const filterAcct = document.getElementById('accountFilter').value;

    let filtered = entries.filter(e => {
      const matchText = e.desc.toLowerCase().includes(filterText) ||
                        e.debit.toLowerCase().includes(filterText) ||
                        e.credit.toLowerCase().includes(filterText);
      const matchAcct = filterAcct === 'all' || e.debit === filterAcct || e.credit === filterAcct;
      return matchText && matchAcct;
    });

    document.getElementById('filterCount').textContent = `(${filtered.length} of ${entries.length})`;

    if (filtered.length === 0) {
      tbody.innerHTML = `<tr><td colspan="7" class="empty-state"><span>🔎</span>No matching entries.</td></tr>`;
    } else {
      let html = '';
      filtered.forEach(e => {
        html += `<tr>
          <td>${e.id}</td>
          <td>${e.date}</td>
          <td><strong>${e.desc}</strong></td>
          <td><span class="tag tag-debit">${e.debit}</span></td>
          <td><span class="tag tag-credit">${e.credit}</span></td>
          <td class="text-right fw-bold">${fmt(e.amount)}</td>
          <td><button class="delete-btn" data-id="${e.id}">✕</button></td>
        </tr>`;
      });
      tbody.innerHTML = html;

      // Delete buttons
      document.querySelectorAll('.delete-btn').forEach(btn => {
        btn.addEventListener('click', function() {
          const id = parseInt(this.dataset.id);
          if (confirm('Delete this entry?')) {
            DB.delete(id);
            loadFromDB();
            renderAll();
          }
        });
      });
    }

    // Update account filter dropdown
    const acctSelect = document.getElementById('accountFilter');
    const currentVal = acctSelect.value;
    const accounts = getAccountList();
    acctSelect.innerHTML = accounts.map(a =>
      `<option value="${a}">${a === 'all' ? '📊 All' : a}</option>`
    ).join('');
    acctSelect.value = currentVal;

    // Update everything
    updateDashboard();
    updateBalanceStatus();
    updateNotification();
    updateDBStatus();
  }

  function updateDashboard() {
    let debits = 0,
      credits = 0;
    entries.forEach(e => { debits += e.amount;
      credits += e.amount; });
    document.getElementById('totalDebits').textContent = fmt(debits);
    document.getElementById('totalCredits').textContent = fmt(credits);
    const net = debits - credits;
    const el = document.getElementById('netBalance');
    el.textContent = fmt(net);
    el.className = 'value' + (net < 0 ? ' negative' : net > 0 ? ' positive' : '');
    document.getElementById('entryCount').textContent = entries.length;
  }

  function updateBalanceStatus() {
    const debits = entries.reduce((s, e) => s + e.amount, 0);
    const credits = entries.reduce((s, e) => s + e.amount, 0);
    const el = document.getElementById('balanceStatus');
    if (entries.length === 0) {
      el.textContent = '⏳ No entries';
      el.style.color = '#7f93b3';
    } else if (Math.abs(debits - credits) < 0.001) {
      el.textContent = '✅ Balanced';
      el.style.color = '#6fcf97';
    } else {
      el.textContent = '⚠️ Out of Balance!';
      el.style.color = '#f87171';
    }
  }

  function updateNotification() {
    const { enterpriseCredit, closest } = getNotifData();
    document.getElementById('notifCredit').textContent = fmt(enterpriseCredit);
    document.getElementById('notifCount').textContent = entries.length + ' entries';

    const el = document.getElementById('notifDeadline');
    if (closest) {
      const d = new Date(closest);
      el.textContent = d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' }) + ' ⏰';
      el.style.color = '#fdba74';
    } else {
      el.textContent = '— none';
      el.style.color = '#7f93b3';
    }
  }

  function updateDBStatus() {
    document.getElementById('dbInfo').textContent = entries.length + ' records';
  }

  // ----- WRAPPER: render everything -----
  function renderAll() {
    render();
  }

  // ----- ADD ENTRY -----
  function addEntry(date, desc, debit, credit, amount) {
    const entry = { date, desc, debit, credit, amount: parseFloat(amount) };
    DB.add(entry);
    loadFromDB();
    renderAll();
  }

  // ----- SEED DEMO -----
  function seedDemo() {
    if (entries.length > 0) {
      if (!confirm('Replace all data with demo?')) return;
    }

    const today = new Date();
    const y = today.getFullYear();
    const m = String(today.getMonth() + 1).padStart(2, '0');
    const d = String(today.getDate()).padStart(2, '0');

    const future = new Date(today);
    future.setDate(today.getDate() + 5);
    const yf = future.getFullYear();
    const mf = String(future.getMonth() + 1).padStart(2, '0');
    const df = String(future.getDate()).padStart(2, '0');

    const demo = [
      { date: `${y}-${m}-${d}`, desc: 'Consulting revenue', debit: 'Accounts Receivable', credit: 'Consulting Revenue', amount: 12000 },
      { date: `${y}-${m}-${d}`, desc: 'Owner investment', debit: 'Business Checking', credit: 'Owner’s Equity', amount: 8000 },
      { date: `${y}-${m}-${d}`, desc: 'Buy laptop', debit: 'Equipment', credit: 'Business Checking', amount: 2400 },
      { date: `${yf}-${mf}-${df}`, desc: 'Client payment (deadline)', debit: 'Business Checking', credit: 'Accounts Receivable', amount: 4000 },
      { date: `${y}-${m}-${d}`, desc: 'Office rent', debit: 'Rent Expense', credit: 'Business Checking', amount: 1800 },
      { date: `${y}-${m}-${d}`, desc: 'Software subscription', debit: 'Software', credit: 'Accounts Payable', amount: 650 },
      { date: `${yf}-${mf}-${df}`, desc: 'Marketing campaign', debit: 'Marketing Expense', credit: 'Business Checking', amount: 900 },
    ];

    DB.seed(demo);
    loadFromDB();
    renderAll();
  }

  // ----- EXPORT CSV -----
  function exportCSV() {
    if (entries.length === 0) { alert('No entries to export.'); return; }
    let csv = 'ID,Date,Description,Debit Account,Credit Account,Amount\n';
    entries.forEach(e => {
      csv += `${e.id},${e.date},"${e.desc}",${e.debit},${e.credit},${e.amount.toFixed(2)}\n`;
    });
    const blob = new Blob([csv], { type: 'text/csv' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = 'ledger_export.csv';
    a.click();
  }

  // ----- EVENT LISTENERS -----
  document.getElementById('entryForm').addEventListener('submit', function(e) {
    e.preventDefault();
    const date = document.getElementById('entryDate').value;
    const desc = document.getElementById('entryDesc').value.trim();
    const debit = document.getElementById('debitAccount').value;
    const credit = document.getElementById('creditAccount').value;
    const amount = parseFloat(document.getElementById('entryAmount').value);

    if (!date || !desc || !amount || amount <= 0) {
      alert('Please fill in all fields with a valid amount.');
      return;
    }
    if (debit === credit) {
      alert('Debit and Credit accounts must be different.');
      return;
    }
    addEntry(date, desc, debit, credit, amount);
    this.reset();
    document.getElementById('entryDate').value = date;
  });

  document.getElementById('clearBtn').addEventListener('click', function() {
    if (entries.length === 0) return;
    if (confirm('Delete ALL entries?')) {
      DB.clear();
      loadFromDB();
      renderAll();
    }
  });

  document.getElementById('demoBtn').addEventListener('click', seedDemo);
  document.getElementById('filterInput').addEventListener('input', render);
  document.getElementById('accountFilter').addEventListener('change', render);
  document.getElementById('exportBtn').addEventListener('click', exportCSV);

  // Set default date
  document.getElementById('entryDate').value = new Date().toISOString().split('T')[0];

  // ----- INIT -----
  loadFromDB();
  renderAll();
  console.log('📒 Enterprise Ledger ready. Entries:', entries.length);
</script>

</body>
</html>

