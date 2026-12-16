<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rayan Mohamed</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; background: #0f172a; color: #e2e8f0; line-height: 1.6; }
    nav { display: flex; justify-content: space-between; align-items: center; padding: 20px 8%; background: #1e293b; position: sticky; top: 0; }
    nav h2 { color: #f83838; }
    nav a { color: #e2e8f0; text-decoration: none; margin-left: 20px; }
    nav a:hover { color: #f83838; }
    .hero { display: flex; align-items: center; justify-content: center; gap: 50px; flex-wrap: wrap; padding: 80px 8%; text-align: center; }
    .hero img { width: 260px; height: 260px; object-fit: cover; border-radius: 50%; border: 5px solid #38bdf8; }
    .hero h1 { font-size: 42px; }
    .hero span { color: #f83838; }
    .hero p { margin: 15px 0 25px; color: #94a3b8; }
    .btn { display: inline-block; padding: 12px 30px; background: #38bdf8; color: #0f172a; text-decoration: none; border-radius: 30px; font-weight: bold; }
    .btn:hover { background: #7dd3fc; }
    section { padding: 60px 8%; text-align: center; }
    section h2 { font-size: 30px; margin-bottom: 25px; color: #38bdf8; }
    .cards { display: flex; gap: 20px; justify-content: center; flex-wrap: wrap; }
    .card { background: #1e293b; padding: 25px; border-radius: 15px; width: 220px; }
    .card:hover { transform: translateY(-8px); transition: 0.3s; }
    footer { background: #1e293b; text-align: center; padding: 20px; color: #94a3b8; }
  </style>
</head>
<body>

  <nav>
    <h2>Rayan</h2>
    <div>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <div class="hero" id="home">
    <img src="rayan.jpg" alt="Rayan Mohamed">
    <div>
      <h1>Hi, I'm <span>Rayan Mohamed</span></h1>
      <p>Welcome to my personal website</p>
      <a class="btn" href="#contact">Contact Me</a>
    </div>
  </div>

  <section id="about">
    <h2>About Me</h2>
    <P>My name is Rayan Mohamed Faisal. I'm a very smart boy, and I'm 4 years old. I was born in 2022, during Ramadan, on April 4, 2022, at 4 o'clock.</p>
  </section>

  <section id="skills">
    <h2>My Skills</h2>
    <div class="cards">
      <div class="card">English</div>
      <div class="card">Arbic</div>
      <div class="card">speak</div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <p>Email: rayan mohamed@email.com</p>
    <p>Phone: 01206171703</p>
  </section>

  <footer>© 2026 Rayan Mohamed. All rights reserved.</footer>

</body>
</html>
