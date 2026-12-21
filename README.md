> 📩 免费资料：我把《AI 做小游戏踩坑清单》整理好了，留个邮箱直接发你：https://skyeisrich106613.github.io/claim.html
> 仓库代码完全开源免费，邮箱只是用来发资料和后续更新，可随时退订。

[grid-pop.html](https://github.com/user-attachments/files/35690949/grid-pop.html)
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover"
    />
    <meta name="theme-color" content="#07111f" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
    <link
      rel="icon"
      href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%230B1729'/%3E%3Crect x='11' y='11' width='18' height='18' rx='4' fill='%23FFC93C'/%3E%3Crect x='35' y='11' width='18' height='18' rx='4' fill='%23FF6B6B'/%3E%3Crect x='11' y='35' width='18' height='18' rx='4' fill='%232ED8B6'/%3E%3Crect x='35' y='35' width='18' height='18' rx='4' fill='%234D9CFF'/%3E%3C/svg%3E"
    />
    <title>方块大爆炸 · Grid Pop</title>
    <script>
      // 静态 HTML 预览会移除脚本；先加标记，正常运行时隐藏静态兜底图。
      document.documentElement.classList.add('has-scripts');
    </script>
    <style>
      :root {
        color-scheme: dark;
        background: #07111f;
      }

      * {
        box-sizing: border-box;
      }

      html,
      body {
        width: 100%;
        height: 100%;
        margin: 0;
        padding: 0;
        overflow: hidden;
        overscroll-behavior: none;
        background: #07111f;
      }

      body {
        position: fixed;
        inset: 0;
        touch-action: none;
        -webkit-user-select: none;
        user-select: none;
        -webkit-tap-highlight-color: transparent;
        -webkit-touch-callout: none;
        background:
          radial-gradient(ellipse at 15% 10%, rgba(57, 120, 255, 0.14), transparent 55%),
          radial-gradient(ellipse at 90% 75%, rgba(255, 107, 107, 0.08), transparent 50%),
          #07111f;
      }

      #game {
        position: fixed;
        inset: 0;
        display: block;
        width: 100%;
        height: 100%;
        min-width: 1px;
        min-height: 1px;
        touch-action: none;
        outline: none;
        cursor: grab;
        background: transparent;
      }

      #game:active {
        cursor: grabbing;
      }

      #boot-status {
        position: fixed;
        inset: 0;
        z-index: 5;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 24px;
        background:
          radial-gradient(ellipse at 50% 38%, rgba(32, 58, 105, 0.35), transparent 60%),
          #07111f;
        transition: opacity 180ms ease, visibility 180ms ease;
        pointer-events: none;
      }

      #boot-status[data-hidden="true"] {
        opacity: 0;
        visibility: hidden;
      }

      #boot-status[data-hidden="true"] .boot-dot {
        animation: none;
      }

      /* 静态 HTML 文件预览（脚本被沙箱移除）下显示的兜底画面。 */
      #static-preview {
        position: fixed;
        inset: 0;
        z-index: 4;
        display: none;
        overflow: hidden;
        background: #07111f;
      }

      html:not(.has-scripts) #static-preview {
        display: block;
      }

      html:not(.has-scripts) #boot-status {
        display: none;
      }

      html.has-scripts #static-preview {
        display: none;
      }

      #static-preview img {
        display: block;
        width: 100%;
        height: 100%;
        object-fit: cover;
        object-position: top center;
      }

      .static-preview-badge {
        position: absolute;
        top: 12px;
        left: 12px;
        padding: 5px 9px;
        border: 1px solid rgba(255, 201, 60, 0.35);
        border-radius: 999px;
        background: rgba(7, 17, 31, 0.82);
        color: #ffc93c;
        font: 700 11px/1.2 -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
          "Microsoft YaHei", sans-serif;
      }

      .static-preview-note {
        position: absolute;
        left: 14px;
        right: 14px;
        bottom: 14px;
        padding: 10px 12px;
        border: 1px solid rgba(255, 255, 255, 0.1);
        border-radius: 12px;
        background: rgba(7, 17, 31, 0.9);
        color: rgba(232, 238, 255, 0.76);
        font: 500 11px/1.6 -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
          "Microsoft YaHei", sans-serif;
        text-align: center;
      }

      .static-preview-note strong {
        color: #fff;
      }

      .boot-card {
        text-align: center;
        font: 600 13px/1.7 -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
          "Microsoft YaHei", sans-serif;
        color: rgba(213, 225, 255, 0.62);
      }

      .boot-card strong {
        display: block;
        margin-bottom: 8px;
        font-family: "Arial Black", "Segoe UI", sans-serif;
        font-size: clamp(22px, 7vw, 40px);
        font-weight: 900;
        letter-spacing: 0.02em;
        color: #f6f8ff;
      }

      .boot-card strong span {
        color: #ffc93c;
      }

      .boot-card .boot-en {
        margin: 2px 0 10px;
        font: 800 clamp(10px, 2.4vw, 13px)/1 "Segoe UI", sans-serif;
        letter-spacing: 0.34em;
        color: rgba(255, 201, 60, 0.72);
      }

      .boot-card .boot-dot {
        display: inline-block;
        width: 7px;
        height: 7px;
        margin-right: 7px;
        border-radius: 50%;
        background: #ffc93c;
        box-shadow: 0 0 12px rgba(255, 201, 60, 0.7);
        animation: boot-pulse 1.1s ease-in-out infinite;
        vertical-align: 1px;
      }

      @keyframes boot-pulse {
        0%,
        100% {
          opacity: 0.35;
          transform: scale(0.8);
        }
        50% {
          opacity: 1;
          transform: scale(1);
        }
      }

      .sr-only {
        position: absolute;
        width: 1px;
        height: 1px;
        padding: 0;
        margin: -1px;
        overflow: hidden;
        clip: rect(0, 0, 0, 0);
        white-space: nowrap;
        border: 0;
      }

      #boot-error {
        display: none;
        position: fixed;
        left: 16px;
        right: 16px;
        top: 16px;
        z-index: 10;
        padding: 14px 16px;
        border-radius: 12px;
        background: rgba(120, 20, 30, 0.94);
        color: #fff;
        font: 13px/1.6 -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
          "Microsoft YaHei", sans-serif;
        white-space: pre-wrap;
      }
    </style>
  </head>
  <body>
    <canvas id="game" aria-label="方块大爆炸 Grid Pop 方块消除游戏" role="application"></canvas>
    <div id="static-preview" aria-hidden="true">
      <img id="static-preview-image" src="data:image/webp;base64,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" alt="方块大爆炸 Grid Pop 游戏预览" />
      <div class="static-preview-badge">静态预览 · 脚本未执行</div>
      <div class="static-preview-note">
        <strong>HTML 文件预览仅显示静态画面。</strong><br />
        请点击顶部的浏览器标签（地球图标），或打开
        <strong>http://127.0.0.1:4173/</strong>
        开始游玩。
      </div>
    </div>
    <div id="boot-status" role="status" aria-live="polite">
      <div class="boot-card">
        <strong>方块<span>大爆炸</span></strong><div class="boot-en">GRID POP</div>
        <div><span class="boot-dot"></span><span data-boot-message>正在启动…</span></div>
      </div>
    </div>
    <p class="sr-only">
      游戏说明：将下方的方块拖动到 10×10 棋盘上，填满任意整行或整列即可消除。连续消除会获得连击加分。
    </p>
    <pre id="boot-error" role="alert"></pre>

    <script>
      // 浏览器直接双击 index.html 时，把启动错误显示出来，便于排查。
      window.addEventListener('error', function (event) {
        // 跨域脚本/浏览器扩展产生的泛化 “Script error” 不展示为启动失败。
        if (!event.message || /^Script error\.?$/i.test(event.message)) {
          if (window.console && console.warn) console.warn('[GridPop] ignored cross-origin error');
          return;
        }
        // 游戏已经启动后，音频/平台等非致命错误只记录到控制台，
        // 不再覆盖画面显示红色错误条。
        if (window.__GRID_POP_READY__) {
          if (window.console && console.error) console.error('[GridPop] runtime error', event.message || event.error);
          return;
        }
        var status = document.getElementById('boot-status');
        if (status) status.setAttribute('data-hidden', 'true');
        var box = document.getElementById('boot-error');
        if (!box) return;
        box.style.display = 'block';
        box.textContent = '启动出错：' + (event.message || '未知错误');
      });
    </script>

    <!-- 单文件构建：纯逻辑 → 渲染/输入 → 平台适配 → 入口已全部内联。 -->
    <script>
/* ===== core/constants.js ===== */
/**
 * constants.js — 全局配置
 * ------------------------------------------------------------
 * 纯数据模块，不依赖 DOM / wx / bl 等任何平台 API。
 * 所有可调参数集中在这里，方便做数值调优与多平台复用。
 */
(function (root, factory) {
  'use strict';

  var api = factory();

  // CommonJS（微信小游戏 / 部分小游戏容器 / Node 单元测试）
  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  // 浏览器 / 小游戏全局命名空间
  root.BB = root.BB || {};
  root.BB.CONSTANTS = api;
  root.BB.Core = root.BB.Core || {};
  root.BB.Core.CONSTANTS = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function () {
    'use strict';

    var BOARD_SIZE = 10;
    var TRAY_SIZE = 3;

    /**
     * 计分规则
     * - 每放置一个方块格子获得 PLACE_PER_CELL 分
     * - 每消除一行/列的基础分 LINE_BASE
     * - 一次消除多行时，额外行按三角数获得 MULTI_LINE_BONUS
     *   （1 行 10 分，2 行 30 分，3 行 60 分，4 行 100 分）
     * - 连续消除形成连击，连击倍率 = 1 + 0.5 × (combo - 1)
     *   第 1 次消除 ×1，第 2 次 ×1.5，第 3 次 ×2 … 最高 ×5
     */
    var SCORE = Object.freeze({
      PLACE_PER_CELL: 1,
      LINE_BASE: 10,
      MULTI_LINE_BONUS: 10,
      COMBO_STEP: 0.5,
      MAX_COMBO_MULTIPLIER: 5,
      COMBO_DISPLAY_MIN: 2,
    });

    var STORAGE_KEYS = Object.freeze({
      BEST_SCORE: 'gridpop:bestScore',
      TOTAL_LINES: 'gridpop:totalLines',
      SOUND: 'gridpop:sound',
      TUTORIAL_DONE: 'gridpop:tutorialDone',
      SETTINGS: 'gridpop:settings',
    });

    var DEFAULT_SETTINGS = Object.freeze({
      sfxVolume: 0.9,
      musicVolume: 0.65,
      vibration: true,
    });

    // 格子色板。Board 只存 colorId，渲染层负责把它变成渐变和光效。
    var COLORS = Object.freeze([
      { name: 'coral', base: '#FF6B6B', light: '#FFB0AE', dark: '#C93F4F', glow: 'rgba(255,107,107,.45)' },
      { name: 'gold', base: '#FFC93C', light: '#FFE58F', dark: '#C89116', glow: 'rgba(255,201,60,.45)' },
      { name: 'mint', base: '#2ED8B6', light: '#8CF5DD', dark: '#149C8A', glow: 'rgba(46,216,182,.45)' },
      { name: 'sky', base: '#4D9CFF', light: '#9BC7FF', dark: '#2965C4', glow: 'rgba(77,156,255,.45)' },
      { name: 'violet', base: '#A78BFA', light: '#D5C8FF', dark: '#7153C7', glow: 'rgba(167,139,250,.45)' },
      { name: 'pink', base: '#FF7AB6', light: '#FFB9D8', dark: '#C34682', glow: 'rgba(255,122,182,.45)' },
      { name: 'orange', base: '#FF9F43', light: '#FFD09C', dark: '#C46A12', glow: 'rgba(255,159,67,.45)' },
      { name: 'lime', base: '#A3E635', light: '#D2F58C', dark: '#6E9D16', glow: 'rgba(163,230,53,.45)' },
      { name: 'cyan', base: '#22D3EE', light: '#9CEFFF', dark: '#0E94A8', glow: 'rgba(34,211,238,.45)' },
    ]);

    /**
     * 方块形状表
     * matrix 中 1 表示实心格；weight 为抽取权重。
     * 所有形状都按“呈现即最终方向”设计，不提供旋转，符合经典方块消除玩法。
     */
    var SHAPES = Object.freeze([
      { id: 'dot', weight: 2, matrix: [[1]] },

      { id: 'line2h', weight: 10, matrix: [[1, 1]] },
      { id: 'line2v', weight: 10, matrix: [[1], [1]] },
      { id: 'line3h', weight: 9, matrix: [[1, 1, 1]] },
      { id: 'line3v', weight: 9, matrix: [[1], [1], [1]] },
      { id: 'line4h', weight: 5, matrix: [[1, 1, 1, 1]] },
      { id: 'line4v', weight: 5, matrix: [[1], [1], [1], [1]] },
      { id: 'line5h', weight: 2, matrix: [[1, 1, 1, 1, 1]] },
      { id: 'line5v', weight: 2, matrix: [[1], [1], [1], [1], [1]] },

      { id: 'square2', weight: 10, matrix: [[1, 1], [1, 1]] },
      { id: 'rect23', weight: 4, matrix: [[1, 1], [1, 1], [1, 1]] },
      { id: 'rect32', weight: 4, matrix: [[1, 1, 1], [1, 1, 1]] },
      { id: 'square3', weight: 2, matrix: [[1, 1, 1], [1, 1, 1], [1, 1, 1]] },

      // 2×2 缺角（四个朝向）
      { id: 'corner-tl', weight: 6, matrix: [[1, 0], [1, 1]] },
      { id: 'corner-tr', weight: 6, matrix: [[0, 1], [1, 1]] },
      { id: 'corner-bl', weight: 6, matrix: [[1, 1], [1, 0]] },
      { id: 'corner-br', weight: 6, matrix: [[1, 1], [0, 1]] },

      // 3×3 L 形（四个朝向）
      { id: 'l-tl', weight: 3, matrix: [[1, 0, 0], [1, 0, 0], [1, 1, 1]] },
      { id: 'l-tr', weight: 3, matrix: [[1, 1, 1], [1, 0, 0], [1, 0, 0]] },
      { id: 'l-br', weight: 3, matrix: [[1, 1, 1], [0, 0, 1], [0, 0, 1]] },
      { id: 'l-bl', weight: 3, matrix: [[0, 0, 1], [0, 0, 1], [1, 1, 1]] },

      // T 形（四个朝向）
      { id: 't-down', weight: 2.5, matrix: [[1, 1, 1], [0, 1, 0]] },
      { id: 't-up', weight: 2.5, matrix: [[0, 1, 0], [1, 1, 1]] },
      { id: 't-right', weight: 2.5, matrix: [[1, 0], [1, 1], [1, 0]] },
      { id: 't-left', weight: 2.5, matrix: [[0, 1], [1, 1], [0, 1]] },

      // S / Z 形
      { id: 's-h', weight: 2, matrix: [[0, 1, 1], [1, 1, 0]] },
      { id: 'z-h', weight: 2, matrix: [[1, 1, 0], [0, 1, 1]] },
      { id: 's-v', weight: 2, matrix: [[1, 0], [1, 1], [0, 1]] },
      { id: 'z-v', weight: 2, matrix: [[0, 1], [1, 1], [1, 0]] },
    ]);

    var TIMING = Object.freeze({
      PLACE_POP: 0.22,
      CLEAR_FLASH: 0.42,
      SCORE_POPUP: 0.9,
      COMBO_BANNER: 1.15,
      SCREEN_SHAKE: 0.25,
      HINT_FADE_AFTER: 2.5,
    });

    return Object.freeze({
      BOARD_SIZE: BOARD_SIZE,
      TRAY_SIZE: TRAY_SIZE,
      SCORE: SCORE,
      STORAGE_KEYS: STORAGE_KEYS,
      DEFAULT_SETTINGS: DEFAULT_SETTINGS,
      COLORS: COLORS,
      SHAPES: SHAPES,
      TIMING: TIMING,
      MAX_DPR: 2.5,
      VERSION: '1.0.0',
    });
  }
);

</script>
    <script>
/* ===== core/Piece.js ===== */
/**
 * Piece.js — 方块形状与随机生成
 * ------------------------------------------------------------
 * 纯逻辑模块。Piece 只描述“形状 + 颜色”，不知道画布和输入。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Core = root.BB.Core || {};
  root.BB.Core.Piece = api.Piece;
  root.BB.Core.PieceModule = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    var CONSTANTS =
      typeof module === 'object' && module.exports && typeof require === 'function'
        ? require('./constants.js')
        : root.BB.CONSTANTS;

    var uidSeed = 0;

    /**
     * 深拷贝二维矩阵。所有形状数据都从 constants 复制，
     * 避免运行时被意外修改。
     */
    function cloneMatrix(matrix) {
      return matrix.map(function (row) {
        return row.slice();
      });
    }

    function normalizeMatrix(matrix) {
      if (!Array.isArray(matrix) || matrix.length === 0) {
        throw new Error('Piece matrix must be a non-empty array');
      }
      var width = 0;
      matrix.forEach(function (row) {
        if (!Array.isArray(row) || row.length === 0) {
          throw new Error('Piece matrix rows must be non-empty arrays');
        }
        width = Math.max(width, row.length);
      });
      return matrix.map(function (row) {
        var out = row.slice();
        while (out.length < width) out.push(0);
        return out;
      });
    }

    /**
     * 一个方块实例。
     * - matrix: 二维 0/1 矩阵
     * - cells: 预计算出的实心格相对坐标，渲染与碰撞都直接使用
     * - colorId: COLORS 数组下标
     */
    function Piece(shapeId, matrix, colorId) {
      this.uid = ++uidSeed;
      this.shapeId = shapeId;
      this.matrix = normalizeMatrix(cloneMatrix(matrix));
      this.height = this.matrix.length;
      this.width = this.matrix[0].length;
      this.colorId = Math.abs(colorId | 0) % CONSTANTS.COLORS.length;
      this.cells = [];

      for (var r = 0; r < this.height; r++) {
        for (var c = 0; c < this.width; c++) {
          if (this.matrix[r][c]) {
            this.cells.push({ row: r, col: c });
          }
        }
      }
      this.cellCount = this.cells.length;
      this.maxDimension = Math.max(this.width, this.height);
    }

    Piece.prototype.toString = function () {
      return 'Piece(' + this.shapeId + ',' + this.width + 'x' + this.height + ')';
    };

    /**
     * 由矩阵创建方块，主要给单元测试和特殊形状使用。
     */
    Piece.fromMatrix = function (shapeId, matrix, colorId) {
      return new Piece(shapeId || 'custom', matrix, colorId || 0);
    };

    function findShapeById(id) {
      for (var i = 0; i < CONSTANTS.SHAPES.length; i++) {
        if (CONSTANTS.SHAPES[i].id === id) return CONSTANTS.SHAPES[i];
      }
      return null;
    }

    function totalWeight() {
      return CONSTANTS.SHAPES.reduce(function (sum, shape) {
        return sum + shape.weight;
      }, 0);
    }

    /**
     * 按权重抽取一个形状。
     * 长条和 3×3 方块权重较低，避免出现过于刁钻的三件套。
     */
    function pickShape(rng) {
      var shapes = CONSTANTS.SHAPES;
      var total = totalWeight();
      var roll = Math.min(0.999999999, Math.max(0, Number(rng()) || 0)) * total;
      var acc = 0;
      for (var i = 0; i < shapes.length; i++) {
        acc += shapes[i].weight;
        if (roll < acc) return shapes[i];
      }
      return shapes[shapes.length - 1];
    }

    /**
     * 创建一个随机方块。
     * @param {Function} [rng] 可注入的随机函数，便于测试。
     * @param {number} [colorId] 不传则随机取色。
     */
    function createRandomPiece(rng, colorId) {
      var random = typeof rng === 'function' ? rng : Math.random;
      var shape = pickShape(random);
      var color =
        typeof colorId === 'number'
          ? colorId
          : Math.floor(random() * CONSTANTS.COLORS.length) % CONSTANTS.COLORS.length;
      return new Piece(shape.id, shape.matrix, color);
    }

    /**
     * 生成托盘中的一组方块。
     * 尽量让三块颜色不完全相同，视觉上更清晰。
     */
    function createTray(count, rng) {
      var random = typeof rng === 'function' ? rng : Math.random;
      var size = typeof count === 'number' ? count : CONSTANTS.TRAY_SIZE;
      var tray = [];
      var lastColor = -1;
      for (var i = 0; i < size; i++) {
        var color = Math.floor(random() * CONSTANTS.COLORS.length);
        if (color === lastColor) {
          color = (color + 1 + Math.floor(random() * (CONSTANTS.COLORS.length - 1))) % CONSTANTS.COLORS.length;
        }
        tray.push(createRandomPiece(random, color));
        lastColor = color;
      }
      return tray;
    }

    return {
      Piece: Piece,
      normalizeMatrix: normalizeMatrix,
      findShapeById: findShapeById,
      createRandomPiece: createRandomPiece,
      createTray: createTray,
      pickShape: pickShape,
    };
  }
);

</script>
    <script>
