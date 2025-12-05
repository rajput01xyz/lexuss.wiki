!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover" />
  <title>My Phone Website</title>
  <meta name="description" content="A mobile-first demo site published on GitHub Pages." />
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <h1 class="logo">MyPhoneSite</h1>
      <a class="cta-call" href="tel:+1234567890" aria-label="Call us">Call</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <h2>Fast, simple, phone-friendly</h2>
        <p>Welcome! This demo is built mobile-first so it looks great on phones. Tap the Call button or explore features below.</p>
        <a class="btn primary" href="#features">See features</a>
      </div>
    </section>

    <section id="features" class="features">
      <div class="container">
        <article class="feature">
          <h3>Touch-friendly UI</h3>
          <p>Large buttons, readable type, and an accessible layout for small screens.</p>
        </article>
        <article class="feature">
          <h3>Fast loading</h3>
          <p>Keep images small, use lazy loading and compress assets for mobile performance.</p>
        </article>
        <article class="feature">
          <h3>Easy to publish</h3>
          <p>Host this static site on GitHub Pages with a single branch push.</p>
        </article>
      </div>
    </section>

    <section class="contact">
      <div class="container">
        <h3>Contact</h3>
        <p>Phone: <a href="tel:+1234567890">+1 (234) 567-890</a></p>
        <p>Email: <a href="mailto:hello@example.com">hello@example.com</a></p>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <small>© <span id="year"></span> MyPhoneSite</small>
    </div>
  </footer>

  <script>
    // Small script to set current year
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>