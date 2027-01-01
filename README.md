<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>نظام إدارة متوسطة الغد المبارك للبنين</title>
  
  <!-- أيقونة التطبيق المدمجة عالية الدقة (SVG Vector 4K) -->
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://w3.org' viewBox='0 0 512 512'%3E%3Cdefs%3E%3ClinearGradient id='bg' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%23065f46'/%3E%3Cstop offset='100%25' stop-color='%23022c22'/%3E%3C/linearGradient%3E%3ClinearGradient id='gold' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%23fde68a'/%3E%3Cstop offset='50%25' stop-color='%23d97706'/%3E%3Cstop offset='100%25' stop-color='%2392400e'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='512' height='512' rx='115' fill='url(%23bg)' stroke='url(%23gold)' stroke-width='16'/%3E%3Cpath d='M256 75 C175 135 145 190 145 270 L145 360 L367 360 L367 270 C367 190 337 135 256 75 Z' fill='none' stroke='url(%23gold)' stroke-width='12'/%3E%3Cpath d='M130 330 Q195 305 256 335 Q317 305 382 330 L382 395 Q317 370 256 400 Q195 370 130 395 Z' fill='url(%23gold)'/%3E%3Cpath d='M330 165 L395 110 L365 185 L315 245 L302 238 Z' fill='%23fef3c7'/%3E%3C/svg%3E" />
  <link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://w3.org' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='115' fill='%23064e3b'/%3E%3Cpath d='M256 80 C180 140 150 195 150 270 L150 360 L362 360 L362 270 C362 195 332 140 256 80 Z' fill='none' stroke='%23f59e0b' stroke-width='14'/%3E%3Cpath d='M130 330 Q195 305 256 335 Q317 305 382 330 L382 395 Q317 370 256 400 Q195 370 130 395 Z' fill='%23f59e0b'/%3E%3C/svg%3E" />

  <link href="https://googleapis.com" rel="stylesheet">
  <script src="https://tailwindcss.com"></script>

  <style>
    * { font-family: 'Cairo', sans-serif; -webkit-font-smoothing: antialiased; text-rendering: optimizeLegibility; }

    /* خلفية الصرح الحضاري متجاوبة للموبايل واللابتوب مع تدرج زمردي فخم */
    body {
      min-height: 100vh;
      background-color: #022c22;
      background-image: 
        linear-gradient(160deg, rgba(6, 78, 59, 0.80) 0%, rgba(2, 44, 34, 0.90) 100%),
        url('icons/login-bg.jpg'),
        url('https://unsplash.com');
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
    }

    @media (min-width: 768px) {
      body {
        background-image: 
          linear-gradient(160deg, rgba(6, 78, 59, 0.74) 0%, rgba(2, 44, 34, 0.88) 100%),
          url('icons/login-bg-desktop.jpg'),
          url('https://unsplash.com');
      }
    }

    /* البطاقات الزجاجية عالية الدقة */
    .glass-panel {
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(217, 119, 6, 0.35);
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.28);
    }

    /* تنسيق الطباعة على ورق A4 */
    @media print {
      body { background: #fff !important; }
      .no-print { display: none !important; }
      .print-only { display: block !important; }
      .glass-panel { box-shadow: none !important; border: 1px solid #000 !important; background: #fff !important; }
      @page { size: A4 portrait; margin: 12mm; }
    }
  </style>
</head>
<body class="text-slate-800 pb-20">

  <!-- زر الموسيقى الهادئة العائم -->
  <button id="musicBtn" onclick="toggleMusic()" title="تشغيل/إيقاف الموسيقى الهادئة"
    class="no-print fixed bottom-5 left-5 z-50 w-13 h-13 p-3.5 rounded-full bg-gradient-to-br from-emerald-800 to-emerald-950 text-amber-200 border-2 border-amber-500 shadow-2xl hover:scale-110 transition-all flex items-center justify-center text-xl">
    🔇
  </button>

  <!-- شاشة تسجيل الدخول -->
  <div id="loginScreen" class="min-h-screen flex items-center justify-center p-4">
    <div class="glass-panel w-full max-w-md rounded-3xl p-8 text-center">
      <!-- شعار الصرح والكتاب الذهبي -->
      <div class="w-24 h-24 mx-auto mb-4 rounded-2xl bg-gradient-to-br from-emerald-800 to-emerald-950 border-2 border-amber-400 shadow-lg flex items-center justify-center">
        <svg class="w-16 h-16" viewBox="0 0 512 512">
          <path d="M256 75 C175 135 145 190 145 270 L145 360 L367 360 L367 270 C367 190 337 135 256 75 Z" fill="none" stroke="#fbbf24" stroke-width="16"/>
          <path d="M130 330 Q195 305 256 335 Q317 305 382 330 L382 395 Q317 370 256 400 Q195 370 130 395 Z" fill="#f59e0b"/>
          <path d="M330 165 L395 110 L365 185 L315 245 L302 238 Z" fill="#fef3c7"/>
        </svg>
      </div>

      <h1 class="text-2xl font-extrabold text-emerald-950 mb-1">متوسطة الغد المبارك للبنين</h1>
      <p class="text-sm text-amber-700 font-semibold mb-6">النظام الإلكتروني الموحد للدرجات والحضور</p>

      <div class="space-y-4 text-right">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">اسم المستخدم</label>
          <input id="loginUser" type="text" placeholder="أدخل اسم المستخدم" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-emerald-700 focus:ring-2 focus:ring-emerald-200 outline-none transition" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">كلمة المرور</label>
          <input id="loginPass" type="password" placeholder="••••••••" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-emerald-700 focus:ring-2 focus:ring-emerald-200 outline-none transition" />
        </div>
        <p id="loginError" class="text-xs text-red-600 font-bold hidden">بيانات الدخول غير صحيحة، حاول مرة أخرى.</p>
        <button onclick="handleLogin()" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-emerald-800 to-emerald-700 hover:from-emerald-900 hover:to-emerald-800 text-white font-bold shadow-lg transition transform active:scale-95">
          تسجيل الدخول للنظام
        </button>
      </div>
    </div>
  </div>

  <!-- لوحة التحكم الرئيسية -->
  <div id="mainApp" class="hidden max-w-6xl mx-auto p-4 md:p-6">
    <!-- الشريط العلوي -->
    <header class="glass-panel rounded-2xl p-4 mb-6 flex flex-wrap items-center justify-between gap-4 no-print">
      <div class="flex items-center gap-3">
        <div class="w-12 h-12 rounded-xl bg-emerald-900 border border-amber-400 flex items-center justify-center text-amber-300 font-bold text-xl">🏛️</div>
        <div>
          <h2 class="font-extrabold text-emerald-950 text-lg">متوسطة الغد المبارك للبنين</h2>
          <p class="text-xs text-slate-500">العام الدراسي 2026 - 2027 | لوحة الإدارة والدرجات</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button onclick="switchTab('grades')" id="tabBtnGrades" class="px-4 py-2 rounded-xl bg-emerald-800 text-white text-sm font-bold">📊 سجل الدرجات</button>
        <button onclick="switchTab('attendance')" id="tabBtnAttendance" class="px-4 py-2 rounded-xl bg-slate-100 text-slate-700 text-sm font-bold hover:bg-slate-200">📅 الحضور والغياب</button>
        <button onclick="window.print()" class="px-4 py-2 rounded-xl bg-amber-600 text-white text-sm font-bold hover:bg-amber-700">🖨️ طباعة A4</button>
        <button onclick="exportBackup()" class="px-3 py-2 rounded-xl bg-slate-800 text-white text-xs font-bold hover:bg-slate-900">💾 نسخ احتياطي</button>
        <button onclick="logout()" class="px-3 py-2 rounded-xl bg-red-50 text-red-700 border border-red-200 text-xs font-bold hover:bg-red-100">خروج</button>
      </div>
    </header>

    <!-- قسم الدرجات والنتائج -->
    <section id="gradesSection" class="glass-panel rounded-3xl p-6">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-5 no-print">
        <div class="flex flex-wrap items-center gap-2">
          <select id="gradeFilter" onchange="renderTable()" class="px-3 py-2 rounded-xl border border-slate-300 text-sm font-bold bg-white">
            <option value="الأول المتوسط">الصف الأول المتوسط</option>
            <option value="الثاني المتوسط">الصف الثاني المتوسط</option>
            <option value="الثالث المتوسط">الصف الثالث المتوسط</option>
          </select>
          <input id="newStudentName" type="text" placeholder="اسم الطالب الجديد..." class="px-3 py-2 rounded-xl border border-slate-300 text-sm" />
          <button onclick="addStudent()" class="px-4 py-2 rounded-xl bg-emerald-700 text-white text-sm font-bold hover:bg-emerald-800">+ إضافة طالب</button>
        </div>

        <div class="flex items-center gap-2">
          <input id="newSubjectName" type="text" placeholder="اسم مادة/عمود..." class="px-3 py-2 rounded-xl border border-slate-300 text-sm w-36" />
          <button onclick="addSubject()" class="px-3 py-2 rounded-xl bg-amber-600 text-white text-sm font-bold hover:bg-amber-700">+ عمود</button>
        </div>
      </div>

      <!-- ترويسة خاصة بالطباعة A4 -->
      <div class="hidden print-only text-center mb-6 border-b-2 border-black pb-4">
        <h1 class="text-xl font-bold">جمهورية العراق - وزارة التربية</h1>
        <h2 class="text-lg font-bold">إدارة متوسطة الغد المبارك للبنين</h2>
        <p id="printSubtitle" class="text-sm mt-1">سجل الدرجات النهائية</p>
      </div>

      <div class="overflow-x-auto">
        <table class="w-full text-sm text-center border-collapse">
          <thead>
            <tr id="tableHeader" class="bg-emerald-900 text-white"></tr>
          </thead>
          <tbody id="tableBody" class="divide-y divide-slate-200"></tbody>
        </table>
      </div>
    </section>

    <!-- قسم الحضور والغياب -->
    <section id="attendanceSection" class="hidden glass-panel rounded-3xl p-6">
