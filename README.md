
<!DOCTYPE html>
<html>
<head>
<title>For Mbaioh 💖</title>

<style>
body{
  font-family: Georgia, serif;
  text-align:center;
  background: linear-gradient(to bottom,#ff9a9e,#fad0c4);
  padding:30px;
  color:#7a0019;
}

.box{
  background:white;
  padding:30px;
  border-radius:20px;
  max-width:700px;
  margin:auto;
  box-shadow:0 0 25px rgba(0,0,0,0.2);
}

button{
  padding:12px 25px;
  margin:10px;
  font-size:18px;
  border:none;
  border-radius:12px;
  cursor:pointer;
  background:#ff4d6d;
  color:white;
  transition:.3s;
}

button:hover{
  transform:scale(1.1);
}

.gif{
  width:200px;
  margin:15px;
}

.hidden{display:none;}

.correct{
  transform:scale(1.3);
}

.wrong{
  transform:scale(0.7);
  opacity:.6;
}

input{
  padding:10px;
  font-size:18px;
  border-radius:10px;
  border:1px solid pink;
  text-align:center;
}
</style>
</head>

<body>

<div class="box">

<!-- STEP 1 -->
<div id="step1">

<h1>Happy Valentine Mbaioh 💖</h1>
<h2>My Babie 😘</h2>

<!-- Initial teddy bear - happy/playful -->
<img id="introTeddy" class="gif" src="https://media.giphy.com/media/l4pSWPz4ZbLzJgYgE/giphy.gif">
<!-- This GIF shows a happy, dancing/waving teddy bear -->

<p>Will you be my Valentine? 😏</p>

<button id="yesBtn" onclick="startQuiz()">YES ❤️</button>
<button id="noBtn" onclick="growYes()">NO 😭</button>

<p id="dare" class="hidden">😈 I dare you to pick no again</p>

</div>


<!-- STEP 2 QUIZ -->
<div id="quiz" class="hidden">

<h2>Prove you're my real Babie 💘</h2>
<!-- Quiz teddy bear - neutral, will change based on answer -->
<img id="quizGif" class="gif" src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif">
<!-- This GIF is a placeholder for a neutral teddy. It will be updated by JS. -->

<div id="questionBox"></div>

</div>


<!-- STEP 3 GIFT -->
<div id="gift" class="hidden">

<h1>🎁 You unlocked a Valentine Gift 🎁</h1>

<p style="text-align:left; font-size:18px; line-height:1.6">

💌 <b>My babie,</b><br><br>

There are nights when silence speaks your name louder than any voice ever could. In that quiet, I find myself tracing the memory of your laughter, the way it once wrapped around my world like sunrise wraps around the sky. Loving you was never a choice I made once — it was a choice my heart kept making every single day, even after you were gone. 💭❤️<br><br>

I still carry you in the softest corners of my thoughts, where time cannot reach and distance cannot steal. You were not just someone I loved; you were the poem my soul learned by heart. Every word you ever spoke to me still echoes like a melody unfinished, waiting for its final note. And I confess, I have waited — not with bitterness, not with anger, but with a hope so gentle it almost hurts to hold. 🌙✨<br><br>

I do not wish to change who you are; I only wish that life may guide you to see what we could still be. Love, when it is true, does not vanish when doors close. It lingers like perfume on an empty scarf, like warmth left behind in a chair. Mine for you never faded. It simply learned how to be patient. 🌹<br><br>

If someday your heart grows tired of wandering and longs for a place that knows its rhythm, I want you to remember mine. It has always known your name. It has always spoken your language. And if you choose me again, you will not find reproach here — only open arms, steady as the horizon, ready to hold you like the first time, only deeper, only wiser, only truer. 🤍<br><br>

Until that day, I remain here — loving you quietly, faithfully, endlessly — like the moon loves the tide, even when the tide drifts away. 🌙🌊<br><br>

<b>Forever yours 💞</b>

</p>

</div>

</div>


<script>
let yesSize=1;
let introTeddy = document.getElementById("introTeddy"); // Get the intro teddy bear
let quizGif = document.getElementById("quizGif"); // Get the quiz teddy bear

function growYes(){
  yesSize+=0.3;
  document.getElementById("yesBtn").style.transform="scale("+yesSize+")";
  document.getElementById("dare").classList.remove("hidden");
  introTeddy.src = "https://media.giphy.com/media/OPU6wzx8JrHna/giphy.gif"; // Teddy cries
}

function startQuiz(){
  document.getElementById("step1").classList.add("hidden");
  document.getElementById("quiz").classList.remove("hidden");
  quizGif.src = "https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif"; // Reset quiz teddy to neutral
  showQuestion();
}

let q=0;

const questions=[
{
q:"What is my favorite color?",
answers:["Blue","Green","Red","Black"],
correct:"Green"
},
{
q:"When did we start dating?",
answers:["18/jun/2024","1/jan/2024","14/feb/2024","10/may/2024"],
correct:"18/jun/2024"
},
{
q:"How much do u love me?",
answers:["Small small","Normal","Paka paka","Average"],
correct:"Paka paka"
}
];

function showQuestion(){
let current=questions[q];

let html="<h3>"+current.q+"</h3>";
html += "<div class='quiz-options'>"; // Wrap buttons for better layout
current.answers.forEach(ans=>{
html+=`<button onclick="checkAnswer('${ans}')">${ans}</button>`;
});
html += "</div>"; // Close quiz-options div

document.getElementById("questionBox").innerHTML=html;
}

function checkAnswer(ans){
let gif=document.getElementById("quizGif");

if(ans===questions[q].correct){
gif.classList.remove("wrong");
gif.classList.add("correct");
gif.src="https://media.giphy.com/media/111ebonMs90YLu/giphy.gif"; // Happy teddy
// You might want to add a temporary "bigger" animation here if the GIF doesn't do it

setTimeout(()=>{
gif.classList.remove("correct");
q++;

if(q<questions.length){
showQuestion();
}else{
document.getElementById("quiz").classList.add("hidden");
document.getElementById("gift").classList.remove("hidden");
// Trigger confetti explosion here
}

},900);

}else{
gif.classList.remove("correct");
gif.classList.add("wrong");
gif.src="https://media.giphy.com/media/OPU6wzx8JrHna/giphy.gif"; // Sad/crying teddy
}
}
</script>

</body>
</html>
