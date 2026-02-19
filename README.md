[index (6).html](https://github.com/user-attachments/files/25403151/index.6.html)[Uploading ind---
layout: none
---
<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8">

<meta name="viewport" content="width=1280">
<title>athleti.co — Marcus Thornton Player Profile</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Barlow:wght@400;500;700&family=Barlow+Condensed:wght@400;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #F4F3F0;
    --surface: #FFFFFF;
    --surface-alt: #ECEAE5;
    --border: #D8D5CE;
    --text-primary: #1A1A1A;
    --text-secondary: #5C5A54;
    --text-muted: #8E8B82;
    --accent: #C8102E;
    --accent-light: #FDE8EB;
    --accent-dark: #9B0C23;
    --navy: #0C2340;
    --navy-light: #E8ECF2;
    --gold: #D4A843;
    --green: #2E7D32;
    --green-light: #E8F5E9;
    --radar-fill: rgba(200, 16, 46, 0.15);
    --radar-stroke: #C8102E;
    --shadow-sm: 0 1px 3px rgba(0,0,0,0.06);
    --radius: 8px;
    --radius-sm: 5px;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Barlow', sans-serif;
    background: var(--bg);
    color: var(--text-primary);
    -webkit-font-smoothing: antialiased;
    width: 1280px;
    height: 720px;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  /* ─── NAV ─── */
  .nav {
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    padding: 0 20px;
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-shrink: 0;
  }
  .nav-logo {
    display: flex; align-items: center; gap: 5px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 18px; color: var(--navy);
    letter-spacing: 1px; text-decoration: none;
  }
  .nav-logo .logo-co { color: var(--accent); }
  .nav-logo svg { width: 20px; height: 20px; }
  .nav-links {
    display: flex; gap: 4px;
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 600; font-size: 10px;
    text-transform: uppercase; letter-spacing: 1.5px;
  }
  .nav-links a { text-decoration: none; color: var(--text-secondary); padding: 3px 8px; border-radius: 3px; }
  .nav-links a.active { color: var(--navy); background: var(--navy-light); }

  /* ─── HERO ─── */
  .hero {
    background: linear-gradient(135deg, var(--navy) 0%, #14345A 60%, #1B4472 100%);
    margin: 8px 14px 0;
    border-radius: var(--radius) var(--radius) 0 0;
    padding: 10px 18px;
    display: flex; align-items: center; gap: 16px;
    position: relative; overflow: hidden; color: #fff;
    flex-shrink: 0;
  }
  .hero::after {
    content: ''; position: absolute;
    bottom: 0; left: 0; right: 0; height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--gold), var(--accent));
  }
  .player-avatar {
    width: 58px; height: 68px;
    background: rgba(255,255,255,0.08);
    border-radius: var(--radius-sm);
    border: 1.5px solid rgba(255,255,255,0.15);
    display: flex; align-items: center; justify-content: center;
    position: relative; flex-shrink: 0;
  }
  .player-silhouette { width: 28px; height: 34px; opacity: 0.5; }
  .avatar-badge {
    position: absolute; top: 2px; left: 2px;
    background: var(--accent); color: #fff;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 12px; line-height: 1; padding: 1px 3px; border-radius: 2px;
  }
  .avatar-badge-sm { font-size: 7px; background: rgba(255,255,255,0.15); padding: 0 2px; border-radius: 1px; margin-left: 2px; }
  .avatar-pos {
    position: absolute; bottom: 2px; left: 2px;
    background: rgba(255,255,255,0.12);
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 7px; letter-spacing: 0.8px; padding: 1px 4px; border-radius: 2px;
  }
  .avatar-number {
    font-family: 'Bebas Neue', sans-serif; font-size: 24px;
    opacity: 0.2; position: absolute; bottom: 6px; right: 4px; line-height: 1;
  }

  .hero-info { flex: 1; }
  .hero-name {
    font-family: 'Bebas Neue', sans-serif; font-size: 30px;
    line-height: 0.95; letter-spacing: 1px;
  }
  .hero-name span { color: var(--accent); }
  .hero-meta {
    display: flex; gap: 18px; margin-top: 4px;
    font-family: 'Barlow Condensed', sans-serif;
  }
  .meta-item label { font-size: 7px; text-transform: uppercase; letter-spacing: 1px; color: rgba(255,255,255,0.5); display: block; }
  .meta-item span { font-size: 13px; font-weight: 700; }
  .stars { color: var(--gold); font-size: 11px; letter-spacing: 1px; }
  .hero-school {
    display: flex; align-items: center; gap: 8px; margin-top: 6px;
    padding-top: 6px; border-top: 1px solid rgba(255,255,255,0.1);
  }
  .school-icon { font-size: 12px; }
  .school-name { font-weight: 700; font-size: 11px; text-transform: uppercase; letter-spacing: 0.5px; }
  .school-conf { font-size: 9px; color: rgba(255,255,255,0.5); }
  .status-badge {
    margin-left: auto;
    background: var(--green); color: #fff;
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 9px; letter-spacing: 1.5px; text-transform: uppercase;
    padding: 3px 10px; border-radius: 12px;
  }

  /* ─── MAIN GRID: 4 columns ─── */
  .content {
    display: grid;
    grid-template-columns: 1.1fr 0.9fr 1fr 1fr;
    gap: 10px;
    padding: 0 14px 10px;
    margin-top: 0;
    flex: 1;
    min-height: 0;
  }

  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 10px 12px;
    box-shadow: var(--shadow-sm);
    overflow: hidden;
  }
  .card-label {
    font-family: 'Barlow Condensed', sans-serif;
    font-weight: 700; font-size: 9px;
    text-transform: uppercase; letter-spacing: 1.5px;
    color: var(--accent); margin-bottom: 6px;
  }

  /* Column 1: Highlight + Ratings stacked */
  .col1 {
    display: flex; flex-direction: column; gap: 8px;
    border-radius: 0 0 var(--radius) var(--radius);
  }
  .highlight-card {
    border-radius: 0 0 var(--radius) var(--radius);
    border-top: none;
    padding: 8px 10px;
    flex-shrink: 0;
  }
  .video-player {
    background: #111;
    border-radius: var(--radius-sm);
    height: 90px;
    position: relative; overflow: hidden; cursor: pointer;
  }
  .video-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(180deg, transparent 40%, rgba(0,0,0,0.7));
    display: flex; align-items: center; justify-content: center;
  }
  .play-btn {
    width: 32px; height: 32px;
    background: var(--accent); border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 2px 10px rgba(200,16,46,0.4);
  }
  .play-btn svg { fill: #fff; margin-left: 2px; width: 10px; height: 10px; }
  .video-info { position: absolute; bottom: 6px; left: 8px; color: #fff; }
  .video-info h4 { font-family: 'Barlow Condensed', sans-serif; font-size: 10px; font-weight: 700; }
  .video-info p { font-size: 8px; opacity: 0.7; }
  .video-time { position: absolute; bottom: 6px; right: 8px; color: rgba(255,255,255,0.7); font-size: 9px; font-family: 'Barlow Condensed', sans-serif; }
  .video-badge {
    position: absolute; top: 6px; left: 6px;
    background: var(--accent); color: #fff;
    font-family: 'Barlow Condensed', sans-serif; font-weight: 600;
    font-size: 8px; text-transform: uppercase; letter-spacing: 0.8px;
    padding: 2px 6px; border-radius: 3px;
  }
  .clip-strip { display: flex; gap: 4px; margin-top: 6px; overflow-x: auto; }
  .clip-strip::-webkit-scrollbar { height: 0; }
  .clip-thumb {
    flex-shrink: 0; width: 62px;
    background: var(--surface-alt);
    border-radius: 4px; padding: 4px;
    text-align: center; cursor: pointer;
    border: 1px solid var(--border);
  }
  .clip-thumb:hover { border-color: var(--accent); }
  .clip-dot {
    width: 14px; height: 14px;
    background: var(--accent-light); border: 1.5px solid var(--accent);
    border-radius: 50%; display: flex; align-items: center; justify-content: center;
    margin: 0 auto 2px;
  }
  .clip-dot svg { width: 5px; height: 5px; fill: var(--accent); }
  .clip-label { font-family: 'Barlow Condensed', sans-serif; font-weight: 600; font-size: 7px; color: var(--text-secondary); }

  /* Ratings */
  .ratings-card { flex: 1; min-height: 0; overflow-y: auto; }
  .ratings-card::-webkit-scrollbar { width: 0; }
  .rating-section { margin-bottom: 6px; }
  .rating-section-title {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 8px; text-transform: uppercase; letter-spacing: 1.5px;
    color: var(--text-muted); margin-bottom: 4px;
    padding-bottom: 3px; border-bottom: 1px solid var(--border);
  }
  .rating-row { display: flex; align-items: center; margin-bottom: 3px; }
  .rating-label { font-size: 9px; font-weight: 500; color: var(--text-secondary); flex: 0 0 72px; }
  .rating-bar-wrap { flex: 1; height: 4px; background: var(--surface-alt); border-radius: 2px; margin: 0 6px; overflow: hidden; }
  .rating-bar { height: 100%; border-radius: 2px; background: linear-gradient(90deg, var(--accent), var(--accent-dark)); }
  .rating-val { font-family: 'Barlow Condensed', sans-serif; font-weight: 700; font-size: 10px; width: 20px; text-align: right; }

  /* Column 2: Radar + Archetype */
  .col2 { display: flex; flex-direction: column; gap: 8px; }
  .radar-wrap { display: flex; justify-content: center; padding: 0; }
  .archetype-box {
    background: linear-gradient(135deg, var(--navy) 0%, #1B4472 100%);
    border-radius: var(--radius-sm); padding: 8px 12px;
    display: flex; align-items: center; gap: 10px; color: #fff;
    margin-bottom: 8px;
  }
  .archetype-icon {
    width: 30px; height: 30px; background: rgba(255,255,255,0.1);
    border-radius: 6px; display: flex; align-items: center; justify-content: center;
    font-size: 14px;
  }
  .archetype-label { font-size: 7px; text-transform: uppercase; letter-spacing: 1.2px; opacity: 0.6; font-family: 'Barlow Condensed', sans-serif; }
  .archetype-name { font-family: 'Bebas Neue', sans-serif; font-size: 18px; color: var(--accent); line-height: 1; margin-top: 1px; }

  .combine-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 5px; }
  .combine-stat {
    background: var(--surface-alt); border-radius: var(--radius-sm);
    padding: 6px; text-align: center; border: 1px solid var(--border);
  }
  .combine-stat-label { font-family: 'Barlow Condensed', sans-serif; font-weight: 600; font-size: 7px; text-transform: uppercase; letter-spacing: 1px; color: var(--text-muted); margin-bottom: 1px; }
  .combine-stat-val { font-family: 'Bebas Neue', sans-serif; font-size: 20px; color: var(--navy); line-height: 1; }
  .combine-stat-unit { font-size: 7px; color: var(--text-muted); font-family: 'Barlow Condensed', sans-serif; }

  /* Column 3: Rankings */
  .rankings-card { overflow-y: auto; }
  .rankings-card::-webkit-scrollbar { width: 0; }
  .rankings-list { list-style: none; }
  .rank-header-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px; }
  .rank-subtitle { font-family: 'Barlow Condensed', sans-serif; font-size: 8px; color: var(--text-muted); }
  .rank-see-all { font-family: 'Barlow Condensed', sans-serif; font-weight: 600; font-size: 8px; color: var(--accent); text-decoration: none; text-transform: uppercase; }
  .rank-item {
    display: flex; align-items: center; gap: 6px;
    padding: 5px 6px; border-radius: 4px;
    border: 1px solid transparent; margin-bottom: 1px;
  }
  .rank-item:hover { background: var(--surface-alt); }
  .rank-item.current {
    background: var(--accent-light);
    border: 1.5px solid var(--accent);
    box-shadow: 0 0 0 2px rgba(200,16,46,0.08);
  }
  .rank-number { font-family: 'Bebas Neue', sans-serif; font-size: 16px; color: var(--text-muted); width: 18px; text-align: center; flex-shrink: 0; line-height: 1; }
  .rank-item.current .rank-number { color: var(--accent); }
  .rank-gold .rank-number { color: var(--gold) !important; }
  .rank-silver .rank-number { color: #8C8C8C !important; }
  .rank-avatar {
    width: 26px; height: 26px; border-radius: 50%;
    background: var(--surface-alt); border: 1.5px solid var(--border);
    display: flex; align-items: center; justify-content: center; flex-shrink: 0;
  }
  .rank-avatar svg { width: 14px; height: 16px; opacity: 0.35; }
  .rank-item.current .rank-avatar { border-color: var(--accent); background: #fff; }
  .rank-info { flex: 1; min-width: 0; }
  .rank-name {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 10px; color: var(--text-primary); line-height: 1.2;
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  }
  .rank-item.current .rank-name { color: var(--accent-dark); }
  .rank-detail { font-size: 8px; color: var(--text-muted); font-family: 'Barlow Condensed', sans-serif; }
  .rank-score {
    font-family: 'Bebas Neue', sans-serif; font-size: 14px;
    color: var(--text-primary); flex-shrink: 0;
    background: var(--surface-alt); padding: 1px 6px; border-radius: 3px; line-height: 1.3;
  }
  .rank-item.current .rank-score { background: var(--accent); color: #fff; }
  .rank-gold .rank-score { background: var(--gold) !important; color: #fff !important; }
  .rank-change { font-size: 7px; font-family: 'Barlow Condensed', sans-serif; font-weight: 700; margin-left: 2px; }
  .rank-change.up { color: var(--green); }
  .rank-change.down { color: var(--accent); }
  .rank-change.same { color: var(--text-muted); }
  .rank-divider { height: 1px; background: var(--border); margin: 3px 0; }

  /* Column 4: Recruit + Stats */
  .col4 { display: flex; flex-direction: column; gap: 8px; }
  .recruit-card .card-label { color: var(--green); }
  .btn-contact {
    display: flex; align-items: center; justify-content: center; gap: 5px;
    width: 100%; padding: 8px;
    background: var(--accent); color: #fff; border: none;
    border-radius: var(--radius-sm);
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 10px; text-transform: uppercase; letter-spacing: 1.2px;
    cursor: pointer; box-shadow: 0 2px 6px rgba(200,16,46,0.25);
  }
  .btn-save {
    display: flex; align-items: center; justify-content: center; gap: 5px;
    width: 100%; padding: 8px;
    background: transparent; color: var(--text-secondary);
    border: 1px solid var(--border); border-radius: var(--radius-sm);
    font-family: 'Barlow Condensed', sans-serif; font-weight: 700;
    font-size: 10px; text-transform: uppercase; letter-spacing: 1.2px;
    cursor: pointer; margin-top: 4px;
  }

  /* Stats table */
  .stats-card { flex: 1; min-height: 0; }
  .stats-table { width: 100%; border-collapse: collapse; }
  .stats-table thead th {
    font-family: 'Barlow Condensed', sans-serif; font-weight: 600;
    font-size: 8px; text-transform: uppercase; letter-spacing: 1px;
    color: var(--text-muted); text-align: left;
    padding: 3px 4px; border-bottom: 1.5px solid var(--border);
  }
  .stats-table tbody td {
    padding: 4px 4px; font-size: 10px; font-weight: 500;
    border-bottom: 1px solid var(--surface-alt);
  }
  .stats-table tbody tr:last-child td { border-bottom: none; font-weight: 700; }
  .stats-table .hl { color: var(--accent); font-weight: 700; }
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav">
  <a href="#" class="nav-logo">
    <svg viewBox="0 0 32 32" fill="none">
      <path d="M16 1L30 10L26 30H6L2 10L16 1Z" fill="#0C2340"></path>
      <circle cx="18" cy="8.5" r="2.5" fill="white"></circle>
      <path d="M17 11L13 20" stroke="white" stroke-width="2.2" stroke-linecap="round"></path>
      <path d="M16 13L21 10.5" stroke="white" stroke-width="1.8" stroke-linecap="round"></path>
      <path d="M15.5 14.5L10 16" stroke="white" stroke-width="1.8" stroke-linecap="round"></path>
      <path d="M13.5 19L19 23" stroke="white" stroke-width="2" stroke-linecap="round"></path>
      <path d="M14 18L8 21" stroke="white" stroke-width="2" stroke-linecap="round"></path>
      <path d="M7 10L10 10" stroke="#C8102E" stroke-width="1.2" stroke-linecap="round"></path>
      <path d="M6 13L9.5 13" stroke="#C8102E" stroke-width="1.2" stroke-linecap="round"></path>
      <path d="M7.5 16L9 16" stroke="#C8102E" stroke-width="0.8" stroke-linecap="round"></path>
    </svg>
    athleti<span class="logo-co">.co</span>
  </a>
  <div class="nav-links">
    <a href="#">Transfer Portal</a>
    <a href="#" class="active">Player Profile</a>
  </div>
</nav>

<!-- HERO -->
<div class="hero">
  <div class="player-avatar">
    <div class="avatar-badge">96<span class="avatar-badge-sm">▲</span></div>
    <svg class="player-silhouette" viewBox="0 0 80 110" fill="none">
      <ellipse cx="40" cy="22" rx="16" ry="18" fill="rgba(255,255,255,0.3)"></ellipse>
      <path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="rgba(255,255,255,0.2)"></path>
    </svg>
    <div class="avatar-number">11</div>
    <div class="avatar-pos">WR · #11</div>
  </div>
  <div class="hero-info">
    <div class="hero-name">MARCUS <span>THORNTON</span></div>
    <div class="hero-meta">
      <div class="meta-item"><label>Height</label><span>6'2"</span></div>
      <div class="meta-item"><label>Weight</label><span>193 lb</span></div>
      <div class="meta-item"><label>Class</label><span>Jr</span></div>
      <div class="meta-item"><label>Hometown</label><span>Houston, TX</span></div>
      <div class="meta-item"><label>Stars</label><span class="stars">★★★★</span></div>
    </div>
    <div class="hero-school">
      <span class="school-icon">🏈</span>
      <div><div class="school-name">Texas A&amp;M University</div><div class="school-conf">SEC · College Station, TX</div></div>
      <div class="status-badge">Available</div>
    </div>
  </div>
</div>

<!-- 4-COLUMN GRID -->
<div class="content">

  <!-- COL 1: Highlight + Ratings -->
  <div class="col1">
    <div class="card highlight-card">
      <div class="card-label">▶ Highlight Tape — 2024</div>
      <div class="video-player">
        <div class="video-overlay">
          <div class="video-badge">🎬 Highlights</div>
          <div class="play-btn"><svg viewBox="0 0 20 20"><polygon points="6,3 18,10 6,17"></polygon></svg></div>
          <div class="video-info"><h4>M. Thornton #11</h4><p>WR · Texas A&amp;M · 65-Yd TD Catch</p></div>
          <div class="video-time">0:00 / 4:32</div>
        </div>
      </div>
      <div class="clip-strip">
        <div class="clip-thumb"><div class="clip-dot"><svg viewBox="0 0 10 10"><polygon points="3,1 9,5 3,9"></polygon></svg></div><div class="clip-label">65-Yd TD</div></div>
        <div class="clip-thumb"><div class="clip-dot"><svg viewBox="0 0 10 10"><polygon points="3,1 9,5 3,9"></polygon></svg></div><div class="clip-label">Post Route</div></div>
        <div class="clip-thumb"><div class="clip-dot"><svg viewBox="0 0 10 10"><polygon points="3,1 9,5 3,9"></polygon></svg></div><div class="clip-label">One-Hand</div></div>
        <div class="clip-thumb"><div class="clip-dot"><svg viewBox="0 0 10 10"><polygon points="3,1 9,5 3,9"></polygon></svg></div><div class="clip-label">4.29 40-Yd</div></div>
        <div class="clip-thumb"><div class="clip-dot"><svg viewBox="0 0 10 10"><polygon points="3,1 9,5 3,9"></polygon></svg></div><div class="clip-label">82-Yd Long</div></div>
      </div>
    </div>

    <div class="card ratings-card">
      <div class="card-label">📊 Player Ratings</div>
      <div class="rating-section">
        <div class="rating-section-title">Speed &amp; Athleticism</div>
        <div class="rating-row"><span class="rating-label">Top Speed</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:95%"></div></div><span class="rating-val">95</span></div>
        <div class="rating-row"><span class="rating-label">Acceleration</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:92%"></div></div><span class="rating-val">92</span></div>
        <div class="rating-row"><span class="rating-label">Agility</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:78%"></div></div><span class="rating-val">78</span></div>
        <div class="rating-row"><span class="rating-label">Vertical Leap</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:88%"></div></div><span class="rating-val">88</span></div>
      </div>
      <div class="rating-section">
        <div class="rating-section-title">Receiving</div>
        <div class="rating-row"><span class="rating-label">Catch Radius</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:90%"></div></div><span class="rating-val">90</span></div>
        <div class="rating-row"><span class="rating-label">Route Running</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:82%"></div></div><span class="rating-val">82</span></div>
        <div class="rating-row"><span class="rating-label">Contested</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:85%"></div></div><span class="rating-val">85</span></div>
        <div class="rating-row"><span class="rating-label">YAC Ability</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:87%"></div></div><span class="rating-val">87</span></div>
      </div>
      <div class="rating-section">
        <div class="rating-section-title">Physical / Other</div>
        <div class="rating-row"><span class="rating-label">Release</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:76%"></div></div><span class="rating-val">76</span></div>
        <div class="rating-row"><span class="rating-label">Blocking</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:62%"></div></div><span class="rating-val">62</span></div>
        <div class="rating-row"><span class="rating-label">Ball Security</span><div class="rating-bar-wrap"><div class="rating-bar" style="width:80%"></div></div><span class="rating-val">80</span></div>
      </div>
    </div>
  </div>

  <!-- COL 2: Radar + Archetype -->
  <div class="col2">
    <div class="card">
      <div class="card-label">Attribute Radar</div>
      <div class="radar-wrap">
        <svg width="180" height="165" viewBox="0 0 240 220">
          <g transform="translate(120,105)">
            <polygon points="0,-90 83,-35 83,35 0,90 -83,35 -83,-35" fill="none" stroke="#D8D5CE" stroke-width="1"></polygon>
            <polygon points="0,-60 55,-23 55,23 0,60 -55,23 -55,-23" fill="none" stroke="#ECEAE5" stroke-width="1"></polygon>
            <polygon points="0,-30 28,-12 28,12 0,30 -28,12 -28,-12" fill="none" stroke="#ECEAE5" stroke-width="1"></polygon>
            <line x1="0" y1="-90" x2="0" y2="90" stroke="#ECEAE5"></line><line x1="-83" y1="-35" x2="83" y2="35" stroke="#ECEAE5"></line><line x1="-83" y1="35" x2="83" y2="-35" stroke="#ECEAE5"></line>
            <polygon points="0,-81 75,-28 66,30 0,54 -58,28 -62,-28" fill="var(--radar-fill)" stroke="var(--radar-stroke)" stroke-width="2"></polygon>
            <circle cx="0" cy="-81" r="3" fill="var(--accent)"></circle><circle cx="75" cy="-28" r="3" fill="var(--accent)"></circle><circle cx="66" cy="30" r="3" fill="var(--accent)"></circle>
            <circle cx="0" cy="54" r="3" fill="var(--accent)"></circle><circle cx="-58" cy="28" r="3" fill="var(--accent)"></circle><circle cx="-62" cy="-28" r="3" fill="var(--accent)"></circle>
          </g>
          <text x="120" y="10" text-anchor="middle" fill="#5C5A54" font-family="Barlow Condensed" font-weight="700" font-size="11">SPEED</text>
          <text x="228" y="78" text-anchor="end" fill="#5C5A54" font-family="Barlow Condensed" font-weight="700" font-size="11">CATCHING</text>
          <text x="228" y="148" text-anchor="end" fill="#5C5A54" font-family="Barlow Condensed" font-weight="700" font-size="11">ROUTE RUN</text>
          <text x="120" y="215" text-anchor="middle" fill="#5C5A54" font-family="Barlow Condensed" font-weight="700" font-size="11">RELEASE</text>
          <text x="12" y="148" text-anchor="start" fill="#5C5A54" font-family="Barlow Condensed" font-weight="700" font-size="11">AGILITY</text>
          <text x="12" y="78" text-anchor="start" fill="#5C5A54" font-family="Barlow Condensed" font-weight="700" font-size="11">JUMPING</text>
        </svg>
      </div>
    </div>
    <div class="card">
      <div class="card-label">Archetype</div>
      <div class="archetype-box">
        <div class="archetype-icon">⚡</div>
        <div><div class="archetype-label">Player Type</div><div class="archetype-name">DEEP THREAT</div></div>
      </div>
      <div class="card-label" style="margin-top:2px;">Combine Numbers</div>
      <div class="combine-grid">
        <div class="combine-stat"><div class="combine-stat-label">40-Yard</div><div class="combine-stat-val">4.29</div><div class="combine-stat-unit">seconds</div></div>
        <div class="combine-stat"><div class="combine-stat-label">Vertical</div><div class="combine-stat-val">42.5"</div><div class="combine-stat-unit">inches</div></div>
        <div class="combine-stat"><div class="combine-stat-label">Broad Jump</div><div class="combine-stat-val">11'3"</div><div class="combine-stat-unit">feet</div></div>
        <div class="combine-stat"><div class="combine-stat-label">3-Cone</div><div class="combine-stat-val">6.78</div><div class="combine-stat-unit">seconds</div></div>
      </div>
    </div>
  </div>

  <!-- COL 3: WR Rankings -->
  <div class="card rankings-card">
    <div class="card-label">🏆 Top WR's — Transfer Portal</div>
    <div class="rank-header-row"><span class="rank-subtitle">athleti.co Ratings</span><a href="#" class="rank-see-all">See All →</a></div>
    <ul class="rankings-list">
      <li class="rank-item rank-gold"><span class="rank-number">1</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">Jaylen Brooks <span class="rank-change up">▲2</span></div><div class="rank-detail">Ohio State · Jr · 6'3"</div></div><span class="rank-score">98</span></li>
      <li class="rank-item rank-silver"><span class="rank-number">2</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">DeShawn Carter <span class="rank-change down">▼1</span></div><div class="rank-detail">Alabama · Sr · 6'1"</div></div><span class="rank-score">97</span></li>
      <div class="rank-divider"></div>
      <li class="rank-item current"><span class="rank-number">3</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">Marcus Thornton <span class="rank-change up">▲1</span></div><div class="rank-detail">Texas A&amp;M · Jr · 6'2"</div></div><span class="rank-score">96</span></li>
      <div class="rank-divider"></div>
      <li class="rank-item"><span class="rank-number">4</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">Tre Williams <span class="rank-change same">—</span></div><div class="rank-detail">USC · Jr · 6'0"</div></div><span class="rank-score">94</span></li>
      <li class="rank-item"><span class="rank-number">5</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">KJ Robinson <span class="rank-change up">▲3</span></div><div class="rank-detail">Oregon · So · 6'4"</div></div><span class="rank-score">93</span></li>
      <li class="rank-item"><span class="rank-number">6</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">Amare Jackson <span class="rank-change down">▼2</span></div><div class="rank-detail">Georgia · Jr · 5'11"</div></div><span class="rank-score">91</span></li>
      <li class="rank-item"><span class="rank-number">7</span><div class="rank-avatar"><svg viewBox="0 0 80 110" fill="none"><ellipse cx="40" cy="22" rx="16" ry="18" fill="#999"></ellipse><path d="M20 50 Q20 38 40 36 Q60 38 60 50 L62 90 Q62 105 40 108 Q18 105 18 90 Z" fill="#aaa"></path></svg></div><div class="rank-info"><div class="rank-name">Caleb Foster <span class="rank-change up">▲1</span></div><div class="rank-detail">LSU · Sr · 6'2"</div></div><span class="rank-score">90</span></li>
    </ul>
  </div>

  <!-- COL 4: Recruit + Stats -->
  <div class="col4">
    <div class="card recruit-card">
      <div class="card-label">Recruit This Player</div>
      <button class="btn-contact"><svg width="10" height="10" viewBox="0 0 16 16" fill="none"><rect x="1" y="3" width="14" height="10" rx="2" stroke="#fff" stroke-width="1.5"></rect><path d="M1 5l7 4 7-4" stroke="#fff" stroke-width="1.5"></path></svg> Contact Player</button>
      <button class="btn-save"><svg width="10" height="10" viewBox="0 0 16 16" fill="none"><path d="M3 2h10v12l-5-3-5 3V2z" stroke="currentColor" stroke-width="1.5"></path></svg> Save Profile</button>
    </div>
    <div class="card stats-card">
      <div class="card-label">📈 Season Stats</div>
      <table class="stats-table">
        <thead><tr><th>Year</th><th>GP</th><th>REC</th><th>YDS</th><th>AVG</th><th>TD</th><th>LNG</th></tr></thead>
        <tbody>
          <tr><td>2024</td><td>13</td><td class="hl">87</td><td class="hl">1,342</td><td>15.4</td><td class="hl">14</td><td>82</td></tr>
          <tr><td>2023</td><td>14</td><td>71</td><td>1,089</td><td>15.3</td><td>10</td><td>74</td></tr>
          <tr><td>Career</td><td>27</td><td class="hl">158</td><td class="hl">2,431</td><td>15.4</td><td class="hl">24</td><td>82</td></tr>
        </tbody>
      </table>
    </div>
  </div>

</div>



</body></html>ex (6).html…]()
