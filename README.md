<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Home - Portofolio</title>
    <link rel="stylesheet" href="style.css" />
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
    />
  </head>
  <body>
    <header class="navbar">
      <a href="#" class="logo">PORTOFOLIO</a>
      <nav class="nav-links" aria-label="Navigasi utama">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skill">Skill</a>
        <a href="#portfolio">Portfolio</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <main>
      <section class="hero" id="home">
        <div class="hero-content">
          <h3>Hi, my name is</h3>
          <h1>Muhammad Arif</h1>

          <div class="social-links" aria-label="Social media links">
            <a href="#" aria-label="LinkedIn">
              <i class="fa-brands fa-linkedin-in"></i>
            </a>
            <a href="#" aria-label="Instagram">
              <i class="fa-brands fa-instagram"></i>
            </a>
            <a href="#" aria-label="GitHub">
              <i class="fa-brands fa-github"></i>
            </a>
            <a href="#" aria-label="TikTok">
              <i class="fa-brands fa-tiktok"></i>
            </a>
          </div>

          <p class="subtitle">
          Mahasiswa Teknik Informatika dengan ketertarikan kuat pada pengembangan web front-end. Terbiasa merancang struktur halaman yang rapi, responsif, dan mengutamakan kenyamanan pengguna menggunakan HTML dan CSS.
          </p>
          <a href="#about" class="btn-box">About</a>
        </div>
      </section>

      <section class="section about" id="about">
        <div class="section-header">
          <p class="eyebrow">Tentang Saya</p>
          <h2>About</h2>
        </div>
        <div class="about-grid">
          <div class="about-text">
            <p>
              Halo, saya Muhammad Arif,Mahasiswa jurusan Teknik Informatika di Universitas Raharja. Saya tertarik membuat web  dan mulai mempelajari cara membangun halaman web.
            </p>
            <p>
              Saat ini saya sedang belajar HTML dan CSS untuk menyusun konten
              serta membuat tampilan web yang rapi dan nyaman digunakan.
            </p>
          </div>
        </div>
      </section>

      <section class="section education" id="education">
        <div class="section-header">
          <p class="eyebrow">Education</p>
          <h2>Pendidikan</h2>
        </div>
        <div class="education-grid">
          <article class="education-card">
            <h3>SMP Negeri 5 Pasar Kemis</h3>
            <time class="education-date" datetime="2022">Lulus 2021/2022</time>
          </article>
          <article class="education-card">
            <h3>SMK Lab Business School</h3>
            <time class="education-date" datetime="2025">Lulus 2024/2025</time>
            <p class="education-major">
              <span>Jurusan</span>
              DKV (Desain Komunikasi Visual)
            </p>
          </article>
        </div>
      </section>

      <section class="section skill" id="skill">
        <div class="section-header">
          <p class="eyebrow">Skill Saya</p>
          <h2>Skill</h2>
        </div>
        <div class="skill-grid">
          <article class="skill-card">
            <i class="fa-brands fa-html5" aria-hidden="true"></i>
            <h3>HTML</h3>
            <p>Menyusun struktur dan konten halaman web.</p>
          </article>
          <article class="skill-card">
            <i class="fa-brands fa-css3-alt" aria-hidden="true"></i>
            <h3>CSS</h3>
            <p>Mengatur tampilan, warna, dan tata letak halaman web.</p>
          </article>
        </div>
      </section>

      <section class="section portfolio" id="portfolio">
        <div class="section-header">
          <p class="eyebrow">Karya Pilihan</p>
          <h2>Portfolio</h2>
        </div>

        <div class="filter-bar" role="tablist" aria-label="Filter kategori proyek">
          <button class="filter-btn active" data-filter="all">Semua</button>
          <button class="filter-btn" data-filter="web">Web</button>
          <button class="filter-btn" data-filter="security">Security</button>
          <button class="filter-btn" data-filter="design">Design</button>
        </div>

        <div class="portfolio-grid">
          <article class="project-card" data-category="web">
            <div class="project-thumb">01</div>
            <div class="project-info">
              <span class="project-tag"></span>
              <h3>bELOM ADA</h3>
              <p>
               bELOM ADA
              </p>
            </div>
          </article>

          <article class="project-card" data-category="security">
            <div class="project-thumb">02</div>
            <div class="project-info">
              <span class="project-tag">bELOM ADA</span>
              <h3>bELOM ADA</h3>
              <p>
                bELOM ADA
              </p>
            </div>
          </article>

          <article class="project-card" data-category="web">
            <div class="project-thumb">03</div>
            <div class="project-info">
              <span class="project-tag">bELOM ADA</span>
              <h3>bELOM ADA</h3>
              <p>
                bELOM ADA
              </p>
            </div>
          </article>

          <article class="project-card" data-category="design">
            <div class="project-thumb">04</div>
            <div class="project-info">
              <span class="project-tag">bELOM ADA</span>
              <h3>bELOM ADA</h3>
              <p>
                bELOM ADA
              </p>
            </div>
          </article>
        </div>
      </section>

      <section class="section contact" id="contact">
        <div class="section-header">
          <p class="eyebrow">Kontak</p>
          <h2>Contact</h2>
        </div>
        <div class="contact-grid">
          <div class="contact-info">
            <p>
              Punya ide proyek, pertanyaan, atau ingin berdiskusi? Kirim pesan
              melalui formulir di samping atau hubungi lewat media sosial di atas.
            </p>
            <p class="contact-detail">
              <strong>Email:</strong> Firekevin425@gmail.com
            </p>
            <p class="contact-detail">
              <strong>Lokasi:</strong> Tangerang, Indonesia
            </p>
          </div>

          <form class="contact-form" id="contactForm">
            <div class="form-group">
              <label for="name">Nama</label>
              <input
                type="text"
                id="name"
                name="name"
                placeholder="Nama lengkap"
                required
              />
            </div>
            <div class="form-group">
              <label for="email">Email</label>
              <input
                type="email"
                id="email"
                name="email"
                placeholder="nama@email.com"
                required
              />
            </div>
            <div class="form-group">
              <label for="message">Pesan</label>
              <textarea
                id="message"
                name="message"
                rows="4"
                placeholder="Tulis pesanmu di sini..."
                required
              ></textarea>
            </div>
            <button type="submit" class="btn-primary">Kirim Pesan</button>
            <p class="form-status" id="formStatus" role="status" aria-live="polite"></p>
          </form>
        </div>
      </section>
    </main>

    <footer class="footer">
      <p>&copy; 2026 Muhammad Arif. Dibuat dengan HTML, CSS &amp; JavaScript.</p>
    </footer>

    <script src="script.js"></script>
  </body>
</html>