/* ===== core/Board.js ===== */
/**
 * Board.js — 10×10 棋盘
 * ------------------------------------------------------------
 * 负责：越界检测、放置、整行/整列判定、同时消除、落点预览。
 * 该模块不包含任何动画、音效、存储或平台 API。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Core = root.BB.Core || {};
  root.BB.Core.Board = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    var CONSTANTS =
      typeof module === 'object' && module.exports && typeof require === 'function'
        ? require('./constants.js')
        : root.BB.CONSTANTS;

    class Board {
      constructor(size) {
        this.size = typeof size === 'number' ? size : CONSTANTS.BOARD_SIZE;
        this.cells = [];
        this._rowFilled = [];
        this._colFilled = [];
        this.reset();
      }

      reset() {
        this.cells = [];
        this._rowFilled = [];
        this._colFilled = [];
        for (var r = 0; r < this.size; r++) {
          this.cells.push(new Array(this.size).fill(-1));
          this._rowFilled.push(0);
          this._colFilled.push(0);
        }
      }

      /**
       * 判断方块能否以 (row, col) 为左上角放置。
       * row/col 必须是棋盘坐标系中的整数。
       */
      canPlace(piece, row, col) {
        if (!piece || !piece.cells || piece.cells.length === 0) return false;
        if (!Number.isInteger(row) || !Number.isInteger(col)) return false;
        if (row < 0 || col < 0) return false;
        if (row + piece.height > this.size || col + piece.width > this.size) return false;

        for (var i = 0; i < piece.cells.length; i++) {
          var cell = piece.cells[i];
          if (this.cells[row + cell.row][col + cell.col] !== -1) return false;
        }
        return true;
      }

      /**
       * 放置方块并返回本次操作的结构化结果。
       * 消除时行、列同时计算，交叉格只算一次。
       */
      place(piece, row, col) {
        if (!this.canPlace(piece, row, col)) {
          return {
            ok: false,
            reason: 'INVALID_PLACEMENT',
            placedCells: [],
            fullRows: [],
            fullCols: [],
            removedCells: [],
            clearedLines: 0,
            clearedCellCount: 0,
          };
        }

        var placedCells = [];
        var r;
        var c;

        for (var i = 0; i < piece.cells.length; i++) {
          var cell = piece.cells[i];
          r = row + cell.row;
          c = col + cell.col;
          this.cells[r][c] = piece.colorId;
          placedCells.push({ row: r, col: c, colorId: piece.colorId });
        }

        // 更新行/列填充计数
        for (var p = 0; p < placedCells.length; p++) {
          this._rowFilled[placedCells[p].row] += 1;
          this._colFilled[placedCells[p].col] += 1;
        }

        var fullRows = [];
        var fullCols = [];
        for (r = 0; r < this.size; r++) {
          if (this._rowFilled[r] === this.size) fullRows.push(r);
        }
        for (c = 0; c < this.size; c++) {
          if (this._colFilled[c] === this.size) fullCols.push(c);
        }

        var removedCells = [];
        if (fullRows.length || fullCols.length) {
          var seen = {};
          for (var fr = 0; fr < fullRows.length; fr++) {
            for (c = 0; c < this.size; c++) {
              var rowKey = fullRows[fr] + ':' + c;
              if (!seen[rowKey]) {
                seen[rowKey] = true;
                removedCells.push({
                  row: fullRows[fr],
                  col: c,
                  colorId: this.cells[fullRows[fr]][c],
                });
              }
            }
          }
          for (var fc = 0; fc < fullCols.length; fc++) {
            for (r = 0; r < this.size; r++) {
              var colKey = r + ':' + fullCols[fc];
              if (!seen[colKey]) {
                seen[colKey] = true;
                removedCells.push({ row: r, col: fullCols[fc], colorId: this.cells[r][fullCols[fc]] });
              }
            }
          }

          // 同时清空所有命中行与命中列
          for (fr = 0; fr < fullRows.length; fr++) {
            for (c = 0; c < this.size; c++) this.cells[fullRows[fr]][c] = -1;
          }
          for (fc = 0; fc < fullCols.length; fc++) {
            for (r = 0; r < this.size; r++) this.cells[r][fullCols[fc]] = -1;
          }
          this._recount();
        }

        return {
          ok: true,
          placedCells: placedCells,
          fullRows: fullRows,
          fullCols: fullCols,
          removedCells: removedCells,
          clearedLines: fullRows.length + fullCols.length,
          clearedCellCount: removedCells.length,
        };
      }

      /**
       * 不修改棋盘，预览“如果放在这里”会消除哪些行列。
       * 渲染层用它做落点高亮。
       */
      preview(piece, row, col) {
        var can = this.canPlace(piece, row, col);
        if (!can) {
          return {
            canPlace: false,
            fullRows: [],
            fullCols: [],
            clearedLines: 0,
          };
        }

        var rowAdd = new Array(this.size).fill(0);
        var colAdd = new Array(this.size).fill(0);
        for (var i = 0; i < piece.cells.length; i++) {
          rowAdd[row + piece.cells[i].row] += 1;
          colAdd[col + piece.cells[i].col] += 1;
        }

        var fullRows = [];
        var fullCols = [];
        for (var r = 0; r < this.size; r++) {
          if (this._rowFilled[r] + rowAdd[r] === this.size) fullRows.push(r);
        }
        for (var c = 0; c < this.size; c++) {
          if (this._colFilled[c] + colAdd[c] === this.size) fullCols.push(c);
        }

        return {
          canPlace: true,
          fullRows: fullRows,
          fullCols: fullCols,
          clearedLines: fullRows.length + fullCols.length,
        };
      }

      hasValidPlacement(piece) {
        if (!piece) return false;
        for (var r = 0; r <= this.size - piece.height; r++) {
          for (var c = 0; c <= this.size - piece.width; c++) {
            if (this.canPlace(piece, r, c)) return true;
          }
        }
        return false;
      }

      hasAnyValidPlacement(pieces) {
        if (!pieces) return false;
        for (var i = 0; i < pieces.length; i++) {
          if (pieces[i] && this.hasValidPlacement(pieces[i])) return true;
        }
        return false;
      }

      /**
       * 找出所有可放置位置，主要给调试/提示功能使用。
       */
      findPlacements(piece) {
        var list = [];
        if (!piece) return list;
        for (var r = 0; r <= this.size - piece.height; r++) {
          for (var c = 0; c <= this.size - piece.width; c++) {
            if (this.canPlace(piece, r, c)) list.push({ row: r, col: c });
          }
        }
        return list;
      }

      _recount() {
        for (var r = 0; r < this.size; r++) {
          var rowCount = 0;
          for (var c = 0; c < this.size; c++) {
            if (this.cells[r][c] !== -1) rowCount += 1;
          }
          this._rowFilled[r] = rowCount;
        }
        for (var col = 0; col < this.size; col++) {
          var colCount = 0;
          for (var row = 0; row < this.size; row++) {
            if (this.cells[row][col] !== -1) colCount += 1;
          }
          this._colFilled[col] = colCount;
        }
      }

      countFilled() {
        var count = 0;
        for (var r = 0; r < this.size; r++) {
          for (var c = 0; c < this.size; c++) {
            if (this.cells[r][c] !== -1) count += 1;
          }
        }
        return count;
      }

      emptyCount() {
        return this.size * this.size - this.countFilled();
      }

      isEmpty() {
        return this.countFilled() === 0;
      }

      get(row, col) {
        if (row < 0 || col < 0 || row >= this.size || col >= this.size) return -1;
        return this.cells[row][col];
      }

      snapshot() {
        return this.cells.map(function (row) {
          return row.slice();
        });
      }

      loadSnapshot(snapshot) {
        if (!Array.isArray(snapshot) || snapshot.length !== this.size) {
          throw new Error('Invalid board snapshot');
        }
        for (var r = 0; r < this.size; r++) {
          if (!Array.isArray(snapshot[r]) || snapshot[r].length !== this.size) {
            throw new Error('Invalid board snapshot row');
          }
          for (var c = 0; c < this.size; c++) {
            this.cells[r][c] = snapshot[r][c] === undefined ? -1 : snapshot[r][c];
          }
        }
        this._recount();
      }
    }

    return Board;
  }
);

</script>
    <script>
/* ===== core/GameState.js ===== */
/**
 * GameState.js — 分数、连击、托盘与游戏流程
 * ------------------------------------------------------------
 * 这是整个游戏的状态机：
 *   playing → gameover → (startNewGame) → playing
 * 不依赖渲染、输入或存储，便于单元测试和跨平台复用。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Core = root.BB.Core || {};
  root.BB.Core.GameState = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    var hasCommonJS = typeof module === 'object' && module.exports && typeof require === 'function';
    var CONSTANTS = hasCommonJS ? require('./constants.js') : root.BB.CONSTANTS;
    var Board = hasCommonJS ? require('./Board.js') : root.BB.Core.Board;
    var PieceModule = hasCommonJS ? require('./Piece.js') : root.BB.Core.PieceModule;

    var SCORE = CONSTANTS.SCORE;

    class GameState {
      /**
       * @param {Object} [options]
       * @param {number} [options.bestScore] 从本地存储读出的历史最高分
       * @param {number} [options.boardSize] 默认 10
       * @param {Function} [options.rng] 可注入随机函数（测试用）
       */
      constructor(options) {
        var opts = options || {};
        this.board = new Board(opts.boardSize || CONSTANTS.BOARD_SIZE);
        this.bestScore = Math.max(0, Number(opts.bestScore) || 0);
        this.rng = typeof opts.rng === 'function' ? opts.rng : Math.random;
        this.traySize = opts.traySize || CONSTANTS.TRAY_SIZE;

        this.score = 0;
        this.combo = 0;
        this.bestCombo = 0;
        this.linesCleared = 0;
        this.placements = 0;
        this.tray = [];
        this.phase = 'playing';
        this.lastResult = null;
        this.newRecord = false;
        this.bestBeforeRun = this.bestScore;

        this.startNewGame();
      }

      startNewGame() {
        this.board.reset();
        this.score = 0;
        this.combo = 0;
        this.bestCombo = 0;
        this.linesCleared = 0;
        this.placements = 0;
        this.phase = 'playing';
        this.lastResult = null;
        this.newRecord = false;
        this.bestBeforeRun = this.bestScore;
        this.tray = [];
        this.refillTray();
      }

      refillTray() {
        this.tray = PieceModule.createTray(this.traySize, this.rng);
        return this.tray;
      }

      /**
       * 连击倍率：第 1 次消除 ×1，第 2 次 ×1.5，第 3 次 ×2……
       */
      static getComboMultiplier(combo) {
        if (!combo || combo <= 1) return 1;
        return Math.min(SCORE.MAX_COMBO_MULTIPLIER, 1 + SCORE.COMBO_STEP * (combo - 1));
      }

      getComboMultiplier() {
        return GameState.getComboMultiplier(this.combo);
      }

      canPlacePieceAt(index, row, col) {
        var piece = this.tray[index];
        return this.phase === 'playing' && !!piece && this.board.canPlace(piece, row, col);
      }

      canPieceFit(index) {
        var piece = this.tray[index];
        return !!piece && this.board.hasValidPlacement(piece);
      }

      hasMove() {
        return this.board.hasAnyValidPlacement(this.tray);
      }

      remainingPieces() {
        return this.tray.reduce(function (count, piece) {
          return count + (piece ? 1 : 0);
        }, 0);
      }

      /**
       * 核心操作：放置托盘中的第 index 个方块。
       * 成功时返回本次放置、消除、计分与流程变化的完整结果。
       */
      placePiece(index, row, col) {
        if (this.phase !== 'playing') {
          return { ok: false, reason: 'GAME_OVER' };
        }

        var piece = this.tray[index];
        if (!piece) {
          return { ok: false, reason: 'PIECE_NOT_FOUND' };
        }

        var placement = this.board.place(piece, row, col);
        if (!placement.ok) {
          return { ok: false, reason: placement.reason || 'INVALID_PLACEMENT' };
        }

        this.placements += 1;
        this.tray[index] = null;

        // 连续消除才累计 combo；断掉一次即归零
        if (placement.clearedLines > 0) {
          this.combo += 1;
          this.bestCombo = Math.max(this.bestCombo, this.combo);
        } else {
          this.combo = 0;
        }

        var placementPoints = piece.cellCount * SCORE.PLACE_PER_CELL;
        var lineBasePoints = 0;
        var linePoints = 0;
        var comboBonus = 0;
        var multiplier = 1;

        if (placement.clearedLines > 0) {
          lineBasePoints =
            placement.clearedLines * SCORE.LINE_BASE +
            ((placement.clearedLines * (placement.clearedLines - 1)) / 2) * SCORE.MULTI_LINE_BONUS;
          multiplier = GameState.getComboMultiplier(this.combo);
          linePoints = Math.round(lineBasePoints * multiplier);
          comboBonus = linePoints - lineBasePoints;
        }

        var points = placementPoints + linePoints;
        this.score += points;
        this.linesCleared += placement.clearedLines;
        if (this.score > this.bestScore) this.bestScore = this.score;

        // 三块全部用完才补充新的一组
        var refilled = false;
        if (this.remainingPieces() === 0) {
          this.refillTray();
          refilled = true;
        }

        var gameOver = !this.hasMove();
        if (gameOver) {
          this.phase = 'gameover';
          this.newRecord = this.score > this.bestBeforeRun;
        }

        var result = {
          ok: true,
          index: index,
          piece: piece,
          row: row,
          col: col,
          placedCells: placement.placedCells,
          fullRows: placement.fullRows,
          fullCols: placement.fullCols,
          removedCells: placement.removedCells,
          clearedLines: placement.clearedLines,
          clearedCellCount: placement.clearedCellCount,
          placementPoints: placementPoints,
          lineBasePoints: lineBasePoints,
          linePoints: linePoints,
          comboBonus: comboBonus,
          comboMultiplier: multiplier,
          points: points,
          combo: this.combo,
          bestCombo: this.bestCombo,
          score: this.score,
          bestScore: this.bestScore,
          linesCleared: this.linesCleared,
          refilled: refilled,
          gameOver: gameOver,
          newRecord: this.newRecord,
          phase: this.phase,
          tray: this.tray.slice(),
        };

        this.lastResult = result;
        return result;
      }

      /**
       * 仅用于“最高分”从平台存储中恢复。运行中 score 可能更高。
       */
      setBestScore(value) {
        this.bestScore = Math.max(this.bestScore, Math.max(0, Number(value) || 0));
        if (this.phase !== 'gameover') this.bestBeforeRun = this.bestScore;
      }

      /**
       * 当前展示用最高分（含本局实时分数）。
       */
      displayBestScore() {
        return Math.max(this.bestScore, this.score);
      }

      getSummary() {
        return {
          score: this.score,
          bestScore: this.displayBestScore(),
          combo: this.combo,
          bestCombo: this.bestCombo,
          linesCleared: this.linesCleared,
          placements: this.placements,
          phase: this.phase,
          remaining: this.remainingPieces(),
        };
      }
    }

    GameState.SCORE = SCORE;
    return GameState;
  }
);

</script>
    <script>
