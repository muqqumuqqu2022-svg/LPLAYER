# LPLAYER
Video player
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>LPlayer — Video Player</title>

<meta name="description" content="LPlayer is a simple video player created for school projects using HTML, CSS and JavaScript.">
<meta name="keywords" content="LPlayer, video player, HTML video player, school project">
<meta name="author" content="Your Name">

<style>
body{
  font-family: Arial;
  background:#0f172a;
  color:white;
  margin:0;
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}
.player-box{
  background:#111827;
  padding:25px;
  border-radius:20px;
  width:800px;
  box-shadow:0 0 25px rgba(0,0,0,0.6);
}
h2{
  margin-top:0;
  text-align:center;
  letter-spacing:3px;
  color:#38bdf8;
}
video{
  width:100%;
  border-radius:15px;
  background:black;
}
.controls{
  display:flex;
  align-items:center;
  gap:10px;
  margin-top:10px;
}
button{
  padding:8px 12px;
  border:none;
  border-radius:10px;
  cursor:pointer;
  background:#2563eb;
  color:white;
}
button:hover{background:#1d4ed8}
input[type=range]{flex:1}
.playlist{
  margin-top:15px;
  background:#020617;
  padding:10px;
  border-radius:15px;
  max-height:160px;
  overflow:auto;
}
.playlist div{
  padding:8px;
  cursor:pointer;
  border-bottom:1px solid #1f2937;
}
.playlist div:hover{background:#1f2937}
.active{background:#2563eb}
.file-btn{
  width:100%;
  margin-top:10px;
  background:#059669;
}
.file-btn:hover{background:#047857}
</style>

</head>
<body>

<div class="player-box">
  <h2>LPLAYER</h2>

  <video id="video" controls>
    <source id="source">
    Your browser does not support video.
  </video>

  <div class="controls">
    <button onclick="prevVideo()">⏮ Prev</button>
    <button onclick="togglePlay()">⏯ Play / Pause</button>
    <button onclick="nextVideo()">⏭ Next</button>

    <input type="range" id="progress" min="0" max="100" value="0">
    <input type="range" id="volume" min="0" max="1" step="0.1" value="1">
  </div>

  <button class="file-btn" onclick="fileInput.click()">📁 Add Videos</button>
  <input type="file" id="fileInput" accept="video/*" multiple hidden>

  <div class="playlist" id="playlist"></div>
</div>

<script>
let fileInput = document.getElementById("fileInput");
let video = document.getElementById("video");
let source = document.getElementById("source");
let playlistBox = document.getElementById("playlist");
let progress = document.getElementById("progress");
let volume = document.getElementById("volume");
let videos = [];
let current = 0;

fileInput.onchange = e => {
  videos = Array.from(e.target.files);
  loadPlaylist();
  loadVideo(0);
};

function loadPlaylist(){
  playlistBox.innerHTML = "";
  videos.forEach((v,i)=>{
    let item = document.createElement("div");
    item.textContent = (i+1)+". "+v.name;
    item.onclick = ()=>loadVideo(i);
    if(i===current) item.classList.add("active");
    playlistBox.appendChild(item);
  });
}

function loadVideo(i){
  current = i;
  let url = URL.createObjectURL(videos[i]);
  source.src = url;
  video.load();
  video.play();
  loadPlaylist();
}

function togglePlay(){ video.paused ? video.play() : video.pause(); }
function nextVideo(){ if(videos.length) loadVideo((current+1)%videos.length); }
function prevVideo(){ if(videos.length) loadVideo((current-1+videos.length)%videos.length); }

video.ontimeupdate = ()=>{
  progress.value = (video.currentTime/video.duration)*100 || 0;
};
progress.oninput = ()=>{
  video.currentTime = (progress.value/100)*video.duration;
};
volume.oninput = ()=>{ video.volume = volume.value; };

video.onended = ()=>nextVideo();
</script>

</body>
</html>
