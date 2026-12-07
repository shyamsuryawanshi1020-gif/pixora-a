<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pixora-A — Share Your World</title>
  <style>
    :root {
      --purple: #7040d5;
      --purple2: #8b5cf6;
      --ink: #211b31;
      --muted: #827b91;
      --line: #eeeaf5;
      --bg: #f7f5fb;
      --white: #fff;
    }
    * { box-sizing: border-box; }
    body { margin: 0; background: var(--bg); color: var(--ink); font-family: Arial, sans-serif; }
    button, input { font-family: inherit; }
    button { cursor: pointer; }
    .topbar { height: 70px; background: var(--white); border-bottom: 1px solid var(--line); display: flex; align-items: center; justify-content: space-between; padding: 0 22px; position: sticky; top: 0; z-index: 10; }
    .brand { font-size: 26px; font-weight: 800; color: var(--purple); text-decoration: none; }
    .brand span { color: #f59e0b; }
    .search { width: 300px; background: #f6f4fa; border: 1px solid var(--line); border-radius: 30px; padding: 10px 18px; outline: none; }
    .nav { display: flex; gap: 20px; }
    .nav a { color: #625a70; text-decoration: none; font-size: 14px; font-weight: 600; }
    .nav a.active { color: var(--purple); }
    .layout { max-width: 980px; margin: 24px auto; padding: 0 18px; display: grid; grid-template-columns: 1fr 290px; gap: 24px; }
    .panel, .post, .side-card { background: var(--white); border: 1px solid var(--line); border-radius: 18px; box-shadow: 0 4px 15px rgba(0,0,0,0.03); }
    .stories { padding: 18px; margin-bottom: 20px; }
    .stories h2 { font-size: 16px; margin: 0 0 14px; }
    .story-row { display: flex; gap: 16px; overflow-x: auto; }
    .story { min-width: 68px; text-align: center; font-size: 12px; }
    .ring { width: 62px; height: 62px; padding: 3px; border-radius: 50%; background: linear-gradient(135deg, #f59e0b, #ec4899, #7040d5); margin: 0 auto 6px; }
    .ring img { width: 100%; height: 100%; border-radius: 50%; object-fit: cover; border: 2px solid var(--white); }
    .composer { padding: 16px; margin-bottom: 20px; display: flex; gap: 12px; }
    .composer input { flex: 1; border: 1px solid var(--line); background: #f6f4fa; padding: 12px 16px; border-radius: 25px; outline: none; }
    .btn-post { background: var(--purple); color: white; border: none; padding: 10px 22px; border-radius: 25px; font-weight: bold; }
    .post { margin-bottom: 20px; overflow: hidden; }
    .post-head { padding: 14px 18px; display: flex; align-items: center; gap: 12px; }
    .post-head img { width: 40px; height: 40px; border-radius: 50%; object-fit: cover; }
    .post-img { width: 100%; max-height: 440px; object-fit: cover; display: block; }
    .post-body { padding: 14px 18px; }
    .actions { display: flex; gap: 16px; margin-bottom: 10px; }
    .action-btn { background: none; border: none; font-size: 14px; font-weight: bold; color: var(--ink); padding: 0; }
    .action-btn.liked { color: #e11d48; }
    .side-card { padding: 18px; }
    .suggest-item { display: flex; align-items: center; justify-content: space-between; margin-top: 14px; }
    .follow-btn { background: #f3effb; color: var(--purple); border: none; padding: 6px 14px; border-radius: 15px; font-size: 12px; font-weight: bold; }
    @media (max-width: 780px) { .layout { grid-template-columns: 1fr; } .sidebar, .search { display: none; } }
  </style>
</head>
<body>
  <header class="topbar">
    <a href="#" class="brand">Pixora<span>-A</span></a>
    <input type="text" class="search" placeholder="Search friends, photos...">
    <nav class="nav">
      <a href="#" class="active">Home</a>
      <a href="#">Explore</a>
      <a href="#">Messages</a>
      <a href="#">Profile</a>
    </nav>
  </header>

  <main class="layout">
    <div>
      <section class="panel stories">
        <h2>Stories</h2>
        <div class="story-row">
          <div class="story"><div class="ring"><img src="https://unsplash.com" alt=""></div>Your Story</div>
          <div class="story"><div class="ring"><img src="https://unsplash.com" alt=""></div>aarav_k</div>
          <div class="story"><div class="ring"><img src="https://unsplash.com" alt=""></div>priya.art</div>
          <div class="story"><div class="ring"><img src="https://unsplash.com" alt=""></div>rohan_vlogs</div>
        </div>
      </section>

      <section class="panel composer">
        <input type="text" id="postInput" placeholder="Share something with the world...">
        <button class="btn-post" onclick="addPost()">Post</button>
      </section>

      <div id="feedContainer">
        <article class="post">
          <div class="post-head">
            <img src="https://unsplash.com" alt="">
            <div><strong>priya.art</strong><br><small style="color:#827b91;">Mumbai • 2 hours ago</small></div>
          </div>
          <img class="post-img" src="https://unsplash.com" alt="">
          <div class="post-body">
            <div class="actions">
              <button class="action-btn" onclick="toggleLike(this)">🤍 <span>142</span> Likes</button>
              <button class="action-btn">💬 18 Comments</button>
            </div>
            <p style="margin:0;font-size:14px;"><strong>priya.art</strong> Sunset views and peaceful vibes ✨ Welcome to Pixora-A!</p>
          </div>
        </article>
      </div>
    </div>

    <aside class="sidebar">
      <div class="side-card">
        <strong>shyam_suryawanshi</strong>
        <p style="margin:4px 0 16px;font-size:12px;color:#827b91;">Creator of Pixora-A</p>
        <hr style="border:0;border-top:1px solid #eeeaf5;">
        <p style="font-size:13px;font-weight:bold;color:#827b91;">Suggested for you</p>
        <div class="suggest-item"><span>rohan_vlogs</span><button class="follow-btn" onclick="this.innerText='Following'">Follow</button></div>
        <div class="suggest-item"><span>neha_travels</span><button class="follow-btn" onclick="this.innerText='Following'">Follow</button></div>
      </div>
    </aside>
  </main>

  <script>
    function toggleLike(btn) {
      const span = btn.querySelector('span');
      let count = parseInt(span.innerText);
      if (btn.classList.contains('liked')) {
        btn.classList.remove('liked');
        btn.innerHTML = `🤍 <span>${count - 1}</span> Likes`;
      } else {
        btn.classList.add('liked');
        btn.innerHTML = `❤️ <span>${count + 1}</span> Likes`;
      }
    }
    function addPost() {
      const input = document.getElementById('postInput');
      const text = input.value.trim();
      if (!text) return;
      const feed = document.getElementById('feedContainer');
      const div = document.createElement('article');
      div.className = 'post';
      div.innerHTML = `<div class="post-head"><div><strong>shyam_suryawanshi</strong><br><small style="color:#827b91;">Just now</small></div></div><div class="post-body"><p style="margin:0 0 12px;font-size:15px;">${text}</p><div class="actions"><button class="action-btn" onclick="toggleLike(this)">🤍 <span>0</span> Likes</button></div></div>`;
      feed.prepend(div);
      input.value = '';
    }
  </script>
</body>
</html>
