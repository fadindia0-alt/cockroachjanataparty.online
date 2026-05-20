# cockroachjanataparty.online
cockroachjanataparty.online
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Cockroach Janata Party</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
  scroll-behavior:smooth;
}

body{
  background:#f3ebd9;
  color:#1b1816;
  overflow-x:hidden;
}

/* HEADER */

header{
  width:100%;
  padding:18px 7%;
  position:fixed;
  top:0;
  left:0;
  z-index:1000;

  display:flex;
  justify-content:space-between;
  align-items:center;

  background:rgba(243,235,217,0.95);

  backdrop-filter:blur(10px);

  border-bottom:2px solid #d7ccb7;
}

.logo-area{
  display:flex;
  align-items:center;
  gap:15px;
}

.logo-icon{
  width:55px;
  height:55px;

  border-radius:50%;

  display:flex;
  justify-content:center;
  align-items:center;

  background:#ce4a06;

  color:white;

  font-size:28px;
}

.logo-text h2{
  font-size:24px;
  color:#1b1816;
  font-weight:800;
}

.logo-text span{
  font-size:12px;
  color:#6e675b;
}

nav{
  display:flex;
  align-items:center;
  gap:24px;
}

nav a{
  text-decoration:none;
  color:#1b1816;
  font-weight:600;
  transition:0.3s;
}

nav a:hover{
  color:#ce4a06;
}

.join-btn{
  padding:11px 24px;

  background:#ce4a06;

  color:white !important;

  border-radius:5px;

  font-size:14px;

  text-transform:uppercase;

  font-weight:700;
}

/* HERO */

.hero{
  width:100%;
  min-height:100vh;

  display:flex;
  justify-content:center;
  align-items:center;

  text-align:center;

  padding:140px 20px 80px;

  position:relative;

  overflow:hidden;
}

/* MOVING COCKROACH */

.cockroach{
  position:absolute;

  top:18%;

  left:-200px;

  font-size:85px;

  animation:moveCockroach 15s linear infinite;
}

@keyframes moveCockroach{

  0%{
    left:-200px;
    transform:rotate(0deg);
  }

  50%{
    transform:rotate(10deg);
  }

  100%{
    left:110%;
    transform:rotate(0deg);
  }

}

.hero-content{
  max-width:850px;
  z-index:10;
}

.hero-content h1{
  font-size:80px;
  line-height:1.1;
  margin-bottom:25px;
  font-weight:800;
}

.text-orange{
  color:#ce4a06;
}

.text-green{
  color:#0f542e;
  font-style:italic;
}

.hero-content p{
  font-size:22px;
  color:#413c36;
  line-height:1.7;
  margin-bottom:40px;
}

.main-btn{
  display:inline-block;

  padding:16px 38px;

  background:#ce4a06;

  color:white;

  text-decoration:none;

  font-weight:700;

  border-bottom:4px solid #1b1816;
  border-right:4px solid #1b1816;

  transition:0.2s;
}

.main-btn:hover{
  transform:translate(3px,3px);
}

/* SECTION */

section{
  padding:90px 7%;
}

.section-title{
  text-align:center;
  font-size:44px;
  margin-bottom:60px;
  font-weight:800;
}

/* CARDS */

.cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
  gap:30px;
}

.card{
  background:#fcf8f0;

  padding:35px;

  border:2px solid #1b1816;

  box-shadow:6px 6px 0px #1b1816;
}

.card h3{
  color:#ce4a06;
  margin-bottom:18px;
  font-size:24px;
}

.card p{
  color:#413c36;
  line-height:1.8;
}

/* BLOG */

.blog-container{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
  gap:35px;
}

.blog-card{
  background:#fcf8f0;

  border:2px solid #1b1816;

  box-shadow:6px 6px 0px #1b1816;

  overflow:hidden;
}

.blog-card img{
  width:100%;
  height:240px;
  object-fit:cover;

  border-bottom:2px solid #1b1816;
}

.blog-content{
  padding:28px;
}

.blog-content h3{
  color:#0f542e;
  margin-bottom:15px;
  font-size:23px;
}

.blog-content p{
  color:#413c36;
  line-height:1.7;
  margin-bottom:22px;
}

/* COMMUNITY */

.community-box{
  max-width:850px;

  margin:auto;

  background:#fcf8f0;

  padding:55px;

  border:2px solid #1b1816;

  box-shadow:6px 6px 0px #1b1816;

  text-align:center;
}

.community-box h3{
  font-size:36px;
  margin-bottom:20px;
}

.community-box p{
  color:#413c36;
  line-height:1.8;
  margin-bottom:30px;
}

.join-form{
  display:flex;
  flex-direction:column;
  gap:20px;
}

.join-form input,
.join-form textarea{

  width:100%;

  padding:18px;

  border:2px solid #1b1816;

  background:white;

  font-size:16px;

  outline:none;
}

