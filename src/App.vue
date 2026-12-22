
<script setup>
import PlaceCard from './components/PlaceCard.vue'

const places = [
  {
    icon: '🏯',
    name: 'วัดภูมินทร์',
    detail: 'ชมภาพจิตรกรรมปู่ม่านย่าม่าน และสถาปัตยกรรมวัดเก่าแก่ใจกลางเมืองน่าน',
    type: 'วัฒนธรรม',
    image: 'https://images.unsplash.com/photo-1548013146-72479768bada?w=700'
  },
  {
    icon: '🌌',
    name: 'ดอยเสมอดาว',
    detail: 'ชมทะเลหมอกยามเช้า และนอนดูดาวท่ามกลางธรรมชาติ',
    type: 'ธรรมชาติ',
    image: 'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=700'
  },
  {
    icon: '🧂',
    name: 'บ่อเกลือ',
    detail: 'เรียนรู้วิถีชีวิตชุมชนและชมบ่อเกลือสินเธาว์โบราณ',
    type: 'วิถีชุมชน',
    image: 'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=700'
  },
  {
    icon: '🌿',
    name: 'สะปัน',
    detail: 'หมู่บ้านเล็ก ๆ กลางหุบเขา มีลำธารและธรรมชาติที่เงียบสงบ',
    type: 'ธรรมชาติ',
    image: 'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=700'
  },
  {
    icon: '⛰️',
    name: 'ดอยภูคา',
    detail: 'ชมภูเขาสลับซับซ้อนและป่าไม้ที่อุดมสมบูรณ์',
    type: 'ธรรมชาติ',
    image: 'https://images.unsplash.com/photo-1464278533981-50106e6176b1?w=700'
  },
  {
    icon: '🌄',
    name: 'ถนนลอยฟ้า 1256',
    detail: 'สัมผัสถนนคดเคี้ยวบนภูเขา พร้อมวิวธรรมชาติสองข้างทาง',
    type: 'จุดชมวิว',
    image: 'https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=700'
  },
  {
    icon: '🙏',
    name: 'วัดพระธาตุแช่แห้ง',
    detail: 'สักการะพระธาตุคู่บ้านคู่เมืองน่านและชมศิลปกรรมล้านนา',
    type: 'วัฒนธรรม',
    image: 'https://images.unsplash.com/photo-1606293926075-69a00dbfde81?w=700'
  },
  {
    icon: '☁️',
    name: 'ภูคา 1715',
    detail: 'จุดชมวิวสูงบนอุทยานแห่งชาติดอยภูคา เหมาะกับการชมทะเลหมอก',
    type: 'จุดชมวิว',
    image: 'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=700'
  }
]

const photos = [
  'https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=800',
  'https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=800',
  'https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=800'
]
</script>

