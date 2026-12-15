<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#042f2e">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<link rel="icon" type="image/svg+xml" href="icon.svg">
<title>Fix House - İleri Ölçü, Tüketim Analizi, Finans & Cari Yönetim Sistemi</title>
​<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
<script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-auth.js"></script>
​<script>
if (window.tailwind) {
tailwind.config = {
theme: {
extend: {
fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
colors: {
petrol: {
50:'#f0fdfa', 100:'#ccfbf1', 200:'#99f6e4', 300:'#5eead4', 400:'#2dd4bf',
500:'#14b8a6', 600:'#0d9488', 700:'#0f766e', 800:'#115e59', 900:'#134e4a', 950:'#042f2e'
}
}
}
}
};
}
</script>
​<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');
​body {
font-family: 'Inter', system-ui, -apple-system, sans-serif;
background-color: #f1f5f9;
-webkit-font-smoothing: antialiased;
}
.tabular-nums { font-variant-numeric: tabular-nums; }
input, select, button, textarea { font-size: 13px; }
​/* Print Layout Rules - Preserved for A4, A5 & Zebra */
@media print {
body > *:not(.print-only) { display: none !important; }
.print-only { display: block !important; position: absolute; left: 0; top: 0; width: 100%; margin: 0; padding: 0; }
html, body { background: white !important; margin: 0 !important; padding: 0 !important; min-height: 0 !important; height: auto !important; overflow: visible !important; }
@page a4page { size: A4 portrait; margin: 6mm; }
.a4-print-container { page: a4page; width: 100%; max-width: 210mm; box-sizing: border-box; font-family: Arial, sans-serif; color: #000; }
.print-header { border-bottom: 2px solid #0f766e; padding-bottom: 8px; margin-bottom: 10px; }
.print-table { width: 100% !important; border-collapse: collapse !important; font-size: 8pt !important; }
.print-table th, .print-table td { border: 1px solid #334155 !important; padding: 3px 4px !important; text-align: center !important; line-height: 1.15 !important; vertical-align: middle !important; }
.print-table th { background-color: #f1f5f9 !important; font-weight: bold !important; font-size: 8pt !important; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
.print-table tr { page-break-inside: avoid !important; }
@page a5page { size: A5 landscape; margin: 6mm; }
.a5-receipt-container { page: a5page; width: 100%; box-sizing: border-box; font-family: Arial, sans-serif; color: #000; padding: 6mm; }
@page zebra { size: 100mm 50mm; margin: 0mm; }
.zebra-label { page: zebra; page-break-after: always; page-break-inside: avoid; width: 98mm; height: 48mm; margin: 1mm auto; padding: 1.5mm 2.5mm; box-sizing: border-box; display: flex; flex-direction: column; justify-content: space-between; font-family: Arial, sans-serif; color: #000; background: #fff; overflow: hidden; }
}
.print-only { display: none; }
​/* Sidebar Navigation */
.tab-btn {
position: relative;
border-radius: 10px;
margin: 0 10px;
color: #99f6e4;
transition: all 0.18s ease;
}
.tab-btn:hover { background-color: rgba(20, 184, 166, 0.12); color: #ffffff; }
.tab-btn.active {
color: #ffffff;
background: linear-gradient(90deg, rgba(13, 148, 136, 0.38) 0%, rgba(17, 94, 89, 0.25) 100%);
font-weight: 700;
box-shadow: inset 3px 0 0 #2dd4bf, 0 2px 8px rgba(0,0,0,0.15);
}
​select:disabled, input:disabled { background-color: #f1f5f9; cursor: not-allowed; opacity: 0.65; }
​/* Scrollbars */
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 99px; }
::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
​/* Auth Lock Background Pattern */
.auth-bg {
background-color: #042f2e;
background-image: radial-gradient(circle at 20% 20%, rgba(20, 184, 166, 0.22) 0%, transparent 45%),
radial-gradient(circle at 80% 80%, rgba(13, 148, 136, 0.18) 0%, transparent 45%),
linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
linear-gradient(to bottom, rgba(255,255,255,0.03) 1px, transparent 1px);
background-size: 100% 100%, 100% 100%, 32px 32px, 32px 32px;
}
​/* Dark Mode Theme */
body.dark-mode { background-color: #0f172a !important; color: #e2e8f0 !important; }
body.dark-mode #appContainer, body.dark-mode main { background-color: #0f172a !important; }
body.dark-mode header { background-color: rgba(15, 23, 42, 0.92) !important; border-color: #1e293b !important; color: #f1f5f9 !important; }
body.dark-mode .bg-white { background-color: #1e293b !important; color: #e2e8f0 !important; }
body.dark-mode .bg-slate-50, body.dark-mode .bg-slate-50/70, body.dark-mode .bg-slate-50/80 { background-color: #0f172a !important; }
body.dark-mode .bg-slate-100 { background-color: #1e293b !important; }
body.dark-mode .border-slate-200, body.dark-mode .border-slate-200/90, body.dark-mode .border-slate-200/80, body.dark-mode .border-slate-100 { border-color: #334155 !important; }
body.dark-mode .text-petrol-950, body.dark-mode .text-petrol-900, body.dark-mode .text-slate-800, body.dark-mode .text-slate-700 { color: #f1f5f9 !important; }
body.dark-mode .text-slate-600, body.dark-mode .text-slate-500 { color: #94a3b8 !important; }
body.dark-mode input, body.dark-mode select, body.dark-mode textarea { background-color: #0f172a !important; color: #f8fafc !important; border-color: #334155 !important; }
body.dark-mode thead.bg-slate-50 { background-color: #0f172a !important; }
body.dark-mode tbody tr:hover { background-color: rgba(51, 65, 85, 0.45) !important; }
​/* Animated Portal Entry */
@keyframes portalCardIn {
from { opacity: 0; transform: translateY(16px) scale(0.97); }
to { opacity: 1; transform: translateY(0) scale(1); }
}
@keyframes portalFloatGlow {
0%, 100% { transform: translateY(0px); box-shadow: 0 10px 25px -5px rgba(13, 148, 136, 0.28); }
50% { transform: translateY(-2px); box-shadow: 0 16px 32px -5px rgba(13, 148, 136, 0.42); }
}
.portal-card-anim { animation: portalCardIn 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
.portal-btn-anim { transition: transform 0.22s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.22s ease, filter 0.22s ease; }
.portal-btn-anim:hover { transform: translateY(-2px) scale(1.01); filter: brightness(1.04); }
.portal-btn-anim:active { transform: scale(0.98); }
.portal-glow { animation: portalFloatGlow 3.2s ease-in-out infinite; }
​/* Toast Animation */
@keyframes toastSlideIn {
from { opacity: 0; transform: translateY(-10px) scale(0.96); }
to { opacity: 1; transform: translateY(0) scale(1); }
}
.toast-enter { animation: toastSlideIn 0.22s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
​/* Mobile Bottom Nav & Touch Ergonomics */
@media (max-width: 768px) {
input, select, textarea { font-size: 15px !important; min-height: 42px !important; border-radius: 10px !important; }
button { min-height: 40px; touch-action: manipulation; user-select: none; -webkit-tap-highlight-color: transparent; }
button:active { transform: scale(0.97); }
.mobile-bottom-nav {
position: fixed; bottom: 0; left: 0; right: 0;
height: calc(64px + env(safe-area-inset-bottom, 0px));
padding-bottom: env(safe-area-inset-bottom, 0px);
background: rgba(4, 47, 46, 0.96);
backdrop-filter: blur(12px);
display: flex; justify-content: flex-start; align-items: center; z-index: 50;
overflow-x: auto; -webkit-overflow-scrolling: touch; scrollbar-width: none;
border-top: 1px solid rgba(45, 212, 191, 0.2);
box-shadow: 0 -8px 24px rgba(0, 0, 0, 0.18);
}
.mobile-bottom-nav::-webkit-scrollbar { display: none; }
.mobile-nav-btn {
display: flex; flex-direction: column; align-items: center; justify-content: center;
flex: 1 0 60px; min-width: 60px; height: 100%; color: #99f6e4; font-size: 10px; font-weight: 600;
gap: 4px; background: transparent; border: none; position: relative;
}
.mobile-nav-btn.active { color: #ffffff; font-weight: 800; }
.mobile-nav-btn.active::before {
content: ''; position: absolute; top: 4px; width: 28px; height: 3px;
background: #2dd4bf; border-radius: 99px;
}
.mobile-nav-btn i { font-size: 17px; }
#mainScrollArea { padding-bottom: calc(84px + env(safe-area-inset-bottom, 0px)) !important; }
}
.hidden { display: none !important; }
</style>
</head>
<body class="h-[100dvh] flex flex-col text-slate-800 overflow-hidden bg-slate-100">
​<!-- TOAST BİLDİRİM ALANI -->
​<!-- YETKİLİ FİREBASE ADMİN GİRİŞ MODALI (SEÇENEK B) -->
<div id="firebaseAdminAuthModal" class="hidden fixed inset-0 bg-slate-950/75 backdrop-blur-sm z-[10050] flex items-center justify-center p-4 no-print">
<div class="bg-white rounded-3xl w-full max-w-sm shadow-2xl p-6 space-y-4 border border-slate-200">
<div class="flex items-center justify-between border-b border-slate-100 pb-3">
<div class="flex items-center gap-2.5">
<span class="w-9 h-9 rounded-xl bg-petrol-100 text-petrol-800 flex items-center justify-center"><i class="fa-solid fa-user-shield"></i></span>
<div>
<h3 class="font-black text-petrol-950 text-sm">Yetkili Bulut Girişi</h3>
<p class="text-[11px] text-slate-500 font-medium">Firebase Admin E-posta & Şifre</p>
</div>
</div>
<button type="button" onclick="closeFirebaseAdminAuthModal()" class="text-slate-400 hover:text-slate-600 p-1"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<form onsubmit="handleFirebaseAdminLogin(event)" class="space-y-3">
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Admin E-posta</label>
<input type="email" id="fbAdminEmail" required placeholder="admin@fixhouse.com" class="w-full border border-slate-200 bg-slate-50 focus:bg-white rounded-xl px-3 py-2.5 text-sm font-bold outline-none focus:border-petrol-500">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Şifre</label>
<input type="password" id="fbAdminPassword" required placeholder="••••••••" class="w-full border border-slate-200 bg-slate-50 focus:bg-white rounded-xl px-3 py-2.5 text-sm font-bold outline-none focus:border-petrol-500">
</div>
<div id="fbAdminAuthErr" class="hidden text-xs font-bold text-rose-600 bg-rose-50 p-2.5 rounded-xl border border-rose-200"></div>
<button type="submit" class="w-full bg-petrol-800 hover:bg-petrol-900 text-white font-bold py-3 rounded-xl text-sm shadow-md transition">Bulut Oturumunu Aç</button>
</form>
</div>
</div>
​<div id="toastContainer" class="fixed top-4 right-4 z-[99999] flex flex-col gap-2 max-w-sm w-[calc(100%-2rem)] pointer-events-none no-print"></div>
​<!-- GÜVENLİK VE PIN GİRİŞ EKRANI -->
<div id="authLockScreen" class="fixed inset-0 auth-bg z-[9999] flex items-start sm:items-center justify-center p-3 sm:p-4 overflow-y-auto no-print">
<div class="portal-card-anim bg-white/95 backdrop-blur-md rounded-3xl w-full max-w-md shadow-2xl p-4 sm:p-6 text-center space-y-3 sm:space-y-4 border border-petrol-400/30 my-auto">
<div class="flex flex-col items-center text-center space-y-1.5">
<div class="w-full flex justify-center">
<img src="data:image/png;base64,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" alt="Fix House Plise Perde ve Sineklik Sistemleri" class="w-full max-w-[340px] h-auto max-h-36 object-contain">
</div>
<div class="flex flex-wrap items-center justify-center gap-1.5 pt-0.5">
<a href="tel:+905334433223" class="inline-flex items-center gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 px-2.5 py-1 rounded-full text-[11px] font-extrabold transition">
<i class="fa-solid fa-phone text-emerald-600"></i> 0533 443 32 23
</a>
<a href="https://maps.app.goo.gl/sCJdRNVr65u95fxQ9" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 px-2.5 py-1 rounded-full text-[11px] font-extrabold transition">
<i class="fa-solid fa-location-dot text-rose-500"></i> Konum / Yol Tarifi
</a>
</div>
</div>
​<!-- ANİMASYONLU İKİ ANA PORTAL BUTONU -->
<div class="space-y-2.5 text-left">
<button type="button" onclick="openDealerPortal('sineklik')" class="portal-btn-anim portal-glow w-full text-left group bg-gradient-to-r from-emerald-600 via-teal-600 to-petrol-700 text-white p-3 sm:p-3.5 rounded-2xl flex items-center justify-between gap-3">
<div class="flex items-center gap-3">
<span class="w-10 h-10 rounded-xl bg-white/15 flex items-center justify-center shrink-0 group-hover:rotate-6 transition"><i class="fa-solid fa-building-user text-lg"></i></span>
<div class="text-left">
<span class="block font-black text-sm leading-tight">Alt Bayi Girişi</span>
<span class="block text-[11px] text-emerald-100 font-semibold mt-0.5">Sineklik & Plise Perde Bayi Hesaplama</span>
</div>
</div>
<i class="fa-solid fa-chevron-right text-emerald-200 group-hover:translate-x-1 transition shrink-0"></i>
</button>
<button type="button" onclick="openCustomerRequestPortal('sineklik')" class="portal-btn-anim w-full text-left group bg-gradient-to-r from-amber-500 via-orange-500 to-rose-500 text-white p-3 sm:p-3.5 rounded-2xl shadow-lg shadow-orange-900/15 flex items-center justify-between gap-3">
<div class="flex items-center gap-3">
<span class="w-10 h-10 rounded-xl bg-white/20 flex items-center justify-center shrink-0 group-hover:scale-110 transition"><i class="fa-solid fa-house-circle-check text-lg"></i></span>
<div class="text-left">
<span class="block font-black text-sm leading-tight">Müşteri Sipariş & Ön Bilgi</span>
<span class="block text-[11px] text-amber-50 font-semibold mt-0.5">Sineklik & Perde Görselleri, Fiyat ve Talep</span>
</div>
</div>
<i class="fa-solid fa-chevron-right text-amber-100 group-hover:translate-x-1 transition shrink-0"></i>
</button>
</div>
​<div class="relative flex items-center">
<div class="flex-grow border-t border-slate-200"></div>
<span class="shrink mx-3 text-[10px] font-extrabold uppercase tracking-wider text-slate-400">Yetkili ERP Girişi</span>
<div class="flex-grow border-t border-slate-200"></div>
</div>
​<form onsubmit="handlePinLoginSubmit(event)" class="space-y-2 text-left">
<div>
<label class="block text-[10px] font-extrabold text-slate-500 uppercase tracking-wider mb-1">E-posta Adresi</label>
<input type="email" id="loginEmailInput" placeholder="ornek@fixhouse.com" autocomplete="email"
class="w-full px-3.5 py-2 bg-slate-50 border-2 border-slate-200 rounded-xl font-bold text-sm text-petrol-950 focus:bg-white focus:border-petrol-600 outline-none transition">
</div>
<div>
<label class="block text-[10px] font-extrabold text-slate-500 uppercase tracking-wider mb-1">Şifre</label>
<input type="password" id="loginPasswordInput" placeholder="••••••" autocomplete="current-password"
class="w-full px-3.5 py-2 bg-slate-50 border-2 border-slate-200 rounded-xl font-black tracking-widest text-sm text-petrol-950 focus:bg-white focus:border-petrol-600 outline-none transition">
</div>
<div id="loginErrorMsg" class="hidden text-xs font-bold text-red-600 bg-red-50 p-2 rounded-xl border border-red-200 flex items-center justify-center gap-1.5">
<i class="fa-solid fa-circle-exclamation"></i> Hatalı e-posta veya şifre! Lütfen tekrar deneyin.
</div>
<label class="flex items-start gap-2 text-[11px] font-bold text-slate-600 cursor-pointer select-none pt-0.5 leading-snug">
<input type="checkbox" id="loginTrustDeviceCb" class="accent-petrol-700 w-4 h-4 rounded mt-0.5 shrink-0">
<span>Bu telefonu / IP'yi güvenilir kaydet (Bir daha şifre sorma)</span>
</label>
<button type="submit" class="w-full bg-gradient-to-r from-petrol-800 to-petrol-950 hover:from-petrol-700 hover:to-petrol-900 text-white font-bold py-2.5 sm:py-3 rounded-xl shadow-lg shadow-petrol-950/25 transition flex items-center justify-center gap-2 text-sm">
<i class="fa-solid fa-unlock-keyhole text-petrol-300"></i> Sisteme Giriş Yap
</button>
</form>
</div>
</div>
​<!-- ALT BAYİ ŞİFRESİZ FİYAT & SİPARİŞ PORTALI -->
<div id="dealerPortalOverlay" class="hidden fixed inset-0 z-[10000] bg-slate-100 overflow-y-auto no-print">
<div class="sticky top-0 z-20 bg-petrol-950 text-white border-b border-petrol-800 shadow-md">
<div class="max-w-5xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
<div class="flex items-center gap-3">
<div class="w-9 h-9 rounded-xl bg-petrol-800 border border-petrol-700 flex items-center justify-center text-emerald-400">
<i class="fa-solid fa-calculator"></i>
</div>
<div>
<h1 class="font-black text-sm md:text-base tracking-tight leading-none">FİX HOUSE — Alt Bayi Fiyat & Sipariş</h1>
<p class="text-[11px] text-petrol-300 font-medium mt-1">Canlı sistem fiyatları üzerinden anlık teklif ve sipariş</p>
</div>
</div>
<div class="flex items-center gap-2">
<span id="dealerCloudStatusBadge" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-petrol-900 border border-petrol-700 text-emerald-300 flex items-center gap-1.5">
<span class="w-2 h-2 rounded-full bg-emerald-400"></span> Canlı Fiyat
</span>
<button type="button" onclick="closeDealerPortal()" class="bg-white/10 hover:bg-white/20 text-white text-xs font-bold px-3 py-2 rounded-xl transition flex items-center gap-1.5">
<i class="fa-solid fa-arrow-left"></i> Girişe Dön
</button>
</div>
</div>
<div class="max-w-5xl mx-auto px-4 pb-2.5 flex gap-2">
<button type="button" id="dealerTabBtnSineklik" onclick="switchDealerPortalTab('sineklik')" class="px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-emerald-600 text-white shadow-sm">
<i class="fa-solid fa-ruler-combined"></i> Sineklik Hesapla
</button>
<button type="button" id="dealerTabBtnCurtain" onclick="switchDealerPortalTab('curtain')" class="px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-petrol-900 text-petrol-200 hover:bg-petrol-800">
<i class="fa-solid fa-bars-staggered"></i> Plise Perde Hesapla
</button>
</div>
</div>
​<div class="max-w-5xl mx-auto p-4 md:p-6 space-y-5 pb-16">
<!-- BAYİ / MÜŞTERİ BİLGİLERİ -->
<div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-4 md:p-5 space-y-3">
<div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
<h2 class="text-xs md:text-sm font-black text-petrol-950 uppercase tracking-wide flex items-center gap-2">
<i class="fa-solid fa-building-user text-petrol-600"></i> Bayi / Müşteri Bilgileri
</h2>
<span class="text-[10px] font-bold text-rose-600 bg-rose-50 px-2 py-0.5 rounded-md border border-rose-200">* Zorunlu</span>
</div>
<div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-sm">
<input type="text" id="dealerCustomerName" placeholder="Bayi / Müşteri Adı Soyadı *" class="w-full border border-slate-200 bg-slate-50 focus:bg-white rounded-xl px-3.5 py-2.5 font-bold outline-none focus:border-petrol-500">
<input type="tel" id="dealerCustomerPhone" placeholder="Telefon Numarası *" class="w-full border border-slate-200 bg-slate-50 focus:bg-white rounded-xl px-3.5 py-2.5 font-bold outline-none focus:border-petrol-500">
<input type="text" id="dealerCustomerAddress" placeholder="Teslimat / Montaj Adresi veya Not" class="w-full border border-slate-200 bg-slate-50 focus:bg-white rounded-xl px-3.5 py-2.5 font-medium outline-none focus:border-petrol-500">
</div>
</div>
​<!-- SİNEKLİK ALT BAYİ PANELİ -->
<div id="dealerPaneSineklik" class="space-y-4">
<div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-4 md:p-5 space-y-4">
<div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
<div>
<h2 class="text-sm font-black text-petrol-950 flex items-center gap-2">
<i class="fa-solid fa-ruler-combined text-emerald-600"></i> Sineklik Ölçü & Fiyat Hesaplama
</h2>
<p class="text-[11px] text-slate-500 font-medium mt-0.5">Fiyatlar doğrudan güncel <b>Montajlı Satış</b> tarifesinden hesaplanır.</p>
</div>
<button type="button" onclick="addDealerSineklikRow()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs font-bold px-3.5 py-2 rounded-xl transition flex items-center gap-1.5 shadow-xs">
<i class="fa-solid fa-plus"></i> Yeni Ölçü Satırı
</button>
</div>
<div id="dealerSineklikRows" class="space-y-3.5"></div>
</div>
​<div class="bg-gradient-to-r from-petrol-900 to-petrol-950 text-white rounded-2xl p-5 shadow-lg flex flex-col sm:flex-row items-center justify-between gap-4">
<div class="flex flex-wrap items-center gap-6">
<div>
<span class="block text-[10px] font-extrabold uppercase tracking-widest text-petrol-300">Toplam Hacim / m²</span>
<div id="dealerSineklikTotalM2" class="text-2xl font-black tabular-nums mt-0.5 text-white">0.00 m²</div>
</div>
<div class="h-10 w-px bg-petrol-700 hidden sm:block"></div>
<div>
<span class="block text-[10px] font-extrabold uppercase tracking-widest text-emerald-300">Montajlı Satış Toplamı (KDV Hariç)</span>
<div id="dealerSineklikGrandTotal" class="text-3xl font-black tabular-nums mt-0.5">0.00 ₺</div>
</div>
</div>
<button type="button" onclick="submitDealerOrder('sineklik')" class="w-full sm:w-auto bg-emerald-500 hover:bg-emerald-400 text-petrol-950 font-black px-6 py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2 text-sm">
<i class="fa-solid fa-paper-plane"></i> Sisteme Sipariş Oluştur
</button>
</div>
</div>
​<!-- PLİSE PERDE ALT BAYİ PANELİ -->
<div id="dealerPaneCurtain" class="hidden space-y-4">
<div class="bg-white rounded-2xl border border-slate-200 shadow-xs p-4 md:p-5 space-y-4">
<div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
<div>
<h2 class="text-sm font-black text-petrol-950 flex items-center gap-2">
<i class="fa-solid fa-bars-staggered text-violet-600"></i> Plise Perde Ölçü & Fiyat Hesaplama
</h2>
<p class="text-[11px] text-slate-500 font-medium mt-0.5">Fiyatlar doğrudan güncel <b>Perakende Toplam</b> tarifesinden hesaplanır.</p>
</div>
<button type="button" onclick="addDealerCurtainRow()" class="bg-violet-700 hover:bg-violet-800 text-white text-xs font-bold px-3.5 py-2 rounded-xl transition flex items-center gap-1.5 shadow-xs">
<i class="fa-solid fa-plus"></i> Yeni Perde Satırı
</button>
</div>
<div id="dealerCurtainRows" class="space-y-3.5"></div>
</div>
​<div class="bg-gradient-to-r from-violet-900 to-indigo-950 text-white rounded-2xl p-5 shadow-lg flex flex-col sm:flex-row items-center justify-between gap-4">
<div class="flex flex-wrap items-center gap-6">
<div>
<span class="block text-[10px] font-extrabold uppercase tracking-widest text-violet-300">Toplam Alan (m²)</span>
<div id="dealerCurtainTotalM2" class="text-2xl font-black tabular-nums mt-0.5 text-white">0.00 m²</div>
</div>
<div class="h-10 w-px bg-violet-700 hidden sm:block"></div>
<div>
<span class="block text-[10px] font-extrabold uppercase tracking-widest text-violet-200">Perakende Toplam (KDV Hariç)</span>
<div id="dealerCurtainGrandTotal" class="text-3xl font-black tabular-nums mt-0.5">0.00 ₺</div>
</div>
</div>
<button type="button" onclick="submitDealerOrder('curtain')" class="w-full sm:w-auto bg-emerald-400 hover:bg-emerald-300 text-slate-950 font-black px-6 py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2 text-sm">
<i class="fa-solid fa-paper-plane"></i> Sisteme Sipariş Oluştur
</button>
</div>
</div>
</div>
</div>
​<!-- MÜŞTERİ ÖN SİPARİŞ & KEŞİF TALEBİ PORTALI (SİNEKLİK & PLİSE PERDE + GÖRSELLER) -->
<div id="customerRequestOverlay" class="hidden fixed inset-0 z-[10000] bg-slate-100 overflow-y-auto no-print">
<div class="sticky top-0 z-20 bg-gradient-to-r from-petrol-950 via-petrol-900 to-slate-900 text-white border-b border-petrol-800 shadow-md">
<div class="max-w-5xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
<div class="flex items-center gap-3">
<div class="w-9 h-9 rounded-xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-300"><i class="fa-solid fa-house-circle-check"></i></div>
<div>
<h1 class="font-black text-sm md:text-base leading-none">FİX HOUSE — Müşteri Sipariş & Ön Bilgi Portalı</h1>
<p class="text-[11px] text-petrol-300 mt-1">Ürün ve kumaş görsellerini inceleyin, ölçü girip ön sipariş talebi oluşturun</p>
</div>
</div>
<div class="flex flex-wrap items-center gap-2">
<a href="tel:+905334433223" class="bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-400/40 text-emerald-100 text-xs font-bold px-3 py-2 rounded-xl transition flex items-center gap-1.5"><i class="fa-solid fa-phone"></i> 0533 443 32 23</a>
<a href="https://maps.app.goo.gl/sCJdRNVr65u95fxQ9" target="_blank" rel="noopener" class="bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/40 text-sky-100 text-xs font-bold px-3 py-2 rounded-xl transition flex items-center gap-1.5"><i class="fa-solid fa-location-dot"></i> Mağaza Konumu</a>
<button type="button" onclick="closeCustomerRequestPortal()" class="bg-white/10 hover:bg-white/20 text-white text-xs font-bold px-3 py-2 rounded-xl transition flex items-center gap-1.5"><i class="fa-solid fa-arrow-left"></i> Girişe Dön</button>
</div>
</div>
<div class="max-w-5xl mx-auto px-4 pb-2.5 flex gap-2">
<button type="button" id="custReqTabBtnSineklik" onclick="switchCustReqTab('sineklik')" class="px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-amber-500 text-white shadow-sm">
<i class="fa-solid fa-ruler-combined"></i> Sineklik Ön Bilgi & Sipariş
</button>
<button type="button" id="custReqTabBtnCurtain" onclick="switchCustReqTab('curtain')" class="px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-petrol-900 text-petrol-200 hover:bg-petrol-800">
<i class="fa-solid fa-bars-staggered"></i> Plise Perde Ön Bilgi & Sipariş
</button>
</div>
</div>
<div class="max-w-5xl mx-auto p-4 md:p-6 space-y-4 pb-16">
<div class="bg-white rounded-2xl border border-slate-200 p-4 md:p-5 space-y-3 shadow-xs">
<h2 class="text-xs font-black text-petrol-950 uppercase tracking-wide border-b border-slate-100 pb-2"><i class="fa-solid fa-user text-amber-500 mr-1.5"></i> İletişim Bilgileriniz</h2>
<div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-sm">
<input type="text" id="custReqName" placeholder="Adınız Soyadınız *" class="w-full border border-slate-200 bg-slate-50 rounded-xl px-3.5 py-2.5 font-bold outline-none focus:border-petrol-500">
<input type="tel" id="custReqPhone" placeholder="Telefon Numaranız *" class="w-full border border-slate-200 bg-slate-50 rounded-xl px-3.5 py-2.5 font-bold outline-none focus:border-petrol-500">
<input type="text" id="custReqAddress" placeholder="İlçe / Mahalle / Adres" class="w-full border border-slate-200 bg-slate-50 rounded-xl px-3.5 py-2.5 font-medium outline-none focus:border-petrol-500">
</div>
<div class="flex flex-col sm:flex-row gap-2 items-stretch sm:items-center pt-1">
<div class="relative flex-1">
<i class="fa-solid fa-map-location-dot text-orange-500 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="custReqLocationUrl" placeholder="WhatsApp / Google Harita Konum Linki (Opsiyonel)" class="w-full border border-slate-200 bg-slate-50 rounded-xl pl-9 pr-3 py-2 text-xs font-medium outline-none focus:border-petrol-500">
</div>
<button type="button" onclick="captureCustomerPortalLocation()" class="bg-orange-50 hover:bg-orange-100 text-orange-700 border border-orange-200 text-xs font-extrabold px-3.5 py-2 rounded-xl transition flex items-center justify-center gap-1.5 whitespace-nowrap">
<i class="fa-solid fa-location-crosshairs"></i> Konumumu Ekle (GPS)
</button>
</div>
</div>
​<!-- MÜŞTERİ SİNEKLİK PANELİ -->
<div id="custReqPaneSineklik" class="space-y-4">
<div class="bg-white rounded-2xl border border-slate-200 p-4 md:p-5 space-y-4 shadow-xs">
<div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
<h2 class="text-xs font-black text-petrol-950 uppercase tracking-wide"><i class="fa-solid fa-ruler-combined text-emerald-600 mr-1.5"></i> Sineklik Ölçü & Model Seçimi</h2>
<button type="button" onclick="addCustReqSineklikRow()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs font-bold px-3 py-1.5 rounded-xl transition"><i class="fa-solid fa-plus mr-1"></i> Ölçü Ekle</button>
</div>
<div id="custReqSineklikRows" class="space-y-3.5"></div>
</div>
</div>
​<!-- MÜŞTERİ PLİSE PERDE PANELİ -->
<div id="custReqPaneCurtain" class="hidden space-y-4">
<div class="bg-white rounded-2xl border border-slate-200 p-4 md:p-5 space-y-4 shadow-xs">
<div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
<h2 class="text-xs font-black text-petrol-950 uppercase tracking-wide"><i class="fa-solid fa-bars-staggered text-violet-600 mr-1.5"></i> Plise Perde Kumaş & Ölçü Seçimi</h2>
<button type="button" onclick="addCustReqCurtainRow()" class="bg-violet-700 hover:bg-violet-800 text-white text-xs font-bold px-3 py-1.5 rounded-xl transition"><i class="fa-solid fa-plus mr-1"></i> Perde Ekle</button>
</div>
<div id="custReqCurtainRows" class="space-y-3.5"></div>
</div>
</div>
​<div class="bg-gradient-to-r from-amber-600 to-orange-600 text-white rounded-2xl p-5 shadow-lg flex flex-col sm:flex-row items-center justify-between gap-4">
<div>
<span class="block text-[10px] font-extrabold uppercase tracking-widest text-amber-100">Tahmini Sipariş Tutarı (Keşif Sonrası Netleşir)</span>
<div id="custReqEstimateRange" class="text-2xl md:text-3xl font-black tabular-nums mt-0.5">0.00 ₺</div>
</div>
<button type="button" onclick="submitCustomerRequest()" class="w-full sm:w-auto bg-white text-orange-700 hover:bg-amber-50 font-black px-6 py-3.5 rounded-xl shadow-md transition flex items-center justify-center gap-2 text-sm">
<i class="fa-solid fa-paper-plane"></i> Ön Sipariş / Keşif Talebi Gönder
</button>
</div>
</div>
</div>
​<!-- MÜŞTERİ SİPARİŞ TAKİP EKRANI (?takip=ORD-...) -->
<div id="orderTrackingOverlay" class="hidden fixed inset-0 z-[10001] auth-bg flex items-center justify-center p-4 overflow-y-auto no-print">
<div class="bg-white rounded-3xl w-full max-w-md shadow-2xl p-6 space-y-5 border border-petrol-400/30">
<div class="flex items-center justify-between border-b border-slate-100 pb-3">
<div>
<span class="text-[10px] font-extrabold uppercase tracking-widest text-petrol-600">FİX HOUSE SİPARİŞ TAKİBİ</span>
<h2 id="trackOrderIdTitle" class="font-black text-xl text-petrol-950">#ORD-000000</h2>
</div>
<button type="button" onclick="closeOrderTrackingOverlay()" class="text-slate-400 hover:text-slate-700 p-2 rounded-xl"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<div id="trackCustomerInfo" class="text-xs font-bold text-slate-600 bg-slate-50 p-3 rounded-xl border border-slate-200">Durum sorgulanıyor...</div>
<div id="trackStepsContainer" class="space-y-2.5"></div>
<button type="button" onclick="closeOrderTrackingOverlay()" class="w-full bg-petrol-800 hover:bg-petrol-900 text-white font-bold py-3 rounded-xl text-xs transition">Kapat</button>
</div>
</div>
​<!-- HATA BANNER -->
<div id="globalErrorBanner" class="hidden bg-red-600 text-white text-xs px-4 py-2 font-bold flex justify-between items-center z-[999] no-print shadow-md">
<div class="flex items-center gap-2"><i class="fa-solid fa-triangle-exclamation text-amber-300 text-sm"></i><span id="globalErrorMessage">Bir işlem hatası oluştu.</span></div>
<button onclick="dismissErrorBanner()" class="bg-red-800 hover:bg-red-900 text-white px-2.5 py-1 rounded-md text-[10px] transition">Kapat</button>
</div>
​<div id="appContainer" class="flex-1 min-h-0 flex flex-col md:flex-row w-full h-[100dvh] overflow-hidden bg-slate-100">
<!-- SIDEBAR -->
<aside class="hidden md:flex md:w-64 bg-petrol-950 text-white flex-col shadow-2xl z-30 flex-shrink-0 border-r border-petrol-900">
<div class="p-5 border-b border-petrol-900/90 flex justify-start items-center gap-3 relative overflow-hidden">
<div class="absolute -right-5 -top-5 text-petrol-800 opacity-30 transform rotate-12 pointer-events-none"><i class="fa-solid fa-layer-group text-7xl"></i></div>
<div class="flex items-center gap-3 relative z-10">
<div class="bg-gradient-to-br from-petrol-600 to-petrol-800 p-2.5 rounded-xl text-white font-bold text-lg shadow-lg border border-petrol-500/40">
<i class="fa-solid fa-ruler-combined"></i>
</div>
<div>
<h1 class="font-black text-lg tracking-wide text-white leading-tight">FİX HOUSE</h1>
<p class="text-[10px] text-petrol-300 font-bold tracking-widest uppercase">Atölye & Finans ERP</p>
</div>
</div>
</div>
​<div class="px-4 pt-4 pb-1">
<span class="text-[10px] font-bold uppercase tracking-widest text-petrol-400/80 px-2">Operasyon Modülleri</span>
</div>
​<nav id="navTabsContainer" class="flex flex-col py-2 space-y-1 overflow-y-auto no-scrollbar w-full flex-shrink-0">
<button onclick="switchTab('order')" id="tab-order" class="tab-btn active px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-pen-ruler w-5 text-center text-petrol-300"></i> Sipariş & Ölçü
</button>
<button onclick="switchTab('curtain')" id="tab-curtain" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-bars-staggered w-5 text-center text-violet-300"></i> Plise Perde
</button>
<button onclick="switchTab('cart')" id="tab-cart" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-cart-flatbed w-5 text-center text-emerald-400"></i> Sepet / Onay
<span id="cartCountBadge" class="bg-emerald-500 text-petrol-950 text-[10px] px-2 py-0.5 rounded-full font-black ml-auto hidden md:inline-block tabular-nums">0</span>
</button>
<button onclick="switchTab('archive')" id="tab-archive" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-box-archive w-5 text-center text-sky-400"></i> Üretim Arşivi
<span id="archiveCountBadge" class="bg-sky-400/20 text-sky-200 border border-sky-400/30 text-[10px] px-2 py-0.5 rounded-full font-black ml-auto hidden md:inline-block tabular-nums">0</span>
</button>
<button onclick="switchTab('ledger')" id="tab-ledger" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-address-book w-5 text-center text-amber-400"></i> Cari & Kâr Paneli
<span id="ledgerAlertBadge" class="bg-red-500 text-white text-[10px] px-1.5 py-0.5 rounded-full font-black ml-auto hidden">!</span>
</button>
<button onclick="switchTab('expenses')" id="tab-expenses" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-file-invoice-dollar w-5 text-center text-rose-400"></i> Gider & Fatura
<span id="expenseAlertBadge" class="bg-rose-500 text-white text-[10px] px-1.5 py-0.5 rounded-full font-black ml-auto hidden tabular-nums">0</span>
</button>
<button onclick="switchTab('consumption')" id="tab-consumption" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-chart-pie w-5 text-center text-teal-300"></i> Tüketim Analizi
</button>
<button onclick="switchTab('stock')" id="tab-stock" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-boxes-stacked w-5 text-center text-orange-300"></i> Stok & Depo
<span id="stockAlertBadge" class="bg-orange-500 text-white text-[10px] px-1.5 py-0.5 rounded-full font-black ml-auto hidden tabular-nums">0</span>
</button>
<button onclick="switchTab('secretary')" id="tab-secretary" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-robot w-5 text-center text-fuchsia-300"></i> AI Sekreter
<span id="secretaryBadge" class="bg-fuchsia-500 text-white text-[10px] px-1.5 py-0.5 rounded-full font-black ml-auto hidden tabular-nums">0</span>
</button>
<button onclick="switchTab('iplogs')" id="tab-iplogs" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-network-wired w-5 text-center text-cyan-300"></i> Bağlantı & IP
</button>
<button onclick="switchTab('settings')" id="tab-settings" class="tab-btn px-3.5 py-2.5 text-[13px] font-semibold flex items-center gap-3 whitespace-nowrap">
<i class="fa-solid fa-gears w-5 text-center text-petrol-300"></i> Parametreler & Paylar
</button>
</nav>
​<div class="p-4 mt-auto border-t border-petrol-900 bg-petrol-950/60">
<div class="bg-petrol-900/60 border border-petrol-800/80 rounded-xl p-3 text-center">
<p class="text-[10px] text-petrol-300 font-bold uppercase tracking-wider">Fix House Destek</p>
<p class="text-xs text-white font-bold mt-0.5 tabular-nums"><i class="fa-solid fa-phone text-petrol-400 mr-1 text-[10px]"></i>0533 443 32 23</p>
</div>
</div>
</aside>
​<!-- SAĞ İÇERİK ALANI -->
<div class="flex-1 flex flex-col relative overflow-hidden w-full">
<header class="bg-white/90 backdrop-blur-md border-b border-slate-200/80 px-4 md:px-6 py-3 flex justify-between items-center z-10 flex-shrink-0 shadow-xs">
<div class="flex items-center gap-2.5">
<div class="md:hidden bg-petrol-900 text-white p-1.5 rounded-lg text-xs"><i class="fa-solid fa-ruler-combined"></i></div>
<div>
<div id="activeSectionTitle" class="text-xs md:text-sm font-black text-petrol-950 flex items-center gap-2 uppercase tracking-wide">
<i class="fa-solid fa-pen-ruler text-petrol-600 hidden md:inline"></i> Sipariş & Ölçü Konfigürasyonu
</div>
</div>
</div>
<div class="flex items-center gap-2">
<div class="hidden xl:flex items-center gap-1.5 mr-1">
<button type="button" onclick="switchTab('cart')" id="topKpiCart" class="text-[11px] font-bold bg-emerald-50 text-emerald-800 border border-emerald-200 px-2.5 py-1 rounded-lg hover:bg-emerald-100 transition tabular-nums">Sepet: 0</button>
<button type="button" onclick="switchTab('archive'); if(!archiveMontajOnly) toggleArchiveMontajFilter();" id="topKpiMontaj" class="text-[11px] font-bold bg-sky-50 text-sky-800 border border-sky-200 px-2.5 py-1 rounded-lg hover:bg-sky-100 transition tabular-nums">Bugün Montaj: 0</button>
<button type="button" onclick="switchTab('stock')" id="topKpiStock" class="text-[11px] font-bold bg-orange-50 text-orange-800 border border-orange-200 px-2.5 py-1 rounded-lg hover:bg-orange-100 transition tabular-nums">Kritik Stok: 0</button>
</div>
<span id="userRoleBadge" class="hidden text-[10px] font-black uppercase px-2 py-1 rounded-lg bg-amber-100 text-amber-800 border border-amber-200">Usta Modu</span>
<button type="button" id="btnChangeOwnPass" onclick="openChangeOwnPasswordModal()" title="Şifremi Değiştir" class="hidden flex items-center gap-1 text-[11px] font-bold bg-amber-50 text-amber-800 px-2.5 py-1.5 rounded-lg border border-amber-200 hover:bg-amber-100 transition"><i class="fa-solid fa-key"></i><span class="hidden md:inline">Şifrem</span></button>
<button type="button" id="btnDarkModeToggle" onclick="toggleDarkMode()" title="Karanlık / Aydınlık Mod" class="flex items-center justify-center w-8 h-8 text-xs font-bold bg-slate-50 text-slate-700 rounded-lg border border-slate-200 hover:bg-slate-100 transition"><i class="fa-solid fa-moon"></i></button>
<button onclick="openCloudConfigModal()" class="flex items-center gap-2 text-[11px] font-bold bg-slate-50 text-slate-700 px-3 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-100 hover:border-slate-300 transition">
<span id="syncDot" class="w-2 h-2 rounded-full bg-slate-400 inline-block"></span>
<span id="syncText" class="hidden sm:inline-block">Bağlanıyor...</span>
</button>
<button onclick="forceManualSync()" title="Şimdi Eşitle" class="bg-petrol-50 hover:bg-petrol-100 text-petrol-800 border border-petrol-200/80 px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition flex items-center gap-1.5">
<i class="fa-solid fa-rotate text-petrol-600"></i> <span class="hidden lg:inline">Eşitle</span>
</button>
<button onclick="lockAppSession()" title="Ekranı Kilitle" class="bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200/80 px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition flex items-center gap-1">
<i class="fa-solid fa-lock"></i>
</button>
<span class="text-[11px] font-bold bg-slate-50 text-slate-600 px-3 py-1.5 rounded-lg border border-slate-200 hidden md:flex items-center gap-2 tabular-nums">
<i class="fa-regular fa-clock text-petrol-600"></i> <span id="clock">--.--.---- --:--:--</span>
</span>
</div>
</header>
​<main class="flex-1 min-h-0 overflow-y-auto p-3 pb-28 md:p-6 md:pb-8 space-y-5" id="mainScrollArea">
<!-- MODÜL 1: SİPARİŞ & ÖLÇÜ -->
<section id="sec-order" class="space-y-4 md:space-y-5 max-w-7xl mx-auto">
<!-- Müşteri Bilgileri -->
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-wrap items-center justify-between gap-2 mb-3.5 pb-2.5 border-b border-slate-100">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-petrol-50 text-petrol-700 flex items-center justify-center border border-petrol-100"><i class="fa-solid fa-user-tag text-xs"></i></span>
Müşteri Bilgileri
</h2>
<div class="flex items-center gap-2 w-full sm:w-auto">
<select id="sineklikExistingCustSelect" onchange="pickExistingCustomerForForm(this.value, 'sineklik')" class="flex-1 sm:w-56 border border-petrol-200 bg-petrol-50/60 rounded-xl px-2.5 py-1.5 text-xs font-bold text-petrol-900 outline-none">
<option value="">-- Kayıtlı Cariden Seç --</option>
</select>
<span class="text-[10px] text-rose-600 font-bold bg-rose-50 border border-rose-100 px-2.5 py-1 rounded-full whitespace-nowrap">* Zorunlu</span>
</div>
</div>
<div class="grid grid-cols-1 md:grid-cols-4 gap-3 relative">
<div class="relative">
<i class="fa-solid fa-user text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="custName" autocapitalize="words" autocomplete="name" oninput="debouncedSaveFormDraft()" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 focus:ring-2 focus:ring-petrol-500/15 font-semibold placeholder-slate-400 transition outline-none" placeholder="Müşteri Adı Soyadı *">
</div>
<div class="relative">
<i class="fa-solid fa-phone text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="tel" id="custPhone" autocomplete="tel" oninput="debouncedSaveFormDraft()" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 focus:ring-2 focus:ring-petrol-500/15 font-semibold placeholder-slate-400 transition outline-none tabular-nums" placeholder="Telefon Numarası *">
</div>
<div class="relative">
<i class="fa-solid fa-location-dot text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="custAddress" autocapitalize="sentences" oninput="debouncedSaveFormDraft()" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 focus:ring-2 focus:ring-petrol-500/15 font-semibold placeholder-slate-400 transition outline-none" placeholder="Teslimat / Montaj Adresi">
</div>
<div class="relative">
<i class="fa-solid fa-calendar-day text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="date" id="orderCustomDate" title="Sipariş Tarihi (Boş bırakılırsa bugünün tarihi alınır)" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 focus:ring-2 focus:ring-petrol-500/15 font-semibold text-slate-700 transition outline-none">
</div>
</div>
<div class="mt-3 flex flex-col sm:flex-row gap-2 items-stretch sm:items-center">
<div class="relative flex-1">
<i class="fa-solid fa-map-location-dot text-emerald-600 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="orderLocationUrl" oninput="debouncedSaveFormDraft()" placeholder="Müşteri WhatsApp Konum Linki veya Enlem, Boylam (Örn: https://maps.google.com/?q=...)" class="w-full pl-9 pr-3 py-2 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 text-xs font-semibold placeholder-slate-400 transition outline-none">
</div>
<button type="button" onclick="captureOrderLocation('order')" class="bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 text-xs font-bold px-3.5 py-2 rounded-xl transition flex items-center justify-center gap-1.5 whitespace-nowrap">
<i class="fa-solid fa-location-crosshairs"></i> Konum Ekle
</button>
</div>
</div>
​<!-- Ölçü Satırları -->
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex justify-between items-center mb-4 pb-2.5 border-b border-slate-100">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-petrol-50 text-petrol-700 flex items-center justify-center border border-petrol-100"><i class="fa-solid fa-ruler-combined text-xs"></i></span>
Ölçü & Ürün Konfigürasyonu
</h2>
<div class="flex items-center gap-2">
<button type="button" id="btnVoiceMeasure" onclick="startVoiceMeasurement()" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs px-3.5 py-2 rounded-xl font-bold transition flex items-center gap-1.5">
<i class="fa-solid fa-microphone"></i> <span id="voiceMeasureLabel">Sesli Ölçü</span>
</button>
<button onclick="addMeasureRow()" class="hidden md:flex bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition items-center gap-2 shadow-sm">
<i class="fa-solid fa-plus"></i> Yeni Satır
</button>
</div>
</div>
<div id="measureRowsContainer" class="space-y-4"></div>
<div class="flex justify-end mt-4 pt-4 border-t border-slate-100">
<button onclick="addMeasureRow()" class="w-full md:w-auto bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-5 py-2.5 rounded-xl font-bold transition flex items-center justify-center gap-2 shadow-sm">
<i class="fa-solid fa-plus"></i> Yeni Ölçü Satırı Ekle
</button>
</div>
</div>
​<!-- Satış Finansman & İşlemler -->
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 mb-4 pb-2.5 border-b border-slate-100 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-emerald-50 text-emerald-700 flex items-center justify-center border border-emerald-100"><i class="fa-solid fa-calculator text-xs"></i></span>
Satış Finansman & İşlemler
</h2>
<div class="grid grid-cols-1 md:grid-cols-4 gap-3.5 mb-5">
<div class="bg-slate-50/80 p-3.5 rounded-xl border border-slate-200">
<label class="block text-[10px] font-extrabold text-slate-500 mb-1.5 uppercase tracking-wider">Satış Tarifesi *</label>
<select id="salesTariff" onchange="debouncedCalculateGrandTotal()" class="w-full px-3 py-2 border border-slate-200 rounded-lg bg-white font-bold text-petrol-900 focus:ring-2 focus:ring-petrol-500/20 focus:border-petrol-500 outline-none">
<option value="">-- Tarife Seçiniz --</option>
<option value="montajli">Montajlı Satış</option>
<option value="perakende">Perakende Satış</option>
</select>
</div>
<div class="bg-slate-50/80 p-3.5 rounded-xl border border-slate-200">
<label class="block text-[10px] font-extrabold text-slate-500 mb-1.5 uppercase tracking-wider">Ekstra İşçilik (₺)</label>
<input type="number" id="extraLabor" value="0" min="0" oninput="debouncedCalculateGrandTotal()" class="w-full px-3 py-2 border border-slate-200 rounded-lg bg-white font-bold text-petrol-900 outline-none focus:ring-2 focus:ring-petrol-500/20 focus:border-petrol-500 tabular-nums">
</div>
<div class="bg-slate-50/80 p-3.5 rounded-xl border border-slate-200">
<label class="block text-[10px] font-extrabold text-slate-500 mb-1.5 uppercase tracking-wider">KDV Durumu</label>
<select id="kdvStatus" onchange="debouncedCalculateGrandTotal()" class="w-full px-3 py-2 border border-slate-200 rounded-lg bg-white font-bold text-petrol-900 outline-none focus:ring-2 focus:ring-petrol-500/20 focus:border-petrol-500">
<option value="haric">KDV Hariç</option>
<option value="dahil">KDV Dahil (+% Vergi)</option>
</select>
</div>
<div class="bg-gradient-to-br from-petrol-900 to-petrol-950 rounded-xl p-4 flex flex-col justify-center items-end shadow-lg border border-petrol-800 relative overflow-hidden">
<div class="absolute -left-3 -bottom-3 text-petrol-700/30 pointer-events-none"><i class="fa-solid fa-cash-register text-5xl"></i></div>
<div class="flex items-center justify-between w-full relative z-10 mb-0.5">
<button type="button" onclick="openSineklikTotalOverride()" class="text-[10px] bg-white/10 hover:bg-white/20 text-petrol-100 border border-white/15 px-2 py-0.5 rounded-lg font-bold transition"><i class="fa-solid fa-pen mr-1"></i>Tutar Değiştir</button>
<span class="text-[10px] text-petrol-300 font-bold tracking-widest uppercase">GENEL TOPLAM</span>
</div>
<div id="grandTotalDisplay" class="text-2xl font-black text-emerald-400 tracking-tight mt-0.5 relative z-10 tabular-nums">Tarife Seç</div>
<span id="estimatedCostDisplay" class="text-[10px] text-petrol-300/80 mt-1 relative z-10 font-semibold tabular-nums">Maliyet: 0.00 ₺</span>
</div>
</div>
<div class="flex flex-wrap gap-2 justify-end border-t border-slate-100 pt-4">
<button onclick="addOrderToCartAction()" class="w-full md:w-auto bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-5 py-2.5 rounded-xl font-bold transition shadow-sm shadow-emerald-600/20 flex items-center justify-center gap-2"><i class="fa-solid fa-cart-arrow-down text-sm"></i> Sepete / Teklife Ekle</button>
<button onclick="switchTab('consumption')" class="w-full md:w-auto bg-teal-600 hover:bg-teal-700 text-white text-xs px-4 py-2.5 rounded-xl font-bold transition shadow-sm flex items-center justify-center gap-1.5"><i class="fa-solid fa-chart-pie"></i> Tüketim Analizi</button>
<button onclick="copyCurrentQuoteSummary()" class="w-full md:w-auto bg-indigo-600 hover:bg-indigo-700 text-white text-xs px-4 py-2.5 rounded-xl font-bold transition shadow-sm flex items-center justify-center gap-1.5"><i class="fa-solid fa-share-nodes"></i> Teklif Paylaş / Kopyala</button>
<button onclick="safePrintAction('a4')" class="w-full md:w-auto bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2.5 rounded-xl font-bold transition shadow-sm flex items-center justify-center gap-1.5"><i class="fa-solid fa-file-pdf"></i> A4 Yazdır</button>
<button onclick="safePrintAction('zebra')" class="w-full md:w-auto bg-slate-100 hover:bg-slate-200 text-slate-800 border border-slate-200 text-xs px-4 py-2.5 rounded-xl font-bold transition flex items-center justify-center gap-1.5"><i class="fa-solid fa-barcode"></i> Zebra Etiket</button>
<button onclick="resetMeasureForm()" class="w-full md:w-auto bg-white hover:bg-rose-50 text-slate-600 hover:text-rose-700 border border-slate-200 hover:border-rose-200 text-xs px-4 py-2.5 rounded-xl font-bold transition flex items-center justify-center gap-1.5"><i class="fa-solid fa-rotate-right"></i> Temizle</button>
</div>
</div>
</section>
​<!-- MODÜL 1.5: PLİSE PERDE -->
<section id="sec-curtain" class="space-y-4 md:space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-wrap items-center justify-between gap-2 mb-3.5 pb-2.5 border-b border-slate-100">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-violet-50 text-violet-700 flex items-center justify-center border border-violet-100"><i class="fa-solid fa-user-tag text-xs"></i></span>
Plise Perde — Müşteri Bilgileri
</h2>
<div class="flex items-center gap-2 w-full sm:w-auto">
<select id="curtainExistingCustSelect" onchange="pickExistingCustomerForForm(this.value, 'curtain')" class="flex-1 sm:w-56 border border-violet-200 bg-violet-50/60 rounded-xl px-2.5 py-1.5 text-xs font-bold text-petrol-900 outline-none">
<option value="">-- Kayıtlı Cariden Seç --</option>
</select>
<span class="text-[10px] text-rose-600 font-bold bg-rose-50 border border-rose-100 px-2.5 py-1 rounded-full whitespace-nowrap">* Zorunlu</span>
</div>
</div>
<div class="grid grid-cols-1 md:grid-cols-4 gap-3">
<div class="relative">
<i class="fa-solid fa-user text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="curtCustName" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 font-semibold placeholder-slate-400 outline-none" placeholder="Müşteri Adı Soyadı *">
</div>
<div class="relative">
<i class="fa-solid fa-phone text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="tel" id="curtCustPhone" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 font-semibold placeholder-slate-400 outline-none tabular-nums" placeholder="Telefon Numarası *">
</div>
<div class="relative">
<i class="fa-solid fa-location-dot text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="curtCustAddress" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 font-semibold placeholder-slate-400 outline-none" placeholder="Teslimat / Montaj Adresi">
</div>
<div class="relative">
<i class="fa-solid fa-calendar-day text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="date" id="curtCustomDate" title="Sipariş Tarihi (Boş bırakılırsa bugünün tarihi alınır)" class="w-full pl-9 pr-3 py-2.5 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 font-semibold text-slate-700 outline-none">
</div>
</div>
<div class="mt-3 flex flex-col sm:flex-row gap-2 items-stretch sm:items-center">
<div class="relative flex-1">
<i class="fa-solid fa-map-location-dot text-violet-600 text-xs absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"></i>
<input type="text" id="curtLocationUrl" placeholder="Müşteri WhatsApp Konum Linki veya Enlem, Boylam" class="w-full pl-9 pr-3 py-2 border border-slate-200 rounded-xl bg-slate-50/70 focus:bg-white focus:border-petrol-500 text-xs font-semibold placeholder-slate-400 outline-none">
</div>
<button type="button" onclick="captureOrderLocation('curtain')" class="bg-violet-50 hover:bg-violet-100 text-violet-800 border border-violet-200 text-xs font-bold px-3.5 py-2 rounded-xl transition flex items-center justify-center gap-1.5 whitespace-nowrap">
<i class="fa-solid fa-location-crosshairs"></i> Konum Ekle
</button>
</div>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-wrap justify-between items-center gap-2 mb-4 pb-2.5 border-b border-slate-100">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-violet-50 text-violet-700 flex items-center justify-center border border-violet-100"><i class="fa-solid fa-bars-staggered text-xs"></i></span>
Plise Perde Ölçü & Kumaş Konfigürasyonu
</h2>
<div class="flex items-center gap-2">
<button type="button" id="btnCurtainVoiceMeasure" onclick="startCurtainVoiceMeasurement()" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs px-3.5 py-2 rounded-xl font-bold transition flex items-center gap-1.5">
<i class="fa-solid fa-microphone"></i> <span id="curtainVoiceLabel">Sesli Ölçü</span>
</button>
</div>
</div>
<div id="curtainRowsContainer" class="space-y-4"></div>
<div class="flex justify-end mt-4 pt-4 border-t border-slate-100">
<button type="button" onclick="addCurtainRow()" class="w-full md:w-auto bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-5 py-2.5 rounded-xl font-bold transition flex items-center justify-center gap-2 shadow-sm">
<i class="fa-solid fa-plus"></i> Yeni Perde Satırı Ekle
</button>
</div>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 mb-4 pb-2.5 border-b border-slate-100 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-emerald-50 text-emerald-700 flex items-center justify-center border border-emerald-100"><i class="fa-solid fa-calculator text-xs"></i></span>
Plise Perde Fiyatlandırma & İşlemler
</h2>
<div class="grid grid-cols-1 md:grid-cols-4 gap-3 mb-5">
<div class="bg-slate-50/80 p-3.5 rounded-xl border border-slate-200">
<label class="block text-[10px] font-extrabold text-slate-500 mb-1 uppercase">Ekstra İşçilik (₺)</label>
<input type="number" id="curtExtraLabor" value="0" min="0" oninput="calculateCurtainGrandTotal()" class="w-full px-2.5 py-2 border border-slate-200 rounded-lg bg-white font-bold text-petrol-900 outline-none tabular-nums">
</div>
<div class="bg-slate-50/80 p-3.5 rounded-xl border border-slate-200">
<label class="block text-[10px] font-extrabold text-slate-500 mb-1 uppercase">KDV Durumu</label>
<select id="curtKdvStatus" onchange="calculateCurtainGrandTotal()" class="w-full px-2.5 py-2 border border-slate-200 rounded-lg bg-white font-bold text-petrol-900 outline-none">
<option value="haric">KDV Hariç</option>
<option value="dahil">KDV Dahil (+% Vergi)</option>
</select>
</div>
<div class="bg-rose-50/70 p-3.5 rounded-xl border border-rose-200 flex flex-col justify-center">
<span class="text-[10px] text-rose-700 font-bold tracking-wider uppercase">TOPLAM MALİYET</span>
<div id="curtainTotalCostDisplay" class="text-lg font-black text-rose-800 mt-0.5 tabular-nums">0.00 ₺</div>
</div>
<div class="bg-gradient-to-br from-petrol-900 to-petrol-950 rounded-xl p-3.5 flex flex-col justify-center items-end shadow-lg border border-petrol-800">
<div class="flex items-center justify-between w-full mb-0.5">
<button type="button" onclick="openCurtainTotalOverride()" class="text-[10px] bg-white/10 hover:bg-white/20 text-petrol-100 border border-white/15 px-2 py-0.5 rounded-lg font-bold transition"><i class="fa-solid fa-pen mr-1"></i>Tutar Değiştir</button>
<span class="text-[10px] text-petrol-300 font-bold tracking-widest uppercase">PERAKENDE TOPLAM</span>
</div>
<div id="curtainGrandTotalDisplay" class="text-xl font-black text-emerald-400 tracking-tight mt-0.5 tabular-nums">0.00 ₺</div>
</div>
</div>
<div class="flex flex-wrap gap-2 justify-end border-t border-slate-100 pt-4">
<button onclick="addCurtainOrderToCart()" class="w-full md:w-auto bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-5 py-2.5 rounded-xl font-bold transition shadow-sm flex items-center justify-center gap-2"><i class="fa-solid fa-cart-arrow-down"></i> Sepete / Teklife Ekle</button>
<button onclick="copyCurtainQuoteSummary()" class="w-full md:w-auto bg-indigo-600 hover:bg-indigo-700 text-white text-xs px-4 py-2.5 rounded-xl font-bold transition shadow-sm flex items-center justify-center gap-1.5"><i class="fa-solid fa-share-nodes"></i> Teklif Paylaş / Kopyala</button>
<button onclick="printCurtainA4Direct()" class="w-full md:w-auto bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2.5 rounded-xl font-bold transition shadow-sm flex items-center justify-center gap-1.5"><i class="fa-solid fa-file-pdf"></i> A4 Yazdır</button>
<button onclick="resetCurtainForm()" class="w-full md:w-auto bg-white hover:bg-rose-50 text-slate-600 hover:text-rose-700 border border-slate-200 text-xs px-4 py-2.5 rounded-xl font-bold transition flex items-center justify-center gap-1.5"><i class="fa-solid fa-rotate-right"></i> Temizle</button>
</div>
</div>
</section>
​<!-- MODÜL 2: SEPET -->
<section id="sec-cart" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 border-b border-slate-100 pb-4 mb-4">
<div>
<h2 class="text-sm md:text-base font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-cart-flatbed text-emerald-500"></i> SEPET & TEKLİF YÖNETİMİ</h2>
<p class="text-xs text-slate-500 mt-0.5">A4 çıktısı alındığında sipariş otomatik olarak sepetten silinir, Cari Defter'e ve <b>Üretim Arşivi</b>'ne aktarılır.</p>
</div>
<div class="flex flex-wrap items-center gap-2">
<div class="flex items-center gap-1.5 text-xs bg-slate-50 px-2.5 py-1.5 rounded-xl border border-slate-200">
<span class="text-slate-500 font-bold">Tarih:</span>
<input type="date" id="cartFilterStartDate" onchange="renderCartUI()" class="border border-slate-200 rounded-lg px-2 py-1 bg-white text-[11px] font-bold">
<span class="text-slate-400">-</span>
<input type="date" id="cartFilterEndDate" onchange="renderCartUI()" class="border border-slate-200 rounded-lg px-2 py-1 bg-white text-[11px] font-bold">
<button onclick="clearCartDateFilter()" class="text-slate-400 hover:text-slate-700 px-1"><i class="fa-solid fa-xmark"></i></button>
</div>
<span class="text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-3 py-1.5 rounded-xl tabular-nums" id="cartSummaryBadge">0 Sipariş Bekliyor</span>
<button onclick="clearAllCart()" class="text-rose-600 hover:bg-rose-50 text-xs px-3 py-1.5 rounded-xl font-bold border border-rose-200/60 transition"><i class="fa-solid fa-trash-can mr-1"></i> Sepeti Temizle</button>
</div>
</div>
<div id="cartItemsContainer" class="space-y-4"></div>
</div>
</section>
​<!-- MODÜL 2.5: ÜRETİM ARŞİVİ -->
<section id="sec-archive" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-3 border-b border-slate-100 pb-4 mb-4">
<div>
<h2 class="text-sm md:text-base font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-box-archive text-sky-600"></i> ÜRETİM ARŞİVİ & GEÇMİŞ SİPARİŞLER</h2>
<p class="text-xs text-slate-500 mt-0.5">A4 çıktısı alınan siparişler sepetten silinerek burada kalıcı olarak saklanır.</p>
</div>
<div class="flex flex-wrap items-center gap-2 w-full lg:w-auto">
<div class="relative flex-1 sm:w-56">
<i class="fa-solid fa-magnifying-glass text-slate-400 text-xs absolute left-3 top-1/2 -translate-y-1/2"></i>
<input type="search" id="archiveSearchInput" oninput="renderArchiveUI()" placeholder="Müşteri, #ORD veya barkod..." class="pl-8 pr-3 py-1.5 text-xs border border-slate-200 rounded-xl bg-slate-50 focus:bg-white focus:border-petrol-500 outline-none w-full">
</div>
<button type="button" onclick="openBarcodeScannerModal()" class="bg-slate-800 hover:bg-slate-900 text-white text-xs px-3 py-1.5 rounded-xl font-bold transition flex items-center gap-1.5 whitespace-nowrap">
<i class="fa-solid fa-camera"></i> Barkod Tara
</button>
<button type="button" id="btnArchiveMontajFilter" onclick="toggleArchiveMontajFilter()" class="bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs px-3 py-1.5 rounded-xl font-bold transition flex items-center gap-1.5 whitespace-nowrap"><i class="fa-solid fa-calendar-check"></i> Montaj Takvimi</button>
<select id="archiveStatusFilter" onchange="renderArchiveUI()" class="border border-slate-200 rounded-xl px-2.5 py-1.5 bg-slate-50 text-xs font-bold text-slate-700 outline-none">
<option value="">Tüm Aşamalar</option>
<option value="Üretimde">Üretimde</option>
<option value="Montaja Hazır">Montaja Hazır</option>
<option value="Teslim Edildi">Teslim Edildi</option>
</select>
<div class="flex items-center gap-1 text-xs bg-slate-50 px-2 py-1 rounded-xl border border-slate-200">
<input type="date" id="archiveFilterStartDate" onchange="renderArchiveUI()" class="border border-slate-200 rounded-lg px-1.5 py-0.5 bg-white text-[11px] font-bold">
<span class="text-slate-400">-</span>
<input type="date" id="archiveFilterEndDate" onchange="renderArchiveUI()" class="border border-slate-200 rounded-lg px-1.5 py-0.5 bg-white text-[11px] font-bold">
<button onclick="clearArchiveDateFilter()" class="text-slate-400 hover:text-slate-700 px-1"><i class="fa-solid fa-xmark"></i></button>
</div>
<span class="text-xs font-bold bg-sky-50 text-sky-700 border border-sky-200 px-3 py-1.5 rounded-xl tabular-nums" id="archiveSummaryBadge">0 Kayıt</span>
</div>
</div>
<div id="archiveItemsContainer" class="space-y-4"></div>
</div>
</section>
​<!-- MODÜL 3: CARİ BORÇ DEFTERİ & FİNANS PANELİ -->
<section id="sec-ledger" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-gradient-to-br from-petrol-950 via-petrol-900 to-slate-900 text-white rounded-2xl p-4 md:p-6 shadow-xl border border-petrol-800 space-y-5">
<div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-3 border-b border-petrol-800/80 pb-4">
<div class="flex items-center gap-3">
<div class="bg-emerald-500/20 text-emerald-300 p-3 rounded-xl border border-emerald-400/30 text-xl"><i class="fa-solid fa-chart-line"></i></div>
<div>
<h3 class="font-black text-sm md:text-base tracking-wide text-white">FİNANSAL CİRO, MALİYET & NET KÂR ANALİZİ</h3>
<p class="text-[11px] text-petrol-300">Faturalanan sipariş cirosu, hammadde sarfiyatı ve kâr marjı özeti</p>
</div>
</div>
<div class="flex flex-wrap items-center gap-1.5 text-xs bg-petrol-900/70 p-1.5 rounded-xl border border-petrol-700/80">
<button onclick="setLedgerQuickDate('today')" class="px-3 py-1.5 rounded-lg text-[11px] font-bold bg-petrol-800 hover:bg-petrol-700 text-petrol-100 transition">Bugün</button>
<button onclick="setLedgerQuickDate('month')" class="px-3 py-1.5 rounded-lg text-[11px] font-bold bg-petrol-800 hover:bg-petrol-700 text-petrol-100 transition">Bu Ay</button>
<button onclick="setLedgerQuickDate('all')" class="px-3 py-1.5 rounded-lg text-[11px] font-bold bg-petrol-800 hover:bg-petrol-700 text-petrol-100 transition">Tümü</button>
<span class="text-petrol-600 mx-1 hidden sm:inline">|</span>
<input type="date" id="ledgerFilterStartDate" onchange="renderLedgerUI()" class="border border-petrol-700 rounded-lg px-2 py-1 bg-petrol-950 text-white text-[11px] font-bold outline-none">
<span class="text-petrol-400">-</span>
<input type="date" id="ledgerFilterEndDate" onchange="renderLedgerUI()" class="border border-petrol-700 rounded-lg px-2 py-1 bg-petrol-950 text-white text-[11px] font-bold outline-none">
<button onclick="clearLedgerDateFilter()" class="text-petrol-300 hover:text-white px-2 py-1"><i class="fa-solid fa-rotate-left"></i></button>
</div>
</div>
<div class="grid grid-cols-2 md:grid-cols-4 gap-3 text-left">
<div class="bg-white/5 backdrop-blur-sm p-4 rounded-xl border border-white/10">
<span class="block text-[10px] font-bold text-petrol-300 uppercase tracking-widest mb-1">Dönem Cirosu</span>
<b id="repTotalSalesRevenue" class="text-lg md:text-2xl font-black text-white tabular-nums">0.00 ₺</b>
</div>
<div class="bg-emerald-500/10 backdrop-blur-sm p-4 rounded-xl border border-emerald-400/25">
<span class="block text-[10px] font-bold text-emerald-300 uppercase tracking-widest mb-1">Kasaya Giren</span>
<b id="repTotalCollected" class="text-lg md:text-2xl font-black text-emerald-400 tabular-nums">0.00 ₺</b>
</div>
<div class="bg-rose-500/10 backdrop-blur-sm p-4 rounded-xl border border-rose-400/25">
<span class="block text-[10px] font-bold text-rose-300 uppercase tracking-widest mb-1">Hammadde Maliyeti</span>
<b id="repTotalMaterialCost" class="text-lg md:text-2xl font-black text-rose-300 tabular-nums">0.00 ₺</b>
</div>
<div class="bg-amber-500/10 backdrop-blur-sm p-4 rounded-xl border border-amber-400/30">
<span class="block text-[10px] font-bold text-amber-300 uppercase tracking-widest mb-1">Net Faaliyet Kârı</span>
<b id="repNetProfit" class="text-lg md:text-2xl font-black text-amber-300 tabular-nums">0.00 ₺</b>
<span id="repProfitMarginBadge" class="inline-block text-[10px] text-amber-200 font-bold mt-1 bg-amber-500/20 px-2 py-0.5 rounded-full">(Kâr: %0.0)</span>
</div>
</div>
<div class="bg-white/5 border border-white/10 rounded-xl p-3.5">
<div class="flex items-center justify-between mb-2">
<span class="text-[11px] font-bold text-petrol-200 uppercase tracking-wider"><i class="fa-solid fa-chart-column mr-1.5 text-emerald-400"></i>Finansal Özet Grafiği (Gelir, Maliyet & Gider)</span>
</div>
<div class="relative h-56 w-full">
<canvas id="financeOverviewChart"></canvas>
</div>
</div>
</div>
​<div id="ledgerOverdueBanner" class="p-3.5 bg-rose-50 border border-rose-200 rounded-xl flex items-center justify-between gap-2 text-xs text-rose-800 font-bold hidden shadow-xs">
<div class="flex items-center gap-2.5"><i class="fa-solid fa-triangle-exclamation text-rose-600 text-base"></i><span id="ledgerOverdueText">Vadesi gelen veya geciken müşteri ödemeleri var!</span></div>
<button type="button" id="btnOverdueBannerFilter" onclick="toggleOverdueLedgerFilter()" class="bg-rose-600 hover:bg-rose-700 active:scale-95 text-white text-[11px] px-3.5 py-1.5 rounded-full font-black transition shadow-xs whitespace-nowrap cursor-pointer">Ödeme Bekliyor</button>
</div>
​<div>
<div class="flex gap-2">
<button onclick="switchLedgerSubCategory('standard')" id="subtab-ledger-standard" class="py-2.5 px-5 font-black text-xs border border-b-0 border-slate-200 text-petrol-950 bg-white rounded-t-xl shadow-xs flex items-center gap-2"><i class="fa-solid fa-user text-petrol-600"></i> Standart Müşteriler</button>
<button onclick="switchLedgerSubCategory('bulk')" id="subtab-ledger-bulk" class="py-2.5 px-5 font-bold text-xs border border-b-0 border-transparent text-slate-500 hover:text-slate-800 hover:bg-white/60 rounded-t-xl transition flex items-center gap-2"><i class="fa-solid fa-truck-ramp-box text-amber-500"></i> Toplu Montaj / Şantiye <span id="bulkBadgeCount" class="bg-amber-100 text-amber-800 text-[10px] px-2 py-0.5 rounded-full font-black tabular-nums">0</span></button>
</div>
​<div class="bg-white rounded-b-2xl rounded-tr-2xl p-4 md:p-5 shadow-sm border border-slate-200 space-y-4">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 border-b border-slate-100 pb-3">
<div><h2 id="ledgerCategoryHeaderTitle" class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-address-book text-amber-500"></i> STANDART MÜŞTERİ CARİ HESAP DEFTERİ</h2></div>
<div class="flex flex-wrap gap-2 w-full md:w-auto">
<div class="relative w-full md:w-64">
<i class="fa-solid fa-magnifying-glass text-slate-400 text-xs absolute left-3 top-1/2 -translate-y-1/2"></i>
<input type="search" id="ledgerSearchInput" oninput="renderLedgerUI()" placeholder="İsim veya telefon ara..." class="pl-8 pr-3 py-2 text-xs border border-slate-200 rounded-xl bg-slate-50 focus:bg-white focus:border-petrol-500 outline-none w-full">
</div>
<button type="button" id="btnLedgerOverdueFilter" onclick="toggleOverdueLedgerFilter()" class="bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs px-3 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-clock"></i> Ödeme Bekleyenler</button>
<button onclick="exportLedgerExcel()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3.5 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-file-excel"></i> Excel</button>
<button onclick="openNewCustomerModal()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-user-plus"></i> Yeni Cari Kart</button>
</div>
</div>
<div class="overflow-x-auto border border-slate-200 rounded-xl">
<table class="w-full text-left text-xs min-w-[900px]">
<thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase tracking-wider border-b border-slate-200">
<tr><th class="p-3.5 w-20">Kod</th><th class="p-3.5">Müşteri / Cari</th><th class="p-3.5">Telefon & Konum</th><th class="p-3.5 text-center">Termin / Vade</th><th class="p-3.5 text-right">Toplam Borç</th><th class="p-3.5 text-right">Tahsilat</th><th class="p-3.5 text-right">Kalan Bakiye</th><th class="p-3.5 text-center">İşlemler</th></tr>
</thead>
<tbody id="ledgerTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
</table>
</div>
</div>
</div>
</section>
​<!-- MODÜL 3.5: İŞ YERİ GİDERLERİ & ŞAHSİ GİDERLER -->
<section id="sec-expenses" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="flex flex-wrap items-center justify-between gap-2 bg-white p-2 rounded-2xl border border-slate-200 shadow-xs">
<div class="flex flex-wrap gap-2">
<button type="button" onclick="switchExpenseSubTab('business')" id="subtab-exp-business" class="py-2 px-4 font-black text-xs bg-petrol-800 text-white rounded-xl shadow-xs transition flex items-center gap-2">
<i class="fa-solid fa-building"></i> İş Yeri Giderleri
</button>
<button type="button" onclick="switchExpenseSubTab('personal')" id="subtab-exp-personal" class="py-2 px-4 font-bold text-xs text-slate-600 hover:bg-slate-100 rounded-xl transition flex items-center gap-2">
<i class="fa-solid fa-user-shield text-indigo-500"></i> Şahsi Giderlerim
</button>
</div>
<span id="expenseSubTabHint" class="text-[11px] font-bold text-slate-500 px-2">İşletme kâr / zarar hesabına dahil edilir.</span>
</div>
​<div id="expenseAlertBanner" class="hidden p-4 bg-gradient-to-r from-rose-50 to-amber-50 border border-rose-200 rounded-2xl flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 shadow-xs">
<div class="flex items-center gap-3">
<div class="w-10 h-10 rounded-xl bg-rose-100 text-rose-600 flex items-center justify-center text-lg flex-shrink-0"><i class="fa-solid fa-bell"></i></div>
<div>
<div class="font-black text-rose-950 text-xs md:text-sm" id="expenseAlertTitle">Son Ödeme Tarihi Yaklaşan / Geciken Faturalar Var!</div>
<div class="text-[11px] text-rose-700 font-medium mt-0.5" id="expenseAlertSub">Lütfen bekleyen fatura ödemelerini kontrol ediniz.</div>
</div>
</div>
<button onclick="document.getElementById('expenseStatusFilter').value='urgent'; renderExpensesUI();" class="bg-rose-600 hover:bg-rose-700 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs whitespace-nowrap">Acil Olanları Göster</button>
</div>
​<div class="grid grid-cols-2 md:grid-cols-4 gap-3.5">
<div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-xs">
<span class="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1"><i class="fa-solid fa-wallet text-petrol-600 mr-1"></i> Toplam Gider (Dönem)</span>
<b id="expTotalAll" class="text-lg md:text-xl font-black text-slate-800 tabular-nums">0.00 ₺</b>
</div>
<div class="bg-emerald-50/70 p-4 rounded-2xl border border-emerald-200/80">
<span class="block text-[10px] font-bold text-emerald-700 uppercase tracking-wider mb-1"><i class="fa-solid fa-circle-check text-emerald-600 mr-1"></i> Ödenen Faturalar</span>
<b id="expTotalPaid" class="text-lg md:text-xl font-black text-emerald-800 tabular-nums">0.00 ₺</b>
</div>
<div class="bg-amber-50/70 p-4 rounded-2xl border border-amber-200/80">
<span class="block text-[10px] font-bold text-amber-700 uppercase tracking-wider mb-1"><i class="fa-solid fa-hourglass-half text-amber-600 mr-1"></i> Ödenecek (Bekleyen)</span>
<b id="expTotalPending" class="text-lg md:text-xl font-black text-amber-800 tabular-nums">0.00 ₺</b>
</div>
<div class="bg-rose-50/70 p-4 rounded-2xl border border-rose-200/80">
<span class="block text-[10px] font-bold text-rose-700 uppercase tracking-wider mb-1"><i class="fa-solid fa-triangle-exclamation text-rose-600 mr-1"></i> Acil / Geciken</span>
<b id="expTotalUrgent" class="text-lg md:text-xl font-black text-rose-800 tabular-nums">0 Adet</b>
</div>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 mb-4 pb-2.5 border-b border-slate-100 flex items-center gap-2 uppercase tracking-wide">
<span class="w-7 h-7 rounded-lg bg-rose-50 text-rose-600 flex items-center justify-center border border-rose-100"><i class="fa-solid fa-plus text-xs"></i></span>
Yeni Gider / Fatura Kaydı Ekle
</h2>
<form onsubmit="addExpenseAction(event)" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-6 gap-3 items-end">
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1">Kategori *</label>
<select id="expCategoryInput" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold text-slate-800 outline-none focus:border-petrol-500">
<option value="Elektrik">Elektrik Faturası</option>
<option value="Su">Su Faturası</option>
<option value="Doğalgaz">Doğalgaz</option>
<option value="İnternet / Telefon">İnternet / Telefon</option>
<option value="Atölye Kirası">Atölye Kirası</option>
<option value="Personel / Maaş">Personel / Maaş</option>
<option value="Malzeme / Tedarik">Malzeme / Tedarik</option>
<option value="Vergi / SGK">Vergi / SGK</option>
<option value="Yakıt / Araç">Yakıt / Araç</option>
<option value="Diğer">Diğer Gider</option>
</select>
</div>
<div class="lg:col-span-2">
<label class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1">Açıklama / Kurum *</label>
<input type="text" id="expTitleInput" required placeholder="Örn: Fırat EDAŞ Kasım Faturası" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 focus:bg-white font-semibold outline-none focus:border-petrol-500">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1">Tutar (₺) *</label>
<input type="number" id="expAmountInput" step="0.01" min="0.01" required placeholder="0.00" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 focus:bg-white font-black text-rose-700 outline-none focus:border-petrol-500 tabular-nums">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1">Son Ödeme Tarihi *</label>
<input type="date" id="expDueDateInput" required class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 focus:bg-white font-bold outline-none focus:border-petrol-500">
</div>
<div class="flex gap-2">
<select id="expStatusInput" class="w-full px-2.5 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold text-xs outline-none">
<option value="pending">Ödenmedi</option>
<option value="paid">Ödendi</option>
</select>
<button type="submit" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-sm whitespace-nowrap"><i class="fa-solid fa-plus mr-1"></i> Ekle</button>
</div>
</form>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-3 border-b border-slate-100 pb-3">
<h2 class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-file-invoice-dollar text-rose-500"></i> GİDER & FATURA LİSTESİ</h2>
<div class="flex flex-wrap gap-2 w-full lg:w-auto">
<div class="relative flex-1 sm:w-52">
<i class="fa-solid fa-magnifying-glass text-slate-400 text-xs absolute left-3 top-1/2 -translate-y-1/2"></i>
<input type="search" id="expenseSearchInput" oninput="renderExpensesUI()" placeholder="Gider veya kategori ara..." class="pl-8 pr-3 py-1.5 text-xs border border-slate-200 rounded-xl bg-slate-50 focus:bg-white outline-none w-full">
</div>
<select id="expenseStatusFilter" onchange="renderExpensesUI()" class="border border-slate-200 rounded-xl px-2.5 py-1.5 bg-slate-50 text-xs font-bold outline-none">
<option value="all">Tümü</option>
<option value="pending">Ödenmeyenler</option>
<option value="urgent">Vadesi Yaklaşan / Geciken</option>
<option value="paid">Ödenenler</option>
</select>
<button onclick="exportExpensesExcel()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3.5 py-1.5 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-file-excel"></i> Excel</button>
</div>
</div>
<div class="overflow-x-auto border border-slate-200 rounded-xl">
<table class="w-full text-left text-xs min-w-[780px] tabular-nums">
<thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase tracking-wider border-b border-slate-200">
<tr><th class="p-3.5">Kategori</th><th class="p-3.5">Açıklama / Fatura</th><th class="p-3.5 text-center">Son Ödeme Tarihi</th><th class="p-3.5 text-center">Hatırlatma / Durum</th><th class="p-3.5 text-right">Tutar</th><th class="p-3.5 text-center">İşlemler</th></tr>
</thead>
<tbody id="expensesTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
</table>
</div>
</div>
</section>
​<!-- MODÜL 4: TÜKETİM ANALİZİ -->
<section id="sec-consumption" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 border-b border-slate-100 pb-4 mb-5">
<div>
<h2 class="text-sm md:text-base font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-chart-pie text-teal-600"></i> MALZEME TÜKETİM & REÇETE ANALİZİ</h2>
<p class="text-xs text-slate-500 mt-0.5">Kaynak seçerek hammadde sarfiyatını ve toplam reçete maliyetini inceleyin.</p>
</div>
<div class="flex bg-slate-100 p-1 rounded-xl border border-slate-200 gap-1 text-xs">
<button onclick="switchConsumptionMode('active')" id="btnConsActive" class="px-3.5 py-1.5 rounded-lg font-bold bg-petrol-800 text-white shadow-xs transition">Anlık Ölçü Formu</button>
<button onclick="switchConsumptionMode('cart')" id="btnConsCart" class="px-3.5 py-1.5 rounded-lg font-bold text-slate-600 hover:text-slate-900 transition">Sepette Bekleyenler</button>
<button onclick="switchConsumptionMode('ledger')" id="btnConsLedger" class="px-3.5 py-1.5 rounded-lg font-bold text-slate-600 hover:text-slate-900 transition">Üretimi Yapılanlar (Cari)</button>
</div>
</div>
<div class="grid grid-cols-2 md:grid-cols-4 gap-3.5 mb-5">
<div class="bg-slate-50 p-4 rounded-xl border border-slate-200/80"><span class="block text-[10px] font-bold text-slate-500 uppercase tracking-wider mb-1"><i class="fa-solid fa-bars text-petrol-600 mr-1"></i> Alüminyum Profil</span><b id="conTotalProfileMeters" class="text-lg md:text-xl font-black text-slate-800 tabular-nums">0.00 m</b><span id="conTotalProfileBars" class="block text-[10px] text-petrol-700 font-bold mt-0.5 tabular-nums">(0 Boy 6m)</span></div>
<div class="bg-teal-50/70 p-4 rounded-xl border border-teal-200/70"><span class="block text-[10px] font-bold text-teal-700 uppercase tracking-wider mb-1"><i class="fa-solid fa-border-all text-teal-600 mr-1"></i> Toplam Tül</span><b id="conTotalMeshM2" class="text-lg md:text-xl font-black text-teal-900 tabular-nums">0.00 m²</b></div>
<div class="bg-amber-50/70 p-4 rounded-xl border border-amber-200/70"><span class="block text-[10px] font-bold text-amber-700 uppercase tracking-wider mb-1"><i class="fa-solid fa-ring text-amber-600 mr-1"></i> Plise İpi</span><b id="conTotalCordMeters" class="text-lg md:text-xl font-black text-amber-900 tabular-nums">0.00 m</b></div>
<div class="bg-emerald-50/70 p-4 rounded-xl border border-emerald-200/70"><span class="block text-[10px] font-bold text-emerald-700 uppercase tracking-wider mb-1"><i class="fa-solid fa-coins text-emerald-600 mr-1"></i> Reçete Maliyeti</span><b id="conTotalCostEstimate" class="text-lg md:text-xl font-black text-emerald-900 tabular-nums">0.00 ₺</b></div>
</div>
<div class="border border-slate-200 rounded-xl overflow-hidden bg-white">
<table class="w-full text-left text-xs">
<thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase tracking-wider border-b border-slate-200">
<tr><th class="p-3.5">Malzeme Grubu / Kalem</th><th class="p-3.5 text-center">Birim</th><th class="p-3.5 text-center">Hesaplanan Sarfiyat</th><th class="p-3.5 text-right">Birim Maliyet</th><th class="p-3.5 text-right">Toplam Tutar</th></tr>
</thead>
<tbody id="consumptionTableBody" class="divide-y divide-slate-100 font-medium tabular-nums"></tbody>
</table>
</div>
</div>
</section>
​<!-- MODÜL 5: PARAMETRELER, PAYLAR & REÇETELER -->
<section id="sec-settings" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-gradient-to-r from-petrol-900 to-petrol-950 text-white rounded-2xl p-4 md:p-5 shadow-md flex flex-col md:flex-row justify-between items-center gap-3 border border-petrol-800">
<div class="flex items-center gap-3">
<div class="bg-petrol-800 p-2.5 rounded-xl text-amber-300 text-lg border border-petrol-700"><i class="fa-solid fa-floppy-disk"></i></div>
<div><h3 class="font-bold text-sm">Parametre, Şablon & Reçete Yönetimi</h3><p class="text-xs text-petrol-200">Fiyat, reçete maliyeti, WhatsApp metinleri ve kesim paylarını yönetin.</p></div>
</div>
<div class="flex flex-wrap gap-2 w-full md:w-auto">
<button onclick="openCloudConfigModal()" class="bg-blue-600 hover:bg-blue-500 text-white text-[11px] px-4 py-2.5 rounded-xl font-bold transition shadow-xs flex items-center justify-center gap-1.5"><i class="fa-solid fa-cloud"></i> Bulut & E-Tablo</button>
<button onclick="emergencyRestoreSettings()" class="bg-amber-600 hover:bg-amber-700 text-white px-4 py-2.5 rounded-xl font-bold text-xs transition shadow-xs flex items-center justify-center gap-1.5"><i class="fa-solid fa-screwdriver-wrench"></i> Varsayılanları Doldur</button>
<button onclick="saveAllSettingsMaster()" id="btnSaveAllTop" class="bg-emerald-500 hover:bg-emerald-400 text-petrol-950 px-5 py-2.5 rounded-xl font-black text-xs transition shadow-xs flex items-center justify-center gap-1.5"><i class="fa-solid fa-check-double text-sm"></i> Tümünü Kaydet</button>
</div>
</div>
​<!-- AYARLAR ALT SEKMELERİ -->
<div class="flex flex-wrap gap-2 bg-white p-2 rounded-2xl border border-slate-200 shadow-xs">
<button type="button" onclick="switchSettingsSubTab('sineklik')" id="settab-sineklik" class="px-3.5 py-2 rounded-xl text-xs font-black bg-petrol-800 text-white shadow-xs transition flex items-center gap-1.5"><i class="fa-solid fa-ruler-combined"></i> Sineklik & Kesim</button>
<button type="button" onclick="switchSettingsSubTab('curtain')" id="settab-curtain" class="px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition flex items-center gap-1.5"><i class="fa-solid fa-bars-staggered text-violet-600"></i> Plise Perde & Renk Görselleri</button>
<button type="button" onclick="switchSettingsSubTab('portal')" id="settab-portal" class="px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition flex items-center gap-1.5"><i class="fa-solid fa-store text-orange-500"></i> Müşteri, Bayi & Zam</button>
<button type="button" onclick="switchSettingsSubTab('users')" id="settab-users" class="px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition flex items-center gap-1.5"><i class="fa-solid fa-users-gear text-amber-600"></i> Kullanıcılar & Yetkiler</button>
<button type="button" onclick="switchSettingsSubTab('system')" id="settab-system" class="px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition flex items-center gap-1.5"><i class="fa-solid fa-database text-emerald-600"></i> Sekreter, Şablon & Yedek</button>
</div>
​<div id="setpane-sineklik" class="space-y-5">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-slate-100 pb-3 mb-4 gap-2">
<h2 class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-tags text-petrol-600"></i> FİYATLANDIRMA & KDV PARAMETRELERİ</h2>
<button onclick="savePricingParamsOnly()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-floppy-disk text-amber-300"></i> Fiyatları Kaydet</button>
</div>
<div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-2">
<div><label class="block text-[11px] font-bold text-slate-500 mb-1.5 uppercase tracking-wide">Montajlı m² (₺)</label><input type="number" id="settingMontajPrice" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold focus:bg-white focus:border-petrol-500 outline-none transition tabular-nums"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1.5 uppercase tracking-wide">Perakende m² (₺)</label><input type="number" id="settingPerakendePrice" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold focus:bg-white focus:border-petrol-500 outline-none transition tabular-nums"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1.5 uppercase tracking-wide">KDV Oranı (%)</label><input type="number" id="settingKdvRate" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold text-center focus:bg-white focus:border-petrol-500 outline-none transition tabular-nums"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1.5 uppercase tracking-wide">Min m² Barajı</label><input type="number" id="settingMinM2" step="0.1" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold text-center focus:bg-white focus:border-petrol-500 outline-none transition tabular-nums"></div>
</div>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-slate-100 pb-3 gap-2">
<h2 class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-sliders text-petrol-600"></i> DİNAMİK PROFİL & TÜL KESİM PAYLARI (CM)</h2>
<button onclick="saveCuttingParamsOnly()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-floppy-disk text-amber-300"></i> Kesim Paylarını Kaydet</button>
</div>
<div class="grid grid-cols-1 md:grid-cols-2 gap-4">
<div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
<h3 class="text-xs font-black text-petrol-900 uppercase tracking-wider mb-3">Plise Sineklik (Dış Ölçü)</h3>
<div class="grid grid-cols-2 gap-2.5 text-xs">
<div><label class="block font-bold text-slate-500 mb-1">Taç (EN - x)</label><input type="number" step="0.1" id="cut_plise_dis_tac" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Dikme (BOY - x)</label><input type="number" step="0.1" id="cut_plise_dis_dikme" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Kanat (x - pay)</label><input type="number" step="0.1" id="cut_plise_dis_kanat" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Tül (x - pay)</label><input type="number" step="0.1" id="cut_plise_dis_tul" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
</div>
</div>
<div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
<h3 class="text-xs font-black text-petrol-900 uppercase tracking-wider mb-3">Plise Sineklik (İç Ölçü)</h3>
<div class="grid grid-cols-2 gap-2.5 text-xs">
<div><label class="block font-bold text-slate-500 mb-1">Taç (EN + x)</label><input type="number" step="0.1" id="cut_plise_ic_tac" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Dikme (BOY + x)</label><input type="number" step="0.1" id="cut_plise_ic_dikme" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Kanat (x - pay)</label><input type="number" step="0.1" id="cut_plise_ic_kanat" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Tül (x + pay)</label><input type="number" step="0.1" id="cut_plise_ic_tul" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
</div>
</div>
<div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
<h3 class="text-xs font-black text-petrol-900 uppercase tracking-wider mb-3">Menteşeli (Dış Ölçü)</h3>
<div class="grid grid-cols-2 gap-2.5 text-xs">
<div><label class="block font-bold text-slate-500 mb-1">Taç Payı (EN - x)</label><input type="number" step="0.1" id="cut_mentese_dis_tac" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Dikme Payı (BOY - x)</label><input type="number" step="0.1" id="cut_mentese_dis_dikme" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Kanat Payı (BOY - x)</label><input type="number" step="0.1" id="cut_mentese_dis_kanat" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Tül Payı (BOY - x)</label><input type="number" step="0.1" id="cut_mentese_dis_tul" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
</div>
</div>
<div class="p-4 bg-slate-50 rounded-xl border border-slate-200">
<h3 class="text-xs font-black text-petrol-900 uppercase tracking-wider mb-3">Menteşeli (İç Ölçü)</h3>
<div class="grid grid-cols-2 gap-2.5 text-xs">
<div><label class="block font-bold text-slate-500 mb-1">Taç Payı (EN + x)</label><input type="number" step="0.1" id="cut_mentese_ic_tac" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Dikme Payı (BOY + x)</label><input type="number" step="0.1" id="cut_mentese_ic_dikme" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Kanat Payı (BOY - x)</label><input type="number" step="0.1" id="cut_mentese_ic_kanat" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
<div><label class="block font-bold text-slate-500 mb-1">Tül Payı (BOY + x)</label><input type="number" step="0.1" id="cut_mentese_ic_tul" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 font-bold tabular-nums"></div>
</div>
</div>
</div>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-slate-100 pb-3 gap-3">
<div><h2 class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-boxes-packing text-petrol-600"></i> AKSESUAR & REÇETE BİRİM MALİYETLERİ</h2><p class="text-xs text-slate-500 mt-0.5">Sistem imalatında harcanan hammadde ve aksesuarların birim maliyetleri.</p></div>
<div class="flex flex-wrap gap-2 w-full md:w-auto">
<button onclick="addNewProductGroupPrompt()" class="bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 text-[11px] px-3 py-2 rounded-xl font-bold transition flex items-center justify-center gap-1.5"><i class="fa-solid fa-folder-plus"></i> Grup Ekle</button>
<button onclick="resetRecipesToDefaultPrompt()" class="bg-slate-200 text-slate-700 hover:bg-slate-300 text-[11px] px-3 py-2 rounded-xl font-bold transition flex items-center justify-center gap-1.5"><i class="fa-solid fa-rotate-left"></i> Sıfırla</button>
<button onclick="saveProductRecipesManual()" class="bg-emerald-600 text-white hover:bg-emerald-700 text-[11px] px-4 py-2 rounded-xl font-bold transition flex items-center justify-center gap-1.5 shadow-xs"><i class="fa-solid fa-floppy-disk"></i> Reçeteleri Kaydet</button>
</div>
</div>
<div id="productRecipesContainer" class="space-y-4"></div>
</div>
​</div>
<div id="setpane-curtain" class="hidden space-y-5">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-5">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-slate-100 pb-3 gap-3">
<div>
<h2 class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-bars-staggered text-violet-600"></i> PLİSE PERDE KUMAŞ, RENK & FİYAT AYARLARI</h2>
<p class="text-xs text-slate-500 mt-0.5">Burada tanımladığınız kumaşlar, renkler ve mekanizmalar Plise Perde ölçü sekmesinde doğrudan listelenir.</p>
</div>
<button onclick="saveCurtainSettings()" class="bg-violet-700 hover:bg-violet-800 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-floppy-disk"></i> Perde Ayarlarını Kaydet</button>
</div>
​<div class="grid grid-cols-1 md:grid-cols-5 gap-3 bg-violet-50/50 p-4 rounded-xl border border-violet-100">
<div>
<label class="block text-[10px] font-bold text-slate-600 mb-1 uppercase">Sabit Maliyet (₺/m²)</label>
<input type="number" id="settingCurtainFixedM2" step="1" min="0" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-white font-black text-petrol-900 outline-none tabular-nums">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-600 mb-1 uppercase">Perakende Çarpanı</label>
<input type="number" id="settingCurtainRetailMult" step="0.1" min="1" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-white font-black text-emerald-700 outline-none tabular-nums">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-600 mb-1 uppercase">Pile Genişliği (mm)</label>
<input type="number" id="settingCurtainPleatMm" step="1" min="10" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-white font-black text-petrol-900 outline-none tabular-nums">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-600 mb-1 uppercase">Kenar Delik Payı (cm)</label>
<input type="number" id="settingCurtainEdgeMargin" step="0.5" min="1" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-white font-black text-petrol-900 outline-none tabular-nums">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-600 mb-1 uppercase">Maks. Delik Arası (cm)</label>
<input type="number" id="settingCurtainMaxHoleSpace" step="1" min="15" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-white font-black text-petrol-900 outline-none tabular-nums">
</div>
</div>
​<div class="grid grid-cols-1 lg:grid-cols-3 gap-4">
<div class="lg:col-span-2 bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
<div class="flex justify-between items-center border-b border-slate-200 pb-2">
<div>
<h3 class="text-xs font-black text-petrol-950 uppercase">Kumaş Çeşitleri & Kumaşa Özel Renkler (₺/m²)</h3>
<p class="text-[10px] text-slate-500 mt-0.5">Her kumaş çeşidinin altına o kumaşa ait renkleri ekleyebilirsiniz.</p>
</div>
<button onclick="addCurtainFabricPrompt()" class="bg-violet-700 hover:bg-violet-800 text-white text-[11px] px-3 py-1.5 rounded-lg font-bold">+ Kumaş Ekle</button>
</div>
<div id="curtainFabricsSettingsList" class="grid grid-cols-1 md:grid-cols-2 gap-3 text-xs"></div>
</div>
<div class="space-y-4">
<div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
<div class="flex justify-between items-center border-b border-slate-200 pb-2">
<h3 class="text-xs font-black text-petrol-950 uppercase">Kasa Renkleri (Profil)</h3>
<button onclick="addCurtainColorPrompt()" class="bg-white hover:bg-slate-100 border border-slate-200 text-[11px] px-2.5 py-1 rounded-lg font-bold">+ Ekle</button>
</div>
<div id="curtainColorsSettingsList" class="flex flex-wrap gap-2 text-xs"></div>
</div>
<div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
<div class="flex justify-between items-center border-b border-slate-200 pb-2">
<h3 class="text-xs font-black text-petrol-950 uppercase">Montaj Türleri (+₺/Adet)</h3>
<button onclick="addCurtainMountPrompt()" class="bg-white hover:bg-slate-100 border border-slate-200 text-[11px] px-2.5 py-1 rounded-lg font-bold">+ Ekle</button>
</div>
<div id="curtainMountsSettingsList" class="space-y-2 text-xs"></div>
</div>
<div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-3">
<div class="flex justify-between items-center border-b border-slate-200 pb-2">
<h3 class="text-xs font-black text-petrol-950 uppercase">Mekanizmalar (+₺/Adet)</h3>
<button onclick="addCurtainMechPrompt()" class="bg-white hover:bg-slate-100 border border-slate-200 text-[11px] px-2.5 py-1 rounded-lg font-bold">+ Ekle</button>
</div>
<div id="curtainMechsSettingsList" class="space-y-2 text-xs"></div>
</div>
</div>
</div>
</div>
​</div>
<div id="setpane-portal" class="hidden space-y-5">
<!-- MÜŞTERİ ÖN BİLGİ FİYATLARI, GÖRSELLER & AI SEKRETER AYARLARI -->
<div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-3">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-2.5 flex items-center gap-2 uppercase"><i class="fa-solid fa-tags text-orange-500"></i> Müşteri Ön Bilgi Fiyatları & Sineklik Görselleri</h2>
<p class="text-[11px] text-slate-500">Buradaki fiyat ve görseller <b>yalnızca Müşteri Sipariş & Ön Bilgi</b> ekranında görünür.</p>
<div class="grid grid-cols-2 gap-2.5 text-xs">
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Müşteri Sineklik (₺/m²)</label>
<input type="number" id="settingCustSineklikM2" step="1" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-black text-petrol-900 outline-none">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Müşteri Perde Çarpanı</label>
<input type="number" id="settingCustCurtainMult" step="0.1" placeholder="Varsayılan Perakende" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-black text-petrol-900 outline-none">
</div>
</div>
<div class="grid grid-cols-2 gap-2.5 pt-1">
<div class="bg-slate-50 p-2.5 rounded-xl border border-slate-200 space-y-1.5 text-center">
<div class="text-[11px] font-black text-petrol-950">Plise Sineklik Görseli</div>
<div id="custImgPlisePreview" class="h-16 flex items-center justify-center bg-white rounded-lg border border-slate-200 overflow-hidden text-[10px] text-slate-400">Görsel Yok</div>
<div class="flex gap-1 justify-center">
<label class="bg-petrol-800 hover:bg-petrol-900 text-white text-[10px] px-2.5 py-1 rounded-lg font-bold cursor-pointer">Görsel Seç<input type="file" accept="image/*" class="hidden" onchange="uploadProductImage('plise', this)"></label>
<button type="button" onclick="removeProductImage('plise')" class="bg-rose-50 text-rose-600 text-[10px] px-2 py-1 rounded-lg font-bold">Sil</button>
</div>
</div>
<div class="bg-slate-50 p-2.5 rounded-xl border border-slate-200 space-y-1.5 text-center">
<div class="text-[11px] font-black text-petrol-950">Menteşeli Görseli</div>
<div id="custImgMenteseliPreview" class="h-16 flex items-center justify-center bg-white rounded-lg border border-slate-200 overflow-hidden text-[10px] text-slate-400">Görsel Yok</div>
<div class="flex gap-1 justify-center">
<label class="bg-petrol-800 hover:bg-petrol-900 text-white text-[10px] px-2.5 py-1 rounded-lg font-bold cursor-pointer">Görsel Seç<input type="file" accept="image/*" class="hidden" onchange="uploadProductImage('menteseli', this)"></label>
<button type="button" onclick="removeProductImage('menteseli')" class="bg-rose-50 text-rose-600 text-[10px] px-2 py-1 rounded-lg font-bold">Sil</button>
</div>
</div>
</div>
<div class="pt-1 border-t border-slate-100">
<div class="text-[10px] font-extrabold text-slate-500 uppercase mb-2">Sineklik Profil Renk Görselleri (Müşteri Ekranı)</div>
<div class="grid grid-cols-3 gap-2">
<div class="bg-slate-50 p-2 rounded-xl border border-slate-200 space-y-1.5 text-center">
<div class="text-[11px] font-black text-petrol-950">Beyaz Profil</div>
<div id="custImgSinProf_Beyaz" class="h-12 flex items-center justify-center bg-white rounded-lg border border-slate-200 overflow-hidden text-[10px] text-slate-400">Görsel Yok</div>
<div class="flex gap-1 justify-center">
<label class="bg-petrol-800 hover:bg-petrol-900 text-white text-[10px] px-2 py-1 rounded-lg font-bold cursor-pointer">Seç<input type="file" accept="image/*" class="hidden" onchange="uploadSineklikProfileImage('Beyaz', this)"></label>
<button type="button" onclick="removeSineklikProfileImage('Beyaz')" class="bg-rose-50 text-rose-600 text-[10px] px-1.5 py-1 rounded-lg font-bold">Sil</button>
</div>
</div>
<div class="bg-slate-50 p-2 rounded-xl border border-slate-200 space-y-1.5 text-center">
<div class="text-[11px] font-black text-petrol-950">Antrasit Profil</div>
<div id="custImgSinProf_Antrasit" class="h-12 flex items-center justify-center bg-white rounded-lg border border-slate-200 overflow-hidden text-[10px] text-slate-400">Görsel Yok</div>
<div class="flex gap-1 justify-center">
<label class="bg-petrol-800 hover:bg-petrol-900 text-white text-[10px] px-2 py-1 rounded-lg font-bold cursor-pointer">Seç<input type="file" accept="image/*" class="hidden" onchange="uploadSineklikProfileImage('Antrasit', this)"></label>
<button type="button" onclick="removeSineklikProfileImage('Antrasit')" class="bg-rose-50 text-rose-600 text-[10px] px-1.5 py-1 rounded-lg font-bold">Sil</button>
</div>
</div>
<div class="bg-slate-50 p-2 rounded-xl border border-slate-200 space-y-1.5 text-center">
<div class="text-[11px] font-black text-petrol-950">Kahverengi Profil</div>
<div id="custImgSinProf_Kahverengi" class="h-12 flex items-center justify-center bg-white rounded-lg border border-slate-200 overflow-hidden text-[10px] text-slate-400">Görsel Yok</div>
<div class="flex gap-1 justify-center">
<label class="bg-petrol-800 hover:bg-petrol-900 text-white text-[10px] px-2 py-1 rounded-lg font-bold cursor-pointer">Seç<input type="file" accept="image/*" class="hidden" onchange="uploadSineklikProfileImage('Kahverengi', this)"></label>
<button type="button" onclick="removeSineklikProfileImage('Kahverengi')" class="bg-rose-50 text-rose-600 text-[10px] px-1.5 py-1 rounded-lg font-bold">Sil</button>
</div>
</div>
</div>
</div>
<button type="button" onclick="saveCustomerPortalSettings()" class="w-full bg-orange-600 hover:bg-orange-700 text-white text-xs py-2 rounded-xl font-bold transition">Müşteri Fiyat & Görsellerini Kaydet</button>
</div>
​<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-3">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-2.5 flex items-center gap-2 uppercase"><i class="fa-solid fa-robot text-fuchsia-600"></i> AI Sekreter & Google Yorum Ayarları</h2>
<div class="space-y-2.5 text-xs">
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Google İşletme Değerlendirme Linki</label>
<input type="url" id="settingGoogleReviewUrl" placeholder="https://g.page/r/.../review" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-semibold outline-none">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Sekreter Karşılama / İmza Notu</label>
<input type="text" id="settingSecretaryGreeting" placeholder="Fix House Elazığ • Kaliteli ve Hızlı Çözüm" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-semibold outline-none">
</div>
<div>
<label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">WhatsApp Cloud API / Webhook URL (Opsiyonel 7/24 Otomasyon)</label>
<input type="url" id="settingWhatsappWebhookUrl" placeholder="https://..." class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-semibold outline-none">
</div>
</div>
<button type="button" onclick="saveSecretarySettings()" class="w-full bg-fuchsia-700 hover:bg-fuchsia-800 text-white text-xs py-2 rounded-xl font-bold transition">Sekreter & Google Linkini Kaydet</button>
</div>
</div>
​<!-- YETKİ & TOPLU FİYAT SİHİRBAZI -->
<div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-3">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-2.5 flex items-center gap-2 uppercase"><i class="fa-solid fa-user-lock text-amber-600"></i> Atölye / Usta Rolü PIN Ayarı</h2>
<p class="text-[11px] text-slate-500">Usta PIN'i tanımlarsanız, bu PIN ile giriş yapanlar sadece <b>Ölçü, Perde, Sepet, Arşiv ve Stok</b> ekranlarını görür; Cari, Kâr ve Giderler gizlenir.</p>
<div class="flex gap-2">
<input type="text" id="settingWorkshopPin" inputmode="numeric" placeholder="Boş = Devre Dışı (Örn: 1111)" class="flex-1 px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold text-sm outline-none focus:border-petrol-500">
<button type="button" onclick="saveWorkshopPinSetting()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition">Kaydet</button>
</div>
</div>
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-3">
<h2 class="text-xs md:text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-2.5 flex items-center gap-2 uppercase"><i class="fa-solid fa-percent text-emerald-600"></i> Toplu Zam / İndirim Sihirbazı</h2>
<div class="flex flex-wrap gap-2">
<select id="bulkPriceTarget" class="flex-1 min-w-[140px] px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold text-xs outline-none">
<option value="sineklik">Sineklik Satış Fiyatları</option>
<option value="curtain">Plise Perde Kumaşları</option>
<option value="accessories">Reçete / Aksesuar Maliyetleri</option>
</select>
<input type="number" id="bulkPricePercent" step="0.5" placeholder="% (Örn: 10 veya -5)" class="w-32 px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-black text-xs text-center outline-none">
<button type="button" onclick="applyBulkPriceAdjustment()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-4 py-2 rounded-xl font-bold transition">Uygula</button>
</div>
<div id="priceHistoryList" class="text-[10px] text-slate-500 space-y-1 max-h-20 overflow-y-auto"></div>
</div>
</div>
​</div>
<div id="setpane-users" class="hidden space-y-5">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<h2 class="text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-3 flex items-center gap-2"><i class="fa-solid fa-user-plus text-petrol-600"></i> YETKİLİ KULLANICI OLUŞTUR (E-POSTA & ŞİFRE)</h2>
<form onsubmit="addAuthorizedUserAction(event)" class="space-y-4 text-xs">
<div class="grid grid-cols-1 md:grid-cols-3 gap-3">
<div><label class="block font-bold text-slate-500 mb-1">Ad Soyad *</label><input type="text" id="newAuthUserName" required placeholder="Örn: Ahmet Usta" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold outline-none"></div>
<div><label class="block font-bold text-slate-500 mb-1">E-posta Adresi *</label><input type="email" id="newAuthUserEmail" required placeholder="ahmet@fixhouse.com" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold outline-none"></div>
<div><label class="block font-bold text-slate-500 mb-1">Giriş Şifresi *</label><input type="text" id="newAuthUserPass" required minlength="4" placeholder="En az 4 karakter" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold outline-none"></div>
</div>
<div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-2">
<div class="font-extrabold text-petrol-950 text-[11px] uppercase">Görebileceği Sekmeler</div>
<div class="grid grid-cols-2 sm:grid-cols-5 gap-2">
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="order" checked> Ölçü</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="curtain" checked> Plise Perde</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="cart" checked> Sepet</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="archive" checked> Arşiv</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="stock" checked> Stok</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="consumption"> Tüketim</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="ledger"> Cari & Kâr</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="expenses"> Giderler</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="secretary"> AI Sekreter</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="settings"> Ayarlar</label>
<label class="flex items-center gap-1.5 font-bold cursor-pointer"><input type="checkbox" class="auth-tab-cb accent-petrol-700" value="iplogs"> Bağlantı & IP</label>
</div>
</div>
<div class="flex flex-wrap items-center justify-between gap-3">
<div class="flex flex-wrap gap-4">
<label class="flex items-center gap-2 font-bold text-slate-700 cursor-pointer"><input type="checkbox" id="newAuthCanEdit" class="accent-petrol-700" checked> Müdahale / Düzenleme Yetkisi</label>
<label class="flex items-center gap-2 font-bold text-slate-700 cursor-pointer"><input type="checkbox" id="newAuthCanChangePass" class="accent-petrol-700" checked> Kendi Şifresini Değiştirebilsin</label>
</div>
<button type="submit" class="bg-petrol-800 hover:bg-petrol-900 text-white px-5 py-2.5 rounded-xl font-bold transition shadow-xs"><i class="fa-solid fa-user-check mr-1.5"></i> Kullanıcıyı Oluştur</button>
</div>
</form>
</div>
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-3">
<h2 class="text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-2.5 flex items-center gap-2"><i class="fa-solid fa-users text-amber-500"></i> TANIMLI KULLANICILAR</h2>
<div id="authorizedUsersList" class="space-y-2.5 text-xs"></div>
</div>
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-3">
<h2 class="text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-2.5 flex items-center gap-2"><i class="fa-solid fa-shield-halved text-emerald-600"></i> ALT BAYİ ŞİFRESİ YÖNETİMİ</h2>
<div class="flex flex-col sm:flex-row gap-2 items-end text-xs">
<div class="flex-1"><label class="block font-bold text-slate-500 mb-1">Alt Bayi Giriş Şifresi (Bayiye Özel)</label><input type="password" id="settingDealerPin" placeholder="Yeni Alt Bayi Şifresi" class="w-full px-3 py-2 border border-slate-200 rounded-xl bg-slate-50 font-bold outline-none"></div>
<button type="button" onclick="saveDealerPinSetting()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded-xl font-bold transition">Alt Bayi Şifresini Kaydet</button>
</div>
</div>
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<h2 class="text-sm font-extrabold text-petrol-950 border-b border-slate-100 pb-3 flex items-center gap-2"><i class="fa-solid fa-key text-amber-500"></i> SİSTEM GİRİŞ ŞİFRESİ YÖNETİMİ</h2>
<div class="flex flex-col md:flex-row items-center gap-3">
<div class="w-full md:w-64"><label class="block text-[11px] font-bold text-slate-500 mb-1">Yeni Giriş PIN Kodu</label><input type="password" id="settingNewPin" placeholder="Yeni PIN Giriniz" class="w-full px-3 py-2 border border-slate-200 rounded-xl font-bold tracking-widest text-petrol-900 outline-none focus:border-petrol-500 focus:ring-2 focus:ring-petrol-500/15"></div>
<div class="w-full md:w-auto md:mt-5"><button onclick="changeAppPassword()" class="w-full bg-amber-600 hover:bg-amber-700 text-white text-xs px-5 py-2.5 rounded-xl font-bold transition shadow-xs flex items-center justify-center gap-2"><i class="fa-solid fa-lock"></i> Şifreyi Kaydet</button></div>
</div>
</div>
​</div>
<div id="setpane-system" class="hidden space-y-5">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center border-b border-slate-100 pb-3 gap-2">
<div><h2 class="text-sm font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-brands fa-whatsapp text-emerald-500"></i> WHATSAPP İLETİŞİM ŞABLONLARI</h2><p class="text-[11px] text-slate-500 mt-0.5">{MUSTERI} yazan yerler müşteri adıyla otomatik değişir.</p></div>
<div class="flex gap-2">
<button onclick="addNewWhatsAppTemplate()" class="bg-slate-100 text-slate-700 hover:bg-slate-200 border border-slate-200 text-[11px] px-3 py-1.5 rounded-xl font-bold transition flex items-center gap-1.5"><i class="fa-solid fa-plus"></i> Yeni Şablon</button>
<button onclick="saveWhatsAppTemplates()" class="bg-emerald-600 text-white hover:bg-emerald-700 text-xs px-4 py-1.5 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-floppy-disk"></i> Kaydet</button>
</div>
</div>
<div id="waTemplatesContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4 text-xs"></div>
</div>
​<div class="bg-petrol-950 rounded-2xl p-5 shadow-lg border border-petrol-900 relative overflow-hidden">
<div class="absolute -right-10 -bottom-10 text-petrol-800 opacity-20 pointer-events-none"><i class="fa-solid fa-database text-9xl"></i></div>
<h2 class="text-sm font-extrabold text-white border-b border-petrol-800 pb-3 mb-4 flex items-center gap-2 relative z-10"><i class="fa-solid fa-shield-halved text-petrol-400"></i> VERİ YÖNETİMİ & FELAKET KURTARMA</h2>
<div class="flex flex-wrap gap-2.5 relative z-10">
<button onclick="exportSettingsBackup()" class="bg-petrol-800 hover:bg-petrol-700 text-white border border-petrol-700 text-[11px] px-4 py-2.5 rounded-xl font-bold transition flex items-center gap-1.5"><i class="fa-solid fa-download text-petrol-300"></i> İndir (JSON)</button>
<button onclick="shareSettingsBackup()" class="bg-emerald-600 hover:bg-emerald-500 text-white border border-emerald-500 text-[11px] px-4 py-2.5 rounded-xl font-bold transition flex items-center gap-1.5"><i class="fa-solid fa-share-nodes text-emerald-200"></i> Yedeği Paylaş</button>
<label class="bg-petrol-800 hover:bg-petrol-700 text-white border border-petrol-700 text-[11px] px-4 py-2.5 rounded-xl font-bold transition flex items-center gap-1.5 cursor-pointer"><i class="fa-solid fa-upload text-petrol-300"></i> İçe Aktar<input type="file" onchange="importSettingsBackup(event)" class="hidden" accept=".json"></label>
<button onclick="openAutoBackupModal()" class="bg-blue-600 hover:bg-blue-500 text-white text-[11px] px-4 py-2.5 rounded-xl font-bold transition flex items-center gap-1.5 border border-blue-500"><i class="fa-solid fa-clock-rotate-left text-blue-200"></i> Zaman Makinesi</button>
<button onclick="clearCloudConfig()" class="bg-amber-600 hover:bg-amber-500 text-white text-[11px] px-4 py-2.5 rounded-xl font-bold transition flex items-center gap-1.5 border border-amber-500"><i class="fa-solid fa-cloud-arrow-down"></i> Bağlantıyı Yenile</button>
<button onclick="masterReset()" class="bg-red-600 hover:bg-red-500 text-white text-[11px] px-4 py-2.5 rounded-xl font-bold transition flex items-center gap-1.5 border border-red-500 md:ml-auto"><i class="fa-solid fa-triangle-exclamation text-red-200"></i> Sistemi Sıfırla</button>
</div>
</div>
</div>
</section>
<!-- MODÜL 6: STOK & DEPO TAKİBİ -->
<section id="sec-stock" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 border-b border-slate-100 pb-3">
<div>
<h2 class="text-sm md:text-base font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-boxes-stacked text-orange-500"></i> DEPO & HAMMADDE STOK TAKİBİ</h2>
<p class="text-xs text-slate-500 mt-0.5">Onaylanan veya arşive aktarılan siparişler stoktan otomatik düşülür.</p>
</div>
<button type="button" onclick="addStockItemPrompt()" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-plus"></i> Yeni Stok Kalemi</button>
</div>
<div class="flex flex-wrap gap-2 bg-slate-50 p-1.5 rounded-xl border border-slate-200">
<button type="button" id="stockTabBtnSineklik" onclick="switchStockSubTab('sineklik')" class="flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs font-extrabold transition flex items-center justify-center gap-2 bg-petrol-900 text-white shadow-xs">
<i class="fa-solid fa-mosquito-net"></i> Sineklik Stok Takibi
<span id="stockCritBadgeSineklik" class="hidden bg-rose-500 text-white text-[10px] px-1.5 py-0.5 rounded-full font-black">0</span>
</button>
<button type="button" id="stockTabBtnPerde" onclick="switchStockSubTab('perde')" class="flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs font-extrabold transition flex items-center justify-center gap-2 text-slate-600 hover:bg-white">
<i class="fa-solid fa-bars-staggered"></i> Plise Perde Stok Takibi
<span id="stockCritBadgePerde" class="hidden bg-rose-500 text-white text-[10px] px-1.5 py-0.5 rounded-full font-black">0</span>
</button>
</div>
<div class="overflow-x-auto border border-slate-200 rounded-xl">
<table class="w-full text-left text-xs min-w-[680px] tabular-nums">
<thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase tracking-wider border-b border-slate-200">
<tr><th class="p-3.5">Malzeme Adı</th><th class="p-3.5 text-center">Birim</th><th class="p-3.5 text-center">Mevcut Stok</th><th class="p-3.5 text-center">Kritik Uyarı Sınırı</th><th class="p-3.5 text-center">Durum</th><th class="p-3.5 text-center">Hızlı İşlem</th></tr>
</thead>
<tbody id="stockTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
</table>
</div>
</div>
</section>
​<!-- MODÜL 7: AI SEKRETER & GOOGLE YORUM MERKEZİ -->
<section id="sec-secretary" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-gradient-to-r from-fuchsia-950 via-petrol-950 to-slate-900 text-white rounded-2xl p-5 shadow-lg border border-fuchsia-800/50 flex flex-col md:flex-row justify-between items-start md:items-center gap-4">
<div class="flex items-center gap-3.5">
<div class="w-12 h-12 rounded-2xl bg-fuchsia-500/20 border border-fuchsia-400/40 flex items-center justify-center text-fuchsia-300 text-2xl"><i class="fa-solid fa-robot"></i></div>
<div>
<h2 class="font-black text-base md:text-lg">AI Sekreter & Müşteri İletişim Merkezi</h2>
<p class="text-xs text-slate-300 mt-0.5">0533 443 32 23 hattınız için sipariş karşılama, montaj bildirimi, cari hatırlatma ve Google yorum takibi</p>
</div>
</div>
<button type="button" onclick="renderSecretaryUI()" class="bg-fuchsia-600 hover:bg-fuchsia-500 text-white text-xs px-4 py-2.5 rounded-xl font-bold transition shadow-sm"><i class="fa-solid fa-rotate mr-1.5"></i> Görevleri Yenile</button>
</div>
<div id="secretaryDiagnosticsBox" class="space-y-3"></div>
<div id="secretaryTasksContainer" class="grid grid-cols-1 lg:grid-cols-2 gap-4"></div>
</section>
​<!-- MODÜL 8: BAĞLANTI, IP KONUM LOGLARI & GÜVENİLİR CİHAZLAR -->
<section id="sec-iplogs" class="space-y-5 hidden max-w-7xl mx-auto">
<div class="bg-white rounded-2xl p-4 md:p-5 shadow-sm border border-slate-200/90 space-y-4">
<div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 border-b border-slate-100 pb-3">
<div>
<h2 class="text-sm md:text-base font-extrabold text-petrol-950 flex items-center gap-2"><i class="fa-solid fa-network-wired text-cyan-600"></i> BAĞLANTI & IP KONUM KAYITLARI (TÜRKİYE İL BAZLI)</h2>
<p class="text-xs text-slate-500 mt-0.5">Sisteme, Alt Bayi veya Müşteri linkine bağlanan IP adresleri ve Türkiye il konumları burada izlenir.</p>
</div>
<div class="flex flex-wrap gap-2">
<button type="button" onclick="trustCurrentDeviceAction()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-4 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5"><i class="fa-solid fa-mobile-screen-button"></i> Bu Telefonu / IP'yi Güvenilir Kaydet</button>
<button type="button" onclick="renderIpLogsUI()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-solid fa-rotate"></i></button>
</div>
</div>
<div id="currentIpBanner" class="bg-cyan-50/70 border border-cyan-200 rounded-xl p-3.5 text-xs flex flex-wrap items-center justify-between gap-2">
<span class="font-bold text-cyan-950"><i class="fa-solid fa-location-dot text-cyan-600 mr-1.5"></i>Mevcut Bağlantınız: <b id="currentIpDisplay">Sorgulanıyor...</b></span>
<span id="currentDeviceTrustBadge" class="text-[11px] font-black px-2.5 py-1 rounded-full bg-white border border-cyan-200 text-cyan-800">Kontrol ediliyor</span>
</div>
<div class="bg-slate-50 rounded-xl border border-slate-200 p-3.5 space-y-2">
<h3 class="text-xs font-black text-petrol-950 uppercase flex items-center gap-1.5"><i class="fa-solid fa-shield-check text-emerald-600"></i> Şifresiz Giriş Yetkili Cihazlar & IP'ler</h3>
<div id="trustedDevicesList" class="space-y-2 text-xs"></div>
</div>
<div class="overflow-x-auto border border-slate-200 rounded-xl">
<table class="w-full text-left text-xs min-w-[680px] tabular-nums">
<thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase tracking-wider border-b border-slate-200">
<tr><th class="p-3">Tarih / Saat</th><th class="p-3">IP Adresi</th><th class="p-3">Konum (Türkiye İl)</th><th class="p-3">Giriş Türü</th><th class="p-3">Cihaz / Tarayıcı</th></tr>
</thead>
<tbody id="ipLogsTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
</table>
</div>
</div>
</section>
</main>
</div>
</div>
​<!-- MOBİL SABİT ALT GEZİNME ÇUBUĞU -->
<nav class="mobile-bottom-nav md:hidden no-print">
<button onclick="switchTab('order')" id="mob-tab-order" class="mobile-nav-btn active"><i class="fa-solid fa-pen-ruler"></i><span>Ölçü</span></button>
<button onclick="switchTab('curtain')" id="mob-tab-curtain" class="mobile-nav-btn"><i class="fa-solid fa-bars-staggered"></i><span>Perde</span></button>
<button onclick="switchTab('cart')" id="mob-tab-cart" class="mobile-nav-btn relative"><i class="fa-solid fa-cart-flatbed"></i><span>Sepet</span><span id="mobCartBadge" class="hidden absolute top-1.5 right-3 bg-emerald-500 text-petrol-950 text-[9px] px-1.5 py-0.2 rounded-full font-black">0</span></button>
<button onclick="switchTab('archive')" id="mob-tab-archive" class="mobile-nav-btn"><i class="fa-solid fa-box-archive"></i><span>Arşiv</span></button>
<button onclick="switchTab('ledger')" id="mob-tab-ledger" class="mobile-nav-btn"><i class="fa-solid fa-address-book"></i><span>Cari</span></button>
<button onclick="switchTab('expenses')" id="mob-tab-expenses" class="mobile-nav-btn relative"><i class="fa-solid fa-file-invoice-dollar"></i><span>Gider</span><span id="mobExpenseBadge" class="hidden absolute top-1.5 right-2.5 bg-rose-500 text-white text-[9px] px-1.5 py-0.2 rounded-full font-black">0</span></button>
<button onclick="switchTab('consumption')" id="mob-tab-consumption" class="mobile-nav-btn"><i class="fa-solid fa-chart-pie"></i><span>Tüketim</span></button>
<button onclick="switchTab('stock')" id="mob-tab-stock" class="mobile-nav-btn relative"><i class="fa-solid fa-boxes-stacked"></i><span>Stok</span><span id="mobStockBadge" class="hidden absolute top-1.5 right-2.5 bg-orange-500 text-white text-[9px] px-1.5 py-0.2 rounded-full font-black">0</span></button>
<button onclick="switchTab('secretary')" id="mob-tab-secretary" class="mobile-nav-btn relative"><i class="fa-solid fa-robot"></i><span>Sekreter</span><span id="mobSecretaryBadge" class="hidden absolute top-1.5 right-2.5 bg-fuchsia-500 text-white text-[9px] px-1.5 py-0.2 rounded-full font-black">0</span></button>
<button onclick="switchTab('iplogs')" id="mob-tab-iplogs" class="mobile-nav-btn"><i class="fa-solid fa-network-wired"></i><span>IP</span></button>
<button onclick="switchTab('settings')" id="mob-tab-settings" class="mobile-nav-btn"><i class="fa-solid fa-gears"></i><span>Ayar</span></button>
</nav>
​<!-- KULLANICIYA ÖZEL ŞİFRE DEĞİŞTİRME MODALI -->
<div id="changeOwnPasswordModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[350] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-sm shadow-2xl p-6 space-y-4 border border-slate-200">
<div class="flex items-center justify-between border-b border-slate-100 pb-3">
<h3 class="font-black text-petrol-950 text-sm flex items-center gap-2"><i class="fa-solid fa-key text-amber-500"></i> Şifremi Değiştir</h3>
<button type="button" onclick="closeChangeOwnPasswordModal()" class="text-slate-400 hover:text-slate-700"><i class="fa-solid fa-xmark"></i></button>
</div>
<form onsubmit="submitChangeOwnPassword(event)" class="space-y-3 text-xs">
<div id="ownPassUserEmailLabel" class="font-bold text-petrol-700 bg-petrol-50 px-3 py-2 rounded-xl border border-petrol-100"></div>
<div>
<label class="block font-bold text-slate-500 mb-1">Mevcut Şifre</label>
<input type="password" id="ownPassCurrent" required class="w-full border border-slate-200 rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500">
</div>
<div>
<label class="block font-bold text-slate-500 mb-1">Yeni Şifre</label>
<input type="password" id="ownPassNew1" required minlength="4" class="w-full border border-slate-200 rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500">
</div>
<div>
<label class="block font-bold text-slate-500 mb-1">Yeni Şifre (Tekrar)</label>
<input type="password" id="ownPassNew2" required minlength="4" class="w-full border border-slate-200 rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500">
</div>
<button type="submit" class="w-full bg-petrol-800 hover:bg-petrol-900 text-white font-bold py-2.5 rounded-xl transition">Şifremi Güncelle</button>
</form>
</div>
</div>
​<!-- ÖZEL ONAY & GİRİŞ MODALI (alert/confirm/prompt yerine) -->
<div id="customDialogModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[300] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-sm shadow-2xl p-6 space-y-4 border border-slate-200">
<div class="flex items-center gap-3">
<div id="customDialogIcon" class="w-10 h-10 rounded-xl bg-petrol-50 text-petrol-700 flex items-center justify-center text-lg flex-shrink-0"><i class="fa-solid fa-circle-question"></i></div>
<h3 id="customDialogTitle" class="font-black text-petrol-950 text-base">Onay</h3>
</div>
<p id="customDialogMsg" class="text-xs text-slate-600 leading-relaxed font-medium"></p>
<div id="customDialogInputWrap" class="hidden">
<input type="text" id="customDialogInput" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm font-bold text-petrol-950 outline-none focus:border-petrol-600 focus:ring-2 focus:ring-petrol-500/20">
</div>
<div class="flex justify-end gap-2 pt-2">
<button type="button" id="customDialogCancelBtn" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition">İptal</button>
<button type="button" id="customDialogOkBtn" class="px-5 py-2 rounded-xl text-xs font-bold bg-petrol-800 hover:bg-petrol-900 text-white shadow-sm transition">Onayla</button>
</div>
</div>
</div>
​<!-- BULUT BAĞLANTI AYARLARI MODALI -->
<div id="cloudConfigModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[150] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-md shadow-2xl p-6 space-y-4">
<div class="flex justify-between items-center border-b border-slate-100 pb-3">
<h3 class="font-black text-petrol-950 text-base flex items-center gap-2"><i class="fa-solid fa-cloud text-petrol-600"></i> Bulut & Veritabanı</h3>
<button onclick="closeCloudConfigModal()" class="text-slate-400 hover:text-slate-800"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<div class="space-y-4">
<div class="bg-petrol-50 p-3.5 rounded-xl border border-petrol-100">
<p class="text-xs text-petrol-950 font-bold mb-2">1. Cihazlar Arası Eşitleme (Firebase)</p>
<div class="space-y-2">
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Database URL</label><input type="text" id="firebaseDbUrlInput" class="w-full border border-slate-200 bg-white rounded-lg px-3 py-2 text-xs font-mono"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">API Key</label><input type="text" id="firebaseApiKeyInput" class="w-full border border-slate-200 bg-white rounded-lg px-3 py-2 text-xs font-mono"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Project ID</label><input type="text" id="firebaseProjectIdInput" class="w-full border border-slate-200 bg-white rounded-lg px-3 py-2 text-xs font-mono"></div>
</div>
</div>
<div class="bg-emerald-50 p-3.5 rounded-xl border border-emerald-100">
<p class="text-xs text-emerald-950 font-bold mb-2">2. E-Tablo Raporlama (Google Sheets)</p>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Web App URL</label><input type="text" id="googleSheetsUrlInput" class="w-full border border-slate-200 bg-white rounded-lg px-3 py-2 text-xs font-mono"></div>
</div>
</div>
<div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
<button onclick="closeCloudConfigModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">İptal</button>
<button onclick="saveAndConnectCloud()" class="px-5 py-2 rounded-xl text-xs font-bold bg-petrol-800 hover:bg-petrol-900 text-white shadow">Bağlan & Kaydet</button>
</div>
</div>
</div>
​<!-- WHATSAPP GÖNDERİM MODALI -->
<div id="waSendModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[90] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-sm shadow-2xl p-5 space-y-4">
<div class="flex justify-between items-center border-b border-slate-100 pb-3">
<h3 class="font-black text-petrol-950 text-base flex items-center gap-2"><i class="fa-brands fa-whatsapp text-emerald-500"></i> Mesaj Aşamasını Seçin</h3>
<button onclick="closeWaSendModal()" class="text-slate-400 hover:text-slate-800"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<div id="waSendButtonsContainer" class="flex flex-col gap-2"></div>
</div>
</div>
​<!-- MÜŞTERİ DEFTERİ (EKSTRE) MODALI -->
<div id="customerLedgerModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[70] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-4xl shadow-2xl overflow-hidden flex flex-col max-h-[92vh]">
<div class="bg-petrol-950 text-white p-4 md:p-5 flex justify-between items-start border-b border-petrol-800">
<div>
<span id="custModalCode" class="text-[10px] font-mono bg-petrol-800 px-2 py-0.5 rounded text-petrol-200">CR-0001</span>
<h3 id="custModalName" class="text-base md:text-lg font-black text-white mt-1">Müşteri Defteri</h3>
<p id="custModalContact" class="text-xs text-petrol-300">0533 000 00 00 • Elazığ</p>
</div>
<div class="flex items-center gap-2">
<button onclick="exportCustomerStatementExcel()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3 py-1.5 rounded-lg font-bold transition shadow flex items-center gap-1.5 hidden md:flex"><i class="fa-solid fa-file-excel"></i> Excel İndir</button>
<button onclick="printCustomerStatementA4()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3 py-1.5 rounded-lg font-bold transition shadow flex items-center gap-1.5 hidden md:flex"><i class="fa-solid fa-print"></i> Ekstre Yazdır</button>
<button onclick="openMergeModalCurrent()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-xs px-3 py-1.5 rounded-lg font-bold transition shadow flex items-center gap-1 hidden md:flex"><i class="fa-solid fa-code-merge"></i> Birleştir</button>
<button onclick="closeCustomerLedgerModal()" class="text-petrol-400 hover:text-white transition text-lg p-1 ml-2"><i class="fa-solid fa-xmark"></i></button>
</div>
</div>
<div class="p-4 md:p-5 overflow-y-auto space-y-4 flex-grow">
<div class="grid grid-cols-3 gap-2 md:gap-3 text-center">
<div class="bg-slate-50 border border-slate-200 p-3 rounded-xl"><span class="text-[9px] md:text-[10px] font-bold text-slate-400 uppercase tracking-widest block">Toplam Borç</span><b id="custModalTotalDebit" class="text-sm md:text-base font-black text-slate-800 tabular-nums">0.00 ₺</b></div>
<div class="bg-emerald-50 border border-emerald-100 p-3 rounded-xl"><span class="text-[9px] md:text-[10px] font-bold text-emerald-600 uppercase tracking-widest block">Tahsilat / Kapora</span><b id="custModalTotalCredit" class="text-sm md:text-base font-black text-emerald-700 tabular-nums">0.00 ₺</b></div>
<div class="bg-rose-50 border border-rose-100 p-3 rounded-xl"><span class="text-[9px] md:text-[10px] font-bold text-rose-500 uppercase tracking-widest block">Net Kalan Bakiye</span><b id="custModalBalance" class="text-sm md:text-base font-black text-rose-700 tabular-nums">0.00 ₺</b></div>
</div>
<div class="bg-slate-50 border border-slate-200 p-3.5 rounded-xl space-y-2">
<span class="text-xs font-black text-petrol-900 uppercase tracking-wider block">Yeni Ödeme / Tahsilat İşle</span>
<form onsubmit="addCustomerTransaction(event)" class="grid grid-cols-1 md:grid-cols-4 gap-2">
<input type="hidden" id="txCustomerId">
<select id="txTypeSelect" class="px-2.5 py-2 text-xs border border-slate-200 rounded-xl bg-white font-bold outline-none">
<option value="Tahsilat (Nakit)">Tahsilat (Nakit Kasa)</option>
<option value="Tahsilat (Havale/EFT)">Tahsilat (Banka / Havale)</option>
<option value="Manuel Borç">İlave Borç Ekle</option>
<option value="İskonto">İskonto / Küsürat Düş</option>
</select>
<input type="text" id="txDescInput" placeholder="Açıklama (Örn: Ara Ödeme)" required class="px-3 py-2 text-xs border border-slate-200 rounded-xl bg-white outline-none">
<input type="number" id="txAmountInput" step="0.1" min="0.1" placeholder="Tutar (₺)" required class="px-3 py-2 text-xs border border-slate-200 rounded-xl bg-white font-bold text-emerald-700 outline-none tabular-nums">
<button type="submit" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold rounded-xl px-4 py-2 transition shadow-xs">İşlemi Kaydet</button>
</form>
</div>
<div class="border border-slate-200 rounded-xl overflow-hidden">
<table class="w-full text-left text-xs min-w-[650px]">
<thead class="bg-slate-50 text-slate-500 font-extrabold text-[10px] uppercase tracking-wider border-b border-slate-200">
<tr><th class="p-3">Tarih</th><th class="p-3">İşlem Türü</th><th class="p-3">Açıklama / Belge</th><th class="p-3 text-right">Borç (₺)</th><th class="p-3 text-right">Tahsilat (₺)</th><th class="p-3 text-center w-32">İşlemler</th></tr>
</thead>
<tbody id="custModalTableBody" class="divide-y divide-slate-100 bg-white font-medium tabular-nums"></tbody>
</table>
</div>
</div>
</div>
</div>
​<!-- HESAP BİRLEŞTİRME MODALI -->
<div id="mergeAccountModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[80] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-md shadow-2xl p-6 space-y-4">
<div class="flex justify-between items-center border-b border-slate-100 pb-3">
<h3 class="font-black text-petrol-950 text-base flex items-center gap-2"><i class="fa-solid fa-code-merge text-indigo-600"></i> Cari Hesap Birleştir</h3>
<button onclick="closeMergeModal()" class="text-slate-400 hover:text-slate-800"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<div class="text-xs text-slate-600 bg-indigo-50 p-3.5 rounded-xl border border-indigo-100 leading-relaxed">
Devredilecek Kaynak: <b id="mergeSourceCustomerName" class="text-indigo-950"></b>

<span class="text-[11px] text-slate-500">Tüm geçmiş kayıtlar seçilen hedef kişiye devredilecek, kaynak silinecektir.</span>
</div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1.5 uppercase">Hedef Müşteri</label><select id="mergeTargetCustomerSelect" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold text-petrol-950 bg-white outline-none focus:ring-2 focus:ring-indigo-500/20"></select></div>
<div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
<button type="button" onclick="closeMergeModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">İptal</button>
<button type="button" onclick="executeAccountMerge()" class="px-5 py-2 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 text-white shadow">Birleştirmeyi Onayla</button>
</div>
</div>
</div>
​<!-- YENİ/DÜZENLE CARİ KARTI MODALI -->
<div id="newCustomerModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[70] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-md shadow-2xl p-6 space-y-4">
<div class="flex justify-between items-center border-b border-slate-100 pb-3">
<h3 id="newCustomerModalTitle" class="font-black text-petrol-950 text-base flex items-center gap-2"><i class="fa-solid fa-user-plus text-petrol-600"></i> Yeni Müşteri Defteri Aç</h3>
<button onclick="closeNewCustomerModal()" class="text-slate-400 hover:text-slate-800"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<form onsubmit="saveCustomerAction(event)" class="space-y-3">
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Müşteri Adı Soyadı *</label><input type="text" id="newCustName" required class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold outline-none focus:border-petrol-500"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Telefon *</label><input type="tel" id="newCustPhone" required class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold outline-none focus:border-petrol-500"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Şehir / Adres</label><input type="text" id="newCustAddress" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs outline-none focus:border-petrol-500"></div>
<div><label class="block text-[11px] font-bold text-slate-500 mb-1">Cari Kategori</label><select id="newCustCategory" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold outline-none"><option value="standard">Standart Müşteri</option><option value="bulk">Toplu Montaj / Şantiye</option></select></div>
<div id="initialDebtWrapper"><label class="block text-[11px] font-bold text-slate-500 mb-1">Açılış Borç Bakiyesi (₺)</label><input type="number" step="0.1" id="newCustInitialDebt" value="0" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold text-rose-600 outline-none tabular-nums"></div>
<div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
<button type="button" onclick="closeNewCustomerModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">İptal</button>
<button type="submit" id="newCustomerModalBtn" class="px-5 py-2 rounded-xl text-xs font-bold bg-petrol-800 hover:bg-petrol-900 text-white shadow">Defteri Başlat</button>
</div>
</form>
</div>
</div>
​<!-- ZAMAN MAKİNESİ MODALI -->
<div id="autoBackupModal" class="fixed inset-0 bg-petrol-950/90 backdrop-blur-sm z-[110] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl p-5 md:p-6 w-full max-w-3xl shadow-2xl flex flex-col max-h-[90vh]">
<div class="flex justify-between items-center border-b border-slate-100 pb-3 mb-3">
<h3 class="font-black text-petrol-950 text-base md:text-lg flex items-center gap-2"><i class="fa-solid fa-clock-rotate-left text-blue-600"></i> Sistem Geri Yükleme Noktaları</h3>
<button onclick="closeAutoBackupModal()" class="text-slate-400 hover:text-slate-800 transition"><i class="fa-solid fa-xmark text-xl"></i></button>
</div>
<div class="overflow-y-auto flex-grow border border-slate-200 rounded-xl">
<table class="w-full text-left text-xs">
<thead class="bg-slate-50 font-extrabold border-b text-slate-500 uppercase text-[10px] tracking-wider sticky top-0"><tr><th class="p-3">Kayıt Zamanı</th><th class="p-3 text-center">İçerik Açıklaması</th><th class="p-3 text-right">Eylem</th></tr></thead>
<tbody id="autoBackupTableBody" class="divide-y divide-slate-100 bg-white"></tbody>
</table>
</div>
</div>
</div>
​<!-- YAZDIRMA SONRASI ONAY MODALI -->
<div id="postPrintModal" class="fixed inset-0 bg-petrol-950/90 backdrop-blur-sm z-[120] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-sm shadow-2xl p-6 text-center space-y-4">
<div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-2xl flex items-center justify-center mx-auto mb-2 shadow-inner"><i class="fa-solid fa-print text-3xl"></i></div>
<h3 class="font-black text-petrol-950 text-lg">A4 Çıktısı Alındı</h3>
<p class="text-[11px] text-slate-500 font-medium">Sipariş otomatik olarak sepetten silindi, <b>Cari Defter</b>'e ve <b>Üretim Arşivi</b>'ne kaydedildi.</p>
<div class="flex flex-col gap-2 mt-5">
<button id="btnPostPrintZebra" class="bg-petrol-800 hover:bg-petrol-900 text-white text-[11px] px-4 py-3.5 rounded-xl font-bold shadow-md transition flex items-center justify-center gap-2"><i class="fa-solid fa-barcode text-sm"></i> Şimdi Etiket (Zebra) Bas</button>
<button id="btnPostPrintDeleteOnly" class="bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] px-4 py-3.5 rounded-xl font-bold shadow-md transition flex items-center justify-center gap-2"><i class="fa-solid fa-check text-sm"></i> Tamam (Üretim Arşivinde Saklı)</button>
</div>
</div>
</div>
​<!-- ARŞİV SİPARİŞİNİ CARİYE EKLEME MODALI -->
<div id="assignArchiveCustModal" class="fixed inset-0 bg-petrol-950/80 backdrop-blur-sm z-[240] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-md shadow-2xl p-6 space-y-4">
<div class="flex justify-between items-center border-b border-slate-100 pb-3">
<h3 class="font-black text-petrol-950 text-base flex items-center gap-2"><i class="fa-solid fa-user-check text-indigo-600"></i> Kayıtlı Cariye Borç İşle</h3>
<button onclick="document.getElementById('assignArchiveCustModal').classList.add('hidden')" class="text-slate-400 hover:text-slate-800"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<p class="text-xs text-slate-600" id="assignArchiveOrderSummary"></p>
<div>
<label class="block text-[11px] font-bold text-slate-500 mb-1.5 uppercase">Hedef Cari Hesap</label>
<select id="assignArchiveCustSelect" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-xs font-bold text-petrol-950 bg-white outline-none"></select>
</div>
<div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
<button type="button" onclick="document.getElementById('assignArchiveCustModal').classList.add('hidden')" class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700">İptal</button>
<button type="button" onclick="executeAssignArchiveToCustomer()" class="px-5 py-2 rounded-xl text-xs font-bold bg-indigo-600 hover:bg-indigo-700 text-white shadow">Cariye Ekle</button>
</div>
</div>
</div>
​<!-- KAMERA BARKOD TARAYICI MODALI -->
<div id="barcodeScannerModal" class="fixed inset-0 bg-petrol-950/90 backdrop-blur-sm z-[250] flex items-center justify-center hidden px-3 no-print">
<div class="bg-white rounded-2xl w-full max-w-md shadow-2xl p-5 space-y-4">
<div class="flex justify-between items-center border-b border-slate-100 pb-3">
<h3 class="font-black text-petrol-950 text-base flex items-center gap-2"><i class="fa-solid fa-barcode text-petrol-600"></i> Kamera ile Barkod Tara</h3>
<button onclick="closeBarcodeScannerModal()" class="text-slate-400 hover:text-slate-800"><i class="fa-solid fa-xmark text-lg"></i></button>
</div>
<div class="relative bg-slate-950 rounded-xl overflow-hidden aspect-video flex items-center justify-center">
<video id="barcodeVideoPreview" class="w-full h-full object-cover" autoplay playsinline muted></video>
<div class="absolute inset-x-8 top-1/2 -translate-y-1/2 h-0.5 bg-rose-500/80 shadow-[0_0_10px_#f43f5e] pointer-events-none"></div>
</div>
<p id="barcodeScannerStatus" class="text-xs text-center font-semibold text-slate-600">Kamera başlatılıyor...</p>
<div class="flex gap-2">
<input type="text" id="manualBarcodeInput" placeholder="Veya kodu elle girin (Örn: ORD-123456)" class="flex-1 border border-slate-200 rounded-xl px-3 py-2 text-xs font-mono font-bold outline-none focus:border-petrol-500">
<button type="button" onclick="applyScannedBarcode(document.getElementById('manualBarcodeInput').value)" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-4 py-2 rounded-xl font-bold">Ara</button>
</div>
</div>
</div>
​<!-- PRINT ALANLARI -->
<div id="printContainerA4" class="print-only"></div>
<div id="printContainerZebra" class="print-only"></div>
<div id="printContainerA5Receipt" class="print-only"></div>
​<!-- JAVASCRIPT ÇALIŞMA MOTORU -->
<script>
const BUILTIN_CLOUD_CONFIG = {
databaseURL: "https://fixhouse-f2f29-default-rtdb.firebaseio.com",
apiKey: "AIzaSyB4jTIAo0pAcNVXZEc7bzBHi4wRKBdZWs0",
projectId: "fixhouse-f2f29",
googleSheetsUrl: "https://script.google.com/macros/s/AKfycbxZ_zzN17KIMvsCJt1Et1uP4n35rUw-uHasDunrJ-ZpqKdaotcpJCAPDpt6napl_nNfSw/exec"
};
​// ================= MODERN TOAST & IN-PAGE DİYALOG SİSTEMİ =================
function showToast(msg, type = 'success') {
const container = document.getElementById('toastContainer');
if (!container) return;
const styles = {
success: 'bg-emerald-950 text-emerald-50 border-emerald-500/40 icon:fa-circle-check text-emerald-400',
error: 'bg-rose-950 text-rose-50 border-rose-500/40 icon:fa-circle-exclamation text-rose-400',
info: 'bg-petrol-950 text-petrol-50 border-petrol-500/40 icon:fa-circle-info text-petrol-300',
warning: 'bg-amber-950 text-amber-50 border-amber-500/40 icon:fa-triangle-exclamation text-amber-400'
};
const icons = {
success: 'fa-circle-check text-emerald-400',
error: 'fa-circle-exclamation text-rose-400',
info: 'fa-circle-info text-petrol-300',
warning: 'fa-triangle-exclamation text-amber-400'
};
const bgCls = {
success: 'bg-emerald-950/95 text-white border-emerald-500/40',
error: 'bg-rose-950/95 text-white border-rose-500/40',
info: 'bg-petrol-950/95 text-white border-petrol-500/40',
warning: 'bg-amber-950/95 text-white border-amber-500/40'
}[type] || 'bg-petrol-950/95 text-white border-petrol-500/40';
​const toast = document.createElement('div');
toast.className = pointer-events-auto toast-enter flex items-center gap-3 px-4 py-3 rounded-xl shadow-xl border backdrop-blur-md text-xs font-semibold ${bgCls};
toast.innerHTML = <i class="fa-solid ${icons[type] || icons.info} text-base flex-shrink-0"></i><span class="flex-1">${escapeHTML(String(msg))}</span><button type="button" class="opacity-60 hover:opacity-100 ml-1" onclick="this.parentElement.remove()"><i class="fa-solid fa-xmark"></i></button>;
container.appendChild(toast);
setTimeout(() => { toast.style.opacity = '0'; toast.style.transition = 'opacity 0.25s'; setTimeout(() => toast.remove(), 260); }, 3400);
}
​function openConfirmDialog({ title = 'Onay Gerekiyor', message = '', okText = 'Onayla', danger = false, onConfirm }) {
const modal = document.getElementById('customDialogModal');
document.getElementById('customDialogTitle').textContent = title;
document.getElementById('customDialogMsg').textContent = message;
document.getElementById('customDialogInputWrap').classList.add('hidden');
const iconEl = document.getElementById('customDialogIcon');
iconEl.className = danger
? 'w-10 h-10 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center text-lg flex-shrink-0'
: 'w-10 h-10 rounded-xl bg-petrol-50 text-petrol-700 flex items-center justify-center text-lg flex-shrink-0';
iconEl.innerHTML = danger ? '<i class="fa-solid fa-triangle-exclamation"></i>' : '<i class="fa-solid fa-circle-question"></i>';
​const okBtn = document.getElementById('customDialogOkBtn');
const cancelBtn = document.getElementById('customDialogCancelBtn');
okBtn.textContent = okText;
okBtn.className = danger
? 'px-5 py-2 rounded-xl text-xs font-bold bg-rose-600 hover:bg-rose-700 text-white shadow-sm transition'
: 'px-5 py-2 rounded-xl text-xs font-bold bg-petrol-800 hover:bg-petrol-900 text-white shadow-sm transition';
​const close = () => modal.classList.add('hidden');
cancelBtn.onclick = close;
okBtn.onclick = () => { close(); if (typeof onConfirm === 'function') onConfirm(); };
modal.classList.remove('hidden');
}
​function openPromptDialog({ title = 'Bilgi Giriniz', message = '', defaultValue = '', placeholder = '', inputType = 'text', okText = 'Kaydet', onConfirm }) {
const modal = document.getElementById('customDialogModal');
document.getElementById('customDialogTitle').textContent = title;
document.getElementById('customDialogMsg').textContent = message;
const wrap = document.getElementById('customDialogInputWrap');
const inp = document.getElementById('customDialogInput');
wrap.classList.remove('hidden');
inp.type = inputType;
inp.value = defaultValue;
inp.placeholder = placeholder;
document.getElementById('customDialogIcon').className = 'w-10 h-10 rounded-xl bg-petrol-50 text-petrol-700 flex items-center justify-center text-lg flex-shrink-0';
document.getElementById('customDialogIcon').innerHTML = inputType === 'password' ? '<i class="fa-solid fa-key"></i>' : '<i class="fa-solid fa-pen"></i>';
​const okBtn = document.getElementById('customDialogOkBtn');
const cancelBtn = document.getElementById('customDialogCancelBtn');
okBtn.textContent = okText;
okBtn.className = 'px-5 py-2 rounded-xl text-xs font-bold bg-petrol-800 hover:bg-petrol-900 text-white shadow-sm transition';
​const close = () => modal.classList.add('hidden');
cancelBtn.onclick = close;
const submit = () => { const v = inp.value; close(); if (typeof onConfirm === 'function') onConfirm(v); };
okBtn.onclick = submit;
inp.onkeydown = (ev) => { if (ev.key === 'Enter') { ev.preventDefault(); submit(); } };
modal.classList.remove('hidden');
setTimeout(() => { inp.focus(); inp.select(); }, 60);
}
​function verifyAdminPinAsync(actionLabel, onVerified) {
openPromptDialog({
title: 'Yönetici Onayı',
message: ${actionLabel} onaylamak için Yönetici PIN kodunu giriniz:,
placeholder: 'PIN Kodu',
inputType: 'password',
okText: 'Doğrula',
onConfirm: (entered) => {
if (isPinValid(entered) || sanitizeText(entered) === (appSettings.masterPassword || '903703') || (activeSessionUser && activeSessionUser.canEdit !== false && sanitizeText(entered) === activeSessionUser.password)) {
onVerified();
} else {
showToast('Hatalı PIN kodu! İşlem iptal edildi.', 'error');
}
}
});
}
// =========================================================================
​window.addEventListener('error', e => { if (!e.message || (e.message === 'Script error.' && !e.lineno)) { console.warn('Ignored opaque script error'); return; } showErrorBanner('Sistem hatası: ' + e.message); });
window.addEventListener('unhandledrejection', e => showErrorBanner('İşlem hatası: ' + (e.reason ? e.reason.message || e.reason : 'Asenkron işlem başarısız.')));
function showErrorBanner(msg) { const b = document.getElementById('globalErrorBanner'), m = document.getElementById('globalErrorMessage'); if (b && m) { m.textContent = msg; b.classList.remove('hidden'); } }
function dismissErrorBanner() { const b = document.getElementById('globalErrorBanner'); if (b) b.classList.add('hidden'); }
function escapeHTML(str) { return typeof str === 'string' ? str.replace(/[&<>"']/g, m => ({ '&':'&', '<':'<', '>':'>', '"':'"', "'":''' }[m])) : ''; }
function safeJsonParse(v, fb = null) { if (typeof v !== 'string' || !v.trim()) return fb; try { return JSON.parse(v); } catch (e) { return fb; } }
function sanitizeText(v) { return v === null || v === undefined ? '' : String(v).replace(/[\u0000-\u001F\u007F]/g, '').trim(); }
function sanitizePhone(v) { return sanitizeText(v).replace(/[^\d+()-\s]/g, ''); }
function safeNumber(v, fb = 0) { const p = Number(v); return Number.isFinite(p) ? p : fb; }
function roundMoney(v) { const n = parseFloat(v); return isNaN(n) ? 0 : Math.round((n + Number.EPSILON) * 100) / 100; }
​function parseTurkishDate(dateStr) {
if (!dateStr) return null;
if (dateStr.includes('.')) { const p = dateStr.split('.'); if (p.length === 3) return new Date(${p[2]}-${p[1]}-${p[0]}); }
const d = new Date(dateStr); return isNaN(d.getTime()) ? null : d;
}
​function stableHash(v) {
const s = typeof v === 'string' ? v : JSON.stringify(v || {});
let h = 2166136261;
for (let i = 0; i < s.length; i++) { h ^= s.charCodeAt(i); h = Math.imul(h, 16777619); }
return (h >>> 0).toString(16);
}
​const STORAGE_KEY = "fix_house_erp_master_storage";
const SCHEMA_VERSION = 19;
const PIN_STORAGE_KEY = "fix_house_erp_pin_code";
const SESSION_AUTH_KEY = "fix_house_erp_auth_session_ts";
const MASTER_FALLBACK_PIN = "232323";
const AUTO_BACKUP_KEY = "fix_house_23_auto_backups_erp_petrol";
const DRAFT_STORAGE_KEY = "fix_house_active_form_draft";
const CLOUD_CONFIG_KEY = "fix_house_firebase_cloud_config";
const CLOUD_SYNC_ROOT = "fixhouse_erp_data";
const MAX_BACKUPS = 2;
​const SecureStorage = {
read(key, fb = null) {
try {
const raw = localStorage.getItem(key);
if (!raw) return fb;
if (raw.startsWith('v3:')) {
const p = safeJsonParse(raw.slice(3), null);
if (p && typeof p.value === 'string' && p.checksum === stableHash(p.value)) return p.value;
return fb;
}
return raw;
} catch (e) { return fb; }
},
write(key, val) {
const payload = (() => {
const raw = typeof val === 'string' ? val : JSON.stringify(val);
return 'v3:' + JSON.stringify({ version: 3, checksum: stableHash(raw), value: raw });
})();
try {
localStorage.setItem(key, payload);
return true;
} catch (e) {
try {
if (key !== AUTO_BACKUP_KEY) localStorage.removeItem(AUTO_BACKUP_KEY);
localStorage.removeItem(DRAFT_STORAGE_KEY);
localStorage.setItem(key, payload);
return true;
} catch (e2) {
showToast('Tarayıcı depolama alanı doldu! Eski verileri JSON yedek alıp temizleyebilirsiniz.', 'warning');
return false;
}
}
},
remove(key) { try { localStorage.removeItem(key); return true; } catch (e) { return false; } }
};
​function readStorageValue(k, fb = null) { return SecureStorage.read(k, fb); }
function writeStorageValue(k, v) { return SecureStorage.write(k, v); }
​function getValidPins() {
const pins = new Set();
const storedPin = sanitizeText(SecureStorage.read(PIN_STORAGE_KEY, '')).replace(/^"|"/g, '');
const settingsPin = (typeof appSettings !== 'undefined' && appSettings && appSettings.appPin)
? sanitizeText(appSettings.appPin).replace(/^"|"/g, '')
: '';
if (storedPin) pins.add(storedPin);
else if (settingsPin) pins.add(settingsPin);
else pins.add(MASTER_FALLBACK_PIN);
return pins;
}
​function isPinValid(enteredPin) {
const clean = sanitizeText(enteredPin);
if (!clean) return false;
return getValidPins().has(clean);
}
​window.__fixhouseRuntimeErrors = [];
window.addEventListener('error', (ev) => {
window.__fixhouseRuntimeErrors.unshift({ ts: new Date().toLocaleTimeString('tr-TR'), msg: ev.message || 'JS Hatası', src: (ev.lineno ? 'Satır ' + ev.lineno : '') });
window.__fixhouseRuntimeErrors = window.__fixhouseRuntimeErrors.slice(0, 15);
});
window.addEventListener('unhandledrejection', (ev) => {
window.__fixhouseRuntimeErrors.unshift({ ts: new Date().toLocaleTimeString('tr-TR'), msg: String(ev.reason || 'Asenkron Hata'), src: 'Promise' });
window.__fixhouseRuntimeErrors = window.__fixhouseRuntimeErrors.slice(0, 15);
});
​let currentClientGeo = { ip: '', city: '', country: '' };
function getOrCreateDeviceId() {
try {
let id = localStorage.getItem('fixhouse_device_id');
if (!id) { id = 'dev-' + Date.now() + '-' + Math.random().toString(36).slice(2, 8); localStorage.setItem('fixhouse_device_id', id); }
return id;
} catch (e) { return 'dev-temp'; }
}
function isCurrentDeviceTrusted() {
const devId = getOrCreateDeviceId();
const list = toSafeArray(appSettings?.trustedDevices);
return list.some(d => (d.deviceId && d.deviceId === devId) || (currentClientGeo.ip && d.ip && d.ip === currentClientGeo.ip));
}
async function fetchClientIpInfo() {
if (currentClientGeo.ip) return currentClientGeo;
const ctrl = new AbortController();
const t = setTimeout(() => ctrl.abort(), 3200);
try {
const res = await fetch('https://ipwho.is/?lang=tr', { signal: ctrl.signal });
clearTimeout(t);
const j = await res.json();
if (j && j.ip) {
const isTr = (j.country_code === 'TR' || /turkey|türkiye/i.test(j.country || ''));
currentClientGeo = { ip: j.ip, city: isTr ? (j.city || j.region || 'Türkiye') : Türkiye Dışı (${j.country || '-'}), country: j.country_code || '' };
return currentClientGeo;
}
} catch (e) { clearTimeout(t); }
return currentClientGeo;
}
async function logAccessEvent(entryType = 'ERP Girişi') {
try {
const geo = await fetchClientIpInfo();
const ua = navigator.userAgent || '';
const dev = /Android|iPhone|iPad|Mobile/i.test(ua) ? (/iPhone|iPad/i.test(ua) ? 'iOS Mobil' : 'Android / Mobil') : 'Masaüstü PC';
const rec = {
id: 'log-' + Date.now(),
ts: new Date().toLocaleString('tr-TR'),
ip: geo.ip || 'Bilinmiyor',
city: geo.city || 'Belirsiz',
type: entryType,
device: dev
};
if (!Array.isArray(appSettings.accessLogs)) appSettings.accessLogs = [];
appSettings.accessLogs.unshift(rec);
appSettings.accessLogs = appSettings.accessLogs.slice(0, 120);
writeStorageValue(STORAGE_KEY, appSettings);
if (window.firebase && firebase.apps.length) {
firebase.database().ref('accessLogs/' + rec.id).set(rec).catch(() => {});
}
if (isCurrentDeviceTrusted() && sessionStorage.getItem('fixhouse_manual_lock') !== '1') {
const lockEl = document.getElementById('authLockScreen');
if (lockEl && !lockEl.classList.contains('hidden')) {
try { localStorage.setItem(SESSION_AUTH_KEY, String(Date.now())); } catch (e) {}
applyUserRolePermissions('admin');
lockEl.classList.add('hidden');
}
}
} catch (e) {}
}
​function checkSessionAuth() {
const lockEl = document.getElementById('authLockScreen');
if (!lockEl) return;
let lastAuthTs = 0;
try { lastAuthTs = parseInt(localStorage.getItem(SESSION_AUTH_KEY) || '0', 10); } catch (e) {}
const ONE_DAY_MS = 24 * 60 * 60 * 1000;
const manualLocked = sessionStorage.getItem('fixhouse_manual_lock') === '1';
if ((Date.now() - lastAuthTs < ONE_DAY_MS) || (!manualLocked && isCurrentDeviceTrusted())) {
if (isCurrentDeviceTrusted() && !localStorage.getItem('fixhouse_session_user')) {
applyUserRolePermissions('admin');
}
try { localStorage.setItem(SESSION_AUTH_KEY, String(Date.now())); } catch (e) {}
lockEl.classList.add('hidden');
} else {
lockEl.classList.remove('hidden');
setTimeout(() => document.getElementById('loginEmailInput')?.focus(), 100);
}
}
​let currentUserRole = 'admin';
let activeSessionUser = null;
const ALL_APP_TABS = ['order', 'curtain', 'cart', 'archive', 'ledger', 'expenses', 'consumption', 'stock', 'secretary', 'iplogs', 'settings'];
​function applyUserRolePermissions(roleOrUser) {
let userObj = null;
if (roleOrUser && typeof roleOrUser === 'object') {
userObj = roleOrUser;
currentUserRole = userObj.role || 'custom';
} else {
currentUserRole = roleOrUser === 'workshop' ? 'workshop' : 'admin';
if (currentUserRole === 'workshop') {
userObj = { role: 'workshop', name: 'Usta Modu', email: '', allowedTabs: ['order', 'curtain', 'cart', 'archive', 'consumption', 'stock'], canEdit: true, canChangeOwnPassword: false };
} else {
userObj = { role: 'master', name: 'Yönetici', email: appSettings.masterEmail || 'kadir.yildirim23@gmail.com', allowedTabs: ALL_APP_TABS, canEdit: true, canChangeOwnPassword: true };
}
}
activeSessionUser = userObj;
try {
localStorage.setItem('fixhouse_user_role', currentUserRole);
localStorage.setItem('fixhouse_session_user', JSON.stringify(userObj));
} catch (e) {}
​const allowed = Array.isArray(userObj.allowedTabs) ? userObj.allowedTabs : ALL_APP_TABS;
ALL_APP_TABS.forEach(t => {
const show = allowed.includes(t);
document.getElementById(tab-${t})?.classList.toggle('hidden', !show);
document.getElementById(mob-tab-${t})?.classList.toggle('hidden', !show);
});
const isRestricted = userObj.role !== 'master';
document.getElementById('estimatedCostDisplay')?.classList.toggle('hidden', isRestricted && !allowed.includes('ledger'));
const badge = document.getElementById('userRoleBadge');
if (badge) {
badge.innerText = userObj.canEdit === false ? ${userObj.name || 'Kullanıcı'} (Salt Okunur) : (userObj.name || 'Usta Modu');
badge.classList.toggle('hidden', userObj.role === 'master');
}
const chBtn = document.getElementById('btnChangeOwnPass');
if (chBtn) chBtn.classList.toggle('hidden', !(userObj.role === 'master' || userObj.canChangeOwnPassword));
​const setTabUsersBtn = document.getElementById('settab-users');
if (setTabUsersBtn) setTabUsersBtn.classList.toggle('hidden', userObj.role !== 'master');
​if (allowed.length && !allowed.includes('order')) switchTab(allowed[0]);
else if (isRestricted) switchTab(allowed[0] || 'order');
}
​function handlePinLoginSubmit(e) {
e.preventDefault();
const emailInp = document.getElementById('loginEmailInput');
const passInp = document.getElementById('loginPasswordInput');
const errEl = document.getElementById('loginErrorMsg');
const email = sanitizeText(emailInp ? emailInp.value : '').toLowerCase();
const pass = sanitizeText(passInp ? passInp.value : '');
​const mEmail = sanitizeText(appSettings.masterEmail || 'kadir.yildirim23@gmail.com').toLowerCase();
const mPass = sanitizeText(appSettings.masterPassword || '903703');
const wPin = sanitizeText(appSettings.workshopPin || '');
​let matchedUser = null;
if (email === mEmail && pass === mPass) {
matchedUser = { role: 'master', name: 'Kadir Yıldırım', email: mEmail, allowedTabs: ALL_APP_TABS, canEdit: true, canChangeOwnPassword: true };
} else if (email) {
const found = toSafeArray(appSettings.authorizedUsers).find(u => sanitizeText(u.email).toLowerCase() === email && sanitizeText(u.password) === pass);
if (found) matchedUser = { ...found, role: 'custom' };
} else if (isPinValid(pass)) {
matchedUser = { role: 'master', name: 'Yönetici', email: mEmail, allowedTabs: ALL_APP_TABS, canEdit: true, canChangeOwnPassword: true };
} else if (wPin && pass === wPin) {
matchedUser = 'workshop';
}
​if (matchedUser) {
try { sessionStorage.removeItem('fixhouse_manual_lock'); localStorage.setItem(SESSION_AUTH_KEY, String(Date.now())); } catch (err) {}
if (document.getElementById('loginTrustDeviceCb')?.checked && (matchedUser === 'admin' || matchedUser.role === 'master')) {
trustCurrentDeviceAction(true);
}
applyUserRolePermissions(matchedUser);
document.getElementById('dealerPortalOverlay')?.classList.add('hidden');
document.getElementById('customerRequestOverlay')?.classList.add('hidden');
document.getElementById('authLockScreen').classList.add('hidden');
if (errEl) errEl.classList.add('hidden');
if (passInp) passInp.value = '';
showToast('Sisteme hoş geldiniz!', 'success');
} else {
if (errEl) errEl.classList.remove('hidden');
if (passInp) passInp.select();
}
}
​function lockAppSession() {
try { sessionStorage.setItem('fixhouse_manual_lock', '1'); localStorage.removeItem(SESSION_AUTH_KEY); localStorage.removeItem('fixhouse_session_user'); } catch (e) {}
document.getElementById('authLockScreen').classList.remove('hidden');
setTimeout(() => document.getElementById('loginEmailInput')?.focus(), 100);
}
​const WA_LOCATIONS = [
{ value: 'all', label: 'Tüm Konumlar (Her Yerde)' },
{ value: 'cart', label: 'Sepet / Teklif Onayı' },
{ value: 'archive_prod', label: 'Üretim Arşivi — Üretimde' },
{ value: 'archive_ready', label: 'Üretim Arşivi — Montaja Hazır' },
{ value: 'archive_done', label: 'Üretim Arşivi — Teslim Edildi' },
{ value: 'ledger', label: 'Cari Defter — Ödeme / Bakiye' }
];
​const DEFAULT_WHATSAPP_TEMPLATES = [
{ id: 'wa-1', location: 'cart', title: '📍 Sipariş & Teklif Özeti', text: 'Sayın {MUSTERI}, Fix House olarak ölçünüzü ve sipariş detaylarınızı onayınıza sunuyoruz. Onayınızla birlikte üretime başlayacağız.' },
{ id: 'wa-2', location: 'archive_prod', title: '⚙️ Üretime Alındı', text: 'Sayın {MUSTERI}, siparişiniz atölyemizde üretime alınmıştır. Hazır olduğunda sizinle hemen iletişime geçeceğiz.' },
{ id: 'wa-3', location: 'archive_ready', title: '🚚 Montaja Hazır', text: 'Sayın {MUSTERI}, ürünlerinizin üretimi tamamlanmıştır ve montaja hazırdır. Uygun olduğunuz gün ve saati paylaşırsanız montaj ekibimizi yönlendirelim.' },
{ id: 'wa-4', location: 'archive_done', title: '✅ Teslimat & Memnuniyet', text: 'Sayın {MUSTERI}, montaj ve teslimat işleminiz tamamlanmıştır. Güle güle kullanmanızı diler, bizi tercih ettiğiniz için teşekkür ederiz.' },
{ id: 'wa-5', location: 'ledger', title: '💳 Bakiye / Ödeme Hatırlatma', text: 'Sayın {MUSTERI}, Fix House cari hesabınıza ait güncel kalan bakiyeniz {BAKIYE} TL'dir. Ödemeniz için teşekkür eder, iyi çalışmalar dileriz.' }
];
​const DEFAULT_SETTINGS = {
schemaVersion: SCHEMA_VERSION, appPin: "232323", montajPrice: 220, perakendePrice: 300, kdvRate: 20, minM2: 1.0,
whatsappTemplates: DEFAULT_WHATSAPP_TEMPLATES,
cutDeductions: {
plise: { dis: { tac: 8.0, dikme: 4.0, kanat: 8.5, tul: 4.5 }, ic: { tac: 0.0, dikme: 4.0, kanat: 0.5, tul: 3.5 } },
mentese: { dis: { tac: 5.0, dikme: 5.0, kanat: 9.0, tul: 5.0 }, ic: { tac: 0.0, dikme: 0.0, kanat: 4.0, tul: 0.0 } }
},
productGroups: [
{ id: "pg-plise", name: "Plise Sineklik Sistemi", accessories: [
{ id: "acc-profil", name: "Alüminyum Profil", unit: "Metre (m)", cost: 45 },
{ id: "acc-plise-tul", name: "Plise Tül", unit: "m²", cost: 35 },
{ id: "acc-polen-tul", name: "Polen Tülü (Fark)", unit: "m²", cost: 400 },
{ id: "acc-serit-miknatis", name: "Şerit Mıknatıs", unit: "Metre (m)", cost: 60 },
{ id: "acc-takoz", name: "Köşe Takozu", unit: "Adet", cost: 5 },
{ id: "acc-ip", name: "Plise İp", unit: "Metre (m)", cost: 2 }
]},
{ id: "pg-mentese", name: "Menteşeli Sineklik Sistemi", accessories: [
{ id: "acc-mentese-prof", name: "Menteşeli Profil", unit: "Metre (m)", cost: 35 },
{ id: "acc-duz-tul", name: "Düz Tül", unit: "m²", cost: 25 },
{ id: "acc-kedi-tul", name: "Kedi Tülü (Fark)", unit: "m²", cost: 260 },
{ id: "acc-mentese", name: "Menteşe Seti", unit: "Set", cost: 15 },
{ id: "acc-citcit", name: "Çıt Çıt Kilit", unit: "Adet", cost: 8 }
]}
],
curtainConfig: {
fixedM2Cost: 120,
retailMultiplier: 3,
pleatWidthMm: 20,
edgeHoleMarginCm: 5.0,
maxHoleSpacingCm: 35,
fabrics: [
{ id: 'cf-diamond', name: 'DIAMOND SERIES', m2Cost: 460, colors: ['Beyaz', '001 Krem', '002 Krem', '001 Gri', 'Antrasit', 'Açık Gri', 'Ara Gri', 'Siyah', 'Bej', 'Bronz', 'Kahve', 'Pudra', 'Yeşil', 'Mavi', 'Mudanya', 'Kırmızı'] },
{ id: 'cf-bambu', name: 'BAMBU SERIES', m2Cost: 550, colors: ['Beyaz', 'Ara Gri', 'Gri', 'Krem', 'Bej', 'Kahve', 'Antrasit'] },
{ id: 'cf-blackout', name: 'BLACKOUT', m2Cost: 964, colors: ['Krem', 'Gri', 'Antrasit', 'Kahve', 'Siyah'] },
{ id: 'cf-arda', name: 'ARDA SERIES', m2Cost: 640, colors: ['001 Beyaz', '002 Krem', '003 Bej', '004 Gri', '005 Antrasit'] },
{ id: 'cf-dark', name: 'DARK SERIES', m2Cost: 685, colors: ['Antrasit', 'Krem', 'Gri', 'Kahve'] },
{ id: 'cf-gold', name: 'GOLD SERIES', m2Cost: 640, colors: ['001', '002', '003', '004', '005'] },
{ id: 'cf-silver', name: 'SILVER SERIES', m2Cost: 640, colors: ['Beyaz', 'Gri', 'Krem', 'Ara Gri', 'Antrasit'] },
{ id: 'cf-reina', name: 'REINA SERIES', m2Cost: 550, colors: ['001 Beyaz', '002 Krem', '003 Bej', '004 Gri', '005 Antrasit', '006 Kahve', '007 Aragri'] },
{ id: 'cf-pars', name: 'TULLE PARS SERIES', m2Cost: 505, colors: ['001 Beyaz', '002 Krem', '003 Gri', '004 Antrasit', '005 Kahve'] },
{ id: 'cf-tulle', name: 'TULLE SERIES', m2Cost: 505, colors: ['Beyaz', 'Krem', 'Kahve', 'Gri', 'Antrasit'] },
{ id: 'cf-asel', name: 'ASEL SERIES', m2Cost: 640, colors: ['001 Beyaz', '002 Krem', '003 Bej', '004 Gri', '005 Antrasit'] },
{ id: 'cf-honeycomb', name: 'HONEYCOMB SERIES', m2Cost: 980, colors: ['Beyaz', 'Gri', 'Antrasit', 'Krem', 'Kahve'] },
{ id: 'cf-venus', name: 'VENÜS SERIES', m2Cost: 550, colors: ['001', '002', '003', '004', '005', '006', '007', '008'] },
{ id: 'cf-new', name: 'NEW SERIES', m2Cost: 455, colors: ['Beyaz', 'Krem', 'Gri', 'Antrasit'] },
{ id: 'cf-touch', name: 'TOUCH SERIES', m2Cost: 505, colors: ['Beyaz', 'Krem', 'Gri', 'Antrasit'] }
],
colors: ['BEYAZ', 'KREM', 'KAHVE', 'BRONZ', 'ANTRASİT', 'SİYAH', 'ELOKSAL', 'MAT SİYAH', 'ALTIN MEŞE'],
colorImages: {},
mountTypes: [
{ id: 'mt-1', name: 'Vidalı sistem', fee: 100 },
{ id: 'mt-2', name: 'Yapıştırmalı sistem', fee: 100 },
{ id: 'mt-3', name: 'Portraylı', fee: 100 },
{ id: 'mt-4', name: 'Kancalı', fee: 100 },
{ id: 'mt-5', name: 'Çiftli', fee: 100 }
],
mechanisms: [
{ id: 'cm-1', name: 'İpli Sistem', extraCost: 0 },
{ id: 'cm-2', name: 'Tutamaklı (Zincirsiz)', extraCost: 40 },
{ id: 'cm-3', name: 'Çift Yönlü (Up-Down)', extraCost: 85 }
]
},
masterEmail: 'kadir.yildirim23@gmail.com', masterPassword: '903703', dealerPin: '2323', authorizedUsers: [], workshopPin: '', priceHistory: [], customerSineklikM2Price: 280, customerCurtainM2Multiplier: 0, productImages: { plise: '', menteseli: '' }, sineklikProfileImages: { Beyaz: '', Antrasit: '', Kahverengi: '' }, googleReviewUrl: '', secretaryGreeting: 'Fix House Elazığ — Bizi tercih ettiğiniz için teşekkür ederiz.', whatsappWebhookUrl: '', stock: [
{ id: 'stk-plise-prof', category: 'sineklik', name: 'Plise Profil (6m)', unit: 'Boy', qty: 50, minAlert: 10 },
{ id: 'stk-mentese-prof', category: 'sineklik', name: 'Menteşeli Profil (6m)', unit: 'Boy', qty: 30, minAlert: 8 },
{ id: 'stk-plise-tul', category: 'sineklik', name: 'Plise Tül', unit: 'm²', qty: 120, minAlert: 25 },
{ id: 'stk-fiber-tul', category: 'sineklik', name: 'Fiberglass Tül', unit: 'm²', qty: 80, minAlert: 20 },
{ id: 'stk-ip', category: 'sineklik', name: 'Plise İp', unit: 'm', qty: 500, minAlert: 100 },
{ id: 'stk-perde-kumas', category: 'perde', name: 'Plise Perde Kumaş', unit: 'm²', qty: 100, minAlert: 20 },
{ id: 'stk-perde-kasa', category: 'perde', name: 'Plise Perde Kasa Profili (6m)', unit: 'Boy', qty: 30, minAlert: 6 },
{ id: 'stk-perde-kanat', category: 'perde', name: 'Plise Perde Hareket Profili (6m)', unit: 'Boy', qty: 30, minAlert: 6 },
{ id: 'stk-perde-ip', category: 'perde', name: 'Plise Perde İp & Mekanizma', unit: 'm', qty: 300, minAlert: 60 },
{ id: 'stk-perde-montaj', category: 'perde', name: 'Plise Perde Montaj Ayağı / Portray', unit: 'Adet', qty: 150, minAlert: 30 }
],
trustedDevices: [], accessLogs: [], cart: [], productionArchive: [], expenses: [], personalExpenses: [], customers: [], deletedIds: []
};
​let dbRef = null;
let isCloudSynced = false;
let isApplyingRemote = false;
let lastKnownCloudCustomerCount = 0;
let currentConsumptionMode = 'active';
let cloudPushTimer = null;
​function scheduleCloudPush(cleanData) {
if (!dbRef || isApplyingRemote) return;
clearTimeout(cloudPushTimer);
cloudPushTimer = setTimeout(() => {
if (!dbRef || isApplyingRemote) return;
dbRef.set(cleanData).then(() => publishPublicPricing()).catch(err => console.error("Cloud push error:", err));
}, 700);
}
​function toSafeArray(val) {
if (!val) return [];
if (Array.isArray(val)) return val.filter(Boolean);
if (typeof val === 'object') return Object.values(val).filter(Boolean);
return [];
}
​function getActiveCloudConfig() {
const saved = safeJsonParse(readStorageValue(CLOUD_CONFIG_KEY, '{}'), {});
return {
databaseURL: sanitizeText(saved.databaseURL || BUILTIN_CLOUD_CONFIG.databaseURL).replace(//+$/, ''),
apiKey: sanitizeText(saved.apiKey || BUILTIN_CLOUD_CONFIG.apiKey),
projectId: sanitizeText(saved.projectId || BUILTIN_CLOUD_CONFIG.projectId),
googleSheetsUrl: sanitizeText(saved.googleSheetsUrl || BUILTIN_CLOUD_CONFIG.googleSheetsUrl)
};
}
​function resolveDataConflict(localData, cloudData) {
if (!cloudData) return localData;
if (!localData) return cloudData;
​const localTime = localData.updatedAt ? new Date(localData.updatedAt).getTime() : 0;
const cloudTime = cloudData.updatedAt ? new Date(cloudData.updatedAt).getTime() : 0;
const deletedSet = new Set([...toSafeArray(localData.deletedIds), ...toSafeArray(cloudData.deletedIds)]);
​const cartMap = new Map();
toSafeArray(localData.cart).forEach(o => { if (o && o.id && !deletedSet.has(o.id)) cartMap.set(o.id, o); });
toSafeArray(cloudData.cart).forEach(o => {
if (o && o.id && !deletedSet.has(o.id)) {
const ex = cartMap.get(o.id);
const oTime = o.updatedAtMs || cloudTime;
const exTime = ex ? (ex.updatedAtMs || localTime) : 0;
if (!ex || oTime >= exTime) cartMap.set(o.id, o);
}
});
​const archiveMap = new Map();
toSafeArray(localData.productionArchive).forEach(o => { if (o && o.id && !deletedSet.has(o.id)) archiveMap.set(o.id, o); });
toSafeArray(cloudData.productionArchive).forEach(o => {
if (o && o.id && !deletedSet.has(o.id)) {
const ex = archiveMap.get(o.id);
const oTime = o.updatedAtMs || cloudTime;
const exTime = ex ? (ex.updatedAtMs || localTime) : 0;
if (!ex || oTime >= exTime) archiveMap.set(o.id, o);
}
});
​const expMap = new Map();
toSafeArray(localData.expenses).forEach(e => { if (e && e.id && !deletedSet.has(e.id)) expMap.set(e.id, e); });
toSafeArray(cloudData.expenses).forEach(e => {
if (e && e.id && !deletedSet.has(e.id)) {
const ex = expMap.get(e.id);
const eTime = e.updatedAtMs || cloudTime;
const exTime = ex ? (ex.updatedAtMs || localTime) : 0;
if (!ex || eTime >= exTime) expMap.set(e.id, e);
}
});
​const pExpMap = new Map();
toSafeArray(localData.personalExpenses).forEach(e => { if (e && e.id && !deletedSet.has(e.id)) pExpMap.set(e.id, e); });
toSafeArray(cloudData.personalExpenses).forEach(e => {
if (e && e.id && !deletedSet.has(e.id)) {
const ex = pExpMap.get(e.id);
const eTime = e.updatedAtMs || cloudTime;
const exTime = ex ? (ex.updatedAtMs || localTime) : 0;
if (!ex || eTime >= exTime) pExpMap.set(e.id, e);
}
});
​const custMap = new Map();
toSafeArray(localData.customers).forEach(c => { if (c && c.id && !deletedSet.has(c.id)) custMap.set(c.id, JSON.parse(JSON.stringify(c))); });
toSafeArray(cloudData.customers).forEach(c => {
if (c && c.id && !deletedSet.has(c.id)) {
if (!custMap.has(c.id)) {
custMap.set(c.id, JSON.parse(JSON.stringify(c)));
} else {
const ex = custMap.get(c.id);
const txMap = new Map();
toSafeArray(ex.transactions).forEach(tx => { if (tx && tx.id && !deletedSet.has(tx.id)) txMap.set(tx.id, tx); });
toSafeArray(c.transactions).forEach(tx => { if (tx && tx.id && !deletedSet.has(tx.id)) txMap.set(tx.id, tx); });
const baseC = cloudTime >= localTime ? c : ex;
custMap.set(c.id, { ...baseC, transactions: Array.from(txMap.values()) });
}
}
});
​const base = cloudTime >= localTime ? { ...localData, ...cloudData } : { ...cloudData, ...localData };
base.cart = Array.from(cartMap.values()).sort((a, b) => (b.createdAtMs || 0) - (a.createdAtMs || 0));
base.productionArchive = Array.from(archiveMap.values()).sort((a, b) => (b.archivedAtMs || b.createdAtMs || 0) - (a.archivedAtMs || a.createdAtMs || 0));
base.expenses = Array.from(expMap.values()).sort((a, b) => (a.dueDate || '').localeCompare(b.dueDate || ''));
base.personalExpenses = Array.from(pExpMap.values()).sort((a, b) => (a.dueDate || '').localeCompare(b.dueDate || ''));
if (!Array.isArray(base.stock) || !base.stock.length) base.stock = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.stock));
base.customers = Array.from(custMap.values());
base.deletedIds = Array.from(deletedSet).slice(-200);
base.updatedAt = new Date(Math.max(localTime, cloudTime, Date.now())).toISOString();
return base;
}
​function markIdDeleted(id) {
if (!id) return;
if (!Array.isArray(appSettings.deletedIds)) appSettings.deletedIds = [];
if (!appSettings.deletedIds.includes(id)) appSettings.deletedIds.push(id);
}
​function connectFirebaseDatabase(cfg) {
if (!cfg || !window.firebase) return null;
const fbCfg = { apiKey: cfg.apiKey, databaseURL: cfg.databaseURL, projectId: cfg.projectId || 'fixhouse-f2f29' };
if (!firebase.apps.length) firebase.initializeApp(fbCfg);
return firebase.database().ref(CLOUD_SYNC_ROOT);
}
​function applyCloudStateFromSnapshot(snapshot) {
const dot = document.getElementById('syncDot'), txt = document.getElementById('syncText');
const cloudData = snapshot && typeof snapshot.val === 'function' ? snapshot.val() : null;
​if (!cloudData) {
if (dot) dot.className = 'w-2 h-2 rounded-full bg-emerald-500 inline-block';
if (txt) txt.innerText = 'Bulut Aktif';
if (dbRef) dbRef.set(JSON.parse(JSON.stringify(appSettings))).catch(e => console.error(e));
return;
}
​lastKnownCloudCustomerCount = toSafeArray(cloudData.customers).length;
​isApplyingRemote = true;
try {
const merged = resolveDataConflict(appSettings, cloudData);
appSettings = StorageManager.migrateAndHeal(merged);
const afterHash = stableHash({ c: appSettings.cart, a: appSettings.productionArchive, e: appSettings.expenses, pe: appSettings.personalExpenses, u: appSettings.customers });
​writeStorageValue(STORAGE_KEY, appSettings);
refreshAllUI();
​const cloudHash = stableHash({
c: toSafeArray(cloudData.cart),
a: toSafeArray(cloudData.productionArchive),
e: toSafeArray(cloudData.expenses),
pe: toSafeArray(cloudData.personalExpenses),
u: toSafeArray(cloudData.customers)
});
if (afterHash !== cloudHash && dbRef) {
scheduleCloudPush(JSON.parse(JSON.stringify(appSettings)));
}
} finally {
isApplyingRemote = false;
}
​if (dot) dot.className = 'w-2 h-2 rounded-full bg-emerald-500 inline-block';
if (txt) txt.innerText = 'Bulut Aktif';
isCloudSynced = true;
dismissErrorBanner();
}
​let dealerOrdersListenerAttached = false;
let publicPricingListenerAttached = false;
​function publishPublicPricing() {
try {
if (!window.firebase || !firebase.apps.length) return;
const user = firebase.auth ? firebase.auth().currentUser : null;
if (user && user.isAnonymous) return; // Only Admin publishes pricing
const payload = {
montajPrice: safeNumber(appSettings.montajPrice, 220),
customerSineklikM2Price: safeNumber(appSettings.customerSineklikM2Price, safeNumber(appSettings.perakendePrice, 280)),
customerCurtainM2Multiplier: safeNumber(appSettings.customerCurtainM2Multiplier, 0),
productImages: appSettings.productImages || { plise: '', menteseli: '' },
sineklikProfileImages: appSettings.sineklikProfileImages || { Beyaz: '', Antrasit: '', Kahverengi: '' },
minM2: safeNumber(appSettings.minM2, 1.0),
productGroups: toSafeArray(appSettings.productGroups),
curtainSettings: appSettings.curtainSettings || DEFAULT_CURTAIN_SETTINGS,
curtainConfig: appSettings.curtainConfig || DEFAULT_SETTINGS.curtainConfig,
updatedAtMs: Date.now()
};
firebase.database().ref('publicPricing').set(JSON.parse(JSON.stringify(payload))).catch(() => {});
} catch (e) {}
}
​function attachPublicPricingListener() {
if (publicPricingListenerAttached || !window.firebase || !firebase.apps.length) return;
publicPricingListenerAttached = true;
firebase.database().ref('publicPricing').on('value', snap => {
const pub = snap.val();
if (!pub) return;
if (pub.montajPrice !== undefined) appSettings.montajPrice = safeNumber(pub.montajPrice, appSettings.montajPrice);
if (pub.minM2 !== undefined) appSettings.minM2 = safeNumber(pub.minM2, appSettings.minM2);
if (Array.isArray(pub.productGroups) && pub.productGroups.length) appSettings.productGroups = pub.productGroups;
if (pub.curtainSettings) appSettings.curtainSettings = pub.curtainSettings;
if (pub.curtainConfig) appSettings.curtainConfig = pub.curtainConfig;
if (pub.customerSineklikM2Price !== undefined) appSettings.customerSineklikM2Price = safeNumber(pub.customerSineklikM2Price, appSettings.customerSineklikM2Price);
if (pub.customerCurtainM2Multiplier !== undefined) appSettings.customerCurtainM2Multiplier = safeNumber(pub.customerCurtainM2Multiplier, 0);
if (pub.productImages) appSettings.productImages = pub.productImages;
if (pub.sineklikProfileImages) appSettings.sineklikProfileImages = pub.sineklikProfileImages;
if (!document.getElementById('dealerPortalOverlay')?.classList.contains('hidden')) {
recalculateDealerAll();
}
}, () => {});
}
​function attachDealerOrdersListener() {
if (dealerOrdersListenerAttached || !window.firebase || !firebase.apps.length) return;
dealerOrdersListenerAttached = true;
firebase.database().ref('dealerOrders').on('value', snap => {
const ordersObj = snap.val();
if (!ordersObj || typeof ordersObj !== 'object') return;
const keys = Object.keys(ordersObj);
if (!keys.length) return;
let addedCount = 0;
if (!Array.isArray(appSettings.cart)) appSettings.cart = [];
keys.forEach(k => {
const ord = ordersObj[k];
if (ord && ord.id && !appSettings.cart.some(x => x.id === ord.id)) {
appSettings.cart.unshift(ord);
addedCount++;
}
firebase.database().ref('dealerOrders/' + k).remove().catch(() => {});
});
if (addedCount > 0) {
StorageManager.save(appSettings);
if (typeof renderCartUI === 'function') renderCartUI();
showToast(${addedCount} yeni portal / müşteri talebi sepete düştü!, 'success');
}
}, () => {});
}
​function openFirebaseAdminAuthModal() {
document.getElementById('fbAdminAuthErr')?.classList.add('hidden');
document.getElementById('firebaseAdminAuthModal')?.classList.remove('hidden');
}
​function closeFirebaseAdminAuthModal() {
document.getElementById('firebaseAdminAuthModal')?.classList.add('hidden');
}
​function handleFirebaseAdminLogin(e) {
e.preventDefault();
const email = (document.getElementById('fbAdminEmail')?.value || '').trim();
const pass = document.getElementById('fbAdminPassword')?.value || '';
const errEl = document.getElementById('fbAdminAuthErr');
if (!window.firebase || !firebase.auth) return;
firebase.auth().signInWithEmailAndPassword(email, pass).then(() => {
closeFirebaseAdminAuthModal();
showToast('Yetkili bulut oturumu açıldı!', 'success');
dealerOrdersListenerAttached = false;
initCloudSync();
}).catch(err => {
if (errEl) {
errEl.textContent = 'Giriş başarısız: ' + (err.message || 'Bilgileri kontrol edin.');
errEl.classList.remove('hidden');
}
});
}
​function initCloudSync() {
const dot = document.getElementById('syncDot'), txt = document.getElementById('syncText');
const cfg = getActiveCloudConfig();
try {
dbRef = connectFirebaseDatabase(cfg);
if (!dbRef) {
if (dot) dot.className = "w-2 h-2 rounded-full bg-slate-400 inline-block";
if (txt) txt.innerText = "Yerel Mod";
return;
}
if (dot) dot.className = "w-2 h-2 rounded-full bg-amber-400 inline-block animate-pulse";
if (txt) txt.innerText = "Bağlanıyor...";
​const startListeners = () => {
attachPublicPricingListener();
dbRef.off('value');
dbRef.on('value', snap => {
applyCloudStateFromSnapshot(snap);
publishPublicPricing();
attachDealerOrdersListener();
}, err => {
if (err && String(err.code || err.message || '').toLowerCase().includes('permission')) {
if (dot) dot.className = "w-2 h-2 rounded-full bg-amber-500 inline-block";
if (txt) txt.innerText = "Admin Girişi Gerekli";
const lockHidden = document.getElementById('authLockScreen')?.classList.contains('hidden');
if (lockHidden) openFirebaseAdminAuthModal();
} else {
if (dot) dot.className = "w-2 h-2 rounded-full bg-amber-500 inline-block";
if (txt) txt.innerText = "Çevrimdışı";
}
});
};
​if (firebase.auth) {
const user = firebase.auth().currentUser;
if (!user) {
firebase.auth().signInAnonymously().then(startListeners).catch(startListeners);
} else {
startListeners();
}
} else {
startListeners();
}
} catch (e) {
if (dot) dot.className = "w-2 h-2 rounded-full bg-slate-400 inline-block";
if (txt) txt.innerText = "Yerel Mod";
}
}
​function forceManualSync() {
if (!dbRef) initCloudSync();
if (!dbRef) { showToast('Yerel mod aktif.', 'info'); return; }
const txt = document.getElementById('syncText');
if (txt) txt.innerText = "Eşitleniyor...";
dbRef.once('value').then(snap => {
applyCloudStateFromSnapshot(snap);
return dbRef.set(JSON.parse(JSON.stringify(appSettings)));
}).then(() => {
if (txt) txt.innerText = "Bulut Aktif";
showToast('Veriler bulut ile eşitlendi.', 'success');
}).catch(err => {
showToast('Eşitleme başarısız: ' + err.message, 'error');
});
}
​function clearCloudConfig() {
SecureStorage.remove(CLOUD_CONFIG_KEY);
location.reload();
}
​function openCloudConfigModal() {
const cfg = getActiveCloudConfig();
document.getElementById('firebaseDbUrlInput').value = cfg.databaseURL || '';
document.getElementById('firebaseApiKeyInput').value = cfg.apiKey || '';
document.getElementById('firebaseProjectIdInput').value = cfg.projectId || '';
document.getElementById('googleSheetsUrlInput').value = cfg.googleSheetsUrl || '';
document.getElementById('cloudConfigModal').classList.remove('hidden');
}
function closeCloudConfigModal() { document.getElementById('cloudConfigModal').classList.add('hidden'); }
function saveAndConnectCloud() {
const rawCfg = {
databaseURL: sanitizeText(document.getElementById('firebaseDbUrlInput').value).replace(//+$/, ''),
apiKey: sanitizeText(document.getElementById('firebaseApiKeyInput').value),
projectId: sanitizeText(document.getElementById('firebaseProjectIdInput').value),
googleSheetsUrl: sanitizeText(document.getElementById('googleSheetsUrlInput').value)
};
writeStorageValue(CLOUD_CONFIG_KEY, rawCfg);
closeCloudConfigModal();
location.reload();
}
​function triggerSheetSync(action, payload) {
const cfg = getActiveCloudConfig();
if (!cfg.googleSheetsUrl) return;
fetch(cfg.googleSheetsUrl, { method: 'POST', mode: 'no-cors', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ action, payload }) }).catch(e => console.error(e));
}
​const StorageManager = {
load() {
const parsed = safeJsonParse(readStorageValue(STORAGE_KEY, null), null);
return (!parsed || typeof parsed !== 'object') ? JSON.parse(JSON.stringify(DEFAULT_SETTINGS)) : this.migrateAndHeal(parsed);
},
migrateAndHeal(data) {
if (!data || typeof data !== 'object') return JSON.parse(JSON.stringify(DEFAULT_SETTINGS));
const m = JSON.parse(JSON.stringify(DEFAULT_SETTINGS));
if (data.appPin) m.appPin = sanitizeText(data.appPin);
if (data.montajPrice !== undefined) m.montajPrice = safeNumber(data.montajPrice, 220);
if (data.perakendePrice !== undefined) m.perakendePrice = safeNumber(data.perakendePrice, 300);
if (data.kdvRate !== undefined) m.kdvRate = safeNumber(data.kdvRate, 20);
if (data.minM2 !== undefined) m.minM2 = safeNumber(data.minM2, 1.0);
if (data.cutDeductions && typeof data.cutDeductions === 'object') m.cutDeductions = data.cutDeductions;
if (toSafeArray(data.productGroups).length > 0) m.productGroups = toSafeArray(data.productGroups);
if (toSafeArray(data.whatsappTemplates).length > 0) {
m.whatsappTemplates = toSafeArray(data.whatsappTemplates).map(t => ({
...t,
location: t.location || 'all'
}));
} else {
m.whatsappTemplates = JSON.parse(JSON.stringify(DEFAULT_WHATSAPP_TEMPLATES));
}
if (data.curtainConfig && typeof data.curtainConfig === 'object') {
const isLegacyCatalog = safeNumber(data.schemaVersion, 0) < SCHEMA_VERSION;
m.curtainConfig = {
fixedM2Cost: safeNumber(data.curtainConfig.fixedM2Cost, 120),
retailMultiplier: Math.max(1, safeNumber(data.curtainConfig.retailMultiplier, 3)),
pleatWidthMm: Math.max(10, safeNumber(data.curtainConfig.pleatWidthMm, 20)),
edgeHoleMarginCm: Math.max(1, safeNumber(data.curtainConfig.edgeHoleMarginCm, 5.0)),
maxHoleSpacingCm: Math.max(15, safeNumber(data.curtainConfig.maxHoleSpacingCm, 35)),
fabrics: isLegacyCatalog ? m.curtainConfig.fabrics : (toSafeArray(data.curtainConfig.fabrics).length ? toSafeArray(data.curtainConfig.fabrics).map(f => ({ ...f, colors: toSafeArray(f.colors).length ? toSafeArray(f.colors) : ['Beyaz', 'Krem', 'Gri', 'Antrasit'] })) : m.curtainConfig.fabrics),
colors: isLegacyCatalog ? m.curtainConfig.colors : (toSafeArray(data.curtainConfig.colors).length ? toSafeArray(data.curtainConfig.colors) : m.curtainConfig.colors),
colorImages: (data.curtainConfig.colorImages && typeof data.curtainConfig.colorImages === 'object') ? data.curtainConfig.colorImages : {},
mountTypes: isLegacyCatalog ? m.curtainConfig.mountTypes : (toSafeArray(data.curtainConfig.mountTypes).length ? toSafeArray(data.curtainConfig.mountTypes) : m.curtainConfig.mountTypes),
mechanisms: toSafeArray(data.curtainConfig.mechanisms).length ? toSafeArray(data.curtainConfig.mechanisms) : m.curtainConfig.mechanisms
};
}
m.cart = toSafeArray(data.cart).map(o => ({ ...o, items: toSafeArray(o.items) }));
m.productionArchive = toSafeArray(data.productionArchive).map(o => ({ ...o, items: toSafeArray(o.items), archiveStatus: o.archiveStatus || 'Üretimde' }));
m.expenses = toSafeArray(data.expenses).map(e => ({ ...e, status: e.status || 'pending' }));
m.personalExpenses = toSafeArray(data.personalExpenses).map(e => ({ ...e, status: e.status || 'pending' }));
const rawStock = toSafeArray(data.stock);
if (rawStock.length) {
m.stock = rawStock.map(s => ({ ...s, category: s.category || (String(s.id || '').startsWith('stk-perde') ? 'perde' : 'sineklik') }));
DEFAULT_SETTINGS.stock.forEach(defS => {
if (!m.stock.some(x => x.id === defS.id)) m.stock.push(JSON.parse(JSON.stringify(defS)));
});
} else {
m.stock = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.stock));
}
m.masterEmail = sanitizeText(data.masterEmail || 'kadir.yildirim23@gmail.com');
m.masterPassword = sanitizeText(data.masterPassword || '903703');
m.dealerPin = sanitizeText(data.dealerPin || '2323');
m.authorizedUsers = toSafeArray(data.authorizedUsers);
m.workshopPin = sanitizeText(data.workshopPin || '');
m.priceHistory = toSafeArray(data.priceHistory).slice(0, 20);
m.customerSineklikM2Price = safeNumber(data.customerSineklikM2Price, safeNumber(m.perakendePrice, 280));
m.customerCurtainM2Multiplier = safeNumber(data.customerCurtainM2Multiplier, 0);
m.productImages = (data.productImages && typeof data.productImages === 'object') ? { plise: data.productImages.plise || '', menteseli: data.productImages.menteseli || '' } : { plise: '', menteseli: '' };
m.sineklikProfileImages = (data.sineklikProfileImages && typeof data.sineklikProfileImages === 'object') ? { Beyaz: data.sineklikProfileImages.Beyaz || '', Antrasit: data.sineklikProfileImages.Antrasit || '', Kahverengi: data.sineklikProfileImages.Kahverengi || '' } : { Beyaz: '', Antrasit: '', Kahverengi: '' };
m.googleReviewUrl = sanitizeText(data.googleReviewUrl || '');
m.secretaryGreeting = sanitizeText(data.secretaryGreeting || DEFAULT_SETTINGS.secretaryGreeting);
m.whatsappWebhookUrl = sanitizeText(data.whatsappWebhookUrl || '');
m.customers = toSafeArray(data.customers).map(c => ({ ...c, category: c.category || 'standard', transactions: toSafeArray(c.transactions) }));
m.trustedDevices = toSafeArray(data.trustedDevices);
m.accessLogs = toSafeArray(data.accessLogs).slice(0, 120);
m.deletedIds = toSafeArray(data.deletedIds);
m.updatedAt = data.updatedAt || new Date().toISOString();
m.schemaVersion = SCHEMA_VERSION;
return m;
},
save(data) {
try {
const cleanData = JSON.parse(JSON.stringify(data || DEFAULT_SETTINGS));
cleanData.updatedAt = new Date().toISOString();
createAutoBackup(cleanData);
writeStorageValue(STORAGE_KEY, cleanData);
if (dbRef && !isApplyingRemote) {
scheduleCloudPush(cleanData);
}
return true;
} catch (e) { return false; }
}
};
​let appSettings = StorageManager.load();
let currentRowId = 0, isProcessing = false, activeCustomerStatementId = null, currentLedgerSubCat = 'standard', editCustomerModeId = null, activeWaOrderId = null, formDraftTimer = null, rowCalcTimers = {};
​function debouncedSaveFormDraft() { clearTimeout(formDraftTimer); formDraftTimer = setTimeout(saveFormDraft, 400); }
function debouncedCalculateRow(rowId) { if (rowCalcTimers[rowId]) clearTimeout(rowCalcTimers[rowId]); rowCalcTimers[rowId] = setTimeout(() => { calculateRow(rowId); saveFormDraft(); }, 300); }
function debouncedCalculateGrandTotal() { clearTimeout(formDraftTimer); formDraftTimer = setTimeout(() => { calculateAllRows(); saveFormDraft(); }, 300); }
​function computeRowFinancials(data, settings) {
let tac = "-", dikme = "-", kanat = "-", tul = "-", ip = "-", m2 = 0, price = 0;
const { pT, mT, en, boy, qty, dir, menteseliTip, tulType, magnetType, caseType, customAccessories, tariff } = data;
if (!mT || !pT || en <= 0 || boy <= 0) return { tac, dikme, kanat, tul, ip, m2, price };
​const isDikey = (pT === 'plise' && dir === 'dikey');
const pCut = settings.cutDeductions?.plise || DEFAULT_SETTINGS.cutDeductions.plise;
const mCut = settings.cutDeductions?.mentese || DEFAULT_SETTINGS.cutDeductions.mentese;
​if (pT === 'plise') {
m2 = ((!isDikey ? ((en * 2) + (boy * 3)) : ((en * 3) + (boy * 2))) / 100) * qty;
const katSayisi = isDikey ? Math.floor((boy / 2.5) - 2) : Math.floor((en / 2.5) - 2);
if (mT === 'ic') {
tac = (en + pCut.ic.tac).toFixed(1); dikme = (boy + pCut.ic.dikme).toFixed(1);
kanat = isDikey ? (en - pCut.ic.kanat).toFixed(1) : (boy - pCut.ic.kanat).toFixed(1);
tul = isDikey ? (en + pCut.ic.tul).toFixed(1) : (boy + pCut.ic.tul).toFixed(1);
ip = ${(en + boy + 26).toFixed(0)}cm / ${katSayisi}k;
} else {
tac = (en - pCut.dis.tac).toFixed(1); dikme = (boy - pCut.dis.dikme).toFixed(1);
kanat = isDikey ? (en - pCut.dis.kanat).toFixed(1) : (boy - pCut.dis.kanat).toFixed(1);
tul = isDikey ? (en - pCut.dis.tul).toFixed(1) : (boy - pCut.dis.tul).toFixed(1);
ip = ${(en + boy + 10).toFixed(0)}cm / ${katSayisi}k;
}
} else {
let isKapi = (menteseliTip || '').includes('kapi');
m2 = ((isKapi ? ((en * 4) + (boy * 2)) : ((en * 2) + (boy * 2))) / 100) * qty;
if (mT === 'dis') {
tac = (en - mCut.dis.tac).toFixed(1); dikme = (boy - mCut.dis.dikme).toFixed(1);
kanat = (boy - mCut.dis.kanat).toFixed(1); tul = (boy - mCut.dis.tul).toFixed(1); ip = "Sabit";
} else {
tac = (en + mCut.ic.tac).toFixed(1); dikme = (boy + mCut.ic.dikme).toFixed(1);
kanat = (boy - mCut.ic.kanat).toFixed(1); tul = (boy + mCut.ic.tul).toFixed(1); ip = "Sabit";
}
}
​if (!tariff) return { tac, dikme, kanat, tul, ip, m2, price: 0 };
let uP = tariff === 'montajli' ? settings.montajPrice : settings.perakendePrice;
price = m2 * uP;
​if (pT === 'plise' && tulType === 'polen') price += Math.max(((en * boy) / 10000) * qty, settings.minM2) * getRecipeCost('pg-plise', 'acc-polen-tul');
if (pT === 'menteseli' && tulType === 'kedi') price += Math.max(((en * boy) / 10000) * qty, settings.minM2) * getRecipeCost('pg-mentese', 'acc-kedi-tul');
if (pT === 'plise' && magnetType === 'var') price += (((isDikey ? ((en * 3) + (boy * 2)) : ((en * 2) + (boy * 3))) / 100) * getRecipeCost('pg-plise', 'acc-serit-miknatis')) * qty;
if (caseType === 'kasali') price *= 2;
(customAccessories || []).forEach(acc => { price += (acc.cost || 0) * (acc.qty || 1) * qty; });
return { tac, dikme, kanat, tul, ip, m2, price };
}
​window.addEventListener('afterprint', () => {
['printContainerA4', 'printContainerZebra', 'printContainerA5Receipt'].forEach(id => {
const el = document.getElementById(id);
if (el) el.innerHTML = '';
});
});
​window.addEventListener('DOMContentLoaded', () => {
checkSessionAuth();
logAccessEvent(new URLSearchParams(window.location.search).get('takip') ? 'Sipariş Takip Linki' : 'ERP Girişi');
updateClock(); setInterval(updateClock, 1000);
const expDateEl = document.getElementById('expDueDateInput');
if (expDateEl && !expDateEl.value) expDateEl.value = new Date().toISOString().slice(0, 10);
initCloudSync(); restoreFormDraft(); addCurtainRow(); refreshAllUI(); setupCustomerAutocomplete();
setTimeout(notifyUpcomingExpensesOnLoad, 800);
});
​function refreshAllUI() {
applySettingsToUI(); renderWhatsAppTemplatesUI(); renderProductRecipes(); renderCurtainSettingsUI(); refreshCurtainRowDropdowns(); if (!document.getElementById('dealerPortalOverlay')?.classList.contains('hidden')) recalculateDealerAll(); populateExistingCustomerDropdowns(); renderCartUI(); renderArchiveUI(); renderLedgerUI(); renderExpensesUI(); calculateMaterialConsumption();
if (activeCustomerStatementId) {
const c = (appSettings.customers || []).find(x => x.id === activeCustomerStatementId);
if (c) renderCustomerModalTransactions(c);
}
}
​document.body.addEventListener('focusin', e => { if (e.target.tagName === 'INPUT' && ['number','tel','text'].includes(e.target.type)) setTimeout(() => e.target.select(), 10); });
document.body.addEventListener('keydown', e => {
if (e.key === 'Enter' && e.target.tagName === 'INPUT' && e.target.id !== 'loginEmailInput' && e.target.id !== 'loginPasswordInput' && e.target.id !== 'customDialogInput') {
e.preventDefault();
const f = Array.from(document.querySelectorAll('input:not([disabled]):not([type="hidden"]), select:not([disabled])'));
const i = f.indexOf(e.target);
if (i > -1 && i + 1 < f.length) f[i + 1].focus(); else e.target.blur();
}
});
​function bindCustomerAutocompletePair(nameId, phoneId, addrId, boxId, onSelectDone) {
const nameInput = document.getElementById(nameId), phoneInput = document.getElementById(phoneId);
if (!nameInput || !phoneInput) return;
const box = document.createElement('div');
box.id = boxId;
box.className = 'absolute z-50 w-full bg-white border border-slate-200 shadow-xl rounded-xl max-h-48 overflow-y-auto hidden mt-1 left-0';
nameInput.parentElement.style.position = 'relative'; phoneInput.parentElement.style.position = 'relative';
​function filterC(q) {
if (!q || q.length < 2) return [];
const lq = q.toLowerCase();
return toSafeArray(appSettings.customers).filter(c => String(c.name || '').toLowerCase().includes(lq) || (c.phone && String(c.phone).includes(lq))).slice(0, 6);
}
function renderS(m, target) {
if (!m.length) return box.classList.add('hidden');
box.innerHTML = m.map(c => <div class="p-3 border-b border-slate-100 hover:bg-petrol-50 cursor-pointer transition flex flex-col" onclick="applySelectedCustomerTo('${c.id}', '${nameId}', '${phoneId}', '${addrId}', '${boxId}')"><span class="font-bold text-petrol-900 text-xs flex items-center gap-1.5"><i class="fa-solid fa-user text-petrol-500"></i> ${escapeHTML(c.name)}</span><span class="text-[10px] text-slate-500 font-semibold mt-0.5">${escapeHTML(c.phone || '-')} • ${escapeHTML(c.address || 'Adres Yok')}</span></div>).join('');
target.parentElement.appendChild(box); box.classList.remove('hidden');
}
nameInput.addEventListener('input', e => renderS(filterC(e.target.value), nameInput));
phoneInput.addEventListener('input', e => renderS(filterC(e.target.value), phoneInput));
document.addEventListener('click', e => { if (e.target !== nameInput && e.target !== phoneInput && !box.contains(e.target)) box.classList.add('hidden'); });
}
​function setupCustomerAutocomplete() {
bindCustomerAutocompletePair('custName', 'custPhone', 'custAddress', 'customerSuggestions');
bindCustomerAutocompletePair('curtCustName', 'curtCustPhone', 'curtCustAddress', 'curtCustomerSuggestions');
}
​window.applySelectedCustomerTo = function(id, nameId, phoneId, addrId, boxId) {
const c = toSafeArray(appSettings.customers).find(x => x.id === id);
if (c) {
const nEl = document.getElementById(nameId), pEl = document.getElementById(phoneId), aEl = document.getElementById(addrId), bEl = document.getElementById(boxId);
if (nEl) nEl.value = c.name;
if (pEl) pEl.value = c.phone || '';
if (aEl) aEl.value = c.address || '';
if (bEl) bEl.classList.add('hidden');
if (nameId === 'custName') debouncedSaveFormDraft();
}
};
​function saveFormDraft() {
try {
const draftData = {
custName: document.getElementById('custName')?.value || '', custPhone: document.getElementById('custPhone')?.value || '', custAddress: document.getElementById('custAddress')?.value || '',
salesTariff: document.getElementById('salesTariff')?.value || '', extraLabor: document.getElementById('extraLabor')?.value || '0', kdvStatus: document.getElementById('kdvStatus')?.value || 'haric', rows: []
};
document.querySelectorAll('#measureRowsContainer > div').forEach(c => {
let accs = []; c.querySelectorAll('.custom-acc-item').forEach(it => { let s = it.querySelector('.acc-select'); if (s && s.value) accs.push({ accId: s.value, qty: parseInt(it.querySelector('.acc-qty').value) || 1 }); });
draftData.rows.push({
qty: c.querySelector('.inp-qty')?.value || 1, pType: c.querySelector('.product-type')?.value || '', mType: c.querySelector('.measure-type')?.value || '', color: c.querySelector('.color-type')?.value || '',
dir: c.querySelector('.opt-dir')?.value || '', menteseliTip: c.querySelector('.opt-menteseli-tip')?.value || '', tulType: c.querySelector('.opt-tul')?.value || '', caseType: c.querySelector('.opt-case')?.value || '', magnetType: c.querySelector('.opt-magnet')?.value || '',
en: c.querySelector('.inp-en')?.value || '', boy: c.querySelector('.inp-boy')?.value || '', note: c.querySelector('.inp-note')?.value || '', customAccessories: accs
});
});
localStorage.setItem(DRAFT_STORAGE_KEY, JSON.stringify(draftData));
} catch (e) {}
}
​function restoreFormDraft() {
try {
const raw = localStorage.getItem(DRAFT_STORAGE_KEY);
if (!raw) return addMeasureRow();
const d = JSON.parse(raw);
document.getElementById('custName').value = d.custName || ''; document.getElementById('custPhone').value = d.custPhone || ''; document.getElementById('custAddress').value = d.custAddress || '';
document.getElementById('salesTariff').value = d.salesTariff || ''; document.getElementById('extraLabor').value = d.extraLabor || '0'; document.getElementById('kdvStatus').value = d.kdvStatus || 'haric';
document.getElementById('measureRowsContainer').innerHTML = ''; currentRowId = 0;
if (Array.isArray(d.rows) && d.rows.length > 0) d.rows.forEach(r => addMeasureRow(r)); else addMeasureRow();
calculateAllRows();
} catch(e) { addMeasureRow(); }
}
function clearFormDraft() { try { localStorage.removeItem(DRAFT_STORAGE_KEY); } catch (e) {} }
function updateClock() { const now = new Date(), el = document.getElementById('clock'); if (el) el.innerText = ${now.toLocaleDateString('tr-TR')} | ${now.toLocaleTimeString('tr-TR')}; }
​function switchTab(tabName) {
document.querySelectorAll('section[id^="sec-"]').forEach(s => s.classList.add('hidden'));
document.querySelectorAll('.tab-btn, .mobile-nav-btn').forEach(b => b.classList.remove('active'));
document.getElementById(sec-${tabName})?.classList.remove('hidden');
document.getElementById(tab-${tabName})?.classList.add('active');
document.getElementById(mob-tab-${tabName})?.classList.add('active');
​const titles = {
order: '<i class="fa-solid fa-pen-ruler text-petrol-600 hidden md:inline"></i> Sipariş & Ölçü Konfigürasyonu',
curtain: '<i class="fa-solid fa-bars-staggered text-violet-600 hidden md:inline"></i> Plise Perde Ölçü & Fiyatlandırma',
cart: '<i class="fa-solid fa-cart-flatbed text-emerald-600 hidden md:inline"></i> Sepet & Teklif Yönetimi',
archive: '<i class="fa-solid fa-box-archive text-sky-600 hidden md:inline"></i> Üretim Arşivi & Geçmiş Siparişler',
ledger: '<i class="fa-solid fa-address-book text-amber-500 hidden md:inline"></i> Cari & Finansal Kâr Paneli',
expenses: '<i class="fa-solid fa-file-invoice-dollar text-rose-500 hidden md:inline"></i> İş Yeri Giderleri & Fatura Takibi',
consumption: '<i class="fa-solid fa-chart-pie text-teal-600 hidden md:inline"></i> Malzeme Tüketim & Reçete Analizi',
stock: '<i class="fa-solid fa-boxes-stacked text-orange-500 hidden md:inline"></i> Depo & Hammadde Stok Takibi',
secretary: '<i class="fa-solid fa-robot text-fuchsia-600 hidden md:inline"></i> AI Sekreter & Müşteri İletişim Merkezi',
iplogs: '<i class="fa-solid fa-network-wired text-cyan-600 hidden md:inline"></i> Bağlantı & IP Konum Kayıtları',
settings: '<i class="fa-solid fa-gears text-petrol-600 hidden md:inline"></i> Sistem Parametreleri & Kesim Payları'
};
const titleEl = document.getElementById('activeSectionTitle');
if (titleEl && titles[tabName]) titleEl.innerHTML = titles[tabName];
​const sa = document.getElementById('mainScrollArea'); if (sa) sa.scrollTop = 0;
if (tabName === 'settings') { applySettingsToUI(); renderWhatsAppTemplatesUI(); renderProductRecipes(); }
else if (tabName === 'consumption') calculateMaterialConsumption();
else if (tabName === 'cart') renderCartUI();
else if (tabName === 'archive') renderArchiveUI();
else if (tabName === 'ledger') renderLedgerUI();
else if (tabName === 'expenses') renderExpensesUI();
else if (tabName === 'stock') renderStockUI();
else if (tabName === 'secretary') renderSecretaryUI();
else if (tabName === 'iplogs') renderIpLogsUI();
}
​function setQuickDimension(rowId, field, val) {
const card = document.getElementById(row-${rowId}); if (!card) return;
const input = card.querySelector(field === 'en' ? '.inp-en' : '.inp-boy'); if (!input || input.disabled) return;
input.value = val; calculateRow(rowId); saveFormDraft();
}
function swapDimensions(rowId) {
const card = document.getElementById(row-${rowId}); if (!card) return;
const en = card.querySelector('.inp-en'), boy = card.querySelector('.inp-boy');
if (!en || !boy || en.disabled || boy.disabled || (!en.value && !boy.value)) return;
const tmp = en.value; en.value = boy.value; boy.value = tmp; calculateRow(rowId); saveFormDraft();
}
function copyFromPreviousRow(targetRowId) {
const targetCard = document.getElementById(row-${targetRowId}); if (!targetCard) return;
const prevCard = targetCard.previousElementSibling; if (!prevCard || !prevCard.id.startsWith('row-')) return showToast("Kopyalanacak bir üst satır bulunamadı!", "warning");
const pType = prevCard.querySelector('.product-type')?.value || ''; if (!pType) return showToast("Üst satır henüz yapılandırılmamış.", "warning");
​targetCard.querySelector('.inp-qty').value = prevCard.querySelector('.inp-qty')?.value || 1;
targetCard.querySelector('.product-type').value = pType; stepSelect(targetRowId, 1);
targetCard.querySelector('.measure-type').value = prevCard.querySelector('.measure-type')?.value || ''; stepSelect(targetRowId, 2);
targetCard.querySelector('.color-type').value = prevCard.querySelector('.color-type')?.value || ''; stepSelect(targetRowId, 3);
​['.opt-dir','.opt-menteseli-tip','.opt-tul','.opt-case','.opt-magnet'].forEach(sel => {
const val = prevCard.querySelector(sel)?.value;
if (val && targetCard.querySelector(sel)) targetCard.querySelector(sel).value = val;
});
targetCard.querySelector('.inp-en').value = prevCard.querySelector('.inp-en')?.value || '';
targetCard.querySelector('.inp-boy').value = prevCard.querySelector('.inp-boy')?.value || '';
targetCard.querySelector('.inp-note').value = prevCard.querySelector('.inp-note')?.value || '';
​const accCont = document.getElementById(rowAccessoriesContainer-${targetRowId});
if (accCont) {
accCont.innerHTML = '';
prevCard.querySelectorAll('.custom-acc-item').forEach(it => {
const s = it.querySelector('.acc-select'), q = it.querySelector('.acc-qty');
if (s && s.value) addRowAccessory(targetRowId, s.value, parseInt(q.value) || 1);
});
}
calculateRow(targetRowId); saveFormDraft();
showToast("Üst satır kopyalandı.", "info");
}
​function addMeasureRow(initialData = null) {
let inheritedData = null;
if (!initialData) {
const rows = document.querySelectorAll('#measureRowsContainer > div');
if (rows.length > 0) {
const last = rows[rows.length - 1];
inheritedData = { pType: last.querySelector('.product-type')?.value || '', mType: last.querySelector('.measure-type')?.value || '', color: last.querySelector('.color-type')?.value || '' };
}
}
currentRowId++;
const div = document.createElement('div');
div.id = row-${currentRowId};
div.className = "bg-slate-50/70 border border-slate-200 rounded-2xl p-3.5 md:p-5 relative transition-all hover:border-petrol-300/80";
div.innerHTML =  <div class="flex justify-between items-center border-b border-slate-200/80 pb-3 mb-3.5"> <span class="font-extrabold text-xs md:text-sm text-petrol-950 flex items-center gap-2"> <span class="w-6 h-6 rounded-lg bg-petrol-800 text-white text-[11px] font-black flex items-center justify-center row-seq tabular-nums">1</span> Ölçü Satırı </span> <div class="flex items-center gap-1.5"> <button type="button" onclick="copyFromPreviousRow(${currentRowId})" class="bg-white hover:bg-petrol-50 text-petrol-800 border border-slate-200 px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition flex items-center gap-1.5"><i class="fa-solid fa-copy text-petrol-600"></i> <span class="hidden sm:inline">Üstten Kopyala</span></button> <button type="button" onclick="removeRow(${currentRowId})" class="text-rose-600 hover:bg-rose-50 bg-white border border-slate-200 hover:border-rose-200 px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition flex items-center gap-1.5"><i class="fa-solid fa-trash"></i> <span class="hidden sm:inline">Sil</span></button> </div> </div> <div class="grid grid-cols-2 md:grid-cols-4 gap-3 mb-3.5 text-sm"> <div><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Adet</label><input type="number" min="1" value="1" inputmode="numeric" oninput="debouncedCalculateRow(${currentRowId})" class="inp-qty w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-black text-center text-petrol-800 outline-none focus:border-petrol-500 tabular-nums"></div> <div><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Ürün Tipi</label><select onchange="stepSelect(${currentRowId}, 1); debouncedSaveFormDraft();" class="product-type w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500"><option value="">-- Seçiniz --</option><option value="plise">Plise Sineklik</option><option value="menteseli">Menteşeli</option></select></div> <div><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Ölçü Tipi</label><select disabled onchange="stepSelect(${currentRowId}, 2); debouncedSaveFormDraft();" class="measure-type w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500"><option value="">-</option><option value="ic">İç Ölçü</option><option value="dis">Dış Ölçü</option></select></div> <div><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Profil Renk</label><select disabled onchange="stepSelect(${currentRowId}, 3); debouncedSaveFormDraft();" class="color-type w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500"><option value="">-</option><option value="Beyaz">Beyaz</option><option value="Kahverengi">Kahverengi</option><option value="Antrasit">Antrasit</option></select></div> </div> <div class="grid grid-cols-1 md:grid-cols-4 gap-3 text-sm items-start"> <div id="dynamicOpts-${currentRowId}"><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Opsiyonlar</label><select disabled class="w-full border border-slate-200 rounded-xl px-3 py-2 bg-slate-100 font-bold"><option>-</option></select></div> <div class="md:col-span-2 grid grid-cols-[1fr_auto_1fr] gap-2 items-start"> <div> <label class="block font-bold text-petrol-700 mb-1 text-[10px] uppercase tracking-wider">EN (cm)</label> <input type="number" step="0.1" inputmode="decimal" disabled oninput="debouncedCalculateRow(${currentRowId})" class="inp-en w-full border border-petrol-300 bg-white rounded-xl px-2.5 py-2 font-black text-center outline-none text-base focus:ring-2 focus:ring-petrol-500/20 tabular-nums" placeholder="0.0"> </div> <div class="pt-5 flex flex-col items-center justify-center"><button type="button" onclick="swapDimensions(${currentRowId})" title="En / Boy Değiştir" class="w-8 h-9 bg-white hover:bg-petrol-700 hover:text-white text-petrol-800 border border-slate-200 rounded-xl shadow-xs transition"><i class="fa-solid fa-right-left text-xs"></i></button></div> <div> <label class="block font-bold text-petrol-700 mb-1 text-[10px] uppercase tracking-wider">BOY (cm)</label> <input type="number" step="0.1" inputmode="decimal" disabled oninput="debouncedCalculateRow(${currentRowId})" class="inp-boy w-full border border-petrol-300 bg-white rounded-xl px-2.5 py-2 font-black text-center outline-none text-base focus:ring-2 focus:ring-petrol-500/20 tabular-nums" placeholder="0.0"> </div> </div> <div><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Özel Not</label><input type="text" disabled oninput="debouncedSaveFormDraft()" class="inp-note w-full border border-slate-200 bg-white rounded-xl px-3 py-2 outline-none font-medium text-sm focus:border-petrol-500" placeholder="Örn: Mutfak"></div> </div> <div class="border-t border-slate-200/80 mt-4 pt-3"> <div class="flex justify-between items-center mb-2"><span class="text-[10px] font-extrabold text-slate-500 uppercase tracking-wider"><i class="fa-solid fa-puzzle-piece text-petrol-500 mr-1"></i> Ekstra Aksesuar</span><button type="button" onclick="addRowAccessory(${currentRowId})" class="bg-petrol-50 hover:bg-petrol-100 text-petrol-800 border border-petrol-200 text-[11px] px-3 py-1 rounded-lg font-bold transition">+ Aksesuar Ekle</button></div> <div id="rowAccessoriesContainer-${currentRowId}" class="space-y-1.5"></div> </div> <div class="mt-3.5 flex flex-col sm:flex-row gap-3 items-stretch"> <div class="row-svg-preview bg-white border border-slate-200 rounded-xl p-2 flex items-center justify-center sm:w-20 flex-shrink-0 shadow-xs"></div> <div class="flex-1 bg-white p-3 rounded-xl border border-slate-200 text-[11px] grid grid-cols-3 md:grid-cols-7 gap-2 text-center shadow-xs tabular-nums"> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">TAÇ</span><b class="out-tac text-slate-800">-</b></div> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">DİKME</span><b class="out-dikme text-slate-800">-</b></div> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">KANAT</span><b class="out-kanat text-slate-800">-</b></div> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">TÜL</span><b class="out-tul text-slate-800">-</b></div> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">İP / KAT</span><b class="out-ip text-slate-800">-</b></div> <div class="bg-petrol-50 p-2 rounded-lg border border-petrol-100"><span class="block text-petrol-600 font-bold text-[9px] uppercase mb-0.5">HACİM (M²)</span><b class="out-m2 text-petrol-900 font-black">0.00</b></div> <div class="bg-emerald-50 p-2 rounded-lg border border-emerald-200 col-span-3 md:col-span-1 flex flex-col justify-center"><span class="block text-emerald-600 font-bold text-[9px] uppercase mb-0.5">SATIR TUTARI</span><b class="out-price text-emerald-700 font-black text-sm">0.00 ₺</b></div> </div> </div>;
document.getElementById('measureRowsContainer').appendChild(div);
resequenceRows();
​if (initialData) {
div.querySelector('.inp-qty').value = initialData.qty || 1;
div.querySelector('.product-type').value = initialData.pType; stepSelect(currentRowId, 1);
div.querySelector('.measure-type').value = initialData.mType; stepSelect(currentRowId, 2);
div.querySelector('.color-type').value = initialData.color; stepSelect(currentRowId, 3);
if (initialData.dir && div.querySelector('.opt-dir')) div.querySelector('.opt-dir').value = initialData.dir;
if (initialData.menteseliTip && div.querySelector('.opt-menteseli-tip')) div.querySelector('.opt-menteseli-tip').value = initialData.menteseliTip;
if (initialData.tulType && div.querySelector('.opt-tul')) div.querySelector('.opt-tul').value = initialData.tulType;
if (initialData.caseType && div.querySelector('.opt-case')) div.querySelector('.opt-case').value = initialData.caseType;
if (initialData.magnetType && div.querySelector('.opt-magnet')) div.querySelector('.opt-magnet').value = initialData.magnetType;
div.querySelector('.inp-en').value = initialData.en; div.querySelector('.inp-boy').value = initialData.boy;
if (initialData.note) div.querySelector('.inp-note').value = initialData.note;
if (initialData.customAccessories) initialData.customAccessories.forEach(ca => addRowAccessory(currentRowId, ca.accId, ca.qty));
calculateRow(currentRowId);
} else if (inheritedData && inheritedData.pType) {
div.querySelector('.product-type').value = inheritedData.pType; stepSelect(currentRowId, 1);
if (inheritedData.mType) { div.querySelector('.measure-type').value = inheritedData.mType; stepSelect(currentRowId, 2); }
if (inheritedData.color) { div.querySelector('.color-type').value = inheritedData.color; stepSelect(currentRowId, 3); }
}
}
​function addRowAccessory(rowId, preAccId = '', preQty = 1) {
let opts = '<option value="">-- Aksesuar Seç --</option>';
appSettings.productGroups?.forEach(pg => pg.accessories.forEach(a => { opts += <option value="${a.id}" data-cost="${a.cost}">${escapeHTML(pg.name)} > ${escapeHTML(a.name)} (${a.cost} ₺)</option>; }));
const div = document.createElement('div');
div.className = "flex gap-2 custom-acc-item text-[12px] bg-white p-2 rounded-xl border border-slate-200";
div.innerHTML = <select onchange="calculateRow(${rowId}); saveFormDraft();" class="acc-select w-full border border-slate-200 rounded-lg px-2 py-1.5 bg-slate-50 font-bold outline-none">${opts}</select><input type="number" min="1" value="${preQty}" oninput="calculateRow(${rowId}); saveFormDraft();" class="acc-qty w-16 border border-slate-200 rounded-lg text-center px-2 py-1.5 font-bold outline-none"><button type="button" onclick="this.parentElement.remove(); calculateRow(${rowId}); saveFormDraft();" class="text-rose-500 hover:bg-rose-50 px-2.5 py-1.5 rounded-lg"><i class="fa-solid fa-xmark"></i></button>;
document.getElementById(rowAccessoriesContainer-${rowId}).appendChild(div);
if (preAccId) div.querySelector('.acc-select').value = preAccId;
}
​function stepSelect(id, step) {
const card = document.getElementById(row-${id}); if (!card) return;
const pType = card.querySelector('.product-type'), mType = card.querySelector('.measure-type'), cType = card.querySelector('.color-type'), opts = document.getElementById(dynamicOpts-${id}), en = card.querySelector('.inp-en'), boy = card.querySelector('.inp-boy'), note = card.querySelector('.inp-note');
if (step === 1) { mType.value = ""; mType.disabled = !pType.value; cType.value = ""; cType.disabled = true; opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Opsiyonlar</label><select disabled class="w-full border border-slate-200 rounded-xl px-3 py-2 bg-slate-100 font-bold"><option>-</option></select>; en.disabled = boy.disabled = note.disabled = true; }
if (step === 2) { cType.value = ""; cType.disabled = !mType.value; opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Opsiyonlar</label><select disabled class="w-full border border-slate-200 rounded-xl px-3 py-2 bg-slate-100 font-bold"><option>-</option></select>; en.disabled = boy.disabled = note.disabled = true; }
if (step === 3 && cType.value) {
if (pType.value === 'plise') {
opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Opsiyonlar</label><div class="grid grid-cols-4 gap-1"><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-dir border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="yatay">Yatay</option><option value="dikey">Dikey</option><option value="duble">Duble</option></select><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-tul border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="plise">P.Tül</option><option value="polen">Polen</option></select><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-case border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="kasasiz">K.Yok</option><option value="kasali">Kasalı</option></select><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-magnet border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="yok">M.Yok</option><option value="var">Mıknatıs</option></select></div>;
} else {
opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Opsiyonlar</label><div class="grid grid-cols-3 gap-1"><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-menteseli-tip border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="pencere">Pencere</option><option value="kapi">Kapı</option><option value="cift-kapi">Çift Kapı</option></select><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-tul border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="duz">D.Tül</option><option value="kedi">Kedi</option></select><select onchange="calculateRow(${id}); saveFormDraft();" class="opt-case border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="kasasiz">K.Yok</option><option value="kasali">Kasalı</option></select></div>;
}
en.disabled = boy.disabled = note.disabled = false;
} else if (step === 3) { en.disabled = boy.disabled = note.disabled = true; }
calculateRow(id);
}
​function removeRow(id) { if (rowCalcTimers[id]) { clearTimeout(rowCalcTimers[id]); delete rowCalcTimers[id]; } document.getElementById(row-${id})?.remove(); resequenceRows(); calculateAllRows(); saveFormDraft(); }
function resequenceRows() { document.querySelectorAll('#measureRowsContainer > div').forEach((c, i) => { const sq = c.querySelector('.row-seq'); if (sq) sq.innerText = i + 1; }); }
function getRecipeCost(gId, aId) { const g = appSettings.productGroups?.find(x => x.id === gId); const a = g?.accessories.find(x => x.id === aId); return a ? a.cost : 0; }
​function calculateRow(id) {
const c = document.getElementById(row-${id}); if (!c) return;
let accs = [];
c.querySelectorAll('.custom-acc-item').forEach(itm => {
const s = itm.querySelector('.acc-select'), qI = itm.querySelector('.acc-qty');
if (s && s.value) accs.push({ cost: parseFloat(s.selectedOptions[0].getAttribute('data-cost')) || 0, qty: parseFloat(qI.value) || 1 });
});
const rowState = {
qty: parseInt(c.querySelector('.inp-qty').value) || 1, pT: c.querySelector('.product-type').value, mT: c.querySelector('.measure-type').value,
en: parseFloat(c.querySelector('.inp-en').value) || 0, boy: parseFloat(c.querySelector('.inp-boy').value) || 0,
dir: c.querySelector('.opt-dir')?.value, menteseliTip: c.querySelector('.opt-menteseli-tip')?.value, tulType: c.querySelector('.opt-tul')?.value,
magnetType: c.querySelector('.opt-magnet')?.value, caseType: c.querySelector('.opt-case')?.value,
tariff: document.getElementById('salesTariff').value, customAccessories: accs
};
const res = computeRowFinancials(rowState, appSettings);
c.querySelector('.out-tac').innerText = res.tac; c.querySelector('.out-dikme').innerText = res.dikme; c.querySelector('.out-kanat').innerText = res.kanat;
c.querySelector('.out-tul').innerText = res.tul; c.querySelector('.out-ip').innerText = res.ip; c.querySelector('.out-m2').innerText = res.m2.toFixed(2);
c.querySelector('.out-price').innerText = !rowState.tariff ? "Tarife Seç!" : res.price.toFixed(2) + ' ₺';
const svgBox = c.querySelector('.row-svg-preview');
if (svgBox) svgBox.innerHTML = generateMeasureSvgPreview(rowState);
calculateGrandTotal();
}
​function calculateAllRows() { document.querySelectorAll('#measureRowsContainer > div').forEach(c => calculateRow(c.id.split('-')[1])); }
​function calculateEstimatedOrderRawCost(items) {
let pMeters = 0, pMesh = 0, sMesh = 0, cMeters = 0, mMeters = 0, cWedge = 0, hSet = 0, sLock = 0;
const cProf = getRecipeCost('pg-plise', 'acc-profil') || 45, cPMesh = getRecipeCost('pg-plise', 'acc-plise-tul') || 35, cSMesh = getRecipeCost('pg-plise', 'acc-polen-tul') || 400, cCord = getRecipeCost('pg-plise', 'acc-ip') || 2, cMag = getRecipeCost('pg-plise', 'acc-serit-miknatis') || 60, cW = getRecipeCost('pg-plise', 'acc-takoz') || 5, cH = getRecipeCost('pg-mentese', 'acc-mentese') || 15, cSL = getRecipeCost('pg-mentese', 'acc-citcit') || 8;
​let extraCurtainRawCost = 0;
const cCfg = getCurtainCfg();
toSafeArray(items).forEach(i => {
const q = i.qty || 1, en = parseFloat(i.en) || 0, boy = parseFloat(i.boy) || 0;
const m2 = Math.max(((en * boy) / 10000) * q, appSettings.minM2 * q), isDikey = (i.pType === 'plise' && i.dir === 'dikey');
if (i.pType === 'plise-perde') {
const fabObj = toSafeArray(cCfg.fabrics).find(f => f.name === i.fabricName);
const fabCost = fabObj ? safeNumber(fabObj.m2Cost, 200) : 200;
const mechObj = toSafeArray(cCfg.mechanisms).find(m => m.name === i.mechanismName);
const mechCost = mechObj ? safeNumber(mechObj.extraCost, 0) : 0;
extraCurtainRawCost += (m2 * (fabCost + safeNumber(cCfg.fixedM2Cost, 120))) + (mechCost * q);
} else if (i.pType === 'plise') {
pMeters += ((!isDikey ? ((en * 2) + (boy * 3)) : ((en * 3) + (boy * 2))) / 100) * q; cWedge += (4 * q);
if (i.magnetType === 'var') mMeters += (((isDikey ? ((en * 3) + (boy * 2)) : ((en * 2) + (boy * 3))) / 100)) * q;
if (i.tulType === 'polen') sMesh += m2; else pMesh += m2;
cMeters += (((en + boy + 26) * 4 / 100) * q);
} else {
let isKapi = (i.menteseliTip || '').includes('kapi'); pMeters += ((isKapi ? ((en * 4) + (boy * 2)) : ((en * 2) + (boy * 2))) / 100) * q;
hSet += (isKapi ? 3 * q : 2 * q); sLock += (isKapi ? 2 * q : 1 * q); if (i.tulType === 'kedi') sMesh += m2; else pMesh += m2;
}
});
return (pMeters * cProf) + (pMesh * cPMesh) + (sMesh * cSMesh) + (cMeters * cCord) + (mMeters * cMag) + (cWedge * cW) + (hSet * cH) + (sLock * cSL) + extraCurtainRawCost;
}
​let sineklikManualTotalOverride = null;
​function openSineklikTotalOverride() {
const currentTxt = document.getElementById('grandTotalDisplay')?.innerText || '0';
const currentVal = safeNumber(currentTxt.replace(/[^\d,.-]/g, '').replace(',', '.'), 0);
openPromptDialog({
title: 'Sineklik Toplam Tutarı Değiştir',
message: 'Pazarlık veya özel fiyat için geçerli olacak nihai toplam tutarı (₺) giriniz (Otomatik hesaba dönmek için boş bırakın):',
defaultValue: currentVal > 0 ? currentVal.toFixed(2) : '',
placeholder: 'Örn: 2500',
okText: 'Uygula',
onConfirm: (val) => {
const clean = sanitizeText(val);
if (!clean) {
sineklikManualTotalOverride = null;
calculateGrandTotal();
showToast('Otomatik hesaplamaya dönüldü.', 'info');
return;
}
const num = roundMoney(clean.replace(',', '.'));
if (num < 0) return showToast('Geçerli bir tutar giriniz.', 'error');
sineklikManualTotalOverride = num;
calculateGrandTotal();
showToast(Nihai tutar ${num.toFixed(2)} ₺ olarak güncellendi., 'success');
}
});
}
​function calculateGrandTotal() {
if (!document.getElementById('salesTariff').value && sineklikManualTotalOverride === null) { document.getElementById('grandTotalDisplay').innerText = "Tarife Seç"; document.getElementById('estimatedCostDisplay').innerText = "Maliyet: 0.00 ₺"; return; }
let t = 0, raw = calculateEstimatedOrderRawCost(getOrderData().items);
document.querySelectorAll('#measureRowsContainer > div').forEach(c => { t += roundMoney(c.querySelector('.out-price').innerText); });
t += roundMoney(document.getElementById('extraLabor').value);
if (document.getElementById('kdvStatus').value === 'dahil') t = roundMoney(t * (1 + (appSettings.kdvRate / 100)));
const finalT = sineklikManualTotalOverride !== null ? sineklikManualTotalOverride : t;
document.getElementById('grandTotalDisplay').innerText = finalT.toFixed(2) + ' ₺';
document.getElementById('estimatedCostDisplay').innerText = sineklikManualTotalOverride !== null
? Maliyet: ${roundMoney(raw).toFixed(2)} ₺ • Pazarlık Fiyatı
: Maliyet: ${roundMoney(raw).toFixed(2)} ₺;
}
​function formatInputDateOrToday(inputId) {
const val = document.getElementById(inputId)?.value || '';
if (/^\d{4}-\d{2}-\d{2}$/.test(val)) {
const p = val.split('-');
return ${p[2]}.${p[1]}.${p[0]};
}
return new Date().toLocaleDateString('tr-TR');
}
​function getOrderData() {
let items = [];
document.querySelectorAll('#measureRowsContainer > div').forEach((c, i) => {
let en = safeNumber(c.querySelector('.inp-en').value, 0);
if (en > 0) {
let accs = []; c.querySelectorAll('.custom-acc-item').forEach(itm => { let s = itm.querySelector('.acc-select'); if (s && s.value) accs.push({ accId: s.value, qty: parseInt(itm.querySelector('.acc-qty').value) || 1 }); });
items.push({
seq: i + 1, qty: parseInt(c.querySelector('.inp-qty').value) || 1, pType: sanitizeText(c.querySelector('.product-type').value), mType: sanitizeText(c.querySelector('.measure-type').value), color: sanitizeText(c.querySelector('.color-type').value), dir: sanitizeText(c.querySelector('.opt-dir')?.value || ''), menteseliTip: sanitizeText(c.querySelector('.opt-menteseli-tip')?.value || ''), tulType: sanitizeText(c.querySelector('.opt-tul')?.value || ''), caseType: sanitizeText(c.querySelector('.opt-case')?.value || ''), magnetType: sanitizeText(c.querySelector('.opt-magnet')?.value || ''),
en, boy: safeNumber(c.querySelector('.inp-boy').value, 0), note: sanitizeText(c.querySelector('.inp-note').value || ''), tac: c.querySelector('.out-tac').innerText, dikme: c.querySelector('.out-dikme').innerText, kanat: c.querySelector('.out-kanat').innerText, tul: c.querySelector('.out-tul').innerText, ip: c.querySelector('.out-ip').innerText, m2: c.querySelector('.out-m2').innerText, price: c.querySelector('.out-price').innerText, customAccessories: accs
});
}
});
const nowMs = Date.now();
return {
id: 'ORD-' + nowMs.toString().slice(-6), createdAtMs: nowMs, updatedAtMs: nowMs, date: formatInputDateOrToday('orderCustomDate'),
targetCustomerId: selectedSineklikCustomerId || null,
customerName: sanitizeText(document.getElementById('custName').value || 'İsimsiz Müşteri'), customerPhone: sanitizePhone(document.getElementById('custPhone').value || ''), customerAddress: sanitizeText(document.getElementById('custAddress').value || 'Elazığ Atölye Teslim'), locationUrl: normalizeLocationUrl(document.getElementById('orderLocationUrl')?.value || ''),
tariff: sanitizeText(document.getElementById('salesTariff').value), extraLabor: safeNumber(document.getElementById('extraLabor').value, 0), kdvStatus: sanitizeText(document.getElementById('kdvStatus').value), totalAmount: safeNumber(document.getElementById('grandTotalDisplay').innerText.replace(/[^\d,.-]/g, '').replace(',', '.'), 0), discountRate: 0, deposit: 0, items
};
}
​function resetMeasureForm() {
openConfirmDialog({
title: 'Formu Temizle',
message: 'Ölçü formundaki tüm satırlar ve müşteri bilgileri temizlenecek. Onaylıyor musunuz?',
okText: 'Temizle',
danger: true,
onConfirm: () => {
clearFormDraft();
sineklikManualTotalOverride = null;
document.getElementById('custName').value = ''; document.getElementById('custPhone').value = ''; document.getElementById('custAddress').value = ''; const ocd = document.getElementById('orderCustomDate'); if (ocd) ocd.value = ''; const olu = document.getElementById('orderLocationUrl'); if (olu) olu.value = '';
document.getElementById('salesTariff').value = ''; document.getElementById('extraLabor').value = '0'; document.getElementById('kdvStatus').value = 'haric';
document.getElementById('measureRowsContainer').innerHTML = ''; currentRowId = 0; addMeasureRow(); calculateGrandTotal();
showToast('Form temizlendi.', 'info');
}
});
}
​function addOrderToCartAction() {
if (isProcessing) return;
const ord = getOrderData();
if (!ord.items.length) return showToast("En az 1 ölçü satırı giriniz!", "warning");
const customerName = sanitizeText(ord.customerName), customerPhone = sanitizePhone(ord.customerPhone);
if (!customerName || customerName === 'İsimsiz Müşteri' || !customerPhone) return showToast('Müşteri adı ve telefon numarası zorunludur.', 'warning');
try {
isProcessing = true;
if (!Array.isArray(appSettings.cart)) appSettings.cart = [];
appSettings.cart.unshift({ ...ord, customerName, customerPhone });
StorageManager.save(appSettings);
clearFormDraft(); renderCartUI();
showToast(Sipariş #${ord.id} sepete eklendi!, 'success');
switchTab('cart');
} finally { isProcessing = false; }
}
​function computeOrderFinancials(o) {
const listPrice = roundMoney(o.totalAmount), discRate = parseFloat(o.discountRate) || 0, discountAmt = roundMoney((listPrice * discRate) / 100);
const netPayable = Math.max(0, roundMoney(listPrice - discountAmt)), depositAmt = roundMoney(o.deposit), balanceDue = Math.max(0, roundMoney(netPayable - depositAmt));
return { listPrice, discRate, discountAmt, netPayable, depositAmt, balanceDue };
}
​function clearCartDateFilter() { document.getElementById('cartFilterStartDate').value = ''; document.getElementById('cartFilterEndDate').value = ''; renderCartUI(); }
​function sortOrdersNewestFirst(list) {
return [...toSafeArray(list)].sort((a, b) => {
const ta = Number(a?.updatedAtMs || a?.createdAtMs || (typeof parseTurkishDate === 'function' ? (parseTurkishDate(a?.date)?.getTime() || 0) : 0) || parseInt(String(a?.id || '').replace(/\D/g, ''), 10) || 0);
const tb = Number(b?.updatedAtMs || b?.createdAtMs || (typeof parseTurkishDate === 'function' ? (parseTurkishDate(b?.date)?.getTime() || 0) : 0) || parseInt(String(b?.id || '').replace(/\D/g, ''), 10) || 0);
return tb - ta;
});
}
​function renderCartUI() {
const cnt = document.getElementById('cartItemsContainer'), badge = document.getElementById('cartCountBadge'), mobBadge = document.getElementById('mobCartBadge'), sumBadge = document.getElementById('cartSummaryBadge');
if (!cnt) return;
let cart = sortOrdersNewestFirst(appSettings.cart);
if (badge) badge.innerText = cart.length;
if (mobBadge) { mobBadge.innerText = cart.length; mobBadge.classList.toggle('hidden', cart.length === 0); }
const sStr = document.getElementById('cartFilterStartDate')?.value, eStr = document.getElementById('cartFilterEndDate')?.value;
if (sStr || eStr) {
cart = cart.filter(o => {
const oD = parseTurkishDate(o.date); if (!oD) return true;
if (sStr && oD < new Date(sStr)) return false;
if (eStr) { const eD = new Date(eStr); eD.setHours(23,59,59,999); if (oD > eD) return false; }
return true;
});
}
if (sumBadge) sumBadge.innerText = ${cart.length} Sipariş Bekliyor;
if (!cart.length) {
cnt.innerHTML = <div class="text-center py-12 px-4 bg-slate-50/70 rounded-2xl border border-dashed border-slate-200"><i class="fa-solid fa-cart-flatbed text-3xl text-slate-300 mb-2"></i><p class="text-slate-500 font-bold text-sm">Sepette bekleyen sipariş bulunmuyor.</p><p class="text-slate-400 text-xs mt-1">Ölçü sekmesinden yeni sipariş ekleyebilirsiniz.</p></div>;
return;
}
​let bulkToolbar = <div class="bg-petrol-50 border border-petrol-200/80 p-3 rounded-xl mb-4 flex flex-col md:flex-row justify-between items-start md:items-center gap-3"><div class="flex items-center gap-2 pl-1"><input type="checkbox" id="selectAllCart" onchange="toggleAllCartItems(this.checked)" class="w-4 h-4 accent-petrol-700 rounded cursor-pointer"><label for="selectAllCart" class="font-bold text-petrol-950 text-xs cursor-pointer">Tümünü Seç</label></div><div class="flex flex-wrap gap-2 w-full md:w-auto"><button type="button" onclick="bulkAction('approve')" class="flex-1 md:flex-none bg-teal-600 hover:bg-teal-700 text-white text-[11px] px-3 py-2 rounded-lg font-bold transition shadow-xs"><i class="fa-solid fa-check-double mr-1"></i>Tümünü Onayla</button><button type="button" onclick="bulkAction('a4')" class="flex-1 md:flex-none bg-petrol-800 hover:bg-petrol-900 text-white text-[11px] px-3 py-2 rounded-lg font-bold transition"><i class="fa-solid fa-file-pdf mr-1"></i>Seçili A4</button><button type="button" onclick="bulkAction('zebra')" class="flex-1 md:flex-none bg-slate-700 hover:bg-slate-800 text-white text-[11px] px-3 py-2 rounded-lg font-bold transition"><i class="fa-solid fa-barcode mr-1"></i>Seçili Etiket</button><button type="button" onclick="bulkAction('whatsapp')" class="flex-1 md:flex-none bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] px-3 py-2 rounded-lg font-bold transition"><i class="fa-brands fa-whatsapp mr-1"></i>WhatsApp</button><button type="button" onclick="bulkAction('delete')" class="flex-1 md:flex-none bg-rose-600 hover:bg-rose-700 text-white text-[11px] px-3 py-2 rounded-lg font-bold transition"><i class="fa-solid fa-trash mr-1"></i>Sil</button></div></div>;
​cnt.innerHTML = bulkToolbar + cart.map(o => {
const fin = computeOrderFinancials(o);
return <div class="bg-slate-50/70 border border-slate-200 rounded-2xl p-4 hover:border-petrol-300 transition-all space-y-3"> <div class="flex justify-between items-start border-b border-slate-200/80 pb-3"> <div class="flex items-start gap-3"> <input type="checkbox" class="cart-item-checkbox w-4 h-4 accent-petrol-700 rounded mt-1 cursor-pointer" value="${o.id}"> <div> <span class="font-black text-petrol-950 text-sm md:text-base flex items-center gap-2 flex-wrap"><i class="fa-solid fa-file-invoice text-petrol-600"></i> ${escapeHTML(o.customerName)} <span class="text-[11px] font-mono bg-petrol-100 text-petrol-800 px-2 py-0.5 rounded-md border border-petrol-200">#${o.id}</span>${o.isCustomerRequest || o.source === 'customer_web' ? '<span class="text-[10px] font-black bg-amber-100 text-amber-800 border border-amber-300 px-2 py-0.5 rounded-full">Müşteri Talebi</span>' : (o.source === 'dealer_portal' ? '<span class="text-[10px] font-black bg-violet-100 text-violet-800 border border-violet-300 px-2 py-0.5 rounded-full">Alt Bayi</span>' : '')}</span> <p class="text-xs text-slate-500 mt-1 flex flex-wrap items-center gap-2"><span>${escapeHTML(o.customerPhone)} • ${o.date} • ${escapeHTML(o.customerAddress)}</span>${o.locationUrl ? <a href="${escapeHTML(o.locationUrl)}" target="_blank" rel="noopener" class="inline-flex items-center gap-1 text-[10px] font-black bg-emerald-50 text-emerald-700 border border-emerald-200 px-2 py-0.5 rounded-full hover:bg-emerald-100"><i class="fa-solid fa-map-location-dot"></i> Haritada Aç</a>: ''}</p> </div> </div> </div> <div class="grid grid-cols-2 md:grid-cols-4 gap-3 bg-white p-3 rounded-xl border border-slate-200 text-xs tabular-nums"> <div><label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Ham Tutar (₺)</label><input type="number" step="0.1" value="${fin.listPrice.toFixed(2)}" onchange="updateCartOrderFieldById('${o.id}', 'totalAmount', this.value)" class="w-full text-right font-black border border-slate-200 rounded-lg px-2.5 py-1.5 outline-none focus:border-petrol-500"></div> <div><label class="block font-bold text-amber-600 mb-1 text-[10px] uppercase">% İskonto</label><input type="number" step="0.5" value="${fin.discRate}" onchange="updateCartOrderFieldById('${o.id}', 'discountRate', this.value)" class="w-full text-right font-black border border-slate-200 rounded-lg px-2.5 py-1.5 outline-none focus:border-petrol-500"></div> <div><label class="block font-bold text-emerald-600 mb-1 text-[10px] uppercase">Kapora (₺)</label><input type="number" step="10" value="${fin.depositAmt}" onchange="updateCartOrderFieldById('${o.id}', 'deposit', this.value)" class="w-full text-right font-black border border-slate-200 rounded-lg px-2.5 py-1.5 outline-none focus:border-petrol-500"></div> <div class="bg-slate-50 p-2.5 rounded-lg border border-slate-200 flex flex-col justify-center"><span class="text-[10px] font-extrabold text-slate-500 uppercase">Kalan Bakiye</span><div class="text-base font-black ${fin.balanceDue > 0 ? 'text-rose-600' : 'text-emerald-600'}">${fin.balanceDue.toFixed(2)} ₺</div></div> </div> <div class="overflow-x-auto border border-slate-200 rounded-xl bg-white"> <table class="w-full text-left text-xs tabular-nums"><thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase border-b border-slate-200"><tr><th class="p-2.5 text-center">Adet</th><th class="p-2.5">Ürün</th><th class="p-2.5 text-center">EN</th><th class="p-2.5 text-center">BOY</th><th class="p-2.5 text-center">Kesim</th><th class="p-2.5 text-right">Tutar</th></tr></thead> <tbody class="divide-y divide-slate-100">${toSafeArray(o.items).map((it, idx) =><tr class="hover:bg-slate-50"><td class="p-2 text-center"><input type="number" min="1" value="${it.qty}" onchange="updateCartItemDimensionById('${o.id}', ${idx}, 'qty', this.value)" class="w-14 text-center font-black border border-slate-200 rounded-lg py-1"></td><td class="p-2 font-bold">{(it.pType || '').toUpperCase()}</td><td class="p-2 text-center"><input type="number" step="0.1" value="${it.en}" onchange="updateCartItemDimensionById('${o.id}', ${idx}, 'en', this.value)" class="w-16 text-center font-bold border border-slate-200 rounded-lg py-1"></td><td class="p-2 text-center"><input type="number" step="0.1" value="${it.boy}" onchange="updateCartItemDimensionById('${o.id}', ${idx}, 'boy', this.value)" class="w-16 text-center font-bold border border-slate-200 rounded-lg py-1"></td><td class="p-2 text-center font-mono text-[10px] text-slate-500">T:{it.tac} D:{it.dikme} K:{it.kanat}</td><td class="p-2 text-right font-black text-emerald-600">${it.price}</td></tr>).join('')}</tbody></table> </div> <div class="flex flex-wrap justify-end gap-2 pt-1"> <button onclick="printCustomerQuoteA4('${o.id}')" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-solid fa-file-lines mr-1"></i>Teklif PDF</button> <button onclick="copyOrderTrackingLink('${o.id}')" class="bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 text-xs px-3 py-2 rounded-xl font-bold transition" title="Müşteri Takip Linki"><i class="fa-solid fa-link mr-1"></i>Takip</button> <button onclick="openWaSendModal('${o.id}', 'cart')" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3.5 py-2 rounded-xl font-bold transition"><i class="fa-brands fa-whatsapp mr-1"></i>WhatsApp</button> <button onclick="printCartOrderA4ThenZebraById('${o.id}')" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-3.5 py-2 rounded-xl font-bold transition">A4 & Etiket Bas</button> <button onclick="printCartOrderZebraDirectById('${o.id}')" class="bg-white hover:bg-slate-100 text-slate-800 border border-slate-200 text-xs px-3.5 py-2 rounded-xl font-bold transition">Sadece Etiket</button> <button onclick="loadCartOrderToMeasureById('${o.id}')" class="bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 text-xs px-3.5 py-2 rounded-xl font-bold transition">Ölçüye Al</button> <button onclick="deleteCartOrderById('${o.id}')" class="text-rose-600 hover:bg-rose-50 border border-transparent hover:border-rose-200 text-xs px-3 py-2 rounded-xl transition"><i class="fa-solid fa-trash"></i></button> </div> </div>;
}).join('');
}
​function toggleAllCartItems(checked) { document.querySelectorAll('.cart-item-checkbox').forEach(cb => cb.checked = checked); }
function getSelectedCartOrders() { const ids = Array.from(document.querySelectorAll('.cart-item-checkbox:checked')).map(cb => cb.value); return (appSettings.cart || []).filter(o => ids.includes(o.id)); }
function bulkAction(type) {
const sel = getSelectedCartOrders();
if (type === 'approve') {
const targetOrders = sel.length ? sel : sortOrdersNewestFirst(appSettings.cart);
if (!targetOrders.length) return showToast("Sepette onaylanacak sipariş bulunmuyor!", "warning");
openConfirmDialog({
title: 'Siparişleri Onayla (Çıktısız)',
message: ${targetOrders.length} sipariş çıktı alınmadan onaylanıp Cari Defter'e ve Üretim Arşivi'ne (Teslim Edildi) aktarılsın mı?,
okText: 'Onayla ve Aktar',
onConfirm: () => {
targetOrders.forEach(o => {
o.archiveStatus = 'Teslim Edildi';
registerOrderToCustomerLedger(o);
archiveOrderFromCart(o);
});
renderCartUI();
calculateMaterialConsumption();
showToast(${targetOrders.length} sipariş onaylandı, Cari Defter'e ve Arşiv'e aktarıldı., 'success');
}
});
return;
}
if (!sel.length) return showToast("Lütfen en az bir sipariş seçiniz!", "warning");
if (type === 'delete') {
verifyAdminPinAsync(Seçilen ${sel.length} siparişi silmeyi, () => {
const ids = sel.map(o => o.id);
ids.forEach(markIdDeleted);
appSettings.cart = (appSettings.cart || []).filter(o => !ids.includes(o.id));
StorageManager.save(appSettings); renderCartUI(); calculateMaterialConsumption();
showToast(${ids.length} sipariş silindi., 'info');
});
} else if (type === 'a4') printBulkA4(sel);
else if (type === 'zebra') printBulkZebra(sel);
else if (type === 'whatsapp') {
activeWaOrderId = "BULK_" + sel.map(o => o.id).join(',');
document.getElementById('waSendButtonsContainer').innerHTML = (appSettings.whatsappTemplates || []).map(tpl => <button onclick="executeBulkWaSend('${tpl.id}')" class="w-full text-left bg-slate-50 hover:bg-emerald-50 border border-slate-200 p-3 rounded-xl transition"><div class="font-bold text-slate-800">${escapeHTML(tpl.title)}</div><div class="text-[10px] text-slate-500 truncate mt-1">${escapeHTML(tpl.text)}</div></button>).join('');
document.getElementById('waSendModal').classList.remove('hidden');
}
}
​function updateCartOrderFieldById(orderId, field, val) {
const num = parseFloat(val); if (isNaN(num) || num < 0) return;
const ord = (appSettings.cart || []).find(o => o.id === orderId);
if (ord) { ord[field] = num; ord.updatedAtMs = Date.now(); StorageManager.save(appSettings); renderCartUI(); }
}
function updateCartItemDimensionById(orderId, itemIdx, field, val) {
const num = safeNumber(val, NaN); if (!Number.isFinite(num) || num <= 0) return;
const ord = (appSettings.cart || []).find(o => o.id === orderId); if (!ord || !ord.items[itemIdx]) return;
ord.items[itemIdx][field] = num; ord.updatedAtMs = Date.now();
const it = ord.items[itemIdx], pCut = appSettings.cutDeductions?.plise || DEFAULT_SETTINGS.cutDeductions.plise, mCut = appSettings.cutDeductions?.mentese || DEFAULT_SETTINGS.cutDeductions.mentese;
const isDikey = (it.pType === 'plise' && it.dir === 'dikey'), enV = safeNumber(it.en, 0), boyV = safeNumber(it.boy, 0), qtyV = safeNumber(it.qty, 1);
​if (it.pType === 'plise-perde') {
const sp = computeCurtainTechnicalSpecs(enV, boyV);
it.tac = sp.profCut; it.dikme = boyV.toFixed(1); it.kanat = sp.profCut;
it.tul = ${sp.fabCut}×${boyV.toFixed(1)};
it.pleatCount = sp.pleatCount; it.holeCount = sp.holeCount; it.holesText = sp.holesText;
it.ip = ${sp.holeCount} Delik (${sp.holesText});
it.m2 = (Math.max((enV * boyV) / 10000, safeNumber(appSettings.minM2, 1.0)) * qtyV).toFixed(2);
} else if (it.pType === 'plise') {
const mul = ((!isDikey ? ((enV * 2) + (boyV * 3)) : ((enV * 3) + (boyV * 2))) / 100) * qtyV;
const kat = isDikey ? Math.floor((boyV / 2.5) - 2) : Math.floor((enV / 2.5) - 2);
if (it.mType === 'ic') { it.tac = (enV + pCut.ic.tac).toFixed(1); it.dikme = (boyV + pCut.ic.dikme).toFixed(1); it.kanat = isDikey ? (enV - pCut.ic.kanat).toFixed(1) : (boyV - pCut.ic.kanat).toFixed(1); it.tul = isDikey ? (enV + pCut.ic.tul).toFixed(1) : (boyV + pCut.ic.tul).toFixed(1); it.ip = ${(enV + boyV + 26).toFixed(0)}cm / ${kat}k; }
else { it.tac = (enV - pCut.dis.tac).toFixed(1); it.dikme = (boyV - pCut.dis.dikme).toFixed(1); it.kanat = isDikey ? (enV - pCut.dis.kanat).toFixed(1) : (boyV - pCut.dis.kanat).toFixed(1); it.tul = isDikey ? (enV - pCut.dis.tul).toFixed(1) : (boyV - pCut.dis.tul).toFixed(1); it.ip = ${(enV + boyV + 10).toFixed(0)}cm / ${kat}k; }
it.m2 = mul.toFixed(2);
} else {
const isKapi = String(it.menteseliTip || '').toLowerCase().includes('kapi');
const mul = ((isKapi ? ((enV * 4) + (boyV * 2)) : ((enV * 2) + (boyV * 2))) / 100) * qtyV;
if (it.mType === 'dis') { it.tac = (enV - mCut.dis.tac).toFixed(1); it.dikme = (boyV - mCut.dis.dikme).toFixed(1); it.kanat = (boyV - mCut.dis.kanat).toFixed(1); it.tul = (boyV - mCut.dis.tul).toFixed(1); }
else { it.tac = (enV + mCut.ic.tac).toFixed(1); it.dikme = (boyV + mCut.ic.dikme).toFixed(1); it.kanat = (boyV - mCut.ic.kanat).toFixed(1); it.tul = (boyV + mCut.ic.tul).toFixed(1); }
it.m2 = mul.toFixed(2);
}
StorageManager.save(appSettings); renderCartUI();
}
function deleteCartOrderById(orderId) {
openConfirmDialog({
title: 'Siparişi Sil',
message: 'Bu sipariş sepetten silinsin mi?',
okText: 'Sil',
danger: true,
onConfirm: () => {
markIdDeleted(orderId);
appSettings.cart = (appSettings.cart || []).filter(o => o.id !== orderId);
StorageManager.save(appSettings); renderCartUI(); calculateMaterialConsumption();
showToast('Sipariş sepetten silindi.', 'info');
}
});
}
function clearAllCart() {
verifyAdminPinAsync("Tüm sepeti temizlemeyi", () => {
(appSettings.cart || []).forEach(o => markIdDeleted(o.id));
appSettings.cart = []; StorageManager.save(appSettings); renderCartUI(); calculateMaterialConsumption();
showToast('Sepet temizlendi.', 'info');
});
}
function loadCartOrderToMeasureById(orderId) {
const o = (appSettings.cart || []).find(x => x.id === orderId); if (!o) return;
openConfirmDialog({
title: 'Ölçü Formuna Aktar',
message: 'Bu siparişin kalemleri ölçü formuna aktarılacak. Mevcut formdakilerin yerini alsın mı?',
okText: 'Aktar',
onConfirm: () => {
document.getElementById('custName').value = o.customerName; document.getElementById('custPhone').value = o.customerPhone; document.getElementById('custAddress').value = o.customerAddress; document.getElementById('salesTariff').value = o.tariff || 'montajli'; document.getElementById('extraLabor').value = o.extraLabor || 0; document.getElementById('kdvStatus').value = o.kdvStatus || 'haric';
document.getElementById('measureRowsContainer').innerHTML = ''; currentRowId = 0;
if (o.items && o.items.length) o.items.forEach(it => addMeasureRow(it)); else addMeasureRow();
calculateGrandTotal(); saveFormDraft(); switchTab('order');
showToast('Sipariş ölçü formuna aktarıldı.', 'success');
}
});
}
​function archiveOrderFromCart(ord) {
if (!ord || !ord.id) return;
if (!Array.isArray(appSettings.productionArchive)) appSettings.productionArchive = [];
const nowMs = Date.now();
const archivedCopy = {
...JSON.parse(JSON.stringify(ord)),
archivedAt: new Date().toLocaleString('tr-TR'),
archivedAtMs: nowMs,
updatedAtMs: nowMs,
archiveStatus: ord.archiveStatus || 'Üretimde'
};
const existingIdx = appSettings.productionArchive.findIndex(x => x.id === ord.id);
if (existingIdx > -1) {
appSettings.productionArchive[existingIdx] = archivedCopy;
} else {
appSettings.productionArchive.unshift(archivedCopy);
}
deductStockForOrder(archivedCopy);
publishOrderPublicStatus(archivedCopy);
appSettings.cart = toSafeArray(appSettings.cart).filter(x => x.id !== ord.id);
StorageManager.save(appSettings);
updateTopHeaderKPIs();
renderCartUI();
renderArchiveUI();
calculateMaterialConsumption();
}
​function clearArchiveDateFilter() {
document.getElementById('archiveFilterStartDate').value = '';
document.getElementById('archiveFilterEndDate').value = '';
renderArchiveUI();
}
​function renderArchiveUI() {
const cnt = document.getElementById('archiveItemsContainer');
const badge = document.getElementById('archiveCountBadge');
const sumBadge = document.getElementById('archiveSummaryBadge');
let list = sortOrdersNewestFirst(appSettings.productionArchive);
if (badge) badge.innerText = list.length;
if (!cnt) return;
​const q = (document.getElementById('archiveSearchInput')?.value || '').trim().toLowerCase();
const statusF = document.getElementById('archiveStatusFilter')?.value || '';
const sStr = document.getElementById('archiveFilterStartDate')?.value;
const eStr = document.getElementById('archiveFilterEndDate')?.value;
​if (q) {
list = list.filter(o =>
(o.customerName || '').toLowerCase().includes(q) ||
(o.customerPhone || '').toLowerCase().includes(q) ||
(o.id || '').toLowerCase().includes(q) ||
q.includes((o.id || '').toLowerCase())
);
}
if (statusF) {
list = list.filter(o => (o.archiveStatus || 'Üretimde') === statusF);
}
if (archiveMontajOnly) {
list = list.filter(o => o.montajDate && (o.archiveStatus || 'Üretimde') !== 'Teslim Edildi')
.sort((a, b) => (a.montajDate + (a.montajTime || '')).localeCompare(b.montajDate + (b.montajTime || '')));
}
if (sStr || eStr) {
list = list.filter(o => {
const oD = parseTurkishDate(o.date); if (!oD) return true;
if (sStr && oD < new Date(sStr)) return false;
if (eStr) { const eD = new Date(eStr); eD.setHours(23,59,59,999); if (oD > eD) return false; }
return true;
});
}
​if (sumBadge) sumBadge.innerText = ${list.length} Kayıt;
if (!list.length) {
cnt.innerHTML = <div class="text-center py-12 px-4 bg-slate-50/70 rounded-2xl border border-dashed border-slate-200"><i class="fa-solid fa-box-archive text-3xl text-slate-300 mb-2"></i><p class="text-slate-500 font-bold text-sm">Üretim arşivinde eşleşen kayıt bulunmuyor.</p><p class="text-slate-400 text-xs mt-1">Sepetten A4 çıktısı alınan siparişler otomatik olarak burada saklanır.</p></div>;
return;
}
​const statusBadgeCls = {
'Üretimde': 'bg-amber-50 text-amber-800 border-amber-200',
'Montaja Hazır': 'bg-sky-50 text-sky-800 border-sky-200',
'Teslim Edildi': 'bg-emerald-50 text-emerald-800 border-emerald-200'
};
​cnt.innerHTML = list.map(o => {
const fin = computeOrderFinancials(o);
const st = o.archiveStatus || 'Üretimde';
const opt = computeBarCuttingOptimization(o.items);
return <div class="bg-slate-50/70 border border-slate-200 rounded-2xl p-4 hover:border-sky-300 transition-all space-y-3"> <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-3 border-b border-slate-200/80 pb-3"> <div> <div class="flex items-center gap-2 flex-wrap"> <span class="font-black text-petrol-950 text-sm md:text-base"><i class="fa-solid fa-box-archive text-sky-600 mr-1"></i> ${escapeHTML(o.customerName)}</span> <span class="text-[11px] font-mono bg-petrol-100 text-petrol-800 px-2 py-0.5 rounded-md border border-petrol-200">#${o.id}</span> <span class="text-[10px] font-bold px-2.5 py-0.5 rounded-full border ${statusBadgeCls[st] || statusBadgeCls['Üretimde']}">${escapeHTML(st)}</span> </div> <p class="text-xs text-slate-500 mt-1 flex flex-wrap items-center gap-2"><span>${escapeHTML(o.customerPhone)} • Sipariş: ${o.date} • Arşiv: ${escapeHTML(o.archivedAt || o.date)} • ${escapeHTML(o.customerAddress)}</span>${o.locationUrl ? <a href="${escapeHTML(o.locationUrl)}" target="_blank" rel="noopener" class="inline-flex items-center gap-1 text-[10px] font-black bg-emerald-50 text-emerald-700 border border-emerald-200 px-2 py-0.5 rounded-full hover:bg-emerald-100"><i class="fa-solid fa-map-location-dot"></i> Haritada Aç</a>: ''}</p> </div> <div class="flex items-center gap-2 w-full md:w-auto justify-between md:justify-end"> <div class="flex items-center gap-1 bg-white border border-slate-200 rounded-xl px-2 py-1" title="Montaj Randevusu"> <i class="fa-solid fa-calendar-day text-sky-600 text-[11px]"></i> <input type="date" value="${o.montajDate || ''}" onchange="updateArchiveMontajSchedule('${o.id}', 'date', this.value)" class="text-[11px] font-bold bg-transparent outline-none"> <input type="time" value="${o.montajTime || ''}" onchange="updateArchiveMontajSchedule('${o.id}', 'time', this.value)" class="text-[11px] font-bold bg-transparent outline-none"> </div> <select onchange="updateArchiveOrderStatus('${o.id}', this.value)" class="border border-slate-200 bg-white rounded-xl px-2.5 py-1.5 text-xs font-bold text-slate-700 outline-none focus:border-petrol-500"> <option value="Üretimde" ${st === 'Üretimde' ? 'selected' : ''}>Üretimde</option> <option value="Montaja Hazır" ${st === 'Montaja Hazır' ? 'selected' : ''}>Montaja Hazır</option> <option value="Teslim Edildi" ${st === 'Teslim Edildi' ? 'selected' : ''}>Teslim Edildi</option> </select> <div class="text-right tabular-nums bg-white px-3 py-1.5 rounded-xl border border-slate-200"> <span class="block text-[9px] font-bold text-slate-400 uppercase">Net Tutar</span> <b class="text-xs font-black text-petrol-900">${fin.netPayable.toFixed(2)} ₺</b> </div> </div> </div> <div class="overflow-x-auto border border-slate-200 rounded-xl bg-white"> <table class="w-full text-left text-xs tabular-nums"> <thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase border-b border-slate-200"> <tr><th class="p-2.5 text-center">Adet</th><th class="p-2.5">Ürün</th><th class="p-2.5">Renk</th><th class="p-2.5 text-center">Ölçü (EN×BOY)</th><th class="p-2.5 text-center">Kesim</th><th class="p-2.5">Not</th><th class="p-2.5 text-right">Tutar</th></tr> </thead> <tbody class="divide-y divide-slate-100">${toSafeArray(o.items).map(it =><tr><td class="p-2 text-center font-black">{it.qty}</td><td class="p-2 font-bold">{(it.pType || '').toUpperCase()}</td><td class="p-2">{escapeHTML(it.color || '-')}</td><td class="p-2 text-center font-bold">{it.en} × {it.boy}</td><td class="p-2 text-center font-mono text-[10px] text-slate-500">T:{it.tac} D:{it.dikme} K:{it.kanat}</td><td class="p-2 text-slate-500">{escapeHTML(it.note || '-')}</td><td class="p-2 text-right font-black text-emerald-600">{it.price}</td></tr>).join('')}</tbody> </table> </div> <div class="flex flex-wrap justify-between items-center gap-2 pt-1"> <div class="text-[11px] font-bold text-slate-600 bg-white px-3 py-1.5 rounded-xl border border-slate-200 tabular-nums"> <i class="fa-solid fa-scissors text-petrol-600 mr-1"></i> 6m Optimizasyon: <b class="text-petrol-900">${opt.totalBars} Boy</b> (Fire: ${opt.totalWaste.toFixed(1)} cm) </div> <div class="flex flex-wrap gap-2"> <button onclick="copyOrderTrackingLink('${o.id}')" class="bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-solid fa-link mr-1"></i>Takip</button> <button onclick="openAssignArchiveToCustomerModal('${o.id}')" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-solid fa-user-check mr-1"></i>Cariye Ekle</button> <button onclick="openWaSendModal('${o.id}', '${st === 'Montaja Hazır' ? 'archive_ready' : (st === 'Teslim Edildi' ? 'archive_done' : 'archive_prod')}')" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-brands fa-whatsapp mr-1"></i>WhatsApp</button> <button onclick="printArchiveOrderA4('${o.id}')" class="bg-petrol-800 hover:bg-petrol-900 text-white text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-solid fa-file-pdf mr-1"></i>A4 Yazdır</button> <button onclick="printArchiveOrderZebra('${o.id}')" class="bg-white hover:bg-slate-100 text-slate-800 border border-slate-200 text-xs px-3 py-2 rounded-xl font-bold transition"><i class="fa-solid fa-barcode mr-1"></i>Etiket</button> <button onclick="loadArchiveOrderToMeasure('${o.id}')" class="bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 text-xs px-3 py-2 rounded-xl font-bold transition">Ölçüye Al</button> <button onclick="deleteArchiveOrder('${o.id}')" class="text-rose-600 hover:bg-rose-50 border border-transparent hover:border-rose-200 text-xs px-3 py-2 rounded-xl transition"><i class="fa-solid fa-trash"></i></button> </div> </div> </div>;
}).join('');
}
​function updateArchiveMontajSchedule(orderId, field, val) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (!o) return;
if (field === 'date') o.montajDate = val;
else o.montajTime = val;
o.updatedAtMs = Date.now();
StorageManager.save(appSettings);
updateTopHeaderKPIs();
showToast('Montaj randevusu güncellendi.', 'success');
}
​function updateArchiveOrderStatus(orderId, newStatus) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (!o) return;
o.archiveStatus = newStatus;
publishOrderPublicStatus(o);
o.updatedAtMs = Date.now();
StorageManager.save(appSettings);
renderArchiveUI();
showToast(#${o.id} durumu "${newStatus}" olarak güncellendi., 'success');
}
​function printArchiveOrderA4(orderId) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (o) printDirectA4(o);
}
​function printArchiveOrderZebra(orderId) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (o) printZebraLabels(o);
}
​function loadArchiveOrderToMeasure(orderId) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (!o) return;
openConfirmDialog({
title: 'Arşivden Ölçü Formuna Aktar',
message: #${o.id} numaralı siparişin kalemleri ölçü formuna kopyalansın mı?,
okText: 'Aktar',
onConfirm: () => {
document.getElementById('custName').value = o.customerName; document.getElementById('custPhone').value = o.customerPhone; document.getElementById('custAddress').value = o.customerAddress; document.getElementById('salesTariff').value = o.tariff || 'montajli'; document.getElementById('extraLabor').value = o.extraLabor || 0; document.getElementById('kdvStatus').value = o.kdvStatus || 'haric';
document.getElementById('measureRowsContainer').innerHTML = ''; currentRowId = 0;
if (o.items && o.items.length) o.items.forEach(it => addMeasureRow(it)); else addMeasureRow();
calculateGrandTotal(); saveFormDraft(); switchTab('order');
showToast('Arşiv siparişi ölçü formuna aktarıldı.', 'success');
}
});
}
​let activeAssignArchiveOrderId = null;
function openAssignArchiveToCustomerModal(orderId) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (!o) return;
const customers = toSafeArray(appSettings.customers);
if (!customers.length) return showToast('Henüz kayıtlı cari hesap bulunmuyor.', 'warning');
activeAssignArchiveOrderId = orderId;
const fin = computeOrderFinancials(o);
document.getElementById('assignArchiveOrderSummary').innerHTML = Sipariş <b>#${escapeHTML(o.id)}</b> (${escapeHTML(o.customerName)}) — Net Tutar: <b class="text-emerald-700">${fin.netPayable.toFixed(2)} ₺</b>;
document.getElementById('assignArchiveCustSelect').innerHTML = customers
.slice().sort((a, b) => String(a.name || '').localeCompare(String(b.name || ''), 'tr', { sensitivity: 'base' }))
.map(c => <option value="${c.id}" ${o.targetCustomerId === c.id ? 'selected' : ''}>${escapeHTML(c.name)} (${escapeHTML(c.phone || '-')})</option>).join('');
document.getElementById('assignArchiveCustModal').classList.remove('hidden');
}
​function executeAssignArchiveToCustomer() {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === activeAssignArchiveOrderId);
const custId = document.getElementById('assignArchiveCustSelect')?.value;
const cust = toSafeArray(appSettings.customers).find(c => c.id === custId);
if (!o || !cust) return;
o.targetCustomerId = cust.id;
registerOrderToCustomerLedger(o);
document.getElementById('assignArchiveCustModal').classList.add('hidden');
showToast(#${o.id} tutarı "${cust.name}" cari hesabına işlendi!, 'success');
}
​function deleteArchiveOrder(orderId) {
verifyAdminPinAsync(#${orderId} arşiv kaydını silmeyi, () => {
markIdDeleted(orderId);
appSettings.productionArchive = toSafeArray(appSettings.productionArchive).filter(o => o.id !== orderId);
StorageManager.save(appSettings);
renderArchiveUI();
showToast('Arşiv kaydı silindi.', 'info');
});
}
​let selectedSineklikCustomerId = null;
let selectedCurtainCustomerId = null;
​function populateExistingCustomerDropdowns() {
const customers = toSafeArray(appSettings.customers).slice().sort((a, b) => String(a.name || '').localeCompare(String(b.name || ''), 'tr', { sensitivity: 'base' }));
const opts = '<option value="">-- Kayıtlı Cariden Seç --</option>' + customers.map(c => <option value="${c.id}">${escapeHTML(c.name)} (${escapeHTML(c.phone || '-')})</option>).join('');
const s1 = document.getElementById('sineklikExistingCustSelect');
const s2 = document.getElementById('curtainExistingCustSelect');
if (s1) { const prev = s1.value; s1.innerHTML = opts; if (prev) s1.value = prev; }
if (s2) { const prev = s2.value; s2.innerHTML = opts; if (prev) s2.value = prev; }
}
​function pickExistingCustomerForForm(custId, formType) {
const c = toSafeArray(appSettings.customers).find(x => x.id === custId);
if (!c) {
if (formType === 'sineklik') selectedSineklikCustomerId = null;
else selectedCurtainCustomerId = null;
return;
}
if (formType === 'sineklik') {
selectedSineklikCustomerId = c.id;
document.getElementById('custName').value = c.name || '';
document.getElementById('custPhone').value = c.phone || '';
document.getElementById('custAddress').value = c.address || '';
debouncedSaveFormDraft();
} else {
selectedCurtainCustomerId = c.id;
document.getElementById('curtCustName').value = c.name || '';
document.getElementById('curtCustPhone').value = c.phone || '';
document.getElementById('curtCustAddress').value = c.address || '';
}
showToast("${c.name}" cari hesabı seçildi., 'info');
}
​function findOrCreateCustomer(name, phone, address = '', category = 'standard', explicitId = null) {
if (!appSettings.customers) appSettings.customers = [];
if (explicitId) {
const exact = appSettings.customers.find(c => c.id === explicitId);
if (exact) return exact;
}
const cleanPhone = (phone || '').replace(/\D/g, ''), trimmedName = (name || '').trim().toLowerCase();
let cust = appSettings.customers.find(c => { const cClean = (c.phone || '').replace(/\D/g, ''); return (cleanPhone && cClean && cleanPhone === cClean) || (c.name.trim().toLowerCase() === trimmedName); });
if (!cust) {
cust = { id: 'CUST-' + Date.now().toString(36), code: (category === 'bulk' ? 'ŞNT-' : 'CR-') + (appSettings.customers.length + 1).toString().padStart(4, '0'), name: (name || 'İsimsiz').trim(), phone: phone || '', address: address || '', category, dueDate: new Date(Date.now() + 7 * 86400000).toISOString().slice(0, 10), transactions: [] };
appSettings.customers.push(cust);
}
return cust;
}
​function getCustomerLedgerTotals(c, startDate = null, endDate = null) {
let debit = 0, credit = 0;
toSafeArray(c.transactions).forEach(t => {
if (startDate || endDate) {
const tD = parseTurkishDate(t.date);
if (tD) {
if (startDate && tD < new Date(startDate)) return;
if (endDate) { const eD = new Date(endDate); eD.setHours(23,59,59,999); if (tD > eD) return; }
}
}
debit += roundMoney(t.debit); credit += roundMoney(t.credit);
});
return { debit: roundMoney(debit), credit: roundMoney(credit), balance: roundMoney(debit - credit) };
}
​function registerOrderToCustomerLedger(ord) {
const fin = computeOrderFinancials(ord), cust = findOrCreateCustomer(ord.customerName, ord.customerPhone, ord.customerAddress, 'standard', ord.targetCustomerId || null);
const txIdx = cust.transactions.findIndex(t => t.refOrder === ord.id && t.type === 'Sipariş Faturası');
const descText = Sipariş #${ord.id} (${ord.items.length} Kalem) + (fin.discRate > 0 ?  [%${fin.discRate} İskonto] : '');
if (txIdx > -1) { cust.transactions[txIdx].debit = fin.netPayable; cust.transactions[txIdx].desc = descText; }
else { cust.transactions.push({ id: 'TX-ORD-' + ord.id, refOrder: ord.id, refItems: ord.items || [], date: ord.date || new Date().toLocaleDateString('tr-TR'), type: 'Sipariş Faturası', desc: descText, debit: fin.netPayable, credit: 0 }); }
​if (fin.depositAmt > 0) {
const depIdx = cust.transactions.findIndex(t => t.refOrder === ord.id && t.type === 'Tahsilat (Kapora)');
if (depIdx > -1) cust.transactions[depIdx].credit = fin.depositAmt;
else cust.transactions.push({ id: 'TX-DEP-' + ord.id, refOrder: ord.id, date: ord.date || new Date().toLocaleDateString('tr-TR'), type: 'Tahsilat (Kapora)', desc: Sipariş #${ord.id} Kaporası, debit: 0, credit: fin.depositAmt });
}
StorageManager.save(appSettings); renderLedgerUI(); renderLedgerFinancialSummary();
triggerSheetSync('NEW_ORDER', { id: ord.id, date: ord.date, customerName: ord.customerName, phone: ord.customerPhone, totalAmount: fin.listPrice, discountRate: fin.discRate, deposit: fin.depositAmt, balance: fin.balanceDue });
}
​function setLedgerQuickDate(mode) {
const sEl = document.getElementById('ledgerFilterStartDate'), eEl = document.getElementById('ledgerFilterEndDate');
const now = new Date();
if (mode === 'today') { const d = now.toISOString().slice(0,10); sEl.value = d; eEl.value = d; }
else if (mode === 'month') { sEl.value = new Date(now.getFullYear(), now.getMonth(), 1).toISOString().slice(0,10); eEl.value = now.toISOString().slice(0,10); }
else { sEl.value = ''; eEl.value = ''; }
renderLedgerUI(); renderLedgerFinancialSummary();
}
function clearLedgerDateFilter() { setLedgerQuickDate('all'); }
​function switchLedgerSubCategory(subCat) {
currentLedgerSubCat = subCat;
const btnStd = document.getElementById('subtab-ledger-standard'), btnBulk = document.getElementById('subtab-ledger-bulk'), titleEl = document.getElementById('ledgerCategoryHeaderTitle');
const activeCls = "py-2.5 px-5 font-black text-xs border border-b-0 border-slate-200 text-petrol-950 bg-white rounded-t-xl shadow-xs flex items-center gap-2";
const idleCls = "py-2.5 px-5 font-bold text-xs border border-b-0 border-transparent text-slate-500 hover:text-slate-800 hover:bg-white/60 rounded-t-xl transition flex items-center gap-2";
btnStd.className = subCat === 'standard' ? activeCls : idleCls;
btnBulk.className = subCat === 'bulk' ? activeCls : idleCls;
titleEl.innerHTML = subCat === 'standard' ? <i class="fa-solid fa-address-book text-amber-500"></i> STANDART MÜŞTERİ CARİ HESAP DEFTERİ : <i class="fa-solid fa-truck-ramp-box text-amber-500"></i> ŞANTİYE DEFTERİ;
renderLedgerUI();
}
​function transferCustomerToBulk(custId) {
const cust = (appSettings.customers || []).find(c => c.id === custId);
if (!cust) return;
openConfirmDialog({
title: 'Şantiyeye Aktar',
message: ${cust.name} adlı cari kart Toplu Montaj / Şantiye grubuna aktarılsın mı?,
okText: 'Aktar',
onConfirm: () => {
cust.category = 'bulk';
if (!cust.code.startsWith('ŞNT-')) cust.code = cust.code.replace('CR-', 'ŞNT-');
StorageManager.save(appSettings); renderLedgerUI();
showToast('Cari şantiyeye aktarıldı.', 'success');
}
});
}
​function sendCustomerLedgerWhatsApp(custId) {
const c = (appSettings.customers || []).find(x => x.id === custId); if (!c) return;
const { debit, credit, balance } = getCustomerLedgerTotals(c);
let phone = (c.phone || '').replace(/\D/g, '');
if (phone.startsWith('0')) phone = '9' + phone; else if (phone.length === 10) phone = '90' + phone;
if (phone.length < 10) return showToast("Geçerli bir telefon numarası bulunamadı.", "warning");
let msg = Sayın ${c.name},\nFix House cari hesabınıza ait güncel özet aşağıdadır:\n\n*Toplam Borç:* ${debit.toFixed(2)} ₺\n*Yapılan Ödemeler:* ${credit.toFixed(2)} ₺\n*Kalan Bakiye:* *${balance.toFixed(2)} ₺*\n\n;
msg += balance > 0 ? Ödemelerinizi vaktinde yapmanızı rica eder, iyi çalışmalar dileriz. : Bizi tercih ettiğiniz için teşekkür ederiz.;
window.open(https://wa.me/${phone}?text=${encodeURIComponent(msg)}, '_blank');
}
​let ledgerOverdueOnly = false;
function toggleOverdueLedgerFilter() {
ledgerOverdueOnly = !ledgerOverdueOnly;
const btn = document.getElementById('btnLedgerOverdueFilter');
const bannerBtn = document.getElementById('btnOverdueBannerFilter');
if (btn) {
btn.className = ledgerOverdueOnly
? 'bg-rose-600 hover:bg-rose-700 text-white text-xs px-3 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5'
: 'bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs px-3 py-2 rounded-xl font-bold transition shadow-xs flex items-center gap-1.5';
btn.innerHTML = ledgerOverdueOnly
? '<i class="fa-solid fa-filter-circle-xmark"></i> Tümünü Göster'
: '<i class="fa-solid fa-clock"></i> Ödeme Bekleyenler';
}
if (bannerBtn) {
bannerBtn.innerText = ledgerOverdueOnly ? 'Tüm Carileri Göster' : 'Ödeme Bekliyor';
}
renderLedgerUI();
}
​function renderLedgerUI() {
const tbody = document.getElementById('ledgerTableBody'); if (!tbody) return;
const q = (document.getElementById('ledgerSearchInput')?.value || '').toLowerCase(), sStr = document.getElementById('ledgerFilterStartDate')?.value, eStr = document.getElementById('ledgerFilterEndDate')?.value;
let overdueCount = 0; const todayStr = new Date().toISOString().slice(0, 10);
const allInCat = toSafeArray(appSettings.customers).filter(c => (c.category || 'standard') === currentLedgerSubCat && (String(c.name || '').toLowerCase().includes(q) || String(c.phone || '').includes(q)));
allInCat.forEach(c => {
const { balance } = getCustomerLedgerTotals(c, sStr, eStr);
if (balance > 0 && c.dueDate && c.dueDate < todayStr) overdueCount++;
});
const filtered = ledgerOverdueOnly
? allInCat.filter(c => {
const { balance } = getCustomerLedgerTotals(c, sStr, eStr);
return balance > 0 && c.dueDate && c.dueDate < todayStr;
})
: allInCat;
document.getElementById('bulkBadgeCount').innerText = toSafeArray(appSettings.customers).filter(c => c.category === 'bulk').length;
filtered.sort((a, b) => a.name.localeCompare(b.name, 'tr', { sensitivity: 'base' }));
​if (!filtered.length) {
tbody.innerHTML = <tr><td colspan="8" class="text-center py-10 text-slate-400 font-semibold">${ledgerOverdueOnly ? 'Vadesi geçmiş ödeme bekleyen kayıt bulunamadı.' : 'Bu kategoride cari kayıt bulunamadı.'}</td></tr>;
} else {
tbody.innerHTML = filtered.map(c => {
const { debit, credit, balance } = getCustomerLedgerTotals(c, sStr, eStr);
const isOverdue = balance > 0 && c.dueDate && c.dueDate < todayStr;
return <tr class="hover:bg-slate-50/90 transition border-b border-slate-100 tabular-nums"> <td class="p-3.5 font-mono font-bold text-slate-500">${c.code}</td> <td class="p-3.5"><div class="font-extrabold text-petrol-950 text-sm flex items-center gap-1.5">${escapeHTML(c.name)} ${isOverdue ? '<i class="fa-solid fa-triangle-exclamation text-rose-500 text-xs" title="Vadesi Geçmiş"></i>' : ''}</div><div class="text-[10px] text-slate-400 font-medium">${c.transactions ? c.transactions.length : 0} Hareket</div></td> <td class="p-3.5"><div class="font-bold text-slate-700">${escapeHTML(c.phone || '-')}</div><div class="text-[10px] text-slate-400">${escapeHTML(c.address || 'Elazığ')}</div></td> <td class="p-3.5 text-center"><input type="date" value="${c.dueDate || ''}" onchange="updateCustomerDueDate('${c.id}', this.value)" class="text-xs font-bold border border-slate-200 rounded-lg px-2 py-1 ${isOverdue ? 'bg-rose-50 text-rose-700 border-rose-200' : 'bg-slate-50'}"></td> <td class="p-3.5 text-right font-bold text-slate-800">${debit.toFixed(2)} ₺</td><td class="p-3.5 text-right font-black text-emerald-600">${credit.toFixed(2)} ₺</td><td class="p-3.5 text-right font-black ${balance > 0 ? 'text-rose-600' : 'text-slate-700'}">${balance.toFixed(2)} ₺</td> <td class="p-3.5 text-center space-x-1 whitespace-nowrap flex justify-center"> <button onclick="editCustomer('${c.id}')" class="bg-blue-50 hover:bg-blue-100 text-blue-700 p-2 rounded-lg transition" title="Düzenle"><i class="fa-solid fa-pen"></i></button> <button onclick="openCustomerLedgerModal('${c.id}')" class="bg-petrol-50 hover:bg-petrol-100 text-petrol-700 p-2 rounded-lg transition" title="Ekstre/Detay"><i class="fa-solid fa-receipt"></i></button> <button onclick="sendCustomerLedgerWhatsApp('${c.id}')" class="bg-emerald-50 hover:bg-emerald-100 text-emerald-600 p-2 rounded-lg transition" title="Bakiye Hatırlat (WhatsApp)"><i class="fa-brands fa-whatsapp"></i></button> ${c.category !== 'bulk' ? <button onclick="transferCustomerToBulk('${c.id}')" class="bg-amber-50 hover:bg-amber-100 text-amber-700 p-2 rounded-lg transition" title="Şantiyeye Aktar"><i class="fa-solid fa-truck-ramp-box"></i></button> : ''} <button onclick="quickCollectCustomerPrompt('${c.id}')" class="bg-emerald-50 hover:bg-emerald-100 text-emerald-700 p-2 rounded-lg transition" title="Hızlı Tahsilat"><i class="fa-solid fa-hand-holding-dollar"></i></button> <button onclick="deleteCustomerRecord('${c.id}')" class="bg-rose-50 hover:bg-rose-100 text-rose-600 p-2 rounded-lg transition" title="Sil"><i class="fa-solid fa-trash"></i></button> </td> </tr>;
}).join('');
}
​document.getElementById('ledgerOverdueBanner')?.classList.toggle('hidden', overdueCount === 0);
document.getElementById('ledgerAlertBadge')?.classList.toggle('hidden', overdueCount === 0);
renderLedgerFinancialSummary();
}
​function renderLedgerFinancialSummary() {
const sStr = document.getElementById('ledgerFilterStartDate')?.value, eStr = document.getElementById('ledgerFilterEndDate')?.value;
let gRev = 0, gCol = 0, totalRealMaterialCost = 0;
​toSafeArray(appSettings.customers).forEach(c => {
const { debit, credit } = getCustomerLedgerTotals(c, sStr, eStr);
gRev += debit; gCol += credit;
toSafeArray(c.transactions).forEach(t => {
if (t.type === 'Sipariş Faturası' && t.refItems) {
totalRealMaterialCost += calculateEstimatedOrderRawCost(t.refItems);
}
});
});
​const netP = Math.max(0, gRev - totalRealMaterialCost), pMargin = gRev > 0 ? ((netP / gRev) * 100).toFixed(1) : 0;
document.getElementById('repTotalSalesRevenue').innerText = ${gRev.toFixed(2)} ₺;
document.getElementById('repTotalCollected').innerText = ${gCol.toFixed(2)} ₺;
document.getElementById('repTotalMaterialCost').innerText = ${totalRealMaterialCost.toFixed(2)} ₺;
document.getElementById('repNetProfit').innerText = ${netP.toFixed(2)} ₺;
document.getElementById('repProfitMarginBadge').innerText = (Kâr: %${pMargin});
renderFinanceOverviewChart(gRev, gCol, totalRealMaterialCost, netP);
}
​let financeChartInstance = null;
function renderFinanceOverviewChart(rev, col, matCost, netP) {
const canvas = document.getElementById('financeOverviewChart');
if (!canvas || !window.Chart) return;
const totalExp = toSafeArray(appSettings.expenses).reduce((s, e) => s + roundMoney(e.amount), 0);
const dataVals = [roundMoney(rev), roundMoney(col), roundMoney(matCost), roundMoney(totalExp), roundMoney(netP)];
​if (financeChartInstance) {
financeChartInstance.data.datasets[0].data = dataVals;
financeChartInstance.update();
return;
}
financeChartInstance = new Chart(canvas.getContext('2d'), {
type: 'bar',
data: {
labels: ['Ciro', 'Tahsilat', 'Hammadde', 'İş Yeri Gideri', 'Net Kâr'],
datasets: [{
label: 'Tutar (₺)',
data: dataVals,
backgroundColor: ['#38bdf8', '#10b981', '#fb7185', '#f97316', '#fbbf24'],
borderRadius: 8,
borderSkipped: false
}]
},
options: {
responsive: true,
maintainAspectRatio: false,
plugins: {
legend: { display: false },
tooltip: {
callbacks: {
label: ctx => ${Number(ctx.raw || 0).toFixed(2)} ₺
}
}
},
scales: {
x: {
ticks: { color: '#cbd5e1', font: { size: 11, weight: 'bold' } },
grid: { display: false }
},
y: {
ticks: { color: '#94a3b8', font: { size: 10 } },
grid: { color: 'rgba(255,255,255,0.08)' }
}
}
}
});
}
​function updateCustomerDueDate(custId, val) { const c = (appSettings.customers || []).find(x => x.id === custId); if (c) { c.dueDate = val; StorageManager.save(appSettings); renderLedgerUI(); } }
​function openCustomerLedgerModal(custId) {
activeCustomerStatementId = custId; const c = (appSettings.customers || []).find(x => x.id === custId); if (!c) return;
document.getElementById('custModalCode').innerText = c.code; document.getElementById('custModalName').innerText = c.name; document.getElementById('custModalContact').innerText = ${c.phone} • ${c.address || 'Elazığ'}; document.getElementById('txCustomerId').value = c.id;
renderCustomerModalTransactions(c); document.getElementById('customerLedgerModal').classList.remove('hidden');
}
function closeCustomerLedgerModal() { document.getElementById('customerLedgerModal').classList.add('hidden'); activeCustomerStatementId = null; }
function renderCustomerModalTransactions(c) {
const { debit, credit, balance } = getCustomerLedgerTotals(c);
document.getElementById('custModalTotalDebit').innerText = ${debit.toFixed(2)} ₺; document.getElementById('custModalTotalCredit').innerText = ${credit.toFixed(2)} ₺; document.getElementById('custModalBalance').innerText = ${balance.toFixed(2)} ₺;
document.getElementById('custModalTableBody').innerHTML = toSafeArray(c.transactions).map((t, idx) => <tr class="hover:bg-slate-50 border-b border-slate-100"><td class="p-3 text-slate-500">${t.date}</td><td class="p-3 font-bold">${t.type}</td><td class="p-3">${escapeHTML(t.desc)}</td><td class="p-3 text-right font-bold">${roundMoney(t.debit) > 0 ? roundMoney(t.debit).toFixed(2) + ' ₺' : '-'}</td><td class="p-3 text-right font-black text-emerald-600">${roundMoney(t.credit) > 0 ? roundMoney(t.credit).toFixed(2) + ' ₺' : '-'}</td><td class="p-3 text-center space-x-1 whitespace-nowrap"><button onclick="editCustomerTransaction('${c.id}', ${idx})" class="text-blue-600 hover:bg-blue-50 p-1.5 rounded-lg"><i class="fa-solid fa-pen"></i></button>${t.credit > 0 ? <button onclick="printReceiptDirect('${c.id}', ${t.credit}, '${escapeHTML(t.type)}', '${escapeHTML(t.desc)}')" class="text-emerald-600 hover:bg-emerald-50 p-1.5 rounded-lg"><i class="fa-solid fa-receipt"></i></button> : ''}<button onclick="deleteCustomerTransaction('${c.id}', ${idx})" class="text-rose-500 hover:bg-rose-50 p-1.5 rounded-lg"><i class="fa-solid fa-trash"></i></button></td></tr>).join('');
}
​function editCustomerTransaction(custId, txIdx) {
const c = appSettings.customers.find(x => x.id === custId); if (!c) return;
const t = c.transactions[txIdx]; if (!t) return;
openPromptDialog({
title: 'İşlem Tarihini Düzenle',
message: 'İşlem tarihini GG.AA.YYYY formatında giriniz:',
defaultValue: t.date || new Date().toLocaleDateString('tr-TR'),
okText: 'Devam',
onConfirm: (newDateStr) => {
const cleanDate = String(newDateStr || '').trim();
if (!/^\d{1,2}.\d{1,2}.\d{4}$/.test(cleanDate)) {
return showToast("Tarih formatı GG.AA.YYYY olmalıdır (Örn: 14.12.2026).", "error");
}
if (t.type === 'Sipariş Faturası') {
t.date = cleanDate;
StorageManager.save(appSettings); renderCustomerModalTransactions(c); renderLedgerUI(); renderLedgerFinancialSummary();
showToast('Sipariş tarihi güncellendi.', 'success');
return;
}
openPromptDialog({
title: 'Açıklamayı Düzenle',
message: 'Yeni açıklamayı giriniz:',
defaultValue: t.desc,
okText: 'Devam',
onConfirm: (newDesc) => {
const isCredit = t.credit > 0;
openPromptDialog({
title: 'Tutarı Güncelle',
message: 'Yeni tutarı (₺) giriniz:',
defaultValue: String(isCredit ? t.credit : t.debit),
okText: 'Kaydet',
onConfirm: (newAmtStr) => {
const newAmt = parseFloat(newAmtStr);
if (isNaN(newAmt) || newAmt < 0) return showToast("Geçersiz tutar!", "error");
t.date = cleanDate;
t.desc = newDesc.trim();
if (isCredit) { t.credit = newAmt; t.debit = 0; } else { t.debit = newAmt; t.credit = 0; }
StorageManager.save(appSettings); renderCustomerModalTransactions(c); renderLedgerUI(); renderLedgerFinancialSummary();
showToast('İşlem güncellendi.', 'success');
}
});
}
});
}
});
}
function addCustomerTransaction(e) {
e.preventDefault(); const id = document.getElementById('txCustomerId').value, c = (appSettings.customers || []).find(x => x.id === id); if (!c) return;
const type = document.getElementById('txTypeSelect').value, desc = document.getElementById('txDescInput').value.trim(), amount = parseFloat(document.getElementById('txAmountInput').value) || 0, isCredit = type.startsWith('Tahsilat') || type === 'İskonto';
const txDate = new Date().toLocaleDateString('tr-TR');
c.transactions.push({ id: 'TX-' + Date.now(), date: txDate, type, desc, debit: isCredit ? 0 : amount, credit: isCredit ? amount : 0 });
document.getElementById('txDescInput').value = ''; document.getElementById('txAmountInput').value = '';
StorageManager.save(appSettings); renderCustomerModalTransactions(c); renderLedgerUI(); renderLedgerFinancialSummary();
triggerSheetSync('NEW_TRANSACTION', { customerName: c.name, date: txDate, type, desc, debit: isCredit ? 0 : amount, credit: isCredit ? amount : 0 });
showToast('İşlem cari deftere kaydedildi.', 'success');
if (isCredit && amount > 0) {
openConfirmDialog({
title: 'Tahsilat Makbuzu',
message: ${amount.toFixed(2)} ₺ tahsilat işlendi. Makbuz yazdırılsın mı?,
okText: 'Makbuz Yazdır',
onConfirm: () => printReceiptDirect(c.id, amount, type, desc)
});
}
}
function deleteCustomerTransaction(custId, idx) {
const c = (appSettings.customers || []).find(x => x.id === custId); if (!c) return;
verifyAdminPinAsync("Cari işlem satırını silmeyi", () => {
markIdDeleted(c.transactions[idx]?.id);
c.transactions.splice(idx, 1); StorageManager.save(appSettings); renderCustomerModalTransactions(c); renderLedgerUI(); renderLedgerFinancialSummary();
showToast('İşlem satırı silindi.', 'info');
});
}
function quickCollectCustomerPrompt(custId) {
const c = (appSettings.customers || []).find(x => x.id === custId); if (!c) return;
const { balance } = getCustomerLedgerTotals(c);
openPromptDialog({
title: 'Hızlı Kasa Tahsilatı',
message: ${c.name} (Güncel Bakiye: ${balance.toFixed(2)} ₺) için tahsilat tutarını giriniz:,
defaultValue: String(balance > 0 ? balance : 0),
okText: 'Tahsil Et',
onConfirm: (amtStr) => {
const amt = parseFloat(amtStr);
if (isNaN(amt) || amt <= 0) return showToast("Geçerli bir tutar giriniz.", "error");
const txDate = new Date().toLocaleDateString('tr-TR');
c.transactions.push({ id: 'TX-PAY-' + Date.now(), date: txDate, type: 'Tahsilat (Nakit)', desc: 'Hızlı Kasa Tahsilatı', debit: 0, credit: amt });
StorageManager.save(appSettings); renderLedgerUI(); renderLedgerFinancialSummary();
triggerSheetSync('NEW_TRANSACTION', { customerName: c.name, date: txDate, type: 'Tahsilat (Nakit)', desc: 'Hızlı Kasa Tahsilatı', debit: 0, credit: amt });
openConfirmDialog({
title: 'Makbuz Yazdır',
message: ${amt.toFixed(2)} ₺ tahsilat işlendi. Makbuz basılsın mı?,
okText: 'Yazdır',
onConfirm: () => printReceiptDirect(c.id, amt, 'Tahsilat (Nakit)', 'Hızlı Kasa Tahsilatı')
});
}
});
}
function deleteCustomerRecord(custId) {
const idx = (appSettings.customers || []).findIndex(x => x.id === custId);
if (idx > -1) {
verifyAdminPinAsync(${appSettings.customers[idx].name} cari kartını tamamen silmeyi, () => {
markIdDeleted(custId);
appSettings.customers.splice(idx, 1); StorageManager.save(appSettings); renderLedgerUI(); renderLedgerFinancialSummary();
showToast('Cari kart silindi.', 'info');
});
}
}
​function openNewCustomerModal() {
editCustomerModeId = null; document.getElementById('newCustomerModalTitle').innerHTML = '<i class="fa-solid fa-user-plus text-petrol-600"></i> Yeni Müşteri Aç'; document.getElementById('newCustomerModalBtn').innerText = 'Defteri Başlat'; document.getElementById('initialDebtWrapper').classList.remove('hidden');
document.getElementById('newCustName').value = ''; document.getElementById('newCustPhone').value = ''; document.getElementById('newCustAddress').value = ''; document.getElementById('newCustCategory').value = currentLedgerSubCat; document.getElementById('newCustInitialDebt').value = '0'; document.getElementById('newCustomerModal').classList.remove('hidden');
}
function editCustomer(id) {
const c = appSettings.customers.find(x => x.id === id); if (!c) return;
editCustomerModeId = c.id; document.getElementById('newCustomerModalTitle').innerHTML = '<i class="fa-solid fa-user-pen text-petrol-600"></i> Cari Düzenle'; document.getElementById('newCustomerModalBtn').innerText = 'Güncelle'; document.getElementById('initialDebtWrapper').classList.add('hidden');
document.getElementById('newCustName').value = c.name; document.getElementById('newCustPhone').value = c.phone || ''; document.getElementById('newCustAddress').value = c.address || ''; document.getElementById('newCustCategory').value = c.category || 'standard'; document.getElementById('newCustomerModal').classList.remove('hidden');
}
function closeNewCustomerModal() { document.getElementById('newCustomerModal').classList.add('hidden'); editCustomerModeId = null; }
function saveCustomerAction(e) {
e.preventDefault(); const name = document.getElementById('newCustName').value.trim(), phone = document.getElementById('newCustPhone').value.trim(), address = document.getElementById('newCustAddress').value.trim(), category = document.getElementById('newCustCategory').value, initDebt = parseFloat(document.getElementById('newCustInitialDebt').value) || 0;
if (editCustomerModeId) { const c = appSettings.customers.find(x => x.id === editCustomerModeId); if (c) { c.name = name; c.phone = phone; c.address = address; c.category = category; StorageManager.save(appSettings); } }
else { const cust = findOrCreateCustomer(name, phone, address, category); if (initDebt > 0) cust.transactions.push({ id: 'TX-INIT-' + Date.now(), date: new Date().toLocaleDateString('tr-TR'), type: 'Açılış Bakiyesi', desc: 'Devreden Borç', debit: initDebt, credit: 0 }); StorageManager.save(appSettings); }
closeNewCustomerModal(); renderLedgerUI(); renderLedgerFinancialSummary();
showToast('Cari kart kaydedildi.', 'success');
}
function openMergeModalCurrent() {
const src = (appSettings.customers || []).find(x => x.id === activeCustomerStatementId); if (!src) return;
document.getElementById('mergeSourceCustomerName').innerText = ${src.name} (${src.code});
document.getElementById('mergeTargetCustomerSelect').innerHTML = '<option value="">-- Hedef Müşteri --</option>' + (appSettings.customers || []).filter(c => c.id !== src.id).map(c => <option value="${c.id}">${escapeHTML(c.name)}</option>).join('');
document.getElementById('mergeAccountModal').classList.remove('hidden');
}
function closeMergeModal() { document.getElementById('mergeAccountModal').classList.add('hidden'); }
function executeAccountMerge() {
const targetId = document.getElementById('mergeTargetCustomerSelect').value, src = (appSettings.customers || []).find(x => x.id === activeCustomerStatementId), tgt = (appSettings.customers || []).find(x => x.id === targetId);
if (!src || !tgt) return showToast("Hedef müşteri seçiniz.", "warning");
openConfirmDialog({
title: 'Hesapları Birleştir',
message: ${src.name} hesabındaki tüm kayıtlar ${tgt.name} hesabına devredilsin mi?,
okText: 'Birleştir',
onConfirm: () => {
(src.transactions || []).forEach(t => tgt.transactions.push({ ...t, desc: [Devir: ${src.name}]  + t.desc }));
markIdDeleted(src.id);
appSettings.customers = appSettings.customers.filter(c => c.id !== src.id);
StorageManager.save(appSettings); closeMergeModal(); closeCustomerLedgerModal(); renderLedgerUI(); renderLedgerFinancialSummary();
showToast('Hesaplar birleştirildi.', 'success');
}
});
}
​// ================= İŞ YERİ GİDERLERİ & FATURA HATIRLATMA =================
function getExpenseUrgency(exp) {
if (!exp || exp.status === 'paid') return { code: 'paid', daysLeft: 999, label: 'Ödendi', cls: 'bg-emerald-50 text-emerald-700 border-emerald-200' };
if (!exp.dueDate) return { code: 'normal', daysLeft: 999, label: 'Bekliyor', cls: 'bg-slate-100 text-slate-600 border-slate-200' };
const today = new Date(); today.setHours(0, 0, 0, 0);
const due = new Date(exp.dueDate + 'T00:00:00');
const diffDays = Math.round((due - today) / 86400000);
if (diffDays < 0) return { code: 'overdue', daysLeft: diffDays, label: ${Math.abs(diffDays)} gün gecikti!, cls: 'bg-rose-100 text-rose-800 border-rose-300 font-black' };
if (diffDays === 0) return { code: 'today', daysLeft: 0, label: 'Bugün Son Gün!', cls: 'bg-rose-50 text-rose-700 border-rose-200 font-black' };
if (diffDays <= 3) return { code: 'soon', daysLeft: diffDays, label: ${diffDays} gün kaldı, cls: 'bg-amber-50 text-amber-800 border-amber-200 font-bold' };
return { code: 'normal', daysLeft: diffDays, label: ${diffDays} gün var, cls: 'bg-slate-50 text-slate-600 border-slate-200' };
}
​function notifyUpcomingExpensesOnLoad() {
const urgent = toSafeArray(appSettings.expenses).filter(e => {
const u = getExpenseUrgency(e);
return u.code === 'overdue' || u.code === 'today' || u.code === 'soon';
});
if (urgent.length > 0) {
showToast(Hatırlatma: Son ödeme tarihi yaklaşan veya geciken ${urgent.length} fatura/gider var!, 'warning');
}
}
​let currentExpenseSubTab = 'business';
const BUSINESS_EXPENSE_CATS = [
['Elektrik', 'Elektrik Faturası'], ['Su', 'Su Faturası'], ['Doğalgaz', 'Doğalgaz'],
['İnternet / Telefon', 'İnternet / Telefon'], ['Atölye Kirası', 'Atölye Kirası'],
['Personel / Maaş', 'Personel / Maaş'], ['Malzeme / Tedarik', 'Malzeme / Tedarik'],
['Vergi / SGK', 'Vergi / SGK'], ['Yakıt / Araç', 'Yakıt / Araç'], ['Diğer', 'Diğer Gider']
];
const PERSONAL_EXPENSE_CATS = [
['Ev Kirası / Aidat', 'Ev Kirası / Aidat'], ['Market / Mutfak', 'Market / Mutfak'],
['Kişisel Fatura', 'Kişisel Fatura'], ['Kredi / Taksit', 'Kredi / Taksit'],
['Sağlık / Eğitim', 'Sağlık / Eğitim'], ['Giyim / Kişisel', 'Giyim / Kişisel'],
['Aile / Harçlık', 'Aile / Harçlık'], ['Diğer Şahsi', 'Diğer Şahsi Gider']
];
function getActiveExpenseKey() { return currentExpenseSubTab === 'personal' ? 'personalExpenses' : 'expenses'; }
function switchExpenseSubTab(tab) {
currentExpenseSubTab = tab === 'personal' ? 'personal' : 'business';
const bBtn = document.getElementById('subtab-exp-business');
const pBtn = document.getElementById('subtab-exp-personal');
const hint = document.getElementById('expenseSubTabHint');
const catSel = document.getElementById('expCategoryInput');
const activeCls = 'py-2 px-4 font-black text-xs bg-petrol-800 text-white rounded-xl shadow-xs transition flex items-center gap-2';
const idleCls = 'py-2 px-4 font-bold text-xs text-slate-600 hover:bg-slate-100 rounded-xl transition flex items-center gap-2';
if (bBtn) bBtn.className = currentExpenseSubTab === 'business' ? activeCls : idleCls;
if (pBtn) pBtn.className = currentExpenseSubTab === 'personal' ? 'py-2 px-4 font-black text-xs bg-indigo-600 text-white rounded-xl shadow-xs transition flex items-center gap-2' : idleCls;
if (hint) hint.innerText = currentExpenseSubTab === 'personal' ? 'Sadece size özeldir; iş yeri kâr/zarar hesabına dahil edilmez.' : 'İşletme kâr / zarar hesabına dahil edilir.';
if (catSel) {
const opts = currentExpenseSubTab === 'personal' ? PERSONAL_EXPENSE_CATS : BUSINESS_EXPENSE_CATS;
catSel.innerHTML = opts.map(([v, l]) => <option value="${v}">${l}</option>).join('');
}
renderExpensesUI();
}
​function addExpenseAction(e) {
e.preventDefault();
const category = document.getElementById('expCategoryInput').value;
const title = sanitizeText(document.getElementById('expTitleInput').value);
const amount = roundMoney(document.getElementById('expAmountInput').value);
const dueDate = document.getElementById('expDueDateInput').value;
const status = document.getElementById('expStatusInput').value;
if (!title || amount <= 0 || !dueDate) return showToast('Lütfen açıklama, tutar ve son ödeme tarihini giriniz.', 'warning');
​const key = getActiveExpenseKey();
if (!Array.isArray(appSettings[key])) appSettings[key] = [];
const nowMs = Date.now();
appSettings[key].unshift({
id: (currentExpenseSubTab === 'personal' ? 'PEXP-' : 'EXP-') + nowMs.toString(36),
category,
title,
amount,
dueDate,
status,
paidAt: status === 'paid' ? new Date().toLocaleDateString('tr-TR') : '',
createdAtMs: nowMs,
updatedAtMs: nowMs
});
StorageManager.save(appSettings);
document.getElementById('expTitleInput').value = '';
document.getElementById('expAmountInput').value = '';
renderExpensesUI();
if (currentExpenseSubTab === 'business') renderLedgerFinancialSummary();
showToast(currentExpenseSubTab === 'personal' ? 'Şahsi gider kaydı eklendi.' : 'Gider / fatura kaydı eklendi.', 'success');
}
​function toggleExpenseStatus(expId) {
const key = getActiveExpenseKey();
const exp = toSafeArray(appSettings[key]).find(x => x.id === expId);
if (!exp) return;
exp.status = exp.status === 'paid' ? 'pending' : 'paid';
exp.paidAt = exp.status === 'paid' ? new Date().toLocaleDateString('tr-TR') : '';
exp.updatedAtMs = Date.now();
StorageManager.save(appSettings);
renderExpensesUI();
showToast(exp.status === 'paid' ? "${exp.title}" ödendi olarak işaretlendi. : "${exp.title}" ödenmedi durumuna alındı., 'info');
}
​function editExpenseAmount(expId) {
const key = getActiveExpenseKey();
const exp = toSafeArray(appSettings[key]).find(x => x.id === expId);
if (!exp) return;
openPromptDialog({
title: 'Tutarı Güncelle',
message: ${exp.title} için yeni tutarı (₺) giriniz:,
defaultValue: String(exp.amount),
okText: 'Güncelle',
onConfirm: (val) => {
const num = roundMoney(val);
if (num <= 0) return showToast('Geçerli bir tutar giriniz.', 'error');
exp.amount = num;
exp.updatedAtMs = Date.now();
StorageManager.save(appSettings);
renderExpensesUI();
if (currentExpenseSubTab === 'business') renderLedgerFinancialSummary();
showToast('Tutar güncellendi.', 'success');
}
});
}
​function deleteExpenseRecord(expId) {
const key = getActiveExpenseKey();
openConfirmDialog({
title: 'Gider Kaydını Sil',
message: 'Bu gider / fatura kaydı silinsin mi?',
okText: 'Sil',
danger: true,
onConfirm: () => {
markIdDeleted(expId);
appSettings[key] = toSafeArray(appSettings[key]).filter(x => x.id !== expId);
StorageManager.save(appSettings);
renderExpensesUI();
if (currentExpenseSubTab === 'business') renderLedgerFinancialSummary();
showToast('Gider kaydı silindi.', 'info');
}
});
}
​function renderExpensesUI() {
const all = toSafeArray(appSettings[getActiveExpenseKey()]);
let totalAll = 0, totalPaid = 0, totalPending = 0, urgentCount = 0;
​all.forEach(e => {
const amt = roundMoney(e.amount);
totalAll += amt;
if (e.status === 'paid') totalPaid += amt;
else totalPending += amt;
const urg = getExpenseUrgency(e);
if (urg.code === 'overdue' || urg.code === 'today' || urg.code === 'soon') urgentCount++;
});
​const elAll = document.getElementById('expTotalAll'); if (elAll) elAll.innerText = ${totalAll.toFixed(2)} ₺;
const elPaid = document.getElementById('expTotalPaid'); if (elPaid) elPaid.innerText = ${totalPaid.toFixed(2)} ₺;
const elPend = document.getElementById('expTotalPending'); if (elPend) elPend.innerText = ${totalPending.toFixed(2)} ₺;
const elUrg = document.getElementById('expTotalUrgent'); if (elUrg) elUrg.innerText = ${urgentCount} Adet;
​const bizUrgentCount = currentExpenseSubTab === 'business' ? urgentCount : toSafeArray(appSettings.expenses).filter(e => {
const u = getExpenseUrgency(e);
return u.code === 'overdue' || u.code === 'today' || u.code === 'soon';
}).length;
const badge = document.getElementById('expenseAlertBadge');
const mobBadge = document.getElementById('mobExpenseBadge');
if (badge) { badge.innerText = bizUrgentCount; badge.classList.toggle('hidden', bizUrgentCount === 0); }
if (mobBadge) { mobBadge.innerText = bizUrgentCount; mobBadge.classList.toggle('hidden', bizUrgentCount === 0); }
​const banner = document.getElementById('expenseAlertBanner');
if (banner) {
banner.classList.toggle('hidden', urgentCount === 0);
if (urgentCount > 0) {
const tit = document.getElementById('expenseAlertTitle');
if (tit) tit.innerText = Son Ödeme Tarihi Yaklaşan veya Geciken ${urgentCount} Fatura / Gider Var!;
}
}
​const tbody = document.getElementById('expensesTableBody');
if (!tbody) return;
​const q = (document.getElementById('expenseSearchInput')?.value || '').trim().toLowerCase();
const statusF = document.getElementById('expenseStatusFilter')?.value || 'all';
​let filtered = all.filter(e => {
if (q && !(e.title || '').toLowerCase().includes(q) && !(e.category || '').toLowerCase().includes(q)) return false;
const urg = getExpenseUrgency(e);
if (statusF === 'paid' && e.status !== 'paid') return false;
if (statusF === 'pending' && e.status === 'paid') return false;
if (statusF === 'urgent' && !(urg.code === 'overdue' || urg.code === 'today' || urg.code === 'soon')) return false;
return true;
});
​filtered.sort((a, b) => {
if (a.status !== b.status) return a.status === 'pending' ? -1 : 1;
return (a.dueDate || '').localeCompare(b.dueDate || '');
});
​if (!filtered.length) {
tbody.innerHTML = <tr><td colspan="6" class="text-center py-10 text-slate-400 font-semibold">Bu filtrede gider veya fatura kaydı bulunmuyor.</td></tr>;
return;
}
​tbody.innerHTML = filtered.map(e => {
const urg = getExpenseUrgency(e);
const isPaid = e.status === 'paid';
return <tr class="hover:bg-slate-50/90 transition border-b border-slate-100 ${urg.code === 'overdue' ? 'bg-rose-50/40' : ''}"> <td class="p-3.5"><span class="text-[11px] font-bold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 border border-slate-200">${escapeHTML(e.category)}</span></td> <td class="p-3.5 font-extrabold text-petrol-950">${escapeHTML(e.title)}${isPaid && e.paidAt ? <div class="text-[10px] text-emerald-600 font-medium mt-0.5">Ödeme Tarihi: ${escapeHTML(e.paidAt)}</div> : ''}</td> <td class="p-3.5 text-center font-bold text-slate-700">${escapeHTML(e.dueDate || '-')}</td> <td class="p-3.5 text-center"><span class="inline-block text-[10px] px-2.5 py-1 rounded-full border ${urg.cls}">${escapeHTML(urg.label)}</span></td> <td class="p-3.5 text-right font-black ${isPaid ? 'text-emerald-700' : 'text-rose-700'}">${roundMoney(e.amount).toFixed(2)} ₺</td> <td class="p-3.5 text-center space-x-1 whitespace-nowrap"> <button onclick="toggleExpenseStatus('${e.id}')" class="${isPaid ? 'bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200' : 'bg-emerald-600 hover:bg-emerald-700 text-white'} text-[11px] px-2.5 py-1.5 rounded-lg font-bold transition">${isPaid ? 'Geri Al' : 'Ödendi'}</button> <button onclick="editExpenseAmount('${e.id}')" class="bg-blue-50 hover:bg-blue-100 text-blue-700 p-1.5 rounded-lg transition" title="Tutarı Düzenle"><i class="fa-solid fa-pen"></i></button> <button onclick="deleteExpenseRecord('${e.id}')" class="bg-rose-50 hover:bg-rose-100 text-rose-600 p-1.5 rounded-lg transition" title="Sil"><i class="fa-solid fa-trash"></i></button> </td> </tr>;
}).join('');
}
​function exportExpensesExcel() {
const list = toSafeArray(appSettings[getActiveExpenseKey()]);
if (!list.length || !window.XLSX) return showToast('Dışa aktarılacak gider kaydı bulunamadı.', 'info');
const rows = list.map(e => ({
"Kategori": e.category,
"Açıklama": e.title,
"Son Ödeme Tarihi": e.dueDate,
"Durum": e.status === 'paid' ? 'Ödendi' : 'Ödenmedi',
"Ödeme Tarihi": e.paidAt || '-',
"Tutar (TL)": roundMoney(e.amount)
}));
const ws = XLSX.utils.json_to_sheet(rows), wb = XLSX.utils.book_new();
XLSX.utils.book_append_sheet(wb, ws, "Giderler");
XLSX.writeFile(wb, FixHouse_Giderler_${new Date().toISOString().slice(0, 10)}.xlsx);
showToast('Gider listesi Excel olarak indirildi.', 'success');
}
​function switchConsumptionMode(mode) {
currentConsumptionMode = mode;
const bActive = document.getElementById('btnConsActive'), bCart = document.getElementById('btnConsCart'), bLedger = document.getElementById('btnConsLedger');
const activeCls = "px-3.5 py-1.5 rounded-lg font-bold bg-petrol-800 text-white shadow-xs transition";
const idleCls = "px-3.5 py-1.5 rounded-lg font-bold text-slate-600 hover:text-slate-900 transition";
bActive.className = mode === 'active' ? activeCls : idleCls;
bCart.className = mode === 'cart' ? activeCls : idleCls;
bLedger.className = mode === 'ledger' ? activeCls : idleCls;
calculateMaterialConsumption();
}
​function calculateMaterialConsumption() {
const tbody = document.getElementById('consumptionTableBody'); if (!tbody) return;
let targetItems = [];
​if (currentConsumptionMode === 'active') {
targetItems = [...(getOrderData().items || [])];
} else if (currentConsumptionMode === 'cart') {
toSafeArray(appSettings.cart).forEach(o => { toSafeArray(o.items).forEach(it => targetItems.push(it)); });
} else if (currentConsumptionMode === 'ledger') {
toSafeArray(appSettings.customers).forEach(c => {
toSafeArray(c.transactions).forEach(t => {
if (t.type === 'Sipariş Faturası' && t.refItems) {
toSafeArray(t.refItems).forEach(it => targetItems.push(it));
}
});
});
}
​if (!targetItems.length) {
const labelMap = { active: 'anlık ölçü formunda', cart: 'sepette bekleyen siparişlerde', ledger: 'üretimi yapılan cari kayıtlarda' };
tbody.innerHTML = <tr><td colspan="5" class="text-center py-8 text-slate-400">Seçilen kaynakta (${labelMap[currentConsumptionMode]}) hesaplanacak ürün bulunmuyor.</td></tr>;
document.getElementById('conTotalProfileMeters').innerText = "0.00 m";
document.getElementById('conTotalProfileBars').innerText = "(0 Boy 6m)";
document.getElementById('conTotalMeshM2').innerText = "0.00 m²";
document.getElementById('conTotalCordMeters').innerText = "0.0 m";
document.getElementById('conTotalCostEstimate').innerText = "0.00 ₺";
return;
}
​let pliseKasaM = 0, pliseKanatM = 0, menteseKasaM = 0, menteseKanatM = 0, curtainProfM = 0;
let pliseMeshM2 = 0, polenMeshM2 = 0, duzMeshM2 = 0, kediMeshM2 = 0, curtainFabM2 = 0;
let cordM = 0, magnetM = 0;
let pliseWedgeQty = 0, menteseHingeSet = 0, menteseLockQty = 0, menteseWedgeQty = 0;
​const cPliseProf = getRecipeCost('pg-plise', 'acc-profil') || 45;
const cMenteseProf = getRecipeCost('pg-mentese', 'acc-mentese-prof') || 35;
const cPliseMesh = getRecipeCost('pg-plise', 'acc-plise-tul') || 35;
const cPolenMesh = getRecipeCost('pg-plise', 'acc-polen-tul') || 400;
const cDuzMesh = getRecipeCost('pg-mentese', 'acc-duz-tul') || 25;
const cKediMesh = getRecipeCost('pg-mentese', 'acc-kedi-tul') || 260;
const cCord = getRecipeCost('pg-plise', 'acc-ip') || 2;
const cMag = getRecipeCost('pg-plise', 'acc-serit-miknatis') || 60;
const cWedge = getRecipeCost('pg-plise', 'acc-takoz') || 5;
const cHinge = getRecipeCost('pg-mentese', 'acc-mentese') || 15;
const cLock = getRecipeCost('pg-mentese', 'acc-citcit') || 8;
const curtainFixedM2 = safeNumber(getCurtainCfg().fixedM2Cost, 120);
​const extraAccMap = {};
​targetItems.forEach(i => {
const q = Math.max(1, parseInt(i.qty) || 1);
const en = parseFloat(i.en) || 0;
const boy = parseFloat(i.boy) || 0;
const m2 = Math.max(((en * boy) / 10000), safeNumber(appSettings.minM2, 1.0)) * q;
​if (i.pType === 'plise-perde') {
const sp = computeCurtainTechnicalSpecs(en, boy);
curtainProfM += ((parseFloat(sp.profCut) * 2) / 100) * q;
curtainFabM2 += m2;
cordM += (((en + boy + 15) * sp.holeCount) / 100) * q;
} else if (i.pType === 'plise') {
const dirLower = (i.dir || '').toLowerCase();
const isDikey = dirLower === 'dikey';
const isDuble = dirLower.includes('duble') || dirLower.includes('cift');
const tacVal = parseFloat(i.tac) || en;
const dikmeVal = parseFloat(i.dikme) || boy;
const kanatVal = parseFloat(i.kanat) || (isDikey ? en : boy);
const kanatCount = isDuble ? 2 : 1;
​pliseKasaM += (((tacVal * 2) + (dikmeVal * 2)) / 100) * q;
pliseKanatM += ((kanatVal * kanatCount) / 100) * q;
pliseWedgeQty += (4 * q);
if (i.magnetType === 'var') {
magnetM += (((isDikey ? ((en * 3) + (boy * 2)) : ((en * 2) + (boy * 3))) / 100)) * q;
}
if (i.tulType === 'polen') polenMeshM2 += m2; else pliseMeshM2 += m2;
cordM += (((en + boy + 26) * 4 / 100) * q);
} else {
const tipLower = String(i.menteseliTip || '').toLowerCase();
const isCiftKapi = tipLower.includes('cift');
const isKapi = tipLower.includes('kapi');
const tacVal = parseFloat(i.tac) || en;
const dikmeVal = parseFloat(i.dikme) || boy;
const kanatVal = parseFloat(i.kanat) || boy;
​menteseKasaM += (((tacVal * 2) + (dikmeVal * 2)) / 100) * q;
menteseKanatM += (((tacVal * 2) + (kanatVal * (isCiftKapi ? 4 : 2))) / 100) * q;
menteseHingeSet += (isCiftKapi ? 4 : (isKapi ? 3 : 2)) * q;
menteseLockQty += (isCiftKapi ? 2 : (isKapi ? 2 : 1)) * q;
menteseWedgeQty += (isCiftKapi ? 8 : 4) * q;
if (i.tulType === 'kedi') kediMeshM2 += m2; else duzMeshM2 += m2;
}
​toSafeArray(i.customAccessories).forEach(ca => {
if (!ca.accId) return;
let found = null;
toSafeArray(appSettings.productGroups).forEach(pg => {
const a = toSafeArray(pg.accessories).find(x => x.id === ca.accId);
if (a) found = a;
});
if (found) {
if (!extraAccMap[found.id]) extraAccMap[found.id] = { name: found.name, unit: found.unit || 'Adet', qty: 0, cost: safeNumber(found.cost, 0) };
extraAccMap[found.id].qty += (safeNumber(ca.qty, 1) * q);
}
});
});
​const totalAllProfileM = pliseKasaM + pliseKanatM + menteseKasaM + menteseKanatM + curtainProfM;
const totalAllMeshM2 = pliseMeshM2 + polenMeshM2 + duzMeshM2 + kediMeshM2 + curtainFabM2;
​const rowsData = [];
const addRow = (name, unit, qtyVal, unitCost, note = '') => {
if (qtyVal <= 0) return;
const total = roundMoney(qtyVal * unitCost);
rowsData.push({ name, unit, qtyVal, unitCost, total, note });
};
​addRow('Plise Kasa Profili (Taç + Dikme)', 'm', pliseKasaM, cPliseProf, ${Math.ceil(pliseKasaM / 6.0)} Boy 6m);
addRow('Plise Kanat Profili', 'm', pliseKanatM, cPliseProf, ${Math.ceil(pliseKanatM / 6.0)} Boy 6m);
addRow('Menteşeli Kasa Profili (Taç + Dikme)', 'm', menteseKasaM, cMenteseProf, ${Math.ceil(menteseKasaM / 6.0)} Boy 6m);
addRow('Menteşeli Kanat Profili', 'm', menteseKanatM, cMenteseProf, ${Math.ceil(menteseKanatM / 6.0)} Boy 6m);
addRow('Plise Perde Profili (Üst + Alt)', 'm', curtainProfM, cPliseProf, ${Math.ceil(curtainProfM / 6.0)} Boy 6m);
​addRow('Plise Tül', 'm²', pliseMeshM2, cPliseMesh);
addRow('Polen Tülü', 'm²', polenMeshM2, cPolenMesh);
addRow('Menteşeli Düz Tül', 'm²', duzMeshM2, cDuzMesh);
addRow('Menteşeli Kedi Tülü', 'm²', kediMeshM2, cKediMesh);
addRow('Plise Perde Kumaş + Sabit Sarfiyat', 'm²', curtainFabM2, 200 + curtainFixedM2);
​addRow('Plise İpi', 'm', cordM, cCord);
addRow('Şerit Mıknatıs', 'm', magnetM, cMag);
addRow('Plise Köşe Takozu', 'Adet', pliseWedgeQty, cWedge);
addRow('Menteşe Seti', 'Set', menteseHingeSet, cHinge);
addRow('Çıt Çıt Kilit', 'Adet', menteseLockQty, cLock);
addRow('Menteşeli Köşe Takozu', 'Adet', menteseWedgeQty, cWedge);
​Object.values(extraAccMap).forEach(ex => addRow(Ekstra: ${ex.name}, ex.unit, ex.qty, ex.cost));
​const totCost = rowsData.reduce((s, r) => s + r.total, 0);
​document.getElementById('conTotalProfileMeters').innerText = ${totalAllProfileM.toFixed(2)} m;
document.getElementById('conTotalProfileBars').innerText = (${Math.ceil(totalAllProfileM / 6.0)} Boy 6m);
document.getElementById('conTotalMeshM2').innerText = ${totalAllMeshM2.toFixed(2)} m²;
document.getElementById('conTotalCordMeters').innerText = ${cordM.toFixed(1)} m;
document.getElementById('conTotalCostEstimate').innerText = ${totCost.toFixed(2)} ₺;
​tbody.innerHTML = rowsData.map(r => <tr class="hover:bg-slate-50"> <td class="p-3.5 font-bold text-slate-800">${escapeHTML(r.name)}${r.note ? <span class="ml-1.5 text-[10px] font-bold bg-petrol-50 text-petrol-800 border border-petrol-200 px-2 py-0.5 rounded-full">${escapeHTML(r.note)}</span> : ''}</td> <td class="p-3.5 text-center text-slate-500 font-bold">${escapeHTML(r.unit)}</td> <td class="p-3.5 text-center font-black text-petrol-900">${r.unit === 'Adet' || r.unit === 'Set' ? Math.round(r.qtyVal) : r.qtyVal.toFixed(2)}</td> <td class="p-3.5 text-right">${r.unitCost.toFixed(2)} ₺</td> <td class="p-3.5 text-right font-black text-emerald-700">${r.total.toFixed(2)} ₺</td> </tr>).join('');
}
​function applySettingsToUI() {
const wp = document.getElementById('settingWorkshopPin'); if (wp) wp.value = appSettings.workshopPin || '';
if (typeof applyCustomerAndSecretarySettingsToUI === 'function') applyCustomerAndSecretarySettingsToUI();
if (typeof renderPriceHistoryList === 'function') renderPriceHistoryList();
document.getElementById('settingMontajPrice').value = appSettings.montajPrice; document.getElementById('settingPerakendePrice').value = appSettings.perakendePrice; document.getElementById('settingKdvRate').value = appSettings.kdvRate; document.getElementById('settingMinM2').value = appSettings.minM2;
const c = appSettings.cutDeductions || DEFAULT_SETTINGS.cutDeductions;
document.getElementById('cut_plise_dis_tac').value = c.plise?.dis?.tac ?? 8.0; document.getElementById('cut_plise_dis_dikme').value = c.plise?.dis?.dikme ?? 4.0; document.getElementById('cut_plise_dis_kanat').value = c.plise?.dis?.kanat ?? 8.5; document.getElementById('cut_plise_dis_tul').value = c.plise?.dis?.tul ?? 4.5;
document.getElementById('cut_plise_ic_tac').value = c.plise?.ic?.tac ?? 0.0; document.getElementById('cut_plise_ic_dikme').value = c.plise?.ic?.dikme ?? 4.0; document.getElementById('cut_plise_ic_kanat').value = c.plise?.ic?.kanat ?? 0.5; document.getElementById('cut_plise_ic_tul').value = c.plise?.ic?.tul ?? 3.5;
document.getElementById('cut_mentese_dis_tac').value = c.mentese?.dis?.tac ?? 5.0; document.getElementById('cut_mentese_dis_dikme').value = c.mentese?.dis?.dikme ?? 5.0; document.getElementById('cut_mentese_dis_kanat').value = c.mentese?.dis?.kanat ?? 9.0; document.getElementById('cut_mentese_dis_tul').value = c.mentese?.dis?.tul ?? 5.0;
document.getElementById('cut_mentese_ic_tac').value = c.mentese?.ic?.tac ?? 0.0; document.getElementById('cut_mentese_ic_dikme').value = c.mentese?.ic?.dikme ?? 0.0; document.getElementById('cut_mentese_ic_kanat').value = c.mentese?.ic?.kanat ?? 4.0; document.getElementById('cut_mentese_ic_tul').value = c.mentese?.ic?.tul ?? 0.0;
}
​function renderProductRecipes() {
const cnt = document.getElementById('productRecipesContainer'); if (!cnt) return;
if (!appSettings.productGroups || !appSettings.productGroups.length) appSettings.productGroups = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.productGroups));
cnt.innerHTML = appSettings.productGroups.map((g, i) => <div class="bg-slate-50/80 p-4 rounded-xl border border-slate-200"><div class="flex justify-between items-center border-b border-slate-200 pb-3 mb-3"><h3 class="font-extrabold text-sm text-petrol-950"><i class="fa-solid fa-box text-petrol-600 mr-2"></i> ${escapeHTML(g.name)}</h3><div class="space-x-2"><button onclick="addNewAccessoryToGroupPrompt(${i})" class="text-[11px] bg-white hover:bg-slate-100 border border-slate-200 px-3 py-1.5 rounded-lg font-bold">+ Aksesuar</button><button onclick="deleteProductGroup(${i})" class="text-rose-600 text-[11px] bg-rose-50 hover:bg-rose-100 border border-rose-200 px-3 py-1.5 rounded-lg font-bold">Grubu Sil</button></div></div><div class="overflow-x-auto rounded-xl border border-slate-200 bg-white"><table class="w-full text-left text-xs tabular-nums"><thead class="bg-slate-50 font-extrabold text-slate-500 text-[10px] uppercase border-b border-slate-200"><tr><th class="p-2.5">Adı</th><th class="p-2.5">Birim</th><th class="p-2.5 text-right">Maliyet</th><th class="p-2.5 text-center">Sil</th></tr></thead><tbody class="divide-y divide-slate-100">${toSafeArray(g.accessories).map((a, ai) => <tr><td class="p-2.5 font-bold text-slate-800">{escapeHTML(a.name)}</td><td class="p-2.5 text-slate-600">{escapeHTML(a.unit)}</td><td class="p-2.5 text-right"><input type="number" step="0.1" value="${a.cost}" data-gidx="${i}" data-aidx="${ai}" class="recipe-cost-input w-20 border border-slate-200 rounded-lg px-2 py-1 font-bold text-right outline-none"></td><td class="p-2.5 text-center"><button onclick="deleteGroupAccessory(${i},${ai})" class="text-rose-500 hover:bg-rose-50 p-1.5 rounded-lg"><i class="fa-solid fa-xmark"></i></button></td></tr>).join('')}</tbody></table></div></div>).join('');
}
​function addNewProductGroupPrompt() {
openPromptDialog({
title: 'Yeni Ürün Grubu',
message: 'Yeni grup adını giriniz:',
placeholder: 'Örn: Sürme Sistem',
onConfirm: (n) => {
if (n && n.trim()) {
appSettings.productGroups.push({ id: "pg-" + Date.now(), name: n.trim(), accessories: [] });
StorageManager.save(appSettings); renderProductRecipes();
showToast('Yeni grup eklendi.', 'success');
}
}
});
}
function deleteProductGroup(i) {
openConfirmDialog({
title: 'Grubu Sil',
message: 'Bu ürün grubu ve içindeki aksesuarlar silinsin mi?',
okText: 'Sil',
danger: true,
onConfirm: () => {
appSettings.productGroups.splice(i, 1); StorageManager.save(appSettings); renderProductRecipes();
showToast('Grup silindi.', 'info');
}
});
}
function addNewAccessoryToGroupPrompt(i) {
openPromptDialog({
title: 'Yeni Aksesuar',
message: 'Malzeme / aksesuar adını giriniz:',
placeholder: 'Örn: Köşe Takozu',
onConfirm: (n) => {
if (!n || !n.trim()) return;
openPromptDialog({
title: 'Birim Maliyet',
message: ${n.trim()} için birim maliyet (₺) giriniz:,
defaultValue: '0',
onConfirm: (cStr) => {
const c = parseFloat(cStr) || 0;
appSettings.productGroups[i].accessories.push({ id: "acc-" + Date.now(), name: n.trim(), unit: "Adet", cost: c });
StorageManager.save(appSettings); renderProductRecipes();
showToast('Aksesuar eklendi.', 'success');
}
});
}
});
}
function deleteGroupAccessory(g, a) { appSettings.productGroups[g].accessories.splice(a, 1); StorageManager.save(appSettings); renderProductRecipes(); calculateAllRows(); calculateMaterialConsumption(); }
function saveProductRecipesManual(silent = false) { document.querySelectorAll('.recipe-cost-input').forEach(inp => { const gIdx = parseInt(inp.getAttribute('data-gidx')), aIdx = parseInt(inp.getAttribute('data-aidx')); if (appSettings.productGroups[gIdx]?.accessories[aIdx]) appSettings.productGroups[gIdx].accessories[aIdx].cost = parseFloat(inp.value) || 0; }); StorageManager.save(appSettings); calculateAllRows(); calculateMaterialConsumption(); if (!silent) showToast("Reçeteler kaydedildi!", "success"); }
function resetRecipesToDefaultPrompt() {
openConfirmDialog({
title: 'Reçeteleri Sıfırla',
message: 'Tüm aksesuar reçeteleri varsayılan maliyetlere sıfırlansın mı?',
okText: 'Sıfırla',
danger: true,
onConfirm: () => { appSettings.productGroups = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.productGroups)); StorageManager.save(appSettings); renderProductRecipes(); calculateAllRows(); showToast('Reçeteler sıfırlandı.', 'info'); }
});
}
function savePricingParamsOnly(silent = false) { appSettings.montajPrice = parseFloat(document.getElementById('settingMontajPrice').value) || 0; appSettings.perakendePrice = parseFloat(document.getElementById('settingPerakendePrice').value) || 0; appSettings.kdvRate = parseFloat(document.getElementById('settingKdvRate').value) || 0; appSettings.minM2 = parseFloat(document.getElementById('settingMinM2').value) || 0; StorageManager.save(appSettings); calculateAllRows(); calculateMaterialConsumption(); if (!silent) showToast("Fiyatlar kaydedildi!", "success"); }
function saveCuttingParamsOnly(silent = false) {
appSettings.cutDeductions = {
plise: { dis: { tac: parseFloat(document.getElementById('cut_plise_dis_tac').value)||0, dikme: parseFloat(document.getElementById('cut_plise_dis_dikme').value)||0, kanat: parseFloat(document.getElementById('cut_plise_dis_kanat').value)||0, tul: parseFloat(document.getElementById('cut_plise_dis_tul').value)||0 }, ic: { tac: parseFloat(document.getElementById('cut_plise_ic_tac').value)||0, dikme: parseFloat(document.getElementById('cut_plise_ic_dikme').value)||0, kanat: parseFloat(document.getElementById('cut_plise_ic_kanat').value)||0, tul: parseFloat(document.getElementById('cut_plise_ic_tul').value)||0 } },
mentese: { dis: { tac: parseFloat(document.getElementById('cut_mentese_dis_tac').value)||0, dikme: parseFloat(document.getElementById('cut_mentese_dis_dikme').value)||0, kanat: parseFloat(document.getElementById('cut_mentese_dis_kanat').value)||0, tul: parseFloat(document.getElementById('cut_mentese_dis_tul').value)||0 }, ic: { tac: parseFloat(document.getElementById('cut_mentese_ic_tac').value)||0, dikme: parseFloat(document.getElementById('cut_mentese_ic_dikme').value)||0, kanat: parseFloat(document.getElementById('cut_mentese_ic_kanat').value)||0, tul: parseFloat(document.getElementById('cut_mentese_ic_tul').value)||0 } }
};
StorageManager.save(appSettings); calculateAllRows(); calculateMaterialConsumption(); if (!silent) showToast("Kesim payları kaydedildi!", "success");
}
function saveAllSettingsMaster() { savePricingParamsOnly(true); saveCuttingParamsOnly(true); saveWhatsAppTemplates(true); saveProductRecipesManual(true); saveCurtainSettings(true); showToast("Tüm parametre ve reçeteler kaydedildi!", "success"); }
function emergencyRestoreSettings() {
appSettings.productGroups = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.productGroups)); appSettings.whatsappTemplates = JSON.parse(JSON.stringify(DEFAULT_WHATSAPP_TEMPLATES)); appSettings.cutDeductions = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.cutDeductions));
StorageManager.save(appSettings); refreshAllUI(); calculateAllRows(); showToast("Varsayılan ayarlar onarıldı!", "success");
}
​function exportSettingsBackup() {
const blob = new Blob([JSON.stringify(appSettings, null, 2)], { type: "application/json;charset=utf-8" });
const a = document.createElement('a'); a.href = URL.createObjectURL(blob); a.download = FixHouse_Yedek_${new Date().toISOString().slice(0, 10)}.json; a.click();
showToast('Yedek dosyası indirildi.', 'success');
}
async function shareSettingsBackup() {
const file = new File([JSON.stringify(appSettings, null, 2)], FixHouse_ERP_Yedek_${new Date().toISOString().slice(0, 10)}.json, { type: 'application/json' });
if (navigator.share && navigator.canShare && navigator.canShare({ files: [file] })) { try { await navigator.share({ files: [file], title: 'Fix House Sistem Yedeği' }); } catch (e) {} }
else showToast("Cihazınız doğrudan dosya paylaşımını desteklemiyor. JSON indirip gönderebilirsiniz.", "info");
}
function importSettingsBackup(e) {
const file = e.target.files[0]; if (!file) return;
const r = new FileReader();
r.onload = ev => {
try {
const parsed = JSON.parse(String(ev.target.result || ''));
if (parsed) { appSettings = StorageManager.migrateAndHeal(parsed); StorageManager.save(appSettings); refreshAllUI(); showToast('Yedek verileri yüklendi!', 'success'); }
} catch (err) { showToast('Hata: ' + err.message, 'error'); }
};
r.readAsText(file);
}
​function createAutoBackup(currentData) {
try {
let backups = safeJsonParse(readStorageValue(AUTO_BACKUP_KEY, '[]'), []);
if (!Array.isArray(backups)) backups = [];
const dataStr = JSON.stringify(currentData);
if (backups.length > 0 && backups[0].dataStr === dataStr) return;
backups.unshift({ timestamp: new Date().toLocaleString('tr-TR'), dataStr, summary: Yedekleme Noktası });
if (backups.length > MAX_BACKUPS) backups = backups.slice(0, MAX_BACKUPS);
writeStorageValue(AUTO_BACKUP_KEY, backups);
} catch(e) {}
}
function openAutoBackupModal() {
const tbody = document.getElementById('autoBackupTableBody'); if (!tbody) return;
const backups = safeJsonParse(readStorageValue(AUTO_BACKUP_KEY, '[]'), []);
tbody.innerHTML = (!Array.isArray(backups) || !backups.length) ? <tr><td colspan="3" class="text-center py-6 text-slate-400">Yedek bulunmuyor.</td></tr> : backups.map((b, idx) => <tr class="border-b hover:bg-slate-50 transition"><td class="p-3 font-bold text-slate-700">${b.timestamp} ${idx === 0 ? '<span class="ml-1 text-[10px] bg-emerald-100 text-emerald-700 px-2 py-0.5 rounded font-black">En Güncel</span>' : ''}</td><td class="p-3 text-center text-slate-500 font-medium">${b.summary}</td><td class="p-3 text-right"><button onclick="restoreAutoBackup(${idx})" class="bg-blue-600 hover:bg-blue-700 text-white px-3 py-1.5 rounded-lg text-[11px] font-bold shadow transition">Geri Dön</button></td></tr>).join('');
document.getElementById('autoBackupModal').classList.remove('hidden');
}
function closeAutoBackupModal() { document.getElementById('autoBackupModal').classList.add('hidden'); }
function restoreAutoBackup(index) {
const backups = safeJsonParse(readStorageValue(AUTO_BACKUP_KEY, '[]'), []);
if (Array.isArray(backups) && backups[index]) {
openConfirmDialog({
title: 'Zaman Makinesi',
message: Sistemi ${backups[index].timestamp} tarihli yedeğe döndürmek istiyor musunuz?,
okText: 'Geri Yükle',
onConfirm: () => {
appSettings = JSON.parse(backups[index].dataStr); appSettings.updatedAt = new Date().toISOString(); StorageManager.save(appSettings); closeAutoBackupModal(); refreshAllUI(); showToast("Sistem geri yüklendi!", "success");
}
});
}
}
function masterReset() {
verifyAdminPinAsync("Tüm sistemi sıfırlamayı", () => {
openPromptDialog({
title: 'Kritik Sıfırlama Onayı',
message: 'DİKKAT! Tüm ayarlar, sepet ve cari hesaplar sıfırlanacaktır. Onaylamak için SIFIRLA yazınız:',
placeholder: 'SIFIRLA',
okText: 'Sıfırla',
onConfirm: (txt) => {
if (txt === 'SIFIRLA') {
try { localStorage.clear(); } catch (e) {}
location.reload();
} else {
showToast('Sıfırlama iptal edildi.', 'info');
}
}
});
});
}
function changeAppPassword() {
const input = document.getElementById('settingNewPin'); if (!input) return;
const newPin = sanitizeText(input.value); if (newPin.length < 4) return showToast("Şifre en az 4 karakter olmalıdır!", "warning");
SecureStorage.write(PIN_STORAGE_KEY, newPin); appSettings.appPin = newPin; StorageManager.save(appSettings); input.value = ''; showToast(Sistem PIN şifresi güncellendi!, 'success');
}
​const SMART_WA_POOL = {
all: [
'Sayın {MUSTERI}, Fix House olarak talebinizle ilgili bilgilendirme yapmak isteriz. Detaylar için bizimle iletişime geçebilirsiniz.',
'Merhaba {MUSTERI}, Fix House siparişinizle ilgili güncel durum bilgisi aşağıdadır. Sorularınız için her zaman buradayız.'
],
cart: [
'Sayın {MUSTERI}, ölçüleriniz ve fiyat teklifiniz hazırlanmıştır. Onayınızla birlikte siparişinizi hemen üretime alacağız.',
'Merhaba {MUSTERI}, Fix House sineklik ve plise perde teklif detaylarınız aşağıdadır. İnceleyip onayladığınızda imalat sürecini başlatabiliriz.'
],
archive_prod: [
'Sayın {MUSTERI}, siparişiniz atölyemizde kesim ve montaj hazırlığı için üretime alınmıştır. Tamamlandığında size bilgi vereceğiz.',
'Merhaba {MUSTERI}, ürününüz şu anda Fix House atölyesinde üretilmektedir. En kısa sürede montaj randevusu için dönüş yapacağız.'
],
archive_ready: [
'Sayın {MUSTERI}, siparişinizin üretimi tamamlanmış olup montaja hazırdır. Müsait olduğunuz gün ve saati iletirseniz ekibimizi planlayalım.',
'Merhaba {MUSTERI}, ürünleriniz kontrol edilerek teslimata hazır hale getirilmiştir. Montaj için uygun olduğunuz zamanı paylaşabilirsiniz.'
],
archive_done: [
'Sayın {MUSTERI}, montaj ve teslimat işleminiz başarıyla tamamlanmıştır. Güle güle kullanmanızı diler, bizi tercih ettiğiniz için teşekkür ederiz.',
'Merhaba {MUSTERI}, Fix House olarak hizmetimizden memnun kalmanızı dileriz. Herhangi bir ihtiyacınızda 0533 443 32 23 üzerinden bize ulaşabilirsiniz.'
],
ledger: [
'Sayın {MUSTERI}, Fix House cari hesabınıza ait güncel kalan bakiyeniz {BAKIYE} TL'dir. Ödemeleriniz için teşekkür eder, iyi çalışmalar dileriz.',
'Merhaba {MUSTERI}, hesabınızdaki {TUTAR} TL tutarlı işlemden kalan güncel bakiye {BAKIYE} TL olarak görünmektedir. Bilgilerinize sunarız.'
]
};
​function generateSmartWhatsAppTemplate(idx) {
const tpl = appSettings.whatsappTemplates[idx];
if (!tpl) return;
const loc = tpl.location || 'all';
const pool = SMART_WA_POOL[loc] || SMART_WA_POOL.all;
const currentIdx = pool.indexOf(tpl.text);
const nextText = pool[(currentIdx + 1) % pool.length];
tpl.text = nextText;
const locMeta = WA_LOCATIONS.find(l => l.value === loc);
if (!tpl.title || tpl.title.startsWith('📌 Yeni')) {
tpl.title = locMeta ? ✨ ${locMeta.label.split('—').pop().trim()} : '✨ Akıllı Mesaj';
}
StorageManager.save(appSettings);
renderWhatsAppTemplatesUI();
showToast('Seçili konuma göre akıllı mesaj oluşturuldu!', 'success');
}
​function renderWhatsAppTemplatesUI() {
const cnt = document.getElementById('waTemplatesContainer'); if (!cnt) return;
if (!Array.isArray(appSettings.whatsappTemplates) || appSettings.whatsappTemplates.length === 0) {
appSettings.whatsappTemplates = JSON.parse(JSON.stringify(DEFAULT_WHATSAPP_TEMPLATES));
}
cnt.innerHTML = appSettings.whatsappTemplates.map((tpl, i) => {
const loc = tpl.location || 'all';
const locOpts = WA_LOCATIONS.map(l => <option value="${l.value}" ${loc === l.value ? 'selected' : ''}>${escapeHTML(l.label)}</option>).join('');
return <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 space-y-2.5 relative"> <div class="flex items-center gap-2"> <input type="text" value="${escapeHTML(tpl.title)}" onchange="updateWaTemplateTitle(${i}, this.value)" class="flex-1 font-bold text-slate-800 bg-white border border-slate-200 rounded-lg px-2.5 py-1.5 outline-none focus:border-petrol-500"> <button type="button" onclick="generateSmartWhatsAppTemplate(${i})" title="Konuma göre otomatik mesaj yaz" class="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition flex items-center gap-1 whitespace-nowrap"><i class="fa-solid fa-wand-magic-sparkles"></i> Akıllı Yaz</button> <button type="button" onclick="deleteWhatsAppTemplate(${i})" class="text-rose-500 hover:bg-rose-50 p-1.5 rounded-lg transition"><i class="fa-solid fa-xmark"></i></button> </div> <div> <label class="block text-[10px] font-bold text-slate-500 uppercase mb-1">Gönderim Konumu / Amacı</label> <select onchange="updateWaTemplateLocation(${i}, this.value)" class="w-full border border-slate-200 bg-white rounded-lg px-2.5 py-1.5 text-xs font-bold text-petrol-900 outline-none">${locOpts}</select> </div> <textarea rows="2" onchange="updateWaTemplateText(${i}, this.value)" class="w-full p-2.5 border border-slate-200 bg-white rounded-xl outline-none focus:border-petrol-500 text-xs">${escapeHTML(tpl.text)}</textarea> </div>;
}).join('');
}
function updateWaTemplateTitle(idx, val) { if (appSettings.whatsappTemplates[idx]) appSettings.whatsappTemplates[idx].title = val; }
function updateWaTemplateLocation(idx, val) { if (appSettings.whatsappTemplates[idx]) appSettings.whatsappTemplates[idx].location = val; }
function updateWaTemplateText(idx, val) { if (appSettings.whatsappTemplates[idx]) appSettings.whatsappTemplates[idx].text = val; }
function addNewWhatsAppTemplate() {
if (!Array.isArray(appSettings.whatsappTemplates)) appSettings.whatsappTemplates = [];
appSettings.whatsappTemplates.push({ id: 'wa-' + Date.now(), location: 'all', title: '📌 Yeni Şablon', text: 'Sayın {MUSTERI}, ' });
StorageManager.save(appSettings);
renderWhatsAppTemplatesUI();
}
function deleteWhatsAppTemplate(idx) {
openConfirmDialog({
title: 'Şablonu Sil',
message: 'Bu WhatsApp şablonu silinsin mi?',
okText: 'Sil',
danger: true,
onConfirm: () => { appSettings.whatsappTemplates.splice(idx, 1); StorageManager.save(appSettings); renderWhatsAppTemplatesUI(); }
});
}
function saveWhatsAppTemplates(silent = false) { StorageManager.save(appSettings); if (!silent) showToast("WhatsApp şablonları kaydedildi.", "success"); }
​function openWaSendModal(orderId, contextLoc = null) {
activeWaOrderId = orderId;
if (!Array.isArray(appSettings.whatsappTemplates) || appSettings.whatsappTemplates.length === 0) {
appSettings.whatsappTemplates = JSON.parse(JSON.stringify(DEFAULT_WHATSAPP_TEMPLATES));
}
const allTpls = appSettings.whatsappTemplates;
let filtered = contextLoc ? allTpls.filter(t => (t.location || 'all') === contextLoc || (t.location || 'all') === 'all') : allTpls;
if (!filtered.length) filtered = allTpls;
​const locLabelMap = Object.fromEntries(WA_LOCATIONS.map(l => [l.value, l.label]));
document.getElementById('waSendButtonsContainer').innerHTML = filtered.map(tpl =>  <button onclick="executeWaSend('${tpl.id}')" class="w-full text-left bg-slate-50 hover:bg-emerald-50 border border-slate-200 p-3 rounded-xl transition"> <div class="flex justify-between items-center gap-2"> <span class="font-bold text-slate-800">${escapeHTML(tpl.title)}</span> <span class="text-[9px] font-bold bg-white border border-slate-200 px-2 py-0.5 rounded-full text-slate-500">${escapeHTML((locLabelMap[tpl.location || 'all'] || 'Genel').split('—').pop().trim())}</span> </div> <div class="text-[10px] text-slate-500 truncate mt-1">${escapeHTML(tpl.text)}</div> </button>).join('');
document.getElementById('waSendModal').classList.remove('hidden');
}
function closeWaSendModal() { document.getElementById('waSendModal').classList.add('hidden'); activeWaOrderId = null; }
function buildWaOrderMessage(o, tpl) {
const fin = computeOrderFinancials(o);
let pLines = toSafeArray(o.items).map(i => • ${i.seq}) ${(i.pType || '').toUpperCase()} (${i.color}) - ${i.en}x${i.boy} cm [${i.qty} Adet]).join('\n');
let msg = tpl.text
.replace(/{MUSTERI}/g, o.customerName || 'Müşterimiz')
.replace(/{TUTAR}/g, fin.netPayable.toFixed(2))
.replace(/{BAKIYE}/g, fin.balanceDue.toFixed(2));
msg += \n\n*Sipariş No:* #${o.id}\n*Tarih:* ${o.date}\n\n*Ürün Detayları:*\n${pLines}\n------------------------------\n*Liste Tutarı:* ${fin.listPrice.toFixed(2)} TL;
if (fin.discRate > 0) msg += \n*İskonto:* %${fin.discRate} (-${fin.discountAmt.toFixed(2)} TL);
if (fin.depositAmt > 0) msg += \n*Alınan Kapora:* ${fin.depositAmt.toFixed(2)} TL;
msg += \n*Kalan Bakiye:* *${fin.balanceDue.toFixed(2)} TL*\n------------------------------\nİletişim: 0533 443 32 23;
return msg;
}
function findOrderAnywhere(orderId) {
return toSafeArray(appSettings.cart).find(x => x.id === orderId) || toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
}
function executeWaSend(templateId) {
const o = findOrderAnywhere(activeWaOrderId), tpl = (appSettings.whatsappTemplates || []).find(x => x.id === templateId);
if (!o || !tpl) return;
let phone = (o.customerPhone || '').replace(/\D/g, ''); if (phone.startsWith('0')) phone = '9' + phone; else if (phone.length === 10) phone = '90' + phone;
window.open(https://wa.me/${phone}?text=${encodeURIComponent(buildWaOrderMessage(o, tpl))}, 'blank'); closeWaSendModal();
}
function executeBulkWaSend(templateId) {
const ids = activeWaOrderId.replace("BULK", "").split(','), tpl = (appSettings.whatsappTemplates || []).find(x => x.id === templateId); if (!tpl) return;
ids.forEach((id, index) => {
const o = findOrderAnywhere(id); if (!o) return;
let phone = (o.customerPhone || '').replace(/\D/g, ''); if (phone.startsWith('0')) phone = '9' + phone; else if (phone.length === 10) phone = '90' + phone;
setTimeout(() => window.open(https://wa.me/${phone}?text=${encodeURIComponent(buildWaOrderMessage(o, tpl))}, '_blank'), index * 800);
});
closeWaSendModal(); toggleAllCartItems(false);
}
​function generateCode128SVG(text, height = 28) {
const p = ["212222","222122","222221","121223","121322","131222","122213","122312","132212","221213","221312","231212","112232","122132","122231","113222","123122","123221","223211","221132","221231","213212","223112","312131","311222","321122","321221","312212","322112","322211","212123","212321","232121","111323","131123","131321","112313","132113","132311","211313","231113","231311","112133","112331","132131","113123","113321","133121","313121","211331","231131","213113","213311","213131","311123","311321","331121","312113","312311","332111","314111","221411","431111","111224","111422","121124","121421","141122","141221","112214","112412","122114","122411","142112","142211","241211","221114","413111","241112","134111","111242","121142","121241","114212","124112","124211","411212","421112","421211","212141","214121","412121","111143","111341","131141","114113","114311","411113","411311","113141","114131","311141","411131","211412","211214","211232","2331112"];
let c = [104], chk = 104;
for (let i = 0; i < text.length; i++) { let cd = text.charCodeAt(i) - 32; if (cd < 0 || cd > 95) cd = 0; c.push(cd); chk += cd * (i + 1); }
c.push(chk % 103, 106);
let b = ""; c.forEach(x => { if (p[x]) for (let j = 0; j < p[x].length; j++) b += (j % 2 === 0 ? "1" : "0").repeat(parseInt(p[x][j])); });
let r = "", cX = 0; const uW = 1.35;
for (let i = 0; i < b.length; i++) { if (b[i] === "1") r += <rect x="${(cX * uW).toFixed(1)}" y="0" width="${uW.toFixed(1)}" height="${height}" fill="#000"/>; cX++; }
return <svg viewBox="0 0 ${(cX * uW).toFixed(1)} ${height}" style="width:100%; height:${height}px; display:block;">${r}</svg>;
}
function getColorBadgeSVG(cN) {
const c = (cN || '').trim().toLowerCase();
if (c.includes('antrasit')) return <span style="background:#000; color:#fff; border:1px solid #000; padding:1px 3px; font-weight:900; font-size:7pt; -webkit-print-color-adjust:exact;">ANTRASİT</span>;
return <span style="border:1px solid #000; padding:1px 3px; font-weight:900; font-size:7pt;">${escapeHTML(cN.toUpperCase())}</span>;
}
function getSpecialMeshBadge(t) {
const c = (t || '').trim().toLowerCase();
if (c.includes('kedi')) return <span style="background:#000; color:#fff; padding:1px 4px; font-weight:900; font-size:7pt; -webkit-print-color-adjust:exact;">DİKKAT: KEDİ TÜLÜ</span>;
if (c.includes('polen')) return <span style="background:#000; color:#fff; padding:1px 4px; font-weight:900; font-size:7pt; -webkit-print-color-adjust:exact;">DİKKAT: POLEN TÜLÜ</span>;
return '';
}
function getDoubleWingBadge(i) {
const d = (i.dir || '').toLowerCase(), n = (i.note || '').toLowerCase(), m = (i.menteseliTip || '').toLowerCase();
return (d.includes('duble') || d.includes('cift') || n.includes('duble') || n.includes('çift') || m.includes('cift')) ? <span style="background:#000; color:#fff; padding:1px 3px; font-weight:900; font-size:6.5pt; -webkit-print-color-adjust:exact;">◄||► DUBLE</span> : '';
}
​let activePostPrintOrder = null;
function safePrintAction(type) {
if (isProcessing) return; const ord = getOrderData(); if (!ord.items.length) return showToast("Yazdırmak için en az 1 ölçü satırı giriniz!", "warning");
try { isProcessing = true; if (type === 'a4') printDirectA4(ord); else if (type === 'zebra') printZebraLabels(ord); } finally { setTimeout(() => isProcessing = false, 800); }
}
function printCartOrderA4ThenZebraById(id) {
const o = (appSettings.cart || []).find(x => x.id === id); if (!o) return;
registerOrderToCustomerLedger(o);
archiveOrderFromCart(o);
activePostPrintOrder = o;
printDirectA4(o);
setTimeout(() => document.getElementById('postPrintModal').classList.remove('hidden'), 1200);
document.getElementById('btnPostPrintZebra').onclick = () => { document.getElementById('postPrintModal').classList.add('hidden'); setTimeout(() => printZebraLabels(activePostPrintOrder), 300); };
document.getElementById('btnPostPrintDeleteOnly').onclick = () => { document.getElementById('postPrintModal').classList.add('hidden'); };
}
​function computeBarCuttingOptimization(items, stockLen = 600) {
const groups = {};
toSafeArray(items).forEach(i => {
const q = Math.max(1, parseInt(i.qty) || 1);
const sys = (i.pType || 'plise').toUpperCase();
const col = (i.color || 'STANDART').toUpperCase();
const key = ${sys} - ${col};
if (!groups[key]) groups[key] = [];
​const tac = parseFloat(i.tac) || 0;
const dikme = parseFloat(i.dikme) || 0;
const kanat = parseFloat(i.kanat) || 0;
const dirLower = (i.dir || '').toLowerCase();
const isDuble = (i.pType === 'plise') && (dirLower.includes('duble') || dirLower.includes('cift'));
const kanatCountPerUnit = (i.pType === 'plise') ? (isDuble ? 2 : 1) : 2;
​for (let n = 0; n < q; n++) {
if (tac > 0) { groups[key].push(tac); groups[key].push(tac); }
if (dikme > 0) { groups[key].push(dikme); groups[key].push(dikme); }
if (kanat > 0) {
for (let k = 0; k < kanatCountPerUnit; k++) groups[key].push(kanat);
}
}
});
​let totalBars = 0;
let totalWaste = 0;
const barDetails = {};
Object.keys(groups).forEach(key => {
const cuts = groups[key].filter(c => c > 0 && c <= stockLen).sort((a, b) => b - a);
const bars = [];
const barCuts = [];
cuts.forEach(c => {
let placed = false;
for (let b = 0; b < bars.length; b++) {
if (bars[b] >= c) {
bars[b] -= c;
barCuts[b].push(c);
placed = true;
break;
}
}
if (!placed) {
bars.push(stockLen - c);
barCuts.push([c]);
}
});
totalBars += bars.length;
totalWaste += bars.reduce((sum, rem) => sum + rem, 0);
if (bars.length) {
barDetails[key] = bars.map((rem, idx) => ({ cuts: barCuts[idx], waste: rem }));
}
});
return { totalBars, totalWaste, groups, barDetails };
}
​function buildA4OrderHtml(o, withPageBreak = false) {
if (!o) return '';
const items = toSafeArray(o.items);
const sineklikItems = items.filter(i => i.pType !== 'plise-perde');
const curtainItems = items.filter(i => i.pType === 'plise-perde');
const fin = computeOrderFinancials(o);
const opt = computeBarCuttingOptimization(sineklikItems, 600);
​let html = <div class="a4-print-container" style="padding:8mm; font-family:Inter,Arial,sans-serif; color:#0f172a;${withPageBreak ? ' page-break-after:always; break-after:page;' : ''}"> <div style="display:flex; justify-content:space-between; align-items:flex-start; border-bottom:2px solid #0f766e; padding-bottom:8px; margin-bottom:10px;"> <div> <div style="font-size:15pt; font-weight:900; color:#0f766e; letter-spacing:0.5px;">FİX HOUSE — ${curtainItems.length && !sineklikItems.length ? 'PLİSE PERDE ÜRETİM FÖYÜ' : 'ÜRETİM & KESİM FÖYÜ'}</div> <div style="font-size:8.5pt; color:#475569; margin-top:2px;">Sipariş No: <b>#${escapeHTML(o.id || '')}</b> • Tarih: <b>${escapeHTML(o.date || '')}</b></div> </div> <div style="text-align:right; font-size:8.5pt;"> <div style="font-size:10.5pt; font-weight:900;">${escapeHTML(o.customerName || '')}</div> <div>Tel: <b>${escapeHTML(o.customerPhone || '-')}</b></div> <div style="color:#475569;">${escapeHTML(o.customerAddress || '')}</div> </div> </div>;
​if (sineklikItems.length) {
html += <table class="print-table" style="width:100%; border-collapse:collapse; font-size:8pt; margin-bottom:10px;"> <thead> <tr style="background:#f1f5f9;"> <th>#</th><th>Adet</th><th>Ürün</th><th>Ölçü Tipi</th><th>Renk</th><th>Ölçü (EN×BOY)</th> <th>Taç</th><th>Dikme</th><th>Kanat</th><th>Tül</th><th>İp / Kat</th><th>Not</th><th style="text-align:right;">Tutar</th> </tr> </thead> <tbody> ${sineklikItems.map((it, idx) => <tr>
<td>{idx + 1}</td>
<td style="font-weight:900;">{it.qty}</td>
<td style="font-weight:bold;">{escapeHTML((it.pType || '').toUpperCase())}</td>
<td>{it.mType === 'ic' ? 'İÇ ÖLÇÜ' : (it.mType === 'dis' ? 'DIŞ ÖLÇÜ' : '-')}</td>
<td>{escapeHTML(it.color || '-')}</td>
<td style="font-weight:900;">{it.en} × {it.boy}</td>
<td>{escapeHTML(it.tac || '-')}</td>
<td>{escapeHTML(it.dikme || '-')}</td>
<td>{escapeHTML(it.kanat || '-')}</td>
<td>{escapeHTML(it.tul || '-')}</td>
<td>{escapeHTML(it.ip || '-')}</td>
<td style="text-align:left;">{escapeHTML(it.note || '-')}</td>
<td style="text-align:right; font-weight:900;">{escapeHTML(it.price || '0.00 ₺')}</td>
</tr>).join('')} </tbody> </table>;
​const barGroups = Object.keys(opt.barDetails || {});
if (barGroups.length) {
html += <div style="border:1.5px solid #334155; border-radius:6px; padding:7px 9px; margin-bottom:10px; background:#f8fafc;"> <div style="font-size:8.5pt; font-weight:900; color:#0f766e; margin-bottom:4px;">6 METRELİK (600 CM) PROFİL KESİM ŞABLONU — Toplam: ${opt.totalBars} Boy (Fire: ${opt.totalWaste.toFixed(1)} cm)</div> ${barGroups.map(gKey => <div style="font-size:7.5pt; margin-top:3px;"><b>${escapeHTML(gKey)}:</b> ${opt.barDetails[gKey].map((b, bi) => <span style="display:inline-block; background:#fff; border:1px solid #cbd5e1; border-radius:4px; padding:1px 5px; margin:1px 3px 1px 0;">${bi + 1}. Boy: [${b.cuts.map(c => c.toFixed(1)).join(' + ')}] (Fire: ${b.waste.toFixed(1)} cm)</span>).join('')}</div>).join('')} </div>;
}
}
​if (curtainItems.length) {
html += <table class="print-table" style="width:100%; border-collapse:collapse; font-size:8pt; margin-bottom:10px;"> <thead> <tr style="background:#f5f3ff;"> <th>#</th><th>Adet</th><th>Kumaş / Renk</th><th>Kasa Rengi</th><th>Montaj</th><th>Mekanizma</th><th>Ölçü (EN×BOY)</th> <th>Profil Kesim</th><th>Kumaş Kesim</th><th>Kat / Delik</th><th>Not</th><th style="text-align:right;">Tutar</th> </tr> </thead> <tbody> ${curtainItems.map((it, idx) => <tr>
<td>{idx + 1}</td>
<td style="font-weight:900;">{it.qty}</td>
<td style="font-weight:bold;">{escapeHTML((it.fabricName || 'PLİSE PERDE').toUpperCase())}{it.fabricCode ? ' - ' + escapeHTML(it.fabricCode) : ''}</td>
<td>{escapeHTML(it.color || '-')}</td>
<td>{escapeHTML(it.mountType || '-')}</td>
<td>{escapeHTML(it.mechType || '-')}</td>
<td style="font-weight:900;">{it.en} × {it.boy}</td>
<td>{escapeHTML(it.tac || '-')}</td>
<td>{escapeHTML(it.kanat || '-')}</td>
<td>{escapeHTML(it.tul || '-')} / {escapeHTML(it.ip || '-')}</td>
<td style="text-align:left;">{escapeHTML(it.note || '-')}</td>
<td style="text-align:right; font-weight:900;">${escapeHTML(it.price || '0.00 ₺')}</td>
</tr>).join('')} </tbody> </table>;
}
​html += <div style="display:flex; justify-content:flex-end; margin-top:6px;"> <table style="width:260px; font-size:8.5pt; border-collapse:collapse; text-align:right;"> <tr><td style="padding:4px 6px; border:1px solid #cbd5e1;">Toplam Tutar:</td><td style="padding:4px 6px; border:1px solid #cbd5e1; font-weight:bold;">${fin.listPrice.toFixed(2)} ₺</td></tr> ${fin.discRate > 0 ? <tr><td style="padding:4px 6px; border:1px solid #cbd5e1;">İskonto (%{fin.discRate}):</td><td style="padding:4px 6px; border:1px solid #cbd5e1; color:#b91c1c;">-{fin.discountAmt.toFixed(2)} ₺</td></tr>: ''} <tr style="background:#f1f5f9;"><td style="padding:5px 6px; border:1px solid #334155; font-weight:900;">NET TOPLAM:</td><td style="padding:5px 6px; border:1px solid #334155; font-weight:900; color:#0f766e; font-size:10pt;">${fin.netPayable.toFixed(2)} ₺</td></tr> ${fin.depositAmt > 0 ?<tr><td style="padding:4px 6px; border:1px solid #cbd5e1;">Alınan Kapora:</td><td style="padding:4px 6px; border:1px solid #cbd5e1; color:#047857;">{fin.depositAmt.toFixed(2)} ₺</td></tr><tr><td style="padding:4px 6px; border:1px solid #cbd5e1; font-weight:bold;">Kalan Bakiye:</td><td style="padding:4px 6px; border:1px solid #cbd5e1; font-weight:bold; color:#b91c1c;">{fin.balanceDue.toFixed(2)} ₺</td></tr> : ''} </table> </div></div>;
​return html;
}
​function printDirectA4(o) {
if (!o) return;
document.getElementById('printContainerZebra').innerHTML = '';
document.getElementById('printContainerA5Receipt').innerHTML = '';
document.getElementById('printContainerA4').innerHTML = buildA4OrderHtml(o, false);
window.print();
}
​function printBulkA4(orders) {
const list = toSafeArray(orders);
if (!list.length) return showToast('Yazdırılacak sipariş seçilmedi!', 'warning');
document.getElementById('printContainerZebra').innerHTML = '';
document.getElementById('printContainerA5Receipt').innerHTML = '';
list.forEach(o => {
registerOrderToCustomerLedger(o);
archiveOrderFromCart(o);
});
document.getElementById('printContainerA4').innerHTML = list.map((o, idx) => buildA4OrderHtml(o, idx < list.length - 1)).join('');
renderCartUI();
calculateMaterialConsumption();
window.print();
}
​function printZebraLabels(o) {
if (!o) return;
let html = '';
toSafeArray(o.items).forEach((i, idx) => {
const q = Math.max(1, parseInt(i.qty) || 1);
const bVal = String(o.id || '0000').replace(/[^A-Za-z0-9]/g, '') + '-' + (idx + 1);
for (let n = 0; n < q; n++) {
if (i.pType === 'plise-perde') {
const fabName = escapeHTML((i.fabricName || 'PLİSE PERDE').replace(/\sSERIES\s/i, '').toUpperCase());
const fabCol = escapeHTML((i.fabricCode || '').toUpperCase());
const fabLine = fabCol ? `${fabName} - ${fabCol}` : fabName;
const mountLabel = escapeHTML((i.mountType || 'VİDALI SİSTEM').toUpperCase());
html += `<div class="zebra-label" style="justify-content:center; align-items:center; text-align:center; padding:2mm 4mm; gap:2px;">
<div style="font-size:10.5pt; font-weight:900; letter-spacing:0.6px; line-height:1.2;">FİX HOUSE</div>
<div style="font-size:10pt; font-weight:800; line-height:1.2; width:100%; overflow:hidden; white-space:nowrap; text-overflow:ellipsis;">${escapeHTML(o.customerName)}</div>
<div style="font-size:11.5pt; font-weight:900; line-height:1.25; margin-top:2px;">${fabLine}</div>
<div style="font-size:9.5pt; font-weight:800; line-height:1.2;">${mountLabel}</div>
<div style="font-size:13pt; font-weight:900; line-height:1.2; margin-top:1px;">${i.en} × ${i.boy} cm</div>
</div>`;
continue;
}
html += `<div class="zebra-label"><div style="display:flex; justify-content:space-between; border-bottom:1.5px solid #000; padding-bottom:1px; line-height:1;"><div><span style="font-size:10pt; font-weight:900;">FİX HOUSE</span></div><span style="font-size:8pt; font-weight:900; background:#000; color:#fff; padding:1px 4px; -webkit-print-color-adjust:exact;">#${escapeHTML(o.id)}</span></div><div style="display:flex; justify-content:space-between; margin:1.5px 0;"><div style="font-size:9.5pt; font-weight:900; text-transform:uppercase; max-width:44mm; overflow:hidden;">${escapeHTML(o.customerName)}</div><div style="display:flex; gap:3px;">${getDoubleWingBadge(i)} <span style="font-size:8pt; font-weight:900;">${(i.pType || '').toUpperCase()}</span> ${getColorBadgeSVG(i.color)}</div></div><div style="display:grid; grid-template-columns:36mm 1fr; gap:2mm; border:1.5px solid #000; padding:1.5px; background:#fafafa; -webkit-print-color-adjust:exact;"><div style="text-align:center; border-right:1px solid #000;"><div style="font-size:5.5pt; font-weight:900;">KASA ÖLÇÜSÜ</div><div style="font-size:12pt; font-weight:900;">${i.en} × ${i.boy}</div></div><div style="display:grid; grid-template-columns:repeat(4, 1fr); text-align:center;"><div><span style="font-size:5.5pt; font-weight:bold;">TAÇ</span><b style="font-size:9.5pt; font-weight:900; display:block;">${i.tac}</b></div><div><span style="font-size:5.5pt; font-weight:bold;">DİKME</span><b style="font-size:9.5pt; font-weight:900; display:block;">${i.dikme}</b></div><div><span style="font-size:5.5pt; font-weight:bold;">KANAT</span><b style="font-size:9.5pt; font-weight:900; display:block;">${i.kanat}</b></div><div><span style="font-size:5.5pt; font-weight:bold;">TÜL</span><b style="font-size:9.5pt; font-weight:900; display:block;">${i.tul}</b></div></div></div><div style="display:flex; justify-content:space-between; min-height:15px; margin:1px 0;"><div>${getSpecialMeshBadge(i.tulType) || `<span style="font-size:7pt; font-weight:bold;">İP: <b>{i.ip}</b></span>}</div><div style="font-size:7pt; font-weight:bold;">${i.note ? '[' + escapeHTML(i.note) + ']' : ''}</div></div><div style="text-align:center; display:flex; flex-direction:column; align-items:center;">${generateCode128SVG(bVal, 28)}<div style="font-family:monospace; font-size:6.5pt; font-weight:bold;">*${bVal}*</div></div></div>;
}
});
document.getElementById('printContainerZebra').innerHTML = html; window.print();
}
function printCartOrderZebraDirectById(id) { const o = (appSettings.cart || []).find(x => x.id === id); if (o) printZebraLabels(o); }
function printBulkZebra(orders) {
let mockOrder = { id: "TOPLU", customerName: "TOPLU YAZDIRMA", items: [] };
orders.forEach(o => toSafeArray(o.items).forEach(it => mockOrder.items.push({ ...it, note: ${o.customerName.substring(0,8)} - ${it.note || ''} })));
printZebraLabels(mockOrder);
}
function printCustomerStatementA4() {
const c = (appSettings.customers || []).find(x => x.id === activeCustomerStatementId); if (!c) return;
const { balance } = getCustomerLedgerTotals(c);
document.getElementById('printContainerZebra').innerHTML = ''; document.getElementById('printContainerA5Receipt').innerHTML = '';
document.getElementById('printContainerA4').innerHTML = <div class="a4-print-container" style="padding:10mm;"><div class="print-header" style="display:flex; justify-content:space-between; align-items:flex-end;"><div><div style="font-size:14pt; font-weight:900; color:#0f766e;">FIX HOUSE - CARİ EKSTRE</div><p style="font-size:8.5pt; margin:4px 0 0 0;">Cari Kod: <b>${c.code}</b></p></div><div style="text-align:right;"><h2 style="font-size:11pt; font-weight:bold; margin:0;">${escapeHTML(c.name)}</h2><p style="font-size:8pt; margin:0; font-weight:bold; color:#b91c1c;">Vade: ${c.dueDate || '-'}</p></div></div><table class="print-table" style="margin-top:15px;"><thead><tr><th>Tarih</th><th>İşlem Türü</th><th>Açıklama</th><th style="text-align:right;">Borç</th><th style="text-align:right;">Tahsilat</th></tr></thead><tbody>${toSafeArray(c.transactions).map(t => <tr><td>{t.date}</td><td style="font-weight:bold;">{escapeHTML(t.type)}</td><td style="text-align:left;">{escapeHTML(t.desc)}</td><td style="text-align:right; font-weight:bold;">{roundMoney(t.debit) > 0 ? roundMoney(t.debit).toFixed(2) + ' ₺' : '-'}</td><td style="text-align:right; font-weight:bold; color:#047857;">${roundMoney(t.credit) > 0 ? roundMoney(t.credit).toFixed(2) + ' ₺' : '-'}</td></tr>).join('')}</tbody></table><div style="display:flex; justify-content:flex-end; margin-top:15px;"><table style="width:260px; font-size:8.5pt; border-collapse:collapse; text-align:right;"><tr style="background:#f1f5f9;"><td style="padding:5px; border:1px solid #334155; font-weight:900;">Kalan Borç:</td><td style="padding:5px; border:1px solid #334155; font-weight:900; color:#b91c1c; font-size:10pt;">${balance.toFixed(2)} ₺</td></tr></table></div></div>;
window.print();
}
function printReceiptDirect(custId, amt, pType, desc) {
const c = (appSettings.customers || []).find(x => x.id === custId); if (!c) return;
document.getElementById('printContainerA4').innerHTML = ''; document.getElementById('printContainerZebra').innerHTML = '';
document.getElementById('printContainerA5Receipt').innerHTML = <div class="a5-receipt-container"><div style="border-bottom:2px solid #0f766e; padding-bottom:8mm; margin-bottom:12mm; display:flex; justify-content:space-between;"><div><div style="font-size:15pt; font-weight:900; color:#0f766e;">FİX HOUSE</div></div><div style="text-align:right;"><h2 style="font-size:13pt; font-weight:bold; margin:0; color:#0f766e;">TAHSİLAT MAKBUZU</h2></div></div><div style="display:flex; gap:12px; font-size:9pt;"><div style="width:60%; border:1px solid #cbd5e1; border-radius:6px; padding:10px; background:#f8fafc;"><div><b>Sayın:</b> ${escapeHTML(c.name)}</div><div style="margin-top:6px; font-size:8pt; color:#64748b;">Açıklama: ${escapeHTML(desc)}</div></div><div style="width:40%; border:1px solid #cbd5e1; border-radius:6px; padding:10px; background:#f0fdfa;"><div style="font-size:8pt; color:#0f766e; font-weight:bold;">${escapeHTML(pType)}</div><div style="font-size:16pt; font-weight:900; color:#047857;">${parseFloat(amt).toFixed(2)} ₺</div></div></div></div>;
window.print();
}
​function exportLedgerExcel() {
const cL = toSafeArray(appSettings.customers); if (!cL.length || !window.XLSX) return showToast("Dışa aktarılacak cari kayıt bulunamadı.", "info");
const rows = cL.map(c => { const { debit, credit, balance } = getCustomerLedgerTotals(c); return { "Kod": c.code, "Müşteri": c.name, "Telefon": c.phone, "Borç": debit, "Tahsilat": credit, "Bakiye": balance }; });
const ws = XLSX.utils.json_to_sheet(rows), wb = XLSX.utils.book_new(); XLSX.utils.book_append_sheet(wb, ws, "Cari"); XLSX.writeFile(wb, FixHouse_Cari_${new Date().toISOString().slice(0, 10)}.xlsx);
showToast('Cari listesi Excel olarak indirildi.', 'success');
}
function exportCustomerStatementExcel() {
if (!activeCustomerStatementId) return;
const c = (appSettings.customers || []).find(x => x.id === activeCustomerStatementId); if (!c || !toSafeArray(c.transactions).length) return showToast("Hareket bulunmuyor.", "info");
const rows = toSafeArray(c.transactions).map(t => ({ "Tarih": t.date, "İşlem Türü": t.type, "Açıklama": t.desc, "Borç (TL)": t.debit || 0, "Tahsilat (TL)": t.credit || 0 }));
const { debit, credit, balance } = getCustomerLedgerTotals(c);
rows.push({ "Tarih": "GENEL TOPLAM", "İşlem Türü": "-", "Açıklama": "-", "Borç (TL)": debit, "Tahsilat (TL)": credit }, { "Tarih": "KALAN BAKİYE", "İşlem Türü": "-", "Açıklama": "-", "Borç (TL)": balance, "Tahsilat (TL)": "" });
if (window.XLSX) { const ws = XLSX.utils.json_to_sheet(rows), wb = XLSX.utils.book_new(); XLSX.utils.book_append_sheet(wb, ws, "Müşteri Ekstresi"); XLSX.writeFile(wb, FixHouse_Ekstre_${c.name.replace(/\s+/g, '_')}_${new Date().toISOString().slice(0, 10)}.xlsx); showToast('Ekstre Excel olarak indirildi.', 'success'); }
}
​// ================= SESLİ ÖLÇÜ GİRİŞİ (WEB SPEECH API) =================
let activeSpeechRec = null;
function startVoiceMeasurement() {
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
if (!SpeechRecognition) {
return showToast('Tarayıcınız sesli ölçü girişini desteklemiyor (Chrome/Edge kullanabilirsiniz).', 'warning');
}
if (activeSpeechRec) {
try { activeSpeechRec.stop(); } catch (e) {}
return;
}
const btn = document.getElementById('btnVoiceMeasure');
const lbl = document.getElementById('voiceMeasureLabel');
const rec = new SpeechRecognition();
rec.lang = 'tr-TR';
rec.interimResults = false;
rec.maxAlternatives = 1;
activeSpeechRec = rec;
​if (btn) btn.classList.add('animate-pulse', 'bg-rose-100', 'text-rose-700', 'border-rose-300');
if (lbl) lbl.textContent = 'Dinleniyor...';
​rec.onresult = (event) => {
const transcript = (event.results[0]?.[0]?.transcript || '').toLowerCase();
if (!transcript) return;
applyVoiceTranscriptToMeasureRow(transcript);
};
rec.onerror = (err) => {
showToast('Ses algılanamadı: ' + (err.error || 'tekrar deneyin'), 'warning');
};
rec.onend = () => {
activeSpeechRec = null;
if (btn) btn.classList.remove('animate-pulse', 'bg-rose-100', 'text-rose-700', 'border-rose-300');
if (lbl) lbl.textContent = 'Sesli Ölçü';
};
rec.start();
}
​function applyVoiceTranscriptToMeasureRow(text) {
const pType = text.includes('menteşe') ? 'menteseli' : 'plise';
const mType = text.includes('iç') ? 'ic' : 'dis';
let color = 'Beyaz';
if (text.includes('antrasit') || text.includes('gri') || text.includes('siyah')) color = 'Antrasit';
else if (text.includes('kahve')) color = 'Kahverengi';
​let en = '', boy = '';
const enMatch = text.match(/en[i]?\s*(\d+(?:[.,]\d+)?)/);
const boyMatch = text.match(/boy[u]?\s*(\d+(?:[.,]\d+)?)/);
if (enMatch) en = enMatch[1].replace(',', '.');
if (boyMatch) boy = boyMatch[1].replace(',', '.');
if (!en || !boy) {
const nums = text.match(/\d+(?:[.,]\d+)?/g) || [];
if (!en && nums[0]) en = nums[0].replace(',', '.');
if (!boy && nums[1]) boy = nums[1].replace(',', '.');
}
​const rows = document.querySelectorAll('#measureRowsContainer > div');
let targetCard = rows[rows.length - 1];
if (!targetCard || (targetCard.querySelector('.inp-en')?.value && targetCard.querySelector('.inp-boy')?.value)) {
addMeasureRow();
const updatedRows = document.querySelectorAll('#measureRowsContainer > div');
targetCard = updatedRows[updatedRows.length - 1];
}
const rowId = targetCard.id.split('-')[1];
targetCard.querySelector('.product-type').value = pType; stepSelect(rowId, 1);
targetCard.querySelector('.measure-type').value = mType; stepSelect(rowId, 2);
targetCard.querySelector('.color-type').value = color; stepSelect(rowId, 3);
if (en) targetCard.querySelector('.inp-en').value = en;
if (boy) targetCard.querySelector('.inp-boy').value = boy;
calculateRow(rowId);
saveFormDraft();
showToast(Sesli algılandı: "${text}", 'success');
}
​// ================= KAMERA İLE BARKOD TARAMA =================
let scannerStream = null;
let scannerAnimId = null;
​function openBarcodeScannerModal() {
const modal = document.getElementById('barcodeScannerModal');
const statusEl = document.getElementById('barcodeScannerStatus');
const video = document.getElementById('barcodeVideoPreview');
document.getElementById('manualBarcodeInput').value = '';
modal.classList.remove('hidden');
​if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
statusEl.textContent = 'Kamera erişimi bu tarayıcıda desteklenmiyor. Kodu aşağıya elle girebilirsiniz.';
return;
}
statusEl.textContent = 'Kamera başlatılıyor...';
navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } }).then(stream => {
scannerStream = stream;
video.srcObject = stream;
if (!('BarcodeDetector' in window)) {
statusEl.textContent = 'Canlı barkod algılama bu tarayıcıda desteklenmiyor. Kodu elle girebilirsiniz.';
return;
}
statusEl.textContent = 'Zebra etiket barkodunu kameraya tutun...';
const detector = new BarcodeDetector({ formats: ['code_128', 'ean_13', 'qr_code'] });
const scanFrame = () => {
if (!scannerStream) return;
if (video.readyState === video.HAVE_ENOUGH_DATA) {
detector.detect(video).then(codes => {
if (codes && codes.length > 0 && codes[0].rawValue) {
applyScannedBarcode(codes[0].rawValue);
return;
}
scannerAnimId = requestAnimationFrame(scanFrame);
}).catch(() => {
scannerAnimId = requestAnimationFrame(scanFrame);
});
} else {
scannerAnimId = requestAnimationFrame(scanFrame);
}
};
scannerAnimId = requestAnimationFrame(scanFrame);
}).catch(() => {
statusEl.textContent = 'Kamera izni alınamadı. Barkod numarasını aşağıya elle yazabilirsiniz.';
});
}
​function closeBarcodeScannerModal() {
if (scannerAnimId) { cancelAnimationFrame(scannerAnimId); scannerAnimId = null; }
if (scannerStream) { scannerStream.getTracks().forEach(t => t.stop()); scannerStream = null; }
const video = document.getElementById('barcodeVideoPreview');
if (video) video.srcObject = null;
document.getElementById('barcodeScannerModal').classList.add('hidden');
}
​function applyScannedBarcode(rawVal) {
const clean = sanitizeText(rawVal).replace(/*/g, '');
if (!clean) return showToast('Geçerli bir barkod kodu giriniz.', 'warning');
const ordMatch = clean.match(/ORD-\d+/i);
const searchVal = ordMatch ? ordMatch[0] : clean;
closeBarcodeScannerModal();
const inp = document.getElementById('archiveSearchInput');
if (inp) { inp.value = searchVal; renderArchiveUI(); }
showToast(Barkod okundu: ${searchVal}, 'success');
}
​// ================= MÜŞTERİYE ÖZEL SADE TEKLİF ÖZETİ PAYLAŞIMI =================
async function copyCurrentQuoteSummary() {
const ord = getOrderData();
if (!ord.items.length) return showToast('Paylaşılacak en az 1 ölçü satırı giriniz.', 'warning');
const fin = computeOrderFinancials(ord);
const lines = ord.items.map(i => • ${i.seq}) ${(i.pType || '').toUpperCase()} (${i.color}) — ${i.en}×${i.boy} cm [${i.qty} Adet] : ${i.price}).join('\n');
const text = FİX HOUSE SİNEKLİK TEKLİFİ\nSayın ${ord.customerName},\nTarih: ${ord.date}\n\n${lines}\n------------------------------\nGenel Toplam: ${fin.listPrice.toFixed(2)} TL\nİletişim: 0533 443 32 23;
​if (navigator.share) {
try {
await navigator.share({ title: 'Fix House Teklif Özeti', text });
return;
} catch (e) {}
}
try {
if (navigator.clipboard && navigator.clipboard.writeText) {
await navigator.clipboard.writeText(text);
} else {
const ta = document.createElement('textarea');
ta.value = text;
document.body.appendChild(ta);
ta.select();
document.execCommand('copy');
ta.remove();
}
showToast('Müşteri teklif özeti panoya kopyalandı!', 'success');
} catch (e) {
showToast('Kopyalama başarısız oldu.', 'error');
}
}
​// ================= PLİSE PERDE MODÜLÜ & AYARLARI =================
let currentCurtainRowId = 0;
​function getCurtainCfg() {
return appSettings.curtainConfig || DEFAULT_SETTINGS.curtainConfig;
}
​function renderCurtainSettingsUI() {
const cfg = getCurtainCfg();
const fEl = document.getElementById('settingCurtainFixedM2');
const mEl = document.getElementById('settingCurtainRetailMult');
const pEl = document.getElementById('settingCurtainPleatMm');
const eEl = document.getElementById('settingCurtainEdgeMargin');
const sEl = document.getElementById('settingCurtainMaxHoleSpace');
if (fEl) fEl.value = safeNumber(cfg.fixedM2Cost, 120);
if (mEl) mEl.value = safeNumber(cfg.retailMultiplier, 3);
if (pEl) pEl.value = safeNumber(cfg.pleatWidthMm, 20);
if (eEl) eEl.value = safeNumber(cfg.edgeHoleMarginCm, 3.5);
if (sEl) sEl.value = safeNumber(cfg.maxHoleSpacingCm, 35);
​const fabCont = document.getElementById('curtainFabricsSettingsList');
if (fabCont) {
fabCont.innerHTML = toSafeArray(cfg.fabrics).map((f, idx) => <div class="bg-white p-3 rounded-xl border border-slate-200 space-y-2.5 shadow-xs"> <div class="flex items-center gap-2 border-b border-slate-100 pb-2"> <span class="font-black text-petrol-950 flex-1 truncate">${escapeHTML(f.name)}</span> <input type="number" step="1" min="0" value="${safeNumber(f.m2Cost, 0)}" onchange="updateCurtainFabricCost(${idx}, this.value)" class="w-20 border border-slate-200 rounded-lg px-2 py-1 text-right font-bold tabular-nums"> <span class="text-[10px] text-slate-400">₺/m²</span> <button onclick="deleteCurtainFabric(${idx})" class="text-rose-500 hover:bg-rose-50 p-1 rounded"><i class="fa-solid fa-xmark"></i></button> </div> <div class="flex flex-wrap items-center gap-1.5"> ${toSafeArray(f.colors).map((fc, cIdx) => { const cImg = (f.colorImages && f.colorImages[fc]) ? f.colorImages[fc] : ''; return<span class="inline-flex items-center gap-1.5 bg-violet-50 border border-violet-200 text-violet-900 px-2 py-1 rounded-full text-[11px] font-bold">
{cImg ? `<img src="${cImg}" alt="${escapeHTML(fc)}" class="w-4 h-4 rounded-full object-cover border border-violet-300">` : ''}
<span>{escapeHTML(fc)}</span>
<label title="${escapeHTML(fc)} rengine görsel ekle" class="cursor-pointer text-violet-600 hover:text-violet-900"><i class="fa-solid fa-camera text-[10px]"></i><input type="file" accept="image/*" class="hidden" onchange="uploadCurtainFabricColorImage(${idx}, ${cIdx}, this)"></label>
${cImg ? <button type="button" onclick="removeCurtainFabricColorImage(${idx}, ${cIdx})" title="Görseli Kaldır" class="text-amber-600 hover:text-rose-600"><i class="fa-solid fa-eye-slash text-[9px]"></i></button> : ''}
<button type="button" onclick="deleteFabricColor(${idx}, ${cIdx})" class="text-violet-400 hover:text-rose-600"><i class="fa-solid fa-xmark text-[10px]"></i></button>
</span>; }).join('')} <button onclick="addFabricColorPrompt(${idx})" class="text-[10px] bg-slate-100 hover:bg-violet-100 text-slate-700 hover:text-violet-800 border border-slate-200 px-2 py-0.5 rounded-full font-bold">+ Renk</button> </div> <div class="flex items-center justify-between gap-2 pt-2 border-t border-slate-100"> <div class="flex items-center gap-2"> ${f.imageData ? <img src="${f.imageData}" alt="${escapeHTML(f.name)}" class="w-9 h-9 rounded-lg object-cover border border-slate-200">:<span class="w-9 h-9 rounded-lg bg-slate-100 border border-slate-200 flex items-center justify-center text-[10px] text-slate-400"><i class="fa-regular fa-image"></i></span>} <span class="text-[10px] font-bold text-slate-500">${f.imageData ? 'Müşteri Görseli Aktif' : 'Görsel Yok'}</span> </div> <div class="flex items-center gap-1"> <label class="bg-violet-50 hover:bg-violet-100 text-violet-800 border border-violet-200 text-[10px] px-2.5 py-1 rounded-lg font-bold cursor-pointer"><i class="fa-solid fa-image mr-1"></i>Görsel Ekle<input type="file" accept="image/*" class="hidden" onchange="uploadCurtainFabricImage(${idx}, this)"></label> ${f.imageData ? <button type="button" onclick="removeCurtainFabricImage(${idx})" class="text-rose-500 hover:bg-rose-50 p-1 rounded-lg text-xs"><i class="fa-solid fa-trash"></i></button> : ''} </div> </div> </div>).join('');
}
​const colCont = document.getElementById('curtainColorsSettingsList');
if (colCont) {
const cImgs = cfg.colorImages || {};
colCont.innerHTML = toSafeArray(cfg.colors).map((col, idx) => {
const pImg = cImgs[col] || '';
return <span class="inline-flex items-center gap-1.5 bg-white border border-slate-200 px-2.5 py-1 rounded-full font-bold text-slate-700"> ${pImg ? <img src="${pImg}" alt="${escapeHTML(col)}" class="w-4 h-4 rounded-full object-cover border border-slate-300">: ''} <span>${escapeHTML(col)}</span> <label title="${escapeHTML(col)} profili için görsel ekle" class="cursor-pointer text-violet-600 hover:text-violet-900"><i class="fa-solid fa-camera text-[10px]"></i><input type="file" accept="image/*" class="hidden" onchange="uploadCurtainProfileImage(${idx}, this)"></label> ${pImg ?<button type="button" onclick="removeCurtainProfileImage(${idx})" title="Görseli Kaldır" class="text-amber-600 hover:text-rose-600"><i class="fa-solid fa-eye-slash text-[9px]"></i></button> : ''} <button type="button" onclick="deleteCurtainColor(${idx})" class="text-rose-400 hover:text-rose-600"><i class="fa-solid fa-xmark"></i></button> </span>;
}).join('');
}
​const mountCont = document.getElementById('curtainMountsSettingsList');
if (mountCont) {
mountCont.innerHTML = toSafeArray(cfg.mountTypes).map((mt, idx) =>  <div class="flex items-center gap-2 bg-white p-2 rounded-lg border border-slate-200"> <span class="font-bold text-slate-800 flex-1 truncate">${escapeHTML(mt.name)}</span> <input type="number" step="1" min="0" value="${safeNumber(mt.fee, 100)}" onchange="updateCurtainMountFee(${idx}, this.value)" class="w-20 border border-slate-200 rounded px-2 py-1 text-right font-bold tabular-nums"> <span class="text-[10px] text-slate-400">₺</span> <button onclick="deleteCurtainMount(${idx})" class="text-rose-500 hover:bg-rose-50 p-1 rounded"><i class="fa-solid fa-xmark"></i></button> </div>).join('');
}
​const mechCont = document.getElementById('curtainMechsSettingsList');
if (mechCont) {
mechCont.innerHTML = toSafeArray(cfg.mechanisms).map((m, idx) =>  <div class="flex items-center gap-2 bg-white p-2 rounded-lg border border-slate-200"> <span class="font-bold text-slate-800 flex-1 truncate">${escapeHTML(m.name)}</span> <input type="number" step="1" min="0" value="${safeNumber(m.extraCost, 0)}" onchange="updateCurtainMechCost(${idx}, this.value)" class="w-20 border border-slate-200 rounded px-2 py-1 text-right font-bold tabular-nums"> <span class="text-[10px] text-slate-400">₺</span> <button onclick="deleteCurtainMech(${idx})" class="text-rose-500 hover:bg-rose-50 p-1 rounded"><i class="fa-solid fa-xmark"></i></button> </div>).join('');
}
}
​function updateCurtainFabricCost(idx, val) {
const cfg = getCurtainCfg();
if (cfg.fabrics[idx]) cfg.fabrics[idx].m2Cost = roundMoney(val);
}
function addFabricColorPrompt(fabIdx) {
const cfg = getCurtainCfg();
const fab = cfg.fabrics[fabIdx]; if (!fab) return;
openPromptDialog({
title: ${fab.name} — Renk Ekle,
message: ${fab.name} kumaşı için yeni renk adını giriniz:,
placeholder: 'Örn: Antrasit, Krem, Vizon',
onConfirm: (col) => {
if (!col || !col.trim()) return;
if (!Array.isArray(fab.colors)) fab.colors = [];
if (!fab.colors.includes(col.trim())) fab.colors.push(col.trim());
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
showToast(${fab.name} için "${col.trim()}" rengi eklendi., 'success');
}
});
}
function deleteFabricColor(fabIdx, colIdx) {
const cfg = getCurtainCfg();
const fab = cfg.fabrics[fabIdx]; if (!fab || !Array.isArray(fab.colors)) return;
if (fab.colors.length <= 1) return showToast('Her kumaşta en az 1 renk kalmalıdır.', 'warning');
fab.colors.splice(colIdx, 1);
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
}
​function deleteCurtainFabric(idx) {
const cfg = getCurtainCfg();
if (cfg.fabrics.length <= 1) return showToast('En az 1 kumaş çeşidi kalmalıdır.', 'warning');
cfg.fabrics.splice(idx, 1);
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
}
function addCurtainFabricPrompt() {
openPromptDialog({
title: 'Yeni Kumaş Çeşidi',
message: 'Kumaş adını giriniz (Örn: Termal Plise):',
onConfirm: (name) => {
if (!name || !name.trim()) return;
openPromptDialog({
title: 'Kumaş m² Maliyeti',
message: ${name.trim()} için m² maliyetini (₺) giriniz:,
defaultValue: '220',
onConfirm: (costStr) => {
const cfg = getCurtainCfg();
cfg.fabrics.push({ id: 'cf-' + Date.now(), name: name.trim().toUpperCase(), m2Cost: roundMoney(costStr), colors: ['Beyaz', 'Krem', 'Antrasit'] });
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
showToast('Kumaş çeşidi eklendi.', 'success');
}
});
}
});
}
​function addCurtainColorPrompt() {
openPromptDialog({
title: 'Yeni Renk Ekle',
message: 'Profil / Kumaş rengi adını giriniz (Örn: Füme):',
onConfirm: (col) => {
if (!col || !col.trim()) return;
const cfg = getCurtainCfg();
if (!cfg.colors.includes(col.trim())) cfg.colors.push(col.trim());
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
showToast('Renk eklendi.', 'success');
}
});
}
function deleteCurtainColor(idx) {
const cfg = getCurtainCfg();
if (cfg.colors.length <= 1) return showToast('En az 1 renk kalmalıdır.', 'warning');
cfg.colors.splice(idx, 1);
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
}
​function updateCurtainMountFee(idx, val) {
const cfg = getCurtainCfg();
if (cfg.mountTypes && cfg.mountTypes[idx]) {
cfg.mountTypes[idx].fee = roundMoney(val);
StorageManager.save(appSettings);
refreshCurtainRowDropdowns();
}
}
function deleteCurtainMount(idx) {
const cfg = getCurtainCfg();
if (!cfg.mountTypes || cfg.mountTypes.length <= 1) return showToast('En az 1 montaj türü kalmalıdır.', 'warning');
cfg.mountTypes.splice(idx, 1);
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
}
function addCurtainMountPrompt() {
openPromptDialog({
title: 'Yeni Montaj Türü',
message: 'Montaj türü adını giriniz:',
placeholder: 'Örn: Kancalı',
onConfirm: (name) => {
if (!name || !name.trim()) return;
openPromptDialog({
title: 'Montaj Ücreti',
message: ${name.trim()} için adet başı montaj ücretini (₺) giriniz:,
defaultValue: '100',
onConfirm: (feeStr) => {
const cfg = getCurtainCfg();
if (!Array.isArray(cfg.mountTypes)) cfg.mountTypes = [];
cfg.mountTypes.push({ id: 'mt-' + Date.now(), name: name.trim(), fee: roundMoney(feeStr) });
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
showToast('Montaj türü eklendi.', 'success');
}
});
}
});
}
​function updateCurtainMechCost(idx, val) {
const cfg = getCurtainCfg();
if (cfg.mechanisms[idx]) cfg.mechanisms[idx].extraCost = roundMoney(val);
}
function deleteCurtainMech(idx) {
const cfg = getCurtainCfg();
if (cfg.mechanisms.length <= 1) return showToast('En az 1 mekanizma kalmalıdır.', 'warning');
cfg.mechanisms.splice(idx, 1);
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
}
function addCurtainMechPrompt() {
openPromptDialog({
title: 'Yeni Mekanizma',
message: 'Mekanizma adını giriniz (Örn: Motorlu):',
onConfirm: (name) => {
if (!name || !name.trim()) return;
openPromptDialog({
title: 'Ekstra Maliyet',
message: ${name.trim()} için adet başı ek maliyeti (₺) giriniz:,
defaultValue: '0',
onConfirm: (costStr) => {
const cfg = getCurtainCfg();
cfg.mechanisms.push({ id: 'cm-' + Date.now(), name: name.trim(), extraCost: roundMoney(costStr) });
StorageManager.save(appSettings); renderCurtainSettingsUI(); refreshCurtainRowDropdowns();
showToast('Mekanizma eklendi.', 'success');
}
});
}
});
}
​function saveCurtainSettings(silent = false) {
const cfg = getCurtainCfg();
cfg.fixedM2Cost = roundMoney(document.getElementById('settingCurtainFixedM2')?.value);
cfg.retailMultiplier = Math.max(1, safeNumber(document.getElementById('settingCurtainRetailMult')?.value, 3));
cfg.pleatWidthMm = Math.max(10, safeNumber(document.getElementById('settingCurtainPleatMm')?.value, 20));
cfg.edgeHoleMarginCm = Math.max(1, safeNumber(document.getElementById('settingCurtainEdgeMargin')?.value, 3.5));
cfg.maxHoleSpacingCm = Math.max(15, safeNumber(document.getElementById('settingCurtainMaxHoleSpace')?.value, 35));
appSettings.curtainConfig = cfg;
StorageManager.save(appSettings);
refreshCurtainRowDropdowns();
calculateAllCurtainRows();
if (!silent) showToast('Plise Perde ayarları kaydedildi!', 'success');
}
​function buildCurtainSelectOptions(selectedFabricName = null) {
const cfg = getCurtainCfg();
const fabrics = toSafeArray(cfg.fabrics);
const fabOpts = fabrics.map(f => <option value="${escapeHTML(f.name)}" data-cost="${safeNumber(f.m2Cost, 0)}">${escapeHTML(f.name)}</option>).join('');
const mechOpts = toSafeArray(cfg.mechanisms).map(m => <option value="${escapeHTML(m.name)}" data-extra="${safeNumber(m.extraCost, 0)}">${escapeHTML(m.name)}</option>).join('');
const mountOpts = toSafeArray(cfg.mountTypes).map(mt => <option value="${escapeHTML(mt.name)}" data-fee="${safeNumber(mt.fee, 100)}">${escapeHTML(mt.name)}</option>).join('');
const profColOpts = toSafeArray(cfg.colors).map(c => <option value="${escapeHTML(c)}">${escapeHTML(c)}</option>).join('');
​const activeFab = fabrics.find(f => f.name === selectedFabricName) || fabrics[0];
const fabColors = activeFab && toSafeArray(activeFab.colors).length ? toSafeArray(activeFab.colors) : ['Standart'];
const fabColOpts = fabColors.map(fc => <option value="${escapeHTML(fc)}">${escapeHTML(fc)}</option>).join('');
return { fabOpts, mechOpts, mountOpts, profColOpts, fabColOpts };
}
​function onCurtainFabricChange(rid) {
const c = document.getElementById(curt-row-${rid});
if (!c) return;
const fSel = c.querySelector('.curt-fabric');
const fcSel = c.querySelector('.curt-fab-color');
if (fSel && fcSel) {
const { fabColOpts } = buildCurtainSelectOptions(fSel.value);
const prev = fcSel.value;
fcSel.innerHTML = fabColOpts;
if (prev && Array.from(fcSel.options).some(o => o.value === prev)) fcSel.value = prev;
}
calculateCurtainRow(rid);
}
​function refreshCurtainRowDropdowns() {
document.querySelectorAll('#curtainRowsContainer > div').forEach(c => {
const fSel = c.querySelector('.curt-fabric');
const mSel = c.querySelector('.curt-mech');
const mtSel = c.querySelector('.curt-mount');
const cSel = c.querySelector('.curt-color');
const fcSel = c.querySelector('.curt-fab-color');
const prevFab = fSel?.value;
const { fabOpts, mechOpts, mountOpts, profColOpts } = buildCurtainSelectOptions(prevFab);
if (fSel) { fSel.innerHTML = fabOpts; if (prevFab && Array.from(fSel.options).some(o => o.value === prevFab)) fSel.value = prevFab; }
if (mSel) { const prev = mSel.value; mSel.innerHTML = mechOpts; if (prev) mSel.value = prev; }
if (mtSel) { const prev = mtSel.value; mtSel.innerHTML = mountOpts; if (prev && Array.from(mtSel.options).some(o => o.value === prev)) mtSel.value = prev; }
if (cSel) { const prev = cSel.value; cSel.innerHTML = profColOpts; if (prev) cSel.value = prev; }
if (fcSel && fSel) {
const prevFc = fcSel.value;
const { fabColOpts } = buildCurtainSelectOptions(fSel.value);
fcSel.innerHTML = fabColOpts;
if (prevFc && Array.from(fcSel.options).some(o => o.value === prevFc)) fcSel.value = prevFc;
}
});
calculateAllCurtainRows();
}
​function addCurtainRow() {
currentCurtainRowId++;
const rid = currentCurtainRowId;
const { fabOpts, mechOpts, mountOpts, profColOpts, fabColOpts } = buildCurtainSelectOptions();
const div = document.createElement('div');
div.id = curt-row-${rid};
div.className = "bg-slate-50/70 border border-slate-200 rounded-2xl p-3.5 md:p-5 relative transition-all hover:border-violet-300";
div.innerHTML =  <div class="flex justify-between items-center border-b border-slate-200/80 pb-3 mb-3.5"> <span class="font-extrabold text-xs md:text-sm text-petrol-950 flex items-center gap-2"> <span class="w-6 h-6 rounded-lg bg-violet-700 text-white text-[11px] font-black flex items-center justify-center curt-seq tabular-nums">1</span> Plise Perde Satırı </span> <button type="button" onclick="removeCurtainRow(${rid})" class="text-rose-600 hover:bg-rose-50 bg-white border border-slate-200 px-2.5 py-1.5 rounded-lg text-[11px] font-bold transition flex items-center gap-1.5"><i class="fa-solid fa-trash"></i> Sil</button> </div> <div class="grid grid-cols-2 md:grid-cols-6 gap-2.5 mb-3 text-sm"> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Adet</label> <input type="number" min="1" value="1" oninput="calculateCurtainRow(${rid})" class="curt-qty w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-black text-center text-petrol-800 outline-none tabular-nums"> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Kumaş Çeşidi</label> <select onchange="onCurtainFabricChange(${rid})" class="curt-fabric w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold outline-none">${fabOpts}</select> </div> <div> <label class="block font-bold text-violet-700 mb-1 text-[10px] uppercase tracking-wider">Kumaş Rengi</label> <select onchange="calculateCurtainRow(${rid})" class="curt-fab-color w-full border border-violet-200 bg-white rounded-xl px-2.5 py-2 font-bold outline-none">${fabColOpts}</select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Mekanizma</label> <select onchange="calculateCurtainRow(${rid})" class="curt-mech w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold outline-none">${mechOpts}</select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Kasa Rengi</label> <select onchange="calculateCurtainRow(${rid})" class="curt-color w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold outline-none">${profColOpts}</select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Montaj</label> <select onchange="calculateCurtainRow(${rid})" class="curt-mount w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold outline-none">${mountOpts}</select> </div> </div> <div class="grid grid-cols-2 md:grid-cols-3 gap-3 items-end"> <div> <label class="block font-bold text-petrol-700 mb-1 text-[10px] uppercase tracking-wider">EN (cm)</label> <input type="number" step="0.1" placeholder="0.0" oninput="calculateCurtainRow(${rid})" class="curt-en w-full border border-petrol-300 bg-white rounded-xl px-3 py-2 font-black text-center text-base outline-none tabular-nums"> </div> <div> <label class="block font-bold text-petrol-700 mb-1 text-[10px] uppercase tracking-wider">BOY (cm)</label> <input type="number" step="0.1" placeholder="0.0" oninput="calculateCurtainRow(${rid})" class="curt-boy w-full border border-petrol-300 bg-white rounded-xl px-3 py-2 font-black text-center text-base outline-none tabular-nums"> </div> <div class="col-span-2 md:col-span-1"> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase tracking-wider">Özel Not</label> <input type="text" placeholder="Örn: Cam Balkon Sol Kanat" class="curt-note w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-medium outline-none"> </div> </div> <div class="bg-white p-3 rounded-xl border border-slate-200 text-[11px] grid grid-cols-2 md:grid-cols-7 gap-2 text-center mt-3.5 shadow-xs tabular-nums"> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">PROFİL KESİM</span><b class="curt-out-prof text-slate-800">-</b></div> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">KUMAŞ KESİM</span><b class="curt-out-fab text-slate-800">-</b></div> <div class="bg-slate-50 p-2 rounded-lg"><span class="block text-slate-400 font-bold text-[9px] uppercase mb-0.5">KUMAŞ KAT</span><b class="curt-out-pleats text-slate-800">-</b></div> <div class="bg-sky-50 p-2 rounded-lg border border-sky-100"><span class="block text-sky-700 font-bold text-[9px] uppercase mb-0.5">DELİK YERLERİ (CM)</span><b class="curt-out-holes text-sky-900 text-[10px]">-</b></div> <div class="bg-violet-50 p-2 rounded-lg border border-violet-100"><span class="block text-violet-600 font-bold text-[9px] uppercase mb-0.5">ALAN (M²)</span><b class="curt-out-m2 text-violet-900 font-black">0.00</b></div> <div class="bg-rose-50 p-2 rounded-lg border border-rose-100"><span class="block text-rose-600 font-bold text-[9px] uppercase mb-0.5">MALİYET</span><b class="curt-out-cost text-rose-700 font-black">0.00 ₺</b></div> <div class="bg-emerald-50 p-2 rounded-lg border border-emerald-200 col-span-2 md:col-span-1"><span class="block text-emerald-600 font-bold text-[9px] uppercase mb-0.5">PERAKENDE SATIŞ</span><b class="curt-out-price text-emerald-700 font-black text-sm">0.00 ₺</b></div> </div>;
document.getElementById('curtainRowsContainer').appendChild(div);
resequenceCurtainRows();
}
​function removeCurtainRow(rid) {
document.getElementById(curt-row-${rid})?.remove();
resequenceCurtainRows();
calculateCurtainGrandTotal();
}
​function resequenceCurtainRows() {
document.querySelectorAll('#curtainRowsContainer > div').forEach((c, i) => {
const sq = c.querySelector('.curt-seq');
if (sq) sq.innerText = i + 1;
});
}
​function computeCurtainTechnicalSpecs(en, boy) {
const cfg = getCurtainCfg();
const pleatMm = Math.max(10, safeNumber(cfg.pleatWidthMm, 20));
const edgeCm = Math.max(1, safeNumber(cfg.edgeHoleMarginCm, 3.5));
const maxSpaceCm = Math.max(15, safeNumber(cfg.maxHoleSpacingCm, 35));
​const profCut = Math.max(0, en - 0.4).toFixed(1);
const fabCutW = Math.max(0, en);
const fabCut = fabCutW.toFixed(1);
const pleatCount = Math.max(4, Math.ceil((boy * 10) / pleatMm) + 2);
​let holes = [];
if (fabCutW <= edgeCm * 2 + 2) {
holes = [roundMoney(fabCutW / 2)];
} else {
const innerSpan = fabCutW - (edgeCm * 2);
const intervals = Math.max(1, Math.ceil(innerSpan / maxSpaceCm));
const step = innerSpan / intervals;
for (let k = 0; k <= intervals; k++) {
holes.push((edgeCm + (k * step)).toFixed(1));
}
}
const cordCm = Math.round((holes.length * boy) + en + 40);
return {
profCut,
fabCut,
pleatCount,
holeCount: holes.length,
holesText: holes.join(' || '),
cordCm
};
}
​function calculateCurtainRow(rid) {
const c = document.getElementById(curt-row-${rid});
if (!c) return;
const qty = Math.max(1, parseInt(c.querySelector('.curt-qty').value) || 1);
const fSel = c.querySelector('.curt-fabric');
const mSel = c.querySelector('.curt-mech');
const en = parseFloat(c.querySelector('.curt-en').value) || 0;
const boy = parseFloat(c.querySelector('.curt-boy').value) || 0;
​if (en <= 0 || boy <= 0) {
c.querySelector('.curt-out-prof').innerText = '-';
c.querySelector('.curt-out-fab').innerText = '-';
c.querySelector('.curt-out-pleats').innerText = '-';
c.querySelector('.curt-out-holes').innerText = '-';
c.querySelector('.curt-out-m2').innerText = '0.00';
c.querySelector('.curt-out-cost').innerText = '0.00 ₺';
c.querySelector('.curt-out-price').innerText = '0.00 ₺';
calculateCurtainGrandTotal();
return;
}
​const cfg = getCurtainCfg();
const mtSel = c.querySelector('.curt-mount');
const fabM2Cost = safeNumber(fSel?.selectedOptions[0]?.getAttribute('data-cost'), 200);
const mechExtra = safeNumber(mSel?.selectedOptions[0]?.getAttribute('data-extra'), 0);
const mountFee = safeNumber(mtSel?.selectedOptions[0]?.getAttribute('data-fee'), 100);
const fixedM2Cost = safeNumber(cfg.fixedM2Cost, 120);
const retailMult = Math.max(1, safeNumber(cfg.retailMultiplier, 3));
​const specs = computeCurtainTechnicalSpecs(en, boy);
const minArea = safeNumber(appSettings.minM2, 1.0);
const unitM2 = Math.max((en * boy) / 10000, minArea);
const totalM2 = unitM2 * qty;
​const rowCost = roundMoney((totalM2 * (fabM2Cost + fixedM2Cost)) + (mechExtra * qty));
const rowRetail = roundMoney((rowCost * retailMult) + (mountFee * qty));
​c.querySelector('.curt-out-prof').innerText = ${specs.profCut} cm;
c.querySelector('.curt-out-fab').innerText = ${specs.fabCut} × ${boy.toFixed(1)};
c.querySelector('.curt-out-pleats').innerText = ${specs.pleatCount} Kat;
c.querySelector('.curt-out-holes').innerText = ${specs.holeCount}D: ${specs.holesText};
c.querySelector('.curt-out-m2').innerText = totalM2.toFixed(2);
c.querySelector('.curt-out-cost').innerText = ${rowCost.toFixed(2)} ₺;
c.querySelector('.curt-out-price').innerText = ${rowRetail.toFixed(2)} ₺;
calculateCurtainGrandTotal();
}
​function calculateAllCurtainRows() {
document.querySelectorAll('#curtainRowsContainer > div').forEach(c => calculateCurtainRow(c.id.replace('curt-row-', '')));
}
​let curtainManualTotalOverride = null;
​function openCurtainTotalOverride() {
const currentTxt = document.getElementById('curtainGrandTotalDisplay')?.innerText || '0';
const currentVal = safeNumber(currentTxt.replace(/[^\d,.-]/g, '').replace(',', '.'), 0);
openPromptDialog({
title: 'Plise Perde Toplam Tutarı Değiştir',
message: 'Pazarlık veya özel fiyat için geçerli olacak nihai toplam tutarı (₺) giriniz (Otomatik hesaba dönmek için boş bırakın):',
defaultValue: currentVal > 0 ? currentVal.toFixed(2) : '',
placeholder: 'Örn: 3200',
okText: 'Uygula',
onConfirm: (val) => {
const clean = sanitizeText(val);
if (!clean) {
curtainManualTotalOverride = null;
calculateCurtainGrandTotal();
showToast('Otomatik hesaplamaya dönüldü.', 'info');
return;
}
const num = roundMoney(clean.replace(',', '.'));
if (num < 0) return showToast('Geçerli bir tutar giriniz.', 'error');
curtainManualTotalOverride = num;
calculateCurtainGrandTotal();
showToast(Nihai tutar ${num.toFixed(2)} ₺ olarak güncellendi., 'success');
}
});
}
​function calculateCurtainGrandTotal() {
let totalCost = 0, totalRetail = 0;
document.querySelectorAll('#curtainRowsContainer > div').forEach(c => {
totalCost += roundMoney(c.querySelector('.curt-out-cost')?.innerText);
totalRetail += roundMoney(c.querySelector('.curt-out-price')?.innerText);
});
totalRetail += roundMoney(document.getElementById('curtExtraLabor')?.value);
if (document.getElementById('curtKdvStatus')?.value === 'dahil') {
totalRetail = roundMoney(totalRetail * (1 + (safeNumber(appSettings.kdvRate, 20) / 100)));
}
const finalRetail = curtainManualTotalOverride !== null ? curtainManualTotalOverride : totalRetail;
const costEl = document.getElementById('curtainTotalCostDisplay');
if (costEl) costEl.innerText = ${totalCost.toFixed(2)} ₺;
const el = document.getElementById('curtainGrandTotalDisplay');
if (el) el.innerText = ${finalRetail.toFixed(2)} ₺;
}
​let activeCurtainSpeechRec = null;
function startCurtainVoiceMeasurement() {
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
if (!SpeechRecognition) {
return showToast('Tarayıcınız sesli ölçü girişini desteklemiyor (Chrome/Edge kullanabilirsiniz).', 'warning');
}
if (activeCurtainSpeechRec) { try { activeCurtainSpeechRec.stop(); } catch (e) {} return; }
const btn = document.getElementById('btnCurtainVoiceMeasure');
const lbl = document.getElementById('curtainVoiceLabel');
const rec = new SpeechRecognition();
rec.lang = 'tr-TR'; rec.interimResults = false; rec.maxAlternatives = 1;
activeCurtainSpeechRec = rec;
​if (btn) btn.classList.add('animate-pulse', 'bg-rose-100', 'text-rose-700', 'border-rose-300');
if (lbl) lbl.textContent = 'Dinleniyor...';
​rec.onresult = (event) => {
const transcript = (event.results[0]?.[0]?.transcript || '').toLowerCase();
if (!transcript) return;
applyVoiceTranscriptToCurtainRow(transcript);
};
rec.onerror = (err) => showToast('Ses algılanamadı: ' + (err.error || 'tekrar deneyin'), 'warning');
rec.onend = () => {
activeCurtainSpeechRec = null;
if (btn) btn.classList.remove('animate-pulse', 'bg-rose-100', 'text-rose-700', 'border-rose-300');
if (lbl) lbl.textContent = 'Sesli Ölçü';
};
rec.start();
}
​function applyVoiceTranscriptToCurtainRow(text) {
const cfg = getCurtainCfg();
let en = '', boy = '';
const enMatch = text.match(/en[i]?\s*(\d+(?:[.,]\d+)?)/);
const boyMatch = text.match(/boy[u]?\s*(\d+(?:[.,]\d+)?)/);
if (enMatch) en = enMatch[1].replace(',', '.');
if (boyMatch) boy = boyMatch[1].replace(',', '.');
if (!en || !boy) {
const nums = text.match(/\d+(?:[.,]\d+)?/g) || [];
if (!en && nums[0]) en = nums[0].replace(',', '.');
if (!boy && nums[1]) boy = nums[1].replace(',', '.');
}
​const rows = document.querySelectorAll('#curtainRowsContainer > div');
let targetCard = rows[rows.length - 1];
if (!targetCard || (targetCard.querySelector('.curt-en')?.value && targetCard.querySelector('.curt-boy')?.value)) {
addCurtainRow();
const updatedRows = document.querySelectorAll('#curtainRowsContainer > div');
targetCard = updatedRows[updatedRows.length - 1];
}
const rid = targetCard.id.replace('curt-row-', '');
​const matchedFab = toSafeArray(cfg.fabrics).find(f => text.includes(f.name.toLowerCase().split(' ')[0]));
if (matchedFab && targetCard.querySelector('.curt-fabric')) {
targetCard.querySelector('.curt-fabric').value = matchedFab.name;
onCurtainFabricChange(rid);
}
const activeFabObj = toSafeArray(cfg.fabrics).find(f => f.name === targetCard.querySelector('.curt-fabric')?.value);
const matchedFabCol = activeFabObj && toSafeArray(activeFabObj.colors).find(fc => text.includes(fc.toLowerCase()));
if (matchedFabCol && targetCard.querySelector('.curt-fab-color')) targetCard.querySelector('.curt-fab-color').value = matchedFabCol;
​const matchedCol = toSafeArray(cfg.colors).find(c => text.includes(c.toLowerCase()));
if (matchedCol && targetCard.querySelector('.curt-color')) targetCard.querySelector('.curt-color').value = matchedCol;
​const matchedMech = toSafeArray(cfg.mechanisms).find(m => text.includes(m.name.toLowerCase().split(' ')[0]));
if (matchedMech && targetCard.querySelector('.curt-mech')) targetCard.querySelector('.curt-mech').value = matchedMech.name;
​if (en) targetCard.querySelector('.curt-en').value = en;
if (boy) targetCard.querySelector('.curt-boy').value = boy;
calculateCurtainRow(rid);
showToast(Plise Perde sesli algılandı: "${text}", 'success');
}
​function getCurtainOrderData() {
const items = [];
document.querySelectorAll('#curtainRowsContainer > div').forEach((c, i) => {
const en = safeNumber(c.querySelector('.curt-en').value, 0);
const boy = safeNumber(c.querySelector('.curt-boy').value, 0);
if (en > 0 && boy > 0) {
const fabric = c.querySelector('.curt-fabric').value;
const mech = c.querySelector('.curt-mech').value;
const code = sanitizeText(c.querySelector('.curt-fab-color')?.value || '');
const mountType = sanitizeText(c.querySelector('.curt-mount')?.value || 'VİDALI');
const note = sanitizeText(c.querySelector('.curt-note').value);
const specs = computeCurtainTechnicalSpecs(en, boy);
items.push({
seq: i + 1,
qty: Math.max(1, parseInt(c.querySelector('.curt-qty').value) || 1),
pType: 'plise-perde',
mType: 'ic',
color: sanitizeText(c.querySelector('.curt-color').value),
fabricName: fabric,
mechanismName: mech,
fabricCode: code,
mountType,
dir: ${fabric} / ${mech},
tulType: code ? ${fabric} (${code}) : fabric,
en,
boy,
note: [code ? Kumaş:${code} : '', note].filter(Boolean).join(' • '),
tac: specs.profCut,
dikme: boy.toFixed(1),
kanat: specs.profCut,
tul: ${specs.fabCut}×${boy.toFixed(1)},
pleatCount: specs.pleatCount,
holeCount: specs.holeCount,
holesText: specs.holesText,
cordCm: specs.cordCm,
ip: ${specs.cordCm} cm,
m2: c.querySelector('.curt-out-m2').innerText,
price: c.querySelector('.curt-out-price').innerText
});
}
});
const nowMs = Date.now();
return {
id: 'ORD-' + nowMs.toString().slice(-6),
createdAtMs: nowMs,
updatedAtMs: nowMs,
date: formatInputDateOrToday('curtCustomDate'),
targetCustomerId: selectedCurtainCustomerId || null,
customerName: sanitizeText(document.getElementById('curtCustName').value || 'İsimsiz Müşteri'),
customerPhone: sanitizePhone(document.getElementById('curtCustPhone').value || ''),
customerAddress: sanitizeText(document.getElementById('curtCustAddress').value || 'Elazığ Atölye Teslim'),
locationUrl: normalizeLocationUrl(document.getElementById('curtLocationUrl')?.value || ''),
tariff: 'plise-perde',
extraLabor: safeNumber(document.getElementById('curtExtraLabor').value, 0),
kdvStatus: sanitizeText(document.getElementById('curtKdvStatus').value),
totalAmount: safeNumber(document.getElementById('curtainGrandTotalDisplay').innerText.replace(/[^\d,.-]/g, '').replace(',', '.'), 0),
discountRate: 0,
deposit: 0,
items
};
}
​function addCurtainOrderToCart() {
const ord = getCurtainOrderData();
if (!ord.items.length) return showToast('En az 1 geçerli perde ölçüsü giriniz!', 'warning');
if (!ord.customerName || ord.customerName === 'İsimsiz Müşteri' || !ord.customerPhone) {
return showToast('Müşteri adı ve telefon numarası zorunludur.', 'warning');
}
if (!Array.isArray(appSettings.cart)) appSettings.cart = [];
appSettings.cart.unshift(ord);
StorageManager.save(appSettings);
renderCartUI();
showToast(Plise Perde siparişi #${ord.id} sepete eklendi!, 'success');
switchTab('cart');
}
​function printCurtainA4Direct() {
const ord = getCurtainOrderData();
if (!ord.items.length) return showToast('Yazdırmak için en az 1 perde ölçüsü giriniz.', 'warning');
printDirectA4(ord);
}
​async function copyCurtainQuoteSummary() {
const ord = getCurtainOrderData();
if (!ord.items.length) return showToast('Paylaşılacak en az 1 perde ölçüsü giriniz.', 'warning');
const fin = computeOrderFinancials(ord);
const lines = ord.items.map(i => • ${i.seq}) PLİSE PERDE (${i.dir}, ${i.color}) — ${i.en}×${i.boy} cm [${i.qty} Adet] : ${i.price}).join('\n');
const text = FİX HOUSE PLİSE PERDE TEKLİFİ\nSayın ${ord.customerName},\nTarih: ${ord.date}\n\n${lines}\n------------------------------\nGenel Toplam: ${fin.listPrice.toFixed(2)} TL\nİletişim: 0533 443 32 23;
if (navigator.share) {
try { await navigator.share({ title: 'Fix House Plise Perde Teklifi', text }); return; } catch (e) {}
}
try {
if (navigator.clipboard && navigator.clipboard.writeText) await navigator.clipboard.writeText(text);
else {
const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta); ta.select(); document.execCommand('copy'); ta.remove();
}
showToast('Plise perde teklif özeti panoya kopyalandı!', 'success');
} catch (e) {
showToast('Kopyalama başarısız oldu.', 'error');
}
}
​function resetCurtainForm() {
openConfirmDialog({
title: 'Perde Formunu Temizle',
message: 'Plise perde formundaki tüm satırlar temizlensin mi?',
okText: 'Temizle',
danger: true,
onConfirm: () => {
curtainManualTotalOverride = null;
document.getElementById('curtCustName').value = '';
document.getElementById('curtCustPhone').value = '';
document.getElementById('curtCustAddress').value = '';
document.getElementById('curtExtraLabor').value = '0';
document.getElementById('curtainRowsContainer').innerHTML = '';
currentCurtainRowId = 0;
addCurtainRow();
calculateCurtainGrandTotal();
showToast('Plise perde formu temizlendi.', 'info');
}
});
}
if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost')) {
window.addEventListener('load', () => {
navigator.serviceWorker.register('./service-worker.js').catch(() => {});
});
}
​// ==================== ALT BAYİ ŞİFRESİZ PORTAL ====================
let dealerSineklikSeq = 0;
let dealerCurtainSeq = 0;
let activeDealerTab = 'sineklik';
​function openDealerPortal(mode = 'sineklik', skipPin = false) {
if (skipPin) logAccessEvent('Alt Bayi Portalı');
if (!skipPin) {
openPromptDialog({
title: 'Alt Bayi Girişi',
message: 'Devam etmek için Alt Bayi şifresini giriniz:',
placeholder: 'Şifre',
inputType: 'password',
okText: 'Giriş Yap',
onConfirm: (entered) => {
const expected = sanitizeText(appSettings.dealerPin || '2323');
if (sanitizeText(entered) === expected) {
openDealerPortal(mode, true);
} else {
showToast('Hatalı Alt Bayi şifresi!', 'error');
}
}
});
return;
}
const ov = document.getElementById('dealerPortalOverlay');
if (!ov) return;
ov.classList.remove('hidden');
switchDealerPortalTab(mode);
if (!document.querySelectorAll('#dealerSineklikRows > div').length) addDealerSineklikRow();
if (!document.querySelectorAll('#dealerCurtainRows > div').length) addDealerCurtainRow();
recalculateDealerAll();
}
​function closeDealerPortal() {
document.getElementById('dealerPortalOverlay')?.classList.add('hidden');
document.getElementById('authLockScreen')?.classList.remove('hidden');
}
​function switchDealerPortalTab(mode) {
activeDealerTab = mode === 'curtain' ? 'curtain' : 'sineklik';
const pS = document.getElementById('dealerPaneSineklik');
const pC = document.getElementById('dealerPaneCurtain');
const bS = document.getElementById('dealerTabBtnSineklik');
const bC = document.getElementById('dealerTabBtnCurtain');
if (activeDealerTab === 'sineklik') {
pS?.classList.remove('hidden'); pC?.classList.add('hidden');
if (bS) bS.className = 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-emerald-600 text-white shadow-sm';
if (bC) bC.className = 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-petrol-900 text-petrol-200 hover:bg-petrol-800';
} else {
pC?.classList.remove('hidden'); pS?.classList.add('hidden');
if (bC) bC.className = 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-violet-600 text-white shadow-sm';
if (bS) bS.className = 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-petrol-900 text-petrol-200 hover:bg-petrol-800';
}
}
​function addDealerSineklikRow(copyData = null) {
const cnt = document.getElementById('dealerSineklikRows');
if (!cnt) return;
let inherited = copyData;
if (!inherited && cnt.children.length > 0) {
const last = cnt.lastElementChild;
inherited = {
pType: last.querySelector('.d-prod')?.value || '',
mType: last.querySelector('.d-mtype')?.value || '',
color: last.querySelector('.d-color')?.value || ''
};
}
dealerSineklikSeq++;
const rid = dealerSineklikSeq;
const div = document.createElement('div');
div.id = d-sin-row-${rid};
div.className = 'bg-slate-50/80 border border-slate-200 rounded-2xl p-3.5 md:p-4 space-y-3';
div.innerHTML =  <div class="flex justify-between items-center border-b border-slate-200/80 pb-2.5"> <span class="font-extrabold text-xs text-petrol-950 flex items-center gap-2"> <span class="w-6 h-6 rounded-lg bg-emerald-700 text-white text-[11px] font-black flex items-center justify-center d-sin-seq">1</span> Ölçü Satırı </span> <div class="flex items-center gap-1.5"> <button type="button" onclick="copyDealerSineklikPrev(${rid})" class="bg-white hover:bg-petrol-50 text-petrol-800 border border-slate-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition"><i class="fa-solid fa-copy mr-1"></i>Üstten Kopyala</button> <button type="button" onclick="removeDealerSineklikRow(${rid})" class="text-rose-600 hover:bg-rose-50 bg-white border border-slate-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition"><i class="fa-solid fa-trash"></i></button> </div> </div> <div class="grid grid-cols-2 md:grid-cols-4 gap-2.5 text-sm"> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Adet</label> <input type="number" min="1" value="1" inputmode="numeric" oninput="calculateDealerSineklikRow(${rid})" class="d-qty w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-black text-center text-petrol-800 outline-none focus:border-petrol-500 tabular-nums"> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Ürün Tipi</label> <select onchange="dealerSinStep(${rid}, 1)" class="d-prod w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500"> <option value="">-- Seçiniz --</option> <option value="plise">Plise Sineklik</option> <option value="menteseli">Menteşeli</option> </select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Ölçü Tipi</label> <select disabled onchange="dealerSinStep(${rid}, 2)" class="d-mtype w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500"> <option value="">-</option> <option value="ic">İç Ölçü</option> <option value="dis">Dış Ölçü</option> </select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Profil Renk</label> <select disabled onchange="dealerSinStep(${rid}, 3)" class="d-color w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-petrol-500"> <option value="">-</option> <option value="Beyaz">Beyaz</option> <option value="Kahverengi">Kahverengi</option> <option value="Antrasit">Antrasit</option> </select> </div> </div> <div class="grid grid-cols-1 md:grid-cols-4 gap-2.5 text-sm items-start"> <div id="d-sin-opts-${rid}"> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Opsiyonlar</label> <select disabled class="w-full border border-slate-200 rounded-xl px-3 py-2 bg-slate-100 font-bold"><option>-</option></select> </div> <div class="md:col-span-2 grid grid-cols-[1fr_auto_1fr] gap-2 items-start"> <div> <label class="block font-bold text-petrol-700 mb-1 text-[10px] uppercase">EN (cm)</label> <input type="number" step="0.1" inputmode="decimal" disabled oninput="calculateDealerSineklikRow(${rid})" class="d-en w-full border border-petrol-300 bg-white rounded-xl px-2.5 py-2 font-black text-center outline-none focus:ring-2 focus:ring-petrol-500/20 tabular-nums" placeholder="0.0"> </div> <div class="pt-5 flex items-center justify-center"> <button type="button" onclick="swapDealerSineklikDims(${rid})" title="En / Boy Değiştir" class="w-8 h-9 bg-white hover:bg-petrol-700 hover:text-white text-petrol-800 border border-slate-200 rounded-xl shadow-xs transition"><i class="fa-solid fa-right-left text-xs"></i></button> </div> <div> <label class="block font-bold text-petrol-700 mb-1 text-[10px] uppercase">BOY (cm)</label> <input type="number" step="0.1" inputmode="decimal" disabled oninput="calculateDealerSineklikRow(${rid})" class="d-boy w-full border border-petrol-300 bg-white rounded-xl px-2.5 py-2 font-black text-center outline-none focus:ring-2 focus:ring-petrol-500/20 tabular-nums" placeholder="0.0"> </div> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Özel Not</label> <input type="text" disabled class="d-note w-full border border-slate-200 bg-white rounded-xl px-3 py-2 outline-none font-medium text-sm" placeholder="Örn: Mutfak"> </div> </div> <div class="border-t border-slate-200/80 pt-2.5"> <div class="flex justify-between items-center mb-1.5"> <span class="text-[10px] font-extrabold text-slate-500 uppercase tracking-wider"><i class="fa-solid fa-puzzle-piece text-petrol-500 mr-1"></i> Ekstra Aksesuar</span> <button type="button" onclick="addDealerRowAccessory(${rid})" class="bg-petrol-50 hover:bg-petrol-100 text-petrol-800 border border-petrol-200 text-[11px] px-2.5 py-1 rounded-lg font-bold transition">+ Aksesuar Ekle</button> </div> <div id="d-sin-acc-${rid}" class="space-y-1.5"></div> </div> <div class="grid grid-cols-2 gap-2 pt-1 tabular-nums"> <div class="bg-white p-2.5 rounded-xl border border-slate-200 flex items-center justify-between"> <span class="text-[10px] font-bold text-slate-500 uppercase">Hacim (Metre)</span> <b class="d-out-m2 text-xs font-black text-petrol-900">0.00</b> </div> <div class="bg-emerald-50 p-2.5 rounded-xl border border-emerald-200 flex items-center justify-between"> <span class="text-[10px] font-bold text-emerald-700 uppercase">Montajlı Satış Tutarı</span> <b class="d-out-price text-sm font-black text-emerald-700">0.00 ₺</b> </div> </div>;
cnt.appendChild(div);
resequenceDealerRows();
​if (inherited && inherited.pType) {
div.querySelector('.d-prod').value = inherited.pType; dealerSinStep(rid, 1);
if (inherited.mType) { div.querySelector('.d-mtype').value = inherited.mType; dealerSinStep(rid, 2); }
if (inherited.color) { div.querySelector('.d-color').value = inherited.color; dealerSinStep(rid, 3); }
if (copyData) {
div.querySelector('.d-qty').value = copyData.qty || 1;
if (copyData.dir && div.querySelector('.d-opt-dir')) div.querySelector('.d-opt-dir').value = copyData.dir;
if (copyData.menteseliTip && div.querySelector('.d-opt-menteseli')) div.querySelector('.d-opt-menteseli').value = copyData.menteseliTip;
if (copyData.tulType && div.querySelector('.d-opt-tul')) div.querySelector('.d-opt-tul').value = copyData.tulType;
if (copyData.caseType && div.querySelector('.d-opt-case')) div.querySelector('.d-opt-case').value = copyData.caseType;
if (copyData.magnetType && div.querySelector('.d-opt-magnet')) div.querySelector('.d-opt-magnet').value = copyData.magnetType;
if (copyData.en) div.querySelector('.d-en').value = copyData.en;
if (copyData.boy) div.querySelector('.d-boy').value = copyData.boy;
if (copyData.note) div.querySelector('.d-note').value = copyData.note;
calculateDealerSineklikRow(rid);
}
}
}
​function dealerSinStep(rid, step) {
const card = document.getElementById(d-sin-row-${rid}); if (!card) return;
const pT = card.querySelector('.d-prod'), mT = card.querySelector('.d-mtype'), cT = card.querySelector('.d-color');
const opts = document.getElementById(d-sin-opts-${rid});
const en = card.querySelector('.d-en'), boy = card.querySelector('.d-boy'), note = card.querySelector('.d-note');
if (step === 1) {
mT.value = ''; mT.disabled = !pT.value; cT.value = ''; cT.disabled = true;
opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Opsiyonlar</label><select disabled class="w-full border border-slate-200 rounded-xl px-3 py-2 bg-slate-100 font-bold"><option>-</option></select>;
en.disabled = boy.disabled = note.disabled = true;
}
if (step === 2) {
cT.value = ''; cT.disabled = !mT.value;
opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Opsiyonlar</label><select disabled class="w-full border border-slate-200 rounded-xl px-3 py-2 bg-slate-100 font-bold"><option>-</option></select>;
en.disabled = boy.disabled = note.disabled = true;
}
if (step === 3 && cT.value) {
if (pT.value === 'plise') {
opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Opsiyonlar</label><div class="grid grid-cols-4 gap-1"><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-dir border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="yatay">Yatay</option><option value="dikey">Dikey</option><option value="duble">Duble</option></select><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-tul border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="plise">P.Tül</option><option value="polen">Polen</option></select><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-case border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="kasasiz">K.Yok</option><option value="kasali">Kasalı</option></select><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-magnet border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="yok">M.Yok</option><option value="var">Mıknatıs</option></select></div>;
} else {
opts.innerHTML = <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Opsiyonlar</label><div class="grid grid-cols-3 gap-1"><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-menteseli border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="pencere">Pencere</option><option value="kapi">Kapı</option><option value="cift-kapi">Çift Kapı</option></select><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-tul border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="duz">D.Tül</option><option value="kedi">Kedi</option></select><select onchange="calculateDealerSineklikRow(${rid})" class="d-opt-case border border-slate-200 rounded-lg px-1 py-2 bg-white text-[11px] font-bold"><option value="kasasiz">K.Yok</option><option value="kasali">Kasalı</option></select></div>;
}
en.disabled = boy.disabled = note.disabled = false;
} else if (step === 3) {
en.disabled = boy.disabled = note.disabled = true;
}
calculateDealerSineklikRow(rid);
}
​function copyDealerSineklikPrev(rid) {
const card = document.getElementById(d-sin-row-${rid}); if (!card) return;
const prev = card.previousElementSibling;
if (!prev) return showToast('Kopyalanacak üst satır yok.', 'warning');
const pType = prev.querySelector('.d-prod')?.value || '';
if (!pType) return showToast('Üst satır henüz seçilmemiş.', 'warning');
card.querySelector('.d-qty').value = prev.querySelector('.d-qty')?.value || 1;
card.querySelector('.d-prod').value = pType; dealerSinStep(rid, 1);
card.querySelector('.d-mtype').value = prev.querySelector('.d-mtype')?.value || ''; dealerSinStep(rid, 2);
card.querySelector('.d-color').value = prev.querySelector('.d-color')?.value || ''; dealerSinStep(rid, 3);
if (prev.querySelector('.d-opt-dir') && card.querySelector('.d-opt-dir')) card.querySelector('.d-opt-dir').value = prev.querySelector('.d-opt-dir').value;
if (prev.querySelector('.d-opt-menteseli') && card.querySelector('.d-opt-menteseli')) card.querySelector('.d-opt-menteseli').value = prev.querySelector('.d-opt-menteseli').value;
if (prev.querySelector('.d-opt-tul') && card.querySelector('.d-opt-tul')) card.querySelector('.d-opt-tul').value = prev.querySelector('.d-opt-tul').value;
if (prev.querySelector('.d-opt-case') && card.querySelector('.d-opt-case')) card.querySelector('.d-opt-case').value = prev.querySelector('.d-opt-case').value;
if (prev.querySelector('.d-opt-magnet') && card.querySelector('.d-opt-magnet')) card.querySelector('.d-opt-magnet').value = prev.querySelector('.d-opt-magnet').value;
card.querySelector('.d-en').value = prev.querySelector('.d-en')?.value || '';
card.querySelector('.d-boy').value = prev.querySelector('.d-boy')?.value || '';
calculateDealerSineklikRow(rid);
}
​function removeDealerSineklikRow(rid) {
const cnt = document.getElementById('dealerSineklikRows');
if (cnt && cnt.children.length <= 1) return showToast('En az bir ölçü satırı kalmalıdır.', 'warning');
document.getElementById(d-sin-row-${rid})?.remove();
resequenceDealerRows();
calculateDealerSineklikGrandTotal();
}
​function swapDealerSineklikDims(rid) {
const c = document.getElementById(d-sin-row-${rid}); if (!c) return;
const en = c.querySelector('.d-en'), boy = c.querySelector('.d-boy');
if (!en || !boy || en.disabled || boy.disabled) return;
const tmp = en.value; en.value = boy.value; boy.value = tmp;
calculateDealerSineklikRow(rid);
}
​function addDealerRowAccessory(rid, preAccId = '', preQty = 1) {
const cnt = document.getElementById(d-sin-acc-${rid}); if (!cnt) return;
let opts = '<option value="">-- Aksesuar Seçiniz --</option>';
toSafeArray(appSettings.productGroups).forEach(g => {
toSafeArray(g.accessories).forEach(a => {
opts += <option value="${a.id}" data-cost="${a.cost}" ${a.id === preAccId ? 'selected' : ''}>${escapeHTML(g.name)} - ${escapeHTML(a.name)}</option>;
});
});
const div = document.createElement('div');
div.className = 'd-acc-item flex items-center gap-2 bg-white p-1.5 rounded-lg border border-slate-200';
div.innerHTML = <select onchange="calculateDealerSineklikRow(${rid})" class="d-acc-select flex-grow text-xs font-bold border-0 bg-transparent outline-none">${opts}</select><input type="number" min="1" value="${preQty}" oninput="calculateDealerSineklikRow(${rid})" class="d-acc-qty w-16 text-center text-xs font-black border border-slate-200 rounded-md py-1"><button type="button" onclick="this.parentElement.remove(); calculateDealerSineklikRow(${rid});" class="text-rose-500 hover:text-rose-700 px-1.5"><i class="fa-solid fa-xmark"></i></button>;
cnt.appendChild(div);
calculateDealerSineklikRow(rid);
}
​function getDealerRowAccessories(c) {
const accs = [];
c.querySelectorAll('.d-acc-item').forEach(itm => {
const s = itm.querySelector('.d-acc-select'), qI = itm.querySelector('.d-acc-qty');
if (s && s.value) {
accs.push({
accId: s.value,
name: s.selectedOptions[0]?.text || 'Aksesuar',
cost: parseFloat(s.selectedOptions[0]?.getAttribute('data-cost')) || 0,
qty: parseFloat(qI?.value) || 1
});
}
});
return accs;
}
​function calculateDealerSineklikRow(rid) {
const c = document.getElementById(d-sin-row-${rid}); if (!c) return;
const accs = getDealerRowAccessories(c);
const rowState = {
qty: Math.max(1, parseInt(c.querySelector('.d-qty').value) || 1),
pT: c.querySelector('.d-prod').value,
mT: c.querySelector('.d-mtype').value,
en: parseFloat(c.querySelector('.d-en').value) || 0,
boy: parseFloat(c.querySelector('.d-boy').value) || 0,
dir: c.querySelector('.d-opt-dir')?.value,
menteseliTip: c.querySelector('.d-opt-menteseli')?.value,
tulType: c.querySelector('.d-opt-tul')?.value,
magnetType: c.querySelector('.d-opt-magnet')?.value,
caseType: c.querySelector('.d-opt-case')?.value,
tariff: 'montajli',
customAccessories: accs
};
const res = computeRowFinancials(rowState, appSettings);
c.querySelector('.d-out-m2').innerText = res.m2.toFixed(2);
c.querySelector('.d-out-price').innerText = ${res.price.toFixed(2)} ₺;
calculateDealerSineklikGrandTotal();
}
​function calculateDealerSineklikGrandTotal() {
let total = 0, totalM2 = 0;
document.querySelectorAll('#dealerSineklikRows .d-out-price').forEach(el => {
total += safeNumber(el.innerText.replace(/[^\d,.-]/g, '').replace(',', '.'), 0);
});
document.querySelectorAll('#dealerSineklikRows .d-out-m2').forEach(el => {
totalM2 += safeNumber(el.innerText.replace(/[^\d,.-]/g, '').replace(',', '.'), 0);
});
const disp = document.getElementById('dealerSineklikGrandTotal');
if (disp) disp.innerText = ${total.toFixed(2)} ₺;
const m2Disp = document.getElementById('dealerSineklikTotalM2');
if (m2Disp) m2Disp.innerText = ${totalM2.toFixed(2)} m²;
return roundMoney(total);
}
​function addDealerCurtainRow() {
const cnt = document.getElementById('dealerCurtainRows');
if (!cnt) return;
dealerCurtainSeq++;
const rid = dealerCurtainSeq;
const cfg = getCurtainCfg();
const opts = buildCurtainSelectOptions();
const div = document.createElement('div');
div.id = d-curt-row-${rid};
div.className = 'bg-slate-50/80 border border-slate-200 rounded-2xl p-3.5 md:p-4 space-y-3';
div.innerHTML =  <div class="flex justify-between items-center border-b border-slate-200/80 pb-2.5"> <span class="font-extrabold text-xs text-petrol-950 flex items-center gap-2"> <span class="w-6 h-6 rounded-lg bg-violet-700 text-white text-[11px] font-black flex items-center justify-center d-curt-seq">1</span> Plise Perde Satırı </span> <div class="flex items-center gap-1.5"> <button type="button" onclick="copyDealerCurtainPrev(${rid})" class="bg-white hover:bg-violet-50 text-violet-800 border border-slate-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition"><i class="fa-solid fa-copy mr-1"></i>Üstten Kopyala</button> <button type="button" onclick="removeDealerCurtainRow(${rid})" class="text-rose-600 hover:bg-rose-50 bg-white border border-slate-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition"><i class="fa-solid fa-trash"></i></button> </div> </div> <div class="grid grid-cols-2 md:grid-cols-6 gap-2.5 text-sm"> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Adet</label> <input type="number" min="1" value="1" inputmode="numeric" oninput="calculateDealerCurtainRow(${rid})" class="dc-qty w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-black text-center text-petrol-800 outline-none focus:border-violet-500 tabular-nums"> </div> <div class="md:col-span-2"> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Kumaş Serisi</label> <select onchange="onDealerCurtainFabricChange(${rid})" class="dc-fabric w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-violet-500">${opts.fabHtml}</select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Kumaş Rengi</label> <select onchange="calculateDealerCurtainRow(${rid})" class="dc-fabcolor w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-violet-500">${opts.fabColorHtml}</select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Kasa Rengi</label> <select onchange="calculateDealerCurtainRow(${rid})" class="dc-color w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-violet-500">${opts.colHtml}</select> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Montaj</label> <select onchange="calculateDealerCurtainRow(${rid})" class="dc-mount w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-violet-500">${opts.mountHtml}</select> </div> </div> <div class="grid grid-cols-1 md:grid-cols-4 gap-2.5 text-sm"> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Mekanizma</label> <select onchange="calculateDealerCurtainRow(${rid})" class="dc-mech w-full border border-slate-200 bg-white rounded-xl px-3 py-2 font-bold outline-none focus:border-violet-500">${opts.mechHtml}</select> </div> <div class="md:col-span-2 grid grid-cols-[1fr_auto_1fr] gap-2 items-start"> <div> <label class="block font-bold text-violet-700 mb-1 text-[10px] uppercase">EN (cm)</label> <input type="number" step="0.1" inputmode="decimal" oninput="calculateDealerCurtainRow(${rid})" class="dc-en w-full border border-violet-300 bg-white rounded-xl px-3 py-2 font-black text-center outline-none focus:ring-2 focus:ring-violet-500/20 tabular-nums" placeholder="0.0"> </div> <div class="pt-5 flex items-center justify-center"> <button type="button" onclick="swapDealerCurtainDims(${rid})" title="En / Boy Değiştir" class="w-8 h-9 bg-white hover:bg-violet-700 hover:text-white text-violet-800 border border-slate-200 rounded-xl shadow-xs transition"><i class="fa-solid fa-right-left text-xs"></i></button> </div> <div> <label class="block font-bold text-violet-700 mb-1 text-[10px] uppercase">BOY (cm)</label> <input type="number" step="0.1" inputmode="decimal" oninput="calculateDealerCurtainRow(${rid})" class="dc-boy w-full border border-violet-300 bg-white rounded-xl px-3 py-2 font-black text-center outline-none focus:ring-2 focus:ring-violet-500/20 tabular-nums" placeholder="0.0"> </div> </div> <div> <label class="block font-bold text-slate-500 mb-1 text-[10px] uppercase">Özel Not</label> <input type="text" class="dc-note w-full border border-slate-200 bg-white rounded-xl px-3 py-2 outline-none font-medium text-sm" placeholder="Örn: Salon Cam"> </div> </div> <div class="grid grid-cols-2 gap-2 pt-1 tabular-nums"> <div class="bg-white p-2.5 rounded-xl border border-slate-200 flex items-center justify-between"> <span class="text-[10px] font-bold text-slate-500 uppercase">Alan (m²)</span> <b class="dc-out-m2 text-xs font-black text-violet-900">0.00</b> </div> <div class="bg-violet-50 p-2.5 rounded-xl border border-violet-200 flex items-center justify-between"> <span class="text-[10px] font-bold text-violet-700 uppercase">Perakende Satış Tutarı</span> <b class="dc-out-price text-sm font-black text-violet-700">0.00 ₺</b> </div> </div>;
cnt.appendChild(div);
resequenceDealerRows();
calculateDealerCurtainRow(rid);
}
​function onDealerCurtainFabricChange(rid) {
const c = document.getElementById(d-curt-row-${rid}); if (!c) return;
const fabName = c.querySelector('.dc-fabric')?.value || '';
const opts = buildCurtainSelectOptions(fabName);
const fcSel = c.querySelector('.dc-fabcolor');
if (fcSel) fcSel.innerHTML = opts.fabColorHtml;
calculateDealerCurtainRow(rid);
}
​function removeDealerCurtainRow(rid) {
const cnt = document.getElementById('dealerCurtainRows');
if (cnt && cnt.children.length <= 1) return showToast('En az bir perde satırı kalmalıdır.', 'warning');
document.getElementById(d-curt-row-${rid})?.remove();
resequenceDealerRows();
calculateDealerCurtainGrandTotal();
}
​function calculateDealerCurtainRow(rid) {
const c = document.getElementById(d-curt-row-${rid}); if (!c) return;
const qty = Math.max(1, parseInt(c.querySelector('.dc-qty').value) || 1);
const en = parseFloat(c.querySelector('.dc-en').value) || 0;
const boy = parseFloat(c.querySelector('.dc-boy').value) || 0;
if (en <= 0 || boy <= 0) {
c.querySelector('.dc-out-m2').innerText = '0.00';
c.querySelector('.dc-out-price').innerText = '0.00 ₺';
calculateDealerCurtainGrandTotal();
return;
}
const cfg = getCurtainCfg();
const fSel = c.querySelector('.dc-fabric');
const mSel = c.querySelector('.dc-mech');
const mtSel = c.querySelector('.dc-mount');
const fabM2Cost = safeNumber(fSel?.selectedOptions[0]?.getAttribute('data-cost'), 200);
const mechExtra = safeNumber(mSel?.selectedOptions[0]?.getAttribute('data-extra'), 0);
const mountFee = safeNumber(mtSel?.selectedOptions[0]?.getAttribute('data-fee'), 100);
const fixedM2Cost = safeNumber(cfg.fixedM2Cost, 120);
const retailMult = Math.max(1, safeNumber(cfg.retailMultiplier, 3));
const minArea = safeNumber(appSettings.minM2, 1.0);
const totalM2 = Math.max((en * boy) / 10000, minArea) * qty;
const rowCost = roundMoney((totalM2 * (fabM2Cost + fixedM2Cost)) + (mechExtra * qty));
const rowRetail = roundMoney((rowCost * retailMult) + (mountFee * qty));
c.querySelector('.dc-out-m2').innerText = totalM2.toFixed(2);
c.querySelector('.dc-out-price').innerText = ${rowRetail.toFixed(2)} ₺;
calculateDealerCurtainGrandTotal();
}
​function swapDealerCurtainDims(rid) {
const c = document.getElementById(d-curt-row-${rid}); if (!c) return;
const en = c.querySelector('.dc-en'), boy = c.querySelector('.dc-boy');
if (!en || !boy) return;
const tmp = en.value; en.value = boy.value; boy.value = tmp;
calculateDealerCurtainRow(rid);
}
​function copyDealerCurtainPrev(rid) {
const c = document.getElementById(d-curt-row-${rid}); if (!c) return;
const prev = c.previousElementSibling;
if (!prev) return showToast('Kopyalanacak üst satır yok.', 'warning');
c.querySelector('.dc-qty').value = prev.querySelector('.dc-qty')?.value || 1;
c.querySelector('.dc-fabric').value = prev.querySelector('.dc-fabric')?.value || '';
onDealerCurtainFabricChange(rid);
if (c.querySelector('.dc-fabcolor')) c.querySelector('.dc-fabcolor').value = prev.querySelector('.dc-fabcolor')?.value || '';
c.querySelector('.dc-color').value = prev.querySelector('.dc-color')?.value || '';
c.querySelector('.dc-mount').value = prev.querySelector('.dc-mount')?.value || '';
c.querySelector('.dc-mech').value = prev.querySelector('.dc-mech')?.value || '';
c.querySelector('.dc-en').value = prev.querySelector('.dc-en')?.value || '';
c.querySelector('.dc-boy').value = prev.querySelector('.dc-boy')?.value || '';
calculateDealerCurtainRow(rid);
}
​function calculateDealerCurtainGrandTotal() {
let total = 0, totalM2 = 0;
document.querySelectorAll('#dealerCurtainRows .dc-out-price').forEach(el => {
total += safeNumber(el.innerText.replace(/[^\d,.-]/g, '').replace(',', '.'), 0);
});
document.querySelectorAll('#dealerCurtainRows .dc-out-m2').forEach(el => {
totalM2 += safeNumber(el.innerText.replace(/[^\d,.-]/g, '').replace(',', '.'), 0);
});
const disp = document.getElementById('dealerCurtainGrandTotal');
if (disp) disp.innerText = ${total.toFixed(2)} ₺;
const m2Disp = document.getElementById('dealerCurtainTotalM2');
if (m2Disp) m2Disp.innerText = ${totalM2.toFixed(2)} m²;
return roundMoney(total);
}
​function resequenceDealerRows() {
document.querySelectorAll('#dealerSineklikRows > div').forEach((c, i) => {
const s = c.querySelector('.d-sin-seq'); if (s) s.innerText = i + 1;
});
document.querySelectorAll('#dealerCurtainRows > div').forEach((c, i) => {
const s = c.querySelector('.d-curt-seq'); if (s) s.innerText = i + 1;
});
}
​function recalculateDealerAll() {
document.querySelectorAll('#dealerSineklikRows > div').forEach(c => {
calculateDealerSineklikRow(c.id.replace('d-sin-row-', ''));
});
document.querySelectorAll('#dealerCurtainRows > div').forEach(c => {
calculateDealerCurtainRow(c.id.replace('d-curt-row-', ''));
});
}
​function submitDealerOrder(mode) {
const nameRaw = (document.getElementById('dealerCustomerName')?.value || '').trim();
const phone = (document.getElementById('dealerCustomerPhone')?.value || '').trim();
const address = (document.getElementById('dealerCustomerAddress')?.value || '').trim() || 'Alt Bayi Siparişi';
if (!nameRaw || !phone) {
return showToast('Lütfen Bayi/Müşteri Adı ve Telefon numarasını giriniz!', 'error');
}
const customerName = nameRaw.toUpperCase().includes('[ALT BAYİ]') ? nameRaw : [ALT BAYİ] ${nameRaw};
const items = [];
let grandTotal = 0;
​if (mode === 'sineklik') {
document.querySelectorAll('#dealerSineklikRows > div').forEach(c => {
const pType = c.querySelector('.d-prod')?.value || '';
const mType = c.querySelector('.d-mtype')?.value || '';
const color = c.querySelector('.d-color')?.value || '';
const en = parseFloat(c.querySelector('.d-en')?.value) || 0;
const boy = parseFloat(c.querySelector('.d-boy')?.value) || 0;
const qty = Math.max(1, parseInt(c.querySelector('.d-qty')?.value) || 1);
if (!pType || !mType || !color || en <= 0 || boy <= 0) return;
​const dir = c.querySelector('.d-opt-dir')?.value || '';
const menteseliTip = c.querySelector('.d-opt-menteseli')?.value || '';
const tulType = c.querySelector('.d-opt-tul')?.value || '';
const magnetType = c.querySelector('.d-opt-magnet')?.value || '';
const caseType = c.querySelector('.d-opt-case')?.value || '';
const note = (c.querySelector('.d-note')?.value || '').trim();
​const accs = getDealerRowAccessories(c);
const res = computeRowFinancials({
qty, pT: pType, mT: mType, en, boy, dir, menteseliTip, tulType, magnetType, caseType, tariff: 'montajli', customAccessories: accs
}, appSettings);
​items.push({
qty, pType, mType, color, en, boy, dir, menteseliTip, tulType, magnetType, caseType,
note: note ? [ALT BAYİ] ${note} : '[ALT BAYİ]',
tac: res.tac, dikme: res.dikme, kanat: res.kanat, tul: res.tul, ip: res.ip,
m2: res.m2.toFixed(2),
price: ${res.price.toFixed(2)} ₺,
customAccessories: accs
});
grandTotal += res.price;
});
} else {
const cfg = getCurtainCfg();
const fixedM2Cost = safeNumber(cfg.fixedM2Cost, 120);
const retailMult = Math.max(1, safeNumber(cfg.retailMultiplier, 3));
const minArea = safeNumber(appSettings.minM2, 1.0);
document.querySelectorAll('#dealerCurtainRows > div').forEach(c => {
const qty = Math.max(1, parseInt(c.querySelector('.dc-qty')?.value) || 1);
const en = parseFloat(c.querySelector('.dc-en')?.value) || 0;
const boy = parseFloat(c.querySelector('.dc-boy')?.value) || 0;
if (en <= 0 || boy <= 0) return;
const fSel = c.querySelector('.dc-fabric');
const mSel = c.querySelector('.dc-mech');
const mtSel = c.querySelector('.dc-mount');
const fabricName = fSel?.value || 'PLİSE PERDE';
const fabricCode = c.querySelector('.dc-fabcolor')?.value || '';
const color = c.querySelector('.dc-color')?.value || 'BEYAZ';
const mountType = mtSel?.value || 'Vidalı sistem';
const mechType = mSel?.value || 'Standart';
const note = (c.querySelector('.dc-note')?.value || '').trim();
​const fabM2Cost = safeNumber(fSel?.selectedOptions[0]?.getAttribute('data-cost'), 200);
const mechExtra = safeNumber(mSel?.selectedOptions[0]?.getAttribute('data-extra'), 0);
const mountFee = safeNumber(mtSel?.selectedOptions[0]?.getAttribute('data-fee'), 100);
const specs = computeCurtainTechnicalSpecs(en, boy);
const totalM2 = Math.max((en * boy) / 10000, minArea) * qty;
const rowCost = roundMoney((totalM2 * (fabM2Cost + fixedM2Cost)) + (mechExtra * qty));
const rowRetail = roundMoney((rowCost * retailMult) + (mountFee * qty));
​items.push({
qty,
pType: 'plise-perde',
mType: 'ic',
color,
en, boy,
fabricName,
fabricCode,
mountType,
mechType,
note: note ? [ALT BAYİ] ${note} : [ALT BAYİ] ${fabricName}${fabricCode ? ' - ' + fabricCode : ''},
tac: specs.profCut,
dikme: boy.toFixed(1),
kanat: specs.fabCut,
tul: ${specs.pleatCount} Kat,
ip: ${specs.holeCount}D: ${specs.holesText},
m2: totalM2.toFixed(2),
costNum: rowCost,
price: ${rowRetail.toFixed(2)} ₺,
customAccessories: []
});
grandTotal += rowRetail;
});
}
​if (!items.length) {
return showToast('Lütfen en az bir geçerli ölçü satırı giriniz!', 'error');
}
​const finalAmount = roundMoney(grandTotal);
const newOrder = {
id: String(Date.now()).slice(-6),
date: new Date().toLocaleString('tr-TR', { day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit' }),
customerName,
customerPhone: phone,
customerAddress: address,
tariff: mode === 'sineklik' ? 'montajli' : 'perakende',
kdvType: 'haric',
extraWork: 0,
discountRate: 0,
deposit: 0,
items,
totalAmount: finalAmount,
total: ${finalAmount.toFixed(2)} ₺,
source: 'dealer_portal',
updatedAtMs: Date.now()
};
​const fbUser = (window.firebase && firebase.auth) ? firebase.auth().currentUser : null;
if (window.firebase && firebase.apps.length && (!fbUser || fbUser.isAnonymous)) {
firebase.database().ref('dealerOrders/' + newOrder.id).set(JSON.parse(JSON.stringify(newOrder))).catch(err => console.error('Dealer order push error:', err));
} else {
if (!Array.isArray(appSettings.cart)) appSettings.cart = [];
appSettings.cart.unshift(newOrder);
StorageManager.save(appSettings);
if (typeof renderCartUI === 'function') renderCartUI();
}
​if (mode === 'sineklik') {
document.getElementById('dealerSineklikRows').innerHTML = '';
addDealerSineklikRow();
calculateDealerSineklikGrandTotal();
} else {
document.getElementById('dealerCurtainRows').innerHTML = '';
addDealerCurtainRow();
calculateDealerCurtainGrandTotal();
}
​showToast(Sipariş #${newOrder.id} (${newOrder.total}) merkez sisteme iletildi!, 'success');
}
​// ================= YENİ PROFESYONEL MODÜLLER (STOK, SVG, TEKLİF, TAKİP, DARK MODE, ZAM SİHİRBAZI, MÜŞTERİ TALEBİ) =================
let archiveMontajOnly = false;
function toggleArchiveMontajFilter() {
archiveMontajOnly = !archiveMontajOnly;
const btn = document.getElementById('btnArchiveMontajFilter');
if (btn) {
btn.className = archiveMontajOnly
? 'bg-sky-600 hover:bg-sky-700 text-white text-xs px-3 py-1.5 rounded-xl font-bold transition flex items-center gap-1.5 whitespace-nowrap shadow-xs'
: 'bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs px-3 py-1.5 rounded-xl font-bold transition flex items-center gap-1.5 whitespace-nowrap';
btn.innerHTML = archiveMontajOnly ? '<i class="fa-solid fa-list"></i> Tüm Arşiv' : '<i class="fa-solid fa-calendar-check"></i> Montaj Takvimi';
}
renderArchiveUI();
}
​function toggleDarkMode() {
const isDark = document.body.classList.toggle('dark-mode');
try { localStorage.setItem('fixhouse_dark_mode', isDark ? '1' : '0'); } catch (e) {}
const btn = document.getElementById('btnDarkModeToggle');
if (btn) btn.innerHTML = isDark ? '<i class="fa-solid fa-sun text-amber-400"></i>' : '<i class="fa-solid fa-moon"></i>';
}
(function initThemeAndRoleOnLoad() {
try {
if (localStorage.getItem('fixhouse_dark_mode') === '1') {
document.body.classList.add('dark-mode');
const btn = document.getElementById('btnDarkModeToggle');
if (btn) btn.innerHTML = '<i class="fa-solid fa-sun text-amber-400"></i>';
}
const savedUserStr = localStorage.getItem('fixhouse_session_user');
if (savedUserStr) {
const uObj = JSON.parse(savedUserStr);
setTimeout(() => applyUserRolePermissions(uObj), 50);
}
} catch (e) {}
})();
​function generateMeasureSvgPreview(row) {
const en = Math.max(10, parseFloat(row?.en) || 100);
const boy = Math.max(10, parseFloat(row?.boy) || 140);
const ratio = Math.min(1.6, Math.max(0.55, en / boy));
const w = Math.round(34 * ratio);
const h = 36;
const x = Math.round((56 - w) / 2);
const y = 8;
const pT = row?.pT || row?.pType || '';
const dir = (row?.dir || '').toLowerCase();
let arrow = <line x1="${x+4}" y1="${y+h/2}" x2="${x+w-4}" y2="${y+h/2}" stroke="#0d9488" stroke-width="1.8" stroke-dasharray="2,2"/>;
if (pT === 'plise' && dir === 'dikey') {
arrow = <line x1="${x+w/2}" y1="${y+4}" x2="${x+w/2}" y2="${y+h-4}" stroke="#0d9488" stroke-width="2"/><polygon points="${x+w/2},${y+h-2} ${x+w/2-3},${y+h-7} ${x+w/2+3},${y+h-7}" fill="#0d9488"/>;
} else if (pT === 'plise' && (dir.includes('duble') || dir.includes('cift'))) {
arrow = <line x1="${x+4}" y1="${y+h/2}" x2="${x+w/2-2}" y2="${y+h/2}" stroke="#0d9488" stroke-width="1.8"/><line x1="${x+w-4}" y1="${y+h/2}" x2="${x+w/2+2}" y2="${y+h/2}" stroke="#0d9488" stroke-width="1.8"/>;
} else if (pT === 'menteseli') {
arrow = <line x1="${x}" y1="${y}" x2="${x+w}" y2="${y+h/2}" stroke="#f59e0b" stroke-width="1.3"/><line x1="${x}" y1="${y+h}" x2="${x+w}" y2="${y+h/2}" stroke="#f59e0b" stroke-width="1.3"/>;
}
return <svg width="56" height="52" viewBox="0 0 56 52" xmlns="http://www.w3.org/2000/svg"> <rect x="${x}" y="${y}" width="${w}" height="${h}" rx="2" fill="#f8fafc" stroke="#0f766e" stroke-width="2"/> <rect x="${x+3}" y="${y+3}" width="${Math.max(4,w-6)}" height="${Math.max(4,h-6)}" fill="none" stroke="#94a3b8" stroke-width="0.8"/> ${arrow} <text x="28" y="50" text-anchor="middle" font-size="7" font-weight="bold" fill="#475569">${Math.round(en)}×${Math.round(boy)}</text> </svg>;
}
​function updateTopHeaderKPIs() {
const cartLen = toSafeArray(appSettings.cart).length;
const todayIso = new Date().toISOString().slice(0, 10);
const montajToday = toSafeArray(appSettings.productionArchive).filter(o => o.montajDate === todayIso && (o.archiveStatus || '') !== 'Teslim Edildi').length;
const critStock = toSafeArray(appSettings.stock).filter(s => safeNumber(s.qty, 0) <= safeNumber(s.minAlert, 0)).length;
​const kCart = document.getElementById('topKpiCart'); if (kCart) kCart.innerText = Sepet: ${cartLen};
const kMon = document.getElementById('topKpiMontaj'); if (kMon) kMon.innerText = Bugün Montaj: ${montajToday};
const kStk = document.getElementById('topKpiStock'); if (kStk) kStk.innerText = Kritik Stok: ${critStock};
​const sb = document.getElementById('stockAlertBadge');
const msb = document.getElementById('mobStockBadge');
if (sb) { sb.innerText = critStock; sb.classList.toggle('hidden', critStock === 0); }
if (msb) { msb.innerText = critStock; msb.classList.toggle('hidden', critStock === 0); }
}
​let activeStockSubTab = 'sineklik';
function switchStockSubTab(tab) {
activeStockSubTab = tab === 'perde' ? 'perde' : 'sineklik';
const bSin = document.getElementById('stockTabBtnSineklik');
const bPer = document.getElementById('stockTabBtnPerde');
const actCls = 'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs font-extrabold transition flex items-center justify-center gap-2 bg-petrol-900 text-white shadow-xs';
const inactCls = 'flex-1 sm:flex-none px-4 py-2 rounded-lg text-xs font-extrabold transition flex items-center justify-center gap-2 text-slate-600 hover:bg-white';
if (bSin) bSin.className = activeStockSubTab === 'sineklik' ? actCls : inactCls;
if (bPer) bPer.className = activeStockSubTab === 'perde' ? actCls : inactCls;
renderStockUI();
}
​function renderStockUI() {
const tbody = document.getElementById('stockTableBody'); if (!tbody) return;
if (!Array.isArray(appSettings.stock) || !appSettings.stock.length) {
appSettings.stock = JSON.parse(JSON.stringify(DEFAULT_SETTINGS.stock));
}
let sinCrit = 0, perCrit = 0;
const rows = [];
appSettings.stock.forEach((s, idx) => {
const cat = s.category || (String(s.id || '').startsWith('stk-perde') ? 'perde' : 'sineklik');
const q = safeNumber(s.qty, 0);
const minA = safeNumber(s.minAlert, 0);
const isCrit = q <= minA;
if (isCrit) {
if (cat === 'perde') perCrit++; else sinCrit++;
}
if (cat !== activeStockSubTab) return;
rows.push(<tr class="${isCrit ? 'bg-rose-50/50' : 'hover:bg-slate-50'}"> <td class="p-3.5 font-extrabold text-petrol-950">${escapeHTML(s.name)}</td> <td class="p-3.5 text-center font-bold text-slate-500">${escapeHTML(s.unit)}</td> <td class="p-3.5 text-center font-black ${isCrit ? 'text-rose-600' : 'text-emerald-700'} text-sm">${q.toFixed(1)}</td> <td class="p-3.5 text-center"><input type="number" step="1" value="${minA}" onchange="updateStockMinAlert(${idx}, this.value)" class="w-16 text-center border border-slate-200 rounded-lg py-1 font-bold text-xs"></td> <td class="p-3.5 text-center"><span class="text-[10px] font-black px-2.5 py-1 rounded-full border ${isCrit ? 'bg-rose-100 text-rose-800 border-rose-200' : 'bg-emerald-50 text-emerald-700 border-emerald-200'}">${isCrit ? 'Kritik Seviye!' : 'Yeterli'}</span></td> <td class="p-3.5 text-center space-x-1 whitespace-nowrap"> <button type="button" onclick="adjustStockQty(${idx}, 10)" class="bg-emerald-50 hover:bg-emerald-100 text-emerald-700 px-2.5 py-1 rounded-lg font-bold text-xs">+10</button> <button type="button" onclick="adjustStockQty(${idx}, -1)" class="bg-amber-50 hover:bg-amber-100 text-amber-800 px-2.5 py-1 rounded-lg font-bold text-xs">-1</button> <button type="button" onclick="editStockExact(${idx})" class="bg-blue-50 hover:bg-blue-100 text-blue-700 p-1.5 rounded-lg"><i class="fa-solid fa-pen"></i></button> </td> </tr>);
});
tbody.innerHTML = rows.length ? rows.join('') : '<tr><td colspan="6" class="p-6 text-center text-slate-400 font-bold">Bu kategoride stok kalemi bulunmuyor.</td></tr>';
const bSC = document.getElementById('stockCritBadgeSineklik');
const bPC = document.getElementById('stockCritBadgePerde');
if (bSC) { bSC.innerText = sinCrit; bSC.classList.toggle('hidden', sinCrit === 0); }
if (bPC) { bPC.innerText = perCrit; bPC.classList.toggle('hidden', perCrit === 0); }
updateTopHeaderKPIs();
}
​function adjustStockQty(idx, delta) {
if (!appSettings.stock || !appSettings.stock[idx]) return;
appSettings.stock[idx].qty = Math.max(0, roundMoney(safeNumber(appSettings.stock[idx].qty, 0) + delta));
StorageManager.save(appSettings); renderStockUI();
}
function updateStockMinAlert(idx, val) {
if (!appSettings.stock || !appSettings.stock[idx]) return;
appSettings.stock[idx].minAlert = Math.max(0, safeNumber(val, 0));
StorageManager.save(appSettings); renderStockUI();
}
function editStockExact(idx) {
const s = appSettings.stock?.[idx]; if (!s) return;
openPromptDialog({
title: 'Stok Miktarı Güncelle',
message: ${s.name} (${s.unit}) için güncel stok miktarını giriniz:,
defaultValue: String(s.qty),
okText: 'Güncelle',
onConfirm: (v) => {
const n = parseFloat(v);
if (isNaN(n) || n < 0) return showToast('Geçersiz miktar!', 'error');
s.qty = roundMoney(n); StorageManager.save(appSettings); renderStockUI();
showToast('Stok güncellendi.', 'success');
}
});
}
function addStockItemPrompt() {
openPromptDialog({
title: 'Yeni Stok Kalemi',
message: 'Malzeme adını giriniz (Örn: Sürme Profil 6m):',
okText: 'Devam',
onConfirm: (name) => {
if (!name || !name.trim()) return;
openPromptDialog({
title: 'Başlangıç Miktarı',
message: ${name.trim()} için başlangıç miktarını giriniz:,
defaultValue: '10',
okText: 'Ekle',
onConfirm: (qtyStr) => {
if (!Array.isArray(appSettings.stock)) appSettings.stock = [];
appSettings.stock.push({ id: 'stk-' + Date.now(), category: activeStockSubTab, name: name.trim(), unit: 'Adet/m', qty: Math.max(0, parseFloat(qtyStr) || 0), minAlert: 5 });
StorageManager.save(appSettings); renderStockUI();
showToast('Stok kalemi eklendi.', 'success');
}
});
}
});
}
function deductStockForOrder(ord) {
if (!ord || ord.stockDeducted) return;
if (!Array.isArray(appSettings.stock) || !appSettings.stock.length) return;
let pliseProfM = 0, menteseProfM = 0, pliseTul = 0, fiberTul = 0, ipM = 0, perdeM2 = 0, perdeKasaM = 0, perdeKanatM = 0, perdeIpM = 0, perdeMontaj = 0;
toSafeArray(ord.items).forEach(it => {
const q = Math.max(1, parseInt(it.qty) || 1);
const en = safeNumber(it.en, 0), boy = safeNumber(it.boy, 0);
const m2 = ((en * boy) / 10000) * q;
if (it.pType === 'plise-perde') {
perdeM2 += Math.max(m2, safeNumber(appSettings.minM2, 1) * q);
perdeKasaM += (((en * 2) + (boy * 2)) / 100) * q;
perdeKanatM += ((en * 2) / 100) * q;
perdeIpM += (((en + boy) * 2) / 100) * q;
perdeMontaj += 4 * q;
}
else if (it.pType === 'plise') {
const isD = (it.dir || '').toLowerCase() === 'dikey';
pliseProfM += ((!isD ? ((en * 2) + (boy * 3)) : ((en * 3) + (boy * 2))) / 100) * q;
pliseTul += m2;
ipM += (((en + boy + 20) * 2) / 100) * q;
} else {
menteseProfM += (((en * 2) + (boy * 2)) / 100) * q;
fiberTul += m2;
}
});
const dec = (id, amt) => {
const s = appSettings.stock.find(x => x.id === id);
if (s && amt > 0) s.qty = Math.max(0, roundMoney(safeNumber(s.qty, 0) - amt));
};
dec('stk-plise-prof', pliseProfM / 6);
dec('stk-mentese-prof', menteseProfM / 6);
dec('stk-plise-tul', pliseTul);
dec('stk-fiber-tul', fiberTul);
dec('stk-ip', ipM);
dec('stk-perde-kumas', perdeM2);
dec('stk-perde-kasa', perdeKasaM / 6);
dec('stk-perde-kanat', perdeKanatM / 6);
dec('stk-perde-ip', perdeIpM);
dec('stk-perde-montaj', perdeMontaj);
ord.stockDeducted = true;
}
​function saveWorkshopPinSetting() {
const val = sanitizeText(document.getElementById('settingWorkshopPin')?.value || '');
appSettings.workshopPin = val;
StorageManager.save(appSettings);
showToast(val ? 'Usta / Atölye PIN kodu kaydedildi.' : 'Usta PIN devre dışı bırakıldı.', 'success');
}
​function applyBulkPriceAdjustment() {
const target = document.getElementById('bulkPriceTarget')?.value;
const pct = parseFloat(document.getElementById('bulkPricePercent')?.value);
if (isNaN(pct) || pct === 0) return showToast('Geçerli bir yüzde (%) giriniz.', 'warning');
const factor = 1 + (pct / 100);
openConfirmDialog({
title: 'Toplu Fiyat Güncelleme',
message: Seçilen gruptaki tüm fiyatlar %${pct} oranında güncellensin mi?,
okText: 'Uygula',
onConfirm: () => {
if (target === 'sineklik') {
appSettings.montajPrice = roundMoney(appSettings.montajPrice * factor);
appSettings.perakendePrice = roundMoney(appSettings.perakendePrice * factor);
} else if (target === 'curtain' && appSettings.curtainConfig?.fabrics) {
appSettings.curtainConfig.fabrics.forEach(f => { f.m2Cost = roundMoney(safeNumber(f.m2Cost, 0) * factor); });
} else if (target === 'accessories' && appSettings.productGroups) {
appSettings.productGroups.forEach(g => toSafeArray(g.accessories).forEach(a => { a.cost = roundMoney(safeNumber(a.cost, 0) * factor); }));
}
if (!Array.isArray(appSettings.priceHistory)) appSettings.priceHistory = [];
appSettings.priceHistory.unshift({ date: new Date().toLocaleString('tr-TR'), target, pct });
appSettings.priceHistory = appSettings.priceHistory.slice(0, 20);
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
refreshAllUI();
showToast(Fiyatlar %${pct} güncellendi., 'success');
}
});
}
function renderPriceHistoryList() {
const el = document.getElementById('priceHistoryList'); if (!el) return;
const list = toSafeArray(appSettings.priceHistory);
el.innerHTML = list.length ? list.map(h => <div>• <b>${escapeHTML(h.date)}</b> — ${escapeHTML(h.target)} (%${h.pct > 0 ? '+' + h.pct : h.pct})</div>).join('') : 'Henüz toplu fiyat değişikliği yapılmadı.';
}
​function printCustomerQuoteA4(orderId) {
const o = toSafeArray(appSettings.cart).find(x => x.id === orderId) || toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (!o) return;
const fin = computeOrderFinancials(o);
document.getElementById('printContainerZebra').innerHTML = '';
document.getElementById('printContainerA5Receipt').innerHTML = '';
document.getElementById('printContainerA4').innerHTML = <div class="a4-print-container" style="padding:10mm; font-family:Inter,Arial,sans-serif; color:#0f172a;"> <div style="display:flex; justify-content:space-between; border-bottom:2.5px solid #0f766e; padding-bottom:10px; margin-bottom:14px;"> <div> <div style="font-size:17pt; font-weight:900; color:#0f766e;">FİX HOUSE — MÜŞTERİ TEKLİF FORMU</div> <div style="font-size:8.5pt; color:#475569; margin-top:3px;">Teklif No: <b>#${escapeHTML(o.id)}</b> • Tarih: <b>${escapeHTML(o.date || '')}</b> • Geçerlilik: 7 Gün</div> </div> <div style="text-align:right; font-size:8.5pt;"> <div style="font-size:11pt; font-weight:900;">${escapeHTML(o.customerName)}</div> <div>Tel: <b>${escapeHTML(o.customerPhone || '-')}</b></div> <div style="color:#475569;">${escapeHTML(o.customerAddress || '')}</div> </div> </div> <table class="print-table" style="width:100%; border-collapse:collapse; font-size:8.5pt; margin-bottom:12px;"> <thead><tr style="background:#f1f5f9;"><th>#</th><th>Adet</th><th>Ürün</th><th>Renk</th><th>Ölçü (EN × BOY)</th><th>Açıklama</th><th style="text-align:right;">Tutar</th></tr></thead> <tbody>${toSafeArray(o.items).map((it, idx) => <tr><td>{idx+1}</td><td style="font-weight:900;">{it.qty}</td><td style="font-weight:bold;">{escapeHTML((it.fabricName || it.pType || '').toUpperCase())}</td><td>{escapeHTML(it.color || '-')}</td><td style="font-weight:900;">{it.en} × ${it.boy} cm</td><td style="text-align:left;">${escapeHTML(it.note || '-')}</td><td style="text-align:right; font-weight:900;">{escapeHTML(it.price || '0.00 ₺')}</td></tr>).join('')}</tbody> </table> <div style="display:flex; justify-content:space-between; align-items:flex-end; margin-top:16px;"> <div style="font-size:8pt; color:#475569; max-width:340px;"><b>Fix House İletişim:</b> 0533 443 32 23<br>Ölçüler yerinde teyit edilerek üretilir.</div> <table style="width:240px; font-size:9pt; border-collapse:collapse; text-align:right;"> <tr style="background:#f1f5f9;"><td style="padding:6px; border:1px solid #334155; font-weight:900;">TEKLİF TOPLAMI:</td><td style="padding:6px; border:1px solid #334155; font-weight:900; color:#0f766e; font-size:11pt;">${fin.netPayable.toFixed(2)} ₺</td></tr> </table> </div> </div>;
window.print();
}
​function publishOrderPublicStatus(o) {
try {
if (!o || !o.id || !window.firebase || !firebase.apps.length) return;
const user = firebase.auth ? firebase.auth().currentUser : null;
if (user && user.isAnonymous) return;
const initials = String(o.customerName || 'Müşteri').split(/\s+/).map(w => w[0] ? w[0] + '***' : '').join(' ').trim();
firebase.database().ref('publicPricing/orderStatus/' + o.id).set({
id: o.id, status: o.archiveStatus || 'Üretimde', customer: initials, date: o.date || '', updatedAtMs: Date.now()
}).catch(() => {});
} catch (e) {}
}
​function copyOrderTrackingLink(orderId) {
const url = ${location.origin}${location.pathname}?takip=${encodeURIComponent(orderId)};
const ord = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId) || toSafeArray(appSettings.cart).find(x => x.id === orderId);
if (ord) publishOrderPublicStatus(ord);
const showLinkModal = () => openPromptDialog({
title: 'Müşteri Sipariş Takip Linki',
message: 'Aşağıdaki bağlantıyı kopyalayıp müşterinizle paylaşabilirsiniz:',
defaultValue: url,
okText: 'Kapat'
});
if (navigator.clipboard && navigator.clipboard.writeText) {
navigator.clipboard.writeText(url).then(() => showToast('Takip linki kopyalandı!', 'success')).catch(showLinkModal);
} else { showLinkModal(); }
}
​function closeOrderTrackingOverlay() {
document.getElementById('orderTrackingOverlay')?.classList.add('hidden');
try { history.replaceState({}, '', location.pathname); } catch (e) {}
}
​function renderTrackingSteps(orderId, statusText, custInfo) {
const ov = document.getElementById('orderTrackingOverlay');
if (!ov) return;
document.getElementById('trackOrderIdTitle').innerText = #${orderId};
document.getElementById('trackCustomerInfo').innerText = custInfo || 'Sipariş durumu canlı olarak güncellenmektedir.';
const steps = ['Sipariş Alındı', 'Üretimde', 'Montaja Hazır', 'Teslim Edildi'];
const idx = Math.max(0, steps.indexOf(statusText));
document.getElementById('trackStepsContainer').innerHTML = steps.map((s, i) => {
const done = i <= idx;
return <div class="flex items-center gap-3 p-3 rounded-xl border ${done ? 'bg-emerald-50 border-emerald-200 text-emerald-900' : 'bg-slate-50 border-slate-200 text-slate-400'}"> <span class="w-7 h-7 rounded-full flex items-center justify-center text-xs font-black ${done ? 'bg-emerald-600 text-white' : 'bg-slate-200 text-slate-500'}">${done ? '✓' : i+1}</span> <span class="font-bold text-xs">${s}</span> </div>;
}).join('');
ov.classList.remove('hidden');
}
​(function checkTrackingParamOnLoad() {
const params = new URLSearchParams(location.search);
const tId = params.get('takip');
if (!tId) return;
setTimeout(() => {
const localArch = toSafeArray(appSettings.productionArchive).find(x => x.id === tId);
const localCart = toSafeArray(appSettings.cart).find(x => x.id === tId);
if (localArch) return renderTrackingSteps(tId, localArch.archiveStatus || 'Üretimde', ${localArch.date} • Kayıtlı Sipariş);
if (localCart) return renderTrackingSteps(tId, 'Sipariş Alındı', ${localCart.date} • Onay / Üretim Sırasında);
if (window.firebase && firebase.apps.length) {
firebase.database().ref('publicPricing/orderStatus/' + tId).once('value').then(snap => {
const val = snap.val();
if (val) renderTrackingSteps(tId, val.status || 'Üretimde', ${val.customer || ''} • ${val.date || ''});
else renderTrackingSteps(tId, 'Sipariş Alındı', 'Sipariş kaydı hazırlanıyor.');
}).catch(() => renderTrackingSteps(tId, 'Sipariş Alındı', 'Bulut bağlantısı bekleniyor.'));
} else {
renderTrackingSteps(tId, 'Sipariş Alındı', 'Sipariş takip ekranı');
}
}, 600);
})();
​// GÖRSEL SIKIŞTIRMA & ÜRÜN / KUMAŞ GÖRSEL YÖNETİMİ (SADECE MÜŞTERİ PORTALI İÇİN)
function compressImageFile(file, maxDim = 360, quality = 0.72) {
return new Promise((resolve, reject) => {
const reader = new FileReader();
reader.onload = ev => {
const img = new Image();
img.onload = () => {
const scale = Math.min(1, maxDim / Math.max(img.width, img.height));
const w = Math.max(1, Math.round(img.width * scale));
const h = Math.max(1, Math.round(img.height * scale));
const canvas = document.createElement('canvas');
canvas.width = w; canvas.height = h;
canvas.getContext('2d').drawImage(img, 0, 0, w, h);
resolve(canvas.toDataURL('image/jpeg', quality));
};
img.onerror = reject;
img.src = ev.target.result;
};
reader.onerror = reject;
reader.readAsDataURL(file);
});
}
​async function uploadProductImage(key, input) {
const file = input?.files?.[0]; if (!file) return;
try {
const dataUrl = await compressImageFile(file);
if (!appSettings.productImages) appSettings.productImages = { plise: '', menteseli: '' };
appSettings.productImages[key] = dataUrl;
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
applyCustomerAndSecretarySettingsToUI();
showToast('Ürün görseli kaydedildi (Müşteri ekranında görünecek).', 'success');
} catch (e) { showToast('Görsel yüklenemedi.', 'error'); }
}
function removeProductImage(key) {
if (!appSettings.productImages) return;
appSettings.productImages[key] = '';
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
applyCustomerAndSecretarySettingsToUI();
showToast('Görsel kaldırıldı.', 'info');
}
​async function uploadCurtainFabricImage(idx, input) {
const file = input?.files?.[0]; if (!file) return;
const cfg = getCurtainCfg();
if (!cfg.fabrics?.[idx]) return;
try {
const dataUrl = await compressImageFile(file);
cfg.fabrics[idx].imageData = dataUrl;
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
renderCurtainSettingsUI();
showToast(${cfg.fabrics[idx].name} görseli kaydedildi., 'success');
} catch (e) { showToast('Kumaş görseli yüklenemedi.', 'error'); }
}
function removeCurtainFabricImage(idx) {
const cfg = getCurtainCfg();
if (!cfg.fabrics?.[idx]) return;
cfg.fabrics[idx].imageData = '';
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
renderCurtainSettingsUI();
showToast('Kumaş görseli kaldırıldı.', 'info');
}
​async function uploadCurtainProfileImage(idx, input) {
const file = input?.files?.[0]; if (!file) return;
const cfg = getCurtainCfg();
const col = cfg.colors?.[idx]; if (!col) return;
try {
const dataUrl = await compressImageFile(file);
if (!cfg.colorImages || typeof cfg.colorImages !== 'object') cfg.colorImages = {};
cfg.colorImages[col] = dataUrl;
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
renderCurtainSettingsUI();
showToast(${col} profil görseli kaydedildi (Müşteri ekranında görünecek)., 'success');
} catch (e) { showToast('Profil görseli yüklenemedi.', 'error'); }
}
function removeCurtainProfileImage(idx) {
const cfg = getCurtainCfg();
const col = cfg.colors?.[idx]; if (!col || !cfg.colorImages) return;
delete cfg.colorImages[col];
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
renderCurtainSettingsUI();
showToast(${col} profil görseli kaldırıldı., 'info');
}
async function uploadSineklikProfileImage(colorKey, input) {
const file = input?.files?.[0]; if (!file) return;
try {
const dataUrl = await compressImageFile(file);
if (!appSettings.sineklikProfileImages || typeof appSettings.sineklikProfileImages !== 'object') {
appSettings.sineklikProfileImages = { Beyaz: '', Antrasit: '', Kahverengi: '' };
}
appSettings.sineklikProfileImages[colorKey] = dataUrl;
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
applyCustomerAndSecretarySettingsToUI();
showToast(${colorKey} sineklik profil görseli kaydedildi., 'success');
} catch (e) { showToast('Profil görseli yüklenemedi.', 'error'); }
}
function removeSineklikProfileImage(colorKey) {
if (!appSettings.sineklikProfileImages) return;
appSettings.sineklikProfileImages[colorKey] = '';
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
applyCustomerAndSecretarySettingsToUI();
showToast(${colorKey} sineklik profil görseli kaldırıldı., 'info');
}
​function applyCustomerAndSecretarySettingsToUI() {
const sM2 = document.getElementById('settingCustSineklikM2');
const cMult = document.getElementById('settingCustCurtainMult');
if (sM2) sM2.value = safeNumber(appSettings.customerSineklikM2Price, safeNumber(appSettings.perakendePrice, 280));
if (cMult) cMult.value = safeNumber(appSettings.customerCurtainM2Multiplier, 0) || '';
const pPrev = document.getElementById('custImgPlisePreview');
const mPrev = document.getElementById('custImgMenteseliPreview');
const imgs = appSettings.productImages || {};
if (pPrev) pPrev.innerHTML = imgs.plise ? <img src="${imgs.plise}" class="h-full w-full object-cover"> : 'Görsel Yok';
if (mPrev) mPrev.innerHTML = imgs.menteseli ? <img src="${imgs.menteseli}" class="h-full w-full object-cover"> : 'Görsel Yok';
const sinP = appSettings.sineklikProfileImages || {};
['Beyaz', 'Antrasit', 'Kahverengi'].forEach(c => {
const el = document.getElementById(custImgSinProf_${c});
if (el) el.innerHTML = sinP[c] ? <img src="${sinP[c]}" class="h-full w-full object-cover"> : 'Görsel Yok';
});
​const gr = document.getElementById('settingGoogleReviewUrl');
const sg = document.getElementById('settingSecretaryGreeting');
const ww = document.getElementById('settingWhatsappWebhookUrl');
if (gr) gr.value = appSettings.googleReviewUrl || '';
if (sg) sg.value = appSettings.secretaryGreeting || '';
if (ww) ww.value = appSettings.whatsappWebhookUrl || '';
}
​function saveCustomerPortalSettings() {
appSettings.customerSineklikM2Price = Math.max(1, safeNumber(document.getElementById('settingCustSineklikM2')?.value, 280));
appSettings.customerCurtainM2Multiplier = Math.max(0, safeNumber(document.getElementById('settingCustCurtainMult')?.value, 0));
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
showToast('Müşteri ön bilgi fiyatları ve görselleri kaydedildi.', 'success');
}
​function saveSecretarySettings() {
appSettings.googleReviewUrl = sanitizeText(document.getElementById('settingGoogleReviewUrl')?.value || '');
appSettings.secretaryGreeting = sanitizeText(document.getElementById('settingSecretaryGreeting')?.value || '');
appSettings.whatsappWebhookUrl = sanitizeText(document.getElementById('settingWhatsappWebhookUrl')?.value || '');
StorageManager.save(appSettings);
showToast('AI Sekreter ve Google yorum ayarları kaydedildi.', 'success');
}
​// MÜŞTERİ SİPARİŞ & ÖN BİLGİ PORTALI (SİNEKLİK + PLİSE PERDE + GÖRSELLER)
let activeCustReqTab = 'sineklik';
function openCustomerRequestPortal(tab = 'sineklik') {
logAccessEvent('Müşteri Ön Bilgi Portalı');
document.getElementById('customerRequestOverlay')?.classList.remove('hidden');
switchCustReqTab(tab);
const sC = document.getElementById('custReqSineklikRows');
if (sC && !sC.children.length) addCustReqSineklikRow();
const cC = document.getElementById('custReqCurtainRows');
if (cC && !cC.children.length) addCustReqCurtainRow();
recalcCustReqEstimate();
}
function closeCustomerRequestPortal() {
document.getElementById('customerRequestOverlay')?.classList.add('hidden');
}
function switchCustReqTab(tab) {
activeCustReqTab = tab === 'curtain' ? 'curtain' : 'sineklik';
document.getElementById('custReqPaneSineklik')?.classList.toggle('hidden', activeCustReqTab !== 'sineklik');
document.getElementById('custReqPaneCurtain')?.classList.toggle('hidden', activeCustReqTab !== 'curtain');
const bS = document.getElementById('custReqTabBtnSineklik'), bC = document.getElementById('custReqTabBtnCurtain');
if (bS) bS.className = activeCustReqTab === 'sineklik' ? 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-amber-500 text-white shadow-sm' : 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-petrol-900 text-petrol-200 hover:bg-petrol-800';
if (bC) bC.className = activeCustReqTab === 'curtain' ? 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-violet-600 text-white shadow-sm' : 'px-4 py-2 rounded-xl text-xs font-extrabold transition flex items-center gap-2 bg-petrol-900 text-petrol-200 hover:bg-petrol-800';
recalcCustReqEstimate();
}
​function addCustReqSineklikRow() {
const c = document.getElementById('custReqSineklikRows'); if (!c) return;
const d = document.createElement('div');
d.className = 'bg-slate-50 border border-slate-200 rounded-2xl p-3.5 space-y-3 text-xs';
d.innerHTML =  <div class="grid grid-cols-2 sm:grid-cols-6 gap-2.5 items-end"> <div class="col-span-2 sm:col-span-1"><label class="block text-[10px] font-bold text-slate-500 mb-1">Ürün Tipi</label><select onchange="updateCustReqSinImg(this); recalcCustReqEstimate();" class="crs-type w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold"><option value="plise">Plise Sineklik</option><option value="menteseli">Menteşeli Sineklik</option></select></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Ölçü Tipi</label><select class="crs-mtype w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold"><option value="dis">Dış Ölçü</option><option value="ic">İç Ölçü</option></select></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Renk</label><select onchange="updateCustReqSinImg(this)" class="crs-color w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold"><option value="Beyaz">Beyaz</option><option value="Antrasit">Antrasit</option><option value="Kahverengi">Kahverengi</option></select></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">En (cm)</label><input type="number" value="100" min="20" oninput="recalcCustReqEstimate()" class="crs-en w-full border border-slate-200 bg-white rounded-xl px-2 py-2 font-black text-center"></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Boy (cm)</label><input type="number" value="140" min="20" oninput="recalcCustReqEstimate()" class="crs-boy w-full border border-slate-200 bg-white rounded-xl px-2 py-2 font-black text-center"></div> <div class="flex gap-1.5 items-end"> <div class="flex-1"><label class="block text-[10px] font-bold text-slate-500 mb-1">Adet</label><input type="number" value="1" min="1" oninput="recalcCustReqEstimate()" class="crs-qty w-full border border-slate-200 bg-white rounded-xl px-2 py-2 font-black text-center"></div> <button type="button" onclick="this.closest('.bg-slate-50').remove(); recalcCustReqEstimate();" class="bg-rose-50 hover:bg-rose-100 text-rose-600 px-2.5 py-2 rounded-xl font-bold"><i class="fa-solid fa-trash"></i></button> </div> </div> <div class="crs-img-box hidden flex items-center gap-3 bg-white p-2.5 rounded-xl border border-slate-200"></div>;
c.appendChild(d);
updateCustReqSinImg(d.querySelector('.crs-type'));
recalcCustReqEstimate();
}
function updateCustReqSinImg(sel) {
const card = sel?.closest('.bg-slate-50');
const box = card?.querySelector('.crs-img-box');
if (!box) return;
const pType = card.querySelector('.crs-type')?.value || 'plise';
const pCol = card.querySelector('.crs-color')?.value || 'Beyaz';
const imgs = appSettings.productImages || {};
const profImgs = appSettings.sineklikProfileImages || {};
const imgSrc = imgs[pType] || '';
const profSrc = profImgs[pCol] || '';
const parts = [];
if (imgSrc) parts.push(<div class="flex items-center gap-2.5"><img src="${imgSrc}" class="w-16 h-16 rounded-lg object-cover border border-slate-200"><div class="text-[11px]"><b class="text-petrol-950 block">${pType === 'plise' ? 'Plise Sineklik' : 'Menteşeli Sineklik'}</b><span class="text-slate-500">Model görseli</span></div></div>);
if (profSrc) parts.push(<div class="flex items-center gap-2.5"><img src="${profSrc}" class="w-16 h-16 rounded-lg object-cover border border-slate-200"><div class="text-[11px]"><b class="text-petrol-950 block">${escapeHTML(pCol)} Profil</b><span class="text-slate-500">Profil renk görseli</span></div></div>);
if (parts.length) {
box.innerHTML = <div class="flex flex-wrap gap-4 items-center">${parts.join('')}</div>;
box.classList.remove('hidden');
} else { box.classList.add('hidden'); }
}
​function addCustReqCurtainRow() {
const c = document.getElementById('custReqCurtainRows'); if (!c) return;
const cfg = getCurtainCfg();
const fabOpts = toSafeArray(cfg.fabrics).map((f, i) => <option value="${i}">${escapeHTML(f.name)}</option>).join('');
const colOpts = toSafeArray(cfg.colors).map(col => <option value="${escapeHTML(col)}">${escapeHTML(col)}</option>).join('');
const mntOpts = toSafeArray(cfg.mountTypes).map((m, i) => <option value="${i}">${escapeHTML(m.name)}</option>).join('');
const mechOpts = toSafeArray(cfg.mechanisms).map((m, i) => <option value="${i}">${escapeHTML(m.name)}</option>).join('');
const d = document.createElement('div');
d.className = 'bg-slate-50 border border-slate-200 rounded-2xl p-3.5 space-y-3 text-xs';
d.innerHTML =  <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5"> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Kumaş</label><select onchange="onCustReqCurtainFabricChange(this)" class="crc-fab w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold">${fabOpts}</select></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Kumaş Rengi</label><select onchange="updateCustReqCurtainImg(this)" class="crc-fcol w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold"></select></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Kasa Rengi</label><select onchange="updateCustReqCurtainImg(this)" class="crc-color w-full border border-slate-200 bg-white rounded-xl px-2.5 py-2 font-bold">${colOpts}</select></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Montaj / Mekanizma</label><div class="grid grid-cols-2 gap-1"><select onchange="recalcCustReqEstimate()" class="crc-mount border border-slate-200 bg-white rounded-xl px-1.5 py-2 font-bold text-[11px]">${mntOpts}</select><select onchange="recalcCustReqEstimate()" class="crc-mech border border-slate-200 bg-white rounded-xl px-1.5 py-2 font-bold text-[11px]">${mechOpts}</select></div></div> </div> <div class="grid grid-cols-3 sm:grid-cols-4 gap-2.5 items-end"> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">En (cm)</label><input type="number" value="80" min="20" oninput="recalcCustReqEstimate()" class="crc-en w-full border border-slate-200 bg-white rounded-xl px-2 py-2 font-black text-center"></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Boy (cm)</label><input type="number" value="120" min="20" oninput="recalcCustReqEstimate()" class="crc-boy w-full border border-slate-200 bg-white rounded-xl px-2 py-2 font-black text-center"></div> <div><label class="block text-[10px] font-bold text-slate-500 mb-1">Adet</label><input type="number" value="1" min="1" oninput="recalcCustReqEstimate()" class="crc-qty w-full border border-slate-200 bg-white rounded-xl px-2 py-2 font-black text-center"></div> <button type="button" onclick="this.closest('.bg-slate-50').remove(); recalcCustReqEstimate();" class="bg-rose-50 hover:bg-rose-100 text-rose-600 py-2 rounded-xl font-bold"><i class="fa-solid fa-trash mr-1"></i>Sil</button> </div> <div class="crc-img-box hidden flex items-center gap-3 bg-white p-2.5 rounded-xl border border-violet-200"></div>;
c.appendChild(d);
onCustReqCurtainFabricChange(d.querySelector('.crc-fab'));
}
function updateCustReqCurtainImg(el) {
const card = el?.closest('.bg-slate-50'); if (!card) return;
const cfg = getCurtainCfg();
const fab = cfg.fabrics?.[parseInt(card.querySelector('.crc-fab')?.value) || 0];
const colVal = card.querySelector('.crc-fcol')?.value || '';
const profColVal = card.querySelector('.crc-color')?.value || '';
const box = card.querySelector('.crc-img-box');
if (!box) return;
const imgSrc = (fab?.colorImages && fab.colorImages[colVal]) ? fab.colorImages[colVal] : (fab?.imageData || '');
const profImgSrc = (cfg.colorImages && cfg.colorImages[profColVal]) ? cfg.colorImages[profColVal] : '';
const parts = [];
if (imgSrc) parts.push(<div class="flex items-center gap-2.5"><img src="${imgSrc}" class="w-16 h-16 rounded-lg object-cover border border-violet-200"><div class="text-[11px]"><b class="text-violet-950 block">${escapeHTML(fab?.name || '')} — ${escapeHTML(colVal)}</b><span class="text-slate-500">Kumaş &amp; renk görseli</span></div></div>);
if (profImgSrc) parts.push(<div class="flex items-center gap-2.5"><img src="${profImgSrc}" class="w-16 h-16 rounded-lg object-cover border border-violet-200"><div class="text-[11px]"><b class="text-violet-950 block">${escapeHTML(profColVal)} Kasa</b><span class="text-slate-500">Plise perde profil görseli</span></div></div>);
if (parts.length) {
box.innerHTML = <div class="flex flex-wrap gap-4 items-center">${parts.join('')}</div>;
box.classList.remove('hidden');
} else { box.classList.add('hidden'); }
}
function onCustReqCurtainFabricChange(sel) {
const card = sel?.closest('.bg-slate-50'); if (!card) return;
const cfg = getCurtainCfg();
const fab = cfg.fabrics?.[parseInt(sel.value) || 0];
const fcol = card.querySelector('.crc-fcol');
if (fcol && fab) fcol.innerHTML = toSafeArray(fab.colors).map(x => <option value="${escapeHTML(x)}">${escapeHTML(x)}</option>).join('');
updateCustReqCurtainImg(sel);
recalcCustReqEstimate();
}
​function recalcCustReqEstimate() {
let total = 0;
const mPrice = safeNumber(appSettings.customerSineklikM2Price, safeNumber(appSettings.perakendePrice, 280));
const minM2 = safeNumber(appSettings.minM2, 1.0);
if (activeCustReqTab === 'sineklik') {
document.querySelectorAll('#custReqSineklikRows > div').forEach(r => {
const en = safeNumber(r.querySelector('.crs-en')?.value, 0);
const boy = safeNumber(r.querySelector('.crs-boy')?.value, 0);
const q = Math.max(1, parseInt(r.querySelector('.crs-qty')?.value) || 1);
if (en > 0 && boy > 0) total += Math.max((en * boy) / 10000, minM2) * q * mPrice;
});
} else {
const cfg = getCurtainCfg();
const mult = safeNumber(appSettings.customerCurtainM2Multiplier, 0) || safeNumber(cfg.retailMultiplier, 3);
document.querySelectorAll('#custReqCurtainRows > div').forEach(r => {
const fab = cfg.fabrics?.[parseInt(r.querySelector('.crc-fab')?.value) || 0];
const mnt = cfg.mountTypes?.[parseInt(r.querySelector('.crc-mount')?.value) || 0];
const mech = cfg.mechanisms?.[parseInt(r.querySelector('.crc-mech')?.value) || 0];
const en = safeNumber(r.querySelector('.crc-en')?.value, 0);
const boy = safeNumber(r.querySelector('.crc-boy')?.value, 0);
const q = Math.max(1, parseInt(r.querySelector('.crc-qty')?.value) || 1);
if (en > 0 && boy > 0 && fab) {
const m2 = Math.max((en * boy) / 10000, minM2) * q;
const unitCost = (safeNumber(fab.m2Cost, 200) + safeNumber(cfg.fixedM2Cost, 120)) * m2 + (safeNumber(mnt?.extraCost, 0) + safeNumber(mech?.extraCost, 0)) * q;
total += unitCost * mult;
}
});
}
const el = document.getElementById('custReqEstimateRange');
if (el) el.innerText = ${roundMoney(total).toLocaleString('tr-TR', { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ₺;
}
​function submitCustomerRequest() {
const name = sanitizeText(document.getElementById('custReqName')?.value || '');
const phone = sanitizePhone(document.getElementById('custReqPhone')?.value || '');
const addr = sanitizeText(document.getElementById('custReqAddress')?.value || 'Web Müşteri Talebi');
if (!name || !phone) return showToast('Lütfen adınızı ve telefon numaranızı giriniz.', 'warning');
const items = []; let total = 0;
const mPrice = safeNumber(appSettings.customerSineklikM2Price, safeNumber(appSettings.perakendePrice, 280));
const minM2 = safeNumber(appSettings.minM2, 1.0);
if (activeCustReqTab === 'sineklik') {
document.querySelectorAll('#custReqSineklikRows > div').forEach((r, idx) => {
const pType = r.querySelector('.crs-type')?.value || 'plise';
const mType = r.querySelector('.crs-mtype')?.value || 'dis';
const color = r.querySelector('.crs-color')?.value || 'Antrasit';
const en = safeNumber(r.querySelector('.crs-en')?.value, 0), boy = safeNumber(r.querySelector('.crs-boy')?.value, 0), qty = Math.max(1, parseInt(r.querySelector('.crs-qty')?.value) || 1);
if (en > 0 && boy > 0) {
const m2 = Math.max((en * boy) / 10000, minM2) * qty;
const priceVal = roundMoney(m2 * mPrice);
total += priceVal;
items.push({ seq: idx + 1, qty, pType, mType, color, en, boy, note: 'Müşteri Ön Sipariş', tac: '-', dikme: '-', kanat: '-', tul: '-', ip: '-', m2: m2.toFixed(2), price: ${priceVal.toFixed(2)} ₺, customAccessories: [] });
}
});
} else {
const cfg = getCurtainCfg();
const mult = safeNumber(appSettings.customerCurtainM2Multiplier, 0) || safeNumber(cfg.retailMultiplier, 3);
document.querySelectorAll('#custReqCurtainRows > div').forEach((r, idx) => {
const fab = cfg.fabrics?.[parseInt(r.querySelector('.crc-fab')?.value) || 0];
const fcol = r.querySelector('.crc-fcol')?.value || '';
const color = r.querySelector('.crc-color')?.value || 'Beyaz';
const mnt = cfg.mountTypes?.[parseInt(r.querySelector('.crc-mount')?.value) || 0];
const mech = cfg.mechanisms?.[parseInt(r.querySelector('.crc-mech')?.value) || 0];
const en = safeNumber(r.querySelector('.crc-en')?.value, 0), boy = safeNumber(r.querySelector('.crc-boy')?.value, 0), qty = Math.max(1, parseInt(r.querySelector('.crc-qty')?.value) || 1);
if (en > 0 && boy > 0 && fab) {
const m2 = Math.max((en * boy) / 10000, minM2) * qty;
const priceVal = roundMoney(((safeNumber(fab.m2Cost, 200) + safeNumber(cfg.fixedM2Cost, 120)) * m2 + (safeNumber(mnt?.extraCost, 0) + safeNumber(mech?.extraCost, 0)) * qty) * mult);
total += priceVal;
items.push({ seq: idx + 1, qty, pType: 'plise-perde', fabricName: fab.name, fabricCode: fcol, color, mountType: mnt?.name || '', mechType: mech?.name || '', en, boy, note: Kumaş:${fcol}, tac: '-', dikme: '-', kanat: '-', tul: '-', ip: '-', m2: m2.toFixed(2), price: ${priceVal.toFixed(2)} ₺, customAccessories: [] });
}
});
}
if (!items.length) return showToast('En az bir ölçü satırı giriniz.', 'warning');
const reqOrder = {
id: 'REQ-' + String(Date.now()).slice(-6),
date: new Date().toLocaleDateString('tr-TR'),
customerName: name, customerPhone: phone, customerAddress: addr, locationUrl: normalizeLocationUrl(document.getElementById('custReqLocationUrl')?.value || ''),
tariff: activeCustReqTab === 'sineklik' ? 'perakende' : 'plise-perde', kdvStatus: 'haric', extraLabor: 0, discountRate: 0, deposit: 0,
totalAmount: roundMoney(total), items,
isCustomerRequest: true, source: 'customer_web', createdAtMs: Date.now(), updatedAtMs: Date.now()
};
if (window.firebase && firebase.apps.length) {
firebase.database().ref('dealerOrders/' + reqOrder.id).set(JSON.parse(JSON.stringify(reqOrder))).catch(() => {});
} else {
if (!Array.isArray(appSettings.cart)) appSettings.cart = [];
appSettings.cart.unshift(reqOrder);
StorageManager.save(appSettings);
}
closeCustomerRequestPortal();
showToast(Talebiniz (#${reqOrder.id}) alındı! En kısa sürede sizinle iletişime geçeceğiz., 'success');
}
​// AI SEKRETER & GOOGLE YORUM MERKEZİ
function sendSecretaryWa(phoneRaw, messageText, onSentDone) {
const digits = String(phoneRaw || '').replace(/\D/g, '');
const waPhone = digits.startsWith('90') ? digits : (digits.startsWith('0') ? '9' + digits : '90' + digits);
const sig = appSettings.secretaryGreeting ? `
​{appSettings.secretaryGreeting}` : '';
const fullMsg = messageText + sig;
if (appSettings.whatsappWebhookUrl) {
fetch(appSettings.whatsappWebhookUrl, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ phone: waPhone, message: fullMsg }) }).catch(() => {});
}
window.open(`https://wa.me/{waPhone}?text=${encodeURIComponent(fullMsg)}`, '_blank');
if (typeof onSentDone === 'function') onSentDone();
}
​function markReviewSent(orderId) {
const o = toSafeArray(appSettings.productionArchive).find(x => x.id === orderId);
if (o) { o.reviewSent = true; StorageManager.save(appSettings); renderSecretaryUI(); }
}
​function openGoogleThankYouGenerator(custName) {
const msg = Değerli ${custName}, Fix House hakkındaki güzel yorumunuz ve puanınız için çok teşekkür ederiz! Her zaman yanınızdayız. İyi günlerde kullanmanızı dileriz.;
openPromptDialog({
title: 'Google Yorum Teşekkür Yanıtı',
message: 'Aşağıdaki teşekkür mesajını kopyalayıp Google yorumuna yanıt olarak yapıştırabilirsiniz:',
defaultValue: msg,
okText: 'Kapat'
});
}
​function normalizeLocationUrl(raw) {
const val = sanitizeText(raw || '');
if (!val) return '';
if (/^https?:///i.test(val)) return val;
const m = val.match(/(-?\d{1,3}.\d+)\s*,\s*(-?\d{1,3}.\d+)/);
if (m) return https://maps.google.com/?q=${m[1]},${m[2]};
return https://maps.google.com/?q=${encodeURIComponent(val)};
}
function captureOrderLocation(mode) {
const targetId = mode === 'curtain' ? 'curtLocationUrl' : 'orderLocationUrl';
const inp = document.getElementById(targetId);
if (!navigator.geolocation) return showToast('Tarayıcı konum servisini desteklemiyor, WhatsApp linkini yapıştırabilirsiniz.', 'warning');
showToast('Konum alınıyor...', 'info');
navigator.geolocation.getCurrentPosition(pos => {
const url = https://maps.google.com/?q=${pos.coords.latitude.toFixed(6)},${pos.coords.longitude.toFixed(6)};
if (inp) inp.value = url;
if (mode === 'order') debouncedSaveFormDraft();
showToast('Konum linki siparişe eklendi!', 'success');
}, () => showToast('Konum izni alınamadı. Müşterinin WhatsApp konum linkini yapıştırabilirsiniz.', 'warning'), { enableHighAccuracy: true, timeout: 8000 });
}
function captureCustomerPortalLocation() {
const inp = document.getElementById('custReqLocationUrl');
if (!navigator.geolocation) return showToast('Tarayıcınız konum desteklemiyor.', 'warning');
showToast('Konumunuz alınıyor...', 'info');
navigator.geolocation.getCurrentPosition(pos => {
const url = https://maps.google.com/?q=${pos.coords.latitude.toFixed(6)},${pos.coords.longitude.toFixed(6)};
if (inp) inp.value = url;
showToast('Konumunuz eklendi!', 'success');
}, () => showToast('Konum izni verilmedi. Dilerseniz harita linkini yapıştırabilirsiniz.', 'warning'), { enableHighAccuracy: true, timeout: 8000 });
}
​async function trustCurrentDeviceAction(silent = false) {
const geo = await fetchClientIpInfo();
const devId = getOrCreateDeviceId();
if (!Array.isArray(appSettings.trustedDevices)) appSettings.trustedDevices = [];
const exists = appSettings.trustedDevices.some(d => d.deviceId === devId || (geo.ip && d.ip === geo.ip));
if (!exists) {
const ua = navigator.userAgent || '';
const label = /iPhone|iPad/i.test(ua) ? 'iPhone / iPad' : (/Android/i.test(ua) ? 'Android Telefon' : 'Bilgisayar');
appSettings.trustedDevices.unshift({
deviceId: devId,
ip: geo.ip || 'Cihaz Kimliği',
city: geo.city || 'Türkiye',
label,
addedAt: new Date().toLocaleString('tr-TR')
});
StorageManager.save(appSettings);
}
if (!silent) {
renderIpLogsUI();
showToast('Bu cihaz ve IP adresi güvenilir olarak kaydedildi. Artık şifre istemeyecek.', 'success');
}
}
function removeTrustedDevice(idx) {
if (!Array.isArray(appSettings.trustedDevices)) return;
appSettings.trustedDevices.splice(idx, 1);
StorageManager.save(appSettings);
renderIpLogsUI();
showToast('Güvenilir cihaz kaydı silindi.', 'info');
}
async function renderIpLogsUI() {
const curEl = document.getElementById('currentIpDisplay');
const badgeEl = document.getElementById('currentDeviceTrustBadge');
const trustListEl = document.getElementById('trustedDevicesList');
const tbody = document.getElementById('ipLogsTableBody');
const geo = await fetchClientIpInfo();
if (curEl) curEl.innerText = ${geo.ip || 'Belirlenemedi'} • ${geo.city || 'Konum Alınamadı'};
const trusted = isCurrentDeviceTrusted();
if (badgeEl) {
badgeEl.innerText = trusted ? 'Güvenilir Cihaz (Şifresiz Aktif)' : 'Kayıtlı Değil';
badgeEl.className = trusted ? 'text-[11px] font-black px-2.5 py-1 rounded-full bg-emerald-100 border border-emerald-300 text-emerald-800' : 'text-[11px] font-black px-2.5 py-1 rounded-full bg-white border border-cyan-200 text-cyan-800';
}
if (trustListEl) {
const devs = toSafeArray(appSettings.trustedDevices);
trustListEl.innerHTML = devs.length ? devs.map((d, i) =>  <div class="flex items-center justify-between gap-2 bg-white p-2.5 rounded-lg border border-slate-200"> <div><b>${escapeHTML(d.label || 'Cihaz')}</b> • <span class="font-mono text-cyan-800">${escapeHTML(d.ip || '-')}</span> • <span class="text-slate-500">${escapeHTML(d.city || '')} (${escapeHTML(d.addedAt || '')})</span></div> <button type="button" onclick="removeTrustedDevice(${i})" class="text-rose-500 hover:bg-rose-50 px-2 py-1 rounded font-bold"><i class="fa-solid fa-trash"></i></button> </div>).join('') : '<span class="text-slate-400">Henüz güvenilir cihaz/IP eklenmedi.</span>';
}
if (tbody) {
let logs = toSafeArray(appSettings.accessLogs);
if (window.firebase && firebase.apps.length) {
try {
const snap = await firebase.database().ref('accessLogs').limitToLast(80).once('value');
const val = snap.val();
if (val) logs = Object.values(val).sort((a, b) => String(b.id).localeCompare(String(a.id)));
} catch (e) {}
}
tbody.innerHTML = logs.length ? logs.map(l =>  <tr class="hover:bg-slate-50"> <td class="p-3 font-medium text-slate-600">${escapeHTML(l.ts || '-')}</td> <td class="p-3 font-mono font-bold text-petrol-900">${escapeHTML(l.ip || '-')}</td> <td class="p-3 font-bold text-cyan-800"><i class="fa-solid fa-location-dot text-cyan-600 mr-1"></i>${escapeHTML(l.city || 'Belirsiz')}</td> <td class="p-3"><span class="text-[10px] font-black px-2 py-0.5 rounded-full bg-slate-100 border border-slate-200 text-slate-700">${escapeHTML(l.type || 'ERP')}</span></td> <td class="p-3 text-slate-500">${escapeHTML(l.device || '-')}</td> </tr>).join('') : '<tr><td colspan="5" class="p-6 text-center text-slate-400 font-bold">Henüz bağlantı kaydı bulunmuyor.</td></tr>';
}
}
​function runSystemDiagnostics() {
const issues = [];
(window.__fixhouseRuntimeErrors || []).forEach(er => {
issues.push({ level: 'error', title: Kod / Çalışma Zamanı Hatası (${er.src}), detail: er.msg });
});
['sec-order', 'sec-curtain', 'sec-cart', 'sec-archive', 'sec-ledger', 'sec-expenses', 'sec-stock', 'sec-secretary', 'sec-iplogs', 'sec-settings'].forEach(id => {
if (!document.getElementById(id)) issues.push({ level: 'error', title: 'Eksik Ekran Bölümü', detail: #${id} DOM içinde bulunamadı. });
});
['printBulkA4', 'renderStockUI', 'renderSecretaryUI', 'renderIpLogsUI', 'handlePinLoginSubmit'].forEach(fn => {
if (typeof window[fn] !== 'function') issues.push({ level: 'error', title: 'Eksik Fonksiyon', detail: ${fn}() tanımlı değil. });
});
const badOrders = toSafeArray(appSettings.cart).filter(o => !toSafeArray(o.items).length || toSafeArray(o.items).some(it => safeNumber(it.en, 0) <= 0 || safeNumber(it.boy, 0) <= 0));
if (badOrders.length) issues.push({ level: 'warning', title: ${badOrders.length} Sepet Siparişinde Eksik Ölçü, detail: 'Sepette en/boy değeri 0 veya satırsız sipariş tespit edildi.' });
const critStock = toSafeArray(appSettings.stock).filter(s => safeNumber(s.qty, 0) <= safeNumber(s.minAlert, 0));
if (critStock.length) issues.push({ level: 'warning', title: ${critStock.length} Kritik Stok Kalemi, detail: critStock.map(s => s.name).slice(0, 4).join(', ') });
try {
const usedBytes = new Blob([localStorage.getItem(STORAGE_KEY) || '']).size;
const pct = Math.round((usedBytes / (5 * 1024 * 1024)) * 100);
if (pct > 75) issues.push({ level: 'warning', title: Tarayıcı Hafızası %${pct} Dolu, detail: 'Çok fazla görsel eklendiğinde yedek alıp eski kayıtları temizlemeniz önerilir.' });
} catch (e) {}
if (!appSettings.googleReviewUrl) issues.push({ level: 'info', title: 'Google Yorum Linki Boş', detail: 'Ayarlar > Sekreter & Yedek altından Google işletme değerlendirme linkinizi ekleyebilirsiniz.' });
return issues;
}
​function renderSecretaryUI() {
const cnt = document.getElementById('secretaryTasksContainer'); if (!cnt) return;
const diagBox = document.getElementById('secretaryDiagnosticsBox');
const diagIssues = runSystemDiagnostics();
if (diagBox) {
const errCount = diagIssues.filter(i => i.level === 'error').length;
const warnCount = diagIssues.filter(i => i.level === 'warning').length;
diagBox.innerHTML = <div class="bg-white rounded-2xl border ${errCount ? 'border-rose-300' : (warnCount ? 'border-amber-300' : 'border-emerald-300')} p-4 shadow-xs space-y-2.5"> <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-2"> <h3 class="text-xs font-black uppercase tracking-wide flex items-center gap-2 ${errCount ? 'text-rose-700' : (warnCount ? 'text-amber-700' : 'text-emerald-700')}"> <i class="fa-solid ${errCount ? 'fa-bug' : (warnCount ? 'fa-triangle-exclamation' : 'fa-circle-check')}"></i> AI Asistan Sistem &amp; Kod Sağlık Denetimi </h3> <span class="text-[10px] font-black px-2.5 py-0.5 rounded-full ${errCount ? 'bg-rose-100 text-rose-800' : (warnCount ? 'bg-amber-100 text-amber-800' : 'bg-emerald-100 text-emerald-800')}">${errCount} Hata • ${warnCount} Uyarı</span> </div> ${diagIssues.length ? <div class="grid grid-cols-1 md:grid-cols-2 gap-2">${diagIssues.map(d =>  <div class="p-2.5 rounded-xl border text-xs ${d.level === 'error' ? 'bg-rose-50 border-rose-200 text-rose-900' : (d.level === 'warning' ? 'bg-amber-50 border-amber-200 text-amber-900' : 'bg-slate-50 border-slate-200 text-slate-700')}"> <b class="block">${escapeHTML(d.title)}</b> <span class="text-[11px] opacity-85">${escapeHTML(d.detail)}</span> </div>).join('')}</div> : '<p class="text-xs font-bold text-emerald-700">Tüm modüller, butonlar ve veri yapıları uyumlu çalışıyor.</p>'} </div>;
}
​const reqs = toSafeArray(appSettings.cart).filter(o => o.isCustomerRequest || o.source === 'customer_web' || o.source === 'dealer_portal');
const ready = toSafeArray(appSettings.productionArchive).filter(o => o.archiveStatus === 'Montaja Hazır');
const deliveredNoReview = toSafeArray(appSettings.productionArchive).filter(o => o.archiveStatus === 'Teslim Edildi' && !o.reviewSent);
const unpaid = toSafeArray(appSettings.customers).filter(c => getCustomerLedgerTotals(c).balance > 0);
​const totalTasks = reqs.length + ready.length + deliveredNoReview.length + unpaid.length + diagIssues.filter(i => i.level === 'error').length;
const sb = document.getElementById('secretaryBadge'), msb = document.getElementById('mobSecretaryBadge');
if (sb) { sb.innerText = totalTasks; sb.classList.toggle('hidden', totalTasks === 0); }
if (msb) { msb.innerText = totalTasks; msb.classList.toggle('hidden', totalTasks === 0); }
​const reviewLink = appSettings.googleReviewUrl || 'https://g.page/fixhouse/review';
​const renderCard = (title, icon, colorCls, itemsHtml, emptyMsg) => <div class="bg-white rounded-2xl border border-slate-200 p-4 space-y-3 shadow-xs"> <h3 class="text-xs font-black uppercase tracking-wide flex items-center gap-2 border-b border-slate-100 pb-2.5 ${colorCls}"><i class="fa-solid ${icon}"></i> ${title}</h3> <div class="space-y-2 max-h-72 overflow-y-auto">${itemsHtml ||<p class="text-xs text-slate-400 py-4 text-center">${emptyMsg}</p>}</div> </div>;
​const reqHtml = reqs.map(o => <div class="p-3 bg-amber-50/70 border border-amber-200 rounded-xl flex items-center justify-between gap-2 text-xs"> <div><b class="text-petrol-950">${escapeHTML(o.customerName)}</b> <span class="font-mono text-[10px]">#${o.id}</span><div class="text-[11px] text-slate-500">${escapeHTML(o.customerPhone)} • ${roundMoney(o.totalAmount).toFixed(2)} ₺</div></div> <div class="flex gap-1.5"> ${o.locationUrl ?<a href="${escapeHTML(o.locationUrl)}" target="_blank" rel="noopener" class="bg-white border border-amber-300 text-amber-900 px-2.5 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-solid fa-map-location-dot"></i></a> : ''} <button type="button" onclick="sendSecretaryWa('${escapeHTML(o.customerPhone)}', 'Merhaba ${escapeHTML(o.customerName)}, Fix House olarak #${o.id} numaralı talebinizi aldık. Ölçü ve detayları teyit etmek için sizinle iletişime geçiyoruz.')" class="bg-emerald-600 hover:bg-emerald-700 text-white px-3 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-brands fa-whatsapp mr-1"></i>Karşıla</button> </div> </div>).join('');
​const readyHtml = ready.map(o => {
const trackUrl = ${location.origin}${location.pathname}?takip=${encodeURIComponent(o.id)};
return <div class="p-3 bg-sky-50/70 border border-sky-200 rounded-xl flex items-center justify-between gap-2 text-xs"> <div><b class="text-petrol-950">${escapeHTML(o.customerName)}</b> <span class="font-mono text-[10px]">#${o.id}</span><div class="text-[11px] text-slate-500">${o.montajDate ? 'Montaj: ' + o.montajDate + ' ' + (o.montajTime || '') : 'Montaj tarihi bekleniyor'}</div></div> <div class="flex gap-1.5"> ${o.locationUrl ? <a href="${escapeHTML(o.locationUrl)}" target="_blank" rel="noopener" class="bg-emerald-600 hover:bg-emerald-700 text-white px-2.5 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-solid fa-map-location-dot mr-1"></i>Harita</a>:<button type="button" onclick="sendSecretaryWa('${escapeHTML(o.customerPhone)}', 'Merhaba ${escapeHTML(o.customerName)}, montaj ekibimizin kolay ulaşabilmesi için WhatsApp üzerinden güncel konumunuzu paylaşabilir misiniz?')" class="bg-amber-500 hover:bg-amber-600 text-white px-2.5 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-solid fa-location-dot mr-1"></i>Konum İste</button>} <button type="button" onclick="sendSecretaryWa('${escapeHTML(o.customerPhone)}', 'Merhaba ${escapeHTML(o.customerName)}, #${o.id} numaralı siparişiniz montaja hazırdır. Canlı takip linkiniz: ${trackUrl}')" class="bg-sky-600 hover:bg-sky-700 text-white px-3 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-brands fa-whatsapp mr-1"></i>Bildir</button> </div> </div>;
}).join('');
​const unpaidHtml = unpaid.map(c => {
const bal = getCustomerLedgerTotals(c).balance;
return <div class="p-3 bg-rose-50/70 border border-rose-200 rounded-xl flex items-center justify-between gap-2 text-xs"> <div><b class="text-petrol-950">${escapeHTML(c.name)}</b><div class="text-[11px] text-rose-700 font-bold">Bakiye: ${bal.toFixed(2)} ₺ ${c.dueDate ? '• Vade: ' + c.dueDate : ''}</div></div> <button type="button" onclick="sendSecretaryWa('${escapeHTML(c.phone)}', 'Sayın ${escapeHTML(c.name)}, cari hesabınızda ${bal.toFixed(2)} ₺ bakiye bulunmaktadır. Bilgilerinize sunar, iyi çalışmalar dileriz.')" class="bg-rose-600 hover:bg-rose-700 text-white px-3 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-brands fa-whatsapp mr-1"></i>Ödeme Bilgisi</button> </div>;
}).join('');
​const reviewHtml = deliveredNoReview.map(o =>  <div class="p-3 bg-emerald-50/70 border border-emerald-200 rounded-xl flex items-center justify-between gap-2 text-xs"> <div><b class="text-petrol-950">${escapeHTML(o.customerName)}</b> <span class="font-mono text-[10px]">#${o.id}</span><div class="text-[11px] text-slate-500">Teslim Edildi • Yorum Bekliyor</div></div> <div class="flex gap-1.5"> <button type="button" onclick="sendSecretaryWa('${escapeHTML(o.customerPhone)}', 'Sayın ${escapeHTML(o.customerName)}, Fix House olarak hizmetimizden memnun kaldığınızı umarız. Bizi Google\'da değerlendirerek destek olabilirsiniz: ${reviewLink}', () => markReviewSent('${o.id}'))" class="bg-emerald-600 hover:bg-emerald-700 text-white px-2.5 py-1.5 rounded-lg font-bold whitespace-nowrap"><i class="fa-solid fa-star mr-1"></i>Yorum İste</button> <button type="button" onclick="openGoogleThankYouGenerator('${escapeHTML(o.customerName)}')" class="bg-fuchsia-100 hover:bg-fuchsia-200 text-fuchsia-800 px-2.5 py-1.5 rounded-lg font-bold whitespace-nowrap">Teşekkür</button> </div> </div>).join('');
​cnt.innerHTML =
renderCard('Gelen Müşteri & Bayi Talepleri', 'fa-inbox', 'text-amber-700', reqHtml, 'Bekleyen yeni talep yok.') +
renderCard('Montaja Hazır Siparişler & Konumlar', 'fa-truck-fast', 'text-sky-700', readyHtml, 'Montaja hazır bekleyen sipariş yok.') +
renderCard('Cari Ödeme Hatırlatmaları', 'fa-hand-holding-dollar', 'text-rose-700', unpaidHtml, 'Ödeme bekleyen cari bulunmuyor.') +
renderCard('Teslim Sonrası Google Yorum & Teşekkür', 'fa-star', 'text-emerald-700', reviewHtml, 'Google yorum linki bekleyen teslimat yok.');
}
​// AYARLAR ALT SEKMELERİ, RENK BAZLI KUMAŞ GÖRSELLERİ, KULLANICI YETKİLENDİRME & ŞİFRE DEĞİŞTİRME
function switchSettingsSubTab(tab) {
['sineklik', 'curtain', 'portal', 'users', 'system'].forEach(t => {
document.getElementById(setpane-${t})?.classList.toggle('hidden', t !== tab);
const btn = document.getElementById(settab-${t});
if (btn) {
btn.className = t === tab
? 'px-3.5 py-2 rounded-xl text-xs font-black bg-petrol-800 text-white shadow-xs transition flex items-center gap-1.5'
: 'px-3.5 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition flex items-center gap-1.5';
}
});
if (tab === 'users') renderAuthorizedUsersUI();
}
​async function uploadCurtainFabricColorImage(fabIdx, colorIdx, input) {
const file = input?.files?.[0]; if (!file) return;
const cfg = getCurtainCfg();
const fab = cfg.fabrics?.[fabIdx];
const colorName = fab?.colors?.[colorIdx];
if (!fab || !colorName) return;
try {
const dataUrl = await compressImageFile(file);
if (!fab.colorImages || typeof fab.colorImages !== 'object') fab.colorImages = {};
fab.colorImages[colorName] = dataUrl;
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
renderCurtainSettingsUI();
showToast(${fab.name} (${colorName}) görseli eklendi., 'success');
} catch (e) { showToast('Renk görseli yüklenemedi.', 'error'); }
}
​function removeCurtainFabricColorImage(fabIdx, colorIdx) {
const cfg = getCurtainCfg();
const fab = cfg.fabrics?.[fabIdx];
const colorName = fab?.colors?.[colorIdx];
if (!fab || !colorName || !fab.colorImages) return;
delete fab.colorImages[colorName];
StorageManager.save(appSettings);
if (typeof publishPublicPricing === 'function') publishPublicPricing();
renderCurtainSettingsUI();
showToast(${colorName} görseli kaldırıldı., 'info');
}
​function saveDealerPinSetting() {
const val = sanitizeText(document.getElementById('settingDealerPin')?.value || '');
if (!val) return showToast('Geçerli bir şifre giriniz.', 'warning');
appSettings.dealerPin = val;
StorageManager.save(appSettings);
document.getElementById('settingDealerPin').value = '';
showToast('Alt Bayi şifresi güncellendi.', 'success');
}
​function addAuthorizedUserAction(e) {
e.preventDefault();
if (activeSessionUser && activeSessionUser.role !== 'master') return showToast('Sadece ana yönetici kullanıcı ekleyebilir.', 'error');
const name = sanitizeText(document.getElementById('newAuthUserName')?.value || '');
const email = sanitizeText(document.getElementById('newAuthUserEmail')?.value || '').toLowerCase();
const password = sanitizeText(document.getElementById('newAuthUserPass')?.value || '');
const allowedTabs = Array.from(document.querySelectorAll('.auth-tab-cb:checked')).map(cb => cb.value);
const canEdit = Boolean(document.getElementById('newAuthCanEdit')?.checked);
const canChangeOwnPassword = Boolean(document.getElementById('newAuthCanChangePass')?.checked);
if (!name || !email || !password) return showToast('Tüm alanları doldurunuz.', 'warning');
if (!allowedTabs.length) return showToast('En az bir sekme yetkisi seçiniz.', 'warning');
if (email === (appSettings.masterEmail || 'kadir.yildirim23@gmail.com').toLowerCase()) {
return showToast('Bu e-posta ana yöneticiye aittir.', 'warning');
}
if (!Array.isArray(appSettings.authorizedUsers)) appSettings.authorizedUsers = [];
if (appSettings.authorizedUsers.some(u => sanitizeText(u.email).toLowerCase() === email)) {
return showToast('Bu e-posta ile kayıtlı bir kullanıcı zaten var.', 'warning');
}
appSettings.authorizedUsers.push({ id: 'USR-' + Date.now().toString(36), name, email, password, allowedTabs, canEdit, canChangeOwnPassword });
StorageManager.save(appSettings);
document.getElementById('newAuthUserName').value = '';
document.getElementById('newAuthUserEmail').value = '';
document.getElementById('newAuthUserPass').value = '';
renderAuthorizedUsersUI();
showToast(${name} kullanıcısı oluşturuldu., 'success');
}
​function deleteAuthorizedUser(idx) {
if (activeSessionUser && activeSessionUser.role !== 'master') return;
openConfirmDialog({
title: 'Kullanıcıyı Sil',
message: 'Bu kullanıcının ERP erişimi kaldırılsın mı?',
okText: 'Sil',
danger: true,
onConfirm: () => {
appSettings.authorizedUsers.splice(idx, 1);
StorageManager.save(appSettings);
renderAuthorizedUsersUI();
showToast('Kullanıcı silindi.', 'info');
}
});
}
​function renderAuthorizedUsersUI() {
const cnt = document.getElementById('authorizedUsersList'); if (!cnt) return;
const list = toSafeArray(appSettings.authorizedUsers);
if (!list.length) {
cnt.innerHTML = <div class="text-slate-400 py-4 text-center">Henüz ek kullanıcı tanımlanmadı. (Ana Yönetici: ${escapeHTML(appSettings.masterEmail || 'kadir.yildirim23@gmail.com')})</div>;
return;
}
cnt.innerHTML = list.map((u, idx) =>  <div class="p-3 bg-slate-50 border border-slate-200 rounded-xl flex flex-col sm:flex-row sm:items-center justify-between gap-2"> <div> <div class="font-black text-petrol-950">${escapeHTML(u.name)} <span class="font-normal text-slate-500">(${escapeHTML(u.email)})</span></div> <div class="text-[11px] text-slate-600 mt-0.5">Sekmeler: <b>${escapeHTML((u.allowedTabs || []).join(', '))}</b> • ${u.canEdit ? 'Düzenleme Açık' : 'Salt Okunur'} • ${u.canChangeOwnPassword ? 'Şifre Değiştirebilir' : 'Şifre Sabit'}</div> </div> <button type="button" onclick="deleteAuthorizedUser(${idx})" class="bg-rose-50 hover:bg-rose-100 text-rose-600 px-3 py-1.5 rounded-lg font-bold self-end sm:self-center"><i class="fa-solid fa-trash mr-1"></i>Sil</button> </div>).join('');
}
​function openChangeOwnPasswordModal() {
const lbl = document.getElementById('ownPassUserEmailLabel');
if (lbl) lbl.innerText = Hesap: ${activeSessionUser?.email || appSettings.masterEmail || ''};
document.getElementById('ownPassCurrent').value = '';
document.getElementById('ownPassNew1').value = '';
document.getElementById('ownPassNew2').value = '';
document.getElementById('changeOwnPasswordModal')?.classList.remove('hidden');
}
function closeChangeOwnPasswordModal() {
document.getElementById('changeOwnPasswordModal')?.classList.add('hidden');
}
function submitChangeOwnPassword(e) {
e.preventDefault();
const cur = sanitizeText(document.getElementById('ownPassCurrent')?.value || '');
const n1 = sanitizeText(document.getElementById('ownPassNew1')?.value || '');
const n2 = sanitizeText(document.getElementById('ownPassNew2')?.value || '');
if (n1 !== n2) return showToast('Yeni şifreler eşleşmiyor!', 'error');
if (n1.length < 4) return showToast('Şifre en az 4 karakter olmalıdır.', 'warning');
​if (!activeSessionUser || activeSessionUser.role === 'master') {
if (cur !== (appSettings.masterPassword || '903703')) return showToast('Mevcut şifre hatalı!', 'error');
appSettings.masterPassword = n1;
} else {
const u = toSafeArray(appSettings.authorizedUsers).find(x => sanitizeText(x.email).toLowerCase() === sanitizeText(activeSessionUser.email).toLowerCase());
if (!u || !u.canChangeOwnPassword) return showToast('Şifre değiştirme yetkiniz bulunmuyor.', 'error');
if (cur !== sanitizeText(u.password)) return showToast('Mevcut şifre hatalı!', 'error');
u.password = n1;
activeSessionUser.password = n1;
try { localStorage.setItem('fixhouse_session_user', JSON.stringify(activeSessionUser)); } catch (err) {}
}
StorageManager.save(appSettings);
closeChangeOwnPasswordModal();
showToast('Şifreniz başarıyla güncellendi.', 'success');
}
​// Refresh KPI badges after initial load
setTimeout(() => { if (typeof updateTopHeaderKPIs === 'function') updateTopHeaderKPIs(); }, 500);
</script>
</body>
</html>
