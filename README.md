<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WAR ROOM // 作戦会議室</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;700&family=Noto+Serif+JP:wght@400;700;900&family=Noto+Sans+JP:wght@300;400;500;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg-deep: #0a0e0d;
    --bg-panel: #11161a;
    --bg-elevated: #161d22;
    --border: #2a3540;
    --border-bright: #3d5566;
    --ink: #d4dde3;
    --ink-dim: #7a8a96;
    --ink-faint: #4a5763;
    --accent: #d4a64a;          /* brass */
    --accent-hot: #e8b85c;
    --signal: #5fb4a2;          /* teal signal */
    --warning: #e07856;         /* alert */
    --crimson: #b84444;
    --paper: #e8dfc8;
    --grid: rgba(212, 166, 74, 0.04);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  html, body {
    height: 100%;
    background: var(--bg-deep);
    color: var(--ink);
    font-family: 'Noto Sans JP', sans-serif;
    overflow-x: hidden;
  }

  body {
    background-image:
      linear-gradient(var(--grid) 1px, transparent 1px),
      linear-gradient(90deg, var(--grid) 1px, transparent 1px),
      radial-gradient(ellipse at top, #1a2329 0%, var(--bg-deep) 60%);
    background-size: 40px 40px, 40px 40px, 100% 100%;
    min-height: 100vh;
    position: relative;
  }

  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      repeating-linear-gradient(0deg, rgba(0,0,0,0.15) 0px, transparent 1px, transparent 2px, rgba(0,0,0,0.15) 3px);
    pointer-events: none;
    z-index: 1;
  }

  .container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 32px 40px 80px;
    position: relative;
    z-index: 2;
  }

  /* ===== HEADER ===== */
  header {
    border-bottom: 1px solid var(--border);
    padding-bottom: 20px;
    margin-bottom: 32px;
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 24px;
    flex-wrap: wrap;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 16px;
  }

  .brand-mark {
    width: 56px;
    height: 56px;
    border: 2px solid var(--accent);
    transform: rotate(45deg);
    display: grid;
    place-items: center;
    position: relative;
  }
  .brand-mark::before {
    content: '';
    position: absolute;
    inset: 6px;
    border: 1px solid var(--accent);
  }
  .brand-mark::after {
    content: '★';
    transform: rotate(-45deg);
    color: var(--accent);
    font-size: 18px;
  }

  .brand-text h1 {
    font-family: 'Noto Serif JP', serif;
    font-weight: 900;
    font-size: 28px;
    letter-spacing: 0.08em;
    line-height: 1;
  }
  .brand-text .subtitle {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 0.3em;
    margin-top: 6px;
    text-transform: uppercase;
  }

  .header-meta {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--ink-dim);
    text-align: right;
    line-height: 1.8;
  }
  .header-meta .status-dot {
    display: inline-block;
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--signal);
    margin-right: 6px;
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.4; }
  }

  /* ===== STAGES ===== */
  .stage { display: none; }
  .stage.active { display: block; animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ===== PANELS ===== */
  .panel {
    background: var(--bg-panel);
    border: 1px solid var(--border);
    padding: 28px;
    margin-bottom: 20px;
    position: relative;
  }
  .panel::before {
    content: '';
    position: absolute;
    top: -1px; left: -1px;
    width: 14px;
    height: 14px;
    border-top: 2px solid var(--accent);
    border-left: 2px solid var(--accent);
  }
  .panel::after {
    content: '';
    position: absolute;
    bottom: -1px; right: -1px;
    width: 14px;
    height: 14px;
    border-bottom: 2px solid var(--accent);
    border-right: 2px solid var(--accent);
  }

  .panel-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 16px;
    border-bottom: 1px solid var(--border);
    margin-bottom: 20px;
  }
  .panel-title {
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    font-size: 18px;
    letter-spacing: 0.06em;
  }
  .panel-tag {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--accent);
    letter-spacing: 0.2em;
    padding: 4px 10px;
    border: 1px solid var(--accent);
  }

  /* ===== FORMS ===== */
  label {
    display: block;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--ink-dim);
    letter-spacing: 0.15em;
    text-transform: uppercase;
    margin-bottom: 8px;
  }

  input[type="text"], input[type="password"], textarea {
    width: 100%;
    background: var(--bg-deep);
    border: 1px solid var(--border);
    color: var(--ink);
    padding: 14px 16px;
    font-family: 'Noto Sans JP', sans-serif;
    font-size: 14px;
    transition: border-color 0.2s;
    resize: vertical;
  }
  input:focus, textarea:focus {
    outline: none;
    border-color: var(--accent);
  }
  textarea { min-height: 120px; line-height: 1.7; }

  .form-row {
    display: grid;
    gap: 20px;
    margin-bottom: 20px;
  }

  .help-text {
    font-size: 12px;
    color: var(--ink-faint);
    margin-top: 6px;
    line-height: 1.6;
  }

  /* ===== BUTTONS ===== */
  .btn {
    background: transparent;
    border: 1px solid var(--accent);
    color: var(--accent);
    padding: 12px 28px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }
  .btn:hover {
    background: var(--accent);
    color: var(--bg-deep);
  }
  .btn:disabled {
    opacity: 0.4;
    cursor: not-allowed;
  }
  .btn.primary {
    background: var(--accent);
    color: var(--bg-deep);
  }
  .btn.primary:hover {
    background: var(--accent-hot);
  }
  .btn.danger {
    border-color: var(--crimson);
    color: var(--crimson);
  }
  .btn.danger:hover {
    background: var(--crimson);
    color: var(--ink);
  }
  .btn.ghost {
    border-color: var(--border-bright);
    color: var(--ink-dim);
  }
  .btn.ghost:hover {
    background: var(--bg-elevated);
    color: var(--ink);
  }

  .btn-group {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 24px;
  }

  /* ===== AGENT ROSTER ===== */
  .roster {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 16px;
    margin-bottom: 20px;
  }

  .agent-card {
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    padding: 20px;
    position: relative;
    transition: border-color 0.2s;
  }
  .agent-card:hover { border-color: var(--border-bright); }

  .agent-card .agent-code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--accent);
    letter-spacing: 0.2em;
    margin-bottom: 8px;
  }
  .agent-card .agent-name {
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    font-size: 16px;
    margin-bottom: 8px;
  }
  .agent-card .agent-role {
    font-size: 13px;
    color: var(--signal);
    margin-bottom: 12px;
  }
  .agent-card .agent-focus {
    font-size: 12px;
    color: var(--ink-dim);
    line-height: 1.6;
  }
  .agent-card .remove-btn {
    position: absolute;
    top: 12px;
    right: 12px;
    background: none;
    border: none;
    color: var(--ink-faint);
    cursor: pointer;
    font-size: 16px;
  }
  .agent-card .remove-btn:hover { color: var(--crimson); }

  .add-agent-form {
    background: var(--bg-elevated);
    border: 1px dashed var(--border-bright);
    padding: 20px;
    margin-top: 16px;
  }

  /* ===== DEBATE STAGE ===== */
  .debate-layout {
    display: grid;
    grid-template-columns: 1fr 320px;
    gap: 20px;
  }
  @media (max-width: 960px) {
    .debate-layout { grid-template-columns: 1fr; }
  }

  .debate-feed {
    background: var(--bg-panel);
    border: 1px solid var(--border);
    min-height: 500px;
    max-height: 70vh;
    overflow-y: auto;
    padding: 24px;
    position: relative;
  }
  .debate-feed::-webkit-scrollbar { width: 6px; }
  .debate-feed::-webkit-scrollbar-track { background: var(--bg-deep); }
  .debate-feed::-webkit-scrollbar-thumb { background: var(--border-bright); }

  .turn-marker {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 0.2em;
    text-align: center;
    padding: 16px 0;
    border-top: 1px dashed var(--border);
    border-bottom: 1px dashed var(--border);
    margin: 20px 0;
  }

  .message {
    margin-bottom: 24px;
    animation: messageIn 0.3s ease;
  }
  @keyframes messageIn {
    from { opacity: 0; transform: translateX(-8px); }
    to { opacity: 1; transform: translateX(0); }
  }

  .message-header {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--ink-dim);
    letter-spacing: 0.1em;
  }
  .message-header .speaker {
    color: var(--accent);
    font-weight: 700;
    font-size: 13px;
  }
  .message-header .speaker-role {
    color: var(--signal);
  }
  .message-body {
    font-size: 14px;
    line-height: 1.85;
    color: var(--ink);
    padding-left: 14px;
    border-left: 2px solid var(--border);
    white-space: pre-wrap;
  }

  .message.system .message-body {
    color: var(--ink-dim);
    font-style: italic;
    border-left-color: var(--accent);
  }

  .typing-cursor {
    display: inline-block;
    width: 8px;
    height: 14px;
    background: var(--accent);
    animation: blink 1s steps(2) infinite;
    vertical-align: middle;
  }
  @keyframes blink { 50% { opacity: 0; } }

  /* ===== SIDEBAR ===== */
  .sidebar {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .info-block {
    background: var(--bg-panel);
    border: 1px solid var(--border);
    padding: 18px;
  }
  .info-block h3 {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 0.2em;
    margin-bottom: 12px;
    text-transform: uppercase;
  }
  .info-block .stat {
    display: flex;
    justify-content: space-between;
    padding: 6px 0;
    font-size: 13px;
    border-bottom: 1px dotted var(--border);
  }
  .info-block .stat:last-child { border: none; }
  .info-block .stat-label { color: var(--ink-dim); }
  .info-block .stat-value { color: var(--ink); font-family: 'JetBrains Mono', monospace; }

  .agent-list-mini { display: flex; flex-direction: column; gap: 8px; }
  .agent-list-mini .agent-mini {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    padding: 6px 8px;
    background: var(--bg-elevated);
  }
  .agent-list-mini .dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--signal);
  }
  .agent-list-mini .dot.speaking {
    background: var(--accent-hot);
    box-shadow: 0 0 8px var(--accent-hot);
    animation: pulse 1s infinite;
  }

  /* ===== POPUP ===== */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.85);
    z-index: 100;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 40px;
  }
  .modal-backdrop.active { display: flex; }

  .modal {
    background: var(--bg-panel);
    border: 1px solid var(--accent);
    width: 100%;
    max-width: 900px;
    max-height: 85vh;
    display: flex;
    flex-direction: column;
    position: relative;
  }
  .modal::before, .modal::after {
    content: '';
    position: absolute;
    width: 20px;
    height: 20px;
  }
  .modal::before {
    top: -1px; left: -1px;
    border-top: 3px solid var(--accent);
    border-left: 3px solid var(--accent);
  }
  .modal::after {
    bottom: -1px; right: -1px;
    border-bottom: 3px solid var(--accent);
    border-right: 3px solid var(--accent);
  }

  .modal-header {
    padding: 20px 28px;
    border-bottom: 1px solid var(--border);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .modal-title {
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    letter-spacing: 0.06em;
  }
  .modal-close {
    background: none;
    border: 1px solid var(--border);
    color: var(--ink);
    width: 32px;
    height: 32px;
    cursor: pointer;
    font-size: 16px;
  }
  .modal-close:hover { border-color: var(--crimson); color: var(--crimson); }

  .modal-body {
    padding: 24px 28px;
    overflow-y: auto;
    flex: 1;
  }

  /* ===== CONCLUSION ===== */
  .conclusion-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-bottom: 20px;
  }
  @media (max-width: 768px) {
    .conclusion-grid { grid-template-columns: 1fr; }
  }

  .summary-section {
    background: var(--bg-elevated);
    padding: 20px;
    border-left: 3px solid var(--accent);
  }
  .summary-section h4 {
    font-family: 'Noto Serif JP', serif;
    font-size: 15px;
    margin-bottom: 12px;
    color: var(--accent);
  }
  .summary-section .content {
    font-size: 14px;
    line-height: 1.8;
    color: var(--ink);
    white-space: pre-wrap;
  }
  .summary-section.warning { border-left-color: var(--warning); }
  .summary-section.warning h4 { color: var(--warning); }
  .summary-section.signal { border-left-color: var(--signal); }
  .summary-section.signal h4 { color: var(--signal); }

  /* ===== ROADMAP ===== */
  .roadmap {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .milestone {
    display: grid;
    grid-template-columns: 80px 1fr;
    gap: 16px;
    padding: 16px;
    background: var(--bg-elevated);
    border-left: 3px solid var(--accent);
  }
  .milestone .ms-tag {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--accent);
    letter-spacing: 0.15em;
  }
  .milestone .ms-content h5 {
    font-size: 14px;
    margin-bottom: 6px;
  }
  .milestone .ms-content p {
    font-size: 13px;
    color: var(--ink-dim);
    line-height: 1.7;
  }

  /* ===== STATUS BAR ===== */
  .status-bar {
    display: flex;
    gap: 16px;
    margin-bottom: 20px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    flex-wrap: wrap;
  }
  .status-pill {
    padding: 6px 12px;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    letter-spacing: 0.15em;
    color: var(--ink-dim);
  }
  .status-pill .v { color: var(--accent); }

  /* ===== LEARNING LOG ===== */
  .learning-log {
    background: var(--bg-elevated);
    padding: 16px;
    max-height: 200px;
    overflow-y: auto;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
  }
  .log-entry {
    padding: 8px 0;
    border-bottom: 1px dotted var(--border);
    line-height: 1.6;
  }
  .log-entry:last-child { border: none; }
  .log-entry .ts { color: var(--ink-faint); }
  .log-entry .tag {
    color: var(--warning);
    margin: 0 8px;
  }

  .error-banner {
    background: rgba(184, 68, 68, 0.1);
    border: 1px solid var(--crimson);
    color: var(--ink);
    padding: 12px 16px;
    margin-bottom: 16px;
    font-size: 13px;
    display: none;
  }
  .error-banner.active { display: block; }

  /* ===== COST METER ===== */
  .cost-meter {
    background: var(--bg-panel);
    border: 1px solid var(--border);
    padding: 14px 20px;
    margin-bottom: 24px;
    position: relative;
  }
  .cost-meter::before {
    content: 'BUDGET MONITOR';
    position: absolute;
    top: -8px;
    left: 16px;
    background: var(--bg-deep);
    padding: 0 8px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    color: var(--accent);
    letter-spacing: 0.3em;
  }
  .cost-meter-row {
    display: flex;
    align-items: center;
    gap: 24px;
    flex-wrap: wrap;
  }
  @media (max-width: 768px) {
    .cost-meter-row { gap: 12px; }
    .cost-savings { padding-left: 0; border-left: none; }
  }
  .cost-info { min-width: 140px; }
  .cost-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--ink-dim);
    letter-spacing: 0.2em;
  }
  .cost-value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 24px;
    font-weight: 700;
    color: var(--accent);
    line-height: 1.2;
    margin-top: 2px;
    transition: color 0.3s;
  }
  .cost-value.warning { color: var(--warning); }
  .cost-value.danger { color: var(--crimson); animation: pulse 1.2s infinite; }
  .cost-sub {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--ink-faint);
    margin-top: 4px;
  }
  .cost-bar-wrap {
    flex: 1;
    min-width: 240px;
  }
  .cost-bar-track {
    position: relative;
    height: 14px;
    background: var(--bg-deep);
    border: 1px solid var(--border);
    overflow: hidden;
  }
  .cost-bar-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, var(--signal) 0%, var(--accent) 60%, var(--warning) 85%, var(--crimson) 100%);
    transition: width 0.5s ease;
  }
  .cost-bar-mark {
    position: absolute;
    top: -2px;
    width: 1px;
    height: 18px;
    background: var(--ink-dim);
    pointer-events: none;
  }
  .cost-bar-labels {
    display: flex;
    justify-content: space-between;
    margin-top: 4px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    color: var(--ink-faint);
  }
  .cost-savings {
    text-align: right;
    padding-left: 16px;
    border-left: 1px solid var(--border);
  }
  .cost-savings-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px;
    color: var(--signal);
    letter-spacing: 0.2em;
  }
  .cost-savings-value {
    font-family: 'JetBrains Mono', monospace;
    font-size: 14px;
    color: var(--signal);
    margin-top: 2px;
  }
  .cost-config-btn {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--ink-dim);
    width: 32px;
    height: 32px;
    cursor: pointer;
    font-size: 14px;
    transition: all 0.2s;
  }
  .cost-config-btn:hover {
    border-color: var(--accent);
    color: var(--accent);
  }

  /* ===== SESSION ARCHIVE ===== */
  .session-card {
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    padding: 16px 20px;
    margin-bottom: 12px;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }
  .session-card:hover {
    border-color: var(--accent);
    transform: translateX(2px);
  }
  .session-card .session-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 8px;
  }
  .session-card .session-id {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--accent);
    letter-spacing: 0.2em;
  }
  .session-card .session-date {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    color: var(--ink-faint);
  }
  .session-card .session-title {
    font-size: 14px;
    color: var(--ink);
    margin-bottom: 8px;
    line-height: 1.5;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .session-card .session-meta {
    display: flex;
    gap: 12px;
    font-size: 11px;
    color: var(--ink-dim);
    font-family: 'JetBrains Mono', monospace;
  }
  .session-card .session-status {
    padding: 2px 8px;
    font-size: 10px;
    letter-spacing: 0.15em;
  }
  .session-card .session-status.complete {
    background: rgba(95, 180, 162, 0.15);
    color: var(--signal);
    border: 1px solid var(--signal);
  }
  .session-card .session-status.incomplete {
    background: rgba(212, 166, 74, 0.15);
    color: var(--accent);
    border: 1px solid var(--accent);
  }
  .session-card .session-delete {
    position: absolute;
    top: 12px;
    right: 12px;
    background: none;
    border: 1px solid transparent;
    color: var(--ink-faint);
    cursor: pointer;
    width: 28px;
    height: 28px;
    font-size: 14px;
  }
  .session-card .session-delete:hover {
    border-color: var(--crimson);
    color: var(--crimson);
  }
  .session-empty {
    text-align: center;
    padding: 60px 20px;
    color: var(--ink-faint);
    font-size: 13px;
  }

  /* ===== INTERVENTION MODAL ===== */
  .intervention-target-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 8px;
    margin-bottom: 16px;
  }
  .target-chip {
    padding: 10px 12px;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    cursor: pointer;
    font-size: 12px;
    transition: all 0.2s;
    text-align: left;
  }
  .target-chip:hover { border-color: var(--accent); }
  .target-chip.selected {
    border-color: var(--accent);
    background: rgba(212, 166, 74, 0.1);
  }
  .target-chip .chip-name {
    font-weight: 700;
    color: var(--ink);
    margin-bottom: 2px;
  }
  .target-chip .chip-role {
    font-size: 10px;
    color: var(--ink-dim);
  }
  .target-chip.all-target .chip-name { color: var(--accent); }

  .message.director .message-body {
    color: var(--accent);
    border-left-color: var(--accent);
    background: rgba(212, 166, 74, 0.05);
    padding: 12px 16px;
  }
  .message.director .message-header .speaker {
    color: var(--accent);
  }

  /* ===== ROUND END BAR ===== */
  .round-end-bar {
    position: fixed;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(180deg, rgba(17, 22, 26, 0.96) 0%, rgba(10, 14, 13, 0.98) 100%);
    border-top: 2px solid var(--accent);
    padding: 14px 32px;
    z-index: 90;
    display: none;
    backdrop-filter: blur(8px);
    box-shadow: 0 -8px 32px rgba(0, 0, 0, 0.6);
    animation: slideUp 0.3s ease;
  }
  @keyframes slideUp {
    from { transform: translateY(100%); }
    to { transform: translateY(0); }
  }
  .round-end-bar.active { display: block; }
  .round-end-bar-inner {
    max-width: 1400px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    gap: 20px;
    flex-wrap: wrap;
  }
  .round-end-status {
    display: flex;
    align-items: center;
    gap: 10px;
    flex: 1;
    min-width: 200px;
  }
  .round-end-icon {
    width: 32px;
    height: 32px;
    border: 1.5px solid var(--accent);
    color: var(--accent);
    display: grid;
    place-items: center;
    font-size: 16px;
    transform: rotate(45deg);
  }
  .round-end-icon span { transform: rotate(-45deg); }
  .round-end-text {
    line-height: 1.4;
  }
  .round-end-text .title {
    font-family: 'Noto Serif JP', serif;
    font-weight: 700;
    font-size: 15px;
    color: var(--ink);
  }
  .round-end-text .hint {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    color: var(--ink-dim);
    letter-spacing: 0.1em;
    margin-top: 2px;
  }
  .round-end-buttons {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
  }
  .round-end-buttons .btn {
    padding: 10px 18px;
    font-size: 11px;
  }
  /* Add bottom padding to body when bar is visible so footer content isn't hidden */
  body.has-round-bar {
    padding-bottom: 80px;
  }
