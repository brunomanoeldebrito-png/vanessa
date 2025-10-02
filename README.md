<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Rotina de Vanessa</title>
<meta name="theme-color" content="#4CAF50">
<style>
body { font-family: Arial, sans-serif; background:#f2f2f2; margin:0; padding:0; }
.login-box, .content { max-width:600px; margin:50px auto; background:white; padding:20px; border-radius:10px; box-shadow:0 0 10px #aaa; text-align:center; }
input[type="password"] { padding:10px; width:80%; margin:10px 0; border-radius:5px; border:1px solid #ccc; }
button { padding:10px; background:#4CAF50; color:white; border:none; border-radius:5px; cursor:pointer; width:100%; margin-top:10px; }
button:hover { background:#45a049; }
.error { color:red; margin-top:10px; }
h1 { text-align:center; color:#333; }
.card { display:flex; align-items:center; padding:10px; margin:10px 0; border-radius:5px; color:white; font-weight:bold; }
.manha { background:#2196F3; }
.tarde { background:#4CAF50; }
.noite { background:#FF9800; }
.card img { width:50px; height:50px; border-radius:50%; margin-right:10px;
  filter: grayscale(1) contrast(1.2) brightness(1.1) saturate(1.2); 
}
.card span { flex:1; }
.highlight { border:2px solid #FFD700; }
.passed { text-decoration: line-through; opacity:0.6; }
</style>
</head>
<body>

<!-- Tela de login -->
<div class="login-box" id="loginBox">
  <h2>Digite a senha</h2>
  <input type="password" id="senhaInput" placeholder="Senha">
  <button onclick="verificarSenha()">Entrar</button>
  <div class="error" id="errorMsg"></div>
</div>

<!-- Conteúdo da rotina -->
<div class="content" id="contentDiv" style="display:none;">
  <h1>Rotina de Vanessa - Julia</h1>
  <div id="rotinaCards"></div>
  <button onclick="requestNotif()">Ativar Notificações</button>
</div>

<!-- Firebase SDK -->
<script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.22.1/firebase-messaging-compat.js"></script>

<script>
// --- Login ---
function verificarSenha(){
  const senha = document.getElementById('senhaInput').value;
  if(senha === 'nessa'){
    localStorage.setItem('acessoLiberado', 'sim');
    mostrarRotina();
  } else {
    document.getElementById('errorMsg').innerText = 'Senha incorreta!';
  }
}

function mostrarRotina(){
  document.getElementById('loginBox').style.display = 'none';
  document.getElementById('contentDiv').style.display = 'block';
}

if(localStorage.getItem('acessoLiberado') === 'sim'){
  mostrarRotina();
}

// --- Rotina ---
const rotina = [
  {hora:"05:30", atividade:"Acorda", tipo:"manha", icone:"🌞"},
  {hora:"07:00", atividade:"Vai para o trabalho", tipo:"manha", icone:"💼"},
  {hora:"08:00", atividade:"Brinca com Julia", tipo:"manha", icone:"🎾"},
  {hora:"10:00", atividade:"Dar banho em Julia", tipo:"manha", icone:"🛁"},
  {hora:"10:30", atividade:"Desce", tipo:"manha", icone:"⬇️"},
  {hora:"11:40", atividade:"Sobe e dá banho em Julia", tipo:"manha", icone:"⬆️🛁"},
  {hora:"12:00", atividade:"Dar comida para Julia", tipo:"tarde", icone:"🍽️"},
  {hora:"13:00", atividade:"Bota Julia para dormir", tipo:"tarde", icone:"💤"},
  {hora:"14:15", atividade:"Acorda Julia", tipo:"tarde", icone:"🌞"},
  {hora:"15:00", atividade:"Brinca com Julia lá embaixo", tipo:"tarde", icone:"🎾"},
  {hora:"16:30", atividade:"Sobe e dá banho em Julia", tipo:"tarde", icone:"⬆️🛁"},
  {hora:"16:50", atividade:"Janta", tipo:"tarde", icone:"🍽️"},
  {hora:"17:15", atividade:"Espera a mãe de Julia chegar", tipo:"tarde", icone:"👩‍👧"}
];

const container=document.getElementById("rotinaCards");
rotina.forEach(item=>{
  const div=document.createElement("div");
  div.className="card "+item.tipo;
  div.id="card-"+item.hora.replace(":","");
  div.innerHTML = `<img src="sua-foto.jpg" alt="Vanessa"> ${item.icone} <span>${item.hora} - ${item.atividade}</span>`;
  container.appendChild(div);
});

// --- Firebase ---
const firebaseConfig={
  apiKey:"SUA_API_KEY",
  authDomain:"SEU_PROJETO.firebaseapp.com",
  projectId:"SEU_PROJETO",
  storageBucket:"SEU_PROJETO.appspot.com",
  messagingSenderId:"SEU_ID_REMETENTE",
  appId:"SEU_APP_ID"
};
firebase.initializeApp(firebaseConfig);
const messaging=firebase.messaging();

// Pede permissão e pega token
function requestNotif(){
  Notification.requestPermission().then(permission=>{
    if(permission==="granted"){
      messaging.getToken().then(token=>{
        console.log("Token Firebase:", token);
        alert("Notificações ativadas!");
        // Salve esse token no Firebase para enviar mensagens de rotina
      });
    }
  });
}

// Mensagens quando o app está aberto
messaging.onMessage(payload=>{
  new Notification(payload.notification.title,{body:payload.notification.body,icon:'icon-192.png'});
});

// --- Verificação da rotina local (somente com aba aberta) ---
function verificarHorario(){
  const agora=new Date();
  const horaAtual=agora.getHours().toString().padStart(2,'0')+":"+agora.getMinutes().toString().padStart(2,'0');
  const diaSemana=agora.getDay();

  rotina.forEach(item=>{
    const card=document.getElementById("card-"+item.hora.replace(":",""));
    if(horaAtual===item.hora && !item.jaAvisado && diaSemana>=1 && diaSemana<=5){
      item.jaAvisado=true;
      card.classList.add("highlight");
      const audio=new Audio('https://www.soundjay.com/buttons/beep-07.mp3');
      audio.play();
      if(Notification.permission==="granted"){
        new Notification("Rotina de Vanessa",{body:item.atividade,icon:'icon-192.png'});
      }else{
        alert(item.atividade);
      }
    }
    if(horaAtual>item.hora){
      card.classList.add("passed");
    }
  });
}
setInterval(verificarHorario,60000);
verificarHorario();
</script>

</body>
</html>
