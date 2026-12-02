<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>خيرات الريف | منتجات ريفية طبيعية 100%</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #faf8f5;
      color: #1f2937;
      scroll-behavior: smooth;
    }
    .hero-bg {
      background-image: linear-gradient(to left, rgba(20, 54, 38, 0.92), rgba(20, 54, 38, 0.72)), url('https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1600&q=80');
      background-size: cover;
      background-position: center;
    }
    .product-card:hover .product-img {
      transform: scale(1.08);
    }
    .product-img {
      transition: transform 0.5s cubic-bezier(0.25, 0.46, 0.45, 0.94);
    }
    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f1ede6;
    }
    ::-webkit-scrollbar-thumb {
      background: #2d6a4f;
      border-radius: 4px;
    }
  </style>
</head>
<body class="antialiased">

  <!-- الشريط العلوي -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-amber-100 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
      <!-- الشعار -->
      <a href="#" class="flex items-center gap-3 group">
        <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-emerald-700 to-emerald-900 flex items-center justify-center text-white shadow-md group-hover:scale-105 transition">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-amber-300" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
          </svg>
        </div>
        <div>
          <span class="text-2xl font-black text-emerald-900 tracking-tight block leading-none">خيرات الريف</span>
          <span class="text-xs font-semibold text-amber-700">من المزرعة إلى مائدتك مباشرة</span>
        </div>
      </a>

      <!-- روابط التنقل -->
      <nav class="hidden md:flex items-center gap-8 font-bold text-gray-700">
        <a href="#home" class="hover:text-emerald-700 transition">الرئيسية</a>
        <a href="#features" class="hover:text-emerald-700 transition">لماذا خيرات الريف؟</a>
        <a href="#products" class="hover:text-emerald-700 transition">منتجاتنا</a>
        <a href="#about" class="hover:text-emerald-700 transition">قصتنا</a>
        <a href="#contact" class="hover:text-emerald-700 transition">تواصل معنا</a>
      </nav>

      <!-- زر سلة التسوق -->
      <div class="flex items-center gap-3">
        <button onclick="toggleCart()" class="relative flex items-center gap-2 bg-emerald-800 hover:bg-emerald-900 text-white px-4 py-2.5 rounded-xl font-bold shadow-sm transition cursor-pointer">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <span class="hidden sm:inline">السلة</span>
          <span id="cart-badge" class="bg-amber-400 text-emerald-950 text-xs font-black px-2 py-0.5 rounded-full">0</span>
        </button>
      </div>
    </div>
  </header>

  <!-- القسم الترحيبي (Hero) بصورة ريفية واقعية -->
  <section id="home" class="hero-bg text-white relative overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 md:py-24 grid md:grid-cols-2 gap-12 items