</style>
</head>
<body>

<div class="container">

  <header>
    <div class="brand">
      <div class="brand-mark"></div>
      <div class="brand-text">
        <h1>作戦会議室</h1>
        <div class="subtitle">War Room // Multi-Agent Council</div>
      </div>
    </div>
    <div class="header-meta">
      <div><span class="status-dot"></span>SYSTEM ONLINE</div>
      <div id="sessionId">SESSION ////</div>
      <div id="dateStamp"></div>
    </div>
  </header>

  <!-- ====== COST METER ====== -->
  <div id="costMeter" class="cost-meter">
    <div class="cost-meter-row">
      <div class="cost-info">
        <div class="cost-label">累計 / TOTAL</div>
        <div class="cost-value" id="costTotal">¥0</div>
        <div class="cost-sub" id="costSession">本セッション: ¥0</div>
      </div>
      <div class="cost-bar-wrap">
        <div class="cost-bar-track">
          <div class="cost-bar-fill" id="costBar"></div>
          <div class="cost-bar-mark" style="left: 80%;" title="警告(¥2400)"></div>
          <div class="cost-bar-mark" style="left: 93.3%;" title="再警告(¥2800)"></div>
        </div>
        <div class="cost-bar-labels">
          <span>¥0</span>
          <span style="color: var(--warning);">¥2400</span>
          <span style="color: var(--crimson);">¥3000</span>
        </div>
      </div>
      <div class="cost-savings" id="costSavings" title="プロンプトキャッシュによる節約額">
        <div class="cost-savings-label">CACHE SAVED</div>
        <div class="cost-savings-value" id="cacheSavedValue">¥0</div>
      </div>
      <button class="cost-config-btn" id="btnCostConfig" title="閾値設定">⚙</button>
      <button class="cost-config-btn" id="btnCostReset" title="累計リセット">↻</button>
    </div>
  </div>

  <div id="errorBanner" class="error-banner"></div>

  <!-- ====== STAGE 1: BRIEFING ====== -->
  <div class="stage active" id="stage-briefing">
    <div class="panel">
      <div class="panel-header">
        <div class="panel-title">作戦概要 / Mission Briefing</div>
        <div class="panel-tag">STEP 01</div>
      </div>

      <div class="form-row">
        <div>
          <label>Anthropic API キー</label>
          <input type="password" id="apiKey" placeholder="sk-ant-..." autocomplete="off">
          <div class="help-text">このブラウザに保存され、次回起動時に自動で入力されます。<a href="https://console.anthropic.com" target="_blank" style="color: var(--accent);">console.anthropic.com</a> から取得 <button type="button" id="btnForgetKey" style="margin-left: 8px; background: none; border: 1px solid var(--border); color: var(--ink-dim); padding: 2px 8px; font-size: 10px; cursor: pointer; font-family: 'JetBrains Mono', monospace;">忘れる</button></div>
        </div>
      </div>

      <div class="form-row">
        <div>
          <label>プロジェクト / 課題</label>
          <textarea id="projectInput" placeholder="例: 個人開発しているSaaSの月額課金プラン設計について、価格帯と機能の切り分けを決めたい。ターゲットは中小企業の経営者で..."></textarea>
          <div class="help-text">具体的に書くほど、適切なエージェントが編成されます</div>
        </div>
      </div>

      <div class="form-row">
        <div>
          <label>達成したいゴール（任意）</label>
          <textarea id="goalInput" placeholder="例: 3つの価格プランを確定させる / ローンチまでのロードマップを引く" style="min-height: 80px;"></textarea>
        </div>
      </div>

      <div id="memoryNotice" style="display:none; padding: 12px; background: var(--bg-elevated); border-left: 3px solid var(--signal); margin-bottom: 16px; font-size: 13px;">
        <strong style="color: var(--signal);">過去の学習記録:</strong> <span id="memoryCount">0</span>件の修正履歴/教訓を参照します
      </div>

      <div id="resumeNotice" style="display:none; padding: 14px 16px; background: var(--bg-elevated); border-left: 3px solid var(--accent); margin-bottom: 16px; font-size: 13px;">
        <strong style="color: var(--accent);">⟲ 未完了のセッションがあります</strong><br>
        <span id="resumeInfo" style="color: var(--ink-dim);"></span>
        <div style="margin-top: 10px;">
          <button class="btn" id="btnResumeSession" style="padding: 8px 16px; font-size: 11px;">途中から再開</button>
          <button class="btn ghost" id="btnDiscardSession" style="padding: 8px 16px; font-size: 11px;">破棄</button>
        </div>
      </div>

      <div class="btn-group">
        <button class="btn primary" id="btnAssemble">エージェント編成 →</button>
        <button class="btn" id="btnViewSessions">過去セッション</button>
        <button class="btn ghost" id="btnViewMemory">学習記録を見る</button>
        <button class="btn ghost danger" id="btnClearMemory">記録をクリア</button>
      </div>
    </div>
  </div>

  <!-- ====== STAGE 2: ROSTER ====== -->
  <div class="stage" id="stage-roster">
    <div class="panel">
      <div class="panel-header">
        <div class="panel-title">編成完了 / Specialist Roster</div>
        <div class="panel-tag">STEP 02</div>
      </div>

      <div style="margin-bottom: 20px; font-size: 13px; color: var(--ink-dim); line-height: 1.8;">
        プロジェクトを分析し、必要なスペシャリストを編成しました。
        過不足があれば追加・削除できます。議論開始後も<strong style="color: var(--accent);">「穴の検出」</strong>で追加投入されます。
      </div>

      <div class="roster" id="rosterGrid"></div>

      <div class="add-agent-form">
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--accent); letter-spacing: 0.2em; margin-bottom: 12px;">追加エージェント / ADD SPECIALIST</div>
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 12px;">
          <input type="text" id="newAgentName" placeholder="名前(例: 法務スペシャリスト)">
          <input type="text" id="newAgentRole" placeholder="役割(例: 法的リスク評価)">
        </div>
        <textarea id="newAgentFocus" placeholder="このエージェントが特に注目すべき観点・専門領域" style="min-height: 60px; margin-bottom: 12px;"></textarea>
        <button class="btn" id="btnAddAgent">追加</button>
      </div>

      <div class="btn-group">
        <button class="btn primary" id="btnStartDebate">議論開始 →</button>
        <button class="btn ghost" id="btnBackToBriefing">← 戻る</button>
      </div>
    </div>
  </div>

  <!-- ====== STAGE 3: DEBATE ====== -->
  <div class="stage" id="stage-debate">
    <div class="status-bar">
      <div class="status-pill">ROUND <span class="v" id="roundCounter">0</span> / <span id="maxRounds">5</span></div>
      <div class="status-pill">SPEAKER <span class="v" id="currentSpeaker">--</span></div>
      <div class="status-pill">STATUS <span class="v" id="debateStatus">STANDBY</span></div>
    </div>

    <div class="debate-layout">
      <div class="debate-feed" id="debateFeed">
        <div class="message system">
          <div class="message-header">
            <span class="speaker">[ SYSTEM ]</span>
          </div>
          <div class="message-body">作戦会議を開始します...</div>
        </div>
      </div>

      <div class="sidebar">
        <div class="info-block">
          <h3>参加スペシャリスト</h3>
          <div class="agent-list-mini" id="sidebarAgents"></div>
        </div>

        <div class="info-block">
          <h3>制御</h3>
          <div style="display: flex; flex-direction: column; gap: 8px;">
            <button class="btn" id="btnIntervene" style="width:100%;">介入する</button>
            <button class="btn" id="btnViewFull" style="width:100%;">議論ログ閲覧</button>
            <button class="btn" id="btnInjectGap" style="width:100%;">穴の検出/追加投入</button>
            <button class="btn" id="btnConclude" style="width:100%;">結論を出す</button>
            <button class="btn ghost danger" id="btnAbort" style="width:100%;">中断</button>
          </div>
        </div>

        <div class="info-block">
          <h3>プロジェクト</h3>
          <div id="projectRecap" style="font-size: 12px; color: var(--ink-dim); line-height: 1.7;"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- ====== STAGE 4: CONCLUSION ====== -->
  <div class="stage" id="stage-conclusion">
    <div class="panel">
      <div class="panel-header">
        <div class="panel-title">結論 / Mission Conclusion</div>
        <div class="panel-tag">FINAL</div>
      </div>

      <div id="conclusionLoading" style="text-align: center; padding: 40px; color: var(--ink-dim);">
        <div style="font-family: 'JetBrains Mono', monospace; letter-spacing: 0.3em; margin-bottom: 12px;">SYNTHESIZING...</div>
        <div style="font-size: 12px;">議論を要約しています</div>
      </div>

      <div id="conclusionContent" style="display:none;">
        <div class="conclusion-grid">
          <div class="summary-section">
            <h4>◆ 結論</h4>
            <div class="content" id="finalConclusion"></div>
          </div>
          <div class="summary-section signal">
            <h4>◆ 結論に至ったポイント</h4>
            <div class="content" id="keyPoints"></div>
          </div>
        </div>

        <div class="conclusion-grid">
          <div class="summary-section warning">
            <h4>◇ 残された懸念事項</h4>
            <div class="content" id="concerns"></div>
          </div>
          <div class="summary-section">
            <h4>◇ 各スペシャリストの強い主張</h4>
            <div class="content" id="strongPoints"></div>
          </div>
        </div>

        <div class="panel-header" style="margin-top: 32px;">
          <div class="panel-title">ロードマップ / Roadmap to Goal</div>
        </div>
        <div class="roadmap" id="roadmapList"></div>

        <div class="btn-group">
          <button class="btn primary" id="btnDownloadSummary">議論サマリー(.txt)</button>
          <button class="btn primary" id="btnDownloadRoadmap">ロードマップ(.txt)</button>
          <button class="btn" id="btnLogLearning">教訓を記録に追加</button>
          <button class="btn ghost" id="btnNewSession">新規セッション</button>
        </div>
      </div>
    </div>
  </div>