.join-form button{

  padding:18px;

  background:#ce4a06;

  color:white;

  border:none;

  font-size:18px;

  font-weight:700;

  cursor:pointer;

  border-bottom:4px solid #1b1816;
  border-right:4px solid #1b1816;
}

/* FOOTER */

footer{
  background:#e9dcc4;

  padding:40px;

  text-align:center;

  border-top:2px solid #d7ccb7;
}

footer a{
  text-decoration:none;
  color:#0f542e;
  margin:10px;
  font-weight:600;
}

footer p{
  margin-top:15px;
  color:#413c36;
}

/* MOBILE */

@media(max-width:900px){

  nav{
    display:none;
  }

  .hero-content h1{
    font-size:48px;
  }

  .hero-content p{
    font-size:18px;
  }

  .section-title{
    font-size:36px;
  }

  .cockroach{
    font-size:60px;
  }

  .community-box{
    padding:35px;
  }

}

</style>

</head>

<body>

<!-- HEADER -->

<header>

  <div class="logo-area">

    <div class="logo-icon">
      🪳
    </div>

    <div class="logo-text">

      <h2>Cockroach Janata Party</h2>

      <span>The Viral Internet Movement</span>

    </div>

  </div>

  <nav>

    <a href="#">Home</a>

    <a href="#about">About</a>

    <a href="#blog">Blog</a>

    <a href="#community">Community</a>

    <a href="#contact">Contact</a>

    <a href="#community" class="join-btn">
      Join
    </a>

  </nav>

</header>

<!-- HERO -->

<section class="hero">

  <div class="cockroach">
    🪳
  </div>

  <div class="hero-content">

    <h1>
      Cockroach
      <span class="text-orange">Janata</span>
      <span class="text-green">Party</span>
    </h1>

    <p>
      The internet's most viral meme movement.
      Explore trending culture, viral content,
      online entertainment and join the digital revolution.
    </p>

    <a href="#community" class="main-btn">
      JOIN THE REVOLUTION
    </a>

  </div>

</section>

<!-- ABOUT -->

<section id="about">

  <h2 class="section-title">
    About Us
  </h2>

  <div class="cards">

    <div class="card">

      <h3>🔥 Viral Community</h3>

      <p>
        Cockroach Janata Party is a growing internet movement
        focused on memes, trends and digital entertainment.
      </p>

    </div>

    <div class="card">

      <h3>🚀 Internet Culture</h3>

      <p>
        We connect creators, meme lovers and online users
        into one powerful community.
      </p>

    </div>

    <div class="card">

      <h3>🌎 Fast Growing</h3>

      <p>
        Thousands of users are joining our online revolution
        every single day.
      </p>

    </div>

  </div>

</section>

<!-- BLOG -->

<section id="blog">

  <h2 class="section-title">
    Latest Blog Posts
  </h2>

  <div class="blog-container">

    <div class="blog-card">

      <img src="https://images.unsplash.com/photo-1504711434969-e33886168f5c?q=80&w=1200&auto=format&fit=crop">

      <div class="blog-content">

        <h3>
          Why Cockroach Janata Party Is Trending
        </h3>

        <p>
          Discover how this movement became viral
          across the internet.
        </p>

        <a href="#" class="main-btn">
          Read More
        </a>

      </div>

    </div>

    <div class="blog-card">

      <img src="https://images.unsplash.com/photo-1495020689067-958852a7765e?q=80&w=1200&auto=format&fit=crop">

      <div class="blog-content">

        <h3>
          Top Meme Trends of 2026
        </h3>

        <p>
          Explore the latest internet meme culture
          and digital entertainment.
        </p>

        <a href="#" class="main-btn">
          Read More
        </a>

      </div>

    </div>

  </div>

</section>

<!-- COMMUNITY -->

<section id="community">

  <h2 class="section-title">
    Join Our Community
  </h2>

  <div class="community-box">

    <h3>
      Become A Member 🚀
    </h3>

    <p>
      Join thousands of internet users and creators.
    </p>

    <form class="join-form">

      <input type="text" placeholder="Enter Your Name">

      <input type="email" placeholder="Enter Your Email">

      <textarea rows="5" placeholder="Why do you want to join?"></textarea>

      <button type="submit">
        Join Community
      </button>

    </form>

  </div>

</section>

<!-- CONTACT -->

<section id="contact">

  <h2 class="section-title">
    Contact Us
  </h2>

  <div class="community-box">

    <form class="join-form">

      <input type="text" placeholder="Your Name">

      <input type="email" placeholder="Your Email">

      <textarea rows="5" placeholder="Your Message"></textarea>

      <button type="submit">
        Send Message
      </button>

    </form>

  </div>

</section>

<!-- FOOTER -->

<footer>

  <div>

    <a href="#">About</a>

    <a href="#">Privacy Policy</a>

    <a href="#">Terms & Conditions</a>

    <a href="#">Contact</a>

  </div>

  <p>
    © 2026 Cockroach Janata Party | All Rights Reserved
  </p>

</footer>

</body>

</html>
