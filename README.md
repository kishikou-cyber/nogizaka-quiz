<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>乃木坂46 歴代シングル・アンダー曲 入力クイズ (1st〜43rd)</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans JP -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+JP:wght@400;500;700;900&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            nogi: {
              DEFAULT: '#742581',
              light: '#9333ea',
              dark: '#581c62',
              soft: '#f5eff8',
              border: '#e5d4eb'
            }
          },
          fontFamily: {
            sans: ['Inter', 'Noto Sans JP', 'sans-serif']
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Inter', 'Noto Sans JP', sans-serif;
      background-color: #faf8fc;
      color: #1e1b24;
    }
    /* カスタムスクロールバー */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f3edf7;
    }
    ::-webkit-scrollbar-thumb {
      background: #b584c4;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #742581;
    }
    /* 正解時のポップアニメーション */
    @keyframes popSuccess {
      0% { transform: scale(1); }
      40% { transform: scale(1.02); }
      100% { transform: scale(1); }
    }
    .animate-pop-success {
      animation: popSuccess 0.25s ease-out;
    }
    /* 乃木坂グラデーション */
    .nogi-gradient {
      background: linear-gradient(135deg, #581c62 0%, #742581 55%, #9333ea 100%);
    }
    /* モーダルアニメーション */
    @keyframes modalIn {
      from { opacity: 0; transform: translateY(10px) scale(0.97); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }
    .animate-modal-in {
      animation: modalIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
    /* 入力欄フォーカスリング */
    .quiz-input:focus {
      outline: none;
      border-color: #9333ea;
      box-shadow: 0 0 0 3px rgba(147, 51, 234, 0.18);
    }
    /* テーブルのヘッダー固定 */
    @media (min-width: 768px) {
      .sticky-th {
        position: sticky;
        top: 64px;
        z-index: 15;
      }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col pb-28 antialiased">

  <!-- ヘッダー -->
  <header class="nogi-gradient text-white shadow-md sticky top-0 z-30">
    <div class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between gap-2">
      <div class="flex items-center gap-3 min-w-0">
        <!-- 乃木坂モチーフ三角ロゴ -->
        <div class="w-9 h-9 rounded-xl bg-white/15 border border-white/25 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5 text-white" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path d="M12 2L3 20h18L12 2zm0 4.8L17.5 18h-11L12 6.8z"/>
          </svg>
        </div>
        <div class="truncate">
          <h1 class="text-sm sm:text-lg font-extrabold tracking-tight leading-tight truncate">
            乃木坂46 歴代シングル・アンダー曲 入力クイズ
          </h1>
          <p class="text-[10px] sm:text-xs text-purple-100/90 truncate">
            1st〜43rdシングル・所定の欄に入力して正誤判定
          </p>
        </div>
      </div>

      <!-- 右上アクション -->
      <div class="flex items-center gap-2 shrink-0">
        <button id="btn-sound-toggle" type="button" title="効果音切り替え"
          class="px-2.5 py-1.5 rounded-xl bg-white/15 hover:bg-white/25 border border-white/20 text-xs font-semibold transition flex items-center gap-1">
          <span id="sound-icon">🔊</span>
          <span class="hidden sm:inline" id="sound-label">効果音 ON</span>
        </button>
        <button id="btn-header-share" type="button"
          class="px-3 py-1.5 rounded-xl bg-black/85 hover:bg-black border border-white/25 text-white text-xs font-bold transition flex items-center gap-1.5 shadow-sm">
          <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
          </svg>
          <span class="hidden sm:inline">Xで共有</span>
        </button>
      </div>
    </div>
  </header>

  <!-- メインコンテンツ -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-3 sm:px-6 py-5 space-y-4">

    <!-- 操作説明 & コントロールパネル -->
    <section class="bg-white border border-nogi-border rounded-2xl p-4 shadow-sm space-y-4">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <!-- モード選択 -->
        <div class="space-y-1.5">
          <div class="text-xs font-bold text-nogi flex items-center gap-1.5">
            <span>🎯</span>
            <span>出題モード</span>
          </div>
          <div class="flex flex-wrap gap-2" role="tablist" aria-label="出題モード">
            <button type="button" data-mode="title"
              class="mode-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition border">
              表題曲のみ <span class="font-normal opacity-85">(43曲)</span>
            </button>
            <button type="button" data-mode="under"
              class="mode-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition border">
              アンダー曲のみ <span class="font-normal opacity-85">(42曲)</span>
            </button>
            <button type="button" data-mode="both"
              class="mode-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition border">
              表題＆アンダー両方 <span class="font-normal opacity-85">(85曲)</span>
            </button>
          </div>
        </div>

        <!-- 判定方式の切り替え -->
        <div class="space-y-1.5">
          <div class="text-xs font-bold text-nogi flex items-center gap-1.5">
            <span>⚙️</span>
            <span>判定モード</span>
          </div>
          <div class="inline-flex bg-nogi-soft p-1 rounded-xl border border-nogi-border">
            <button type="button" data-judge="realtime"
              class="judge-btn active px-3 py-1.5 rounded-lg text-xs font-bold transition">
              リアルタイム判定
            </button>
            <button type="button" data-judge="batch"
              class="judge-btn px-3 py-1.5 rounded-lg text-xs font-bold transition">
              一括採点モード
            </button>
          </div>
        </div>
      </div>

      <!-- 使い方ヒントバー -->
      <div class="bg-nogi-soft/75 border border-nogi-border/80 rounded-xl px-3.5 py-2.5 text-xs text-slate-700 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <p id="judge-mode-desc" class="leading-relaxed">
          💡 <strong>リアルタイム判定中：</strong>正しい曲名を入力すると即座に緑色でロックされ、次の未回答欄へ自動でフォーカスが移動します。<kbd class="px-1.5 py-0.5 bg-white border border-slate-300 rounded text-[10px] font-mono">Enter</kbd> キーでも次の未回答欄へ進めます。
        </p>
        <div class="text-[11px] text-slate-500 shrink-0">
          ※ 25thアンダー曲は該当なしのため固定表示
        </div>
      </div>
    </section>

    <!-- 一覧コンテナ（PCはテーブル、スマホはカード表示） -->
    <section aria-label="シングル楽曲入力一覧">
      <!-- PC向けテーブル表示 (md以上) -->
      <div class="hidden md:block bg-white border border-nogi-border rounded-2xl shadow-sm overflow-x-auto">
        <table class="w-full border-collapse text-left">
          <thead>
            <tr class="bg-nogi-soft text-nogi border-b border-nogi-border text-xs font-extrabold tracking-wide">
              <th class="sticky-th bg-nogi-soft py-3 px-4 w-28">シングル</th>
              <th class="sticky-th bg-nogi-soft py-3 px-4 col-title">表題曲</th>
              <th class="sticky-th bg-nogi-soft py-3 px-4 col-under">アンダー曲</th>
              <th class="sticky-th bg-nogi-soft py-3 px-3 w-24 text-center">ヒント</th>
            </tr>
          </thead>
          <tbody id="desktop-tbody" class="divide-y divide-slate-100 text-sm">
            <!-- JSで生成 -->
          </tbody>
        </table>
      </div>

      <!-- スマホ向けカード表示 (md未満) -->
      <div id="mobile-cards" class="md:hidden space-y-3">
        <!-- JSで生成 -->
      </div>
    </section>

  </main>

  <!-- 下部フローティング・ステータスバー -->
  <div class="fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-nogi-border shadow-[0_-4px_20px_rgba(116,37,129,0.08)]">
    <div class="max-w-6xl mx-auto px-3 sm:px-6 py-2.5 sm:py-3 flex flex-wrap items-center justify-between gap-2.5">
      <!-- スコア・正解率・タイマー -->
      <div class="flex items-center gap-2 sm:gap-3">
        <div class="bg-nogi-soft border border-nogi-border rounded-xl px-2.5 sm:px-3 py-1.5 flex items-baseline gap-1">
          <span class="text-[10px] sm:text-xs font-bold text-nogi">正解</span>
          <span id="stat-solved" class="text-base sm:text-xl font-black text-nogi-dark">0</span>
          <span class="text-[11px] sm:text-xs text-slate-500">/ <span id="stat-total">43</span></span>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl px-2.5 sm:px-3 py-1.5 flex items-baseline gap-1">
          <span class="text-[10px] sm:text-xs font-bold text-slate-500">正答率</span>
          <span id="stat-pct" class="text-sm sm:text-lg font-extrabold text-nogi">0%</span>
        </div>
        <div class="bg-slate-50 border border-slate-200 rounded-xl px-2.5 sm:px-3 py-1.5 flex items-baseline gap-1">
          <span class="text-[10px] sm:text-xs font-bold text-slate-500">TIME</span>
          <span id="stat-timer" class="text-xs sm:text-base font-mono font-bold text-slate-700">00:00</span>
        </div>
      </div>

      <!-- アクションボタン群 -->
      <div class="flex items-center gap-1.5 sm:gap-2">
        <!-- 一括採点モード時のみ表示 -->
        <button id="btn-batch-grade" type="button"
          class="hidden px-3.5 py-2 rounded-xl nogi-gradient text-white text-xs sm:text-sm font-bold shadow-sm hover:opacity-95 transition">
          採点する
        </button>
        <button id="btn-giveup" type="button"
          class="px-3 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold transition">
          答え合わせ
        </button>
        <button id="btn-reset" type="button"
          class="px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-200 text-xs font-bold transition">
          リセット
        </button>
        <button id="btn-footer-share" type="button"
          class="px-3 py-2 rounded-xl bg-black hover:bg-slate-800 text-white text-xs font-bold transition flex items-center gap-1">
          <svg class="w-3 h-3 fill-current" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/>
          </svg>
          <span class="hidden sm:inline">Xで共有</span>
        </button>
      </div>
    </div>
    <!-- 細いプログレスバー -->
    <div class="w-full h-1 bg-nogi-soft">
      <div id="bottom-progress" class="h-full nogi-gradient transition-all duration-300" style="width: 0%"></div>
    </div>
  </div>

  <!-- 結果・確認・X共有モーダル -->
  <div id="custom-modal" class="hidden fixed inset-0 z-50 bg-slate-900/55 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white border border-nogi-border rounded-2xl max-w-md w-full p-5 sm:p-6 shadow-2xl animate-modal-in">
      <div class="flex items-center justify-between mb-3">
        <h3 id="modal-title" class="text-base sm:text-lg font-black text-nogi-dark flex items-center gap-2"></h3>
        <button id="modal-close-x" type="button" class="text-slate-400 hover:text-slate-700 p-1 rounded-lg">✕</button>
      </div>
      <div id="modal-body" class="text-sm text-slate-600 space-y-3 mb-5 leading-relaxed"></div>
      <div id="modal-actions" class="flex justify-end gap-2"></div>
    </div>
  </div>

  <!-- トースト通知 -->
  <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 z-[60] pointer-events-none opacity-0 translate-y-2 transition-all duration-300">
    <div class="bg-slate-900 text-white px-4 py-2 rounded-xl shadow-xl text-xs font-bold flex items-center gap-2">
      <span class="text-emerald-400">✓</span>
      <span id="toast-msg">コピーしました</span>
    </div>
  </div>

  <script>
    /**
     * ============================================================================
     * 1. 乃木坂46 歴代シングルデータ (1st 〜 43rd)
     * ※ 25thアンダー曲は該当なし (under: null)
     * ============================================================================
     */
    const NOGIZAKA_SINGLES = [
      { num: 1, label: "1st", title: "ぐるぐるカーテン", titleCenter: "生駒里奈", under: "左胸の勇気", underCenter: "畠中清羅", aliasesTitle: [], aliasesUnder: [] },
      { num: 2, label: "2nd", title: "おいでシャンプー", titleCenter: "生駒里奈", under: "狼に口笛を", underCenter: "伊藤万理華", aliasesTitle: ["おいシャン"], aliasesUnder: [] },
      { num: 3, label: "3rd", title: "走れ！Bicycle", titleCenter: "生駒里奈", under: "涙がまだ悲しみだった頃", underCenter: "伊藤寧々", aliasesTitle: ["走れBicycle", "走れバイシクル"], aliasesUnder: [] },
      { num: 4, label: "4th", title: "制服のマネキン", titleCenter: "生駒里奈", under: "春のメロディー", underCenter: "中田花奈", aliasesTitle: [], aliasesUnder: ["春のメロディ"] },
      { num: 5, label: "5th", title: "君の名は希望", titleCenter: "生駒里奈", under: "13日の金曜日", underCenter: "斉藤優里", aliasesTitle: [], aliasesUnder: ["十三日の金曜日"] },
      { num: 6, label: "6th", title: "ガールズルール", titleCenter: "白石麻衣", under: "扇風機", underCenter: "齋藤飛鳥", aliasesTitle: ["ガルル"], aliasesUnder: [] },
      { num: 7, label: "7th", title: "バレッタ", titleCenter: "堀未央奈", under: "初恋の人を今でも", underCenter: "星野みなみ", aliasesTitle: [], aliasesUnder: [] },
      { num: 8, label: "8th", title: "気づいたら片想い", titleCenter: "西野七瀬", under: "生まれたままで", underCenter: "伊藤万理華", aliasesTitle: ["気づいたら片思い"], aliasesUnder: [] },
      { num: 9, label: "9th", title: "夏のFree&Easy", titleCenter: "西野七瀬", under: "ここにいる理由", underCenter: "伊藤万理華", aliasesTitle: ["夏のFree and Easy", "夏のフリーアンドイージー"], aliasesUnder: [] },
      { num: 10, label: "10th", title: "何度目の青空か？", titleCenter: "生田絵梨花", under: "あの日 僕は咄嗟に嘘をついた", underCenter: "井上小百合", aliasesTitle: ["何度目の青空か"], aliasesUnder: ["あの日僕は咄嗟に嘘をついた", "あの日僕はとっさに嘘をついた"] },
      { num: 11, label: "11th", title: "命は美しい", titleCenter: "西野七瀬", under: "君は僕と会わない方がよかったのかな", underCenter: "中元日芽香", aliasesTitle: [], aliasesUnder: ["君は僕と会わないほうがよかったのかな"] },
      { num: 12, label: "12th", title: "太陽ノック", titleCenter: "生駒里奈", under: "別れ際、もっと好きになる", underCenter: "堀未央奈", aliasesTitle: [], aliasesUnder: ["別れ際もっと好きになる"] },
      { num: 13, label: "13th", title: "今、話したい誰かがいる", titleCenter: "白石麻衣・西野七瀬", under: "嫉妬の権利", underCenter: "中元日芽香・堀未央奈", aliasesTitle: ["今話したい誰かがいる"], aliasesUnder: [] },
      { num: 14, label: "14th", title: "ハルジオンが咲く頃", titleCenter: "深川麻衣", under: "不等号", underCenter: "中元日芽香", aliasesTitle: [], aliasesUnder: [] },
      { num: 15, label: "15th", title: "裸足でSummer", titleCenter: "齋藤飛鳥", under: "シークレットグラフィティー", underCenter: "樋口日奈", aliasesTitle: ["裸足でサマー"], aliasesUnder: ["シークレットグラフィティ"] },
      { num: 16, label: "16th", title: "サヨナラの意味", titleCenter: "橋本奈々未", under: "ブランコ", underCenter: "寺田蘭世", aliasesTitle: ["さよならの意味"], aliasesUnder: [] },
      { num: 17, label: "17th", title: "インフルエンサー", titleCenter: "白石麻衣・西野七瀬", under: "風船は生きている", underCenter: "渡辺みり愛", aliasesTitle: [], aliasesUnder: [] },
      { num: 18, label: "18th", title: "逃げ水", titleCenter: "大園桃子・与田祐希", under: "アンダー", underCenter: "北野日奈子・中元日芽香", aliasesTitle: [], aliasesUnder: [] },
      { num: 19, label: "19th", title: "いつかできるから今日できる", titleCenter: "西野七瀬・齋藤飛鳥", under: "My rule", underCenter: "樋口日奈", aliasesTitle: [], aliasesUnder: ["マイルール"] },
      { num: 20, label: "20th", title: "シンクロニシティ", titleCenter: "白石麻衣", under: "新しい世界", underCenter: "鈴木絢音", aliasesTitle: [], aliasesUnder: [] },
      { num: 21, label: "21st", title: "ジコチューで行こう！", titleCenter: "齋藤飛鳥", under: "三角の空き地", underCenter: "中田花奈", aliasesTitle: ["ジコチューで行こう"], aliasesUnder: [] },
      { num: 22, label: "22nd", title: "帰り道は遠回りしたくなる", titleCenter: "西野七瀬", under: "日常", underCenter: "北野日奈子", aliasesTitle: [], aliasesUnder: [] },
      { num: 23, label: "23rd", title: "Sing Out!", titleCenter: "齋藤飛鳥", under: "滑走路", underCenter: "寺田蘭世", aliasesTitle: ["Sing Out", "シングアウト"], aliasesUnder: [] },
      { num: 24, label: "24th", title: "夜明けまで強がらなくてもいい", titleCenter: "遠藤さくら", under: "〜Do my best〜じゃ意味はない", underCenter: "岩本蓮加", aliasesTitle: [], aliasesUnder: ["Do my bestじゃ意味はない", "Do my best", "ドゥーマイベストじゃ意味はない"] },
      { num: 25, label: "25th", title: "しあわせの保護色", titleCenter: "白石麻衣", under: null, underCenter: null, aliasesTitle: ["幸せの保護色"], aliasesUnder: [] },
      { num: 26, label: "26th", title: "僕は僕を好きになる", titleCenter: "山下美月", under: "口ほどにもないKISS", underCenter: "阪口珠美", aliasesTitle: ["僕僕"], aliasesUnder: ["口ほどにもないキス"] },
      { num: 27, label: "27th", title: "ごめんねFingers crossed", titleCenter: "遠藤さくら", under: "錆びたコンパス", underCenter: "山崎怜奈", aliasesTitle: ["ごめんねフィンガーズクロスド", "Fingers crossed"], aliasesUnder: [] },
      { num: 28, label: "28th", title: "君に叱られた", titleCenter: "賀喜遥香", under: "マシンガンレイン", underCenter: "寺田蘭世", aliasesTitle: [], aliasesUnder: [] },
      { num: 29, label: "29th", title: "Actually...", titleCenter: "中西アルノ", under: "届かなくたって…", underCenter: "佐藤楓", aliasesTitle: ["Actually", "アクチュアリー"], aliasesUnder: ["届かなくたって"] },
      { num: 30, label: "30th", title: "好きというのはロックだぜ！", titleCenter: "賀喜遥香", under: "Under's Love", underCenter: "和田まあや", aliasesTitle: ["好きというのはロックだぜ", "好きロック"], aliasesUnder: ["Unders Love", "アンダーズラブ"] },
      { num: 31, label: "31st", title: "ここにはないもの", titleCenter: "齋藤飛鳥", under: "悪い成分", underCenter: "中村麗乃", aliasesTitle: [], aliasesUnder: [] },
      { num: 32, label: "32nd", title: "人は夢を二度見る", titleCenter: "久保史緒里・山下美月", under: "さざ波は戻らない", underCenter: "伊藤理々杏・林瑠奈", aliasesTitle: [], aliasesUnder: [] },
      { num: 33, label: "33rd", title: "おひとりさま天国", titleCenter: "井上和", under: "踏んでしまった", underCenter: "松尾美佑", aliasesTitle: ["おひとり様天国"], aliasesUnder: [] },
      { num: 34, label: "34th", title: "Monopoly", titleCenter: "賀喜遥香・遠藤さくら", under: "思い出が止まらなくなる", underCenter: "中西アルノ", aliasesTitle: ["モノポリー"], aliasesUnder: [] },
      { num: 35, label: "35th", title: "チャンスは平等", titleCenter: "山下美月", under: "車道側", underCenter: "筒井あやめ", aliasesTitle: [], aliasesUnder: [] },
      { num: 36, label: "36th", title: "チートデイ", titleCenter: "井上和", under: "落とし物", underCenter: "奥田いろは", aliasesTitle: [], aliasesUnder: [] },
      { num: 37, label: "37th", title: "歩道橋", titleCenter: "遠藤さくら", under: "それまでの猶予", underCenter: "冨里奈央", aliasesTitle: [], aliasesUnder: [] },
      { num: 38, label: "38th", title: "ネーブルオレンジ", titleCenter: "井上和・中西アルノ", under: "交感神経優位", underCenter: "柴田柚菜", aliasesTitle: [], aliasesUnder: [] },
      { num: 39, label: "39th", title: "Same numbers", titleCenter: "賀喜遥香", under: "不道徳な夏", underCenter: "金川紗耶", aliasesTitle: ["セームナンバーズ", "セイムナンバーズ"], aliasesUnder: [] },
      { num: 40, label: "40th", title: "ビリヤニ", titleCenter: "瀬戸口心月・矢田萌華", under: "純粋とは何か？", underCenter: "五百城茉央", aliasesTitle: [], aliasesUnder: ["純粋とは何か"] },
      { num: 41, label: "41st", title: "最後に階段を駆け上がったのはいつだ？", titleCenter: "池田瑛紗", under: "愛って羨ましい", underCenter: "岡本姫奈", aliasesTitle: ["最後に階段を駆け上がったのはいつだ"], aliasesUnder: [] },
      { num: 42, label: "42nd", title: "是非に及ばず", titleCenter: "一ノ瀬美空", under: "フォルテシモ", underCenter: "小川彩", aliasesTitle: [], aliasesUnder: [] },
      { num: 43, label: "43rd", title: "君ロス", titleCenter: "井上和", under: "編集", underCenter: "伊藤理々杏・岩本蓮加", aliasesTitle: [], aliasesUnder: [] }
    ];

    /**
     * ============================================================================
     * 2. 表記ゆれに強い文字列正規化
     * ============================================================================
     */
    function normalizeText(str) {
      if (!str) return "";
      let s = String(str);
      // 全角英数を半角へ
      s = s.replace(/[！-～]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0xFEE0));
      // 小文字化
      s = s.toLowerCase();
      // カタカナをひらがなへ
      s = s.replace(/[\u30a1-\u30f6]/g, ch => String.fromCharCode(ch.charCodeAt(0) - 0x60));
      // 記号・空白・句読点などを除去
      s = s.replace(/[\s\u3000!！?？~〜～・･…\.\,\、\。\'\’\"\“\”\(\)（）\[\]「」『』\-－_＿&＆]/g, "");
      return s;
    }

    function isMatchSong(inputVal, item, type) {
      const norm = normalizeText(inputVal);
      if (!norm) return false;
      const official = type === 'title' ? item.title : item.under;
      const aliases = type === 'title' ? item.aliasesTitle : item.aliasesUnder;
      if (!official) return false;
      const candidates = [normalizeText(official), ...aliases.map(normalizeText)];
      return candidates.includes(norm);
    }

    function getHintText(songName, centerName) {
      if (!songName) return "";
      const chars = Array.from(songName);
      const firstChar = chars[0];
      return `センター: ${centerName} ／ ${chars.length}文字 ／ 頭文字:「${firstChar}」`;
    }

    /**
     * ============================================================================
     * 3. 効果音 (Web Audio API)
     * ============================================================================
     */
    class SoundFX {
      constructor() {
        this.enabled = true;
        this.ctx = null;
      }
      ensure() {
        if (!this.ctx) {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) this.ctx = new AudioCtx();
        }
        if (this.ctx && this.ctx.state === 'suspended') {
          this.ctx.resume();
        }
      }
      playCorrect() {
        if (!this.enabled) return;
        try {
          this.ensure();
          if (!this.ctx) return;
          const now = this.ctx.currentTime;
          [587.33, 880.0].forEach((f, i) => {
            const osc = this.ctx.createOscillator();
            const g = this.ctx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(f, now + i * 0.08);
            g.gain.setValueAtTime(0.001, now + i * 0.08);
            g.gain.exponentialRampToValueAtTime(0.14, now + i * 0.08 + 0.02);
            g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.08 + 0.3);
            osc.connect(g);
            g.connect(this.ctx.destination);
            osc.start(now + i * 0.08);
            osc.stop(now + i * 0.08 + 0.32);
          });
        } catch (e) {}
      }
      playFanfare() {
        if (!this.enabled) return;
        try {
          this.ensure();
          if (!this.ctx) return;
          const now = this.ctx.currentTime;
          [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
            const osc = this.ctx.createOscillator();
            const g = this.ctx.createGain();
            osc.type = 'triangle';
            osc.frequency.setValueAtTime(f, now + i * 0.1);
            g.gain.setValueAtTime(0.001, now + i * 0.1);
            g.gain.exponentialRampToValueAtTime(0.16, now + i * 0.1 + 0.03);
            g.gain.exponentialRampToValueAtTime(0.001, now + i * 0.1 + 0.45);
            osc.connect(g);
            g.connect(this.ctx.destination);
            osc.start(now + i * 0.1);
            osc.stop(now + i * 0.1 + 0.48);
          });
        } catch (e) {}
      }
    }
    const sfx = new SoundFX();

    /**
     * ============================================================================
     * 4. アプリケーション状態管理
     * ============================================================================
     */
    const state = {
      mode: 'title',       // 'title' | 'under' | 'both'
      judgeMode: 'realtime', // 'realtime' | 'batch'
      // キー: "title-1", "under-1" など
      values: {},
      status: {},          // 'correct' | 'wrong' | 'missed' | undefined
      hintsOpen: new Set(),// シングル番号 num
      timerSeconds: 0,
      timerRunning: false,
      timerId: null,
      finished: false
    };

    const X_ICON_SVG = `<svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24" aria-hidden="true"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>`;

    /**
     * ============================================================================
     * 5. DOM 参照
     * ============================================================================
     */
    const els = {
      modeBtns: document.querySelectorAll('.mode-btn'),
      judgeBtns: document.querySelectorAll('.judge-btn'),
      judgeModeDesc: document.getElementById('judge-mode-desc'),
      desktopTbody: document.getElementById('desktop-tbody'),
      mobileCards: document.getElementById('mobile-cards'),
      colTitleTh: document.querySelector('.col-title'),
      colUnderTh: document.querySelector('.col-under'),
      statSolved: document.getElementById('stat-solved'),
      statTotal: document.getElementById('stat-total'),
      statPct: document.getElementById('stat-pct'),
      statTimer: document.getElementById('stat-timer'),
      bottomProgress: document.getElementById('bottom-progress'),
      btnBatchGrade: document.getElementById('btn-batch-grade'),
      btnGiveup: document.getElementById('btn-giveup'),
      btnReset: document.getElementById('btn-reset'),
      btnHeaderShare: document.getElementById('btn-header-share'),
      btnFooterShare: document.getElementById('btn-footer-share'),
      btnSoundToggle: document.getElementById('btn-sound-toggle'),
      soundIcon: document.getElementById('sound-icon'),
      soundLabel: document.getElementById('sound-label'),
      modal: document.getElementById('custom-modal'),
      modalTitle: document.getElementById('modal-title'),
      modalBody: document.getElementById('modal-body'),
      modalActions: document.getElementById('modal-actions'),
      modalCloseX: document.getElementById('modal-close-x'),
      toast: document.getElementById('toast'),
      toastMsg: document.getElementById('toast-msg')
    };

    /**
     * ============================================================================
     * 6. ユーティリティ（タイマー・集計・モーダル・トースト・X共有）
     * ============================================================================
     */
    function getActiveKeys() {
      const keys = [];
      NOGIZAKA_SINGLES.forEach(item => {
        if (state.mode === 'title' || state.mode === 'both') {
          keys.push({ key: `title-${item.num}`, item, type: 'title' });
        }
        if ((state.mode === 'under' || state.mode === 'both') && item.under !== null) {
          keys.push({ key: `under-${item.num}`, item, type: 'under' });
        }
      });
      return keys;
    }

    function getCounts() {
      const active = getActiveKeys();
      const total = active.length;
      let solved = 0;
      active.forEach(({ key }) => {
        if (state.status[key] === 'correct') solved++;
      });
      const pct = total > 0 ? Math.round((solved / total) * 100) : 0;
      return { solved, total, pct };
    }

    function formatTime(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, '0');
      const s = String(sec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    function startTimer() {
      if (state.timerRunning || state.finished) return;
      state.timerRunning = true;
      state.timerId = setInterval(() => {
        state.timerSeconds++;
        els.statTimer.textContent = formatTime(state.timerSeconds);
      }, 1000);
    }

    function stopTimer() {
      state.timerRunning = false;
      if (state.timerId) {
        clearInterval(state.timerId);
        state.timerId = null;
      }
    }

    function resetTimer() {
      stopTimer();
      state.timerSeconds = 0;
      els.statTimer.textContent = "00:00";
    }

    function updateStatsUI() {
      const { solved, total, pct } = getCounts();
      els.statSolved.textContent = solved;
      els.statTotal.textContent = total;
      els.statPct.textContent = `${pct}%`;
      els.bottomProgress.style.width = `${pct}%`;
    }

    function showToast(message) {
      els.toastMsg.textContent = message;
      els.toast.classList.remove('opacity-0', 'translate-y-2');
      els.toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(els.toast._t);
      els.toast._t = setTimeout(() => {
        els.toast.classList.add('opacity-0', 'translate-y-2');
        els.toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2200);
    }

    function copyToClipboard(text) {
      try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        const ok = document.execCommand('copy');
        document.body.removeChild(ta);
        showToast(ok ? "テキストをコピーしました！" : "コピーに失敗しました");
      } catch (e) {
        showToast("コピーに失敗しました");
      }
    }

    function showModal({ title, bodyHtml, buttons = [] }) {
      els.modalTitle.innerHTML = title;
      els.modalBody.innerHTML = bodyHtml;
      els.modalActions.innerHTML = "";
      buttons.forEach(b => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = b.label;
        btn.className = b.className || "px-4 py-2 rounded-xl nogi-gradient text-white text-xs sm:text-sm font-bold transition";
        btn.addEventListener('click', () => {
          closeModal();
          if (b.onClick) b.onClick();
        });
        els.modalActions.appendChild(btn);
      });
      els.modal.classList.remove('hidden');
    }

    function closeModal() {
      els.modal.classList.add('hidden');
    }
    els.modalCloseX.addEventListener('click', closeModal);
    els.modal.addEventListener('click', e => {
      if (e.target === els.modal) closeModal();
    });

    function getRankComment(pct) {
      if (pct === 100) return "全問正解！真の乃木坂マスター！";
      if (pct >= 90) return "圧倒的な乃木坂愛！あと少しで完全制覇！";
      if (pct >= 70) return "かなりの乃木坂通！素晴らしい記憶力！";
      if (pct >= 40) return "いい調子！目指せ全曲コンプリート！";
      if (pct > 0) return "ナイスチャレンジ！次はもっと伸ばそう！";
      return "これから挑戦！全曲制覇を目指します！";
    }

    function buildShareText() {
      const { solved, total, pct } = getCounts();
      const modeNames = {
        title: `表題曲のみ（${total}曲）`,
        under: `アンダー曲のみ（${total}曲）`,
        both: `表題＆アンダー両方（${total}曲）`
      };
      const judgeLabel = state.judgeMode === 'realtime' ? "リアルタイム判定" : "一括採点モード";
      const timeStr = formatTime(state.timerSeconds);
      return `【乃木坂46 歴代シングル・アンダー曲 入力クイズ】\nモード: ${modeNames[state.mode]} / ${judgeLabel}\nスコア: ${solved} / ${total} 曲正解 (${pct}%)\nタイム: ${timeStr}\n判定: ${getRankComment(pct)}\n\n#乃木坂46 #乃木坂楽曲クイズ #乃木坂歴代シングル`;
    }

    function renderShareBoxHtml(shareText) {
      const url = `https://twitter.com/intent/tweet?text=${encodeURIComponent(shareText)}`;
      const escaped = shareText.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
      return `
        <div class="pt-3 border-t border-slate-200 space-y-2.5 text-left">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold text-nogi">投稿プレビュー</span>
            <span class="text-[10px] text-slate-400">送信前にX画面で編集可能</span>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs text-slate-700 whitespace-pre-wrap leading-relaxed max-h-36 overflow-y-auto">${escaped}</div>
          <div class="flex flex-col sm:flex-row gap-2">
            <a href="${url}" target="_blank" rel="noopener noreferrer"
              class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-black hover:bg-slate-800 text-white text-xs sm:text-sm font-bold transition shadow-sm">
              ${X_ICON_SVG}
              <span>Xで結果を共有する</span>
            </a>
            <button type="button" id="btn-modal-copy"
              class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 border border-slate-300 text-slate-700 text-xs sm:text-sm font-bold transition shrink-0">
              コピー
            </button>
          </div>
        </div>
      `;
    }

    function bindModalCopy(shareText) {
      const btn = document.getElementById('btn-modal-copy');
      if (btn) btn.addEventListener('click', () => copyToClipboard(shareText));
    }

    function openResultModal(title, subtitle) {
      const { solved, total, pct } = getCounts();
      const shareText = buildShareText();
      showModal({
        title,
        bodyHtml: `
          <div class="bg-nogi-soft border border-nogi-border rounded-xl p-4 text-center space-y-1">
            <div class="text-xs font-bold text-nogi">${subtitle}</div>
            <div class="text-3xl font-black text-nogi-dark">${solved} <span class="text-sm font-semibold text-slate-500">/ ${total} 曲 (${pct}%)</span></div>
            <div class="text-xs font-mono text-slate-600">タイム: ${formatTime(state.timerSeconds)}</div>
          </div>
          ${renderShareBoxHtml(shareText)}
        `,
        buttons: [
          { label: "閉じる", className: "px-5 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-bold" }
        ]
      });
      bindModalCopy(shareText);
    }

    function openShareModal() {
      const shareText = buildShareText();
      showModal({
        title: `${X_ICON_SVG} <span>結果をXで共有</span>`,
        bodyHtml: `
          <p class="text-xs text-slate-600">現在のスコアをX（旧Twitter）にポストできます。</p>
          ${renderShareBoxHtml(shareText)}
        `,
        buttons: [
          { label: "閉じる", className: "px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-bold" }
        ]
      });
      bindModalCopy(shareText);
    }

    /**
     * ============================================================================
     * 7. 入力セル生成＆同期更新
     * ============================================================================
     */
    function isMobileView() {
      return window.innerWidth < 768;
    }

    function buildCellHtml(item, type, isMobile = false) {
      const key = `${type}-${item.num}`;
      const official = type === 'title' ? item.title : item.under;
      const center = type === 'title' ? item.titleCenter : item.underCenter;
      const typeLabel = type === 'title' ? '表題曲' : 'アンダー曲';

      // 25thアンダー曲は該当なし固定
      if (type === 'under' && official === null) {
        return `
          <div class="rounded-xl px-3 py-2 bg-slate-100 border border-slate-200 text-xs text-slate-500 font-medium">
            （該当なし）<span class="hidden sm:inline text-[11px] text-slate-400 ml-1">※1期生全員選抜のため</span>
          </div>
        `;
      }

      const val = (state.values[key] || "").replace(/"/g, '&quot;');
      const st = state.status[key];
      const hintOpen = state.hintsOpen.has(item.num);

      let inputStyle = "bg-white border-slate-300 text-slate-800 placeholder-slate-400";
      let disabledAttr = "";
      let badgeHtml = "";
      let answerRevealHtml = "";

      if (st === 'correct') {
        inputStyle = "bg-emerald-50 border-emerald-500 text-emerald-900 font-bold";
        disabledAttr = "disabled";
        badgeHtml = `<span class="absolute right-2.5 top-1/2 -translate-y-1/2 text-emerald-600 text-xs font-extrabold pointer-events-none">✓ 正解</span>`;
      } else if (st === 'wrong' || st === 'missed') {
        inputStyle = "bg-rose-50 border-rose-400 text-rose-900";
        if (state.finished) disabledAttr = "disabled";
        badgeHtml = `<span class="absolute right-2.5 top-1/2 -translate-y-1/2 text-rose-600 text-[11px] font-bold pointer-events-none">${st === 'wrong' ? '✕ 不正解' : '未回答'}</span>`;
        answerRevealHtml = `<div class="mt-1 text-xs font-bold text-rose-700 flex items-center gap-1"><span>正解:</span><span>${official}</span></div>`;
      }

      const hintHtml = hintOpen
        ? `<div class="mt-1.5 text-[11px] bg-amber-50 border border-amber-200 text-amber-900 rounded-lg px-2.5 py-1.5 leading-snug">💡 ${getHintText(official, center)}</div>`
        : "";

      const mobileLabel = isMobile
        ? `<div class="text-[11px] font-bold ${type === 'title' ? 'text-nogi' : 'text-indigo-700'} mb-1">${typeLabel}</div>`
        : "";

      return `
        <div class="cell-wrapper" data-key="${key}">
          ${mobileLabel}
          <div class="relative">
            <input type="text"
              class="quiz-input w-full border rounded-xl pl-3 pr-16 py-2 text-sm transition ${inputStyle}"
              data-key="${key}"
              data-num="${item.num}"
              data-type="${type}"
              value="${st === 'correct' ? official : val}"
              placeholder="${typeLabel}を入力..."
              autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false"
              ${disabledAttr} />
            ${badgeHtml}
          </div>
          ${answerRevealHtml}
          ${hintHtml}
        </div>
      `;
    }

    function renderAll() {
      const showTitle = state.mode === 'title' || state.mode === 'both';
      const showUnder = state.mode === 'under' || state.mode === 'both';

      // PCテーブルのヘッダー列表示切替
      els.colTitleTh.classList.toggle('hidden', !showTitle);
      els.colUnderTh.classList.toggle('hidden', !showUnder);

      // 一括採点ボタン表示切替
      els.btnBatchGrade.classList.toggle('hidden', state.judgeMode !== 'batch' || state.finished);

      // PCテーブル描画
      els.desktopTbody.innerHTML = NOGIZAKA_SINGLES.map(item => {
        const hintOpen = state.hintsOpen.has(item.num);
        return `
          <tr class="hover:bg-nogi-soft/35 transition-colors">
            <td class="py-3 px-4 align-top">
              <div class="inline-flex items-center px-2.5 py-1 rounded-lg bg-nogi-soft border border-nogi-border text-nogi font-extrabold text-xs whitespace-nowrap">
                ${item.label}
              </div>
              <div class="text-[10px] text-slate-400 mt-1 pl-0.5">No.${String(item.num).padStart(2, '0')}</div>
            </td>
            <td class="py-3 px-4 align-top ${showTitle ? '' : 'hidden'}">
              ${buildCellHtml(item, 'title', false)}
            </td>
            <td class="py-3 px-4 align-top ${showUnder ? '' : 'hidden'}">
              ${buildCellHtml(item, 'under', false)}
            </td>
            <td class="py-3 px-3 align-top text-center">
              <button type="button" data-hint-num="${item.num}"
                class="hint-toggle-btn px-2.5 py-1.5 rounded-lg text-xs font-bold border transition ${hintOpen ? 'bg-amber-100 border-amber-300 text-amber-800' : 'bg-slate-50 border-slate-200 text-slate-600 hover:bg-amber-50 hover:text-amber-700'}">
                💡${hintOpen ? '閉' : ''}
              </button>
            </td>
          </tr>
        `;
      }).join('');

      // スマホカード描画
      els.mobileCards.innerHTML = NOGIZAKA_SINGLES.map(item => {
        const hintOpen = state.hintsOpen.has(item.num);
        return `
          <div class="bg-white border border-nogi-border rounded-2xl p-3.5 shadow-sm space-y-2.5">
            <div class="flex items-center justify-between border-b border-slate-100 pb-2">
              <div class="flex items-center gap-2">
                <span class="px-2.5 py-0.5 rounded-lg bg-nogi-soft border border-nogi-border text-nogi font-extrabold text-xs">${item.label}</span>
                <span class="text-xs font-bold text-slate-700">シングル</span>
              </div>
              <button type="button" data-hint-num="${item.num}"
                class="hint-toggle-btn px-2.5 py-1 rounded-lg text-[11px] font-bold border transition ${hintOpen ? 'bg-amber-100 border-amber-300 text-amber-800' : 'bg-slate-50 border-slate-200 text-slate-600'}">
                💡 ヒント${hintOpen ? 'を閉じる' : ''}
              </button>
            </div>
            ${showTitle ? buildCellHtml(item, 'title', true) : ''}
            ${showUnder ? buildCellHtml(item, 'under', true) : ''}
          </div>
        `;
      }).join('');

      bindDynamicEvents();
      updateStatsUI();
    }

    /**
     * 次の未回答 input にフォーカスを移動
     */
    function focusNextUnanswered(currentKey) {
      const container = isMobileView() ? els.mobileCards : els.desktopTbody;
      const inputs = Array.from(container.querySelectorAll('input.quiz-input:not(:disabled)'));
      if (inputs.length === 0) return;

      const idx = inputs.findIndex(el => el.dataset.key === currentKey);
      let nextInput = null;
      if (idx >= 0 && idx + 1 < inputs.length) {
        nextInput = inputs[idx + 1];
      } else if (idx === -1) {
        nextInput = inputs[0];
      } else {
        // 末尾まで来たら先頭の未回答欄へ戻る
        nextInput = inputs[0];
      }
      if (nextInput) {
        nextInput.focus();
        nextInput.scrollIntoView({ behavior: 'smooth', block: 'center' });
      }
    }

    /**
     * 1つの入力欄をDOM再描画なしで即座に正解ロックする
     */
    function lockCellAsCorrect(key, item, type) {
      const official = type === 'title' ? item.title : item.under;
      // PC・スマホ両方のラッパーを更新
      document.querySelectorAll(`.cell-wrapper[data-key="${key}"]`).forEach(wrapper => {
        const input = wrapper.querySelector('input.quiz-input');
        if (!input) return;
        input.value = official;
        input.disabled = true;
        input.className = "quiz-input w-full border rounded-xl pl-3 pr-16 py-2 text-sm transition bg-emerald-50 border-emerald-500 text-emerald-900 font-bold animate-pop-success";
        if (!wrapper.querySelector('.text-emerald-600')) {
          const badge = document.createElement('span');
          badge.className = "absolute right-2.5 top-1/2 -translate-y-1/2 text-emerald-600 text-xs font-extrabold pointer-events-none";
          badge.textContent = "✓ 正解";
          input.parentElement.appendChild(badge);
        }
      });
    }

    function bindDynamicEvents() {
      // 入力イベント
      document.querySelectorAll('input.quiz-input').forEach(input => {
        input.addEventListener('input', (e) => {
          const el = e.target;
          const key = el.dataset.key;
          const num = Number(el.dataset.num);
          const type = el.dataset.type;
          state.values[key] = el.value;

          // タイマー開始
          if (el.value.trim().length > 0 && !state.timerRunning) {
            startTimer();
          }

          // 同じキーのもう片方（PC/スマホ）の値も同期
          document.querySelectorAll(`input.quiz-input[data-key="${key}"]`).forEach(other => {
            if (other !== el && other.value !== el.value) other.value = el.value;
          });

          // リアルタイム判定
          if (state.judgeMode === 'realtime' && !state.finished && state.status[key] !== 'correct') {
            const item = NOGIZAKA_SINGLES.find(s => s.num === num);
            if (item && isMatchSong(el.value, item, type)) {
              state.status[key] = 'correct';
              sfx.playCorrect();
              lockCellAsCorrect(key, item, type);
              updateStatsUI();

              const { solved, total } = getCounts();
              if (solved === total) {
                state.finished = true;
                stopTimer();
                sfx.playFanfare();
                openResultModal("🎉 全曲パーフェクト達成！", "完全制覇おめでとうございます！");
              } else {
                // 次の未回答欄へ自動フォーカス移動
                setTimeout(() => focusNextUnanswered(key), 60);
              }
            }
          }
        });

        // Enterキーで次の未回答欄へ
        input.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' && !e.isComposing) {
            e.preventDefault();
            focusNextUnanswered(input.dataset.key);
          }
        });
      });

      // ヒントトグルボタン
      document.querySelectorAll('.hint-toggle-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const num = Number(btn.dataset.hintNum);
          if (state.hintsOpen.has(num)) {
            state.hintsOpen.delete(num);
          } else {
            state.hintsOpen.add(num);
          }
          renderAll();
        });
      });
    }

    /**
     * ============================================================================
     * 8. ボタンイベント（モード・判定切替・一括採点・答え合わせ・リセット）
     * ============================================================================
     */
    function syncControlStyles() {
      els.modeBtns.forEach(btn => {
        const active = btn.dataset.mode === state.mode;
        btn.className = active
          ? "mode-btn active px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition border nogi-gradient text-white border-transparent shadow-sm"
          : "mode-btn px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition border bg-white text-slate-600 border-slate-200 hover:bg-nogi-soft hover:text-nogi";
      });

      els.judgeBtns.forEach(btn => {
        const active = btn.dataset.judge === state.judgeMode;
        btn.className = active
          ? "judge-btn active px-3 py-1.5 rounded-lg text-xs font-bold transition bg-white text-nogi shadow-sm"
          : "judge-btn px-3 py-1.5 rounded-lg text-xs font-bold transition text-slate-500 hover:text-nogi";
      });

      if (state.judgeMode === 'realtime') {
        els.judgeModeDesc.innerHTML = `💡 <strong>リアルタイム判定中：</strong>正しい曲名を入力すると即座に緑色でロックされ、次の未回答欄へ自動でフォーカスが移動します。<kbd class="px-1.5 py-0.5 bg-white border border-slate-300 rounded text-[10px] font-mono">Enter</kbd> キーでも次の未回答欄へ進めます。`;
      } else {
        els.judgeModeDesc.innerHTML = `📝 <strong>一括採点モード中：</strong>各欄に入力したあと、画面右下の<strong>「採点する」</strong>ボタンを押すと正解（緑）・不正解（赤・正答表示）をまとめて判定します。`;
      }
    }

    els.modeBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const nextMode = btn.dataset.mode;
        if (nextMode === state.mode) return;
        state.mode = nextMode;
        syncControlStyles();
        renderAll();
      });
    });

    els.judgeBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const nextJudge = btn.dataset.judge;
        if (nextJudge === state.judgeMode) return;
        state.judgeMode = nextJudge;
        syncControlStyles();
        renderAll();
      });
    });

    // 一括採点実行
    els.btnBatchGrade.addEventListener('click', () => {
      if (state.finished) return;
      stopTimer();
      state.finished = true;
      const active = getActiveKeys();
      active.forEach(({ key, item, type }) => {
        const val = state.values[key] || "";
        if (isMatchSong(val, item, type)) {
          state.status[key] = 'correct';
        } else if (val.trim().length > 0) {
          state.status[key] = 'wrong';
        } else {
          state.status[key] = 'missed';
        }
      });
      renderAll();
      const { solved, total } = getCounts();
      if (solved === total) sfx.playFanfare();
      openResultModal("📊 一括採点結果", solved === total ? "全問正解おめでとうございます！" : "採点が完了しました！");
    });

    // 答え合わせ（ギブアップ）
    els.btnGiveup.addEventListener('click', () => {
      if (state.finished) {
        openResultModal("📊 答え合わせ結果", "現在のスコアです");
        return;
      }
      showModal({
        title: "🏳️ 答え合わせの確認",
        bodyHtml: "<p>タイマーを停止し、未回答・不正解の欄に正しい曲名を表示しますか？</p>",
        buttons: [
          { label: "キャンセル", className: "px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-bold" },
          {
            label: "答えを表示する",
            className: "px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs sm:text-sm font-bold",
            onClick: () => {
              stopTimer();
              state.finished = true;
              const active = getActiveKeys();
              active.forEach(({ key, item, type }) => {
                if (state.status[key] === 'correct') return;
                const val = state.values[key] || "";
                if (isMatchSong(val, item, type)) {
                  state.status[key] = 'correct';
                } else {
                  state.status[key] = val.trim().length > 0 ? 'wrong' : 'missed';
                }
              });
              renderAll();
              openResultModal("📊 答え合わせ結果", "未回答・不正解の曲は赤く表示されています");
            }
          }
        ]
      });
    });

    // リセット
    els.btnReset.addEventListener('click', () => {
      showModal({
        title: "🔄 リセットの確認",
        bodyHtml: "<p>すべての入力内容とタイマーをリセットして最初からやり直しますか？</p>",
        buttons: [
          { label: "キャンセル", className: "px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs sm:text-sm font-bold" },
          {
            label: "リセットする",
            className: "px-4 py-2 rounded-xl nogi-gradient text-white text-xs sm:text-sm font-bold",
            onClick: () => {
              state.values = {};
              state.status = {};
              state.hintsOpen.clear();
              state.finished = false;
              resetTimer();
              renderAll();
              window.scrollTo({ top: 0, behavior: 'smooth' });
            }
          }
        ]
      });
    });

    // 効果音オンオフ
    els.btnSoundToggle.addEventListener('click', () => {
      sfx.enabled = !sfx.enabled;
      els.soundIcon.textContent = sfx.enabled ? "🔊" : "🔇";
      els.soundLabel.textContent = sfx.enabled ? "効果音 ON" : "効果音 OFF";
      if (sfx.enabled) sfx.playCorrect();
    });

    // X共有ボタン
    els.btnHeaderShare.addEventListener('click', openShareModal);
    els.btnFooterShare.addEventListener('click', openShareModal);

    // 初期化
    window.addEventListener('DOMContentLoaded', () => {
      syncControlStyles();
      renderAll();
    });
  </script>
</body>
</html>