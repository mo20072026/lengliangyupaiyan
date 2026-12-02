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

    .ns-checks { display: flex; flex-wrap: wrap; gap: 10px 20px; margin: 6px 0 4px;
      font-size: 13px; color: var(--text-main); }
    .ns-checks label { display: flex; align-items: center; gap: 6px; font-weight: 500; }
    .ns-checks input { width: auto; }
    .ns-hit { display: flex; gap: 12px; flex-wrap: wrap; padding: 6px 9px; margin-bottom: 6px;
      border-radius: 6px; font-size: 13px; line-height: 1.7; border: 1px solid #e5e6eb; }
    .ns-hit.yes { background: #fff1f0; border-color: #ffa39e; }
    .ns-hit.no  { background: #f6ffed; border-color: #b7eb8f; }
    .ns-hit .cd { font-weight: 700; color: #1d39c4; min-width: 92px; }
    .ns-boundary { font-size: 12px; line-height: 1.9; color: #8c6b00; }
    .ns-field .ns-hintline { font-size: 12px; line-height: 1.5; color: #1d39c4;
      margin-top: 4px; min-height: 18px; }
    .ns-field.off { opacity: .55; }
    .ns-field.off input { background: #f2f3f5; border-color: #d9d9d9;
      color: #8c8c8c; cursor: not-allowed; }
    .ns-field.off label { color: #8c8c8c; }
    .ns-field.off .ns-hintline { color: #8c8c8c; }
    .ns-checks label.off { opacity: .45; }
    .ns-checks label.off input { cursor: not-allowed; }
    .ns-input-tip { font-size: 12px; line-height: 1.7; color: #1d39c4;
      background: #f0f5ff; border: 1px solid #adc6ff; border-radius: 6px;
      padding: 7px 10px; margin: 0 0 12px; }
    .scope-note { font-size: 12px; line-height: 1.8; color: #7a4b00;
      background: #fffbe6; border: 1px solid #ffe58f; border-radius: 6px;
      padding: 9px 12px; margin: 0 0 14px; }
    .scope-note > strong { color: #ad6800; font-size: 13px; }
    .scope-note ul { margin: 6px 0 0; padding-left: 18px; }
    .scope-note li { margin: 4px 0; }
    .scope-note b { color: #ad6800; }
    /* v7：两页共用的应否设排烟判定区（单一 DOM 节点，随页签移动） */
    .ns-judge-panel { margin: 0 0 14px; padding: 12px 14px 4px; border: 1px solid #adc6ff;
      border-radius: 8px; background: #f7faff; }
    .ns-judge-panel .section-title { margin-top: 2px; }
    .ns-page-hint { font-size: 12px; line-height: 1.8; color: #7a4b00; background: #fffbe6;
      border: 1px solid #ffe58f; border-left: 4px solid #faad14; border-radius: 6px;
      padding: 8px 11px; margin: 0 0 14px; }
    .ns-page-hint strong { color: #ad6800; }
    .ns-consistency { font-size: 12.5px; line-height: 1.85; color: #595959;
      background: #fafafa; border: 1px dashed #d9d9d9; border-radius: 6px;
      padding: 7px 10px; margin: 8px 0 10px; }
    .ns-cons-row { padding: 2px 0; }
    .ns-cons-row .warn { color: #cf1322; }
    .ns-cons-row .ok { color: #389e0d; }
    .ns-consistency strong { color: #1d39c4; }
    .ns-mirror { margin-top: 6px; padding-top: 6px; border-top: 1px dashed #ffe58f;
      color: #1d39c4; font-weight: 600; }
    .ns-mirror strong { color: #cf1322; }
  </style>
</head>
<body>

<div class="container">
  <h1>HVAC 暖通空调与防排烟综合计算小程序</h1>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('hvac')">空调冷量/风量负荷及管径计算</button>
    <button class="tab-btn" onclick="switchTab('smoke')">排烟风管与风口尺寸校核与选型</button>
    <button class="tab-btn" onclick="switchTab('natural')">自然排烟计算（窗户明细）</button>
    <button class="tab-btn" onclick="switchTab('cooling')">根据冷量选风管与水/冷媒管径</button>
  </div>

  <!-- 选项卡 1：暖通负荷及水/冷媒管径计算 -->
  <div id="hvac" class="tab-content active">
    <div class="scope-note" id="hvacScope">
      <strong>⚠️ 规范定位与适用边界（暖通空调负荷 / 管径估算，非防排烟计算）</strong>
      <ul>
        <li><b>阶段限定（GB 50736-2012 7.2.1 强条、GB 55015-2021 3.2.1 全文强制）：</b>本页按「建筑面积 × 冷负荷指标」估算冷量，<b>仅可用于方案设计或初步设计阶段的必要估算</b>；施工图设计必须对每个房间进行热负荷与逐项逐时冷负荷计算，按 7.2.10 取逐时综合最大值，并按 7.2.11(1、3) 计入新风冷负荷、再热负荷及附加冷负荷。本页结果不得直接作为施工图设计、设备选型或审查的唯一依据。</li>
        <li>冷负荷指标预设值（150 / 200 / 250 / 300 W/m²）、匹数换算（1 HP ≈ 2.5 kW）、冷媒铜管分档、水管按公称直径近似内径，均为工程经验值，国家标准无对应表格；「匹」非法定计量单位。冷冻水 / 冷却水管径为按经济流速试算的初选值，未按比摩阻、沿程阻力及最不利环路校核。全空气风量按 9K 送风温差估算，仅适用于送风口高度 ≤5m 的舒适性空调（GB 50736-2012 表 7.4.10-1：≤5m 为 5~10℃、>5m 为 10~15℃），高大空间须另按高度取值并校核换气次数（不宜小于 5 次/h）。</li>
        <li><b>本页未纳入、正式设计须另行校核：</b>最小新风量（GB 50736-2012 3.0.6(1) 强条，办公室 30 m³/(h·人)）；节能强条（GB 55015-2021 3.2.8 冷水机组装机容量按计算冷负荷直接选定、不得另作附加且比值 ≤1.1，3.2.9 / 3.2.11 COP 与 IPLV，3.2.12 多联机能效）；风系统单位风量耗功率 Ws（GB 50189-2015 4.3.22，风量 >10000 m³/h 时适用）；冷凝水管道（GB 50736-2012 8.5.23 六款：水封、坡度、扫除口、防结露、空气隔断、按流量与坡度定管径）；多联机安全（GB 50736-2012 8.3.4(1)、8.3.5(4) 强条：最大配管长度 / 高差 / 制冷剂充注量与泄漏浓度）；通风空调系统防火（GB 55037-2022 6.3.5、GB 50016-2014(2018) 9.3.11 的 70℃ 防火阀）；消声隔振、绝热防腐与施工验收（GB 50243-2016）。</li>
        <li>冷却水流量按冷冻水流量 ×1.25（冷凝散热）估算，<b>与「热回收」无关</b>。冷凝水管径按冷量分档、坡度提示 0.010 / 0.008 / 0.005 各有出处：泄水支管 ≥0.010（GB 50736-2012 8.5.23-2、GB 50738-2011 11.3.5 支管 1%）、干管 ≥0.008（GB 50738-2011 11.3.5 干管 0.8%）与 ≥0.005（GB 50736-2012 8.5.23-2 干管）；但规范按<b>管段类型</b>而非冷量分档，且不替代 8.5.23 六款（水封 / 扫除口 / 防结露 / 空气隔断 / 按流量与坡度定管径）的逐款校核。</li>
      </ul>
    </div>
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
      <div class="result-item">冷冻水管径建议: <span class="highlight-blue" id="chilledWaterPipe">--</span> (按 1.2 m/s 经济流速试算，非规范限值)</div>
      
      <div class="result-item" style="margin-top:8px;">冷却水流量 (温差 5℃，按冷凝热 1.25 倍估算): <span id="coolingWaterFlow">0</span> m³/h</div>
      <div class="result-item">冷却水管径建议: <span class="highlight-blue" id="coolingWaterPipe">--</span> (按 1.5 m/s 经济流速试算，非规范限值)</div>

      <div class="result-item" style="margin-top:8px;">冷凝水管径建议: <span class="highlight" id="condensatePipe">--</span> (按冷量及无压坡度排水推荐)</div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>三、冷媒铜管管径建议 (VRF氟系统机组)</h2>
      <div class="result-item">冷媒气管建议 (低压管): <span class="highlight-blue" id="refrigGasPipe">--</span></div>
      <div class="result-item">冷媒液管建议 (高压管): <span class="highlight-blue" id="refrigLiquidPipe">--</span></div>
    </div>
  </div>

  <!-- 选项卡 2：机械排烟风管与风口尺寸校核与选型 -->
  <div id="smoke" class="tab-content">
    <!-- v7：应否设排烟判定改为机械 / 自然两页共用的单一节点，随页签在 #nsSlotSmoke / #nsSlotNatural 之间移动 -->
    <div id="nsSlotSmoke">
      <div id="nsJudgePanel" class="ns-judge-panel">
      <div class="section-title">应否设置排烟设施 · 判定（GB 55037-2022 第 8.2 节）｜机械 / 自然两页共用</div>
      <div class="nat-hint">本页只回答「这个场所/部位要不要设排烟」，不计算排烟量。现行强制性工程建设规范 <strong>GB 55037-2022《建筑防火通用规范》</strong>（2023-06-01 实施，全文强制）8.2.2 / 8.2.5 按「场所性质 + 面积 + 走道长度 + 楼层 + 有无可开启外窗」组合判定；现行标准与之不一致的以其为准。本判定区为<strong>机械排烟 / 自然排烟两页共用的同一份表单</strong>：切换页签时自动跟随，参数与结论只有一份，任一侧修改两页同步；<strong>本判定不自动改写两页的计算输入</strong>，数值一致性请在下方结果中核对。</div>

      <div class="section-title">1. 场所与部位参数</div>
      <div class="form-grid">
        <div class="form-group">
          <label>场所 / 部位类型:</label>
          <select id="nsPlace" onchange="syncNeedSmokeInputs()">
            <option value="pub_occupied" selected>公共建筑 · 房间（经常有人停留，8.2.2-7）</option>
            <option value="pub_combustible">公共建筑 · 房间（可燃物较多，8.2.2-8）</option>
            <option value="atrium">中庭（8.2.2-9，无面积阈值）</option>
            <option value="corridor_civil">民用建筑 · 疏散走道（8.2.2-10）</option>
            <option value="corridor_ind">厂房 / 仓库 · 疏散走道（8.2.2-10）</option>
            <option value="entertainment">歌舞娱乐放映游艺场所（8.2.2-6）</option>
            <option value="ind_c_ground">地上丙类生产场所 / 丙类厂房内房间（8.2.2-1）</option>
            <option value="ind_c_under">地下 / 半地下丙类生产场所（8.2.2-2）</option>
            <option value="ind_d_ground">地上丁类生产场所（8.2.2-3）</option>
            <option value="ind_d_under">地下 / 半地下丁类生产场所（8.2.2-4）</option>
            <option value="ind_c_store">地上丙类库房（8.2.2-5）</option>
            <option value="nowin_room">无可开启外窗 · 房间（8.2.5-1）</option>
            <option value="nowin_area">无可开启外窗 · 区域（8.2.5-2）</option>
          </select>
        </div>
        <div class="form-group ns-field" id="nsGrpA">
          <label id="nsLblA">建筑面积 A (m²)</label>
          <input type="number" id="nsArea" value="120" min="0" step="1">
          <div class="ns-hintline" id="nsHintA">判定阈值：A &gt; 100 ㎡</div>
        </div>
        <div class="form-group ns-field off" id="nsGrpL">
          <label id="nsLblL">疏散走道长度 L (m)</label>
          <input type="number" id="nsCorridorL" value="25" min="0" step="1" disabled>
          <div class="ns-hintline" id="nsHintL">本类型不适用</div>
        </div>
        <div class="form-group ns-field off" id="nsGrpT">
          <label id="nsLblT">房间总建筑面积 (m²)</label>
          <input type="number" id="nsTotalArea" value="150" min="0" step="1" disabled>
          <div class="ns-hintline" id="nsHintT">本类型不适用</div>
        </div>
      </div>
      <div class="ns-input-tip" id="nsInputTip">当前场所只需填写「建筑面积 A（m²）」，其余数值框与不适用的附加条件已置灰</div>
      <div class="section-title">2. 附加条件（影响命中条款）</div>
      <div class="ns-checks">
        <label id="nsChkUnderground" class="off"><input type="checkbox" id="nsUnderground" onchange="syncNeedSmokeInputs()" disabled> 地下 / 半地下</label>
        <label id="nsChkFloor4" class="off"><input type="checkbox" id="nsFloor4" onchange="syncNeedSmokeInputs()" disabled> 地上第四层及以上楼层</label>
        <label id="nsChkH32" class="off"><input type="checkbox" id="nsH32" onchange="syncNeedSmokeInputs()" disabled> 建筑高度 &gt; 32m（厂房 / 仓库走道取 20m 阈值）</label>
        <label id="nsChkOccupied" class="off"><input type="checkbox" id="nsOccupied" onchange="syncNeedSmokeInputs()" disabled> 经常有人停留或可燃物较多</label>
      </div>
      <div class="nat-hint">附加条件按上方「场所 / 部位类型」自动启用，不适用的条件会置灰且不参与判定。「经常有人停留或可燃物较多」是 8.2.2-1、8.2.2-7、8.2.5 等条款的前提；若实际不满足，相应条款不适用，请以建筑实际使用功能复核。8.2.5 两类场所本身即指「无可开启外窗」，已按无外窗判定。</div>

      <button class="btn-submit" onclick="calcNeedSmoke()">一键判定应否设置排烟</button>

      <div class="result-card" id="nsResult" style="display:none;">
        <h2>判定结果 · GB 55037-2022 8.2（与 GB 55036-2022 11.3 配套）</h2>
        <div class="nat-concl" id="nsVerdict"></div>
        <div class="ns-consistency" id="nsConsistency"></div>
        <div id="nsHits"></div>
        <div class="notice-box">
          <strong>⚠️ 适用边界（本工具未覆盖，需另行核实）：</strong>
          <ul class="ns-boundary">
            <li>汽车库 / 修车库（8.2.3、GB 50067）：除敞开式汽车库、地下一层中建筑面积 &lt;1000m² 的汽车库与修车库外均应设置；其排烟量与防烟分区按 GB 50067 专项规范，本工具不计算。</li>
            <li>人防工程（GB 50098）、通行机动车的一 / 二 / 三类城市交通隧道（8.2.4）、地铁等专项规范未纳入。</li>
            <li>GB 51251-2017 第 5 章「系统控制」、第 6~8 章施工 / 验收 / 维护，以及防烟系统（加压送风，GB 55036-2022 11.2）未做完整核实。</li>
            <li>各地方标准与属地消防审查要点可能严于国标，未纳入；GB 51251-2017 是否存在局部修订条文未核实。</li>
            <li>表 4.6.3 / 表 4.6.7 数值来自公开网络转录，正式设计与审查应以国家标准正式出版文本为准。</li>
            <li>本判定只是「应否设置」的条文对照，不替代消防设计文件与审查结论。</li>
          </ul>
        </div>
        <div class="formula-box" id="nsBasis"></div>
      </div>
      </div>
    </div>
    <div class="ns-page-hint" id="smokeJudgeHint">本页计算前请先在上方「应否设置排烟设施判定」确认是否应设；该判定区为机械 / 自然两页共用，切换页签时自动跟随、参数与结论同步。<strong>判定不自动改写本页计算输入</strong>，请按下方结果自行核对数值一致性。同一防烟分区应采用同一种排烟方式（GB 55036-2022 11.3.1，现行强条；GB 51251-2017 4.1.1 优先自然排烟）。<div class="ns-mirror" id="smokeJudgeMirror">尚未判定：请在上方共用判定区点「一键判定应否设置排烟」。</div></div>
    
    <div class="section-title">0. 计算工况与规范口径（GB 51251-2017 4.6 / GB 55036-2022 11.1）</div>
    <div class="form-grid">
      <div class="form-group">
        <label>计算工况:</label>
        <select id="smokeWorkCond" onchange="toggleSmokeCond()">
          <option value="room" selected>房间 / 防烟分区（H ≤ 6m，4.6.3-1）</option>
          <option value="corridor_only">仅走道 / 回廊（4.6.3 注 3，≥13000）</option>
          <option value="room_corridor">房间 + 走道（4.6.3 注 4，走道按 60A 且 ≥13000）</option>
          <option value="high6">净高 &gt; 6m（4.6.3-2 / 表 4.6.3）</option>
          <option value="atrium">中庭（4.6.5）</option>
        </select>
      </div>
      <div class="form-group" id="smHigh6Group" style="display:none;">
        <label>&gt;6m 场所类别（表 4.6.3）:</label>
        <select id="smokePlaceClass">
          <option value="office" selected>办公室 / 学校</option>
          <option value="shop">商店 / 展览厅</option>
          <option value="factory">厂房 / 其他公共建筑</option>
          <option value="store">仓库</option>
        </select>
      </div>
      <div class="form-group" id="smAtrium1" style="display:none;">
        <label>中庭周围场所（4.6.5）:</label>
        <select id="smokeAtriumMode">
          <option value="yes" selected>周围场所设有排烟系统</option>
          <option value="no">仅回廊设排烟系统</option>
        </select>
      </div>
      <div class="form-group" id="smAtrium2" style="display:none;">
        <label>周围最大防烟分区排烟量 (m³/h):</label>
        <input type="number" id="smokeAtriumVmax" value="24000" min="1" step="1000">
      </div>
      <div class="form-group" id="smCorridorLGroup" style="display:none;">
        <label>走道长度 L (m，注 3 两端窗间距用):</label>
        <input type="number" id="smokeCorridorL" value="25" min="1" step="1">
      </div>
      <div class="form-group">
        <label>防烟分区长边长度 (m，表 4.2.4 校核):</label>
        <input type="number" id="smokeLongSide" value="30" min="1" step="1">
      </div>
      <div class="form-group">
        <label>走道宽度 (m，表 4.2.4 注 1):</label>
        <input type="number" id="smokeWalkWidth" value="2.0" min="0.1" step="0.1">
      </div>
      <div class="form-group">
        <label>排烟风管材质（4.4.7）:</label>
        <select id="smokeDuctMat">
          <option value="metal" selected>金属风管（限值 ≤ 20 m/s）</option>
          <option value="nonmetal">非金属风管（限值 ≤ 15 m/s）</option>
        </select>
      </div>
      <div class="form-group">
        <label>单口最大允许排烟量口径:</label>
        <select id="smokeVmaxMode" onchange="toggleSmokeCond()">
          <option value="simple" selected>工程近似（有喷淋 12000 / 无喷淋 25000）</option>
          <option value="formula">按 4.6.14 公式计算</option>
        </select>
      </div>
      <div class="form-group" id="smGammaGroup" style="display:none;">
        <label>排烟位置系数 γ（1.0 / 0.5）:</label>
        <input type="number" id="smokeGamma" value="1.0" min="0.5" max="1" step="0.5">
      </div>
      <div class="form-group" id="smDbGroup" style="display:none;">
        <label>db：排烟口下沿至储烟仓下沿 (m):</label>
        <input type="number" id="smokeDb" value="0.5" min="0.01" step="0.05">
      </div>
      <div class="form-group" id="smDTGroup" style="display:none;">
        <label>烟层温升 ΔT (K，按 4.6.12):</label>
        <input type="number" id="smokeDT" value="200" min="1" step="10">
      </div>
      <div class="form-group">
        <label>系统负担防烟分区数（4.6.4）:</label>
        <input type="number" id="smokeSysZones" value="1" min="1" step="1">
      </div>
    </div>
    <div class="nat-hint">选「仅走道 / 房间+走道」时，上方「防烟分区面积」请填<strong>走道面积</strong>；选「净高 &gt;6m / 中庭」时按所选工况取表值，不再用 60A。表 4.6.3 为<strong>计算值</strong>，设计 / 选型风量 = 1.2 × 计算值（GB 55036-2022 11.1.4、GB 51251-2017 4.6.1 条文说明），风口、风管、风机均按设计风量计算。</div>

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
      <div class="result-item">计算所需排烟量 V_calc（表 4.6.3 为计算值）: <span class="highlight" id="totalSmokeVol">0</span> m³/h</div>
      <div class="result-item">设计 / 选型风量 V_design = 1.2 × V_calc（GB 55036-2022 11.1.4）: <span class="highlight" id="smokeDesignVol">0</span> m³/h</div>
      <div class="result-item" style="font-size:12px;">计算依据: <span id="smokeBasis">--</span></div>
      <div class="result-item" style="font-size:12px;">风机选型: <span id="smokeFanNote">--</span></div>
      <div class="result-item">单口防“吸穿”最大允许排烟量 (Q_max): <span class="highlight-blue" id="qMaxLimit">0</span> m³/h</div>
      <div class="result-item" style="font-size:12px;color:#595959;">Q_max 口径: <span id="smokeQmaxNote">--</span></div>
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
      <div class="result-item">排烟管道实际截面风速: <span class="highlight" id="ductVelocity">0</span> m/s（当前材质限值 &le; <span id="smokeDuctLimit">20</span> m/s，4.4.7）</div>

      <hr style="margin:12px 0; border:0; border-top:1px dashed #d9d9d9;">
      <div class="section-title">补充校核（4.5 补风 / 4.2.4 防烟分区 / 4.6.4 多分区）</div>
      <div class="result-item">防烟分区限值校核: <span id="smokeZoneVerdict" class="status-badge">--</span></div>
      <ul id="smokeExtra" style="font-size:12px;line-height:1.9;color:#595959;margin-left:18px;"></ul>

      <div class="notice-box">
        <strong>⚠️ 机械排烟设置与规范复核提示（GB 51251-2017 / GB 55036-2022）：</strong>
        <ul>
          <li><strong>距安全出口（4.4.12-5）：</strong> 排烟口与附近安全出口相邻边缘沿走道方向的水平距离<span style="color:#d9363e;font-weight:bold;">不应小于 1.5m</span>。</li>
          <li><strong>服务半径（4.4.12）：</strong> 防烟分区内任一点与最近排烟口的水平距离<span style="color:#d9363e;font-weight:bold;">不应大于 30m</span>。</li>
          <li><strong>排烟口位置（4.4.12-2，已更正）：</strong> 宜设在顶棚或靠近顶棚的墙面、应设在储烟仓内；走道 / 净高 ≤3m 区域可设于净空高度 1/2 以上；侧墙设置时最近边缘距吊顶 ≤0.5m。<em>原「墙面上边缘距室内地坪 ≥2.0m」查无规范依据，已删除</em>——2.0m 实为 4.3.3-5「防火墙两侧自然排烟窗最近边缘水平距离 ≥2.0m」，属误植。</li>
          <li><strong>风口风速（4.4.12-6、-7）：</strong> 单个排烟口排烟量不应大于按 4.6.14 / 附录 B 计算的最大允许排烟量；排烟口风速不宜大于 10 m/s。</li>
          <li><strong>补风（4.5）：</strong> 除地上建筑的走道或建筑面积 &lt;500m² 的房间外应设补风系统（4.5.1）；补风量 ≥ 排烟量 50%（4.5.2）；同一防烟分区时补风口设在储烟仓下沿以下、与排烟口水平距离 ≥5m（4.5.4）；机械补风口 ≤10 m/s、人员密集 ≤5、自然补风口 ≤3（4.5.6）。</li>
          <li><strong>排烟方式（GB 55036-2022 11.3.1，现行强条）：</strong> 同一防烟分区应采用同一种排烟方式，不得自然与机械混用；GB 51251-2017 4.1.1 要求优先采用自然排烟。</li>
          <li><strong>风机选型（GB 55036-2022 11.1.4）：</strong> 排烟风机公称风量 ≥ 计算所需风量的 1.2 倍（原 4.6.1 强条已由通规承接）。</li>
          <li><strong>防烟分区（4.2.4 / 11.3.2）：</strong> 不应跨越防火分区；H≤3m ≤500㎡/长边 ≤24m，3&lt;H≤6m ≤1000㎡/≤36m，H&gt;6m ≤2000㎡/≤60m；走道宽 ≤2.5m 长边 ≤60m；工业建筑自然排烟长边 ≤8H。</li>
          <li><strong>适用边界：</strong> 汽车库（GB 50067）、人防、隧道、地铁等专项规范，地方标准，第 5~8 章系统控制 / 施工验收，固定窗（4.4.14~4.4.16）与排烟防火阀（4.4.10）等构造要求未纳入；表 4.6.3 / 4.6.7 数值来自公开网络转录，正式设计以国家标准出版文本为准。</li>
        </ul>
      </div>
    </div>

  </div>

  <!-- 选项卡 3：自然排烟计算（独立页签，窗户明细 + 双口径校核） -->
  <div id="natural" class="tab-content">
    <!-- v7：共用判定区的自然页挂载点（初始为空，switchTab 时由 moveNeedSmokePanel 移入） -->
    <div id="nsSlotNatural"></div>
    <div class="ns-page-hint" id="natJudgeHint">本页计算前请先在上方「应否设置排烟设施判定」确认是否应设；该判定区为机械 / 自然两页共用，切换页签时自动跟随、参数与结论同步。<strong>判定不自动改写本页计算输入</strong>，请按下方结果自行核对数值一致性。同一防烟分区应采用同一种排烟方式（GB 55036-2022 11.3.1，现行强条；GB 51251-2017 4.1.1 优先自然排烟）。<div class="ns-mirror" id="natJudgeMirror">尚未判定：请在上方共用判定区点「一键判定应否设置排烟」。</div></div>
    <div class="section-title">自然排烟计算（GB 51251-2017）</div>
    <div class="nat-hint">按 <strong>GB 55036-2022 11.3.1</strong>（现行全文强制），同一防烟分区应采用同一种排烟方式，不得与机械排烟混用；GB 51251-2017 4.1.1 要求优先采用自然排烟（原 4.1.2 强条已由通规承接）。两种口径可切换，结果需按规范全文、表 4.6.3 / 表 4.6.7 复核，并以国家标准出版文本为准。</div>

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
            <option value="atrium">中庭（按 4.6.5 专用规定，非面积比例）</option>
            <option value="custom">自定义比例</option>
          </select>
        </div>
        <div class="form-group" id="natCustomRatioGroup" style="display:none;">
          <label>自定义所需面积比例 (%):</label>
          <input type="number" id="natCustomRatio" value="2" step="0.1" min="0.1">
        </div>
        <div class="form-group" id="natAtrium1" style="display:none;">
          <label>中庭周围场所（4.6.5）:</label>
          <select id="natAtriumMode">
            <option value="yes" selected>周围场所设有排烟系统（风速 ≤ 0.5 m/s）</option>
            <option value="no">仅回廊设排烟系统（风速 ≤ 0.4 m/s）</option>
          </select>
        </div>
        <div class="form-group" id="natAtrium2" style="display:none;">
          <label>周围最大防烟分区排烟量 (m³/h):</label>
          <input type="number" id="natAtriumVmax" value="24000" min="1" step="1000">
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
          <label>场所 / 喷淋（表 4.6.3 侧窗风速 + 表 4.6.7 Q 下限）:</label>
          <select id="natPlumeCase" onchange="syncNatCase()">
            <option value="office_no">办公室 / 学校 · 无喷淋（v=0.94，Q≥6.0MW）</option>
            <option value="office_yes" selected>办公室 / 学校 · 有喷淋（v=0.64，Q≥1.5MW）</option>
            <option value="shop_no">商店 / 展览厅 · 无喷淋（v=1.06，Q≥10.0MW）</option>
            <option value="shop_yes">商店 / 展览厅 · 有喷淋（v=0.78，Q≥3.0MW）</option>
            <option value="factory_no">厂房 / 其他公建 · 无喷淋（v=1.01，Q≥8.0MW）</option>
            <option value="factory_yes">厂房 / 其他公建 · 有喷淋（v=0.74，Q≥2.5MW）</option>
            <option value="store_no">仓库 · 无喷淋（v=1.26，Q≥20.0MW）</option>
            <option value="store_yes">仓库 · 有喷淋（v=0.84，Q≥4.0MW）</option>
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
        <div class="result-item">机械排烟对照量 V（房间按 4.6.3-1，中庭按 4.6.5）: <span id="natMechV">0</span> m³/h</div>
        <div class="result-item">水平距离 L 校核: <span id="natDistVerdict">--</span></div>
      </div>

      <div class="win-check" id="natWinCheck"></div>

      <div id="natPlumeRows" style="display:none;">
        <div class="result-item">热释放速率对流部分 Qc = 0.7Q: <span class="highlight-blue" id="natQc">0</span> kW</div>
        <div class="result-item">火焰极限高度 Z1 = 0.166·Qc^(2/5): <span id="natZ1">0</span> m（Z <span id="natZCmp"></span> Z1）</div>
        <div class="result-item">轴对称型烟羽流质量流量 Mρ（4.6.11-1）: <span class="highlight" id="natMp">0</span> kg/s</div>
        <div class="result-item">烟层温升 ΔT = K·Qc/(Mρ·Cp)，K=0.5（4.6.12）: <span id="natDeltaT">0</span> K <span id="natDeltaTBadge" class="status-badge">--</span></div>
        <div class="result-item">烟层平均温度 T = T0 + ΔT（T0=293.15K）: <span id="natT">0</span> K</div>
        <div class="result-item">羽流法计算排烟量 V = Mρ·T/(ρ0·T0)，ρ0=1.2（4.6.13）: <span class="highlight" id="natVol">0</span> m³/h</div>
        <div class="result-item">表 4.6.7 Q 下限 / 采用值: <span class="highlight-blue" id="natQMin">0</span> kW / <span id="natQUsed">0</span> kW <span id="natQNote"></span></div>
        <div class="result-item">表 4.6.3 排烟量下限（>6m 插值）: <span id="natTable463">--</span> m³/h</div>
        <div class="result-item">规范采用排烟量 V_used = max(羽流法, 表 4.6.3)（4.6.3-2）: <span class="highlight" id="natVolUsed">0</span> m³/h</div>
        <div class="result-item">储烟仓最小厚度 d_min（4.6.2）: <span id="natStorage2">0</span> m；最小清晰高度 Hq: <span id="natClearH2">0</span> m</div>
        <div class="result-item">采用排烟口处风速 v_eff: <span id="natVeff">0</span> m/s <span id="natVeffNote"></span></div>
        <div class="result-item">所需有效排烟面积 A_req = V_used/(3600·v_eff)（4.6.3 注 2）: <span class="highlight" id="natReqArea2">0</span> m²</div>
        <div class="result-item">A_req 占防烟分区面积比例: <span class="highlight-blue" id="natReqPct">0</span> %</div>
        <div class="result-item"><strong>下限复核（4.6.3-2 / 表 4.6.3 / 表 4.6.7）:</strong> <span id="natLowerNote"></span></div>
        <div class="result-item"><strong>窗明细实得面积校核:</strong> <span id="natPlumeVerdict">--</span> <span id="natPlumeVerdictBadge" class="status-badge">--</span></div>
      </div>

      <div class="notice-box">
        <strong>⚠️ 自然排烟规范复核提示（GB 51251-2017 / GB 55036-2022）：</strong>
        <ul>
          <li><strong>水平距离（4.3.2）：</strong> 防烟分区内任一点至最近自然排烟窗（口）<span style="color:#d9363e;font-weight:bold;">不应大于 30m</span>；公共建筑净高 ≥6m 且具有自然对流条件时可至 37.5m，工业建筑尚不应大于空间净高的 2.8 倍。</li>
          <li><strong>储烟仓（4.6.2）：</strong> 自然排烟时厚度<span style="color:#d9363e;font-weight:bold;">不应小于空间净高的 20%，且不应小于 500mm</span>；其底部距地面高度应大于最小清晰高度。</li>
          <li><strong>有效面积（4.3.5）：</strong> 开窗角 &gt;70° 按窗面积计；≤70° 的悬窗按水平投影、平开窗按竖向投影；推拉窗按开启最大窗口面积；百叶窗按有效开口面积；顶部 / 外墙平推窗分别按 1/2、1/4 周长与平推距离乘积且不大于窗面积。</li>
          <li><strong>设置高度（4.3.3-1）：</strong> 外墙上的自然排烟窗应在储烟仓以内；走道、室内净高 ≤3m 的区域可设于室内净高 1/2 以上。窗与储烟仓重叠高度按工程折算，仅重叠部分计入有效面积。</li>
          <li><strong>开启方向（4.3.3-3）：</strong> 房间面积 ≤200m² 时，自然排烟窗（口）的开启方向可不限；防火墙两侧排烟窗最近边缘水平距离 ≥2.0m（4.3.3-5）。</li>
          <li><strong>开启装置（4.3.6）：</strong> 高位不便直接开启的窗应设距地 1.3m~1.5m 手动开启装置；净空 &gt;9m 中庭、面积 &gt;2000m² 的营业厅/展览厅/多功能厅尚应设集中手动与自动开启设施。</li>
          <li><strong>分散布置（4.3.3-4）：</strong> 自然排烟窗宜分散均匀布置，每组长度不宜大于 3.0m。</li>
          <li><strong>顶开窗（4.6.3 注 2）：</strong> 自然排烟窗（口）面积＝计算排烟量 ÷ 排烟口处风速；顶开窗风速可按侧窗口部风速的 1.4 倍计。</li>
          <li><strong>中庭（4.6.5，已内置工况）：</strong> 周围场所设排烟时中庭排烟量按周围最大防烟分区排烟量 2 倍且 ≥107000 m³/h、自然排烟窗风速 ≤0.5 m/s；仅回廊设排烟时 ≥40000 m³/h、风速 ≤0.4 m/s。模式 A 选「中庭」即按此反算 A_req。<em>原「中庭 5% 工程惯例」无规范依据已删除</em>——5% 实为 4.4.15-3 中庭固定窗（可破拆玻璃）总面积比例，不是自然排烟窗有效面积比例。</li>
          <li><strong>中庭定义（GB 51251-2017 2.1.1）：</strong> 贯通三层或三层以上、对边最小净距离 ≥6m、贯通空间最小投影面积 &gt;100m² 的室内空间，且二层或二层以上周边设有与其连通的使用场所或回廊；周边用固定防火分隔的属「高大空间」。</li>
          <li><strong>补风（4.5，现行）：</strong> 除地上建筑的走道或建筑面积 &lt;500m² 的房间外应设置补风系统（4.5.1）；<span style="color:#d9363e;font-weight:bold;">补风量不应小于排烟量的 50%</span>（4.5.2）；同一防烟分区时补风口应设在储烟仓下沿以下、与排烟口水平距离 ≥5m（4.5.4）；机械补风口 ≤10 m/s、人员密集 ≤5、自然补风口 ≤3 m/s（4.5.6）。<em>原提示「补风口有效面积 ≥ 排烟开口 1/2」查无条文出处、且与「风量 50%」不等价，已按 4.5 全条改写。</em></li>
          <li><strong>排烟方式（GB 55036-2022 11.3.1，现行强条）：</strong> 同一防烟分区应采用同一种排烟方式；GB 51251-2017 4.1.1 优先采用自然排烟。</li>
          <li><strong>Q 与排烟量下限（4.6.7 / 4.6.3-2）：</strong> Q 不应小于表 4.6.7 数值，净高 &gt;8m 时即使有喷淋也按无喷淋；&gt;6m 场所计算排烟量不应小于表 4.6.3 插值值（&gt;9m 按 9m）。模式 B 已按 max(羽流法, 表 4.6.3) 采用。</li>
          <li><strong>适用边界：</strong> 本工具按轴对称型烟羽流计算，阳台溢出型 / 窗口型（4.6.11）、4.6.15 进气口截面积试算、固定窗（4.4.14~4.4.16）、系统控制（第 5 章）与施工验收（第 6~8 章）未覆盖；汽车库（GB 50067）、人防、隧道、地铁等专项规范及地方标准未纳入；表 4.6.3 / 4.6.7 数值来自公开网络转录，正式设计须以国家标准出版文本与属地审查要点为准。</li>
        </ul>
      </div>

      <div class="formula-box" id="natFormula"></div>
    </div>
  </div>

  <!-- 选项卡 4：根据冷量直接推荐风管及管径 -->
  <div id="cooling" class="tab-content">
    <div class="scope-note" id="coolingScope">
      <strong>⚠️ 规范定位与适用边界（按已知冷量反算风管 / 管径，非防排烟计算）</strong>
      <ul>
        <li><b>阶段限定（GB 50736-2012 7.2.1 强条、GB 55015-2021 3.2.1 全文强制）：</b>本页由「已知系统冷量」反算风量、风管与各类管径，属方案 / 初步设计阶段的估算与初选；施工图阶段冷量本身须按逐项逐时冷负荷计算确定（7.2.10、7.2.11(1、3)），本页结果不得直接作为设备选型、风管定型或审查的唯一依据。</li>
        <li>全空气风量按 9K 送风温差（空气密度 1.2 kg/m³、比热 1.005 kJ/(kg·K)）估算，该温差仅适用于送风口高度 ≤5m 的舒适性空调（GB 50736-2012 表 7.4.10-1：≤5m 为 5~10℃、>5m 为 10~15℃），高大空间须另按高度取值并校核换气次数；<b>未校核最小新风量</b>（GB 50736-2012 3.0.6(1) 强条）与气流组织。风管尺寸按用户设定风速取矩形标准规格试算，<b>未校核单位风量耗功率 Ws</b>（GB 50189-2015 4.3.22，风量 >10000 m³/h 时适用）、风管漏风量、长宽比、消声隔振与机外余压（GB 50243-2016）。</li>
        <li><b>本页未纳入、正式设计须另行校核：</b>通风空调风管穿越防火分区 / 机房 / 变形缝应设 70℃ 防火阀，穿越部位应做耐火封堵与风管耐火保护（GB 55037-2022 6.3.5、GB 50016-2014(2018) 9.3.11 / 6.3.5）；与排烟系统合用时按 280℃ 排烟防火阀及联动要求（GB 55036-2022 11.3.5）；冷凝水管道 GB 50736-2012 8.5.23 六款；多联机 GB 50736-2012 8.3.4(1)、8.3.5(4) 强条（配管长度 / 高差 / 制冷剂充注量与泄漏浓度）；冷源能效 COP / IPLV / 多联机能效（GB 55015-2021 3.2.9 / 3.2.11 / 3.2.12）。</li>
        <li>冷媒铜管分档为厂商经验值（管径实由配管长度、落差与分歧管后容量决定）；水管按公称直径近似内径、按经济流速试算，未按比摩阻校核；冷却水流量按冷冻水 ×1.25（冷凝散热）估算，与「热回收」无关。正式设计以设备厂家样本与国家标准出版文本为准。</li>
      </ul>
    </div>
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
      <div class="result-item">冷冻水管径建议: <span class="highlight-blue" id="cChilledPipe">--</span> (按 1.2 m/s 经济流速试算，非规范限值)</div>
      
      <div class="result-item" style="margin-top:8px;">冷却水流量 (ΔT=5℃，按冷凝热 1.25 倍估算): <span id="cCoolingFlow">0</span> m³/h</div>
      <div class="result-item">冷却水管径建议: <span class="highlight-blue" id="cCoolingPipe">--</span> (按 1.5 m/s 经济流速试算，非规范限值)</div>

      <div class="result-item" style="margin-top:8px;">冷凝水管径建议: <span class="highlight" id="cCondensatePipe">--</span> (按无压坡度排水推荐)</div>

      <hr style="margin:14px 0; border:0; border-top:1px dashed #d9d9d9;">

      <h2>四、冷媒铜管管径建议 (VRF氟系统机组)</h2>
      <div class="result-item">冷媒气管建议 (低压管): <span class="highlight-blue" id="cRefrigGasPipe">--</span></div>
      <div class="result-item">冷媒液管建议 (高压管): <span class="highlight-blue" id="cRefrigLiquidPipe">--</span></div>
    </div>
  </div>
</div>

<script>
  // 通用页签切换：按 onclick 参数匹配按钮，不再依赖硬编码索引（页签为 4 个；判定区并入机械 / 自然两页）
  function switchTab(tabId) {
    const btns = document.querySelectorAll('.tab-btn');
    document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
    btns.forEach(btn => {
      const call = btn.getAttribute('onclick') || '';
      btn.classList.toggle('active', call === "switchTab('" + tabId + "')");
    });
    const panel = document.getElementById(tabId);
    if (panel) panel.classList.add('active');
    moveNeedSmokePanel(tabId);
  }

  // v7：应否设排烟判定区为单一 DOM 节点，随页签在机械 / 自然两页的挂载点之间移动。
  // 表单只有一份 → id 全局唯一、参数与结论天然共享、任一侧修改两页同步。
  function moveNeedSmokePanel(tabId) {
    var panel = document.getElementById('nsJudgePanel');
    if (!panel) return;
    var host = (tabId === 'natural')
      ? document.getElementById('nsSlotNatural')
      : document.getElementById('nsSlotSmoke');
    if (!host) return;
    if (panel.parentNode !== host) host.appendChild(panel);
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

  // --- 第五页：直接根据冷量计算各系统管径逻辑 ---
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

  // --- 第二页：机械排烟风管与风口选型逻辑 ---
  function toggleSmokeCond() {
    const cond = document.getElementById('smokeWorkCond').value;
    const vm = document.getElementById('smokeVmaxMode').value;
    const show = function (id, on) {
      const e = document.getElementById(id);
      if (e) e.style.display = on ? 'flex' : 'none';
    };
    show('smHigh6Group', cond === 'high6');
    show('smAtrium1', cond === 'atrium');
    show('smAtrium2', cond === 'atrium');
    show('smCorridorLGroup', cond === 'corridor_only' || cond === 'room_corridor');
    show('smGammaGroup', vm === 'formula');
    show('smDbGroup', vm === 'formula');
    show('smDTGroup', vm === 'formula');
  }

  // --- 第二页：机械排烟系统计算（v4 现行规范口径） ---
  function calcSmoke() {
    const num = function (id, d) {
      const e = document.getElementById(id);
      const v = parseFloat(e && e.value);
      return isFinite(v) ? v : d;
    };
    const sv = function (id, d) {
      const e = document.getElementById(id);
      return (e && e.value !== undefined && e.value !== '') ? e.value : d;
    };
    const area = num('smokeArea', 400);
    const H = num('spaceHeight', 3.8);
    const sprinkler = sv('hasSprinkler', 'yes') === 'yes';
    const ratio = num('openRatio', 75) / 100;
    const cond = sv('smokeWorkCond', 'room');
    const cls = sv('smokePlaceClass', 'office');
    const ductMat = sv('smokeDuctMat', 'metal');
    const vmaxMode = sv('smokeVmaxMode', 'simple');
    const longSide = num('smokeLongSide', 30);
    const walkW = num('smokeWalkWidth', 2.0);
    const sysZones = Math.max(1, Math.round(num('smokeSysZones', 1)));
    const corridorL = num('smokeCorridorL', 25);

    let Vcalc = 0, basis = '';
    const extra = [];

    if (cond === 'room') {
      Vcalc = Math.max(area * 60, 15000);
      basis = '4.6.3-1（H≤6m 房间）：V_calc = max(60A, 15000) = max(60×' + area.toFixed(0) + ', 15000)';
    } else if (cond === 'corridor_only') {
      Vcalc = Math.max(13000, 60 * area);
      basis = '4.6.3 注 3：仅走道 / 回廊设排烟，机械排烟量 ≥13000 m³/h；本工具取 max(13000, 60×走道面积) 偏安全';
      extra.push('自然排烟替代路径（注 3）：走道两端（侧）各设 ≥2m² 自然排烟窗，且两侧窗间距 ≥ 走道长度的 2/3 = ' +
        (corridorL * 2 / 3).toFixed(1) + 'm（本例 L=' + corridorL.toFixed(0) + 'm）');
    } else if (cond === 'room_corridor') {
      Vcalc = Math.max(60 * area, 13000);
      basis = '4.6.3 注 4：房间与走道均设排烟时，走道排烟量按 60 m³/(h·m²) 计算且 ≥13000 m³/h（A 请填走道面积）';
      extra.push('自然排烟替代路径（注 4）：走道设有效面积 ≥ 走道 / 回廊建筑面积 2% 的自然排烟窗');
    } else if (cond === 'high6') {
      const t = table463(H, cls, sprinkler);
      Vcalc = t.v;
      basis = '4.6.3-2 / 表 4.6.3：H=' + H.toFixed(1) + 'm（>9m 按 9m，中间线性插值）→ 取 ' + t.hUsed.toFixed(1) +
        'm 档；' + (t.sprinklerUsed ? '有喷淋' : '无喷淋') + '、场所 ' + cls + ' → V_calc = ' + Math.round(Vcalc) + ' m³/h';
      if (H > 8 && sprinkler) extra.push('4.6.3 注 / 4.6.7：净高 >8m 时即使有喷淋也按无喷淋取值（本例已按无喷淋）');
      extra.push('表 4.6.3 侧窗口部风速 ' + t.vWind.toFixed(2) + ' m/s；若采用自然排烟，所需有效开窗面积 ≈ V_calc /(3600×v) = ' +
        (Vcalc / (3600 * t.vWind)).toFixed(2) + ' m²（顶开窗 v×1.4）');
    } else if (cond === 'atrium') {
      const around = sv('smokeAtriumMode', 'yes') === 'yes';
      const vzone = num('smokeAtriumVmax', 24000);
      if (around) {
        Vcalc = Math.max(2 * vzone, 107000);
        basis = '4.6.5-1：周围场所设排烟时，V_calc = max(2×周围最大防烟分区排烟量, 107000) = max(2×' +
          Math.round(vzone) + ', 107000)';
        extra.push('中庭自然排烟（4.6.5-1）：按此排烟量、排烟窗处风速 ≤0.5 m/s → 有效开窗面积 ≥ ' +
          (Vcalc / (3600 * 0.5)).toFixed(2) + ' m²');
      } else {
        Vcalc = 40000;
        basis = '4.6.5-2：周围场所不设排烟、仅回廊设时，中庭排烟量 ≥40000 m³/h（回廊另按 4.6.3 第 3 款）';
        extra.push('中庭自然排烟（4.6.5-2）：风速 ≤0.4 m/s → 有效开窗面积 ≥ ' +
          (Vcalc / (3600 * 0.4)).toFixed(2) + ' m²');
      }
    } else {
      Vcalc = Math.max(area * 60, 15000);
      basis = '（未识别工况，回退 4.6.3-1）';
    }

    // 设计风量：GB 55036-2022 11.1.4 / GB 51251-2017 4.6.1 条文说明「表 4.6.3 为计算值，设计值还应 ×1.2」
    const Vdesign = Vcalc * 1.2;
    const Vsel = Vdesign;   // 下游（风口 / 风管 / 风机）按设计风量

    // 单口最大允许排烟量：工程近似 或 4.6.14 公式
    let qMax, qMaxNote;
    if (vmaxMode === 'formula') {
      const gamma = num('smokeGamma', 1.0);
      const db = Math.max(0.01, num('smokeDb', 0.5));
      const dT = Math.max(1, num('smokeDT', 200));
      qMax = 4.16 * gamma * Math.pow(db, 2.5) * Math.sqrt(dT / 293.15) * 3600;
      qMaxNote = '4.6.14 公式 Vmax = 4.16·γ·db^(5/2)·√(ΔT/T0)（γ=' + gamma.toFixed(2) + '、db=' + db.toFixed(2) +
        'm、ΔT=' + dT.toFixed(0) + 'K、T0=293.15K）；db 为排烟口下沿至储烟仓下沿距离，ΔT 应按 4.6.12 计算，此处为工程输入值';
    } else {
      qMax = sprinkler ? 12000 : 25000;
      qMaxNote = '工程近似值（有喷淋 12000 / 无喷淋 25000 m³/h），非规范算法；规范应按 4.6.14 公式或附录 B 计算，可切换上方「单口上限口径」';
    }

    const minPortCount = Math.max(1, Math.ceil(Vsel / qMax));
    const singlePortVol = Vsel / minPortCount;

    // 风口（按设计风量）
    const portMode = sv('portSizeMode', 'manual');
    let portW = 0, portH = 0, portEffArea = 0, portV = 0, portDisplayStr = '';
    if (portMode === 'manual') {
      portW = num('portWidth', 1000) / 1000;
      portH = num('portHeight', 630) / 1000;
      const grossArea = portW * portH;
      portEffArea = grossArea * ratio;
      portV = singlePortVol / (3600 * portEffArea);
      portDisplayStr = (portW * 1000) + ' × ' + (portH * 1000) + ' mm (外框 ' + grossArea.toFixed(2) +
        ' m², 有效 ' + portEffArea.toFixed(2) + ' m²)';
    } else {
      const reqEffArea = singlePortVol / (3600 * 10);
      portDisplayStr = matchStandardSize(reqEffArea / ratio);
      portV = 10.0;
    }
    const portBadge = document.getElementById('portVelocityBadge');
    portBadge.className = portV <= 10 ? 'status-badge status-pass' : 'status-badge status-warn';
    portBadge.innerText = portV <= 10 ? '风速合格 (≤10m/s)' : '风速超标! (>10m/s)';

    // 风管（限值按材质，自动选型基准与判定限值统一）
    const ductLimit = (ductMat === 'metal') ? 20 : 15;
    const ductMode = sv('ductSizeMode', 'manual');
    let ductW = 0, ductH = 0, ductArea = 0, ductV = 0, ductDisplayStr = '';
    if (ductMode === 'manual') {
      ductW = num('ductWidth', 1250) / 1000;
      ductH = num('ductHeight', 500) / 1000;
      ductArea = ductW * ductH;
      ductV = Vsel / (3600 * ductArea);
      ductDisplayStr = (ductW * 1000) + ' × ' + (ductH * 1000) + ' mm (截面积 ' + ductArea.toFixed(2) + ' m²)';
    } else {
      const reqDuctArea = Vsel / (3600 * ductLimit);
      ductDisplayStr = matchStandardDuct(reqDuctArea);
      ductV = ductLimit;
    }
    const ductBadge = document.getElementById('ductVelocityBadge');
    ductBadge.className = ductV <= ductLimit ? 'status-badge status-pass' : 'status-badge status-warn';
    ductBadge.innerText = ductV <= ductLimit ? '风管风速合格 (≤' + ductLimit + 'm/s)' : '风管风速偏高! (>' + ductLimit + 'm/s)';

    // 4.5 补风
    const exempt = (cond === 'corridor_only') || (cond === 'room' && area < 500);
    const makeupV = exempt ? 0 : Vsel * 0.5;
    if (exempt) {
      extra.push('补风（4.5.1）：地上建筑的走道，或建筑面积 <500m² 的房间可不设专用补风系统；若设补风，补风量 ≥ ' +
        Math.round(Vsel * 0.5) + ' m³/h（4.5.2，按设计风量 50% 计）');
    } else {
      extra.push('补风（4.5.1 / 4.5.2）：应设置补风系统，补风量 ≥ 排烟量 50% → ≥ ' + Math.round(makeupV) +
        ' m³/h（本工具按设计风量计，偏安全）');
    }
    extra.push('补风口设置（4.5.4 / 4.5.6）：同一防烟分区时补风口应设在储烟仓下沿以下、与排烟口水平距离 ≥5m；机械补风口 ≤10 m/s（人员密集 ≤5）、自然补风口 ≤3 m/s');

    // 4.2.4 防烟分区限值
    let zoneA, zoneL;
    if (H <= 3) { zoneA = 500; zoneL = 24; }
    else if (H <= 6) { zoneA = 1000; zoneL = 36; }
    else { zoneA = 2000; zoneL = 60; }
    let longLimit = zoneL, longNote = '';
    if (walkW <= 2.5) { longLimit = 60; longNote = '走道宽 ≤2.5m，按 4.2.4 注 1 长边放宽至 60m'; }
    if (H > 9) longNote += (longNote ? '；' : '') + '净高 >9m，按 4.2.4 注 2 防烟分区之间可不设挡烟设施';
    const zoneOK = area <= zoneA && longSide <= longLimit;
    extra.push('防烟分区（4.2.4 / 11.3.2）：A=' + area.toFixed(0) + '㎡（限值 ' + zoneA + '㎡）、长边=' + longSide.toFixed(0) +
      'm（限值 ' + longLimit + 'm）→ ' + (zoneOK ? '满足表 4.2.4' : '超出表 4.2.4，应重新划分防烟分区') +
      (longNote ? '；' + longNote : '') + '。表 4.2.4「净高 >6m 且具自然对流条件长边 ≤75m」仅见考试资料、国标表注未载，本工具不采信。');

    // 4.6.4 多防烟分区系统风量
    if (sysZones > 1) {
      extra.push('多防烟分区（4.6.4）：本结果为单个防烟分区；系统负担 ' + sysZones + ' 个分区时，H≤6m 应按同一防火分区中任意两个相邻分区排烟量之和的最大值、H>6m 按最大一个分区的排烟量计算系统风量，不同净高场所分别计算后取最大值。');
    }

    const set = function (id, txt) { const e = document.getElementById(id); if (e) e.innerText = txt; };
    set('totalSmokeVol', Math.round(Vcalc));
    set('smokeDesignVol', Math.round(Vdesign));
    set('smokeBasis', basis);
    set('smokeQmaxNote', qMaxNote);
    set('qMaxLimit', Math.round(qMax));
    set('minPortCount', minPortCount);
    set('portSizeDisplay', portDisplayStr);
    set('portVelocity', portV.toFixed(2));
    set('ductSizeDisplay', ductDisplayStr);
    set('ductVelocity', ductV.toFixed(2));
    set('smokeDuctLimit', String(ductLimit));
    set('smokeFanNote', '排烟风机公称风量应 ≥ ' + Math.round(Vdesign) + ' m³/h（GB 55036-2022 11.1.4；GB 51251-2017 4.6.1 条文说明：表 4.6.3 为计算值，设计值还应 ×1.2）');
    const ex = document.getElementById('smokeExtra');
    if (ex) ex.innerHTML = extra.map(function (s) { return '<li>' + s + '</li>'; }).join('');
    const zv = document.getElementById('smokeZoneVerdict');
    if (zv) {
      zv.innerText = zoneOK ? '合格' : '不合格';
      zv.className = zoneOK ? 'status-badge status-pass' : 'status-badge status-warn';
    }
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
    const v = document.getElementById('natPlaceType').value;
    document.getElementById('natCustomRatioGroup').style.display = (v === 'custom') ? 'flex' : 'none';
    const a1 = document.getElementById('natAtrium1');
    const a2 = document.getElementById('natAtrium2');
    if (a1) a1.style.display = (v === 'atrium') ? 'flex' : 'none';
    if (a2) a2.style.display = (v === 'atrium') ? 'flex' : 'none';
  }

  // 表 4.6.3 侧窗口部风速（m/s）：四类场所 × 无/有喷淋，共 8 值
  function syncNatCase() {
    const vMap = { office_no: 0.94, office_yes: 0.64, shop_no: 1.06, shop_yes: 0.78,
                   factory_no: 1.01, factory_yes: 0.74, store_no: 1.26, store_yes: 0.84 };
    const key = document.getElementById('natPlumeCase').value;
    if (vMap[key] !== undefined) {
      document.getElementById('natWindV').value = vMap[key];
    }
  }
  // 复用场所/喷淋下拉推断表 4.6.7 类别与表 4.6.3 类别，避免重复输入
  function natQCaseFromPlume(k) {
    if (k.indexOf('office_') === 0) return 'office';
    if (k.indexOf('shop_') === 0) return 'shop';
    if (k.indexOf('factory_') === 0) return 'factory';
    if (k.indexOf('store_') === 0) return 'store';
    return 'other';
  }
  function natSprinklerFromPlume(k) { return k.indexOf('_no') < 0; }
  function natTableClsFromPlume(k) {
    if (k.indexOf('office_') === 0) return 'office';
    if (k.indexOf('shop_') === 0) return 'shop';
    if (k.indexOf('factory_') === 0) return 'factory';
    if (k.indexOf('store_') === 0) return 'store';
    return 'office';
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
        'A_req = A × p（p=2% 房间/走道，GB 51251-2017 4.6.3-1、-4）；中庭不适用面积比例法，按 4.6.5 由排烟量 V 与风速 0.5/0.4 m/s 反算 A_req = V/(3600·v)（原「中庭 5% 工程惯例」已删除，5% 实为 4.4.15-3 中庭固定窗比例）<br>' +
        'η 按 4.3.5 逐窗取值：开窗角 >70° 为 1；≤70° 悬窗/平开窗按投影 sinθ；推拉窗/百叶窗按有效开口系数（见上方明细每行）<br>' +
        'd_min = max(0.2H, 0.5m)（4.6.2）；Hq = H/2（H≤3m）或 1.6+0.1H（4.6.9）；V_min = max(60A, 15000) m³/h<br>' +
        'A_eff = Σ[W · h_in · n · η]（h_in 为窗与储烟仓重叠高度，4.3.3-1 / 4.3.5 / 4.6.2）；窗底 z &gt;1.5m 需按 4.3.6 设手动开启装置';
    } else {
      box.innerHTML = '<strong>模式 B 公式与依据（GB 51251-2017 4.6.6~4.6.13、4.6.3 注 2）：</strong><br>' +
        'Qc = 0.7Q；Z1 = 0.166·Qc^(2/5)<br>' +
        'Mρ = 0.071·Qc^(1/3)·Z^(5/3) + 0.0018·Qc（Z > Z1）；Mρ = 0.032·Qc^(3/5)·Z（Z ≤ Z1）<br>' +
        'ΔT = K·Qc/(Mρ·Cp)，K=0.5（自然排烟）、Cp=1.01 kJ/(kg·K)；T = T0 + ΔT<br>' +
        'V = Mρ·T/(ρ0·T0)，T0=293.15K、ρ0=1.2 kg/m³；V_used = max(羽流法 V, 表 4.6.3 插值下限)（4.6.3-2）<br>' +
        'Q 按表 4.6.7 下限取值（>8m 有喷淋按无喷淋）；A_req = V_used/(3600·v_eff)；顶开窗 v_eff = 1.4 × v_侧窗';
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
      let Vmin;
      if (place === 'atrium') {
        // 4.6.5：中庭不适用面积比例法，按排烟量与排烟窗风速反算所需有效面积
        const around = (function () { const e = document.getElementById('natAtriumMode'); return !e || e.value !== 'no'; })();
        const vzone = num('natAtriumVmax', 24000);
        Vmin = around ? Math.max(2 * vzone, 107000) : 40000;
        const vAtr = around ? 0.5 : 0.4;
        p = (Vmin / (3600 * vAtr)) / A;
        pNote = '中庭按 4.6.5：V=' + Math.round(Vmin) + ' m³/h、排烟窗风速 ≤' + vAtr +
          ' m/s → A_req = V/(3600·v) = ' + (Vmin / (3600 * vAtr)).toFixed(2) +
          ' m²（原「中庭 5% 工程惯例」无规范依据已删除；5% 实为 4.4.15-3 中庭固定窗比例）';
      } else {
        if (place === 'custom') { p = num('natCustomRatio', 2) / 100; pNote = '按自定义比例计'; }
        Vmin = Math.max(60 * A, 15000);
      }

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
      const caseKey = (function () { const e = document.getElementById('natPlumeCase'); return e ? e.value : 'office_yes'; })();
      const qcls = natQCaseFromPlume(caseKey);
      const qsp = natSprinklerFromPlume(caseKey);
      const qm = q467Min(qcls, qsp, H);
      const Qeff = Math.max(Q, qm.q);          // 4.6.7：Q 不应小于表 4.6.7 值
      const vInput = num('natWindV', 0.64);
      const top = document.getElementById('natTopVent').value === 'yes';
      const Zin = parseFloat(document.getElementById('natZ').value);
      if (A <= 0 || H <= 0 || Q <= 0 || vInput <= 0) {
        alert('请输入有效的净高、面积、热释放速率与排烟口风速'); return;
      }

      const Hq = natClearHeight(H);
      const Z = (isFinite(Zin) && Zin > 0) ? Zin : Hq;
      const vEff = top ? vInput * 1.4 : vInput;

      const Qc = 0.7 * Qeff;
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
      // 4.6.3-2：>6m 场所计算排烟量不应小于表 4.6.3 插值值；>9m 按 9m、中间线性插值
      const t463 = (H > 6) ? table463(H, natTableClsFromPlume(caseKey), qsp) : null;
      const Vtable = t463 ? t463.v : 0;
      const Vused = Math.max(Vh, Vtable);
      const Areq = (Vused / 3600) / vEff;   // m²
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
      document.getElementById('natQMin').innerText = Math.round(qm.q);
      document.getElementById('natQUsed').innerText = Math.round(Qeff);
      document.getElementById('natQNote').innerText = (Qeff > Q
        ? '（输入 Q=' + Math.round(Q) + ' kW 小于表 4.6.7 下限，已按下限采用）'
        : '（输入 Q 不低于表 4.6.7 下限）') + (H > 8 && qsp ? '；净高 >8m 有喷淋按无喷淋' : '');
      document.getElementById('natTable463').innerText = Vtable > 0 ? Math.round(Vtable) : '（H≤6m 不适用）';
      document.getElementById('natVolUsed').innerText = Math.round(Vused);
      document.getElementById('natStorage2').innerText = dmin.toFixed(2);
      document.getElementById('natClearH2').innerText = Hq.toFixed(2);
      document.getElementById('natVeff').innerText = vEff.toFixed(2);
      document.getElementById('natVeffNote').innerText = top ? '（顶开窗 = 侧窗风速 × 1.4）' : '（侧窗风速）';
      document.getElementById('natReqArea2').innerText = Areq.toFixed(2);
      document.getElementById('natReqPct').innerText = pct.toFixed(2);
      document.getElementById('natLowerNote').innerText = (H <= 6)
        ? '空间净高 ≤6m：按 4.6.3-1 应优先采用模式 A（≥2% 房间面积）或机械排烟量 max(60A, 15000) m³/h；本模式羽流法计算值仅作参考，未取表 4.6.3 下限。'
        : '空间净高 >6m：按 4.6.3-2 计算排烟量不应小于表 4.6.3 数值（本例 ' + Math.round(Vtable) +
          ' m³/h），本工具取 max(羽流法 ' + Math.round(Vh) + ', 表值) = ' + Math.round(Vused) +
          ' m³/h；Q 按表 4.6.7 下限 ' + Math.round(qm.q) + ' kW 校核（采用 ' + Math.round(Qeff) +
          ' kW）；>9m 按 9m、中间线性插值。';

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

  // ===== v4 现行规范常量与「应否设排烟」判定 =====
  // 表 4.6.3：计算排烟量（×10⁴ m³/h），净高档 6/7/8/9m；侧窗口部风速 m/s。>9m 按 9m，中间线性插值（4.6.3 注 1）
  var T463 = {
    office:  { no: [12.2, 13.9, 15.8, 17.8], yes: [5.2, 6.3, 7.4, 8.7],  vNo: 0.94, vYes: 0.64 },
    shop:    { no: [17.6, 19.6, 21.8, 24.2], yes: [7.8, 9.1, 10.6, 12.2], vNo: 1.06, vYes: 0.78 },
    factory: { no: [15.0, 16.8, 18.9, 21.1], yes: [7.0, 8.2, 9.6, 11.1],  vNo: 1.01, vYes: 0.74 },
    store:   { no: [30.1, 32.8, 35.4, 38.5], yes: [9.3, 10.8, 12.4, 14.2], vNo: 1.26, vYes: 0.84 }
  };
  var HGRID = [6, 7, 8, 9];
  // 表 4.6.7：火灾达到稳态时热释放速率 Q 下限（kW）；净高 >8m 时按无喷淋（4.6.7）
  var Q467 = {
    office:  { no: 6000,  yes: 1500 },
    shop:    { no: 10000, yes: 3000 },
    other:   { no: 8000,  yes: 2500 },
    garage:  { no: 3000,  yes: 1500 },
    factory: { no: 8000,  yes: 2500 },
    store:   { no: 20000, yes: 4000 }
  };

  // 表 4.6.3 插值：返回 {v: m³/h, vWind: m/s, hUsed: m, sprinklerUsed}
  function table463(H, cls, sprinkler) {
    const t = T463[cls] || T463.office;
    const h = Math.max(6, Math.min(9, H));
    const sp = (H > 8) ? false : sprinkler;      // 4.6.7 / 4.6.3 注：>8m 有喷淋按无喷淋
    const arr = sp ? t.yes : t.no;
    const vWind = sp ? t.vYes : t.vNo;
    let val;
    if (h <= 6) val = arr[0];
    else if (h >= 9) val = arr[3];
    else {
      const lo = Math.floor(h), i = lo - 6, f = h - lo;
      val = arr[i] + (arr[i + 1] - arr[i]) * f;
    }
    return { v: val * 10000, vWind: vWind, hUsed: h, sprinklerUsed: sp, cls: cls };
  }

  // 表 4.6.7 Q 下限：返回 {q: kW, sprinklerUsed}
  function q467Min(cls, sprinkler, H) {
    const q = Q467[cls] || Q467.office;
    const sp = (H > 8) ? false : sprinkler;
    return { q: sp ? q.yes : q.no, sprinklerUsed: sp };
  }

  // 场所类型下拉显示文本（避免依赖 selectedOptions，兼容本地验证沙箱）
  var NS_LABEL = {
    pub_occupied: '公共建筑·房间（经常有人停留）', pub_combustible: '公共建筑·房间（可燃物较多）',
    atrium: '中庭', corridor_civil: '民用建筑·疏散走道', corridor_ind: '厂房/仓库·疏散走道',
    entertainment: '歌舞娱乐放映游艺场所', ind_c_ground: '地上丙类生产场所/丙类厂房房间',
    ind_c_under: '地下/半地下丙类生产场所', ind_d_ground: '地上丁类生产场所',
    ind_d_under: '地下/半地下丁类生产场所', ind_c_store: '地上丙类库房',
    nowin_room: '无可开启外窗·房间', nowin_area: '无可开启外窗·区域'
  };

  // v5：按场所类型联动，只启用 1 个数值输入与相关附加条件
  var NS_INPUT_MATRIX = {
    pub_occupied:    { field: 'A', thr: 'A &gt; 100 ㎡', checks: [] },
    pub_combustible: { field: 'A', thr: 'A &gt; 300 ㎡', checks: [] },
    atrium:          { field: '',  thr: '中庭无面积豁免，凡中庭均应设置', checks: [] },
    corridor_civil:  { field: 'L', thr: 'L &gt; 20 m', checks: [] },
    corridor_ind:    { field: 'L', thr: 'H&gt;32m 时 L&gt;20m，其他 L&gt;40m', checks: ['nsH32'] },
    entertainment:   { field: 'T', thr: '房间总建筑面积 T &gt; 100 ㎡', checks: ['nsUnderground', 'nsFloor4'] },
    ind_c_ground:    { field: 'A', thr: 'A &gt; 300 ㎡ 且经常有人停留或可燃物较多', checks: ['nsOccupied'] },
    ind_c_under:     { field: 'A', thr: 'A &gt; 100 ㎡', checks: [] },
    ind_d_ground:    { field: 'A', thr: 'A &gt; 5000 ㎡', checks: [] },
    ind_d_under:     { field: 'A', thr: 'A &gt; 1000 ㎡', checks: [] },
    ind_c_store:     { field: 'A', thr: 'A &gt; 300 ㎡', checks: [] },
    nowin_room:      { field: 'A', thr: 'A &gt; 50 ㎡ 且经常有人停留或可燃物较多', checks: ['nsOccupied'] },
    nowin_area:      { field: 'T', thr: '总建筑面积 T &gt; 200 ㎡', checks: ['nsOccupied'] }
  };
  var NS_FIELD_META = {
    A: { grp: 'nsGrpA', input: 'nsArea',      hint: 'nsHintA', name: '建筑面积 A（m²）' },
    L: { grp: 'nsGrpL', input: 'nsCorridorL', hint: 'nsHintL', name: '疏散走道长度 L（m）' },
    T: { grp: 'nsGrpT', input: 'nsTotalArea', hint: 'nsHintT', name: '房间总建筑面积（m²）' }
  };
  var NS_CHECK_META = {
    nsUnderground: { label: 'nsChkUnderground' },
    nsFloor4:      { label: 'nsChkFloor4' },
    nsH32:         { label: 'nsChkH32' },
    nsOccupied:    { label: 'nsChkOccupied' }
  };
  function nsActiveField(place) {
    var cfg = NS_INPUT_MATRIX[place] || { field: '', thr: '请重新选择场所类型', checks: [] };
    var f = cfg.field;
    var noArea = false;
    if (place === 'entertainment') {
      var u = document.getElementById('nsUnderground');
      var g = document.getElementById('nsFloor4');
      if ((u && u.checked) || (g && g.checked)) { f = ''; noArea = true; }
    }
    if (place === 'atrium') noArea = true;
    return { field: f, thr: cfg.thr, checks: cfg.checks, noArea: noArea };
  }
  function syncNeedSmokeInputs() {
    var pe = document.getElementById('nsPlace');
    var st = nsActiveField(pe ? pe.value : '');
    Object.keys(NS_FIELD_META).forEach(function (k) {
      var m = NS_FIELD_META[k];
      var on = (k === st.field);
      var grp = document.getElementById(m.grp);
      var inp = document.getElementById(m.input);
      var hint = document.getElementById(m.hint);
      if (grp) grp.classList.toggle('off', !on);
      if (inp) inp.disabled = !on;
      if (hint) hint.innerHTML = on ? ('判定阈值：' + st.thr) : '本类型不适用';
    });
    Object.keys(NS_CHECK_META).forEach(function (id) {
      var m = NS_CHECK_META[id];
      var on = st.checks.indexOf(id) >= 0;
      var e = document.getElementById(id);
      var lab = document.getElementById(m.label);
      if (e) { e.disabled = !on; if (!on) e.checked = false; }
      if (lab) lab.classList.toggle('off', !on);
    });
    var tip = document.getElementById('nsInputTip');
    if (tip) tip.innerHTML = st.field
      ? ('当前场所只需填写「' + NS_FIELD_META[st.field].name + '」，其余数值框与不适用的附加条件已置灰')
      : (placeNoAreaText(pe ? pe.value : '', st));
    return st;
  }
  function placeNoAreaText(place, st) {
    if (place === 'entertainment' && st.noArea)
      return '歌舞娱乐场所设于地下 / 半地下或地上第四层及以上楼层：按 8.2.2-6 无面积条件，无需填写数值';
    if (place === 'atrium')
      return '中庭按 8.2.2-9 无面积豁免，无需填写数值';
    return '本类型无需填写数值，其余数值框已置灰';
  }

  // GB 55037-2022 8.2.2 / 8.2.5 逐款判定
  function judgeNeedSmoke(p) {
    const hits = [];
    let required = false;
    const A = p.A, L = p.L, T = p.totalA;
    function add(code, txt, req, note) {
      hits.push({ code: code, text: txt, required: !!req, note: note || '' });
      if (req) required = true;
    }
    switch (p.place) {
      case 'pub_occupied':
        add('8.2.2-7', '公共建筑内建筑面积大于 100㎡ 且经常有人停留的房间（本例 A=' + A.toFixed(0) + '㎡）',
            A > 100, '前提：经常有人停留；A>100㎡ 应设置'); break;
      case 'pub_combustible':
        add('8.2.2-8', '公共建筑内建筑面积大于 300㎡ 且可燃物较多的房间（本例 A=' + A.toFixed(0) + '㎡）',
            A > 300, '前提：可燃物较多；A>300㎡ 应设置'); break;
      case 'atrium':
        add('8.2.2-9', '中庭', true, '中庭无面积豁免，凡中庭均应设置；定义见 GB 51251-2017 2.1.1'); break;
      case 'corridor_civil':
        add('8.2.2-10', '民用建筑内长度大于 20m 的疏散走道（本例 L=' + L.toFixed(0) + 'm）',
            L > 20, 'L>20m 应设置'); break;
      case 'corridor_ind': {
        const lim = p.h32 ? 20 : 40;
        add('8.2.2-10', '厂房 / 仓库内疏散走道：' + (p.h32 ? '建筑高度>32m 时 L>20m' : '其他 L>40m') +
            '（本例 L=' + L.toFixed(0) + 'm，阈值 ' + lim + 'm）', L > lim, '按建筑高度是否 >32m 取 20m / 40m'); break;
      }
      case 'entertainment':
        if (p.underground || p.floor4plus)
          add('8.2.2-6', '歌舞娱乐放映游艺场所设于地下 / 半地下或地上第四层及以上楼层', true, '此情形无面积条件');
        else
          add('8.2.2-6', '歌舞娱乐放映游艺场所设于其他楼层且房间总建筑面积大于 100㎡（本例 ' + T.toFixed(0) + '㎡）',
              T > 100, 'T>100㎡ 应设置'); break;
      case 'ind_c_ground':
        add('8.2.2-1', '地上丙类生产场所 / 丙类厂房内地上房间：A>300㎡ 且经常有人停留或可燃物较多（本例 A=' + A.toFixed(0) + '㎡）',
            A > 300 && p.occupied, '两条件需同时满足'); break;
      case 'ind_c_under':
        add('8.2.2-2', '地下 / 半地下丙类生产场所：A>100㎡（本例 A=' + A.toFixed(0) + '㎡）', A > 100, ''); break;
      case 'ind_d_ground':
        add('8.2.2-3', '地上丁类生产场所（高温生产工艺丁类厂房除外）：A>5000㎡（本例 A=' + A.toFixed(0) + '㎡）',
            A > 5000, '高温生产工艺丁类厂房不适用本款'); break;
      case 'ind_d_under':
        add('8.2.2-4', '地下 / 半地下丁类生产场所：A>1000㎡（本例 A=' + A.toFixed(0) + '㎡）', A > 1000, ''); break;
      case 'ind_c_store':
        add('8.2.2-5', '地上丙类库房：A>300㎡（本例 A=' + A.toFixed(0) + '㎡）', A > 300, ''); break;
      case 'nowin_room':
        add('8.2.5-1', '经常有人停留或可燃物较多且无可开启外窗的房间：A>50㎡（本例 A=' + A.toFixed(0) + '㎡）',
            A > 50 && p.occupied, '本类型特指无可开启外窗房间'); break;
      case 'nowin_area':
        add('8.2.5-2', '无可开启外窗、单个房间 ≤50㎡ 但总建筑面积 >200㎡ 的区域（本例 ' + T.toFixed(0) + '㎡）',
            T > 200 && p.occupied, '按区域总建筑面积判定'); break;
      default:
        add('—', '未识别的场所类型', false, '请重新选择');
    }
    return { required: required, hits: hits };
  }

  // v7：同一份判定结论写到两页顶部只读镜像，避免两页各填一遍造成打架。
  function renderNsMirror(r, p) {
    var txt = '当前判定：<strong>' +
      (r.required ? '应设置排烟等烟气控制措施' : '按所列条款可不设置排烟设施') +
      '</strong>（' + (NS_LABEL[p.place] || p.place) + '）；判定区为两页共用，参数与结论自动同步。';
    ['smokeJudgeMirror', 'natJudgeMirror'].forEach(function (id) {
      var e = document.getElementById(id);
      if (e) e.innerHTML = txt;
    });
  }

  // v7：「只提示不联动」——判定用数值不覆盖两页计算输入，只做醒目一致性提示。
  function renderNsConsistency(st, p, r) {
    var box = document.getElementById('nsConsistency');
    if (!box) return;
    var readNum = function (id, d) {
      var e = document.getElementById(id);
      var v = parseFloat(e && e.value);
      return isFinite(v) ? v : d;
    };
    var mech = readNum('smokeArea', 400);
    var natA = readNum('natArea', 400);
    var natB = readNum('natPlumeArea', 400);
    var rows = [];
    if (st.field === 'A' || st.field === 'T') {
      var jv = (st.field === 'A') ? p.A : p.totalA;
      var pairs = [['机械页防烟分区面积', mech], ['自然页模式 A 排烟场所面积', natA],
                   ['自然页模式 B 排烟场所面积', natB]];
      var diffs = pairs.filter(function (x) { return Math.abs(x[1] - jv) > 0.5; });
      if (diffs.length) {
        rows.push('<div class="ns-cons-row"><span class="warn">⚠️ 数值不一致：判定用 ' +
          jv.toFixed(0) + ' ㎡，而 ' + diffs.map(function (x) {
            return x[0] + ' ' + x[1].toFixed(0) + ' ㎡';
          }).join('、') + '。<strong>按裁决「只提示不联动」，本工具不自动改写两页计算输入</strong>，请自行核对后分别填写。</span></div>');
      } else {
        rows.push('<div class="ns-cons-row"><span class="ok">✔ 判定用 ' + jv.toFixed(0) +
          ' ㎡ 与两页计算输入一致。</span></div>');
      }
    } else if (st.field === 'L') {
      rows.push('<div class="ns-cons-row"><span>判定用走道长度 L = ' + p.L.toFixed(0) +
        ' m，与两页的面积量纲不同，不做数值比对；请按走道工况自行核对两端排烟口与间距。</span></div>');
    } else {
      rows.push('<div class="ns-cons-row"><span>本类型无面积条件（中庭无面积豁免 / 无面积条件），两页计算输入不受本判定约束。</span></div>');
    }
    if (!r.required) {
      rows.push('<div class="ns-cons-row"><span class="warn">⚠️ 按 GB 55037-2022 8.2 所列条款，本场所<strong>可不设置排烟设施</strong>。'
        + '机械 / 自然两页的排烟量与开窗面积计算结果仅供方案比较，不应作为「必须设置」的依据；'
        + '是否仍按其他条款或地方标准设置，请另行复核。</span></div>');
    }
    rows.push('<div class="ns-cons-row"><span>判定区两页共用：同一防烟分区应采用同一种排烟方式'
      + '（GB 55036-2022 11.3.1，现行强条；GB 51251-2017 4.1.1 优先自然排烟），不得机械与自然混用。</span></div>');
    box.innerHTML = rows.join('');
  }

  function calcNeedSmoke() {
    const num = function (id, d) {
      const e = document.getElementById(id);
      const v = parseFloat(e && e.value);
      return isFinite(v) ? v : d;
    };
    const ck = function (id) { const e = document.getElementById(id); return !!(e && e.checked && !e.disabled); };
    const st = syncNeedSmokeInputs();
    const p = {
      place: document.getElementById('nsPlace').value,
      A: st.field === 'A' ? num('nsArea', 120) : 0,
      L: st.field === 'L' ? num('nsCorridorL', 25) : 0,
      totalA: st.field === 'T' ? num('nsTotalArea', 150) : 0,
      underground: ck('nsUnderground'), floor4plus: ck('nsFloor4'),
      h32: ck('nsH32'), occupied: ck('nsOccupied')
    };
    const r = judgeNeedSmoke(p);
    const v = document.getElementById('nsVerdict');
    let h = '<div class="ct">判定结论（GB 55037-2022 8.2，全文强制）</div>';
    h += '<div class="crow ' + (r.required ? 'bad' : 'good') + '">' +
         '<span><strong>' + (r.required ? '应设置排烟等烟气控制措施' : '按所列条款可不设置排烟设施') + '</strong></span>' +
         '<span>场所：' + (NS_LABEL[p.place] || p.place) + '</span>' +
         '<span>命中 ' + r.hits.filter(function (x) { return x.required; }).length + ' 条应设置条款</span>' +
         '</div>';
    const usedTxt = st.field === 'A' ? ('A = ' + p.A.toFixed(0) + ' ㎡')
      : st.field === 'L' ? ('L = ' + p.L.toFixed(0) + ' m')
      : st.field === 'T' ? ('房间总建筑面积 = ' + p.totalA.toFixed(0) + ' ㎡')
      : '无需数值（无面积条件 / 中庭无面积豁免）';
    const checkNames = { nsUnderground: '地下/半地下', nsFloor4: '4层及以上',
      nsH32: 'H>32m', nsOccupied: '常有人/可燃物多' };
    const extraTxt = st.checks.length ? st.checks.map(function (id) {
      const e = document.getElementById(id);
      return checkNames[id] + '=' + (e && e.checked ? '是' : '否');
    }).join('、') : '本类型无附加条件';
    h += '<div class="crow"><span>判定输入</span><span>' + usedTxt + '</span>' +
         '<span>阈值：' + st.thr + '</span>' +
         '<span>附加条件：' + extraTxt + '</span></div>';
    h += '<div class="crow warn"><span><strong>后续计算</strong></span>' +
         '<span>应设排烟 → <strong>本页</strong>按 4.6.3 算量并做风口 / 风管 / 补风校核（机械排烟）</span>' +
         '<span>或切到「自然排烟计算（窗户明细）」按 4.6.3 与 4.6.5 算有效开窗面积；判定区随页签一同移动，参数无需重填</span>' +
         '<span>同一防烟分区应采用同一种排烟方式（GB 55036-2022 11.3.1，现行强条；GB 51251-2017 4.1.1 优先自然排烟）</span></div>';
    v.innerHTML = h;

    let hs = '<div class="section-title">逐条对照（' + r.hits.length + ' 条）</div>';
    r.hits.forEach(function (x) {
      hs += '<div class="ns-hit ' + (x.required ? 'yes' : 'no') + '">' +
            '<span class="cd">' + x.code + '</span>' +
            '<span><strong>' + (x.required ? '✔ 应设置' : '— 未达到设置条件') + '</strong>　' + x.text + '</span>' +
            (x.note ? '<span style="color:#595959;">' + x.note + '</span>' : '') + '</div>';
    });
    document.getElementById('nsHits').innerHTML = hs;
    document.getElementById('nsBasis').innerHTML =
      '<strong>依据与版本：</strong><br>' +
      'GB 55037-2022《建筑防火通用规范》8.2.2（十款）、8.2.3（汽车库）、8.2.4（隧道）、8.2.5（无可开启外窗房间/区域）——2023-06-01 实施、全文强制，现行标准与之不一致者以其为准。<br>' +
      'GB 55036-2022《消防设施通用规范》11.1.4（风机公称风量 ≥1.2×计算所需风量）、11.3.1（同一防烟分区同一种排烟方式）。<br>' +
      'GB 51251-2017 4.1.1（优先自然排烟）、4.6.3（排烟量）、4.6.5（中庭）、2.1.1（中庭定义：贯通≥3 层、对边最小净距 ≥6m、最小投影面积 >100m²、二层及以上周边有连通场所或回廊）。<br>' +
      '表 4.2.4「净高 >6m 且具有自然对流条件时长边 ≤75m」仅见于考试资料，国标表注未载，<strong>本工具不采信</strong>；按表 4.2.4 正文 H>6m 长边 ≤60m 执行。';
    document.getElementById('nsResult').style.display = 'block';
    renderNsMirror(r, p);
    renderNsConsistency(st, p, r);
  }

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

  // v5：页面载入后按默认场所类型初始化输入区（后置灰不适用的数值框与附加条件）
  syncNeedSmokeInputs();
  // v7：判定区初始归位到机械页挂载点（HTML 静态已在此处，调用一次保证切页后也能复位）
  moveNeedSmokePanel('smoke');
</script>

</body>
</html>
