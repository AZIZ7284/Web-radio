<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@700;900&display=swap" rel="stylesheet">
<style>
html,body{margin:0;background:transparent;overflow:hidden;font-family:'Tajawal',Arial,sans-serif}
#box{position:fixed;top:34px;right:34px;display:flex;align-items:stretch;direction:rtl;border-radius:10px;overflow:hidden;box-shadow:0 6px 18px rgba(0,0,0,.35);animation:in 1.2s ease-out both}
#live{background:#c62828;color:#fff;font:900 30px/1 'Tajawal',Arial;padding:0 18px;display:flex;align-items:center;gap:10px}
#live i{width:14px;height:14px;border-radius:50%;background:#fff;animation:blink 1s infinite}
#txt{background:rgba(6,40,28,.9);border-right:4px solid #d4a84e;padding:10px 22px;min-width:300px}
#name{color:#fff;font:900 40px/1.1 'Tajawal',Arial}
#sub{position:relative;height:32px;overflow:hidden}
#sub div{position:absolute;right:0;color:#d4a84e;font:700 26px/32px 'Tajawal',Arial;white-space:nowrap;opacity:0;animation:rot 12s infinite}
#sub div:nth-child(2){animation-delay:4s}
#sub div:nth-child(3){animation-delay:8s}
#sub b{direction:ltr;display:inline-block}
@keyframes blink{50%{opacity:.2}}
@keyframes in{from{opacity:0;transform:translateX(60px)}to{opacity:1;transform:none}}
@keyframes rot{0%{opacity:0;transform:translateY(20px)}5%,30%{opacity:1;transform:none}35%,100%{opacity:0;transform:translateY(-20px)}}
</style>
</head>
<body>
<div id="box">
 <div id="txt">
  <div id="name">إذاعة قالمة</div>
  <div id="sub">
   <div>معكم يستمر التميز</div>
   <div>على الأثير <b>FM 97.6 · 106.5</b></div>
   <div>تابعونا على صفحة الإذاعة</div>
  </div>
 </div>
 <div id="live"><i></i>مباشر</div>
</div>
</body>
</html>