/* ===== render/Renderer.js ===== */
/**
 * Renderer.js — Canvas 2D 渲染层
 * ------------------------------------------------------------
 * 只依赖 CanvasRenderingContext2D，不访问 DOM、wx、bl。
 * 所有尺寸使用 CSS 逻辑像素；内部按 DPR 缩放画布，保证高清屏清晰。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Render = root.BB.Render || {};
  root.BB.Render.Renderer = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    var CONSTANTS =
      typeof module === 'object' && module.exports && typeof require === 'function'
        ? require('../core/constants.js')
        : root.BB.CONSTANTS;

    var COLORS = CONSTANTS.COLORS;
    var TIMING = CONSTANTS.TIMING;
    var N = CONSTANTS.BOARD_SIZE;

    function clamp(value, min, max) {
      return Math.max(min, Math.min(max, value));
    }

    function formatNumber(value) {
      var n = Math.max(0, Math.floor(Number(value) || 0));
      return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, ',');
    }

    function font(weight, size) {
      return (
        weight +
        ' ' +
        Math.max(1, Math.round(size)) +
        'px -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", Arial, sans-serif'
      );
    }

    function rgba(hex, alpha) {
      var value = String(hex || '#FFFFFF').replace('#', '');
      if (value.length === 3) {
        value = value[0] + value[0] + value[1] + value[1] + value[2] + value[2];
      }
      var num = parseInt(value, 16);
      if (isNaN(num)) return 'rgba(255,255,255,' + alpha + ')';
      var r = (num >> 16) & 255;
      var g = (num >> 8) & 255;
      var b = num & 255;
      return 'rgba(' + r + ',' + g + ',' + b + ',' + alpha + ')';
    }

    function colorFor(colorId) {
      return COLORS[((colorId | 0) % COLORS.length + COLORS.length) % COLORS.length] || COLORS[0];
    }

    class Renderer {
      constructor(canvas, ctx) {
        if (!canvas || !ctx) throw new Error('Renderer requires canvas and 2d context');
        this.canvas = canvas;
        this.ctx = ctx;
        this.width = 0;
        this.height = 0;
        this.dpr = 1;
        this.safe = { top: 0, bottom: 0, left: 0, right: 0 };
        this.layout = null;
        this.time = 0;
        this._backgroundCache = null;
        this._blockSprites = {};
        this._boardGridCache = null;
        this._spriteSupported =
          typeof document !== 'undefined' &&
          typeof document.createElement === 'function' &&
          typeof document.createElement('canvas').getContext === 'function';
        this._resetEffects();
      }

      _resetEffects() {
        this.particles = [];
        this.flashes = [];
        this.scorePopups = [];
        this.placePops = [];
        this.comboBanner = null;
        this.shakeTime = 0;
        this.shakeMagnitude = 0;
      }

      clearEffects() {
        this._resetEffects();
      }

      /**
       * 由入口在初始化与窗口变化时调用。
       * @param {number} width CSS 宽度
       * @param {number} height CSS 高度
       * @param {number} dpr 设备像素比
       * @param {{top:number,bottom:number,left:number,right:number}} [safe]
       */
      resize(width, height, dpr, safe) {
        this.width = Math.max(1, Math.round(width));
        this.height = Math.max(1, Math.round(height));
        this.dpr = clamp(Number(dpr) || 1, 1, CONSTANTS.MAX_DPR);
        this.safe = {
          top: Math.max(0, (safe && safe.top) || 0),
          bottom: Math.max(0, (safe && safe.bottom) || 0),
          left: Math.max(0, (safe && safe.left) || 0),
          right: Math.max(0, (safe && safe.right) || 0),
        };

        var pixelWidth = Math.max(1, Math.round(this.width * this.dpr));
        var pixelHeight = Math.max(1, Math.round(this.height * this.dpr));
        if (this.canvas.width !== pixelWidth) this.canvas.width = pixelWidth;
        if (this.canvas.height !== pixelHeight) this.canvas.height = pixelHeight;

        // 不在这里写 canvas.style.width/height。
        // DOM 布局交给 index.html / 宿主 iframe 的 CSS 控制；小游戏 Canvas 没有 CSS 尺寸。
        // 否则在「初始 0×0、随后显示」的侧栏预览 iframe 中，会把画布永久锁成 1×1。
        this.ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
        this.ctx.imageSmoothingEnabled = true;
        this._backgroundCache = null;
        this._blockSprites = {};
        this._boardGridCache = null;
        this.clearEffects();
        this._computeLayout();
      }

      _computeLayout() {
        if (!this.width || !this.height) return;
        var layout;
        if (this.width > this.height * 1.12) {
          layout = this._landscapeLayout();
        } else {
          layout = this._portraitLayout();
        }
        this._attachHome(layout);
        this.layout = layout;
      }

      _attachHome(layout) {
        var w = this.width;
        var h = this.height;
        var buttonW = Math.min(layout.mode === 'portrait' ? w - 56 : 360, 360);
        buttonW = Math.max(210, buttonW);
        var buttonH = clamp(h * 0.078, 52, 72);
        var buttonY =
          layout.mode === 'portrait'
            ? clamp(h * 0.66, 300, h - buttonH - 84)
            : clamp(h * 0.68, 235, h - buttonH - 40);
        layout.homeButton = {
          x: (w - buttonW) / 2,
          y: buttonY,
          w: buttonW,
          h: buttonH,
        };
      }

      _portraitLayout() {
        var w = this.width;
        var h = this.height;
        var safe = this.safe;
        var margin = clamp(w * 0.045, 12, 28);
        var usableW = w - margin * 2;
        var headerH = clamp(h * 0.115, h < 560 ? 62 : 74, 118);
        var trayH = clamp(h * 0.175, h < 560 ? 84 : 100, 158);
        var gap = clamp(h * 0.018, 8, 20);
        var headerTop = safe.top + 10;
        var contentBottom = h - safe.bottom - 10;

        var boardSize = Math.min(
          usableW,
          contentBottom - headerTop - headerH - trayH - gap * 3 - 8,
          560
        );
        boardSize = Math.max(120, boardSize);

        var trayTop = contentBottom - trayH;
        var headerBottom = headerTop + headerH;
        var leftover = trayTop - headerBottom - boardSize;
        var boardY = headerBottom + Math.max(gap, leftover * 0.46);
        boardY = Math.min(boardY, trayTop - gap - boardSize);
        boardY = Math.max(headerBottom + gap, boardY);
        var boardX = (w - boardSize) / 2;

        var hintH = clamp(trayH * 0.17, 16, 24);
        var slotsTop = trayTop + hintH;
        var slotH = trayH - hintH;
        var slotGap = clamp(w * 0.026, 7, 14);
        var slotW = (w - margin * 2 - slotGap * 2) / 3;
        var traySlots = [];
        for (var i = 0; i < 3; i++) {
          traySlots.push({
            x: margin + i * (slotW + slotGap),
            y: slotsTop,
            w: slotW,
            h: slotH,
          });
        }

        var muteSize = clamp(Math.min(w, h) * 0.085, 32, 40);
        var muteGap = clamp(w * 0.022, 7, 12);
        var buttonGap = clamp(w * 0.018, 6, 10);
        var settingsSize = muteSize;
        var settingsX = w - margin - settingsSize;
        var settingsY = headerTop + (headerH - settingsSize) / 2;
        var muteX = settingsX - buttonGap - muteSize;
        var muteY = headerTop + (headerH - muteSize) / 2;
        var scoreW = clamp(w * 0.3, 92, 168);
        var scoreH = Math.min(headerH - 4, 86);
        var scoreX = muteX - muteGap - scoreW;
        var scoreY = headerTop + (headerH - scoreH) / 2;

        var board = this._boardGeometry(boardX, boardY, boardSize);
        var layout = {
          mode: 'portrait',
          width: w,
          height: h,
          margin: margin,
          header: {
            x: margin,
            y: headerTop,
            w: usableW,
            h: headerH,
            score: { x: scoreX, y: scoreY, w: scoreW, h: scoreH },
            mute: { x: muteX, y: muteY, w: muteSize, h: muteSize },
            settings: { x: settingsX, y: settingsY, w: settingsSize, h: settingsSize },
          },
          board: board,
          tray: {
            x: margin,
            y: trayTop,
            w: usableW,
            h: trayH,
            hint: { x: margin, y: trayTop, w: usableW, h: hintH },
            slots: traySlots,
          },
          traySlots: traySlots,
          combo: {
            x: w / 2,
            y: board.y - clamp(boardSize * 0.045, 14, 26),
            visible: board.y - headerBottom > 42,
          },
        };

        this._attachModal(layout);
        return layout;
      }

      _landscapeLayout() {
        var w = this.width;
        var h = this.height;
        var safe = this.safe;
        var margin = clamp(Math.min(w, h) * 0.045, 12, 26);
        var headerH = clamp(h * 0.15, 56, 88);
        var headerTop = safe.top + 8;
        var contentBottom = h - safe.bottom - 10;
        var boardSize = Math.min(
          w * 0.54,
          contentBottom - headerTop - headerH - 18,
          600
        );
        boardSize = Math.max(140, boardSize);

        var gap = clamp(w * 0.022, 12, 28);
        var boardX = margin;
        var areaTop = headerTop + headerH + 8;
        var areaH = contentBottom - areaTop;
        var boardY = areaTop + Math.max(0, (areaH - boardSize) / 2);

        var rightX = boardX + boardSize + gap;
        var rightW = Math.max(130, w - margin - rightX);

        var slotGap = clamp(rightW * 0.035, 8, 16);
        var slotW = Math.max(44, (rightW - slotGap * 2) / 3);
        var slotH = Math.min(boardSize * 0.64, h * 0.38, 180);
        var slotsY = boardY + Math.max(8, (boardSize - slotH) / 2 + 8);

        var traySlots = [];
        for (var i = 0; i < 3; i++) {
          traySlots.push({
            x: rightX + i * (slotW + slotGap),
            y: slotsY,
            w: slotW,
            h: slotH,
          });
        }

        var muteSize = clamp(Math.min(w, h) * 0.09, 34, 44);
        var muteGap = clamp(w * 0.018, 10, 16);
        var buttonGap = clamp(w * 0.012, 8, 12);
        var settingsSize = muteSize;
        var settingsX = w - margin - settingsSize;
        var settingsY = headerTop + (headerH - settingsSize) / 2;
        var muteX = settingsX - buttonGap - muteSize;
        var muteY = headerTop + (headerH - muteSize) / 2;
        var scoreW = clamp(w * 0.17, 144, 210);
        var scoreH = Math.min(headerH - 2, 70);
        var scoreX = muteX - muteGap - scoreW;
        var scoreY = headerTop + (headerH - scoreH) / 2;

        var board = this._boardGeometry(boardX, boardY, boardSize);
        var layout = {
          mode: 'landscape',
          width: w,
          height: h,
          margin: margin,
          header: {
            x: margin,
            y: headerTop,
            w: w - margin * 2,
            h: headerH,
            score: { x: scoreX, y: scoreY, w: scoreW, h: scoreH },
            mute: { x: muteX, y: muteY, w: muteSize, h: muteSize },
            settings: { x: settingsX, y: settingsY, w: settingsSize, h: settingsSize },
          },
          board: board,
          tray: {
            x: rightX,
            y: slotsY - 28,
            w: rightW,
            h: slotH + 28,
            hint: { x: rightX, y: slotsY - 28, w: rightW, h: 24 },
            slots: traySlots,
          },
          traySlots: traySlots,
          combo: {
            x: boardX + boardSize / 2,
            y: boardY - 18,
            visible: boardY - (headerTop + headerH) > 30,
          },
        };

        this._attachModal(layout);
        return layout;
      }

      _boardGeometry(x, y, size) {
        var padding = size * 0.029;
        var gap = size * 0.009;
        var cell = (size - padding * 2 - gap * (N - 1)) / N;
        return {
          x: x,
          y: y,
          w: size,
          h: size,
          size: size,
          padding: padding,
          gap: gap,
          cell: cell,
          gridX: x + padding,
          gridY: y + padding,
          centerX: x + size / 2,
          centerY: y + size / 2,
        };
      }

      _attachModal(layout) {
        var w = this.width;
        var h = this.height;
        var modalW = Math.min(w - 30, 380);
        var modalH = Math.min(h - 54, 436);
        var modalX = (w - modalW) / 2;
        var modalY = (h - modalH) / 2;
        var buttonH = clamp(modalH * 0.13, 46, 58);
        var button = {
          x: modalX + 24,
          y: modalY + modalH - buttonH - 24,
          w: modalW - 48,
          h: buttonH,
        };
        layout.modal = {
          x: modalX,
          y: modalY,
          w: modalW,
          h: modalH,
          button: button,
        };
        layout.restart = button;
        this._attachSettings(layout);
      }

      _attachSettings(layout) {
        var w = this.width;
        var h = this.height;
        var panelW = Math.min(w - 28, 360);
        var panelH = Math.min(h - 60, 420);
        var panelX = (w - panelW) / 2;
        var panelY = (h - panelH) / 2;
        var pad = clamp(panelW * 0.06, 16, 24);
        var closeSize = 36;
        var close = {
          x: panelX + panelW - pad - closeSize,
          y: panelY + 14,
          w: closeSize,
          h: closeSize,
        };
        var trackW = panelW - pad * 2;
        var sfxTrack = {
          x: panelX + pad,
          y: panelY + panelH * 0.345,
          w: trackW,
          h: 30,
        };
        var musicTrack = {
          x: panelX + pad,
          y: panelY + panelH * 0.545,
          w: trackW,
          h: 30,
        };
        var switchW = 54;
        var switchH = 30;
        var vibration = {
          x: panelX + panelW - pad - switchW,
          y: panelY + panelH * 0.69 - switchH / 2,
          w: switchW,
          h: switchH,
        };
        var doneH = 46;
        var done = {
          x: panelX + pad,
          y: panelY + panelH - doneH - 22,
          w: panelW - pad * 2,
          h: doneH,
        };
        layout.settingsPanel = {
          x: panelX,
          y: panelY,
          w: panelW,
          h: panelH,
          pad: pad,
          close: close,
          sfxTrack: sfxTrack,
          musicTrack: musicTrack,
          vibration: vibration,
          done: done,
          sfxLabelY: panelY + panelH * 0.265,
          musicLabelY: panelY + panelH * 0.465,
          vibrationLabelY: panelY + panelH * 0.69,
          titleY: panelY + 34,
        };
      }

      /* ============================================================
       * 绘制入口
       * ============================================================ */

      update(dt) {
        var delta = clamp(Number(dt) || 0, 0, 0.05);
        this.time += delta;

        var i;
        for (i = this.particles.length - 1; i >= 0; i--) {
          var p = this.particles[i];
          p.life -= delta;
          if (p.life <= 0) {
            this.particles.splice(i, 1);
            continue;
          }
          p.vy += 780 * delta;
          p.x += p.vx * delta;
          p.y += p.vy * delta;
          p.rot += p.spin * delta;
        }

        for (i = this.flashes.length - 1; i >= 0; i--) {
          this.flashes[i].life -= delta;
          if (this.flashes[i].life <= 0) this.flashes.splice(i, 1);
        }
        for (i = this.scorePopups.length - 1; i >= 0; i--) {
          this.scorePopups[i].life -= delta;
          if (this.scorePopups[i].life <= 0) this.scorePopups.splice(i, 1);
        }
        for (i = this.placePops.length - 1; i >= 0; i--) {
          this.placePops[i].life -= delta;
          if (this.placePops[i].life <= 0) this.placePops.splice(i, 1);
        }

        if (this.comboBanner) {
          this.comboBanner.life -= delta;
          if (this.comboBanner.life <= 0) this.comboBanner = null;
        }

        if (this.shakeTime > 0) {
          this.shakeTime = Math.max(0, this.shakeTime - delta);
        }
      }

      render(state, drag, audio, ui) {
        if (!this.layout) return;
        var ctx = this.ctx;
        var view = ui || {};
        ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
        ctx.clearRect(0, 0, this.width, this.height);

        ctx.save();
        this._drawBackground();

        if (view.screen === 'home') {
          this._drawHome(state, audio, view.pressedButton);
          ctx.restore();
          if (audio && audio.supported) {
            this._drawMuteButton(audio.muted, view.pressedButton === 'mute');
          }
          this._drawSettingsButton(!!view.settingsOpen, view.pressedButton === 'settings');
          if (view.settingsOpen) {
            this._drawSettingsPanel(view.settings, audio, view.pressedButton);
          }
          return;
        }

        if (this.shakeTime > 0) {
          var amount = this.shakeMagnitude * (this.shakeTime / TIMING.SCREEN_SHAKE);
          ctx.translate(
            Math.sin(this.time * 120) * amount,
            Math.cos(this.time * 97) * amount * 0.65
          );
        }

        this._drawHeader(state);
        this._drawBoard(state, drag);
        this._drawTray(state, drag);
        this._drawEffects();
        if (view.tutorial && view.tutorial.active) {
          this._drawTutorial(view.tutorial, state);
        }
        this._drawDragPiece(state, drag);
        ctx.restore();

        if (state.phase === 'gameover') {
          this._drawGameOver(state, view.pressedButton);
        }

        // 静音按钮始终位于最上层，游戏结束时也可操作。
        if (audio && audio.supported) {
          this._drawMuteButton(audio.muted, view.pressedButton === 'mute');
        }
        this._drawSettingsButton(!!view.settingsOpen, view.pressedButton === 'settings');
        if (view.settingsOpen) {
          this._drawSettingsPanel(view.settings, audio, view.pressedButton);
        }
      }

      /* ============================================================
       * 背景 / 头部
       * ============================================================ */

      _drawBackground() {
        if (this._spriteSupported) {
          if (!this._backgroundCache) this._buildBackgroundCache();
          if (this._backgroundCache) {
            this.ctx.drawImage(this._backgroundCache, 0, 0, this.width, this.height);
            return;
          }
        }
        this._paintBackground();
      }

      _buildBackgroundCache() {
        try {
          var canvas = document.createElement('canvas');
          canvas.width = Math.max(1, Math.round(this.width * this.dpr));
          canvas.height = Math.max(1, Math.round(this.height * this.dpr));
          var ctx = canvas.getContext('2d');
          if (!ctx) return;
          ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
          var previous = this.ctx;
          this.ctx = ctx;
          this._paintBackground();
          this.ctx = previous;
          this._backgroundCache = canvas;
        } catch (err) {
          this._spriteSupported = false;
          this._backgroundCache = null;
        }
      }

      _paintBackground() {
        var ctx = this.ctx;
        var w = this.width;
        var h = this.height;
        var bg = ctx.createLinearGradient(0, 0, 0, h);
        bg.addColorStop(0, '#07111F');
        bg.addColorStop(0.52, '#0A1729');
        bg.addColorStop(1, '#060D18');
        ctx.fillStyle = bg;
        ctx.fillRect(0, 0, w, h);

        this._radialGlow(w * 0.12, h * 0.18, w * 0.74, 'rgba(57,120,255,0.13)');
        this._radialGlow(w * 0.92, h * 0.64, w * 0.7, 'rgba(255,107,107,0.08)');
        this._radialGlow(w * 0.45, h * 1.02, w * 0.9, 'rgba(46,216,182,0.06)');

        // 细点阵纹理
        ctx.save();
        ctx.fillStyle = 'rgba(255,255,255,0.026)';
        var step = Math.max(28, w / 18);
        for (var y = step; y < h; y += step) {
          for (var x = step; x < w; x += step) {
            ctx.fillRect(x, y, 1.2, 1.2);
          }
        }
        ctx.restore();

        // 底部暗角
        var vignette = ctx.createLinearGradient(0, h * 0.65, 0, h);
        vignette.addColorStop(0, 'rgba(0,0,0,0)');
        vignette.addColorStop(1, 'rgba(0,0,0,0.32)');
        ctx.fillStyle = vignette;
        ctx.fillRect(0, h * 0.65, w, h * 0.35);
      }

      _radialGlow(x, y, radius, color) {
        var ctx = this.ctx;
        var g = ctx.createRadialGradient(x, y, 0, x, y, Math.max(1, radius));
        g.addColorStop(0, color);
        g.addColorStop(1, 'rgba(0,0,0,0)');
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, this.width, this.height);
      }

      _drawHome(state, audio, pressedButton) {
        var ctx = this.ctx;
        var w = this.width;
        var h = this.height;
        var portrait = this.layout.mode === 'portrait';
        var button = this.layout.homeButton;
        var titleSize = clamp(Math.min(w * 0.12, h * 0.09), 32, 64);
        var titleY = h * (portrait ? 0.29 : 0.32);
        var cell = clamp(Math.min(w, h) * 0.045, 18, 28);

        // 装饰方块
        var clusterWidth = cell * 4 + 12;
        var clusterX = w / 2 - clusterWidth / 2;
        var clusterY = titleY - titleSize * 0.95 - cell * 0.75;
        var clusterColors = [2, 3, 5, 1];
        for (var i = 0; i < clusterColors.length; i++) {
          this._drawBlock(
            clusterX + i * (cell + 4),
            clusterY + (i === 2 ? -cell * 0.18 : 0),
            cell,
            clusterColors[i],
            0.96
          );
        }

        ctx.save();
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = font(900, titleSize);
        var prefixWidth = ctx.measureText('方块').width;
        var suffixWidth = ctx.measureText('大爆炸').width;
        var totalWidth = prefixWidth + suffixWidth;
        var maxTitleWidth = w - 48;
        if (totalWidth > maxTitleWidth) {
          titleSize *= maxTitleWidth / totalWidth;
          titleSize = Math.max(24, titleSize);
          ctx.font = font(900, titleSize);
          prefixWidth = ctx.measureText('方块').width;
          suffixWidth = ctx.measureText('大爆炸').width;
        }
        ctx.shadowColor = 'rgba(255,201,60,0.16)';
        ctx.shadowBlur = 26;
        var startX = w / 2 - (prefixWidth + suffixWidth) / 2;
        ctx.textAlign = 'left';
        ctx.fillStyle = '#F6F8FF';
        ctx.fillText('方块', startX, titleY);
        ctx.fillStyle = '#FFC93C';
        ctx.fillText('大爆炸', startX + prefixWidth, titleY);
        ctx.restore();

        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = font(700, clamp(titleSize * 0.24, 10, 15));
        ctx.fillStyle = 'rgba(213,225,255,0.52)';
        ctx.fillText('GRID POP · 10 × 10', w / 2, titleY + titleSize * 0.68);

        // 关卡徽章
        var badgeW = clamp(w * 0.44, 174, 248);
        var badgeH = clamp(h * 0.055, 34, 44);
        var badgeY = titleY + titleSize * 0.9 + (portrait ? 24 : 18);
        ctx.save();
        this._roundRect(w / 2 - badgeW / 2, badgeY, badgeW, badgeH, badgeH / 2);
        ctx.fillStyle = 'rgba(255,255,255,0.06)';
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,201,60,0.34)';
        ctx.lineWidth = 1;
        ctx.stroke();
        ctx.restore();

        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = font(800, clamp(badgeH * 0.38, 14, 18));
        ctx.fillStyle = '#FFD66E';
        ctx.fillText('第 1 关', w / 2, badgeY + badgeH * 0.51);

        var bestY = badgeY + badgeH + 22;
        ctx.font = font(600, clamp(h * 0.022, 11, 15));
        ctx.fillStyle = 'rgba(213,225,255,0.55)';
        ctx.fillText('最高分 ' + formatNumber(state.bestScore), w / 2, bestY);

        this._drawJellyButton(button, '开始第 1 关', pressedButton === 'start');

        ctx.font = font(600, clamp(h * 0.018, 10, 12));
        ctx.fillStyle = 'rgba(213,225,255,0.32)';
        ctx.fillText(
          '拖动方块 · 填满整行 · 连续消除',
          w / 2,
          button.y + button.h + (portrait ? 28 : 20)
        );
      }

      _drawHeader(state) {
        var ctx = this.ctx;
        var header = this.layout.header;
        var score = header.score;
        var combo = state.combo || 0;

        var titleMax = score.x - header.x - 10;
        var titleSize = clamp(header.h * 0.285, 16, 29);
        ctx.font = font(900, titleSize);
        var prefixWidth = ctx.measureText('方块').width;
        var suffixWidth = ctx.measureText('大爆炸').width;
        var totalWidth = prefixWidth + suffixWidth;
        if (totalWidth > titleMax) {
          titleSize *= titleMax / totalWidth;
          titleSize = Math.max(12, titleSize);
          ctx.font = font(900, titleSize);
          prefixWidth = ctx.measureText('方块').width;
          suffixWidth = ctx.measureText('大爆炸').width;
        }

        var titleY = header.y + header.h * 0.44;
        ctx.textAlign = 'left';
        ctx.textBaseline = 'middle';
        ctx.fillStyle = '#F6F8FF';
        ctx.fillText('方块', header.x, titleY);
        ctx.fillStyle = '#FFC93C';
        ctx.fillText('大爆炸', header.x + prefixWidth, titleY);

        var subSize = clamp(header.h * 0.115, 9, 12);
        ctx.font = font(700, subSize);
        ctx.fillStyle = 'rgba(213,225,255,0.52)';
        ctx.fillText('GRID POP · 1010', header.x, header.y + header.h * 0.75);

        // 分值卡片
        ctx.save();
        this._roundRect(score.x, score.y, score.w, score.h, clamp(score.h * 0.19, 10, 16));
        ctx.fillStyle = 'rgba(255,255,255,0.055)';
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,255,255,0.10)';
        ctx.lineWidth = 1;
        ctx.stroke();
        ctx.restore();

        var pad = clamp(score.w * 0.08, 9, 14);
        var labelSize = clamp(score.h * 0.145, 9, 12);
        ctx.textAlign = 'left';
        ctx.textBaseline = 'middle';
        ctx.font = font(600, labelSize);
        ctx.fillStyle = 'rgba(213,225,255,0.55)';
        ctx.fillText('分数', score.x + pad, score.y + score.h * 0.17);

        if (state.newRecord && state.phase === 'gameover') {
          ctx.textAlign = 'right';
          ctx.fillStyle = '#FFC93C';
          ctx.font = font(800, labelSize);
          ctx.fillText('新纪录', score.x + score.w - pad, score.y + score.h * 0.17);
        } else if (combo >= CONSTANTS.SCORE.COMBO_DISPLAY_MIN) {
          ctx.textAlign = 'right';
          ctx.fillStyle = '#FFC93C';
          ctx.font = font(800, labelSize);
          ctx.fillText('连击 ×' + combo, score.x + score.w - pad, score.y + score.h * 0.17);
        }

        var valueSize = clamp(score.h * 0.37, 20, 34);
        var valueText = formatNumber(state.score);
        ctx.textAlign = 'left';
        ctx.font = font(900, valueSize);
        var valueWidth = ctx.measureText(valueText).width;
        var valueMaxWidth = score.w - pad * 2;
        if (valueWidth > valueMaxWidth) {
          valueSize = Math.max(12, valueSize * (valueMaxWidth / valueWidth));
          ctx.font = font(900, valueSize);
        }
        ctx.fillStyle = '#FFFFFF';
        ctx.fillText(valueText, score.x + pad, score.y + score.h * 0.50);

        var bestSize = clamp(score.h * 0.145, 9, 11);
        var bestText = '最高 ' + formatNumber(state.displayBestScore());
        ctx.textAlign = 'left';
        ctx.font = font(600, bestSize);
        var bestWidth = ctx.measureText(bestText).width;
        if (bestWidth > valueMaxWidth) {
          bestSize = Math.max(7, bestSize * (valueMaxWidth / bestWidth));
          ctx.font = font(600, bestSize);
        }
        ctx.fillStyle = 'rgba(213,225,255,0.62)';
        ctx.fillText(bestText, score.x + pad, score.y + score.h * 0.82);
      }

      /* ============================================================
       * 棋盘
       * ============================================================ */

      _getBoardGridCache() {
        if (!this._spriteSupported || !this.layout) return null;
        if (this._boardGridCache) return this._boardGridCache.canvas;
        try {
          var board = this.layout.board;
          var width = board.cell * N + board.gap * (N - 1);
          var canvas = document.createElement('canvas');
          canvas.width = Math.max(1, Math.ceil(width * this.dpr));
          canvas.height = Math.max(1, Math.ceil(width * this.dpr));
          var ctx = canvas.getContext('2d');
          if (!ctx) return null;
          ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
          var previous = this.ctx;
          this.ctx = ctx;
          for (var r = 0; r < N; r++) {
            for (var c = 0; c < N; c++) {
              var x = c * (board.cell + board.gap);
              var y = r * (board.cell + board.gap);
              this._roundRect(x, y, board.cell, board.cell, Math.max(3, board.cell * 0.2));
              ctx.fillStyle = 'rgba(255,255,255,0.042)';
              ctx.fill();
              if (board.cell > 17) {
                ctx.strokeStyle = 'rgba(255,255,255,0.028)';
                ctx.lineWidth = 1;
                ctx.stroke();
              }
            }
          }
          this.ctx = previous;
          this._boardGridCache = { canvas: canvas, width: width };
          return canvas;
        } catch (err) {
          return null;
        }
      }

      _drawBoard(state, drag) {
        var ctx = this.ctx;
        var board = this.layout.board;
        var size = board.size;

        // 外框与柔光
        ctx.save();
        this._roundRect(board.x, board.y, size, size, clamp(size * 0.045, 12, 26));
        var frame = ctx.createLinearGradient(board.x, board.y, board.x, board.y + size);
        frame.addColorStop(0, '#14223A');
        frame.addColorStop(1, '#0C1628');
        ctx.fillStyle = frame;
        ctx.shadowColor = 'rgba(0,0,0,0.45)';
        ctx.shadowBlur = Math.min(32, size * 0.07);
        ctx.shadowOffsetY = 12;
        ctx.fill();
        ctx.restore();

        ctx.save();
        this._roundRect(board.x + 0.5, board.y + 0.5, size - 1, size - 1, clamp(size * 0.045, 12, 26));
        ctx.strokeStyle = 'rgba(255,255,255,0.08)';
        ctx.lineWidth = 1;
        ctx.stroke();
        ctx.restore();

        // 空槽（缓存为一张网格图，避免每帧绘制 100 个圆角矩形）
        var gridCache = this._getBoardGridCache();
        if (gridCache) {
          var gridW = board.cell * N + board.gap * (N - 1);
          ctx.drawImage(gridCache, board.gridX, board.gridY, gridW, gridW);
        } else {
          for (var r = 0; r < N; r++) {
            for (var c = 0; c < N; c++) {
              if (state.board.cells[r][c] !== -1) continue;
              var pos = this._cellRect(r, c);
              this._roundRect(pos.x, pos.y, pos.w, pos.h, Math.max(3, board.cell * 0.20));
              ctx.fillStyle = 'rgba(255,255,255,0.042)';
              ctx.fill();
              if (board.cell > 17) {
                ctx.strokeStyle = 'rgba(255,255,255,0.028)';
                ctx.lineWidth = 1;
                ctx.stroke();
              }
            }
          }
        }

        this._drawClearPredictions(drag);

        // 已填格子
        for (r = 0; r < N; r++) {
          for (c = 0; c < N; c++) {
            var colorId = state.board.cells[r][c];
            if (colorId === -1) continue;
            var cell = this._cellRect(r, c);
            this._drawBlock(cell.x, cell.y, cell.w, colorId, 1);
          }
        }

        // 放置高光
        for (var i = 0; i < this.placePops.length; i++) {
          var pop = this.placePops[i];
          var progress = 1 - pop.life / pop.duration;
          var alpha = Math.max(0, 1 - progress);
          if (alpha <= 0) continue;
          for (var j = 0; j < pop.cells.length; j++) {
            var pc = pop.cells[j];
            var pRect = this._cellRect(pc.row, pc.col);
            this._roundRect(
              pRect.x - 1,
              pRect.y - 1,
              pRect.w + 2,
              pRect.h + 2,
              Math.max(3, board.cell * 0.22)
            );
            ctx.strokeStyle = 'rgba(255,255,255,' + (alpha * 0.75) + ')';
            ctx.lineWidth = 1.5;
            ctx.stroke();
          }
        }

        this._drawDropGhost(drag);
        this._drawLineFlashes();
      }

      _drawClearPredictions(drag) {
        if (!drag || !drag.preview || !drag.preview.canPlace) return;
        var ctx = this.ctx;
        var board = this.layout.board;
        var rows = drag.preview.fullRows || [];
        var cols = drag.preview.fullCols || [];
        if (!rows.length && !cols.length) return;

        ctx.save();
        ctx.fillStyle = 'rgba(255,201,60,0.10)';
        for (var i = 0; i < rows.length; i++) {
          var rect = this._cellRect(rows[i], 0);
          this._roundRect(rect.x - 2, rect.y - 2, board.cell * N + board.gap * (N - 1) + 4, rect.h + 4, 5);
          ctx.fill();
        }
        for (var j = 0; j < cols.length; j++) {
          var colRect = this._cellRect(0, cols[j]);
          this._roundRect(colRect.x - 2, colRect.y - 2, colRect.w + 4, board.cell * N + board.gap * (N - 1) + 4, 5);
          ctx.fill();
        }

        ctx.strokeStyle = 'rgba(255,214,96,0.75)';
        ctx.lineWidth = 1.5;
        if (ctx.setLineDash) ctx.setLineDash([6, 5]);
        for (var k = 0; k < rows.length; k++) {
          var rr = this._cellRect(rows[k], 0);
          this._roundRect(rr.x - 2, rr.y - 2, board.cell * N + board.gap * (N - 1) + 4, rr.h + 4, 5);
          ctx.stroke();
        }
        for (var m = 0; m < cols.length; m++) {
          var cc = this._cellRect(0, cols[m]);
          this._roundRect(cc.x - 2, cc.y - 2, cc.w + 4, board.cell * N + board.gap * (N - 1) + 4, 5);
          ctx.stroke();
        }
        if (ctx.setLineDash) ctx.setLineDash([]);
        ctx.restore();
      }

      _drawDropGhost(drag) {
        if (!drag || !drag.preview) return;
        var preview = drag.preview;
        var ctx = this.ctx;
        var piece = drag.piece;
        var board = this.layout.board;

        if (preview.canPlace) {
          for (var i = 0; i < piece.cells.length; i++) {
            var rr = preview.row + piece.cells[i].row;
            var cc = preview.col + piece.cells[i].col;
            var rect = this._cellRect(rr, cc);
            var color = colorFor(piece.colorId);
            this._roundRect(rect.x, rect.y, rect.w, rect.h, Math.max(3, board.cell * 0.2));
            ctx.fillStyle = rgba(color.light, 0.13);
            ctx.fill();
            ctx.strokeStyle = rgba(color.light, 0.6);
            ctx.lineWidth = 1.5;
            ctx.stroke();
          }
        } else {
          // 红色标出真正的碰撞格，帮助玩家调整
          for (var j = 0; j < piece.cells.length; j++) {
            var r2 = preview.row + piece.cells[j].row;
            var c2 = preview.col + piece.cells[j].col;
            if (r2 < 0 || c2 < 0 || r2 >= N || c2 >= N) continue;
            if (drag.stateBoard && drag.stateBoard[r2][c2] !== -1) {
              var hit = this._cellRect(r2, c2);
              this._roundRect(hit.x, hit.y, hit.w, hit.h, Math.max(3, board.cell * 0.2));
              ctx.fillStyle = 'rgba(255,82,95,0.42)';
              ctx.fill();
              ctx.strokeStyle = 'rgba(255,130,140,0.9)';
              ctx.lineWidth = 1.5;
              ctx.stroke();
            }
          }
        }
      }

      _drawLineFlashes() {
        var ctx = this.ctx;
        var board = this.layout.board;
        for (var i = 0; i < this.flashes.length; i++) {
          var f = this.flashes[i];
          var t = 1 - f.life / f.duration;
          var alpha = Math.sin(Math.min(1, t) * Math.PI) * 0.26;
          if (alpha <= 0) continue;

          for (var n = 0; n < N; n++) {
            var rect = f.type === 'row' ? this._cellRect(f.index, n) : this._cellRect(n, f.index);
            this._roundRect(rect.x, rect.y, rect.w, rect.h, Math.max(3, board.cell * 0.2));
            ctx.fillStyle = 'rgba(255,205,80,' + alpha + ')';
            ctx.fill();
            ctx.strokeStyle = 'rgba(255,236,150,' + alpha * 0.9 + ')';
            ctx.lineWidth = 1;
            ctx.stroke();
          }
        }
      }

      _cellRect(row, col) {
        var board = this.layout.board;
        return {
          x: board.gridX + col * (board.cell + board.gap),
          y: board.gridY + row * (board.cell + board.gap),
          w: board.cell,
          h: board.cell,
        };
      }

      /* ============================================================
       * 托盘 / 拖拽方块
       * ============================================================ */

      _drawTray(state, drag) {
        var ctx = this.ctx;
        var tray = this.layout.tray;
        var hint = tray.hint;
        var showHint = state.placements === 0;

        if (showHint) {
          var pulse = 0.65 + Math.sin(this.time * 3.2) * 0.15;
          ctx.save();
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.font = font(600, clamp(tray.h * 0.1, 9, 12));
          ctx.fillStyle = 'rgba(213,225,255,' + pulse + ')';
          ctx.fillText('拖动方块 · 填满整行或整列', hint.x + hint.w / 2, hint.y + hint.h * 0.5);
          ctx.restore();
        } else {
          ctx.save();
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.font = font(600, clamp(tray.h * 0.1, 9, 11));
          ctx.fillStyle = 'rgba(213,225,255,0.30)';
          ctx.fillText('三块用完自动补充', hint.x + hint.w / 2, hint.y + hint.h * 0.5);
          ctx.restore();
        }

        for (var i = 0; i < tray.slots.length; i++) {
          var slot = tray.slots[i];
          ctx.save();
          this._roundRect(slot.x, slot.y, slot.w, slot.h, clamp(slot.h * 0.18, 10, 18));
          ctx.fillStyle = 'rgba(255,255,255,0.034)';
          ctx.fill();
          ctx.strokeStyle = 'rgba(255,255,255,0.062)';
          ctx.lineWidth = 1;
          ctx.stroke();
          ctx.restore();

          var piece = state.tray[i];
          if (!piece) {
            // 已使用占位
            ctx.save();
            ctx.strokeStyle = 'rgba(255,255,255,0.10)';
            ctx.lineWidth = 1;
            if (ctx.setLineDash) ctx.setLineDash([4, 5]);
            var dotR = clamp(slot.h * 0.06, 2, 4);
            ctx.beginPath();
            ctx.arc(slot.x + slot.w / 2, slot.y + slot.h / 2, dotR, 0, Math.PI * 2);
            ctx.stroke();
            if (ctx.setLineDash) ctx.setLineDash([]);
            ctx.restore();
            continue;
          }

          if (drag && drag.index === i) continue;

          var bounds = this.getTrayPieceBounds(i, piece);
          this._drawPieceAt(piece, bounds.x, bounds.y, bounds.cell, 1);
        }
      }

      getTrayPieceBounds(index, piece) {
        if (!this.layout || !piece) return null;
        var slot = this.layout.traySlots[index];
        if (!slot) return null;
        var maxW = slot.w - Math.min(18, slot.w * 0.12);
        var maxH = slot.h - Math.min(18, slot.h * 0.12);
        var cell = Math.min(
          maxW / piece.width,
          maxH / piece.height,
          this.layout.board.cell * 0.92
        );
        cell = Math.max(5, cell);
        var w = piece.width * cell;
        var h = piece.height * cell;
        return {
          x: slot.x + (slot.w - w) / 2,
          y: slot.y + (slot.h - h) / 2,
          w: w,
          h: h,
          cell: cell,
        };
      }

      pickTrayPiece(x, y, state) {
        if (!this.layout) return -1;
        for (var i = 0; i < this.layout.traySlots.length; i++) {
          var slot = this.layout.traySlots[i];
          if (x < slot.x - 3 || y < slot.y - 3 || x > slot.x + slot.w + 3 || y > slot.y + slot.h + 3) {
            continue;
          }
          if (state.tray[i]) return i;
        }
        return -1;
      }

      _drawDragPiece(state, drag) {
        if (!drag || !drag.piece || drag.visualX == null || drag.visualY == null) return;
        var ctx = this.ctx;
        var piece = drag.piece;
        var cell = drag.cell || this.layout.board.cell;
        var alpha = drag.preview && !drag.preview.canPlace ? 0.86 : 0.98;
        var step = cell + this.layout.board.gap;

        // 只画一层偏移阴影，避免每个色块每层都执行 shadowBlur（小游戏性能更稳）
        ctx.save();
        ctx.fillStyle = 'rgba(0,0,0,0.28)';
        for (var s = 0; s < piece.cells.length; s++) {
          var sx = drag.visualX + piece.cells[s].col * step + 3;
          var sy = drag.visualY + piece.cells[s].row * step + 7;
          this._roundRect(sx, sy, cell, cell, Math.max(2, cell * 0.21));
          ctx.fill();
        }
        ctx.restore();

        for (var i = 0; i < piece.cells.length; i++) {
          var x = drag.visualX + piece.cells[i].col * step;
          var y = drag.visualY + piece.cells[i].row * step;
          this._drawBlock(x, y, cell, piece.colorId, alpha);
        }
      }

      _drawPieceAt(piece, x, y, cell, alpha) {
        for (var i = 0; i < piece.cells.length; i++) {
          var bx = x + piece.cells[i].col * (cell + Math.max(1, cell * 0.08));
          var by = y + piece.cells[i].row * (cell + Math.max(1, cell * 0.08));
          this._drawBlock(bx, by, cell, piece.colorId, alpha == null ? 1 : alpha);
        }
      }

      _drawBlock(x, y, size, colorId, alpha) {
        if (size <= 0.5) return;
        var a = alpha == null ? 1 : alpha;
        if (this._spriteSupported) {
          var sprite = this._getBlockSprite(colorId, size);
          if (sprite) {
            var ctx = this.ctx;
            var pad = sprite.pad;
            ctx.globalAlpha = a;
            ctx.drawImage(
              sprite.canvas,
              x - pad,
              y - pad,
              size + pad * 2,
              size + pad * 2
            );
            ctx.globalAlpha = 1;
            return;
          }
        }
        this._paintBlock(x, y, size, colorId, a);
      }

      _getBlockSprite(colorId, size) {
        var key = colorId + '|' + Math.round(size * 10) + '|' + this.dpr;
        if (this._blockSprites[key]) return this._blockSprites[key];
        try {
          var pad = 2;
          var canvas = document.createElement('canvas');
          canvas.width = Math.max(1, Math.ceil((size + pad * 2) * this.dpr));
          canvas.height = Math.max(1, Math.ceil((size + pad * 2) * this.dpr));
          var ctx = canvas.getContext('2d');
          if (!ctx) return null;
          ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
          var previous = this.ctx;
          this.ctx = ctx;
          this._paintBlock(pad, pad, size, colorId, 1);
          this.ctx = previous;
          this._blockSprites[key] = { canvas: canvas, pad: pad };
          return this._blockSprites[key];
        } catch (err) {
          this._spriteSupported = false;
          this._blockSprites = {};
          return null;
        }
      }

      _paintBlock(x, y, size, colorId, alpha) {
        if (size <= 0.5) return;
        var ctx = this.ctx;
        var color = colorFor(colorId);
        var radius = Math.max(2, size * 0.21);
        ctx.globalAlpha = alpha == null ? 1 : alpha;

        // 底部暗色，形成轻微厚度
        this._roundRect(x, y + Math.max(0.5, size * 0.035), size, size, radius);
        ctx.fillStyle = color.dark;
        ctx.fill();

        // 主体
        this._roundRect(x, y, size, size - Math.max(0.5, size * 0.035), radius);
        ctx.fillStyle = color.base;
        ctx.fill();

        // 上半部高光
        var glossH = size * 0.39;
        this._roundRect(x + size * 0.08, y + size * 0.07, size * 0.84, glossH, Math.max(1, radius * 0.72));
        ctx.fillStyle = 'rgba(255,255,255,0.19)';
        ctx.fill();

        // 左上角小亮点
        if (size > 10) {
          this._roundRect(x + size * 0.16, y + size * 0.6, size * 0.2, size * 0.12, size * 0.06);
          ctx.fillStyle = 'rgba(255,255,255,0.14)';
          ctx.fill();
        }

        this._roundRect(x + 0.5, y + 0.5, size - 1, size - 1, radius);
        ctx.strokeStyle = 'rgba(255,255,255,0.16)';
        ctx.lineWidth = Math.max(0.65, size * 0.026);
        ctx.stroke();
        ctx.globalAlpha = 1;
      }

      /* ============================================================
       * 粒子 / 飘分 / 连击
       * ============================================================ */

      addPlacementEffect(result) {
        if (!this.layout || !result || !result.ok) return;
        var now = this.time;
        var board = this.layout.board;

        if (result.placedCells && result.placedCells.length) {
          this.placePops.push({
            cells: result.placedCells,
            start: now,
            life: TIMING.PLACE_POP,
            duration: TIMING.PLACE_POP,
          });
        }

        if (!result.clearedLines) return;

        // 行列闪光
        for (var i = 0; i < result.fullRows.length; i++) {
          this.flashes.push({
            type: 'row',
            index: result.fullRows[i],
            life: TIMING.CLEAR_FLASH,
            duration: TIMING.CLEAR_FLASH,
          });
        }
        for (var j = 0; j < result.fullCols.length; j++) {
          this.flashes.push({
            type: 'col',
            index: result.fullCols[j],
            life: TIMING.CLEAR_FLASH,
            duration: TIMING.CLEAR_FLASH,
          });
        }

        // 粒子
        var maxParticles = 140;
        for (var k = 0; k < result.removedCells.length; k++) {
          var removed = result.removedCells[k];
          if (removed.colorId < 0) continue;
          var rect = this._cellRect(removed.row, removed.col);
          var count = this.particles.length > maxParticles - 6 ? 1 : 2;
          for (var p = 0; p < count; p++) {
            if (this.particles.length >= maxParticles) break;
            var color = colorFor(removed.colorId);
            this.particles.push({
              x: rect.x + rect.w * (0.3 + Math.random() * 0.4),
              y: rect.y + rect.h * (0.3 + Math.random() * 0.4),
              vx: (Math.random() - 0.5) * 260,
              vy: -90 - Math.random() * 190,
              size: Math.max(2, rect.w * (0.10 + Math.random() * 0.14)),
              color: Math.random() > 0.45 ? color.base : color.light,
              life: 0.55 + Math.random() * 0.45,
              maxLife: 1,
              rot: Math.random() * Math.PI,
              spin: (Math.random() - 0.5) * 14,
            });
          }
        }
        for (p = 0; p < this.particles.length; p++) {
          this.particles[p].maxLife = Math.max(this.particles[p].maxLife, this.particles[p].life);
        }

        // 飘分位置：消除区域中心
        var sumX = 0;
        var sumY = 0;
        for (var m = 0; m < result.removedCells.length; m++) {
          var cell = this._cellRect(result.removedCells[m].row, result.removedCells[m].col);
          sumX += cell.x + cell.w / 2;
          sumY += cell.y + cell.h / 2;
        }
        var px = result.removedCells.length ? sumX / result.removedCells.length : board.centerX;
        var py = result.removedCells.length ? sumY / result.removedCells.length : board.centerY;
        px = clamp(px, board.x + 60, board.x + board.size - 60);
        py = clamp(py, board.y + 40, board.y + board.size - 30);

        if (result.combo >= CONSTANTS.SCORE.COMBO_DISPLAY_MIN) {
          this.comboBanner = {
            text: '连击 ×' + result.combo,
            sub: '+' + formatNumber(result.points),
            life: TIMING.COMBO_BANNER,
            duration: TIMING.COMBO_BANNER,
          };
        } else {
          this.scorePopups.push({
            text: '+' + formatNumber(result.points),
            x: px,
            y: py,
            life: TIMING.SCORE_POPUP,
            duration: TIMING.SCORE_POPUP,
          });
        }

        if (result.clearedLines >= 2) {
          this.shakeTime = TIMING.SCREEN_SHAKE;
          this.shakeMagnitude = Math.min(9, 3 + result.clearedLines * 1.2);
        }
      }

      _drawTutorial(tutorial, state) {
        if (!tutorial || !tutorial.active) return;
        var piece = state.tray[tutorial.pieceIndex];
        if (!piece) return;
        var pieceBounds = this.getTrayPieceBounds(tutorial.pieceIndex, piece);
        if (!pieceBounds) return;

        var targetCells = [];
        var minX = Infinity;
        var minY = Infinity;
        var maxX = -Infinity;
        var maxY = -Infinity;
        for (var i = 0; i < piece.cells.length; i++) {
          var row = tutorial.row + piece.cells[i].row;
          var col = tutorial.col + piece.cells[i].col;
          var cell = this._cellRect(row, col);
          targetCells.push({ row: row, col: col, rect: cell });
          minX = Math.min(minX, cell.x);
          minY = Math.min(minY, cell.y);
          maxX = Math.max(maxX, cell.x + cell.w);
          maxY = Math.max(maxY, cell.y + cell.h);
        }
        if (!targetCells.length) return;

        var targetBounds = {
          x: minX - 8,
          y: minY - 8,
          w: maxX - minX + 16,
          h: maxY - minY + 16,
        };
        var sourceHole = {
          x: pieceBounds.x - 9,
          y: pieceBounds.y - 9,
          w: pieceBounds.w + 18,
          h: pieceBounds.h + 18,
        };
        var ctx = this.ctx;
        var pulse = 0.65 + Math.sin(this.time * 4.2) * 0.2;

        ctx.save();
        // 聚光灯：全屏压暗，挖出方块与目标两个孔
        ctx.fillStyle = 'rgba(3,7,13,0.68)';
        ctx.beginPath();
        ctx.rect(0, 0, this.width, this.height);
        this._roundRectPath(sourceHole.x, sourceHole.y, sourceHole.w, sourceHole.h, 16);
        this._roundRectPath(
          targetBounds.x,
          targetBounds.y,
          targetBounds.w,
          targetBounds.h,
          12
        );
        ctx.fill('evenodd');

        // 目标行提示（第 2 步补底行）
        if (tutorial.step === 2) {
          var rowFirst = this._cellRect(9, 0);
          var rowLast = this._cellRect(9, CONSTANTS.BOARD_SIZE - 1);
          for (var c = 0; c < CONSTANTS.BOARD_SIZE; c++) {
            var rowRect = this._cellRect(9, c);
            this._roundRect(rowRect.x, rowRect.y, rowRect.w, rowRect.h, Math.max(3, rowRect.w * 0.2));
            ctx.fillStyle = 'rgba(255,201,60,' + (0.14 + pulse * 0.06) + ')';
            ctx.fill();
            ctx.strokeStyle = 'rgba(255,214,110,0.24)';
            ctx.lineWidth = 1;
            ctx.stroke();
          }
          var rowW = rowLast.x + rowLast.w - rowFirst.x;
          this._roundRect(rowFirst.x - 3, rowFirst.y - 3, rowW + 6, rowFirst.h + 6, 7);
          ctx.strokeStyle = 'rgba(255,214,110,' + (0.48 + pulse * 0.25) + ')';
          ctx.lineWidth = 2;
          if (ctx.setLineDash) ctx.setLineDash([6, 5]);
          ctx.stroke();
          if (ctx.setLineDash) ctx.setLineDash([]);
        }

        // 目标格高亮
        for (var t = 0; t < targetCells.length; t++) {
          var target = targetCells[t].rect;
          this._roundRect(target.x, target.y, target.w, target.h, Math.max(3, target.w * 0.2));
          ctx.fillStyle = 'rgba(255,201,60,' + (0.24 + pulse * 0.12) + ')';
          ctx.fill();
          ctx.strokeStyle = 'rgba(255,229,145,' + (0.7 + pulse * 0.25) + ')';
          ctx.lineWidth = 2;
          ctx.stroke();
        }

        // 方块托盘的脉冲描边
        this._roundRect(sourceHole.x, sourceHole.y, sourceHole.w, sourceHole.h, 16);
        ctx.strokeStyle = 'rgba(255,201,60,' + (0.45 + pulse * 0.35) + ')';
        ctx.lineWidth = 2;
        ctx.stroke();

        // 手势轨迹
        var sx = pieceBounds.x + pieceBounds.w / 2;
        var sy = pieceBounds.y + pieceBounds.h / 2;
        var tx = targetBounds.x + targetBounds.w / 2;
        var ty = targetBounds.y + targetBounds.h / 2;
        var cpX = (sx + tx) / 2;
        var cpY = Math.min(sy, ty) - clamp(Math.abs(sy - ty) * 0.22, 44, 130);

        ctx.beginPath();
        ctx.moveTo(sx, sy);
        ctx.quadraticCurveTo(cpX, cpY, tx, ty);
        ctx.strokeStyle = 'rgba(255,255,255,0.52)';
        ctx.lineWidth = 2;
        if (ctx.setLineDash) ctx.setLineDash([6, 8]);
        ctx.stroke();
        if (ctx.setLineDash) ctx.setLineDash([]);

        var progress = (this.time * 0.48) % 1;
        var inv = 1 - progress;
        var hx = inv * inv * sx + 2 * inv * progress * cpX + progress * progress * tx;
        var hy = inv * inv * sy + 2 * inv * progress * cpY + progress * progress * ty;

        ctx.beginPath();
        ctx.arc(hx, hy, 13 + pulse * 3, 0, Math.PI * 2);
        ctx.fillStyle = 'rgba(255,255,255,0.92)';
        ctx.fill();
        ctx.beginPath();
        ctx.arc(hx, hy, 19 + pulse * 4, 0, Math.PI * 2);
        ctx.strokeStyle = 'rgba(255,201,60,0.7)';
        ctx.lineWidth = 2;
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(hx, hy, 5, 0, Math.PI * 2);
        ctx.fillStyle = '#FF9F43';
        ctx.fill();

        // 目标位置的小落点环
        ctx.beginPath();
        ctx.arc(tx, ty, 8 + pulse * 4, 0, Math.PI * 2);
        ctx.strokeStyle = 'rgba(255,229,145,0.8)';
        ctx.lineWidth = 2;
        ctx.stroke();
        ctx.restore();
      }

      _drawEffects() {
        var ctx = this.ctx;

        // 粒子
        for (var i = 0; i < this.particles.length; i++) {
          var p = this.particles[i];
          var alpha = clamp(p.life / 0.36, 0, 1);
          ctx.save();
          ctx.globalAlpha = alpha;
          ctx.translate(p.x, p.y);
          ctx.rotate(p.rot);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.size / 2, -p.size / 2, p.size, p.size);
          ctx.restore();
        }

        // 飘分
        for (var j = 0; j < this.scorePopups.length; j++) {
          var popup = this.scorePopups[j];
          var t = 1 - popup.life / popup.duration;
          var y = popup.y - 42 * t;
          var a = Math.min(1, (1 - t) * 2.6);
          ctx.save();
          ctx.globalAlpha = a;
          ctx.textAlign = 'center';
          ctx.textBaseline = 'middle';
          ctx.font = font(900, clamp(this.layout.board.cell * 0.72, 15, 30));
          ctx.lineWidth = 4;
          ctx.strokeStyle = 'rgba(4,9,16,0.70)';
          ctx.strokeText(popup.text, popup.x, y);
          ctx.fillStyle = '#FFE07A';
          ctx.fillText(popup.text, popup.x, y);
          ctx.restore();
        }

        this._drawComboBanner();
      }

      _drawComboBanner() {
        if (!this.comboBanner) return;
        var ctx = this.ctx;
        var board = this.layout.board;
        var t = 1 - this.comboBanner.life / this.comboBanner.duration;
        var alpha = Math.min(1, t * 8) * Math.min(1, (1 - t) * 5);
        var scale = 0.82 + Math.min(1, t * 3.2) * 0.18;
        var x = board.centerX;
        var y = board.y + board.size * 0.42;
        var w = clamp(board.size * 0.54, 156, 270);
        var h = clamp(board.size * 0.15, 46, 74);

        ctx.save();
        ctx.globalAlpha = Math.max(0, alpha);
        ctx.translate(x, y);
        ctx.scale(scale, scale);
        this._roundRect(-w / 2, -h / 2, w, h, h / 2);
        var g = ctx.createLinearGradient(-w / 2, -h / 2, w / 2, h / 2);
        g.addColorStop(0, 'rgba(255,159,67,0.96)');
        g.addColorStop(1, 'rgba(255,107,107,0.96)');
        ctx.fillStyle = g;
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,255,255,0.38)';
        ctx.lineWidth = 1.5;
        ctx.stroke();

        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillStyle = '#FFFFFF';
        ctx.font = font(900, clamp(h * 0.34, 16, 26));
        ctx.fillText(this.comboBanner.text, 0, -h * 0.12);
        ctx.fillStyle = 'rgba(255,255,255,0.85)';
        ctx.font = font(700, clamp(h * 0.21, 10, 15));
        ctx.fillText(this.comboBanner.sub, 0, h * 0.25);
        ctx.restore();
      }

      /* ============================================================
       * 游戏结束
       * ============================================================ */

      _drawGameOver(state, pressedButton) {
        var ctx = this.ctx;
        var modal = this.layout.modal;
        var w = this.width;
        var h = this.height;

        ctx.save();
        ctx.fillStyle = 'rgba(3,7,13,0.76)';
        ctx.fillRect(0, 0, w, h);
        ctx.restore();

        ctx.save();
        this._roundRect(modal.x, modal.y, modal.w, modal.h, 26);
        var g = ctx.createLinearGradient(modal.x, modal.y, modal.x, modal.y + modal.h);
        g.addColorStop(0, '#172742');
        g.addColorStop(1, '#0C1729');
        ctx.fillStyle = g;
        ctx.shadowColor = 'rgba(0,0,0,0.55)';
        ctx.shadowBlur = 40;
        ctx.shadowOffsetY = 18;
        ctx.fill();
        ctx.restore();

        ctx.save();
        this._roundRect(modal.x + 0.5, modal.y + 0.5, modal.w - 1, modal.h - 1, 26);
        ctx.strokeStyle = 'rgba(255,255,255,0.11)';
        ctx.lineWidth = 1;
        ctx.stroke();
        ctx.restore();

        var centerX = modal.x + modal.w / 2;
        var titleSize = clamp(modal.w * 0.085, 24, 34);
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = font(900, titleSize);
        ctx.fillStyle = '#F6F8FF';
        ctx.fillText(state.newRecord ? '新纪录！' : '游戏结束', centerX, modal.y + modal.h * 0.14);

        var scoreLabelSize = clamp(modal.w * 0.032, 10, 13);
        ctx.font = font(600, scoreLabelSize);
        ctx.fillStyle = 'rgba(213,225,255,0.58)';
        ctx.fillText('本局得分', centerX, modal.y + modal.h * 0.27);

        var scoreSize = clamp(modal.w * 0.155, 40, 62);
        var scoreText = formatNumber(state.score);
        var scoreMaxWidth = modal.w - 56;
        ctx.font = font(900, scoreSize);
        var scoreWidth = ctx.measureText(scoreText).width;
        if (scoreWidth > scoreMaxWidth) {
          scoreSize = Math.max(24, scoreSize * (scoreMaxWidth / scoreWidth));
          ctx.font = font(900, scoreSize);
        }
        ctx.fillStyle = '#FFD15C';
        ctx.fillText(scoreText, centerX, modal.y + modal.h * 0.38);

        // 统计条
        var statsTop = modal.y + modal.h * 0.49;
        var statsH = clamp(modal.h * 0.14, 50, 64);
        var statsX = modal.x + clamp(modal.w * 0.075, 18, 30);
        var statsW = modal.w - (statsX - modal.x) * 2;
        ctx.save();
        this._roundRect(statsX, statsTop, statsW, statsH, 14);
        ctx.fillStyle = 'rgba(255,255,255,0.045)';
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,255,255,0.06)';
        ctx.stroke();
        ctx.restore();

        var third = statsW / 3;
        this._drawStat('消除行数', String(state.linesCleared), statsX + third * 0.5, statsTop, statsH, third - 8);
        this._drawStat('最高连击', '×' + state.bestCombo, statsX + third * 1.5, statsTop, statsH, third - 8);
        this._drawStat('历史最高', formatNumber(state.displayBestScore()), statsX + third * 2.5, statsTop, statsH, third - 8);

        this._drawJellyButton(modal.button, '再来一局', pressedButton === 'restart');

        if (this.layout.mode === 'portrait') {
          ctx.font = font(500, 10);
          ctx.fillStyle = 'rgba(213,225,255,0.32)';
          ctx.fillText('点击按钮重新开始', centerX, modal.y + modal.h - 12);
        }
      }

      _drawJellyButton(button, label, pressed) {
        var ctx = this.ctx;
        var depth = 8;
        var faceH = button.h - depth;
        var radius = faceH / 2;
        var faceY = button.y + (pressed ? 5 : 0);
        var faceW = button.w * (pressed ? 1.012 : 1);
        var faceX = button.x - (faceW - button.w) / 2;

        ctx.save();
        // 底部厚度
        this._roundRect(button.x, button.y + depth, button.w, faceH, radius);
        var base = ctx.createLinearGradient(button.x, button.y + depth, button.x, button.y + button.h);
        base.addColorStop(0, '#B45A08');
        base.addColorStop(1, '#7C3602');
        ctx.fillStyle = base;
        ctx.fill();

        // 果冻面
        ctx.shadowColor = 'rgba(255,180,60,0.28)';
        ctx.shadowBlur = pressed ? 8 : 20;
        ctx.shadowOffsetY = pressed ? 2 : 8;
        this._roundRect(faceX, faceY, faceW, faceH, radius);
        var face = ctx.createLinearGradient(faceX, faceY, faceX, faceY + faceH);
        face.addColorStop(0, '#FFE27A');
        face.addColorStop(0.45, '#FFC93C');
        face.addColorStop(1, '#FF9F43');
        ctx.fillStyle = face;
        ctx.fill();
        ctx.shadowColor = 'transparent';

        // 高光/果冻质感
        this._roundRect(faceX + 7, faceY + 4, faceW - 14, faceH * 0.34, faceH * 0.18);
        ctx.fillStyle = 'rgba(255,255,255,0.22)';
        ctx.fill();
        this._roundRect(faceX + 0.5, faceY + 0.5, faceW - 1, faceH - 1, radius);
        ctx.strokeStyle = 'rgba(255,255,255,0.28)';
        ctx.lineWidth = 1;
        ctx.stroke();

        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = font(900, clamp(button.h * 0.32, 16, 22));
        ctx.fillStyle = '#2A1804';
        ctx.fillText(label, button.x + button.w / 2, faceY + faceH * 0.52);
        ctx.restore();
      }

      _drawStat(label, value, centerX, y, h, maxWidth) {
        var ctx = this.ctx;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.font = font(600, clamp(h * 0.16, 9, 11));
        ctx.fillStyle = 'rgba(213,225,255,0.48)';
        ctx.fillText(label, centerX, y + h * 0.3);
        var valueSize = clamp(h * 0.26, 14, 20);
        ctx.font = font(800, valueSize);
        if (maxWidth && ctx.measureText(value).width > maxWidth) {
          valueSize = Math.max(9, valueSize * (maxWidth / ctx.measureText(value).width));
          ctx.font = font(800, valueSize);
        }
        ctx.fillStyle = '#F6F8FF';
        ctx.fillText(value, centerX, y + h * 0.66);
      }

      hitRestart(x, y) {
        if (!this.layout || !this.layout.restart) return false;
        var b = this.layout.restart;
        return x >= b.x && y >= b.y && x <= b.x + b.w && y <= b.y + b.h;
      }

      hitMute(x, y) {
        if (!this.layout || !this.layout.header || !this.layout.header.mute) return false;
        var b = this.layout.header.mute;
        return x >= b.x && y >= b.y && x <= b.x + b.w && y <= b.y + b.h;
      }

      hitSettings(x, y) {
        if (!this.layout || !this.layout.header || !this.layout.header.settings) return false;
        var b = this.layout.header.settings;
        return x >= b.x && y >= b.y && x <= b.x + b.w && y <= b.y + b.h;
      }

      _hitRect(b, x, y) {
        return !!b && x >= b.x && y >= b.y && x <= b.x + b.w && y <= b.y + b.h;
      }

      hitSettingsClose(x, y) {
        return !!this.layout && !!this.layout.settingsPanel &&
          this._hitRect(this.layout.settingsPanel.close, x, y);
      }

      hitSettingsDone(x, y) {
        return !!this.layout && !!this.layout.settingsPanel &&
          this._hitRect(this.layout.settingsPanel.done, x, y);
      }

      hitSettingsVibration(x, y) {
        return !!this.layout && !!this.layout.settingsPanel &&
          this._hitRect(this.layout.settingsPanel.vibration, x, y);
      }

      hitSettingsSlider(kind, x, y) {
        if (!this.layout || !this.layout.settingsPanel) return false;
        var track = kind === 'sfx'
          ? this.layout.settingsPanel.sfxTrack
          : this.layout.settingsPanel.musicTrack;
        return !!track && x >= track.x - 8 && x <= track.x + track.w + 8 &&
          y >= track.y - 10 && y <= track.y + track.h + 10;
      }

      settingsValueFromX(kind, x) {
        if (!this.layout || !this.layout.settingsPanel) return 0;
        var track = kind === 'sfx'
          ? this.layout.settingsPanel.sfxTrack
          : this.layout.settingsPanel.musicTrack;
        var inset = 11;
        var left = track.x + inset;
        var width = Math.max(1, track.w - inset * 2);
        return Math.max(0, Math.min(1, (x - left) / width));
      }

      hitStart(x, y) {
        if (!this.layout || !this.layout.homeButton) return false;
        var b = this.layout.homeButton;
        return x >= b.x && y >= b.y && x <= b.x + b.w && y <= b.y + b.h;
      }

      _drawMuteButton(muted, pressed) {
        var ctx = this.ctx;
        var b = this.layout.header.mute;
        if (!b) return;
        var offset = pressed ? 3 : 0;
        var cx = b.x + b.w / 2;
        var cy = b.y + b.h / 2 + offset;
        var unit = Math.min(b.w, b.h) * 0.31;

        ctx.save();
        // 立体底边
        this._roundRect(b.x, b.y + 4, b.w, b.h, b.w * 0.34);
        ctx.fillStyle = 'rgba(113,63,8,0.55)';
        ctx.fill();

        this._roundRect(b.x, b.y + offset, b.w, b.h, b.w * 0.34);
        ctx.fillStyle = 'rgba(255,255,255,0.06)';
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,255,255,0.12)';
        ctx.lineWidth = 1;
        ctx.stroke();

        ctx.translate(cx, cy);
        ctx.fillStyle = muted ? '#FFC93C' : 'rgba(238,244,255,0.92)';
        ctx.strokeStyle = muted ? '#FFC93C' : 'rgba(238,244,255,0.92)';
        ctx.lineWidth = Math.max(1.4, unit * 0.16);
        ctx.lineJoin = 'round';
        ctx.lineCap = 'round';

        // 小喇叭
        ctx.beginPath();
        ctx.moveTo(-unit * 1.15, -unit * 0.36);
        ctx.lineTo(-unit * 0.62, -unit * 0.36);
        ctx.lineTo(-unit * 0.1, -unit * 0.86);
        ctx.lineTo(-unit * 0.1, unit * 0.86);
        ctx.lineTo(-unit * 0.62, unit * 0.36);
        ctx.lineTo(-unit * 1.15, unit * 0.36);
        ctx.closePath();
        ctx.fill();

        if (muted) {
          ctx.beginPath();
          ctx.moveTo(unit * 0.28, -unit * 0.72);
          ctx.lineTo(unit * 1.02, unit * 0.72);
          ctx.stroke();
          ctx.beginPath();
          ctx.moveTo(unit * 1.02, -unit * 0.72);
          ctx.lineTo(unit * 0.28, unit * 0.72);
          ctx.stroke();
        } else {
          ctx.beginPath();
          ctx.arc(0, 0, unit * 0.58, -Math.PI * 0.28, Math.PI * 0.28);
          ctx.stroke();
          ctx.beginPath();
          ctx.arc(0, 0, unit * 0.98, -Math.PI * 0.27, Math.PI * 0.27);
          ctx.stroke();
        }
        ctx.restore();
      }

      _drawSettingsButton(active, pressed) {
        var ctx = this.ctx;
        var b = this.layout.header.settings;
        if (!b) return;
        var offset = pressed ? 3 : 0;
        var cx = b.x + b.w / 2;
        var cy = b.y + b.h / 2 + offset;
        var unit = Math.min(b.w, b.h) * 0.3;

        ctx.save();
        this._roundRect(b.x, b.y + 4, b.w, b.h, b.w * 0.34);
        ctx.fillStyle = 'rgba(113,63,8,0.55)';
        ctx.fill();

        this._roundRect(b.x, b.y + offset, b.w, b.h, b.w * 0.34);
        ctx.fillStyle = active ? 'rgba(255,201,60,0.14)' : 'rgba(255,255,255,0.06)';
        ctx.fill();
        ctx.strokeStyle = active ? 'rgba(255,214,110,0.42)' : 'rgba(255,255,255,0.12)';
        ctx.lineWidth = 1;
        ctx.stroke();

        ctx.translate(cx, cy);
        ctx.strokeStyle = active ? '#FFC93C' : 'rgba(238,244,255,0.92)';
        ctx.lineWidth = Math.max(1.8, unit * 0.2);
        ctx.lineCap = 'round';
        for (var i = 0; i < 8; i++) {
          var angle = (Math.PI * 2 * i) / 8;
          var inner = unit * 0.56;
          var outer = unit * 0.95;
          ctx.beginPath();
          ctx.moveTo(Math.cos(angle) * inner, Math.sin(angle) * inner);
          ctx.lineTo(Math.cos(angle) * outer, Math.sin(angle) * outer);
          ctx.stroke();
        }
        ctx.beginPath();
        ctx.arc(0, 0, unit * 0.48, 0, Math.PI * 2);
        ctx.stroke();
        ctx.restore();
      }

      _drawSettingsPanel(settings, audio, pressedButton) {
        var ctx = this.ctx;
        var panel = this.layout.settingsPanel;
        if (!panel) return;
        var values = settings || {};
        var sfxValue = clamp(Number(values.sfxVolume) || 0, 0, 1);
        var musicValue = clamp(Number(values.musicVolume) || 0, 0, 1);

        ctx.save();
        ctx.fillStyle = 'rgba(3,8,18,0.76)';
        ctx.fillRect(0, 0, this.width, this.height);

        // 面板阴影与卡片
        ctx.save();
        this._roundRect(panel.x, panel.y + 10, panel.w, panel.h, 22);
        ctx.fillStyle = 'rgba(0,0,0,0.38)';
        ctx.shadowColor = 'rgba(0,0,0,0.55)';
        ctx.shadowBlur = 30;
        ctx.shadowOffsetY = 12;
        ctx.fill();
        ctx.restore();

        this._roundRect(panel.x, panel.y, panel.w, panel.h, 22);
        ctx.fillStyle = '#111d33';
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,255,255,0.12)';
        ctx.lineWidth = 1;
        ctx.stroke();

        ctx.textAlign = 'left';
        ctx.textBaseline = 'middle';
        ctx.font = font(900, 20);
        ctx.fillStyle = '#F6F8FF';
        ctx.fillText('设置', panel.x + panel.pad, panel.titleY);
        ctx.font = font(600, 11);
        ctx.fillStyle = 'rgba(213,225,255,0.5)';
        ctx.fillText('声音与反馈', panel.x + panel.pad, panel.titleY + 22);

        // 关闭按钮
        var close = panel.close;
        this._roundRect(close.x, close.y, close.w, close.h, close.w / 2);
        ctx.fillStyle = pressedButton === 'closeSettings'
          ? 'rgba(255,201,60,0.18)'
          : 'rgba(255,255,255,0.07)';
        ctx.fill();
        ctx.strokeStyle = 'rgba(255,255,255,0.12)';
        ctx.stroke();
        ctx.strokeStyle = pressedButton === 'closeSettings' ? '#FFC93C' : 'rgba(238,244,255,0.88)';
        ctx.lineWidth = 2;
        ctx.lineCap = 'round';
        var cx = close.x + close.w / 2;
        var cy = close.y + close.h / 2;
        var cross = close.w * 0.24;
        ctx.beginPath();
        ctx.moveTo(cx - cross, cy - cross);
        ctx.lineTo(cx + cross, cy + cross);
        ctx.moveTo(cx + cross, cy - cross);
        ctx.lineTo(cx - cross, cy + cross);
        ctx.stroke();

        this._drawSettingsSlider(
          panel.sfxTrack,
          sfxValue,
          '音效音量',
          Math.round(sfxValue * 100) + '%',
          panel.sfxLabelY
        );
        this._drawSettingsSlider(
          panel.musicTrack,
          musicValue,
          '背景音乐',
          Math.round(musicValue * 100) + '%',
          panel.musicLabelY
        );

        // 震动开关
        ctx.textAlign = 'left';
        ctx.font = font(700, 14);
        ctx.fillStyle = 'rgba(238,244,255,0.92)';
        ctx.fillText('震动', panel.x + panel.pad, panel.vibrationLabelY);
        ctx.font = font(500, 11);
        ctx.fillStyle = 'rgba(213,225,255,0.46)';
        ctx.fillText('消除时轻震', panel.x + panel.pad, panel.vibrationLabelY + 18);

        var vib = panel.vibration;
        var on = !!values.vibration;
        this._roundRect(vib.x, vib.y, vib.w, vib.h, vib.h / 2);
        ctx.fillStyle = on ? '#FFC93C' : 'rgba(255,255,255,0.12)';
        ctx.fill();
        var knobR = vib.h / 2 - 3;
        var knobX = on ? vib.x + vib.w - vib.h / 2 : vib.x + vib.h / 2;
        ctx.beginPath();
        ctx.arc(knobX, vib.y + vib.h / 2, knobR, 0, Math.PI * 2);
        ctx.fillStyle = on ? '#1b1508' : 'rgba(238,244,255,0.82)';
        ctx.fill();

        if (audio && !audio.supported) {
          ctx.textAlign = 'center';
          ctx.font = font(500, 10);
          ctx.fillStyle = 'rgba(255,180,150,0.7)';
          ctx.fillText('当前环境音频不可用，设置仍会保存', this.width / 2, panel.done.y - 16);
        }

        this._drawJellyButton(panel.done, '完成', pressedButton === 'doneSettings');
        ctx.restore();
      }

      _drawSettingsSlider(track, value, label, valueText, labelY) {
        var ctx = this.ctx;
        var panel = this.layout.settingsPanel;
        var inset = 11;
        var left = track.x + inset;
        var width = Math.max(1, track.w - inset * 2);
        var centerY = track.y + track.h / 2;

        ctx.textAlign = 'left';
        ctx.font = font(700, 14);
        ctx.fillStyle = 'rgba(238,244,255,0.92)';
        ctx.fillText(label, panel.x + panel.pad, labelY);
        ctx.textAlign = 'right';
        ctx.font = font(700, 12);
        ctx.fillStyle = '#FFD66E';
        ctx.fillText(valueText, panel.x + panel.w - panel.pad, labelY);

        this._roundRect(left, centerY - 3, width, 6, 3);
        ctx.fillStyle = 'rgba(255,255,255,0.11)';
        ctx.fill();

        var fillW = width * value;
        if (fillW > 0.5) {
          this._roundRect(left, centerY - 3, fillW, 6, 3);
          ctx.fillStyle = '#FFC93C';
          ctx.fill();
        }

        var knobX = left + fillW;
        ctx.save();
        ctx.shadowColor = 'rgba(0,0,0,0.4)';
        ctx.shadowBlur = 6;
        ctx.shadowOffsetY = 2;
        ctx.beginPath();
        ctx.arc(knobX, centerY, 9, 0, Math.PI * 2);
        ctx.fillStyle = '#FFF8E6';
        ctx.fill();
        ctx.restore();
        ctx.beginPath();
        ctx.arc(knobX, centerY, 9, 0, Math.PI * 2);
        ctx.strokeStyle = 'rgba(255,201,60,0.9)';
        ctx.lineWidth = 2;
        ctx.stroke();
      }

      /* ============================================================
       * 基础绘制工具
       * ============================================================ */

      _roundRect(x, y, w, h, r) {
        this.ctx.beginPath();
        this._roundRectPath(x, y, w, h, r);
      }

      _roundRectPath(x, y, w, h, r) {
        var ctx = this.ctx;
        var radius = Math.max(0, Math.min(r, Math.min(w, h) / 2));
        ctx.moveTo(x + radius, y);
        ctx.lineTo(x + w - radius, y);
        ctx.quadraticCurveTo(x + w, y, x + w, y + radius);
        ctx.lineTo(x + w, y + h - radius);
        ctx.quadraticCurveTo(x + w, y + h, x + w - radius, y + h);
        ctx.lineTo(x + radius, y + h);
        ctx.quadraticCurveTo(x, y + h, x, y + h - radius);
        ctx.lineTo(x, y + radius);
        ctx.quadraticCurveTo(x, y, x + radius, y);
        ctx.closePath();
      }
    }

    Renderer.formatNumber = formatNumber;
    return Renderer;
  }
);

