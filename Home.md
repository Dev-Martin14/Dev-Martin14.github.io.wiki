Welcome to the Dev-Martin14.github.io wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Martin | 2D Web Game Developer</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #0f0f0f;
      color: #f0f0f0;
      margin: 0;
      padding: 0;
      line-height: 1.6;
    }
    header {
      background-color: #1e1e1e;
      padding: 2rem;
      text-align: center;
      animation: fadeIn 2s ease-in;
    }
    header h1 {
      margin: 0;
      font-size: 2.5rem;
    }
    header p {
      font-size: 1.2rem;
      color: #ccc;
    }
    .container {
      max-width: 900px;
      margin: auto;
      padding: 2rem;
      animation: slideUp 1s ease-in-out;
    }
    section {
      margin-bottom: 3rem;
    }
    h2 {
      border-bottom: 2px solid #333;
      padding-bottom: 0.5rem;
    }
    ul {
      list-style-type: square;
      padding-left: 1.5rem;
    }
    .project {
      margin-bottom: 1.5rem;
      transition: transform 0.3s;
    }
    .project:hover {
      transform: scale(1.05);
    }
    .proof-gallery {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }
    .proof-gallery img {
      width: 100%;
      max-width: 280px;
      border-radius: 8px;
      border: 1px solid #444;
      transition: transform 0.3s, box-shadow 0.3s;
      cursor: pointer;
    }
    .proof-gallery img:hover {
      transform: scale(1.05);
      box-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
    }
    footer {
      text-align: center;
      padding: 2rem;
      background-color: #1e1e1e;
      color: #aaa;
      animation: fadeIn 2s ease-in;
    }
    a {
      color: #00ffff;
      text-decoration: none;
      transition: color 0.3s;
    }
    a:hover {
      color: #ff00ff;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    @keyframes slideUp {
      from { transform: translateY(50px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Martin – 2D Web Game Developer</h1>
    <p>HTML5 | JavaScript | Phaser.js</p>
  </header>

  <div class="container">
    <section>
      <h2>About Me</h2>
      <p>Hello Great Buyers! I’m Martin, a professional 2D web game developer. I specialize in creating interactive and engaging HTML5 games using JavaScript and Phaser.js. Whether you're a game studio or an individual, I bring your game ideas to life with custom mechanics and design.</p>
    </section>

    <section>
      <h2>Services</h2>
      <ul>
        <li>2D Web Game Development</li>
        <li>HTML5 Game Development</li>
        <li>Custom Game Animations</li>
        <li>Bug Fixing & Optimization</li>
        <li>Responsive Game Design</li>
        <li>Game Mechanics Customization</li>
      </ul>
    </section>

    <section>
      <h2>Technologies</h2>
      <ul>
        <li>HTML5</li>
        <li>JavaScript</li>
        <li>Phaser.js</li>
        <li>Tiled / Spriter</li>
        <li>Git / GitHub</li>
      </ul>
    </section>

    <section>
      <h2>Featured Projects</h2>
      <div class="project">
        <strong>Space Runner</strong> – A fast-paced endless runner built with Phaser 3.
      </div>
      <div class="project">
        <strong>Pixel Battle Arena</strong> – A multiplayer 2D shooter with custom UI.
      </div>
      <div class="project">
        <strong>Fruit Slice</strong> – A physics-based slicing game optimized for mobile.
      </div>
    </section>

    <section>
      <h2>Proof Gallery</h2>
      <div class="proof-gallery">
        <img src="images/proof1.jpg" alt="Game Screenshot 1">
        <img src="images/proof2.jpg" alt="Game Screenshot 2">
        <img src="images/proof3.jpg" alt="Game Screenshot 3">
      </div>
    </section>

    <section>
      <h2>Testimonials</h2>
      <p><em>"Martin brought my vision to life with smooth controls and impressive visuals. Highly recommend!"</em> – Game Studio Client</p>
      <p><em>"Great communication and a polished game. Will hire again."</em> – Indie Developer Client</p>
    </section>

    <section>
      <h2>Contact</h2>
      <p>📧 <a href="mailto:martin@example.com">martin@example.com</a></p>
      <p>🌐 <a href="https://yourgamedevsite.com">yourgamedevsite.com</a></p>
      <p>💬 <a href="https://www.fiverr.com/users/martin_01n/">Fiverr Profile</a></p>
    </section>
  </div>

  <footer>
    <p>© 2025 Martin – 2D Web Game Developer</p>
  </footer>
</body>
</html>
