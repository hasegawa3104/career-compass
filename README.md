<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Career Compass — 安心して働ける上場企業をあなたに紹介</title>
  <meta name="description" content="口コミ不要。EDINETと厚労省の客観データだけで、あなたに合った上場企業を提案します。">
  <link rel="stylesheet" href="css/style.css">
  <style>
    /* ===== TOP PAGE STYLES ===== */

    /* Hero */
    .hero {
      background: linear-gradient(140deg, var(--color-main) 0%, #2563a8 60%, var(--color-sub) 100%);
      color: #fff;
      padding: 60px 16px 80px;
      text-align: center;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      top: -80px; right: -80px;
      width: 400px; height: 400px;
      background: rgba(255,255,255,0.04);
      border-radius: 50%;
      pointer-events: none;
    }

    .hero__label {
      display: inline-block;
      background: rgba(255,255,255,0.18);
      border: 1px solid rgba(255,255,255,0.3);
      color: rgba(255,255,255,0.9);
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.12em;
      padding: 4px 14px;
      border-radius: 999px;
      margin-bottom: 20px;
      font-family: 'Inter', sans-serif;
    }

    .hero__title {
      font-size: clamp(24px, 6vw, 40px);
      font-weight: 700;
      line-height: 1.3;
      margin-bottom: 16px;
      color: #fff;
    }

    .hero__title .highlight {
      color: var(--color-gold);
    }

    .hero__sub {
      font-size: clamp(14px, 3vw, 17px);
      color: rgba(255,255,255,0.82);
      margin-bottom: 32px;
      line-height: 1.7;
      max-width: 480px;
      margin-left: auto;
      margin-right: auto;
    }

    .hero__cta-group {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }

    .hero__note {
      font-size: 12px;
      color: rgba(255,255,255,0.6);
      margin-top: 8px;
    }

    .hero__stats {
      display: flex;
      justify-content: center;
      gap: 32px;
      margin-top: 48px;
      flex-wrap: wrap;
    }

    .hero__stat {
      text-align: center;
    }

    .hero__stat-num {
      font-family: 'Inter', sans-serif;
      font-size: 28px;
      font-weight: 700;
      color: var(--color-gold);
      line-height: 1;
    }

    .hero__stat-label {
      font-size: 12px;
      color: rgba(255,255,255,0.7);
      margin-top: 4px;
    }

    /* Trust Bar */
    .trust-bar {
      background: var(--color-bg-white);
      border-bottom: 2px solid var(--color-border);
      padding: 18px 16px;
    }

    .trust-bar__inner {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 24px;
      flex-wrap: wrap;
      max-width: 700px;
      margin: 0 auto;
    }

    .trust-item {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      color: var(--color-text-light);
      font-weight: 500;
    }

    .trust-item__icon {
      font-size: 16px;
    }

    /* Features */
    .features-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
    }

    .feature-card {
      background: var(--color-bg-white);
      border: 1.5px solid var(--color-border);
      border-radius: var(--radius-lg);
      padding: 24px;
      display: flex;
      gap: 16px;
      align-items: flex-start;
    }

    .feature-card__icon {
      font-size: 32px;
      flex-shrink: 0;
      width: 52px;
      height: 52px;
      background: var(--color-bg);
      border-radius: var(--radius-md);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .feature-card__title {
      font-size: 15px;
      font-weight: 700;
      color: var(--color-main);
      margin-bottom: 6px;
    }

    .feature-card__text {
      font-size: 13px;
      color: var(--color-text-light);
      line-height: 1.7;
    }

    /* Score Axis Section */
    .axis-section {
      background: var(--color-bg-white);
    }

    .axis-cards {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
    }

    .axis-card {
      border-radius: var(--radius-lg);
      padding: 24px;
      border: 1.5px solid var(--color-border);
    }

    .axis-card--income {
      border-left: 4px solid var(--color-income);
      background: linear-gradient(to right, var(--color-income-bg), var(--color-bg-white));
    }

    .axis-card--stable {
      border-left: 4px solid var(--color-stable);
      background: linear-gradient(to right, var(--color-stable-bg), var(--color-bg-white));
    }

    .axis-card--retain {
      border-left: 4px solid var(--color-retain);
      background: linear-gradient(to right, var(--color-retain-bg), var(--color-bg-white));
    }

    .axis-card__header {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 12px;
    }

    .axis-card__icon {
      font-size: 24px;
    }

    .axis-card__title {
      font-size: 16px;
      font-weight: 700;
    }

    .axis-card--income .axis-card__title { color: var(--color-income); }
    .axis-card--stable .axis-card__title { color: var(--color-stable); }
    .axis-card--retain .axis-card__title { color: var(--color-retain); }

    .axis-card__text {
      font-size: 13px;
      color: var(--color-text-light);
      line-height: 1.7;
      margin-bottom: 12px;
    }

    .axis-card__items {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .axis-tag {
      font-size: 11px;
      padding: 3px 10px;
      border-radius: 999px;
      font-weight: 600;
      background: rgba(0,0,0,0.06);
    }

    .axis-card--income .axis-tag { color: #a06600; }
    .axis-card--stable .axis-tag { color: var(--color-stable); }
    .axis-card--retain .axis-tag { color: var(--color-retain); }

    /* Flow Section */
    .flow-steps {
      display: flex;
      flex-direction: column;
      gap: 0;
      position: relative;
    }

    .flow-step {
      display: flex;
      gap: 16px;
      align-items: flex-start;
      position: relative;
    }

    .flow-step__left {
      display: flex;
      flex-direction: column;
      align-items: center;
      flex-shrink: 0;
      width: 48px;
    }

    .flow-step__num {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: var(--color-main);
      color: #fff;
      font-family: 'Inter', sans-serif;
      font-weight: 700;
      font-size: 16px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .flow-step__line {
      width: 2px;
      flex: 1;
      min-height: 32px;
      background: var(--color-border);
      margin-top: 4px;
    }

    .flow-step__body {
      padding-bottom: 32px;
      flex: 1;
    }

    .flow-step__title {
      font-size: 15px;
      font-weight: 700;
      color: var(--color-main);
      margin-bottom: 4px;
    }

    .flow-step__text {
      font-size: 13px;
      color: var(--color-text-light);
    }

    /* WLB Section */
    .wlb-explain {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .wlb-row {
      display: flex;
      align-items: flex-start;
      gap: 14px;
      background: var(--color-bg-white);
      border: 1.5px solid var(--color-border);
      border-radius: var(--radius-md);
      padding: 16px;
    }

    .wlb-row__badge {
      flex-shrink: 0;
      font-size: 26px;
    }

    .wlb-row__title {
      font-size: 14px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .wlb-row__cond {
      font-size: 12px;
      color: var(--color-text-light);
    }

    /* Bottom CTA */
    .bottom-cta {
      background: linear-gradient(135deg, var(--color-main) 0%, var(--color-sub) 100%);
      text-align: center;
      padding: 64px 16px;
      color: #fff;
    }

    .bottom-cta__title {
      font-size: clamp(18px, 4vw, 26px);
      font-weight: 700;
      margin-bottom: 12px;
    }

    .bottom-cta__sub {
      font-size: 14px;
      color: rgba(255,255,255,0.8);
      margin-bottom: 32px;
    }

    /* Demo Card */
    .demo-company-card {
      background: var(--color-bg-white);
      border: 1.5px solid var(--color-border);
      border-radius: var(--radius-lg);
      padding: 20px;
      max-width: 480px;
      margin: 0 auto 40px;
      text-align: left;
      box-shadow: var(--shadow-md);
    }

    .demo-company-card__header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 12px;
      flex-wrap: wrap;
      gap: 8px;
    }

    .demo-company-card__name {
      font-size: 16px;
      font-weight: 700;
      color: var(--color-main);
    }

    .demo-company-card__industry {
      font-size: 12px;
      color: var(--color-text-light);
      margin-top: 2px;
    }

    .demo-company-card__scores {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    @media (min-width: 600px) {
      .features-grid { grid-template-columns: 1fr 1fr; }
      .axis-cards { grid-template-columns: 1fr 1fr 1fr; }
      .hero__cta-group { flex-direction: row; justify-content: center; }
    }
  </style>
</head>
<body>

  <!-- ===== HEADER ===== -->
  <header class="site-header">
    <div class="site-header__inner">
      <a href="index.html" class="site-logo">
        <div class="site-logo__icon">🧭</div>
        <span class="en">Career Compass</span>
      </a>
      <a href="check.html" class="btn header-cta">
        ⚡ 3分で診断する
      </a>
    </div>
  </header>

  <!-- ===== HERO ===== -->
  <section class="hero">
    <div class="container">
      <p class="hero__label">📊 EDINET × 厚労省 客観データのみ使用</p>
      <h1 class="hero__title">
        安心して働ける<br>
        <span class="highlight">上場企業</span>を<br>あなたに紹介
      </h1>
      <p class="hero__sub">
        口コミは使いません。有価証券報告書と国の公表データだけで、
        あなたの価値観に合った企業をデータで提案します。
      </p>
      <div class="hero__cta-group">
        <a href="check.html" class="btn btn--accent btn--lg">
          🔍 3分でキャリアチェックをはじめる
        </a>
        <a href="results.html" class="btn btn--ghost">
          企業リストを見る →
        </a>
      </div>
      <p class="hero__note">無料・会員登録不要・個人情報の入力なし</p>

      <div class="hero__stats">
        <div class="hero__stat">
          <div class="hero__stat-num en">3,800+</div>
          <div class="hero__stat-label">東証上場企業をカバー</div>
        </div>
        <div class="hero__stat">
          <div class="hero__stat-num en">3</div>
          <div class="hero__stat-label">客観スコアリング軸</div>
        </div>
        <div class="hero__stat">
          <div class="hero__stat-num en">5問</div>
          <div class="hero__stat-label">診断で個別提案</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== TRUST BAR ===== -->
  <div class="trust-bar">
    <div class="trust-bar__inner">
      <div class="trust-item">
        <span class="trust-item__icon">🏛️</span>
        <span>EDINET公開データ使用</span>
      </div>
      <div class="trust-item">
        <span class="trust-item__icon">📋</span>
        <span>厚労省DBと連携</span>
      </div>
      <div class="trust-item">
        <span class="trust-item__icon">🚫</span>
        <span>口コミ・主観データなし</span>
      </div>
      <div class="trust-item">
        <span class="trust-item__icon">🔒</span>
        <span>個人情報不要</span>
      </div>
    </div>
  </div>

  <!-- ===== FEATURES ===== -->
  <section class="section">
    <div class="container">
      <div class="section-heading">
        <span class="section-heading__label">FEATURES</span>
        <h2 class="section-heading__title">Career Compassの3つの特徴</h2>
        <p class="section-heading__sub">従来の就活サービスとは一線を画す、データドリブンな企業選び</p>
      </div>
      <div class="features-grid">
        <div class="feature-card">
          <div class="feature-card__icon">📊</div>
          <div>
            <div class="feature-card__title">客観データのみで評価</div>
            <div class="feature-card__text">
              有価証券報告書（EDINET）と厚生労働省の公表データだけを使用。
              主観的な口コミや評判は一切使いません。
            </div>
          </div>
        </div>
        <div class="feature-card">
          <div class="feature-card__icon">🎯</div>
          <div>
            <div class="feature-card__title">あなたの価値観に合う企業を提案</div>
            <div class="feature-card__text">
              5問の診断で、年収・安定・定着の優先度を分析。
              あなた専用のマッチングスコアで上位20社を紹介します。
            </div>
          </div>
        </div>
        <div class="feature-card">
          <div class="feature-card__icon">🏢</div>
          <div>
            <div class="feature-card__title">東証上場企業約3,800社対象</div>
            <div class="feature-card__text">
              東京証券取引所に上場する全企業が対象。
              大企業だけでなく、働きやすい中堅企業も発見できます。
            </div>
          </div>
        </div>
        <div class="feature-card">
          <div class="feature-card__icon">🏅</div>
          <div>
            <div class="feature-card__title">WLBバッジで一目でわかる</div>
            <div class="feature-card__text">
              残業時間・有給取得率を独自基準で評価し、
              ゴールド／シルバーバッジで働きやすさを可視化します。
            </div>
          </div>
        </div>
        <div class="feature-card">
          <div class="feature-card__icon">📝</div>
          <div>
            <div class="feature-card__title">データがある指標だけ表示</div>
            <div class="feature-card__text">
              開示されていない指標は「データ準備中」と明示。
              曖昧な情報で惑わせません。
            </div>
          </div>
        </div>
        <div class="feature-card">
          <div class="feature-card__icon">⚡</div>
          <div>
            <div class="feature-card__title">無料・3分・登録不要</div>
            <div class="feature-card__text">
              会員登録も個人情報の入力も一切不要。
              今すぐ3分の診断から始められます。
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== 3 AXES ===== -->
  <section class="section axis-section">
    <div class="container">
      <div class="section-heading">
        <span class="section-heading__label">SCORE SYSTEM</span>
        <h2 class="section-heading__title">3軸スコアで企業を客観評価</h2>
        <p class="section-heading__sub">各軸は20〜100点で算出。有価証券報告書と厚労省データを根拠にします。</p>
      </div>
      <div class="axis-cards">
        <div class="axis-card axis-card--income">
          <div class="axis-card__header">
            <span class="axis-card__icon">💰</span>
            <span class="axis-card__title">年収スコア</span>
          </div>
          <p class="axis-card__text">
            EDINETの有価証券報告書から取得した平均年収をベースに7段階で評価。約3,800社全社をカバーします。
          </p>
          <div class="axis-card__items">
            <span class="axis-tag">平均年収</span>
            <span class="axis-tag">年収レンジ</span>
            <span class="axis-tag">平均年齢</span>
          </div>
        </div>
        <div class="axis-card axis-card--stable">
          <div class="axis-card__header">
            <span class="axis-card__icon">🛡️</span>
            <span class="axis-card__title">安定スコア</span>
          </div>
          <p class="axis-card__text">
            財務データ4指標の重み付き評価。潰れにくい企業を客観的に算出します。
          </p>
          <div class="axis-card__items">
            <span class="axis-tag">営業利益率40%</span>
            <span class="axis-tag">従業員数25%</span>
            <span class="axis-tag">自己資本比率20%</span>
            <span class="axis-tag">設立年数15%</span>
          </div>
        </div>
        <div class="axis-card axis-card--retain">
          <div class="axis-card__header">
            <span class="axis-card__icon">🌱</span>
            <span class="axis-card__title">定着スコア</span>
          </div>
          <p class="axis-card__text">
            厚労省DBと連携し、長く働き続けられる環境かどうかを5指標で評価します。
          </p>
          <div class="axis-card__items">
            <span class="axis-tag">平均勤続年数40%</span>
            <span class="axis-tag">男女年数差15%</span>
            <span class="axis-tag">男性育休率15%</span>
            <span class="axis-tag">女性管理職比15%</span>
            <span class="axis-tag">男女賃金格差15%</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== WLB BADGE ===== -->
  <section class="section">
    <div class="container">
      <div class="section-heading">
        <span class="section-heading__label">WLB BADGE</span>
        <h2 class="section-heading__title">WLBバッジで働きやすさを一目確認</h2>
        <p class="section-heading__sub">残業時間・有給取得率の実績データに基づき付与。企業詳細ページで確認できます。</p>
      </div>
      <div class="wlb-explain">
        <div class="wlb-row">
          <div class="wlb-row__badge">🥇</div>
          <div>
            <div class="wlb-row__title" style="color: #B8860B;">ゴールドバッジ</div>
            <div class="wlb-row__cond">月平均残業 <strong>20時間以下</strong> かつ 有給取得率 <strong>70%以上</strong> を両方達成</div>
          </div>
        </div>
        <div class="wlb-row">
          <div class="wlb-row__badge">🥈</div>
          <div>
            <div class="wlb-row__title" style="color: #666;">シルバーバッジ</div>
            <div class="wlb-row__cond">月平均残業 <strong>20時間以下</strong> または 有給取得率 <strong>70%以上</strong> のいずれかを達成</div>
          </div>
        </div>
        <div style="background: var(--color-bg); border: 1.5px solid var(--color-border); border-radius: var(--radius-md); padding: 16px;">
          <p style="font-size: 13px; color: var(--color-text-light);">
            ℹ️ バッジはマッチングスコアの計算には含まれません。データが公表されていない企業にはバッジは表示されません。バッジがない企業が「悪い」という意味ではなく、「データ不明」を意味します。
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== HOW IT WORKS ===== -->
  <section class="section section--alt">
    <div class="container">
      <div class="section-heading">
        <span class="section-heading__label">HOW IT WORKS</span>
        <h2 class="section-heading__title">使い方は3ステップ</h2>
      </div>
      <div class="flow-steps">
        <div class="flow-step">
          <div class="flow-step__left">
            <div class="flow-step__num">1</div>
            <div class="flow-step__line"></div>
          </div>
          <div class="flow-step__body">
            <div class="flow-step__title">⚡ 5問の診断に答える（約3分）</div>
            <div class="flow-step__text">「収入重視？安定重視？定着重視？」の3択×5問。タップで即遷移するスムーズな操作感です。</div>
          </div>
        </div>
        <div class="flow-step">
          <div class="flow-step__left">
            <div class="flow-step__num">2</div>
            <div class="flow-step__line"></div>
          </div>
          <div class="flow-step__body">
            <div class="flow-step__title">🏆 あなた専用TOP20を確認する</div>
            <div class="flow-step__text">診断結果から3軸の重みを自動計算し、マッチングスコア順に上場企業TOP20を表示します。</div>
          </div>
        </div>
        <div class="flow-step">
          <div class="flow-step__left">
            <div class="flow-step__num">3</div>
          </div>
          <div class="flow-step__body" style="padding-bottom: 0;">
            <div class="flow-step__title">🔍 企業詳細でデータを深掘りする</div>
            <div class="flow-step__text">気になる企業をタップすると、年収・財務・定着の詳細データとWLBバッジを確認できます。</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== DEMO CARD ===== -->
  <section class="section">
    <div class="container">
      <div class="section-heading">
        <span class="section-heading__label">SAMPLE</span>
        <h2 class="section-heading__title">こんな企業データが見られます</h2>
        <p class="section-heading__sub">実際の企業カードのサンプルです</p>
      </div>

      <div class="demo-company-card">
        <div class="demo-company-card__header">
          <div>
            <div class="demo-company-card__name">SCSK株式会社</div>
            <div class="demo-company-card__industry">情報・通信 ／ 従業員 7,200名</div>
          </div>
          <div style="display: flex; flex-direction: column; align-items: flex-end; gap: 4px;">
            <div style="font-family: 'Inter', sans-serif; font-size: 11px; color: var(--color-text-mute);">マッチング</div>
            <div style="font-family: 'Inter', sans-serif; font-size: 24px; font-weight: 700; color: var(--color-main);">88<span style="font-size: 14px;">点</span></div>
          </div>
        </div>

        <!-- WLB Badge -->
        <div style="display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap;">
          <span class="wlb-badge wlb-badge--silver">🥈 WLBシルバー</span>
          <span class="axis-badge axis-badge--income">💰 年収 95点</span>
          <span class="axis-badge axis-badge--stable">🛡️ 安定 86点</span>
          <span class="axis-badge axis-badge--retain">🌱 定着 88点</span>
        </div>

        <div class="demo-company-card__scores">
          <div class="score-bar-wrap">
            <div class="score-bar-wrap__label">
              <span>💰 年収スコア</span>
              <span class="score-val en" style="color: var(--color-income);">95</span>
            </div>
            <div class="score-bar-track">
              <div class="score-bar-fill score-bar-fill--income" style="width: 95%"></div>
            </div>
          </div>
          <div class="score-bar-wrap">
            <div class="score-bar-wrap__label">
              <span>🛡️ 安定スコア</span>
              <span class="score-val en" style="color: var(--color-stable);">86</span>
            </div>
            <div class="score-bar-track">
              <div class="score-bar-fill score-bar-fill--stable" style="width: 86%"></div>
            </div>
          </div>
          <div class="score-bar-wrap">
            <div class="score-bar-wrap__label">
              <span>🌱 定着スコア</span>
              <span class="score-val en" style="color: var(--color-retain);">88</span>
            </div>
            <div class="score-bar-track">
              <div class="score-bar-fill score-bar-fill--retain" style="width: 88%"></div>
            </div>
          </div>
        </div>

        <div style="margin-top: 14px; font-size: 12px; color: var(--color-text-mute);">
          平均年収 780万円 ／ 平均勤続 18.1年 ／ 有給取得率 89.5%
        </div>
      </div>

      <div style="text-align: center;">
        <a href="check.html" class="btn btn--accent btn--lg">
          🔍 今すぐ診断して自分の企業を探す
        </a>
        <p style="margin-top: 10px; font-size: 12px; color: var(--color-text-mute);">無料・3分・登録不要</p>
      </div>
    </div>
  </section>

  <!-- ===== FAQ ===== -->
  <section class="section section--alt">
    <div class="container">
      <div class="section-heading">
        <span class="section-heading__label">FAQ</span>
        <h2 class="section-heading__title">よくある質問</h2>
      </div>
      <div style="display: flex; flex-direction: column; gap: 12px;">
        <div style="background: var(--color-bg-white); border: 1.5px solid var(--color-border); border-radius: var(--radius-md); padding: 18px;">
          <div style="font-weight: 700; color: var(--color-main); margin-bottom: 6px;">Q. なぜ口コミを使わないのですか？</div>
          <div style="font-size: 13px; color: var(--color-text-light);">口コミは投稿者の属性や在職期間によって大きく偏ります。Career Compassは「誰が見ても同じ数値」である公表データのみを使うことで、公平な比較を実現しています。</div>
        </div>
        <div style="background: var(--color-bg-white); border: 1.5px solid var(--color-border); border-radius: var(--radius-md); padding: 18px;">
          <div style="font-weight: 700; color: var(--color-main); margin-bottom: 6px;">Q. WLBバッジがない企業は働きにくいですか？</div>
          <div style="font-size: 13px; color: var(--color-text-light);">そうではありません。バッジがない場合、「データが公表されていない」「基準未達」のどちらかです。データ非公表＝悪い企業ではなく、「情報不明」と解釈してください。</div>
        </div>
        <div style="background: var(--color-bg-white); border: 1.5px solid var(--color-border); border-radius: var(--radius-md); padding: 18px;">
          <div style="font-weight: 700; color: var(--color-main); margin-bottom: 6px;">Q. 金融・保険業の安定スコアが低いのはなぜ？</div>
          <div style="font-size: 13px; color: var(--color-text-light);">銀行・保険業は業種の特性上、自己資本比率が他業種より低くなる傾向があります。企業詳細ページに注記を表示しています。将来的には業種別補正を導入予定です。</div>
        </div>
        <div style="background: var(--color-bg-white); border: 1.5px solid var(--color-border); border-radius: var(--radius-md); padding: 18px;">
          <div style="font-weight: 700; color: var(--color-main); margin-bottom: 6px;">Q. データはどのくらいの頻度で更新されますか？</div>
          <div style="font-size: 13px; color: var(--color-text-light);">EDINETの有価証券報告書は年次更新（3月期決算企業は6月頃）に合わせて更新します。厚労省DBは随時公表データを反映します。</div>
        </div>
      </div>
    </div>
  </section>

  <!-- ===== BOTTOM CTA ===== -->
  <section class="bottom-cta">
    <div class="container">
      <h2 class="bottom-cta__title">今すぐ診断する（無料・3分）</h2>
      <p class="bottom-cta__sub">あなたの価値観に合った上場企業TOP20を、客観データで見つけよう</p>
      <a href="check.html" class="btn btn--accent btn--lg">
        🔍 キャリアチェックをはじめる
      </a>
    </div>
  </section>

  <!-- ===== FOOTER ===== -->
  <footer class="site-footer">
    <div class="site-footer__logo">🧭 Career Compass</div>
    <div class="site-footer__links">
      <a href="index.html">ホーム</a>
      <a href="check.html">診断</a>
      <a href="results.html">企業一覧</a>
    </div>
    <p>データ出典：EDINET（金融庁）・女性の活躍推進企業データベース（厚生労働省）</p>
    <p style="margin-top: 6px;">© 2026 Career Compass. All rights reserved.</p>
  </footer>

</body>
</html>