</div>

<!-- ====== MODAL: FULL DEBATE LOG ====== -->
<div class="modal-backdrop" id="modalLog">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">議論ログ全文 / Full Transcript</div>
      <button class="modal-close" onclick="closeModal('modalLog')">×</button>
    </div>
    <div class="modal-body" id="modalLogBody"></div>
  </div>
</div>

<!-- ====== MODAL: MEMORY ====== -->
<div class="modal-backdrop" id="modalMemory">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">学習記録 / Learning Log</div>
      <button class="modal-close" onclick="closeModal('modalMemory')">×</button>
    </div>
    <div class="modal-body">
      <div style="font-size: 13px; color: var(--ink-dim); margin-bottom: 16px; line-height: 1.7;">
        過去のセッションで蓄積された修正事項・教訓・失敗例。次回以降のエージェント編成・議論時に参照されます。
      </div>
      <div class="learning-log" id="memoryList"></div>
      <div style="margin-top: 16px;">
        <label>新規エントリを手動追加</label>
        <textarea id="manualMemory" placeholder="教訓・失敗例・注意事項を記入" style="min-height: 80px;"></textarea>
        <button class="btn" id="btnAddMemory" style="margin-top: 8px;">追加</button>
      </div>
    </div>
  </div>
</div>

<!-- ====== ROUND END BAR ====== -->
<div class="round-end-bar" id="roundEndBar">
  <div class="round-end-bar-inner">
    <div class="round-end-status">
      <div class="round-end-icon"><span>✓</span></div>
      <div class="round-end-text">
        <div class="title" id="roundEndTitle">ラウンド 0 完了</div>
        <div class="hint">議論を読み返してから次のアクションを選んでください</div>
      </div>
    </div>
    <div class="round-end-buttons">
      <button class="btn primary" id="btnRoundNext">次のラウンドへ →</button>
      <button class="btn" id="btnRoundIntervene">介入する</button>
      <button class="btn ghost" id="btnRoundEnd">結論を出す</button>
    </div>
  </div>
</div>

<!-- ====== MODAL: INTERVENTION ====== -->
<div class="modal-backdrop" id="modalIntervention">
  <div class="modal" style="max-width: 720px;">
    <div class="modal-header">
      <div class="modal-title">進行者の介入 / Director Intervention</div>
      <button class="modal-close" onclick="closeInterventionModal()">×</button>
    </div>
    <div class="modal-body">
      <div id="interventionPrompt" style="font-size: 13px; color: var(--ink-dim); margin-bottom: 16px; line-height: 1.7;">
        指示・質問・追加情報を提供できます。
      </div>

      <div id="interventionForm">
        <label style="margin-bottom: 12px;">対象を選択</label>
        <div class="intervention-target-grid" id="targetGrid"></div>

        <label>指示・質問・追加情報</label>
        <textarea id="interventionText" placeholder="例: コストの観点をもっと深掘りしてください / Aさん、その提案の具体的な手順は? / 新しい情報があります: ..." style="min-height: 100px;"></textarea>
        <div class="help-text">この内容は「進行者の指示」として議論に反映されます</div>

        <div class="btn-group">
          <button class="btn primary" id="btnSubmitIntervention">送信</button>
          <button class="btn ghost" onclick="closeInterventionModal()">キャンセル</button>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ====== MODAL: SESSION ARCHIVE ====== -->
<div class="modal-backdrop" id="modalSessions">
  <div class="modal" style="max-width: 1000px;">
    <div class="modal-header">
      <div class="modal-title">過去セッション / Session Archive</div>
      <button class="modal-close" onclick="closeModal('modalSessions')">×</button>
    </div>
    <div class="modal-body">
      <div style="font-size: 13px; color: var(--ink-dim); margin-bottom: 16px; line-height: 1.7;">
        保存されている過去のセッション一覧です(最大30件、古いものから自動削除)。
        クリックすると詳細を閲覧できます。
      </div>
      <div id="sessionsList"></div>
    </div>
  </div>
</div>

<!-- ====== MODAL: SESSION DETAIL ====== -->
<div class="modal-backdrop" id="modalSessionDetail">
  <div class="modal" style="max-width: 1000px;">
    <div class="modal-header">
      <div class="modal-title" id="sessionDetailTitle">セッション詳細</div>
      <button class="modal-close" onclick="closeModal('modalSessionDetail')">×</button>
    </div>
    <div class="modal-body" id="sessionDetailBody"></div>
  </div>
</div>

<!-- ====== MODAL: COST CONFIG ====== -->
<div class="modal-backdrop" id="modalCostConfig">
  <div class="modal" style="max-width: 540px;">
    <div class="modal-header">
      <div class="modal-title">コスト設定 / Cost Threshold</div>
      <button class="modal-close" onclick="closeModal('modalCostConfig')">×</button>
    </div>
    <div class="modal-body">
      <div style="font-size: 13px; color: var(--ink-dim); margin-bottom: 20px; line-height: 1.7;">
        累計コストの警告閾値と為替レートを設定します。設定はブラウザに保存されます。
      </div>
      <div class="form-row">
        <div>
          <label>警告レベル1 (円)</label>
          <input type="text" id="threshold1" value="2400">
          <div class="help-text">この金額を超えると黄色の警告</div>
        </div>
      </div>
      <div class="form-row">
        <div>
          <label>警告レベル2 (円)</label>
          <input type="text" id="threshold2" value="2800">
          <div class="help-text">この金額を超えると赤の再警告</div>
        </div>
      </div>
      <div class="form-row">
        <div>
          <label>停止レベル (円)</label>
          <input type="text" id="thresholdStop" value="3000">
          <div class="help-text">この金額に達するとAPI呼び出しを停止</div>
        </div>
      </div>
      <div class="form-row">
        <div>
          <label>為替レート (円/USD)</label>
          <input type="text" id="exchangeRate" value="150">
          <div class="help-text">USD→JPY換算レート(目安、デフォルト150円)</div>
        </div>
      </div>
      <div style="background: var(--bg-elevated); padding: 16px; margin-top: 16px; border-left: 3px solid var(--signal); font-size: 12px; line-height: 1.7; color: var(--ink-dim);">
        <strong style="color: var(--signal);">料金レート(自動適用):</strong><br>
        Sonnet 4.6: 入力 $3 / 出力 $15 / 100万トークン<br>
        Haiku 4.5: 入力 $1 / 出力 $5 / 100万トークン<br>
        プロンプトキャッシュ(自動有効): キャッシュヒット時の入力は90%オフ
      </div>
      <div class="btn-group">
        <button class="btn primary" id="btnSaveCostConfig">保存</button>
        <button class="btn ghost" onclick="closeModal('modalCostConfig')">キャンセル</button>
      </div>
    </div>
  </div>
</div>