<template>
  <main class="container">

    <!-- Navigation -->
    <nav class="navbar">
      <a href="#" class="logo">🌿 NAN <span>TRAVEL</span></a>

      <div class="nav-links">
        <a href="#home">หน้าแรก</a>
        <a href="#about">เกี่ยวกับน่าน</a>
        <a href="#places">สถานที่ท่องเที่ยว</a>
        <a href="#gallery">แกลเลอรี</a>
      </div>
    </nav>

    <!-- Hero -->
    <header id="home" class="hero">
      <div class="hero-content">
        <span class="tag">✦ EXPLORE THE BEAUTY OF NAN ✦</span>

        <h1>เที่ยวเมืองน่าน</h1>

        <h2>เมืองเล็ก ๆ ที่เต็มไปด้วยความสุข</h2>

        <p>
          สัมผัสธรรมชาติ สูดอากาศบริสุทธิ์
          ชมทะเลหมอกและวิถีชีวิตเรียบง่าย
          แล้วคุณจะตกหลุมรักเมืองน่าน
        </p>

        <a href="#places" class="btn">
          ค้นพบสถานที่ท่องเที่ยว <span>→</span>
        </a>

        <div class="hero-note">♡ Slow Life • Nature • Happiness ♡</div>
      </div>

      <div class="floating flower">🌼</div>
      <div class="floating leaf">🍃</div>
    </header>

    <!-- About -->
    <section id="about" class="intro">
      <span class="section-tag">WELCOME TO NAN</span>

      <h2>✨ มนต์เสน่ห์แห่งจังหวัดน่าน</h2>

      <p>
        จังหวัดน่านเป็นเมืองเล็ก ๆ ทางภาคเหนือของประเทศไทย
        ที่มีเสน่ห์ทั้งด้านธรรมชาติ วัฒนธรรม และวิถีชีวิต
        รายล้อมไปด้วยภูเขาและป่าไม้ที่สวยงาม
        มีวัดเก่าแก่และชุมชนที่ยังคงรักษาเอกลักษณ์ดั้งเดิมเอาไว้
      </p>

      <p>
        ไม่ว่าจะเป็นการเดินชมเมืองเก่า ชิมอาหารพื้นเมือง
        หรือออกไปสัมผัสทะเลหมอกบนยอดดอย
        เมืองน่านก็มีเรื่องราวดี ๆ รอให้ทุกคนมาค้นพบ
      </p>

      <div class="author">
        ♡ จัดทำโดย เปรมฤทัย ม้าอุตส่าห์ ♡
      </div>
    </section>

    <!-- Highlight -->
    <section class="highlight">
      <div>
        <span>🏔️</span>
        <h3>ธรรมชาติสวยงาม</h3>
        <p>ภูเขา ป่าไม้ และทะเลหมอก</p>
      </div>

      <div>
        <span>🏯</span>
        <h3>วัฒนธรรมล้านนา</h3>
        <p>วัดเก่าแก่และศิลปะท้องถิ่น</p>
      </div>

      <div>
        <span>🍜</span>
        <h3>อาหารพื้นเมือง</h3>
        <p>ลิ้มลองอาหารอร่อยของเมืองน่าน</p>
      </div>

      <div>
        <span>💚</span>
        <h3>วิถีชีวิตเรียบง่าย</h3>
        <p>พักผ่อนและใช้ชีวิตแบบสโลว์ไลฟ์</p>
      </div>
    </section>

    <!-- Places -->
    <section id="places" class="places">
      <span class="section-tag">TRAVEL DESTINATIONS</span>
      <h2>📍 สถานที่ท่องเที่ยวแนะนำ</h2>

      <p class="section-desc">
        รวมสถานที่สวย ๆ ที่ไม่ควรพลาดเมื่อมาเยือนจังหวัดน่าน
      </p>

      <div class="place-list">
        <article
          v-for="(place, index) in places"
          :key="place.name"
          class="place-card"
        >
          <div class="place-image">
            <img :src="place.image" :alt="place.name" />
            <span class="place-number">
              0{{ index + 1 }}
            </span>
          </div>

          <div class="place-info">
            <span class="place-type">{{ place.type }}</span>
            <h3>{{ place.icon }} {{ place.name }}</h3>
            <p>{{ place.detail }}</p>
            <a href="#gallery" class="read-more">
              ค้นพบความสวยงาม <span>→</span>
            </a>
          </div>
        </article>
      </div>
    </section>

    <!-- Quote -->
    <section class="quote">
      <div class="quote-content">
        <span>🌿</span>
        <h2>“น่าน... เมืองที่เวลาเดินช้าลง”</h2>
        <p>
          บางครั้งความสุขก็ไม่ได้อยู่ที่การเดินทางไกล
          แต่อยู่ที่การได้หยุดพักและสัมผัสธรรมชาติรอบตัว
        </p>
      </div>
    </section>

    <!-- Gallery -->
    <section id="gallery" class="gallery">
      <span class="section-tag">NAN PHOTO DIARY</span>
      <h2>📸 ภาพความประทับใจเมืองน่าน</h2>

      <div class="gallery-grid">
        <img
          v-for="(photo, index) in photos"
          :key="index"
          :src="photo"
          alt="บรรยากาศธรรมชาติ"
        />
      </div>
    </section>

    <!-- Travel route -->
    <section class="route">
      <h2>🗺️ เที่ยวเมืองน่านใน 1 วัน</h2>
      <p>แนะนำเส้นทางเที่ยวสำหรับคนที่มีเวลาจำกัด</p>

      <div class="route-list">
        <div>🌅 <b>ช่วงเช้า</b><br />ไหว้พระวัดภูมินทร์</div>
        <div>🍜 <b>ช่วงกลางวัน</b><br />ชิมอาหารพื้นเมือง</div>
        <div>📷 <b>ช่วงบ่าย</b><br />เดินชมเมืองเก่าและคาเฟ่</div>
        <div>🌇 <b>ช่วงเย็น</b><br />ชมพระอาทิตย์ตก</div>
      </div>
    </section>

    <PlaceCard/>
    <!-- Footer -->
    <footer>
      <h2>🌿 NAN TRAVEL</h2>
      <p>เที่ยวเมืองน่าน แล้วคุณจะหลงรักน่าน</p>
      <div class="footer-line"></div>
      <small>© 2026 Nan Travel | จัดทำเพื่อการศึกษา</small>
      <p class="footer-heart">Made with ♡ in Nan, Thailand</p>
    </footer>

  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700;800&display=swap');

