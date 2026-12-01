<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HVAC 暖通空调与防排烟综合计算小程序</title>
  <style>
    :root {
      --primary-color: #1677ff;
      --bg-color: #f5f7fa;
      --card-bg: #ffffff;
      --text-main: #262626;
      --text-muted: #595959;
      --border-color: #d9d9d9;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-main);
      padding: 20px;
      line-height: 1.5;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      background: var(--card-bg);
      border-radius: 12px;
      box-shadow: 0 4px 16px rgba(0,0,0,0.08);
      padding: 28px;
    }

    h1 {
      text-align: center;
      font-size: 24px;
      margin-bottom: 24px;
      color: #1f2329;
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      border-bottom: 2px solid #e5e6eb;
      margin-bottom: 24px;
    }

    .tab-btn {
      padding: 10px 20px;
      font-size: 15px;
      font-weight: 600;
      background: none;
      border: none;
      cursor: pointer;
      color: var(--text-muted);
      border-bottom: 2px solid transparent;
      margin-bottom: -2px;
      transition: all 0.2s;
    }

    .tab-btn.active {
      color: var(--primary-color);
      border-bottom-color: var(--primary-color);
    }

    .tab-content {
      display: none;
    }

    .tab-content.active {
      display: block;
    }

    .section-title {
      font-size: 15px;
      font-weight: bold;
      color: var(--primary-color);
      margin: 16px 0 10px 0;
      padding-left: 8px;
      border-left: 4px solid var(--primary-color);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
      margin-bottom: 16px;
    }

    .form-group {
      display: flex;
      flex-direction: column;
    }

    .form-group label {
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 6px;
      color: #333;
    }

    .form-group input, .form-group select {
      padding: 9px 12px;
      border: 1px solid var(--border-color);
      border-radius: 6px;
      font-size: 14px;
      outline: none;
      transition: border-color 0.2s;
    }

    .form-group input:focus, .form-group select:focus {
      border-color: var(--primary-color);
    }

    .btn-submit {
      width: 100%;
      background: var(--primary-color);
      color: #fff;
      border: none;
      padding: 12px;
      border-radius: 6px;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
      margin-top: 10px;
    }

    .btn-submit:hover {
      background: #0958d9;
    }

    .result-card {
      margin-top: 24px;
      padding: 20px;
      background-color: #fafafa;
      border: 1px solid #f0f0f0;
      border-radius: 8px;
    }

    .result-card h2 {
      font-size: 16px;
      border-bottom: 1px solid #e8e8e8;
      padding-bottom: 10px;
      margin-bottom: 16px;
      color: #1f2329;
    }

    .result-item {
      margin-bottom: 10px;
      font-size: 14px;
    }

    .result-item span.highlight {
      color: #d9363e;
      font-weight: bold;
    }

    .result-item span.highlight-blue {
      color: var(--primary-color);
      font-weight: bold;
    }

    .status-badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 4px;
      font-size: 12px;
      font-weight: bold;
      margin-left: 8px;
    }

    .status-pass {
      background-color: #f6ffed;
      color: #52c41a;
      border: 1px solid #b7eb8f;
    }

    .status-warn {
      background-color: #fff2e8;
      color: #fa541c;
      border: 1px solid #ffbb96;
    }

    .notice-box {
      margin-top: 16px;
      padding: 12px;
      background-color: #fffbe6;
      border: 1px solid #ffe58f;
      border-radius: 6px;
      font-size: 13px;
      color: #8c6b00;
    }

    .notice-box ul {
      margin-left: 18px;
      margin-top: 6px;
    }

    .notice-box li {
      margin-bottom: 4px;
    }

    .formula-box {
      margin-top: 12px;
      padding: 10px 12px;
      background-color: #f0f7ff;
      border: 1px solid #d6e4ff;
      border-radius: 6px;
      font-size: 12px;
      color: #1d4ed8;
      line-height: 1.8;
    }

    .formula-box strong {
      color: #1d39c4;
    }

    .nat-hint {
      font-size: 12px;
      color: var(--text-muted);
      margin-top: -6px;
      margin-bottom: 10px;
    }

    .win-table-wrap {
      overflow-x: auto;
      margin: 8px 0 12px;
    }

    .win-table {
      width: 100%;
      min-width: 760px;
      border-collapse: collapse;
      font-size: 12px;
    }

    .win-table th, .win-table td {
      border: 1px solid var(--border-color);
      padding: 5px 6px;
      text-align: center;
      vertical-align: middle;
    }

    .win-table th {
      background: #f0f7ff;
      color: #1d4ed8;
      font-weight: 600;
      white-space: nowrap;
    }

    .win-in {
      width: 100%;
      min-width: 60px;
      padding: 4px 5px;
      border: 1px solid var(--border-color);
      border-radius: 4px;
      font-size: 12px;
      text-align: center;
      box-sizing: border-box;
    }

    .win-eff-ok { color: #389e0d; font-weight: 600; }
    .win-eff-warn { color: #d9363e; font-weight: 600; }

    .win-del {
      border: none;
      background: #fff1f0;
      color: #d9363e;
      border-radius: 4px;
      cursor: pointer;
      padding: 3px 8px;
      font-size: 13px;
    }

    .win-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin: 8px 0 12px;
    }

    .win-actions button {
      padding: 7px 14px;
      font-size: 13px;
      border: 1px solid var(--primary-color);
      background: #fff;
      color: var(--primary-color);
      border-radius: 6px;
      cursor: pointer;
    }

    .win-actions button:hover { background: #e6f0ff; }

    .win-quick {
      font-size: 12px;
      color: var(--text-muted);
      background: #f7f9fc;
      border: 1px solid #e5e6eb;
      border-radius: 6px;
      padding: 8px 12px;
      line-height: 1.9;
    }

    .win-quick strong { color: #1d39c4; }

    .win-check { margin: 14px 0; font-size: 12px; }

    .win-check .win-crow {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      padding: 5px 8px;
      border-bottom: 1px dashed #e5e6eb;
    }

    .win-check .win-crow span { min-width: 90px; }
    .win-crow.good { background: #f6ffed; }
    .win-crow.warn { background: #fff7e6; }
    .win-crow.bad  { background: #fff1f0; }

    .nat-concl { margin: 14px 0 18px; border: 1px solid #adc6ff; border-radius: 8px;
      padding: 10px 14px; background: #f0f5ff; font-size: 13px; line-height: 1.75; }
    .nat-concl .ct { font-weight: 700; color: #1d39c4; font-size: 14px; margin-bottom: 6px; }
    .nat-concl .crow { display: flex; gap: 12px; flex-wrap: wrap; padding: 5px 8px;
      border-bottom: 1px dashed #d6e4ff; }
    .nat-concl .crow span { min-width: 100px; }
    .nat-concl .crow.good { background: #f6ffed; }
    .nat-concl .crow.warn { background: #fff7e6; }
    .nat-concl .crow.bad  { background: #fff1f0; }
    .nat-concl .crow.need { background: #fff7e6; }
    .nat-concl strong { color: #1d39c4; }
  </style>
</head>
<body>

<div class="container">
  <h1>HVAC 暖通空调与防排烟综合计算小程序</h1>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('hvac')">空调冷量/风量负荷及管径计算</button>
    <button class="tab-btn" onclick="switchTab('smoke')">排烟风管与风口尺寸校核与选型</button>
    <button class="tab-btn" onclick="switchTab('natural')">自然排烟计算（窗户明细）</button>
    <button class="tab-btn" onclick="switchTab('cooling')">根据冷量选选风管与水/冷媒管径</button>
  </div>

  <!-- 选项卡 1：暖通负荷及水/冷媒管径计算 -->
  <div id="hvac" class="tab-content active">
    <div class="form-grid">
      <div class="form-group">
        <label>建筑/房间面积 (m²):</label>
        <input type="number" id="hvacArea" value="300" placeholder="请输入面积">
      </div>
      <div class="form-group">
        <label>房间类型 (预设冷指标 W/m²):</label>
        <select id="roomType" onchange="updateCustomLoad()">
          <option value="150">普通办公室 (150 W/m²)</option>
          <option value="200">商业商场/商铺 (200 W/m²)</option>
          <option value="250">餐厅/宴会厅 (250 W/m²)</option>
          <option value="300">数据中心/机房 (300 W/m²)</option>
          <option value="custom" selected>-- 自定义冷负荷指标 --</option>
        </select>
      </div>
      <div class="form-group">
        <label>冷负荷指标 (W/m²):</label>
        <input type="number" id="customLoad" value="350">
      </div>
    </div>
    <button class="btn-submit" onclick="calcHVAC()">一键计算空调负荷及管径建议</button>

    <div class="result-card" id="hvacResult" style="display:none;">
      <h2>一、空调负荷计算结果</h2>
      <div class="result-item">设计总冷量: <span class="highlight" id="totalCooling">0</span> kW</div>
      <div class="result-item">空调总匹数建议: <span class="highlight-blue" id="totalHP">0</span> 匹 (HP)</div>
      <div class="result-item">全空气系统风量建议: <span class="highlight" id="airVolume">0</span> m³/h</div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>二、水系统管径建议 (水系统机组)</h2>
      <div class="result-item">冷冻水流量 (温差 5℃): <span id="chilledWaterFlow">0</span> m³/h</div>
      <div class="result-item">冷冻水管径建议: <span class="highlight-blue" id="chilledWaterPipe">--</span> (控制流速 &le; 1.5 m/s)</div>
      
      <div class="result-item" style="margin-top:8px;">冷却水流量 (温差 5℃，含热回收): <span id="coolingWaterFlow">0</span> m³/h</div>
      <div class="result-item">冷却水管径建议: <span class="highlight-blue" id="coolingWaterPipe">--</span> (控制流速 &le; 2.0 m/s)</div>

      <div class="result-item" style="margin-top:8px;">冷凝水管径建议: <span class="highlight" id="condensatePipe">--</span> (按冷量及无压坡度排水推荐)</div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>三、冷媒铜管管径建议 (VRF氟系统机组)</h2>
      <div class="result-item">冷媒气管建议 (低压管): <span class="highlight-blue" id="refrigGasPipe">--</span></div>
      <div class="result-item">冷媒液管建议 (高压管): <span class="highlight-blue" id="refrigLiquidPipe">--</span></div>
    </div>
  </div>

  <!-- 选项卡 2：防排烟管道与风口尺寸全面选型 (保持不变) -->
  <div id="smoke" class="tab-content">
    
    <div class="section-title">1. 防烟分区及基本参数</div>
    <div class="form-grid">
      <div class="form-group">
        <label>防烟分区面积 (m²):</label>
        <input type="number" id="smokeArea" value="400">
      </div>
      <div class="form-group">
        <label>空间净高 H (m):</label>
        <input type="number" id="spaceHeight" value="3.8" step="0.1">
      </div>
      <div class="form-group">
        <label>自动灭火系统（喷淋）:</label>
        <select id="hasSprinkler">
          <option value="yes" selected>有喷淋 (烟层薄，单口风量需控制)</option>
          <option value="no">无喷淋</option>
        </select>
      </div>
    </div>

    <div class="section-title">2. 排烟风口尺寸及数量设置</div>
    <div class="form-grid">
      <div class="form-group">
        <label>风口尺寸设置模式:</label>
        <select id="portSizeMode" onchange="togglePortInput()">
          <option value="manual" selected>手动自定义排烟风口尺寸</option>
          <option value="auto">系统自动推荐标准尺寸</option>
        </select>
      </div>
      <div class="form-group" id="portCustomWidthGroup">
        <label>自定义风口宽度 W (mm):</label>
        <input type="number" id="portWidth" value="1000" step="50">
      </div>
      <div class="form-group" id="portCustomHeightGroup">
        <label>自定义风口高度 H (mm):</label>
        <input type="number" id="portHeight" value="630" step="50">
      </div>
      <div class="form-group">
        <label>有效开孔率 (%):</label>
        <input type="number" id="openRatio" value="75" min="50" max="100">
      </div>
    </div>

    <div class="section-title">3. 排烟管道/风管尺寸设置</div>
    <div class="form-grid">
      <div class="form-group">
        <label>风管尺寸设置模式:</label>
        <select id="ductSizeMode" onchange="toggleDuctInput()">
          <option value="manual" selected>手动填写风管尺寸 (宽×高)</option>
          <option value="auto">自动计算风管推荐尺寸</option>
        </select>
      </div>
      <div class="form-group" id="ductWidthGroup">
        <label>排烟风管宽度 A (mm):</label>
        <input type="number" id="ductWidth" value="1250" step="50">
      </div>
      <div class="form-group" id="ductHeightGroup">
        <label>排烟风管高度 B (mm):</label>
        <input type="number" id="ductHeight" value="500" step="50">
      </div>
    </div>

    <button class="btn-submit" onclick="calcSmoke()">一键校核排烟风管与风口计算</button>

    <div class="result-card" id="smokeResult" style="display:none;">
      <h2>二、排烟系统风管与风口校核结果</h2>
      <div class="result-item">防烟分区最小总排烟量: <span class="highlight" id="totalSmokeVol">0</span> m³/h</div>
      <div class="result-item">单口防“吸穿”最大允许排烟量 (Q_max): <span class="highlight-blue" id="qMaxLimit">0</span> m³/h</div>
      <div class="result-item">设计所需排烟风口最少数量: <span class="highlight" id="minPortCount">0</span> 个</div>
      
      <hr style="margin:12px 0; border:0; border-top:1px dashed #d9d9d9;">

      <div class="result-item">
        <strong>风口尺寸与风速校验:</strong> 
        <span id="portSizeDisplay">--</span>
        <span id="portVelocityBadge" class="status-badge">--</span>
      </div>
      <div class="result-item">单风口计算过风风速: <span class="highlight-blue" id="portVelocity">0</span> m/s (规范要求 &le; 10 m/s)</div>

      <hr style="margin:12px 0; border:0; border-top:1px dashed #d9d9d9;">

      <div class="result-item">
        <strong>排烟风管尺寸与风速校验:</strong> 
        <span id="ductSizeDisplay">--</span>
        <span id="ductVelocityBadge" class="status-badge">--</span>
      </div>
      <div class="result-item">排烟管道实际截面风速: <span class="highlight" id="ductVelocity">0</span> m/s (规范要求: 金属风管 &le; 20 m/s，非金属 &le; 15 m/s)</div>

      <div class="notice-box">
        <strong>⚠️ 距墙门及布局规范复核提示：</strong>
        <ul>
          <li><strong>距安全出口距离：</strong> 排烟口边缘与疏散门洞边缘的水平距离<span style="color:#d9363e;font-weight:bold;">不得小于 1.5m</span>。</li>
          <li><strong>防烟分区服务半径：</strong> 排烟口最远点距防烟分区边缘任意一点水平距离<span style="color:#d9363e;font-weight:bold;">不应大于 30m</span>。</li>
          <li><strong>墙面安装高度：</strong> 若采用墙面排烟口，其上边缘距室内地坪高度<span style="color:#d9363e;font-weight:bold;">不应小于 2.0m</span>。</li>
        </ul>
      </div>
    </div>

  </div>

  <!-- 选项卡 2b：自然排烟计算（独立页签，窗户明细 + 双口径校核） -->
  <div id="natural" class="tab-content">
    <div class="section-title">自然排烟计算（GB 51251-2017）</div>
    <div class="nat-hint">与「排烟风管与风口尺寸校核与选型」页签的机械排烟相互独立；同一防烟分区应采用同一种排烟方式（4.1.2）。两种口径可切换，结果均需按规范全文复核。</div>

    <div class="section-title">1. 现有窗户明细（数量 / 尺寸 / 窗底距地高度）</div>
    <div class="nat-hint">逐行录入已有或拟设的自然排烟窗，同一规格可用「数量」合并。<strong>距地高度指窗底距室内地面标高</strong>，用于按 4.3.3 判定是否位于储烟仓以内。修改后点「一键计算」生效；输入过程只更新汇总、不重绘表格。</div>
    <div class="win-table-wrap">
      <table class="win-table">
        <thead><tr><th>#</th><th>净宽 W<br>(mm)</th><th>净高 Hw<br>(mm)</th><th>窗底距地 z<br>(m)</th><th>开启形式<br>(4.3.5)</th><th>开启角 θ<br>(°)</th><th>系数 η</th><th>数量 n<br>(樘)</th><th>可计入有效<br>面积 (m²)</th><th>操作</th></tr></thead>
        <tbody id="natWinBody"></tbody>
      </table>
    </div>
    <div class="win-actions">
      <button type="button" onclick="addNatWindowRow()">+ 添加窗户</button>
      <button type="button" onclick="cloneNatWindowRow()">复制末行规格新增一行</button>
      <button type="button" onclick="initNatWindows()">恢复示例（3 行）</button>
    </div>
    <div class="win-quick" id="natWinQuick"></div>

    <div class="section-title">2. 计算口径与场所参数</div>
    <div class="form-grid">
      <div class="form-group">
        <label>计算模式:</label>
        <select id="natMode" onchange="toggleNatMode()">
          <option value="area" selected>模式 A · 面积法简易校核（净高 ≤ 6m）</option>
          <option value="plume">模式 B · 烟羽流法（4.6.6~4.6.13）</option>
        </select>
      </div>
    </div>

    <!-- 模式 A：面积法简易校核 -->
    <div id="natAreaPanel">
      <div class="form-grid">
        <div class="form-group">
          <label>排烟场所面积 A (m²):</label>
          <input type="number" id="natArea" value="400" min="1">
        </div>
        <div class="form-group">
          <label>空间净高 H (m):</label>
          <input type="number" id="natHeight" value="3.8" step="0.1" min="1">
        </div>
        <div class="form-group">
          <label>场所类型（所需面积比例）:</label>
          <select id="natPlaceType" onchange="toggleNatRatio()">
            <option value="room" selected>房间 / 走道 / 回廊（2%，4.6.3-1、-4）</option>
            <option value="atrium">中庭 / 高大空间 ≤12m（5%，工程惯例）</option>
            <option value="custom">自定义比例</option>
          </select>
        </div>
        <div class="form-group" id="natCustomRatioGroup" style="display:none;">
          <label>自定义所需面积比例 (%):</label>
          <input type="number" id="natCustomRatio" value="2" step="0.1" min="0.1">
        </div>
        <div class="nat-hint" style="grid-column:1/-1;">窗户尺寸、数量与开启参数一律在上方「1. 现有窗户明细」逐行录入，本节不再重复设置任何窗户输入；所需有效面积与增窗需求均由上方明细自动汇总，见下方结果区「结论与需求」。</div>
        <div class="form-group">
          <label>最远点至最近排烟窗水平距离 L (m):</label>
          <input type="number" id="natFarDist" value="20" step="0.5" min="0">
        </div>
      </div>
    </div>

    <!-- 模式 B：烟羽流法 -->
    <div id="natPlumePanel" style="display:none;">
      <div class="form-grid">
        <div class="form-group">
          <label>空间净高 H (m):</label>
          <input type="number" id="natPlumeH" value="9" step="0.1" min="1">
        </div>
        <div class="form-group">
          <label>防烟分区面积 A (m²):</label>
          <input type="number" id="natPlumeArea" value="400" min="1">
        </div>
        <div class="form-group">
          <label>场所 / 喷淋（决定表 4.6.3 侧窗风速）:</label>
          <select id="natPlumeCase" onchange="syncNatCase()">
            <option value="office_no">办公室 / 学校 · 无喷淋（v=0.94）</option>
            <option value="office_yes" selected>办公室 / 学校 · 有喷淋（v=0.64）</option>
            <option value="shop_no">商店 / 展览厅 · 无喷淋（v=1.06）</option>
            <option value="shop_yes">商店 / 展览厅 · 有喷淋（v=0.78）</option>
            <option value="custom">自定义风速</option>
          </select>
        </div>
        <div class="form-group">
          <label>火灾热释放速率 Q (kW，按表 4.6.7 取值):</label>
          <input type="number" id="natQ" value="1500" step="100" min="1">
        </div>
        <div class="form-group">
          <label>燃料面至烟层底部高度 Z (m，留空按 Hq 自动取):</label>
          <input type="number" id="natZ" placeholder="留空 = 最小清晰高度 Hq" step="0.1" min="0.1">
        </div>
        <div class="form-group">
          <label>侧窗自然排烟口处风速 v (m/s):</label>
          <input type="number" id="natWindV" value="0.64" step="0.01" min="0.01">
        </div>
        <div class="form-group">
          <label>是否顶开窗（风速按侧窗 1.4 倍，4.6.3 注 2）:</label>
          <select id="natTopVent">
            <option value="no" selected>侧窗（v 原值）</option>
            <option value="yes">顶部排烟窗（v × 1.4）</option>
          </select>
        </div>
      </div>
    </div>

    <button class="btn-submit" onclick="calcNaturalSmoke()">一键计算自然排烟</button>

    <div class="result-card" id="natResult" style="display:none;">
      <h2>自然排烟计算结果（<span id="natModeLabel">模式 A · 面积法</span>）</h2>

      <div class="nat-concl" id="natConclusion"></div>

      <div id="natAreaRows">
        <div class="result-item">所需有效排烟面积 A_req: <span class="highlight" id="natReqArea">0</span> m² <span id="natRatioNote"></span></div>
        <div class="result-item">窗明细加权平均有效面积系数 η: <span class="highlight-blue" id="natEtaVal">0</span> <span id="natEtaNote"></span></div>
        <div class="result-item">明细总净面积 / 总有效面积: <span id="natSingleArea">--</span> m²</div>
        <div class="result-item">实得总有效排烟面积 A_eff: <span class="highlight" id="natEffArea">0</span> m²（窗明细合计）</div>
        <div class="result-item">
          <strong>校核结论:</strong> <span id="natAreaVerdict">--</span>
          <span id="natAreaBadge" class="status-badge">--</span>
        </div>
        <div class="result-item">尚缺有效面积: <span class="highlight-blue" id="natAreaGap">0</span> m²；扣除抬高窗底可救回面积后，按明细平均单樘全窗有效面积需再增设: <span id="natAddWindows">0</span> 樘（新窗窗底须 ≥ z_min）</div>
        <div class="result-item">储烟仓最小厚度 d_min（≥20%H 且 ≥0.5m，4.6.2）: <span id="natStorage">0</span> m</div>
        <div class="result-item">最小清晰高度 Hq（4.6.9）: <span id="natClearH">0</span> m</div>
        <div class="result-item">机械排烟对照量 V_min = max(60A, 15000)（4.6.3-1）: <span id="natMechV">0</span> m³/h</div>
        <div class="result-item">水平距离 L 校核: <span id="natDistVerdict">--</span></div>
      </div>

      <div class="win-check" id="natWinCheck"></div>

      <div id="natPlumeRows" style="display:none;">
        <div class="result-item">热释放速率对流部分 Qc = 0.7Q: <span class="highlight-blue" id="natQc">0</span> kW</div>
        <div class="result-item">火焰极限高度 Z1 = 0.166·Qc^(2/5): <span id="natZ1">0</span> m（Z <span id="natZCmp"></span> Z1）</div>
        <div class="result-item">轴对称型烟羽流质量流量 Mρ（4.6.11-1）: <span class="highlight" id="natMp">0</span> kg/s</div>
        <div class="result-item">烟层温升 ΔT = K·Qc/(Mρ·Cp)，K=0.5（4.6.12）: <span id="natDeltaT">0</span> K <span id="natDeltaTBadge" class="status-badge">--</span></div>
        <div class="result-item">烟层平均温度 T = T0 + ΔT（T0=293.15K）: <span id="natT">0</span> K</div>
        <div class="result-item">计算排烟量 V = Mρ·T/(ρ0·T0)，ρ0=1.2（4.6.13）: <span class="highlight" id="natVol">0</span> m³/h</div>
        <div class="result-item">储烟仓最小厚度 d_min（4.6.2）: <span id="natStorage2">0</span> m；最小清晰高度 Hq: <span id="natClearH2">0</span> m</div>
        <div class="result-item">采用排烟口处风速 v_eff: <span id="natVeff">0</span> m/s <span id="natVeffNote"></span></div>
        <div class="result-item">所需有效排烟面积 A_req = V/(3600·v_eff)（4.6.3 注 2）: <span class="highlight" id="natReqArea2">0</span> m²</div>
        <div class="result-item">A_req 占防烟分区面积比例: <span class="highlight-blue" id="natReqPct">0</span> %</div>
        <div class="result-item"><strong>规范下限复核:</strong> <span id="natLowerNote"></span></div>
        <div class="result-item"><strong>窗明细实得面积校核:</strong> <span id="natPlumeVerdict">--</span> <span id="natPlumeVerdictBadge" class="status-badge">--</span></div>
      </div>

      <div class="notice-box">
        <strong>⚠️ 自然排烟规范复核提示（GB 51251-2017）：</strong>
        <ul>
          <li><strong>水平距离（4.3.2）：</strong> 防烟分区内任一点至最近自然排烟窗（口）<span style="color:#d9363e;font-weight:bold;">不应大于 30m</span>；公共建筑净高 ≥6m 且具有自然对流条件时可至 37.5m，工业建筑尚不应大于空间净高的 2.8 倍。</li>
          <li><strong>储烟仓（4.6.2）：</strong> 自然排烟时厚度<span style="color:#d9363e;font-weight:bold;">不应小于空间净高的 20%，且不应小于 500mm</span>；其底部距地面高度应大于最小清晰高度。</li>
          <li><strong>有效面积（4.3.5）：</strong> 开窗角 &gt;70° 按窗面积计；≤70° 的悬窗按水平投影、平开窗按竖向投影；推拉窗按开启最大窗口面积；百叶窗按有效开口面积。</li>
          <li><strong>设置高度（4.3.3-1）：</strong> 外墙上的自然排烟窗应在储烟仓以内；走道、室内净高 ≤3m 的区域可设于室内净高 1/2 以上。窗与储烟仓重叠高度按工程折算，仅重叠部分计入有效面积。</li>
          <li><strong>开启装置（4.3.6）：</strong> 高位不便直接开启的窗应设距地 1.3m~1.5m 手动开启装置；净空 &gt;9m 中庭、面积 &gt;2000m² 的营业厅/展览厅/多功能厅尚应设集中手动与自动开启设施。</li>
          <li><strong>分散布置（4.3.3-4）：</strong> 自然排烟窗宜分散均匀布置，每组长度不宜大于 3.0m。</li>
          <li><strong>顶开窗（4.6.3 注 2）：</strong> 自然排烟窗（口）面积＝计算排烟量 ÷ 排烟口处风速；顶开窗风速可按侧窗口部风速的 1.4 倍计。</li>
          <li><strong>中庭（4.6.5）：</strong> 中庭采用自然排烟时，排烟口处风速不应大于 0.5m/s 或 0.4m/s，本工具未内置中庭专用工况。</li>
          <li><strong>补风：</strong> 采用自然通风补风时，补风口有效面积宜不小于排烟开口有效面积的 1/2。</li>
          <li><strong>适用边界：</strong> 本工具按轴对称型烟羽流计算，阳台溢出型、窗口型（4.6.11）未覆盖；结果仅供方案阶段校核，施工图设计须按规范全文与表 4.6.3、表 4.6.7 复核。</li>
        </ul>
      </div>

      <div class="formula-box" id="natFormula"></div>
    </div>
  </div>

  <!-- 选项卡 3：根据冷量直接推荐风管及管径 -->
  <div id="cooling" class="tab-content">
    <div class="form-grid">
      <div class="form-group">
        <label>已知系统冷量 Q (kW):</label>
        <input type="number" id="inputCoolingKw" value="100" placeholder="请输入冷量 kW">
      </div>
      <div class="form-group">
        <label>全空气系统风管风速限制 (m/s):</label>
        <input type="number" id="airVelocity" value="6.0" step="0.5" placeholder="主风管推荐 5.0 - 8.0 m/s">
      </div>
    </div>
    <button class="btn-submit" onclick="calcByCooling()">根据冷量推荐风管与各类管径</button>

    <div class="result-card" id="coolingResult" style="display:none;">
      <h2>一、系统基础风量推算</h2>
      <div class="result-item">对应折算匹数: <span class="highlight-blue" id="cTotalHP">0</span> 匹 (HP)</div>
      <div class="result-item">全空气系统建议风量: <span class="highlight" id="cAirVolume">0</span> m³/h</div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>二、全空气系统风管尺寸建议</h2>
      <div class="result-item">风管推荐规格 (宽 × 高): <span class="highlight-blue" id="cAirDuctSize">--</span></div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>三、水系统管径建议 (水系统机组)</h2>
      <div class="result-item">冷冻水流量 (ΔT=5℃): <span id="cChilledFlow">0</span> m³/h</div>
      <div class="result-item">冷冻水管径建议: <span class="highlight-blue" id="cChilledPipe">--</span> (控制流速 &le; 1.5 m/s)</div>
      
      <div class="result-item" style="margin-top:8px;">冷却水流量 (ΔT=5℃，含热回收): <span id="cCoolingFlow">0</span> m³/h</div>
      <div class="result-item">冷却水管径建议: <span class="highlight-blue" id="cCoolingPipe">--</span> (控制流速 &le; 2.0 m/s)</div>

      <div class="result-item" style="margin-top:8px;">冷凝水管径建议: <span class="highlight" id="cCondensatePipe">--</span> (按无压坡度排水推荐)</div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>四、冷媒铜管管径建议 (VRF氟系统机组)</h2>
      <div class="result-item">冷媒气管建议 (低压管): <span class="highlight-blue" id="cRefrigGasPipe">--</span></div>
      <div class="result-item">冷媒液管建议 (高压管): <span class="highlight-blue" id="cRefrigLiquidPipe">--</span></div>
    </div>
  </div>
</div>

<script>
  // 通用页签切换：按 onclick 参数匹配按钮，不再依赖硬编码索引（页签已增至 4 个）
  function switchTab(tabId) {
    const btns = document.querySelectorAll('.tab-btn');
    document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
    btns.forEach(btn => {
      const call = btn.getAttribute('onclick') || '';
      btn.classList.toggle('active', call === "switchTab('" + tabId + "')");
    });
    const panel = document.getElementById(tabId);
    if (panel) panel.classList.add('active');
  }

  function updateCustomLoad() {
    const typeVal = document.getElementById('roomType').value;
    if (typeVal !== 'custom') {
      document.getElementById('customLoad').value = typeVal;
    }
  }

  function togglePortInput() {
    const mode = document.getElementById('portSizeMode').value;
    const displayStyle = mode === 'manual' ? 'flex' : 'none';
    document.getElementById('portCustomWidthGroup').style.display = displayStyle;
    document.getElementById('portCustomHeightGroup').style.display = displayStyle;
  }

  function toggleDuctInput() {
    const mode = document.getElementById('ductSizeMode').value;
    const displayStyle = mode === 'manual' ? 'flex' : 'none';
    document.getElementById('ductWidthGroup').style.display = displayStyle;
    document.getElementById('ductHeightGroup').style.display = displayStyle;
  }

  // --- 第一页：暖通负荷与水/冷媒管径计算逻辑 ---
  function calcHVAC() {
    const area = parseFloat(document.getElementById('hvacArea').value) || 0;
    const loadPerM2 = parseFloat(document.getElementById('customLoad').value) || 0;

    // 1. 基本冷量与匹数计算
    const totalKw = (area * loadPerM2) / 1000; // kW
    const totalHP = totalKw / 2.5; // 匹数估算 (1匹约 2.5kW)
    const airVol = (totalKw * 3600) / (1.2 * 1.005 * 9); // 全空气系统送风量 (m³/h)

    // 2. 冷冻水流量与管径推荐 (ΔT=5℃)
    const chilledFlow = (totalKw * 3600) / (4.187 * 1000 * 5); // m³/h
    const chilledPipeStr = recommendPipeSize(chilledFlow, 1.2); 

    // 3. 冷却水流量与管径推荐 (冷量*1.25放热系数, ΔT=5℃)
    const coolingFlow = chilledFlow * 1.25; // m³/h
    const coolingPipeStr = recommendPipeSize(coolingFlow, 1.5); 

    // 4. 冷凝水管径推荐
    const condensatePipeStr = recommendCondensatePipe(totalKw);

    // 5. 冷媒铜管管径推荐 (VRF/多联机系统)
    const refrigPipes = recommendRefrigerantPipe(totalKw);

    // 渲染结果
    document.getElementById('totalCooling').innerText = totalKw.toFixed(2);
    document.getElementById('totalHP').innerText = totalHP.toFixed(1);
    document.getElementById('airVolume').innerText = Math.round(airVol);

    document.getElementById('chilledWaterFlow').innerText = chilledFlow.toFixed(2);
    document.getElementById('chilledWaterPipe').innerText = chilledPipeStr;

    document.getElementById('coolingWaterFlow').innerText = coolingFlow.toFixed(2);
    document.getElementById('coolingWaterPipe').innerText = coolingPipeStr;

    document.getElementById('condensatePipe').innerText = condensatePipeStr;

    document.getElementById('refrigGasPipe').innerText = refrigPipes.gas;
    document.getElementById('refrigLiquidPipe').innerText = refrigPipes.liquid;

    document.getElementById('hvacResult').style.display = 'block';
  }

  // 根据流量与推荐流速估算水管公称管径 DN
  function recommendPipeSize(flowM3h, targetVelocity) {
    if (flowM3h <= 0) return "--";
    const flowM3s = flowM3h / 3600;
    const reqDiameterM = Math.sqrt((4 * flowM3s) / (Math.PI * targetVelocity));
    const reqDiameterMm = reqDiameterM * 1000;

    const standardPipes = [
      { dn: "DN25", inner: 25 },
      { dn: "DN32", inner: 32 },
      { dn: "DN40", inner: 40 },
      { dn: "DN50", inner: 50 },
      { dn: "DN65", inner: 65 },
      { dn: "DN80", inner: 80 },
      { dn: "DN100", inner: 100 },
      { dn: "DN125", inner: 125 },
      { dn: "DN150", inner: 150 },
      { dn: "DN200", inner: 200 },
      { dn: "DN250", inner: 250 },
      { dn: "DN300", inner: 300 }
    ];

    for (let pipe of standardPipes) {
      if (pipe.inner >= reqDiameterMm) {
        let actualV = flowM3s / (Math.PI * Math.pow(pipe.inner/1000, 2) / 4);
        return `${pipe.dn} (实际流速约 ${actualV.toFixed(2)} m/s)`;
      }
    }
    return "DN350 以上主干管";
  }

  // 根据冷量推荐冷凝水排水管径
  function recommendCondensatePipe(coolingKw) {
    if (coolingKw <= 20) return "DN25 (无压排水坡度 ≥ 0.01)";
    if (coolingKw <= 40) return "DN32 (无压排水坡度 ≥ 0.01)";
    if (coolingKw <= 80) return "DN40 (无压排水坡度 ≥ 0.008)";
    if (coolingKw <= 160) return "DN50 (无压排水坡度 ≥ 0.008)";
    if (coolingKw <= 300) return "DN65 (无压排水坡度 ≥ 0.005)";
    if (coolingKw <= 600) return "DN80 (无压排水坡度 ≥ 0.005)";
    return "DN100 (无压排水坡度 ≥ 0.005)";
  }

  // 根据冷量(kW)推荐冷媒铜管管径 (气管/液管)
  function recommendRefrigerantPipe(coolingKw) {
    if (coolingKw <= 5.6) {
      return { gas: "Φ12.7 mm (1/2\")", liquid: "Φ6.35 mm (1/4\")" };
    } else if (coolingKw <= 16) {
      return { gas: "Φ15.88 mm (5/8\")", liquid: "Φ9.52 mm (3/8\")" };
    } else if (coolingKw <= 22.4) {
      return { gas: "Φ19.05 mm (3/4\")", liquid: "Φ9.52 mm (3/8\")" };
    } else if (coolingKw <= 33.5) {
      return { gas: "Φ22.2 mm (7/8\")", liquid: "Φ9.52 mm (3/8\")" };
    } else if (coolingKw <= 45) {
      return { gas: "Φ28.58 mm (1-1/8\")", liquid: "Φ12.7 mm (1/2\")" };
    } else if (coolingKw <= 67) {
      return { gas: "Φ28.58 mm (1-1/8\")", liquid: "Φ15.88 mm (5/8\")" };
    } else if (coolingKw <= 96) {
      return { gas: "Φ34.9 mm (1-3/8\")", liquid: "Φ19.05 mm (3/4\")" };
    } else if (coolingKw <= 135) {
      return { gas: "Φ38.1 mm (1-1/2\")", liquid: "Φ19.05 mm (3/4\")" };
    } else {
      return { gas: "Φ41.3 mm 以上或多路分流", liquid: "Φ22.2 mm 以上或多路分流" };
    }
  }

  // 根据风量和设定风速，选定标准全空气矩形风管尺寸
  function recommendAirDuct(airVolM3h, targetV) {
    if (airVolM3h <= 0) return "--";
    const reqArea = airVolM3h / (3600 * targetV); // 所需截面积 m²

    const standardDucts = [
      { name: "320 × 200 mm", area: 0.064 },
      { name: "400 × 250 mm", area: 0.100 },
      { name: "500 × 320 mm", area: 0.160 },
      { name: "630 × 320 mm", area: 0.2016 },
      { name: "630 × 400 mm", area: 0.252 },
      { name: "800 × 400 mm", area: 0.320 },
      { name: "800 × 500 mm", area: 0.400 },
      { name: "1000 × 500 mm", area: 0.500 },
      { name: "1000 × 630 mm", area: 0.630 },
      { name: "1250 × 630 mm", area: 0.7875 },
      { name: "1600 × 630 mm", area: 1.008 },
      { name: "1600 × 800 mm", area: 1.280 },
      { name: "2000 × 800 mm", area: 1.600 },
      { name: "2000 × 1000 mm", area: 2.000 }
    ];

    for (let duct of standardDucts) {
      if (duct.area >= reqArea) {
        let actualV = airVolM3h / (3600 * duct.area);
        return `${duct.name} (截面积 ${duct.area.toFixed(2)} m²，实际风速约 ${actualV.toFixed(2)} m/s)`;
      }
    }
    return `截面积需 ≥ ${reqArea.toFixed(2)} m² (建议加大尺寸或分多路输送)`;
  }

  // --- 第三页：直接根据冷量计算各系统管径逻辑 ---
  function calcByCooling() {
    const totalKw = parseFloat(document.getElementById('inputCoolingKw').value) || 0;
    const targetAirV = parseFloat(document.getElementById('airVelocity').value) || 6.0;

    // 1. 基本风量与匹数计算
    const totalHP = totalKw / 2.5; // 匹数估算
    const airVol = (totalKw * 3600) / (1.2 * 1.005 * 9); // 全空气风量

    // 2. 矩形风管管径推荐
    const airDuctStr = recommendAirDuct(airVol, targetAirV);

    // 3. 冷冻水流量与管径推荐 (ΔT=5℃)
    const chilledFlow = (totalKw * 3600) / (4.187 * 1000 * 5);
    const chilledPipeStr = recommendPipeSize(chilledFlow, 1.2);

    // 4. 冷却水流量与管径推荐
    const coolingFlow = chilledFlow * 1.25;
    const coolingPipeStr = recommendPipeSize(coolingFlow, 1.5);

    // 5. 冷凝水管径推荐
    const condensatePipeStr = recommendCondensatePipe(totalKw);

    // 6. 冷媒铜管推荐
    const refrigPipes = recommendRefrigerantPipe(totalKw);

    // 渲染结果
    document.getElementById('cTotalHP').innerText = totalHP.toFixed(1);
    document.getElementById('cAirVolume').innerText = Math.round(airVol);
    document.getElementById('cAirDuctSize').innerText = airDuctStr;

    document.getElementById('cChilledFlow').innerText = chilledFlow.toFixed(2);
    document.getElementById('cChilledPipe').innerText = chilledPipeStr;

    document.getElementById('cCoolingFlow').innerText = coolingFlow.toFixed(2);
    document.getElementById('cCoolingPipe').innerText = coolingPipeStr;

    document.getElementById('cCondensatePipe').innerText = condensatePipeStr;

    document.getElementById('cRefrigGasPipe').innerText = refrigPipes.gas;
    document.getElementById('cRefrigLiquidPipe').innerText = refrigPipes.liquid;

    document.getElementById('coolingResult').style.display = 'block';
  }

  // --- 第二页：防排烟系统计算逻辑 (保持不变) ---
  function calcSmoke() {
    const area = parseFloat(document.getElementById('smokeArea').value) || 0;
    const height = parseFloat(document.getElementById('spaceHeight').value) || 3;
    const hasSprinkler = document.getElementById('hasSprinkler').value === 'yes';
    const ratio = (parseFloat(document.getElementById('openRatio').value) || 75) / 100;

    let totalSmokeVol = Math.max(area * 60, 15000);
    let qMax = hasSprinkler ? 12000 : 25000; 

    let minPortCount = Math.ceil(totalSmokeVol / qMax);
    if (minPortCount < 1) minPortCount = 1;

    let singlePortVol = totalSmokeVol / minPortCount;

    const portMode = document.getElementById('portSizeMode').value;
    let portW = 0, portH = 0, portEffArea = 0, portV = 0;
    let portDisplayStr = "";

    if (portMode === 'manual') {
      portW = (parseFloat(document.getElementById('portWidth').value) || 1000) / 1000;
      portH = (parseFloat(document.getElementById('portHeight').value) || 630) / 1000;
      let grossArea = portW * portH;
      portEffArea = grossArea * ratio;
      portV = singlePortVol / (3600 * portEffArea);
      portDisplayStr = `${(portW*1000)} × ${(portH*1000)} mm (外框 ${grossArea.toFixed(2)} m², 有效 ${portEffArea.toFixed(2)} m²)`;
    } else {
      let reqEffArea = singlePortVol / (3600 * 10);
      let reqGrossArea = reqEffArea / ratio;
      portDisplayStr = matchStandardSize(reqGrossArea);
      portV = 10.0;
    }

    const portBadge = document.getElementById('portVelocityBadge');
    if (portV <= 10.0) {
      portBadge.className = "status-badge status-pass";
      portBadge.innerText = "风速合格 (≤10m/s)";
    } else {
      portBadge.className = "status-badge status-warn";
      portBadge.innerText = "风速超标! (>10m/s)";
    }

    const ductMode = document.getElementById('ductSizeMode').value;
    let ductW = 0, ductH = 0, ductArea = 0, ductV = 0;
    let ductDisplayStr = "";

    if (ductMode === 'manual') {
      ductW = (parseFloat(document.getElementById('ductWidth').value) || 1250) / 1000;
      ductH = (parseFloat(document.getElementById('ductHeight').value) || 500) / 1000;
      ductArea = ductW * ductH;
      ductV = totalSmokeVol / (3600 * ductArea);
      ductDisplayStr = `${(ductW*1000)} × ${(ductH*1000)} mm (截面积 ${ductArea.toFixed(2)} m²)`;
    } else {
      let reqDuctArea = totalSmokeVol / (3600 * 15);
      ductDisplayStr = matchStandardDuct(reqDuctArea);
      ductV = 15.0;
    }

    const ductBadge = document.getElementById('ductVelocityBadge');
    if (ductV <= 20.0) {
      ductBadge.className = "status-badge status-pass";
      ductBadge.innerText = "风管风速合格 (≤20m/s)";
    } else {
      ductBadge.className = "status-badge status-warn";
      ductBadge.innerText = "风管风速偏高! (>20m/s)";
    }

    document.getElementById('totalSmokeVol').innerText = Math.round(totalSmokeVol);
    document.getElementById('qMaxLimit').innerText = qMax;
    document.getElementById('minPortCount').innerText = minPortCount;
    
    document.getElementById('portSizeDisplay').innerText = portDisplayStr;
    document.getElementById('portVelocity').innerText = portV.toFixed(2);

    document.getElementById('ductSizeDisplay').innerText = ductDisplayStr;
    document.getElementById('ductVelocity').innerText = ductV.toFixed(2);

    document.getElementById('smokeResult').style.display = 'block';
  }

  // --- 独立页签：自然排烟计算逻辑（GB 51251-2017） ---

  // --- 独立页签：现有窗户明细（数量 / 尺寸 / 窗底距地高度） ---
  var NAT_WINDOWS = [];

  function natActiveH() {
    const mode = document.getElementById('natMode').value;
    const id = (mode === 'plume') ? 'natPlumeH' : 'natHeight';
    const v = parseFloat(document.getElementById(id).value);
    return (isFinite(v) && v > 0) ? v : 3.8;
  }

  // 4.3.5 单窗有效面积系数（逐行）
  function natWinEtaFor(r) {
    const a = Math.max(0, Math.min(90, Number(r.angle)));
    const eta = Math.max(0, Math.min(1, Number(r.eta)));
    if (r.type === 'sliding' || r.type === 'louver' || r.type === 'custom') return eta;
    return (a > 70) ? 1.0 : Math.sin(a * Math.PI / 180);
  }

  function natWinDefaults() {
    return [
      { w: 1200, h: 600,  z: 3.10, type: 'topHung',  angle: 70, eta: 0.70, count: 2 },
      { w: 1000, h: 1000, z: 2.80, type: 'sideHung', angle: 80, eta: 0.70, count: 2 },
      { w: 900,  h: 900,  z: 1.20, type: 'sliding',  angle: 90, eta: 0.50, count: 1 }
    ];
  }

  function initNatWindows() {
    NAT_WINDOWS = natWinDefaults();
    renderNatWindows();
  }

  function natWinRowHtml(r, i) {
    const opt = (v, t) => `<option value="${v}"${r.type === v ? ' selected' : ''}>${t}</option>`;
    const types = opt('topHung', '悬窗') + opt('sideHung', '平开窗') + opt('sliding', '推拉窗')
                + opt('louver', '百叶窗') + opt('custom', '自定义');
    return `<tr>
      <td>${i + 1}</td>
      <td><input class="win-in" type="number" min="1" value="${r.w}" oninput="natWinSet(${i},'w',this.value)"></td>
      <td><input class="win-in" type="number" min="1" value="${r.h}" oninput="natWinSet(${i},'h',this.value)"></td>
      <td><input class="win-in" type="number" min="0" step="0.05" value="${r.z}" oninput="natWinSet(${i},'z',this.value)"></td>
      <td><select class="win-in" onchange="natWinSet(${i},'type',this.value)">${types}</select></td>
      <td><input class="win-in" type="number" min="0" max="90" value="${r.angle}" oninput="natWinSet(${i},'angle',this.value)"></td>
      <td><input class="win-in" type="number" min="0" max="1" step="0.05" value="${r.eta}" oninput="natWinSet(${i},'eta',this.value)"></td>
      <td><input class="win-in" type="number" min="0" step="1" value="${r.count}" oninput="natWinSet(${i},'count',this.value)"></td>
      <td id="natWinEff${i}">--</td>
      <td><button class="win-del" type="button" onclick="delNatWindowRow(${i})">×</button></td>
    </tr>`;
  }

  function renderNatWindows() {
    const body = document.getElementById('natWinBody');
    if (!body) return;
    body.innerHTML = NAT_WINDOWS.map(natWinRowHtml).join('');
    updateNatWinQuick();
  }

  // 只回写数据 + 刷新汇总，不重绘表格（避免中文输入法 / 焦点丢失）
  function natWinSet(i, key, v) {
    if (!NAT_WINDOWS[i]) return;
    const n = parseFloat(v);
    NAT_WINDOWS[i][key] = (key === 'type') ? v : (isFinite(n) ? n : 0);
    updateNatWinQuick();
  }

  function addNatWindowRow() {
    const H = natActiveH();
    NAT_WINDOWS.push({ w: 1000, h: 800, z: Math.max(0, Math.round((H - 0.8) * 100) / 100),
                       type: 'topHung', angle: 70, eta: 0.70, count: 1 });
    renderNatWindows();
  }

  function delNatWindowRow(i) {
    if (NAT_WINDOWS.length <= 1) { alert('至少保留一行窗户明细'); return; }
    NAT_WINDOWS.splice(i, 1);
    renderNatWindows();
  }

  // 复制末行规格新增一行：不再依赖任何「单窗规格」输入，避免与上方明细重复
  function cloneNatWindowRow() {
    const src = NAT_WINDOWS[NAT_WINDOWS.length - 1] || natWinDefaults()[0];
    NAT_WINDOWS.push({ w: src.w, h: src.h, z: src.z, type: src.type,
                       angle: src.angle, eta: src.eta, count: src.count });
    renderNatWindows();
  }

  // 4.3.3-1 / 4.6.2 / 4.6.9：逐窗判定可计入储烟仓的有效面积
  function collectNatWindows(H) {
    const d = Math.max(0.2 * H, 0.5);
    const zBottom = H - d;
    const Hq = (H <= 3) ? H / 2 : (1.6 + 0.1 * H);
    const relaxed = (H <= 3);
    const zMin = relaxed ? H / 2 : zBottom;
    const rows = [];
    let gross = 0, eff = 0, effIn = 0, count = 0, bad = 0;
    NAT_WINDOWS.forEach(function (r, i) {
      const W = Math.max(0, Number(r.w)) / 1000;
      const h = Math.max(0, Number(r.h)) / 1000;
      const z = Math.max(0, Number(r.z));
      const n = Math.max(0, Math.round(Number(r.count)));
      const eta = natWinEtaFor(r);
      const zTop = z + h;
      const g = W * h * n;
      const e = g * eta;
      const hIn = Math.max(0, Math.min(zTop, H) - Math.max(z, zMin));
      const eIn = W * hIn * n * eta;
      let state = 'empty';
      if (g > 0) state = (hIn >= h - 1e-9) ? 'full' : (hIn > 1e-9 ? 'partial' : 'none');
      const overTop = zTop > H + 1e-9;
      if (state === 'none' || state === 'empty' || overTop) bad++;
      rows.push({ i: i + 1, W: W, h: h, z: z, zTop: zTop, n: n, eta: eta,
                  g: g, e: e, hIn: hIn, eIn: eIn, state: state, overTop: overTop,
                  needManual: z > 1.5, groupWarn: (W * n) > 3.0 });
      gross += g; eff += e; effIn += eIn; count += n;
      const cell = document.getElementById('natWinEff' + i);
      if (cell) {
        cell.className = (state === 'full') ? 'win-eff-ok' : 'win-eff-warn';
        cell.innerHTML = eIn.toFixed(2) + '<br><small>' +
          (state === 'full' ? '整窗计入' : state === 'partial' ? '部分计入' : state === 'none' ? '不计入' : '空行') + '</small>';
      }
    });
    return { rows: rows, gross: gross, eff: eff, effIn: effIn, count: count,
             d: d, zBottom: zBottom, Hq: Hq, zMin: zMin, relaxed: relaxed, bad: bad, H: H };
  }

  function updateNatWinQuick() {
    const box = document.getElementById('natWinQuick');
    if (!box) return;
    const w = collectNatWindows(natActiveH());
    box.innerHTML = '当前校核净高 <strong>H = ' + w.H.toFixed(2) + ' m</strong>（取自模式 A/B 的净高输入）；' +
      '储烟仓最小厚度 d = <strong>' + w.d.toFixed(2) + ' m</strong>，仓底标高 <strong>' + w.zBottom.toFixed(2) + ' m</strong>；' +
      '最小清晰高度 Hq = ' + w.Hq.toFixed(2) + ' m。' +
      (w.relaxed ? '净高 ≤3m，按 4.3.3-1 但书窗底可设于 H/2 = ' + w.zMin.toFixed(2) + ' m 以上。'
                 : '窗底应 ≥ ' + w.zMin.toFixed(2) + ' m 才计入有效面积。') + '<br>' +
      '共 <strong>' + w.count + '</strong> 樘；总净面积 ' + w.gross.toFixed(2) + ' m²；总有效面积 ' + w.eff.toFixed(2) +
      ' m²；<strong>位于储烟仓内可计入的有效面积 ' + w.effIn.toFixed(2) + ' m²</strong>；不满足高度要求的窗 <strong>' + w.bad + '</strong> 行。';
    if (w.count > 0 && w.effIn <= 0) {
      box.innerHTML += '<br><span style="color:#d9363e;font-weight:bold;">⚠ 当前净高 H=' + w.H.toFixed(2) +
        'm 下，所有窗底均低于允许最低标高 ' + w.zMin.toFixed(2) +
        'm，可计入面积为 0；切换计算模式会改变校核净高（模式 A 取「空间净高 H」，模式 B 取「空间净高 H」羽流法输入），请按实际窗底标高调整明细。</span>';
    }
  }

  function renderNatWinCheck(w, Areq) {
    const box = document.getElementById('natWinCheck');
    if (!box) return;
    const ok = w.effIn >= Areq;
    const stateText = { full: '整窗位于储烟仓内', partial: '仅部分位于储烟仓内',
                        none: '全部低于仓底，不计入', empty: '空行 / 尺寸为 0' };
    let html = '<div class="section-title">窗户明细逐樘校核（4.3.3 / 4.3.5 / 4.3.6 / 4.6.2 / 4.6.9）</div>';
    html += '<div class="nat-hint">储烟仓底标高 z_bottom = H − d = ' + w.zBottom.toFixed(2) +
      ' m；允许设置的最低标高 z_min = <strong>' + w.zMin.toFixed(2) + ' m</strong>' +
      (w.relaxed ? '（净高 ≤3m，4.3.3-1 但书：可设于 H/2 以上）' : '（4.3.3-1：外墙窗应在储烟仓以内）') +
      '；最小清晰高度 Hq = ' + w.Hq.toFixed(2) + ' m。窗与储烟仓重叠高度按 ' +
      'h_in = max(0, min(z+Hw, H) − max(z, z_min)) 折算，属工程折算，非规范原文公式。</div>';
    w.rows.forEach(function (r) {
      const cls = (r.state === 'full') ? 'good' : ((r.state === 'partial') ? 'warn' : 'bad');
      html += '<div class="win-crow ' + cls + '">' +
        '<span>#' + r.i + ' · ' + r.n + ' 樘</span>' +
        '<span>窗底 z=' + r.z.toFixed(2) + ' m</span>' +
        '<span>窗顶 ' + r.zTop.toFixed(2) + ' m</span>' +
        '<span>' + stateText[r.state] + '</span>' +
        '<span>计入 ' + r.eIn.toFixed(2) + ' m² / 全窗有效 ' + r.e.toFixed(2) + ' m²</span>' +
        (r.overTop ? '<span style="color:#d9363e;font-weight:bold;">窗顶超出净高，数据异常</span>' : '') +
        (r.needManual ? '<span>高位窗：按 4.3.6 应设距地 1.3~1.5m 手动开启装置</span>' : '') +
        (r.groupWarn ? '<span>单行总宽 ' + (r.W * r.n).toFixed(2) + 'm &gt; 3.0m，宜分组（4.3.3-4）</span>' : '') +
        '</div>';
    });
    if (w.count > 0 && w.effIn <= 0) {
      html += '<div class="win-crow bad"><span>⚠ 所有窗均低于允许最低标高 ' + w.zMin.toFixed(2) +
        'm，可计入面积为 0；请核对窗底距地高度与当前模式的净高输入。</span></div>';
    }
    html += '<div class="win-crow ' + (ok ? 'good' : 'bad') + '">' +
      '<span><strong>合计</strong></span>' +
      '<span>所需有效面积 ' + Areq.toFixed(2) + ' m²</span>' +
      '<span>可计入 ' + w.effIn.toFixed(2) + ' m²</span>' +
      '<span><strong>' + (ok ? '满足要求' : '不满足，尚缺 ' + (Areq - w.effIn).toFixed(2) + ' m²') + '</strong></span>' +
      '</div>';
    const areaVal = Number(document.getElementById('natArea').value);
    if (w.H > 9 || areaVal > 2000) {
      html += '<div class="win-crow warn"><span>按 4.3.6：净空 &gt;9m 的中庭或建筑面积 &gt;2000m² 的营业厅 / 展览厅 / 多功能厅，尚应设集中手动开启装置和自动开启设施。</span></div>';
    }
    box.innerHTML = html;
  }
  // 结论与需求：完全依据上方「1. 现有窗户明细」汇总，模式 A / B 共用
  function renderNatConclusion(w, Areq, mode) {
    const box = document.getElementById('natConclusion');
    if (!box) return;
    const ok = w.effIn >= Areq;
    const gap = Math.max(0, Areq - w.effIn);
    const raiseGain = Math.max(0, w.eff - w.effIn);   // 抬高窗底可救回面积（按整窗计入估算的上限）
    const avgFull = w.count > 0 ? w.eff / w.count : 0;
    const remain = Math.max(0, gap - raiseGain);
    const addN = avgFull > 0 ? Math.ceil(remain / avgFull) : 0;
    let full = 0, partial = 0, none = 0, noneN = 0, needManual = 0, groupWarn = 0;
    w.rows.forEach(function (r) {
      if (r.state === 'full') full++;
      else if (r.state === 'partial') partial++;
      else { none++; noneN += r.n; }
      if (r.needManual) needManual++;
      if (r.groupWarn) groupWarn++;
    });
    const src = (mode === 'plume') ? '模式 B 烟羽流法 A_req' : '模式 A 面积法 A_req';
    let h = '<div class="ct">结论与需求（依据上方「1. 现有窗户明细」自动汇总 · 本节无窗户输入）</div>';
    h += '<div class="crow ' + (ok ? 'good' : 'bad') + '">' +
         '<span><strong>结论：' + (ok ? '满足要求' : '不满足要求') + '</strong></span>' +
         '<span>' + src + ' = ' + Areq.toFixed(2) + ' m²</span>' +
         '<span>明细可计入 A_eff = ' + w.effIn.toFixed(2) + ' m²</span>' +
         '<span>共 ' + w.count + ' 樘 / ' + w.rows.length + ' 行</span>' +
         '<span>' + (ok ? '富余 ' + (w.effIn - Areq).toFixed(2) + ' m²' : '尚缺 ' + gap.toFixed(2) + ' m²') + '</span>' +
         '</div>';
    h += '<div class="crow"><span>逐行判定</span>' +
         '<span>整窗计入 ' + full + ' 行</span><span>部分计入 ' + partial + ' 行</span>' +
         '<span>不计入 / 空行 ' + none + ' 行（' + noneN + ' 樘）</span>' +
         '<span>仓底 ' + w.zBottom.toFixed(2) + ' m，允许最低窗底 z_min = ' + w.zMin.toFixed(2) + ' m</span></div>';
    if (!ok) {
      h += '<div class="crow need"><span><strong>需求①：抬高现有窗底</strong></span>' +
           '<span>因窗底偏低未计入 ' + raiseGain.toFixed(2) + ' m²</span>' +
           '<span>将窗底抬至 ≥ ' + w.zMin.toFixed(2) + ' m，最多可补足 ' + raiseGain.toFixed(2) + ' m²</span>' +
           '<span>' + (raiseGain >= gap ? '此项即可补足全部缺口，无需增窗' : '补足后仍缺 ' + remain.toFixed(2) + ' m²') + '</span>' +
           '<span>按整窗计入估算；若窗高超过储烟仓厚度，实得会更少</span></div>';
      h += '<div class="crow need"><span><strong>需求②：增设同规格窗</strong></span>' +
           '<span>平均单樘全窗有效面积 ' + avgFull.toFixed(3) + ' m²/樘</span>' +
           '<span>尚需增设 <strong>' + addN + '</strong> 樘</span>' +
           '<span>新窗窗底须 ≥ ' + w.zMin.toFixed(2) + ' m</span>' +
           (avgFull <= 0 ? '<span>当前明细全窗有效面积为 0，请先修正窗尺寸 / η / 数量</span>' : '') + '</div>';
    } else {
      h += '<div class="crow good"><span><strong>需求：无需增设</strong></span>' +
           '<span>现有明细已满足所需有效面积</span>' +
           (raiseGain > 0 ? '<span>另有 ' + raiseGain.toFixed(2) + ' m² 因窗底偏低未计入，可作为裕度</span>' : '') + '</div>';
    }
    h += '<div class="crow warn"><span><strong>设置要求</strong></span>' +
         '<span>窗底应 ≥ z_min = ' + w.zMin.toFixed(2) + ' m（4.3.3-1）</span>' +
         (needManual > 0 ? '<span>' + needManual + ' 行窗底 &gt;1.5m：按 4.3.6 设距地 1.3~1.5m 手动开启装置</span>' : '') +
         (groupWarn > 0 ? '<span>' + groupWarn + ' 行总宽 &gt;3.0m：宜分组（4.3.3-4）</span>' : '') +
         (w.H > 9 ? '<span>净空 &gt;9m：尚应设集中手动 + 自动开启设施（4.3.6）</span>' : '') +
         '</div>';
    box.innerHTML = h;
  }

  function toggleNatMode() {
    const mode = document.getElementById('natMode').value;
    document.getElementById('natAreaPanel').style.display = (mode === 'area') ? 'block' : 'none';
    document.getElementById('natPlumePanel').style.display = (mode === 'plume') ? 'block' : 'none';
    document.getElementById('natAreaRows').style.display = (mode === 'area') ? 'block' : 'none';
    document.getElementById('natPlumeRows').style.display = (mode === 'plume') ? 'block' : 'none';
    document.getElementById('natModeLabel').innerText = (mode === 'area') ? '模式 A · 面积法简易校核' : '模式 B · 烟羽流法';
    document.getElementById('natResult').style.display = 'none';
    updateNatFormula(mode);
    updateNatWinQuick();
  }

  function toggleNatRatio() {
    const isCustom = document.getElementById('natPlaceType').value === 'custom';
    document.getElementById('natCustomRatioGroup').style.display = isCustom ? 'flex' : 'none';
  }

  // 表 4.6.3 侧窗口部风速（m/s）：办公室/学校、商店/展览厅，无/有喷淋
  function syncNatCase() {
    const vMap = { office_no: 0.94, office_yes: 0.64, shop_no: 1.06, shop_yes: 0.78 };
    const key = document.getElementById('natPlumeCase').value;
    if (vMap[key] !== undefined) {
      document.getElementById('natWindV').value = vMap[key];
    }
  }

  // 4.6.9 最小清晰高度
  function natClearHeight(H) {
    return (H <= 3) ? H / 2 : (1.6 + 0.1 * H);
  }

  // 4.6.2 自然排烟储烟仓最小厚度
  function natStorageDepth(H) {
    return Math.max(0.2 * H, 0.5);
  }

  function natBadge(el, ok, passText, warnText) {
    el.className = ok ? 'status-badge status-pass' : 'status-badge status-warn';
    el.innerText = ok ? passText : warnText;
  }

  function updateNatFormula(mode) {
    const box = document.getElementById('natFormula');
    if (mode === 'area') {
      box.innerHTML = '<strong>模式 A 公式与依据：</strong><br>' +
        'A_req = A × p（p=2% 房间/走道，GB 51251-2017 4.6.3-1、-4；中庭/高大空间 5% 为工程惯例）<br>' +
        'η 按 4.3.5 逐窗取值：开窗角 >70° 为 1；≤70° 悬窗/平开窗按投影 sinθ；推拉窗/百叶窗按有效开口系数（见上方明细每行）<br>' +
        'd_min = max(0.2H, 0.5m)（4.6.2）；Hq = H/2（H≤3m）或 1.6+0.1H（4.6.9）；V_min = max(60A, 15000) m³/h<br>' +
        'A_eff = Σ[W · h_in · n · η]（h_in 为窗与储烟仓重叠高度，4.3.3-1 / 4.3.5 / 4.6.2）；窗底 z &gt;1.5m 需按 4.3.6 设手动开启装置';
    } else {
      box.innerHTML = '<strong>模式 B 公式与依据（GB 51251-2017 4.6.6~4.6.13、4.6.3 注 2）：</strong><br>' +
        'Qc = 0.7Q；Z1 = 0.166·Qc^(2/5)<br>' +
        'Mρ = 0.071·Qc^(1/3)·Z^(5/3) + 0.0018·Qc（Z > Z1）；Mρ = 0.032·Qc^(3/5)·Z（Z ≤ Z1）<br>' +
        'ΔT = K·Qc/(Mρ·Cp)，K=0.5（自然排烟）、Cp=1.01 kJ/(kg·K)；T = T0 + ΔT<br>' +
        'V = Mρ·T/(ρ0·T0)，T0=293.15K、ρ0=1.2 kg/m³；A_req = V / v_eff；顶开窗 v_eff = 1.4 × v_侧窗';
    }
  }

  function calcNaturalSmoke() {
    const num = function (id, dft) {
      const v = parseFloat(document.getElementById(id).value);
      return isFinite(v) ? v : dft;
    };
    const mode = document.getElementById('natMode').value;

    document.getElementById('natAreaRows').style.display = (mode === 'area') ? 'block' : 'none';
    document.getElementById('natPlumeRows').style.display = (mode === 'plume') ? 'block' : 'none';
    document.getElementById('natModeLabel').innerText = (mode === 'area') ? '模式 A · 面积法简易校核' : '模式 B · 烟羽流法';

    if (mode === 'area') {
      const A = num('natArea', 400);
      const H = num('natHeight', 3.8);
      if (A <= 0 || H <= 0) { alert('请输入有效的排烟场所面积与空间净高'); return; }

      const place = document.getElementById('natPlaceType').value;
      let p = 0.02, pNote = '按 2% 计（4.6.3-1、-4）';
      if (place === 'atrium') { p = 0.05; pNote = '按 5% 计（中庭/高大空间工程惯例，非 GB 51251 强制条文）'; }
      if (place === 'custom') { p = num('natCustomRatio', 2) / 100; pNote = '按自定义比例计'; }

      const L = num('natFarDist', 20);
      const win = collectNatWindows(H);

      const Areq = A * p;
      const Aeff = win.effIn;
      const gap = Math.max(0, Areq - Aeff);
      const avgFull = win.count > 0 ? win.eff / win.count : 0;   // 平均单樘全窗有效面积
      const raiseGain = Math.max(0, win.eff - win.effIn);         // 抬高窗底至 z_min 可救回的上限
      const remain = Math.max(0, gap - raiseGain);
      const addN = avgFull > 0 ? Math.ceil(remain / avgFull) : 0;
      const ok = Aeff >= Areq;
      const dmin = win.d;
      const Hq = win.Hq;
      const Vmin = Math.max(60 * A, 15000);

      let dLimit = 30, dNote = '4.3.2 一般场所 ≤30m';
      if (H >= 6) { dLimit = 37.5; dNote = '公共建筑净高 ≥6m 且有自然对流条件可放宽至 37.5m（4.3.2）'; }
      const distOK = L <= dLimit;

      document.getElementById('natReqArea').innerText = Areq.toFixed(2);
      document.getElementById('natRatioNote').innerText = '（' + pNote + '）';
      const etaAvg = win.gross > 0 ? win.eff / win.gross : 0;
      document.getElementById('natEtaVal').innerText = etaAvg.toFixed(3);
      document.getElementById('natEtaNote').innerText = '窗明细逐行按 4.3.5 折算后的加权平均有效面积系数';
      document.getElementById('natSingleArea').innerText = win.gross.toFixed(2) + ' / ' + win.eff.toFixed(2) + '（明细合计）';
      document.getElementById('natEffArea').innerText = Aeff.toFixed(2);
      document.getElementById('natAreaVerdict').innerText = ok ? '计入储烟仓的有效面积满足要求' : '计入储烟仓的有效面积不足，需提高窗底标高或增窗';
      natBadge(document.getElementById('natAreaBadge'), ok, '校核合格', '校核不通过');
      document.getElementById('natAreaGap').innerText = gap.toFixed(2);
      document.getElementById('natAddWindows').innerText = addN;
      document.getElementById('natStorage').innerText = dmin.toFixed(2);
      document.getElementById('natClearH').innerText = Hq.toFixed(2);
      document.getElementById('natMechV').innerText = Math.round(Vmin);
      document.getElementById('natDistVerdict').innerText = (distOK ? '合格' : '超标') +
        '：L=' + L.toFixed(1) + 'm，限值 ' + dLimit + 'm（' + dNote +
        '；工业建筑尚应 ≤ ' + (2.8 * H).toFixed(1) + 'm）';
      renderNatConclusion(win, Areq, 'area');
      renderNatWinCheck(win, Areq);
      updateNatWinQuick();
    } else {
      const H = num('natPlumeH', 9);
      const A = num('natPlumeArea', 400);
      const Q = num('natQ', 1500);
      const vInput = num('natWindV', 0.64);
      const top = document.getElementById('natTopVent').value === 'yes';
      const Zin = parseFloat(document.getElementById('natZ').value);
      if (A <= 0 || H <= 0 || Q <= 0 || vInput <= 0) {
        alert('请输入有效的净高、面积、热释放速率与排烟口风速'); return;
      }

      const Hq = natClearHeight(H);
      const Z = (isFinite(Zin) && Zin > 0) ? Zin : Hq;
      const vEff = top ? vInput * 1.4 : vInput;

      const Qc = 0.7 * Q;
      const Z1 = 0.166 * Math.pow(Qc, 2 / 5);
      const above = Z > Z1;
      let Mp;
      if (above) {
        Mp = 0.071 * Math.pow(Qc, 1 / 3) * Math.pow(Z, 5 / 3) + 0.0018 * Qc;
      } else {
        Mp = 0.032 * Math.pow(Qc, 3 / 5) * Z;
      }

      const K = 0.5;      // 自然排烟，4.6.12
      const Cp = 1.01;    // kJ/(kg·K)
      const T0 = 293.15;  // K
      const rho0 = 1.2;   // kg/m³
      const dT = K * Qc / (Mp * Cp);
      const T = T0 + dT;
      const V = Mp * T / (rho0 * T0);   // m³/s
      const Vh = V * 3600;
      const Areq = V / vEff;            // m²
      const pct = Areq / A * 100;
      const dmin = natStorageDepth(H);
      const dTOK = dT >= 15;

      document.getElementById('natQc').innerText = Math.round(Qc);
      document.getElementById('natZ1').innerText = Z1.toFixed(2);
      document.getElementById('natZCmp').innerText = above ? '>' : '≤';
      document.getElementById('natMp').innerText = Mp.toFixed(3);
      document.getElementById('natDeltaT').innerText = dT.toFixed(1);
      natBadge(document.getElementById('natDeltaTBadge'), dTOK, '温升正常', '温升不足 15℃，按 4.6.8 需调整');
      document.getElementById('natT').innerText = T.toFixed(1);
      document.getElementById('natVol').innerText = Math.round(Vh);
      document.getElementById('natStorage2').innerText = dmin.toFixed(2);
      document.getElementById('natClearH2').innerText = Hq.toFixed(2);
      document.getElementById('natVeff').innerText = vEff.toFixed(2);
      document.getElementById('natVeffNote').innerText = top ? '（顶开窗 = 侧窗风速 × 1.4）' : '（侧窗风速）';
      document.getElementById('natReqArea2').innerText = Areq.toFixed(2);
      document.getElementById('natReqPct').innerText = pct.toFixed(2);
      document.getElementById('natLowerNote').innerText = (H <= 6)
        ? '空间净高 ≤6m，按 4.6.3-1 可直接采用面积法（模式 A，≥2% 房间面积）或机械排烟量 max(60A, 15000) m³/h；本模式为羽流法参考值。'
        : '空间净高 >6m，计算排烟量不应小于表 4.6.3 按净高/场所/喷淋线性插值所得的数值；Q 应按表 4.6.7 取值，请另行复核。';

      const winB = collectNatWindows(H);
      const okB = winB.effIn >= Areq;
      document.getElementById('natPlumeVerdict').innerText =
        '窗明细可计入有效面积 ' + winB.effIn.toFixed(2) + ' m² / 所需 ' + Areq.toFixed(2) +
        ' m² → ' + (okB ? '满足' : '不满足，尚缺 ' + (Areq - winB.effIn).toFixed(2) + ' m²');
      const badgeB = document.getElementById('natPlumeVerdictBadge');
      badgeB.className = okB ? 'status-badge status-pass' : 'status-badge status-warn';
      badgeB.innerText = okB ? '校核合格' : '校核不通过';
      renderNatConclusion(winB, Areq, 'plume');
      renderNatWinCheck(winB, Areq);
      updateNatWinQuick();
    }

    updateNatFormula(mode);
    document.getElementById('natResult').style.display = 'block';
  }

  // 页面加载即生成窗户明细示例（脚本位于 body 末尾，DOM 已就绪）
  initNatWindows();

  function matchStandardSize(area) {
    const standardSizes = [
      { name: "630 × 400 mm", area: 0.252 },
      { name: "630 × 630 mm", area: 0.396 },
      { name: "800 × 500 mm", area: 0.400 },
      { name: "800 × 630 mm", area: 0.504 },
      { name: "1000 × 500 mm", area: 0.500 },
      { name: "1000 × 630 mm", area: 0.630 },
      { name: "1250 × 630 mm", area: 0.787 },
      { name: "1500 × 800 mm", area: 1.200 }
    ];
    for (let size of standardSizes) {
      if (size.area >= area) {
        return `${size.name} (推荐尺寸)`;
      }
    }
    return `需定制大尺寸风口 (≥ ${area.toFixed(2)} m²)`;
  }

  function matchStandardDuct(area) {
    const standardDucts = [
      { name: "800 × 400 mm", area: 0.32 },
      { name: "1000 × 500 mm", area: 0.50 },
      { name: "1250 × 500 mm", area: 0.625 },
      { name: "1250 × 630 mm", area: 0.787 },
      { name: "1600 × 630 mm", area: 1.008 },
      { name: "2000 × 800 mm", area: 1.60 }
    ];
    for (let duct of standardDucts) {
      if (duct.area >= area) {
        return `${duct.name} (推荐尺寸)`;
      }
    }
    return `建议增大管道截面 (≥ ${area.toFixed(2)} m²)`;
  }
</script>

</body>
</html>