<!-- ====== MODAL: COST ALERT ====== -->
<div class="modal-backdrop" id="modalCostAlert">
  <div class="modal" style="max-width: 540px;">
    <div class="modal-header">
      <div class="modal-title" id="costAlertTitle" style="color: var(--warning);">⚠ コスト警告</div>
    </div>
    <div class="modal-body">
      <div id="costAlertBody" style="font-size: 14px; line-height: 1.8; color: var(--ink); margin-bottom: 20px;"></div>
      <div class="btn-group">
        <button class="btn primary" id="btnAlertContinue">続行</button>
        <button class="btn ghost danger" id="btnAlertStop">議論を停止</button>
      </div>
    </div>
  </div>
</div>

<!-- ====== MODAL: GAP DETECTION ====== -->
<div class="modal-backdrop" id="modalGap">
  <div class="modal">
    <div class="modal-header">
      <div class="modal-title">穴の検出 / Gap Detection</div>
      <button class="modal-close" onclick="closeModal('modalGap')">×</button>
    </div>
    <div class="modal-body" id="modalGapBody">
      <div style="text-align: center; padding: 40px;">
        <div style="font-family: 'JetBrains Mono', monospace; letter-spacing: 0.3em; margin-bottom: 12px; color: var(--accent);">SCANNING...</div>
        <div style="font-size: 12px; color: var(--ink-dim);">議論の死角を分析中</div>
      </div>
    </div>
  </div>
</div>

<script>
// ============================================
// STATE
// ============================================
const state = {
  apiKey: '',
  project: '',
  goal: '',
  agents: [],          // {code, name, role, focus, color}
  transcript: [],      // {speaker, role, text, round, timestamp}
  round: 0,
  maxRounds: 4,
  currentSpeaker: null,
  conclusion: null,
  sessionStart: null,
  aborted: false,
  // cost tracking
  sessionCostUSD: 0,
  sessionCacheSavedUSD: 0,
  warnedLevel: 0,       // 0: none, 1: 警告1済, 2: 警告2済
  stoppedByCost: false,
  // session persistence
  savedSessionId: null,  // localStorage上のID
  isResumed: false,      // 復帰したセッションかどうか
  isCompleted: false,    // 結論まで到達したか
};

const MAX_SAVED_SESSIONS = 30;

// Model pricing (USD per 1M tokens) - May 2026 rates
const PRICING = {
  'claude-sonnet-4-6':            { input: 3.0, output: 15.0, cacheWrite: 3.75, cacheRead: 0.30 },
  'claude-haiku-4-5-20251001':    { input: 1.0, output: 5.0,  cacheWrite: 1.25, cacheRead: 0.10 },
};

const MODEL = 'claude-sonnet-4-6';                       // メイン議論用
const MODEL_LIGHT = 'claude-haiku-4-5-20251001';         // 軽量タスク(合意チェック)用
const API_URL = 'https://api.anthropic.com/v1/messages';

const AGENT_COLORS = ['#d4a64a', '#5fb4a2', '#e07856', '#9b7cb6', '#7fa6c4', '#c47a8a', '#8fb37c'];

// Cost config (loaded from localStorage)
let costConfig = {
  threshold1: 2400,
  threshold2: 2800,
  stop: 3000,
  rate: 150,
};

// ============================================
// INIT
// ============================================
function init() {
  const now = new Date();
  document.getElementById('dateStamp').textContent = formatJST(now);

  const sessionId = Math.random().toString(36).slice(2,8).toUpperCase();
  state.sessionStart = sessionId;
  document.getElementById('sessionId').textContent = 'SESSION ' + sessionId;

  // restore API key from session storage (only for current tab)
  const savedKey = localStorage.getItem('warroom_key');
  if (savedKey) document.getElementById('apiKey').value = savedKey;

  // show memory count
  const memory = loadMemory();
  if (memory.length > 0) {
    document.getElementById('memoryNotice').style.display = 'block';
    document.getElementById('memoryCount').textContent = memory.length;
  }

  // load cost config and totals
  loadCostConfig();
  updateCostDisplay();

  // check for incomplete session to resume
  checkResumableSession();

  bindEvents();
}

function bindEvents() {
  document.getElementById('btnAssemble').onclick = assembleAgents;
  document.getElementById('btnBackToBriefing').onclick = () => switchStage('briefing');
  document.getElementById('btnAddAgent').onclick = addAgentManually;
  document.getElementById('btnStartDebate').onclick = startDebate;
  document.getElementById('btnViewFull').onclick = showFullLog;
  document.getElementById('btnInjectGap').onclick = detectGap;
  document.getElementById('btnConclude').onclick = concludeDebate;
  document.getElementById('btnAbort').onclick = abortDebate;
  document.getElementById('btnDownloadSummary').onclick = downloadSummary;
  document.getElementById('btnDownloadRoadmap').onclick = downloadRoadmap;
  document.getElementById('btnLogLearning').onclick = logLearning;
  document.getElementById('btnNewSession').onclick = () => location.reload();
  document.getElementById('btnViewMemory').onclick = showMemory;
  document.getElementById('btnClearMemory').onclick = clearMemory;
  document.getElementById('btnAddMemory').onclick = addMemoryManually;
  // forget API key
  document.getElementById('btnForgetKey').onclick = () => {
    if (!confirm('保存されているAPIキーを削除しますか?(再度入力が必要になります)')) return;
    localStorage.removeItem('warroom_key');
    document.getElementById('apiKey').value = '';
    state.apiKey = '';
    showError('APIキーを削除しました');
  };
  // cost
  document.getElementById('btnCostConfig').onclick = openCostConfig;
  document.getElementById('btnCostReset').onclick = resetCostTotal;
  document.getElementById('btnSaveCostConfig').onclick = saveCostConfig;
  document.getElementById('btnAlertContinue').onclick = () => closeModal('modalCostAlert');
  document.getElementById('btnAlertStop').onclick = () => {
    state.stoppedByCost = true;
    state.aborted = true;
    closeModal('modalCostAlert');
    addSystemMessage('予算制限により議論を停止しました');
  };
  // sessions
  document.getElementById('btnViewSessions').onclick = showSessionsList;
  document.getElementById('btnResumeSession').onclick = resumeSession;
  document.getElementById('btnDiscardSession').onclick = discardResumeSession;
  // intervention
  document.getElementById('btnIntervene').onclick = openInterventionModal;
  document.getElementById('btnSubmitIntervention').onclick = submitInterventionUnified;
  // round end bar
  document.getElementById('btnRoundNext').onclick = async () => {
    hideRoundEndBar();
    // If max reached, treat as additional round (extends)
    if (state.round >= state.maxRounds) {
      state.maxRounds += 1;
      document.getElementById('maxRounds').textContent = state.maxRounds;
    }
    await runOneRound();
  };
  document.getElementById('btnRoundIntervene').onclick = openInterventionModal;
  document.getElementById('btnRoundEnd').onclick = () => {
    hideRoundEndBar();
    concludeDebate();
  };
}

// ============================================
// STAGE CONTROL
// ============================================
function switchStage(id) {
  document.querySelectorAll('.stage').forEach(s => s.classList.remove('active'));
  document.getElementById('stage-' + id).classList.add('active');
  window.scrollTo({top: 0, behavior: 'smooth'});
}

function showError(msg) {
  const banner = document.getElementById('errorBanner');
  banner.textContent = '⚠ ' + msg;
  banner.classList.add('active');
  setTimeout(() => banner.classList.remove('active'), 8000);
}

// ============================================
// API CALL with caching & cost tracking
// ============================================
async function callClaude(messages, system, opts = {}) {
  // Cost gate: refuse to start a new call if already stopped
  if (state.stoppedByCost) {
    throw new Error('予算制限により停止中です');
  }

  const model = opts.model || MODEL;

  // system can be a string or an array of blocks with cache_control
  // For caching: pass system as array with cache_control on the long, stable system prompt
  let systemPayload;
  if (typeof system === 'string') {
    // Wrap as cacheable block (>1024 tokens recommended for caching to be worth it,
    // but Anthropic accepts any size; small prompts won't gain much)
    if (opts.cacheable !== false && system.length > 800) {
      systemPayload = [{
        type: 'text',
        text: system,
        cache_control: { type: 'ephemeral' },
      }];
    } else {
      systemPayload = system;
    }
  } else {
    systemPayload = system;
  }

  const body = {
    model: model,
    max_tokens: opts.max_tokens || 2000,
    system: systemPayload,
    messages: messages,
  };

  const resp = await fetch(API_URL, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': state.apiKey,
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-access': 'true',
    },
    body: JSON.stringify(body),
  });

  if (!resp.ok) {
    const errText = await resp.text();
    throw new Error('API ' + resp.status + ': ' + errText.slice(0, 200));
  }

  const data = await resp.json();
  const text = data.content
    .filter(b => b.type === 'text')
    .map(b => b.text)
    .join('\n');

  // Track cost from usage
  trackUsage(model, data.usage || {});

  // Check thresholds after each call
  checkCostThresholds();

  return text;
}

function trackUsage(model, usage) {
  const p = PRICING[model] || PRICING[MODEL];
  // Anthropic usage fields:
  //   input_tokens, output_tokens,
  //   cache_creation_input_tokens, cache_read_input_tokens
  const inputTokens   = usage.input_tokens || 0;
  const outputTokens  = usage.output_tokens || 0;
  const cacheCreate   = usage.cache_creation_input_tokens || 0;
  const cacheRead     = usage.cache_read_input_tokens || 0;

  // Cost in USD
  const inputCost     = (inputTokens / 1_000_000) * p.input;
  const outputCost    = (outputTokens / 1_000_000) * p.output;
  const cacheWriteCost = (cacheCreate / 1_000_000) * p.cacheWrite;
  const cacheReadCost  = (cacheRead / 1_000_000) * p.cacheRead;

  const totalUSD = inputCost + outputCost + cacheWriteCost + cacheReadCost;
  state.sessionCostUSD += totalUSD;

  // Savings from cache hits (vs paying full input price)
  const wouldHavePaid = (cacheRead / 1_000_000) * p.input;
  const savedUSD = wouldHavePaid - cacheReadCost;
  state.sessionCacheSavedUSD += Math.max(0, savedUSD);

  // Persist total
  const stored = loadCostTotal();
  stored.totalUSD = (stored.totalUSD || 0) + totalUSD;
  stored.totalSavedUSD = (stored.totalSavedUSD || 0) + Math.max(0, savedUSD);
  stored.lastUpdated = new Date().toISOString();
  saveCostTotal(stored);

  updateCostDisplay();
}

function checkCostThresholds() {
  const totalJPY = getTotalJPY();
  // Hard stop
  if (totalJPY >= costConfig.stop && !state.stoppedByCost) {
    state.stoppedByCost = true;
    state.aborted = true;
    showCostAlert('stop', totalJPY);
    return;
  }
  // Warning 2
  if (totalJPY >= costConfig.threshold2 && state.warnedLevel < 2) {
    state.warnedLevel = 2;
    showCostAlert('warn2', totalJPY);
    return;
  }
  // Warning 1
  if (totalJPY >= costConfig.threshold1 && state.warnedLevel < 1) {
    state.warnedLevel = 1;
    showCostAlert('warn1', totalJPY);
  }
}

function showCostAlert(level, totalJPY) {
  const title = document.getElementById('costAlertTitle');
  const body = document.getElementById('costAlertBody');
  const continueBtn = document.getElementById('btnAlertContinue');

  const formatted = '¥' + Math.round(totalJPY).toLocaleString();
  const stopJPY = '¥' + costConfig.stop.toLocaleString();

  if (level === 'stop') {
    title.textContent = '⛔ 予算上限到達';
    title.style.color = 'var(--crimson)';
    body.innerHTML = `累計コストが <strong style="color: var(--crimson);">${formatted}</strong> に達し、停止閾値 ${stopJPY} を超えました。<br><br>議論を停止します。続行するには「設定」から閾値を引き上げるか、累計をリセットしてください。`;
    continueBtn.style.display = 'none';
  } else if (level === 'warn2') {
    title.textContent = '⚠⚠ 上限間近';
    title.style.color = 'var(--crimson)';
    body.innerHTML = `累計コストが <strong style="color: var(--crimson);">${formatted}</strong> に達しました。停止閾値(${stopJPY})まであと <strong>¥${Math.round(costConfig.stop - totalJPY).toLocaleString()}</strong> です。<br><br>このまま続けるか、議論を停止して結論フェーズに移ることを検討してください。`;
    continueBtn.style.display = '';
  } else {
    title.textContent = '⚠ コスト警告';
    title.style.color = 'var(--warning)';
    body.innerHTML = `累計コストが <strong style="color: var(--warning);">${formatted}</strong> に達しました(警告閾値 ¥${costConfig.threshold1.toLocaleString()})。<br><br>このまま続行可能ですが、コストにご注意ください。停止閾値は ${stopJPY} です。`;
    continueBtn.style.display = '';
  }
  openModal('modalCostAlert');
}

