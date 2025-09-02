<!doctype html>
<div class="spacer"></div>
<a href="#about">About</a>
<a href="#work">Portfolio</a>
<a href="#contact" class="btn">Contact</a>
</nav>
</header>


<main id="home">
<section class="hero">
<h1>Hi, I’m <span>Your Name</span>.</h1>
<p>Professional tagline — what you do in one crisp sentence.</p>
<div class="cta-row">
<a class="btn" href="#work">See my work</a>
<a class="btn ghost" href="#contact">Book/contact</a>
</div>
</section>


<section id="about" class="section">
<h2>About</h2>
<p>
A short, credible bio (3–5 lines). Mention your niche, achievements,
location/timezone if relevant, and how to work with you.
</p>
</section>


<section id="work" class="section">
<h2>Portfolio</h2>
<div class="grid">
<!-- Replace placeholder images with your own files in /images -->
<figure>
<img src="https://picsum.photos/800/600?1" alt="Project 1" />
<figcaption>Project 1 — one‑line description.</figcaption>
</figure>
<figure>
<img src="https://picsum.photos/800/600?2" alt="Project 2" />
<figcaption>Project 2 — one‑line description.</figcaption>
</figure>
<figure>
<img src="https://picsum.photos/800/600?3" alt="Project 3" />
<figcaption>Project 3 — one‑line description.</figcaption>
</figure>
<figure>
<img src="https://picsum.photos/800/600?4" alt="Project 4" />
<figcaption>Project 4 — one‑line description.</figcaption>
</figure>
</div>
</section>


<section id="contact" class="section">
<h2>Contact</h2>
<p>Email: <a href="mailto:you@example.com">you@example.com</a></p>
<!-- Optional: replace the form action with a free service like Formspree/Netlify Forms -->
<form class="contact-form" method="POST" action="#">
<label>
Your email
<input name="email" type="email" required />
</label>
<label>
Message
<textarea name="message" rows="5" required></textarea>
</label>
<button class="btn" type="submit" disabled>
Send (enable via Formspree/Netlify Forms)
</button>
</form>
<p class="muted">For now, use the email link above.</p>
</section>
</main>


<footer class="site-footer">
<p>© <span id="year"></span> Your Name — All rights reserved.</p>
</footer>


<script>
document.getElementById('year').textContent = new Date().getFullYear();
</script>
</body>
</html>
:root {
--bg: #0b0b0f;
--card: #121219;
--text: #e9e9ef;
--muted: #a9a9b3;
--accent: #7c5cff;
--accent-2: #4ed1b3;
}
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; background: var(--bg); color: var(--text); font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji"; }
img { max-width: 100%; display: block; border-radius: 16px; }
a { color: var(--accent); text-decoration: none; }


.site-header { position: sticky; top: 0; backdrop-filter: blur(8px); background: rgba(11,11,15,0.6); border-bottom: 1px solid #1d1d26; z-index: 20; }
.nav { max-width: 1080px; margin: 0 auto; display: flex; align-items: center; gap: 16px; padding: 14px 20px; }
.brand { font-weight: 700; letter-spacing: 0.2px; }
.spacer { flex: 1; }
.btn { display: inline-block; padding: 10px 16px; background: var(--accent); color: white; border-radius: 999px; font-weight: 600; transition: transform .06s ease; }
.btn:hover { transform: translateY(-1px); }
.btn.ghost { background: transparent; border: 1px solid #2b2b39; color: var(--text); }


.hero { max-width: 1080px; margin: 40px auto; padding: 48px 20px; text-align: center; }
.hero h1 { font-size: clamp(32px, 6vw, 56px); line-height: 1.1; margin: 0 0 12px; }
.hero h1 span { color: var(--accent-2); }
.hero p { font-size: clamp(16px, 2.2vw, 20px); color: var(--muted); margin: 0 0 20px; }
.cta-row { display: flex; gap: 12px; justify-content: center; }


.section { max-width: 1080px; margin: 0 auto; padding: 32px 20px; }
.section h2 { font-size: 28px; margin: 0 0 16px; }
.grid { display: grid; grid-template-columns: repeat( auto-fit, minmax(240px, 1fr) ); gap: 16px; }
figure { background: var(--card); padding: 12px; border: 1px solid #1d1d26; border-radius: 20px; }
figcaption { color: var(--muted); font-size: 14px; margin-top: 8px; }


.site-footer { border-top: 1px solid #1d1d26; padding: 20px; text-align: center; color: var(--muted); }


/* Forms */
label { display: block; font-size: 14px; color: var(--muted); margin-bottom: 8px; }
input, textarea { width: 100%; padding: 12px 14px; border-radius: 12px; border: 1px solid #2b2b39; background: #0f0f15; color: var(--text); }
.contact-form { display: grid; gap: 12px; max-width: 560px; }








