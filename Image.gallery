<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gallery</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      margin: 0;
      background: linear-gradient(135deg, #365394, #223057, #9333ea);
      background-size: 400% 400%;
      animation: gradientShift 15s ease infinite;
      color: #fff;
    }

    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    h1 {
      text-align: center;
      padding: 1rem;
      color: #000507;
      text-shadow: 0 0 10px rgba(15, 166, 230, 0.7);
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      padding: 2rem;
    }

    .gallery img {
      width: 100%;
      border-radius: 10px;
      cursor: pointer;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .gallery img:hover {
      transform: scale(1.05);
      box-shadow: 0 8px 20px rgba(0,0,0,0.5);
    }

    /* Lightbox styles */
    .lightbox {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      background: rgba(0,0,0,0.8);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 1000;
    }

    .lightbox img {
      max-width: 90%;
      max-height: 80%;
      border-radius: 10px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.7);
    }

    .lightbox:active {
      display: none;
    }
  </style>
</head>
<body>
  <h1>Interactive Image Gallery</h1>
  <div class="gallery">
    <img src="c:\Users\rohan\OneDrive\Pictures\_DSC0294.jpg" alt="Image 1">
    <img src="C:\Users\rohan\OneDrive\Pictures\Pictures\_DSC0351.jpg" alt="Image 2">
    <img src="C:\Users\rohan\OneDrive\Desktop\Diwali\_DSC0108.JPG" alt="Image 3">
    <img src="C:\Users\rohan\OneDrive\Desktop\Diwali\_DSC0121.JPG" alt="Image 4">
    <img src="C:\Users\rohan\OneDrive\Desktop\Diwali\_DSC0100.JPG" alt="Image 5">
    <img src="C:\Users\rohan\OneDrive\Pictures\DSC07008-scaled.jpg" alt="Image 6">
    <img src="C:\Users\rohan\OneDrive\Pictures\Pictures\Camera imports\2024-10-06 (1)\1000013318.jpg" alt="Image 7">
    <img src="C:\Users\rohan\OneDrive\Pictures\Pictures\Camera imports\2024-10-06 (1)\1000007147.jpg" alt="Image 8">
  </div>

  <!-- Lightbox -->
  <div class="lightbox" id="lightbox">
    <img id="lightbox-img" src="" alt="Expanded view">
  </div>

  <script>
    const galleryImages = document.querySelectorAll('.gallery img');
    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightbox-img');

    galleryImages.forEach(img => {
      img.addEventListener('click', () => {
        lightbox.style.display = 'flex';
        lightboxImg.src = img.src;
      });
    });

    // Close lightbox when clicked anywhere
    lightbox.addEventListener('click', () => {
      lightbox.style.display = 'none';
    });
  </script>
</body>
</html>