async function callClaudeJSON(messages, system, opts = {}) {
  const text = await callClaude(messages, system, opts);
  // strip code fences if any
  const cleaned = text.replace(/```json\s*/g, '').replace(/```\s*$/g, '').trim();
  // try to find JSON
  const m = cleaned.match(/\{[\s\S]*\}|\[[\s\S]*\]/);
  const jsonStr = m ? m[0] : cleaned;
  return JSON.parse(jsonStr);
}

// ============================================
// COST CONFIG & DISPLAY
// ============================================
function loadCostConfig() {
  try {
    const saved = JSON.parse(localStorage.getItem('warroom_cost_config') || 'null');
    if (saved) costConfig = {...costConfig, ...saved};
  } catch {}
}

function openCostConfig() {
  document.getElementById('threshold1').value = costConfig.threshold1;
  document.getElementById('threshold2').value = costConfig.threshold2;
  document.getElementById('thresholdStop').value = costConfig.stop;
  document.getElementById('exchangeRate').value = costConfig.rate;
  openModal('modalCostConfig');
}

function saveCostConfig() {
  const t1 = parseFloat(document.getElementById('threshold1').value);
  const t2 = parseFloat(document.getElementById('threshold2').value);
  const ts = parseFloat(document.getElementById('thresholdStop').value);
  const r  = parseFloat(document.getElementById('exchangeRate').value);
  if (!(t1 > 0 && t2 > t1 && ts > t2 && r > 0)) {
    showError('閾値は警告1 < 警告2 < 停止、レートは正の数で指定してください');
    return;
  }
  costConfig = { threshold1: t1, threshold2: t2, stop: ts, rate: r };
  localStorage.setItem('warroom_cost_config', JSON.stringify(costConfig));
  // reset warned level so new thresholds re-trigger if exceeded
  state.warnedLevel = 0;
  closeModal('modalCostConfig');
  updateCostDisplay();
  showError('設定を保存しました');
}

function loadCostTotal() {
  try {
    return JSON.parse(localStorage.getItem('warroom_cost_total') || '{}');
  } catch { return {}; }
}
function saveCostTotal(obj) {
  localStorage.setItem('warroom_cost_total', JSON.stringify(obj));
}

function getTotalJPY() {
  const stored = loadCostTotal();
  return (stored.totalUSD || 0) * costConfig.rate;
}

function resetCostTotal() {
  if (!confirm('累計コストをリセットしますか?(セッション内コストも0に戻ります)')) return;
  saveCostTotal({});
  state.sessionCostUSD = 0;
  state.sessionCacheSavedUSD = 0;
  state.warnedLevel = 0;
  state.stoppedByCost = false;
  updateCostDisplay();
}

function updateCostDisplay() {
  const stored = loadCostTotal();
  const totalUSD = stored.totalUSD || 0;
  const totalJPY = totalUSD * costConfig.rate;
  const sessionJPY = state.sessionCostUSD * costConfig.rate;
  const savedJPY = (stored.totalSavedUSD || 0) * costConfig.rate;

  const totalEl = document.getElementById('costTotal');
  totalEl.textContent = '¥' + Math.round(totalJPY).toLocaleString();
  totalEl.classList.remove('warning', 'danger');
  if (totalJPY >= costConfig.threshold2) totalEl.classList.add('danger');
  else if (totalJPY >= costConfig.threshold1) totalEl.classList.add('warning');

  document.getElementById('costSession').textContent =
    '本セッション: ¥' + Math.round(sessionJPY).toLocaleString() +
    ' ($' + state.sessionCostUSD.toFixed(3) + ')';

  // Bar fill (capped at 100%)
  const pct = Math.min(100, (totalJPY / costConfig.stop) * 100);
  document.getElementById('costBar').style.width = pct + '%';

  document.getElementById('cacheSavedValue').textContent =
    '¥' + Math.round(savedJPY).toLocaleString();
}

// ============================================
// MEMORY (localStorage)
// ============================================
function loadMemory() {
  try {
    return JSON.parse(localStorage.getItem('warroom_memory') || '[]');
  } catch { return []; }
}

function saveMemory(entries) {
  localStorage.setItem('warroom_memory', JSON.stringify(entries));
}

function addMemoryEntry(text, tag = 'NOTE') {
  const entries = loadMemory();
  entries.unshift({
    text: text,
    tag: tag,
    ts: new Date().toISOString(),
  });
  saveMemory(entries.slice(0, 100)); // cap at 100
}

function showMemory() {
  const entries = loadMemory();
  const list = document.getElementById('memoryList');
  if (entries.length === 0) {
    list.innerHTML = '<div style="color: var(--ink-faint); text-align: center; padding: 20px;">記録なし</div>';
  } else {
    list.innerHTML = entries.map(e =>
      '<div class="log-entry"><span class="ts">' + formatJST(new Date(e.ts)) +
      '</span><span class="tag">[' + e.tag + ']</span>' + escapeHtml(e.text) + '</div>'
    ).join('');
  }
  openModal('modalMemory');
}

function addMemoryManually() {
  const text = document.getElementById('manualMemory').value.trim();
  if (!text) return;
  addMemoryEntry(text, 'MANUAL');
  document.getElementById('manualMemory').value = '';
  showMemory();
}

function clearMemory() {
  if (!confirm('すべての学習記録を削除しますか?')) return;
  saveMemory([]);
  document.getElementById('memoryNotice').style.display = 'none';
  showError('学習記録をクリアしました');
}

function getMemoryContext() {
  const entries = loadMemory();
  if (entries.length === 0) return '';
  const recent = entries.slice(0, 20);
  return '\n\n## 過去セッションからの教訓・修正事項(参照すること)\n' +
    recent.map(e => '- [' + e.tag + '] ' + e.text).join('\n');
}

// ============================================
// SESSION PERSISTENCE
// ============================================
function loadSessions() {
  try {
    return JSON.parse(localStorage.getItem('warroom_sessions') || '[]');
  } catch { return []; }
}

function saveSessions(sessions) {
  // Cap to MAX_SAVED_SESSIONS, removing oldest first
  if (sessions.length > MAX_SAVED_SESSIONS) {
    sessions = sessions.sort((a, b) => (b.updatedAt || '').localeCompare(a.updatedAt || ''))
                       .slice(0, MAX_SAVED_SESSIONS);
  }
  try {
    localStorage.setItem('warroom_sessions', JSON.stringify(sessions));
  } catch (e) {
    // QuotaExceededError - remove half the oldest and retry
    if (sessions.length > 5) {
      const trimmed = sessions.slice(0, Math.floor(sessions.length / 2));
      try {
        localStorage.setItem('warroom_sessions', JSON.stringify(trimmed));
        showError('容量不足のため古いセッションを削除しました');
      } catch {
        showError('セッション保存に失敗しました(容量不足)');
      }
    }
  }
}

function persistCurrentSession() {
  if (!state.sessionStart) return;
  if (state.transcript.length === 0 && !state.conclusion) return; // nothing to save yet

  const sessions = loadSessions();
  const idx = sessions.findIndex(s => s.id === state.sessionStart);

  const sessionData = {
    id: state.sessionStart,
    project: state.project,
    goal: state.goal,
    agents: state.agents,
    transcript: state.transcript,
    round: state.round,
    maxRounds: state.maxRounds,
    conclusion: state.conclusion,
    isCompleted: state.isCompleted,
    sessionCostUSD: state.sessionCostUSD,
    createdAt: idx >= 0 ? sessions[idx].createdAt : new Date().toISOString(),
    updatedAt: new Date().toISOString(),
  };

  if (idx >= 0) {
    sessions[idx] = sessionData;
  } else {
    sessions.push(sessionData);
  }

  saveSessions(sessions);
  state.savedSessionId = state.sessionStart;
}

function checkResumableSession() {
  const sessions = loadSessions();
  // Find most recent incomplete session
  const incomplete = sessions
    .filter(s => !s.isCompleted && s.transcript && s.transcript.length > 0)
    .sort((a, b) => (b.updatedAt || '').localeCompare(a.updatedAt || ''));

  if (incomplete.length === 0) return;

  const latest = incomplete[0];
  const notice = document.getElementById('resumeNotice');
  const info = document.getElementById('resumeInfo');

  const updatedDate = formatJST(new Date(latest.updatedAt));
  const projectSnip = (latest.project || '').slice(0, 60) + ((latest.project || '').length > 60 ? '...' : '');
  info.innerHTML = `[${escapeHtml(latest.id)}] ${escapeHtml(projectSnip)}<br>最終更新: ${updatedDate} / 発言${latest.transcript.length}件 / R${latest.round}`;

  notice.dataset.sessionId = latest.id;
  notice.style.display = 'block';
}

function resumeSession() {
  const notice = document.getElementById('resumeNotice');
  const id = notice.dataset.sessionId;
  if (!id) return;
  loadSessionIntoState(id);
  notice.style.display = 'none';

  // Need API key first
  const key = document.getElementById('apiKey').value.trim();
  if (!key) {
    showError('APIキーを入力してから再開してください');
    document.getElementById('apiKey').focus();
    // Re-show the notice
    notice.style.display = 'block';
    return;
  }
  state.apiKey = key;
  localStorage.setItem('warroom_key', key);

  state.isResumed = true;
  state.aborted = false;
  // Render debate stage from saved data
  renderSidebar();
  document.getElementById('projectRecap').textContent =
    state.project.slice(0, 150) + (state.project.length > 150 ? '...' : '');
  document.getElementById('sessionId').textContent = 'SESSION ' + state.sessionStart;

  switchStage('debate');
  rebuildDebateFeed();
  addSystemMessage('セッションを復帰しました。「結論を出す」または続行できます');
  document.getElementById('debateStatus').textContent = 'RESUMED';
  document.getElementById('roundCounter').textContent = state.round;
  if (state.transcript.length > 0 && !state.isCompleted) showRoundEndBar();
}

function discardResumeSession() {
  const notice = document.getElementById('resumeNotice');
  const id = notice.dataset.sessionId;
  if (!id) return;
  if (!confirm('このセッションを破棄しますか?(他のセッションは残ります)')) return;
  deleteSession(id);
  notice.style.display = 'none';
}

function loadSessionIntoState(id) {
  const sessions = loadSessions();
  const s = sessions.find(x => x.id === id);
  if (!s) return false;

  state.sessionStart = s.id;
  state.project = s.project || '';
  state.goal = s.goal || '';
  state.agents = s.agents || [];
  state.transcript = s.transcript || [];
  state.round = s.round || 0;
  state.maxRounds = s.maxRounds || 4;
  state.conclusion = s.conclusion || null;
  state.isCompleted = s.isCompleted || false;
  state.sessionCostUSD = s.sessionCostUSD || 0;
  return true;
}

function rebuildDebateFeed() {
  const feed = document.getElementById('debateFeed');
  feed.innerHTML = '';

  let lastRound = 0;
  for (const t of state.transcript) {
    if (t.round !== lastRound) {
      addRoundMarker(t.round);
      lastRound = t.round;
    }
    if (t.type === 'director') {
      addDirectorMessage(t.text, t.target, false);
    } else {
      const agent = state.agents.find(a => a.code === t.code) ||
                    { code: t.code, name: t.speaker, role: t.role, color: '#999' };
      addAgentMessage(agent, t.text, t.round);
    }
  }
  scrollFeedToBottom();
}

// ============================================
// USER INTERVENTION
// ============================================
// Open the intervention modal (used by both round-end bar and sidebar button)
function openInterventionModal() {
  if (state.transcript.length === 0) {
    showError('まず議論を開始してください');
    return;
  }
  const prompt = document.getElementById('interventionPrompt');
  prompt.innerHTML = `<strong style="color: var(--accent);">議論への介入</strong><br>指示・質問・追加情報を提供できます`;

  // Render target chips
  _selectedTarget = 'ALL';
  const grid = document.getElementById('targetGrid');
  let html = `
    <button class="target-chip all-target selected" onclick="selectTarget('ALL', this)">
      <div class="chip-name">▸ 全員へ</div>
      <div class="chip-role">次の発言で全員が踏まえる</div>
    </button>
  `;
  for (const a of state.agents) {
    html += `
      <button class="target-chip" onclick="selectTarget('${escapeHtml(a.code)}', this)">
        <div class="chip-name" style="color: ${a.color};">${escapeHtml(a.name)}</div>
        <div class="chip-role">${escapeHtml(a.role)}</div>
      </button>
    `;
  }
  grid.innerHTML = html;
  document.getElementById('interventionText').value = '';
  openModal('modalIntervention');
  document.getElementById('interventionText').focus();
}

