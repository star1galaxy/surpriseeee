hehe.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Christmas for Abhinav ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Dancing+Script:wght@400;500;600;700&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
:root {
  --gold:#f5d58b;
  --lightgold:#ffeab5;
  --navy:#07101f;
  --cream:#fff4dc;
}

* {box-sizing:border-box;}
html {scroll-behavior:smooth;}

body {
  margin:0;
  background:var(--navy);
  color:var(--cream);
  font-family:'Montserrat',sans-serif;
  overflow-x:hidden;
}

button {font-family:inherit;cursor:pointer;}

#sky {
  position:fixed;
  inset:0;
  z-index:0;
  pointer-events:none;
  overflow:hidden;
}

.star {
  position:absolute;
  background:#fff4cb;
  border-radius:50%;
  animation:twinkle var(--duration) infinite alternate;
}

@keyframes twinkle {
  from {opacity:.15;transform:scale(.7);}
  to {opacity:1;transform:scale(1.5);}
}

.snow {
  position:absolute;
  top:-15px;
  color:white;
  opacity:.7;
  animation:fall linear infinite;
}

@keyframes fall {
  to {transform:translateY(110vh) rotate(360deg);}
}

.glow {
  text-shadow:0 0 10px #f8d98a,0 0 30px #c89b45;
}

section {
  position:relative;
  z-index:1;
  min-height:100vh;
  padding:90px 20px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  text-align:center;
}

.script {font-family:'Dancing Script',cursive;}

.heading {
  font-family:'Cormorant Garamond',serif;
  color:var(--gold);
  font-size:clamp(2.5rem,7vw,4.5rem);
  font-weight:400;
  margin:10px;
}

.subtitle {
  color:#d9d0be;
  font-size:12px;
  letter-spacing:4px;
  text-transform:uppercase;
}

