# symmetrical-pancake
suntik followers
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>GrowHub — Tambah Followers & Subscribers (Organik)</title>

  <meta name="description" content="Landing page untuk mengumpulkan subscribers dan followers dengan cara etis — freebie, newsletter, dan CTA langsung ke channel sosialmu." />

  <style>
    /* Simple responsive minimal styling */
    :root{
      --accent:#0ea5a4;
      --bg:#0f172a;
      --card:#0b1220;
      --muted:#94a3b8;
      color-scheme: dark;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(180deg,#071024 0%, #081226 100%);
      color:#e6eef6;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
    }
    .container{max-width:1000px;margin:40px auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between}
    header h1{font-size:20px;margin:0}
    .hero{display:grid;grid-template-columns:1fr 360px;gap:28px;align-items:center;margin-top:28px}
    .card{background:rgba(255,255,255,0.03);padding:22px;border-radius:12px;box-shadow:0 6px 20px rgba(2,6,23,0.6)}
    .lead{font-size:18px;color:var(--muted);margin-top:8px}
    .benefits{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:16px}
    .benefit{padding:12px;border-radius:8px;background:rgba(255,255,255,0.02)}
    .btn{display:inline-block;padding:12px 16px;border-radius:10px;background:var(--accent);color:#032022;text-decoration:none;font-weight:600}
    .small{font-size:14px;color:var(--muted)}
    .socials{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    .socials a{padding:8px 10px;border-radius:8px;background:rgba(255,255,255,0.02);text-decoration:none;color:inherit;font-weight:600}
    form input[type="email"]{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit;margin-bottom:8px}
    .footer{margin-top:28px;text-align:center;color:var(--muted);font-size:13px}
    .testimonials{margin-top:16px;display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
    .test{background:rgba(255,255,255,0.02);padding:12px;border-radius:8px;font-size:13px;color:var(--muted)}
    @media (max-width:880px){
      .hero{grid-template-columns:1fr; }
      .testimonials{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>GrowHub</h1>
      <nav class="small">Bebas & Etis • Landing page siap pakai</nav>
    </header>

    <section class="hero">
      <div>
        <div class="card">
          <h2>Dapatkan follower & subscriber yang relevan — secara organik</h2>
          <p class="lead">Tawarkan value (freebie, insider tips, atau akses eksklusif). Bangun email list, dan konversi audiens menjadi followers setia.</p>

          <div class="benefits">
            <div class="benefit"><strong>Freebie</strong><div class="small">E-book / preset / checklist</div></div>
            <div class="benefit"><strong>CTA langsung</strong><div class="small">Tombol subscribe YouTube & follow sosial</div></div>
            <div class="benefit"><strong>Social proof</strong><div class="small">Testimoni & contoh hasil</div></div>
            <div class="benefit"><strong>Analytics</strong><div class="small">Track & optimize</div></div>
          </div>

          <hr style="margin:14px 0;border:none;border-top:1px solid rgba(255,255,255,0.03)">

          <form id="subscribeForm" class="small" onsubmit="return handleSignup(event)">
            <label for="email">Dapatkan freebie & update:</label>
            <input id="email" type="email" placeholder="masukkan emailmu@contoh.com" required>
            <button class="btn" type="submit">Kirim & Dapatkan Freebie</button>
            <p id="msg" class="small" style="margin-top:8px;color:var(--muted)"></p>
          </form>

          <div style="margin-top:12px">
            <div class="small">Langsung subscribe ke channel:</div>
            <!-- YouTube Subscribe button - ganti CHANNEL_ID dengan ID channel mu -->
            <div style="margin-top:8px">
              <script src="https://apis.google.com/js/platform.js"></script>
              <div class="g-ytsubscribe" data-channelid="CHANNEL_ID" data-layout="default" data-count="default"></div>
            </div>
          </div>
        </div>

        <div class="card" style="margin-top:12px">
          <h3 class="small">Ikuti di sosial</h3>
          <div class="socials">
            <a href="https://instagram.com/USERNAME" target="_blank">Instagram</a>
            <a href="https://tiktok.com/@USERNAME" target="_blank">TikTok</a>
            <a href="https://twitter.com/USERNAME" target="_blank">X / Twitter</a>
          </div>

          <div class="testimonials">
            <div class="test">"Ningkat 30% viewers setelah pake landing ini — Rudi"</div>
            <div class="test">"Freebie + email sequence convert baik — Siti"</div>
            <div class="test">"Template mudah custom, deploy 5 menit — Asep"</div>
          </div>
        </div>
      </div>

      <aside>
        <div class="card">
          <h3>Siapkan Giveaway (aturan jelas)</h3>
          <p class="small">Contoh aturan yang etis: follow akun, subscribe, isi email. Sediakan hadiah nyata dan verifikasi pemenang. Jangan gunakan bot.</p>

          <hr style="margin:10px 0;border:none;border-top:1px solid rgba(255,255,255,0.03)">
          <h4 class="small">Countdown giveaway</h4>
          <div id="countdown" style="font-weight:700;font-size:20px;margin-top:8px">-- hari --:--:--</div>

          <hr style="margin:10px 0;border:none;border-top:1px solid rgba(255,255,255,0.03)">
          <h4 class="small">Stat</h4>
          <div class="small">Visitors: <strong id="visitors">124</strong></div>
          <div class="small">Conversions: <strong id="convs">18</strong></div>
        </div>
      </aside>
    </section>

    <div class="footer">
      <div>Tip cepat: posting konsisten, collab, optimasi judul & thumbnail, dan jalankan email nurturing.</div>
      <div style="margin-top:8px">Butuh kustomisasi? Balas saja — bisa bantu ganti teks, warna, integrate Mailchimp, atau bikin landing page multi-halaman.</div>
    </div>
  </div>

  <script>
    // Simple demo behaviors (replace with real integrations)
    function handleSignup(e){
      e.preventDefault();
      const email = document.getElementById('email').value.trim();
      if(!email || !email.includes('@')) {
        document.getElementById('msg').textContent = 'Masukkan email valid.';
        return false;
      }
      // In production: post to Mailchimp/ConvertKit/API. Here just simulate:
      document.getElementById('msg').textContent = 'Terima kasih! Cek email untuk freebie.';
      // increment conversions demo
      const c = document.getElementById('convs');
      c.textContent = Number(c.textContent) + 1;
      return false;
    }

    // Simple countdown demo -> set target date (YYYY, M-1, D, H, M, S)
    const target = new Date(Date.now() + 7*24*60*60*1000); // 7 hari dari sekarang
    function tickCountdown(){
      const now = new Date();
      const diff = Math.max(0, target - now);
      const days = Math.floor(diff / (1000*60*60*24));
      const hrs = Math.floor(diff / (1000*60*60)) % 24;
      const mins = Math.floor(diff / (1000*60)) % 60;
      const secs = Math.floor(diff / 1000) % 60;
      document.getElementById('countdown').textContent = `${days} hari ${String(hrs).padStart(2,'0')}:${String(mins).padStart(2,'0')}:${String(secs).padStart(2,'0')}`;
    }
    setInterval(tickCountdown,1000);
    tickCountdown();

    // Simple visitor demo (random increase)
    setInterval(()=> {
      const el = document.getElementById('visitors');
      el.textContent = Number(el.textContent) + Math.round(Math.random()*2);
    }, 5000);
  </script>
</body>
</html>
