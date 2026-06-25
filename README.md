# peakvault-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PeakVault - Free HD Mountain Photos Download</title>
  <meta name="description" content="Download free 4K mountain wallpapers. Sunrise, clouds, peaks. No watermark, no signup.">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <nav class="navbar">
    <h1>🏔️ PeakVault</h1>
    <button id="themeToggle">🌙</button>
  </nav>

  <section class="hero">
    <div class="hero-content">
      <h2>Free Your Desktop. Breathe Mountain Air.</h2>
      <p>4K Mountain Wallpapers. No Watermark. No Signup.</p>
      <a href="#gallery" class="btn">Browse Photos</a>
    </div>
  </section>

  <section id="gallery" class="gallery-section">
    <div class="filters">
      <button class="filter-btn active" data-filter="all">All</button>
      <button class="filter-btn" data-filter="sunrise">Sunrise</button>
      <button class="filter-btn" data-filter="clouds">Clouds</button>
      <button class="filter-btn" data-filter="peaks">Peaks</button>
    </div>
    
    <div class="gallery" id="galleryGrid"></div>
  </section>

  <div id="modal" class="modal">
    <span class="close">&times;</span>
    <img class="modal-content" id="modalImg">
    <div class="modal-buttons">
      <a id="downloadHD" class="btn" download>Download HD</a>
      <a id="download4K" class="btn" download>Download 4K</a>
    </div>
  </div>

  <footer>
    <p>© 2026 PeakVault. License: Free for personal use only.</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>:root {
  --bg: #0f172a;
  --card: #1e293b;
  --text: #f1f5f9;
  --accent: #3b82f6;
}

body.light {
  --bg: #f8fafc;
  --card: #ffffff;
  --text: #0f172a;
}

* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Poppins', sans-serif; background: var(--bg); color: var(--text); transition: 0.3s; }

.navbar { display: flex; justify-content: space-between; padding: 20px 5%; background: var(--card); position: sticky; top: 0; z-index: 100; }
.navbar h1 { font-size: 1.5rem; }
#themeToggle { background: none; border: none; font-size: 1.5rem; cursor: pointer; color: var(--text); }

.hero { height: 70vh; background: url('https://images.unsplash.com/photo-1506905925346-21bda4d32df4?q=80&w=2070') center/cover; display: flex; align-items: center; justify-content: center; text-align: center; }
.hero-content { background: rgba(0,0,0,0.5); padding: 40px; border-radius: 15px; }
.hero h2 { font-size: 2.5rem; margin-bottom: 10px; }
.btn { background: var(--accent); color: white; padding: 12px 30px; border: none; border-radius: 8px; cursor: pointer; text-decoration: none; display: inline-block; margin-top: 20px; font-weight: 600; transition: 0.2s; }
.btn:hover { transform: translateY(-2px); opacity: 0.9; }

.gallery-section { padding: 60px 5%; }
.filters { text-align: center; margin-bottom: 40px; }
.filter-btn { background: var(--card); color: var(--text); border: none; padding: 10px 20px; margin: 5px; border-radius: 20px; cursor: pointer; transition: 0.2s; }
.filter-btn.active, .filter-btn:hover { background: var(--accent); color: white; }

.gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; }
.card { background: var(--card); border-radius: 12px; overflow: hidden; cursor: pointer; transition: 0.3s; animation: fadeIn 0.5s; }
.card:hover { transform: translateY(-5px); }
.card img { width: 100%; height: 220px; object-fit: cover; transition: 0.3s; }
.card:hover img { transform: scale(1.05); }
.card-body { padding: 15px; text-align: center; }

.modal { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); align-items: center; justify-content: center; flex-direction: column; }
.modal-content { max-width: 90%; max-height: 80%; border-radius: 10px; }
.close { position: absolute; top: 20px; right: 40px; font-size: 40px; color: white; cursor: pointer; }
.modal-buttons { margin-top: 20px; display: flex; gap: 15px; }

footer { text-align: center; padding: 30px; background: var(--card); margin-top: 60px; }

@keyframes fadeIn { from { opacity: 0; transform: scale(0.9); } to { opacity: 1; transform: scale(1); } }

@media(max-width: 768px) { .hero h2 { font-size: 1.8rem; } .gallery { grid-template-columns: 1fr; } }// GANTI DATA FOTO DI SINI SESUAI PUNYAMU
const photos = [
  {
    title: "Sunrise at Bromo",
    img: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=600",
    hd: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=1920",
    "4k": "https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=3840",
    category: "sunrise"
  },
  {
    title: "Clouds Above Rinjani", 
    img: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=600",
    hd: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=1920",
    "4k": "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=3840",
    category: "clouds"
  },
  {
    title: "Rocky Peak Semeru",
    img: "https://images.unsplash.com/photo-1439066615861-d1af74d74000?w=600",
    hd: "https://images.unsplash.com/photo-1439066615861-d1af74d74000?w=1920",
    "4k": "https://images.unsplash.com/photo-1439066615861-d1af74d74000?w=3840",
    category: "peaks"
  }
];

// Render gallery
const galleryGrid = document.getElementById('galleryGrid');
const modal = document.getElementById('modal');
const modalImg = document.getElementById('modalImg');
const downloadHD = document.getElementById('downloadHD');
const download4K = document.getElementById('download4K');

function renderGallery(filter = 'all') {
  galleryGrid.innerHTML = '';
  photos.filter(p => filter === 'all' || p.category === filter).forEach(photo => {
    const card = document.createElement('div');
    card.className = 'card';
    card.innerHTML = `
      <img src="${photo.img}" alt="${photo.title}" loading="lazy">
      <div class="card-body"><h3>${photo.title}</h3></div>
    `;
    card.onclick = () => {
      modal.style.display = 'flex';
      modalImg.src = photo.hd;
      downloadHD.href = photo.hd;
      download4K.href = photo["4k"];
    };
    galleryGrid.appendChild(card);
  });
}

// Filter buttons
document.querySelectorAll('.filter-btn').forEach(btn => {
  btn.onclick = () => {
    document.querySelector('.filter-btn.active').classList.remove('active');
    btn.classList.add('active');
    renderGallery(btn.dataset.filter);
  };
});

// Modal close
document.querySelector('.close').onclick = () => modal.style.display = 'none';
modal.onclick = (e) => { if(e.target === modal) modal.style.display = 'none' };

// Dark mode toggle
document.getElementById('themeToggle').onclick = () => {
  document.body.classList.toggle('light');
  document.getElementById('themeToggle').textContent = 
    document.body.classList.contains('light') ? '🌙' : '☀️';
};

renderGallery();
