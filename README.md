<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Cho Thuê Xe Tự Lái Đà Nẵng – Quảng Thuận Travel | quangthuantravel.com</title>
  <meta name="description" content="Cho thuê xe tự lái Đà Nẵng đời mới 4-5-7 chỗ, xe điện VinFast VF5, VF6, VF7, xe có tài xế 4-29 chỗ & Limousine, đưa đón sân bay, Hội An, Bà Nà Hills, Huế. Hotline: 0905.383.484." />

  <!-- Ảnh thumbnail chia sẻ link website (Open Graph / Twitter Card) lấy từ logo trang web -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://quangthuantravel.com/" />
  <meta property="og:title" content="Cho Thuê Xe Tự Lái Đà Nẵng – Quảng Thuận Travel" />
  <meta property="og:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ & Limousine uy tín tại Đà Nẵng. Địa chỉ: 20 An Thượng 39, Mỹ An, Đà Nẵng. SĐT: 0905.383.484." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w1000" />
  <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w1000" />
  <meta property="og:image:alt" content="Logo Quảng Thuận Travel" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Cho Thuê Xe Tự Lái Đà Nẵng – Quảng Thuận Travel" />
  <meta name="twitter:description" content="Dịch vụ cho thuê xe tự lái & có tài xế chuyên nghiệp tại Đà Nẵng – 0905.383.484." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w1000" />
  <link rel="image_src" href="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w128" />

  <!-- Font Inter chuẩn hiện đại & tương thích tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome 6 Free CDN cho biểu tượng sắc nét -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <script>
    // Cấu hình Tailwind CSS theo tông màu nhận diện thương hiệu Quảng Thuận Travel
    // Dễ dàng chỉnh sửa 2 biến màu primary/accent cho khớp tuyệt đối logo
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brand: {
              DEFAULT: '#0b4f8c', // Xanh dương biển Đà Nẵng chủ đạo
              dark: '#073660',    // Xanh đậm hover / footer
              light: '#e8f1fa',   // Nền xanh nhạt
            },
            accent: {
              DEFAULT: '#f26522', // Cam nhấn du lịch nổi bật (chuẩn badge Flatsome)
              dark: '#d95212',
            },
            sale: '#d9381e',      // Màu đỏ cam badge giảm giá Flatsome
          },
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
        },
      },
    };
  </script>

  <style>
    /* ============================================================
       BIẾN MÀU THƯƠNG HIỆU & RESET CHUẨN CHỐNG TRÀN VIỀN
       (Đặt chung 1 nơi giúp dễ đổi màu và dựng lại trong UX Builder)
       ============================================================ */
    :root {
      --qt-primary: #0b4f8c;
      --qt-primary-dark: #073660;
      --qt-accent: #f26522;
      --qt-sale: #d9381e;
      --qt-text: #222222;
      --qt-muted: #666666;
      --qt-border: #e5e7eb;
      --qt-bg: #f6f8fb;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: var(--qt-text);
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    img {
      max-width: 100%;
    }

    /* Chiều ngang giao diện máy tính bằng 98% màn hình, không lệch phải */
    .qt-container {
      width: 98%;
      max-width: 1920px;
      margin-left: auto;
      margin-right: auto;
      padding-left: 8px;
      padding-right: 8px;
    }

    @media (max-width: 767px) {
      .qt-container {
        width: 100%;
        padding-left: 10px;
        padding-right: 10px;
      }
      /* Chừa khoảng trống dưới cùng trên điện thoại cho thanh liên hệ nổi */
      body {
        padding-bottom: 62px;
      }
    }

    /* ============================================================
       HEADER & THANH DANH MỤC 1 HÀNG CHUẨN FLATSOME
       ============================================================ */
    .qt-nav-list {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 2px 4px;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    .qt-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .qt-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap; /* Không bao giờ ngắt dòng bên trong tên danh mục */
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.015em;
      text-transform: uppercase;
      color: #ffffff;
      padding: 11px 10px;
      text-decoration: none;
      transition: background-color 0.2s ease, color 0.2s ease;
      border-radius: 6px;
    }

    @media (min-width: 1280px) {
      .qt-nav-link {
        font-size: 12.5px;
        padding: 11px 14px;
      }
    }

    .qt-nav-link:hover,
    .qt-nav-item:hover > .qt-nav-link {
      background-color: rgba(255, 255, 255, 0.14);
      color: #ffd9be;
    }

    /* Submenu dropdown mượt mà trên máy tính */
    .qt-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background-color: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 3px solid var(--qt-accent);
      border-radius: 0 0 10px 10px;
      box-shadow: 0 12px 28px rgba(7, 54, 96, 0.14);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: opacity 0.18s ease, transform 0.18s ease, visibility 0.18s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .qt-nav-item:hover .qt-dropdown,
    .qt-nav-item:focus-within .qt-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .qt-dropdown a {
      display: block;
      padding: 9px 14px;
      font-size: 12.5px;
      font-weight: 500;
      color: #333333;
      text-decoration: none;
      white-space: nowrap;
      transition: background-color 0.15s ease, color 0.15s ease, padding-left 0.15s ease;
    }

    .qt-dropdown a:hover {
      background-color: #f0f6fc;
      color: var(--qt-primary);
      padding-left: 18px;
    }

    /* Trên màn hình rộng >= 1024px giữ toàn bộ danh mục gọn 1 hàng */
    @media (min-width: 1024px) {
      .qt-nav-list {
        flex-wrap: nowrap;
      }
    }

    /* ============================================================
       SLIDER BANNER: DESKTOP 1920x1000 | MOBILE 300x250
       Tất cả chữ nằm gọn, nổi bật và cách xa viền banner
       ============================================================ */
    .qt-banner-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: var(--qt-primary-dark);
      /* Tỷ lệ chuẩn máy tính 1920 x 1000 px */
      aspect-ratio: 1920 / 1000;
      max-height: 780px; /* Tránh quá cao trên màn hình siêu rộng 2K/4K mà vẫn giữ 2 slide bằng nhau */
    }

    @media (min-width: 1600px) {
      .qt-banner-wrapper {
        max-height: 1000px;
      }
    }

    /* Tỷ lệ chuẩn điện thoại 300 x 250 px */
    @media (max-width: 767px) {
      .qt-banner-wrapper {
        aspect-ratio: 300 / 250;
        max-height: none;
      }
    }

    .qt-slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease, visibility 0.65s ease;
      display: flex;
      align-items: center;
    }

    .qt-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    .qt-slide-bg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
    }

    .qt-slide-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(
        105deg,
        rgba(7, 42, 78, 0.90) 0%,
        rgba(11, 79, 140, 0.78) 52%,
        rgba(7, 42, 78, 0.35) 100%
      );
      z-index: 1;
    }

    /* Vùng an toàn chữ cách xa viền ảnh banner trên mọi thiết bị */
    .qt-slide-content {
      position: relative;
      z-index: 2;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 6% 9%; /* Cách xa cả 4 cạnh */
    }

    @media (max-width: 767px) {
      .qt-slide-content {
        padding: 18px 28px 34px 28px; /* Cách xa viền trên/dưới/trái/phải trong khung 300x250 */
      }
      .qt-slide-overlay {
        background: linear-gradient(
          135deg,
          rgba(7, 42, 78, 0.92) 0%,
          rgba(11, 79, 140, 0.80) 65%,
          rgba(7, 42, 78, 0.58) 100%
        );
      }
    }

    /* ============================================================
       TIÊU ĐỀ SECTION & CARD SẢN PHẨM CHUẨN FLATSOME
       ============================================================ */
    .qt-section-title-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      border-bottom: 2px solid #e5e7eb;
      padding-bottom: 8px;
      margin-bottom: 16px;
    }

    .qt-section-title {
      position: relative;
      font-size: 16px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--qt-primary);
      margin: 0;
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .qt-section-title {
        font-size: 19px;
      }
    }

    .qt-section-title::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 64px;
      height: 2px;
      background-color: var(--qt-accent);
    }

    .qt-section-title-center {
      text-align: center;
      position: relative;
      padding-bottom: 10px;
      margin-bottom: 20px;
    }

    .qt-section-title-center::after {
      content: '';
      position: absolute;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 60px;
      height: 3px;
      background-color: var(--qt-accent);
      border-radius: 2px;
    }

    /* Card sản phẩm chuẩn Flatsome */
    .qt-product-card {
      position: relative;
      display: flex;
      flex-direction: column;
      background-color: #ffffff;
      border: 1px solid #e8ecf1;
      border-radius: 10px;
      overflow: hidden;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
      min-width: 0;
    }

    .qt-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(11, 79, 140, 0.10);
      border-color: #cbd8e6;
    }

    /* Nhãn % giảm giá đặt góc trái bên trên chuẩn Flatsome */
    .qt-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: var(--qt-sale);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      line-height: 1;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(217, 56, 30, 0.35);
      pointer-events: none;
    }

    @media (max-width: 480px) {
      .qt-sale-badge {
        width: 34px;
        height: 34px;
        font-size: 10px;
        top: 6px;
        left: 6px;
      }
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không mất chữ */
    .qt-product-title {
      font-size: 12px;
      font-weight: 600;
      line-height: 1.4;
      color: #222222;
      margin: 0;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 768px) {
      .qt-product-title {
        font-size: 13px;
      }
    }

    .qt-product-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #f3f6fa;
      overflow: hidden;
      cursor: pointer;
    }

    .qt-product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.35s ease;
    }

    .qt-product-card:hover .qt-product-img-wrap img {
      transform: scale(1.04);
    }

    /* Hiệu ứng nút Hotline nổi trên desktop */
    @keyframes qtPulseRing {
      0% { transform: scale(0.95); opacity: 0.7; }
      70% { transform: scale(1.38); opacity: 0; }
      100% { transform: scale(1.38); opacity: 0; }
    }

    .qt-pulse-ring::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: inherit;
      z-index: -1;
      animation: qtPulseRing 1.9s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
    }

    /* Scrollbar gọn cho bảng trên mobile */
    .qt-scroll-x {
      overflow-x: auto;
      -webkit-overflow-scrolling: touch;
    }

    /* Nút lọc active */
    .qt-tab-btn.active {
      background-color: var(--qt-primary);
      color: #ffffff;
      border-color: var(--qt-primary);
    }

    /* Tránh nhảy layout khi khóa cuộn modal/drawer */
    body.qt-no-scroll {
      overflow: hidden;
    }
  </style>
</head>