</script>
    <script>
/* ===== input/InputHandler.js ===== */
/**
 * InputHandler.js — 指针/触摸输入归一化
 * ------------------------------------------------------------
 * 平台适配层只需要把事件变成 { id, x, y, pointerType }。
 * 这里负责单指跟踪、移动阈值、取消与回调派发，不关心游戏规则。
 */
(function (root, factory) {
  'use strict';

  var api = factory();

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Input = root.BB.Input || {};
  root.BB.Input.InputHandler = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function () {
    'use strict';

    class InputHandler {
      /**
       * @param {Object} platform 平台适配器
       * @param {{onStart:Function,onMove:Function,onEnd:Function,onCancel:Function}} handlers
       */
      constructor(platform, handlers) {
        if (!platform) throw new Error('InputHandler requires a platform adapter');
        this.platform = platform;
        this.handlers = handlers || {};
        this.active = null;
        this.unsubscribers = [];
        this.moveThreshold = 3;
      }

      attach() {
        if (this.unsubscribers.length) return this;
        var self = this;

        this._addUnsubscribe(
          this.platform.onTouchStart(function (point) {
            self._handleStart(point);
          })
        );
        this._addUnsubscribe(
          this.platform.onTouchMove(function (point) {
            self._handleMove(point);
          })
        );
        this._addUnsubscribe(
          this.platform.onTouchEnd(function (point) {
            self._handleEnd(point);
          })
        );
        if (this.platform.onTouchCancel) {
          this._addUnsubscribe(
            this.platform.onTouchCancel(function (point) {
              self._handleCancel(point);
            })
          );
        }
        return this;
      }

      _addUnsubscribe(value) {
        if (typeof value === 'function') this.unsubscribers.push(value);
      }

      detach() {
        for (var i = 0; i < this.unsubscribers.length; i++) {
          try {
            this.unsubscribers[i]();
          } catch (err) {
            // 小游戏容器可能不支持解绑；忽略即可
          }
        }
        this.unsubscribers = [];
        this.active = null;
      }

      _samePointer(point) {
        if (!this.active) return false;
        var incoming = point && point.id !== undefined && point.id !== null ? point.id : 0;
        return incoming === this.active.id;
      }

      _handleStart(point) {
        if (!point || this.active) return;
        var id = point.id !== undefined && point.id !== null ? point.id : 0;
        this.active = {
          id: id,
          startX: point.x,
          startY: point.y,
          x: point.x,
          y: point.y,
          pointerType: point.pointerType || 'touch',
          startTime: Date.now(),
          moved: false,
        };
        if (this.handlers.onStart) {
          this.handlers.onStart({
            id: id,
            x: point.x,
            y: point.y,
            pointerType: this.active.pointerType,
          });
        }
      }

      _handleMove(point) {
        if (!point || !this._samePointer(point)) return;
        var dx = point.x - this.active.startX;
        var dy = point.y - this.active.startY;
        if (!this.active.moved && Math.sqrt(dx * dx + dy * dy) >= this.moveThreshold) {
          this.active.moved = true;
        }
        this.active.x = point.x;
        this.active.y = point.y;
        if (this.handlers.onMove) {
          this.handlers.onMove({
            id: this.active.id,
            x: point.x,
            y: point.y,
            startX: this.active.startX,
            startY: this.active.startY,
            moved: this.active.moved,
            pointerType: this.active.pointerType,
          });
        }
      }

      _handleEnd(point) {
        if (!this._samePointer(point)) return;
        var active = this.active;
        var endPoint = {
          id: active.id,
          x: point && point.x !== undefined ? point.x : active.x,
          y: point && point.y !== undefined ? point.y : active.y,
          startX: active.startX,
          startY: active.startY,
          moved: active.moved,
          pointerType: active.pointerType,
          duration: Date.now() - active.startTime,
        };
        this.active = null;
        if (this.handlers.onEnd) this.handlers.onEnd(endPoint);
      }

      _handleCancel(point) {
        if (!this.active) return;
        var active = this.active;
        this.active = null;
        if (this.handlers.onCancel) {
          this.handlers.onCancel({
            id: active.id,
            x: active.x,
            y: active.y,
            pointerType: active.pointerType,
          });
        }
      }

      isActive() {
        return !!this.active;
      }
    }

    return InputHandler;
  }
);

</script>
    <script>
/* ===== audio/AudioEngine.js ===== */
/**
 * AudioEngine.js — 程序化音效与背景音乐
 * ------------------------------------------------------------
 * 不加载任何外部音频文件，全部由 Web Audio API 实时合成。
 * 首次用户手势时 unlock()，之后才能创建/恢复 AudioContext。
 * 不支持 Web Audio 的平台（如部分小游戏容器）会安全降级为无声。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Audio = root.BB.Audio || {};
  root.BB.Audio.AudioEngine = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    var AudioContextClass = root.AudioContext || root.webkitAudioContext;
    var STEP_DURATION = 60 / 72 / 4; // 72 BPM，十六分音符
    var STEP_COUNT = 64;

    // D 大调色彩的和弦进行：Dmaj7 / Bm7 / Gmaj7 / A7
    var CHORDS = [
      { bass: 73.42, notes: [146.83, 185.0, 220.0, 277.18] },
      { bass: 61.74, notes: [123.47, 146.83, 185.0, 220.0] },
      { bass: 49.0, notes: [98.0, 123.47, 146.83, 185.0] },
      { bass: 55.0, notes: [110.0, 138.59, 164.81, 196.0] },
    ];

    // D 大调五声音阶。节奏留白较多，避免干扰操作。
    var MELODY = [293.66, 329.63, 369.99, 440.0, 493.88, 587.33, 659.25, 739.99];
    var MELODY_STEPS = [
      -1, -1, 2, -1, 4, -1, -1, 3,
      2, -1, -1, 4, -1, 5, -1, -1,
    ];

    function clamp(value, min, max) {
      return Math.max(min, Math.min(max, value));
    }

    function normalizeVolume(value, fallback) {
      if (value === null || value === undefined || value === '') return fallback;
      var number = Number(value);
      if (!isFinite(number)) return fallback;
      return clamp(number, 0, 1);
    }

    class AudioEngine {
      constructor(options) {
        var opts = options || {};
        this.supported = typeof AudioContextClass === 'function';
        this.muted = !!opts.muted;
        this.sfxVolume = normalizeVolume(opts.sfxVolume, 0.9);
        this.musicVolume = normalizeVolume(opts.musicVolume, 0.65);
        this.ctx = null;
        this.master = null;
        this.sfxBus = null;
        this.musicBus = null;
        this.delay = null;
        this.sfxBuffers = {};
        this.sfxAvailable = true;
        this.musicStarted = false;
        this.musicTimer = null;
        this.musicSteps = 0;
        this.lastMusicError = null;
        this.nextStepTime = 0;
        this.stepIndex = 0;
        this.lastSound = null;
        this.playCount = 0;
        this._visibilityHandler = null;
      }

      /**
       * 必须在真实用户手势（pointerdown/click）中调用。
       * 创建 AudioContext、恢复 suspended 状态并启动背景音乐。
       */
      unlock() {
        if (!this.supported) return false;
        try {
          // iOS Safari：声明 playback 音频会话，避免被硬件静音键静音。
          // 不支持该 API 的浏览器会静默跳过，仍按系统媒体音量播放。
          if (
            typeof navigator !== 'undefined' &&
            navigator.audioSession &&
            typeof navigator.audioSession.type === 'string'
          ) {
            navigator.audioSession.type = 'playback';
          }
        } catch (err) {
          // AudioSession API 在部分 WebView 中只读或不可用
        }
        try {
          if (!this.ctx) this._createGraph();
          if (!this.ctx) return false;
          this._resumeContext();
          this._startMusic();
          return true;
        } catch (err) {
          this.supported = false;
          return false;
        }
      }

      _resumeContext() {
        if (!this.ctx) return;
        try {
          // iOS 的 state 可能是 interrupted，不只要判断 suspended。
          if (this.ctx.state !== 'running') {
            var promise = this.ctx.resume();
            if (promise && promise.catch) {
              promise.catch(function () {});
            }
          }
        } catch (err) {
          // 恢复失败时保留静默降级，下一次手势再重试
        }
      }

      _createGraph() {
        var ctx;
        try {
          ctx = new AudioContextClass({ latencyHint: 'interactive' });
        } catch (err) {
          // 部分老 WebView 不接受 options，退回无参构造。
          ctx = new AudioContextClass();
        }
        var master = ctx.createGain();
        master.gain.value = this.muted ? 0 : 0.75;
        var compressor = null;
        try {
          compressor = ctx.createDynamicsCompressor();
          compressor.threshold.value = -18;
          compressor.knee.value = 22;
          compressor.ratio.value = 4;
          compressor.attack.value = 0.003;
          compressor.release.value = 0.25;
          master.connect(compressor);
          compressor.connect(ctx.destination);
        } catch (err) {
          master.connect(ctx.destination);
        }

        var sfxBus = ctx.createGain();
        sfxBus.gain.value = this.sfxVolume;
        sfxBus.connect(master);

        var musicBus = ctx.createGain();
        musicBus.gain.value = 1;
        var musicLevel = ctx.createGain();
        musicLevel.gain.value = this.musicVolume;
        this.musicLevel = musicLevel;
        musicBus.connect(musicLevel);
        musicLevel.connect(master);

        var delay = null;
        try {
          delay = ctx.createDelay(1.0);
          delay.delayTime.value = 0.29;
          var feedback = ctx.createGain();
          feedback.gain.value = 0.24;
          var wet = ctx.createGain();
          wet.gain.value = 0.28;
          musicBus.connect(delay);
          delay.connect(feedback);
          feedback.connect(delay);
          delay.connect(wet);
          wet.connect(master);
        } catch (err) {
          delay = null;
        }

        this.ctx = ctx;
        this.master = master;
        this.sfxBus = sfxBus;
        this.musicBus = musicBus;
        this.delay = delay;
        this._buildSfxBuffers();

        var self = this;
        try {
          ctx.onstatechange = function () {
            if (ctx.state === 'running') self._startMusic();
          };
        } catch (err) {
          // 部分实现不允许设置 onstatechange
        }

        if (typeof document !== 'undefined') {
          try {
            this._visibilityHandler = function () {
              if (!self.ctx) return;
              if (!document.hidden) {
                self._resumeContext();
                self._startMusic();
                self.nextStepTime = Math.max(
                  self.nextStepTime,
                  self.ctx.currentTime + 0.06
                );
              }
            };
            document.addEventListener('visibilitychange', this._visibilityHandler);
          } catch (err) {
            this._visibilityHandler = null;
          }
        }
      }

      setMuted(muted) {
        this.muted = !!muted;
        if (!this.ctx || !this.master) return;
        var now = this.ctx.currentTime;
        var target = this.muted ? 0 : 0.75;
        try {
          this.master.gain.cancelScheduledValues(now);
          this.master.gain.setTargetAtTime(target, now, 0.035);
        } catch (err) {
          this.master.gain.value = target;
        }
        if (!this.muted) this._startMusic();
      }

      setVolumes(sfxVolume, musicVolume) {
        this.sfxVolume = normalizeVolume(sfxVolume, this.sfxVolume);
        this.musicVolume = normalizeVolume(musicVolume, this.musicVolume);
        if (!this.ctx) return;
        var now = this.ctx.currentTime;
        try {
          if (this.sfxBus) {
            this.sfxBus.gain.cancelScheduledValues(now);
            this.sfxBus.gain.setTargetAtTime(this.sfxVolume, now, 0.03);
          }
          if (this.musicLevel) {
            this.musicLevel.gain.cancelScheduledValues(now);
            this.musicLevel.gain.setTargetAtTime(this.musicVolume, now, 0.06);
          }
        } catch (err) {
          if (this.sfxBus) this.sfxBus.gain.value = this.sfxVolume;
          if (this.musicLevel) this.musicLevel.gain.value = this.musicVolume;
        }
      }

      /**
       * 播放命名音效。短音效全部使用离线生成的 PCM AudioBuffer，
       * 背景音乐仍使用实时振荡器，避免长音频占用内存。
       * @param {'place'|'clear'|'combo'|'gameover'|'button'} name
       * @param {Object} [data]
       */
      play(name, data) {
        if (!this.supported || !this.ctx || this.muted || !this.sfxAvailable) return false;
        try {
          var buffer = this.sfxBuffers[name];
          if (!buffer) return false;
          var info = data || {};
          this.lastSound = name;
          this.playCount += 1;

          var source = this.ctx.createBufferSource();
          source.buffer = buffer;

          // 多消/高连击时轻微升高音高，保留反馈层次。
          if (name === 'clear') {
            var lines = clamp(Number(info.lines) || 1, 1, 4);
            source.playbackRate.value = 1 + (lines - 1) * 0.012;
          } else if (name === 'combo') {
            var combo = clamp(Number(info.combo) || 2, 2, 8);
            source.playbackRate.value = 1 + Math.min(0.06, (combo - 2) * 0.01);
          }

          var gain = this.ctx.createGain();
          gain.gain.value = 1;
          source.connect(gain);
          gain.connect(this.sfxBus);
          source.start(this.ctx.currentTime + 0.012);
          return true;
        } catch (err) {
          // 单个音效失败只关闭音效，不中断游戏与 BGM。
          this.sfxAvailable = false;
          return false;
        }
      }

      /**
       * 一次性生成全部短音效 PCM。使用 AudioBuffer 而不是逐音振荡器，
       * 这样每次触发都只有一个 BufferSource，移动端更稳定。
       */
      _buildSfxBuffers() {
        if (!this.ctx || !this.ctx.sampleRate) return;

        function noteAt(t, start, freq, decay, volume) {
          if (t < start) return 0;
          var u = t - start;
          var attack = Math.min(1, u * 160);
          return Math.sin(Math.PI * 2 * freq * u) * Math.exp(-u * decay) * attack * volume;
        }

        try {
          this.sfxBuffers = {
            place: this._renderPcm(0.13, function (t) {
              var env = Math.exp(-t * 34);
              var sweep = Math.sin(Math.PI * 2 * (520 * t - 1450 * t * t)) * env * 0.52;
              var thump = Math.sin(Math.PI * 2 * 145 * t) * Math.exp(-t * 42) * 0.24;
              var noise = (Math.random() * 2 - 1) * Math.exp(-t * 75) * 0.11;
              return sweep + thump + noise;
            }),
            clear: this._renderPcm(1.15, function (t) {
              var notes = [587.33, 739.99, 880.0, 987.77, 1174.66, 1318.51];
              var total = 0;
              for (var i = 0; i < notes.length; i++) {
                var start = i * 0.055;
                if (t >= start) {
                  var u = t - start;
                  var env = Math.exp(-u * 4.2) * Math.min(1, u * 180);
                  total += Math.sin(Math.PI * 2 * notes[i] * u) * env * 0.16;
                  total += Math.sin(Math.PI * 4 * notes[i] * u) * env * 0.028;
                }
              }
              return total;
            }),
            combo: this._renderPcm(0.9, function (t) {
              var notes = [1046.5, 1318.51, 1568.0, 1975.53];
              var total = 0;
              for (var i = 0; i < notes.length; i++) {
                var start = i * 0.075;
                if (t >= start) {
                  var u = t - start;
                  var env = Math.exp(-u * 5.6) * Math.min(1, u * 220);
                  total += Math.sin(Math.PI * 2 * notes[i] * u) * env * 0.13;
                }
              }
              return total;
            }),
            gameover: this._renderPcm(1.95, function (t) {
              var notes = [440.0, 369.99, 329.63, 293.66];
              var starts = [0, 0.13, 0.27, 0.42];
              var total = 0;
              for (var i = 0; i < notes.length; i++) {
                total += noteAt(t, starts[i], notes[i], 2.1, 0.19);
              }
              total += Math.sin(Math.PI * 2 * 90 * t) * Math.exp(-t * 1.8) * 0.06;
              return total;
            }),
            button: this._renderPcm(0.09, function (t) {
              var freq = 760 + 7600 * t;
              var env = Math.exp(-t * 46);
              var click = Math.sin(Math.PI * 2 * freq * t) * env * 0.42;
              var noise = (Math.random() * 2 - 1) * Math.exp(-t * 95) * 0.1;
              return click + noise;
            }),
          };
          this.sfxAvailable = true;
        } catch (err) {
          // PCM 生成失败时只静默关闭短音效，BGM 仍可继续。
          this.sfxBuffers = {};
          this.sfxAvailable = false;
        }
      }

      _renderPcm(duration, sampler) {
        var ctx = this.ctx;
        var length = Math.max(1, Math.floor(ctx.sampleRate * duration));
        var buffer = ctx.createBuffer(1, length, ctx.sampleRate);
        var data = buffer.getChannelData(0);
        for (var i = 0; i < length; i++) {
          var sample = sampler(i / ctx.sampleRate);
          data[i] = clamp(sample, -1, 1);
        }
        return buffer;
      }

      _tone(options) {
        var ctx = this.ctx;
        if (!ctx || !this.supported) return;
        var time = options.when || ctx.currentTime;
        var duration = Math.max(0.02, options.duration || 0.2);
        var level = Math.max(0.0001, options.gain || 0.05);
        var attack = Math.max(0.002, options.attack || 0.01);
        var oscillator = ctx.createOscillator();
        var gain = ctx.createGain();
        var filter = ctx.createBiquadFilter();

        oscillator.type = options.type || 'sine';
        oscillator.frequency.setValueAtTime(Math.max(20, options.freq || 440), time);
        if (options.endFreq) {
          oscillator.frequency.exponentialRampToValueAtTime(
            Math.max(20, options.endFreq),
            time + duration
          );
        }

        filter.type = options.filterType || 'lowpass';
        filter.frequency.value = options.filter || 3800;
        filter.Q.value = 0.5;

        gain.gain.setValueAtTime(0.0001, time);
        gain.gain.exponentialRampToValueAtTime(level, time + attack);
        gain.gain.exponentialRampToValueAtTime(level * 0.55, time + duration * 0.45);
        gain.gain.exponentialRampToValueAtTime(0.0001, time + duration);

        oscillator.connect(filter);
        filter.connect(gain);
        gain.connect(options.dest || this.sfxBus || this.master);
        oscillator.start(time);
        oscillator.stop(time + duration + 0.02);
      }

      _startMusic() {
        // 静音时也让音乐调度器运行（主增益为 0），取消静音时立即恢复。
        if (this.musicStarted || !this.ctx) return;
        try {
          this.musicStarted = true;
          this.nextStepTime = this.ctx.currentTime + 0.12;
          this.stepIndex = 0;
          var self = this;
          this.musicTimer = setInterval(function () {
            self._scheduleMusic();
          }, 45);
          this._scheduleMusic();
        } catch (err) {
          this.musicStarted = false;
          this.musicTimer = null;
        }
      }

      _scheduleMusic() {
        try {
          var ctx = this.ctx;
          if (!ctx || !this.musicStarted) return;
          if (ctx.state !== 'running') {
            this.nextStepTime = Math.max(this.nextStepTime, ctx.currentTime + 0.06);
            return;
          }
          var horizon = ctx.currentTime + 0.3;
          while (this.nextStepTime < horizon) {
            this.musicSteps += 1;
            this._scheduleStep(this.stepIndex, this.nextStepTime);
            this.nextStepTime += STEP_DURATION;
            this.stepIndex = (this.stepIndex + 1) % STEP_COUNT;
          }
        } catch (err) {
          this.lastMusicError = err;
          // 音乐调度失败不能冒泡到 window.onerror，下一轮 timer 继续尝试。
          if (this.ctx) {
            this.nextStepTime = Math.max(this.nextStepTime, this.ctx.currentTime + 0.12);
          }
        }
      }

      _scheduleStep(step, time) {
        var bar = Math.floor(step / 16) % 4;
        var inBar = step % 16;
        var chord = CHORDS[bar];

        // 和弦铺底：每小节开始
        if (inBar === 0) {
          for (var n = 0; n < chord.notes.length; n++) {
            this._pad(chord.notes[n], time, 3.8, n === 0 ? 0.04 : 0.026);
          }
          this._tone({
            when: time,
            freq: chord.bass,
            type: 'sine',
            duration: 1.6,
            gain: 0.042,
            attack: 0.3,
            filter: 420,
            dest: this.musicBus,
          });
        }

        // 稀疏琶音，柔和的钟琴质感
        if (inBar === 2 || inBar === 7 || inBar === 11 || inBar === 14) {
          var index = MELODY_STEPS[inBar];
          if (index >= 0) {
            this._tone({
              when: time,
              freq: MELODY[index],
              type: 'sine',
              duration: 0.9,
              gain: 0.028,
              attack: 0.015,
              filter: 2600,
              dest: this.musicBus,
            });
          }
        }
      }

      _pad(freq, time, duration, gain) {
        var ctx = this.ctx;
        var osc = ctx.createOscillator();
        var filter = ctx.createBiquadFilter();
        var env = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.value = freq;
        osc.detune.value = (Math.random() - 0.5) * 6;
        filter.type = 'lowpass';
        filter.frequency.value = 750;
        env.gain.setValueAtTime(0.0001, time);
        env.gain.linearRampToValueAtTime(gain, time + 0.65);
        env.gain.setValueAtTime(gain, time + duration * 0.62);
        env.gain.exponentialRampToValueAtTime(0.0001, time + duration);
        osc.connect(filter);
        filter.connect(env);
        env.connect(this.musicBus);
        osc.start(time);
        osc.stop(time + duration + 0.05);
      }
    }

    return AudioEngine;
  }
);

