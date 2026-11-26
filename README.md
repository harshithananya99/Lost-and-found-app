# Lost-and-found-app
Bn
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lost & Found</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f3f6fc;color:#172033}
header{background:#2457c5;color:white;padding:20px;text-align:center}
main{max-width:600px;margin:auto;padding:16px}
.card{background:white;padding:17px;margin:12px 0;border-radius:14px;box-shadow:0 2px 9px #0001}
h2{margin-top:0}
input,textarea,select{width:100%;padding:13px;margin:7px 0;border:1px solid #ccd3df;border-radius:9px;font-size:15px}
button{background:#2457c5;color:white;border:0;padding:13px;border-radius:9px;width:100%;font-size:15px;margin:5px 0}
.secondary{background:#e8efff;color:#2457c5}
.hidden{display:none}
.item{border-left:5px solid #2457c5}
small{color:#687386}
nav{display:flex;gap:6px}
nav button{font-size:13px;padding:11px 5px}
</style>
</head>
<body>
<header>
<h1>🔎 Lost & Found</h1>
<p>Find it. Report it. Return it.</p>
</header>
<main>

<section id="auth">
<div class="card">
<h2>Welcome!</h2>
<p>Create an account or sign in.</p>
<input id="name" placeholder="Full name">
<input id="phone" placeholder="Mobile number" type="tel">
<input id="password" placeholder="Password" type="password">
<button onclick="register()">Create Account</button>
<button class="secondary" onclick="login()">Login</button>
</div>
</section>

<section id="app" class="hidden">
<nav>
<button onclick="showPage('home')">Home</button>
<button onclick="showPage('add')">Report</button>
<button onclick="showPage('profile')">Profile</button>
<button onclick="logout()">Logout</button>
</nav>

<div id="home" class="page">
<div class="card">
<h2>Welcome, <span id="welcome"></span>!</h2>
<input id="search" placeholder="Search items..." oninput="renderItems()">
</div>
<div id="items"></div>
</div>

<div id="add" class="page hidden">
<div class="card">
<h2>Report an Item</h2>
<select id="type">
<option value="Lost">Lost Item</option>
<option value="Found">Found Item</option>
</select>
<input id="itemName" placeholder="Item name">
<textarea id="description" placeholder="Describe the item"></textarea>
<input id="location" placeholder="Location">
<button onclick="addItem()">Publish Report</button>
</div>
</div>

<div id="profile" class="page hidden">
<div class="card">
<h2>My Profile</h2>
<p>Name: <b id="profileName"></b></p>
<p>Mobile: <b id="profilePhone"></b></p>
<h3>My Reports</h3>
<div id="myItems"></div>
</div>
</div>
</section>
</main>

<script>
const getUsers=()=>JSON.parse(localStorage.getItem("lf_users")||"[]");
const getItems=()=>JSON.parse(localStorage.getItem("lf_items")||"[]");
let current=null;

function register(){
 let n=document.getElementById("name").value.trim();
 let p=document.getElementById("phone").value.trim();
 let pw=document.getElementById("password").value;
 if(!n||!p||!pw){alert("Fill all fields");return}
 if(!/^[6-9][0-9]{9}$/.test(p)){alert("Enter a valid 10-digit Indian mobile number");return}
 if(pw.length<6){alert("Password must have at least 6 characters");return}
 let users=getUsers();
 if(users.some(u=>u.phone===p)){alert("Account already exists");return}
 users.push({name:n,phone:p,password:pw});
 localStorage.setItem("lf_users",JSON.stringify(users));
 current=users[users.length-1];
 openApp();
}

function login(){
 let p=document.getElementById("phone").value.trim();
 let pw=document.getElementById("password").value;
 let user=getUsers().find(u=>u.phone===p&&u.password===pw);
 if(!user){alert("Incorrect details or account not found");return}
 current=user;openApp();
}

function openApp(){
 document.getElementById("auth").classList.add("hidden");
 document.getElementById("app").classList.remove("hidden");
 document.getElementById("welcome").textContent=current.name;
 document.getElementById("profileName").textContent=current.name;
 document.getElementById("profilePhone").textContent=current.phone;
 showPage("home");renderItems();
}

function showPage(id){
 document.querySelectorAll(".page").forEach(p=>p.classList.add("hidden"));
 document.getElementById(id).classList.remove("hidden");
 if(id==="profile")renderProfile();
}

function addItem(){
 let type=document.getElementById("type").value;
 let title=document.getElementById("itemName").value.trim();
 let desc=document.getElementById("description").value.trim();
 let loc=document.getElementById("location").value.trim();
 if(!title||!loc){alert("Enter item name and location");return}
 let items=getItems();
 items.unshift({id:Date.now(),type,title,desc,loc,phone:current.phone,name:current.name});
 localStorage.setItem("lf_items",JSON.stringify(items));
 document.getElementById("itemName").value="";
 document.getElementById("description").value="";
 document.getElementById("location").value="";
 alert("Report published!");
 showPage("home");renderItems();
}

function renderItems(){
 let q=document.getElementById("search").value.toLowerCase();
 let items=getItems().filter(i=>(i.title+" "+i.loc+" "+i.type).toLowerCase().includes(q));
 document.getElementById("items").innerHTML=items.map(i=>`
 <div class="card item">
 <h3>${escapeHTML(i.title)}</h3>
 <b>${escapeHTML(i.type)} Item</b>
 <p>${escapeHTML(i.desc||"No description")}</p>
 <p>📍 ${escapeHTML(i.loc)}</p>
 <small>Posted by ${escapeHTML(i.name)}</small>
 <p><small>Contact: ${escapeHTML(i.phone)}</small></p>
 ${i.phone===current.phone?`<button class="secondary" onclick="deleteItem(${i.id})">Delete my report</button>`:""}
 </div>`).join("")||'<div class="card">No matching reports found.</div>';
}

function renderProfile(){
 let mine=getItems().filter(i=>i.phone===current.phone);
 document.getElementById("myItems").innerHTML=mine.map(i=>`
 <p>${escapeHTML(i.type)}: ${escapeHTML(i.title)}</p>`).join("")||"No reports yet.";
}

function deleteItem(id){
 if(!confirm("Delete this report?"))return;
 localStorage.setItem("lf_items",JSON.stringify(getItems().filter(i=>i.id!==id)));
 renderItems();renderProfile();
}

function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}

function logout(){
 current=null;
 document.getElementById("app").classList.add("hidden");
 document.getElementById("auth").classList.remove("hidden");
}

</script>
</body>
</html>
