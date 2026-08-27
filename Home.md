<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#2563eb">
<title>Aprender a Ler</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4f7fb;color:#172033}
header{background:#2563eb;color:white;text-align:center;padding:22px 15px}
header h1{margin:0;font-size:30px}
header p{margin:7px 0 0;font-size:17px}
nav{display:flex;gap:8px;overflow-x:auto;padding:12px;background:white;position:sticky;top:0;z-index:5}
nav button{border:0;border-radius:12px;background:#e8eefc;padding:12px 15px;font-size:16px;font-weight:bold;white-space:nowrap}
nav button.active{background:#2563eb;color:white}
main{max-width:650px;margin:auto;padding:18px 14px 40px}
section{display:none}
section.active{display:block}
.title{text-align:center;font-size:25px;margin:10px 0 18px}
.card{background:white;border-radius:20px;padding:20px;margin:12px 0;box-shadow:0 3px 12px #00000012;text-align:center}
.big{font-size:76px;font-weight:900;color:#2563eb;margin:10px}
.example{font-size:25px;font-weight:bold;margin:10px}
.speak,.choice{border:0;border-radius:15px;padding:15px 20px;font-size:19px;font-weight:bold;background:#2563eb;color:white;margin:7px;min-height:52px}
.speak{background:#16a34a}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.letter{background:white;border:3px solid #dbe4f5;border-radius:16px;font-size:32px;font-weight:bold;padding:18px 5px;color:#2563eb}
.vowels{grid-template-columns:repeat(2,1fr)}
.vowel{font-size:45px}
.joinbox{font-size:42px;font-weight:900;margin:15px}
.syllable{font-size:55px;color:#2563eb}
.word{font-size:48px;font-weight:900;letter-spacing:3px;color:#2563eb}
.parts{font-size:24px;margin:12px;color:#444}
.exerciseWord{font-size:42px;font-weight:bold;margin:15px}
#feedback{font-size:20px;font-weight:bold;min-height:28px}
.small{color:#5d6675;font-size:16px}
.progress{height:12px;background:#e2e8f0;border-radius:20px;overflow:hidden;margin:15px 0}
#bar{height:100%;width:0;background:#16a34a;transition:.3s}
</style>
</head>
<body>
<header>
<h1>📚 Aprender a Ler</h1>
<p>Vamos aprender juntos!</p>
</header>

<nav>
<button class="active" onclick="show('letras',this)">🔤 Letras</button>
<button onclick="show('vogais',this)">🅰️ Vogais</button>
<button onclick="show('juntar',this)">🧩 Juntar</button>
<button onclick="show('palavras',this)">📖 Palavras</button>
<button onclick="show('exercicio',this)">🎮 Exercício</button><button onclick="show('ditado',this)">🎤 Ditado</button><button onclick="show('silabas',this)">🧩 Sílabas</button><button onclick="show('frases',this)">💬 Frases</button><button onclick="show('montar',this)">🧩 Montar Frases</button><button onclick="show('falar',this)">🎙️ Falar</button>
</nav>

<main>
<section id="letras" class="active">
<h2 class="title">🔤 Alfabeto</h2>
<div class="card">
<p class="small">Toque em uma letra para ouvir.</p>
<div class="grid" id="alphabet"></div>
</div>
</section>

<section id="vogais">
<h2 class="title">🅰️ As Vogais</h2>
<div class="grid vowels">
<div class="card"><div class="big vowel">A</div><div class="example">A de ABACAXI 🍍</div><button class="speak" onclick="speak('A de abacaxi')">🔊 Ouvir</button></div>
<div class="card"><div class="big vowel">E</div><div class="example">E de ELEFANTE 🐘</div><button class="speak" onclick="speak('E de elefante')">🔊 Ouvir</button></div>
<div class="card"><div class="big vowel">I</div><div class="example">I de IGREJA ⛪</div><button class="speak" onclick="speak('I de igreja')">🔊 Ouvir</button></div>
<div class="card"><div class="big vowel">O</div><div class="example">O de OVO 🥚</div><button class="speak" onclick="speak('O de ovo')">🔊 Ouvir</button></div>
<div class="card"><div class="big vowel">U</div><div class="example">U de UVA 🍇</div><button class="speak" onclick="speak('U de uva')">🔊 Ouvir</button></div>
</div>
</section>

<section id="juntar">
<h2 class="title">🧩 Juntar letras</h2>
<div class="card">
<p class="small">Duas letras podem formar um som.</p>
<div class="joinbox">B + A = <span class="syllable">BA</span></div>
<button class="speak" onclick="speak('Bê mais A. BA')">🔊 Ouvir BA</button>
<hr>
<div class="joinbox">C + A = <span class="syllable">CA</span></div>
<button class="speak" onclick="speak('Cê mais A. CA')">🔊 Ouvir CA</button>
<hr>
<div class="joinbox">P + A = <span class="syllable">PA</span></div>
<button class="speak" onclick="speak('Pê mais A. PA')">🔊 Ouvir PA</button>
<hr>
<div class="joinbox">M + A = <span class="syllable">MA</span></div>
<button class="speak" onclick="speak('Mê mais A. MA')">🔊 Ouvir MA</button>
</div>
</section>

<section id="palavras">
<h2 class="title">📖 Palavras fáceis</h2>
<div id="wordCards"></div>
</section>

<section id="exercicio">
<h2 class="title">🎮 Vamos praticar!</h2>
<div class="card">
<p>Qual palavra é esta?</p>
<div class="exerciseWord" id="question"></div>
<div id="choices"></div>
<p id="feedback"></p>
<div class="progress"><div id="bar"></div></div>
<p id="score">Acertos: 0</p>
<button class="speak" onclick="speak(document.getElementById('question').textContent)">🔊 Ouvir palavra</button>
</div>
</section>

<section id="silabas">
<h2 class="title">🧩 Juntar e Aprender</h2>
<div class="card">
<p class="small">Escolha uma categoria e junte as partes para formar a palavra.</p>
<div id="catButtons" style="display:flex;flex-wrap:wrap;justify-content:center;gap:6px"></div>
<div style="margin-top:18px">
<div class="joinbox"><span class="syllable" id="s1">CA</span> + <span class="syllable" id="s2">SA</span></div>
<div id="extraSyllables" style="font-size:32px;font-weight:bold"></div>
<p style="font-size:30px;font-weight:bold">= <span id="sylAnswer">?</span></p>
<button class="speak" onclick="speakCurrentSyllables()">🔊 Ouvir</button>
<button class="choice" onclick="showSylAnswer()">👀 Mostrar</button>
<button class="choice" onclick="newSyllable()">➡️ Próxima</button>
</div>
</div>
<div class="card">
<h3 style="font-size:23px">📚 Exemplos para treinar</h3>
<div id="categoryList" style="text-align:left;font-size:20px;line-height:1.7"></div>
</div>
</section>

<section id="frases">
<h2 class="title">💬 Frases Curtinhas</h2>
<div class="card">
<p class="small">Leia devagar. Depois toque para ouvir.</p>
<div id="phrase" style="font-size:30px;font-weight:bold;line-height:1.5"></div>
<button class="speak" onclick="speak(document.getElementById('phrase').textContent)">🔊 Ouvir frase</button>
<button class="choice" onclick="newPhrase()">➡️ Outra frase</button>
</div>
</section>

<section id="ditado">
<h2 class="title">🎤 Ditado</h2>
<div class="card">
<p>Ouça a palavra e escreva o que você ouviu.</p>
<button class="speak" onclick="playDictation()">🔊 Falar palavra</button>
<br>
<input id="dictInput" autocomplete="off" autocapitalize="characters" placeholder="Escreva aqui..." style="width:90%;font-size:25px;padding:15px;border:3px solid #dbe4f5;border-radius:15px;text-align:center;margin:12px 0">
<br>
<button class="choice" onclick="checkDictation()">✅ Conferir</button>
<button class="choice" onclick="playDictation()">🔁 Ouvir de novo</button>
<p id="dictFeedback" style="font-size:21px;font-weight:bold;min-height:30px"></p>
<p id="dictScore">Acertos: 0</p>
</div>
</section>

<section id="montar">
<h2 class="title">🧩 Monte a Frase</h2>
<div class="card">
<p class="small">Toque nas palavras na ordem certa para formar a frase.</p>
<div id="sentenceTarget" style="font-size:28px;font-weight:bold;min-height:45px;margin:15px 0">...</div>
<div id="sentenceWords" style="display:flex;flex-wrap:wrap;justify-content:center;gap:8px"></div>
<p id="sentenceFeedback" style="font-size:22px;font-weight:bold;min-height:32px"></p>
<button class="choice" onclick="newSentence()">➡️ Próxima frase</button>
<button class="speak" onclick="speak(currentSentence)">🔊 Ouvir frase</button>
</div>
</section>

<section id="falar">
<h2 class="title">🎙️ Fale Você</h2>
<div class="card">
<p class="small">Leia a palavra ou frase em voz alta. Depois grave sua voz.</p>
<div id="speakTarget" style="font-size:40px;font-weight:900;color:#2563eb;margin:25px 5px">PATO</div>
<button class="speak" id="recordBtn" onclick="toggleRecording()">🎙️ Gravar minha voz</button>
<button class="choice" id="stopBtn" onclick="stopRecording()" disabled>⏹️ Parar</button>
<br>
<audio id="myAudio" controls style="width:90%;margin:15px 0;display:none"></audio>
<p id="recordFeedback" style="font-size:21px;font-weight:bold;min-height:32px"></p>
<button class="choice" onclick="newSpeaking()">➡️ Próxima palavra</button>
<button class="speak" onclick="speak(document.getElementById('speakTarget').textContent)">🔊 Ouvir exemplo</button>
</div>
</section>
</main>

<script>
const alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ".split("");
const alphabetBox = document.getElementById("alphabet");
alphabet.forEach(l=>{
  const b=document.createElement("button");
  b.className="letter"; b.textContent=l;
  b.onclick=()=>speak(l);
  alphabetBox.appendChild(b);
});

const words=[
 ["BOLA","BO - LA","Bola ⚽"],
 ["CASA","CA - SA","Casa 🏠"],
 ["GATO","GA - TO","Gato 🐱"],
 ["PATO","PA - TO","Pato 🦆"],
 ["MALA","MA - LA","Mala 🧳"],
 ["BEBÊ","BE - BÊ","Bebê 👶"],
 ["SAPO","SA - PO","Sapo 🐸"],
 ["FACA","FA - CA","Faca"],
 ["VACA","VA - CA","Vaca 🐄"],
 ["LUA","LU - A","Lua 🌙"]
];
const wordCards=document.getElementById("wordCards");
words.forEach(w=>{
  const d=document.createElement("div");
  d.className="card";
  d.innerHTML=`<div class="word">${w[0]}</div><div class="parts">${w[1]}</div><button class="speak">🔊 Ouvir</button>`;
  d.querySelector("button").onclick=()=>speak(w[0]);
  wordCards.appendChild(d);
});

function speak(text){
  if(!("speechSynthesis" in window)){alert("Seu celular não possui leitura de voz disponível.");return}
  speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(text);
  u.lang="pt-BR"; u.rate=0.78; u.pitch=1;
  speechSynthesis.speak(u);
}

function show(id,btn){
  document.querySelectorAll("section").forEach(s=>s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
  document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
  btn.classList.add("active");
  window.scrollTo({top:0,behavior:"smooth"});
}

let current=0, score=0;
function newQuestion(){
  current=Math.floor(Math.random()*words.length);
  const correct=words[current][0];
  document.getElementById("question").textContent=correct;
  document.getElementById("feedback").textContent="";
  let opts=[correct];
  while(opts.length<3){
    let x=words[Math.floor(Math.random()*words.length)][0];
    if(!opts.includes(x))opts.push(x);
  }
  opts.sort(()=>Math.random()-.5);
  const c=document.getElementById("choices"); c.innerHTML="";
  opts.forEach(x=>{
    const b=document.createElement("button");
    b.className="choice"; b.textContent=x;
    b.onclick=()=>{
      if(x===correct){
        score++;
        document.getElementById("feedback").textContent="👏 Muito bem! Acertou!";
        document.getElementById("bar").style.width=Math.min(score*10,100)+"%";
        document.getElementById("score").textContent="Acertos: "+score;
        setTimeout(newQuestion,900);
      }else{
        document.getElementById("feedback").textContent="🙂 Quase! Tente novamente.";
        speak(correct);
      }
    };
    c.appendChild(b);
  });
}
newQuestion();

const dictWords=[
"CASA","BOLA","GATO","PATO","MALA","SAPO","VACA","FADA","LUA","MESA",
"BOCA","DADO","FACA","FOCA","GALO","LATA","MAPA","PIPA","RATO","SACO",
"TELA","TATU","BEBÊ","CAMA","CANO","COPO","DENTE","GOMA","JACA","LAGO",
"LIVRO","MACA","MOTO","NAVE","PANELA","PAPAI","PEIXE","PÉ","REDE","ROSA",
"SAPATO","SOPA","SUCO","TAPETE","UVA","VELA","ZEBRA","AMIGO","ESCOLA","FAMILIA"
];
let dictCurrent="",dictScore=0;
function playDictation(){
  dictCurrent=dictWords[Math.floor(Math.random()*dictWords.length)];
  document.getElementById("dictInput").value="";
  document.getElementById("dictFeedback").textContent="";
  speak(dictCurrent);
}
function checkDictation(){
  const answer=document.getElementById("dictInput").value.trim().toUpperCase()
    .normalize("NFD").replace(/[\u0300-\u036f]/g,"");
  const target=dictCurrent.normalize("NFD").replace(/[\u0300-\u036f]/g,"");
  if(!dictCurrent){playDictation();return}
  if(answer===target){
    dictScore++;
    document.getElementById("dictFeedback").textContent="🎉 Muito bem! Você acertou!";
    document.getElementById("dictScore").textContent="Acertos: "+dictScore;
    setTimeout(playDictation,1000);
  }else{
    document.getElementById("dictFeedback").textContent="🙂 Não foi dessa vez. Ouça novamente!";
  }
}

const syllableCategories={
"🚗 Carros":[
["FI","AT","FIAT"],["FOR","D","FORD"],["GOL","","GOL"],["U","NO","UNO"],["O","NIX","ONIX"],
["PO","LO","POLO"],["CO","R","COR"],["KA","","KÁ"],["TO","YO","TOYOTA"],["HON","DA","HONDA"],
["JEEP","","JEEP"],["RE","NAULT","RENAULT"],["BMW","","BMW"],["VO","LKS","VOLKS"],["CHE","VROLET","CHEVROLET"]
],
"⚽ Times":[
["SPO","RT","SPORT"],["BA","HIA","BAHIA"],["SAN","TOS","SANTOS"],["VAS","CO","VASCO"],
["FLA","MEN","GO"],["PAL","MEI","RAS"],["GRE","MIO","GRÊMIO"],["COR","IN","THIANS"],
["CRU","ZEI","RO"],["BO","TA","FOGO"],["CE","ARÁ","CEARÁ"],["NAU","TI","CO"]
],
"🏪 Lojas":[
["HA","VAN","HAVAN"],["MA","GA","MAGALU"],["A","MA","AMAZON"],["CA","SA","CASAS"],
["RE","NA","NERA"],["RI","A","RIACHUELO"],["LO","JAS","LOJAS"],["ME","RC","MERCADO"]
],
"🛣️ Rua":[
["RU","A","RUA"],["CA","RRO","CARRO"],["Ô","NI","ÔNIBUS"],["POS","TO","POSTO"],
["BAN","CO","BANCO"],["PRA","ÇA","PRAÇA"],["MER","CA","MERCADO"],["ES","CO","ESCOLA"],
["IGRE","JA","IGREJA"],["FAR","MÁ","CIA"],["HO","TEL","HOTEL"],["PON","TE","PONTE"],
["SE","MÁ","FORO"],["PA","DA","PADARIA"],["FEI","RA","FEIRA"],["LO","JA","LOJA"]
],
"🍔 Comidas":[
["PI","ZZA","PIZZA"],["AR","ROZ","ARROZ"],["FEI","JÃO","FEIJÃO"],["CA","RNE","CARNE"],
["PÃO","","PÃO"],["BO","LO","BOLO"],["SO","PA","SOPA"],["SU","CO","SUCO"],
["LEI","TE","LEITE"],["CAF","É","CAFÉ"],["QUEI","JO","QUEIJO"],["FRAN","GO","FRANGO"],
["BA","NA","NA"],["MA","ÇÃ","MAÇÃ"],["U","VA","UVA"]
],
"👨 Nomes":[
["JO","ÃO","JOÃO"],["MA","RIA","MARIA"],["JO","SÉ","JOSÉ"],["A","NA","ANA"],
["LU","CAS","LUCAS"],["PE","DRO","PEDRO"],["PAU","LO","PAULO"],["CAR","LOS","CARLOS"],
["LU","IZ","LUIZ"],["GA","BRI","EL"],["RA","FA","EL"],["BRU","NA","BRUNA"],
["FER","NAN","DO"],["AN","DRE","ANDRÉ"],["MAR","COS","MARCOS"]
],
"🏠 Casa":[
["CA","SA","CASA"],["POR","TA","PORTA"],["JA","NE","LA"],["ME","SA","MESA"],
["CA","MA","CAMA"],["SO","FÁ",""],["TE","TO","TETO"],["PI","SO","PISO"],
["CO","PA","COPA"],["BA","NHEI","RO"],["SA","LA","SALA"],["CO","ZIN","HA"],
["GA","RRA","FA"],["FO","GO","FOGO"]
],
"🐶 Animais":[
["GA","TO","GATO"],["CA","CHO","RRO"],["VA","CA","VACA"],["PA","TO","PATO"],
["SA","PO","SAPO"],["CA","VA","LO"],["BO","I","BOI"],["PEI","XE","PEIXE"],
["RA","TO","RATO"],["LE","ÃO","LEÃO"],["MA","CA","MACA"],["FO","CA","FOCA"],
["GA","LO","GALO"],["CO","BRA","COBRA"],["ZE","BRA","ZEBRA"]
]
};

let currentCategory="🏠 Casa", sylCurrent=0;
const catButtons=document.getElementById("catButtons");
Object.keys(syllableCategories).forEach(cat=>{
 const b=document.createElement("button");
 b.className="choice"; b.textContent=cat; b.onclick=()=>selectCategory(cat);
 catButtons.appendChild(b);
});
function selectCategory(cat){
 currentCategory=cat;
 sylCurrent=0;
 document.getElementById("categoryList").innerHTML=syllableCategories[cat].map(x=>{
   const parts=x.slice(0,-1).filter(Boolean).join(" + ");
   return "• <b>"+parts+"</b> = "+(x[x.length-1]||x.slice(0,-1).join(""));
 }).join("<br>");
 newSyllable();
}
function newSyllable(){
 const arr=syllableCategories[currentCategory];
 sylCurrent=Math.floor(Math.random()*arr.length);
 const x=arr[sylCurrent];
 document.getElementById("s1").textContent=x[0]||"";
 document.getElementById("s2").textContent=x[1]||"";
 document.getElementById("extraSyllables").textContent=x.length>3 ? x.slice(2,-1).filter(Boolean).join(" + ") : "";
 document.getElementById("sylAnswer").textContent="?";
}
function getCurrentWord(){return syllableCategories[currentCategory][sylCurrent].slice(2).filter(Boolean).pop()||syllableCategories[currentCategory][sylCurrent].slice(0,2).join("")}
function speakCurrentSyllables(){ speak(getCurrentWord()); }
function showSylAnswer(){
 const word=getCurrentWord();
 document.getElementById("sylAnswer").textContent=word;
 speak(word);
}
selectCategory(currentCategory);

const phrases=[
"EU AMO O PAPAI.","A BOLA É AZUL.","O GATO É BONITO.","A CASA É GRANDE.",
"EU GOSTO DE UVA.","O PATO NADA.","A MAMÃE TEM UMA MALA.","O SAPO PULA.",
"EU VOU PARA A ESCOLA.","O GALO CANTA.","A LUA ESTÁ NO CÉU.","EU TENHO UM GATO.",
"O PEIXE NADA.","A CASA TEM UMA PORTA.","EU COMO SOPA."
];
let phraseIndex=0;
function newPhrase(){
  phraseIndex=Math.floor(Math.random()*phrases.length);
  document.getElementById("phrase").textContent=phrases[phraseIndex];
}
newPhrase();
newSyllable();

const sentenceExercises=[
 ["O","PATO"],["O","GATO"],["A","CASA"],["A","BOLA","É","AZUL"],
 ["EU","GOSTO","DE","SUCO"],["EU","AMO","O","PAPAI"],["O","PATO","NADA"],
 ["O","GATO","PULA"],["A","VACA","COME"],["EU","VOU","PARA","A","ESCOLA"],
 ["A","CASA","É","GRANDE"],["O","CARRO","É","VERMELHO"],["EU","GOSTO","DE","PIZZA"],
 ["O","GALO","CANTA"],["A","LUA","ESTÁ","NO","CÉU"],["O","SAPO","PULA"],
 ["EU","TENHO","UM","GATO"],["O","PEIXE","NADA"],["A","MAMÃE","TEM","UMA","MALA"],
 ["EU","GOSTO","DE","BOLA"],["O","CARRO","ANDA","NA","RUA"],["A","LOJA","É","GRANDE"]
];
let currentSentence="", sentenceTokens=[], chosenTokens=[];
function newSentence(){
 const item=sentenceExercises[Math.floor(Math.random()*sentenceExercises.length)];
 sentenceTokens=[...item].sort(()=>Math.random()-.5);
 chosenTokens=[];
 currentSentence=item.join(" ");
 document.getElementById("sentenceTarget").textContent="_____";
 document.getElementById("sentenceFeedback").textContent="";
 const box=document.getElementById("sentenceWords"); box.innerHTML="";
 sentenceTokens.forEach((word,i)=>{
   const b=document.createElement("button");
   b.className="choice"; b.textContent=word; b.dataset.i=i;
   b.onclick=()=>{
     if(b.disabled)return;
     chosenTokens.push(word); b.disabled=true; b.style.opacity=".45";
     document.getElementById("sentenceTarget").textContent=chosenTokens.join(" ");
     if(chosenTokens.length===item.length){
       if(chosenTokens.join(" ")===item.join(" ")){
         document.getElementById("sentenceFeedback").textContent="🎉 PARABÉNS CICERO! Você acertou! 👏";
         speak("Parabéns Cicero! Você acertou!");
       }else{
         document.getElementById("sentenceFeedback").textContent="🙂 Quase! Tente a próxima.";
         speak("Quase! Tente novamente.");
       }
     }
   };
   box.appendChild(b);
 });
}
newSentence();

const speakingItems=[
 "PATO","GATO","CASA","BOLA","CARRO","ESCOLA","MERCADO","POSTO","BANCO","LOJA",
 "FIAT","FORD","SPORT","BAHIA","SANTOS","PAPAI","MARIA","JOÃO","LUCAS","PEDRO",
 "EU GOSTO DE BOLA.","O GATO É BONITO.","A CASA É GRANDE.","O PATO NADA.",
 "EU VOU PARA A ESCOLA.","EU GOSTO DE SUCO.","O CARRO ESTÁ NA RUA.",
 "A BOLA É AZUL.","O GALO CANTA.","EU AMO O PAPAI."
];
let speakIndex=0, mediaRecorder=null, audioChunks=[];
function newSpeaking(){
 speakIndex=Math.floor(Math.random()*speakingItems.length);
 document.getElementById("speakTarget").textContent=speakingItems[speakIndex];
 document.getElementById("recordFeedback").textContent="";
 document.getElementById("myAudio").style.display="none";
 document.getElementById("myAudio").removeAttribute("src");
}
async function toggleRecording(){
 if(!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia){
   document.getElementById("recordFeedback").textContent="⚠️ Seu navegador não permite gravação de voz aqui.";
   return;
 }
 try{
   const stream=await navigator.mediaDevices.getUserMedia({audio:true});
   audioChunks=[];
   mediaRecorder=new MediaRecorder(stream);
   mediaRecorder.ondataavailable=e=>{if(e.data.size)audioChunks.push(e.data)};
   mediaRecorder.onstop=()=>{
     const blob=new Blob(audioChunks,{type:"audio/webm"});
     const url=URL.createObjectURL(blob);
     const audio=document.getElementById("myAudio");
     audio.src=url; audio.style.display="block";
     document.getElementById("recordFeedback").textContent="👏 Muito bem, Cicero! Escute sua gravação.";
     speak("Parabéns Cicero! Muito bem!");
     stream.getTracks().forEach(t=>t.stop());
   };
   mediaRecorder.start();
   document.getElementById("recordBtn").disabled=true;
   document.getElementById("stopBtn").disabled=false;
   document.getElementById("recordFeedback").textContent="🔴 Gravando... Fale agora!";
 }catch(e){
   document.getElementById("recordFeedback").textContent="⚠️ Permita o uso do microfone para gravar.";
 }
}
function stopRecording(){
 if(mediaRecorder && mediaRecorder.state!=="inactive"){
   mediaRecorder.stop();
   document.getElementById("recordBtn").disabled=false;
   document.getElementById("stopBtn").disabled=true;
 }
}
newSpeaking();
</script>
</body>
</html>