</script>
    <script>
/* ===== platform/browser.js ===== */
/**
 * browser.js — 浏览器平台适配
 * ------------------------------------------------------------
 * 统一接口：createCanvas / getWindowSize / onTouch* / 存储 / rAF / 分享。
 * 使用 Pointer Events 同时支持鼠标、触控笔与手指；旧浏览器退回 Touch/Mouse 事件。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Platforms = root.BB.Platforms || {};
  root.BB.Platforms.browser = api;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    function now() {
      return typeof performance !== 'undefined' && performance.now ? performance.now() : Date.now();
    }

    function readSafeArea() {
      var safe = { top: 0, right: 0, bottom: 0, left: 0 };
      if (typeof document === 'undefined' || !document.body) return safe;
      try {
        var probe = document.createElement('div');
        probe.style.cssText =
          'position:fixed;left:0;top:0;width:0;height:0;visibility:hidden;pointer-events:none;' +
          'padding-top:env(safe-area-inset-top);padding-right:env(safe-area-inset-right);' +
          'padding-bottom:env(safe-area-inset-bottom);padding-left:env(safe-area-inset-left);';
        document.body.appendChild(probe);
        var computed = window.getComputedStyle(probe);
        safe.top = parseFloat(computed.paddingTop) || 0;
        safe.right = parseFloat(computed.paddingRight) || 0;
        safe.bottom = parseFloat(computed.paddingBottom) || 0;
        safe.left = parseFloat(computed.paddingLeft) || 0;
        document.body.removeChild(probe);
      } catch (err) {
        // 某些沙箱环境禁止读取 env()，退化为 0 即可
      }
      return safe;
    }

    var adapter = {
      name: 'browser',
      canvas: null,
      _handlers: {
        start: [],
        move: [],
        end: [],
        cancel: [],
      },
      _bound: false,
      _pointerId: null,
      _resizeTimer: null,
      _resizeCallbacks: [],
      _resizeObserver: null,
      _memoryStorage: {},

      createCanvas: function () {
        var canvas = document.getElementById('game');
        if (!canvas) {
          canvas = document.createElement('canvas');
          canvas.id = 'game';
          document.body.appendChild(canvas);
        }
        canvas.setAttribute('aria-label', '方块大爆炸 Grid Pop 方块消除游戏');
        canvas.setAttribute('role', 'application');
        // 尺寸完全交给 CSS：侧栏 iframe 从 0×0 变为可见时，画布能自动铺满。
        canvas.style.display = 'block';
        canvas.style.width = '100%';
        canvas.style.height = '100%';
        canvas.style.touchAction = 'none';
        canvas.style.background = '#07111f';
        this.canvas = canvas;
        this._bindEvents();
        return canvas;
      },

      getWindowSize: function () {
        // 优先使用 Canvas 的实际 CSS 尺寸，这在 iframe / 侧栏预览中比 window.innerWidth 更可靠。
        var rectWidth = 0;
        var rectHeight = 0;
        if (this.canvas && this.canvas.getBoundingClientRect) {
          var rect = this.canvas.getBoundingClientRect();
          rectWidth = rect.width;
          rectHeight = rect.height;
        }
        var doc = typeof document !== 'undefined' ? document.documentElement : null;
        var viewport = typeof window !== 'undefined' && window.visualViewport ? window.visualViewport : null;
        var width =
          rectWidth ||
          (doc && doc.clientWidth) ||
          (viewport && viewport.width) ||
          (typeof window !== 'undefined' && window.innerWidth) ||
          1;
        var height =
          rectHeight ||
          (doc && doc.clientHeight) ||
          (viewport && viewport.height) ||
          (typeof window !== 'undefined' && window.innerHeight) ||
          1;
        var dpr = Math.min(
          (typeof window !== 'undefined' && window.devicePixelRatio) || 1,
          2.5
        );
        var safe = readSafeArea();
        return {
          width: Math.max(1, Math.round(width)),
          height: Math.max(1, Math.round(height)),
          dpr: dpr,
          safeArea: safe,
          safeTop: safe.top,
          safeBottom: safe.bottom,
        };
      },

      _bindEvents: function () {
        if (this._bound || !this.canvas) return;
        this._bound = true;
        var self = this;
        var canvas = this.canvas;

        if (typeof window.PointerEvent === 'function') {
          canvas.addEventListener(
            'pointerdown',
            function (event) {
              if (event.pointerType === 'mouse' && event.button !== 0) return;
              if (self._pointerId !== null) return;
              self._pointerId = event.pointerId;
              if (canvas.setPointerCapture) {
                try {
                  canvas.setPointerCapture(event.pointerId);
                } catch (err) {
                  // 某些浏览器在 pointerdown 外调用会抛错，可忽略
                }
              }
              event.preventDefault();
              self._emit('start', self._pointFromEvent(event, event.pointerType || 'mouse'));
            },
            { passive: false }
          );

          window.addEventListener(
            'pointermove',
            function (event) {
              if (self._pointerId === null || event.pointerId !== self._pointerId) return;
              event.preventDefault();
              self._emit('move', self._pointFromEvent(event, event.pointerType || 'mouse'));
            },
            { passive: false }
          );

          window.addEventListener(
            'pointerup',
            function (event) {
              if (self._pointerId === null || event.pointerId !== self._pointerId) return;
              event.preventDefault();
              var point = self._pointFromEvent(event, event.pointerType || 'mouse');
              self._pointerId = null;
              self._emit('end', point);
            },
            { passive: false }
          );

          window.addEventListener('pointercancel', function (event) {
            if (self._pointerId === null || event.pointerId !== self._pointerId) return;
            var point = self._pointFromEvent(event, event.pointerType || 'mouse');
            self._pointerId = null;
            self._emit('cancel', point);
          });

          window.addEventListener('blur', function () {
            if (self._pointerId === null) return;
            var point = { id: self._pointerId, x: 0, y: 0, pointerType: 'mouse' };
            self._pointerId = null;
            self._emit('cancel', point);
          });

          return;
        }

        // 旧浏览器：Touch Events
        var touchActiveId = null;
        canvas.addEventListener(
          'touchstart',
          function (event) {
            if (touchActiveId !== null) return;
            var touch = event.changedTouches[0];
            if (!touch) return;
            touchActiveId = touch.identifier;
            event.preventDefault();
            self._emit('start', self._pointFromTouch(touch, 'touch'));
          },
          { passive: false }
        );

        canvas.addEventListener(
          'touchmove',
          function (event) {
            if (touchActiveId === null) return;
            var touch = self._findTouch(event.touches, touchActiveId);
            if (!touch) return;
            event.preventDefault();
            self._emit('move', self._pointFromTouch(touch, 'touch'));
          },
          { passive: false }
        );

        canvas.addEventListener(
          'touchend',
          function (event) {
            if (touchActiveId === null) return;
            var touch = self._findTouch(event.changedTouches, touchActiveId);
            if (!touch) return;
            event.preventDefault();
            touchActiveId = null;
            self._emit('end', self._pointFromTouch(touch, 'touch'));
          },
          { passive: false }
        );

        canvas.addEventListener('touchcancel', function (event) {
          if (touchActiveId === null) return;
          var touch = self._findTouch(event.changedTouches, touchActiveId);
          touchActiveId = null;
          self._emit('cancel', self._pointFromTouch(touch || { clientX: 0, clientY: 0 }, 'touch'));
        });

        // 鼠标
        var mouseDown = false;
        canvas.addEventListener('mousedown', function (event) {
          if (event.button !== 0) return;
          mouseDown = true;
          event.preventDefault();
          self._emit('start', self._pointFromEvent(event, 'mouse'));
        });
        window.addEventListener('mousemove', function (event) {
          if (!mouseDown) return;
          self._emit('move', self._pointFromEvent(event, 'mouse'));
        });
        window.addEventListener('mouseup', function (event) {
          if (!mouseDown) return;
          mouseDown = false;
          self._emit('end', self._pointFromEvent(event, 'mouse'));
        });
      },

      _findTouch: function (list, id) {
        if (!list) return null;
        for (var i = 0; i < list.length; i++) {
          if (list[i].identifier === id) return list[i];
        }
        return null;
      },

      _pointFromTouch: function (touch, type) {
        var rect = this.canvas ? this.canvas.getBoundingClientRect() : { left: 0, top: 0 };
        return {
          id: touch.identifier,
          x: touch.clientX - rect.left,
          y: touch.clientY - rect.top,
          pointerType: type,
        };
      },

      _pointFromEvent: function (event, type) {
        var rect = this.canvas ? this.canvas.getBoundingClientRect() : { left: 0, top: 0 };
        return {
          id: event.pointerId !== undefined ? event.pointerId : 'mouse',
          x: event.clientX - rect.left,
          y: event.clientY - rect.top,
          pointerType: type,
        };
      },

      _emit: function (name, point) {
        var list = this._handlers[name];
        for (var i = 0; i < list.length; i++) {
          try {
            list[i](point);
          } catch (err) {
            console.error('[browser] input handler error', err);
          }
        }
      },

      _subscribe: function (name, handler) {
        if (typeof handler !== 'function') return function () {};
        var self = this;
        this._handlers[name].push(handler);
        return function () {
          var index = self._handlers[name].indexOf(handler);
          if (index >= 0) self._handlers[name].splice(index, 1);
        };
      },

      onTouchStart: function (handler) {
        return this._subscribe('start', handler);
      },
      onTouchMove: function (handler) {
        return this._subscribe('move', handler);
      },
      onTouchEnd: function (handler) {
        return this._subscribe('end', handler);
      },
      onTouchCancel: function (handler) {
        return this._subscribe('cancel', handler);
      },

      setStorage: function (key, value) {
        // 先写入内存兜底：侧栏 iframe / 隐私模式 / sandbox 下 localStorage 可能被禁用。
        this._memoryStorage[key] = value;
        try {
          window.localStorage.setItem(key, JSON.stringify(value));
          return true;
        } catch (err) {
          return false;
        }
      },

      getStorage: function (key, fallback) {
        try {
          var raw = window.localStorage.getItem(key);
          if (raw !== null && raw !== undefined && raw !== '') {
            var parsed = JSON.parse(raw);
            return parsed === null || parsed === undefined ? fallback : parsed;
          }
        } catch (err) {
          // 沙箱 iframe（无 allow-same-origin）会抛 SecurityError，继续使用内存值。
        }
        if (Object.prototype.hasOwnProperty.call(this._memoryStorage, key)) {
          return this._memoryStorage[key];
        }
        return fallback;
      },

      requestAnimationFrame: function (callback) {
        if (typeof window.requestAnimationFrame === 'function') {
          return window.requestAnimationFrame(callback);
        }
        return window.setTimeout(function () {
          callback(now());
        }, 16);
      },

      cancelAnimationFrame: function (id) {
        if (typeof window.cancelAnimationFrame === 'function') {
          window.cancelAnimationFrame(id);
        } else {
          window.clearTimeout(id);
        }
      },

      now: now,

      onWindowResize: function (callback) {
        if (typeof callback !== 'function') return function () {};
        var self = this;
        var handler = function () {
          if (self._resizeTimer) window.clearTimeout(self._resizeTimer);
          // 比窗口 resize 事件更短，侧栏 iframe 从隐藏变可见时尽快重排。
          self._resizeTimer = window.setTimeout(function () {
            self._resizeTimer = null;
            callback();
          }, 40);
        };

        window.addEventListener('resize', handler);
        window.addEventListener('orientationchange', handler);
        window.addEventListener('pageshow', handler);
        if (window.visualViewport) window.visualViewport.addEventListener('resize', handler);

        var observer = null;
        if (typeof ResizeObserver === 'function') {
          observer = new ResizeObserver(handler);
          // 侧栏 iframe 显示/隐藏通常不触发 window.resize，必须观察 DOM 实际盒子。
          if (this.canvas) observer.observe(this.canvas);
          if (document.documentElement) observer.observe(document.documentElement);
          if (document.body) observer.observe(document.body);
          this._resizeObserver = observer;
        }

        var visibilityHandler = function () {
          if (!document.hidden) handler();
        };
        document.addEventListener('visibilitychange', visibilityHandler);

        // 兜底：初始化时尺寸可能刚刚从 0 变为有效值。
        window.setTimeout(handler, 0);

        return function () {
          window.removeEventListener('resize', handler);
          window.removeEventListener('orientationchange', handler);
          window.removeEventListener('pageshow', handler);
          if (window.visualViewport) window.visualViewport.removeEventListener('resize', handler);
          document.removeEventListener('visibilitychange', visibilityHandler);
          if (observer) observer.disconnect();
          if (self._resizeObserver === observer) self._resizeObserver = null;
        };
      },

      share: function (payload) {
        var data = payload || {};
        if (navigator.share) {
          return navigator
            .share({
              title: data.title || '方块大爆炸 Grid Pop',
              text: data.text || '来挑战我的最高分！',
              url: data.url || window.location.href,
            })
            .then(function () {
              return true;
            })
            .catch(function () {
              return false;
            });
        }
        return Promise.resolve(false);
      },

      openLeaderboard: function () {
        // 浏览器版预留：可接入自己的排行榜服务
        return false;
      },

      vibrate: function (pattern) {
        try {
          if (navigator.vibrate) {
            navigator.vibrate(pattern || 12);
            return true;
          }
        } catch (err) {
          // 忽略不支持振动的环境
        }
        return false;
      },
    };

    return adapter;
  }
);

</script>
    <script>
/* ===== main.js ===== */
/**
 * main.js — 游戏入口 / 平台启动器
 * ------------------------------------------------------------
 * 读取已注册的平台适配器，组装 Core + Renderer + InputHandler。
 * 浏览器直接加载 browser.js；微信 / B 站入口只替换平台脚本与入口文件。
 */
