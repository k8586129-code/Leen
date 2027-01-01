
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>لِين LEEN</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#fafafa;color:#262626;font-family:Arial,sans-serif}
header{background:white;border-bottom:1px solid #eee;padding:16px;position:sticky;top:0;z-index:5}
.logo{text-align:center;font-size:27px;font-weight:bold}
.page{max-width:500px;margin:auto;padding-bottom:75px}
.hidden{display:none!important}
input,textarea{width:100%;padding:13px;margin:7px 0;border:1px solid #ddd;border-radius:10px;font-size:15px}
button{border:0;border-radius:9px;padding:12px;background:#292929;color:white;font-size:15px;cursor:pointer}
.card{background:white;border:1px solid #eee;margin:12px 0;padding:15px;border-radius:12px}
.auth{margin:45px 15px;padding:25px;border-radius:20px;background:white;text-align:center}
.auth button{width:100%;margin-top:10px}
.auth a{color:#555;cursor:pointer;text-decoration:underline}
.stories{display:flex;gap:13px;overflow-x:auto;padding:16px;background:white}
.story{text-align:center;min-width:65px;font-size:12px}
.circle{width:59px;height:59px;border:3px solid #bbb;border-radius:50%;display:grid;place-items:center;font-size:25px;margin:auto auto 5px}
.post-head{display:flex;align-items:center;gap:10px;margin-bottom:12px}
.avatar{width:38px;height:38px;border-radius:50%;background:#eee;display:grid;place-items:center}
.post img{width:100%;max-height:400px;object-fit:cover;border-radius:5px}
.actions{display:flex;gap:15px;margin-top:12px}
.actions button{background:white;color:#333;padding:5px;font-size:20px}
nav{position:fixed;bottom:0;left:0;right:0;background:white;border-top:1px solid #ddd;display:flex;justify-content:space-around;padding:12px;z-index:8}
nav button{background:white;color:#333;font-size:22px;padding:5px}
.muted{color:#888;font-size:13px}
</style>
</head>
<body>
<header><div class="logo">لِين LEEN</div></header>
<div class="page">

<section id="login" class="auth">
<h2>مرحباً بعودتك 🤍</h2>
<input id="lu" placeholder="اسم المستخدم">
<input id="lp" type="password" placeholder="كلمة المرور">
<button onclick="signin()">تسجيل الدخول</button>
<p>ليس لديك حساب؟ <a onclick="show('register')">إنشاء حساب</a></p>
</section>

<section id="register" class="auth hidden">
<h2>إنشاء حساب جديد</h2>
<input id="rn" placeholder="الاسم الظاهر">
<input id="ru" placeholder="اسم المستخدم">
<input id="rp" type="password" placeholder="كلمة المرور">
<button onclick="signup()">إنشاء الحساب</button>
<p><a onclick="show('login')">العودة لتسجيل الدخول</a></p>
</section>

<section id="home" class="hidden">
<div class="stories" id="stories">
<div class="story" onclick="addStory()"> <div class="circle">＋</div>قصتك</div>
</div>
<div class="card">
<h3>ماذا تريد أن تنشر؟</h3>
<textarea id="postText" placeholder="اكتب شيئاً جميلاً..."></textarea>
<input id="postImage" type="file" accept="image/*">
<button onclick="publish()">نشر</button>
</div>
<div id="feed"></div>
</section>

<section id="search" class="hidden">
<div class="card">
<h2>البحث 🔍</h2>
<input id="searchText" placeholder="ابحث عن مستخدم..." oninput="searchUsers()">
<div id="searchResults"></div>
</div>
</section>

<section id="profile" class="hidden">
<div class="card" style="text-align:center">
<div class="circle">👤</div>
<h2 id="profileName"></h2>
<p id="profileUser" class="muted"></p>
<p>أهلاً بك في لِين 🤍</p>
<button onclick="show('home')">العودة للرئيسية</button>
</div>
</section>

<section id="messages" class="hidden">
<div class="card">
<h2>الرسائل 💬</h2>
<p>ستتوفر المحادثات عند ربط قاعدة بيانات وخدمة رسائل حقيقية.</p>
</div>
</section>

</div>

<nav id="nav" class="hidden">
<button onclick="show('home')">⌂</button>
<button onclick="show('search')">⌕</button>
<button onclick="show('messages')">✉</button>
<button onclick="show('profile')">♙</button>
<button onclick="logout()">خروج</button>
</nav>

<script>
let current=null;
let posts=[];
let stories=[];
function show(id){
['login','register','home','search','profile','messages'].forEach(x=>document.getElementById(x).classList.add('hidden'));
document.getElementById(id).classList.remove('hidden');
document.getElementById('nav').classList.toggle('hidden',!current);
if(id==='profile'&&current){
profileName.textContent=current.name;
profileUser.textContent='@'+current.user;
}
}
function signup(){
let name=rn.value.trim(),user=ru.value.trim(),pass=rp.value;
if(!name||!user||!pass)return alert('املئي جميع الخانات');
let accounts=JSON.parse(localStorage.getItem('leenAccounts')||'{}');
if(accounts[user])return alert('اسم المستخدم موجود');
accounts[user]={name,pass};
localStorage.setItem('leenAccounts',JSON.stringify(accounts));
alert('تم إنشاء الحساب، سجلي الدخول');
show('login');
}
function signin(){
let accounts=JSON.parse(localStorage.getItem('leenAccounts')||'{}');
let a=accounts[lu.value.trim()];
if(!a||a.pass!==lp.value)return alert('بيانات الدخول غير صحيحة');
current={user:lu.value.trim(),name:a.name};
show('home');render();
}
function logout(){current=null;show('login')}
function publish(){
let text=postText.value.trim();
let file=postImage.files[0];
if(!text&&!file)return alert('اكتبي منشوراً أو اختاري صورة');
let save=(img='')=>{
posts.unshift({name:current.name,user:current.user,text,img,likes:0,comments:[]});
postText.value='';postImage.value='';render();
};
if(file){
let reader=new FileReader();
reader.onload=()=>save(reader.result);
reader.readAsDataURL(file);
}else save();
}
function render(){
feed.innerHTML='';
posts.forEach((p,i)=>{
let d=document.createElement('div');
d.className='card post';
let head=document.createElement('div');
head.className='post-head';
head.innerHTML='<div class="avatar">👤</div><b></b>';
head.querySelector('b').textContent=p.name;
d.appendChild(head);
if(p.img){let img=document.createElement('img');img.src=p.img;d.appendChild(img)}
let txt=document.createElement('p');txt.textContent=p.text;d.appendChild(txt);
let actions=document.createElement('div');actions.className='actions';
let like=document.createElement('button');like.textContent='♡ '+p.likes;
like.onclick=()=>{p.likes++;render()};
actions.appendChild(like);d.appendChild(actions);
let input=document.createElement('input');input.placeholder='اكتب تعليقاً...';
let btn=document.createElement('button');btn.textContent='تعليق';
btn.onclick=()=>{if(input.value.trim()){p.comments.push(input.value.trim());input.value='';render()}};
d.appendChild(input);d.appendChild(btn);
p.comments.forEach(c=>{let line=document.createElement('p');line.textContent='💬 '+c;d.appendChild(line)});
feed.appendChild(d);
});
renderStories();
}
function addStory(){
let s=prompt('اكتب قصتك');
if(s){stories.push({name:current.name,text:s});renderStories()}
}
function renderStories(){
let area=document.getElementById('stories');
area.innerHTML='<div class="story" onclick="addStory()"><div class="circle">＋</div>قصتك</div>';
stories.forEach(s=>{
let d=document.createElement('div');d.className='story';
d.innerHTML='<div class="circle">🤍</div>';
let t=document.createElement('span');t.textContent=s.name;d.appendChild(t);
d.onclick=()=>alert(s.text);area.appendChild(d);
});
}
function searchUsers(){
let q=searchText.value.toLowerCase();
let accounts=JSON.parse(localStorage.getItem('leenAccounts')||'{}');
searchResults.innerHTML='';
Object.keys(accounts).filter(u=>u.toLowerCase().includes(q)||accounts[u].name.toLowerCase().includes(q)).forEach(u=>{
let p=document.createElement('p');p.textContent=accounts[u].name+' @'+u;searchResults.appendChild(p);
});
}
</script>
</body>
</html>