function closeInterventionModal() {
  closeModal('modalIntervention');
}

let _selectedTarget = 'ALL';

function selectTarget(code, el) {
  _selectedTarget = code;
  document.querySelectorAll('.target-chip').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}

async function submitInterventionUnified() {
  const text = document.getElementById('interventionText').value.trim();
  if (!text) {
    showError('介入内容を入力してください');
    return;
  }
  const target = _selectedTarget;
  closeModal('modalIntervention');

  addDirectorMessage(text, target, true);

  if (target !== 'ALL') {
    // Targeted: specific agent responds immediately
    const agent = state.agents.find(a => a.code === target);
    if (agent) {
      const round = state.round || 1;
      await agentRespondToDirector(agent, text, round);
    }
    // Show round end bar again after response
    if (!state.aborted && !state.stoppedByCost) showRoundEndBar();
  } else {
    // ALL: run one more round of all agents
    hideRoundEndBar();
    await runOneRound();
  }
}

function addDirectorMessage(text, target, doRecord) {
  const feed = document.getElementById('debateFeed');
  const targetLabel = target === 'ALL'
    ? '全員へ'
    : (state.agents.find(a => a.code === target)?.name || target) + ' へ';

  const el = document.createElement('div');
  el.className = 'message director';
  el.innerHTML = `
    <div class="message-header">
      <span class="speaker">▶ 進行者の指示</span>
      <span class="speaker-role">// ${escapeHtml(targetLabel)}</span>
      <span style="margin-left: auto; color: var(--ink-faint);">R${state.round || 0}</span>
    </div>
    <div class="message-body">${escapeHtml(text)}</div>
  `;
  feed.appendChild(el);
  scrollFeedToBottom();

  if (doRecord) {
    state.transcript.push({
      type: 'director',
      speaker: '進行者',
      code: 'DIRECTOR',
      role: '指示',
      text: text,
      target: target,
      round: state.round || 0,
      timestamp: new Date().toISOString(),
    });
    persistCurrentSession();
  }
}

async function agentRespondToDirector(agent, directive, round) {
  highlightSpeaker(agent);
  const memoryContext = getMemoryContext();

  const system = `あなたは「${agent.name}」というスペシャリストです。
役割: ${agent.role}
注力する観点: ${agent.focus}

進行者から直接、あなたへの質問・指示が来ました。あなたの専門の立場から、それに応えてください。
具体的・実践的に。冗長な前置きは禁止。150〜350字程度。

プロジェクト:
${state.project}

ゴール: ${state.goal || '未設定'}
${memoryContext}`;

  // Build context: recent transcript + the directive
  const recentLog = state.transcript.slice(-8).map(t => {
    if (t.type === 'director') return `[進行者→${t.target === 'ALL' ? '全員' : t.target}] ${t.text}`;
    return `[${t.speaker}] ${t.text}`;
  }).join('\n\n');

  const userMsg = `これまでの議論:\n${recentLog}\n\n---\n\n進行者から、あなた(${agent.name})への直接の指示・質問:\n「${directive}」\n\nこれに応えてください。`;

  const msgEl = addAgentMessage(agent, '', round);
  const bodyEl = msgEl.querySelector('.message-body');
  bodyEl.innerHTML = '<span class="typing-cursor"></span>';

  try {
    const text = await callClaude(
      [{role: 'user', content: userMsg}],
      system,
      {max_tokens: 600}
    );
    bodyEl.textContent = text;
    state.transcript.push({
      speaker: agent.name,
      code: agent.code,
      role: agent.role,
      text: text,
      round: round,
      timestamp: new Date().toISOString(),
      isResponse: true,
    });
    persistCurrentSession();
  } catch (e) {
    bodyEl.innerHTML = '<span style="color: var(--crimson);">[応答失敗: ' + escapeHtml(e.message) + ']</span>';
  }
  scrollFeedToBottom();
  highlightSpeaker(null);
}

window.selectTarget = selectTarget;
window.closeInterventionModal = closeInterventionModal;

function deleteSession(id) {
  const sessions = loadSessions().filter(s => s.id !== id);
  saveSessions(sessions);
}

function showSessionsList() {
  const sessions = loadSessions()
    .sort((a, b) => (b.updatedAt || '').localeCompare(a.updatedAt || ''));
  const list = document.getElementById('sessionsList');

  if (sessions.length === 0) {
    list.innerHTML = '<div class="session-empty">保存されたセッションはありません</div>';
  } else {
    list.innerHTML = sessions.map(s => {
      const date = formatJST(new Date(s.updatedAt));
      const status = s.isCompleted ? 'complete' : 'incomplete';
      const statusLabel = s.isCompleted ? 'COMPLETE' : 'IN PROGRESS';
      const projectSnip = (s.project || '').slice(0, 120);
      const cost = '$' + (s.sessionCostUSD || 0).toFixed(3);
      return `
        <div class="session-card" onclick="openSessionDetail('${escapeHtml(s.id)}')">
          <button class="session-delete" onclick="event.stopPropagation(); deleteSessionConfirm('${escapeHtml(s.id)}')" title="削除">×</button>
          <div class="session-header">
            <span class="session-id">${escapeHtml(s.id)}</span>
            <span class="session-status ${status}">${statusLabel}</span>
          </div>
          <div class="session-title">${escapeHtml(projectSnip)}</div>
          <div class="session-meta">
            <span>📅 ${date}</span>
            <span>👥 ${(s.agents || []).length}名</span>
            <span>💬 ${(s.transcript || []).length}発言</span>
            <span>🔄 R${s.round || 0}</span>
            <span>💰 ${cost}</span>
          </div>
        </div>
      `;
    }).join('');
  }
  openModal('modalSessions');
}

function deleteSessionConfirm(id) {
  if (!confirm('このセッションを削除しますか?')) return;
  deleteSession(id);
  showSessionsList();
}

function openSessionDetail(id) {
  const sessions = loadSessions();
  const s = sessions.find(x => x.id === id);
  if (!s) return;

  const title = document.getElementById('sessionDetailTitle');
  const body = document.getElementById('sessionDetailBody');
  title.textContent = `セッション ${s.id} ${s.isCompleted ? '/ 完了' : '/ 進行中'}`;

  const transcript = s.transcript || [];
  const c = s.conclusion;

  let html = '';

  // Project info
  html += `
    <div style="background: var(--bg-elevated); padding: 16px; margin-bottom: 20px; border-left: 3px solid var(--accent);">
      <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--accent); letter-spacing: 0.2em; margin-bottom: 8px;">PROJECT</div>
      <div style="font-size: 14px; line-height: 1.7; white-space: pre-wrap;">${escapeHtml(s.project || '')}</div>
      ${s.goal ? '<div style="font-family: JetBrains Mono, monospace; font-size: 11px; color: var(--accent); letter-spacing: 0.2em; margin-top: 16px; margin-bottom: 6px;">GOAL</div><div style="font-size: 14px; line-height: 1.7; white-space: pre-wrap;">' + escapeHtml(s.goal) + '</div>' : ''}
    </div>
  `;

  // Agents
  html += `
    <div style="margin-bottom: 20px;">
      <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--accent); letter-spacing: 0.2em; margin-bottom: 10px;">SPECIALISTS (${(s.agents || []).length})</div>
      ${(s.agents || []).map(a => `
        <div style="display: inline-block; padding: 4px 10px; margin: 2px 4px 2px 0; font-size: 12px; background: var(--bg-elevated); border-left: 2px solid ${a.color || '#999'};">
          <strong>${escapeHtml(a.name)}</strong> <span style="color: var(--ink-dim);">/ ${escapeHtml(a.role)}</span>
        </div>
      `).join('')}
    </div>
  `;

  // Conclusion (if any)
  if (c) {
    html += `
      <div style="background: var(--bg-elevated); padding: 16px; margin-bottom: 20px; border-left: 3px solid var(--signal);">
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--signal); letter-spacing: 0.2em; margin-bottom: 10px;">CONCLUSION</div>
        <div style="font-size: 14px; line-height: 1.8; white-space: pre-wrap; margin-bottom: 14px;">${escapeHtml(c.conclusion || '')}</div>
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--signal); letter-spacing: 0.2em; margin-bottom: 6px;">KEY POINTS</div>
        <div style="font-size: 13px; line-height: 1.7; white-space: pre-wrap; margin-bottom: 14px;">${escapeHtml(c.key_points || '')}</div>
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--warning); letter-spacing: 0.2em; margin-bottom: 6px;">CONCERNS</div>
        <div style="font-size: 13px; line-height: 1.7; white-space: pre-wrap;">${escapeHtml(c.concerns || '')}</div>
      </div>
    `;
  }

  // Transcript
  html += `
    <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--accent); letter-spacing: 0.2em; margin-bottom: 10px;">TRANSCRIPT (${transcript.length})</div>
  `;
  let lastRound = 0;
  for (const t of transcript) {
    if (t.round !== lastRound) {
      html += `<div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--accent); letter-spacing: 0.2em; text-align: center; padding: 12px 0; border-top: 1px dashed var(--border); border-bottom: 1px dashed var(--border); margin: 16px 0;">─── ROUND ${t.round} ───</div>`;
      lastRound = t.round;
    }
    const agentColor = (s.agents || []).find(a => a.code === t.code)?.color || '#999';
    html += `
      <div style="margin-bottom: 18px;">
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: ${agentColor}; margin-bottom: 6px;">
          ${escapeHtml(t.code || '')} · <strong>${escapeHtml(t.speaker)}</strong> <span style="color: var(--signal);">// ${escapeHtml(t.role || '')}</span>
        </div>
        <div style="font-size: 14px; line-height: 1.8; padding-left: 12px; border-left: 2px solid ${agentColor}; white-space: pre-wrap;">${escapeHtml(t.text)}</div>
      </div>
    `;
  }

  // Action buttons
  html += `
    <div class="btn-group" style="margin-top: 24px;">
      ${c ? `<button class="btn primary" onclick="redownloadSummary('${escapeHtml(s.id)}')">サマリー(.txt)再DL</button>` : ''}
      ${c ? `<button class="btn primary" onclick="redownloadRoadmap('${escapeHtml(s.id)}')">ロードマップ(.txt)再DL</button>` : ''}
      ${!s.isCompleted ? `<button class="btn" onclick="resumeFromArchive('${escapeHtml(s.id)}')">このセッションを再開</button>` : ''}
      <button class="btn ghost danger" onclick="deleteSessionConfirm('${escapeHtml(s.id)}')">削除</button>
    </div>
  `;

  body.innerHTML = html;
  openModal('modalSessionDetail');
}

function redownloadSummary(id) {
  const sessions = loadSessions();
  const s = sessions.find(x => x.id === id);
  if (!s || !s.conclusion) return;
  generateSummaryTxt(s);
}

function redownloadRoadmap(id) {
  const sessions = loadSessions();
  const s = sessions.find(x => x.id === id);
  if (!s || !s.conclusion) return;
  generateRoadmapTxt(s);
}

function resumeFromArchive(id) {
  closeModal('modalSessionDetail');
  closeModal('modalSessions');
  const key = document.getElementById('apiKey').value.trim();
  if (!key) {
    showError('APIキーを入力してから再開してください');
    document.getElementById('apiKey').focus();
    return;
  }
  state.apiKey = key;
  localStorage.setItem('warroom_key', key);
  loadSessionIntoState(id);
  state.isResumed = true;
  state.aborted = false;
  renderSidebar();
  document.getElementById('projectRecap').textContent =
    state.project.slice(0, 150) + (state.project.length > 150 ? '...' : '');
  document.getElementById('sessionId').textContent = 'SESSION ' + state.sessionStart;
  switchStage('debate');
  rebuildDebateFeed();
  addSystemMessage('セッションを復帰しました');
  document.getElementById('debateStatus').textContent = 'RESUMED';
  document.getElementById('roundCounter').textContent = state.round;
  if (state.transcript.length > 0 && !state.isCompleted) showRoundEndBar();
}

window.openSessionDetail = openSessionDetail;
window.deleteSessionConfirm = deleteSessionConfirm;
window.redownloadSummary = redownloadSummary;
window.redownloadRoadmap = redownloadRoadmap;
window.resumeFromArchive = resumeFromArchive;

