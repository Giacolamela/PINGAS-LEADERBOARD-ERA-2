<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PINGAS ERA 2 LEADERBOARD</title>
  <style>
    :root {
      --bg: #070514;
      --header-grad: linear-gradient(90deg, #2a0d5e 0%, #4b158a 45%, #19093b 100%);
      --panel-bg: #11131f;
      --row-bg: #f8fafc;
      --row-alt: #eef2f6;
      --row-hover: #e2e8f0;
      --ink: #0f172a;
      --ink-muted: #475569;
      --text: #ffffff;
      --muted: #cbd5e1;
      --green: #16a34a;
      --green-bright: #22c55e;
      --red: #dc2626;
      --blurple: #5865f2;
      --blurple-hover: #4752c4;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg);
      background-image:
        radial-gradient(circle at 20% 0%, rgba(139, 92, 246, 0.28), transparent 45%),
        radial-gradient(circle at 80% 10%, rgba(236, 72, 153, 0.16), transparent 40%),
        linear-gradient(180deg, #0b0720 0%, #06060d 100%);
      background-attachment: fixed;
      color: var(--text);
      line-height: 1.35;
      padding: 18px 14px 48px;
      overflow-x: hidden;
    }

    .container {
      max-width: 1380px;
      margin: 0 auto;
    }

    .top-banner {
      background: var(--header-grad);
      border: 1px solid rgba(196, 181, 253, 0.35);
      border-radius: 12px 12px 0 0;
      padding: 14px 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      box-shadow: 0 8px 28px rgba(0, 0, 0, 0.55);
    }

    .banner-left {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      gap: 10px;
    }

    .banner-left h1 {
      font-size: 1.55rem;
      font-weight: 900;
      letter-spacing: 0.5px;
      text-transform: uppercase;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.6);
    }

    .banner-tag {
      font-size: 0.78rem;
      font-weight: 700;
      color: #fde047;
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(253, 224, 71, 0.4);
      padding: 3px 9px;
      border-radius: 999px;
    }

    .banner-right {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      font-size: 0.82rem;
    }

    .discord-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--blurple);
      color: #ffffff;
      text-decoration: none;
      border-radius: 7px;
      padding: 6px 12px;
      font-weight: 700;
      font-size: 0.8rem;
    }

    .discord-link:hover {
      background: var(--blurple-hover);
    }

    .clock-pill {
      display: inline-flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      background: rgba(9, 9, 18, 0.68);
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 7px;
      padding: 6px 12px;
      font-size: 0.8rem;
    }

    .dot-live {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--green-bright);
      display: inline-block;
    }

    .sub-strip {
      background: #141129;
      border-left: 1px solid rgba(196, 181, 253, 0.25);
      border-right: 1px solid rgba(196, 181, 253, 0.25);
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
      padding: 8px 16px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 8px;
      font-size: 0.8rem;
      margin-bottom: 14px;
      border-radius: 0 0 12px 12px;
    }

    .strip-item strong {
      color: #facc15;
    }

    .strip-item span {
      color: var(--muted);
    }

    .top-panels-grid {
      display: grid;
      grid-template-columns: 1.25fr 1fr;
      gap: 14px;
      margin-bottom: 14px;
    }

    @media (max-width: 980px) {
      .top-panels-grid {
        grid-template-columns: 1fr;
      }
    }

    .music-box,
    .hof-box {
      background: var(--panel-bg);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 10px;
      padding: 12px 14px;
    }

    .music-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
    }

    .music-badge {
      font-size: 0.7rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #38bdf8;
      display: block;
    }

    .music-title {
      font-size: 0.9rem;
      font-weight: 700;
      color: #ffffff;
    }

    .music-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .yt-ext-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      background: rgba(220, 38, 38, 0.2);
      color: #fca5a5;
      border: 1px solid rgba(220, 38, 38, 0.45);
      border-radius: 7px;
      padding: 7px 11px;
      font-size: 0.8rem;
      font-weight: 700;
    }

    .yt-frame-wrap {
      position: relative;
      width: 100%;
      height: 210px;
      border-radius: 8px;
      overflow: hidden;
      background: #050508;
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .yt-frame-wrap iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }

    /* Hall of Fame +1 Win */
    .hof-badge {
      font-size: 0.7rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #facc15;
      display: block;
      margin-bottom: 2px;
    }

    .hof-title {
      font-size: 0.96rem;
      font-weight: 800;
      margin-bottom: 8px;
    }

    .hof-form {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 10px;
    }

    .hof-form input,
    .hof-form select {
      flex: 1;
      min-width: 150px;
      background: #191c2b;
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: #ffffff;
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 0.84rem;
    }

    .hof-status {
      font-size: 0.8rem;
      color: #4ade80;
      min-height: 18px;
      margin-bottom: 8px;
    }

    .hof-history {
      max-height: 105px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 5px;
      font-size: 0.78rem;
      color: var(--muted);
    }

    .hof-entry {
      background: #181b2a;
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 6px;
      padding: 5px 8px;
      display: flex;
      justify-content: space-between;
      gap: 8px;
    }

    .hof-entry strong {
      color: #fde047;
    }

    .milestones-box {
      background: var(--panel-bg);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 10px;
      padding: 12px 14px;
      margin-bottom: 14px;
    }

    .milestones-box h2 {
      font-size: 0.92rem;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      margin-bottom: 8px;
      color: #f8fafc;
    }

    .milestones-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 8px;
    }

    .milestone-item {
      background: #191c2b;
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 8px;
      padding: 8px 10px;
    }

    .milestone-item.reached {
      border-color: var(--green-bright);
      background: rgba(22, 163, 74, 0.14);
    }

    .milestone-item strong {
      display: block;
      font-size: 0.86rem;
    }

    .milestone-item span {
      font-size: 0.75rem;
      color: var(--muted);
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 12px;
    }

    .toolbar input,
    .toolbar select {
      background: var(--panel-bg);
      border: 1px solid rgba(255, 255, 255, 0.16);
      color: var(--text);
      border-radius: 8px;
      padding: 8px 12px;
      font-size: 0.86rem;
    }

    .toolbar input {
      flex: 1;
      min-width: 210px;
    }

    button {
      border: none;
      border-radius: 8px;
      padding: 8px 12px;
      font-weight: 700;
      font-size: 0.82rem;
      cursor: pointer;
    }

    .btn-primary {
      background: var(--blurple);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--blurple-hover);
    }

    .btn-gold {
      background: #eab308;
      color: #09090b;
    }

    .btn-gold:hover {
      background: #facc15;
    }

    .btn-secondary {
      background: #1e2235;
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.16);
    }

    .btn-danger {
      background: rgba(220, 38, 38, 0.2);
      color: #fca5a5;
      border: 1px solid rgba(220, 38, 38, 0.45);
    }

    .admin-panel {
      background: var(--panel-bg);
      border: 1px solid var(--blurple);
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 12px;
    }

    .hidden {
      display: none;
    }

    .admin-help {
      font-size: 0.82rem;
      color: var(--muted);
      margin: 4px 0 10px;
    }

    .discord-bridge-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 10px;
    }

    .discord-bridge-row input {
      flex: 1;
      min-width: 220px;
      background: #080910;
      border: 1px solid rgba(255, 255, 255, 0.18);
      color: #fff;
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 0.82rem;
    }

    textarea {
      width: 100%;
      background: #080910;
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 8px;
      padding: 10px;
      font-family: Consolas, monospace;
      font-size: 0.82rem;
      margin-bottom: 10px;
      resize: vertical;
    }

    .admin-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .log-msg {
      margin-top: 8px;
      font-size: 0.82rem;
      color: #4ade80;
    }

    .stats-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 10px;
      background: var(--panel-bg);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 8px;
      padding: 8px 14px;
      margin-bottom: 12px;
      font-size: 0.8rem;
      color: var(--muted);
    }

    .stats-bar strong {
      color: #fff;
    }

    .board-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 6px;
      background: #0c0d16;
      border: 2px solid rgba(196, 181, 253, 0.35);
      border-radius: 10px;
      padding: 6px;
    }

    @media (max-width: 1200px) {
      .board-grid {
        grid-template-columns: repeat(3, minmax(0, 1fr));
      }
    }

    @media (max-width: 780px) {
      .board-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    @media (max-width: 500px) {
      .board-grid {
        grid-template-columns: 1fr;
      }
    }

    .lb-tile {
      display: flex;
      align-items: stretch;
      background: var(--row-bg);
      color: var(--ink);
      border-radius: 4px;
      overflow: hidden;
      min-height: 62px;
      border: 1px solid #cbd5e1;
    }

    .lb-tile.alt-row {
      background: var(--row-alt);
    }

    .lb-tile:hover {
      background: var(--row-hover);
    }

    .rank-box {
      width: 34px;
      min-width: 34px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 900;
      font-size: 0.92rem;
      color: #ffffff;
      background: #475569;
    }

    .rank-box.r1 { background: #dc2626; }
    .rank-box.r2 { background: #ea580c; }
    .rank-box.r3 { background: #d97706; }
    .rank-box.r-top10 { background: #b91c1c; }
    .rank-box.r-top25 { background: #334155; }

    .tile-avatar {
      width: 54px;
      min-width: 54px;
      height: 62px;
      object-fit: cover;
      background: #1e293b;
      display: block;
    }

    .tile-avatar-placeholder {
      width: 54px;
      min-width: 54px;
      height: 62px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #1e293b;
      color: #e2e8f0;
      font-weight: 800;
      font-size: 0.95rem;
    }

    .tile-body {
      flex: 1;
      min-width: 0;
      padding: 4px 8px;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .tile-name {
      font-size: 0.88rem;
      font-weight: 800;
      color: var(--ink);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .tile-count {
      font-size: 1.04rem;
      font-weight: 900;
      letter-spacing: -0.3px;
      color: #0f172a;
      line-height: 1.15;
    }

    .tile-count.milestone-hit {
      color: var(--green);
    }

    .tile-meta {
      font-size: 0.68rem;
      color: var(--ink-muted);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .empty-box {
      grid-column: 1 / -1;
      text-align: center;
      padding: 28px;
      background: var(--row-bg);
      color: var(--ink);
      border-radius: 6px;
      font-weight: 700;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="top-banner">
      <div class="banner-left">
        <h1>🔥 PINGAS ERA 2 LEADERBOARD</h1>
        <span class="banner-tag">LIVE WINS COUNT • DISCORD SYNC</span>
      </div>

      <div class="banner-right">
        <a
          class="discord-link"
          href="https://discord.gg/8PBQxuDCq"
          target="_blank"
          rel="noopener noreferrer"
        >
          <span>💬</span>
          <span>Join Discord</span>
        </a>

        <div class="clock-pill">
          <span class="dot-live"></span>
          <span>CEST:</span>
          <strong id="cestClock">--:--:--</strong>
          <span>•</span>
          <span id="cestStatus">Loading...</span>
        </div>
      </div>
    </header>

    <div class="sub-strip">
      <div class="strip-item"><strong>16:00 CEST</strong> <span>Polls open (10 games)</span></div>
      <div class="strip-item"><strong>20:00 CEST</strong> <span>Polls close (Top 3)</span></div>
      <div class="strip-item"><strong>21:00 CEST</strong> <span>Session starts in order + Hall of Fame</span></div>
    </div>

    <div class="top-panels-grid">
      <section class="music-box" aria-label="NoCopyrightSounds 2016 Playlist Player">
        <div class="music-header">
          <div>
            <span class="music-badge">🎧 NoCopyrightSounds 2016 • Gaming Playlist</span>
            <span class="music-title" id="ncs2016Status">NCS 2016 Playlist (PLhb7_FeEyjPTMI3Cz6mHq0VnZrgsXWKCb)</span>
          </div>
          <div class="music-actions">
            <button id="randomNcsBtn" class="btn-primary">🎲 Random NCS Track</button>
            <a
              class="yt-ext-link"
              href="https://www.youtube.com/playlist?list=PLhb7_FeEyjPTMI3Cz6mHq0VnZrgsXWKCb"
              target="_blank"
              rel="noopener noreferrer"
            >
              <span>▶ NCS 2016 Playlist</span>
            </a>
          </div>
        </div>
        <div class="yt-frame-wrap">
          <iframe
            id="ytNcsFrame"
            src="https://www.youtube.com/embed/videoseries?list=PLhb7_FeEyjPTMI3Cz6mHq0VnZrgsXWKCb&index=0"
            title="NoCopyrightSounds 2016 Gaming Playlist"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
          ></iframe>
        </div>
      </section>

      <section class="hof-box" aria-label="Hall of Fame Winner (+1 Win)">
        <span class="hof-badge">🏆 Hall of Fame • Automatic +1 Win</span>
        <div class="hof-title">Register Hall of Fame Winner (+1 Win to Top)</div>
        <form class="hof-form" id="hofForm">
          <input
            type="text"
            id="hofWinnerInput"
            list="hofPlayersList"
            placeholder="Winner @name (e.g. @Kasper or @CYUL)"
            autocomplete="off"
          />
          <datalist id="hofPlayersList"></datalist>
          <input
            type="text"
            id="hofGameInput"
            placeholder="Game / session note (optional)"
          />
          <button type="submit" class="btn-gold">🏆 Add +1 Win</button>
        </form>
        <div class="hof-status" id="hofStatus"></div>
        <div class="hof-history" id="hofHistory"></div>
      </section>
    </div>

    <section class="milestones-box">
      <h2>Era 2 Robux Milestones (First Person to Reach)</h2>
      <div class="milestones-grid" id="milestonesGrid"></div>
    </section>

    <section class="toolbar">
      <input
        type="text"
        id="searchInput"
        placeholder="Search player (e.g. Boti, blank, CYUL, Giacolamela, Kasper...)"
      />
      <select id="filterSelect">
        <option value="all">All players</option>
        <option value="top10">Top 10</option>
        <option value="top25">Top 25</option>
        <option value="withAvatar">Only players with profile picture</option>
        <option value="25plus">25+ wins (Robux milestone)</option>
      </select>
      <button id="toggleSyncBtn" class="btn-secondary">Discord Live Sync &amp; Paste</button>
    </section>

    <section id="syncPanel" class="admin-panel hidden">
      <h3>Discord Top Connection &amp; Manual Sync</h3>
      <p class="admin-help">
        Connect a <strong>Discord Webhook URL</strong> (to push Hall of Fame +1 wins &amp; updated top to Discord) or a <strong>JSON Feed URL</strong> (to pull live leaderboard updates from your bot/channel), or paste lines directly.
      </p>

      <div class="discord-bridge-row">
        <input
          type="url"
          id="discordWebhookUrl"
          placeholder="Discord Webhook URL (https://discord.com/api/webhooks/...)"
        />
        <input
          type="url"
          id="discordFeedUrl"
          placeholder="Live JSON Leaderboard URL (optional bot feed)"
        />
        <button id="saveBridgeBtn" class="btn-secondary">Save Connection</button>
        <button id="pullFeedBtn" class="btn-primary">↻ Pull Discord Feed</button>
        <button id="pushDiscordBtn" class="btn-secondary">⬆ Push Top to Discord</button>
      </div>

      <textarea
        id="discordInput"
        rows="6"
        placeholder="Example:&#10;1. @boti` 45 wins&#10;2. @blank 25 wins&#10;3. @CYUL 23 wins&#10;4. @Giacolamela 21 wins"
      ></textarea>
      <div class="admin-actions">
        <button id="applySyncBtn" class="btn-primary">Apply &amp; Save Wins</button>
        <button id="quickWinBtn" class="btn-secondary">+1 Quick Win</button>
        <button id="copyListBtn" class="btn-secondary">Copy Discord Top Format</button>
        <button id="resetBtn" class="btn-danger">Reset Era 2 Snapshot</button>
      </div>
      <div id="syncLog" class="log-msg"></div>
    </section>

    <section class="stats-bar">
      <span>Total players: <strong id="totalPlayers">0</strong></span>
      <span>Total wins: <strong id="totalWins">0</strong></span>
      <span>Players with avatar: <strong id="totalAvatars">0</strong></span>
      <span>Last sync: <strong id="lastSync">Era 2 channel snapshot</strong></span>
    </section>

    <main>
      <div class="board-grid" id="leaderboardGrid"></div>
    </main>
  </div>

  <script>
    const STORAGE_KEY = 'pingas_era2_custom_matches_v2';
    const HOF_KEY = 'pingas_era2_hof_winners_v1';
    const BRIDGE_KEY = 'pingas_era2_discord_bridge_v1';

    const BASE_AVATARS = {
      'boti': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-598A1E6CEBD8F31170FB54EE84B1577F-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'giacolamela': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-6A0D4EFDF769ADF1D04EDF965FE4E5D1-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'alpha': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-BBC0AC360CCE4D5EC4796ACE83C36DA7-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'vector': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-314B0FF852E2197D2C64342328C77EE0-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'yophas': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-98E94E750538C1062C3B1F82724A73DF-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'madison': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-D268E183D003FEBD0A5E6CDAD7E70BB4-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'chris': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-0FCE5CD735B26387DF6B820B78D194B4-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'yuki': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-51FE1EF702BCEEC6A270D563818F51B6-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'kasper': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-DC06858A574D17A719A055CCFC355F2F-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'tito': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-316103E68F90BEEDEA43FF58D66BC705-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'eclipse': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-081A4015104BC6AD94B91FED5198EF9C-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'cyul': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-21DC1F850EAA53DE027602AC2E2289BD-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'acidic': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-A93290ADDB12E46B76328E0D03E4C2B6-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'sabrina': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-8C32772581413C0CB9FB4273C52332EA-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'philip': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-2188A5445A8636BDBD0BAEAD250D04DA-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'sully': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-3D6EC1601A5A57A9885D7D141835C0C9-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'djedax': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-A9AD94640E88886A60E659FEED0449FD-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'zthebee': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-E76C7C0D9069A9F25C41E827F4EA34DE-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'kasokuvt': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-67F4754D8B939E4C66227735E31D25EA-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'epikical': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-B5C96CCE0839DBD41487306CA5EB11E8-Png/150/150/AvatarHeadshot/Webp/noFilter',
      't47co': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-231A417BE4F33BA99FF848BDDB5D75AD-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'jason': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-973FC39AD12FA1DEFB76BAD748DD8C2B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'newt': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-FAA36DF4B111CA9747F245A495E5C4CE-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'alonzo': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-F252E4A0826F8B0A3179A46930ED2940-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'blankmotive': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-3AA046E94E4D227C4F38F96933775F47-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'hearteditor': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-C82500D180927161A920FEC291AFA52D-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'yamenxdroyal': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-DC7B0E124FFB376E385CF57D89B0BDBD-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'fairyqueen059': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-A68445B6F379F620FDB4E1236E7E453D-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'thyff': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-C1D32763E81DACCDE42529DE7BAA3B36-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'cleo': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-4203CE0DDEA79F8CC6E0866E8EC26BE5-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'devin': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-9D174CE2D768F55799B74E5B7522A316-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'adrian': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-AADB4313E80551C178724DFE28B80683-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'panther': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-7D15AF34B997DC6C81DEF087E2CB3783-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'yoyo': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-C9E1817C655EC32DE62656F1D610CAC0-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'khs1251': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-6C442CDCFC46C92B91F026AC7D91E801-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'logi': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-6C4DA54E16117FF4D95D21A801D801C3-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'hex': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-E9FBB219DE64D5FD43100AD60EDA0972-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'james': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-652E5D2B117E2C77BAC9650D141F470B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'freudi6n': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-8704721932065DE8A6E371F745D6FC53-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'vince': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-AFACCB214D445D75B4485CB131EEED29-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'kravings': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-AB3FF1B027150CF6E790A546718FB0BA-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'acedipped': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-CB932DDC6A44439881618A5798DBD591-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'val': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-CDA8284C76572F98D79151E0A5E4BC0D-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'jessiek': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-B9B196290D535D2DB2FE0BD36129FE23-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'piz': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-6C1346B68B8449A1631E2C18957EF9A2-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'protato': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-5B3E19BA7DA4D0A5174A18655F324A7F-Png/150/150/AvatarHeadshot/Webp/noFilter',
      '_m_': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-D5898C7230953EBD628A902C36CE135A-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'waffle fox': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-33379988A6A4FA93DE5E9401EAC1B3AB-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'misteryan': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-DA3ACBA42CFEFCFCA78BC8E4896579C7-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'hum': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-2E6EE698A2CD0FFDEFE8000CEBDB7BAF-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'overdrive': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-88F0B9E3647A7BFFF677EA434192F16A-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'chara': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-EBEE9636E7BF391B2E34CF04332B9986-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'maximus026': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-020F1429C2BAA98DC7E55737E4D41F8F-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'logan': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-0E67A365BC09CE1367DC088D6A457A83-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'amber': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-0F3FE493D59B04E21D13D1D5A125A309-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'serene': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-22E797C5C1AB752F57CB61859F7ED2AF-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'ricodude': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-7D8B9FDDF4720970EBABE757868710CB-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'clutch': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-74A5A17710CCEFDBB8A3C988AEE7ED42-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'arctic': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-FBE4F6A75ED050DFAB8E80BA93374C50-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'dani': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-31FA129C7D748D1125F76F60A4F5450E-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'tubularlly': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-EAF2E2CC19D7B4BA26CDCD8F637194CD-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'john': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-EDCA09DAB8940AA7580CE0590F01854B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'xxamanitaxx': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-29FA52EB1A45D1D4696CCC2351E95F0B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'xcnar': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-121DB50D2B060316660AC2E03D6ED3DE-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'midas': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-35C9E4976701F2852F62FD5E8A3B5BAE-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'jay': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-6204A9AA64534DCDE79A3AEC0441C63A-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'oscar': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-CE21BCFBE627761B69CEC5CCEAA466D2-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'camilorobloxenero': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-94E115BA27CF6FC09ACC663B1DFBE2A4-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'lucas daultimate': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-9D5B260C493CEC04E4D9FCE4CF33F3E9-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'lucasdaultimate': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-9D5B260C493CEC04E4D9FCE4CF33F3E9-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'kai': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-D9B22F44D7F74AE93CE6FE713857278B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'solia': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-D51BE89A3350B28C33B33CC752B0C31A-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'saleh': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-E722677A06F551DDB46C949425FEA532-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'blez': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-66D1316DD1A7303F74F19BB5B625EB02-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'sisteralex': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-7059BBDE99888783DF44F89D15D3E8C7-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'raxinou3': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-EC4AFBA45F8A3BABC64101E57924144A-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'heather': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-A92AD7C72D5751CDFEF7352B92D4E965-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'joke': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-DE0FAF32CAD79354ECAF3BE37A252CC2-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'mobin': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-97FFCE65DCD1EFA6BC190A1F33342CF8-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'aero vista': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-AFFAE7651EB13D85A43B9A994B16EB5B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'unknown': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-33379988A6A4FA93DE5E9401EAC1B3AB-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'pengu': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-6C4E9A225D3F1D0F47C4AE2525688655-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'xofer': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-4CEF45A75689FA4E010BFD959845618D-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'bubbles': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-C0D9EECCB7FBB4844B7D88455A28C128-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'ken': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-8DF46166C54030469FE52075355ABFF1-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'duncan': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-B98AD8D4FE8D6F1DAD6A082B76174CC9-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'froggie': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-086D595BDC53ADF5E22CADA773E769D7-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'geo': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-E57CB6F6A4230FBCA60B133C433FD0D4-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'peach': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-7D6BF6FEEFCF5EFBC6A104EA0EF72337-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'paul': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-F00FFCD2314992C0F30357D8E9F171C6-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'darius': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-1D0FA2B1BDB662EA0C0ED161225541F3-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter',
      'jacobs': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-22E80ED2011C3E401CCEDF97E7E71E0B-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'five': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-0C9AA2CA5C92DF7160C0DCDA987FA950-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'shadow': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-0E98D08A7DDA8D60141A1A8D98A9FEEB-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'rasger': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-1790F2FEFE2FF16B4BEAA2899F902A32-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'lepittcanard': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-0500A84157F24F9B473900BDC67371A7-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'sab': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-D601D7FCD9FA11FEC0851C6AF98CE6C6-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'xiiiannex': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-184545E355293CB292186A212E3D9B96-Png-Background/150/150/AvatarHeadshot/Webp/noFilter',
      'lunar': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-D0D9E7CD5FC44C543015024242EC12A0-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'tendo': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-BCE2F9C690C407A37BC96F996C03B91E-Png/150/150/AvatarHeadshot/Webp/noFilter',
      'luke': 'https://tr.rbxcdn.com/30DAY-AvatarHeadshot-A1A6775CBDCC7613205369F5D1FB4B1E-Png-ProfileFrame/150/150/AvatarHeadshot/Webp/noFilter'
    };

    const ALIAS_TO_BASE_KEY = {
      'blank': 'blankmotive',
      'madi': 'madison',
      'light': 'yamenxdroyal',
      'risk': 'acidic',
      'snowman': 'yuki',
      'kasoku': 'kasokuvt',
      'thyffanies': 'thyff',
      'i miss mel': 'fairyqueen059',
      'hearteditor': 'hearteditor',
      'janx': 'jacobs',
      'janx321': 'jacobs',
      'foody': 'devin'
    };

    const NO_AVATAR_KEYS = new Set([
      'faiz',
      'ummmmm150001',
      'ummm',
      'ryans',
      'skelly'
    ]);

    const DEFAULT_ERA2_PLAYERS = [
      { name: '@boti`', wins: 45 },
      { name: '@blank', wins: 25 },
      { name: '@CYUL', wins: 23 },
      { name: '@Giacolamela', wins: 21 },
      { name: '@.₊♡ 𝓜𝓪𝓭𝓲𝓲 ♡₊', wins: 16 },
      { name: '@Kasper', wins: 15 },
      { name: '@t47co', wins: 15 },
      { name: '@Newt', wins: 10 },
      { name: '@Light', wins: 10 },
      { name: '@piz', wins: 9 },
      { name: '@Epikical', wins: 9 },
      { name: '@alpha', wins: 8 },
      { name: '@Djedax', wins: 8 },
      { name: '@risk', wins: 8 },
      { name: '@snowman', wins: 7 },
      { name: '@RyanS', wins: 6 },
      { name: '@Thyfffanies', wins: 5 },
      { name: '@kasoku', wins: 5 },
      { name: '@Yophas', wins: 5 },
      { name: '@Jason', wins: 4 },
      { name: '@logi', wins: 4 },
      { name: '@I miss Mel', wins: 4 },
      { name: '@Alonzo', wins: 4 },
      { name: '@Faiz', wins: 3 },
      { name: '@ummmmm150001', wins: 3 },
      { name: '@janx321', wins: 3 },
      { name: '@skelly', wins: 3 },
      { name: '@✨HeartEditor✨', wins: 3 },
      { name: '@Aero Vista', wins: 2 },
      { name: '@veyn', wins: 2 },
      { name: '@peachespeachesflop', wins: 2 },
      { name: '@foody', wins: 2 },
      { name: '@Kai Burntrap', wins: 2 },
      { name: '@fxsolia', wins: 2 },
      { name: '@SCP NO LIFE FINAL BOSS', wins: 2 },
      { name: '@Jobino', wins: 2 },
      { name: '@JessieK', wins: 2 },
      { name: '@Queenbrina Carpet', wins: 2 },
      { name: '@Jaycee', wins: 2 },
      { name: '@Xeffort么', wins: 2 },
      { name: '@Logan', wins: 2 },
      { name: '@i', wins: 2 },
      { name: '@tendo!', wins: 2 },
      { name: '@Five', wins: 1 },
      { name: '@Lukiez', wins: 1 },
      { name: '@annez.', wins: 1 },
      { name: '@???', wins: 1 },
      { name: '@Jay', wins: 1 },
      { name: '@_M_', wins: 1 },
      { name: '@G', wins: 1 },
      { name: '@Alex', wins: 1 },
      { name: '@Rasger', wins: 1 },
      { name: '@Amber', wins: 1 },
      { name: '@Chrysalis glazer #1', wins: 1 },
      { name: '@Panther', wins: 1 },
      { name: '@James', wins: 1 },
      { name: '@Dayned', wins: 1 },
      { name: '@CON', wins: 1 },
      { name: '@Joan', wins: 1 }
    ];

    const MILESTONES = [
      { wins: 25, label: '25 Wins', reward: '1k Robux' },
      { wins: 50, label: '50 Wins', reward: '1.5k Robux' },
      { wins: 75, label: '75 Wins', reward: '2k Robux' },
      { wins: 100, label: '100 Wins', reward: '3k Robux' }
    ];

    /* ================= NCS 2016 PLAYLIST PLAYER ================= */
    const NCS_2016_PLAYLIST_ID = 'PLhb7_FeEyjPTMI3Cz6mHq0VnZrgsXWKCb';
    let currentNcsIndex = 0;

    document.getElementById('randomNcsBtn').addEventListener('click', () => {
      let nextIdx = Math.floor(Math.random() * 50);
      if (nextIdx === currentNcsIndex) nextIdx = (nextIdx + 1) % 50;
      currentNcsIndex = nextIdx;
      const frame = document.getElementById('ytNcsFrame');
      frame.src = `https://www.youtube.com/embed/videoseries?list=${NCS_2016_PLAYLIST_ID}&index=${currentNcsIndex}&autoplay=1`;
      document.getElementById('ncs2016Status').textContent = `NCS 2016 Track #${currentNcsIndex + 1} (PLhb7_FeEyjPTMI3Cz6mHq0VnZrgsXWKCb)`;
    });

    /* ================= LEADERBOARD & HALL OF FAME ================= */
    function normalizeName(raw) {
      return String(raw || '')
        .normalize('NFKD')
        .replace(/[\u0300-\u036f]/g, '')
        .replace(/^@+/, '')
        .replace(/`+$/, '')
        .replace(/[!?.]+$/g, '')
        .replace(/\s+/g, ' ')
        .trim()
        .toLowerCase();
    }

    function getMatchedAvatar(playerName) {
      const key = normalizeName(playerName);
      if (NO_AVATAR_KEYS.has(key)) return null;
      const mappedKey = ALIAS_TO_BASE_KEY[key] || key;
      return BASE_AVATARS[mappedKey] || null;
    }

    function escapeHtml(str) {
      return String(str)
        .replaceAll('&', '&amp;')
        .replaceAll('<', '&lt;')
        .replaceAll('>', '&gt;')
        .replaceAll('"', '&quot;');
    }

    let players = loadPlayers();
    let hofWinners = loadHofWinners();
    let bridgeConfig = loadBridgeConfig();

    function loadPlayers() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed.players) && parsed.players.length) {
            return parsed.players;
          }
        }
      } catch (err) {
        console.error(err);
      }
      return DEFAULT_ERA2_PLAYERS.map((p) => ({ ...p }));
    }

    function loadHofWinners() {
      try {
        const saved = localStorage.getItem(HOF_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed)) return parsed;
        }
      } catch (_) {}
      return [];
    }

    function saveHofWinners() {
      localStorage.setItem(HOF_KEY, JSON.stringify(hofWinners));
      renderHofHistory();
    }

    function loadBridgeConfig() {
      try {
        const saved = localStorage.getItem(BRIDGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          return {
            webhookUrl: parsed.webhookUrl || '',
            feedUrl: parsed.feedUrl || ''
          };
        }
      } catch (_) {}
      return { webhookUrl: '', feedUrl: '' };
    }

    function saveBridgeConfig() {
      bridgeConfig = {
        webhookUrl: document.getElementById('discordWebhookUrl').value.trim(),
        feedUrl: document.getElementById('discordFeedUrl').value.trim()
      };
      localStorage.setItem(BRIDGE_KEY, JSON.stringify(bridgeConfig));
      document.getElementById('syncLog').textContent = '🔗 Saved Discord connection settings.';
    }

    function formatDiscordLeaderboardText() {
      const ranked = [...players].sort((a, b) => b.wins - a.wins || a.name.localeCompare(b.name));
      return [
        '**PINGAS ERA 2 LEADERBOARD**',
        ...ranked.slice(0, 25).map((p, i) => `${i + 1}. ${p.name} — **${p.wins}** ${p.wins === 1 ? 'win' : 'wins'}`)
      ].join('\n');
    }

    async function pushToDiscord(customMessage = '') {
      if (!bridgeConfig.webhookUrl) return;
      const content = customMessage || formatDiscordLeaderboardText();
      try {
        await fetch(bridgeConfig.webhookUrl, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ content })
        });
      } catch (err) {
        console.warn('Webhook push skipped or blocked by browser CORS:', err);
      }
    }

    function savePlayers(label = 'Manual sync', discordMsg = '') {
      players.sort((a, b) => b.wins - a.wins || a.name.localeCompare(b.name));
      const payload = {
        players,
        updatedAt: `${label} (${new Date().toLocaleTimeString('en-GB')})`
      };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
      renderAll(payload.updatedAt);
      if (bridgeConfig.webhookUrl) {
        pushToDiscord(discordMsg);
      }
    }

    function getLastSyncText() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (parsed.updatedAt) return parsed.updatedAt;
        }
      } catch (_) {}
      return 'Era 2 channel snapshot';
    }

    function getRankBoxClass(rank) {
      if (rank === 1) return 'r1';
      if (rank === 2) return 'r2';
      if (rank === 3) return 'r3';
      if (rank <= 10) return 'r-top10';
      if (rank <= 25) return 'r-top25';
      return '';
    }

    function populateWinnerDatalist() {
      const dl = document.getElementById('hofPlayersList');
      dl.innerHTML = players.map((p) => `<option value="${escapeHtml(p.name)}"></option>`).join('');
    }

    function renderHofHistory() {
      const box = document.getElementById('hofHistory');
      if (!hofWinners.length) {
        box.innerHTML = `<div class="hof-entry"><span>No Hall of Fame winners logged yet.</span></div>`;
        return;
      }
      box.innerHTML = hofWinners.slice(0, 8).map((item) => `
        <div class="hof-entry">
          <span>🏆 <strong>${escapeHtml(item.winner)}</strong> (+1 win)${item.note ? ` • ${escapeHtml(item.note)}` : ''}</span>
          <span>${escapeHtml(item.time)}</span>
        </div>
      `).join('');
    }

    document.getElementById('hofForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const rawName = document.getElementById('hofWinnerInput').value.trim();
      const note = document.getElementById('hofGameInput').value.trim();
      const statusEl = document.getElementById('hofStatus');

      if (!rawName) {
        statusEl.textContent = '⚠️ Enter a Hall of Fame winner name first.';
        return;
      }

      const formattedName = rawName.startsWith('@') ? rawName : `@${rawName}`;
      const existing = players.find(
        (p) => p.name.toLowerCase() === formattedName.toLowerCase() || normalizeName(p.name) === normalizeName(formattedName)
      );

      let newWinsTotal = 1;
      let displayTarget = formattedName;

      if (existing) {
        existing.wins += 1;
        newWinsTotal = existing.wins;
        displayTarget = existing.name;
      } else {
        players.push({ name: formattedName, wins: 1 });
        newWinsTotal = 1;
      }

      const timeStr = new Date().toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit' });
      hofWinners.unshift({ winner: displayTarget, note, time: timeStr });
      saveHofWinners();

      const hofDiscordMsg = `🏆 **HALL OF FAME WINNER!** ${displayTarget} earned **+1 win** (Total: **${newWinsTotal}**)${note ? ` — *${note}*` : ''}`;
      savePlayers(`Hall of Fame +1 to ${displayTarget}`, hofDiscordMsg);

      statusEl.textContent = `✅ Hall of Fame: ${displayTarget} received +1 win (Now ${newWinsTotal} wins).`;
      document.getElementById('hofWinnerInput').value = '';
      document.getElementById('hofGameInput').value = '';
    });

    function renderMilestones() {
      const grid = document.getElementById('milestonesGrid');
      const maxWins = players.length ? Math.max(...players.map((p) => p.wins)) : 0;

      grid.innerHTML = MILESTONES.map((m) => {
        const reached = maxWins >= m.wins;
        const winner = players.find((p) => p.wins >= m.wins);
        return `
          <div class="milestone-item ${reached ? 'reached' : ''}">
            <strong>${reached ? '✅ ' : '🏆 '}${m.label} = ${m.reward}</strong>
            <span>${reached && winner ? `Reached by ${escapeHtml(winner.name)}` : `Highest: ${maxWins}/${m.wins} wins`}</span>
          </div>
        `;
      }).join('');
    }

    function renderBoard() {
      const grid = document.getElementById('leaderboardGrid');
      const query = document.getElementById('searchInput').value.trim().toLowerCase();
      const filter = document.getElementById('filterSelect').value;

      const sorted = [...players]
        .sort((a, b) => b.wins - a.wins || a.name.localeCompare(b.name))
        .map((p, idx) => ({
          ...p,
          rank: idx + 1,
          avatarUrl: getMatchedAvatar(p.name)
        }));

      const filtered = sorted.filter((p) => {
        const matchesQuery = !query || p.name.toLowerCase().includes(query) || normalizeName(p.name).includes(query);
        if (!matchesQuery) return false;
        if (filter === 'top10') return p.rank <= 10;
        if (filter === 'top25') return p.rank <= 25;
        if (filter === 'withAvatar') return Boolean(p.avatarUrl);
        if (filter === '25plus') return p.wins >= 25;
        return true;
      });

      if (!filtered.length) {
        grid.innerHTML = `<div class="empty-box">No players match the current filter.</div>`;
        return;
      }

      grid.innerHTML = filtered.map((p, idx) => {
        const cleanLabel = p.name.replace(/^@+/, '').replace(/`+$/, '');
        const initial = escapeHtml((cleanLabel.trim()[0] || '?').toUpperCase());
        const rankClass = getRankBoxClass(p.rank);
        const altClass = idx % 2 === 1 ? 'alt-row' : '';
        const milestoneClass = p.wins >= 25 ? 'milestone-hit' : '';

        const avatarEl = p.avatarUrl
          ? `<img class="tile-avatar" src="${escapeHtml(p.avatarUrl)}" alt="${escapeHtml(cleanLabel)}" onerror="this.outerHTML='<div class=\\'tile-avatar-placeholder\\'>${initial}</div>';" />`
          : `<div class="tile-avatar-placeholder">${initial}</div>`;

        return `
          <div class="lb-tile ${altClass}">
            <div class="rank-box ${rankClass}">${p.rank}</div>
            ${avatarEl}
            <div class="tile-body">
              <div class="tile-name">${escapeHtml(cleanLabel)}</div>
              <div class="tile-count ${milestoneClass}">${Number(p.wins).toLocaleString('en-US')} ${p.wins === 1 ? 'win' : 'wins'}</div>
              <div class="tile-meta">${escapeHtml(p.name)}</div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderStats(syncText) {
      const totalWins = players.reduce((acc, p) => acc + Number(p.wins || 0), 0);
      const matchedCount = players.filter((p) => Boolean(getMatchedAvatar(p.name))).length;
      document.getElementById('totalPlayers').textContent = players.length;
      document.getElementById('totalWins').textContent = totalWins.toLocaleString('en-US');
      document.getElementById('totalAvatars').textContent = matchedCount;
      document.getElementById('lastSync').textContent = syncText || getLastSyncText();
    }

    function renderAll(syncText) {
      populateWinnerDatalist();
      renderHofHistory();
      renderMilestones();
      renderStats(syncText);
      renderBoard();
    }

    function parseDiscordText(rawText) {
      const lines = rawText.split(/\r?\n/);
      const map = new Map(players.map((p) => [p.name.toLowerCase(), { ...p }]));
      let count = 0;

      for (const line of lines) {
        const clean = line.trim();
        if (!clean || /^pingas era 2 leaderboard$/i.test(clean)) continue;

        const match = clean.match(/^(?:\d+[\.)\-:]?\s*)?(@.+?)\s+(\d+)\s*(?:wins?|win)\b/i);
        if (match) {
          const name = match[1].trim();
          const wins = parseInt(match[2], 10);
          const key = name.toLowerCase();
          if (map.has(key)) {
            map.get(key).name = name;
            map.get(key).wins = wins;
          } else {
            map.set(key, { name, wins });
          }
          count++;
        }
      }

      return { list: Array.from(map.values()), count };
    }

    async function pullDiscordFeed(silent = false) {
      const feedUrl = bridgeConfig.feedUrl || document.getElementById('discordFeedUrl').value.trim();
      const log = document.getElementById('syncLog');
      if (!feedUrl) {
        if (!silent) log.textContent = '⚠️ Enter a Live JSON Leaderboard URL first.';
        return;
      }

      try {
        const res = await fetch(feedUrl, { cache: 'no-store' });
        const data = await res.json();
        if (Array.isArray(data.players)) {
          players = data.players.map((p) => ({ name: String(p.name), wins: Number(p.wins || 0) }));
          savePlayers('Discord Live Feed');
          if (!silent) log.textContent = `✅ Pulled ${players.length} players from Discord feed.`;
        } else if (typeof data.text === 'string') {
          const { list, count } = parseDiscordText(data.text);
          if (count) {
            players = list;
            savePlayers('Discord Live Feed');
            if (!silent) log.textContent = `✅ Updated ${count} players from Discord feed.`;
          }
        }
      } catch (err) {
        if (!silent) log.textContent = '⚠️ Could not fetch Discord JSON feed (check URL / CORS).';
      }
    }

    function updateCESTClock() {
      const now = new Date();
      const fmt = new Intl.DateTimeFormat('en-GB', {
        timeZone: 'Europe/Berlin',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit',
        hour12: false
      });

      const timeStr = fmt.format(now);
      document.getElementById('cestClock').textContent = timeStr;

      const [hh, mm] = timeStr.split(':').map(Number);
      const mins = hh * 60 + mm;

      let status = '⏳ Waiting for polls at 16:00 CEST';
      if (mins >= 16 * 60 && mins < 20 * 60) {
        status = '🟢 Polls open (16:00 – 20:00 CEST)';
      } else if (mins >= 20 * 60 && mins < 21 * 60) {
        status = '🟡 Polls closed • Top 3 locked for 21:00 CEST';
      } else if (mins >= 21 * 60) {
        status = '🔥 Session live (21:00 CEST)';
      }

      document.getElementById('cestStatus').textContent = status;
    }

    document.getElementById('discordWebhookUrl').value = bridgeConfig.webhookUrl;
    document.getElementById('discordFeedUrl').value = bridgeConfig.feedUrl;

    document.getElementById('saveBridgeBtn').addEventListener('click', saveBridgeConfig);
    document.getElementById('pullFeedBtn').addEventListener('click', () => pullDiscordFeed(false));
    document.getElementById('pushDiscordBtn').addEventListener('click', async () => {
      saveBridgeConfig();
      if (!bridgeConfig.webhookUrl) {
        document.getElementById('syncLog').textContent = '⚠️ Add a Discord Webhook URL first.';
        return;
      }
      await pushToDiscord();
      document.getElementById('syncLog').textContent = '⬆ Sent current top to Discord webhook.';
    });

    document.getElementById('searchInput').addEventListener('input', renderBoard);
    document.getElementById('filterSelect').addEventListener('change', renderBoard);

    document.getElementById('toggleSyncBtn').addEventListener('click', () => {
      document.getElementById('syncPanel').classList.toggle('hidden');
    });

    document.getElementById('applySyncBtn').addEventListener('click', () => {
      const raw = document.getElementById('discordInput').value;
      const log = document.getElementById('syncLog');
      if (!raw.trim()) {
        log.textContent = '⚠️ Paste the leaderboard text from Discord first.';
        return;
      }

      const { list, count } = parseDiscordText(raw);
      if (!count) {
        log.textContent = '⚠️ Could not detect lines like "1. @boti` 45 wins".';
        return;
      }

      players = list;
      savePlayers('Synced from Discord');
      log.textContent = `✅ Updated ${count} players and re-sorted the leaderboard.`;
    });

    document.getElementById('quickWinBtn').addEventListener('click', () => {
      const target = prompt('Enter @username to add +1 win (e.g. @Kasper or @CYUL):');
      const log = document.getElementById('syncLog');
      if (!target) return;

      const cleanTarget = target.trim().toLowerCase();
      const found = players.find((p) => p.name.toLowerCase() === cleanTarget || normalizeName(p.name) === normalizeName(cleanTarget));

      if (found) {
        found.wins += 1;
        savePlayers(`+1 win to ${found.name}`);
        log.textContent = `✅ ${found.name} now has ${found.wins} ${found.wins === 1 ? 'win' : 'wins'}.`;
      } else {
        players.push({ name: target.trim(), wins: 1 });
        savePlayers(`Added ${target.trim()}`);
        log.textContent = `✅ Added ${target.trim()} with 1 win.`;
      }
    });

    document.getElementById('copyListBtn').addEventListener('click', () => {
      const text = formatDiscordLeaderboardText();
      navigator.clipboard?.writeText(text).then(
        () => { document.getElementById('syncLog').textContent = '📋 Copied Discord leaderboard format to clipboard.'; },
        () => {
          document.getElementById('discordInput').value = text;
          document.getElementById('syncLog').textContent = '📋 Placed formatted list in the text box.';
        }
      );
    });

    document.getElementById('resetBtn').addEventListener('click', () => {
      localStorage.removeItem(STORAGE_KEY);
      hofWinners = [];
      localStorage.removeItem(HOF_KEY);
      players = DEFAULT_ERA2_PLAYERS.map((p) => ({ ...p }));
      renderAll('Era 2 channel snapshot');
      document.getElementById('syncLog').textContent = '🔄 Restored initial Era 2 snapshot.';
    });

    updateCESTClock();
    setInterval(updateCESTClock, 1000);
    setInterval(() => {
      if (bridgeConfig.feedUrl) pullDiscordFeed(true);
    }, 30000);
    renderAll();
  </script>
</body>
</html>
