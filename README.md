<div class="container">
    <div class="card">
      <div class="step-title"><span class="step-badge">১</span> প্লেয়ার UID দিন</div>
      <input type="number" id="playerUid" placeholder="উদাহরণ: 1234567890" />
      <p class="helper-text">* ভুল UID দিলে কর্তৃপক্ষ দায়ী থাকবে না, ভালো করে চেক করে নিন।</p>
    </div>

    <div class="card">
      <div class="step-title"><span class="step-badge">২</span> ডায়মন্ড প্যাকেজ সিলেক্ট করুন</div>
      <div class="grid" id="packageList"></div>
    </div><div class="card">
      <div class="step-title"><span class="step-badge">৩</span> পেমেন্ট মেথড (শুধু বিকাশ) ও TrxID</div>
      <div class="pay-btn" id="bkashBtn">বিকাশ (bKash Personal)</div>
      <div class="payment-info" id="paymentInfo">
        <p id="payInstruction">আগে একটি প্যাকেজ সিলেক্ট করুন, তারপর নিচের বিকাশ নম্বরে <strong>Send Money</strong> করুন:</p>
        <div class="copy-box">
          <span id="payNumber">01866908971</span>
          <button class="copy-btn" type="button" onclick="copyBkashNumber()">কপি</button>
        </div>
        <label style="font-size: 12px; color: #cbd5e1;">আপনার বিকাশ Transaction ID (TrxID) লিখুন:</label>
        <input type="text" id="trxId" placeholder="উদাহরণ: 9AB34XYZ12" style="margin-top: 6px;" />
      </div>
    </div>

    <div class="card">
      <div class="summary-row"><span>প্যাকেজ:</span><span id="sumPackage">সিলেক্ট করা হয়নি</span></div>
      <div class="summary-row"><span>পেমেন্ট মেথড:</span><span>বিকাশ</span></div>
      <div class="summary-row summary-total"><span>মোট মূল্য:</span><span id="sumPrice">৳ 0</span></div>
      <button class="submit-btn" type="button" onclick="submitOrder()">অর্ডার কনফার্ম করুন</button>
      <div class="action-links">
        <a class="link-btn wa-btn" id="directWaLink" href="https://wa.me/8801888471339" target="_blank" rel="noopener">WhatsApp সাপোর্ট</a>
        <a class="link-btn tg-btn" id="directTgLink" href="https://t.me/rocky_diamond_topup" target="_blank" rel="noopener">Telegram সাপোর্ট</a>
      </div>
      <div id="statusMsg"></div>
    </div>
  </div><!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>রকি ডায়মন্ড টপআপ | দ্রুত ও বিশ্বস্ত</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body { background-color: #0f172a; color: #f8fafc; padding-bottom: 40px; }
    header { background: linear-gradient(135deg, #1e293b, #0f172a); border-bottom: 2px solid #38bdf8; padding: 16px; text-align: center; position: sticky; top: 0; z-index: 100; }
    header h1 { font-size: 22px; color: #38bdf8; letter-spacing: 0.5px; }
    header p { font-size: 13px; color: #94a3b8; margin-top: 4px; }
    .container { max-width: 500px; margin: 16px auto; padding: 0 14px; }
    .card { background-color: #1e293b; border-radius: 12px; padding: 16px; margin-bottom: 16px; border: 1px solid #334155; }
    .step-title { font-size: 16px; font-weight: 600; margin-bottom: 12px; display: flex; align-items: center; gap: 8px; color: #e2e8f0; }
    .step-badge { background-color: #38bdf8; color: #0f172a; width: 24px; height: 24px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 13px; font-weight: bold; }
    input[type="text"], input[type="number"] { width: 100%; padding: 12px; border-radius: 8px; border: 1px solid #475569; background-color: #0f172a; color: #fff; font-size: 15px; outline: none; }
    input:focus { border-color: #38bdf8; }
    .helper-text { font-size: 12px; color: #94a3b8; margin-top: 6px; }
    .grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; }
    .package-btn { background-color: #0f172a; border: 1.5px solid #334155; border-radius: 10px; padding: 12px 10px; text-align: center; cursor: pointer; transition: 0.2s; color: #f8fafc; }
    .package-btn.full-span { grid-column: span 2; }
    .package-btn:hover { border-color: #38bdf8; }
    .package-btn.selected { background-color: #0c4a6e; border-color: #38bdf8; box-shadow: 0 0 8px rgba(56, 189, 248, 0.35); }
    .package-name { font-size: 14px; font-weight: 600; margin-bottom: 4px; }
    .package-price { font-size: 13px; color: #38bdf8; font-weight: bold; }
    .pay-btn { width: 100%; background-color: #4c0519; border: 1.5px solid #f43f5e; border-radius: 10px; padding: 12px 6px; text-align: center; cursor: pointer; font-size: 15px; font-weight: 600; color: #f8fafc; }
    .payment-info { margin-top: 12px; background-color: #0f172a; border-left: 4px solid #f43f5e; padding: 12px; border-radius: 6px; font-size: 13px; line-height: 1.6; }
    .copy-box { display: flex; justify-content: space-between; align-items: center; background: #1e293b; padding: 8px 10px; border-radius: 6px; margin: 8px 0; font-weight: bold; color: #38bdf8; }
    .copy-btn { background: #38bdf8; color: #0f172a; border: none; padding: 5px 10px; border-radius: 4px; font-size: 12px; font-weight: bold; cursor: pointer; }
    .summary-row { display: flex; justify-content: space-between; font-size: 14px; margin-bottom: 6px; color: #cbd5e1; }
    .summary-total { font-size: 16px; font-weight: bold; color: #38bdf8; border-top: 1px solid #334155; padding-top: 8px; margin-top: 8px; }
    .submit-btn { width: 100%; padding: 14px; background: linear-gradient(135deg, #0284c7, #38bdf8); color: #0f172a; border: none; border-radius: 10px; font-size: 16px; font-weight: bold; cursor: pointer; margin-top: 6px; }
    .action-links { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 12px; }
    .link-btn { display: block; text-align: center; text-decoration: none; padding: 11px; border-radius: 8px; font-size: 14px; font-weight: bold; color: #fff; }
    .wa-btn { background-color: #16a34a; }
    .tg-btn { background-color: #0284c7; }
    #statusMsg { display: none; margin-top: 14px; padding: 14px; border-radius: 10px; background-color: #064e3b; border: 1px solid #10b981; color: #d1fae5; font-size: 14px; line-height: 1.5; }
  </style>
</head>
<body>
  <header>
    <h1>💎 রকি ডায়মন্ড টপআপ</h1>
    <p>দ্রুত, নিরাপদ ও বিশ্বস্ত ফ্রি ফায়ার UID টপআপ (শুধু বিকাশ)</p>
  </header><script>
    const CONFIG = { bkashNumber: "01866908971", whatsappNumber: "8801888471339", telegramUsername: "rocky_diamond_topup" };
    const PACKAGES = [
      { id: "d25", name: "25 ডায়মন্ড", label: "💎 25 Diamond", price: 20 },
      { id: "d50", name: "50 ডায়মন্ড", label: "💎 50 Diamond", price: 35 },
      { id: "d115", name: "115 ডায়মন্ড", label: "💎 115 Diamond", price: 80 },
      { id: "d240", name: "240 ডায়মন্ড", label: "💎 240 Diamond", price: 160 },
      { id: "d610", name: "610 ডায়মন্ড", label: "💎 610 Diamond", price: 400 },
      { id: "weekly", name: "Weekly Membership", label: "⭐ Weekly", price: 160 },
      { id: "monthly", name: "Monthly Membership", label: "👑 Monthly Membership", price: 790, fullSpan: true }
    ];
    const packageMap = new Map(PACKAGES.map(p => [p.id, p]));
    let selectedPackageId = null;
    const packageListEl = document.getElementById("packageList");
    document.getElementById("payNumber").innerText = CONFIG.bkashNumber;function buildOrderMessage() {
  const uid = (document.querySelector("#uidInput")?.value || "").trim();
  const trxId = (document.querySelector("#trxInput")?.value || "").trim();
  const pkgName = window.selectedPackageName || "সিলেক্ট করা প্যাকেজ";
  const amount = window.selectedPackagePrice || "০";

  if (!/^\d{6,14}$/.test(uid)) {
    alert("সঠিক Free Fire Player UID দিন।");
    return null;
  }
  if (trxId.length < 6) {
    alert("সঠিক bKash TrxID দিন।");
    return null;
  }

  return [
    "🎮 *রকি ডায়মন্ড টপআপ — নতুন অর্ডার*",
    `• প্লেয়ার UID: ${uid}`,
    `• প্যাকেজ: ${pkgName}`,
    `• মোট টাকা: ৳${amount}`,
    "• পেমেন্ট মাধ্যম: bKash (01866908971)",
    `• TrxID: ${trxId}`
  ].join("\n");
}

function confirmAndOpenWhatsApp() {
  const msg = buildOrderMessage();
  if (!msg) return;

  // ব্যাকআপ হিসেবে ক্লিপবোর্ডেও কপি করে রাখবে
  if (navigator.clipboard) {
    navigator.clipboard.writeText(msg).catch(() => {});
  }

  const phone = "8801866908971"; // আপনার WhatsApp নম্বর (দেশের কোডসহ)
  const url = `https://wa.me/${phone}?text=${encodeURIComponent(msg)}`;
  window.open(url, "_blank");
}

function confirmAndOpenTelegram() {
  const msg = buildOrderMessage();
  if (!msg) return;

  if (navigator.clipboard) {
    navigator.clipboard.writeText(msg).catch(() => {});
  }

  const username = "YOUR_TELEGRAM_USERNAME"; // @ ছাড়া ইউজারনেম দিন
  const url = `https://t.me/${username}?text=${encodeURIComponent(msg)}`;
  window.open(url, "_blank");
}
