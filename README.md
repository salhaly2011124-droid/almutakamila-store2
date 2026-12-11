<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>المتكاملة ستور | شحن الألعاب والخدمات الرقمية</title>
  <style>
    :root {
      --bg: #0b0f19;
      --card: #131a2a;
      --card-2: #192236;
      --text: #f3f6fc;
      --muted: #9aa7bf;
      --accent: #3b82f6;
      --accent-2: #22c55e;
      --warn: #f59e0b;
      --danger: #ef4444;
      --border: rgba(255, 255, 255, 0.09);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
    }

    body {
      background: linear-gradient(180deg, #090d16 0%, var(--bg) 100%);
      color: var(--text);
      min-height: 100vh;
      padding: 16px;
      line-height: 1.6;
    }

    .container {
      max-width: 820px;
      margin: 0 auto;
    }

    header {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 20px;
      margin-bottom: 18px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    header h1 {
      font-size: 1.45rem;
      color: #ffffff;
    }

    header p {
      color: var(--muted);
      font-size: 0.92rem;
    }

    .badge {
      background: rgba(59, 130, 246, 0.16);
      color: #93c5fd;
      border: 1px solid rgba(59, 130, 246, 0.35);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
    }

    .section-title {
      font-size: 1.05rem;
      margin: 18px 0 10px;
      color: #e2e8f0;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 12px;
    }

    .pkg-card {
      background: var(--card);
      border: 1.5px solid var(--border);
      border-radius: 14px;
      padding: 15px;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .pkg-card:hover {
      border-color: rgba(59, 130, 246, 0.55);
      transform: translateY(-2px);
    }

    .pkg-card.active {
      background: var(--card-2);
      border-color: var(--accent);
      box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.25);
    }

    .pkg-game {
      font-size: 0.78rem;
      color: #93c5fd;
      margin-bottom: 4px;
      font-weight: 700;
    }

    .pkg-name {
      font-size: 1rem;
      font-weight: 700;
      margin-bottom: 6px;
    }

    .pkg-price {
      font-size: 0.95rem;
      color: #4ade80;
      font-weight: 700;
    }

    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 18px;
      margin-top: 18px;
    }

    .pay-box {
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .pay-label {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .pay-val {
      font-weight: 700;
      color: #ffffff;
      direction: ltr;
      text-align: left;
    }

    .copy-btn {
      background: rgba(59, 130, 246, 0.18);
      color: #bfdbfe;
      border: 1px solid rgba(59, 130, 246, 0.4);
      border-radius: 8px;
      padding: 6px 12px;
      font-size: 0.82rem;
      cursor: pointer;
      font-weight: 600;
    }

    .alert-warn {
      background: rgba(245, 158, 11, 0.14);
      border: 1px solid rgba(245, 158, 11, 0.4);
      color: #fde68a;
      padding: 11px 14px;
      border-radius: 12px;
      font-size: 0.88rem;
      margin-bottom: 16px;
    }

    .form-group {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-size: 0.9rem;
      margin-bottom: 6px;
      color: #e2e8f0;
      font-weight: 600;
    }

    input, select {
      width: 100%;
      padding: 11px 13px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #0d1320;
      color: var(--text);
      font-size: 0.95rem;
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--accent);
    }

    .submit-btn {
      width: 100%;
      padding: 13px 16px;
      border: none;
      border-radius: 12px;
      background: var(--accent);
      color: #ffffff;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: 0.2s ease;
    }

    .submit-btn:hover:not(:disabled) {
      background: #2563eb;
    }

    .submit-btn:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .status-box {
      margin-top: 14px;
      padding: 13px 15px;
      border-radius: 12px;
      font-size: 0.92rem;
      display: none;
    }

    .status-ok {
      display: block;
      background: rgba(34, 197, 94, 0.14);
      border: 1px solid rgba(34, 197, 94, 0.4);
      color: #bbf7d0;
    }

    .status-err {
      display: block;
      background: rgba(239, 68, 68, 0.14);
      border: 1px solid rgba(239, 68, 68, 0.4);
      color: #fecaca;
    }

    .invoice {
      margin-top: 14px;
      background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      font-size: 0.88rem;
      display: none;
    }

    .invoice.show {
      display: block;
    }

    .invoice div {
      margin-bottom: 5px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>المتكاملة ستور</h1>
        <p>شحن فوري ومباشر دون مغادرة الصفحة</p>
      </div>
      <div class="badge">إرسال مباشر للبوت</div>
    </header>

    <h2 class="section-title">1. اختر الباقة</h2>
    <div class="grid" id="packagesGrid"></div>

    <div class="panel">
      <h2 class="section-title" style="margin-top: 0;">2. بيانات الدفع والطلب</h2>

      <div class="pay-box">
        <div>
          <div class="pay-label">شام كاش (Sham Cash)</div>
          <div class="pay-val" id="shamCashVal">حساب المتكاملة ستور - شام كاش</div>
        </div>
        <button type="button" class="copy-btn" onclick="copyText('حساب المتكاملة ستور - شام كاش', this)">نسخ</button>
      </div>

      <div class="pay-box">
        <div>
          <div class="pay-label">MTN Cash</div>
          <div class="pay-val" id="mtnCashVal">0945697191</div>
        </div>
        <button type="button" class="copy-btn" onclick="copyText('0945697191', this)">نسخ</button>
      </div>

      <div class="alert-warn">
        <strong>تنبيه مهم:</strong> عند التحويل عبر شام كاش أو الرصيد، يُرجى عدم إخفاء بيانات حسابك أثناء التحويل لضمان سرعة المطابقة وتأكيد الشحن.
      </div>

      <form id="orderForm" novalidate>
        <div class="form-group">
          <label for="playerId">رقم الـ ID أو المطلوب شحنه *</label>
          <input type="text" id="playerId" required placeholder="أدخل رقم الـ ID أو الحساب بدقة" />
        </div>

        <div class="form-group">
          <label for="confirmPlayerId">تأكيد رقم الـ ID *</label>
          <input type="text" id="confirmPlayerId" required placeholder="أعد إدخال رقم الـ ID" />
        </div>

        <div class="form-group">
          <label for="phone">رقم هاتف للتواصل *</label>
          <input type="tel" id="phone" required placeholder="مثال: 09xxxxxxxx" />
        </div>

        <div class="form-group">
          <label for="paymentMethod">وسيلة الدفع *</label>
          <select id="paymentMethod" required>
            <option value="شام كاش">شام كاش</option>
            <option value="MTN Cash">MTN Cash (0945697191)</option>
            <option value="رصيد سيريتيل">تحويل رصيد سيريتيل</option>
            <option value="رصيد MTN">تحويل رصيد MTN</option>
          </select>
        </div>

        <div class="form-group">
          <label for="transferRef">رقم العملية أو ملاحظة التحويل (اختياري)</label>
          <input type="text" id="transferRef" placeholder="أدخل رقم العملية أو اسم المرسل إن وجد" />
        </div>

        <div class="form-group">
          <label for="receiptFile">صورة إشعار التحويل *</label>
          <input type="file" id="receiptFile" accept="image/*" required />
        </div>

        <button type="submit" class="submit-btn" id="submitBtn">إرسال الطلب إلى البوت</button>
      </form>

      <div id="statusBox" class="status-box"></div>
      <div id="invoiceBox" class="invoice"></div>
    </div>
  </div>

  <script>
    const WEBHOOK_URL = "https://script.google.com/macros/s/AKfycbzVxx1kE3LjjOK4oJHH15eMw3bD5TkdsG6ReHxYMARhrxnmkE02l6d4q86aMWsNaRYlQA/exec";

    const packages = [
      { id: "pubg-60", game: "PUBG Mobile", name: "60 شدة (UC)", price: "160 ليرة سورية (16 ألف قديم)" },
      { id: "pubg-325", game: "PUBG Mobile", name: "325 شدة (UC)", price: "770 ليرة سورية" },
      { id: "pubg-1800", game: "PUBG Mobile", name: "1800 شدة (UC)", price: "3750 ليرة سورية" },
      { id: "pubg-3850", game: "PUBG Mobile", name: "3850 شدة (UC)", price: "53$" },
      { id: "pubg-8100", game: "PUBG Mobile", name: "8100 شدة (UC)", price: "95$" },
      { id: "ff-110", game: "Free Fire", name: "110 جوهرة", price: "160 ليرة سورية" },
      { id: "ff-210-21", game: "Free Fire", name: "210 جوهرة + 21 جوهرة هدية", price: "330 ليرة سورية" },
      { id: "ff-530-51", game: "Free Fire", name: "530 جوهرة + 51 جوهرة هدية", price: "800 ليرة سورية" },
      { id: "ff-1080-108", game: "Free Fire", name: "1080 جوهرة + 108 جوهرة هدية", price: "1550 ليرة سورية" },
      { id: "ff-2200-220", game: "Free Fire", name: "2200 جوهرة + 220 جوهرة هدية", price: "3200 ليرة سورية" },
      { id: "syriatel-topup", game: "رصيد خطوط سورية", name: "تحويل رصيد سيريتيل", price: "مباشر" },
      { id: "mtn-topup", game: "رصيد خطوط سورية", name: "تحويل رصيد MTN", price: "مباشر" },
      { id: "skin-shadow", game: "خدمات رقمية", name: "تصميم / سكنات خاصة", price: "حسب الطلب" }
    ];

    let selectedPackage = packages[0];

    const packagesGrid = document.getElementById("packagesGrid");
    const orderForm = document.getElementById("orderForm");
    const submitBtn = document.getElementById("submitBtn");
    const statusBox = document.getElementById("statusBox");
    const invoiceBox = document.getElementById("invoiceBox");

    function renderPackages() {
      packagesGrid.innerHTML = "";
      packages.forEach((pkg) => {
        const card = document.createElement("div");
        card.className = "pkg-card" + (pkg.id === selectedPackage.id ? " active" : "");
        card.innerHTML = `
          <div class="pkg-game">${pkg.game}</div>
          <div class="pkg-name">${pkg.name}</div>
          <div class="pkg-price">${pkg.price}</div>
        `;
        card.addEventListener("click", () => {
          selectedPackage = pkg;
          renderPackages();
        });
        packagesGrid.appendChild(card);
      });
    }

    function copyText(text, btnEl) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => {
          const old = btnEl.textContent;
          btnEl.textContent = "تم النسخ";
          setTimeout(() => (btnEl.textContent = old), 1500);
        }).catch(() => {
          fallbackCopy(text, btnEl);
        });
      } else {
        fallbackCopy(text, btnEl);
      }
    }

    function fallbackCopy(text, btnEl) {
      const ta = document.createElement("textarea");
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand("copy");
        const old = btnEl.textContent;
        btnEl.textContent = "تم النسخ";
        setTimeout(() => (btnEl.textContent = old), 1500);
      } catch (e) {
        alert("انسخ النص: " + text);
      }
      document.body.removeChild(ta);
    }

    function showStatus(type, msg) {
      statusBox.className = "status-box " + (type === "ok" ? "status-ok" : "status-err");
      statusBox.textContent = msg;
    }

    function fileToBase64(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => {
          const result = String(reader.result || "");
          const parts = result.split(",");
          if (parts.length === 2) {
            resolve(parts[1]);
          } else {
            reject(new Error("تعذر قراءة صورة الإشعار."));
          }
        };
        reader.onerror = () => reject(new Error("حدث خطأ أثناء قراءة الملف."));
        reader.readAsDataURL(file);
      });
    }

    orderForm.addEventListener("submit", async (e) => {
      e.preventDefault();
      invoiceBox.classList.remove("show");

      const playerId = document.getElementById("playerId").value.trim();
      const confirmPlayerId = document.getElementById("confirmPlayerId").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const paymentMethod = document.getElementById("paymentMethod").value;
      const transferRef = document.getElementById("transferRef").value.trim();
      const fileInput = document.getElementById("receiptFile");
      const file = fileInput.files && fileInput.files[0];

      if (!playerId || !confirmPlayerId || !phone || !file) {
        showStatus("err", "يرجى تعبئة جميع الحقول الإلزامية وإرفاق صورة إشعار التحويل.");
        return;
      }

      if (playerId !== confirmPlayerId) {
        showStatus("err", "رقما الـ ID غير متطابقين، يرجى التحقق منهما.");
        return;
      }

      if (!file.type.startsWith("image/")) {
        showStatus("err", "يرجى اختيار ملف صورة صالح لإشعار التحويل.");
        return;
      }

      submitBtn.disabled = true;
      submitBtn.textContent = "جاري إرسال الطلب...";
      showStatus("ok", "جاري تجهيز البيانات وإرسالها إلى البوت...");

      try {
        const receiptBase64 = await fileToBase64(file);
        const orderId = "MTK-" + Date.now().toString().slice(-6);

        const payload = {
          orderId,
          packageName: `${selectedPackage.game} - ${selectedPackage.name}`,
          price: selectedPackage.price,
          playerId,
          phone,
          paymentMethod,
          transferRef,
          receiptBase64,
          receiptMime: file.type
        };

        await fetch(WEBHOOK_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(payload)
        });

        showStatus("ok", "تم إرسال طلبك وصورة الإشعار بنجاح. ستتم مراجعته وتنفيذه في أقرب وقت.");
        invoiceBox.innerHTML = `
          <div><strong>رقم الطلب:</strong> ${orderId}</div>
          <div><strong>الباقة:</strong> ${payload.packageName}</div>
          <div><strong>رقم الـ ID:</strong> ${playerId}</div>
          <div><strong>رقم الهاتف:</strong> ${phone}</div>
          <div><strong>وسيلة الدفع:</strong> ${paymentMethod}</div>
        `;
        invoiceBox.classList.add("show");
        orderForm.reset();
      } catch (err) {
        showStatus("err", "تعذر الإرسال حالياً: تأكد من اتصالك بالإنترنت ومن صحة رابط العمل في الكود.");
      } finally {
        submitBtn.disabled = false;
        submitBtn.textContent = "إرسال الطلب إلى البوت";
      }
    });

    renderPackages();
  </script>
</body>
</html>
