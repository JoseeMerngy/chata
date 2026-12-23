<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Joseph Chat</title>
<meta name="theme-color" content="#0b0f14">
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#0b0f14;color:#fff;font-family:Arial,sans-serif;min-height:100vh}
header{position:sticky;top:0;background:rgba(11,15,20,.95);backdrop-filter:blur(10px);padding:16px;border-bottom:1px solid #1e293b;z-index:5}
.logo{font-size:24px;font-weight:900}.logo span{color:#25D366}
.sub{color:#94a3b8;font-size:13px;margin-top:3px}
.container{max-width:520px;margin:auto;padding:18px 14px 40px}
.card{background:#111827;border:1px solid #1e293b;border-radius:22px;padding:20px;box-shadow:0 15px 40px rgba(0,0,0,.35)}
h2{font-size:26px;margin-bottom:6px}.hint{color:#94a3b8;margin-bottom:16px;line-height:1.4}
input{width:100%;padding:15px;margin:8px 0;background:#0b0f14;color:#fff;border:1px solid #263244;border-radius:14px;font-size:16px;outline:none}
input:focus{border-color:#25D366}
button{width:100%;padding:15px;margin:8px 0;border:none;border-radius:14px;font-size:16px;font-weight:900;cursor:pointer}
.green{background:#25D366;color:#04150a}.dark{background:#1e293b;color:#fff}
.link{background:none;color:#25D366;text-decoration:underline}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:12px}
.top button{width:auto;padding:10px 14px;margin:0}
.avatar{width:46px;height:46px;border-radius:50%;background:#25D366;color:#04150a;display:flex;align-items:center;justify-content:center;font-weight:900;font-size:20px;flex:none}
.userBtn{display:flex;align-items:center;gap:12px;text-align:left;background:#0b0f14;color:#fff;border:1px solid #263244}
.userBtn small{display:block;color:#94a3b8;margin-top:3px}
.chat-box{height:55vh;overflow-y:auto;background:#0b0f14;border:1px solid #263244;border-radius:18px;padding:12px}
.message{max-width:82%;padding:11px 14px;margin:8px 0;border-radius:18px;clear:both;word-wrap:break-word;line-height:1.4}
.sent{background:#25D366;color:#04150a;float:right;border-bottom-right-radius:5px;font-weight:600}
.received{background:#1e293b;color:#fff;float:left;border-bottom-left-radius:5px}
.message small{display:block;opacity:.65;font-size:11px;margin-top:4px;text-align:right}
.sendRow{display:flex;gap:8px}.sendRow input{flex:1}.sendRow button{width:82px}
.badge{display:inline-block;background:rgba(37,211,102,.15);color:#25D366;padding:5px 10px;border-radius:99px;font-size:12px;font-weight:900}
.empty{color:#94a3b8;text-align:center;padding:25px 10px;line-height:1.5}
</style>
</head>
<body>
<header>
<div class="logo">Joseph <span>Chat</span> 💬</div>
<div class="sub">Chat online • Messages update every 2 seconds</div>
</header>

<div class="container">
<div class="card" id="login-section">
<span class="badge">WELCOME BACK</span>
<h2 style="margin-top:12px">Login</h2>
<p class="hint">Use your 4-digit ID and name.</p>
<input id="login-id" inputmode="numeric" maxlength="4" placeholder="4-digit ID e.g. 1234">
<input id="login-name" placeholder="Your name">
<button class="green" onclick="loginUser()">Login →</button>
<button class="link" onclick="showRegister()">No account? Create one</button>
</div>

<div class="card" id="register-section" style="display:none">
<span class="badge">NEW ACCOUNT</span>
<h2 style="margin-top:12px">Register</h2>
<p class="hint">Choose a 4-digit ID nobody else has.</p>
<input id="register-id" inputmode="numeric" maxlength="4" placeholder="Create 4-digit ID">
<input id="register-name" placeholder="Your name">
<button class="green" onclick="registerUser()">Create Account</button>
<button class="dark" onclick="showLogin()">Back to Login</button>
</div>

<div id="dashboard" style="display:none">
<div class="card">
<div class="top"><div><strong id="welcome-msg"></strong><div class="sub">Tap a person to chat</div></div><button class="dark" onclick="logout()">Logout</button></div>
<input id="search-user" placeholder="🔍 Search name or ID" oninput="searchUser()">
<div id="search-results"></div>
</div>
</div>

<div id="chat-section" style="display:none">
<div class="card">
<div class="top"><strong id="chat-with"></strong><button class="dark" onclick="backToDashboard()">← Back</button></div>
<div class="chat-box" id="chat-box"></div>
<div class="sendRow">
<input id="message-input" placeholder="Type message..." onkeydown="if(event.key==='Enter')sendMessage()">
<button class="green" onclick="sendMessage()">Send</button>
</div>
</div>
</div>
</div>

<script>
const API="https://tvbnvvcpxwvmxjxrpjqx.supabase.co/rest/v1/";
const KEY="sb_publishable_p3k2XcIGdVzWw-zEacyXlw_GiHSzpPF";
const HEAD={"apikey":KEY,"Content-Type":"application/json","Prefer":"return=representation"};
const $=id=>document.getElementById(id);
let currentUser=null,chattingWith=null,timer=null,lastCount=-1;
try{currentUser=JSON.parse(localStorage.getItem("jr_chat_user")||"null")}catch(e){}
async function api(path,opt={}){
 const r=await fetch(API+path,{...opt,headers:{...HEAD,...(opt.headers||{})}});
 const t=await r.text();if(!r.ok)throw new Error(t);return t?JSON.parse(t):[];
}
function showRegister(){$("login-section").style.display="none";$("register-section").style.display="block"}
function showLogin(){$("register-section").style.display="none";$("login-section").style.display="block"}
async function registerUser(){
 const id=$("register-id").value.trim(),name=$("register-name").value.trim();
 if(!/^\d{4}$/.test(id)||!name)return alert("Use exactly 4 numbers and your name");
 try{
  const exist=await api("chat_users?id=eq."+id+"&select=*");
  if(exist.length)return alert("That ID is taken, choose another");
  await api("chat_users",{method:"POST",body:JSON.stringify({id,name})});
  alert("Registered! Now login");$("login-id").value=id;$("login-name").value=name;showLogin();
 }catch(e){alert("Register failed: "+e.message)}
}
async function loginUser(){
 const id=$("login-id").value.trim(),name=$("login-name").value.trim();
 try{
  const users=await api("chat_users?id=eq."+encodeURIComponent(id)+"&select=*");
  if(!users.length||users[0].name.toLowerCase()!==name.toLowerCase())return alert("Invalid ID or name");
  currentUser=users[0];localStorage.setItem("jr_chat_user",JSON.stringify(currentUser));openDashboard();
 }catch(e){alert("Login failed: "+e.message)}
}
function openDashboard(){
 $("login-section").style.display="none";$("register-section").style.display="none";
 $("chat-section").style.display="none";$("dashboard").style.display="block";
 $("welcome-msg").textContent="Hello, "+currentUser.name+" ("+currentUser.id+")";searchUser();
}
function logout(){currentUser=null;localStorage.removeItem("jr_chat_user");clearInterval(timer);location.reload()}
async function searchUser(){
 const q=($("search-user").value||"").toLowerCase();
 try{
  const users=await api("chat_users?select=*&order=name.asc");
  const shown=users.filter(u=>u.id!==currentUser.id&&(u.name+" "+u.id).toLowerCase().includes(q));
  $("search-results").innerHTML=shown.length?"":'<div class="empty">No people found yet.<br>Tell friends to register.</div>';
  shown.forEach(u=>{
   const b=document.createElement("button");b.className="userBtn";
   const a=document.createElement("span");a.className="avatar";a.textContent=u.name[0].toUpperCase();
   const d=document.createElement("span");d.textContent=u.name;
   const s=document.createElement("small");s.textContent="ID: "+u.id+" • Tap to chat";d.appendChild(s);
   b.append(a,d);b.onclick=()=>openChat(u.id,u.name);$("search-results").appendChild(b);
  });
 }catch(e){$("search-results").textContent="Error: "+e.message}
}
function openChat(id,name){
 chattingWith=id;lastCount=-1;
 $("dashboard").style.display="none";$("chat-section").style.display="block";
 $("chat-with").textContent="💬 "+name;loadMessages();
 clearInterval(timer);timer=setInterval(loadMessages,2000);
}
function backToDashboard(){chattingWith=null;clearInterval(timer);openDashboard()}
async function loadMessages(){
 if(!chattingWith)return;
 try{
  const msgs=await api("chat_messages?select=*&order=created_at.asc&or=(and(from_id.eq."+currentUser.id+",to_id.eq."+chattingWith+"),and(from_id.eq."+chattingWith+",to_id.eq."+currentUser.id+"))");
  if(msgs.length===lastCount)return;lastCount=msgs.length;
  const box=$("chat-box");box.innerHTML=msgs.length?"":'<div class="empty">No messages yet.<br>Say hi 👋</div>';
  msgs.forEach(m=>{
   const d=document.createElement("div");
   d.className="message "+(m.from_id===currentUser.id?"sent":"received");
   d.textContent=m.text;
   const s=document.createElement("small");
   s.textContent=new Date(m.created_at).toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"});
   d.appendChild(s);box.appendChild(d);
  });
  box.scrollTop=box.scrollHeight;
 }catch(e){console.log(e)}
}
async function sendMessage(){
 const text=$("message-input").value.trim();if(!text)return;
 $("message-input").value="";
 try{
  await api("chat_messages",{method:"POST",body:JSON.stringify({from_id:currentUser.id,to_id:chattingWith,text})});
  lastCount=-1;loadMessages();
 }catch(e){alert("Send failed: "+e.message);$("message-input").value=text}
}
if(currentUser)openDashboard();
</script>
</body>
</html>
