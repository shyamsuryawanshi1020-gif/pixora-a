<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#6d3bd1">
<title>Pixora-A — Share Your World</title>
<style>
:root{--purple:#7040d5;--purple2:#8b5cf6;--ink:#211b31;--muted:#827b91;--line:#eeeaf5;--bg:#f7f5fb;--white:#fff}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font-family:Inter,Arial,sans-serif}
button,input{font:inherit}button{cursor:pointer}
.topbar{height:70px;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 max(22px,calc((100% - 1120px)/2));position:sticky;top:0;z-index:5;gap:20px}
.brand{font-size:27px;font-weight:850;letter-spacing:-1.2px;color:var(--purple);white-space:nowrap}.brand span{color:#f08ab8}
.search{width:min(340px,34vw);background:#f6f4fa;border:1px solid var(--line);border-radius:30px;padding:12px 17px;outline:none}.search:focus,.composer input:focus{border-color:#a88be9}
.nav{display:flex;gap:17px}.nav a{color:#625a70;text-decoration:none;font-size:14px;font-weight:650}.nav a:hover{color:var(--purple)}
.layout{max-width:1120px;margin:28px auto;padding:0 18px;display:grid;grid-template-columns:minmax(0,1fr) 280px;gap:24px}
.panel,.post,.side-card{background:#fff;border:1px solid var(--line);border-radius:18px;box-shadow:0 8px 28px rgba(46,27,85,.045)}
.stories{padding:19px 20px;margin-bottom:18px}.section-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:15px}.section-head h2{font-size:17px;margin:0}.hint{font-size:12px;color:var(--muted)}
.story-row{display:flex;gap:18px;overflow:auto;padding:2px 0 5px}.story{min-width:65px;text-align:center;font-size:12px;color:#625a70}.ring{width:62px;height:62px;padding:3px;border-radius:50%;background:linear-gradient(135deg,#ff9c68,#d34dc7,#7040d5);margin:0 auto 7px}.ring img{width:100%;height:100%;border:3px solid white;border-radius:50%;object-fit:cover}.story:first-child .ring{background:#eee9f8}.composer{padding:17px 19px;margin-bottom:18px}.composer-row{display:flex;gap:12px;align-items:center}.composer input{flex:1;min-width:0;border:1px solid var(--line);background:#faf9fc;border-radius:30px;padding:13px 17px;outline:none}.btn{border:0;border-radius:25px;background:var(--purple);color:#fff;padding:12px 19px;font-weight:700}.btn:hover{background:#5930b6}.post{overflow:hidden;margin-bottom:19px}.post-head{display:flex;align-items:center;gap:11px;padding:16px 18px}.avatar{width:42px;height:42px;border-radius:50%;object-fit:cover}.user{font-weight:750;font-size:14px}.location{font-size:12px;color:var(--muted);margin-top:3px}.more{margin-left:auto;border:0;background:transparent;color:#8c8499;font-size:21px}.post-image{display:block;width:100%;max-height:540px;object-fit:cover;background:#eee}.post-actions{display:flex;align-items:center;gap:17px;padding:13px 17px 4px}.action{border:0;background:transparent;color:#554d63;font-size:14px;padding:4px 0}.action:hover{color:var(--purple)}.post-copy{padding:5px 18px 17px;font-size:14px;line-height:1.5}.likes{font-weight:750;margin-bottom:5px}.caption strong{margin-right:5px}.comment-area{display:flex;gap:8px;padding:0 18px 16px}.comment-area input{flex:1;min-width:0;border:1px solid var(--line);border-radius:20px;padding:9px 12px;outline:none;font-size:13px}.comment-area button{border:0;background:transparent;color:var(--purple);font-weight:700}.side-card{padding:21px;text-align:center;position:sticky;top:92px;height:max-content}.side-avatar{width:86px;height:86px;border-radius:50%;object-fit:cover;margin-bottom:10px}.side-card h3{margin:5px 0;font-size:17px}.side-card p{font-size:13px;color:var(--muted);line-height:1.5}.stats{display:flex;justify-content:space-around;margin:18px 0;padding:14px 0;border-top:1px solid var(--line);border-bottom:1px solid var(--line)}.stats b{display:block;font-size:16px}.stats span{font-size:11px;color:var(--muted)}.suggestion{text-align:left;margin-top:18px}.suggestion h4{font-size:13px;margin:0 0 12px}.person{display:flex;align-items:center;gap:9px;margin:11px 0}.person img{width:34px;height:34px;border-radius:50%;object-fit:cover}.person div{font-size:12px;font-weight:700;flex:1}.person button{border:0;background:transparent;color:var(--purple);font-size:12px;font-weight:700}
.empty{padding:32px;text-align:center;color:var(--muted);display:none}.footer{text-align:center;color:#a29bad;font-size:12px;padding:20px 0 35px}
@media(max-width:760px){.topbar{height:auto;min-height:64px;padding:12px 15px;flex-wrap:wrap}.brand{font-size:24px}.search{order:3;width:100%;max-width:none}.nav{gap:11px}.nav a{font-size:12px}.layout{display:block;margin:16px auto;padding:0 10px}.side-card{display:none}.stories{padding:16px}.post-image{max-height:440px}.composer{padding:14px}.btn{padding:11px 15px}}
</style>
</head>
<body>
<header class="topbar">
  <div class="brand">Pixora<span>•</span>A</div>
  <input class="search" id="search" type="search" placeholder="Search people or posts..." aria-label="Search posts">
  <nav class="nav"><a href="#">⌂ Home</a><a href="#feed">Explore</a><a href="#create">＋ Create</a></nav>
</header>
<main class="layout">
<section>
  <section class="panel stories">
    <div class="section-head"><h2>Stories</h2><span class="hint">See what's happening</span></div>
    <div class="story-row">
      <div class="story"><div class="ring"><img src="https://i.pravatar.cc/100?img=11" alt="Your story"></div><div>Your story</div></div>
      <div class="story"><div class="ring"><img src="https://i.pravatar.cc/100?img=32" alt="Rahul"></div><div>rahul</div></div>
      <div class="story"><div class="ring"><img src="https://i.pravatar.cc/100?img=44" alt="Priya"></div><div>priya</div></div>
      <div class="story"><div class="ring"><img src="https://i.pravatar.cc/100?img=15" alt="Aman"></div><div>aman</div></div>
      <div class="story"><div class="ring"><img src="https://i.pravatar.cc/100?img=25" alt="Neha"></div><div>neha</div></div>
      <div class="story"><div class="ring"><img src="https://i.pravatar.cc/100?img=5" alt="Arjun"></div><div>arjun</div></div>
    </div>
  </section>
  <section class="panel composer" id="create">
    <div class="section-head"><h2>Create a post</h2><span class="hint">Share a thought</span></div>
    <div class="composer-row"><input id="postText" placeholder="What's on your mind?" maxlength="500"><button class="btn" id="publish">Post</button></div>
  </section>
  <section id="feed">
    <article class="post" data-search="rahul sharma nanded beautiful nature travel">
      <div class="post-head"><img class="avatar" src="https://i.pravatar.cc/100?img=12" alt="Rahul"><div><div class="user">Rahul Sharma</div><div class="location">Nanded, Maharashtra · 2 hours ago</div></div><button class="more" aria-label="More options">···</button></div>
      <img class="post-image" src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=1200" alt="Scenic nature landscape">
      <div class="post-actions"><button class="action like">♡ Like</button><button class="action comment-focus">♡ Comment</button><button class="action share">↗️ Share</button></div>
      <div class="post-copy"><div class="likes">128 likes</div><div class="caption"><strong>rahul_sharma</strong>Beautiful moments and beautiful memories. ✨</div></div>
      <div class="comment-area"><input placeholder="Add a comment..." aria-label="Add a comment"><button class="send-comment">Post</button></div>
    </article>
    <article class="post" data-search="priya patel mumbai travel mountains lake">
      <div class="post-head"><img class="avatar" src="https://i.pravatar.cc/100?img=44" alt="Priya"><div><div class="user">Priya Patel</div><div class="location">Mumbai, India · 5 hours ago</div></div><button class="more" aria-label="More options">···</button></div>
      <img class="post-image" src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=1200" alt="Mountain lake landscape">
      <div class="post-actions"><button class="action like">♡ Like</button><button class="action comment-focus">♡ Comment</button><button class="action share">↗️ Share</button></div>
      <div class="post-copy"><div class="likes">96 likes</div><div class="caption"><strong>priya_patel</strong>Collect moments, not things. 💜</div></div>
      <div class="comment-area"><input placeholder="Add a comment..." aria-label="Add a comment"><button class="send-comment">Post</button></div>
    </article>
  </section>
  <div class="empty" id="empty">No matching posts found.</div>
  <div class="footer">© 2026 Pixora-A · Share your world</div>
</section>
<aside class="side-card">
  <img class="side-avatar" src="https://i.pravatar.cc/150?img=11" alt="Pixora profile">
  <h3>Welcome to Pixora-A</h3><p>Discover people, share your moments and connect with your world.</p>
  <div class="stats"><div><b>2</b><span>Posts</span></div><div><b>128</b><span>Followers</span></div><div><b>85</b><span>Following</span></div></div>
  <button class="btn" id="follow">＋ Follow</button>
  <div class="suggestion"><h4>People you may know</h4>
    <div class="person"><img src="https://i.pravatar.cc/100?img=21" alt=""><div>Neha Verma</div><button class="follow-small">Follow</button></div>
    <div class="person"><img src="https://i.pravatar.cc/100?img=16" alt=""><div>Aman Joshi</div><button class="follow-small">Follow</button></div>
    <div class="person"><img src="https://i.pravatar.cc/100?img=33" alt=""><div>Riya Shah</div><button class="follow-small">Follow</button></div>
  </div>
</aside>
</main>
<script>
const feed=document.getElementById('feed');
document.getElementById('publish').addEventListener('click',()=>{
  const input=document.getElementById('postText');
  const value=input.value.trim();
  if(!value){alert('Please write something before posting.');return;}
  const article=document.createElement('article');
  article.className='post';
  article.dataset.search=value.toLowerCase()+' you';
  const head=document.createElement('div');head.className='post-head';
  const avatar=document.createElement('img');avatar.className='avatar';avatar.src='https://i.pravatar.cc/100?img=11';avatar.alt='Your avatar';
  const details=document.createElement('div');details.innerHTML='<div class="user">You</div><div class="location">Just now</div>';
  head.append(avatar,details);
  const copy=document.createElement('div');copy.className='post-copy';
  const caption=document.createElement('div');caption.className='caption';caption.textContent=value;
  copy.append(caption);
  const actions=document.createElement('div');actions.className='post-actions';
  const like=document.createElement('button');like.className='action like';like.textContent='♡ Like';actions.append(like);
  article.append(head,copy,actions);
  feed.prepend(article);input.value='';attachPostHandlers(article);
});
function attachPostHandlers(root){
  root.querySelectorAll('.like').forEach(btn=>btn.onclick=()=>{
    const liked=btn.dataset.liked==='yes';btn.dataset.liked=liked?'no':'yes';btn.textContent=liked?'♡ Like':'♥️ Liked';btn.style.color=liked?'':'#e04478';
  });
  root.querySelectorAll('.comment-focus').forEach(btn=>btn.onclick=()=>root.querySelector('.comment-area input')?.focus());
  root.querySelectorAll('.send-comment').forEach(btn=>btn.onclick=()=>{
    const input=btn.previousElementSibling;const value=input.value.trim();if(!value)return;
    const comment=document.createElement('div');comment.className='post-copy';comment.textContent='You: '+value;btn.closest('.post').insertBefore(comment,btn.closest('.comment-area'));input.value='';
  });
  root.querySelectorAll('.share').forEach(btn=>btn.onclick=()=>{
    if(navigator.share){navigator.share({title:'Pixora-A',text:'Check out this post on Pixora-A'}).catch(()=>{});}
    else if(navigator.clipboard){navigator.clipboard.writeText(location.href).then(()=>alert('Page link copied!')).catch(()=>alert('Share Pixora-A with your friends!'));}
    else alert('Share Pixora-A with your friends!');
  });
}
document.querySelectorAll('.post').forEach(attachPostHandlers);
document.getElementById('search').addEventListener('input',e=>{
  const q=e.target.value.toLowerCase();let count=0;
  document.querySelectorAll('#feed .post').forEach(post=>{
    const match=(post.dataset.search||post.innerText).toLowerCase().includes(q);
    post.style.display=match?'':'none';if(match)count++;
  });
  document.getElementById('empty').style.display=count?'none':'block';
});
document.getElementById('follow').addEventListener('click',e=>{
  const following=e.currentTarget.dataset.following==='yes';
  e.currentTarget.dataset.following=following?'no':'yes';
  e.currentTarget.textContent=following?'＋ Follow':'✓ Following';
});
document.querySelectorAll('.follow-small').forEach(btn=>btn.addEventListener('click',()=>{
  btn.textContent=btn.textContent==='Follow'?'Following':'Follow';
}));
</script>
</body>
</html>
