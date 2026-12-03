<title>Vishal Tyagi — GitHub README</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&family=Inter:wght@300;400;500;600;700&display=swap">

<style>
/* Layout: dark-first terminal aesthetic — monospace headers, clean grid, neon accent */
:root {
  --bg: #0d1117;
  --bg-card: #161b22;
  --bg-hover: #1c2128;
  --border: #21262d;
  --fg: #e6edf3;
  --fg-muted: #7d8590;
  --fg-subtle: #484f58;
  --accent: #58a6ff;
  --accent-green: #3fb950;
  --accent-purple: #bc8cff;
  --accent-orange: #d29922;
  --accent-pink: #f78166;
  --mono: 'JetBrains Mono', 'Courier New', monospace;
  --sans: 'Inter', system-ui, sans-serif;
  color-scheme: dark;
}

@media (prefers-color-scheme: light) {
  :root:not([data-theme="dark"]) {
    --bg: #ffffff;
    --bg-card: #f6f8fa;
    --bg-hover: #eaeef2;
    --border: #d0d7de;
    --fg: #1f2328;
    --fg-muted: #57606a;
    --fg-subtle: #8c959f;
    --accent: #0969da;
    --accent-green: #1a7f37;
    --accent-purple: #8250df;
    --accent-orange: #9a6700;
    --accent-pink: #cf222e;
    color-scheme: light;
  }
}
:root[data-theme="light"] {
  --bg: #ffffff;
  --bg-card: #f6f8fa;
  --bg-hover: #eaeef2;
  --border: #d0d7de;
  --fg: #1f2328;
  --fg-muted: #57606a;
  --fg-subtle: #8c959f;
  --accent: #0969da;
  --accent-green: #1a7f37;
  --accent-purple: #8250df;
  --accent-orange: #9a6700;
  --accent-pink: #cf222e;
  color-scheme: light;
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--bg);
  color: var(--fg);
  font-family: var(--sans);
  font-size: 15px;
  line-height: 1.6;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
  padding-block: 0;
  min-height: 100vh;
}

.page {
  max-width: 860px;
  margin: 0 auto;
  padding-block: 48px 80px;
}

/* ── HEADER ── */
.header {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 48px;
  padding-bottom: 32px;
  border-bottom: 1px solid var(--border);
}

.header-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}

.name-block {}
.eyebrow {
  font-family: var(--mono);
  font-size: 11px;
  color: var(--accent-green);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 6px;
}
.name {
  font-size: 36px;
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.1;
  color: var(--fg);
}
.name span { color: var(--accent); }

.tagline {
  font-family: var(--mono);
  font-size: 13px;
  color: var(--fg-muted);
  margin-top: 8px;
}
.tagline em { color: var(--accent-purple); font-style: normal; }