* {
  box-sizing: border-box;
  scroll-behavior: smooth;
}

.container {
  font-family: 'Prompt', sans-serif;
  color: #354b3c;
  background: #f8f8f0;
  min-height: 100vh;
  overflow: hidden;
}

/* Navbar */
.navbar {
  height: 75px;
  padding: 0 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #fffef9;
}

.logo {
  font-size: 22px;
  font-weight: 800;
  color: #426b4b;
  text-decoration: none;
}

.logo span {
  font-size: 14px;
  letter-spacing: 2px;
}

.nav-links {
  display: flex;
  gap: 28px;
}

.nav-links a {
  text-decoration: none;
  color: #53664f;
  font-size: 14px;
  transition: .3s;
}

.nav-links a:hover {
  color: #b18c50;
}

/* Hero */
.hero {
  min-height: 580px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  position: relative;
  padding: 60px 20px;
  color: white;
  background:
    linear-gradient(rgba(20, 45, 32, .43),
    rgba(20, 45, 32, .60)),
    url('https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1800')
    center/cover;
}

.hero-content {
  max-width: 750px;
  animation: appear 1.2s ease;
}

.tag {
  background: rgba(232, 241, 216, .95);
  color: #426b4b;
  padding: 10px 22px;
  border-radius: 30px;
  font-size: 12px;
  letter-spacing: 2px;
}

.hero h1 {
  font-size: clamp(48px, 8vw, 85px);
  margin: 30px 0 5px;
  font-weight: 800;
  text-shadow: 0 5px 15px #0005;
}

.hero h2 {
  font-size: 23px;
  font-weight: 400;
}

.hero p {
  line-height: 2;
  font-size: 16px;
  margin: 25px 0;
}

.btn {
  display: inline-block;
  background: #e3edc9;
  color: #3e6144;
  padding: 14px 30px;
  border-radius: 40px;
  text-decoration: none;
  font-weight: 600;
  transition: .3s;
}

.btn:hover {
  background: white;
  transform: translateY(-5px);
  box-shadow: 0 8px 20px #0003;
}

.hero-note {
  margin-top: 35px;
  font-size: 13px;
  letter-spacing: 2px;
}

.floating {
  position: absolute;
  font-size: 38px;
  animation: float 3s ease-in-out infinite;
}

.flower {
  top: 20%;
  left: 12%;
}

.leaf {
  bottom: 15%;
  right: 12%;
  animation-delay: 1s;
}

/* Intro */
.intro {
  text-align: center;
  padding: 85px 20px;
  max-width: 850px;
  margin: auto;
}

.section-tag {
  color: #a68c5b;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
}

.intro h2,
.places h2,
.gallery h2 {
  color: #456b4a;
  font-size: 30px;
  margin: 18px 0;
}

.intro p {
  line-height: 2;
  color: #777d70;
  font-size: 15px;
}

.author {
  color: #a68c5b;
  margin-top: 30px;
  font-size: 14px;
}

/* Highlight */
.highlight {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  padding: 40px 8%;
  background: #eaf0df;
}

