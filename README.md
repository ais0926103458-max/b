<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>SHRIMP WORLD | โลกของกุ้ง</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, "Tahoma", sans-serif;
      background: #fffaf7;
      color: #333;
    }

    /* NAVBAR */
    nav {
      position: fixed;
      top: 0;
      width: 100%;
      z-index: 1000;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 8%;
      background: rgba(255,255,255,0.95);
      box-shadow: 0 2px 15px rgba(0,0,0,0.08);
    }

    .logo {
      font-size: 24px;
      font-weight: bold;
      color: #e85d75;
    }

    nav ul {
      display: flex;
      list-style: none;
      gap: 30px;
    }

    nav a {
      text-decoration: none;
      color: #333;
      font-weight: bold;
    }

    nav a:hover {
      color: #e85d75;
    }

    /* HERO */
    .hero {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 120px 8% 60px;
      background: linear-gradient(135deg, #fff0f3, #ffe4e8);
      gap: 40px;
    }

    .hero-text {
      max-width: 550px;
    }

    .hero-text span {
      color: #e85d75;
      font-weight: bold;
      font-size: 18px;
    }

    .hero-text h1 {
      font-size: 64px;
      line-height: 1.1;
      margin: 15px 0;
      color: #252525;
    }

    .hero-text p {
      font-size: 18px;
      line-height: 1.8;
      color: #666;
      margin-bottom: 30px;
    }

    .btn {
      display: inline-block;
      padding: 14px 30px;
      background: #e85d75;
      color: white;
      text-decoration: none;
      border-radius: 30px;
      font-weight: bold;
      transition: 0.3s;
    }

    .btn:hover {
      background: #c83f59;
      transform: translateY(-3px);
    }

    .hero-image {
      width: 45%;
      min-height: 400px;
      border-radius: 30px;
      background:
        linear-gradient(rgba(0,0,0,0.1), rgba(0,0,0,0.1)),
        url("https://images.unsplash.com/photo-1565680018434-b513d5e5fd47?auto=format&fit=crop&w=1000&q=80")
        center/cover;
      box-shadow: 0 20px 50px rgba(0,0,0,0.15);
    }

    /* ABOUT */
    section {
      padding: 90px 8%;
    }

    .section-title {
      text-align: center;
      margin-bottom: 50px;
    }

    .section-title h2 {
      font-size: 40px;
      margin-bottom: 10px;
    }

    .section-title p {
      color: #777;
    }

    .about {
      display: flex;
      align-items: center;
      gap: 60px;
    }

    .about-image {
      width: 50%;
      height: 400px;
      border-radius: 25px;
      background:
        url("https://images.unsplash.com/photo-1559737558-2f5a35f4523b?auto=format&fit=crop&w=1000&q=80")
        center/cover;
    }

    .about-text {
      flex: 1;
    }

    .about-text h3 {
      font-size: 32px;
      margin-bottom: 20px;
      color: #e85d75;
    }

    .about-text p {
      line-height: 1.9;
      color: #666;
    }

    /* SHRIMP CARDS */
    .shrimp-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .card {
      background: white;
      border-radius: 20px;
      overflow: hidden;
      box-shadow: 0 8px 25px rgba(0,0,0,0.08);
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-8px);
      box-shadow: 0 15px 35px rgba(0,0,0,0.15);
    }

    .card-image {
      height: 230px;
      background-size: cover;
      background-position: center;
    }

    .card:nth-child(1) .card-image {
      background-image: url("https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&w=800&q=80");
    }

    .card:nth-child(2) .card-image {
      background-image: url("https://images.unsplash.com/photo-1625944525533-473f1a3d54e7?auto=format&fit=crop&w=800&q=80");
    }

    .card:nth-child(3) .card-image {
      background-image: url("https://images.unsplash.com/photo-1559737558-2f5a35f4523b?auto=format&fit=crop&w=800&q=80");
    }

    .card-content {
      padding: 25px;
    }

    .card-content h3 {
      margin-bottom: 10px;
      color: #e85d75;
    }

    .card-content p {
      color: #777;
      line-height: 1.7;
    }

    /* FACTS */
    .facts {
      background: #fff0f3;
    }

    .fact-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 25px;
    }

    .fact {
      background: white;
      padding: 35px;
      text-align: center;
      border-radius: 20px;
    }

    .fact .number {
      font-size: 45px;
      font-weight: bold;
      color: #e85d75;
      margin-bottom: 10px;
    }

    .fact h3 {
      margin-bottom: 10px;
    }

    .fact p {
      color: #777;
    }

    /* CTA */
    .cta {
      text-align: center;
      background: #e85d75;
      color: white;
    }

    .cta h2 {
      font-size: 40px;
      margin-bottom: 15px;
    }

    .cta p {
      margin-bottom: 25px;
    }

    .cta .btn {
      background: white;
      color: #e85d75;
    }

    /* FOOTER */
    footer {
      background: #222;
      color: white;
      text-align: center;
      padding: 30px;
    }

    /* RESPONSIVE */
    @media (max-width: 900px) {
      .hero {
        flex-direction: column;
        text-align: center;
      }

      .hero-image {
        width: 100%;
      }

      .about {
        flex-direction: column;
      }

      .about-image {
        width: 100%;
      }

      .shrimp-grid,
      .fact-grid {
        grid-template-columns: 1fr;
      }

      nav ul {
        display: none;
      }

      .hero-text h1 {
        font-size: 45px;
      }
    }
  </style>
</head>

