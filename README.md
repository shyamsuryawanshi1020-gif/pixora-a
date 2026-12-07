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
      --orange: #f08ab8;
      --ink: #211b31;
      --muted: #827b91;
      --line: #eeeaf5;
      --bg: #f7f5fb;
      --white: #fff;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background: var(--bg);
      color: var(--ink);
      font-family: 'Inter', Arial, sans-serif;
    }

    button, input {
      font-family: inherit;
    }

    button {
      cursor: pointer;
    }

    /* Top Navigation Bar */
    .topbar {
      height: 70px;
      background: var(--white);
      border-bottom: 1px solid var(--line);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 22px;
      position: sticky;
      top: 0;
      z-index: 10;
      gap: 20px;
    }

    .brand {
      font-size: 26px;
      font-weight: 850;
      letter-spacing: -1px;
      color: var(--purple);
      white-space: nowrap;
      text-decoration: none;
    }

    .brand span {
      color: #f59e0b;
    }

    .search {
      width: min(340px, 35vw);
      background: #f6f4fa;
      border: 1px solid var(--line);
      border-radius: 30px;
      padding: 10px 18px;
      outline: none;
      font-size: 14px;
    }

    .search:focus {
      border-color: var(--purple2);
      background: var(--white);
    }

    .nav {
      display: flex;
      gap: 20px;
      align-items: center;
    }

    .nav a {
      color: #625a70;
      text-decoration: none;
      font-size: 14px;
      font-weight: 600;
    }

    .nav a:hover, .nav a.active {
      color: var(--purple);
    }

    /* Main Layout */
    .layout {
      max-width: 1050px;
      margin: 24px auto;
      padding: 0 18px;
      display: grid;
      grid-template-columns: minmax(0, 1fr) 300px;
      gap: 24px;
    }

    .panel, .post, .side-card {
      background: var(--white);
      border: 1px solid var(--line);
      border-radius: 18px;
      box-shadow: 0 6px 20px rgba(46, 27, 85, 0.04);
    }

    /* Stories Section */
    .stories {
      padding: 18px 20px;
      margin-bottom: 20px;
    }

    .section-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .section-head h2 {
      font-size: 16px;
      margin: 0;
    }

    .hint {
      font-size: 12px;
      color: var(--muted);
    }

    .story-row {
      display: flex;
      gap: 16px;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .story-row::-webkit-scrollbar {
      display: none;
    }

    .story {
      min-width: 68px;
      text-align: center;
      font-size: 12px;
      color: #4b4458;
      cursor: pointer;
    }

    .ring {
      width: 64px;
      height: 64px;
      padding: 3px;
      border-radius: 50%;
      background: linear-gradient(135deg, #f59e0b, #ec4899, #7040d5);
      margin: 0 auto 6px;
    }

    .ring.add {
      background: var(--line);
    }

    .ring img, .avatar {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
      border: 2px solid var(--white);
      display: block;
    }

    /* Create Post Box */
    .composer {
      padding: 16px 20px;
      margin-bottom: 20px;
      display: flex;
      gap: 12px;
      align-items: center;
    }

    .composer input {
      flex: 1;
      border: 1px solid var(--line);
      background: #f6f4fa;
      padding: 12px 16px;
      border-radius: 25px;
      outline: none;
    }

    .btn-post {
      background: var(--purple);
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 25px;
      font-weight: 600;
    }

    .btn-post:hover {
      background: var(--purple2);
    }

    /* Feed Post Cards */
    .post {
      margin-bottom: 22px;
      overflow: hidden;
    }

    .post-head {
      padding: 14px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .user-info {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .user-info img {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      object-fit: cover;
    }

    .user-name {
      font-weight: 700;
      font-size: 14px;
      margin: 0;
    }

    .post-time {
      font-size: 12px;
      color: var(--muted);
      margin: 2px 0 0;
    }

    .post-img {
      width: 100%;
      max-height: 460px;
      object-fit: cover;
      display: block;
    }

    .post-body {
      padding: 14px 18px;
    }

    .actions {
      display: flex;
      gap: 16px;
      margin-bottom: 10px;
    }

    .action-btn {
      background: none;
      border: none;
      font-size: 14px;
      font-weight: 600;
      color: var(--ink);
      padding: 0;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .action-btn.liked {
      color: #e11d48;
    }

    .caption {
      font-size: 14px;
      line-height: 1.5;
      margin: 0;
    }

    /* Right Sidebar */
    .side-card {
      padding: 18px;
      margin-bottom: 18px;
    }

    .profile-mini {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 16px;
    }

    .profile-mini img {
      width: 50px;
      height: 50px;
      border-radius: 50%;
      object-fit: cover;
    }

    .suggest-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 14px;
    }

    .follow-btn {
      background: #f3effb;
      color: var(--purple);
      border: none;
      padding: 6px 14px;
      border-radius: 15px;
      font-size: 12px;
      font-weight: 700;
    }

    /* Mobile Responsive */
    @media (max-width: 820px) {
      .layout {
        grid-template-columns: 1fr;
      }
      .sidebar {
        display: none;
      }
      .search {
        display: none;
      }
    }
  </style>
</head>
<body>

  <!-- Top Navbar -->
  <header class="topbar">
    <a href="#" class="brand">Pixora<span>-A</span></a>
    <input type="text" class="search" placeholder="Search friends, photos, tags...">
    <nav class="nav">
      <a href="#" class="active">Home</a>
      <a href="#">Explore</a>
      <a href="#">Messages</a>
      <a href="#">Profile</a>
    </nav>
  </header>

  <!-- Main Content -->
  <main class="layout">
    
    <!-- Left Feed Column -->
    <div class="feed-col">
      
      <!-- Stories -->
      <section class="panel stories">
        <div class="section-head">
          <h2>Stories</h2>
          <span class="hint">Watch all</span>
        </div>
        <div class="story-row">
          <div class="story">
            <div class="ring add">
              <img src="https://unsplash.com" alt="Your Story">
            </div>
            Your Story
          </div>
          <div class="story">
            <div class="ring">
              <img src="https://unsplash.com" alt="Aarav">
            </div>
            aarav_k
          </div>
          <div class="story">
            <div class="ring">
              <img src="https://unsplash.com" alt="Priya">
            </div>
            priya.art
          </div>
          <div class="story">
            <div class="ring">
              <img src="https://unsplash.com" alt="Rohan">
            </div>
            rohan_vlogs
          </div>
          <div class="story">
            <div class="ring">
              <img src="https://unsplash.com" alt="Neha">
            </div>
            neha_travels
          </div>
        </div>
      </section>

      <!-- Create Post Box -->
      <section class="panel composer">
        <input type="text" id="postInput" placeholder="Share something with the world...">
        <button class="btn-post" onclick="addPost()">Post</button>
      </section>

      <!-- Posts Feed -->
      <div id="feedContainer">
        
        <!-- Post 1 -->
        <article class="post">
          <div class="post-head">
            <div class="user-info">
              <img src="https://unsplash.com" alt="User">
              <div>
                <p class="user-name">priya.art</p>
                <p class="post-time">Mumbai, India • 2 hours ago</p>
              </div>
            </div>
            <span>•••</span>
          </div>
          <img class="post-img" src="https://unsplash.com" alt="Nature">
          <div class="post-body">
            <div class="actions">
              <button class="action-btn" onclick="toggleLike(this)">🤍 <span>142</span> Likes</button>
              <button class="action-btn">💬 18 Comments</button>
              <button class="action-btn">📤 Share</button>
            </div>
            <p class="caption"><strong>priya.art</strong> Sunset views and peaceful vibes ✨ Welcome to Pixora-A! #nature #photography</p>
          </div>
        </article>

        <!-- Post 2 -->
        <article class="post">
          <div class="post-head">
            <div class="user-info">
              <img src="https://unsplash.com" alt="User">
              <div>
                <p class="user-name">aarav_k</p>
                <p class="post-time">Pune • 5 hours ago</p>
              </div>
            </div>
            <span>•••</span>
          </div>
          <img class="post-img" src="https://unsplash.com" alt="Coding">
          <div class="post-body">
            <div class="actions">
