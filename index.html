<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pi-Tasker</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    * { box-sizing: border-box; }
    html, body {
      font-family: Tahoma, Arial, sans-serif;
      background: #f6f5fa;
      margin: 0;
      color: #2d2d2d;
      direction: rtl;
      text-align: right;
    }
    html[dir="ltr"], html[dir="ltr"] body {
      font-family: Arial, Tahoma, sans-serif;
      direction: ltr;
      text-align: left;
    }
    .app {
      max-width: 480px;
      margin: 0 auto;
      background: #fff;
      min-height: 100vh;
      padding-bottom: 36px;
    }
    .header {
      background: #5b21b6;
      color: #fff;
      padding: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      border-radius: 0 0 16px 16px;
    }
    .header h1 { margin: 0; font-size: 20px; }
    .head-right {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
      justify-content: flex-end;
    }
    .user-btn, .lang-sel {
      background: rgba(255, 255, 255, 0.16);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      padding: 5px 8px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .user-btn { unicode-bidi: isolate; }
    .lang-sel option {
      background: #1e1b4b;
      color: #fff;
    }
    .badge {
      background: #f59e0b;
      color: #1e1b4b;
      padding: 5px 10px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: bold;
    }
    .add-btn {
      width: calc(100% - 32px);
      margin: 16px 16px 12px;
      background: #f59e0b;
      color: #1e1b4b;
      border: 0;
      padding: 12px;
      border-radius: 10px;
      font-weight: bold;
      font-size: 15px;
      cursor: pointer;
    }
    .tx-warning {
      margin: 0 16px 14px;
      background: #fffbeb;
      border: 1px solid #fcd34d;
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 12px;
      color: #78350f;
      line-height: 1.55;
    }
    .tx-warning strong {
      color: #92400e;
    }
    .beta-free-note {
      margin: 0 16px 14px;
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
      border-radius: 12px;
      padding: 9px 12px;
      font-size: 12px;
      color: #166534;
      line-height: 1.5;
    }
    .filters-wrap {
      margin: 0 16px 14px;
      background: #faf9ff;
      border: 1px solid #ede9fe;
      border-radius: 12px;
      padding: 10px;
    }
    .search-input {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font: inherit;
      font-size: 13px;
      margin-bottom: 8px;
      background: #fff;
    }
    .filter-tabs {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }
    .f-btn {
      background: #f3f4f6;
      color: #374151;
      border: 0;
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .f-btn.active {
      background: #5b21b6;
      color: #fff;
    }
    .row-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 0 16px 12px;
    }
    .row-head h2 { margin: 0; font-size: 16px; color: #1e1b4b; }
    .ref-btn {
      background: #ede9fe;
      color: #5b21b6;
      border: 0;
      padding: 6px 10px;
      border-radius: 8px;
      font-weight: bold;
      font-size: 12px;
      cursor: pointer;
    }
    .card {
      border: 1px solid #e5e7eb;
      border-radius: 12px;
      margin: 0 16px 12px;
      padding: 14px;
      background: #fff;
    }
    .top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 8px;
    }
    .title { margin: 0 0 6px; font-size: 15px; color: #1e1b4b; }
    .price {
      background: #fef3c7;
      color: #b45309;
      padding: 3px 9px;
      border-radius: 14px;
      font-weight: bold;
      font-size: 12px;
      white-space: nowrap;
      direction: ltr;
    }
    .meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
      font-size: 12px;
      color: #6b7280;
      margin-bottom: 8px;
    }
    .st {
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: bold;
    }
    .st-open { background: #dcfce7; color: #15803d; }
    .st-progress { background: #fef3c7; color: #b45309; }
    .st-done { background: #dbeafe; color: #1d4ed8; }
    .ctrl-group { display: flex; gap: 6px; align-items: center; flex-wrap: wrap; }
    .st-btn {
      background: #f1f5f9;
      color: #334155;
      border: 1px solid #cbd5e1;
      padding: 4px 8px;
      border-radius: 7px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }
    .done-btn {
      background: #ecfdf5;
      color: #15803d;
      border: 1px solid #86efac;
      padding: 4px 8px;
      border-radius: 7px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }
    .del-btn {
      background: #fef2f2;
      color: #dc2626;
      border: 1px solid #fecaca;
      padding: 4px 8px;
      border-radius: 7px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }
    .desc {
      margin: 0 0 10px;
      font-size: 13px;
      color: #4b5563;
      line-height: 1.5;
    }
    .ref-box {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 10px;
      padding: 8px 10px;
      margin-bottom: 10px;
      font-size: 12px;
      color: #1e3a8a;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .ref-box a {
      color: #1d4ed8;
      font-weight: bold;
      text-decoration: underline;
      word-break: break-all;
    }
    .accepted-box {
      background: #f5f3ff;
      border: 1px solid #ddd6fe;
      border-radius: 10px;
      padding: 9px 10px;
      margin-bottom: 10px;
      font-size: 12px;
      color: #4c1d95;
    }
    .private-notice {
      margin-top: 6px;
      font-size: 11px;
      color: #6b21a8;
      background: #ede9fe;
      padding: 6px 8px;
      border-radius: 7px;
    }
    .contact-card {
      margin-top: 8px;
      padding: 8px;
      background: #fff;
      border: 1px solid #c4b5fd;
      border-radius: 8px;
      font-size: 12px;
      color: #1f2937;
    }
    .contact-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
      margin-top: 6px;
    }
    .contact-row:first-child { margin-top: 0; }
    .contact-right {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .contact-val {
      font-weight: bold;
      color: #5b21b6;
      unicode-bidi: isolate;
      word-break: break-all;
    }
    .copy-btn {
      background: #f3e8ff;
      color: #5b21b6;
      border: 1px solid #d8b4fe;
      padding: 2px 7px;
      border-radius: 6px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }
    .delivery-box {
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 10px;
      font-size: 12px;
      color: #14532d;
    }
    .delivery-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .sent-time {
      font-size: 11px;
      color: #166534;
      background: #dcfce7;
      padding: 2px 8px;
      border-radius: 999px;
      font-weight: bold;
      unicode-bidi: isolate;
    }
    .delivery-box a {
      display: inline-block;
      margin-top: 6px;
      color: #15803d;
      font-weight: bold;
      word-break: break-all;
    }
    .rev-note-box {
      margin-top: 8px;
      padding: 8px 10px;
      background: #fff7ed;
      border: 1px solid #fdba74;
      border-radius: 8px;
      font-size: 12px;
      color: #9a3412;
    }
    .approval-banner {
      margin-top: 8px;
      padding: 8px 10px;
      border-radius: 8px;
      font-size: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .approval-pending {
      background: #fefce8;
      border: 1px solid #fde047;
      color: #854d0e;
    }
    .approval-confirmed {
      background: #dcfce7;
      border: 1px solid #86efac;
      color: #166534;
      font-weight: bold;
    }
    .approval-actions {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      align-items: center;
    }
    .rev-btn {
      background: #fff7ed;
      color: #c2410c;
      border: 1px solid #fb923c;
      padding: 6px 10px;
      border-radius: 7px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }
    .approve-btn {
      background: #15803d;
      color: #fff;
      border: 0;
      padding: 6px 10px;
      border-radius: 7px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }
    .foot {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
      border-top: 1px solid #f3f4f6;
      padding-top: 10px;
    }
    .foot-btns { display: flex; gap: 6px; flex-wrap: wrap; }
    .publisher {
      font-size: 12px;
      color: #4b5563;
      unicode-bidi: isolate;
    }
    .btn-o {
      background: #f3e8ff;
      color: #5b21b6;
      border: 0;
      padding: 7px 10px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .btn-d {
      background: #e0f2fe;
      color: #0369a1;
      border: 0;
      padding: 7px 10px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .btn-a {
      background: #6d28d9;
      color: #fff;
      border: 0;
      padding: 7px 12px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .empty {
      margin: 0 16px;
      padding: 20px;
      text-align: center;
      color: #6b7280;
      border: 1px dashed #cbd5e1;
      border-radius: 12px;
    }
    .app-footer {
      margin: 22px 16px 0;
      padding-top: 14px;
      border-top: 1px solid #ede9fe;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .footer-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      align-items: center;
    }
    .feedback-btn {
      background: #fff7ed;
      color: #c2410c;
      border: 1px solid #fed7aa;
      padding: 8px 12px;
      border-radius: 9px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .inbox-btn {
      background: #f3e8ff;
      color: #5b21b6;
      border: 1px solid #ddd6fe;
      padding: 8px 10px;
      border-radius: 9px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .footer-note {
      font-size: 11px;
      color: #6b7280;
    }
    .backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15,23,42,.6);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 20;
    }
    .backdrop.show { display: flex; }
    .modal {
      width: 100%;
      max-width: 420px;
      max-height: 85vh;
      overflow-y: auto;
      background: #fff;
      border-radius: 14px;
      padding: 18px;
    }
    .modal-warn {
      background: #fffbeb;
      border: 1px solid #fcd34d;
      color: #78350f;
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 11px;
      line-height: 1.5;
      margin-bottom: 12px;
    }
    .field { margin-bottom: 12px; }
    .field label {
      display: block;
      margin-bottom: 5px;
      font-size: 13px;
      font-weight: bold;
    }
    .field small {
      display: block;
      margin-top: 4px;
      font-size: 11px;
      color: #6b7280;
    }
    .field input, .field textarea, .field select {
      width: 100%;
      padding: 10px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font: inherit;
    }
    .actions { display: flex; gap: 8px; margin-top: 14px; }
    .actions button {
      flex: 1;
      padding: 10px;
      border: 0;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
    }
    .c-btn { background: #e5e7eb; }
    .s-btn { background: #6d28d9; color: #fff; }
    .offer {
      background: #faf5ff;
      border: 1px solid #e9d5ff;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 8px;
    }
    .offer.ok { background: #f0fdf4; border-color: #86efac; }
    .fb-item {
      background: #fafaf9;
      border: 1px solid #e7e5e4;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 8px;
      font-size: 12px;
    }
    .acc-btn {
      background: #16a34a;
      color: #fff;
      border: 0;
      padding: 6px 10px;
      border-radius: 7px;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
    }
    .toast {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      background: #1e1b4b;
      color: #fff;
      padding: 9px 16px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: bold;
      display: none;
      z-index: 40;
      max-width: 90%;
      text-align: center;
    }
    .toast.show { display: block; }
  </style>
</head>
<body>
  <div class="app">
    <header class="header">
      <div>
        <h1 id="appTitle">Pi-Tasker</h1>
        <small id="appSubtitle">سوق المهام المصغرة</small>
      </div>
      <div class="head-right">
        <select id="langSelect" class="lang-sel" aria-label="Language">
          <option value="ar">العربية</option>
          <option value="en">English</option>
          <option value="fr">Français</option>
          <option value="es">Español</option>
        </select>
        <button type="button" class="user-btn" id="openProfile" title="تغيير اسم المستخدم">👤 <span id="headerUsername">@hosam_pi</span></button>
        <span class="badge" id="onlineBadge">متصل 🟢</span>
      </div>
    </header>
    <button type="button" class="add-btn" id="openAdd">➕ أضف مهمة جديدة</button>

    <div class="tx-warning" id="txWarningBox" role="alert">
      <strong id="txWarningTitle">⚠️ تنبيه هام قبل أي تعامل مادي أو تحويل:</strong>
      <span id="txWarningBody">أي تحويل أو مقابل مادي أو عملة يتم مباشرةً بين الطرفين خارج المنصة؛ تأكد من استلام العمل ومطابقته للاتفاق قبل إرسال أي تحويل أو اعتماد المكافأة، ولا تشارك بياناتك السرية أو كلمات المرور.</span>
    </div>

    <div class="beta-free-note" id="betaFreeBox">
      <strong id="betaFreeTitle">✨ فترة التشغيل التجريبي:</strong>
      <span id="betaFreeBody">النشر وتقديم العروض واستخدام المنصة متاح مجاناً بالكامل حالياً للتركيز على بناء الثقة وإتمام المهام بنجاح.</span>
    </div>

    <div class="filters-wrap">
      <input type="search" id="searchInput" class="search-input" placeholder="ابحث بعنوان المهمة أو التصنيف..." />
      <div class="filter-tabs" id="filterTabs">
        <button type="button" class="f-btn active" data-filter="all" id="fltAll">الكل</button>
        <button type="button" class="f-btn" data-filter="open" id="fltOpen">متاحة</button>
        <button type="button" class="f-btn" data-filter="in_progress" id="fltProg">قيد التنفيذ</button>
        <button type="button" class="f-btn" data-filter="completed" id="fltDone">مكتملة</button>
      </div>
    </div>

    <div class="row-head">
      <h2 id="tasksHeading">المهام المطلوبة حالياً</h2>
      <button type="button" class="ref-btn" id="refBtn">🔄 تحديث</button>
    </div>
    <div id="list"></div>

    <footer class="app-footer">
      <div class="footer-actions">
        <button type="button" class="feedback-btn" id="openFeedback">⚠️ إبلاغ عن مشكلة أو ملاحظة</button>
        <button type="button" class="inbox-btn" id="openInbox">📥 الملاحظات</button>
      </div>
      <span class="footer-note" id="footerNote">Pi-Tasker • نسخة تجريبية</span>
    </footer>
  </div>

  <div class="backdrop" id="profileMod">
    <div class="modal">
      <h3 id="profTitle">تغيير اسم المستخدم</h3>
      <p id="profHint" style="font-size:12px;color:#6b7280;margin-top:0">سيتم استخدام هذا الاسم تلقائياً عند نشر المهام وتقديم العروض.</p>
      <form id="profileForm">
        <div class="field">
          <label id="profLabel">اسم المستخدم أو الاسم المعروض</label>
          <input id="pUsername" required placeholder="@hosam_pi" />
        </div>
        <div class="actions">
          <button type="button" class="c-btn" data-close="profileMod" id="profCancel">إلغاء</button>
          <button type="submit" class="s-btn" id="profSave">حفظ الاسم</button>
        </div>
      </form>
    </div>
  </div>

  <div class="backdrop" id="taskMod">
    <div class="modal">
      <h3 id="taskModTitle">إضافة مهمة جديدة</h3>
      <form id="taskForm">
        <div class="field"><label id="lblTitle">العنوان</label><input id="tTitle" required /></div>
        <div class="field"><label id="lblCat">التصنيف</label>
          <select id="tCat" required>
            <option value="" id="optChoose">اختر</option>
            <option value="تصميم" id="catDesign">تصميم</option>
            <option value="ترجمة" id="catTranslate">ترجمة</option>
            <option value="كتابة ومحتوى" id="catWriting">كتابة ومحتوى</option>
            <option value="برمجة" id="catDev">برمجة</option>
            <option value="تسويق" id="catMkt">تسويق</option>
            <option value="خدمات أخرى" id="catOther">خدمات أخرى</option>
          </select>
        </div>
        <div class="field"><label id="lblReward">المكافأة (Pi)</label><input id="tReward" type="number" min="0.01" step="0.01" required /></div>
        <div class="field"><label id="lblDur">المدة</label>
          <select id="tDur">
            <option value="24 ساعة" id="dur24h">24 ساعة</option>
            <option value="يومان" id="dur2d">يومان</option>
            <option value="3 أيام" id="dur3d">3 أيام</option>
            <option value="أسبوع" id="dur1w">أسبوع</option>
          </select>
        </div>
        <div class="field">
          <label id="lblRefUrl">رابط ملفات العمل أو الفكرة (اختياري)</label>
          <input id="tRefUrl" type="url" placeholder="https://drive.google.com/..." />
          <small id="refUrlHint">ارفع الصور أو ملفات الفكرة على Drive أو Canva أو Figma وضع الرابط هنا.</small>
        </div>
        <div class="field">
          <label id="lblOwnerContact">وسيلة التواصل (واتساب / تليجرام / موبايل)</label>
          <input id="tOwnerContact" placeholder="مثال: 010xxxxxxxx أو @telegram" />
          <small id="ownerContactHint">تُحفظ بشكل خاص ولا تظهر للعامة؛ تظهر فقط للطرفين المتواصلين بعد قبول العرض.</small>
        </div>
        <div class="field"><label id="lblDesc">الوصف</label><textarea id="tDesc" required></textarea></div>
        <div class="actions">
          <button type="button" class="c-btn" data-close="taskMod" id="taskCancel">إلغاء</button>
          <button type="submit" class="s-btn" id="taskSubmit">نشر</button>
        </div>
      </form>
    </div>
  </div>

  <div class="backdrop" id="deliveryMod">
    <div class="modal">
      <h3 id="delModTitle">تسليم المهمة</h3>
      <p id="delTaskName" style="font-size:12px;color:#6b7280"></p>
      <form id="deliveryForm">
        <div class="field">
          <label id="lblDelUrl">رابط التسليم (ملف / تصميم / صفحة)</label>
          <input id="dUrl" type="url" required placeholder="https://..." />
        </div>
        <div class="field">
          <label id="lblDelNote">ملاحظات أو تفاصيل التسليم</label>
          <textarea id="dNote" placeholder=""></textarea>
        </div>
        <div class="actions">
          <button type="button" class="c-btn" data-close="deliveryMod" id="delCancel">إلغاء</button>
          <button type="submit" class="s-btn" id="delSubmit">إرسال التسليم</button>
        </div>
      </form>
    </div>
  </div>

  <div class="backdrop" id="revisionMod">
    <div class="modal">
      <h3 id="revModTitle">طلب تعديل أو إضافة</h3>
      <p id="revTaskName" style="font-size:12px;color:#6b7280"></p>
      <form id="revisionForm">
        <div class="field">
          <label id="lblRevType">نوع الطلب</label>
          <select id="revType" required>
            <option value="revision" id="revOptMod">طلب تعديل على التسليم</option>
            <option value="addition" id="revOptAdd">طلب إضافة جديدة</option>
          </select>
        </div>
        <div class="field">
          <label id="lblRevNote">تفاصيل التعديل أو الإضافة المطلوبة</label>
          <textarea id="revNote" required placeholder=""></textarea>
        </div>
        <div class="actions">
          <button type="button" class="c-btn" data-close="revisionMod" id="revCancel">إلغاء</button>
          <button type="submit" class="s-btn" id="revSubmit">إرسال الطلب</button>
        </div>
      </form>
    </div>
  </div>

  <div class="backdrop" id="offerMod">
    <div class="modal">
      <h3 id="offModTitle">تقديم عرض</h3>
      <p id="offTaskName" style="font-size:12px;color:#6b7280"></p>
      <div class="modal-warn" id="offerModWarn"></div>
      <form id="offerForm">
        <div class="field"><label id="lblWorkerName">اسمك</label><input id="wName" required placeholder="@hosam_pi" /></div>
        <div class="field">
          <label id="lblWorkerContact">وسيلة التواصل (واتساب / تليجرام / موبايل)</label>
          <input id="wContact" placeholder="مثال: 010xxxxxxxx أو @telegram" />
          <small id="workerContactHint">تظهر فقط بعد قبول عرضك للطرفين المتواصلين، وليست متاحة للعامة.</small>
        </div>
        <div class="field"><label id="lblWorkerMsg">رسالتك</label><textarea id="wMsg" required></textarea></div>
        <div class="actions">
          <button type="button" class="c-btn" data-close="offerMod" id="offCancel">إلغاء</button>
          <button type="submit" class="s-btn" id="offSubmit">إرسال</button>
        </div>
      </form>
    </div>
  </div>

  <div class="backdrop" id="viewMod">
    <div class="modal">
      <h3 id="viewModTitle">العروض المقدمة</h3>
      <p id="viewTaskName" style="font-size:12px;color:#6b7280"></p>
      <div class="modal-warn" id="viewModWarn"></div>
      <div id="offersBox"></div>
      <div class="actions"><button type="button" class="c-btn" data-close="viewMod" id="viewClose">إغلاق</button></div>
    </div>
  </div>

  <div class="backdrop" id="feedbackMod">
    <div class="modal">
      <h3 id="fbModTitle">إبلاغ عن مشكلة أو ملاحظة</h3>
      <p id="fbHint" style="font-size:12px;color:#6b7280;margin-top:0">شاركنا أي خلل في الصفحة أو اقتراح لتحسين التجربة.</p>
      <form id="feedbackForm">
        <div class="field">
          <label id="lblFbType">نوع الملاحظة</label>
          <select id="fbType" required>
            <option value="bug" id="fbTypeBug">مشكلة في الصفحة</option>
            <option value="suggestion" id="fbTypeSug">اقتراح تحسين</option>
            <option value="question" id="fbTypeQ">استفسار</option>
          </select>
        </div>
        <div class="field">
          <label id="lblFbMsg">تفاصيل المشكلة أو الملاحظة</label>
          <textarea id="fbMsg" required placeholder=""></textarea>
        </div>
        <div class="actions">
          <button type="button" class="c-btn" data-close="feedbackMod" id="fbCancel">إلغاء</button>
          <button type="submit" class="s-btn" id="fbSubmit">إرسال الملاحظة</button>
        </div>
      </form>
    </div>
  </div>

  <div class="backdrop" id="inboxMod">
    <div class="modal">
      <h3 id="inboxTitle">الملاحظات والبلاغات الواردة</h3>
      <div id="inboxBox"></div>
      <div class="actions"><button type="button" class="c-btn" data-close="inboxMod" id="inboxClose">إغلاق</button></div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const SB_URL = "https://fvpqkwgldpvusyzvdmey.supabase.co";
    const SB_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImZ2cHFrd2dsZHB2dXN5enZkbWV5Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTcyNzg4NTYsImV4cCI6MjExMjg1NDg1Nn0.1r7Qw38-RzG_N-cVo9CiPd7S6Lv4GU_BUSdlg3tf2pg";
    const db = window.supabase.createClient(SB_URL, SB_KEY);
    const DELIVERY_KEY = "pi_tasker_deliveries_v1";
    const APPROVAL_KEY = "pi_tasker_reward_approvals_v1";
    const REVISION_KEY = "pi_tasker_revisions_v1";
    const TASK_META_LOCAL_KEY = "pi_tasker_task_meta_v1";
    const OFFER_CONTACT_LOCAL_KEY = "pi_tasker_offer_contacts_v1";
    const FEEDBACK_LOCAL_KEY = "pi_tasker_feedback_local_v1";
    const MY_APPLICATIONS_KEY = "pi_tasker_my_applications_v1";
    const USER_UID_KEY = "pi_tasker_current_uid";
    const USERNAME_KEY = "pi_tasker_username";
    const LANG_KEY = "pi_tasker_lang";
    const ADMIN_PI_UID = "hosam_default_uid";
    const DEFAULT_USERNAME = "@hosam_pi";

    const I18N = {
      ar: {
        dir: "rtl",
        subtitle: "سوق المهام المصغرة",
        profileTitleAttr: "تغيير اسم المستخدم",
        online: "متصل 🟢",
        addTask: "➕ أضف مهمة جديدة",
        txWarningTitle: "⚠️ تحذير قبل التعامل المادي أو التحويلات:",
        txWarningBody: "أي تحويل أو مقابل مادي أو عملة يتم مباشرةً بين الطرفين خارج المنصة؛ راجع التسليم وتأكد من مطابقته للاتفاق قبل إرسال أي تحويل أو اعتماد المكافأة، ولا تشارك كلمات المرور أو بياناتك السرية.",
        betaFreeTitle: "✨ فترة التشغيل التجريبي:",
        betaFreeBody: "النشر وتقديم العروض واستخدام المنصة متاح مجاناً بالكامل حالياً للتركيز على بناء الثقة وإتمام المهام بنجاح.",
        searchPh: "ابحث بعنوان المهمة أو التصنيف...",
        all: "الكل",
        open: "متاحة",
        inProgress: "قيد التنفيذ",
        completed: "مكتملة",
        tasksHeading: "المهام المطلوبة حالياً",
        refresh: "🔄 تحديث",
        feedbackBtn: "⚠️ إبلاغ عن مشكلة أو ملاحظة",
        inboxBtn: "📥 الملاحظات",
        inboxTitle: "الملاحظات والبلاغات الواردة",
        noFeedbackYet: "لا توجد ملاحظات مسجلة حالياً.",
        footerNote: "Pi-Tasker • نسخة تجريبية",
        loading: "جاري التحميل...",
        noTasks: "لا توجد مهام مطابقة للفلتر أو البحث الحالي.",
        generalCat: "عام",
        defaultDur: "24 ساعة",
        startBtn: "بدء ▶",
        cancelProgBtn: "إلغاء التنفيذ",
        reopenBtn: "إعادة فتح ↻",
        finishBtn: "إنهاء ✔",
        deleteBtn: "حذف 🗑",
        copyBtn: "نسخ 📋",
        copiedToast: "تم النسخ ✅",
        refFilesLabel: "📂 ملفات المهمة / الفكرة:",
        openRefLink: "فتح الملفات المرجعية 🔗",
        acceptedLabel: "✅ العرض المقبول:",
        contactBoxTitle: "📞 بيانات التواصل المباشر (خاصة بالطرفين المتواصلين):",
        contactsOnlyPartiesNote: "🔒 بيانات التواصل متاحة فقط لصاحب المهمة والمنفذ المقبول بعد قبول العرض.",
        ownerContactLabel: "صاحب المهمة:",
        workerContactLabel: "المنفذ:",
        noContactYet: "لم تُضف بعد",
        defaultWorker: "منفذ",
        deliveryBoxTitle: "📦 التسليم المرفوع:",
        sentAtLabel: "🕒 وقت الإرسال:",
        openDeliveryLink: "فتح رابط التسليم 🔗",
        revModTitle: "طلب تعديل أو إضافة",
        lblRevType: "نوع الطلب",
        revOptMod: "طلب تعديل على التسليم",
        revOptAdd: "طلب إضافة جديدة",
        lblRevNote: "تفاصيل التعديل أو الإضافة المطلوبة",
        revNotePh: "وضّح التعديلات أو الإضافات المطلوبة قبل اعتماد المكافأة...",
        revSubmit: "إرسال الطلب",
        revRequestBtn: "طلب تعديل أو إضافة ✏️",
        revPrefixMod: "✏️ طلب تعديل:",
        revPrefixAdd: "➕ طلب إضافة:",
        emptyRevToast: "من فضلك اكتب تفاصيل التعديل أو الإضافة أولاً",
        revSentToast: "تم إرسال طلب التعديل/الإضافة وإبقاء المهمة قيد التنفيذ ✏️",
        pendingApprovalText: "⏳ تسليم بانتظار تأكيد الاستلام واعتماد المكافأة",
        confirmApproveBtn: "تأكيد الاستلام واعتماد المكافأة ✅",
        approvedBadgeText: "✅ تم تأكيد الاستلام واعتماد المكافأة",
        confirmApproveMsg: "تنبيه: تأكد من استلام العمل ومطابقته للاتفاق وإتمام أي تحويل متفق عليه بين الطرفين. هل تريد تأكيد الاستلام واعتماد المكافأة؟",
        rewardApprovedToast: "تم تأكيد الاستلام واعتماد المكافأة بنجاح ✅",
        byLabel: "بواسطة:",
        deliverBtn: "تسليم 📤",
        offersBtn: "العروض",
        makeOfferBtn: "تقديم عرض",
        profTitle: "تغيير اسم المستخدم",
        profHint: "سيتم استخدام هذا الاسم تلقائياً عند نشر المهام وتقديم العروض.",
        profLabel: "اسم المستخدم أو الاسم المعروض",
        cancel: "إلغاء",
        saveName: "حفظ الاسم",
        taskModTitle: "إضافة مهمة جديدة",
        lblTitle: "العنوان",
        lblCat: "التصنيف",
        choose: "اختر",
        cats: {
          "تصميم": "تصميم",
          "ترجمة": "ترجمة",
          "كتابة ومحتوى": "كتابة ومحتوى",
          "برمجة": "برمجة",
          "تسويق": "تسويق",
          "خدمات أخرى": "خدمات أخرى"
        },
        lblReward: "المكافأة (Pi)",
        lblDur: "المدة",
        durs: {
          "24 ساعة": "24 ساعة",
          "يومان": "يومان",
          "3 أيام": "3 أيام",
          "أسبوع": "أسبوع"
        },
        lblRefUrl: "رابط ملفات العمل أو الفكرة (اختياري)",
        refUrlHint: "ارفع الصور أو ملفات الفكرة على Drive أو Canva أو Figma وضع الرابط هنا.",
        lblOwnerContact: "وسيلة التواصل (واتساب / تليجرام / موبايل)",
        ownerContactHint: "تُحفظ بشكل خاص ولا تظهر للعامة؛ تظهر فقط للطرفين المتواصلين بعد قبول العرض.",
        lblDesc: "الوصف",
        publish: "نشر",
        delModTitle: "تسليم المهمة",
        taskPrefix: "المهمة: ",
        lblDelUrl: "رابط التسليم (ملف / تصميم / صفحة)",
        lblDelNote: "ملاحظات أو تفاصيل التسليم",
        delNotePh: "اكتب ملخص التسليم أو طريقة المراجعة...",
        sendDelivery: "إرسال التسليم",
        offModTitle: "تقديم عرض",
        lblWorkerName: "اسمك",
        lblWorkerContact: "وسيلة التواصل (واتساب / تليجرام / موبايل)",
        workerContactHint: "تظهر فقط بعد قبول عرضك للطرفين المتواصلين، وليست متاحة للعامة.",
        lblWorkerMsg: "رسالتك",
        send: "إرسال",
        viewModTitle: "العروض المقدمة",
        close: "إغلاق",
        noOffers: "لا توجد عروض بعد.",
        acceptedTag: "— ✅ مقبول",
        acceptOfferBtn: "قبول العرض",
        contactHiddenNote: "🔒 بيانات التواصل تظهر فقط للطرفين المتواصلين بعد قبول العرض.",
        fbModTitle: "إبلاغ عن مشكلة أو ملاحظة",
        fbHint: "شاركنا أي خلل في الصفحة أو اقتراح لتحسين التجربة.",
        lblFbType: "نوع الملاحظة",
        fbTypeBug: "مشكلة في الصفحة",
        fbTypeSug: "اقتراح تحسين",
        fbTypeQ: "استفسار",
        lblFbMsg: "تفاصيل المشكلة أو الملاحظة",
        fbMsgPh: "اشرح إيه اللي حصل في الصفحة أو ملاحظتك باختصار...",
        fbSubmit: "إرسال الملاحظة",
        emptyFbToast: "من فضلك اكتب تفاصيل الملاحظة أولاً",
        fbSentDbToast: "تم إرسال ملاحظتك بنجاح، شكراً لك ✅",
        fbSavedLocalToast: "تم حفظ الملاحظة محلياً وسيتم إرسالها لاحقاً 📦",
        enterUsernameToast: "من فضلك أدخل اسم المستخدم",
        savedLocalPrefix: "تم حفظ الاسم محلياً (تنبيه قاعدة البيانات: ",
        nameUpdatedToast: "تم تحديث اسم المستخدم بنجاح ✅",
        taskCompletedToast: "تم إنهاء المهمة ✔",
        statusUpdatedToast: "تم تحديث الحالة",
        deleteDeniedToast: "الحذف متاح لصاحب البرنامج أو صاحب الطلب فقط",
        confirmDelete: "هل أنت متأكد من حذف هذه المهمة نهائياً؟",
        deleteFailedPrefix: "تعذر الحذف: ",
        taskDeletedToast: "تم حذف المهمة 🗑",
        invalidUrlToast: "من فضلك أدخل رابطاً صحيحاً يبدأ بـ http أو https",
        delSavedLocalPrefix: "تم حفظ التسليم محلياً (تنبيه قاعدة البيانات: ",
        delSavedDbToast: "تم حفظ التسليم في قاعدة البيانات 📦",
        taskPublishedToast: "تم نشر المهمة 🎉",
        profErrPrefix: "خطأ في الملف الشخصي: ",
        errPrefix: "خطأ: ",
        offerSentToast: "تم إرسال العرض 🚀",
        offerAcceptedToast: "تم قبول العرض ✅ وظهرت بيانات التواصل للطرفين",
        langChangedToast: "تم تغيير اللغة إلى العربية"
      },
      en: {
        dir: "ltr",
        subtitle: "Micro-Task Marketplace",
        profileTitleAttr: "Change username",
        online: "Online 🟢",
        addTask: "➕ Add New Task",
        txWarningTitle: "⚠️ Warning Before Payments or Transfers:",
        txWarningBody: "All payments or transfers happen directly between users outside the app; verify the delivered work matches your agreement before sending funds or approving rewards, and never share passwords.",
        betaFreeTitle: "✨ Beta Launch:",
        betaFreeBody: "Posting tasks, submitting offers, and using the app are completely free right now as we focus on building trust and completing tasks smoothly.",
        searchPh: "Search by task title or category...",
        all: "All",
        open: "Open",
        inProgress: "In Progress",
        completed: "Completed",
        tasksHeading: "Available Tasks",
        refresh: "🔄 Refresh",
        feedbackBtn: "⚠️ Report Issue or Feedback",
        inboxBtn: "📥 Feedback",
        inboxTitle: "Submitted Feedback & Reports",
        noFeedbackYet: "No feedback entries yet.",
        footerNote: "Pi-Tasker • Beta",
        loading: "Loading...",
        noTasks: "No tasks match your current filter or search.",
        generalCat: "General",
        defaultDur: "24 hours",
        startBtn: "Start ▶",
        cancelProgBtn: "Cancel Progress",
        reopenBtn: "Reopen ↻",
        finishBtn: "Finish ✔",
        deleteBtn: "Delete 🗑",
        copyBtn: "Copy 📋",
        copiedToast: "Copied ✅",
        refFilesLabel: "📂 Task Files / Brief:",
        openRefLink: "Open Reference Files 🔗",
        acceptedLabel: "✅ Accepted Offer:",
        contactBoxTitle: "📞 Direct Contact (Visible only to the two connected parties):",
        contactsOnlyPartiesNote: "🔒 Contact details are shown only to the task owner and accepted worker after offer acceptance.",
        ownerContactLabel: "Task Owner:",
        workerContactLabel: "Worker:",
        noContactYet: "Not provided",
        defaultWorker: "Worker",
        deliveryBoxTitle: "📦 Submitted Delivery:",
        sentAtLabel: "🕒 Sent at:",
        openDeliveryLink: "Open Delivery Link 🔗",
        revModTitle: "Request Revision or Addition",
        lblRevType: "Request Type",
        revOptMod: "Request Delivery Revision",
        revOptAdd: "Request New Addition",
        lblRevNote: "Revision or Addition Details",
        revNotePh: "Describe the requested changes or additions before approving reward...",
        revSubmit: "Send Request",
        revRequestBtn: "Revision / Addition ✏️",
        revPrefixMod: "✏️ Revision requested:",
        revPrefixAdd: "➕ Addition requested:",
        emptyRevToast: "Please enter the revision or addition details first",
        revSentToast: "Revision/addition request sent; task kept in progress ✏️",
        pendingApprovalText: "⏳ Delivery awaiting receipt confirmation & reward approval",
        confirmApproveBtn: "Confirm Receipt & Approve Reward ✅",
        approvedBadgeText: "✅ Receipt Confirmed & Reward Approved",
        confirmApproveMsg: "Warning: Verify you received the work as agreed and completed any agreed transfer between parties. Confirm receipt and approve reward?",
        rewardApprovedToast: "Receipt confirmed and reward approved ✅",
        byLabel: "By:",
        deliverBtn: "Deliver 📤",
        offersBtn: "Offers",
        makeOfferBtn: "Make Offer",
        profTitle: "Change Username",
        profHint: "This name will be used automatically when posting tasks and submitting offers.",
        profLabel: "Username or Display Name",
        cancel: "Cancel",
        saveName: "Save Name",
        taskModTitle: "Add New Task",
        lblTitle: "Title",
        lblCat: "Category",
        choose: "Select",
        cats: {
          "تصميم": "Design",
          "ترجمة": "Translation",
          "كتابة ومحتوى": "Writing & Content",
          "برمجة": "Programming",
          "تسويق": "Marketing",
          "خدمات أخرى": "Other Services"
        },
        lblReward: "Reward (Pi)",
        lblDur: "Duration",
        durs: {
          "24 ساعة": "24 hours",
          "يومان": "2 days",
          "3 أيام": "3 days",
          "أسبوع": "1 week"
        },
        lblRefUrl: "Reference / Brief Files Link (optional)",
        refUrlHint: "Upload images or briefs to Drive, Canva, or Figma and paste the link here.",
        lblOwnerContact: "Contact Info (WhatsApp / Telegram / Phone)",
        ownerContactHint: "Kept private from public view; revealed only to the two connected parties after acceptance.",
        lblDesc: "Description",
        publish: "Publish",
        delModTitle: "Deliver Task",
        taskPrefix: "Task: ",
        lblDelUrl: "Delivery Link (file / design / page)",
        lblDelNote: "Delivery notes or details",
        delNotePh: "Write a delivery summary or review notes...",
        sendDelivery: "Submit Delivery",
        offModTitle: "Submit an Offer",
        lblWorkerName: "Your Name",
        lblWorkerContact: "Contact Info (WhatsApp / Telegram / Phone)",
        workerContactHint: "Shown only after acceptance to the connected parties, never publicly.",
        lblWorkerMsg: "Your Message",
        send: "Send",
        viewModTitle: "Submitted Offers",
        close: "Close",
        noOffers: "No offers yet.",
        acceptedTag: "— ✅ Accepted",
        acceptOfferBtn: "Accept Offer",
        contactHiddenNote: "🔒 Contact info is revealed only to the connected parties after acceptance.",
        fbModTitle: "Report Issue or Feedback",
        fbHint: "Let us know about any page issue or idea to improve the app.",
        lblFbType: "Feedback Type",
        fbTypeBug: "Page Issue",
        fbTypeSug: "Improvement Idea",
        fbTypeQ: "Question",
        lblFbMsg: "Issue or Feedback Details",
        fbMsgPh: "Describe what happened on the page or share your note...",
        fbSubmit: "Send Feedback",
        emptyFbToast: "Please enter your feedback details first",
        fbSentDbToast: "Feedback sent successfully, thank you ✅",
        fbSavedLocalToast: "Feedback saved locally for later sync 📦",
        enterUsernameToast: "Please enter a username",
        savedLocalPrefix: "Saved locally (DB notice: ",
        nameUpdatedToast: "Username updated successfully ✅",
        taskCompletedToast: "Task completed ✔",
        statusUpdatedToast: "Status updated",
        deleteDeniedToast: "Only the app owner or task creator can delete this task",
        confirmDelete: "Are you sure you want to permanently delete this task?",
        deleteFailedPrefix: "Could not delete: ",
        taskDeletedToast: "Task deleted 🗑",
        invalidUrlToast: "Please enter a valid URL starting with http or https",
        delSavedLocalPrefix: "Delivery saved locally (DB notice: ",
        delSavedDbToast: "Delivery saved to database 📦",
        taskPublishedToast: "Task published 🎉",
        profErrPrefix: "Profile error: ",
        errPrefix: "Error: ",
        offerSentToast: "Offer sent 🚀",
        offerAcceptedToast: "Offer accepted ✅ Contact unlocked for both parties",
        langChangedToast: "Language switched to English"
      },
      fr: {
        dir: "ltr",
        subtitle: "Marché de Micro-Tâches",
        profileTitleAttr: "Changer le nom d'utilisateur",
        online: "En ligne 🟢",
        addTask: "➕ Ajouter une tâche",
        txWarningTitle: "⚠️ Avertissement avant paiement ou transfert :",
        txWarningBody: "Tout paiement ou transfert se fait directement entre utilisateurs hors de la plateforme ; vérifiez la livraison avant d'envoyer des fonds ou valider la récompense, et ne partagez jamais vos mots de passe.",
        betaFreeTitle: "✨ Phase bêta :",
        betaFreeBody: "La publication de tâches, l'envoi d'offres et l'utilisation de l'application sont actuellement entièrement gratuits afin de privilégier la confiance et la réussite des missions.",
        searchPh: "Rechercher par titre ou catégorie...",
        all: "Tout",
        open: "Ouverte",
        inProgress: "En cours",
        completed: "Terminée",
        tasksHeading: "Tâches disponibles",
        refresh: "🔄 Actualiser",
        feedbackBtn: "⚠️ Signaler un problème ou avis",
        inboxBtn: "📥 Retours",
        inboxTitle: "Retours et signalements reçus",
        noFeedbackYet: "Aucun retour enregistré pour le moment.",
        footerNote: "Pi-Tasker • Bêta",
        loading: "Chargement...",
        noTasks: "Aucune tâche ne correspond au filtre ou à la recherche.",
        generalCat: "Général",
        defaultDur: "24 heures",
        startBtn: "Démarrer ▶",
        cancelProgBtn: "Annuler en cours",
        reopenBtn: "Rouvrir ↻",
        finishBtn: "Terminer ✔",
        deleteBtn: "Supprimer 🗑",
        copyBtn: "Copier 📋",
        copiedToast: "Copié ✅",
        refFilesLabel: "📂 Fichiers / Brief :",
        openRefLink: "Ouvrir les fichiers de référence 🔗",
        acceptedLabel: "✅ Offre acceptée :",
        contactBoxTitle: "📞 Contact direct (visible uniquement aux deux parties liées) :",
        contactsOnlyPartiesNote: "🔒 Les coordonnées sont visibles uniquement pour le client et le prestataire accepté après acceptation.",
        ownerContactLabel: "Client :",
        workerContactLabel: "Prestataire :",
        noContactYet: "Non renseigné",
        defaultWorker: "Prestataire",
        deliveryBoxTitle: "📦 Livraison soumise :",
        sentAtLabel: "🕒 Envoyé à :",
        openDeliveryLink: "Ouvrir le lien de livraison 🔗",
        revModTitle: "Demander une modification ou ajout",
        lblRevType: "Type de demande",
        revOptMod: "Demander une modification",
        revOptAdd: "Demander un ajout",
        lblRevNote: "Détails de la modification ou de l'ajout",
        revNotePh: "Précisez les changements ou ajouts souhaités avant validation...",
        revSubmit: "Envoyer la demande",
        revRequestBtn: "Modif / Ajout ✏️",
        revPrefixMod: "✏️ Modification demandée :",
        revPrefixAdd: "➕ Ajout demandé :",
        emptyRevToast: "Veuillez saisir les détails de la modification ou de l'ajout",
        revSentToast: "Demande envoyée ; tâche maintenue en cours ✏️",
        pendingApprovalText: "⏳ Livraison en attente de confirmation de réception et validation de récompense",
        confirmApproveBtn: "Confirmer réception et valider récompense ✅",
        approvedBadgeText: "✅ Réception confirmée et récompense validée",
        confirmApproveMsg: "Avertissement : vérifiez que la livraison correspond à l'accord et que tout transfert convenu est réglé. Confirmer la réception et valider la récompense ?",
        rewardApprovedToast: "Réception confirmée et récompense validée ✅",
        byLabel: "Par :",
        deliverBtn: "Livrer 📤",
        offersBtn: "Offres",
        makeOfferBtn: "Faire une offre",
        profTitle: "Changer le nom d'utilisateur",
        profHint: "Ce nom sera utilisé automatiquement pour publier des tâches et envoyer des offres.",
        profLabel: "Nom d'utilisateur ou nom affiché",
        cancel: "Annuler",
        saveName: "Enregistrer",
        taskModTitle: "Ajouter une nouvelle tâche",
        lblTitle: "Titre",
        lblCat: "Catégorie",
        choose: "Choisir",
        cats: {
          "تصميم": "Design",
          "ترجمة": "Traduction",
          "كتابة ومحتوى": "Rédaction & Contenu",
          "برمجة": "Programmation",
          "تسويق": "Marketing",
          "خدمات أخرى": "Autres services"
        },
        lblReward: "Récompense (Pi)",
        lblDur: "Durée",
        durs: {
          "24 ساعة": "24 heures",
          "يومان": "2 jours",
          "3 أيام": "3 jours",
          "أسبوع": "1 semaine"
        },
        lblRefUrl: "Lien des fichiers / brief (optionnel)",
        refUrlHint: "Importez vos fichiers sur Drive, Canva ou Figma et collez le lien ici.",
        lblOwnerContact: "Contact (WhatsApp / Telegram / Téléphone)",
        ownerContactHint: "Masqué au public ; visible uniquement aux deux parties après acceptation.",
        lblDesc: "Description",
        publish: "Publier",
        delModTitle: "Livrer la tâche",
        taskPrefix: "Tâche : ",
        lblDelUrl: "Lien de livraison (fichier / design / page)",
        lblDelNote: "Notes ou détails de livraison",
        delNotePh: "Écrivez un résumé ou des instructions de révision...",
        sendDelivery: "Envoyer la livraison",
        offModTitle: "Faire une offre",
        lblWorkerName: "Votre nom",
        lblWorkerContact: "Contact (WhatsApp / Telegram / Téléphone)",
        workerContactHint: "Visible uniquement après acceptation pour les deux parties, jamais en public.",
        lblWorkerMsg: "Votre message",
        send: "Envoyer",
        viewModTitle: "Offres reçues",
        close: "Fermer",
        noOffers: "Aucune offre pour le moment.",
        acceptedTag: "— ✅ Acceptée",
        acceptOfferBtn: "Accepter l'offre",
        contactHiddenNote: "🔒 Les coordonnées sont visibles uniquement aux parties liées après acceptation.",
        fbModTitle: "Signaler un problème ou avis",
        fbHint: "Partagez un bug sur la page ou une idée d'amélioration.",
        lblFbType: "Type de retour",
        fbTypeBug: "Problème sur la page",
        fbTypeSug: "Suggestion",
        fbTypeQ: "Question",
        lblFbMsg: "Détails du problème ou de la remarque",
        fbMsgPh: "Décrivez ce qui s'est passé sur la page ou votre remarque...",
        fbSubmit: "Envoyer le retour",
        emptyFbToast: "Veuillez saisir les détails de votre remarque",
        fbSentDbToast: "Retour envoyé avec succès, merci ✅",
        fbSavedLocalToast: "Retour enregistré localement 📦",
        enterUsernameToast: "Veuillez saisir un nom d'utilisateur",
        savedLocalPrefix: "Enregistré localement (Note BD : ",
        nameUpdatedToast: "Nom d'utilisateur mis à jour ✅",
        taskCompletedToast: "Tâche terminée ✔",
        statusUpdatedToast: "Statut mis à jour",
        deleteDeniedToast: "Seul le propriétaire de l'application ou de la tâche peut supprimer",
        confirmDelete: "Voulez-vous vraiment supprimer définitivement cette tâche ?",
        deleteFailedPrefix: "Échec de la suppression : ",
        taskDeletedToast: "Tâche supprimée 🗑",
        invalidUrlToast: "Veuillez saisir une URL valide commençant par http ou https",
        delSavedLocalPrefix: "Livraison enregistrée localement (Note BD : ",
        delSavedDbToast: "Livraison enregistrée dans la base de données 📦",
        taskPublishedToast: "Tâche publiée 🎉",
        profErrPrefix: "Erreur de profil : ",
        errPrefix: "Erreur : ",
        offerSentToast: "Offre envoyée 🚀",
        offerAcceptedToast: "Offre acceptée ✅ Contact débloqué pour les deux parties",
        langChangedToast: "Langue changée en français"
      },
      es: {
        dir: "ltr",
        subtitle: "Mercado de Micro-Tareas",
        profileTitleAttr: "Cambiar nombre de usuario",
        online: "En línea 🟢",
        addTask: "➕ Agregar tarea",
        txWarningTitle: "⚠️ Aviso antes de pagos o transferencias:",
        txWarningBody: "Todo pago o transferencia se realiza directamente entre usuarios fuera de la app; revisa la entrega antes de enviar fondos o aprobar recompensas, y nunca compartas contraseñas.",
        betaFreeTitle: "✨ Etapa beta:",
        betaFreeBody: "Publicar tareas, enviar ofertas y usar la app es totalmente gratuito por ahora para enfocarnos en generar confianza y completar tareas con éxito.",
        searchPh: "Buscar por título o categoría...",
        all: "Todo",
        open: "Abierta",
        inProgress: "En progreso",
        completed: "Completada",
        tasksHeading: "Tareas disponibles",
        refresh: "🔄 Actualizar",
        feedbackBtn: "⚠️ Reportar problema o nota",
        inboxBtn: "📥 Notas",
        inboxTitle: "Notas y reportes recibidos",
        noFeedbackYet: "Aún no hay notas registradas.",
        footerNote: "Pi-Tasker • Beta",
        loading: "Cargando...",
        noTasks: "Ninguna tarea coincide con el filtro o búsqueda.",
        generalCat: "General",
        defaultDur: "24 horas",
        startBtn: "Iniciar ▶",
        cancelProgBtn: "Cancelar progreso",
        reopenBtn: "Reabrir ↻",
        finishBtn: "Finalizar ✔",
        deleteBtn: "Eliminar 🗑",
        copyBtn: "Copiar 📋",
        copiedToast: "Copiado ✅",
        refFilesLabel: "📂 Archivos / Idea:",
        openRefLink: "Abrir archivos de referencia 🔗",
        acceptedLabel: "✅ Oferta aceptada:",
        contactBoxTitle: "📞 Contacto directo (visible solo para las dos partes conectadas):",
        contactsOnlyPartiesNote: "🔒 Los datos de contacto solo se muestran al cliente y al ejecutor aceptado tras aceptar la oferta.",
        ownerContactLabel: "Cliente:",
        workerContactLabel: "Ejecutor:",
        noContactYet: "No especificado",
        defaultWorker: "Ejecutor",
        deliveryBoxTitle: "📦 Entrega enviada:",
        sentAtLabel: "🕒 Enviado:",
        openDeliveryLink: "Abrir enlace de entrega 🔗",
        revModTitle: "Solicitar revisión o adición",
        lblRevType: "Tipo de solicitud",
        revOptMod: "Solicitar revisión de entrega",
        revOptAdd: "Solicitar nueva adición",
        lblRevNote: "Detalles de la revisión o adición",
        revNotePh: "Describe los cambios o añadidos requeridos antes de aprobar...",
        revSubmit: "Enviar solicitud",
        revRequestBtn: "Revisión / Adición ✏️",
        revPrefixMod: "✏️ Revisión solicitada:",
        revPrefixAdd: "➕ Adición solicitada:",
        emptyRevToast: "Por favor escribe los detalles de la revisión o adición",
        revSentToast: "Solicitud enviada; tarea en progreso ✏️",
        pendingApprovalText: "⏳ Entrega pendiente de confirmar recepción y aprobar recompensa",
        confirmApproveBtn: "Confirmar recepción y aprobar recompensa ✅",
        approvedBadgeText: "✅ Recepción confirmada y recompensa aprobada",
        confirmApproveMsg: "Aviso: confirma que recibiste el trabajo según lo acordado y completaste cualquier transferencia pactada. ¿Confirmar recepción y aprobar recompensa?",
        rewardApprovedToast: "Recepción confirmada y recompensa aprobada ✅",
        byLabel: "Por:",
        deliverBtn: "Entregar 📤",
        offersBtn: "Ofertas",
        makeOfferBtn: "Hacer oferta",
        profTitle: "Cambiar nombre de usuario",
        profHint: "Este nombre se usará automáticamente al publicar tareas y enviar ofertas.",
        profLabel: "Nombre de usuario o visible",
        cancel: "Cancelar",
        saveName: "Guardar nombre",
        taskModTitle: "Agregar nueva tarea",
        lblTitle: "Título",
        lblCat: "Categoría",
        choose: "Elegir",
        cats: {
          "تصميم": "Diseño",
          "ترجمة": "Traducción",
          "كتابة ومحتوى": "Redacción y contenido",
          "برمجة": "Programación",
          "تسويق": "Marketing",
          "خدمات أخرى": "Otros servicios"
        },
        lblReward: "Recompensa (Pi)",
        lblDur: "Duración",
        durs: {
          "24 ساعة": "24 horas",
          "يومان": "2 días",
          "3 أيام": "3 días",
          "أسبوع": "1 semana"
        },
        lblRefUrl: "Enlace de archivos / idea (opcional)",
        refUrlHint: "Sube tus archivos a Drive, Canva o Figma y pega el enlace aquí.",
        lblOwnerContact: "Contacto (WhatsApp / Telegram / Teléfono)",
        ownerContactHint: "Oculto al público; solo visible para las dos partes tras aceptar una oferta.",
        lblDesc: "Descripción",
        publish: "Publicar",
        delModTitle: "Entregar tarea",
        taskPrefix: "Tarea: ",
        lblDelUrl: "Enlace de entrega (archivo / diseño / página)",
        lblDelNote: "Notas o detalles de entrega",
        delNotePh: "Escribe un resumen de entrega o notas de revisión...",
        sendDelivery: "Enviar entrega",
        offModTitle: "Hacer una oferta",
        lblWorkerName: "Tu nombre",
        lblWorkerContact: "Contacto (WhatsApp / Telegram / Teléfono)",
        workerContactHint: "Visible solo tras aceptar para las dos partes conectadas, nunca al público.",
        lblWorkerMsg: "Tu mensaje",
        send: "Enviar",
        viewModTitle: "Ofertas recibidas",
        close: "Cerrar",
        noOffers: "Aún no hay ofertas.",
        acceptedTag: "— ✅ Aceptada",
        acceptOfferBtn: "Aceptar oferta",
        contactHiddenNote: "🔒 El contacto solo se muestra a las partes conectadas tras aceptar.",
        fbModTitle: "Reportar problema o nota",
        fbHint: "Cuéntanos sobre algún fallo en la página o idea para mejorar.",
        lblFbType: "Tipo de nota",
        fbTypeBug: "Problema en la página",
        fbTypeSug: "Sugerencia",
        fbTypeQ: "Consulta",
        lblFbMsg: "Detalles del problema o comentario",
        fbMsgPh: "Describe lo que ocurrió en la página o tu comentario...",
        fbSubmit: "Enviar nota",
        emptyFbToast: "Por favor escribe los detalles de tu nota",
        fbSentDbToast: "Nota enviada con éxito, gracias ✅",
        fbSavedLocalToast: "Nota guardada localmente 📦",
        enterUsernameToast: "Por favor ingresa un nombre de usuario",
        savedLocalPrefix: "Guardado localmente (Aviso BD: ",
        nameUpdatedToast: "Nombre de usuario actualizado ✅",
        taskCompletedToast: "Tarea completada ✔",
        statusUpdatedToast: "Estado actualizado",
        deleteDeniedToast: "Solo el dueño de la app o de la tarea puede eliminar",
        confirmDelete: "¿Seguro que deseas eliminar esta tarea permanentemente?",
        deleteFailedPrefix: "No se pudo eliminar: ",
        taskDeletedToast: "Tarea eliminada 🗑",
        invalidUrlToast: "Ingresa una URL válida que comience con http or https",
        delSavedLocalPrefix: "Entrega guardada localmente (Aviso BD: ",
        delSavedDbToast: "Entrega guardada en la base de datos 📦",
        taskPublishedToast: "Tarea publicada 🎉",
        profErrPrefix: "Error de perfil: ",
        errPrefix: "Error: ",
        offerSentToast: "Oferta enviada 🚀",
        offerAcceptedToast: "Oferta aceptada ✅ Contacto desbloqueado para ambas partes",
        langChangedToast: "Idioma cambiado a español"
      }
    };

    function getLang() {
      const saved = localStorage.getItem(LANG_KEY);
      return I18N[saved] ? saved : "ar";
    }

    let currentLang = getLang();
    const tStr = key => I18N[currentLang]?.[key] ?? I18N.ar[key] ?? "";

    function translateCategory(cat) {
      return I18N[currentLang]?.cats?.[cat] || cat || tStr("generalCat");
    }

    function translateDuration(dur) {
      return I18N[currentLang]?.durs?.[dur] || dur || tStr("defaultDur");
    }

    function formatSentTime(isoOrDate) {
      if (!isoOrDate) return "";
      const d = new Date(isoOrDate);
      if (Number.isNaN(d.getTime())) return String(isoOrDate);
      const localeMap = { ar: "ar-EG", en: "en-US", fr: "fr-FR", es: "es-ES" };
      const loc = localeMap[currentLang] || "ar-EG";
      try {
        return d.toLocaleString(loc, {
          month: "short",
          day: "numeric",
          hour: "2-digit",
          minute: "2-digit"
        });
      } catch {
        return d.toISOString().slice(0, 16).replace("T", " ");
      }
    }

    function applyLanguage(lang, notify = false) {
      currentLang = I18N[lang] ? lang : "ar";
      localStorage.setItem(LANG_KEY, currentLang);
      const pack = I18N[currentLang];
      document.documentElement.lang = currentLang;
      document.documentElement.dir = pack.dir;
      document.getElementById("langSelect").value = currentLang;

      document.getElementById("appSubtitle").textContent = tStr("subtitle");
      document.getElementById("openProfile").title = tStr("profileTitleAttr");
      document.getElementById("onlineBadge").textContent = tStr("online");
      document.getElementById("openAdd").textContent = tStr("addTask");
      document.getElementById("txWarningTitle").textContent = tStr("txWarningTitle");
      document.getElementById("txWarningBody").textContent = tStr("txWarningBody");
      document.getElementById("betaFreeTitle").textContent = tStr("betaFreeTitle");
      document.getElementById("betaFreeBody").textContent = tStr("betaFreeBody");
      const warnText = `${tStr("txWarningTitle")} ${tStr("txWarningBody")}`;
      document.getElementById("offerModWarn").textContent = warnText;
      document.getElementById("viewModWarn").textContent = warnText;
      document.getElementById("searchInput").placeholder = tStr("searchPh");

      document.getElementById("fltAll").textContent = tStr("all");
      document.getElementById("fltOpen").textContent = tStr("open");
      document.getElementById("fltProg").textContent = tStr("inProgress");
      document.getElementById("fltDone").textContent = tStr("completed");

      document.getElementById("tasksHeading").textContent = tStr("tasksHeading");
      document.getElementById("refBtn").textContent = tStr("refresh");
      document.getElementById("openFeedback").textContent = tStr("feedbackBtn");
      document.getElementById("openInbox").textContent = tStr("inboxBtn");
      document.getElementById("inboxTitle").textContent = tStr("inboxTitle");
      document.getElementById("inboxClose").textContent = tStr("close");
      document.getElementById("footerNote").textContent = tStr("footerNote");

      document.getElementById("profTitle").textContent = tStr("profTitle");
      document.getElementById("profHint").textContent = tStr("profHint");
      document.getElementById("profLabel").textContent = tStr("profLabel");
      document.getElementById("profCancel").textContent = tStr("cancel");
      document.getElementById("profSave").textContent = tStr("saveName");

      document.getElementById("taskModTitle").textContent = tStr("taskModTitle");
      document.getElementById("lblTitle").textContent = tStr("lblTitle");
      document.getElementById("lblCat").textContent = tStr("lblCat");
      document.getElementById("optChoose").textContent = tStr("choose");
      document.getElementById("catDesign").textContent = translateCategory("تصميم");
      document.getElementById("catTranslate").textContent = translateCategory("ترجمة");
      document.getElementById("catWriting").textContent = translateCategory("كتابة ومحتوى");
      document.getElementById("catDev").textContent = translateCategory("برمجة");
      document.getElementById("catMkt").textContent = translateCategory("تسويق");
      document.getElementById("catOther").textContent = translateCategory("خدمات أخرى");
      document.getElementById("lblReward").textContent = tStr("lblReward");
      document.getElementById("lblDur").textContent = tStr("lblDur");
      document.getElementById("dur24h").textContent = translateDuration("24 ساعة");
      document.getElementById("dur2d").textContent = translateDuration("يومان");
      document.getElementById("dur3d").textContent = translateDuration("3 أيام");
      document.getElementById("dur1w").textContent = translateDuration("أسبوع");
      document.getElementById("lblRefUrl").textContent = tStr("lblRefUrl");
      document.getElementById("refUrlHint").textContent = tStr("refUrlHint");
      document.getElementById("lblOwnerContact").textContent = tStr("lblOwnerContact");
      document.getElementById("ownerContactHint").textContent = tStr("ownerContactHint");
      document.getElementById("lblDesc").textContent = tStr("lblDesc");
      document.getElementById("taskCancel").textContent = tStr("cancel");
      document.getElementById("taskSubmit").textContent = tStr("publish");

      document.getElementById("delModTitle").textContent = tStr("delModTitle");
      document.getElementById("lblDelUrl").textContent = tStr("lblDelUrl");
      document.getElementById("lblDelNote").textContent = tStr("lblDelNote");
      document.getElementById("dNote").placeholder = tStr("delNotePh");
      document.getElementById("delCancel").textContent = tStr("cancel");
      document.getElementById("delSubmit").textContent = tStr("sendDelivery");

      document.getElementById("revModTitle").textContent = tStr("revModTitle");
      document.getElementById("lblRevType").textContent = tStr("lblRevType");
      document.getElementById("revOptMod").textContent = tStr("revOptMod");
      document.getElementById("revOptAdd").textContent = tStr("revOptAdd");
      document.getElementById("lblRevNote").textContent = tStr("lblRevNote");
      document.getElementById("revNote").placeholder = tStr("revNotePh");
      document.getElementById("revCancel").textContent = tStr("cancel");
      document.getElementById("revSubmit").textContent = tStr("revSubmit");

      document.getElementById("offModTitle").textContent = tStr("offModTitle");
      document.getElementById("lblWorkerName").textContent = tStr("lblWorkerName");
      document.getElementById("lblWorkerContact").textContent = tStr("lblWorkerContact");
      document.getElementById("workerContactHint").textContent = tStr("workerContactHint");
      document.getElementById("lblWorkerMsg").textContent = tStr("lblWorkerMsg");
      document.getElementById("offCancel").textContent = tStr("cancel");
      document.getElementById("offSubmit").textContent = tStr("send");

      document.getElementById("viewModTitle").textContent = tStr("viewModTitle");
      document.getElementById("viewClose").textContent = tStr("close");

      document.getElementById("fbModTitle").textContent = tStr("fbModTitle");
      document.getElementById("fbHint").textContent = tStr("fbHint");
      document.getElementById("lblFbType").textContent = tStr("lblFbType");
      document.getElementById("fbTypeBug").textContent = tStr("fbTypeBug");
      document.getElementById("fbTypeSug").textContent = tStr("fbTypeSug");
      document.getElementById("fbTypeQ").textContent = tStr("fbTypeQ");
      document.getElementById("lblFbMsg").textContent = tStr("lblFbMsg");
      document.getElementById("fbMsg").placeholder = tStr("fbMsgPh");
      document.getElementById("fbCancel").textContent = tStr("cancel");
      document.getElementById("fbSubmit").textContent = tStr("fbSubmit");

      render();
      if (notify) toast(tStr("langChangedToast"));
    }

    function getCurrentUid() {
      let uid = localStorage.getItem(USER_UID_KEY);
      if (!uid) {
        uid = ADMIN_PI_UID;
        localStorage.setItem(USER_UID_KEY, uid);
      }
      return uid;
    }

    function getCurrentUsername() {
      const saved = (localStorage.getItem(USERNAME_KEY) || "").trim();
      return saved || DEFAULT_USERNAME;
    }

    function updateUsernameUI() {
      document.getElementById("headerUsername").textContent = getCurrentUsername();
    }

    const CURRENT_PI_UID = getCurrentUid();

    function isAppOwner() {
      return CURRENT_PI_UID === ADMIN_PI_UID;
    }

    function canDeleteTask(t) {
      return isAppOwner() || (t.owner_pi_uid && String(t.owner_pi_uid) === String(CURRENT_PI_UID));
    }

    function getMyApplications() {
      try {
        const raw = JSON.parse(localStorage.getItem(MY_APPLICATIONS_KEY) || "[]");
        return Array.isArray(raw) ? raw : [];
      } catch {
        return [];
      }
    }

    function recordMyApplication(taskId, applicantUid, workerName) {
      const list = getMyApplications();
      list.push({
        task_id: String(taskId),
        applicant_pi_uid: String(applicantUid),
        worker_name: String(workerName || "").trim().toLowerCase()
      });
      localStorage.setItem(MY_APPLICATIONS_KEY, JSON.stringify(list.slice(-100)));
    }

    function isConnectedParty(t, acceptedOffer) {
      if (!acceptedOffer) return false;
      const isTaskOwner = Boolean(t.owner_pi_uid && String(t.owner_pi_uid) === String(CURRENT_PI_UID));
      if (isTaskOwner) return true;

      const myApps = getMyApplications();
      const myName = getCurrentUsername().trim().toLowerCase();
      const offerName = String(acceptedOffer.worker_name || "").trim().toLowerCase();

      const matchedByUidOrTask = myApps.some(app =>
        String(app.task_id) === String(t.id) &&
        (
          (acceptedOffer.applicant_pi_uid && String(app.applicant_pi_uid) === String(acceptedOffer.applicant_pi_uid)) ||
          (offerName && app.worker_name === offerName)
        )
      );
      if (matchedByUidOrTask) return true;

      if (offerName && myName && offerName === myName) return true;
      return false;
    }

    let tasks = [];
    let activeTaskId = null;
    let currentFilter = "all";
    let searchQuery = "";

    const esc = s => String(s ?? "").replace(/[&<>"']/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#039;" })[c]);
    const toast = m => { const el = document.getElementById("toast"); el.textContent = m; el.classList.add("show"); setTimeout(() => el.classList.remove("show"), 2600); };
    const openM = id => document.getElementById(id).classList.add("show");
    const closeM = id => document.getElementById(id).classList.remove("show");

    window.copyText = async val => {
      if (!val) return;
      try {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          await navigator.clipboard.writeText(val);
        } else {
          const ta = document.createElement("textarea");
          ta.value = val;
          document.body.appendChild(ta);
          ta.select();
          document.execCommand("copy");
          document.body.removeChild(ta);
        }
        toast(tStr("copiedToast"));
      } catch {
        toast(tStr("copiedToast"));
      }
    };

    function getLocalMap(key) {
      try { return JSON.parse(localStorage.getItem(key) || "{}"); } catch { return {}; }
    }

    function setLocalMap(key, id, val) {
      const map = getLocalMap(key);
      map[String(id)] = val;
      localStorage.setItem(key, JSON.stringify(map));
    }

    function setLocalDelivery(taskId, payload) {
      setLocalMap(DELIVERY_KEY, taskId, payload);
    }

    function getRevisionRequest(t) {
      const local = getLocalMap(REVISION_KEY)[String(t.id)];
      const type = t.revision_type || local?.type || "revision";
      const note = t.revision_note || local?.note || "";
      const requestedAt = t.revision_requested_at || local?.requested_at || "";
      return { type, note, requested_at: requestedAt };
    }

    function isRewardApproved(t) {
      const localApproved = Boolean(getLocalMap(APPROVAL_KEY)[String(t.id)]);
      return Boolean(t.reward_approved) || localApproved || (t.status === "completed" && Boolean(getTaskDelivery(t).url));
    }

    function saveLocalFeedback(entry) {
      try {
        const arr = JSON.parse(localStorage.getItem(FEEDBACK_LOCAL_KEY) || "[]");
        arr.unshift(entry);
        localStorage.setItem(FEEDBACK_LOCAL_KEY, JSON.stringify(arr.slice(0, 50)));
      } catch {}
    }

    function getTaskDelivery(t) {
      const local = getLocalMap(DELIVERY_KEY)[String(t.id)];
      const url = t.delivery_url || local?.url || "";
      const note = t.delivery_note || local?.note || "";
      const sentAt = t.delivered_at || t.delivery_sent_at || local?.sent_at || (url || note ? t.updated_at : "") || "";
      return { url, note, sent_at: sentAt };
    }

    function getTaskMeta(t) {
      const local = getLocalMap(TASK_META_LOCAL_KEY)[String(t.id)] || {};
      return {
        reference_url: t.reference_url || local.reference_url || "",
        owner_contact: t.owner_contact || local.owner_contact || ""
      };
    }

    function getOfferContact(o) {
      if (!o) return "";
      const local = getLocalMap(OFFER_CONTACT_LOCAL_KEY)[String(o.id)] || "";
      return o.worker_contact || local || "";
    }

    function safeUrl(u) {
      if (!u) return "";
      try {
        const parsed = new URL(u);
        return (parsed.protocol === "https:" || parsed.protocol === "http:") ? parsed.href : "";
      } catch {
        return "";
      }
    }

    function getAcceptedOffer(t) {
      const list = Array.isArray(t.offers) ? t.offers : [];
      if (t.accepted_offer_id !== null && t.accepted_offer_id !== undefined) {
        const byId = list.find(o => String(o.id) === String(t.accepted_offer_id));
        if (byId) return byId;
      }
      return list.find(o => o.status === "accepted") || null;
    }

    function stInfo(s) {
      if (s === "in_progress") return { txt: tStr("inProgress"), cls: "st-progress", next: "open", btn: tStr("cancelProgBtn") };
      if (s === "completed") return { txt: tStr("completed"), cls: "st-done", next: "open", btn: tStr("reopenBtn") };
      return { txt: tStr("open"), cls: "st-open", next: "in_progress", btn: tStr("startBtn") };
    }

    async function loadTasks() {
      const box = document.getElementById("list");
      box.innerHTML = `<div class="empty">${esc(tStr("loading"))}</div>`;

      const { data, error } = await db
        .from("tasks")
        .select("*, offers(id, applicant_pi_uid, worker_name, message, status, worker_contact)")
        .order("created_at", { ascending: false });

      if (error) {
        const fallback = await db
          .from("tasks")
          .select("*, offers(id, worker_name, message, status)")
          .order("created_at", { ascending: false });
        if (fallback.error) {
          box.innerHTML = `<div class="empty">${esc(fallback.error.message)}</div>`;
          return;
        }
        tasks = fallback.data || [];
      } else {
        tasks = data || [];
      }

      const { data: profs } = await db
        .from("profiles")
        .select("pi_uid, username");

      const profMap = {};
      (profs || []).forEach(p => {
        if (p.pi_uid) profMap[String(p.pi_uid)] = p.username;
      });

      tasks = tasks.map(t => {
        const isMine = t.owner_pi_uid && String(t.owner_pi_uid) === String(CURRENT_PI_UID);
        const resolvedName = isMine
          ? getCurrentUsername()
          : (profMap[String(t.owner_pi_uid)] || DEFAULT_USERNAME);
        return { ...t, publisher_name: resolvedName };
      });

      render();
    }

    function getFilteredTasks() {
      const q = searchQuery.trim().toLowerCase();
      return tasks.filter(t => {
        const st = t.status || "open";
        if (currentFilter !== "all" && st !== currentFilter) return false;
        if (!q) return true;
        const hay = `${t.title || ""} ${t.category || ""} ${translateCategory(t.category)} ${t.description || ""}`.toLowerCase();
        return hay.includes(q);
      });
    }

    function render() {
      const box = document.getElementById("list");
      const visible = getFilteredTasks();
      if (!visible.length) {
        box.innerHTML = `<div class="empty">${esc(tStr("noTasks"))}</div>`;
        return;
      }
      box.innerHTML = visible.map(t => {
        const info = stInfo(t.status);
        const offersList = Array.isArray(t.offers) ? t.offers : [];
        const cnt = offersList.length;
        const pub = t.publisher_name || DEFAULT_USERNAME;
        const isDone = t.status === "completed";
        const del = getTaskDelivery(t);
        const link = safeUrl(del.url);
        const sentTimeStr = formatSentTime(del.sent_at);
        const rev = getRevisionRequest(t);
        const revPrefix = rev.type === "addition" ? tStr("revPrefixAdd") : tStr("revPrefixMod");
        const revTimeStr = formatSentTime(rev.requested_at);
        const approved = isRewardApproved(t);
        const meta = getTaskMeta(t);
        const refLink = safeUrl(meta.reference_url);
        const acc = getAcceptedOffer(t);
        const canSeePrivateContacts = isConnectedParty(t, acc);
        const workerContact = canSeePrivateContacts ? getOfferContact(acc) : "";
        const ownerContact = canSeePrivateContacts ? meta.owner_contact : "";
        const allowDelete = canDeleteTask(t);
        const catTxt = translateCategory(t.category);
        const durTxt = translateDuration(t.duration);

        return `
          <div class="card">
            <div class="top"><h3 class="title">${esc(t.title)}</h3><span class="price">π ${Number(t.reward || 0).toFixed(2)}</span></div>
            <div class="meta">
              <span>${esc(catTxt)} • ${esc(durTxt)} <span class="st ${info.cls}">${esc(info.txt)}</span></span>
              <div class="ctrl-group">
                <button type="button" class="st-btn" onclick="setStatus('${esc(t.id)}','${info.next}')">${esc(info.btn)}</button>
                ${!isDone ? `<button type="button" class="done-btn" onclick="setStatus('${esc(t.id)}','completed')">${esc(tStr("finishBtn"))}</button>` : ""}
                ${allowDelete ? `<button type="button" class="del-btn" onclick="deleteTask('${esc(t.id)}')">${esc(tStr("deleteBtn"))}</button>` : ""}
              </div>
            </div>
            <p class="desc">${esc(t.description || "")}</p>
            ${refLink ? `
              <div class="ref-box">
                <div><b>${esc(tStr("refFilesLabel"))}</b> <a href="${esc(refLink)}" target="_blank" rel="noopener noreferrer">${esc(tStr("openRefLink"))}</a></div>
                <button type="button" class="copy-btn" onclick="copyText('${esc(refLink)}')">${esc(tStr("copyBtn"))}</button>
              </div>
            ` : ""}
            ${acc ? `
              <div class="accepted-box">
                <b>${esc(tStr("acceptedLabel"))}</b> <span class="publisher">${esc(acc.worker_name || tStr("defaultWorker"))}</span>
                ${acc.message ? `<div style="margin-top:4px;color:#3b0764">${esc(acc.message)}</div>` : ""}
                ${canSeePrivateContacts ? `
                  <div class="contact-card">
                    <div style="font-weight:bold;color:#4c1d95;margin-bottom:4px">${esc(tStr("contactBoxTitle"))}</div>
                    <div class="contact-row">
                      <span>${esc(tStr("ownerContactLabel"))}</span>
                      <div class="contact-right">
                        <span class="contact-val">${esc(ownerContact || tStr("noContactYet"))}</span>
                        ${ownerContact ? `<button type="button" class="copy-btn" onclick="copyText('${esc(ownerContact)}')">${esc(tStr("copyBtn"))}</button>` : ""}
                      </div>
                    </div>
                    <div class="contact-row">
                      <span>${esc(tStr("workerContactLabel"))}</span>
                      <div class="contact-right">
                        <span class="contact-val">${esc(workerContact || tStr("noContactYet"))}</span>
                        ${workerContact ? `<button type="button" class="copy-btn" onclick="copyText('${esc(workerContact)}')">${esc(tStr("copyBtn"))}</button>` : ""}
                      </div>
                    </div>
                  </div>
                ` : `
                  <div class="private-notice">${esc(tStr("contactsOnlyPartiesNote"))}</div>
                `}
              </div>
            ` : ""}
            ${(link || del.note || rev.note) ? `
              <div class="delivery-box">
                <div class="delivery-head">
                  <b>${esc(tStr("deliveryBoxTitle"))}</b>
                  ${sentTimeStr ? `<span class="sent-time">${esc(tStr("sentAtLabel"))} ${esc(sentTimeStr)}</span>` : ""}
                </div>
                ${del.note ? `<p style="margin:4px 0 0">${esc(del.note)}</p>` : ""}
                ${link ? `<a href="${esc(link)}" target="_blank" rel="noopener noreferrer">${esc(tStr("openDeliveryLink"))}</a>` : ""}
                ${rev.note ? `
                  <div class="rev-note-box">
                    <div class="delivery-head">
                      <b>${esc(revPrefix)}</b>
                      ${revTimeStr ? `<span class="sent-time">${esc(tStr("sentAtLabel"))} ${esc(revTimeStr)}</span>` : ""}
                    </div>
                    <p style="margin:4px 0 0">${esc(rev.note)}</p>
                  </div>
                ` : ""}
                ${approved ? `
                  <div class="approval-banner approval-confirmed">${esc(tStr("approvedBadgeText"))}</div>
                ` : `
                  <div class="approval-banner approval-pending">
                    <span>${esc(tStr("pendingApprovalText"))}</span>
                    <div class="approval-actions">
                      <button type="button" class="rev-btn" onclick="openRevision('${esc(t.id)}')">${esc(tStr("revRequestBtn"))}</button>
                      <button type="button" class="approve-btn" onclick="confirmAndApproveReward('${esc(t.id)}')">${esc(tStr("confirmApproveBtn"))}</button>
                    </div>
                  </div>
                `}
              </div>
            ` : ""}
            <div class="foot">
              <span class="publisher">${esc(tStr("byLabel"))} ${esc(pub)}</span>
              <div class="foot-btns">
                <button type="button" class="btn-d" onclick="openDelivery('${esc(t.id)}')">${esc(tStr("deliverBtn"))}</button>
                <button type="button" class="btn-o" onclick="viewOffers('${esc(t.id)}')">${esc(tStr("offersBtn"))} (${cnt})</button>
                <button type="button" class="btn-a" onclick="openOffer('${esc(t.id)}')">${esc(tStr("makeOfferBtn"))}</button>
              </div>
            </div>
          </div>`;
      }).join("");
    }

    window.openRevision = id => {
      const t = tasks.find(x => String(x.id) === String(id));
      if (!t) return;
      activeTaskId = t.id;
      const rev = getRevisionRequest(t);
      document.getElementById("revTaskName").textContent = tStr("taskPrefix") + t.title;
      document.getElementById("revType").value = rev.type || "revision";
      document.getElementById("revNote").value = rev.note || "";
      openM("revisionMod");
    };

    document.getElementById("revisionForm").onsubmit = async e => {
      e.preventDefault();
      const revType = document.getElementById("revType").value;
      const revNote = document.getElementById("revNote").value.trim();
      if (!revNote) return toast(tStr("emptyRevToast"));

      const requestedAt = new Date().toISOString();
      setLocalMap(REVISION_KEY, activeTaskId, { type: revType, note: revNote, requested_at: requestedAt });
      const { error } = await db
        .from("tasks")
        .update({ status: "in_progress", revision_type: revType, revision_note: revNote, revision_requested_at: requestedAt })
        .eq("id", activeTaskId);
      if (error) {
        await db.from("tasks").update({ status: "in_progress" }).eq("id", activeTaskId);
      }

      closeM("revisionMod");
      toast(tStr("revSentToast"));
      await loadTasks();
    };

    window.confirmAndApproveReward = async id => {
      if (!confirm(tStr("confirmApproveMsg"))) return;
      setLocalMap(APPROVAL_KEY, id, true);
      const { error } = await db
        .from("tasks")
        .update({ status: "completed", reward_approved: true })
        .eq("id", id);
      if (error) {
        await db.from("tasks").update({ status: "completed" }).eq("id", id);
      }
      toast(tStr("rewardApprovedToast"));
      await loadTasks();
    };

    document.getElementById("langSelect").onchange = e => {
      applyLanguage(e.target.value, true);
    };

    document.getElementById("openFeedback").onclick = () => {
      document.getElementById("feedbackForm").reset();
      openM("feedbackMod");
    };

    document.getElementById("openInbox").onclick = async () => {
      const box = document.getElementById("inboxBox");
      box.innerHTML = `<div class="empty">${esc(tStr("loading"))}</div>`;
      openM("inboxMod");

      const { data, error } = await db
        .from("feedback")
        .select("*")
        .order("created_at", { ascending: false })
        .limit(20);

      let items = [];
      if (!error && Array.isArray(data) && data.length) {
        items = data;
      } else {
        try {
          items = JSON.parse(localStorage.getItem(FEEDBACK_LOCAL_KEY) || "[]");
        } catch {
          items = [];
        }
      }

      if (!items.length) {
        box.innerHTML = `<div class="empty">${esc(tStr("noFeedbackYet"))}</div>`;
        return;
      }

      box.innerHTML = items.map(it => `
        <div class="fb-item">
          <div><b>${esc(it.username || DEFAULT_USERNAME)}</b> • <span style="color:#5b21b6">${esc(it.report_type || "bug")}</span></div>
          <p style="margin:6px 0 0;color:#374151">${esc(it.message || "")}</p>
        </div>
      `).join("");
    };

    document.getElementById("feedbackForm").onsubmit = async e => {
      e.preventDefault();
      const fbType = document.getElementById("fbType").value;
      const msg = document.getElementById("fbMsg").value.trim();
      if (!msg) return toast(tStr("emptyFbToast"));

      const payload = {
        reporter_uid: CURRENT_PI_UID,
        username: getCurrentUsername(),
        report_type: fbType,
        message: msg,
        lang: currentLang,
        page_url: window.location.href,
        created_at: new Date().toISOString()
      };

      saveLocalFeedback(payload);

      const { error } = await db.from("feedback").insert({
        reporter_uid: payload.reporter_uid,
        username: payload.username,
        report_type: payload.report_type,
        message: payload.message,
        lang: payload.lang,
        page_url: payload.page_url
      });

      closeM("feedbackMod");
      toast(error ? tStr("fbSavedLocalToast") : tStr("fbSentDbToast"));
    };

    document.getElementById("openProfile").onclick = () => {
      document.getElementById("pUsername").value = getCurrentUsername();
      openM("profileMod");
    };

    document.getElementById("profileForm").onsubmit = async e => {
      e.preventDefault();
      const newName = document.getElementById("pUsername").value.trim();
      if (!newName) return toast(tStr("enterUsernameToast"));

      localStorage.setItem(USERNAME_KEY, newName);
      updateUsernameUI();

      const { error } = await db
        .from("profiles")
        .upsert({ pi_uid: CURRENT_PI_UID, username: newName });

      closeM("profileMod");
      toast(error ? (tStr("savedLocalPrefix") + error.message + ")") : tStr("nameUpdatedToast"));
      await loadTasks();
    };

    document.querySelectorAll(".f-btn").forEach(btn => {
      btn.onclick = () => {
        currentFilter = btn.dataset.filter;
        document.querySelectorAll(".f-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        render();
      };
    });

    document.getElementById("searchInput").oninput = e => {
      searchQuery = e.target.value || "";
      render();
    };

    window.setStatus = async (id, next) => {
      const t = tasks.find(x => String(x.id) === String(id));
      const updatePayload = { status: next };
      if (next === "open" && t?.status === "in_progress") {
        updatePayload.accepted_offer_id = null;
        await db.from("offers").update({ status: "pending" }).eq("task_id", id);
      }
      const { error } = await db.from("tasks").update(updatePayload).eq("id", id);
      if (error) return toast(tStr("errPrefix") + error.message);
      toast(next === "completed" ? tStr("taskCompletedToast") : tStr("statusUpdatedToast"));
      loadTasks();
    };

    window.deleteTask = async id => {
      const t = tasks.find(x => String(x.id) === String(id));
      if (!t || !canDeleteTask(t)) return toast(tStr("deleteDeniedToast"));
      if (!confirm(tStr("confirmDelete"))) return;
      await db.from("offers").delete().eq("task_id", id);
      const { error } = await db.from("tasks").delete().eq("id", id);
      if (error) return toast(tStr("deleteFailedPrefix") + error.message);
      toast(tStr("taskDeletedToast"));
      loadTasks();
    };

    window.openDelivery = id => {
      const t = tasks.find(x => String(x.id) === String(id));
      if (!t) return;
      activeTaskId = t.id;
      const del = getTaskDelivery(t);
      document.getElementById("delTaskName").textContent = tStr("taskPrefix") + t.title;
      document.getElementById("dUrl").value = del.url;
      document.getElementById("dNote").value = del.note;
      openM("deliveryMod");
    };

    document.getElementById("deliveryForm").onsubmit = async e => {
      e.preventDefault();
      const rawUrl = document.getElementById("dUrl").value.trim();
      const note = document.getElementById("dNote").value.trim();
      const validUrl = safeUrl(rawUrl);
      if (!validUrl) return toast(tStr("invalidUrlToast"));

      const sentAt = new Date().toISOString();
      setLocalDelivery(activeTaskId, { url: validUrl, note, sent_at: sentAt });
      const { error } = await db
        .from("tasks")
        .update({ delivery_url: validUrl, delivery_note: note, delivered_at: sentAt })
        .eq("id", activeTaskId);

      closeM("deliveryMod");
      toast(error ? (tStr("delSavedLocalPrefix") + error.message + ")") : tStr("delSavedDbToast"));
      await loadTasks();
    };

    document.getElementById("openAdd").onclick = () => { document.getElementById("taskForm").reset(); openM("taskMod"); };
    document.getElementById("refBtn").onclick = loadTasks;
    document.querySelectorAll("[data-close]").forEach(b => b.onclick = () => closeM(b.dataset.close));

    document.getElementById("taskForm").onsubmit = async e => {
      e.preventDefault();
      const activeUsername = getCurrentUsername();
      await db.from("profiles").upsert({ pi_uid: CURRENT_PI_UID, username: activeUsername });

      const rawRef = document.getElementById("tRefUrl").value.trim();
      const validRef = rawRef ? safeUrl(rawRef) : "";
      if (rawRef && !validRef) return toast(tStr("invalidUrlToast"));

      const ownerContact = document.getElementById("tOwnerContact").value.trim();

      const baseInsert = {
        owner_pi_uid: CURRENT_PI_UID,
        title: document.getElementById("tTitle").value.trim(),
        category: document.getElementById("tCat").value,
        reward: Number(document.getElementById("tReward").value),
        duration: document.getElementById("tDur").value,
        description: document.getElementById("tDesc").value.trim(),
        status: "open"
      };

      const fullInsert = {
        ...baseInsert,
        reference_url: validRef || null,
        owner_contact: ownerContact || null
      };

      let res = await db.from("tasks").insert(fullInsert).select("id").single();
      if (res.error) {
        res = await db.from("tasks").insert(baseInsert).select("id").single();
      }
      if (res.error) return toast(tStr("errPrefix") + res.error.message);

      if (res.data?.id && (validRef || ownerContact)) {
        setLocalMap(TASK_META_LOCAL_KEY, res.data.id, {
          reference_url: validRef,
          owner_contact: ownerContact
        });
      }

      closeM("taskMod");
      toast(tStr("taskPublishedToast"));
      loadTasks();
    };

    window.openOffer = id => {
      const t = tasks.find(x => String(x.id) === String(id));
      if (!t) return;
      activeTaskId = t.id;
      document.getElementById("offerForm").reset();
      document.getElementById("wName").value = getCurrentUsername();
      document.getElementById("offTaskName").textContent = tStr("taskPrefix") + t.title;
      openM("offerMod");
    };

    document.getElementById("offerForm").onsubmit = async e => {
      e.preventDefault();
      const workerName = document.getElementById("wName").value.trim();
      const workerContact = document.getElementById("wContact").value.trim();
      const msg = document.getElementById("wMsg").value.trim();
      const cleanTag = workerName.toLowerCase().replace(/[^a-z0-9_]/g, "_").slice(0, 16) || "worker";
      const uniqueApplicantUid = `${cleanTag}_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`;

      const { error: profErr } = await db.from("profiles").upsert({
        pi_uid: uniqueApplicantUid,
        username: workerName
      });
      if (profErr) return toast(tStr("profErrPrefix") + profErr.message);

      const baseOffer = {
        task_id: activeTaskId,
        applicant_pi_uid: uniqueApplicantUid,
        worker_name: workerName,
        message: msg,
        status: "pending"
      };

      let res = await db.from("offers").insert({ ...baseOffer, worker_contact: workerContact || null }).select("id").single();
      if (res.error) {
        res = await db.from("offers").insert(baseOffer).select("id").single();
      }
      if (res.error) return toast(tStr("errPrefix") + res.error.message);

      recordMyApplication(activeTaskId, uniqueApplicantUid, workerName);

      if (res.data?.id && workerContact) {
        setLocalMap(OFFER_CONTACT_LOCAL_KEY, res.data.id, workerContact);
      }

      closeM("offerMod");
      toast(tStr("offerSentToast"));
      loadTasks();
    };

    window.acceptOffer = async (offerId, taskId) => {
      await db.from("offers").update({ status: "pending" }).eq("task_id", taskId);
      const { error } = await db.from("offers").update({ status: "accepted" }).eq("id", offerId);
      if (error) return toast(tStr("errPrefix") + error.message);
      await db.from("tasks").update({ status: "in_progress", accepted_offer_id: offerId }).eq("id", taskId);
      toast(tStr("offerAcceptedToast"));
      await loadTasks();
      viewOffers(taskId);
    };

    window.viewOffers = async id => {
      const t = tasks.find(x => String(x.id) === String(id));
      if (!t) return;
      document.getElementById("viewTaskName").textContent = tStr("taskPrefix") + t.title;
      const box = document.getElementById("offersBox");
      box.innerHTML = `<div class="empty">${esc(tStr("loading"))}</div>`;
      openM("viewMod");
      const { data, error } = await db.from("offers").select("*").eq("task_id", t.id).order("created_at", { ascending: false });
      if (error) { box.innerHTML = `<div class="empty">${esc(error.message)}</div>`; return; }
      if (!data.length) { box.innerHTML = `<div class="empty">${esc(tStr("noOffers"))}</div>`; return; }
      box.innerHTML = data.map(o => {
        const ok = o.status === "accepted" || String(t.accepted_offer_id) === String(o.id);
        const canSeeThisOfferContact = ok && isConnectedParty(t, o);
        const wc = canSeeThisOfferContact ? getOfferContact(o) : "";
        return `<div class="offer ${ok ? "ok" : ""}">
          <b>${esc(o.worker_name)}</b> ${ok ? esc(tStr("acceptedTag")) : ""}<br>
          <p style="margin:6px 0">${esc(o.message)}</p>
          ${canSeeThisOfferContact && wc ? `
            <div class="contact-card">
              <div class="contact-row">
                <span>${esc(tStr("workerContactLabel"))}</span>
                <div class="contact-right">
                  <span class="contact-val">${esc(wc)}</span>
                  <button type="button" class="copy-btn" onclick="copyText('${esc(wc)}')">${esc(tStr("copyBtn"))}</button>
                </div>
              </div>
            </div>
          ` : ""}
          ${!ok ? `<div style="font-size:11px;color:#6b7280;margin-bottom:6px">${esc(tStr("contactHiddenNote"))}</div>` : ""}
          ${!ok ? `<button type="button" class="acc-btn" onclick="acceptOffer('${esc(o.id)}','${esc(t.id)}')">${esc(tStr("acceptOfferBtn"))}</button>` : ""}
        </div>`;
      }).join("");
    };

    updateUsernameUI();
    applyLanguage(currentLang, false);
    loadTasks();
  </script>
</body>
</html>
