# smiling-village
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<title>Sunny Village 🌼</title>
<style>
body{
  margin:0;
  font-family: Arial, sans-serif;
  background:#fce4ec;
  color:#222;
}
#game{
  padding:20px;
  max-width:700px;
  margin:auto;
}
.choice{
  background:#fff;
  border:2px solid #222;
  padding:12px;
  margin:10px 0;
  cursor:pointer;
  transition:0.3s;
}
.choice:hover{
  background:#222;
  color:#fff;
}
#character{
  font-weight:bold;
  margin:10px 0;
}
#chapter{
  font-size:14px;
  opacity:0.7;
}
</style>
</head>
<body>
<div id="game">
  <h1>🌼 Sunny Village</h1>
  <div id="chapter"></div>
  <p id="text"></p>
  <div id="character"></div>
  <div id="choices"></div>
</div>

<script>
let state = 0;
let trust = 0;

const scenes = [
  {chapter:"البداية", text:"Welcome to Sunny Village 🌞\nEveryone here is happy", character:"", choices:[{text:"ابدأ اللعب", next:1}]},
  
  {chapter:"الفصل الأول: التكيّف", text:"مرحبًا بك في Sunny Village… كنا ننتظرك", character:"🌼 لولو", choices:[{text:"من أنتِ؟", next:2},{text:"أين أنا؟", next:2}]},
  
  {chapter:"", text:"نحن عائلة واحدة هنا. الابتسامة مهمة.", character:"🌼 لولو", choices:[{text:"سأبقى", next:3, effect:()=>trust++},{text:"أريد المغادرة", next:4}]},
  
  {chapter:"", text:"رائع! السعادة تحبك أيضًا.", character:"🌼 لولو", choices:[{text:"ابتسم", next:5}]},
  
  {chapter:"", text:"…البوابة مغلقة. لم نُنهِ الترحيب بعد.", character:"🌼 لولو", choices:[{text:"العودة", next:3}]},
  
  {chapter:"الفصل الثاني: الشقوق", text:"تلاحظ أن الابتسامات لا تختفي أبداً…", character:"", choices:[{text:"الذهاب للحظيرة", next:6},{text:"الذهاب للمخبز", next:7}]},
  
  {chapter:"", text:"لا تعدّهم… آخر مرة فعلتُ ذلك نسيتُ الرقم", character:"🐑 الراعي", choices:[{text:"أعدّ الحيوانات", next:8},{text:"أغادر", next:5}]},
  
  {chapter:"", text:"كُل… الجوع يجعل الأفكار سيئة", character:"🍰 السيدة سكر", choices:[{text:"آكل", next:9, effect:()=>trust++},{text:"أرفض", next:10}]},
  
  {chapter:"الفصل الثالث: التذكّر", text:"الأصوات أعلى… والألوان باهتة", character:"", choices:[{text:"متابعة", next:11}]},
  
  {chapter:"", text:"لماذا ما زلتَ هنا؟", character:"🪞 الطفل الصامت", choices:[{text:"أنا أتذكر", next:12},{text:"لا أعرف", next:12}]},
  
  {chapter:"الفصل الرابع: الانهيار", text:"القرية تنظر إليك الآن", character:"🌼 لولو", choices:[{text:"مواجهة الحقيقة", next:13},{text:"الهروب", next:14}]},
  
  {chapter:"النهاية", text:"العالم يتحطم بصمت… شكراً لأنك لم تبتسم", character:"", choices:[]},
  
  {chapter:"النهاية", text:"كل شيء على ما يرام 🙂", character:"", choices:[]}
];

function render(){
  const scene = scenes[state];
  document.getElementById('text').innerText = scene.text;
  document.getElementById('character').innerText = scene.character;
  document.getElementById('chapter').innerText = scene.chapter;
  const choicesDiv = document.getElementById('choices');
  choicesDiv.innerHTML = '';
  
  scene.choices.forEach(c => {
    const btn = document.createElement('div');
    btn.className = 'choice';
    btn.innerText = c.text;
    btn.onclick = () => {
      if(c.effect) c.effect();
      state = c.next;
      render();
    };
    choicesDiv.appendChild(btn);
  });
}

render();
</script>
</body>
</html>
