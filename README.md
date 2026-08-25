# Little-Hearts-
“A little place for big memories, crazy moments, endless laughter &amp; beautiful friendships. ❤️✨”
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Little Hearts ❤️</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #ffe4ec, #fff5f8);
      color: #333;
      text-align: center;
    }

    header {
      padding: 45px 20px 30px;
    }

    h1 {
      margin: 0;
      font-size: 42px;
      color: #e75480;
    }

    header p {
      font-size: 17px;
      color: #777;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 18px;
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }

    .photo {
      background: white;
      padding: 10px;
      border-radius: 18px;
      box-shadow: 0 5px 18px rgba(0,0,0,0.12);
      transition: 0.3s;
    }

    .photo:hover {
      transform: translateY(-5px) scale(1.02);
    }

    .photo img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      border-radius: 13px;
    }

    footer {
      padding: 30px 10px;
      color: #888;
    }
  </style>
</head>

<body>

  <header>
    <h1>Little Hearts ❤️</h1>
    <p>Friends • Memories • Bakchodi 😎📸</p>
  </header>

  <section class="gallery">

    <div class="photo">
      <img src="photo1.jpg" alt="Memory 1">
    </div>

    <div class="photo">
      <img src="photo2.jpg" alt="Memory 2">
    </div>

    <div class="photo">
      <img src="photo3.jpg" alt="Memory 3">
    </div>

    <div class="photo">
      <img src="photo4.jpg" alt="Memory 4">
    </div>

  </section>

  <footer>
    Made with ❤️ for our Little Hearts
  </footer>

</body>
</html>