// ============================================
// STAGE 1 → 2: ASSEMBLE AGENTS
// ============================================
async function assembleAgents() {
  const key = document.getElementById('apiKey').value.trim();
  const project = document.getElementById('projectInput').value.trim();
  const goal = document.getElementById('goalInput').value.trim();

  if (!key) { showError('APIキーを入力してください'); return; }
  if (!project) { showError('プロジェクト内容を入力してください'); return; }

  state.apiKey = key;
  state.project = project;
  state.goal = goal;
  localStorage.setItem('warroom_key', key);

  const btn = document.getElementById('btnAssemble');
  btn.disabled = true;
  btn.textContent = '編成中...';

  try {
    const memoryContext = getMemoryContext();
    const system = `あなたはマルチエージェント作戦会議システムのプロジェクトマネージャーです。
ユーザーのプロジェクト内容を分析し、議論に必要なスペシャリストエージェントを5〜7名編成してください。
多様な視点(賛成・反対・批判・実務・倫理など)を確保し、盲点が出にくい構成にすること。
${memoryContext}

出力は必ず以下のJSON形式のみ(他のテキスト一切なし):
{
  "agents": [
    {
      "code": "A-01",
      "name": "戦略アーキテクト",
      "role": "全体戦略・市場ポジショニング",
      "focus": "競合分析・差別化・長期ビジョン"
    },
    ...
  ]
}`;

    const userMsg = `プロジェクト:\n${project}\n\nゴール:\n${goal || '(未設定)'}\n\nこのプロジェクトに必要なスペシャリストを編成してください。`;

    const result = await callClaudeJSON(
      [{role: 'user', content: userMsg}],
      system,
      {max_tokens: 1500}
    );

    state.agents = result.agents.map((a, i) => ({
      ...a,
      color: AGENT_COLORS[i % AGENT_COLORS.length],
    }));

    renderRoster();
    switchStage('roster');
  } catch (e) {
    showError('編成に失敗: ' + e.message);
  } finally {
    btn.disabled = false;
    btn.textContent = 'エージェント編成 →';
  }
}

function renderRoster() {
  const grid = document.getElementById('rosterGrid');
  grid.innerHTML = state.agents.map((a, i) => `
    <div class="agent-card" style="border-left: 3px solid ${a.color};">
      <button class="remove-btn" onclick="removeAgent(${i})">×</button>
      <div class="agent-code">${escapeHtml(a.code || ('A-' + String(i+1).padStart(2,'0')))}</div>
      <div class="agent-name">${escapeHtml(a.name)}</div>
      <div class="agent-role">${escapeHtml(a.role)}</div>
      <div class="agent-focus">${escapeHtml(a.focus)}</div>
    </div>
  `).join('');
}

function removeAgent(i) {
  state.agents.splice(i, 1);
  renderRoster();
}

function addAgentManually() {
  const name = document.getElementById('newAgentName').value.trim();
  const role = document.getElementById('newAgentRole').value.trim();
  const focus = document.getElementById('newAgentFocus').value.trim();
  if (!name || !role) { showError('名前と役割は必須です'); return; }

  state.agents.push({
    code: 'A-' + String(state.agents.length + 1).padStart(2,'0'),
    name, role, focus,
    color: AGENT_COLORS[state.agents.length % AGENT_COLORS.length],
  });
  renderRoster();
  document.getElementById('newAgentName').value = '';
  document.getElementById('newAgentRole').value = '';
  document.getElementById('newAgentFocus').value = '';
}

// ============================================
// STAGE 2 → 3: START DEBATE
// ============================================
async function startDebate() {
  if (state.agents.length < 2) {
    showError('最低2名のエージェントが必要です');
    return;
  }

  state.transcript = [];
  state.round = 0;
  state.aborted = false;

  renderSidebar();
  document.getElementById('projectRecap').textContent =
    state.project.slice(0, 150) + (state.project.length > 150 ? '...' : '');

  switchStage('debate');
  document.getElementById('debateFeed').innerHTML = '';

  addSystemMessage(`作戦会議を開始。参加者: ${state.agents.length}名 / 最大${state.maxRounds}ラウンド`);

  await runDebateLoop();
}

function renderSidebar() {
  const list = document.getElementById('sidebarAgents');
  list.innerHTML = state.agents.map(a => `
    <div class="agent-mini" id="agentmini-${a.code}">
      <div class="dot" style="background: ${a.color};"></div>
      <div>
        <div style="color: ${a.color}; font-weight: 700;">${escapeHtml(a.name)}</div>
        <div style="color: var(--ink-faint); font-size: 10px;">${escapeHtml(a.role)}</div>
      </div>
    </div>
  `).join('');
}

function highlightSpeaker(agent) {
  document.querySelectorAll('.agent-mini .dot').forEach(d => d.classList.remove('speaking'));
  if (agent) {
    const el = document.querySelector('#agentmini-' + agent.code + ' .dot');
    if (el) el.classList.add('speaking');
    document.getElementById('currentSpeaker').textContent = agent.code;
  } else {
    document.getElementById('currentSpeaker').textContent = '--';
  }
}

async function runDebateLoop() {
  // First round only - subsequent rounds triggered by user via round-end-bar
  document.getElementById('debateStatus').textContent = 'IN PROGRESS';
  await runOneRound();
}

async function runOneRound() {
  if (state.aborted || state.stoppedByCost) return;
  state.round = (state.round || 0) + 1;
  document.getElementById('roundCounter').textContent = state.round;
  document.getElementById('debateStatus').textContent = 'IN PROGRESS';
  hideRoundEndBar();

  addRoundMarker(state.round);

  // each agent speaks once per round
  for (const agent of state.agents) {
    if (state.aborted || state.stoppedByCost) break;
    await agentSpeak(agent, state.round);
  }

  if (state.aborted || state.stoppedByCost) {
    document.getElementById('debateStatus').textContent = state.stoppedByCost ? 'STOPPED' : 'ABORTED';
    return;
  }

  // Optional auto-consensus check (round 2+)
  if (state.round >= 2) {
    const shouldEnd = await checkConsensus();
    if (shouldEnd) {
      addSystemMessage('議論が収束に近づいているようです。結論を出すか、続行を選んでください');
    }
  }

  // Show round end bar with appropriate options
  showRoundEndBar();
}

function showRoundEndBar() {
  const bar = document.getElementById('roundEndBar');
  const title = document.getElementById('roundEndTitle');
  const nextBtn = document.getElementById('btnRoundNext');

  document.getElementById('debateStatus').textContent = 'PAUSED';

  // Disable "next round" if max rounds reached
  if (state.round >= state.maxRounds) {
    title.textContent = `全${state.maxRounds}ラウンド完了`;
    nextBtn.textContent = '+1ラウンド追加';
  } else {
    title.textContent = `ラウンド ${state.round} 完了 (${state.round}/${state.maxRounds})`;
    nextBtn.textContent = '次のラウンドへ →';
  }

  bar.classList.add('active');
  document.body.classList.add('has-round-bar');
}

function hideRoundEndBar() {
  document.getElementById('roundEndBar').classList.remove('active');
  document.body.classList.remove('has-round-bar');
}

async function agentSpeak(agent, round) {
  highlightSpeaker(agent);

  const memoryContext = getMemoryContext();

  const system = `あなたは「${agent.name}」というスペシャリストです。
役割: ${agent.role}
注力する観点: ${agent.focus}

以下のプロジェクトについて、他のスペシャリストたちと議論しています。
あなたの専門の立場から、鋭く・具体的に意見を述べてください。
他の発言者に同意するときは理由を示し、反対するときは代案を示すこと。
冗長な前置きは禁止。1発言は150〜300字程度。

プロジェクト:
${state.project}

ゴール: ${state.goal || '未設定'}
${memoryContext}

参加スペシャリスト:
${state.agents.map(a => '- ' + a.name + ' (' + a.role + ')').join('\n')}`;

  const messages = [{
    role: 'user',
    content: buildDebateContext(agent, round),
  }];

  // create message element for streaming
  const msgEl = addAgentMessage(agent, '', round);
  const bodyEl = msgEl.querySelector('.message-body');
  bodyEl.innerHTML = '<span class="typing-cursor"></span>';

  try {
    const text = await callClaude(messages, system, {max_tokens: 600});
    bodyEl.textContent = text;
    state.transcript.push({
      speaker: agent.name,
      code: agent.code,
      role: agent.role,
      text: text,
      round: round,
      timestamp: new Date().toISOString(),
    });
    // Auto-persist after each utterance
    persistCurrentSession();
  } catch (e) {
    bodyEl.innerHTML = '<span style="color: var(--crimson);">[発言失敗: ' + escapeHtml(e.message) + ']</span>';
    addMemoryEntry('API呼び出し失敗: ' + e.message, 'ERROR');
  }

  scrollFeedToBottom();
  highlightSpeaker(null);
}

function buildDebateContext(currentAgent, round) {
  if (state.transcript.length === 0) {
    return `これは第${round}ラウンドの最初の発言です。あなた(${currentAgent.name})の専門の立場から、このプロジェクトについて最初の見解を述べてください。`;
  }

  // Cost-efficient context: recent 6 utterances + lightweight summary of older
  const RECENT_N = 6;
  let context = '';

  // Find any pending director directives (ALL target) that haven't been responded to
  const recentDirector = state.transcript.slice(-10).filter(t =>
    t.type === 'director' && t.target === 'ALL'
  );

  if (state.transcript.length > RECENT_N) {
    const older = state.transcript.slice(0, -RECENT_N);
    const summary = older.map(t => {
      if (t.type === 'director') return `[進行者の指示] ${t.text.slice(0, 80)}`;
      return `[${t.speaker}] ${t.text.slice(0, 60)}${t.text.length > 60 ? '...' : ''}`;
    }).join(' / ');
    context += `これまでの議論サマリー:\n${summary}\n\n`;
  }

  const recent = state.transcript.slice(-RECENT_N).map(t => {
    if (t.type === 'director') {
      const tgt = t.target === 'ALL' ? '全員へ' : `${t.target}へ`;
      return `★[進行者の指示 / ${tgt}] ${t.text}`;
    }
    return `[${t.speaker}] ${t.text}`;
  }).join('\n\n');
  context += `直近の議論:\n\n${recent}\n\n---\n\n`;

  // Emphasize director directive if present
  if (recentDirector.length > 0) {
    const latest = recentDirector[recentDirector.length - 1];
    context += `★重要: 進行者から全員への指示が出ています:「${latest.text}」\nこの指示を必ず踏まえて発言してください。\n\n`;
  }

  context += `第${round}ラウンドのあなた(${currentAgent.name})の番です。これまでの議論を踏まえ、専門の立場から発言してください。具体的な賛成・反対・追加提案を示すこと。`;

  return context;
}

async function checkConsensus() {
  if (state.transcript.length < 4) return false;
  if (state.stoppedByCost) return true; // forced end

  try {
    const recent = state.transcript.slice(-6).map(t => `[${t.speaker}] ${t.text.slice(0, 200)}`).join('\n\n');
    const system = `議論のファシリテーターとして、以下の議論が結論に十分近づいているか判定してください。出力は必ずJSON: {"consensus": true/false, "reason": "短い理由"}`;
    const result = await callClaudeJSON(
      [{role: 'user', content: '議論:\n' + recent}],
      system,
      {max_tokens: 150, cacheable: false, model: MODEL_LIGHT}
    );
    return result.consensus === true;
  } catch {
    return false;
  }
}

// ============================================
// MESSAGE RENDERING
// ============================================
function addSystemMessage(text) {
  const feed = document.getElementById('debateFeed');
  const el = document.createElement('div');
  el.className = 'message system';
  el.innerHTML = `
    <div class="message-header"><span class="speaker">[ SYSTEM ]</span></div>
    <div class="message-body">${escapeHtml(text)}</div>
  `;
  feed.appendChild(el);
  scrollFeedToBottom();
}

function addRoundMarker(r) {
  const feed = document.getElementById('debateFeed');
  const el = document.createElement('div');
  el.className = 'turn-marker';
  el.textContent = `─── ROUND ${r} ───`;
  feed.appendChild(el);
}

function addAgentMessage(agent, text, round) {
  const feed = document.getElementById('debateFeed');
  const el = document.createElement('div');
  el.className = 'message';
  el.innerHTML = `
    <div class="message-header">
      <span class="speaker" style="color: ${agent.color};">${escapeHtml(agent.name)}</span>
      <span class="speaker-role">// ${escapeHtml(agent.role)}</span>
      <span style="margin-left: auto; color: var(--ink-faint);">R${round} · ${agent.code}</span>
    </div>
    <div class="message-body" style="border-left-color: ${agent.color};">${escapeHtml(text)}</div>
  `;
  feed.appendChild(el);
  return el;
}

function scrollFeedToBottom() {
  const feed = document.getElementById('debateFeed');
  feed.scrollTop = feed.scrollHeight;
}