<body class="bg-white text-gray-800">

  <!-- ============================================================
       HEADER 2 HÀNG CHUẨN FLATSOME (KHÔNG ĐỂ NÚT GỌI NGAY TRÊN HEADER)
       Hàng 1: Logo gọn nhỏ | Thanh tìm kiếm | Giỏ xe
       Hàng 2: Thanh danh mục nằm gọn 1 hàng trên máy tính
       ============================================================ -->
  <header id="site-header" class="sticky top-0 z-50 bg-white shadow-sm w-full">
    <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
    <div class="border-b border-gray-100">
      <div class="qt-container py-2 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 shrink-0 min-w-0">
          <button
            id="mobile-menu-btn"
            type="button"
            aria-label="Mở danh mục"
            class="lg:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-brand hover:bg-brand-light transition"
          >
            <i class="fa-solid fa-bars text-lg"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 no-underline shrink-0" title="Quảng Thuận Travel">
            <img
              id="header-logo"
              src="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w300"
              alt="Logo Quảng Thuận Travel"
              class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] sm:max-w-[130px] object-contain rounded"
              onerror="handleDriveImgError(this, '1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap', 'QT+Travel')"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-[13px] md:text-[15px] font-extrabold tracking-tight text-brand uppercase whitespace-nowrap">
                Quảng Thuận Travel
              </span>
              <span class="text-[10.5px] font-medium text-gray-500 whitespace-nowrap">
                quangthuantravel.com
              </span>
            </div>
          </a>
        </div>

        <!-- Thanh tìm kiếm -->
        <form id="header-search-form" class="flex-1 max-w-xl min-w-0" onsubmit="return handleSearchSubmit(event)">
          <div class="relative flex items-center w-full">
            <input
              id="search-input"
              type="text"
              placeholder="Tìm xe Vios, Carnival, VF5, Hội An..."
              autocomplete="off"
              class="w-full h-9 sm:h-10 pl-3 pr-10 text-[12.5px] sm:text-[13px] bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand text-white hover:bg-brand-dark flex items-center justify-center transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng / Danh sách xe đang chọn (KHÔNG đặt nút Gọi ngay ở header) -->
        <button
          id="open-cart-btn"
          type="button"
          class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full bg-brand-light text-brand border border-brand/20 hover:bg-brand hover:text-white transition shrink-0"
          aria-label="Mở giỏ chọn xe"
        >
          <i class="fa-solid fa-bag-shopping text-sm sm:text-base"></i>
          <span class="hidden md:inline text-[12.5px] font-semibold whitespace-nowrap">Giỏ xe</span>
          <span
            id="cart-count-badge"
            class="min-w-[20px] h-5 px-1 rounded-full bg-accent text-white text-[11px] font-bold flex items-center justify-center"
          >0</span>
        </button>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh danh mục ngang chuẩn Flatsome trên máy tính -->
    <nav class="hidden lg:block bg-brand w-full" aria-label="Menu chính">
      <div class="qt-container">
        <ul class="qt-nav-list">
          <li class="qt-nav-item">
            <a href="#trang-chu" class="qt-nav-link">Trang chủ</a>
          </li>
          <li class="qt-nav-item">
            <a href="#gioi-thieu" class="qt-nav-link">Giới thiệu</a>
          </li>

          <!-- Submenu: Thuê xe tự lái -->
          <li class="qt-nav-item">
            <a href="#xe-4-cho" class="qt-nav-link">
              Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <div class="qt-dropdown">
              <a href="#xe-4-cho">Thuê xe 4 chỗ tự lái</a>
              <a href="#xe-5-cho">Thuê xe 5 chỗ tự lái</a>
              <a href="#xe-7-cho">Thuê xe 7 chỗ tự lái</a>
              <a href="#xe-dien">Thuê xe điện (VinFast VF5, VF6, VF7)</a>
              <a href="#xe-so-san-tu-dong" onclick="activateTransmissionFilter('all')">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>

          <!-- Submenu: Thuê xe có tài xế -->
          <li class="qt-nav-item">
            <a href="#xe-co-tai" class="qt-nav-link">
              Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <div class="qt-dropdown">
              <a href="#xe-co-tai" onclick="highlightItem('tai-4cho')">Thuê xe 4 chỗ có tài</a>
              <a href="#xe-co-tai" onclick="highlightItem('tai-7cho')">Thuê xe 7 chỗ có tài</a>
              <a href="#xe-co-tai" onclick="highlightItem('tai-16cho')">Thuê xe 16 chỗ</a>
              <a href="#xe-co-tai" onclick="highlightItem('tai-29cho')">Thuê xe 29 chỗ</a>
              <a href="#xe-co-tai" onclick="highlightItem('tai-limo')">Thuê xe Limousine cao cấp</a>
            </div>
          </li>

          <!-- Submenu: Dịch vụ & Tuyến điểm -->
          <li class="qt-nav-item">
            <a href="#dich-vu-tuyen-diem" class="qt-nav-link">
              Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <div class="qt-dropdown">
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-sanbay')">Đưa đón sân bay Đà Nẵng</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-hoian')">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-bana')">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-hue')">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-cuoi')">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-thang')">Thuê xe theo tháng</a>
            </div>
          </li>

          <li class="qt-nav-item">
            <a href="#bang-gia" class="qt-nav-link">Bảng giá</a>
          </li>
          <li class="qt-nav-item">
            <a href="#tin-tuc" class="qt-nav-link">Tin tức</a>
          </li>
          <li class="qt-nav-item">
            <a href="#lien-he" class="qt-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- ============================================================
       MENU TRƯỢT MOBILE (ĐIỆN THOẠI & TABLET)
       ============================================================ -->
  <div id="mobile-drawer-backdrop" class="fixed inset-0 bg-black/50 z-50 hidden lg:hidden"></div>
  <aside
    id="mobile-drawer"
    class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-250 lg:hidden flex flex-col"
    aria-label="Menu di động"
  >
    <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
      <div class="flex items-center gap-2 min-w-0">
        <img
          src="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w160"
          alt="Logo"
          class="h-8 w-auto bg-white rounded p-0.5 object-contain"
          onerror="handleDriveImgError(this, '1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap', 'QT')"
        />
        <span class="font-bold text-sm truncate">Quảng Thuận Travel</span>
      </div>
      <button id="close-mobile-menu-btn" type="button" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center" aria-label="Đóng menu">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-[13.5px]">
      <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Trang chủ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Giới thiệu</a>

      <!-- Accordion: Thuê xe tự lái -->
      <div>
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
        </button>
        <div class="hidden bg-gray-50 divide-y divide-gray-100">
          <a href="#xe-4-cho" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 4 chỗ tự lái</a>
          <a href="#xe-5-cho" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 5 chỗ tự lái</a>
          <a href="#xe-7-cho" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 7 chỗ tự lái</a>
          <a href="#xe-dien" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe điện (VinFast VF5, VF6, VF7)</a>
          <a href="#xe-so-san-tu-dong" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion: Thuê xe có tài xế -->
      <div>
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
        </button>
        <div class="hidden bg-gray-50 divide-y divide-gray-100">
          <a href="#xe-co-tai" onclick="highlightItem('tai-4cho')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 4 chỗ có tài</a>
          <a href="#xe-co-tai" onclick="highlightItem('tai-7cho')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 7 chỗ có tài</a>
          <a href="#xe-co-tai" onclick="highlightItem('tai-16cho')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 16 chỗ</a>
          <a href="#xe-co-tai" onclick="highlightItem('tai-29cho')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe 29 chỗ</a>
          <a href="#xe-co-tai" onclick="highlightItem('tai-limo')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion: Dịch vụ & Tuyến điểm -->
      <div>
        <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-gray-400 transition-transform"></i>
        </button>
        <div class="hidden bg-gray-50 divide-y divide-gray-100">
          <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-sanbay')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-hoian')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-bana')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-hue')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-cuoi')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" onclick="highlightItem('dv-thang')" class="mobile-nav-link block pl-7 pr-4 py-2.5 text-gray-700">Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Bảng giá</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-3 font-semibold text-gray-800 hover:bg-brand-light">Liên hệ</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-[12px] text-gray-600 space-y-1">
      <p class="font-semibold text-brand"><i class="fa-solid fa-phone mr-1.5"></i>0905.383.484</p>
      <p><i class="fa-solid fa-location-dot mr-1.5 text-accent"></i>20 An Thượng 39, Mỹ An, Đà Nẵng</p>
    </div>
  </aside>

  <!-- ============================================================
       MAIN CONTENT
       ============================================================ -->
  <main id="trang-chu" class="w-full">

    <!-- 1. HERO BANNER SLIDER TỰ TRƯỢT 3 GIÂY (1920x1000 PC | 300x250 Mobile) -->
    <section aria-label="Banner nổi bật" class="w-full bg-brand-dark">
      <div class="qt-container !px-0 sm:!px-2 py-0 sm:py-3">
        <div id="hero-slider" class="qt-banner-wrapper sm:rounded-xl shadow-md">

          <!-- Slide 1 -->
          <div class="qt-slide active" data-slide="0">
            <img
              src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
              alt="Thuê xe tự lái Đà Nẵng đời mới – Quảng Thuận Travel"
              class="qt-slide-bg"
              onerror="handleDriveImgError(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'Quang+Thuan+Travel')"
            />
            <div class="qt-slide-overlay"></div>
            <div class="qt-slide-content">
              <div class="max-w-3xl text-white">
                <p class="text-[11px] sm:text-sm md:text-base font-semibold uppercase tracking-widest text-orange-300 mb-1.5 sm:mb-3">
                  Quảng Thuận Travel · Đà Nẵng
                </p>
                <h1 class="text-[19px] sm:text-3xl md:text-5xl lg:text-[54px] font-extrabold leading-[1.18] tracking-tight drop-shadow-md mb-2 sm:mb-4">
                  Cho Thuê Xe Tự Lái<br class="hidden sm:inline" />
                  Đời Mới Giá Tốt 24/7
                </h1>
                <p class="text-[11.5px] sm:text-sm md:text-lg text-blue-50 leading-relaxed max-w-2xl mb-3 sm:mb-7">
                  Đầy đủ xe 4 – 5 – 7 chỗ số tự động &amp; số sàn. Giao xe nhanh tại sân bay Đà Nẵng, khách sạn Mỹ Khê và trung tâm thành phố.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a
                    href="#xe-4-cho"
                    class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-accent hover:bg-accent-dark text-white text-[11.5px] sm:text-sm font-bold shadow-lg transition whitespace-nowrap"
                  >
                    Xem Đội Xe Ngay
                  </a>
                  <a
                    href="#form-bao-gia"
                    class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/50 text-[11.5px] sm:text-sm font-semibold backdrop-blur-sm transition whitespace-nowrap"
                  >
                    Nhận Báo Giá Nhanh
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Slide 2 -->
          <div class="qt-slide" data-slide="1">
            <img
              src="https://drive.google.com/thumbnail?id=1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM&sz=w1600"
              alt="Thuê xe điện VinFast và xe du lịch có tài xế Đà Nẵng"
              class="qt-slide-bg"
              onerror="handleDriveImgError(this, '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM', 'Xe+Dien+VinFast+Da+Nang')"
            />
            <div class="qt-slide-overlay"></div>
            <div class="qt-slide-content">
              <div class="max-w-3xl text-white">
                <p class="text-[11px] sm:text-sm md:text-base font-semibold uppercase tracking-widest text-orange-300 mb-1.5 sm:mb-3">
                  Tiết Kiệm · Êm Ái · Đúng Giờ
                </p>
                <h2 class="text-[19px] sm:text-3xl md:text-5xl lg:text-[54px] font-extrabold leading-[1.18] tracking-tight drop-shadow-md mb-2 sm:mb-4">
                  Xe Điện VinFast &amp;<br class="hidden sm:inline" />
                  Thuê Xe Có Tài Xế Trọn Gói
                </h2>
                <p class="text-[11.5px] sm:text-sm md:text-lg text-blue-50 leading-relaxed max-w-2xl mb-3 sm:mb-7">
                  VF5, VF6, VF7 sạch đẹp cùng đội xe 4 – 29 chỗ &amp; Limousine đi Hội An, Bà Nà Hills, Huế, Cù Lao Chàm và đưa đón sân bay.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a
                    href="#xe-dien"
                    class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-accent hover:bg-accent-dark text-white text-[11.5px] sm:text-sm font-bold shadow-lg transition whitespace-nowrap"
                  >
                    Xem Xe Điện VinFast
                  </a>
                  <a
                    href="#dich-vu-tuyen-diem"
                    class="inline-flex items-center justify-center px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/50 text-[11.5px] sm:text-sm font-semibold backdrop-blur-sm transition whitespace-nowrap"
                  >
                    Xem Tuyến Du Lịch
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển slide trái/phải -->
          <button
            id="slider-prev"
            type="button"
            aria-label="Banner trước"
            class="absolute left-2 sm:left-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left text-xs sm:text-sm"></i>
          </button>
          <button
            id="slider-next"
            type="button"
            aria-label="Banner tiếp theo"
            class="absolute right-2 sm:right-4 top-1/2 -translate-y-1/2 z-10 w-8 h-8 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right text-xs sm:text-sm"></i>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2.5 sm:bottom-5 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
            <button type="button" class="slider-dot w-7 h-2 rounded-full bg-accent transition-all" data-dot="0" aria-label="Slide 1"></button>
            <button type="button" class="slider-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all" data-dot="1" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- KHU VỰC KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) -->
    <section id="search-results-section" class="hidden w-full py-6 bg-brand-light/60 border-b border-blue-100">
      <div class="qt-container">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <h2 id="search-results-heading" class="text-base sm:text-lg font-bold text-brand">Kết quả tìm kiếm</h2>
          <button
            type="button"
            onclick="clearSearch()"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-gray-300 text-xs font-semibold text-gray-700 hover:bg-gray-100 transition"
          >
            <i class="fa-solid fa-xmark"></i> Xóa tìm kiếm
          </button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        <div id="search-empty-msg" class="hidden bg-white rounded-xl p-6 text-center text-sm text-gray-600 border border-gray-200">
          Không tìm thấy dòng xe hoặc dịch vụ phù hợp. Quý khách vui lòng thử từ khóa khác hoặc gọi <strong>0905.383.484</strong>.
        </div>
      </div>
    </section>

    <!-- 2. DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, ĐẸP TRÊN PC & MOBILE) -->
    <section class="w-full py-5 sm:py-7 bg-[#f6f8fb] border-b border-gray-100">
      <div class="qt-container">
        <div class="grid grid-cols-4 lg:grid-cols-8 gap-2 sm:gap-3">
          <a href="#xe-4-cho" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-car-side text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Xe 4 chỗ tự lái</span>
          </a>
          <a href="#xe-5-cho" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-car text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Xe 5 chỗ gầm cao</span>
          </a>
          <a href="#xe-7-cho" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-van-shuttle text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Xe 7 chỗ gia đình</span>
          </a>
          <a href="#xe-dien" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-bolt text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Xe điện VinFast</span>
          </a>
          <a href="#xe-so-san-tu-dong" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-gear text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Số sàn / Tự động</span>
          </a>
          <a href="#xe-co-tai" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-user-tie text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Thuê xe có tài xế</span>
          </a>
          <a href="#dich-vu-tuyen-diem" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-plane-arrival text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Đón sân bay</span>
          </a>
          <a href="#bang-gia" class="group flex flex-col items-center justify-center p-2.5 sm:p-3 bg-white border border-gray-200 rounded-xl hover:border-brand hover:shadow-sm transition text-center">
            <span class="w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-light text-brand flex items-center justify-center mb-1.5 group-hover:bg-brand group-hover:text-white transition">
              <i class="fa-solid fa-table-list text-sm"></i>
            </span>
            <span class="text-[11px] sm:text-[12px] font-semibold text-gray-800 leading-tight">Bảng giá thuê xe</span>
          </a>
        </div>
      </div>
    </section>

    <!-- 3. THUÊ XE 4 CHỖ TỰ LÁI -->
    <section id="xe-4-cho" class="w-full py-7 sm:py-10">
      <div class="qt-container">
        <div class="qt-section-title-wrap">
          <h2 class="qt-section-title">Thuê Xe 4 Chỗ Tự Lái</h2>
          <a href="#form-bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand hover:text-accent whitespace-nowrap">
            Tư vấn nhanh <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-xe-4-cho" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- 4. THUÊ XE 5 CHỖ TỰ LÁI -->
    <section id="xe-5-cho" class="w-full py-7 sm:py-10 bg-[#f6f8fb]">
      <div class="qt-container">
        <div class="qt-section-title-wrap">
          <h2 class="qt-section-title">Thuê Xe 5 Chỗ Tự Lái</h2>
          <a href="#form-bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand hover:text-accent whitespace-nowrap">
            Tư vấn nhanh <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-xe-5-cho" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- 5. THUÊ XE 7 CHỖ TỰ LÁI -->
    <section id="xe-7-cho" class="w-full py-7 sm:py-10">
      <div class="qt-container">
        <div class="qt-section-title-wrap">
          <h2 class="qt-section-title">Thuê Xe 7 Chỗ Tự Lái</h2>
          <a href="#form-bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand hover:text-accent whitespace-nowrap">
            Tư vấn nhanh <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-xe-7-cho" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- 6. THUÊ XE ĐIỆN VINFAST (VF5, VF6, VF7) -->
    <section id="xe-dien" class="w-full py-7 sm:py-10 bg-[#f6f8fb]">
      <div class="qt-container">
        <div class="qt-section-title-wrap">
          <h2 class="qt-section-title">Thuê Xe Điện VinFast</h2>
          <a href="#form-bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand hover:text-accent whitespace-nowrap">
            Đặt VF5 / VF6 / VF7 / VF8 <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4"></div>
        <p class="mt-3 text-[12px] sm:text-[13px] text-gray-600">
          Ngoài VinFast VF5, VF6, VF7 có sẵn tại bãi, Quảng Thuận Travel còn nhận điều phối dòng <strong>VinFast VF8</strong> theo lịch hẹn trước qua Hotline <strong>0905.383.484</strong>.
        </p>
      </div>
    </section>

    <!-- 7. BỘ LỌC THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG -->
    <section id="xe-so-san-tu-dong" class="w-full py-7 sm:py-9 border-y border-gray-200 bg-white">
      <div class="qt-container">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3 mb-5">
          <div>
            <h2 class="text-[16px] sm:text-[19px] font-bold uppercase text-brand">Thuê Xe Số Sàn / Số Tự Động</h2>
            <p class="text-[12px] sm:text-[13px] text-gray-600 mt-0.5">Chọn nhanh loại hộp số phù hợp thói quen lái xe của bạn</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button type="button" data-trans="all" class="qt-tab-btn trans-filter-btn active px-3.5 py-2 rounded-lg border border-gray-300 text-[12px] sm:text-[13px] font-semibold transition">
              Tất cả xe tự lái
            </button>
            <button type="button" data-trans="AT" class="qt-tab-btn trans-filter-btn px-3.5 py-2 rounded-lg border border-gray-300 text-[12px] sm:text-[13px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">
              Số tự động (AT)
            </button>
            <button type="button" data-trans="MT" class="qt-tab-btn trans-filter-btn px-3.5 py-2 rounded-lg border border-gray-300 text-[12px] sm:text-[13px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">
              Tùy chọn số sàn (MT)
            </button>
          </div>
        </div>
        <div id="grid-transmission" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- 8. THUÊ XE CÓ TÀI XẾ -->
    <section id="xe-co-tai" class="w-full py-7 sm:py-10 bg-[#f6f8fb]">
      <div class="qt-container">
        <div class="qt-section-title-wrap">
          <h2 class="qt-section-title">Thuê Xe Có Tài Xế</h2>
          <a href="#form-bao-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand hover:text-accent whitespace-nowrap">
            Yêu cầu lịch trình <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-xe-co-tai" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- 9. DỊCH VỤ & TUYẾN ĐIỂM -->
    <section id="dich-vu-tuyen-diem" class="w-full py-7 sm:py-10">
      <div class="qt-container">
        <div class="qt-section-title-wrap">
          <h2 class="qt-section-title">Dịch Vụ &amp; Tuyến Điểm</h2>
          <a href="#bang-gia" class="text-[12px] sm:text-[13px] font-semibold text-brand hover:text-accent whitespace-nowrap">
            Xem bảng giá <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-dich-vu" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- 10. BẢNG GIÁ THUÊ XE THAM KHẢO -->
    <section id="bang-gia" class="w-full py-7 sm:py-10 bg-[#f6f8fb]">
      <div class="qt-container">
        <h2 class="qt-section-title-center text-[18px] sm:text-[22px] font-bold uppercase text-brand">
          Bảng Giá Cho Thuê Xe Đà Nẵng
        </h2>

        <!-- Tabs chuyển bảng giá -->
        <div class="flex flex-wrap items-center justify-center gap-2 mb-5">
          <button type="button" data-price-tab="tu-lai" class="qt-tab-btn price-tab-btn active px-4 py-2 rounded-lg border border-gray-300 text-[12.5px] sm:text-[13px] font-semibold transition">
            Xe 4-5-7 chỗ tự lái
          </button>
          <button type="button" data-price-tab="xe-dien" class="qt-tab-btn price-tab-btn px-4 py-2 rounded-lg border border-gray-300 text-[12.5px] sm:text-[13px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">
            Xe điện VinFast
          </button>
          <button type="button" data-price-tab="co-tai" class="qt-tab-btn price-tab-btn px-4 py-2 rounded-lg border border-gray-300 text-[12.5px] sm:text-[13px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">
            Có tài xế &amp; Tuyến điểm
          </button>
        </div>

        <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
          <div id="price-table-content" class="qt-scroll-x"></div>
        </div>
        <p class="text-[12px] text-gray-500 mt-3 text-center">
          * Giá ưu đãi áp dụng cho ngày thường. Cuối tuần / Lễ Tết có thể điều chỉnh nhẹ. Đã hỗ trợ giao nhận xe nội thành Đà Nẵng theo thỏa thuận. Liên hệ <strong>0905.383.484</strong> để nhận báo giá chính xác.
        </p>
      </div>
    </section>

    <!-- 11. GIỚI THIỆU QUẢNG THUẬN TRAVEL -->
    <section id="gioi-thieu" class="w-full py-8 sm:py-12">
      <div class="qt-container">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 sm:gap-8 items-center">
          <div class="space-y-4">
            <h2 class="text-[19px] sm:text-[24px] font-extrabold text-brand uppercase leading-tight">
              Giới Thiệu Quảng Thuận Travel
            </h2>
            <p class="text-[13.5px] sm:text-[14.5px] text-gray-700 leading-relaxed">
              <strong>Quảng Thuận Travel</strong> (website: <strong>quangthuantravel.com</strong>) là đơn vị chuyên cho thuê xe ô tô tự lái, xe điện VinFast và xe du lịch có tài xế uy tín tại Đà Nẵng. Với trụ sở tại <strong>20 An Thượng 39, Mỹ An, Đà Nẵng</strong>, chúng tôi phục vụ nhanh chóng du khách tham quan, công tác và cư dân địa phương suốt 24/7.
            </p>
            <p class="text-[13.5px] sm:text-[14.5px] text-gray-700 leading-relaxed">
              Mọi dòng xe từ 4 chỗ, 5 chỗ, 7 chỗ đến 16 chỗ, 29 chỗ và Limousine đều được bảo dưỡng định kỳ, vệ sinh sạch sẽ trước mỗi chuyến giao xe. Thủ tục thuê xe gọn nhẹ chỉ cần CCCD/Hộ chiếu và Giấy phép lái xe hợp lệ.
            </p>

            <div class="grid grid-cols-2 gap-3 pt-2">
              <div class="p-3.5 rounded-xl bg-brand-light/70 border border-blue-100">
                <p class="font-bold text-brand text-[13px] mb-1"><i class="fa-solid fa-circle-check text-accent mr-1.5"></i>Xe đời mới 2019–2025</p>
                <p class="text-[12px] text-gray-600">Nội thất sạch sẽ, điều hòa mát sâu, kiểm tra kỹ thuật trước khi giao.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light/70 border border-blue-100">
                <p class="font-bold text-brand text-[13px] mb-1"><i class="fa-solid fa-clock text-accent mr-1.5"></i>Giao nhận tận nơi 24/7</p>
                <p class="text-[12px] text-gray-600">Hỗ trợ sân bay Đà Nẵng, khách sạn, ga tàu và khu vực Mỹ An – Mỹ Khê.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light/70 border border-blue-100">
                <p class="font-bold text-brand text-[13px] mb-1"><i class="fa-solid fa-file-signature text-accent mr-1.5"></i>Thủ tục đơn giản</p>
                <p class="text-[12px] text-gray-600">Hợp đồng rõ ràng, hỗ trợ xác nhận lịch đặt xe nhanh qua Zalo.</p>
              </div>
              <div class="p-3.5 rounded-xl bg-brand-light/70 border border-blue-100">
                <p class="font-bold text-brand text-[13px] mb-1"><i class="fa-solid fa-tag text-accent mr-1.5"></i>Giá cả minh bạch</p>
                <p class="text-[12px] text-gray-600">Báo giá trước chuyến đi, ưu đãi hấp dẫn khi thuê nhiều ngày hoặc theo tháng.</p>
              </div>
            </div>
          </div>

          <div class="rounded-2xl overflow-hidden border border-gray-200 shadow-sm bg-gray-100 aspect-[16/10]">
            <img
              src="https://drive.google.com/thumbnail?id=1cK8uMNucSxTTQaeBliWThdlksb9C5o05&sz=w1000"
              alt="Đội xe Quảng Thuận Travel Đà Nẵng"
              class="w-full h-full object-cover"
              onerror="handleDriveImgError(this, '1cK8uMNucSxTTQaeBliWThdlksb9C5o05', 'Quang+Thuan+Travel')"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- 12. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
    <section id="form-bao-gia" class="w-full py-8 sm:py-12 bg-brand">
      <div class="qt-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5 text-white space-y-3">
            <h2 class="text-[20px] sm:text-[26px] font-extrabold uppercase leading-tight">
              Gửi Yêu Cầu &amp; Nhận Báo Giá Nhanh
            </h2>
            <p class="text-[13.5px] sm:text-[14.5px] text-blue-100 leading-relaxed">
              Quý khách chọn dòng xe, ngày nhận – trả xe và điểm giao nhận. Đội ngũ điều phối Quảng Thuận Travel sẽ kiểm tra xe trống và phản hồi báo giá chi tiết trong vài phút.
            </p>
            <div class="space-y-2 pt-2 text-[13.5px] text-blue-50">
              <p><i class="fa-solid fa-phone text-orange-300 w-5"></i>Hotline / Zalo: <strong>0905.383.484</strong></p>
              <p><i class="fa-solid fa-location-dot text-orange-300 w-5"></i>20 An Thượng 39, Mỹ An, Đà Nẵng</p>
              <p><i class="fa-solid fa-globe text-orange-300 w-5"></i>quangthuantravel.com</p>
            </div>
          </div>

          <div class="lg:col-span-7 bg-white rounded-2xl p-5 sm:p-6 shadow-xl">
            <form id="quote-form" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5" onsubmit="return handleQuoteSubmit(event)">
              <div>
                <label class="block text-[12px] font-semibold text-gray-700 mb-1" for="q-name">Họ và tên *</label>
                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-[13px] rounded-lg border border-gray-300 focus:outline-none focus:border-brand" />
              </div>
              <div>
                <label class="block text-[12px] font-semibold text-gray-700 mb-1" for="q-phone">Số điện thoại / Zalo *</label>
                <input id="q-phone" type="tel" required placeholder="Ví dụ: 0905xxxxxx" class="w-full h-10 px-3 text-[13px] rounded-lg border border-gray-300 focus:outline-none focus:border-brand" />
              </div>
              <div class="sm:col-span-2">
                <label class="block text-[12px] font-semibold text-gray-700 mb-1" for="q-service">Chọn loại xe / Dịch vụ *</label>
                <select id="q-service" required class="w-full h-10 px-3 text-[13px] rounded-lg border border-gray-300 bg-white focus:outline-none focus:border-brand">
                  <option value="">-- Chọn dòng xe hoặc tuyến điểm --</option>
                </select>
              </div>
              <div>
                <label class="block text-[12px] font-semibold text-gray-700 mb-1" for="q-start">Ngày nhận xe</label>
                <input id="q-start" type="date" class="w-full h-10 px-3 text-[13px] rounded-lg border border-gray-300 focus:outline-none focus:border-brand" />
              </div>
              <div>
                <label class="block text-[12px] font-semibold text-gray-700 mb-1" for="q-end">Ngày trả xe</label>
                <input id="q-end" type="date" class="w-full h-10 px-3 text-[13px] rounded-lg border border-gray-300 focus:outline-none focus:border-brand" />
              </div>
              <div class="sm:col-span-2">
                <label class="block text-[12px] font-semibold text-gray-700 mb-1" for="q-pickup">Địa điểm giao nhận &amp; Ghi chú</label>
                <textarea id="q-pickup" rows="2" placeholder="Sân bay Đà Nẵng, khách sạn, hoặc yêu cầu số sàn / số tự động..." class="w-full p-3 text-[13px] rounded-lg border border-gray-300 focus:outline-none focus:border-brand resize-y"></textarea>
              </div>
              <div class="sm:col-span-2">
                <button
                  type="submit"
                  class="w-full h-11 rounded-lg bg-accent hover:bg-accent-dark text-white text-[13.5px] font-bold uppercase tracking-wide shadow transition"
                >
                  <i class="fa-solid fa-paper-plane mr-2"></i>Gửi Yêu Cầu Báo Giá
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- 13. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ -->
    <section id="tin-tuc" class="w-full py-8 sm:py-11">
      <div class="qt-container">
        <h2 class="qt-section-title-center text-[18px] sm:text-[22px] font-bold uppercase text-brand">
          Tin Tức &amp; Cẩm Nang Thuê Xe
        </h2>

        <!-- Danh mục bài viết -->
        <div class="flex flex-wrap items-center justify-center gap-2 mb-5">
          <button type="button" data-news-cat="all" class="qt-tab-btn news-cat-btn active px-3.5 py-1.5 rounded-full border border-gray-300 text-[12px] font-semibold transition">Tất cả bài viết</button>
          <button type="button" data-news-cat="kinh-nghiem" class="qt-tab-btn news-cat-btn px-3.5 py-1.5 rounded-full border border-gray-300 text-[12px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">Kinh nghiệm thuê xe</button>
          <button type="button" data-news-cat="du-lich" class="qt-tab-btn news-cat-btn px-3.5 py-1.5 rounded-full border border-gray-300 text-[12px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">Du lịch Đà Nẵng</button>
          <button type="button" data-news-cat="xe-dien" class="qt-tab-btn news-cat-btn px-3.5 py-1.5 rounded-full border border-gray-300 text-[12px] font-semibold bg-white text-gray-700 hover:bg-gray-50 transition">Xe điện VinFast</button>
        </div>

        <div id="grid-news" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- 14. LIÊN HỆ: GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
    <section id="lien-he" class="w-full py-8 sm:py-11 bg-[#f6f8fb] border-t border-gray-200">
      <div class="qt-container">
        <h2 class="qt-section-title-center text-[18px] sm:text-[22px] font-bold uppercase text-brand">
          Bản Đồ &amp; Fanpage Quảng Thuận Travel
        </h2>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5 sm:gap-6">
          <!-- Cột 1: Google Map 20 An Thượng 39, Mỹ An, Đà Nẵng -->
          <div class="bg-white rounded-2xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
            <div class="flex flex-wrap items-center justify-between gap-2 px-4 py-3 border-b border-gray-100">
              <div class="min-w-0">
                <h3 class="text-[14px] sm:text-[15px] font-bold text-brand">
                  <i class="fa-solid fa-location-dot text-accent mr-1.5"></i>Vị Trí Bãi Xe Trên Google Map
                </h3>
                <p class="text-[12px] text-gray-600 mt-0.5">20 An Thượng 39, Mỹ An, Ngũ Hành Sơn, Đà Nẵng</p>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=20+An+Th%C6%B0%E1%BB%A3ng+39,+M%E1%BB%B9+An,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-brand-light text-brand hover:bg-brand hover:text-white text-[12px] font-semibold transition whitespace-nowrap"
              >
                Chỉ đường <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>
            <div class="relative w-full h-[340px] sm:h-[380px] bg-gray-100">
              <iframe
                title="Google Map 20 An Thượng 39, Mỹ An, Đà Nẵng"
                src="https://maps.google.com/maps?q=20%20An%20Th%C6%B0%E1%BB%A3ng%2039,%20M%E1%BB%B9%20An,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Cột 2: Fanpage Facebook ra ngoài trang chủ -->
          <div class="bg-white rounded-2xl border border-gray-200 overflow-hidden shadow-sm flex flex-col">
            <div class="flex flex-wrap items-center justify-between gap-2 px-4 py-3 border-b border-gray-100">
              <div class="min-w-0">
                <h3 class="text-[14px] sm:text-[15px] font-bold text-[#1877f2]">
                  <i class="fa-brands fa-facebook mr-1.5"></i>Fanpage Facebook Chính Thức
                </h3>
                <p class="text-[12px] text-gray-600 mt-0.5">facebook.com/xetulai24hdanang</p>
              </div>
              <a
                href="https://www.facebook.com/xetulai24hdanang?locale=vi_VN"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-[#1877f2] text-white hover:bg-[#145dbf] text-[12px] font-semibold transition whitespace-nowrap"
              >
                Ghé Fanpage <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>

            <div class="relative w-full h-[340px] sm:h-[380px] bg-gray-50 flex flex-col items-center justify-center p-2 overflow-hidden">
              <!-- Khung nhúng Facebook Page Plugin -->
              <iframe
                title="Fanpage Thuê Xe Tự Lái Đà Nẵng Quảng Thuận Travel"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fxetulai24hdanang&tabs=timeline&width=500&height=360&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true&appId"
                class="w-full max-w-[500px] h-[360px] rounded-lg"
                style="border:none;overflow:hidden"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                loading="lazy"
              ></iframe>
              <!-- Thanh thông tin nhanh bên dưới để luôn hiển thị đẹp ngay cả khi trình duyệt chặn plugin Facebook -->
              <div class="w-full mt-2 px-3 py-2 bg-blue-50/80 border border-blue-100 rounded-lg flex flex-wrap items-center justify-between gap-2 text-[11.5px] text-gray-700">
                <span><strong>Cho Thuê Xe Tự Lái 24h Đà Nẵng</strong> · Cập nhật xe trống mỗi ngày</span>
                <a href="https://www.facebook.com/xetulai24hdanang?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="font-bold text-[#1877f2] hover:underline whitespace-nowrap">
                  Mở trên Facebook →
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ============================================================
       FOOTER CHUẨN FLATSOME
       ============================================================ -->
  <footer class="w-full bg-brand-dark text-blue-100 pt-10 pb-7">
    <div class="qt-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/15">
        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap&sz=w200"
              alt="Logo Quảng Thuận Travel"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
              onerror="handleDriveImgError(this, '1phgBTVqkqzbwrb8ykhdiYWWZaRHGSsap', 'QT')"
            />
            <div>
              <p class="font-extrabold text-white text-[15px] uppercase">Quảng Thuận Travel</p>
              <p class="text-[11px] text-blue-200">quangthuantravel.com</p>
            </div>
          </div>
          <p class="text-[13px] text-blue-100/90 leading-relaxed">
            Chuyên cho thuê xe ô tô tự lái 4 – 5 – 7 chỗ, xe điện VinFast, thuê xe có tài xế 4 – 29 chỗ, Limousine và đưa đón sân bay tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 text-[13px]">
            <li><i class="fa-solid fa-location-dot text-orange-300 w-5"></i>20 An Thượng 39, Mỹ An, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-orange-300 w-5"></i><a href="tel:0905383484" class="hover:text-white font-semibold">0905.383.484</a></li>
            <li><i class="fa-brands fa-facebook text-orange-300 w-5"></i><a href="https://www.facebook.com/xetulai24hdanang?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="hover:text-white">fb.com/xetulai24hdanang</a></li>
          </ul>
        </div>

        <!-- Cột 2: Thuê xe tự lái -->
        <div>
          <h3 class="text-[13.5px] font-bold uppercase text-white mb-3 pb-1.5 border-b border-orange-400 inline-block">Thuê xe tự lái</h3>
          <ul class="space-y-2 text-[13px]">
            <li><a href="#xe-4-cho" class="hover:text-white transition">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#xe-5-cho" class="hover:text-white transition">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#xe-7-cho" class="hover:text-white transition">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#xe-dien" class="hover:text-white transition">Thuê xe điện VinFast</a></li>
            <li><a href="#xe-so-san-tu-dong" class="hover:text-white transition">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 3: Dịch vụ & Tuyến điểm -->
        <div>
          <h3 class="text-[13.5px] font-bold uppercase text-white mb-3 pb-1.5 border-b border-orange-400 inline-block">Dịch vụ &amp; Tuyến điểm</h3>
          <ul class="space-y-2 text-[13px]">
            <li><a href="#xe-co-tai" class="hover:text-white transition">Thuê xe 4-7-16-29 chỗ có tài</a></li>
            <li><a href="#xe-co-tai" class="hover:text-white transition">Thuê xe Limousine cao cấp</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-white transition">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-white transition">Đi Hội An – Bà Nà – Huế</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-white transition">Xe cưới hỏi &amp; Thuê theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thủ tục thuê xe -->
        <div>
          <h3 class="text-[13.5px] font-bold uppercase text-white mb-3 pb-1.5 border-b border-orange-400 inline-block">Thông tin hỗ trợ</h3>
          <ul class="space-y-2 text-[13px]">
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu công ty</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá thuê xe</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Cẩm nang</a></li>
            <li><a href="#form-bao-gia" class="hover:text-white transition">Gửi yêu cầu báo giá</a></li>
            <li><a href="#lien-he" class="hover:text-white transition">Google Map &amp; Liên hệ</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[12px] text-blue-200">
        <p>© 2026 Cho Thuê Xe Tự Lái Quảng Thuận Travel (quangthuantravel.com).</p>
        <p>Hỗ trợ đặt xe 24/7: <a href="tel:0905383484" class="text-white font-semibold hover:underline">0905.383.484</a></p>
      </div>
    </div>
  </footer>

  <!-- ============================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       Desktop: Cột tròn/pill góc dưới phải
       Mobile: Thanh cố định dưới cùng dễ bấm, không tràn viền
       ============================================================ -->
  <!-- Desktop floating contact stack -->
  <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-2.5">
    <a
      href="https://www.facebook.com/xetulai24hdanang?locale=vi_VN"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Facebook"
      class="group flex items-center gap-2 pl-3 pr-2 h-11 rounded-full bg-[#1877f2] hover:bg-[#145dbf] text-white shadow-lg transition"
    >
      <span class="text-[12px] font-semibold whitespace-nowrap">Facebook</span>
      <span class="w-7 h-7 rounded-full bg-white/20 flex items-center justify-center"><i class="fa-brands fa-facebook-f text-sm"></i></span>
    </a>

    <a
      href="https://zalo.me/0905383484"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905383484"
      class="group flex items-center gap-2 pl-3 pr-2 h-11 rounded-full bg-[#0068ff] hover:bg-[#0052cc] text-white shadow-lg transition"
    >
      <span class="text-[12px] font-semibold whitespace-nowrap">Chat Zalo</span>
      <span class="w-7 h-7 rounded-full bg-white text-[#0068ff] font-extrabold text-[11px] flex items-center justify-center">Z</span>
    </a>

    <a
      href="tel:0905383484"
      aria-label="Gọi Hotline 0905.383.484"
      class="relative qt-pulse-ring flex items-center gap-2 pl-3.5 pr-2 h-12 rounded-full bg-accent hover:bg-accent-dark text-white shadow-xl transition"
    >
      <span class="text-[13px] font-bold whitespace-nowrap">0905.383.484</span>
      <span class="w-8 h-8 rounded-full bg-white/20 flex items-center justify-center"><i class="fa-solid fa-phone-volume text-sm"></i></span>
    </a>

    <button
      id="back-to-top-btn"
      type="button"
      aria-label="Lên đầu trang"
      class="hidden w-10 h-10 rounded-full bg-white border border-gray-300 text-brand shadow-md hover:bg-brand hover:text-white flex items-center justify-center transition"
    >
      <i class="fa-solid fa-arrow-up text-sm"></i>
    </button>
  </div>

  <!-- Mobile sticky bottom contact bar -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-gray-200 shadow-[0_-4px_16px_rgba(0,0,0,0.08)]">
    <div class="grid grid-cols-3 h-[56px]">
      <a href="tel:0905383484" class="flex flex-col items-center justify-center bg-accent text-white font-bold text-[11px] active:opacity-90">
        <i class="fa-solid fa-phone-volume text-base mb-0.5"></i>
        <span>Gọi Hotline</span>
      </a>
      <a href="https://zalo.me/0905383484" target="_blank" rel="noopener noreferrer" class="flex flex-col items-center justify-center bg-[#0068ff] text-white font-bold text-[11px] active:opacity-90">
        <span class="text-[14px] font-extrabold leading-none mb-0.5">Zalo</span>
        <span>0905.383.484</span>
      </a>
      <a href="https://www.facebook.com/xetulai24hdanang?locale=vi_VN" target="_blank" rel="noopener noreferrer" class="flex flex-col items-center justify-center bg-[#1877f2] text-white font-bold text-[11px] active:opacity-90">
        <i class="fa-brands fa-facebook-messenger text-base mb-0.5"></i>
        <span>Facebook</span>
      </a>
    </div>
  </div>

  <!-- ============================================================
       NGĂN GIỎ HÀNG / DANH SÁCH XE ĐANG CHỌN (SLIDE-OVER DRAWER)
       ============================================================ -->
  <div id="cart-backdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside
    id="cart-drawer"
    class="fixed top-0 right-0 bottom-0 w-full max-w-[400px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-250 flex flex-col"
    aria-label="Giỏ xe đã chọn"
  >
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand text-white">
      <h2 class="text-[15px] font-bold flex items-center gap-2">
        <i class="fa-solid fa-bag-shopping"></i> Danh sách xe đã chọn
      </h2>
      <button id="close-cart-btn" type="button" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center" aria-label="Đóng giỏ xe">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 space-y-3">
      <div class="flex items-center justify-between text-[14px]">
        <span class="font-medium text-gray-600">Tạm tính ước lượng:</span>
        <span id="cart-total-price" class="text-[17px] font-extrabold text-sale">0₫</span>
      </div>
      <div class="grid grid-cols-2 gap-2">
        <button
          type="button"
          onclick="copyCartSummary()"
          class="h-10 rounded-lg border border-brand text-brand bg-white hover:bg-brand-light text-[12.5px] font-bold transition"
        >
          <i class="fa-regular fa-copy mr-1"></i>Sao chép đơn
        </button>
        <button
          type="button"
          onclick="sendCartToQuoteForm()"
          class="h-10 rounded-lg bg-accent hover:bg-accent-dark text-white text-[12.5px] font-bold transition"
        >
          <i class="fa-solid fa-paper-plane mr-1"></i>Gửi đặt xe
        </button>
      </div>
    </div>
  </aside>

  <!-- ============================================================
       MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT & THÔNG BÁO (KHÔNG DÙNG ALERT)
       ============================================================ -->
  <div id="product-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60 backdrop-blur-[1px]">
    <div class="bg-white rounded-2xl w-full max-w-2xl max-h-[92vh] overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between px-4 py-3 border-b border-gray-100 sticky top-0 bg-white z-10">
        <h3 id="pm-title" class="text-[15px] sm:text-[17px] font-bold text-brand pr-2">Chi tiết xe</h3>
        <button type="button" onclick="closeProductModal()" class="w-8 h-8 rounded-full hover:bg-gray-100 flex items-center justify-center shrink-0" aria-label="Đóng">
          <i class="fa-solid fa-xmark text-lg text-gray-500"></i>
        </button>
      </div>
      <div id="pm-body" class="p-4 sm:p-5"></div>
    </div>
  </div>

  <div id="news-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60 backdrop-blur-[1px]">
    <div class="bg-white rounded-2xl w-full max-w-2xl max-h-[92vh] overflow-y-auto shadow-2xl">
      <div class="flex items-center justify-between px-4 py-3 border-b border-gray-100 sticky top-0 bg-white z-10">
        <span id="nm-category" class="text-[12px] font-bold uppercase text-accent">Tin tức</span>
        <button type="button" onclick="closeNewsModal()" class="w-8 h-8 rounded-full hover:bg-gray-100 flex items-center justify-center shrink-0" aria-label="Đóng">
          <i class="fa-solid fa-xmark text-lg text-gray-500"></i>
        </button>
      </div>
      <div id="nm-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <div id="info-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60">
    <div class="bg-white rounded-2xl w-full max-w-md shadow-2xl overflow-hidden">
      <div class="px-5 py-3.5 bg-brand text-white flex items-center justify-between">
        <h3 id="im-title" class="text-[15px] font-bold">Thông báo</h3>
        <button type="button" onclick="closeInfoModal()" class="w-7 h-7 rounded-full hover:bg-white/15 flex items-center justify-center">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="im-body" class="p-5 text-[13.5px] text-gray-700 space-y-3"></div>
      <div id="im-actions" class="px-5 pb-4 flex flex-wrap justify-end gap-2"></div>
    </div>
  </div>

  <!-- Toast nhỏ gọn góc trên phải -->
  <div id="toast-box" class="fixed top-20 right-4 z-[60] hidden max-w-xs px-4 py-2.5 rounded-xl bg-brand-dark text-white text-[12.5px] font-medium shadow-lg"></div>

  <!-- ============================================================
       JAVASCRIPT: DỮ LIỆU ĐỘI XE, RENDER FLATSOME, SLIDER, GIỎ XE, FORM
       ============================================================ -->
  <script>
    /**
     * Hàm tạo URL ảnh Google Drive chuẩn thumbnail độ nét cao.
     * Kèm fallback sang lh3.googleusercontent.com và placehold.co để đảm bảo không bao giờ lỗi ảnh.
     */
    function driveUrl(id, size) {
      return 'https://drive.google.com/thumbnail?id=' + id + '&sz=w' + (size || 800);
    }

    function handleDriveImgError(imgEl, id, label) {
      try {
        var step = parseInt(imgEl.getAttribute('data-fb-step') || '0', 10);
        if (step === 0 && id) {
          imgEl.setAttribute('data-fb-step', '1');
          imgEl.src = 'https://lh3.googleusercontent.com/d/' + id + '=w800';
        } else {
          imgEl.onerror = null;
          var safeText = encodeURIComponent(label || 'Quang Thuan Travel').replace(/%20/g, '+');
          imgEl.src = 'https://placehold.co/600x450/0b4f8c/ffffff?text=' + safeText;
        }
      } catch (e) {
        imgEl.onerror = null;
      }
    }

    function formatVND(amount) {
      return Number(amount || 0).toLocaleString('vi-VN') + '₫';
    }

    function calcDiscountPercent(orig, sale) {
      if (!orig || orig <= sale) return 0;
      return Math.round(((orig - sale) / orig) * 100);
    }

    // DỮ LIỆU ĐẦY ĐỦ 25 SẢN PHẨM & DỊCH VỤ (ĐÚNG TÊN & ĐÚNG LINK GOOGLE DRIVE NGƯỜI DÙNG CUNG CẤP)
    var PRODUCTS = [
      // Thuê xe 4 chỗ tự lái
      {
        id: 'vios-2021',
        name: 'XE VIOS 2021 AT',
        category: 'xe-4-cho',
        catLabel: 'Xe 4 chỗ tự lái',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        origPrice: 800000,
        salePrice: 650000,
        unit: 'ngày',
        seats: '4 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động (hỗ trợ bản số sàn)',
        hasManualOption: true,
        fuel: 'Xăng',
        desc: 'Sedan bền bỉ, tiết kiệm nhiên liệu, cực kỳ phù hợp đi phố Đà Nẵng, Hội An, Bà Nà hoặc công tác dài ngày.'
      },
      {
        id: 'cerato-2020',
        name: 'XE KIA CERATO 2020 AT',
        category: 'xe-4-cho',
        catLabel: 'Xe 4 chỗ tự lái',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        origPrice: 900000,
        salePrice: 750000,
        unit: 'ngày',
        seats: '4 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động (hỗ trợ bản số sàn)',
        hasManualOption: true,
        fuel: 'Xăng',
        desc: 'Khoang nội thất rộng rãi, kiểu dáng thể thao năng động, trang bị tiện nghi đầy đủ và vận hành êm ái.'
      },
      {
        id: 'mazda3-2019',
        name: 'XE MAZDA 3 2019',
        category: 'xe-4-cho',
        catLabel: 'Xe 4 chỗ tự lái',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        origPrice: 900000,
        salePrice: 750000,
        unit: 'ngày',
        seats: '4 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Xăng',
        desc: 'Thiết kế Kodo sang trọng, cảm giác lái đầm chắc, camera lùi sắc nét, thích hợp cặp đôi hoặc gia đình nhỏ.'
      },
      {
        id: 'elantra-2020',
        name: 'XE ELANTRA 2020 AT',
        category: 'xe-4-cho',
        catLabel: 'Xe 4 chỗ tự lái',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        origPrice: 950000,
        salePrice: 800000,
        unit: 'ngày',
        seats: '4 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động (hỗ trợ bản số sàn)',
        hasManualOption: true,
        fuel: 'Xăng',
        desc: 'Ngoại hình trẻ trung, cách âm tốt, cốp chứa hành lý lớn cho những chuyến đi Đà Nẵng – Huế – Hội An.'
      },

      // Thuê xe 5 chỗ tự lái
      {
        id: 'peugeot-3008',
        name: 'XE PEUGEOT 3008 2020',
        category: 'xe-5-cho',
        catLabel: 'Xe 5 chỗ tự lái',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        origPrice: 1300000,
        salePrice: 1100000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Xăng',
        desc: 'SUV châu Âu đẳng cấp, khoang lái i-Cockpit hiện đại, gầm cao thoáng máy, rất phù hợp đi xa và tiếp khách.'
      },
      {
        id: 'cx5-2021',
        name: 'XE CX5 2021',
        category: 'xe-5-cho',
        catLabel: 'Xe 5 chỗ tự lái',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        origPrice: 1150000,
        salePrice: 950000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Xăng',
        desc: 'Crossover 5 chỗ được ưa chuộng hàng đầu tại Đà Nẵng nhờ sự êm ái, nội thất da cao cấp và tiết kiệm xăng.'
      },
      {
        id: 'cx3-2023',
        name: 'XE MAZDA CX-3 2023',
        category: 'xe-5-cho',
        catLabel: 'Xe 5 chỗ tự lái',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        origPrice: 1000000,
        salePrice: 850000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Xăng',
        desc: 'Đời mới 2023 nhỏ gọn linh hoạt trong phố biển, gầm cao dễ quan sát và trang bị an toàn hiện đại.'
      },
      {
        id: 'sonet-2023',
        name: 'XE KIA SONET 2023',
        category: 'xe-5-cho',
        catLabel: 'Xe 5 chỗ tự lái',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        origPrice: 950000,
        salePrice: 800000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Xăng',
        desc: 'Mẫu SUV đô thị đời mới 2023 trẻ trung, gầm cao, tiết kiệm nhiên liệu và cực kỳ dễ xoay xở nội thành.'
      },

      // Thuê xe 7 chỗ tự lái
      {
        id: 'sedona-2019',
        name: 'XE SEDONA 2019',
        category: 'xe-7-cho',
        catLabel: 'Xe 7 chỗ tự lái',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        origPrice: 1500000,
        salePrice: 1300000,
        unit: 'ngày',
        seats: '7 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Dầu / Xăng',
        desc: 'MPV cỡ lớn 7 chỗ rộng thênh thang, cửa lùa điện tiện lợi, chở thoải mái cả gia đình và nhiều vali.'
      },
      {
        id: 'xpander-2022',
        name: 'XE XPANDER 2022 AT',
        category: 'xe-7-cho',
        catLabel: 'Xe 7 chỗ tự lái',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        origPrice: 1000000,
        salePrice: 850000,
        unit: 'ngày',
        seats: '7 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động (hỗ trợ bản số sàn)',
        hasManualOption: true,
        fuel: 'Xăng',
        desc: 'Lựa chọn quốc dân 7 chỗ kinh tế, điều hòa 2 dàn lạnh sâu, vận hành bền bỉ trên cung đường đèo Hải Vân – Bà Nà.'
      },
      {
        id: 'carnival-2022',
        name: 'XE CARNIVAL 2022',
        category: 'xe-7-cho',
        catLabel: 'Xe 7 chỗ tự lái',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        origPrice: 1800000,
        salePrice: 1500000,
        unit: 'ngày',
        seats: '7 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Dầu',
        desc: 'Dòng xe gia đình hạng sang đẳng cấp, không gian thương gia cực rộng rãi, hoàn hảo cho chuyến nghỉ dưỡng cao cấp.'
      },
      {
        id: 'sorento-2021',
        name: 'XE KIA SORENTO 2021',
        category: 'xe-7-cho',
        catLabel: 'Xe 7 chỗ tự lái',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        origPrice: 1350000,
        salePrice: 1150000,
        unit: 'ngày',
        seats: '7 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Số tự động',
        hasManualOption: false,
        fuel: 'Dầu / Xăng',
        desc: 'SUV 7 chỗ mạnh mẽ, khung gầm chắc chắn, nội thất tiện nghi phù hợp cho hành trình dài miền Trung.'
      },

      // Thuê xe điện VinFast
      {
        id: 'vinfast-vf5',
        name: 'Vinfast VF5',
        category: 'xe-dien',
        catLabel: 'Xe điện VinFast',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        origPrice: 800000,
        salePrice: 650000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Tự động (Xe điện)',
        hasManualOption: false,
        fuel: 'Điện 100%',
        desc: 'Xe điện VinFast VF5 nhỏ gọn, không mùi xăng, vận hành êm ái và tối ưu chi phí di chuyển tại Đà Nẵng.'
      },
      {
        id: 'vinfast-vf6',
        name: 'Vinfast VF6',
        category: 'xe-dien',
        catLabel: 'Xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        origPrice: 1100000,
        salePrice: 900000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Tự động (Xe điện)',
        hasManualOption: false,
        fuel: 'Điện 100%',
        desc: 'SUV điện hạng B thiết kế tương lai, màn hình lớn hiện đại, pin giao đầy sẵn sàng khám phá Hội An – Sơn Trà.'
      },
      {
        id: 'vinfast-vf7',
        name: 'Vinfast VF7',
        category: 'xe-dien',
        catLabel: 'Xe điện VinFast',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        origPrice: 1350000,
        salePrice: 1150000,
        unit: 'ngày',
        seats: '5 chỗ',
        transmission: 'AT',
        transmissionLabel: 'Tự động (Xe điện)',
        hasManualOption: false,
        fuel: 'Điện 100%',
        desc: 'Mẫu crossover điện thể thao cỡ C mạnh mẽ, nội thất rộng rãi cao cấp, tăng tốc mượt mà cực kỳ ấn tượng.'
      },

      // Thuê xe có tài xế
      {
        id: 'tai-4cho',
        name: 'Thuê xe 4 chỗ có tài',
        category: 'xe-co-tai',
        catLabel: 'Xe có tài xế',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        origPrice: 1100000,
        salePrice: 900000,
        unit: 'ngày',
        seats: '4 chỗ',
        transmission: 'Tài xế',
        transmissionLabel: 'Có tài xế riêng',
        fuel: 'Xăng / Điện',
        desc: 'Bao gồm tài xế kinh nghiệm, nhiệt tình, am hiểu điểm du lịch Đà Nẵng – Hội An – Bà Nà – Huế.'
      },
      {
        id: 'tai-7cho',
        name: 'Thuê xe 7 chỗ có tài',
        category: 'xe-co-tai',
        catLabel: 'Xe có tài xế',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        origPrice: 1300000,
        salePrice: 1100000,
        unit: 'ngày',
        seats: '7 chỗ',
        transmission: 'Tài xế',
        transmissionLabel: 'Có tài xế riêng',
        fuel: 'Xăng / Dầu',
        desc: 'Phù hợp gia đình 4–6 người kèm hành lý, đón trả đúng giờ tại khách sạn và các điểm tham quan.'
      },
      {
        id: 'tai-16cho',
        name: 'Thuê xe 16 chỗ',
        category: 'xe-co-tai',
        catLabel: 'Xe có tài xế',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        origPrice: 1800000,
        salePrice: 1500000,
        unit: 'ngày',
        seats: '16 chỗ',
        transmission: 'Tài xế',
        transmissionLabel: 'Có tài xế riêng',
        fuel: 'Dầu',
        desc: 'Ford Transit / Hyundai Solati đời mới sạch đẹp, lý tưởng cho đoàn nhóm 8–15 khách đi tour, team building.'
      },
      {
        id: 'tai-29cho',
        name: 'Thuê xe 29 chỗ',
        category: 'xe-co-tai',
        catLabel: 'Xe có tài xế',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        origPrice: 3000000,
        salePrice: 2600000,
        unit: 'ngày',
        seats: '29 chỗ',
        transmission: 'Tài xế',
        transmissionLabel: 'Có tài xế riêng',
        fuel: 'Dầu',
        desc: 'Phục vụ đoàn công ty, trường học, sự kiện với khoang hành lý rộng và ghế ngả êm ái suốt chặng đường.'
      },
      {
        id: 'tai-limo',
        name: 'Thuê xe Limousine cao cấp',
        category: 'xe-co-tai',
        catLabel: 'Xe có tài xế',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        origPrice: 3200000,
        salePrice: 2800000,
        unit: 'ngày',
        seats: '9–11 chỗ VIP',
        transmission: 'Tài xế',
        transmissionLabel: 'Có tài xế VIP',
        fuel: 'Dầu',
        desc: 'Ghế massage thương gia, cổng sạc từng vị trí, nước suối miễn phí – đón tiếp khách VIP, đối tác và gia đình.'
      },

      // Dịch vụ & Tuyến điểm
      {
        id: 'dv-sanbay',
        name: 'Đưa đón sân bay Đà Nẵng',
        category: 'dich-vu',
        catLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        origPrice: 200000,
        salePrice: 150000,
        unit: 'chuyến',
        seats: 'Xe 4–16 chỗ',
        transmission: 'Trọn gói',
        transmissionLabel: 'Đón trả tận sảnh',
        fuel: 'Đã gồm phí',
        desc: 'Tài xế theo dõi giờ hạ cánh, cầm bảng tên đón đúng giờ về trung tâm Đà Nẵng, Mỹ Khê hoặc Hội An.'
      },
      {
        id: 'dv-hoian',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        category: 'dich-vu',
        catLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        origPrice: 700000,
        salePrice: 600000,
        unit: 'khứ hồi',
        seats: 'Xe 4–29 chỗ',
        transmission: 'Trọn gói',
        transmissionLabel: 'Chờ tham quan',
        fuel: 'Đã gồm xăng',
        desc: 'Hành trình riêng Đà Nẵng – Phố cổ Hội An – Cảng Cửa Đại đi Cù Lao Chàm, linh hoạt giờ về.'
      },
      {
        id: 'dv-bana',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        category: 'dich-vu',
        catLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        origPrice: 800000,
        salePrice: 650000,
        unit: 'khứ hồi',
        seats: 'Xe 4–29 chỗ',
        transmission: 'Trọn gói',
        transmissionLabel: 'Chờ cả ngày',
        fuel: 'Đã gồm xăng',
        desc: 'Đưa đón tận cổng cáp treo Bà Nà Hills hoặc suối khoáng nóng Núi Thần Tài, không ghép khách.'
      },
      {
        id: 'dv-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        category: 'dich-vu',
        catLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        origPrice: 1400000,
        salePrice: 1200000,
        unit: 'chuyến',
        seats: 'Xe 4–29 chỗ',
        transmission: 'Trọn gói',
        transmissionLabel: '1 chiều / 2 chiều',
        fuel: 'Đã gồm phí đường',
        desc: 'Tuyến Đà Nẵng – Lăng Cô – Đầm Lập An – Đại Nội Huế. Hỗ trợ dừng check-in chụp ảnh theo yêu cầu.'
      },
      {
        id: 'dv-cuoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        category: 'dich-vu',
        catLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        origPrice: 1800000,
        salePrice: 1500000,
        unit: 'gói',
        seats: 'Sedan / SUV / VIP',
        transmission: 'Sự kiện',
        transmissionLabel: 'Hỗ trợ hoa xe',
        fuel: 'Theo gói',
        desc: 'Xe hoa sang trọng, xe rước dâu 4–29 chỗ đồng bộ màu sắc, tài xế lịch sự đúng giờ nghi lễ.'
      },
      {
        id: 'dv-thang',
        name: 'Thuê xe theo tháng',
        category: 'dich-vu',
        catLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        origPrice: 16000000,
        salePrice: 13500000,
        unit: 'tháng',
        seats: 'Xe 4–7 chỗ',
        transmission: 'Hợp đồng',
        transmissionLabel: 'Tự lái / Có tài',
        fuel: 'Theo hợp đồng',
        desc: 'Giải pháp tiết kiệm cho doanh nghiệp, chuyên gia và cá nhân công tác dài hạn tại Đà Nẵng – Quảng Nam.'
      }
    ];

    // DỮ LIỆU BÀI VIẾT / TIN TỨC TRANG CHỦ
    var NEWS_ARTICLES = [
      {
        id: 'news-1',
        cat: 'kinh-nghiem',
        catLabel: 'Kinh nghiệm thuê xe',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng nhanh gọn cho người lần đầu',
        date: '15/12/2026',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Chuẩn bị giấy tờ CCCD, bằng lái xe và 5 lưu ý quan trọng khi kiểm tra xe trước khi lăn bánh tại Đà Nẵng.',
        content: [
          'Để chuyến đi Đà Nẵng chủ động và tiết kiệm nhất, thuê xe tự lái đang là lựa chọn hàng đầu của các gia đình và nhóm bạn trẻ. Trước khi nhận xe, bạn chỉ cần chuẩn bị CCCD/Hộ chiếu còn hạn và Giấy phép lái xe phù hợp.',
          'Tại bước bàn giao cùng nhân viên Quảng Thuận Travel, hãy quay video nhanh ngoại thất, kiểm tra mức xăng hoặc % pin, lốp xe và các tiện ích như điều hòa, camera lùi để hai bên đối chiếu minh bạch khi trả xe.',
          'Nên đặt xe trước 3–5 ngày vào mùa cao điểm hoặc cuối tuần để giữ được đúng mẫu xe ưa thích như Vios, Mazda 3, CX-5, Xpander hay Carnival với mức giá ưu đãi tốt nhất.'
        ]
      },
      {
        id: 'news-2',
        cat: 'du-lich',
        catLabel: 'Du lịch Đà Nẵng',
        title: 'Gợi ý lịch trình 1 ngày Đà Nẵng – Hội An – Bà Nà Hills tiết kiệm',
        date: '10/12/2026',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        excerpt: 'Cách sắp xếp khung giờ hợp lý khi thuê xe đi riêng để vừa kịp check-in Cầu Vàng vừa dạo phố cổ lên đèn.',
        content: [
          'Nếu chỉ có 1 ngày trọn vẹn ở miền Trung, xuất phát sớm từ 7h30 lên Bà Nà Hills sẽ giúp bạn tránh đông và có những khung hình đẹp nhất trên Cầu Vàng cũng như Làng Pháp.',
          'Khoảng 15h00 di chuyển từ Bà Nà về nghỉ ngơi tại biển Mỹ Khê, sau đó 17h00 thẳng tiến phố cổ Hội An cách Đà Nẵng khoảng 30km. Thuê xe riêng hoặc xe tự lái giúp cả nhóm tự do dừng ăn đặc sản Cao Lầu, Mỳ Quảng và quay về trong tối cùng ngày.'
        ]
      },
      {
        id: 'news-3',
        cat: 'xe-dien',
        catLabel: 'Xe điện VinFast',
        title: 'Nên thuê xe điện VinFast VF5, VF6 hay VF7 khi du lịch Đà Nẵng?',
        date: '05/12/2026',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        excerpt: 'So sánh nhanh kích thước, không gian cốp và nhu cầu di chuyển để chọn đúng mẫu xe điện phù hợp chuyến đi.',
        content: [
          'VinFast VF5 phù hợp cặp đôi hoặc gia đình 3–4 người di chuyển chủ yếu nội thành Đà Nẵng, Sơn Trà và Hội An nhờ thân xe nhỏ gọn, dễ đỗ xe và giá thuê rất mềm.',
          'Nếu đi đường đèo hoặc mang theo nhiều hành lý hơn, VinFast VF6 và VF7 mang lại không gian ngồi rộng rãi, cách âm tốt và cảm giác tăng tốc mượt mà. Hạ tầng trạm sạc phủ rộng tại Đà Nẵng giúp hành trình hoàn toàn an tâm.'
        ]
      },
      {
        id: 'news-4',
        cat: 'du-lich',
        catLabel: 'Du lịch Đà Nẵng',
        title: 'Top những cung đường đẹp nhất miền Trung khi tự lái từ Đà Nẵng đi Huế',
        date: '01/12/2026',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        excerpt: 'Đèo Hải Vân, vịnh Lăng Cô và đầm Lập An là những điểm dừng không thể bỏ qua trên hành trình khám phá cố đô.',
        content: [
          'Thay vì đi hầm, rất nhiều du khách chọn lái xe qua đèo Hải Vân vào ngày nắng đẹp để ngắm trọn vịnh Đà Nẵng từ trên cao và dừng chân tại Hải Vân Quan.',
          'Xuống chân đèo là vịnh Lăng Cô trong xanh và đầm Lập An thơ mộng. Bạn có thể thưởng thức hải sản tươi ngon trước khi tiếp tục đi Đại Nội Huế. Nếu muốn thong thả ngắm cảnh hoàn toàn, dịch vụ thuê xe có tài xế của Quảng Thuận Travel luôn sẵn sàng đồng hành.'
        ]
      }
    ];

    // BẢNG GIÁ THAM KHẢO THEO TAB
    var PRICE_TABLES = {
      'tu-lai': {
        headers: ['Dòng xe tự lái', 'Số chỗ / Hộp số', 'Giá niêm yết', 'Giá ưu đãi / ngày'],
        rows: [
          ['XE VIOS 2021 AT', '4 chỗ · Tự động / Số sàn', '800.000₫', '650.000₫'],
          ['XE KIA CERATO 2020 AT', '4 chỗ · Tự động / Số sàn', '900.000₫', '750.000₫'],
          ['XE MAZDA 3 2019', '4 chỗ · Tự động', '900.000₫', '750.000₫'],
          ['XE ELANTRA 2020 AT', '4 chỗ · Tự động / Số sàn', '950.000₫', '800.000₫'],
          ['XE KIA SONET 2023', '5 chỗ · Tự động', '950.000₫', '800.000₫'],
          ['XE MAZDA CX-3 2023', '5 chỗ · Tự động', '1.000.000₫', '850.000₫'],
          ['XE CX5 2021', '5 chỗ · Tự động', '1.150.000₫', '950.000₫'],
          ['XE PEUGEOT 3008 2020', '5 chỗ · Tự động', '1.300.000₫', '1.100.000₫'],
          ['XE XPANDER 2022 AT', '7 chỗ · Tự động / Số sàn', '1.000.000₫', '850.000₫'],
          ['XE KIA SORENTO 2021', '7 chỗ · Tự động', '1.350.000₫', '1.150.000₫'],
          ['XE SEDONA 2019', '7 chỗ · Tự động', '1.500.000₫', '1.300.000₫'],
          ['XE CARNIVAL 2022', '7 chỗ · Tự động', '1.800.000₫', '1.500.000₫']
        ]
      },
      'xe-dien': {
        headers: ['Dòng xe điện VinFast', 'Số chỗ / Nhiên liệu', 'Giá niêm yết', 'Giá ưu đãi / ngày'],
        rows: [
          ['Vinfast VF5', '5 chỗ · Điện 100%', '800.000₫', '650.000₫'],
          ['Vinfast VF6', '5 chỗ · Điện 100%', '1.100.000₫', '900.000₫'],
          ['Vinfast VF7', '5 chỗ · Điện 100%', '1.350.000₫', '1.150.000₫'],
          ['Vinfast VF8 (Đặt trước)', '5 chỗ · Điện 100%', '1.700.000₫', 'Liên hệ']
        ]
      },
      'co-tai': {
        headers: ['Dịch vụ / Tuyến điểm', 'Hình thức', 'Giá niêm yết', 'Giá ưu đãi'],
        rows: [
          ['Đưa đón sân bay Đà Nẵng', '1 chiều về trung tâm', '200.000₫', '150.000₫ / chuyến'],
          ['Đà Nẵng – Hội An – Cù Lao Chàm', 'Khứ hồi trong ngày', '700.000₫', '600.000₫ / xe'],
          ['Đà Nẵng – Bà Nà Hills – Núi Thần Tài', 'Khứ hồi chờ tham quan', '800.000₫', '650.000₫ / xe'],
          ['Đà Nẵng – Huế – Lăng Cô', '1 chiều / Khứ hồi', '1.400.000₫', '1.200.000₫ / chuyến'],
          ['Thuê xe 4 chỗ có tài xế', 'Gói 10h / ngày', '1.100.000₫', '900.000₫ / ngày'],
          ['Thuê xe 7 chỗ có tài xế', 'Gói 10h / ngày', '1.300.000₫', '1.100.000₫ / ngày'],
          ['Thuê xe 16 chỗ có tài xế', 'Gói tour ngày', '1.800.000₫', '1.500.000₫ / ngày'],
          ['Thuê xe 29 chỗ có tài xế', 'Đoàn lớn / Tour ngày', '3.000.000₫', '2.600.000₫ / ngày'],
          ['Thuê xe Limousine cao cấp', 'Hạng VIP theo ngày', '3.200.000₫', '2.800.000₫ / ngày'],
          ['Thuê xe cưới hỏi / Sự kiện', 'Theo lịch trình', '1.800.000₫', '1.500.000₫ / gói'],
          ['Thuê xe theo tháng', 'Hợp đồng dài hạn', '16.000.000₫', '13.500.000₫ / tháng']
        ]
      }
    };

    // STATE GIỎ HÀNG & LƯU LOCALSTORAGE AN TOÀN
    var cart = [];
    try {
      var saved = localStorage.getItem('qt_travel_cart');
      if (saved) cart = JSON.parse(saved);
    } catch (e) {
      cart = [];
    }

    function saveCart() {
      try {
        localStorage.setItem('qt_travel_cart', JSON.stringify(cart));
      } catch (e) {}
    }

    /**
     * Render thẻ sản phẩm chuẩn theme Flatsome:
     * - % giảm giá ở góc trái bên trên
     * - Ảnh sắc nét tỷ lệ 4:3
     * - Tên sản phẩm chữ nhỏ gọn, không tràn hay mất chữ
     * - Giá gốc gạch ngang + Giá giảm nổi bật
     */
    function createProductCardHTML(p) {
      var pct = calcDiscountPercent(p.origPrice, p.salePrice);
      return (
        '<article id="card-' + p.id + '" class="qt-product-card">' +
          (pct > 0 ? '<span class="qt-sale-badge">-' + pct + '%</span>' : '') +
          '<div class="qt-product-img-wrap" onclick="openProductModal(\'' + p.id + '\')">' +
            '<img src="' + driveUrl(p.driveId, 700) + '" alt="' + p.name + '" loading="lazy" ' +
              'onerror="handleDriveImgError(this, \'' + p.driveId + '\', \'' + p.name.replace(/'/g, '') + '\')" />' +
          '</div>' +
          '<div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">' +
            '<div class="space-y-1">' +
              '<p class="text-[10.5px] sm:text-[11px] text-gray-500 uppercase tracking-wide truncate">' + p.catLabel + '</p>' +
              '<h3 class="qt-product-title cursor-pointer hover:text-brand transition" onclick="openProductModal(\'' + p.id + '\')">' +
                p.name +
              '</h3>' +
              '<p class="text-[11px] text-gray-500">' + p.seats + ' · ' + p.transmission + '</p>' +
            '</div>' +
            '<div class="space-y-2 pt-1">' +
              '<div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">' +
                '<span class="text-[11px] sm:text-[12px] text-gray-400 line-through">' + formatVND(p.origPrice) + '</span>' +
                '<span class="text-[13px] sm:text-[14px] font-bold text-sale">' + formatVND(p.salePrice) + '</span>' +
                '<span class="text-[10.5px] sm:text-[11px] text-gray-500">/' + p.unit + '</span>' +
              '</div>' +
              '<div class="grid grid-cols-2 gap-1.5">' +
                '<button type="button" onclick="openProductModal(\'' + p.id + '\')" ' +
                  'class="h-8 px-1.5 rounded-lg border border-gray-200 bg-gray-50 hover:bg-gray-100 text-gray-700 text-[11px] sm:text-[11.5px] font-semibold transition whitespace-nowrap">Chi tiết</button>' +
                '<button type="button" onclick="addToCart(\'' + p.id + '\')" ' +
                  'class="h-8 px-1.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-[11.5px] font-semibold transition whitespace-nowrap">Chọn xe</button>' +
              '</div>' +
            '</div>' +
          '</div>' +
        '</article>'
      );
    }

    function renderAllProductSections() {
      var map = {
        'xe-4-cho': 'grid-xe-4-cho',
        'xe-5-cho': 'grid-xe-5-cho',
        'xe-7-cho': 'grid-xe-7-cho',
        'xe-dien': 'grid-xe-dien',
        'xe-co-tai': 'grid-xe-co-tai',
        'dich-vu': 'grid-dich-vu'
      };
      Object.keys(map).forEach(function (cat) {
        var el = document.getElementById(map[cat]);
        if (!el) return;
        var items = PRODUCTS.filter(function (p) { return p.category === cat; });
        el.innerHTML = items.map(createProductCardHTML).join('');
      });

      // Populate select options trong form báo giá
      var sel = document.getElementById('q-service');
      if (sel) {
        var opts = '<option value="">-- Chọn dòng xe hoặc tuyến điểm --</option>';
        PRODUCTS.forEach(function (p) {
          opts += '<option value="' + p.name + ' (' + formatVND(p.salePrice) + '/' + p.unit + ')">' + p.name + ' – ' + formatVND(p.salePrice) + '/' + p.unit + '</option>';
        });
        opts += '<option value="VinFast VF8 (Liên hệ báo giá)">VinFast VF8 (Liên hệ báo giá)</option>';
        sel.innerHTML = opts;
      }

      // Mặc định hiển thị mục lọc Số sàn / Số tự động
      renderTransmissionGrid('all');
    }

    function renderTransmissionGrid(mode) {
      var container = document.getElementById('grid-transmission');
      if (!container) return;
      var selfDriveCats = ['xe-4-cho', 'xe-5-cho', 'xe-7-cho', 'xe-dien'];
      var items = PRODUCTS.filter(function (p) {
        if (selfDriveCats.indexOf(p.category) === -1) return false;
        if (mode === 'AT') return p.transmission === 'AT';
        if (mode === 'MT') return p.hasManualOption === true;
        return true;
      });
      // Hiển thị gọn tối đa 8 xe ở mục tổng hợp hoặc tất cả xe phù hợp
      var displayItems = mode === 'all' ? items.slice(0, 8) : items;
      container.innerHTML = displayItems.map(createProductCardHTML).join('');
    }

    function activateTransmissionFilter(mode) {
      var btns = document.querySelectorAll('.trans-filter-btn');
      btns.forEach(function (b) {
        b.classList.toggle('active', b.getAttribute('data-trans') === mode);
      });
      renderTransmissionGrid(mode);
    }

    function highlightItem(productId) {
      setTimeout(function () {
        var el = document.getElementById('card-' + productId);
        if (el) {
          el.scrollIntoView({ behavior: 'smooth', block: 'center' });
          el.style.outline = '2px solid #f26522';
          el.style.outlineOffset = '2px';
          setTimeout(function () {
            el.style.outline = '';
            el.style.outlineOffset = '';
          }, 2200);
        }
      }, 280);
    }

    // RENDER BẢNG GIÁ
    function renderPriceTable(tabKey) {
      var container = document.getElementById('price-table-content');
      var data = PRICE_TABLES[tabKey];
      if (!container || !data) return;
      var html = '<table class="w-full min-w-[540px] text-left border-collapse text-[13px]">';
      html += '<thead><tr class="bg-brand text-white">';
      data.headers.forEach(function (h, i) {
        html += '<th class="px-4 py-3 font-semibold ' + (i >= 2 ? 'text-right' : '') + '">' + h + '</th>';
      });
      html += '</tr></thead><tbody class="divide-y divide-gray-100">';
      data.rows.forEach(function (row, idx) {
        html += '<tr class="' + (idx % 2 === 1 ? 'bg-gray-50/70' : 'bg-white') + ' hover:bg-blue-50/50 transition">';
        html += '<td class="px-4 py-3 font-semibold text-gray-800">' + row[0] + '</td>';
        html += '<td class="px-4 py-3 text-gray-600">' + row[1] + '</td>';
        html += '<td class="px-4 py-3 text-right text-gray-400 line-through">' + row[2] + '</td>';
        html += '<td class="px-4 py-3 text-right font-bold text-sale">' + row[3] + '</td>';
        html += '</tr>';
      });
      html += '</tbody></table>';
      container.innerHTML = html;
    }

    // RENDER TIN TỨC
    function renderNews(cat) {
      var container = document.getElementById('grid-news');
      if (!container) return;
      var list = cat === 'all' ? NEWS_ARTICLES : NEWS_ARTICLES.filter(function (n) { return n.cat === cat; });
      container.innerHTML = list.map(function (n) {
        return (
          '<article class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">' +
            '<div class="aspect-[16/10] bg-gray-100 overflow-hidden cursor-pointer" onclick="openNewsModal(\'' + n.id + '\')">' +
              '<img src="' + driveUrl(n.driveId, 700) + '" alt="' + n.title + '" class="w-full h-full object-cover hover:scale-105 transition duration-300" loading="lazy" ' +
                'onerror="handleDriveImgError(this, \'' + n.driveId + '\', \'Tin+Tuc\')" />' +
            '</div>' +
            '<div class="p-3.5 flex flex-col flex-1 justify-between gap-2">' +
              '<div class="space-y-1.5">' +
                '<p class="text-[11px] font-semibold text-accent uppercase">' + n.catLabel + ' · ' + n.date + '</p>' +
                '<h3 class="text-[13.5px] font-bold text-gray-800 leading-snug cursor-pointer hover:text-brand transition" onclick="openNewsModal(\'' + n.id + '\')">' +
                  n.title +
                '</h3>' +
                '<p class="text-[12.5px] text-gray-600 leading-relaxed">' + n.excerpt + '</p>' +
              '</div>' +
              '<button type="button" onclick="openNewsModal(\'' + n.id + '\')" class="self-start text-[12px] font-bold text-brand hover:text-accent transition">Đọc bài viết →</button>' +
            '</div>' +
          '</article>'
        );
      }).join('');
    }

    // TÌM KIẾM SẢN PHẨM & TUYẾN ĐIỂM
    function handleSearchSubmit(ev) {
      ev.preventDefault();
      var input = document.getElementById('search-input');
      var query = (input ? input.value : '').trim().toLowerCase();
      var sec = document.getElementById('search-results-section');
      var grid = document.getElementById('search-results-grid');
      var heading = document.getElementById('search-results-heading');
      var emptyMsg = document.getElementById('search-empty-msg');

      if (!query) {
        sec.classList.add('hidden');
        return false;
      }

      var matches = PRODUCTS.filter(function (p) {
        return (
          p.name.toLowerCase().indexOf(query) !== -1 ||
          p.catLabel.toLowerCase().indexOf(query) !== -1 ||
          p.desc.toLowerCase().indexOf(query) !== -1 ||
          p.seats.toLowerCase().indexOf(query) !== -1 ||
          p.fuel.toLowerCase().indexOf(query) !== -1
        );
      });

      sec.classList.remove('hidden');
      heading.textContent = 'Kết quả cho "' + input.value.trim() + '" (' + matches.length + ')';

      if (matches.length === 0) {
        grid.innerHTML = '';
        emptyMsg.classList.remove('hidden');
      } else {
        emptyMsg.classList.add('hidden');
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }

      sec.scrollIntoView({ behavior: 'smooth', block: 'start' });
      return false;
    }

    function clearSearch() {
      var input = document.getElementById('search-input');
      if (input) input.value = '';
      var sec = document.getElementById('search-results-section');
      if (sec) sec.classList.add('hidden');
    }

    // ============================================================
    // GIỎ HÀNG / DANH SÁCH XE CHỌN
    // ============================================================
    function findProduct(id) {
      return PRODUCTS.find(function (p) { return p.id === id; });
    }

    function updateCartUI() {
      var badge = document.getElementById('cart-count-badge');
      var container = document.getElementById('cart-items-container');
      var totalEl = document.getElementById('cart-total-price');

      var totalQty = cart.reduce(function (sum, item) { return sum + item.qty; }, 0);
      if (badge) badge.textContent = totalQty;

      if (!container) return;
      if (cart.length === 0) {
        container.innerHTML =
          '<div class="text-center py-10 text-gray-500 text-[13px] space-y-2">' +
            '<i class="fa-solid fa-car text-3xl text-gray-300"></i>' +
            '<p>Chưa có xe hoặc dịch vụ nào được chọn.</p>' +
            '<p class="text-[12px]">Bấm <strong>Chọn xe</strong> để thêm vào danh sách báo giá nhanh.</p>' +
          '</div>';
        if (totalEl) totalEl.textContent = '0₫';
        return;
      }

      var totalMoney = 0;
      container.innerHTML = cart.map(function (item) {
        var p = findProduct(item.id);
        if (!p) return '';
        var lineTotal = p.salePrice * item.qty;
        totalMoney += lineTotal;
        return (
          '<div class="flex gap-3 p-2.5 rounded-xl border border-gray-200 bg-white">' +
            '<img src="' + driveUrl(p.driveId, 240) + '" alt="' + p.name + '" class="w-16 h-14 object-cover rounded-lg shrink-0 bg-gray-100" ' +
              'onerror="handleDriveImgError(this, \'' + p.driveId + '\', \'Xe\')" />' +
            '<div class="flex-1 min-w-0">' +
              '<p class="text-[12.5px] font-bold text-gray-800 leading-snug break-words">' + p.name + '</p>' +
              '<p class="text-[11.5px] text-sale font-bold mt-0.5">' + formatVND(p.salePrice) + ' / ' + p.unit + '</p>' +
              '<div class="flex items-center justify-between mt-2">' +
                '<div class="inline-flex items-center border border-gray-300 rounded-lg overflow-hidden">' +
                  '<button type="button" onclick="changeCartQty(\'' + p.id + '\', -1)" class="w-7 h-7 bg-gray-50 hover:bg-gray-100 text-xs font-bold">-</button>' +
                  '<span class="px-2.5 text-[12px] font-semibold">' + item.qty + ' ' + p.unit + '</span>' +
                  '<button type="button" onclick="changeCartQty(\'' + p.id + '\', 1)" class="w-7 h-7 bg-gray-50 hover:bg-gray-100 text-xs font-bold">+</button>' +
                '</div>' +
                '<button type="button" onclick="removeFromCart(\'' + p.id + '\')" class="text-gray-400 hover:text-sale text-xs" aria-label="Xóa"><i class="fa-solid fa-trash-can"></i></button>' +
              '</div>' +
            '</div>' +
          '</div>'
        );
      }).join('');

      if (totalEl) totalEl.textContent = formatVND(totalMoney);
    }

    function addToCart(id) {
      var p = findProduct(id);
      if (!p) return;
      var existing = cart.find(function (item) { return item.id === id; });
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ id: id, qty: 1 });
      }
      saveCart();
      updateCartUI();
      showToast('Đã thêm "' + p.name + '" vào giỏ xe');
    }

    function changeCartQty(id, delta) {
      var existing = cart.find(function (item) { return item.id === id; });
      if (!existing) return;
      existing.qty += delta;
      if (existing.qty <= 0) {
        cart = cart.filter(function (item) { return item.id !== id; });
      }
      saveCart();
      updateCartUI();
    }

    function removeFromCart(id) {
      cart = cart.filter(function (item) { return item.id !== id; });
      saveCart();
      updateCartUI();
    }

    function openCartDrawer() {
      document.getElementById('cart-backdrop').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
      document.body.classList.add('qt-no-scroll');
    }

    function closeCartDrawer() {
      document.getElementById('cart-backdrop').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
      document.body.classList.remove('qt-no-scroll');
    }

    function buildCartSummaryText() {
      var lines = ['YÊU CẦU ĐẶT XE - QUẢNG THUẬN TRAVEL'];
      var total = 0;
      cart.forEach(function (item) {
        var p = findProduct(item.id);
        if (!p) return;
        var sub = p.salePrice * item.qty;
        total += sub;
        lines.push('- ' + p.name + ': ' + item.qty + ' ' + p.unit + ' (' + formatVND(sub) + ')');
      });
      lines.push('Tổng tạm tính: ' + formatVND(total));
      lines.push('Hotline hỗ trợ: 0905.383.484');
      return lines.join('\n');
    }

    function copyTextSafe(text) {
      try {
        var ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        var ok = document.execCommand('copy');
        document.body.removeChild(ta);
        return ok;
      } catch (e) {
        return false;
      }
    }

    function copyCartSummary() {
      if (cart.length === 0) {
        showToast('Giỏ xe đang trống!');
        return;
      }
      var ok = copyTextSafe(buildCartSummaryText());
      showToast(ok ? 'Đã sao chép danh sách xe. Bạn có thể dán gửi Zalo!' : 'Vui lòng chọn lại để sao chép.');
    }

    function sendCartToQuoteForm() {
      if (cart.length === 0) {
        showToast('Vui lòng chọn ít nhất 1 xe hoặc dịch vụ trước.');
        return;
      }
      var first = findProduct(cart[0].id);
      var sel = document.getElementById('q-service');
      if (sel && first) {
        for (var i = 0; i < sel.options.length; i++) {
          if (sel.options[i].value.indexOf(first.name) === 0) {
            sel.selectedIndex = i;
            break;
          }
        }
      }
      var note = document.getElementById('q-pickup');
      if (note) note.value = buildCartSummaryText();
      closeCartDrawer();
      var formSec = document.getElementById('form-bao-gia');
      if (formSec) formSec.scrollIntoView({ behavior: 'smooth', block: 'start' });
      showToast('Đã điền danh sách xe vào form báo giá!');
    }

    // ============================================================
    // MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT & THÔNG BÁO
    // ============================================================
    function openProductModal(id) {
      var p = findProduct(id);
      if (!p) return;
      var pct = calcDiscountPercent(p.origPrice, p.salePrice);
      document.getElementById('pm-title').textContent = p.name;
      document.getElementById('pm-body').innerHTML =
        '<div class="grid grid-cols-1 sm:grid-cols-2 gap-4">' +
          '<div class="relative rounded-xl overflow-hidden bg-gray-100 aspect-[4/3]">' +
            (pct > 0 ? '<span class="qt-sale-badge">-' + pct + '%</span>' : '') +
            '<img src="' + driveUrl(p.driveId, 900) + '" alt="' + p.name + '" class="w-full h-full object-cover" ' +
              'onerror="handleDriveImgError(this, \'' + p.driveId + '\', \'' + p.name.replace(/'/g, '') + '\')" />' +
          '</div>' +
          '<div class="flex flex-col justify-between gap-3">' +
            '<div class="space-y-2">' +
              '<p class="text-[12px] font-semibold uppercase text-brand">' + p.catLabel + '</p>' +
              '<div class="flex items-baseline gap-2">' +
                '<span class="text-[20px] font-extrabold text-sale">' + formatVND(p.salePrice) + '</span>' +
                '<span class="text-[13px] text-gray-500">/' + p.unit + '</span>' +
                '<span class="text-[13px] text-gray-400 line-through">' + formatVND(p.origPrice) + '</span>' +
              '</div>' +
              '<p class="text-[13px] text-gray-700 leading-relaxed">' + p.desc + '</p>' +
              '<ul class="text-[12.5px] text-gray-600 space-y-1 pt-1">' +
                '<li><strong>Sức chứa:</strong> ' + p.seats + '</li>' +
                '<li><strong>Hình thức:</strong> ' + p.transmissionLabel + '</li>' +
                '<li><strong>Nhiên liệu:</strong> ' + p.fuel + '</li>' +
                '<li><strong>Giao xe:</strong> 20 An Thượng 39, Mỹ An / Sân bay Đà Nẵng</li>' +
              '</ul>' +
            '</div>' +
            '<div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-2">' +
              '<button type="button" onclick="addToCart(\'' + p.id + '\'); closeProductModal(); openCartDrawer();" ' +
                'class="h-10 rounded-lg bg-brand hover:bg-brand-dark text-white text-[13px] font-bold transition">' +
                '<i class="fa-solid fa-cart-plus mr-1.5"></i>Chọn xe này</button>' +
              '<a href="https://zalo.me/0905383484" target="_blank" rel="noopener noreferrer" ' +
                'class="h-10 rounded-lg bg-[#0068ff] hover:bg-[#0052cc] text-white text-[13px] font-bold flex items-center justify-center transition">' +
                'Zalo 0905.383.484</a>' +
            '</div>' +
          '</div>' +
        '</div>';
      var modal = document.getElementById('product-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.classList.add('qt-no-scroll');
    }

    function closeProductModal() {
      var modal = document.getElementById('product-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.classList.remove('qt-no-scroll');
    }

    function openNewsModal(id) {
      var n = NEWS_ARTICLES.find(function (a) { return a.id === id; });
      if (!n) return;
      document.getElementById('nm-category').textContent = n.catLabel + ' · ' + n.date;
      var paragraphs = n.content.map(function (text) {
        return '<p class="text-[14px] text-gray-700 leading-relaxed">' + text + '</p>';
      }).join('');
      document.getElementById('nm-body').innerHTML =
        '<div class="space-y-4">' +
          '<h3 class="text-[19px] sm:text-[22px] font-extrabold text-brand leading-tight">' + n.title + '</h3>' +
          '<div class="rounded-xl overflow-hidden bg-gray-100 aspect-[16/9]">' +
            '<img src="' + driveUrl(n.driveId, 900) + '" alt="' + n.title + '" class="w-full h-full object-cover" ' +
              'onerror="handleDriveImgError(this, \'' + n.driveId + '\', \'Tin+Tuc\')" />' +
          '</div>' +
          paragraphs +
          '<div class="p-4 rounded-xl bg-brand-light border border-blue-100 text-[13px] text-gray-800">' +
            'Cần tư vấn đặt xe Đà Nẵng? Liên hệ ngay <strong>Quảng Thuận Travel</strong> qua SĐT/Zalo: <a href="tel:0905383484" class="font-bold text-brand hover:underline">0905.383.484</a>.' +
          '</div>' +
        '</div>';
      var modal = document.getElementById('news-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.classList.add('qt-no-scroll');
    }

    function closeNewsModal() {
      var modal = document.getElementById('news-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.classList.remove('qt-no-scroll');
    }

    function showInfoModal(title, htmlBody, actionsHtml) {
      document.getElementById('im-title').textContent = title;
      document.getElementById('im-body').innerHTML = htmlBody;
      document.getElementById('im-actions').innerHTML = actionsHtml || (
        '<button type="button" onclick="closeInfoModal()" class="px-4 py-2 rounded-lg bg-brand text-white text-[13px] font-semibold">Đóng</button>'
      );
      var modal = document.getElementById('info-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeInfoModal() {
      var modal = document.getElementById('info-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    var toastTimer = null;
    function showToast(msg) {
      var box = document.getElementById('toast-box');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(function () {
        box.classList.add('hidden');
      }, 2600);
    }

    // XỬ LÝ FORM YÊU CẦU BÁO GIÁ (KHÔNG DÙNG ALERT)
    var lastQuoteText = '';
    function handleQuoteSubmit(ev) {
      ev.preventDefault();
      var name = document.getElementById('q-name').value.trim();
      var phone = document.getElementById('q-phone').value.trim();
      var service = document.getElementById('q-service').value.trim();
      var start = document.getElementById('q-start').value;
      var end = document.getElementById('q-end').value;
      var pickup = document.getElementById('q-pickup').value.trim();

      if (!name || !phone || !service) {
        showInfoModal('Thiếu thông tin', '<p>Vui lòng nhập đầy đủ Họ tên, Số điện thoại và chọn loại xe / dịch vụ.</p>');
        return false;
      }

      lastQuoteText =
        'YÊU CẦU BÁO GIÁ - QUẢNG THUẬN TRAVEL\n' +
        'Họ tên: ' + name + '\n' +
        'SĐT/Zalo: ' + phone + '\n' +
        'Dịch vụ: ' + service + '\n' +
        (start ? 'Ngày nhận: ' + start + '\n' : '') +
        (end ? 'Ngày trả: ' + end + '\n' : '') +
        (pickup ? 'Ghi chú: ' + pickup : '');

      var html =
        '<p class="text-green-700 font-semibold"><i class="fa-solid fa-circle-check mr-1.5"></i>Đã ghi nhận yêu cầu báo giá của quý khách!</p>' +
        '<div class="p-3 rounded-xl bg-gray-50 border border-gray-200 text-[12.5px] whitespace-pre-line">' + lastQuoteText + '</div>' +
        '<p class="text-[12.5px] text-gray-600">Để được giữ xe và phản hồi ngay lập tức, quý khách bấm <strong>Sao chép &amp; Mở Zalo</strong> gửi đến <strong>0905.383.484</strong>.</p>';

      var actions =
        '<button type="button" onclick="copyLastQuoteAndOpenZalo()" class="px-4 py-2 rounded-lg bg-[#0068ff] hover:bg-[#0052cc] text-white text-[13px] font-bold">Sao chép &amp; Mở Zalo</button>' +
        '<button type="button" onclick="closeInfoModal()" class="px-4 py-2 rounded-lg border border-gray-300 bg-white text-gray-700 text-[13px] font-semibold">Đóng</button>';

      showInfoModal('Gửi yêu cầu thành công', html, actions);
      document.getElementById('quote-form').reset();
      return false;
    }

    function copyLastQuoteAndOpenZalo() {
      copyTextSafe(lastQuoteText);
      showToast('Đã sao chép nội dung báo giá!');
      window.open('https://zalo.me/0905383484', '_blank', 'noopener,noreferrer');
    }

    // ============================================================
    // HERO BANNER SLIDER TỰ TRƯỢT MỖI 3 GIÂY (HỖ TRỢ SWIPE MOBILE)
    // ============================================================
    var currentSlide = 0;
    var slideInterval = null;
    var totalSlides = 2;

    function goToSlide(index) {
      var slides = document.querySelectorAll('.qt-slide');
      var dots = document.querySelectorAll('.slider-dot');
      currentSlide = (index + totalSlides) % totalSlides;

      slides.forEach(function (s, i) {
        s.classList.toggle('active', i === currentSlide);
      });
      dots.forEach(function (d, i) {
        if (i === currentSlide) {
          d.classList.remove('w-2.5', 'bg-white/60');
          d.classList.add('w-7', 'bg-accent');
        } else {
          d.classList.remove('w-7', 'bg-accent');
          d.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function startSliderAuto() {
      stopSliderAuto();
      slideInterval = setInterval(function () {
        goToSlide(currentSlide + 1);
      }, 3000); // Tự trượt 3 giây đúng yêu cầu
    }

    function stopSliderAuto() {
      if (slideInterval) {
        clearInterval(slideInterval);
        slideInterval = null;
      }
    }

    // ============================================================
    // KHỞI TẠO TOÀN BỘ SỰ KIỆN KHI TRANG TẢI XONG
    // ============================================================
    window.addEventListener('DOMContentLoaded', function () {
      try {
        renderAllProductSections();
        renderPriceTable('tu-lai');
        renderNews('all');
        updateCartUI();

        // Slider controls
        document.getElementById('slider-prev').addEventListener('click', function () {
          goToSlide(currentSlide - 1);
          startSliderAuto();
        });
        document.getElementById('slider-next').addEventListener('click', function () {
          goToSlide(currentSlide + 1);
          startSliderAuto();
        });
        document.querySelectorAll('.slider-dot').forEach(function (dot) {
          dot.addEventListener('click', function () {
            goToSlide(parseInt(dot.getAttribute('data-dot'), 10));
            startSliderAuto();
          });
        });

        var sliderEl = document.getElementById('hero-slider');
        sliderEl.addEventListener('mouseenter', stopSliderAuto);
        sliderEl.addEventListener('mouseleave', startSliderAuto);

        // Touch swipe trên điện thoại cho banner
        var touchStartX = 0;
        sliderEl.addEventListener('touchstart', function (e) {
          touchStartX = e.changedTouches[0].screenX;
          stopSliderAuto();
        }, { passive: true });
        sliderEl.addEventListener('touchend', function (e) {
          var diff = e.changedTouches[0].screenX - touchStartX;
          if (Math.abs(diff) > 40) {
            goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
          }
          startSliderAuto();
        }, { passive: true });

        startSliderAuto();

        // Filter Số sàn / Số tự động
        document.querySelectorAll('.trans-filter-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            activateTransmissionFilter(btn.getAttribute('data-trans'));
          });
        });

        // Tabs bảng giá
        document.querySelectorAll('.price-tab-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            document.querySelectorAll('.price-tab-btn').forEach(function (b) { b.classList.remove('active'); });
            btn.classList.add('active');
            renderPriceTable(btn.getAttribute('data-price-tab'));
          });
        });

        // Tabs danh mục tin tức
        document.querySelectorAll('.news-cat-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            document.querySelectorAll('.news-cat-btn').forEach(function (b) { b.classList.remove('active'); });
            btn.classList.add('active');
            renderNews(btn.getAttribute('data-news-cat'));
          });
        });

        // Cart drawer events
        document.getElementById('open-cart-btn').addEventListener('click', openCartDrawer);
        document.getElementById('close-cart-btn').addEventListener('click', closeCartDrawer);
        document.getElementById('cart-backdrop').addEventListener('click', closeCartDrawer);

        // Mobile drawer events
        var mobileDrawer = document.getElementById('mobile-drawer');
        var mobileBackdrop = document.getElementById('mobile-drawer-backdrop');
        function openMobileMenu() {
          mobileBackdrop.classList.remove('hidden');
          mobileDrawer.classList.remove('-translate-x-full');
          document.body.classList.add('qt-no-scroll');
        }
        function closeMobileMenu() {
          mobileBackdrop.classList.add('hidden');
          mobileDrawer.classList.add('-translate-x-full');
          document.body.classList.remove('qt-no-scroll');
        }
        document.getElementById('mobile-menu-btn').addEventListener('click', openMobileMenu);
        document.getElementById('close-mobile-menu-btn').addEventListener('click', closeMobileMenu);
        mobileBackdrop.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach(function (link) {
          link.addEventListener('click', closeMobileMenu);
        });
        document.querySelectorAll('.mobile-acc-btn').forEach(function (accBtn) {
          accBtn.addEventListener('click', function () {
            var panel = accBtn.nextElementSibling;
            var icon = accBtn.querySelector('i');
            if (panel) panel.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
          });
        });

        // Đóng modal khi bấm nền ngoài
        ['product-modal', 'news-modal', 'info-modal'].forEach(function (id) {
          var m = document.getElementById(id);
          m.addEventListener('click', function (ev) {
            if (ev.target === m) {
              m.classList.add('hidden');
              m.classList.remove('flex');
              document.body.classList.remove('qt-no-scroll');
            }
          });
        });

        // Nút lên đầu trang
        var topBtn = document.getElementById('back-to-top-btn');
        window.addEventListener('scroll', function () {
          if (window.scrollY > 360) {
            topBtn.classList.remove('hidden');
          } else {
            topBtn.classList.add('hidden');
          }
        }, { passive: true });
        topBtn.addEventListener('click', function () {
          window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // Tìm kiếm nhanh khi gõ
        var searchTimer = null;
        document.getElementById('search-input').addEventListener('input', function () {
          clearTimeout(searchTimer);
          var val = this.value.trim();
          if (!val) {
            document.getElementById('search-results-section').classList.add('hidden');
            return;
          }
          searchTimer = setTimeout(function () {
            handleSearchSubmit({ preventDefault: function () {} });
          }, 350);
        });
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    });
  </script>
</body>
</html>
