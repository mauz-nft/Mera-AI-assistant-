import { useState, useRef } from "react";

const STYLES = `
  @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@400;500&display=swap');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: #0a0a0a;
    font-family: 'Syne', sans-serif;
    color: #f0ede8;
    min-height: 100vh;
  }

  .container {
    max-width: 960px;
    margin: 0 auto;
    padding: 48px 24px;
  }

  .header {
    text-align: center;
    margin-bottom: 48px;
  }

  .badge {
    display: inline-block;
    background: linear-gradient(135deg, #ff6b35, #ff3d00);
    color: #fff;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 3px;
    text-transform: uppercase;
    padding: 4px 14px;
    border-radius: 20px;
    margin-bottom: 16px;
  }

  .title {
    font-size: clamp(32px, 6vw, 64px);
    font-weight: 800;
    line-height: 1.05;
    color: #f0ede8;
    margin-bottom: 12px;
  }

  .title span {
    background: linear-gradient(135deg, #ff6b35, #ffad03);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .subtitle {
    color: #888;
    font-size: 15px;
    font-family: 'DM Mono', monospace;
    letter-spacing: 0.5px;
  }

  .card {
    background: #111;
    border: 1px solid #222;
    border-radius: 16px;
    padding: 28px;
    margin-bottom: 20px;
  }

  .card-label {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #ff6b35;
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .card-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: #222;
  }

  textarea {
    width: 100%;
    background: #0d0d0d;
    border: 1px solid #2a2a2a;
    border-radius: 10px;
    color: #f0ede8;
    font-family: 'DM Mono', monospace;
    font-size: 14px;
    line-height: 1.7;
    padding: 16px;
    resize: vertical;
    min-height: 140px;
    outline: none;
    transition: border-color 0.2s;
  }

  textarea:focus { border-color: #ff6b35; }
  textarea::placeholder { color: #444; }

  .modes {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 4px;
  }

  .mode-btn {
    background: transparent;
    border: 1px solid #2a2a2a;
    color: #888;
    font-family: 'Syne', sans-serif;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 0.5px;
    padding: 7px 14px;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.18s;
  }

  .mode-btn:hover { border-color: #ff6b35; color: #ff6b35; }

  .mode-btn.active {
    background: linear-gradient(135deg, #ff6b35, #ff3d00);
    border-color: transparent;
    color: #fff;
  }

  .platforms {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 4px;
  }

  .plat-btn {
    background: transparent;
    border: 1px solid #2a2a2a;
    color: #888;
    font-family: 'DM Mono', monospace;
    font-size: 11px;
    padding: 6px 12px;
    border-radius: 6px;
    cursor: pointer;
    transition: all 0.18s;
  }

  .plat-btn:hover { border-color: #ffad03; color: #ffad03; }

  .plat-btn.active {
    background: #1a1400;
    border-color: #ffad03;
    color: #ffad03;
  }

  .upgrade-btn {
    width: 100%;
    background: linear-gradient(135deg, #ff6b35, #ff3d00);
    border: none;
    border-radius: 12px;
    color: #fff;
    font-family: 'Syne', sans-serif;
    font-size: 16px;
    font-weight: 800;
    letter-spacing: 1px;
    padding: 18px;
    cursor: pointer;
    transition: all 0.2s;
    text-transform: uppercase;
    margin-top: 4px;
    position: relative;
    overflow: hidden;
  }

  .upgrade-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .upgrade-btn:not(:disabled):hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 32px rgba(255,107,53,0.35);
  }

  .loading-bar {
    position: absolute;
    bottom: 0; left: 0;
    height: 3px;
    background: rgba(255,255,255,0.4);
    animation: loading 1.5s ease-in-out infinite;
  }

  @keyframes loading {
    0% { width: 0%; left: 0; }
    50% { width: 70%; left: 15%; }
    100% { width: 0%; left: 100%; }
  }

  .output-box {
    background: #0d0d0d;
    border: 1px solid #2a2a2a;
    border-radius: 10px;
    padding: 20px;
    font-family: 'DM Mono', monospace;
    font-size: 14px;
    line-height: 1.8;
    color: #f0ede8;
    white-space: pre-wrap;
    min-height: 100px;
    position: relative;
  }

  .output-empty {
    color: #333;
    font-style: italic;
    font-size: 13px;
  }

  .output-actions {
    display: flex;
    gap: 10px;
    margin-top: 14px;
  }

  .action-btn {
    background: #1a1a1a;
    border: 1px solid #2a2a2a;
    color: #888;
    font-family: 'Syne', sans-serif;
    font-size: 12px;
    font-weight: 600;
    padding: 8px 16px;
    border-radius: 7px;
    cursor: pointer;
    transition: all 0.18s;
  }

  .action-btn:hover { background: #222; color: #f0ede8; border-color: #444; }

  .tips-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 12px;
    margin-bottom: 20px;
  }

  .tip-card {
    background: #111;
    border: 1px solid #1e1e1e;
    border-radius: 10px;
    padding: 14px;
    font-size: 12px;
    color: #666;
    line-height: 1.6;
  }

  .tip-card strong {
    display: block;
    color: #ff6b35;
    font-size: 11px;
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-bottom: 5px;
  }

  .score-row {
    display: flex;
    gap: 12px;
    flex-wrap: wrap;
    margin-top: 14px;
  }

  .score-item {
    background: #111;
    border: 1px solid #1e1e1e;
    border-radius: 8px;
    padding: 10px 16px;
    font-size: 12px;
    color: #888;
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .score-val {
    font-family: 'DM Mono', monospace;
    font-size: 18px;
    font-weight: 700;
    color: #ffad03;
  }

  .divider { height: 1px; background: #1a1a1a; margin: 20px 0; }

  .copied { color: #4ade80 !important; }

  @media (max-width: 600px) {
    .tips-row { grid-template-columns: 1fr 1fr; }
  }
`;

