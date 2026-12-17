# new-one-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Private Website V1</title>

<style>
:root{
    --bg:#f4f4f4;
    --card:#ffffff;
    --text:#222;
    --accent:#4f8cff;
    --shadow:0 10px 30px rgba(0,0,0,.08);
    --radius:18px;
}

body.dark{
    --bg:#111827;
    --card:#1f2937;
    --text:#f4f4f4;
    --accent:#60a5fa;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,Helvetica,sans-serif;
}

body{
    background:var(--bg);
    color:var(--text);
    transition:.35s;
}

header{
    position:sticky;
    top:0;
    background:var(--card);
    box-shadow:var(--shadow);
    z-index:1000;
}

nav{
    display:flex;
    overflow-x:auto;
    white-space:nowrap;
}

nav button{
    flex:1;
    min-width:90px;
    border:none;
    background:none;
    padding:16px;
    color:var(--text);
    cursor:pointer;
    transition:.3s;
    font-size:15px;
}

nav button:hover,
nav button.active{
    background:var(--accent);
    color:white;
}

main{
    padding:20px;
    max-width:900px;
    margin:auto;
}

.page{
    display:none;
    animation:fade .35s ease;
}

.page.active{
    display:block;
}

.card{
    background:var(--card);
    border-radius:var(--radius);
    padding:20px;
    margin-bottom:20px;
    box-shadow:var(--shadow);
}

.welcome{
    text-align:center;
    padding:40px 20px;
    background:linear-gradient(135deg,var(--accent),#7f5af0);
    color:white;
    border-radius:20px;
    animation:float 3s ease-in-out infinite;
}

.welcome h1{
    margin-bottom:10px;
}

input, textarea{
    width:100%;
    padding:12px;
    margin-top:10px;
    margin-bottom:15px;
    border-radius:10px;
    border:1px solid #ccc;
    background:var(--bg);
    color:var(--text);
}

button.primary{
    background:var(--accent);
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:10px;
    cursor:pointer;
}

.toggle{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px;
    background:var(--bg);
    border-radius:12px;
}

footer{
    text-align:center;
    padding:30px;
    opacity:.7;
}

@keyframes fade{
    from{
        opacity:0;
        transform:translateY(12px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}

@keyframes float{
    0%,100%{
        transform:translateY(0px);
    }
    50%{
        transform:translateY(-8px);
    }
}

@media(max-width:600px){

nav button{
    min-width:110px;
    font-size:14px;
}

}
</style>

</head>
<body>

<header>

<nav>

<button class="tab active" data-page="home">Home</button>
<button class="tab" data-page="about">About</button>
<button class="tab" data-page="projects">Projects</button>
<button class="tab" data-page="blog">Blog</button>
<button class="tab" data-page="contact">Contact</button>
<button class="tab" data-page="settings">Settings</button>

</nav>

</header>

<main>

<section id="home" class="page active">

<div class="welcome">
<h1>👋 Welcome!</h1>
<p>This is your private website.</p>
<p>Version 1 is intentionally simple so it's easy to expand later.</p>
</div>

<div class="card">
<h2>Dashboard</h2>
<p>
You can customize this homepage with widgets, notes, links,
photos, or anything else in future versions.
</p>
</div>

</section>

<section id="about" class="page">

<div class="card">
<h2>About</h2>

<p>
This page is for information about yourself or your website.
</p>

<p style="margin-top:15px;">
Replace this placeholder with your own bio whenever you're ready.
</p>

</div>

</section>

<section id="projects" class="page">

<div class="card">
<h2>Projects</h2>

<ul style="padding-left:20px;line-height:2;">
<li>🚀 Project Placeholder 1</li>
<li>📱 Project Placeholder 2</li>
<li>💡 Future Project</li>
</ul>

</div>

</section>

<section id="blog" class="page">

<div class="card">

<h2>Blog</h2>

<p>
Your future blog posts will appear here.
</p>

</div>

</section>

<section id="contact" class="page">

<div class="card">

<h2>Contact</h2>

<input placeholder="Your Name">

<input placeholder="Email">

<textarea rows="6" placeholder="Message"></textarea>

<button class="primary">
Send
</button>

<p style="margin-top:15px;font-size:14px;">
(Currently just a placeholder.)
</p>

</div>

</section>

<section id="settings" class="page">

<div class="card">

<h2>Settings</h2>

<div class="toggle">

<span>🌙 Dark Mode</span>

<label>

<input type="checkbox" id="themeToggle">

</label>

</div>

</div>

</section>

</main>

<footer>

Private Website • Version 1

</footer>

<script>
const tabs=document.querySelectorAll(".tab");
const pages=document.querySelectorAll(".page");

tabs.forEach(tab=>{

tab.onclick=()=>{

tabs.forEach(t=>t.classList.remove("active"));
pages.forEach(p=>p.classList.remove("active"));

tab.classList.add("active");

document
.getElementById(tab.dataset.page)
.classList.add("active");

};

});

const toggle=document.getElementById("themeToggle");

if(localStorage.getItem("theme")==="dark"){

document.body.classList.add("dark");
toggle.checked=true;

}

toggle.addEventListener("change",()=>{

if(toggle.checked){

document.body.classList.add("dark");
localStorage.setItem("theme","dark");

}else{

document.body.classList.remove("dark");
localStorage.setItem("theme","light");

}

});
</script>

</body>
</html>