// ============================================
// CONTROL BUTTONS
// ============================================
function abortDebate() {
  if (!confirm('議論を中断しますか?')) return;
  state.aborted = true;
  hideRoundEndBar();
  addSystemMessage('議論を中断しました');
  document.getElementById('debateStatus').textContent = 'ABORTED';
}

async function detectGap() {
  if (state.transcript.length < 2) {
    showError('議論がまだ少なすぎます');
    return;
  }
  openModal('modalGap');
  const body = document.getElementById('modalGapBody');
  body.innerHTML = '<div style="text-align: center; padding: 40px;"><div style="font-family: \'JetBrains Mono\', monospace; letter-spacing: 0.3em; color: var(--accent);">SCANNING...</div></div>';

  try {
    const recent = state.transcript.slice(-15).map(t => `[${t.speaker}] ${t.text}`).join('\n\n');
    const currentAgents = state.agents.map(a => '- ' + a.name + ' (' + a.role + ')').join('\n');

    const system = `あなたは議論の死角・盲点を検出する分析官です。
現在のスペシャリスト編成と議論ログを見て、議論で見落とされている重要観点や、
追加すべき新たなスペシャリストを提案してください。

出力は必ずJSONのみ:
{
  "gaps": ["見落とされている観点1", "観点2", ...],
  "suggested_agent": {
    "code": "A-XX",
    "name": "新スペシャリスト名",
    "role": "役割",
    "focus": "注力観点"
  }
}`;

    const userMsg = `プロジェクト: ${state.project}\n\n現在のスペシャリスト:\n${currentAgents}\n\n議論ログ:\n${recent}\n\nこの議論の死角を分析してください。`;

    const result = await callClaudeJSON(
      [{role: 'user', content: userMsg}],
      system,
      {max_tokens: 800}
    );

    body.innerHTML = `
      <div style="margin-bottom: 24px;">
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--warning); letter-spacing: 0.2em; margin-bottom: 12px;">◇ 検出された死角</div>
        <ul style="list-style: none; padding: 0;">
          ${result.gaps.map(g => '<li style="padding: 8px 0; border-bottom: 1px dotted var(--border); font-size: 14px; line-height: 1.7;">▸ ' + escapeHtml(g) + '</li>').join('')}
        </ul>
      </div>
      <div style="background: var(--bg-elevated); padding: 20px; border-left: 3px solid var(--signal);">
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--signal); letter-spacing: 0.2em; margin-bottom: 12px;">◆ 推奨追加スペシャリスト</div>
        <div style="font-family: 'Noto Serif JP', serif; font-weight: 700; font-size: 16px; margin-bottom: 6px;">${escapeHtml(result.suggested_agent.name)}</div>
        <div style="color: var(--signal); font-size: 13px; margin-bottom: 8px;">${escapeHtml(result.suggested_agent.role)}</div>
        <div style="font-size: 13px; color: var(--ink-dim); line-height: 1.7; margin-bottom: 16px;">${escapeHtml(result.suggested_agent.focus)}</div>
        <button class="btn primary" onclick='addSuggestedAgent(${JSON.stringify(result.suggested_agent).replace(/'/g, "&apos;")})'>編成に追加して発言させる</button>
      </div>
    `;
  } catch (e) {
    body.innerHTML = '<div style="color: var(--crimson); padding: 20px;">分析失敗: ' + escapeHtml(e.message) + '</div>';
  }
}

async function addSuggestedAgent(suggested) {
  closeModal('modalGap');
  const newAgent = {
    ...suggested,
    code: 'A-' + String(state.agents.length + 1).padStart(2, '0'),
    color: AGENT_COLORS[state.agents.length % AGENT_COLORS.length],
  };
  state.agents.push(newAgent);
  renderSidebar();
  addSystemMessage(`新スペシャリスト「${newAgent.name}」が議論に参加します`);
  state.round++;
  addRoundMarker(state.round + ' (追加投入)');
  await agentSpeak(newAgent, state.round);
}

function showFullLog() {
  const body = document.getElementById('modalLogBody');
  if (state.transcript.length === 0) {
    body.innerHTML = '<div style="text-align: center; color: var(--ink-faint); padding: 40px;">まだ発言がありません</div>';
  } else {
    body.innerHTML = state.transcript.map(t => `
      <div style="margin-bottom: 20px; padding-bottom: 16px; border-bottom: 1px dotted var(--border);">
        <div style="font-family: 'JetBrains Mono', monospace; font-size: 11px; color: var(--accent); margin-bottom: 6px;">
          R${t.round} · ${escapeHtml(t.code)} · ${escapeHtml(t.speaker)} <span style="color: var(--signal);">// ${escapeHtml(t.role)}</span>
        </div>
        <div style="font-size: 14px; line-height: 1.8; padding-left: 12px; border-left: 2px solid var(--border);">${escapeHtml(t.text)}</div>
      </div>
    `).join('');
  }
  openModal('modalLog');
}

// ============================================
// STAGE 3 → 4: CONCLUSION
// ============================================
async function concludeDebate() {
  if (state.transcript.length < 2) {
    showError('議論がまだ少なすぎます');
    return;
  }
  state.aborted = true;
  hideRoundEndBar();
  switchStage('conclusion');
  document.getElementById('conclusionLoading').style.display = 'block';
  document.getElementById('conclusionContent').style.display = 'none';

  try {
    const fullLog = state.transcript.map(t =>
      `[R${t.round}][${t.speaker}/${t.role}] ${t.text}`
    ).join('\n\n');

    const memoryContext = getMemoryContext();

    const system = `あなたは作戦会議の議事録担当・サマライザーです。
議論ログを分析し、結論・ポイント・懸念事項・ロードマップを抽出してください。
${memoryContext}

出力は必ず以下のJSONのみ(他のテキスト一切なし):
{
  "conclusion": "最終的に導き出された結論(200〜400字)",
  "key_points": "結論に至った重要なポイント(箇条書きで4〜6点)",
  "concerns": "解消されていない懸念事項・リスク(箇条書きで2〜5点)",
  "strong_points": "各スペシャリストの強い主張(箇条書き、誰が何を主張したか)",
  "roadmap": [
    {"phase": "Phase 1", "title": "マイルストーン名", "description": "やることの詳細", "duration": "目安期間"},
    ...4〜7個のマイルストーン
  ]
}`;

    const userMsg = `プロジェクト:\n${state.project}\n\nゴール:\n${state.goal || '(未設定)'}\n\n議論ログ:\n${fullLog}\n\n上記の議論をもとに、結論とロードマップを抽出してください。`;

    const result = await callClaudeJSON(
      [{role: 'user', content: userMsg}],
      system,
      {max_tokens: 3000}
    );

    state.conclusion = result;
    state.isCompleted = true;
    persistCurrentSession();

    document.getElementById('finalConclusion').textContent = result.conclusion;
    document.getElementById('keyPoints').textContent = result.key_points;
    document.getElementById('concerns').textContent = result.concerns;
    document.getElementById('strongPoints').textContent = result.strong_points;

    const roadmapEl = document.getElementById('roadmapList');
    roadmapEl.innerHTML = result.roadmap.map((ms, i) => `
      <div class="milestone">
        <div class="ms-tag">${escapeHtml(ms.phase || 'PHASE ' + (i+1))}<br><span style="color: var(--ink-faint); font-size: 10px;">${escapeHtml(ms.duration || '')}</span></div>
        <div class="ms-content">
          <h5>${escapeHtml(ms.title)}</h5>
          <p>${escapeHtml(ms.description)}</p>
        </div>
      </div>
    `).join('');

    document.getElementById('conclusionLoading').style.display = 'none';
    document.getElementById('conclusionContent').style.display = 'block';
  } catch (e) {
    document.getElementById('conclusionLoading').innerHTML =
      '<div style="color: var(--crimson);">要約失敗: ' + escapeHtml(e.message) + '</div>';
    addMemoryEntry('結論生成失敗: ' + e.message, 'ERROR');
  }
}

// ============================================
// DOWNLOAD
// ============================================
function downloadSummary() {
  if (!state.conclusion) return;
  generateSummaryTxt({
    id: state.sessionStart,
    project: state.project,
    goal: state.goal,
    agents: state.agents,
    transcript: state.transcript,
    round: state.round,
    conclusion: state.conclusion,
  });
}

function generateSummaryTxt(s) {
  const c = s.conclusion;
  const now = formatJST();
  const txt = `================================================================
  作戦会議 議論サマリー
  WAR ROOM - Mission Summary
================================================================

セッションID  : ${s.id}
日時          : ${now}
参加スペシャリスト: ${(s.agents || []).length}名
発言数        : ${(s.transcript || []).length}回
ラウンド数    : ${s.round || 0}

================================================================
■ プロジェクト
================================================================
${s.project || ''}

${s.goal ? '■ ゴール\n' + s.goal + '\n' : ''}
================================================================
◆ 結論
================================================================
${c.conclusion}

================================================================
◆ 結論に至ったポイント
================================================================
${c.key_points}

================================================================
◇ 残された懸念事項 / リスク
================================================================
${c.concerns}

================================================================
◇ 各スペシャリストの強い主張
================================================================
${c.strong_points}

================================================================
■ 参加スペシャリスト
================================================================
${(s.agents || []).map(a => `[${a.code}] ${a.name}\n  役割: ${a.role}\n  注力: ${a.focus}`).join('\n\n')}

================================================================
■ 議論全文
================================================================
${(s.transcript || []).map(t => `\n--- R${t.round} | ${t.speaker} (${t.role}) ---\n${t.text}`).join('\n')}

================================================================
End of Document
================================================================
`;
  downloadTxt(txt, `warroom_summary_${s.id}.txt`);
}

function downloadRoadmap() {
  if (!state.conclusion) return;
  generateRoadmapTxt({
    id: state.sessionStart,
    project: state.project,
    goal: state.goal,
    conclusion: state.conclusion,
  });
}

function generateRoadmapTxt(s) {
  const c = s.conclusion;
  const now = formatJST();
  const txt = `================================================================
  プロジェクト ロードマップ
  WAR ROOM - Roadmap to Goal
================================================================

セッションID : ${s.id}
日時         : ${now}

================================================================
■ プロジェクト
================================================================
${s.project || ''}

${s.goal ? '■ ゴール\n' + s.goal + '\n' : ''}
================================================================
■ 結論
================================================================
${c.conclusion}

================================================================
■ マイルストーン
================================================================
${(c.roadmap || []).map((ms, i) =>
  `\n[${ms.phase || 'PHASE ' + (i+1)}] ${ms.title}${ms.duration ? ' (' + ms.duration + ')' : ''}\n${'-'.repeat(60)}\n${ms.description}`
).join('\n')}

================================================================
■ 留意事項(懸念から)
================================================================
${c.concerns}

================================================================
End of Document
================================================================
`;
  downloadTxt(txt, `warroom_roadmap_${s.id}.txt`);
}

function downloadTxt(text, filename) {
  // BOM を付けて Windows のメモ帳でも文字化けしないように
  const blob = new Blob(['\ufeff' + text], {type: 'text/plain;charset=utf-8'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  a.click();
  URL.revokeObjectURL(url);
}

function logLearning() {
  if (!state.conclusion) return;
  const summary = `[${state.project.slice(0, 50)}...] 結論: ${state.conclusion.conclusion.slice(0, 100)}... | 懸念: ${state.conclusion.concerns.slice(0, 100)}`;
  addMemoryEntry(summary, 'SESSION');
  showError('教訓を記録に追加しました');
}

// ============================================
// MODAL UTIL
// ============================================
function openModal(id) {
  document.getElementById(id).classList.add('active');
}
function closeModal(id) {
  document.getElementById(id).classList.remove('active');
}
window.closeModal = closeModal;
window.removeAgent = removeAgent;
window.addSuggestedAgent = addSuggestedAgent;

// ============================================
// UTIL
// ============================================
function escapeHtml(str) {
  if (str == null) return '';
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#39;');
}

// Format date as Japan local time, e.g. "2026-05-31 13:04 JST"
function formatJST(d) {
  d = d || new Date();
  const f = new Intl.DateTimeFormat('ja-JP', {
    year: 'numeric', month: '2-digit', day: '2-digit',
    hour: '2-digit', minute: '2-digit',
    hour12: false,
    timeZone: 'Asia/Tokyo',
  });
  const parts = {};
  for (const p of f.formatToParts(d)) parts[p.type] = p.value;
  return `${parts.year}-${parts.month}-${parts.day} ${parts.hour}:${parts.minute} JST`;
}

// ============================================
// GO
// ============================================
init();

// Save session on page unload
window.addEventListener('beforeunload', () => {
  if (state.sessionStart && state.transcript.length > 0) {
    persistCurrentSession();
  }
});
</script>
</body>
</html>
