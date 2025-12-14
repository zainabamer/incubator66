<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>حاضنة الأعمال – المعهد التقني الإداري البصرة</title>

<style>
/* ===== ألوان مستخرجة من الشعار ===== */
:root{
  --primary:#1A315C;     /* أزرق داكن */
  --secondary:#C89E45;   /* ذهبي */
  --accent:#4994A7;      /* تركواز */
  --gradient:linear-gradient(135deg,#1A315C,#C89E45);

  --radius:18px;
  --shadow:0 15px 40px rgba(0,0,0,0.3);
  --bg:#070b1a;
  --text-dark:#ffffff;
  --text-light:#cfcfcf;
}

/* ===== Body ===== */
body{
  margin:0;
  font-family:"Cairo",sans-serif;
  background:var(--bg);
  color:var(--text-dark);
  overflow-x:hidden;
}
.hidden{display:none;}

/* ===== Stars ===== */
.star{
  position:absolute;
  width:2px;
  height:2px;
  background:var(--accent);
  border-radius:50%;
  animation:move 12s linear infinite;
}
@keyframes move{
  from{transform:translateY(-10px);}
  to{transform:translateY(900px);}
}

header{
  position:fixed;
  top:0;
  width:100%;
  height:80px;              /* مهم */
  padding:0 7%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  background:rgba(0,0,0,.6);
  backdrop-filter:blur(10px);
  z-index:999;
}

.logo{
  font-size:26px;
  font-weight:900;
  background:var(--gradient);
  -webkit-background-clip:text;
  color:transparent;
}
nav a{
  margin:0 15px;
  color:#fff;
  cursor:pointer;
  font-weight:600;
}
nav a:hover{color:var(--secondary);}

/* ===== Sections ===== */
section{
  padding:140px 8% 80px;
}

/* ===== Hero ===== */
.hero{
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.hero h1{
  font-size:48px;
  background:var(--gradient);
  -webkit-background-clip:text;
  color:transparent;
}
.hero p{
  font-size:20px;
  color:var(--text-light);
}
.btn-start{
  margin-top:30px;
  padding:15px 35px;
  background:var(--gradient);
  border-radius:var(--radius);
  display:inline-block;
  cursor:pointer;
  box-shadow:var(--shadow);
}

/* ===== Features ===== */
.features{text-align:center;}
.features h2{
  font-size:36px;
  color:var(--secondary);
}
.features-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:25px;
}
.feature-card{
  padding:30px;
  background:rgba(255,255,255,.08);
  border-radius:var(--radius);
  border:1px solid rgba(200,158,69,.4);
  transition:.3s;
}
.feature-card:hover{transform:translateY(-8px);}
.feature-card h3{color:var(--accent);}

/* ===== Cards ===== */
.project-card{
  background:rgba(255,255,255,.06);
  padding:20px;
  border-radius:var(--radius);
  border:1px solid rgba(200,158,69,.3);
  box-shadow:var(--shadow);
  position:relative;
}
.project-card h3{color:var(--accent);}
.project-card p{color:var(--text-light);}
.project-card button{
  position:absolute;
  top:10px;
  right:10px;
  background:#b00020;
  color:#fff;
  border:none;
  border-radius:8px;
  cursor:pointer;
}

/* ===== Progress ===== */
.progress{
  background:#222;
  border-radius:10px;
  height:12px;
}
.progress span{
  display:block;
  height:100%;
  width:40%;
  background:linear-gradient(90deg,var(--accent),var(--secondary));
  border-radius:10px;
}

/* ===== Forms ===== */
.box{
  max-width:420px;
  margin:20px auto;
  padding:25px;
  background:rgba(0,0,0,.6);
  border-radius:var(--radius);
}
.box input,.box textarea{
  width:100%;
  padding:10px;
  margin:8px 0;
  background:#10162c;
  border:none;
  color:#fff;
  border-radius:8px;
}
.box button{
  width:100%;
  padding:12px;
  background:var(--gradient);
  border:none;
  border-radius:10px;
  cursor:pointer;
  font-size:16px;
}

/* ===== Footer ===== */
footer{
  padding:30px;
  text-align:center;
  background:var(--primary);
  color:#fff;
  border-top-left-radius:25px;
  border-top-right-radius:25px;
}
.logo-img{
  width:190px;        /* حجم صغير */
  height:auto;
  display:block;
  margin:0 auto;      /* توسيط */
  border-radius:12px; /* نعومة */
}
.services{ display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:20px; margin-top:20px; }
/* ===== تصغير المشروع إذا الشاشة صغيرة ===== */
@media (max-width: 1200px){
  body{
    zoom:0.9;
  }
}

@media (max-width: 992px){
  body{
    zoom:0.85;
  }
}

@media (max-width: 768px){
  body{
    zoom:0.8;
  }
}

@media (max-width: 480px){
  body{
    zoom:0.75;
  }
}

</style>
</head>

<body>

<div id="stars"></div>

<header>
  <div class="logo">حاضنة الأعمال – البصرة</div>
  <nav>
    <a onclick="show('home')">الرئيسية</a>
    <a onclick="show('projects')">المشاريع</a>
    <a onclick="show('login')">تسجيل دخول</a>
  </nav>
</header>

<section id="home">
  <div class="hero">
    <div>
      <h1>ابدأ مستقبلك الريادي</h1>
      <p>منصة لدعم الأفكار وتحويلها إلى مشاريع حقيقية</p>
      <div class="btn-start" onclick="show('projects')">استعراض المشاريع</div>
    </div>
   <img src="WhatsApp Image 2025-12-12 at 11.15.42 PM.jpeg" 
     alt="شعار الحاضنة"
     class="logo-img">

  </div>

  <div class="features">
    <h2>ماذا نقدم؟</h2>
    <div class="features-grid">
      <div class="feature-card">
        <h3>📘 تدريب</h3>
        <p>برامج ريادة أعمال</p>
      </div>
      <div class="feature-card">
        <h3>🎯 إرشاد</h3>
        <p>خبراء متخصصون</p>
      </div>
      <div class="feature-card">
        <h3>🛠 دعم</h3>
        <p>تحويل الفكرة لنموذج</p>
      </div>
    </div>
  </div>
</section>

<section id="projects" class="hidden">
  <h2 style="color:var(--secondary)">مشاريع الطلاب</h2>
  <div class="project-card">
    <h3>مشروع تجريبي</h3>
    <p>طالب – تقنية معلومات</p>
    <div class="progress"><span></span></div>
    <button>حذف</button>
  </div>
</section>

<section id="login" class="hidden">
  <h2 style="color:var(--secondary)">تسجيل الدخول</h2>
  <div class="box">
    <input placeholder="اسم المستخدم">
    <input type="password" placeholder="كلمة المرور">
    <button>دخول</button>
  </div>
</section>
</section>  <section class="section" id="services">
    <h2>خدماتنا</h2>
    <div class="services">
      <div class="service-box"> تدريب وتأهيل</div>
      <div class="service-box"> تحليل كفاءات</div>
      <div class="service-box"> توظيف مباشر</div>
      <div class="service-box"> دعم الشركات</div>
    </div>
  </section>  <section class="section" id="cv">

<footer>
  © حاضنة الأعمال – المعهد التقني الإداري / البصرة
</footer>

<script>
function show(id){
  document.querySelectorAll("section").forEach(s=>s.classList.add("hidden"));
  document.getElementById(id).classList.remove("hidden");
}

/* Stars */
const stars=document.getElementById("stars");
for(let i=0;i<120;i++){
  let s=document.createElement("div");
  s.className="star";
  s.style.left=Math.random()*window.innerWidth+"px";
  s.style.top=Math.random()*window.innerHeight+"px";
  s.style.animationDuration=(Math.random()*8+6)+"s";
  stars.appendChild(s);
}
</script>

</body>
</html>

# incubator66