.btn {
  border:1px solid var(--gold);
  background:linear-gradient(135deg,#d8b56c,#f8e4ad);
  color:#172033;
  padding:15px 28px;
  border-radius:40px;
  font-size:12px;
  letter-spacing:1px;
  font-weight:600;
  transition:.3s;
  box-shadow:0 0 25px #e9c67833;
}

.btn:hover {
  transform:translateY(-4px);
  box-shadow:0 0 35px #e9c67888;
}

.secondary {
  background:transparent;
  color:var(--gold);
}

#home {
  background:radial-gradient(ellipse at 50% 80%,
  #24334b 0%,#0b182d 40%,#050b16 100%);
}

.tree {
  position:relative;
  font-size:clamp(130px,27vw,230px);
  line-height:1.2;
  filter:drop-shadow(0 0 25px #d4b36b55);
  animation:treeGlow 3s infinite alternate;
}

@keyframes treeGlow {
  from {filter:drop-shadow(0 0 10px #c8a04c33);}
  to {filter:drop-shadow(0 0 35px #e8c87599);}
}

.tree-star {
  font-size:38px;
  animation:twinkle 1.5s infinite alternate;
  margin-bottom:-15px;
}

.home-title {
  font-family:'Dancing Script',cursive;
  font-size:clamp(3rem,9vw,6rem);
  color:var(--lightgold);
  margin:10px;
  text-shadow:0 0 30px #f1d38a88;
}

.home-sub {
  font-family:'Cormorant Garamond',serif;
  font-size:22px;
  color:#ded2bb;
  font-style:italic;
  margin:10px 0 30px;
}

.gift {
  font-size:65px;
  margin:20px;
  cursor:pointer;
  display:inline-block;
  animation:giftBounce 2s infinite;
  transition:.3s;
}

@keyframes giftBounce {
  0%,100% {transform:translateY(0) rotate(-4deg);}
  50% {transform:translateY(-12px) rotate(4deg);}
}

.gift:hover {transform:scale(1.2);}

.hint {
  font-size:10px;
  color:#d7bd80;
  letter-spacing:3px;
  text-transform:uppercase;
}

nav {
  position:fixed;
  z-index:10;
  top:15px;
  left:50%;
  transform:translateX(-50%);
  display:flex;
  gap:5px;
  padding:8px;
  background:#081426cc;
  backdrop-filter:blur(12px);
  border:1px solid #d9bc7550;
  border-radius:40px;
}

nav button {
  color:#e8d6ae;
  background:transparent;
  border:none;
  padding:10px 13px;
  font-size:10px;
  border-radius:30px;
}

nav button:hover {background:#e9c87522;}

#letter {
  background:radial-gradient(ellipse at center,#18263c,#081222 70%);
}

.envelope {
  width:min(330px,85vw);
  height:210px;
  position:relative;
  background:#b68b52;
  margin:45px auto;
  border-radius:5px;
  box-shadow:0 0 40px #eacb7655;
  cursor:pointer;
  transition:.7s;
}

.envelope:before {
  content:"";
  position:absolute;
  top:0;
  left:0;
  border-left:165px solid transparent;
  border-right:165px solid transparent;
  border-top:125px solid #e2c28a;
  transform-origin:top;
  transition:.7s;
  z-index:3;
}

.envelope:after {
  content:"♥";
  color:#7d2639;
  font-size:45px;
  position:absolute;
  left:50%;
  top:65px;
  transform:translateX(-50%);
  z-index:4;
}

.envelope.open:before {transform:rotateX(180deg);}

.letter-paper {
  position:absolute;
  bottom:5px;
  left:5%;
  width:90%;
  height:185px;
  background:#fff5dc;
  color:#443c31;
  padding:20px;
  overflow:hidden;
  border-radius:3px;
  transition:.8s;
  font-family:'Cormorant Garamond',serif;
  font-size:18px;
  z-index:1;
}

.envelope.open .letter-paper {
  transform:translateY(-135px);
  height:350px;
  z-index:5;
  overflow-y:auto;
}

.letter-paper h3 {
  color:#9e7441;
  font-family:'Dancing Script',cursive;
  font-size:30px;
  margin:5px;
}

.letter-paper p {line-height:1.7;}

#game {
  background:radial-gradient(ellipse at center,#1b2940,#07101f 75%);
}

.game-card {
  width:min(500px,95%);
  padding:35px 25px;
  margin-top:30px;
  border:1px solid #d9bd7655;
  border-radius:22px;
  background:#ffffff09;
  backdrop-filter:blur(10px);
  box-shadow:0 0 40px #d7b45b12;
}

.progress {
  height:4px;
  background:#ffffff22;
  border-radius:10px;
  margin:20px 0;
}

#progressBar {
  width:0%;
  height:100%;
  background:var(--gold);
  border-radius:10px;
  transition:.4s;
}

#question {
  font-family:'Cormorant Garamond',serif;
  font-size:30px;
  color:var(--lightgold);
  min-height:80px;
}

.answers {
  display:grid;
  gap:12px;
  margin:20px 0;
}

.answer {
  background:#ffffff0b;
  border:1px solid #dfc27b66;
  color:#f7e8c8;
  padding:15px;
  border-radius:12px;
  transition:.2s;
  font-size:13px;
}

.answer:hover {
  background:#d5ae5b22;
  transform:translateY(-2px);
}

.answer:disabled {
  cursor:default;
  opacity:.8;
}

#feedback {
  min-height:65px;
  color:var(--gold);
  font-family:'Dancing Script',cursive;
  font-size:25px;
}

#result {
  animation:fadeIn 1s ease;
}

@keyframes fadeIn {
  from {opacity:0;transform:translateY(20px);}
  to {opacity:1;transform:translateY(0);}
}

.final-heart {
  font-size:85px;
  animation:heartbeat 1.5s infinite;
  filter:drop-shadow(0 0 25px #f5a3b5);
}

@keyframes heartbeat {
  0%,100% {transform:scale(1);}
  50% {transform:scale(1.16);}
}

.final-message {
  max-width:650px;
  font-family:'Cormorant Garamond',serif;
  color:#f4e8d1;
  font-size:clamp(20px,4vw,27px);
  line-height:1.9;
  padding:15px;
}

.final-message em {color:var(--gold);}

footer {
  position:relative;
  z-index:1;
  text-align:center;
  padding:35px;
  color:#b5a88d;
  font-family:'Dancing Script',cursive;
  font-size:23px;
}

.hidden {display:none!important;}

.reveal {
  opacity:0;
  transform:translateY(25px);
  transition:1s;
}

.reveal.show {
  opacity:1;
  transform:translateY(0);
}

@media(max-width:480px) {
  nav {width:94%;justify-content:center;}
  nav button {padding:9px 10px;font-size:9px;}
  section {padding:90px 15px;}
  .envelope:before {
    border-left-width:42.5vw;
    border-right-width:42.5vw;
  }
}
</style>
</head>

<body>

<div id="sky"></div>

<nav>
  <button onclick="go('home')">HOME ✦</button>
  <button onclick="go('letter')">LETTER 💌</button>
  <button onclick="go('game')">GAME 🎁</button>
  <button onclick="go('final')">SURPRISE ♡</button>
</nav>

<!-- HOME -->
<section id="home">

  <p class="subtitle">December 25 · A little Christmas magic</p>

  <div class="tree-star glow">✦</div>
  <div class="tree">🎄</div>

  <h1 class="home-title">Merry Christmas</h1>

  <p class="home-sub">
    To my favourite human, Abhinav ♡
  </p>

  <p style="color:#d9c69e;font-size:13px;">
    A little something made with love, just for you.
  </p>

  <div class="gift" onclick="openGift()">🎁</div>
  <p class="hint">Tap your little Christmas present</p>

  <p id="giftMessage" class="script glow"
  style="font-size:27px;min-height:45px;"></p>

  <button class="btn secondary"
  onclick="go('letter')">
    DISCOVER YOUR SURPRISE →
  </button>

</section>

<!-- LOVE LETTER -->
<section id="letter">

  <p class="subtitle">A little letter from my heart</p>

  <h2 class="heading">For you, Abhinav...</h2>

  <p class="script" style="font-size:25px;color:#e8d7b8;">
    Something I wanted to tell you ♡
  </p>

  <div class="envelope" id="envelope"
  onclick="openLetter()">

    <div class="letter-paper">
      <h3>Dear Abhinav,</h3>

      <p>
        Merryyyy Christmas! ❤️
        <br><br>
        I wish I could be beside you today, sharing
        little laughs, silly conversations and all
        those tiny moments that somehow become
        the most beautiful memories.
        <br><br>
        Even though there's distance between us,
        I'm genuinely glad that our paths crossed.
        You have become such a special part of my
        little world.
        <br><br>
        I hope life gives you a thousand reasons
        to smile. I hope your dreams find their way
        to you, and I hope you never forget how
        wonderful you are.
        <br><br>
        Also, please remember that someone
        somewhere is probably missing you,
        being dramatic about it and smiling
        at their screen. Hehe. 😭
        <br><br>
        One day, I hope we get to celebrate
        Christmas without a screen between us.
        Until then, here's a little piece of my heart.
        <br><br>
        With all my love,
      </p>

      <h3>Ashika ♡</h3>
    </div>

  </div>

  <p class="hint">TAP THE ENVELOPE TO OPEN YOUR LETTER</p>

  <button class="btn secondary"
  onclick="go('game')">
    NEXT: A LITTLE GAME →
  </button>

</section>

<!-- CHRISTMAS GAME -->
<section id="game">

  <p class="subtitle">Let's see how well you know us</p>

  <h2 class="heading">Christmas Love Quiz 🎄</h2>

  <p class="script" style="font-size:25px;color:#e9d5ae;">
    No cheating, Abhinav! I'm watching. 👀
  </p>

  <div class="game-card">

    <p id="counter" class="subtitle">QUESTION 1 OF 5</p>

    <div class="progress">
      <div id="progressBar"></div>
    </div>

    <div id="question"></div>

    <div class="answers" id="answers"></div>

    <div id="feedback"></div>

    <button class="btn hidden" id="nextBtn"
    onclick="nextQuestion()">NEXT QUESTION →</button>

    <div id="result" class="hidden">

      <h2 class="heading">You survived! 🎉</h2>

      <p class="final-message" id="resultText"></p>

      <button class="btn" onclick="restartGame()">
        PLAY AGAIN ♡
      </button>

    </div>

  </div>

</section>

<!-- FINAL SURPRISE -->
<section id="final">

  <p class="subtitle">And one last thing...</p>

  <h2 class="heading">Under the same stars ✨</h2>

  <div class="final-heart">❤️</div>

  <div class="final-message reveal">

    <p>
      Maybe we aren't sharing the same room,
      the same Christmas tree, or the same little
      moments tonight...
    </p>

    <p>
      But somewhere beneath this endless sky,
      there's a girl who is genuinely happy
      that she found you.
    </p>

    <p>
      <em>I'm glad our little universe crossed paths.</em>
    </p>

    <p>
      May this Christmas be the beginning of
      many more beautiful memories.
    </p>

    <h2 class="script glow"
    style="font-size:50px;color:#f6dc9e;">
      Merry Christmas, Abhinavvv!
    </h2>

    <p class="script" style="font-size:32px;">
      Lots of love, always ♡
    </p>

    <p style="letter-spacing:4px;font-size:11px;">
      FROM THE ONE AND ONLY...
    </p>

    <h2 class="script"
    style="font-size:55px;color:#f3d38a;">
      Ashika 😎
    </h2>

  </div>

  <button class="btn" onclick="makeStars()">
    ✨ MAKE A WISH
  </button>

  <p id="wish" class="script glow"
  style="font-size:28px;"></p>

</section>

<footer>
  Made with a little Christmas magic & lots of love ♡

  <p style="font-family:Montserrat;font-size:9px;letter-spacing:3px;">
    ASHIKA × ABHINAV · CHRISTMAS EDITION
  </p>
</footer>

<script>

// STARRY SKY
const sky = document.getElementById('sky');

for(let i=0;i<130;i++) {
  const s=document.createElement('span');
  s.className='star';
  s.style.left=Math.random()*100+'%';
  s.style.top=Math.random()*100+'%';
  s.style.width=s.style.height=(Math.random()*3+1)+'px';
  s.style.setProperty('--duration',(Math.random()*3+1)+'s');
  sky.appendChild(s);
}

// FALLING SNOW
for(let i=0;i<45;i++) {
  const snow=document.createElement('span');
  snow.className='snow';
  snow.textContent='❄';
  snow.style.left=Math.random()*100+'%';
  snow.style.animationDuration=(Math.random()*9+7)+'s';
  snow.style.animationDelay=-Math.random()*15+'s';
  snow.style.fontSize=(Math.random()*10+7)+'px';
  sky.appendChild(snow);
}

// NAVIGATION
function go(id) {
  document.getElementById(id).scrollIntoView({
    behavior:'smooth'
  });
}

// GIFT
function openGift() {
  document.getElementById('giftMessage').textContent=
  "A little gift, from my heart to yours. ❤️";
}

// LOVE LETTER
function openLetter() {
  document.getElementById('envelope').classList.toggle('open');
}

// ALL FIVE CUSTOM QUESTIONS
const questions = [

  {
    q:"So, who is more responsible? 😌",
    a:[
      "The great Ashika 👑",
      "Naatu Abhinav 😭",
      "Sun ☀️",
      "Moon 🌙"
    ],
    correct:0,
    responses:[
      "Ashika ke ilake main ashika wale answer chalte, piddi chhahe kee. 😈🔥",
      "Ashika ke ilake main ashika wale answer chalte, piddi chhahe kee. 😈🔥",
      "Ashika ke ilake main ashika wale answer chalte, piddi chhahe kee. 😈🔥",
      "Ashika ke ilake main ashika wale answer chalte, piddi chhahe kee. 😈🔥"
    ]
  },

  {
    q:"Who loves the mostttt? 💗",
    a:[
      "The diva omg Ashika 💅🏻",
      "Naatu piddu Abhinav 😭",
      "Ghewar 🍯",
      "Besan ke ladoo 🥮"
    ],
    correct:0,
    responses:[
      "Kilass gyii? 😼🔥",
      "Kilass gyii? 😼🔥",
      "Kilass gyii? 😼🔥",
      "Kilass gyii? 😼🔥"
    ]
  },

  {
    q:"Who is more dramatic? 🎭",
    a:[
      "Naatu 😭",
      "Piddu 🐢",
      "Bhagwan (me) 👑",
      "Bothhhhh! 💅🏻"
    ],
    correct:3,
    responses:[
      "Not a single weak character 🙂✨",
      "Not a single weak character 🙂✨",
      "Not a single weak character 🙂✨",
      "Not a single weak character 🙂✨"
    ]
  },

  {
    q:"What can Abhinav do for the only diva? 💅🏻",
    a:[
      "Pooja 🙏",
      "Can give Melody 🍬",
      "Can rob 😭",
      "Try hard not to fly away 🕊️"
    ],
    correct:3,
    responses:[
      "Don't you dare leave me alone 😡",
      "Don't you dare leave me alone 😡",
      "Don't you dare leave me alone 😡",
      "Don't you dare leave me alone 😡"
    ]
  },

  {
    q:"How much Ashika loves you, idiot? 😡😈",
    a:[
      "A lott 💗",
      "More than you! 😼",
      "More than you can imaginee!! 🥹"
    ],
    correct:2,
    responses:[
      "Yeah, naatu ke bache..ho gya pyaar 🥹🌷🎀😼",
      "Yeah, naatu ke bache..ho gya pyaar 🥹🌷🎀😼",
      "Yeah, naatu ke bache..ho gya pyaar 🥹🌷🎀😼"
    ]
  }

];

let current=0;
let score=0;

// LOAD QUESTION
function loadQuestion() {

  const q=questions[current];

  document.getElementById('counter').textContent=
  `QUESTION ${current+1} OF ${questions.length}`;

  document.getElementById('progressBar').style.width=
  (current/questions.length*100)+'%';

  document.getElementById('question').textContent=q.q;

  document.getElementById('feedback').textContent='';

  document.getElementById('nextBtn').classList.add('hidden');

  const answers=document.getElementById('answers');

  answers.innerHTML='';

  q.a.forEach((answer,i)=>{

    const btn=document.createElement('button');

    btn.className='answer';
    btn.textContent=answer;

    btn.onclick=()=>chooseAnswer(i);

    answers.appendChild(btn);

  });

}

// CHOOSE ANSWER
function chooseAnswer(i) {

  const q=questions[current];

  const buttons=document.querySelectorAll('.answer');

  buttons.forEach((b,index)=>{

    b.disabled=true;

    if(index===q.correct) {
      b.style.borderColor='#f5d58b';
      b.style.background='#d5ae5b25';
    }

  });

  if(i===q.correct) score++;

  document.getElementById('feedback').textContent=
  q.responses[i];

  document.getElementById('nextBtn').classList.remove('hidden');

}

// NEXT QUESTION
function nextQuestion() {

  current++;

  if(current<questions.length) {

    loadQuestion();

  } else {

    document.getElementById('answers').classList.add('hidden');
    document.getElementById('question').classList.add('hidden');
    document.getElementById('counter').classList.add('hidden');
    document.getElementById('nextBtn').classList.add('hidden');
    document.getElementById('feedback').classList.add('hidden');

    document.getElementById('progressBar').style.width='100%';

    document.getElementById('result').classList.remove('hidden');

    document.getElementById('resultText').textContent=
    `You got ${score} out of 5! But honestly, the best answer is that we're both lucky to have found each other. Hehe. ❤️`;

  }

}

// RESTART GAME
function restartGame() {

  current=0;
  score=0;

  document.getElementById('answers').classList.remove('hidden');
  document.getElementById('question').classList.remove('hidden');
  document.getElementById('counter').classList.remove('hidden');
  document.getElementById('feedback').classList.remove('hidden');
  document.getElementById('result').classList.add('hidden');

  loadQuestion();

}

// FINAL WISH
function makeStars() {

  document.getElementById('wish').textContent=
  "One day, the distance will become a memory. ✨";

}

// SCROLL REVEAL
const observer=new IntersectionObserver(entries=>{

  entries.forEach(entry=>{

    if(entry.isIntersecting) {
      entry.target.classList.add('show');
    }

  });

},{threshold:0.2});

document.querySelectorAll('.reveal').forEach(el=>{
  observer.observe(el);
});

loadQuestion();

</script>

</body>
</html>