(function (root, factory) {
  'use strict';

  var api = factory(root);

  if (typeof module === 'object' && module.exports) {
    module.exports = api;
  }

  root.BB = root.BB || {};
  root.BB.Main = api;

  var entry = {
    boot: api.boot,
    autoBoot: api.autoBoot,
    getGame: api.getGame,
  };

  // 浏览器 / 小游戏环境自动启动；Node 单测中不会误启动
  var hasPlatform = !!(
    root.BB.Platforms &&
    (root.BB.Platforms.browser || root.BB.Platforms.wechat || root.BB.Platforms.bilibili)
  );
  var inRuntime =
    typeof document !== 'undefined' ||
    typeof wx !== 'undefined' ||
    typeof bl !== 'undefined' ||
    typeof bili !== 'undefined' ||
    !!(
      typeof GameGlobal !== 'undefined' &&
      (GameGlobal.wx || GameGlobal.bl || GameGlobal.bili)
    );
  if (hasPlatform && inRuntime) {
    api.autoBoot();
  }

  return entry;
})(
  typeof GameGlobal !== 'undefined'
    ? GameGlobal
    : typeof globalThis !== 'undefined'
      ? globalThis
      : this,
  function (root) {
    'use strict';

    var hasCommonJS = typeof module === 'object' && module.exports && typeof require === 'function';
    var CONSTANTS = hasCommonJS ? require('./core/constants.js') : root.BB.CONSTANTS;
    var GameState = hasCommonJS ? require('./core/GameState.js') : root.BB.Core.GameState;
    var PieceModule = hasCommonJS ? require('./core/Piece.js') : root.BB.Core.PieceModule;
    var Renderer = hasCommonJS ? require('./render/Renderer.js') : root.BB.Render.Renderer;
    var InputHandler = hasCommonJS ? require('./input/InputHandler.js') : root.BB.Input.InputHandler;
    var AudioEngine = hasCommonJS ? require('./audio/AudioEngine.js') : root.BB.Audio.AudioEngine;

    var STORAGE_KEYS = CONSTANTS.STORAGE_KEYS;
    var DEFAULT_SETTINGS = CONSTANTS.DEFAULT_SETTINGS || {
      sfxVolume: 0.9,
      musicVolume: 0.65,
      vibration: true,
    };

    var instance = null;
    var booting = false;

    function clamp(value, min, max) {
      return Math.max(min, Math.min(max, value));
    }

    function detectPlatform(preferred) {
      var platforms = root.BB.Platforms || {};
      if (preferred && platforms[preferred]) return platforms[preferred];

      var globalObject = root;
      if (platforms.wechat && (typeof wx !== 'undefined' || globalObject.wx)) {
        return platforms.wechat;
      }
      if (
        platforms.bilibili &&
        (typeof bl !== 'undefined' || typeof bili !== 'undefined' || globalObject.bl || globalObject.bili)
      ) {
        return platforms.bilibili;
      }
      if (platforms.browser) return platforms.browser;

      var keys = Object.keys(platforms);
      if (keys.length === 1) return platforms[keys[0]];
      return null;
    }

    function safeNumber(value, fallback) {
      var number = Number(value);
      return isFinite(number) ? number : fallback;
    }

    function isStoredTrue(value) {
      return value === true || value === 'true' || value === 1;
    }

    function safeUnlockAudio(audio) {
      try {
        if (audio && typeof audio.unlock === 'function') audio.unlock();
      } catch (err) {
        // 音频不可用不能阻断开局
      }
    }

    function safePlaySound(audio, name, data) {
      try {
        if (audio && typeof audio.play === 'function') return audio.play(name, data);
      } catch (err) {
        // 单个音效失败时静默跳过
      }
      return false;
    }

    function safeSetMuted(audio, muted) {
      try {
        if (audio && typeof audio.setMuted === 'function') audio.setMuted(muted);
      } catch (err) {
        // 静音只影响声音，不影响游戏状态
      }
    }

    function createSilentAudio(muted) {
      return {
        supported: false,
        muted: !!muted,
        sfxVolume: DEFAULT_SETTINGS.sfxVolume,
        musicVolume: DEFAULT_SETTINGS.musicVolume,
        unlock: function () { return false; },
        play: function () { return false; },
        setMuted: function (value) { this.muted = !!value; },
        setVolumes: function (sfx, music) {
          this.sfxVolume = sfx;
          this.musicVolume = music;
        },
      };
    }

    function normalizeSettingVolume(value, fallback) {
      if (value === null || value === undefined || value === '') return fallback;
      var number = Number(value);
      if (!isFinite(number)) return fallback;
      if (number > 1) number /= 100;
      return clamp(number, 0, 1);
    }

    function loadSettings(platform) {
      var raw = platform.getStorage(STORAGE_KEYS.SETTINGS, null);
      if (typeof raw === 'string') {
        try {
          raw = JSON.parse(raw);
        } catch (err) {
          raw = null;
        }
      }
      if (!raw || typeof raw !== 'object') raw = {};
      return {
        sfxVolume: normalizeSettingVolume(raw.sfxVolume, DEFAULT_SETTINGS.sfxVolume),
        musicVolume: normalizeSettingVolume(raw.musicVolume, DEFAULT_SETTINGS.musicVolume),
        vibration:
          raw.vibration === undefined ? DEFAULT_SETTINGS.vibration : isStoredTrue(raw.vibration),
      };
    }

    function saveSettings(game) {
      try {
        // 统一存 JSON 字符串：浏览器会再 JSON 编码一次，微信/ B 站则直接存字符串。
        game.platform.setStorage(STORAGE_KEYS.SETTINGS, JSON.stringify({
          sfxVolume: game.settings.sfxVolume,
          musicVolume: game.settings.musicVolume,
          vibration: game.settings.vibration,
        }));
      } catch (err) {
        // 存储失败不影响实时设置
      }
    }

    function safeSetVolumes(audio, sfxVolume, musicVolume) {
      try {
        if (audio && typeof audio.setVolumes === 'function') {
          audio.setVolumes(sfxVolume, musicVolume);
        }
      } catch (err) {
        // 音量调节失败时静默降级
      }
    }

    function reportBootError(err) {
      console.error('[GridPop] boot failed', err);
      if (typeof document !== 'undefined') {
        var status = document.getElementById('boot-status');
        if (status) status.setAttribute('data-hidden', 'true');
        var box = document.getElementById('boot-error');
        if (box) {
          box.style.display = 'block';
          box.textContent = '启动出错：' + (err && err.message ? err.message : String(err));
        }
      }
    }

    function setBootStatus(message) {
      if (typeof document === 'undefined') return;
      var el = document.getElementById('boot-status');
      if (!el) return;
      el.removeAttribute('data-hidden');
      var text = el.querySelector('[data-boot-message]');
      if (text && message) text.textContent = message;
    }

    function hideBootStatus() {
      if (typeof document === 'undefined') return;
      var el = document.getElementById('boot-status');
      if (el) {
        el.setAttribute('data-hidden', 'true');
        el.setAttribute('aria-hidden', 'true');
      }
    }

    function isUsableViewport(size) {
      return !!size && size.width >= 32 && size.height >= 32;
    }

    /**
     * 侧栏预览 iframe 可能在 0×0 尺寸下先加载，随后才展开。
     * 尺寸无效时不要用 1×1 建布局，等 ResizeObserver / resize 事件恢复。
     */
    function applyViewport(game) {
      var size = game.platform.getWindowSize();
      if (!isUsableViewport(size)) {
        if (!game.layoutReady) setBootStatus('正在适配预览区域…');
        return false;
      }
      game.renderer.resize(
        size.width,
        size.height,
        size.dpr,
        size.safeArea || { top: size.safeTop || 0, bottom: size.safeBottom || 0 }
      );
      game.layoutReady = true;
      game.drag = null;
      return true;
    }

    function scheduleViewportRetry(game) {
      if (game.viewportRetryTimer || game.layoutReady) return;
      var attempts = 0;
      function tick() {
        game.viewportRetryTimer = null;
        if (!game.running || game.layoutReady) return;
        if (applyViewport(game)) return;
        attempts += 1;
        if (attempts < 100) {
          game.viewportRetryTimer = setTimeout(tick, 120);
        } else {
          setBootStatus('预览区域尺寸为 0，请拉动侧栏或刷新页面。');
        }
      }
      game.viewportRetryTimer = setTimeout(tick, 50);
    }

    function autoBoot() {
      if (instance || booting) return instance;
      if (typeof document !== 'undefined' && document.readyState === 'loading') {
        document.addEventListener(
          'DOMContentLoaded',
          function () {
            try {
              boot();
            } catch (err) {
              reportBootError(err);
            }
          },
          { once: true }
        );
        return null;
      }
      try {
        return boot();
      } catch (err) {
        reportBootError(err);
        return null;
      }
    }

    /**
     * 启动游戏。
     * @param {Object} [options]
     * @param {string} [options.platform] 强制指定平台（browser / wechat / bilibili）
     * @param {HTMLCanvasElement} [options.canvas] 浏览器可传入现成 canvas
     */
    function boot(options) {
      if (instance) return instance;
      if (booting) return null;
      booting = true;

      try {
        var opts = options || {};
        var platform = detectPlatform(opts.platform);
        if (!platform) {
          throw new Error('No platform adapter registered. Load a platform/*.js file first.');
        }

        var canvas = opts.canvas || platform.createCanvas();
        if (!canvas) throw new Error('Platform returned an empty canvas');
        var ctx = canvas.getContext('2d');
        if (!ctx) throw new Error('Canvas 2D context is unavailable');

        var renderer = new Renderer(canvas, ctx);

        var storedBest = safeNumber(platform.getStorage(STORAGE_KEYS.BEST_SCORE, 0), 0);
        var state = new GameState({ bestScore: storedBest });
        var savedBest = Math.max(0, storedBest);
        var storedMute = platform.getStorage(STORAGE_KEYS.SOUND, false);
        var settings = loadSettings(platform);
        var audio;
        try {
          audio = new AudioEngine({
            muted: isStoredTrue(storedMute),
            sfxVolume: settings.sfxVolume,
            musicVolume: settings.musicVolume,
          });
        } catch (err) {
          console.warn('[GridPop] audio disabled:', err && err.message);
          audio = createSilentAudio(isStoredTrue(storedMute));
        }
        var storedTutorial = platform.getStorage(STORAGE_KEYS.TUTORIAL_DONE, false);

        var game = {
          platform: platform,
          canvas: canvas,
          ctx: ctx,
          renderer: renderer,
          state: state,
          input: null,
          drag: null,
          running: true,
          rafId: null,
          lastFrame: 0,
          savedBest: savedBest,
          audio: audio,
          settings: settings,
          settingsOpen: false,
          settingsDrag: null,
          gameoverSoundTimer: null,
          screen: 'home',
          tutorial: null,
          shouldTutorial: !isStoredTrue(storedTutorial),
          pressedButton: null,
          layoutReady: false,
          firstFrameDrawn: false,
          viewportRetryTimer: null,
        };
        instance = game;

        var input = new InputHandler(platform, {
          onStart: function (point) {
            handlePointerStart(game, point);
          },
          onMove: function (point) {
            handlePointerMove(game, point);
          },
          onEnd: function (point) {
            handlePointerEnd(game, point);
          },
          onCancel: function () {
            cancelDrag(game);
          },
        });
        game.input = input;
        input.attach();

        if (platform.onWindowResize) {
          platform.onWindowResize(function () {
            if (applyViewport(game) && game.viewportRetryTimer) {
              clearTimeout(game.viewportRetryTimer);
              game.viewportRetryTimer = null;
            }
          });
        }

        // 首次布局：若预览容器还没尺寸，不建立错误布局，等 ResizeObserver 唤醒。
        if (!applyViewport(game)) scheduleViewportRetry(game);

        // 开发/测试用调试句柄，不参与游戏逻辑
        root.__GRID_POP__ = {
          state: state,
          renderer: renderer,
          platform: platform,
          game: game,
          audio: audio,
          restart: function () {
            restartGame(game);
          },
          start: function () {
            if (game.screen === 'home') startLevel(game);
            else restartGame(game);
          },
          placeAt: function (index, row, col) {
            return placeAndNotify(game, index, row, col);
          },
          getLayout: function () {
            return renderer.layout;
          },
        };

        game.lastFrame = platform.now();
        game.rafId = platform.requestAnimationFrame(function frame(timestamp) {
          if (!game.running) return;
          var current =
            typeof timestamp === 'number' && timestamp > 0 ? timestamp : platform.now();
          var dt = Math.min(0.05, Math.max(0, (current - game.lastFrame) / 1000));
          game.lastFrame = current;
          renderer.update(dt);
          renderer.render(
            state,
            game.drag,
            {
              supported: audio.supported,
              muted: audio.muted,
            },
            {
              screen: game.screen,
              tutorial: game.tutorial,
              pressedButton: game.pressedButton,
              settingsOpen: game.settingsOpen,
              settings: game.settings,
              settingsDrag: game.settingsDrag,
            }
          );
          if (!game.firstFrameDrawn && renderer.layout) {
            game.firstFrameDrawn = true;
            hideBootStatus();
            root.__GRID_POP_READY__ = true;
            if (typeof document !== 'undefined' && document.documentElement) {
              document.documentElement.setAttribute('data-grid-pop-ready', '1');
            }
            // 方便侧栏 iframe / 宿主持久预览探测初始化完成（不传任何敏感数据）。
            try {
              if (
                typeof window !== 'undefined' &&
                window.parent &&
                window.parent !== window
              ) {
                window.parent.postMessage(
                  {
                    type: 'grid-pop:ready',
                    width: renderer.width,
                    height: renderer.height,
                  },
                  '*'
                );
              }
            } catch (err) {
              // 跨域 iframe 被限制时忽略。
            }
          }
          game.rafId = platform.requestAnimationFrame(frame);
        });

        return game;
      } catch (err) {
        instance = null;
        throw err;
      } finally {
        booting = false;
      }
    }

    function _updatePreview(game, point) {
      var drag = game.drag;
      if (!drag) return;
      var board = game.renderer.layout.board;
      var cell = board.cell;
      var step = cell + board.gap;
      var piece = drag.piece;
      var pieceW = piece.width * cell + (piece.width - 1) * board.gap;
      var pieceH = piece.height * cell + (piece.height - 1) * board.gap;

      var rawX = point.x - drag.grabFx * pieceW;
      var rawY = point.y - drag.grabFy * pieceH - drag.lift;

      var col = Math.round((rawX - board.gridX) / step);
      var row = Math.round((rawY - board.gridY) / step);

      var overlapsBoard =
        rawX + pieceW > board.x - cell &&
        rawX < board.x + board.size + cell &&
        rawY + pieceH > board.y - cell &&
        rawY < board.y + board.size + cell;
      var nearGrid =
        row >= -1 && col >= -1 && row <= CONSTANTS.BOARD_SIZE && col <= CONSTANTS.BOARD_SIZE;

      if (!overlapsBoard && !nearGrid) {
        drag.preview = null;
        drag.visualX = rawX;
        drag.visualY = rawY;
        return;
      }

      var inBounds =
        row >= 0 &&
        col >= 0 &&
        row + piece.height <= CONSTANTS.BOARD_SIZE &&
        col + piece.width <= CONSTANTS.BOARD_SIZE;
      var canPlace = inBounds && game.state.board.canPlace(piece, row, col);
      var prediction = canPlace
        ? game.state.board.preview(piece, row, col)
        : { canPlace: false, fullRows: [], fullCols: [], clearedLines: 0 };

      drag.preview = {
        row: row,
        col: col,
        canPlace: canPlace,
        fullRows: prediction.fullRows,
        fullCols: prediction.fullCols,
        clearedLines: prediction.clearedLines,
      };
      drag.stateBoard = game.state.board.cells;

      if (canPlace) {
        drag.visualX = board.gridX + col * step;
        drag.visualY = board.gridY + row * step;
      } else {
        drag.visualX = rawX;
        drag.visualY = rawY;
      }
    }

    function applyVolumeSetting(game, kind, x, save) {
      var value = game.renderer.settingsValueFromX(kind, x);
      value = Math.round(value * 100) / 100;
      if (kind === 'sfx') game.settings.sfxVolume = value;
      else game.settings.musicVolume = value;
      safeSetVolumes(game.audio, game.settings.sfxVolume, game.settings.musicVolume);
      if (value > 0 && game.audio.muted) {
        safeSetMuted(game.audio, false);
        game.platform.setStorage(STORAGE_KEYS.SOUND, false);
      }
      if (save) saveSettings(game);
    }

    function openSettings(game) {
      game.settingsOpen = true;
      game.settingsDrag = null;
      game.pressedButton = null;
      safePlaySound(game.audio, 'button');
    }

    function closeSettings(game) {
      game.settingsOpen = false;
      game.settingsDrag = null;
      game.pressedButton = null;
      safePlaySound(game.audio, 'button');
    }

    function handleSettingsPointerStart(game, point) {
      var r = game.renderer;
      if (r.hitSettingsClose(point.x, point.y)) {
        closeSettings(game);
        return;
      }
      if (r.hitSettingsDone(point.x, point.y)) {
        closeSettings(game);
        return;
      }
      if (r.hitSettingsVibration(point.x, point.y)) {
        game.settings.vibration = !game.settings.vibration;
        saveSettings(game);
        if (game.settings.vibration && game.platform.vibrate) game.platform.vibrate(12);
        safePlaySound(game.audio, 'button');
        return;
      }
      if (r.hitSettingsSlider('sfx', point.x, point.y)) {
        game.settingsDrag = 'sfx';
        applyVolumeSetting(game, 'sfx', point.x, false);
        return;
      }
      if (r.hitSettingsSlider('music', point.x, point.y)) {
        game.settingsDrag = 'music';
        applyVolumeSetting(game, 'music', point.x, false);
      }
    }

    function handleSettingsPointerMove(game, point) {
      if (!game.settingsDrag) return;
      applyVolumeSetting(game, game.settingsDrag, point.x, false);
    }

    function handleSettingsPointerEnd(game, point) {
      if (game.settingsDrag) {
        applyVolumeSetting(game, game.settingsDrag, point.x, true);
        game.settingsDrag = null;
        safePlaySound(game.audio, 'button');
        return;
      }
      game.pressedButton = null;
    }

    function handlePointerStart(game, point) {
      if (!game.renderer.layout) return;

      // AudioContext 必须在真实用户手势中创建/恢复。
      safeUnlockAudio(game.audio);

      if (game.settingsOpen) {
        handleSettingsPointerStart(game, point);
        return;
      }

      if (game.renderer.hitSettings(point.x, point.y)) {
        openSettings(game);
        return;
      }

      if (game.audio.supported && game.renderer.hitMute(point.x, point.y)) {
        game.pressedButton = 'mute';
        return;
      }

      if (game.screen === 'home') {
        // 主页任意位置轻触都能开始，按钮仍是主要视觉入口。
        game.pressedButton = 'start';
        return;
      }

      if (game.state.phase === 'gameover') {
        if (game.renderer.hitRestart(point.x, point.y)) {
          game.pressedButton = 'restart';
        }
        return;
      }
      if (game.drag) return;

      var index = game.renderer.pickTrayPiece(point.x, point.y, game.state);
      if (index < 0) return;

      // 新手引导只允许拖动当前高亮的方块。
      if (
        game.tutorial &&
        game.tutorial.active &&
        index !== game.tutorial.pieceIndex
      ) {
        return;
      }

      var piece = game.state.tray[index];
      if (!piece) return;
      var bounds = game.renderer.getTrayPieceBounds(index, piece);
      if (!bounds) return;

      var inPiece =
        point.x >= bounds.x &&
        point.x <= bounds.x + bounds.w &&
        point.y >= bounds.y &&
        point.y <= bounds.y + bounds.h;
      var grabFx = inPiece ? (point.x - bounds.x) / bounds.w : 0.5;
      var grabFy = inPiece ? (point.y - bounds.y) / bounds.h : 0.5;
      var isTouch = point.pointerType !== 'mouse';
      var board = game.renderer.layout.board;

      game.drag = {
        index: index,
        piece: piece,
        pointerId: point.id,
        x: point.x,
        y: point.y,
        startX: point.x,
        startY: point.y,
        pointerType: point.pointerType || 'touch',
        grabFx: clamp(grabFx, 0, 1),
        grabFy: clamp(grabFy, 0, 1),
        lift: isTouch ? Math.max(18, board.cell * 1.25) : 0,
        cell: board.cell,
        preview: null,
        visualX: point.x,
        visualY: point.y,
        stateBoard: game.state.board.cells,
      };
      _updatePreview(game, point);
    }

    function handlePointerMove(game, point) {
      if (game.settingsOpen) {
        handleSettingsPointerMove(game, point);
        return;
      }
      if (!game.drag) return;
      game.drag.x = point.x;
      game.drag.y = point.y;
      _updatePreview(game, point);
    }

    function handlePointerEnd(game, point) {
      // 在 pointerup 再补一次音频恢复：部分 iOS WebView 的首次手势
      // 在 pointerdown 阶段仍未解除自动播放限制。
      safeUnlockAudio(game.audio);
      if (game.settingsOpen) {
        handleSettingsPointerEnd(game, point);
        return;
      }
      if (game.pressedButton) {
        var button = game.pressedButton;
        game.pressedButton = null;
        if (button === 'mute' && game.renderer.hitMute(point.x, point.y)) {
          toggleMute(game);
          return;
        }
        if (
          button === 'start' &&
          game.screen === 'home'
        ) {
          safePlaySound(game.audio, 'button');
          startLevel(game);
          return;
        }
        if (
          button === 'restart' &&
          game.state.phase === 'gameover' &&
          game.renderer.hitRestart(point.x, point.y)
        ) {
          safePlaySound(game.audio, 'button');
          restartGame(game);
          return;
        }
        return;
      }

      if (game.screen !== 'playing' || game.state.phase === 'gameover') return;
      var drag = game.drag;
      if (!drag) return;

      drag.x = point.x;
      drag.y = point.y;
      _updatePreview(game, point);

      var preview = drag.preview;
      if (preview && preview.canPlace) {
        if (
          game.tutorial &&
          game.tutorial.active &&
          (preview.row !== game.tutorial.row || preview.col !== game.tutorial.col)
        ) {
          game.drag = null;
          return;
        }
        placeAndNotify(game, drag.index, preview.row, preview.col);
      }
      game.drag = null;
    }

    function cancelDrag(game) {
      if (game.settingsDrag) saveSettings(game);
      game.drag = null;
      game.pressedButton = null;
      game.settingsDrag = null;
    }

    function toggleMute(game) {
      var next = !game.audio.muted;
      if (next) {
        // 先触发按钮音效，再快速淡出主增益，保留“点击有声音”的反馈。
        safePlaySound(game.audio, 'button');
        safeSetMuted(game.audio, true);
      } else {
        safeSetMuted(game.audio, false);
        safeUnlockAudio(game.audio);
        safePlaySound(game.audio, 'button');
      }
      game.platform.setStorage(STORAGE_KEYS.SOUND, next);
    }

    function placeAndNotify(game, index, row, col) {
      var result = game.state.placePiece(index, row, col);
      if (!result.ok) return result;

      if (game.renderer) game.renderer.addPlacementEffect(result);

      safePlaySound(game.audio, 'place');
      if (result.clearedLines > 0) {
        safePlaySound(game.audio, 'clear', { lines: result.clearedLines });
        if (result.combo >= 2) safePlaySound(game.audio, 'combo', { combo: result.combo });
      }
      if (result.gameOver) {
        if (game.gameoverSoundTimer) clearTimeout(game.gameoverSoundTimer);
        game.gameoverSoundTimer = setTimeout(function () {
          game.gameoverSoundTimer = null;
          if (game.audio) safePlaySound(game.audio, 'gameover');
        }, result.clearedLines > 0 ? 320 : 160);
      }

      if (game.tutorial && game.tutorial.active) advanceTutorial(game);

      if (game.state.bestScore > game.savedBest) {
        game.savedBest = game.state.bestScore;
        game.platform.setStorage(STORAGE_KEYS.BEST_SCORE, game.savedBest);
      }

      if (result.clearedLines > 0) {
        if (game.settings.vibration && game.platform.vibrate) game.platform.vibrate(18);
      }
      if (result.gameOver) {
        if (game.state.bestScore > game.savedBest) {
          game.savedBest = game.state.bestScore;
          game.platform.setStorage(STORAGE_KEYS.BEST_SCORE, game.savedBest);
        }
      }

      return result;
    }

    function restartGame(game) {
      if (game.gameoverSoundTimer) {
        clearTimeout(game.gameoverSoundTimer);
        game.gameoverSoundTimer = null;
      }
      game.screen = 'playing';
      game.tutorial = null;
      game.pressedButton = null;
      game.state.startNewGame();
      game.renderer.clearEffects();
      game.drag = null;
      game.lastFrame = game.platform.now();
    }

    /**
     * 从主页开始第 1 关。首次进入会注入两步聚光引导，完成后不再重复。
     */
    function startLevel(game) {
      if (game.gameoverSoundTimer) {
        clearTimeout(game.gameoverSoundTimer);
        game.gameoverSoundTimer = null;
      }
      game.screen = 'playing';
      game.tutorial = null;
      game.pressedButton = null;
      game.state.startNewGame();
      game.renderer.clearEffects();
      game.drag = null;
      if (game.shouldTutorial) setupTutorial(game);
      game.lastFrame = game.platform.now();
    }

    /**
     * 脚本化首关局面：
     * 第 1 步拖动 3 连块；第 2 步拖动单格补满底行，直接看到一次消除。
     */
    function setupTutorial(game) {
      var state = game.state;
      state.board.reset();
      for (var c = 0; c < 9; c++) state.board.cells[9][c] = 4;
      state.board._recount();
      state.score = 0;
      state.combo = 0;
      state.bestCombo = 0;
      state.linesCleared = 0;
      state.placements = 0;
      state.phase = 'playing';
      state.tray = [
        new PieceModule.Piece('tutorial-line', [[1, 1, 1]], 3),
        new PieceModule.Piece('tutorial-dot', [[1]], 1),
        null,
      ];
      state.lastResult = null;
      game.tutorial = {
        active: true,
        step: 1,
        pieceIndex: 0,
        row: 6,
        col: 3,
      };
    }

    function advanceTutorial(game) {
      var tutorial = game.tutorial;
      if (!tutorial || !tutorial.active) return;
      if (tutorial.step === 1) {
        game.tutorial = {
          active: true,
          step: 2,
          pieceIndex: 1,
          row: 9,
          col: 9,
        };
        return;
      }
      game.tutorial = null;
      game.shouldTutorial = false;
      game.platform.setStorage(STORAGE_KEYS.TUTORIAL_DONE, true);
    }

    function getGame() {
      return instance;
    }

    return {
      boot: boot,
      autoBoot: autoBoot,
      getGame: getGame,
      detectPlatform: detectPlatform,
    };
  }
);

</script>
  </body>
</html>
ACE8-C29D