.highlight div {
  text-align: center;
  padding: 20px 10px;
  transition: .3s;
}

.highlight div:hover {
  transform: translateY(-8px);
}

.highlight span {
  font-size: 38px;
}

.highlight h3 {
  color: #496c4d;
  font-size: 17px;
}

.highlight p {
  color: #7d8878;
  font-size: 13px;
}

/* Places */
.places {
  padding: 85px 8%;
  text-align: center;
}

.section-desc {
  color: #92978b;
  margin-bottom: 40px;
}

.place-list {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 25px;
  text-align: left;
}

.place-card {
  background: white;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 5px 20px #344b3d0c;
  transition: .4s;
}

.place-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 30px #344b3d22;
}

.place-image {
  height: 190px;
  position: relative;
  overflow: hidden;
}

.place-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: .5s;
}

.place-card:hover img {
  transform: scale(1.1);
}

.place-number {
  position: absolute;
  top: 12px;
  left: 12px;
  color: white;
  background: #34543ac9;
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 12px;
}

.place-info {
  padding: 20px;
}

.place-type {
  color: #a68c5b;
  font-size: 11px;
  background: #f4f1e7;
  padding: 5px 12px;
  border-radius: 20px;
}

.place-info h3 {
  color: #456b4a;
  font-size: 18px;
  margin: 15px 0 10px;
}

.place-info p {
  color: #858a7e;
  font-size: 13px;
  line-height: 1.9;
  min-height: 75px;
}

.read-more {
  display: inline-block;
  color: #63835e;
  font-size: 13px;
  text-decoration: none;
  font-weight: 600;
  margin-top: 10px;
}

.read-more:hover {
  color: #b18c50;
}

/* Quote */
.quote {
  padding: 85px 20px;
  text-align: center;
  background:
    linear-gradient(#304c3bba, #304c3bba),
    url('https://images.unsplash.com/photo-1441974231531-c6227db76b6e?w=1500')
    center/cover;
  color: white;
}

.quote-content {
  max-width: 750px;
  margin: auto;
}

.quote span {
  font-size: 40px;
}

.quote h2 {
  font-size: 30px;
}

.quote p {
  line-height: 2;
  color: #e3eadf;
}

/* Gallery */
.gallery {
  text-align: center;
  padding: 85px 8%;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 35px;
}

.gallery-grid img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  border-radius: 18px;
  transition: .4s;
}

.gallery-grid img:hover {
  transform: scale(1.03);
  box-shadow: 0 10px 25px #0002;
}

/* Route */
.route {
  text-align: center;
  padding: 70px 8%;
  background: #eaf0df;
}

.route h2 {
  color: #456b4a;
}

.route p {
  color: #7d8878;
}

.route-list {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-top: 35px;
}

.route-list div {
  background: white;
  border-radius: 15px;
  padding: 25px 10px;
  line-height: 2;
  transition: .3s;
}

.route-list div:hover {
  transform: translateY(-6px);
  background: #f9f5e8;
}

/* Footer */
footer {
  text-align: center;
  background: #34543a;
  color: white;
  padding: 45px 15px;
  line-height: 2;
}

footer h2 {
  letter-spacing: 3px;
}

footer small {
  color: #d4dfc9;
}

.footer-line {
  width: 60px;
  height: 2px;
  background: #c7d9a9;
  margin: 20px auto;
}

.footer-heart {
  color: #d8e8c5;
  font-size: 12px;
}

/* Animation */
@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-18px);
  }
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 900px) {
  .place-list {
    grid-template-columns: repeat(2, 1fr);
  }

  .highlight,
  .route-list {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .navbar {
    height: auto;
    padding: 18px;
    flex-direction: column;
    gap: 15px;
  }

  .nav-links {
    gap: 15px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .hero {
    min-height: 480px;
  }

  .place-list,
  .gallery-grid,
  .highlight,
  .route-list {
    grid-template-columns: 1fr;
  }

  .gallery-grid img {
    height: 230px;
  }

  .intro h2,
  .places h2,
  .gallery h2 {
    font-size: 23px;
  }

  .floating {
    font-size: 25px;
  }
}
</style>
