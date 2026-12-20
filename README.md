# TweenSlopHeadBob.github.io
IDK
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tweenslop Head Bop Studio</title>
  <style>
    :root {
      --bg: #0f111a;
      --panel: #191c2b;
      --panel-border: #2a2f47;
      --accent: #ff2a85;
      --accent-2: #00f0ff;
      --text: #f3f5ff;
      --muted: #98a0c0;
      --danger: #ff4d4d;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 24px;
      background: var(--panel);
      border-bottom: 1px solid var(--panel-border);
      flex-wrap: wrap;
      gap: 12px;
    }

    header h1 {
      margin: 0;
      font-size: 1.25rem;
      letter-spacing: 0.5px;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .header-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    button {
      background: #252a40;
      color: var(--text);
      border: 1px solid var(--panel-border);
      padding: 8px 14px;
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      font-size: 0.85rem;
      transition: transform 0.08s ease, background 0.15s ease;
    }

    button:hover {
      background: #303754;
    }

    button:active {
      transform: scale(0.97);
    }

    button.primary {
      background: var(--accent);
      border-color: var(--accent);
      color: #fff;
    }

    button.primary:hover {
      background: #e01e72;
    }

    button.danger {
      background: rgba(255, 77, 77, 0.15);
      border-color: rgba(255, 77, 77, 0.4);
      color: #ff8080;
    }

    button.danger:hover {
      background: rgba(255, 77, 77, 0.28);
    }

    .workspace {
      display: grid;
      grid-template-columns: 1fr 370px;
      flex: 1;
      min-height: 0;
    }

    @media (max-width: 900px) {
      .workspace {
        grid-template-columns: 1fr;
      }
    }

    .stage-wrapper {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      position: relative;
      background: radial-gradient(circle at center, #1b1f33 0%, #0b0d14 100%);
    }

    canvas {
      background: #141726;
      border: 2px solid var(--panel-border);
      border-radius: 16px;
      max-width: 100%;
      max-height: 75vh;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
    }

    .controls {
      background: var(--panel);
      border-left: 1px solid var(--panel-border);
      padding: 18px;
      overflow-y: auto;
      max-height: calc(100vh - 60px);
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    @media (max-width: 900px) {
      .controls {
        max-height: none;
        border-left: none;
        border-top: 1px solid var(--panel-border);
      }
    }

    .card {
      background: #131624;
      border: 1px solid var(--panel-border);
      border-radius: 12px;
      padding: 14px;
    }

    .card h2 {
      margin: 0 0 12px 0;
      font-size: 0.9rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--accent-2);
    }

    .upload-row {
      display: flex;
      gap: 8px;
      align-items: center;
      margin-bottom: 10px;
    }

    .upload-row:last-child {
      margin-bottom: 0;
    }

    .file-label {
      flex: 1;
      display: inline-block;
      background: #23283d;
      border: 1px dashed #444d75;
      padding: 8px 12px;
      border-radius: 8px;
      text-align: center;
      font-size: 0.85rem;
      cursor: pointer;
      font-weight: 600;
    }

    .file-label:hover {
      border-color: var(--accent-2);
    }

    input[type="file"] {
      display: none;
    }

    .slider-group {
      margin-bottom: 11px;
    }

    .slider-group:last-child {
      margin-bottom: 0;
    }

    .slider-header {
      display: flex;
      justify-content: space-between;
      font-size: 0.82rem;
      margin-bottom: 4px;
      color: var(--muted);
    }

    .slider-header span:last-child {
      color: var(--text);
      font-variant-numeric: tabular-nums;
      font-weight: 600;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .toggle-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      font-size: 0.85rem;
    }

    .trail-panel {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px solid var(--panel-border);
      display: none;
      flex-direction: column;
      gap: 10px;
    }

    .trail-panel.open {
      display: flex;
    }

    select, input[type="color"] {
      background: #23283d;
      color: var(--text);
      border: 1px solid var(--panel-border);
      border-radius: 6px;
      padding: 5px 8px;
    }
  </style>
</head>
<body>
  <header>
    <h1>⚡ TWEENSLOP HEAD BOP STUDIO</h1>
    <div class="header-actions">
      <button id="playBtn" class="primary">⏸ Pause</button>
      <button id="audioBtn">🔇 Beat: Off</button>
      <button id="trailToggleBtn">🌈 Custom Trail</button>
      <button id="resetBtn" class="danger">↺ Reset All</button>
    </div>
  </header>

  <main class="workspace">
    <section class="stage-wrapper">
      <canvas id="stage" width="640" height="640"></canvas>
    </section>

    <aside class="controls">
      <div class="card">
        <h2>Character Assets</h2>
        <div class="upload-row">
          <label class="file-label">
            📤 Upload Head
            <input type="file" id="headUpload" accept="image/*" />
          </label>
          <button id="removeHeadBtn" class="danger">Remove</button>
        </div>
        <div class="upload-row">
          <label class="file-label">
            👕 Upload Body
            <input type="file" id="bodyUpload" accept="image/*" />
          </label>
          <button id="removeBodyBtn" class="danger">Remove</button>
        </div>
      </div>

      <div class="card" id="trailCard">
        <h2>Trail & Chaos Settings</h2>
        <div class="toggle-row">
          <span>Enable Motion Trail</span>
          <input type="checkbox" id="trailEnabled" checked />
        </div>
        <div class="toggle-row">
          <span>Beat Background Flash</span>
          <input type="checkbox" id="flashEnabled" checked />
        </div>
        <div id="trailPanel" class="trail-panel open">
          <div class="toggle-row">
            <span>Trail Style</span>
            <select id="trailMode">
              <option value="rainbow">6-Stripe Rainbow</option>
              <option value="solid">Custom Solid Color</option>
              <option value="ghost">Character Echo</option>
              <option value="sprite">Custom Trail Image</option>
            </select>
          </div>
          <div class="toggle-row" id="colorPickerRow" style="display:none;">
            <span>Trail Color</span>
            <input type="color" id="trailColor" value="#00f0ff" />
          </div>
          <div class="upload-row" id="trailSpriteRow" style="display:none;">
            <label class="file-label">
              ✨ Upload Trail Sprite
              <input type="file" id="trailSpriteUpload" accept="image/*" />
            </label>
            <button id="removeTrailSpriteBtn" class="danger">Remove</button>
          </div>
          <div class="slider-group">
            <div class="slider-header"><span>Trail Length</span><span id="trailLenVal">14</span></div>
            <input type="range" id="trailLen" min="4" max="30" value="14" />
          </div>
        </div>
      </div>

      <div class="card">
        <h2>Head & Short Neck Hinge</h2>
        <div class="slider-group">
          <div class="slider-header"><span>BPM (Tempo)</span><span id="bpmVal">130</span></div>
          <input type="range" id="bpm" min="70" max="190" value="130" />
        </div>
        <div class="slider-group">
          <div class="slider-header"><span>Head Tilt Angle</span><span id="tiltVal">26°</span></div>
          <input type="range" id="tilt" min="0" max="55" value="26" />
        </div>
        <div class="slider-group">
          <div class="slider-header"><span>Head Squash & Stretch</span><span id="headSquashVal">0.32</span></div>
          <input type="range" id="headSquash" min="0" max="0.7" step="0.02" value="0.32" />
        </div>
        <div class="slider-group">
          <div class="slider-header"><span>Short Neck Overlap</span><span id="neckOverlapVal">28px</span></div>
          <input type="range" id="neckOverlap" min="-20" max="80" value="28" />
        </div>
        <div class="slider-group">
          <div class="slider-header"><span>Head Scale</span><span id="headScaleVal">1.00x</span></div>
          <input type="range" id="headScale" min="0.4" max="1.8" step="0.05" value="1.0" />
        </div>
      </div>

      <div class="card">
        <h2>Body Motion Sync</h2>
        <div class="slider-group">
          <div class="slider-header"><span>Body Bounce</span><span id="bodyBounceVal">24px</span></div>
          <input type="range" id="bodyBounce" min="0" max="70" value="24" />
        </div>
        <div class="slider-group">
          <div class="slider-header"><span>Body Sway</span><span id="bodySwayVal">14px</span></div>
          <input type="range" id="bodySway" min="0" max="50" value="14" />
        </div>
        <div class="slider-group">
          <div class="slider-header"><span>Body Squash</span><span id="bodySquashVal">0.16</span></div>
