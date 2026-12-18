<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Xe Du Lịch Gia Hân Travel - Thuê Xe Tự Lái & Có Tài Đà Nẵng | giahantravel.com</title>
    <meta name="description" content="Xe Du Lịch Gia Hân Travel (giahantravel.com) - Cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà, Huế. Hotline: 0935.565.986.">

    <!-- Ảnh Thumbnail chuẩn khi chia sẻ link trang web (sử dụng Logo Gia Hân Travel) -->
    <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w256">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://giahantravel.com/">
    <meta property="og:title" content="Xe Du Lịch Gia Hân Travel - Cho Thuê Xe Uy Tín Tại Đà Nẵng">
    <meta property="og:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng. Hotline: 0935.565.986.">
    <meta property="og:image" content="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w1000">
    <meta property="og:image:width" content="1000">
    <meta property="og:image:height" content="1000">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Xe Du Lịch Gia Hân Travel - giahantravel.com">
    <meta name="twitter:description" content="Dịch vụ cho thuê xe tự lái & có tài xế uy tín hàng đầu tại Đà Nẵng. Hotline: 0935.565.986.">
    <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w1000">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Inter chuẩn Flatsome hiện đại -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0B4F8C',   /* Xanh dương chủ đạo theo màu logo du lịch */
                            dark: '#073661',      /* Xanh navy đậm */
                            light: '#EBF4FC',     /* Xanh nền nhạt */
                            accent: '#E8741A',    /* Cam vàng điểm nhấn */
                            accentHover: '#CF6210',
                            sale: '#D26E4B'       /* Màu badge giảm giá chuẩn Flatsome */
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Chống tràn viền và lệch phải tuyệt đối trên mọi màn hình */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100vw;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            color: #333333;
            background-color: #ffffff;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình */
        .ux-container {
            width: 96%;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 1024px) {
            .ux-container {
                width: 98%;
                max-width: 98vw;
            }
        }

        /* Tỷ lệ banner chuẩn: Mobile 300x250, Desktop 1920x1000 */
        .hero-slider-box {
            width: 100%;
            max-width: 300px;
            height: 250px;
            margin-left: auto;
            margin-right: auto;
        }
        @media (min-width: 360px) and (max-width: 767px) {
            /* Giữ đúng tỷ lệ 300x250 nhưng phủ gọn đẹp khung di động */
            .hero-slider-box {
                width: 100%;
                max-width: 100%;
                height: auto;
                aspect-ratio: 300 / 250;
            }
        }
        @media (min-width: 768px) {
            .hero-slider-box {
                width: 100%;
                max-width: 100%;
                height: auto;
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Hiệu ứng dropdown chuẩn Flatsome */
        .nav-item-has-children:hover > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
        }

        /* Tiêu đề section chuẩn Flatsome UX Builder (line ngang hai bên) */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #ececec;
            padding-bottom: 8px;
            margin-bottom: 16px;
        }
        .flatsome-section-title h2 {
            position: relative;
            margin-bottom: -10px;
            padding-bottom: 8px;
            border-bottom: 2px solid #0B4F8C;
        }

        /* Ẩn thanh cuộn nhưng vẫn cuộn mượt cho danh mục ngang trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(11, 79, 140, 0.45); }
            70% { box-shadow: 0 0 0 10px rgba(11, 79, 140, 0); }
            100% { box-shadow: 0 0 0 0 rgba(11, 79, 140, 0); }
        }
        .pulse-btn {
            animation: softPulse 2.2s infinite;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- =========================================================
         HEADER CHUẨN FLATSOME (2 HÀNG: HÀNG TRÊN LOGO-TÌM KIẾM-GIỎ HÀNG, HÀNG DƯỚI DANH MỤC)
         Không hiển thị thanh UXBuilder, không đặt nút Gọi ngay trên Header
    ========================================================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: Logo nhỏ gọn + Ô tìm kiếm + Giỏ hàng -->
        <div class="ux-container py-2 md:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
            <!-- Nút Menu Mobile -->
            <button id="mobileMenuOpenBtn" type="button" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-brand-light shrink-0">
                <i class="fa-solid fa-bars text-base"></i>
            </button>

            <!-- Logo chỉnh gọn nhỏ lại -->
            <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                <img
                    src="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w400"
                    onerror="handleDriveImgError(this, '1oYqffgIIvtULFINmYinok0I_4tYao_wd', 'GIA HAN TRAVEL')"
                    alt="Logo Xe Du Lịch Gia Hân Travel"
                    class="h-9 sm:h-10 md:h-11 w-auto max-w-[115px] object-contain rounded"
                >
                <div class="hidden sm:flex flex-col leading-tight">
                    <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight uppercase">Gia Hân Travel</span>
                    <span class="text-[10px] text-slate-500 font-medium">giahantravel.com</span>
                </div>
            </a>

            <!-- Thanh tìm kiếm (Hàng trên) -->
            <div class="flex-1 max-w-xl mx-1 sm:mx-4">
                <div class="relative flex items-center w-full">
                    <input
                        id="headerSearchInput"
                        type="text"
                        placeholder="Tìm xe tự lái, có tài, tuyến Đà Nẵng..."
                        class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full focus:outline-none focus:bg-white focus:border-brand-primary transition-colors"
                    >
                    <button id="headerSearchBtn" type="button" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 flex items-center justify-center rounded-full bg-brand-primary text-white hover:bg-brand-dark transition-colors">
                        <i class="fa-solid fa-magnifying-glass text-xs"></i>
                    </button>
                </div>
            </div>

            <!-- Giỏ hàng (Hàng trên - Không đặt nút Gọi ngay để chống tràn viền) -->
            <button id="cartOpenBtn" type="button" class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-full border border-slate-200 hover:border-brand-primary hover:bg-brand-light text-brand-primary transition-colors shrink-0">
                <i class="fa-solid fa-cart-shopping text-sm md:text-base"></i>
                <span class="hidden md:inline text-xs font-semibold text-slate-700">Giỏ xe</span>
                <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[19px] h-[19px] px-1 text-[10px] font-bold text-white bg-brand-accent rounded-full">0</span>
            </button>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục chuẩn Flatsome (1 hàng liền trên máy tính, không xuống dòng) -->
        <nav class="hidden lg:block bg-brand-primary text-white border-t border-brand-dark/30 w-full">
            <div class="ux-container">
                <ul class="flex items-center justify-center gap-3 xl:gap-6 h-10 text-[12px] xl:text-[13px] font-semibold uppercase tracking-wide">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center">Trang chủ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center">Giới thiệu</a>
                    </li>

                    <!-- Dropdown Thuê xe tự lái -->
                    <li class="relative nav-item-has-children shrink-0">
                        <a href="#thue-xe-tu-lai" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center gap-1">
                            <span>Thuê xe tự lái</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown absolute left-0 top-full w-64 bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-100 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#xe-4-cho-tu-lai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 4 chỗ tự lái</a></li>
                            <li><a href="#xe-5-cho-tu-lai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 5 chỗ tự lái</a></li>
                            <li><a href="#xe-7-cho-tu-lai" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 7 chỗ tự lái</a></li>
                            <li><a href="#xe-dien-vinfast" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe điện (VinFast VF5, VF6, VF7...)</a></li>
                            <li><a href="#loc-hop-so" onclick="filterByTransmission('all')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe số sàn / Số tự động</a></li>
                        </ul>
                    </li>

                    <!-- Dropdown Thuê xe có tài xế -->
                    <li class="relative nav-item-has-children shrink-0">
                        <a href="#thue-xe-co-tai" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center gap-1">
                            <span>Thuê xe có tài xế</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown absolute left-0 top-full w-60 bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-100 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-4')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 4 chỗ có tài</a></li>
                            <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-7')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 7 chỗ có tài</a></li>
                            <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-16')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 16 chỗ</a></li>
                            <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-29')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe 29 chỗ</a></li>
                            <li><a href="#thue-xe-co-tai" onclick="highlightProduct('cotai-limo')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe Limousine cao cấp</a></li>
                        </ul>
                    </li>

                    <!-- Dropdown Dịch vụ & Tuyến điểm -->
                    <li class="relative nav-item-has-children shrink-0">
                        <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center gap-1">
                            <span>Dịch vụ &amp; Tuyến điểm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <ul class="nav-dropdown absolute left-0 top-full w-64 bg-white text-slate-700 shadow-xl rounded-b-lg border border-slate-100 py-1.5 z-50 normal-case font-medium text-[13px]">
                            <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-sanbay')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Đưa đón sân bay Đà Nẵng</a></li>
                            <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hoian')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
                            <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-bana')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
                            <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-hue')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe đi Huế – Lăng Cô</a></li>
                            <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-cuoi')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe cưới hỏi / Sự kiện</a></li>
                            <li><a href="#dich-vu-tuyen-diem" onclick="highlightProduct('dv-thang')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand-primary">Thuê xe theo tháng</a></li>
                        </ul>
                    </li>

                    <li class="shrink-0">
                        <a href="#bang-gia" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center">Bảng giá</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="whitespace-nowrap py-2.5 px-1.5 hover:text-amber-300 transition-colors inline-flex items-center">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn nhanh trên Mobile (nhỏ gọn, đẹp mắt) -->
        <div class="lg:hidden bg-brand-primary text-white border-t border-brand-dark/20 w-full">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2 text-[11px] font-semibold">
                <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 rounded bg-white/15 hover:bg-white/25">Trang chủ</a>
                <a href="#xe-4-cho-tu-lai" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Xe 4 chỗ</a>
                <a href="#xe-5-cho-tu-lai" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Xe 5 chỗ</a>
                <a href="#xe-7-cho-tu-lai" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Xe 7 chỗ</a>
                <a href="#xe-dien-vinfast" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Xe điện VinFast</a>
                <a href="#thue-xe-co-tai" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Xe có tài</a>
                <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Tuyến điểm</a>
                <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 rounded hover:bg-white/20">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- MENU DRAWER MOBILE (Phản hồi đầy đủ danh mục cha - con) -->
    <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-3.5 border-b border-slate-200 bg-brand-primary text-white">
            <div class="flex items-center gap-2">
                <img src="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w200" onerror="handleDriveImgError(this, '1oYqffgIIvtULFINmYinok0I_4tYao_wd', 'GH')" alt="Logo" class="h-8 w-auto bg-white rounded p-0.5 object-contain">
                <span class="text-sm font-bold">Gia Hân Travel</span>
            </div>
            <button id="mobileMenuCloseBtn" type="button" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full bg-white/15 hover:bg-white/25">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto py-2 text-[13px] font-medium text-slate-700 divide-y divide-slate-100">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand-primary font-semibold">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand-primary font-semibold">Giới thiệu</a>

            <!-- Accordion Thuê xe tự lái -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold hover:bg-brand-light hover:text-brand-primary">
                    <span>Thuê xe tự lái</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-slate-50 pl-6 pr-4 py-1 text-xs space-y-1">
                    <a href="#xe-4-cho-tu-lai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 4 chỗ tự lái</a>
                    <a href="#xe-5-cho-tu-lai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 5 chỗ tự lái</a>
                    <a href="#xe-7-cho-tu-lai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 7 chỗ tự lái</a>
                    <a href="#xe-dien-vinfast" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#loc-hop-so" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Accordion Thuê xe có tài xế -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold hover:bg-brand-light hover:text-brand-primary">
                    <span>Thuê xe có tài xế</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-slate-50 pl-6 pr-4 py-1 text-xs space-y-1">
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 4 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 7 chỗ có tài</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 16 chỗ</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe 29 chỗ</a>
                    <a href="#thue-xe-co-tai" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Accordion Dịch vụ & Tuyến điểm -->
            <div>
                <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold hover:bg-brand-light hover:text-brand-primary">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <i class="fa-solid fa-chevron-down text-xs transition-transform"></i>
                </button>
                <div class="hidden bg-slate-50 pl-6 pr-4 py-1 text-xs space-y-1">
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Đưa đón sân bay Đà Nẵng</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block py-2 text-slate-600 hover:text-brand-primary">Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand-primary font-semibold">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand-primary font-semibold">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand-primary font-semibold">Liên hệ</a>
        </div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-brand-primary"><i class="fa-solid fa-phone mr-1.5"></i>0935.565.986</p>
            <p><i class="fa-solid fa-location-dot mr-1.5 text-brand-accent"></i>TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng</p>
        </div>
    </aside>

    <!-- =========================================================
         BANNER SLIDER TỰ TRƯỢT 3 GIÂY (2 ẢNH BẰNG NHAU)
         Máy tính: tỷ lệ 1920 × 1000 px | Điện thoại: tỷ lệ 300 × 250 px
         Chữ nổi bật, cách xa viền banner, hình & chữ nằm gọn trong banner
    ========================================================== -->
    <section id="trang-chu" class="w-full py-2.5 md:py-3 bg-slate-50">
        <div class="ux-container">
            <div id="heroSlider" class="hero-slider-box relative overflow-hidden rounded-xl shadow-md bg-brand-dark select-none">
                <div id="heroTrack" class="flex w-full h-full transition-transform duration-700 ease-in-out">

                    <!-- SLIDE 1: THUÊ XE TỰ LÁI & XE ĐIỆN VINFAST ĐÀ NẴNG -->
                    <div class="w-full h-full shrink-0 relative flex items-center bg-gradient-to-r from-[#06294A] via-[#0B4F8C] to-[#136AB5]">
                        <!-- Ảnh xe thực tế nằm gọn bên phải trong khung banner -->
                        <div class="absolute inset-0 opacity-20 md:opacity-100 md:static md:w-[48%] md:order-2 h-full flex items-center justify-center p-4 md:p-10 lg:p-14 pointer-events-none">
                            <img
                                src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1200"
                                onerror="handleDriveImgError(this, '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', 'GIA HAN TRAVEL')"
                                alt="Xe Du Lịch Gia Hân Travel Đà Nẵng"
                                class="w-full h-full md:h-[78%] object-cover rounded-xl md:shadow-2xl md:border-4 md:border-white/25"
                            >
                        </div>

                        <!-- Nội dung chữ cách xa 4 viền banner tuyệt đối, không thiếu chữ trên cả Mobile và Desktop -->
                        <div class="relative z-10 w-full md:w-[52%] md:order-1 h-full flex flex-col justify-center px-8 py-6 sm:px-12 sm:py-8 md:pl-16 lg:pl-24 md:pr-6 lg:pr-10 text-white">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                Gia Hân Travel • Đà Nẵng
                            </p>
                            <h1 class="text-[17px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold leading-tight drop-shadow mb-2 md:mb-4">
                                THUÊ XE TỰ LÁI &amp; XE ĐIỆN ĐỜI MỚI
                            </h1>
                            <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-snug mb-3 md:mb-6 max-w-xl">
                                Đủ dòng 4 - 5 - 7 chỗ &amp; VinFast VF5, VF6, VF7. Giao xe tận nơi tại Đà Nẵng, thủ tục nhanh gọn.
                            </p>
                            <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#thue-xe-tu-lai" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] md:text-sm shadow-lg transition-colors">
                                    <span>Xem danh sách xe</span>
                                    <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                </a>
                                <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] md:text-sm transition-colors">
                                    <span>Nhận báo giá</span>
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- SLIDE 2: THUÊ XE CÓ TÀI XẾ & TUYẾN ĐIỂM MIỀN TRUNG -->
                    <div class="w-full h-full shrink-0 relative flex items-center bg-gradient-to-r from-[#083358] via-[#0E5490] to-[#1D6DA8]">
                        <!-- Ảnh xe Limousine & Du lịch nằm gọn bên phải trong khung banner -->
                        <div class="absolute inset-0 opacity-20 md:opacity-100 md:static md:w-[48%] md:order-2 h-full flex items-center justify-center p-4 md:p-10 lg:p-14 pointer-events-none">
                            <img
                                src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1200"
                                onerror="handleDriveImgError(this, '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', 'LIMOUSINE GIA HAN')"
                                alt="Thuê xe có tài xế và Limousine Gia Hân Travel"
                                class="w-full h-full md:h-[78%] object-cover rounded-xl md:shadow-2xl md:border-4 md:border-white/25"
                            >
                        </div>

                        <!-- Nội dung chữ cách xa 4 viền banner -->
                        <div class="relative z-10 w-full md:w-[52%] md:order-1 h-full flex flex-col justify-center px-8 py-6 sm:px-12 sm:py-8 md:pl-16 lg:pl-24 md:pr-6 lg:pr-10 text-white">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                Đưa Đón Sân Bay • Du Lịch Miền Trung
                            </p>
                            <h2 class="text-[17px] sm:text-xl md:text-3xl lg:text-5xl font-extrabold leading-tight drop-shadow mb-2 md:mb-4">
                                XE CÓ TÀI 4 – 29 CHỖ &amp; LIMOUSINE
                            </h2>
                            <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-snug mb-3 md:mb-6 max-w-xl">
                                Chuyên tuyến Hội An, Bà Nà Hills, Núi Thần Tài, Huế – Lăng Cô, xe cưới hỏi &amp; hợp đồng tháng giá tốt.
                            </p>
                            <div class="flex flex-wrap items-center gap-2 md:gap-3">
                                <a href="#dich-vu-tuyen-diem" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[11px] md:text-sm shadow-lg transition-colors">
                                    <span>Xem tuyến điểm</span>
                                    <i class="fa-solid fa-route text-[10px] md:text-xs"></i>
                                </a>
                                <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3 py-1.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white font-semibold text-[11px] md:text-sm transition-colors">
                                    <span>Bảng giá 2026</span>
                                </a>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng slider gọn ở sát mép trái/phải không đè chữ -->
                <button id="sliderPrevBtn" type="button" aria-label="Banner trước" class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-chevron-left text-[11px] md:text-sm"></i>
                </button>
                <button id="sliderNextBtn" type="button" aria-label="Banner tiếp theo" class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-black/55 text-white flex items-center justify-center transition-colors">
                    <i class="fa-solid fa-chevron-right text-[11px] md:text-sm"></i>
                </button>

                <!-- Dấu chấm chỉ thị slide -->
                <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" data-slide="0" aria-label="Slide 1" class="slider-dot w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-amber-400 transition-all"></button>
                    <button type="button" data-slide="1" aria-label="Slide 2" class="slider-dot w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- =========================================================
         THANH KẾT QUẢ TÌM KIẾM (Hiện tự động khi người dùng nhập tìm kiếm)
    ========================================================== -->
    <section id="searchResultsSection" class="hidden ux-container py-5 border-b border-slate-200">
        <div class="flatsome-section-title">
            <h2 class="text-sm sm:text-base font-bold uppercase text-brand-primary">
                Kết quả tìm kiếm: <span id="searchKeywordLabel" class="text-brand-accent"></span>
            </h2>
            <button id="clearSearchBtn" type="button" class="text-xs font-semibold text-slate-500 hover:text-brand-primary">
                <i class="fa-solid fa-xmark mr-1"></i>Xóa tìm kiếm
            </button>
        </div>
        <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- =========================================================
         KHỐI DANH MỤC NHANH TRANG CHỦ (Chữ nhỏ gọn, 1 hàng mượt chuẩn UX Builder)
    ========================================================== -->
    <section class="ux-container pt-4 pb-2">
        <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-1">
            <a href="#xe-4-cho-tu-lai" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Xe 4 chỗ tự lái</a>
            <a href="#xe-5-cho-tu-lai" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Xe 5 chỗ tự lái</a>
            <a href="#xe-7-cho-tu-lai" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Xe 7 chỗ tự lái</a>
            <a href="#xe-dien-vinfast" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Xe điện VinFast</a>
            <a href="#loc-hop-so" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Số sàn / Số tự động</a>
            <a href="#thue-xe-co-tai" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Xe có tài xế</a>
            <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap px-3 py-1.5 rounded-full bg-slate-100 hover:bg-brand-primary hover:text-white text-[11.5px] sm:text-xs font-semibold text-slate-700 transition-colors">Dịch vụ &amp; Tuyến điểm</a>
        </div>
    </section>

    <!-- =========================================================
         NỘI DUNG CHÍNH: CÁC DANH MỤC SẢN PHẨM CHUẨN FLATSOME
         - 2 cột trên điện thoại, 4 cột trên máy tính
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/thiếu chữ
         - Giá gốc gạch ngang + giá giảm + vòng tròn % góc trái trên
    ========================================================== -->
    <main id="thue-xe-tu-lai" class="ux-container py-4 space-y-8 sm:space-y-10">

        <!-- 1. THUÊ XE 4 CHỖ TỰ LÁI -->
        <section id="xe-4-cho-tu-lai" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Thuê xe 4 chỗ tự lái
                </h2>
                <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                    Đặt xe nhanh <i class="fa-solid fa-angle-right ml-0.5"></i>
                </a>
            </div>
            <div id="grid-4cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 2. THUÊ XE 5 CHỖ TỰ LÁI -->
        <section id="xe-5-cho-tu-lai" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Thuê xe 5 chỗ tự lái
                </h2>
                <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                    Đặt xe nhanh <i class="fa-solid fa-angle-right ml-0.5"></i>
                </a>
            </div>
            <div id="grid-5cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 3. THUÊ XE 7 CHỖ TỰ LÁI -->
        <section id="xe-7-cho-tu-lai" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Thuê xe 7 chỗ tự lái
                </h2>
                <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                    Đặt xe nhanh <i class="fa-solid fa-angle-right ml-0.5"></i>
                </a>
            </div>
            <div id="grid-7cho" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 4. THUÊ XE ĐIỆN VINFAST (VF5, VF6, VF7, VF8...) -->
        <section id="xe-dien-vinfast" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)
                </h2>
                <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                    Tư vấn xe điện <i class="fa-solid fa-angle-right ml-0.5"></i>
                </a>
            </div>
            <div id="grid-xedien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- BỘ LỌC NHANH: THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG -->
        <section id="loc-hop-so" class="scroll-mt-28 bg-slate-50 border border-slate-200 rounded-xl p-3.5 sm:p-5">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5 mb-3">
                <div>
                    <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary">
                        Thuê xe số sàn / Số tự động
                    </h2>
                    <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">Chọn nhanh dòng xe tự lái theo loại hộp số phù hợp hành trình tại Đà Nẵng</p>
                </div>
                <div class="flex items-center gap-1.5">
                    <button type="button" onclick="filterByTransmission('all')" id="btnTransAll" class="trans-tab px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-brand-primary text-white transition-colors">Tất cả</button>
                    <button type="button" onclick="filterByTransmission('AT')" id="btnTransAT" class="trans-tab px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition-colors">Số tự động (AT)</button>
                    <button type="button" onclick="filterByTransmission('MT')" id="btnTransMT" class="trans-tab px-3 py-1.5 rounded-lg text-[11px] sm:text-xs font-semibold bg-white border border-slate-200 text-slate-700 hover:border-brand-primary transition-colors">Số sàn (MT)</button>
                </div>
            </div>
            <div id="transmissionInfoBar" class="text-xs text-slate-600 bg-white rounded-lg border border-slate-200 p-3 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                <span><i class="fa-solid fa-car-side text-brand-primary mr-1.5"></i>Hiện có đầy đủ các dòng xe <strong>Số tự động (AT)</strong> đời mới 2019–2024 và xe <strong>Số sàn (MT)</strong> tiết kiệm nhiên liệu giao tận nơi Đà Nẵng.</span>
                <a href="#form-bao-gia" class="text-brand-accent font-semibold whitespace-nowrap hover:underline">Yêu cầu giữ xe &rarr;</a>
            </div>
            <div id="grid-transmission" class="hidden grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 mt-3.5"></div>
        </section>

        <!-- 5. THUÊ XE CÓ TÀI XẾ -->
        <section id="thue-xe-co-tai" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Thuê xe có tài xế
                </h2>
                <a href="#bang-gia" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                    Xem bảng giá <i class="fa-solid fa-angle-right ml-0.5"></i>
                </a>
            </div>
            <div id="grid-cotai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- 6. DỊCH VỤ & TUYẾN ĐIỂM -->
        <section id="dich-vu-tuyen-diem" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Dịch vụ &amp; Tuyến điểm
                </h2>
                <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">
                    Đặt lịch đón <i class="fa-solid fa-angle-right ml-0.5"></i>
                </a>
            </div>
            <div id="grid-dichvu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- =========================================================
             GIỚI THIỆU NGẮN GỌN (Bố cục Row 2 cột chuẩn UX Builder Flatsome)
        ========================================================== -->
        <section id="gioi-thieu" class="scroll-mt-28 bg-brand-light/60 border border-slate-200 rounded-xl p-4 sm:p-6 md:p-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                <div class="lg:col-span-7 space-y-3">
                    <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-primary uppercase">
                        Về Xe Du Lịch Gia Hân Travel – Đà Nẵng
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                        <strong>Gia Hân Travel (giahantravel.com)</strong> là đơn vị chuyên cung cấp dịch vụ cho thuê xe tự lái 4 - 5 - 7 chỗ, xe điện VinFast và cho thuê xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp tại khu vực Đà Nẵng – Hội An – Huế.
                    </p>
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                        Toàn bộ đội xe đều được bảo dưỡng định kỳ, vệ sinh sạch sẽ trước mỗi chuyến đi, hỗ trợ giao nhận xe tận sân bay, khách sạn và trung tâm thành phố Đà Nẵng 24/7 với hợp đồng minh bạch, không phát sinh chi phí ẩn.
                    </p>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                        <div class="bg-white rounded-lg p-3 border border-slate-200 text-center">
                            <p class="text-base sm:text-lg font-extrabold text-brand-primary">50+</p>
                            <p class="text-[11px] text-slate-500">Đầu xe đời mới</p>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-slate-200 text-center">
                            <p class="text-base sm:text-lg font-extrabold text-brand-primary">24/7</p>
                            <p class="text-[11px] text-slate-500">Giao xe tận nơi</p>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-slate-200 text-center">
                            <p class="text-base sm:text-lg font-extrabold text-brand-primary">100%</p>
                            <p class="text-[11px] text-slate-500">Giá minh bạch</p>
                        </div>
                        <div class="bg-white rounded-lg p-3 border border-slate-200 text-center">
                            <p class="text-base sm:text-lg font-extrabold text-brand-primary">Đà Nẵng</p>
                            <p class="text-[11px] text-slate-500">Phục vụ miền Trung</p>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5">
                    <div class="rounded-xl overflow-hidden shadow-md border border-white bg-white">
                        <img
                            src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w1000"
                            onerror="handleDriveImgError(this, '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs', 'GIA HAN TRAVEL DA NANG')"
                            alt="Đội xe du lịch Gia Hân Travel Đà Nẵng"
                            class="w-full aspect-[16/10] object-cover"
                        >
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME
        ========================================================== -->
        <section id="bang-gia" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Bảng giá thuê xe tham khảo tại Đà Nẵng
                </h2>
                <span class="text-[11px] text-slate-500">Cập nhật mới nhất</span>
            </div>

            <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
                <table class="w-full text-left border-collapse text-xs sm:text-sm min-w-[560px]">
                    <thead>
                        <tr class="bg-brand-primary text-white">
                            <th class="py-3 px-3.5 font-semibold">Dịch vụ / Tuyến đường</th>
                            <th class="py-3 px-3.5 font-semibold">Xe 4 – 5 chỗ</th>
                            <th class="py-3 px-3.5 font-semibold">Xe 7 chỗ</th>
                            <th class="py-3 px-3.5 font-semibold">Xe 16 chỗ</th>
                            <th class="py-3 px-3.5 font-semibold text-right">Đặt nhanh</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-200 bg-white">
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium text-slate-800">Thuê xe tự lái theo ngày (24h)</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">Từ 680.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">Từ 890.000đ</td>
                            <td class="py-2.5 px-3.5 text-slate-500">Có tài xế</td>
                            <td class="py-2.5 px-3.5 text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe tự lái theo ngày')" class="text-xs font-semibold text-brand-accent hover:underline">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium text-slate-800">Đưa đón sân bay Đà Nẵng (1 chiều)</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">180.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">220.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">350.000đ</td>
                            <td class="py-2.5 px-3.5 text-right"><a href="#form-bao-gia" onclick="prefillService('Đưa đón sân bay Đà Nẵng')" class="text-xs font-semibold text-brand-accent hover:underline">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium text-slate-800">Đà Nẵng ⇄ Hội An – Cù Lao Chàm (2 chiều)</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">590.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">690.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">950.000đ</td>
                            <td class="py-2.5 px-3.5 text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe đi Hội An – Cù Lao Chàm')" class="text-xs font-semibold text-brand-accent hover:underline">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium text-slate-800">Đà Nẵng ⇄ Bà Nà Hills – Núi Thần Tài (2 chiều)</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">650.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">750.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">1.050.000đ</td>
                            <td class="py-2.5 px-3.5 text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe đi Bà Nà Hills – Núi Thần Tài')" class="text-xs font-semibold text-brand-accent hover:underline">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium text-slate-800">Đà Nẵng ⇄ Huế – Lăng Cô (Tham quan trong ngày)</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">1.490.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">1.690.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">2.200.000đ</td>
                            <td class="py-2.5 px-3.5 text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe đi Huế – Lăng Cô')" class="text-xs font-semibold text-brand-accent hover:underline">Báo giá</a></td>
                        </tr>
                        <tr class="hover:bg-slate-50">
                            <td class="py-2.5 px-3.5 font-medium text-slate-800">Thuê xe theo tháng / Xe cưới hỏi / Sự kiện</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">Từ 14.500.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">Từ 18.000.000đ</td>
                            <td class="py-2.5 px-3.5 text-brand-primary font-bold">Liên hệ</td>
                            <td class="py-2.5 px-3.5 text-right"><a href="#form-bao-gia" onclick="prefillService('Thuê xe theo tháng / Sự kiện')" class="text-xs font-semibold text-brand-accent hover:underline">Báo giá</a></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- =========================================================
             FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ
        ========================================================== -->
        <section id="form-bao-gia" class="scroll-mt-28 bg-white border border-slate-200 rounded-xl shadow-sm overflow-hidden">
            <div class="grid grid-cols-1 lg:grid-cols-12">
                <!-- Cột trái: Thông tin hỗ trợ -->
                <div class="lg:col-span-5 bg-brand-primary text-white p-5 sm:p-7 flex flex-col justify-between">
                    <div class="space-y-3">
                        <h2 class="text-base sm:text-lg font-extrabold uppercase tracking-tight">
                            Gửi yêu cầu &amp; Nhận báo giá nhanh
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-100 leading-relaxed">
                            Quý khách cần thuê xe tự lái, xe điện VinFast hoặc xe du lịch có tài xế tại Đà Nẵng? Điền thông tin bên cạnh, Gia Hân Travel sẽ báo giá trọn gói trong vòng 5 phút.
                        </p>
                        <ul class="space-y-2.5 pt-2 text-xs sm:text-sm">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-phone-volume text-amber-300 mt-0.5"></i>
                                <span>Hotline / Zalo: <a href="tel:0935565986" class="font-bold hover:underline">0935.565.986</a></span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-location-dot text-amber-300 mt-0.5"></i>
                                <span>Địa chỉ: TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-globe text-amber-300 mt-0.5"></i>
                                <span>Website: giahantravel.com</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-brands fa-facebook text-amber-300 mt-0.5"></i>
                                <a href="https://www.facebook.com/xedulichgiahan/" target="_blank" rel="noopener" class="hover:underline">fb.com/xedulichgiahan</a>
                            </li>
                        </ul>
                    </div>
                    <div class="mt-6 pt-4 border-t border-white/20 text-[11px] text-slate-200">
                        Cam kết giữ đúng dòng xe đã đặt • Hỗ trợ xuất hóa đơn VAT theo yêu cầu.
                    </div>
                </div>

                <!-- Cột phải: Form báo giá -->
                <div class="lg:col-span-7 p-5 sm:p-7">
                    <form id="quoteForm" class="space-y-3.5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                            <div>
                                <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="qPhone" type="tel" required placeholder="Ví dụ: 0935.565.986" class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại xe / Dịch vụ quan tâm</label>
                                <select id="qService" class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                                    <option value="Thuê xe điện VinFast (VF5/VF6/VF7)">Thuê xe điện VinFast (VF5/VF6/VF7)</option>
                                    <option value="Thuê xe có tài xế (4-29 chỗ / Limousine)">Thuê xe có tài xế (4-29 chỗ / Limousine)</option>
                                    <option value="Đưa đón sân bay Đà Nẵng">Đưa đón sân bay Đà Nẵng</option>
                                    <option value="Thuê xe đi Hội An – Cù Lao Chàm">Thuê xe đi Hội An – Cù Lao Chàm</option>
                                    <option value="Thuê xe đi Bà Nà Hills – Núi Thần Tài">Thuê xe đi Bà Nà Hills – Núi Thần Tài</option>
                                    <option value="Thuê xe đi Huế – Lăng Cô">Thuê xe đi Huế – Lăng Cô</option>
                                    <option value="Thuê xe cưới hỏi / Sự kiện">Thuê xe cưới hỏi / Sự kiện</option>
                                    <option value="Thuê xe theo tháng">Thuê xe theo tháng</option>
                                </select>
                            </div>
                            <div>
                                <label for="qDate" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến nhận xe</label>
                                <input id="qDate" type="date" class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                            </div>
                        </div>

                        <div>
                            <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Ghi chú lịch trình / Địa điểm giao xe</label>
                            <textarea id="qNote" rows="3" placeholder="Nhập địa điểm nhận xe (Sân bay Đà Nẵng, khách sạn...) hoặc tên dòng xe cụ thể..." class="w-full p-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                        </div>

                        <div class="flex flex-wrap items-center gap-3 pt-1">
                            <button type="submit" class="px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm shadow transition-colors">
                                <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                            </button>
                            <a href="https://zalo.me/0935565986" target="_blank" rel="noopener" class="px-4 py-2.5 rounded-lg border border-brand-primary text-brand-primary hover:bg-brand-light font-semibold text-xs sm:text-sm transition-colors">
                                Nhắn Zalo 0935.565.986
                            </a>
                        </div>
                    </form>
                </div>
            </div>
        </section>

        <!-- =========================================================
             DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
        ========================================================== -->
        <section id="tin-tuc" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Tin tức &amp; Cẩm nang thuê xe Đà Nẵng
                </h2>
                <span class="text-[11px] sm:text-xs text-slate-500">Kinh nghiệm hữu ích</span>
            </div>

            <div id="blogGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- =========================================================
             FANPAGE FACEBOOK & BẢN ĐỒ GOOGLE MAP RA NGOÀI TRANG CHỦ
        ========================================================== -->
        <section id="lien-he" class="scroll-mt-28">
            <div class="flatsome-section-title">
                <h2 class="text-xs sm:text-sm md:text-base font-bold uppercase text-brand-primary tracking-tight">
                    Kết nối Fanpage &amp; Bản đồ chỉ đường
                </h2>
                <span class="text-[11px] sm:text-xs text-slate-500">TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6">
                <!-- Cột 1: Fanpage Facebook chính thức -->
                <div class="bg-white border border-slate-200 rounded-xl p-3.5 sm:p-4 shadow-sm flex flex-col">
                    <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-100">
                        <div class="flex items-center gap-2.5">
                            <img src="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w200" onerror="handleDriveImgError(this, '1oYqffgIIvtULFINmYinok0I_4tYao_wd', 'GH')" alt="Fanpage Gia Hân Travel" class="w-10 h-10 rounded-full border border-slate-200 object-contain bg-white p-0.5">
                            <div>
                                <h3 class="text-xs sm:text-sm font-bold text-slate-800">Xe Du Lịch Gia Hân Travel</h3>
                                <p class="text-[11px] text-slate-500">Fanpage chính thức • @xedulichgiahan</p>
                            </div>
                        </div>
                        <a href="https://www.facebook.com/xedulichgiahan/" target="_blank" rel="noopener" class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-[11px] font-semibold whitespace-nowrap transition-colors">
                            <i class="fa-brands fa-facebook-f mr-1"></i>Theo dõi
                        </a>
                    </div>

                    <!-- Khung nhúng Fanpage Facebook -->
                    <div class="w-full overflow-hidden rounded-lg bg-slate-50 border border-slate-200 flex-1 min-h-[290px] flex flex-col items-center justify-center relative">
                        <iframe
                            title="Fanpage Xe Du Lịch Gia Hân Travel"
                            src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fxedulichgiahan%2F&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                            width="100%"
                            height="300"
                            style="border:none;overflow:hidden;width:100%;"
                            scrolling="no"
                            frameborder="0"
                            allowfullscreen="true"
                            allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                            loading="lazy"
                            class="w-full h-[300px]"
                        ></iframe>
                    </div>
                    <div class="pt-3 flex items-center justify-between text-[11px] sm:text-xs text-slate-600">
                        <span>Cập nhật hình ảnh bàn giao xe thực tế mỗi ngày</span>
                        <a href="https://www.facebook.com/xedulichgiahan/" target="_blank" rel="noopener" class="text-brand-primary font-semibold hover:underline">Mở Facebook &rarr;</a>
                    </div>
                </div>

                <!-- Cột 2: Bản đồ Google Maps tại TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng -->
                <div class="bg-white border border-slate-200 rounded-xl p-3.5 sm:p-4 shadow-sm flex flex-col">
                    <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-100">
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-slate-800">Bản đồ vị trí Gia Hân Travel</h3>
                            <p class="text-[11px] text-slate-500">TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng</p>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=TDP+Nam+Quan+1,+Liên+Chiểu,+Đà+Nẵng" target="_blank" rel="noopener" class="px-3 py-1.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold whitespace-nowrap transition-colors">
                            <i class="fa-solid fa-diamond-turn-right mr-1"></i>Chỉ đường
                        </a>
                    </div>

                    <div class="w-full overflow-hidden rounded-lg border border-slate-200 flex-1 min-h-[300px]">
                        <iframe
                            title="Google Map Xe Du Lịch Gia Hân Travel - TDP Nam Quan 1, Liên Chiểu, Đà Nẵng"
                            src="https://maps.google.com/maps?q=TDP%20Nam%20Quan%201%2C%20Li%C3%AAn%20Chi%E1%BB%83u%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=15&ie=UTF8&iwloc=&output=embed"
                            width="100%"
                            height="300"
                            style="border:0;"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                            class="w-full h-[300px]"
                        ></iframe>
                    </div>
                    <div class="pt-3 flex items-center justify-between text-[11px] sm:text-xs text-slate-600">
                        <span><i class="fa-solid fa-clock text-brand-primary mr-1"></i>Phục vụ: 06:00 – 22:00 (Hỗ trợ 24/7)</span>
                        <a href="tel:0935565986" class="text-brand-primary font-semibold hover:underline">0935.565.986</a>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME (ĐƠN GIẢN, RÕ RÀNG, DỄ TÁI TẠO UX BUILDER)
    ========================================================== -->
    <footer class="bg-brand-dark text-slate-200 mt-10 pt-10 pb-6 border-t-4 border-brand-accent w-full">
        <div class="ux-container grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/15">
            <!-- Cột 1: Thông tin thương hiệu -->
            <div class="space-y-3">
                <div class="flex items-center gap-2.5">
                    <img src="https://drive.google.com/thumbnail?id=1oYqffgIIvtULFINmYinok0I_4tYao_wd&sz=w300" onerror="handleDriveImgError(this, '1oYqffgIIvtULFINmYinok0I_4tYao_wd', 'GIA HAN')" alt="Logo Gia Hân Travel" class="h-10 w-auto bg-white rounded p-1 object-contain">
                    <div>
                        <p class="text-sm font-extrabold text-white uppercase">Gia Hân Travel</p>
                        <p class="text-[11px] text-amber-300">giahantravel.com</p>
                    </div>
                </div>
                <p class="text-xs text-slate-300 leading-relaxed">
                    Dịch vụ cho thuê xe tự lái, xe điện VinFast và xe du lịch có tài xế uy tín hàng đầu tại Đà Nẵng. Xe đời mới, giao nhận tận nơi nhanh chóng.
                </p>
                <div class="text-xs space-y-1.5 text-slate-200">
                    <p><i class="fa-solid fa-location-dot text-amber-400 mr-2 w-3.5"></i>TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng</p>
                    <p><i class="fa-solid fa-phone text-amber-400 mr-2 w-3.5"></i>Hotline: <a href="tel:0935565986" class="font-bold text-white hover:text-amber-300">0935.565.986</a></p>
                    <p><i class="fa-solid fa-globe text-amber-400 mr-2 w-3.5"></i>Website: giahantravel.com</p>
                </div>
            </div>

            <!-- Cột 2: Thuê xe tự lái -->
            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/20">Thuê xe tự lái</h4>
                <ul class="space-y-2 text-xs text-slate-300">
                    <li><a href="#xe-4-cho-tu-lai" class="hover:text-amber-300">Thuê xe 4 chỗ tự lái</a></li>
                    <li><a href="#xe-5-cho-tu-lai" class="hover:text-amber-300">Thuê xe 5 chỗ tự lái</a></li>
                    <li><a href="#xe-7-cho-tu-lai" class="hover:text-amber-300">Thuê xe 7 chỗ tự lái</a></li>
                    <li><a href="#xe-dien-vinfast" class="hover:text-amber-300">Thuê xe điện VinFast</a></li>
                    <li><a href="#loc-hop-so" class="hover:text-amber-300">Thuê xe số sàn / Số tự động</a></li>
                </ul>
            </div>

            <!-- Cột 3: Xe có tài & Tuyến điểm -->
            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/20">Xe có tài &amp; Tuyến điểm</h4>
                <ul class="space-y-2 text-xs text-slate-300">
                    <li><a href="#thue-xe-co-tai" class="hover:text-amber-300">Thuê xe 4 – 7 – 16 – 29 chỗ có tài</a></li>
                    <li><a href="#thue-xe-co-tai" class="hover:text-amber-300">Thuê xe Limousine cao cấp</a></li>
                    <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Đưa đón sân bay Đà Nẵng</a></li>
                    <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Tuyến Hội An – Bà Nà – Huế</a></li>
                    <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Xe cưới hỏi &amp; Thuê xe theo tháng</a></li>
                </ul>
            </div>

            <!-- Cột 4: Hỗ trợ khách hàng -->
            <div>
                <h4 class="text-xs font-bold uppercase tracking-wider text-white pb-2 mb-3 border-b border-white/20">Hỗ trợ nhanh</h4>
                <ul class="space-y-2 text-xs text-slate-300">
                    <li><a href="#bang-gia" class="hover:text-amber-300">Bảng giá thuê xe Đà Nẵng</a></li>
                    <li><a href="#form-bao-gia" class="hover:text-amber-300">Form yêu cầu báo giá</a></li>
                    <li><a href="#tin-tuc" class="hover:text-amber-300">Cẩm nang thuê xe tự lái</a></li>
                    <li><a href="https://www.facebook.com/xedulichgiahan/" target="_blank" rel="noopener" class="hover:text-amber-300">Fanpage Xe Du Lịch Gia Hân</a></li>
                </ul>
            </div>
        </div>

        <div class="ux-container pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-slate-400">
            <p>&copy; 2026 Xe Du Lịch Gia Hân Travel (giahantravel.com). Bản quyền thuộc về Gia Hân Travel.</p>
            <p>TDP Nam Quan 1 - Liên Chiểu - Đà Nẵng • Hotline: 0935.565.986</p>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích tối ưu trên cả máy tính và điện thoại
    ========================================================== -->
    <div class="fixed right-3 bottom-4 sm:right-5 sm:bottom-6 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/xedulichgiahan/" target="_blank" rel="noopener" aria-label="Facebook Gia Hân Travel"
           class="group flex items-center bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg h-11 sm:h-12 px-3 sm:px-3.5 transition-all">
            <i class="fa-brands fa-facebook-f text-base sm:text-lg w-5 text-center"></i>
            <span class="hidden sm:inline-block ml-2 text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a href="https://zalo.me/0935565986" target="_blank" rel="noopener" aria-label="Zalo 0935.565.986"
           class="group flex items-center bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg h-11 sm:h-12 px-3 sm:px-3.5 transition-all">
            <span class="font-extrabold text-xs sm:text-sm tracking-tight w-5 text-center">Zalo</span>
            <span class="hidden sm:inline-block ml-2 text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0935565986" aria-label="Gọi Hotline 0935.565.986"
           class="pulse-btn group flex items-center bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-xl h-11 sm:h-12 px-3 sm:px-4 transition-all">
            <i class="fa-solid fa-phone-volume text-base sm:text-lg w-5 text-center"></i>
            <span class="ml-1.5 sm:ml-2 text-[11px] sm:text-xs font-extrabold whitespace-nowrap">0935.565.986</span>
        </a>
    </div>

    <!-- =========================================================
         DRAWER GIỎ HÀNG (GIỎ ĐẶT XE CHUẨN FLATSOME)
    ========================================================== -->
    <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-50 translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand-primary text-white">
            <h3 class="text-sm font-bold uppercase"><i class="fa-solid fa-cart-shopping mr-2"></i>Giỏ đặt xe của bạn</h3>
            <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span class="text-slate-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-brand-primary text-base">0đ</span>
            </div>
            <button id="cartCheckoutBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm transition-colors">
                Xác nhận yêu cầu đặt xe
            </button>
            <a href="tel:0935565986" class="block w-full text-center py-2 rounded-lg border border-brand-primary text-brand-primary font-semibold text-xs hover:bg-brand-light">
                Gọi xác nhận nhanh: 0935.565.986
            </a>
        </div>
    </aside>

    <!-- =========================================================
         MODAL XEM NHANH XE / DỊCH VỤ (FLATSOME QUICK VIEW)
    ========================================================== -->
    <div id="quickViewModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] flex flex-col">
            <button id="qvCloseBtn" type="button" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 hover:bg-slate-100 text-slate-700 shadow flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="qvContent" class="overflow-y-auto grid grid-cols-1 sm:grid-cols-2"></div>
        </div>
    </div>

    <!-- =========================================================
         MODAL XEM CHI TIẾT BÀI VIẾT TIN TỨC
    ========================================================== -->
    <div id="blogModal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60">
        <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] flex flex-col">
            <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-primary text-white">
                <h3 id="blogModalTitle" class="text-xs sm:text-sm font-bold pr-4">Bài viết</h3>
                <button id="blogModalClose" type="button" class="w-7 h-7 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="blogModalBody" class="p-4 sm:p-6 overflow-y-auto space-y-3 text-xs sm:text-sm text-slate-700 leading-relaxed"></div>
        </div>
    </div>

    <!-- THÔNG BÁO TOAST (KHÔNG DÙNG alert()) -->
    <div id="toastBox" class="fixed top-20 right-4 z-[60] hidden max-w-xs bg-brand-dark text-white text-xs sm:text-sm px-4 py-3 rounded-lg shadow-xl border-l-4 border-amber-400"></div>

    <!-- =========================================================
         JAVASCRIPT ĐIỀU KHIỂN TOÀN BỘ WEBSITE
    ========================================================== -->
    <script>
        /* Hàm tạo link ảnh Google Drive ổn định + Fallback tự động nếu mạng chậm */
        function getDriveUrl(id) {
            return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
        }

        function handleDriveImgError(imgEl, fileId, labelText) {
            const stage = parseInt(imgEl.dataset.fallbackStage || '0', 10);
            if (stage === 0) {
                imgEl.dataset.fallbackStage = '1';
                imgEl.src = `https://lh3.googleusercontent.com/d/${fileId}`;
            } else if (stage === 1) {
                imgEl.dataset.fallbackStage = '2';
                const cleanText = encodeURIComponent(labelText || 'Gia Han Travel');
                imgEl.src = `https://placehold.co/600x450/0B4F8C/FFFFFF?text=${cleanText}`;
            }
        }

        /* =========================================================
           DỮ LIỆU SẢN PHẨM & DỊCH VỤ CHÍNH XÁC TỪ YÊU CẦU
        ========================================================== */
        const PRODUCTS = [
            // --- THUÊ XE 4 CHỖ TỰ LÁI ---
            {
                id: '4c-vios',
                category: '4cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE VIOS 2021 AT',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                oldPrice: 800000,
                price: 680000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 chỗ',
                fuel: 'Xăng',
                desc: 'Toyota Vios 2021 số tự động (AT) bền bỉ, tiết kiệm nhiên liệu, nội thất sạch đẹp. Giao xe tận sân bay và nội thành Đà Nẵng.'
            },
            {
                id: '4c-cerato',
                category: '4cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE KIA CERATO 2020 AT',
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                oldPrice: 900000,
                price: 790000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 chỗ',
                fuel: 'Xăng',
                desc: 'Kia Cerato 2020 số tự động kiểu dáng thể thao, khoang ghế rộng rãi, điều hòa mát sâu, phù hợp đi gia đình và công tác.'
            },
            {
                id: '4c-mazda3',
                category: '4cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE MAZDA 3 2019',
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                oldPrice: 950000,
                price: 820000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 chỗ',
                fuel: 'Xăng',
                desc: 'Mazda 3 2019 thiết kế KODO sang trọng, vận hành êm ái, đầy đủ cảm biến và camera lùi hỗ trợ lái an toàn.'
            },
            {
                id: '4c-elantra',
                category: '4cho',
                categoryLabel: 'Thuê xe 4 chỗ tự lái',
                name: 'XE ELANTRA 2020 AT',
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                oldPrice: 900000,
                price: 780000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '4 chỗ',
                fuel: 'Xăng',
                desc: 'Hyundai Elantra 2020 số tự động cách âm tốt, lái đầm chắc, lý tưởng cho cung đường biển Đà Nẵng – Hội An – Huế.'
            },

            // --- THUÊ XE 5 CHỖ TỰ LÁI ---
            {
                id: '5c-peugeot3008',
                category: '5cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE PEUGEOT 3008 2020',
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                oldPrice: 1350000,
                price: 1150000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ SUV',
                fuel: 'Xăng',
                desc: 'Peugeot 3008 2020 SUV gầm cao phong cách Châu Âu đẳng cấp, khoang lái i-Cockpit hiện đại, cốp hành lý cực rộng.'
            },
            {
                id: '5c-cx5',
                category: '5cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE CX5 2021',
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                oldPrice: 1300000,
                price: 1100000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ SUV',
                fuel: 'Xăng',
                desc: 'Mazda CX-5 2021 vận hành mạnh mẽ, gầm cao thoáng tầm nhìn, trang bị tiện nghi cao cấp cho gia đình du lịch.'
            },
            {
                id: '5c-cx3',
                category: '5cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE MAZDA CX-3 2023',
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                oldPrice: 1050000,
                price: 890000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ gầm cao',
                fuel: 'Xăng',
                desc: 'Mazda CX-3 đời mới 2023 nhỏ gọn linh hoạt trong phố, gầm cao dễ di chuyển đường đèo Hải Vân và Bán đảo Sơn Trà.'
            },
            {
                id: '5c-sonet',
                category: '5cho',
                categoryLabel: 'Thuê xe 5 chỗ tự lái',
                name: 'XE KIA SONET 2023',
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                oldPrice: 950000,
                price: 820000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ gầm cao',
                fuel: 'Xăng',
                desc: 'Kia Sonet 2023 mẫu SUV đô thị trẻ trung, tiết kiệm xăng, màn hình giải trí lớn và điều hòa cực mát.'
            },

            // --- THUÊ XE 7 CHỖ TỰ LÁI ---
            {
                id: '7c-sedona',
                category: '7cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE SEDONA 2019',
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                oldPrice: 1600000,
                price: 1390000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ MPV',
                fuel: 'Dầu / Xăng',
                desc: 'Kia Sedona 2019 cửa lùa điện tiện lợi, 3 hàng ghế cực kỳ rộng rãi, chứa được nhiều vali cho gia đình đông người.'
            },
            {
                id: '7c-xpander',
                category: '7cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE XPANDER 2022 AT',
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                oldPrice: 1050000,
                price: 890000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ',
                fuel: 'Xăng',
                desc: 'Mitsubishi Xpander 2022 AT (có tùy chọn bản MT theo nhu cầu) tiết kiệm nhiên liệu, gầm cao, lựa chọn số 1 của gia đình.'
            },
            {
                id: '7c-carnival',
                category: '7cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE CARNIVAL 2022',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                oldPrice: 2200000,
                price: 1890000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ VIP',
                fuel: 'Dầu',
                desc: 'Kia Carnival 2022 dòng MPV hạng sang chuyên cơ mặt đất, nội thất da cao cấp, êm ái tối đa cho chuyến du lịch nghỉ dưỡng.'
            },
            {
                id: '7c-sorento',
                category: '7cho',
                categoryLabel: 'Thuê xe 7 chỗ tự lái',
                name: 'XE KIA SORENTO 2021',
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                oldPrice: 1450000,
                price: 1250000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '7 chỗ SUV',
                fuel: 'Dầu / Xăng',
                desc: 'Kia Sorento 2021 form mới sang trọng, hệ thống an toàn hiện đại, gầm cao mạnh mẽ cho mọi hành trình miền Trung.'
            },

            // --- THUÊ XE ĐIỆN VINFAST ---
            {
                id: 'ev-vf5',
                category: 'xedien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF5',
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                oldPrice: 900000,
                price: 790000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ điện',
                fuel: 'Điện 100%',
                desc: 'VinFast VF5 xe điện thông minh, hoàn toàn không mùi xăng, tiết kiệm chi phí di chuyển, dễ dàng tìm trạm sạc khắp Đà Nẵng.'
            },
            {
                id: 'ev-vf6',
                category: 'xedien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF6',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                oldPrice: 1150000,
                price: 980000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ SUV điện',
                fuel: 'Điện 100%',
                desc: 'VinFast VF6 thiết kế tinh tế, tăng tốc mượt mà, màn hình giải trí sắc nét, không gian thoải mái cho gia đình trẻ.'
            },
            {
                id: 'ev-vf7',
                category: 'xedien',
                categoryLabel: 'Thuê xe điện VinFast',
                name: 'Vinfast VF7',
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                oldPrice: 1400000,
                price: 1190000,
                unit: '/ngày',
                transmission: 'AT',
                seats: '5 chỗ C-SUV điện',
                fuel: 'Điện 100%',
                desc: 'VinFast VF7 thiết kế thể thao nổi bật, khoang nội thất rộng rãi, cách âm vượt trội, trải nghiệm lái xe điện cao cấp.'
            },

            // --- THUÊ XE CÓ TÀI XẾ ---
            {
                id: 'cotai-4',
                category: 'cotai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 4 chỗ có tài',
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                oldPrice: 1200000,
                price: 990000,
                unit: '/ngày',
                transmission: 'Có tài xế',
                seats: '4 chỗ',
                fuel: 'Trọn gói xăng dầu',
                desc: 'Dịch vụ thuê xe 4 chỗ có tài xế bản địa rành đường, phục vụ lịch sự, đúng giờ cho chuyến công tác và tham quan Đà Nẵng.'
            },
            {
                id: 'cotai-7',
                category: 'cotai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 7 chỗ có tài',
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                oldPrice: 1400000,
                price: 1190000,
                unit: '/ngày',
                transmission: 'Có tài xế',
                seats: '7 chỗ',
                fuel: 'Trọn gói xăng dầu',
                desc: 'Thuê xe 7 chỗ có tài xế (Xpander, Innova, Fortuner, Carnival) rộng rãi, cốp lớn đựng hành lý, phù hợp nhóm 4–6 khách.'
            },
            {
                id: 'cotai-16',
                category: 'cotai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 16 chỗ',
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                oldPrice: 2200000,
                price: 1850000,
                unit: '/ngày',
                transmission: 'Có tài xế',
                seats: '16 chỗ',
                fuel: 'Trọn gói xăng dầu',
                desc: 'Xe du lịch 16 chỗ Ford Transit & Hyundai Solati đời mới, ghế ngả êm ái, điều hòa mát sâu cho đoàn gia đình, cơ quan.'
            },
            {
                id: 'cotai-29',
                category: 'cotai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe 29 chỗ',
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                oldPrice: 3500000,
                price: 2950000,
                unit: '/ngày',
                transmission: 'Có tài xế',
                seats: '29 chỗ',
                fuel: 'Trọn gói xăng dầu',
                desc: 'Xe 29 chỗ Thaco, Samco, Universe cao cấp trang bị âm thanh micro, khoang hành lý rộng, phục vụ tour đoàn và hội nghị.'
            },
            {
                id: 'cotai-limo',
                category: 'cotai',
                categoryLabel: 'Thuê xe có tài xế',
                name: 'Thuê xe Limousine cao cấp',
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                oldPrice: 2800000,
                price: 2400000,
                unit: '/ngày',
                transmission: 'Có tài xế VIP',
                seats: '9 – 12 chỗ VIP',
                fuel: 'Trọn gói xăng dầu',
                desc: 'Dòng Dcar Limousine hạng thương gia với ghế massage, cổng sạc USB, Wifi tốc độ cao, phục vụ khách VIP và đối tác.'
            },

            // --- DỊCH VỤ & TUYẾN ĐIỂM ---
            {
                id: 'dv-sanbay',
                category: 'dichvu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Đưa đón sân bay Đà Nẵng',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                oldPrice: 250000,
                price: 180000,
                unit: '/lượt',
                transmission: 'Xe riêng có tài',
                seats: '4 – 29 chỗ',
                fuel: 'Trọn gói',
                desc: 'Đưa đón sân bay Quốc tế Đà Nẵng về khách sạn trung tâm, biển Mỹ Khê hoặc Hội An. Tài xế đón đúng giờ, không chờ đợi.'
            },
            {
                id: 'dv-hoian',
                category: 'dichvu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                oldPrice: 750000,
                price: 590000,
                unit: '/2 chiều',
                transmission: 'Xe riêng có tài',
                seats: '4 – 29 chỗ',
                fuel: 'Trọn gói',
                desc: 'Xe riêng đưa đón Đà Nẵng – Ngũ Hành Sơn – Phố Cổ Hội An – Cảng Cửa Đại đi Cù Lao Chàm, tài xế chờ đón chu đáo.'
            },
            {
                id: 'dv-bana',
                category: 'dichvu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                oldPrice: 800000,
                price: 650000,
                unit: '/2 chiều',
                transmission: 'Xe riêng có tài',
                seats: '4 – 29 chỗ',
                fuel: 'Trọn gói',
                desc: 'Trọn gói 2 chiều Đà Nẵng đi Bà Nà Hills hoặc Công viên Suối khoáng nóng Núi Thần Tài, đón tận khách sạn, không phát sinh.'
            },
            {
                id: 'dv-hue',
                category: 'dichvu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe đi Huế – Lăng Cô',
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                oldPrice: 1800000,
                price: 1490000,
                unit: '/ngày',
                transmission: 'Xe riêng có tài',
                seats: '4 – 29 chỗ',
                fuel: 'Trọn gói',
                desc: 'Hành trình Đà Nẵng – Đèo Hải Vân – Vịnh Lăng Cô – Đại Nội Huế – Chùa Thiên Mụ trọn gói trong ngày, thoải mái dừng check-in.'
            },
            {
                id: 'dv-cuoi',
                category: 'dichvu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                oldPrice: 1800000,
                price: 1450000,
                unit: '/ca',
                transmission: 'Xe hoa & đoàn',
                seats: '4 – 29 chỗ',
                fuel: 'Trọn gói',
                desc: 'Cung cấp xe hoa cô dâu sang trọng và đoàn xe 7 – 16 – 29 chỗ đón dâu, sự kiện hội nghị tại Đà Nẵng, đúng giờ tuyệt đối.'
            },
            {
                id: 'dv-thang',
                category: 'dichvu',
                categoryLabel: 'Dịch vụ & Tuyến điểm',
                name: 'Thuê xe theo tháng',
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                oldPrice: 16500000,
                price: 14500000,
                unit: '/tháng',
                transmission: 'Tự lái / Có tài',
                seats: '4 – 29 chỗ',
                fuel: 'Hợp đồng linh hoạt',
                desc: 'Cho thuê xe theo tháng dài hạn cho doanh nghiệp, chuyên gia và cá nhân tại Đà Nẵng. Hỗ trợ bảo dưỡng định kỳ và xuất VAT.'
            }
        ];

        /* =========================================================
           DỮ LIỆU DANH MỤC BÀI VIẾT TRANG CHỦ
        ========================================================== */
        const BLOG_POSTS = [
            {
                id: 'b1',
                title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng nhanh gọn, không phát sinh chi phí',
                date: '15/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Những lưu ý quan trọng về giấy tờ, kiểm tra xe trước khi nhận và mẹo chọn dòng xe tiết kiệm khi du lịch Đà Nẵng.',
                content: 'Khi thuê xe tự lái tại Đà Nẵng, quý khách chỉ cần chuẩn bị CCCD gắn chip, Giấy phép lái xe hạng B1/B2 trở lên. Tại Gia Hân Travel, chúng tôi hỗ trợ kiểm tra ngoại thất, nội thất rõ ràng bằng biên bản và bàn giao xe miễn phí tại sân bay Đà Nẵng hoặc khu vực Liên Chiểu, Hải Châu, Sơn Trà.'
            },
            {
                id: 'b2',
                title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 vi vu Đà Nẵng – Hội An',
                date: '12/12/2026',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                excerpt: 'Lý do ngày càng nhiều gia đình chọn xe điện VinFast: êm ái, không mùi xăng, trạm sạc phủ rộng toàn thành phố.',
                content: 'Các dòng xe điện VinFast VF5, VF6, VF7 tại Gia Hân Travel luôn được sạc đầy pin trước khi bàn giao. Hệ thống trạm sạc tại Đà Nẵng và Hội An vô cùng dày đặc giúp hành trình của gia đình thêm xanh, sạch và tiết kiệm tối đa chi phí nhiên liệu.'
            },
            {
                id: 'b3',
                title: 'Lịch trình thuê xe có tài đi Bà Nà Hills – Hội An – Huế trọn gói 3 ngày',
                date: '08/12/2026',
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                excerpt: 'Gợi ý cung đường khám phá trọn vẹn miền Trung với chi phí tối ưu cho nhóm bạn và đại gia đình.',
                content: 'Ngày 1: Đón sân bay Đà Nẵng, nhận phòng và tham quan Ngũ Hành Sơn – Phố cổ Hội An. Ngày 2: Xe riêng đưa đón 2 chiều Bà Nà Hills hoặc Núi Thần Tài. Ngày 3: Vượt đèo Hải Vân check-in Vịnh Lăng Cô và tham quan Cố đô Huế. Liên hệ 0935.565.986 để nhận giá combo ưu đãi.'
            },
            {
                id: 'b4',
                title: 'Nên thuê xe 4 chỗ, 7 chỗ hay 16 chỗ khi đi du lịch Đà Nẵng cùng gia đình?',
                date: '02/12/2026',
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                excerpt: 'Cách chọn số chỗ ngồi phù hợp với lượng hành lý và số lượng thành viên để cả chuyến đi luôn thoải mái.',
                content: 'Nhóm 2–4 người nên chọn Vios, Cerato, Mazda 3 hoặc CX-5/VF6 để linh hoạt. Nhóm 5–7 người có nhiều vali nên ưu tiên Xpander, Sedona hoặc Kia Carnival 2022. Với đoàn từ 8–15 khách, xe 16 chỗ có tài xế sẽ là lựa chọn vừa tiết kiệm vừa gắn kết cả đoàn.'
            }
        ];

        /* Format tiền tệ VNĐ */
        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + 'đ';
        }

        /* Tính % giảm giá chuẩn Flatsome */
        function calcDiscountPercent(oldPrice, price) {
            if (!oldPrice || oldPrice <= price) return 0;
            return Math.round(((oldPrice - price) / oldPrice) * 100);
        }

        /* Render 1 thẻ sản phẩm chuẩn Flatsome (2 cột mobile không tràn chữ, % giảm góc trái trên) */
        function createProductCardHTML(p) {
            const discount = calcDiscountPercent(p.oldPrice, p.price);
            return `
                <article id="card-${p.id}" class="group bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition-all flex flex-col">
                    <div class="relative aspect-[4/3] w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openQuickView('${p.id}')">
                        ${discount > 0 ? `
                            <span class="absolute top-2 left-2 z-10 w-9 h-9 sm:w-10 sm:h-10 rounded-full bg-brand-sale text-white text-[10px] sm:text-[11px] font-bold flex items-center justify-center shadow">
                                -${discount}%
                            </span>
                        ` : ''}
                        <img
                            src="${getDriveUrl(p.driveId)}"
                            onerror="handleDriveImgError(this, '${p.driveId}', '${p.name}')"
                            alt="${p.name}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[9.5px] sm:text-[10px] uppercase tracking-wider text-slate-400 mb-0.5 truncate">${p.categoryLabel}</p>
                            <h3 onclick="openQuickView('${p.id}')" class="text-[12px] sm:text-[13px] font-medium text-slate-800 hover:text-brand-primary cursor-pointer leading-snug break-words mb-1.5">
                                ${p.name}
                            </h3>
                        </div>
                        <div>
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                                <span class="text-[10.5px] sm:text-xs text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                                <span class="text-[12.5px] sm:text-[14px] font-bold text-brand-primary">${formatVND(p.price)}<span class="text-[10px] font-normal text-slate-500">${p.unit}</span></span>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')" class="flex-1 py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition-colors">
                                    Đặt xe
                                </button>
                                <button type="button" onclick="openQuickView('${p.id}')" aria-label="Xem chi tiết ${p.name}" class="py-1.5 px-2.5 rounded border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] sm:text-xs transition-colors">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /* Render toàn bộ danh mục sản phẩm */
        function renderAllProductSections() {
            const sections = {
                '4cho': document.getElementById('grid-4cho'),
                '5cho': document.getElementById('grid-5cho'),
                '7cho': document.getElementById('grid-7cho'),
                'xedien': document.getElementById('grid-xedien'),
                'cotai': document.getElementById('grid-cotai'),
                'dichvu': document.getElementById('grid-dichvu')
            };

            Object.keys(sections).forEach(cat => {
                const container = sections[cat];
                if (!container) return;
                const items = PRODUCTS.filter(p => p.category === cat);
                container.innerHTML = items.map(createProductCardHTML).join('');
            });
        }

        /* Bộ lọc Số sàn / Số tự động */
        function filterByTransmission(type) {
            const grid = document.getElementById('grid-transmission');
            const infoBar = document.getElementById('transmissionInfoBar');
            document.querySelectorAll('.trans-tab').forEach(btn => {
                btn.classList.remove('bg-brand-primary', 'text-white');
                btn.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700');
            });

            const activeId = type === 'AT' ? 'btnTransAT' : (type === 'MT' ? 'btnTransMT' : 'btnTransAll');
            const activeBtn = document.getElementById(activeId);
            if (activeBtn) {
                activeBtn.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700');
                activeBtn.classList.add('bg-brand-primary', 'text-white');
            }

            if (type === 'all') {
                grid.classList.add('hidden');
                grid.classList.remove('grid');
                infoBar.innerHTML = `<span><i class="fa-solid fa-car-side text-brand-primary mr-1.5"></i>Hiện có đầy đủ các dòng xe <strong>Số tự động (AT)</strong> đời mới 2019–2024 và xe <strong>Số sàn (MT)</strong> tiết kiệm nhiên liệu giao tận nơi Đà Nẵng.</span><a href="#form-bao-gia" class="text-brand-accent font-semibold whitespace-nowrap hover:underline">Yêu cầu giữ xe &rarr;</a>`;
            } else if (type === 'AT') {
                const atCars = PRODUCTS.filter(p => p.transmission === 'AT');
                grid.innerHTML = atCars.map(createProductCardHTML).join('');
                grid.classList.remove('hidden');
                grid.classList.add('grid');
                infoBar.innerHTML = `<span><i class="fa-solid fa-check-circle text-brand-primary mr-1.5"></i>Đang hiển thị <strong>${atCars.length} dòng xe Số tự động (AT)</strong> &amp; xe điện VinFast sẵn sàng giao ngay.</span><a href="#form-bao-gia" class="text-brand-accent font-semibold whitespace-nowrap hover:underline">Đặt xe AT &rarr;</a>`;
            } else {
                const mtSuggestions = PRODUCTS.filter(p => ['4c-vios', '7c-xpander'].includes(p.id));
                grid.innerHTML = mtSuggestions.map(createProductCardHTML).join('');
                grid.classList.remove('hidden');
                grid.classList.add('grid');
                infoBar.innerHTML = `<span><i class="fa-solid fa-gears text-brand-primary mr-1.5"></i>Các dòng xe <strong>Số sàn (MT)</strong> (Vios MT, Xpander MT, Innova MT) giá ưu đãi từ 580.000đ/ngày. Gọi <strong>0935.565.986</strong> để giữ xe.</span><a href="#form-bao-gia" onclick="prefillService('Thuê xe số sàn (MT)')" class="text-brand-accent font-semibold whitespace-nowrap hover:underline">Đặt xe MT &rarr;</a>`;
            }
        }

        /* Highlight sản phẩm khi chọn từ danh mục con */
        function highlightProduct(prodId) {
            setTimeout(() => {
                const el = document.getElementById(`card-${prodId}`);
                if (el) {
                    el.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    el.classList.add('ring-2', 'ring-brand-accent');
                    setTimeout(() => el.classList.remove('ring-2', 'ring-brand-accent'), 2200);
                }
            }, 150);
        }

        /* Render danh mục bài viết trang chủ */
        function renderBlogPosts() {
            const container = document.getElementById('blogGrid');
            if (!container) return;
            container.innerHTML = BLOG_POSTS.map(post => `
                <article onclick="openBlogModal('${post.id}')" class="cursor-pointer group bg-white border border-slate-200 rounded-lg overflow-hidden hover:shadow-md transition-all flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                        <img
                            src="${getDriveUrl(post.driveId)}"
                            onerror="handleDriveImgError(this, '${post.driveId}', 'TIN TUC')"
                            alt="${post.title}"
                            loading="lazy"
                            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</p>
                            <h3 class="text-[12px] sm:text-[13.5px] font-bold text-slate-800 group-hover:text-brand-primary leading-snug mb-1.5 break-words">
                                ${post.title}
                            </h3>
                            <p class="hidden sm:block text-xs text-slate-500 leading-relaxed line-clamp-2">${post.excerpt}</p>
                        </div>
                        <span class="mt-2 inline-block text-[11px] font-semibold text-brand-primary group-hover:underline">Đọc tiếp &rarr;</span>
                    </div>
                </article>
            `).join('');
        }

        /* =========================================================
           SLIDER BANNER TỰ TRƯỢT 3 GIÂY (3000ms)
        ========================================================== */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderInterval = null;

        function updateSlider(index) {
            currentSlide = (index + totalSlides) % totalSlides;
            const track = document.getElementById('heroTrack');
            if (track) {
                track.style.transform = `translateX(-${currentSlide * 100}%)`;
            }
            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.remove('bg-white/50', 'w-2', 'md:w-2.5');
                    dot.classList.add('bg-amber-400', 'w-5', 'md:w-7');
                } else {
                    dot.classList.remove('bg-amber-400', 'w-5', 'md:w-7');
                    dot.classList.add('bg-white/50', 'w-2', 'md:w-2.5');
                }
            });
        }

        function startSliderAutoPlay() {
            stopSliderAutoPlay();
            sliderInterval = setInterval(() => {
                updateSlider(currentSlide + 1);
            }, 3000); // Tự trượt đúng 3 giây
        }

        function stopSliderAutoPlay() {
            if (sliderInterval) clearInterval(sliderInterval);
        }

        /* =========================================================
           GIỎ HÀNG (CART) & QUICK VIEW
        ========================================================== */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ đặt xe.`);
        }

        function updateCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalMoney = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-slate-400 text-xs sm:text-sm">
                        <i class="fa-solid fa-car-rear text-3xl mb-2 opacity-40"></i>
                        <p>Chưa có xe hoặc dịch vụ nào trong giỏ.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveUrl(item.driveId)}" onerror="handleDriveImgError(this, '${item.driveId}', 'XE')" alt="${item.name}" class="w-16 h-12 object-cover rounded shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-bold text-slate-800 break-words">${item.name}</p>
                        <p class="text-xs font-bold text-brand-primary mt-0.5">${formatVND(item.price)} <span class="text-[10px] font-normal text-slate-500">${item.unit}</span></p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-semibold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openQuickView(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.oldPrice, p.price);
            const modal = document.getElementById('quickViewModal');
            const content = document.getElementById('qvContent');

            content.innerHTML = `
                <div class="relative bg-slate-100 flex items-center justify-center">
                    ${discount > 0 ? `<span class="absolute top-3 left-3 w-10 h-10 rounded-full bg-brand-sale text-white text-xs font-bold flex items-center justify-center shadow">-${discount}%</span>` : ''}
                    <img src="${getDriveUrl(p.driveId)}" onerror="handleDriveImgError(this, '${p.driveId}', '${p.name}')" alt="${p.name}" class="w-full h-full max-h-[300px] sm:max-h-full object-cover">
                </div>
                <div class="p-4 sm:p-6 flex flex-col justify-between space-y-4">
                    <div>
                        <p class="text-[10px] uppercase tracking-wider text-slate-400 font-semibold">${p.categoryLabel}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-800 mt-1">${p.name}</h3>
                        <div class="flex items-baseline gap-2 mt-2">
                            <span class="text-xs sm:text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                            <span class="text-lg font-extrabold text-brand-primary">${formatVND(p.price)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-3">${p.desc}</p>
                        <div class="grid grid-cols-2 gap-2 mt-3 text-[11px] bg-slate-50 p-2.5 rounded-lg border border-slate-200">
                            <div><span class="text-slate-400">Số chỗ:</span> <strong class="text-slate-700">${p.seats}</strong></div>
                            <div><span class="text-slate-400">Hình thức:</span> <strong class="text-slate-700">${p.transmission}</strong></div>
                            <div><span class="text-slate-400">Nhiên liệu:</span> <strong class="text-slate-700">${p.fuel}</strong></div>
                            <div><span class="text-slate-400">Khu vực:</span> <strong class="text-slate-700">Đà Nẵng</strong></div>
                        </div>
                    </div>
                    <div class="flex flex-wrap gap-2">
                        <button type="button" onclick="addToCart('${p.id}'); closeQuickView();" class="flex-1 py-2.5 px-3 rounded-lg bg-brand-primary hover:bg-brand-dark text-white font-bold text-xs sm:text-sm">
                            Thêm vào giỏ xe
                        </button>
                        <a href="https://zalo.me/0935565986" target="_blank" rel="noopener" class="py-2.5 px-3.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs sm:text-sm">
                            Đặt qua Zalo
                        </a>
                    </div>
                </div>
            `;

            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeQuickView() {
            const modal = document.getElementById('quickViewModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openBlogModal(blogId) {
            const post = BLOG_POSTS.find(b => b.id === blogId);
            if (!post) return;
            document.getElementById('blogModalTitle').textContent = post.title;
            document.getElementById('blogModalBody').innerHTML = `
                <img src="${getDriveUrl(post.driveId)}" onerror="handleDriveImgError(this, '${post.driveId}', 'GIA HAN')" alt="${post.title}" class="w-full max-h-64 object-cover rounded-lg">
                <p class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>Ngày đăng: ${post.date} • Gia Hân Travel</p>
                <p class="font-semibold text-slate-800">${post.excerpt}</p>
                <p>${post.content}</p>
                <div class="pt-3 border-t border-slate-200 flex flex-wrap gap-2">
                    <a href="tel:0935565986" class="px-4 py-2 rounded-lg bg-brand-primary text-white text-xs font-bold">Gọi tư vấn: 0935.565.986</a>
                    <a href="#form-bao-gia" onclick="closeBlogModal()" class="px-4 py-2 rounded-lg border border-brand-primary text-brand-primary text-xs font-bold">Nhận báo giá ngay</a>
                </div>
            `;
            const modal = document.getElementById('blogModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeBlogModal() {
            const modal = document.getElementById('blogModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* Tìm kiếm trực tiếp trên thanh tìm kiếm hàng trên */
        function performSearch() {
            const input = document.getElementById('headerSearchInput');
            const query = (input.value || '').trim().toLowerCase();
            const section = document.getElementById('searchResultsSection');
            const grid = document.getElementById('searchResultsGrid');
            const label = document.getElementById('searchKeywordLabel');

            if (!query) {
                section.classList.add('hidden');
                return;
            }

            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(query) ||
                p.categoryLabel.toLowerCase().includes(query) ||
                p.desc.toLowerCase().includes(query)
            );

            label.textContent = `"${input.value.trim()}" (${matched.length} kết quả)`;
            if (matched.length === 0) {
                grid.innerHTML = `<p class="col-span-full text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0935.565.986</strong> để được hỗ trợ ngay.</p>`;
            } else {
                grid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            section.classList.remove('hidden');
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function prefillService(serviceName) {
            const note = document.getElementById('qNote');
            if (note) {
                note.value = `Tôi cần báo giá dịch vụ: ${serviceName}`;
            }
        }

        /* Hiển thị thông báo Toast thân thiện thay cho alert() */
        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 3200);
        }

        /* =========================================================
           KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
        ========================================================== */
        document.addEventListener('DOMContentLoaded', () => {
            renderAllProductSections();
            renderBlogPosts();
            updateCartUI();
            startSliderAutoPlay();

            // Slider controls
            document.getElementById('sliderPrevBtn').addEventListener('click', () => {
                updateSlider(currentSlide - 1);
                startSliderAutoPlay();
            });
            document.getElementById('sliderNextBtn').addEventListener('click', () => {
                updateSlider(currentSlide + 1);
                startSliderAutoPlay();
            });
            document.querySelectorAll('.slider-dot').forEach(dot => {
                dot.addEventListener('click', () => {
                    updateSlider(parseInt(dot.dataset.slide, 10));
                    startSliderAutoPlay();
                });
            });

            // Mobile touch swipe cho banner
            let touchStartX = 0;
            const sliderEl = document.getElementById('heroSlider');
            sliderEl.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', (e) => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    updateSlider(diff < 0 ? currentSlide + 1 : currentSlide - 1);
                    startSliderAutoPlay();
                }
            }, { passive: true });

            // Mobile Drawer
            const mobileDrawer = document.getElementById('mobileDrawer');
            const mobileBackdrop = document.getElementById('mobileDrawerBackdrop');
            function openMobileMenu() {
                mobileBackdrop.classList.remove('hidden');
                setTimeout(() => mobileBackdrop.classList.add('opacity-100'), 10);
                mobileDrawer.classList.remove('-translate-x-full');
            }
            function closeMobileMenu() {
                mobileDrawer.classList.add('-translate-x-full');
                mobileBackdrop.classList.remove('opacity-100');
                setTimeout(() => mobileBackdrop.classList.add('hidden'), 200);
            }
            document.getElementById('mobileMenuOpenBtn').addEventListener('click', openMobileMenu);
            document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
            mobileBackdrop.addEventListener('click', closeMobileMenu);
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', closeMobileMenu);
            });
            document.querySelectorAll('.mobile-accordion-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const panel = btn.nextElementSibling;
                    const icon = btn.querySelector('i');
                    panel.classList.toggle('hidden');
                    icon.classList.toggle('rotate-180');
                });
            });

            // Cart Drawer
            const cartDrawer = document.getElementById('cartDrawer');
            const cartBackdrop = document.getElementById('cartBackdrop');
            function openCart() {
                cartBackdrop.classList.remove('hidden');
                cartDrawer.classList.remove('translate-x-full');
            }
            function closeCart() {
                cartDrawer.classList.add('translate-x-full');
                cartBackdrop.classList.add('hidden');
            }
            document.getElementById('cartOpenBtn').addEventListener('click', openCart);
            document.getElementById('cartCloseBtn').addEventListener('click', closeCart);
            cartBackdrop.addEventListener('click', closeCart);

            document.getElementById('cartCheckoutBtn').addEventListener('click', () => {
                if (cart.length === 0) {
                    showToast('Giỏ đặt xe đang trống. Vui lòng chọn dòng xe cần thuê.');
                    return;
                }
                const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
                closeCart();
                document.getElementById('qNote').value = `Yêu cầu đặt xe từ giỏ hàng: ${summary}`;
                document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
                showToast('Đã chuyển danh sách xe sang form báo giá. Vui lòng nhập SĐT để xác nhận!');
            });

            // Modals close
            document.getElementById('qvCloseBtn').addEventListener('click', closeQuickView);
            document.getElementById('quickViewModal').addEventListener('click', (e) => {
                if (e.target.id === 'quickViewModal') closeQuickView();
            });
            document.getElementById('blogModalClose').addEventListener('click', closeBlogModal);
            document.getElementById('blogModal').addEventListener('click', (e) => {
                if (e.target.id === 'blogModal') closeBlogModal();
            });

            // Search events
            document.getElementById('headerSearchBtn').addEventListener('click', performSearch);
            document.getElementById('headerSearchInput').addEventListener('keydown', (e) => {
                if (e.key === 'Enter') performSearch();
            });
            document.getElementById('clearSearchBtn').addEventListener('click', () => {
                document.getElementById('headerSearchInput').value = '';
                document.getElementById('searchResultsSection').classList.add('hidden');
            });

            // Form báo giá submit
            document.getElementById('quoteForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                showToast(`Cảm ơn ${name}! Gia Hân Travel đã nhận yêu cầu và sẽ gọi lại số ${phone} trong ít phút.`);
                e.target.reset();
            });
        });
    </script>
</body>
</html>