const UPGRADE_MODES = [
  { id: "viral", label: "🔥 Viral Hook" },
  { id: "story", label: "📖 Storytelling" },
  { id: "persuasion", label: "💥 Persuasion" },
  { id: "emotion", label: "❤️ Emotional Pull" },
  { id: "cta", label: "🎯 Strong CTA" },
  { id: "authority", label: "👑 Authority Voice" },
];

const PLATFORMS = [
  { id: "instagram", label: "Instagram" },
  { id: "linkedin", label: "LinkedIn" },
  { id: "twitter", label: "Twitter/X" },
  { id: "facebook", label: "Facebook" },
  { id: "youtube", label: "YouTube" },
  { id: "email", label: "Email" },
];

export default function CopywritingTool() {
  const [input, setInput] = useState("");
  const [output, setOutput] = useState("");
  const [loading, setLoading] = useState(false);
  const [mode, setMode] = useState("viral");
  const [platform, setPlatform] = useState("instagram");
  const [copied, setCopied] = useState(false);
  const [scores, setScores] = useState(null);

  const upgrade = async () => {
    if (!input.trim()) return;
    setLoading(true);
    setOutput("");
    setScores(null);

    const selectedMode = UPGRADE_MODES.find(m => m.id === mode)?.label || mode;
    const selectedPlatform = PLATFORMS.find(p => p.id === platform)?.label || platform;

    const prompt = `You are a world-class copywriter and viral content strategist. Your job is to transform the user's raw post into high-converting, engaging copy.

User's original post:
"""
${input}
"""

Platform: ${selectedPlatform}
Upgrade mode: ${selectedMode}

Instructions:
1. First rewrite the post with this mode applied — make it powerful, punchy, and platform-native. Keep the user's original voice, tone, and language (if they write in Hinglish, keep that flavor). 
2. Then below the upgraded copy, add a section "✦ WHY THIS WORKS" — explain in 2-3 short bullets what copywriting technique was applied.
3. Then add "✦ PRO TIP" — one advanced copywriting secret the user can apply in future posts.

Keep Hinglish or Urdu mix if the original had it. Match the user's energy. Make it feel authentic, not corporate.

Format:
[UPGRADED POST]
(rewritten copy here)

✦ WHY THIS WORKS
• ...
• ...
• ...

✦ PRO TIP
...`;

    try {
      const res = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          model: "claude-sonnet-4-20250514",
          max_tokens: 1000,
          messages: [{ role: "user", content: prompt }],
        }),
      });

      const data = await res.json();
      const text = data.content?.map(b => b.text || "").join("") || "";
      setOutput(text);

      // Quick scores
      const wordCount = input.trim().split(/\s+/).length;
      const hasQuestion = input.includes("?");
      const hasEmoji = /\p{Emoji}/u.test(input);
      setScores({
        hook: hasQuestion ? "Strong" : "Weak",
        emotion: hasEmoji ? "Present" : "Missing",
        words: wordCount,
        upgraded: true,
      });
    } catch (e) {
      setOutput("Error connecting to AI. Please try again.");
    }

    setLoading(false);
  };

  const copyOutput = () => {
    // Extract just the upgraded post part
    const match = output.match(/\[UPGRADED POST\]\n?([\s\S]*?)(?=✦ WHY|$)/);
    const toCopy = match ? match[1].trim() : output;
    navigator.clipboard.writeText(toCopy);
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  };

  return (
    <>
      <style>{STYLES}</style>
      <div className="container">
        <div className="header">
          <div className="badge">AI Powered</div>
          <h1 className="title">Copy<span>Upgrade</span></h1>
          <p className="subtitle">Apna post paste karo → Next level copy pao</p>
        </div>

        <div className="tips-row">
          {[
            { title: "Hook = First 3 Words", body: "Pehle 3 words hi decide karte hain log read karenge ya nahi" },
            { title: "1 Post = 1 Idea", body: "Ek post mein sirf ek powerful message dena chahiye" },
            { title: "Emotion Sells", body: "Logic samjhata hai, emotion action dilwata hai" },
            { title: "CTA is Everything", body: "Bata do next step kya hai — comment, DM, click" },
          ].map((t, i) => (
            <div className="tip-card" key={i}>
              <strong>{t.title}</strong>
              {t.body}
            </div>
          ))}
        </div>

        <div className="card">
          <div className="card-label">Apna Post Yahan Likho</div>
          <textarea
            value={input}
            onChange={e => setInput(e.target.value)}
            placeholder="Yahan apna raw post paste karo... Hinglish, Urdu, English — koi bhi chalega. Jitna bhi rough ho, AI usko polish kar dega."
          />
        </div>

        <div className="card">
          <div className="card-label">Upgrade Mode Chuno</div>
          <div className="modes">
            {UPGRADE_MODES.map(m => (
              <button
                key={m.id}
                className={`mode-btn ${mode === m.id ? "active" : ""}`}
                onClick={() => setMode(m.id)}
              >
                {m.label}
              </button>
            ))}
          </div>
        </div>

        <div className="card">
          <div className="card-label">Platform</div>
          <div className="platforms">
            {PLATFORMS.map(p => (
              <button
                key={p.id}
                className={`plat-btn ${platform === p.id ? "active" : ""}`}
                onClick={() => setPlatform(p.id)}
              >
                {p.label}
              </button>
            ))}
          </div>
        </div>

        <button className="upgrade-btn" onClick={upgrade} disabled={loading || !input.trim()}>
          {loading ? (
            <>Upgrading your copy... <div className="loading-bar" /></>
          ) : (
            "⚡ Copy Ko Upgrade Karo"
          )}
        </button>

        {(output || loading) && (
          <div className="card" style={{ marginTop: 20 }}>
            <div className="card-label">Upgraded Copy</div>
            <div className="output-box">
              {output ? (
                output
              ) : (
                <span className="output-empty">AI likh raha hai...</span>
              )}
            </div>

            {output && (
              <>
                {scores && (
                  <div className="score-row">
                    <div className="score-item">
                      <span>Hook</span>
                      <span className="score-val" style={{ color: scores.hook === "Strong" ? "#4ade80" : "#f87171" }}>
                        {scores.hook}
                      </span>
                    </div>
                    <div className="score-item">
                      <span>Emotion</span>
                      <span className="score-val" style={{ color: scores.emotion === "Present" ? "#4ade80" : "#f87171" }}>
                        {scores.emotion}
                      </span>
                    </div>
                    <div className="score-item">
                      <span>Words</span>
                      <span className="score-val">{scores.words}</span>
                    </div>
                  </div>
                )}
                <div className="output-actions">
                  <button className={`action-btn ${copied ? "copied" : ""}`} onClick={copyOutput}>
                    {copied ? "✓ Copied!" : "Copy Post"}
                  </button>
                  <button className="action-btn" onClick={() => { setOutput(""); setInput(""); setScores(null); }}>
                    Reset
                  </button>
                </div>
              </>
            )}
          </div>
        )}
      </div>
    </>
  );
}
