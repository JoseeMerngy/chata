<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Joseph's Chat Room</title>
<style>
*{box-sizing:border-box}body{background:#f2f9ff;font-family:Arial,sans-serif;margin:0;padding:15px}
.container{max-width:500px;margin:20px auto;background:#fff;border-radius:16px;box-shadow:0 4px 20px rgba(0,0,0,.15);padding:20px}
h2{text-align:center;color:#0a58ca}input,button{width:100%;padding:13px;margin:8px 0;border:1px solid #ccc;border-radius:10px;font-size:16px}
button{background:#0a58ca;color:#fff;border:none;font-weight:bold;cursor:pointer}
.link-btn{background:none;color:#0a58ca;text-decoration:underline}
.chat-box{height:350px;overflow-y:auto;border:1px solid #ddd;border-radius:12px;padding:10px;background:#f8fbff}
.message{max-width:80%;padding:10px 13px;margin:7px 0;border-radius:16px;clear:both;word-wrap:break-word}
.sent{background:#0a58ca;color:#fff;float:right;border-bottom-right-radius:4px}
.received{background:#e9ecef;color:#111;float:left;border-bottom-left-radius:4px}
.top-bar{display:flex;justify-content:space-between;align-items:center;gap:10px}
.top-bar button{width:auto;padding:9px 14px}.userBtn{background:#eef6ff;color:#0a58ca;text-align:left}
small{opacity:.75}
</style>
</head>
<body>
<div class="container">
<h2>💬 Joseph's Chat Room</h2>

<div id="login-section">
<input id="login-id" inputmode="numeric" maxlength="4" placeholder="Your 4-digit ID">
<input id="login-name" placeholder="Your Name">
<button onclick="loginUser()">Login</button>
<p>No account? <button class="link-btn" onclick="showRegister()">Create one</button></p>
</div>

<div id="register-section" style="display:none">
<input id="register-id" inputmode="numeric" maxlength="4" placeholder="Create 4-digit ID e.g. 1234">
<input id="register-name" placeholder="Your Name">
<button onclick="registerUser()">Register</button>
<button onclick="showLogin()">Back to Login</button>
</div>

<div id="dashboard" style="display:none">
<div class="top-bar"><strong id="welcome-msg"></strong><button onclick="logout()">Logout</button></div>
<input id="search-user" placeholder="Search name or ID" oninput="searchUser()">
<button onclick="searchUser()">Search People</button>
<div id="search-results"></div>
</div>

<div id="chat-section" style="display:none">
<div class="top-bar"><strong id="chat-with"></strong><button onclick="backToDashboard()">Back</button></div>
<div class="chat-box" id="chat-box"></div>
<input id="message-input" placeholder="Type message..." onkeydown="if(event.key==='Enter')sendMessage()">
<button onclick="sendMessage()">Send</button>
</div>
</div>

<script>
const API="https://tvbnvvcpxwvmxjxrpjqx.supabase.co/rest/v1/";
const KEY="sb_publishable_p3k2XcIGdVzWw-zEacyXlw_GiHSzpPF";
const HEAD={"apikey":KEY,"Content-Type":"application/json","Prefer":"return=representation"};
const $=id=>document.getElementById(id);
let currentUser=null,chattingWith=null,chattingName="",timer=null,lastCount=-1;
try{currentUser=JSON.parse(localStorage.getItem("jr_chat_user")||"null")}catch(e){}

async function api(path,opt={}){
 const r=await fetch(API+path,{...opt,headers:{...HEAD,...(opt.headers||{})}});
 const t=await r.text();
 if(!r.ok)throw new Error(t);
 return t?JSON.parse(t):[];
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
  alert("Registered! Now login");
  $("login-id").value=id;$("login-name").value=name;showLogin();
 }catch(e){alert("Register failed: "+e.message)}
}
async function loginUser(){
 const id=$("login-id").value.trim(),name=$("login-name").value.trim();
 try{
  const users=await api("chat_users?id=eq."+encodeURIComponent(id)+"&select=*");
  if(!users.length||users[0].name.toLowerCase()!==name.toLowerCase())return alert("Invalid ID or name");
  currentUser=users[0];
  localStorage.setItem("jr_chat_user",JSON.stringify(currentUser));
  openDashboard();
 }catch(e){alert("Login failed: "+e.message)}
}
function openDashboard(){
 $("login-section").style.display="none";$("register-section").style.display="none";
 $("chat-section").style.display="none";$("dashboard").style.display="block";
 $("welcome-msg").textContent="Hello, "+currentUser.name+" ("+currentUser.id+")";
 searchUser();
}
function logout(){currentUser=null;localStorage.removeItem("jr_chat_user");clearInterval(timer);location.reload()}
async function searchUser(){
 const q=($("search-user").value||"").toLowerCase();
 try{
  const users=await api("chat_users?select=*&order=name.asc");
  const shown=users.filter(u=>u.id!==currentUser.id&&(u.name+" "+u.id).toLowerCase().includes(q));
  $("search-results").innerHTML=shown.length?"":"<p>No people found yet. Tell friends register.</p>";
  shown.forEach(u=>{
   const b=document.createElement("button");b.className="userBtn";
   b.textContent="💬 "+u.name+" ("+u.id+")";
   b.onclick=()=>openChat(u.id,u.name);
   $("search-results").appendChild(b);
  });
 }catch(e){$("search-results").textContent="Error: "+e.message}
}
function openChat(id,name){
 chattingWith=id;chattingName=name;lastCount=-1;
 $("dashboard").style.display="none";$("chat-section").style.display="block";
 $("chat-with").textContent="Chatting with "+name;
 loadMessages();clearInterval(timer);timer=setInterval(loadMessages,2000);
}
function backToDashboard(){chattingWith=null;clearInterval(timer);openDashboard()}
async function loadMessages(){
 if(!chattingWith)return;
 try{
  const msgs=await api("chat_messages?select=*&order=created_at.asc&or=(and(from_id.eq."+currentUser.id+",to_id.eq."+chattingWith+"),and(from_id.eq."+chattingWith+",to_id.eq."+currentUser.id+"))");
  if(msgs.length===lastCount)return;lastCount=msgs.length;
  const box=$("chat-box");box.innerHTML="";
  msgs.forEach(m=>{
   const d=document.createElement("div");
   d.className="message "+(m.from_id===currentUser.id?"sent":"received");
   d.textContent=m.text;
   const s=document.createElement("small");s.textContent=" "+new Date(m.created_at).toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"});
   d.appendChild(document.createElement("br"));d.appendChild(s);box.appendChild(d);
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
