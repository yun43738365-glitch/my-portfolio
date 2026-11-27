
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BAG+｜法式柔美菱格鍊條托特包</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --main: #a89f91;
      --sub: #d4cfc7;
      --dark: #514c45;
      --bg: #f7f5f1;
      --white: #ffffff;
    }

    body {
      font-family: 'Noto Sans TC', sans-serif;
      background: var(--bg);
      color: var(--dark);
      line-height: 1.8;
    }

    a {
      text-decoration: none;
    }

    .container {
      width: 90%;
      max-width: 1100px;
      margin: auto;
    }

    /* 導覽列 */
    header {
      background: rgba(255,255,255,0.95);
      padding: 18px 0;
      position: sticky;
      top: 0;
      z-index: 10;
      box-shadow: 0 2px 12px rgba(0,0,0,0.04);
    }

    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 25px;
      font-weight: 700;
      letter-spacing: 2px;
    }

    .nav-text {
      font-size: 14px;
      color: #81796e;
    }

    /* 購買按鈕 */
    .lp-btn {
      display: inline-block;
      background: var(--main);
      color: white;
      padding: 13px 30px;
      border-radius: 30px;
      font-weight: 600;
      transition: 0.3s;
    }

    .lp-btn:hover {
      background: #8e8578;
      transform: translateY(-3px);
    }

    .lp-btn-final {
      display: inline-block;
      background: #81796e;
      color: white;
      padding: 16px 42px;
      border-radius: 35px;
      font-size: 17px;
      font-weight: 600;
      transition: 0.3s;
    }

    .lp-btn-final:hover {
      background: #625b52;
      transform: translateY(-3px);
    }

    /* Hero */
    .hero {
      padding: 75px 0;
      background: #f1eee9;
    }

    .hero-content {
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
      gap: 55px;
    }

    .tag {
      display: inline-block;
      background: #e3ded6;
      color: #776f63;
      padding: 6px 16px;
      border-radius: 30px;
      font-size: 13px;
      margin-bottom: 20px;
    }

    .hero h1 {
      font-size: 38px;
      line-height: 1.5;
      margin-bottom: 18px;
    }

    .hero p {
      color: #777168;
      margin-bottom: 25px;
      font-size: 16px;
    }

    .price {
      font-size: 30px;
      color: #9a7761;
      font-weight: 700;
      margin-bottom: 25px;
    }

    .hero-img {
      width: 100%;
      display: block;
      border-radius: 20px;
      box-shadow: 0 12px 30px rgba(0,0,0,0.10);
      object-fit: cover;
    }

    /* 區塊標題 */
    section {
      padding: 75px 0;
    }

    .section-title {
      text-align: center;
      margin-bottom: 40px;
    }

    .section-title h2 {
      font-size: 29px;
      margin-bottom: 8px;
    }

    .section-title p {
      color: #8c857b;
      font-size: 14px;
    }

    /* 商品特色 */
    .features {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .feature-card {
      background: white;
      padding: 35px 25px;
      border-radius: 18px;
      text-align: center;
      box-shadow: 0 5px 20px rgba(0,0,0,0.05);
      transition: 0.3s;
    }

    .feature-card:hover {
      transform: translateY(-5px);
    }

    .feature-icon {
      font-size: 35px;
      margin-bottom: 15px;
    }

    .feature-card h3 {
      font-size: 18px;
      margin-bottom: 12px;
    }

    .feature-card p {
      color: #817b72;
      font-size: 14px;
    }

    /* 社會證明 */
    .trust {
      background: #eae6df;
    }

    .trust-card {
      max-width: 750px;
      margin: auto;
      background: white;
      padding: 40px 30px;
      border-radius: 18px;
      text-align: center;
      box-shadow: 0 5px 20px rgba(0,0,0,0.05);
    }

    .trust-card p {
      font-size: 19px;
      color: #655e54;
      font-weight: 500;
    }

    .trust-icon {
      font-size: 35px;
      margin-bottom: 15px;
    }

    /* 方案與價格 */
    .offer-card {
      max-width: 480px;
      margin: auto;
      padding: 40px 30px;
      border-radius: 20px;
      background: white;
      text-align: center;
      box-shadow: 0 8px 25px rgba(0,0,0,0.07);
    }

    .offer-label {
      display: inline-block;
      background: #e9e3da;
      color: #827665;
      padding: 7px 18px;
      border-radius: 30px;
      font-size: 14px;
      margin-bottom: 20px;
    }

    .offer-card h3 {
      font-size: 21px;
      margin-bottom: 12px;
    }

    .offer-price {
      font-size: 38px;
      font-weight: 700;
      color: #9a7761;
      margin: 12px 0;
    }

    .offer-note {
      color: #8c857b;
      font-size: 14px;
      margin-bottom: 25px;
    }

    /* 最終 CTA */
    .final-cta {
      background: var(--sub);
      text-align: center;
    }

    .final-cta h2 {
      font-size: 29px;
      margin-bottom: 12px;
    }

    .final-cta p {
      color: #6e675e;
      margin-bottom: 25px;
    }

    /* 頁尾 */
    footer {
      background: #514c45;
      color: #e9e5df;
      text-align: center;
      padding: 25px 15px;
      font-size: 13px;
    }

    /* 平板與手機 */
    @media (max-width: 768px) {
      .hero {
        padding: 45px 0;
      }

      .hero-content {
        grid-template-columns: 1fr;
        gap: 30px;
      }

      .hero h1 {
        font-size: 29px;
      }

      .features {
        grid-template-columns: 1fr;
      }

      section {
        padding: 55px 0;
      }

      .section-title h2 {
        font-size: 25px;
      }

      .trust-card p {
        font-size: 16px;
      }

      .final-cta h2 {
        font-size: 24px;
      }

      .nav-text {
        font-size: 12px;
      }
    }
  </style>
</head>

<body>

  <!-- 導覽列 -->
  <header>
    <div class="container navbar">
      <div class="logo">BAG+</div>
      <div class="nav-text">Find Your Everyday Style.</div>
    </div>
  </header>

  <!-- 1. Hero 首屏 -->
  <section class="hero">
    <div class="container hero-content">

      <div>
        <span class="tag">新品限定優惠</span>

        <h1>NT$299 輕鬆入手，<br>穿出法式優雅</h1>

        <p>
          專為年輕女性打造的菱格鍊條托特包，
          百搭設計讓日常穿搭更有質感。
        </p>

        <div class="price">NT$ 299</div>

        <a class="lp-btn"
           href="https://cc5.ocu.edu.tw/wu/shopee_integrated/platform/product_workspace.php?edit=1827"
           target="_blank" rel="noopener">
          立即選購，提升質感
        </a>
      </div>

      <div>
        <img src="hero.jpg"
             alt="BAG+ 法式柔美菱格鍊條托特包"
             class="hero-img">
      </div>

    </div>
  </section>

  <!-- 2. 商品特色 -->
  <section>
    <div class="container">

      <div class="section-title">
        <h2>商品特色</h2>
        <p>簡約設計，讓日常穿搭更有魅力</p>
      </div>

      <div class="features">

        <div class="feature-card">
          <div class="feature-icon">✧</div>
          <h3>經典菱格紋</h3>
          <p>經典菱格紋設計，展現法式優雅氣質。</p>
        </div>

        <div class="feature-card">
          <div class="feature-icon">♡</div>
          <h3>精緻金屬鍊條</h3>
          <p>金屬鍊條肩帶，增添精緻時尚感。</p>
        </div>

        <div class="feature-card">
          <div class="feature-icon">✿</div>
          <h3>日常百搭造型</h3>
          <p>托特包造型，適合日常穿搭。</p>
        </div>

      </div>
    </div>
  </section>

  <!-- 3. 社會證明 -->
  <section class="trust">
    <div class="container">

      <div class="section-title">
        <h2>安心購物承諾</h2>
        <p>用心提供每一次購物體驗</p>
      </div>

      <div class="trust-card">
        <div class="trust-icon">♡</div>
        <p>
          購物更安心！提供完善售後服務，
          讓每一次購物都更有保障。
        </p>
      </div>

    </div>
  </section>

  <!-- 4. 方案與價格 -->
  <section>
    <div class="container">

      <div class="section-title">
        <h2>新品優惠方案</h2>
        <p>喜歡的質感包款，現在就能輕鬆入手</p>
      </div>

      <div class="offer-card">
        <span class="offer-label">新品限定優惠</span>

        <h3>法式柔美菱格鍊條托特包</h3>

        <div class="offer-price">NT$ 299</div>

        <p class="offer-note">
          以優惠價格，為日常穿搭增添優雅質感。
        </p>

        <a class="lp-btn"
           href="https://cc5.ocu.edu.tw/wu/shopee_integrated/platform/product_workspace.php?edit=1827"
           target="_blank" rel="noopener">
          立即選購，提升質感
        </a>
      </div>

    </div>
  </section>

  <!-- 5. 最終 CTA -->
  <section class="final-cta">
    <div class="container">

      <h2>讓日常穿搭，多一點法式優雅</h2>

      <p>
        新品限定優惠 NT$299<br>
        找到屬於自己的質感風格！
      </p>

      <a class="lp-btn-final"
         href="https://cc5.ocu.edu.tw/wu/shopee_integrated/platform/product_workspace.php?edit=1827"
         target="_blank" rel="noopener">
        立即選購，提升質感
      </a>

    </div>
  </section>

  <!-- 頁尾 -->
  <footer>
    <p>BAG+｜質感包包選物店</p>
    <p>讓日常穿搭加分，找到你的質感包款。</p>
    <p>© 2026 BAG+. All Rights Reserved.</p>
  </footer>

</body>
</html>
