<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Meine einfache Website</title>
  <meta name="description" content="Eine einfache, responsive Beispiel-Website (HTML/CSS/JS)." />
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--accent:#06b6d4;--muted:#94a3b8;--glass: rgba(255,255,255,0.03)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial; background:linear-gradient(180deg,#071023 0%, #071b2f 100%); color:#e6eef6;line-height:1.5}
    .container{max-width:1000px;margin:0 auto;padding:28px}

    header{display:flex;align-items:center;justify-content:space-between;padding:16px 0}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700}
    nav{display:flex;gap:14px;align-items:center}
    a.navlink{color:var(--muted);text-decoration:none;font-weight:600}
    a.navlink:hover{color:#fff}

    .hero{display:grid;grid-template-columns:1fr 360px;gap:28px;align-items:center;margin-top:28px}
    .card{background:var(--card);padding:20px;border-radius:14px;box-shadow:0 6px 20px rgba(2,6,23,0.6);backdrop-filter: blur(6px)}
    h1{margin:0 0 12px;font-size:28px}
    p.lead{color:var(--muted);margin:0}

    .features{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px;margin-top:18px}
    .feat{padding:14px;border-radius:10px;background:var(--glass);border:1px solid rgba(255,255,255,0.03)}
    .feat h3{margin:0 0 8px;font-size:16px}
    .muted{color:var(--muted);font-size:14px}

    form{display:flex;flex-direction:column;gap:10px}
    input,textarea{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px;border-radius:8px;color:inherit}
    button{background:var(--accent);border:none;padding:10px 14px;border-radius:10px;color:#022;cursor:pointer;font-weight:700}
    button:active{transform:translateY(1px)}

    footer{margin-top:36px;padding:18px 0;color:var(--muted);text-align:center}

    /* responsive */
    @media (max-width:880px){
      .hero{grid-template-columns:1fr}
      nav{display:none}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">MH</div>
        <div>
          <div style="font-weight:700">Meine Website</div>
          <div class="muted" style="font-size:12px">Kleines Beispielprojekt</div>
        </div>
      </div>
      <nav>
        <a class="navlink" href="#features">Features</a>
        <a class="navlink" href="#about">Über</a>
        <a class="navlink" href="#contact">Kontakt</a>
      </nav>
    </header>

    <main>
      <section class="hero">
        <div class="card">
          <h1>Schlichte, moderne Website — sofort startklar</h1>
          <p class="lead">Dieses Beispiel zeigt ein kleines, responsives Layout mit Navigation, Features und einem Kontaktformular. Du kannst es lokal speichern als <code>index.html</code> und im Browser öffnen.</p>

          <div class="features" id="features">
            <div class="feat card">
              <h3>Responsive</h3>
              <p class="muted">Funktioniert auf Handy, Tablet und Desktop.</p>
            </div>
            <div class="feat card">
              <h3>Kontakt</h3>
              <p class="muted">Ein einfaches Formular (keine Backend‑Anbindung im Beispiel).</p>
            </div>
            <div class="feat card">
              <h3>Leicht anpassbar</h3>
              <p class="muted">Ändere Farben, Texte oder füge eigene Sektionen hinzu.</p>
            </div>
          </div>
        </div>

        <aside class="card" id="about">
          <h2 style="margin-top:0">Über dieses Template</h2>
          <p class="muted">Kein Framework nötig — reines HTML/CSS/JS. Perfekt als Starter für kleine Projekte oder zum Lernen.</p>
          <hr style="opacity:0.06;margin:14px 0">
          <h3 style="margin:0 0 8px">Schnell-Start</h3>
          <ol class="muted" style="padding-left:18px;margin:0">
            <li>Speichern als <code>index.html</code></li>
            <li>Im Browser öffnen (Doppelklick)</li>
            <li>Optional: Mit Live‑Server in VSCode arbeiten</li>
          </ol>
        </aside>
      </section>

      <section style="margin-top:22px" class="card" id="contact">
        <h2>Kontakt</h2>
        <p class="muted">Schreibe mir eine Nachricht — dieses Formular zeigt ein Beispiel, es sendet nichts ohne Backend.</p>
        <form onsubmit="handleSubmit(event)">
          <input id="name" placeholder="Dein Name" required />
          <input id="email" placeholder="E-Mail" type="email" required />
          <textarea id="message" rows="4" placeholder="Nachricht" required></textarea>
          <div style="display:flex;gap:10px;align-items:center">
            <button type="submit">Absenden</button>
            <div id="status" class="muted"></div>
          </div>
        </form>
      </section>

    </main>

    <footer>
      © <span id="year"></span> Meine Website — erstellt mit ❤️
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();

    function handleSubmit(e){
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const msg = document.getElementById('message').value.trim();
      const status = document.getElementById('status');
      if(!name || !email || !msg){ status.textContent = 'Bitte alle Felder ausfüllen.'; return; }
      // Beispiel-Feedback — hier würdest du eine fetch() POST Anfrage an dein Backend machen
      status.textContent = 'Danke! (kein echtes Senden im Beispiel)';
      setTimeout(()=> status.textContent = '', 4000);
      e.target.reset();
    }
  </script>
</body>
</html>
