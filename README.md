# Web-radio
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@800;900&display=swap" rel="stylesheet">
<style>
html,body{margin:0;background:transparent;overflow:hidden}
#bar{position:fixed;left:0;right:0;bottom:0;height:70px;display:flex;flex-direction:row-reverse;background:rgba(6,40,28,.88);border-top:3px solid #d4a84e;font-family:'Tajawal',Arial,sans-serif}
#lab{flex:none;padding:0 26px 0 30px;background:#d4a84e;color:#06281c;font:900 38px/70px 'Tajawal',Arial;clip-path:polygon(22px 0,100% 0,100% 100%,0 100%)}
#t{flex:none;padding:0 20px;background:#06281c;color:#d4a84e;font:bold 38px/70px Arial;direction:ltr;border-right:3px solid #d4a84e}
#n{flex:1;overflow:hidden;position:relative}
#trk{position:absolute;top:0;left:0;display:flex;direction:ltr;white-space:nowrap;animation:s 40s linear infinite}
#trk span{color:#fff;font:800 34px/70px 'Tajawal',Arial;direction:rtl;padding:0 10px}
#trk b{color:#d4a84e;font-size:22px;padding:0 24px}
@keyframes s{from{transform:translateX(-50%)}to{transform:translateX(0)}}
</style>
</head>
<body>
<div id="bar"><div id="lab">إذاعة قالمة</div><div id="n"><div id="trk"></div></div><div id="t"></div></div>
<script>
var NEWS=["إذاعة قالمة","معكم يستمر التميز"];
var one="";for(var r=0;r<4;r++)NEWS.forEach(function(x){one+="<span>"+x+"</span><b>◆</b>"});
document.getElementById("trk").innerHTML=one+one;
var t=document.getElementById("t");
function c(){t.textContent=new Date().toLocaleTimeString('en-GB',{timeZone:'Africa/Algiers'})}
c();setInterval(c,1000);
</script>
</body>
</html>