<body>

  <!-- NAVBAR -->
  <nav>
    <div class="logo">🦐 SHRIMP WORLD</div>

    <ul>
      <li><a href="#home">หน้าแรก</a></li>
      <li><a href="#about">เกี่ยวกับกุ้ง</a></li>
      <li><a href="#shrimp">กุ้งแนะนำ</a></li>
      <li><a href="#facts">ความรู้</a></li>
    </ul>
  </nav>


  <!-- HERO -->
  <section class="hero" id="home">

    <div class="hero-text">
      <span>WELCOME TO SHRIMP WORLD</span>

      <h1>
        โลกมหัศจรรย์<br>
        ของ “กุ้ง” 🦐
      </h1>

      <p>
        ทำความรู้จักกับกุ้งหลากหลายชนิด
        ตั้งแต่กุ้งสวยงามสำหรับเลี้ยงในตู้ปลา
        ไปจนถึงกุ้งที่เป็นอาหารยอดนิยมทั่วโลก
      </p>

      <a href="#shrimp" class="btn">
        สำรวจกุ้ง
      </a>
    </div>

    <div class="hero-image"></div>

  </section>


  <!-- ABOUT -->
  <section id="about">

    <div class="section-title">
      <h2>กุ้งคืออะไร?</h2>
      <p>สิ่งมีชีวิตขนาดเล็กที่มีความหลากหลายอย่างน่าทึ่ง</p>
    </div>

    <div class="about">

      <div class="about-image"></div>

      <div class="about-text">
        <h3>มากกว่าที่คุณคิด</h3>

        <p>
          กุ้งเป็นสัตว์น้ำในกลุ่มครัสเตเชียน
          พบได้ทั้งในน้ำจืดและน้ำเค็มทั่วโลก
          มีรูปร่าง สีสัน และขนาดที่แตกต่างกันมากมาย
        </p>

        <br>

        <p>
          นอกจากเป็นอาหารแล้ว กุ้งบางชนิดยังได้รับความนิยม
          ในวงการสัตว์น้ำสวยงาม เช่น กุ้งเชอร์รี่
          กุ้งคริสตัล และกุ้งบลูดรีม
        </p>
      </div>

    </div>

  </section>


  <!-- SHRIMP -->
  <section id="shrimp">

    <div class="section-title">
      <h2>🦐 กุ้งแนะนำ</h2>
      <p>ตัวอย่างกุ้งที่ได้รับความนิยม</p>
    </div>

    <div class="shrimp-grid">

      <div class="card">
        <div class="card-image"></div>

        <div class="card-content">
          <h3>กุ้งเชอร์รี่</h3>

          <p>
            กุ้งน้ำจืดขนาดเล็ก สีแดงสด
            เลี้ยงง่าย เหมาะสำหรับตู้ไม้น้ำ
            และได้รับความนิยมในกลุ่มนักเลี้ยงกุ้ง
          </p>
        </div>
      </div>


      <div class="card">
        <div class="card-image"></div>

        <div class="card-content">
          <h3>กุ้งคริสตัล</h3>

          <p>
            กุ้งสวยงามที่มีลวดลายสีขาวและแดง
            ต้องการคุณภาพน้ำที่ดี
            เหมาะกับผู้ที่มีประสบการณ์ในการเลี้ยง
          </p>
        </div>
      </div>


      <div class="card">
        <div class="card-image"></div>

        <div class="card-content">
          <h3>กุ้งทะเล</h3>

          <p>
            กุ้งทะเลมีหลากหลายสายพันธุ์
            และเป็นหนึ่งในอาหารทะเลที่ได้รับความนิยม
            สามารถนำไปประกอบอาหารได้หลายเมนู
          </p>
        </div>
      </div>

    </div>

  </section>


  <!-- FACTS -->
  <section class="facts" id="facts">

    <div class="section-title">
      <h2>🌊 เรื่องน่ารู้เกี่ยวกับกุ้ง</h2>
      <p>เกร็ดความรู้ที่น่าสนใจ</p>
    </div>

    <div class="fact-grid">

      <div class="fact">
        <div class="number">🦐</div>
        <h3>หลากหลายสายพันธุ์</h3>
        <p>
          กุ้งมีความหลากหลายมาก
          และสามารถพบได้ในระบบนิเวศหลายรูปแบบ
        </p>
      </div>

      <div class="fact">
        <div class="number">🌊</div>
        <h3>ทั้งน้ำจืดและน้ำเค็ม</h3>
        <p>
          กุ้งสามารถพบได้ทั้งในแม่น้ำ
          ทะเลสาบ ปากแม่น้ำ และทะเล
        </p>
      </div>

      <div class="fact">
        <div class="number">💧</div>
        <h3>มีบทบาทต่อระบบนิเวศ</h3>
        <p>
          กุ้งมีส่วนสำคัญในห่วงโซ่อาหาร
          และช่วยหมุนเวียนสารอินทรีย์ในธรรมชาติ
        </p>
      </div>

    </div>

  </section>


  <!-- CTA -->
  <section class="cta">

    <h2>ค้นพบโลกของกุ้งไปกับเรา 🦐</h2>

    <p>
      เรียนรู้สายพันธุ์กุ้ง การเลี้ยง
      และเรื่องราวน่าสนใจอีกมากมาย
    </p>

    <a href="#home" class="btn">
      กลับไปด้านบน
    </a>

  </section>


  <!-- FOOTER -->
  <footer>
    <p>© 2026 SHRIMP WORLD | เว็บไซต์เกี่ยวกับกุ้ง 🦐</p>
  </footer>

</body>
</html>
