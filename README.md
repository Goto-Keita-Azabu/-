<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>お勉強会アプリ一覧</title>
  <style>
    :root {
      color-scheme: light dark;
      --bg: #f6f8fa;
      --card: #ffffff;
      --text: #1f2328;
      --muted: #57606a;
      --border: #d0d7de;
      --accent: #0969da;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0d1117;
        --card: #161b22;
        --text: #e6edf3;
        --muted: #8b949e;
        --border: #30363d;
        --accent: #58a6ff;
      }
    }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Hiragino Kaku Gothic ProN", sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 32px 16px;
    }
    .container {
      max-width: 680px;
      margin: 0 auto;
    }
    h1 {
      font-size: 1.5rem;
      margin: 0 0 8px;
    }
    p.lead {
      margin: 0 0 24px;
      color: var(--muted);
    }
    .grid {
      display: grid;
      gap: 12px;
    }
    a.card {
      display: block;
      text-decoration: none;
      color: inherit;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px 20px;
      transition: border-color 0.15s ease, transform 0.15s ease;
    }
    a.card:hover {
      border-color: var(--accent);
      transform: translateY(-1px);
    }
    .title {
      font-size: 1.05rem;
      font-weight: 600;
      margin-bottom: 4px;
    }
    .desc {
      font-size: 0.9rem;
      color: var(--muted);
    }
  </style>
</head>
<body>
  <main class="container">
    <h1>お勉強会アプリ一覧</h1>
    <p class="lead">学習したいモジュールを選択してください。</p>
    <div class="grid">
      <a class="card" href="./cardio-lung/">
        <div class="title">心肺音学習アプリ（cardio-lung）</div>
        <div class="desc">心音・呼吸音の聴取と特徴の整理</div>
      </a>
      <a class="card" href="./ecg/">
        <div class="title">心電図学習アプリ（ecg）</div>
        <div class="desc">波形の読み方・鑑別トレーニング</div>
      </a>
    </div>
  </main>
</body>
</html>
