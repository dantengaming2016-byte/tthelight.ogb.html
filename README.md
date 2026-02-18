<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>LightTV.ogb</title>
<style>
body{background:#111;color:white;font-family:Arial;text-align:center}
.box{border:1px solid #333;padding:15px;margin:15px}
input,button{padding:8px;margin:5px}
button{cursor:pointer}
video{max-width:90%}
a{color:#4ea3ff;cursor:pointer;text-decoration:underline}
</style>
</head>
<body>

<h1>LightTV.ogb</h1>

<div id="loginBox" class="box">
  <h3>Login / Sign up</h3>
  <input id="u" placeholder="username"><br>
  <input id="p" type="password" placeholder="password"><br>
  <button id="loginBtn">Login</button>
  <button id="signupBtn">Sign up</button>
</div>

<div id="app" style="display:none">

<h3>
Welcome <span id="me"></span><br>
<a id="viewChannel">View your channel</a> |
<a id="backHome" style="display:none">Back to home</a>
</h3>

<div class="box" id="channelBox">
  <h3>Channel: <span id="channelName"></span></h3>
  Followers: <span id="followers"></span><br><br>
  <button id="followBtn">Follow</button>
</div>

<div class="box">
  <h3>Upload video</h3>
  <input id="videoTitle" placeholder="video name"><br>
  <input id="videoFile" type="file" accept="video/*"><br>
  <button id="uploadBtn">Upload</button>
</div>

<div id="videos"></div>

<script>
document.addEventListener("DOMContentLoaded", function(){

let db = JSON.parse(localStorage.getItem("lighttv"));

if(!db){
  db = {
    users:{
      "dante":{password:"2016",following:false}
    },
    channelFollowers:{
      "dante":1000
    },
    mainFollowers:1000,
    videos:[],
    bans:{}
  };
  save();
}

/* ---- fix old saved data ---- */
if(!db.channelFollowers) db.channelFollowers = {};
if(db.channelFollowers["dante"] === undefined) db.channelFollowers["dante"] = 1000;
if(db.mainFollowers === undefined) db.mainFollowers = 1000;

let currentUser = null;
let showMyChannel = false;

function save(){
  localStorage.setItem("lighttv", JSON.stringify(db));
}

/* ---------- ban ---------- */
function isBanned(){
  let b = db.bans[currentUser];
  if(!b) return false;

  if(Date.now() > b){
    delete db.bans[currentUser];
    save();
    return false;
  }
  return true;
}

/* ---------- auth ---------- */
function login(){
  const user = document.getElementById("u").value.trim();
  const pass = document.getElementById("p").value;

  if(!db.users[user]){
    alert("User not found");
    return;
  }

  if(db.users[user].password !== pass){
    alert("Wrong password");
    return;
  }

  enter(user);
}

function signup(){
  const user = document.getElementById("u").value.trim();
  const pass = document.getElementById("p").value;

  if(!user || !pass){
    alert("Fill both boxes");
    return;
  }

  if(db.users[user]){
    alert("User already exists");
    return;
  }

  db.users[user] = {password:pass, following:false};
  db.channelFollowers[user] = 0;

  save();
  enter(user);
}

function enter(user){
  currentUser = user;
  document.getElementById("loginBox").style.display="none";
  document.getElementById("app").style.display="block";
  document.getElementById("me").innerText=user;
  render();
}

/* ---------- follow ---------- */
function follow(){
  if(db.users[currentUser].following) return;

  db.users[currentUser].following = true;
  db.mainFollowers++;

  save();
  render();
}

/* ---------- upload ---------- */
function upload(){
  if(isBanned()){
    alert("You are banned for today");
    return;
  }

  const title = document.getElementById("videoTitle").value.trim();
  const file  = document.getElementById("videoFile").files[0];

  if(!title || !file){
    alert("Pick a video and name it");
    return;
  }

  const url = URL.createObjectURL(file);

  db.videos.push({
    title:title,
    videoUrl:url,
    owner:currentUser,
    comments:[]
  });

  document.getElementById("videoTitle").value="";
  document.getElementById("videoFile").value="";

  save();
  render();
}

/* ---------- render ---------- */
function render(){

  if(showMyChannel){
    document.getElementById("channelName").innerText = currentUser;
    document.getElementById("followers").innerText =
      db.channelFollowers[currentUser] || 0;

    document.getElementById("followBtn").style.display="none";
    document.getElementById("backHome").style.display="inline";
  }else{
    document.getElementById("channelName").innerText = "dantegaming2016";
    document.getElementById("followers").innerText = db.mainFollowers;

    document.getElementById("followBtn").style.display="inline";
    document.getElementById("followBtn").disabled =
      db.users[currentUser].following;

    document.getElementById("backHome").style.display="none";
  }

  let list = db.videos;

  if(showMyChannel){
    list = db.videos.filter(v => v.owner === currentUser);
  }

  let html = "";

  list.forEach((v,i)=>{
    html += `
      <div class="box">
        <b>${v.title}</b><br><br>
        <video controls>
          <source src="${v.videoUrl}">
        </video>
        <br><br>
        <input id="c${i}" placeholder="comment">
        <button class="commentBtn" data-i="${i}">Send</button>
        <div>${v.comments.join("<br>")}</div>
      </div>
    `;
  });

  document.getElementById("videos").innerHTML = html;

  document.querySelectorAll(".commentBtn").forEach(btn=>{
    btn.addEventListener("click",()=>{
      sendComment(parseInt(btn.dataset.i));
    });
  });
}

/* ---------- comments ---------- */
function sendComment(i){
  if(isBanned()){
    alert("You are banned for today");
    return;
  }

  const text = document.getElementById("c"+i).value.trim();
  if(!text) return;

  let bad = ["hate","idiot","stupid","ugly","kill"];
  let low = text.toLowerCase();

  for(let w of bad){
    if(low.includes(w)){
      db.bans[currentUser] = Date.now() + 86400000;
      save();
      alert("Mean comment. You are banned for 1 day.");
      return;
    }
  }

  let realIndex = i;

  if(showMyChannel){
    let mine = db.videos.filter(v => v.owner === currentUser);
    let vid = mine[i];
    realIndex = db.videos.indexOf(vid);
  }

  db.videos[realIndex].comments.push(currentUser + ": " + text);
  save();
  render();
}

/* ---------- button hooks ---------- */
document.getElementById("loginBtn").addEventListener("click",login);
document.getElementById("signupBtn").addEventListener("click",signup);
document.getElementById("followBtn").addEventListener("click",follow);
document.getElementById("uploadBtn").addEventListener("click",upload);

document.getElementById("viewChannel").addEventListener("click",()=>{
  showMyChannel = true;
  render();
});

document.getElementById("backHome").addEventListener("click",()=>{
  showMyChannel = false;
  render();
});

});
</script>

</div>
</body>
</html>
