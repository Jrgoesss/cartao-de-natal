<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Estrela do Natal — Victor e Vitória</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;600;700&family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600;1,700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400;1,600;1,700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --paper: #faf7f1;
    --paper-warm: #f3ede2;
    --paper-border: #dfd3c0;
    --crimson: #8f232c;
    --crimson-soft: #a93b44;
    --crimson-deep: #6e1820;
    --gold: #c9963b;
    --gold-light: #f9e3a4;
    --slate: #263552;
    --ink: #2c2623;
    --ink-muted: #70655d;
  }

  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body {
    margin: 0; padding: 0; width: 100%; height: 100%;
    font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
    background: var(--paper); color: var(--ink);
    overflow-x: hidden;
  }
  .serif { font-family: 'Cormorant Garamond', Georgia, serif; }
  .editorial { font-family: 'Playfair Display', 'Cormorant Garamond', Georgia, serif; }
  .hand { font-family: 'Caveat', cursive; }

  /* =============================================================
     STUDIO / MURAL / EDITOR UI
     ============================================================= */
  .app-shell { min-height: 100vh; display: flex; flex-direction: column; background: var(--paper); }
  .topbar {
    position: sticky; top: 0; z-index: 40;
    background: rgba(250, 247, 241, 0.92); backdrop-filter: blur(14px); -webkit-backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--paper-border);
    padding: 11px 16px; display: flex; align-items: center; justify-content: space-between; gap: 10px;
  }
  .brand { display: flex; align-items: center; gap: 10px; }
  .brand-star {
    width: 36px; height: 36px; border-radius: 11px;
    background: linear-gradient(135deg, #8f232c, #b5323d);
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 5px 14px rgba(143, 35, 44, 0.28);
  }
  .brand-star img { width: 24px; height: 24px; object-fit: contain; }
  .brand-title { font-family: 'Cormorant Garamond', serif; font-size: 22px; font-weight: 700; color: var(--crimson); line-height: 1; }
  .brand-sub { font-size: 11px; color: var(--ink-muted); margin-top: 2px; }

  .btn {
    border: none; border-radius: 999px; padding: 10px 17px;
    font-family: inherit; font-size: 13px; font-weight: 600;
    cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px;
    transition: transform 0.16s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.16s ease, filter 0.16s ease;
    text-decoration: none;
  }
  .btn:hover { transform: translateY(-1px); filter: brightness(1.03); }
  .btn:active { transform: scale(0.96); }
  .btn-primary {
    background: linear-gradient(135deg, #8f232c, #b2323d); color: #fff;
    box-shadow: 0 6px 18px rgba(143, 35, 44, 0.28);
  }
  .btn-gold {
    background: linear-gradient(135deg, #d7a13f, #b88121); color: #fff;
    box-shadow: 0 6px 18px rgba(201, 150, 59, 0.3);
  }
  .btn-whatsapp {
    background: linear-gradient(135deg, #21b259, #15803d); color: #fff;
    box-shadow: 0 6px 18px rgba(21, 128, 61, 0.28);
  }
  .btn-danger-soft {
    background: #fdf0f1; color: #a1232e; border: 1px solid #f2cfd3;
  }
  .btn-outline { background: #fff; color: var(--ink); border: 1px solid var(--paper-border); }
  .btn-ghost { background: transparent; color: var(--ink-muted); padding: 8px 11px; }
  .btn-sm { padding: 7px 12px; font-size: 12px; }

  .container { max-width: 960px; width: 100%; margin: 0 auto; padding: 18px 16px 90px; }

  .hero-card {
    border-radius: 26px; padding: 26px 22px; margin-bottom: 20px; color: #fff;
    background-size: cover; background-position: center;
    position: relative; overflow: hidden;
    box-shadow: 0 20px 44px rgba(24, 34, 68, 0.28);
  }
  .hero-card::before {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(20, 30, 62, 0.68), rgba(34, 48, 86, 0.44));
  }
  .hero-inner { position: relative; z-index: 2; }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 6px;
    background: rgba(255, 245, 220, 0.16); border: 1px solid rgba(255, 245, 220, 0.38);
    color: var(--gold-light); padding: 5px 13px; border-radius: 999px; font-size: 11px; font-weight: 700;
    backdrop-filter: blur(6px);
  }
  .hero-title { font-family: 'Cormorant Garamond', serif; font-size: 33px; font-weight: 700; line-height: 1.1; margin: 12px 0 8px; }
  .hero-title em { color: var(--gold-light); font-style: italic; }
  .hero-desc { font-size: 13.5px; color: rgba(255,255,255,0.88); line-height: 1.52; max-width: 560px; margin: 0 0 16px; }

  .room-bar {
    background: #fff; border: 1px solid var(--paper-border); border-radius: 18px;
    padding: 14px 16px; margin-bottom: 20px;
    display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 12px;
  }
  .room-fields { display: flex; flex-wrap: wrap; gap: 10px; }
  .input-mini {
    border: 1px solid var(--paper-border); border-radius: 10px; padding: 8px 11px;
    font-family: inherit; font-size: 13px; font-weight: 600; background: var(--paper); color: var(--ink);
  }

  .section-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; flex-wrap: wrap; gap: 8px; }
  .section-title { font-family: 'Cormorant Garamond', serif; font-size: 25px; font-weight: 700; color: var(--ink); margin: 0; }
  .cards-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(285px, 1fr)); gap: 16px; }
  .gift-card {
    background: #fff; border: 1px solid var(--paper-border); border-radius: 22px;
    overflow: hidden; display: flex; flex-direction: column;
    box-shadow: 0 10px 26px rgba(44, 38, 35, 0.06);
  }
  .gift-card-cover {
    height: 142px; background-size: cover; background-position: center;
    position: relative; display: flex; align-items: center; justify-content: center;
  }
  .gift-card-cover::before { content: ''; position: absolute; inset: 0; background: rgba(20, 32, 64, 0.32); }
  .gift-card-avatars { position: relative; z-index: 2; display: flex; align-items: center; }
  .gift-card-avatars img {
    width: 64px; height: 64px; border-radius: 50%; object-fit: cover;
    border: 3px solid #fff; box-shadow: 0 6px 16px rgba(0,0,0,0.32);
  }
  .gift-card-avatars img + img { margin-left: -14px; }
  .gift-tag {
    position: absolute; top: 10px; right: 10px; z-index: 2;
    background: rgba(16, 24, 48, 0.62); color: var(--gold-light);
    font-size: 10.5px; font-weight: 700; padding: 4px 10px; border-radius: 999px;
  }
  .gift-card-body { padding: 16px; flex: 1; display: flex; flex-direction: column; }
  .gift-card-title { font-family: 'Cormorant Garamond', serif; font-size: 24px; font-weight: 700; color: var(--crimson); margin: 0 0 4px; }
  .gift-card-meta { font-size: 12.5px; color: var(--ink-muted); margin-bottom: 12px; }
  .gift-card-actions { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: auto; }
  .gift-card-actions .full { grid-column: 1 / -1; }

  /* EDITOR */
  .editor-wrap { max-width: 720px; margin: 0 auto; padding: 16px 16px 115px; }
  .stepper { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-bottom: 16px; }
  .step-pill {
    background: #fff; border: 1px solid var(--paper-border); border-radius: 12px;
    padding: 9px 5px; text-align: center; font-size: 11.5px; font-weight: 600; color: var(--ink-muted);
    cursor: pointer; transition: all 0.16s ease;
  }
  .step-pill.active { background: var(--crimson); color: #fff; border-color: var(--crimson); }
  .panel {
    background: #fff; border: 1px solid var(--paper-border); border-radius: 20px;
    padding: 18px; margin-bottom: 14px; box-shadow: 0 6px 20px rgba(0,0,0,0.04);
  }
  .panel h3 { font-family: 'Cormorant Garamond', serif; font-size: 23px; color: var(--crimson); margin: 0 0 10px; }
  .field { margin-bottom: 13px; }
  .field label { display: block; font-size: 12px; font-weight: 600; color: var(--ink); margin-bottom: 5px; }
  .input, .textarea, .select {
    width: 100%; border: 1px solid var(--paper-border); border-radius: 12px;
    padding: 10px 12px; font-family: inherit; font-size: 14px; background: var(--paper); color: var(--ink);
  }
  .textarea { min-height: 115px; resize: vertical; line-height: 1.52; }
  .ornament-edit-item {
    display: flex; gap: 12px; align-items: flex-start;
    padding: 12px; border: 1px solid var(--paper-border); border-radius: 15px;
    background: var(--paper); margin-bottom: 10px;
  }
  .thumb-btn {
    width: 68px; height: 68px; border-radius: 50%; overflow: hidden; flex-shrink: 0;
    border: 3px solid var(--crimson); position: relative; cursor: pointer; background: #eee;
  }
  .thumb-btn.square { border-radius: 12px; }
  .thumb-btn img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .thumb-btn span {
    position: absolute; inset: 0; background: rgba(20, 28, 48, 0.48); color: #fff;
    font-size: 10px; font-weight: 700; display: flex; align-items: center; justify-content: center;
    opacity: 0; transition: opacity 0.15s;
  }
  .thumb-btn:hover span, .thumb-btn:active span { opacity: 1; }
  .gift-preview-badge {
    width: 44px; height: 44px; object-fit: contain; flex-shrink: 0;
    filter: drop-shadow(0 3px 6px rgba(0,0,0,0.16));
  }
  .editor-footer {
    position: fixed; bottom: 0; left: 0; right: 0; z-index: 45;
    background: rgba(250, 247, 241, 0.95); backdrop-filter: blur(12px);
    border-top: 1px solid var(--paper-border); padding: 12px 16px;
    display: flex; justify-content: space-between; align-items: center; gap: 10px;
  }

  /* =============================================================
     FULLSCREEN WATERCOLOR STORYBOOK STAGE (EXACT REFERENCE AESTHETIC)
     ============================================================= */
  .stage {
    position: fixed; inset: 0; z-index: 100; overflow: hidden;
    display: flex; flex-direction: column; align-items: center; justify-content: space-between;
    user-select: none; touch-action: manipulation;
    background: #1b284c;
    perspective: 1100px;
  }

  .bg-night-img, .bg-day-img {
    position: absolute; inset: -3%; width: 106%; height: 106%;
    object-fit: cover; pointer-events: none;
    transition: opacity 1.7s cubic-bezier(0.22, 1, 0.36, 1), transform 2s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .bg-night-img { z-index: 1; opacity: 1; }
  .bg-day-img { z-index: 2; opacity: 0; transform: scale(1.05); }
  .stage.lit .bg-night-img { opacity: 0; }
  .stage.lit .bg-day-img { opacity: 1; transform: scale(1); }

  #snowFxCanvas { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 14; }

  .stage-topbar {
    position: relative; z-index: 35; width: 100%; max-width: 460px;
    padding: 12px 16px 0; display: flex; justify-content: space-between; align-items: center; gap: 6px;
  }
  .icon-btn {
    border: none; border-radius: 999px; height: 34px; padding: 0 11px;
    background: rgba(255, 255, 255, 0.16); color: #fff;
    border: 1px solid rgba(255, 255, 255, 0.28);
    backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
    font-size: 12px; font-weight: 600; cursor: pointer;
    display: inline-flex; align-items: center; gap: 5px;
    transition: all 0.3s ease;
  }
  .stage.lit .icon-btn {
    background: rgba(255, 255, 255, 0.72); color: var(--slate);
    border-color: rgba(38, 53, 82, 0.16);
    box-shadow: 0 3px 10px rgba(24, 34, 60, 0.08);
  }

  /* =============================================================
     NIGHT INTRO OVERLAY
     ============================================================= */
  .night-intro {
    position: absolute; inset: 0; z-index: 25;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    padding: 0 24px 54px; text-align: center;
    transition: opacity 0.95s cubic-bezier(0.22, 1, 0.36, 1), transform 0.95s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .stage.lit .night-intro { opacity: 0; pointer-events: none; transform: scale(1.06) translateY(-10px); }

  .intro-star-wrap {
    position: relative; width: 138px; height: 138px;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; margin-bottom: 18px; border: none; background: transparent;
  }
  .intro-star-rays {
    position: absolute; inset: -44px; pointer-events: none;
    background: radial-gradient(circle, rgba(255, 240, 190, 0.45) 0%, rgba(255, 232, 160, 0.14) 42%, transparent 72%);
    animation: starGlowBreath 2.6s ease-in-out infinite;
  }
  @keyframes starGlowBreath {
    0%, 100% { transform: scale(0.95); opacity: 0.78; }
    50% { transform: scale(1.16); opacity: 1; }
  }
  /* UPRIGHT STRAIGHT STAR — NO CROOKED ROTATION! */
  .intro-star-img {
    width: 112px; height: 112px; object-fit: contain; position: relative; z-index: 2;
    filter: drop-shadow(0 0 20px rgba(255, 224, 130, 0.85));
    animation: starUprightPulse 2.4s ease-in-out infinite;
  }
  @keyframes starUprightPulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.09); }
  }
  .curved-arrow {
    position: absolute; top: 10px; right: -48px; width: 64px; height: 54px; pointer-events: none;
    animation: arrowBob 1.8s ease-in-out infinite;
  }
  @keyframes arrowBob {
    0%, 100% { transform: translate(0, 0); }
    50% { transform: translate(-4px, 3px); }
  }
  .intro-top-line {
    font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 22px; font-weight: 500;
    color: rgba(255, 250, 242, 0.94); margin: 0 0 8px;
    text-shadow: 0 2px 12px rgba(10, 18, 42, 0.55);
  }
  .intro-couple {
    font-family: 'Playfair Display', 'Cormorant Garamond', serif; font-size: 46px; font-weight: 700;
    color: #fffdf8; margin: 0; line-height: 1.05;
    display: flex; align-items: center; justify-content: center; gap: 12px; flex-wrap: wrap;
    text-shadow: 0 3px 18px rgba(10, 18, 42, 0.55);
  }
  .painted-heart {
    display: inline-block; width: 32px; height: 30px;
    filter: drop-shadow(0 3px 8px rgba(160, 30, 48, 0.45));
    animation: heartBeat 2.2s ease-in-out infinite;
  }
  @keyframes heartBeat {
    0%, 100% { transform: scale(1); }
    15% { transform: scale(1.14); }
    30% { transform: scale(1); }
  }
  .intro-edition {
    font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 23px; font-weight: 600;
    color: #f4d8dd; margin: 12px 0 6px; letter-spacing: 0.2px;
    text-shadow: 0 2px 10px rgba(10, 18, 42, 0.45);
  }
  .intro-signature {
    font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 19px;
    color: rgba(255, 245, 238, 0.88); margin: 4px 0 0; padding-left: 72px;
  }
  .intro-tap-cue {
    margin-top: 26px; font-size: 12px; font-weight: 600; letter-spacing: 1px; text-transform: uppercase;
    color: rgba(255, 244, 214, 0.85);
    background: rgba(255, 255, 255, 0.13); border: 1px solid rgba(255, 244, 214, 0.3);
    padding: 8px 18px; border-radius: 999px; backdrop-filter: blur(6px);
  }

  /* =============================================================
     DAY TREE STAGE (MATCHING watermarked_img_11449865549382386961.jpg)
     ============================================================= */
  .day-header {
    position: relative; z-index: 22; text-align: center; padding: 2px 16px 0;
    opacity: 0; transform: translateY(-12px); pointer-events: none;
    transition: opacity 1.1s cubic-bezier(0.22, 1, 0.36, 1) 0.45s, transform 1.1s cubic-bezier(0.22, 1, 0.36, 1) 0.45s;
  }
  .stage.lit .day-header { opacity: 1; transform: translateY(0); pointer-events: auto; }
  .day-title {
    font-family: 'Playfair Display', 'Cormorant Garamond', serif; font-style: italic;
    font-size: 36px; font-weight: 700;
    color: #253452; margin: 0; line-height: 1.05;
    display: flex; align-items: center; justify-content: center; gap: 10px;
    text-shadow: 0 1px 12px rgba(255, 255, 255, 0.75);
  }
  .day-sub {
    font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 19px; font-weight: 600;
    color: #364563; margin: 4px 0 0;
    text-shadow: 0 1px 8px rgba(255, 255, 255, 0.75);
  }

  .tree-world {
    position: relative; z-index: 12; width: 100%; max-width: 440px; flex: 1;
    display: flex; flex-direction: column; align-items: center; justify-content: flex-end;
    padding-bottom: 16px;
    opacity: 0; transform: translateY(54px) scale(0.92); pointer-events: none;
    transition: opacity 1.4s cubic-bezier(0.22, 1, 0.36, 1) 0.2s, transform 1.5s cubic-bezier(0.22, 1, 0.36, 1) 0.2s;
    transform-style: preserve-3d;
  }
  .stage.lit .tree-world { opacity: 1; transform: translateY(0) scale(1); pointer-events: auto; }

  .tree-box {
    position: relative; width: min(92vw, 392px); aspect-ratio: 680 / 820;
    display: flex; align-items: center; justify-content: center;
    transform-style: preserve-3d;
    transition: transform 0.2s ease-out;
  }
  .tree-art-img {
    width: 100%; height: 100%; object-fit: contain; pointer-events: none;
    filter: drop-shadow(0 16px 22px rgba(24, 38, 30, 0.22));
  }

  .fairy-lights-svg {
    position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; z-index: 5;
  }
  .fl-a { animation: flTwinkleA 2.2s ease-in-out infinite; }
  .fl-b { animation: flTwinkleB 2.9s ease-in-out infinite; }
  @keyframes flTwinkleA { 0%, 100% { opacity: 0.98; } 50% { opacity: 0.42; } }
  @keyframes flTwinkleB { 0%, 100% { opacity: 0.45; } 50% { opacity: 1; } }

  /* UPRIGHT STRAIGHT STAR ON TOP OF TREE (centered cleanly at top!) */
  .tree-top-star {
    position: absolute; top: -5.5%; left: 50%; transform: translateX(-50%) translateZ(24px);
    width: 21%; aspect-ratio: 1; border: none; background: transparent; padding: 0;
    cursor: pointer; z-index: 20;
    display: flex; align-items: center; justify-content: center;
    animation: treeStarPulse 2.6s ease-in-out infinite;
  }
  @keyframes treeStarPulse {
    0%, 100% { transform: translateX(-50%) translateZ(24px) scale(1); }
    50% { transform: translateX(-50%) translateZ(24px) scale(1.08); }
  }
  .tree-top-star-rays {
    position: absolute; inset: -35%; pointer-events: none;
    background: radial-gradient(circle, rgba(255, 245, 204, 0.65) 0%, rgba(255, 232, 160, 0.18) 45%, transparent 72%);
  }
  .tree-top-star img {
    width: 100%; height: 100%; object-fit: contain; position: relative; z-index: 2;
    filter: drop-shadow(0 0 14px rgba(255, 224, 130, 0.9));
  }

  /* Bauble / Photo Ornament Nodes on Tree */
  .bauble-node {
    position: absolute; width: 12.2%; aspect-ratio: 1 / 1.15;
    transform: translate(-50%, -50%) translateZ(22px);
    border: none; background: transparent; padding: 0; cursor: pointer; z-index: 16;
    transition: transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  .bauble-node:hover { transform: translate(-50%, -50%) translateZ(38px) scale(1.18); z-index: 24; }
  .bauble-node.unseen { animation: baubleSwing 3.4s ease-in-out infinite; transform-origin: top center; }
  @keyframes baubleSwing {
    0%, 100% { transform: translate(-50%, -50%) translateZ(22px) rotate(-2.2deg); }
    50% { transform: translate(-50%, -50%) translateZ(22px) rotate(2.2deg); }
  }
  .bauble-paint-img {
    width: 100%; height: 100%; object-fit: contain; display: block;
    filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.32));
  }
  .bauble-photo-wrap {
    position: relative; width: 100%; aspect-ratio: 1; margin-top: 12%;
    border-radius: 50%; border: 2px solid #fff;
    box-shadow: 0 5px 12px rgba(0,0,0,0.34), 0 0 0 1.5px rgba(201, 150, 59, 0.8);
    overflow: hidden; background: #fff;
  }
  .bauble-photo-wrap::after {
    content: ''; position: absolute; inset: 0; border-radius: 50%; pointer-events: none;
    background: radial-gradient(circle at 28% 24%, rgba(255,255,255,0.6) 0%, transparent 45%);
  }
  .bauble-photo-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .bauble-gold-cap {
    position: absolute; top: 2%; left: 50%; transform: translateX(-50%);
    width: 24%; height: 11%; border-radius: 3px 3px 1px 1px;
    background: linear-gradient(90deg, #b58024, #f9e3a4, #b58024);
  }

  /* Grounded Gift Boxes Row at Tree Base (supports 0, 1, 2, 3, 4+ gifts dynamically!) */
  .gifts-base {
    position: relative; z-index: 18; display: flex; align-items: flex-end; justify-content: center;
    flex-wrap: nowrap; gap: 0px; margin-top: -13.5%; width: min(92vw, 355px);
    transform: translateZ(30px);
  }
  .gift-btn {
    border: none; background: transparent; padding: 0; cursor: pointer;
    transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
    position: relative; flex: 1 1 0; max-width: 108px; min-width: 56px;
  }
  .gift-btn img { width: 100%; height: auto; display: block; filter: drop-shadow(0 8px 12px rgba(34, 46, 68, 0.26)); }
  .gift-btn:hover { transform: translateY(-6px) scale(1.07); z-index: 25; }
  .gift-btn.unseen { animation: giftGentleHop 2.8s ease-in-out infinite; }
  @keyframes giftGentleHop {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-4px); }
  }

  /* =============================================================
     FLUID MODALS (MILKY PARCHMENT & DARK BACKDROPS)
     ============================================================= */
  .milky-modal {
    position: fixed; inset: 0; z-index: 140;
    background: rgba(246, 243, 238, 0.89); backdrop-filter: blur(9px); -webkit-backdrop-filter: blur(9px);
    display: flex; align-items: center; justify-content: center; padding: 18px;
    overflow-y: auto; perspective: 1200px;
    animation: smoothFadeIn 0.34s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .dark-modal {
    position: fixed; inset: 0; z-index: 150;
    background: rgba(22, 28, 44, 0.74); backdrop-filter: blur(9px); -webkit-backdrop-filter: blur(9px);
    display: flex; align-items: center; justify-content: center; padding: 18px;
    perspective: 1200px; animation: smoothFadeIn 0.34s cubic-bezier(0.22, 1, 0.36, 1);
  }
  @keyframes smoothFadeIn { from { opacity: 0; } to { opacity: 1; } }

  .close-circle {
    position: fixed; top: 16px; right: 16px; z-index: 180;
    width: 38px; height: 38px; border-radius: 50%;
    background: rgba(255, 255, 255, 0.94); border: 1px solid var(--paper-border);
    color: var(--ink); font-size: 16px; cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.1);
    transition: transform 0.2s ease;
  }
  .close-circle:hover { transform: scale(1.08); }

  /* STAR COUNTER + POSTAL ENVELOPE */
  .star-screen {
    width: 100%; max-width: 390px; text-align: center; padding: 18px 8px 28px;
    animation: riseSoft 0.48s cubic-bezier(0.22, 1, 0.36, 1);
  }
  @keyframes riseSoft {
    from { opacity: 0; transform: translateY(22px) scale(0.97); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }
  .star-counter-top { width: 106px; height: 106px; object-fit: contain; margin: 0 auto 8px; filter: drop-shadow(0 4px 16px rgba(215, 168, 72, 0.4)); }
  .star-shine-lbl { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 20px; color: #7e746d; margin: 0 0 10px; }
  .editorial-counter {
    display: grid; grid-template-columns: 1fr 1fr 1fr; align-items: center;
    max-width: 310px; margin: 0 auto 12px;
  }
  .editorial-counter > div { position: relative; padding: 2px 6px; }
  .editorial-counter > div + div::before {
    content: ''; position: absolute; left: 0; top: 14%; bottom: 14%; width: 1px; background: #dad2c7;
  }
  .ec-num { font-family: 'Cormorant Garamond', serif; font-size: 56px; font-weight: 400; color: #73767d; line-height: 0.95; }
  .ec-lbl { font-size: 10px; letter-spacing: 2px; color: #b56873; font-weight: 600; margin-top: 6px; }
  .ec-clock-row {
    display: flex; align-items: center; justify-content: center; gap: 10px;
    font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 17px; color: #8c827a;
    margin-bottom: 4px;
  }
  .ec-clock-row::before, .ec-clock-row::after { content: ''; width: 22px; height: 1px; background: #d5cdc1; }
  .ec-clock-val { font-family: 'Plus Jakarta Sans', sans-serif; font-style: normal; font-size: 14px; font-weight: 600; letter-spacing: 1.4px; color: #a75c67; }
  .ec-since { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 15px; color: #998f86; margin: 0 0 22px; }
  .ec-letter-cta { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 21px; color: #b45e6a; margin: 0 0 18px; }

  .postal-envelope {
    position: relative; width: 100%; max-width: 334px; aspect-ratio: 1.56 / 1;
    margin: 0 auto; cursor: pointer;
    background: repeating-linear-gradient(
      -45deg,
      #a8323c 0px, #a8323c 8px,
      #f6f0e4 8px, #f6f0e4 15px,
      #346848 15px, #346848 23px,
      #f6f0e4 23px, #f6f0e4 30px
    );
    padding: 7px; border-radius: 5px;
    box-shadow: 0 14px 32px rgba(56, 44, 34, 0.2);
    transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .postal-envelope:hover { transform: translateY(-4px) rotate(-1deg) scale(1.02); }
  .postal-inner {
    width: 100%; height: 100%; background: #f2eadc;
    background-image: radial-gradient(rgba(140,120,96,0.08) 1px, transparent 0);
    background-size: 8px 8px;
    position: relative; overflow: hidden;
  }
  .twine-h {
    position: absolute; left: 0; right: 0; top: 47%; height: 3px;
    background: repeating-linear-gradient(90deg, #a82834 0 6px, #f7f1e8 6px 10px);
    box-shadow: 0 1px 3px rgba(0,0,0,0.16);
  }
  .twine-v {
    position: absolute; top: 0; bottom: 0; left: 65%; width: 3px;
    background: repeating-linear-gradient(0deg, #a82834 0 6px, #f7f1e8 6px 10px);
    box-shadow: 1px 0 3px rgba(0,0,0,0.16);
  }
  .twine-knot {
    position: absolute; top: 47%; left: 65%; transform: translate(-50%, -50%);
    width: 14px; height: 14px; border-radius: 50%; background: #a82834;
    box-shadow: 0 2px 5px rgba(0,0,0,0.25);
  }
  .postmark {
    position: absolute; top: 14%; left: 40%; width: 54px; height: 54px;
    border-radius: 50%; border: 1.5px solid rgba(110, 96, 86, 0.55);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    font-size: 6.5px; letter-spacing: 0.6px; color: rgba(100, 88, 78, 0.72); font-weight: 700;
    transform: rotate(-10deg);
  }
  .photo-stamp {
    position: absolute; top: 12%; right: 7%; width: 48px; height: 56px;
    background: #fff; padding: 4px;
    box-shadow: 0 2px 6px rgba(0,0,0,0.16);
    border: 2px dotted #dfd5c6;
  }
  .photo-stamp img { width: 100%; height: 100%; object-fit: cover; display: block; }
  .postal-address { position: absolute; bottom: 11%; left: 9%; text-align: left; }
  .postal-to { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 15px; color: #72645a; }
  .postal-name { font-family: 'Caveat', cursive; font-size: 34px; font-weight: 700; color: #2b2430; line-height: 0.9; margin-left: 4px; }
  .postal-from { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 13.5px; color: #72645a; margin-top: 3px; }
  .holly-corner { position: absolute; top: -11px; left: -10px; z-index: 6; font-size: 28px; filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2)); }

  /* LETTER PARCHMENT */
  .letter-paper {
    background: #faf6ef; width: 100%; max-width: 410px; max-height: 88vh; overflow-y: auto;
    border-radius: 6px; padding: 12px; position: relative;
    box-shadow: 0 22px 58px rgba(42, 34, 28, 0.22);
    animation: riseSoft 0.48s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .letter-frame { border: 1px solid #dfd5c5; padding: 0 22px 30px; position: relative; }
  .letter-garland-img { width: 108%; margin-left: -4%; margin-top: -6px; display: block; pointer-events: none; }
  .letter-date { text-align: right; font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 14.5px; color: #b25c68; margin: 2px 0 8px; }
  .letter-salutation { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 30px; font-weight: 600; color: var(--ink); text-align: left; margin: 0 0 12px; }
  .letter-prose { text-align: left; font-family: 'Cormorant Garamond', serif; font-size: 20px; line-height: 1.62; color: #362f2a; }
  .letter-prose p { margin: 0 0 14px; }
  .letter-prose p:first-of-type::first-letter {
    float: left; font-family: 'Playfair Display', serif; font-size: 56px; line-height: 0.84;
    padding-right: 9px; padding-top: 4px; color: var(--crimson); font-weight: 600;
  }
  .letter-polaroid {
    background: #fff; padding: 10px 10px 26px; margin: 18px auto; max-width: 268px;
    box-shadow: 0 10px 26px rgba(34, 28, 22, 0.14); text-align: center;
    transform: rotate(-1.4deg);
  }
  .letter-polaroid.right { transform: rotate(1.5deg); }
  .letter-polaroid img { width: 100%; aspect-ratio: 1 / 1; object-fit: cover; display: block; }
  .letter-polaroid figcaption { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 16px; color: #964954; margin-top: 10px; }
  .letter-sign { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 23px; color: var(--crimson); text-align: right; margin-top: 20px; }

  /* BAUBLE 3D REVEAL & PHOTO CAROUSEL */
  .bauble-reveal-stage { width: 100%; max-width: 375px; text-align: center; position: relative; }
  .bauble-zoom-anim {
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    animation: baubleSwingZoom 0.65s cubic-bezier(0.22, 1, 0.36, 1);
  }
  @keyframes baubleSwingZoom {
    0% { opacity: 0; transform: scale(0.35) rotate(-18deg); }
    65% { opacity: 1; transform: scale(1.06) rotate(5deg); }
    100% { opacity: 1; transform: scale(1) rotate(0deg); }
  }
  .photo-reveal-card {
    background: #faf6ef; border: 1px solid var(--paper-border); border-radius: 18px;
    padding: 16px 16px 18px; box-shadow: 0 24px 56px rgba(34, 28, 24, 0.22);
    animation: cardFlip3d 0.56s cubic-bezier(0.22, 1, 0.36, 1);
  }
  @keyframes cardFlip3d {
    0% { opacity: 0; transform: scale(0.72) rotateY(-92deg); }
    100% { opacity: 1; transform: scale(1) rotateY(0deg); }
  }
  .photo-reveal-frame {
    background: #fff; padding: 9px 9px 12px; border-radius: 10px;
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08); margin-bottom: 14px;
  }
  .photo-reveal-frame img { width: 100%; aspect-ratio: 4 / 4.2; object-fit: cover; border-radius: 6px; display: block; }
  .photo-reveal-title { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 30px; font-weight: 700; color: var(--crimson); margin: 0 0 6px; }
  .photo-reveal-caption { font-family: 'Cormorant Garamond', serif; font-size: 18px; line-height: 1.45; color: #3d3530; margin: 0 0 16px; }
  .carousel-controls { display: flex; align-items: center; justify-content: space-between; gap: 10px; }

  /* GIFT ENVELOPE -> VALE-PRESENTE TICKET */
  .wax-envelope-wrap {
    width: 100%; max-width: 340px; cursor: pointer; text-align: center;
    animation: riseSoft 0.44s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .wax-envelope-box {
    position: relative; width: 100%; aspect-ratio: 1.52 / 1;
    background: linear-gradient(180deg, #ede5d8 0%, #e4dac9 100%);
    border-radius: 8px; box-shadow: 0 18px 42px rgba(42, 34, 28, 0.2);
    overflow: hidden; display: flex; flex-direction: column; align-items: center; justify-content: flex-end;
    padding-bottom: 22px;
    transition: transform 0.24s ease;
  }
  .wax-envelope-wrap:hover .wax-envelope-box { transform: translateY(-3px) scale(1.02); }
  .wax-envelope-flap {
    position: absolute; top: 0; left: 0; right: 0; height: 58%;
    background: linear-gradient(180deg, #f3ece0 0%, #e7decb 100%);
    clip-path: polygon(0 0, 100% 0, 50% 100%);
    box-shadow: 0 4px 10px rgba(0,0,0,0.08);
  }
  .wax-seal-star {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    width: 48px; height: 48px; border-radius: 50%;
    background: radial-gradient(circle at 32% 28%, #ba2c38, #78151e);
    color: #fff5e6; display: flex; align-items: center; justify-content: center;
    font-size: 20px; box-shadow: 0 5px 14px rgba(120, 21, 30, 0.42);
    z-index: 5;
  }
  .wax-to-text { position: relative; z-index: 4; font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 22px; color: #362e29; }

  .vale-ticket {
    width: 100%; max-width: 356px; position: relative;
    background: #faf6ef; border-radius: 14px;
    padding: 12px 12px 0;
    box-shadow: 0 24px 58px rgba(42, 34, 28, 0.24);
    animation: riseSoft 0.48s cubic-bezier(0.22, 1, 0.36, 1);
  }
  .vale-inner { border: 1px solid #dfd3c0; border-bottom: none; padding: 18px 18px 16px; text-align: center; }
  .vale-year {
    font-size: 10.5px; letter-spacing: 2px; font-weight: 700; color: #b56873;
    display: flex; align-items: center; justify-content: center; gap: 8px; margin-bottom: 4px;
  }
  .vale-big-word {
    font-family: 'Playfair Display', 'Cormorant Garamond', serif; font-style: italic;
    font-size: 52px; font-weight: 600; color: var(--crimson); line-height: 1; margin: 0 0 8px;
  }
  .vale-intro-sub { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 16px; color: #8c7f74; margin: 0 0 12px; }
  .vale-photo-box {
    background: #fff; padding: 6px; border: 1px solid #e6dccb;
    width: 100%; max-width: 245px; margin: 0 auto 14px;
    box-shadow: 0 5px 14px rgba(0,0,0,0.06);
  }
  .vale-photo-box img { width: 100%; aspect-ratio: 16 / 10.5; object-fit: cover; display: block; }
  .vale-item-title { font-family: 'Cormorant Garamond', serif; font-size: 27px; font-weight: 700; color: var(--ink); margin: 0 0 6px; }
  .vale-item-desc { font-family: 'Cormorant Garamond', serif; font-size: 17px; color: #544a43; line-height: 1.4; margin: 0 0 18px; }
  .vale-sign-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; font-size: 10px; letter-spacing: 1.4px; color: #8c7f74; text-align: left; }
  .vale-sign-val { border-bottom: 1px solid #d7cbb8; padding-bottom: 3px; display: flex; align-items: baseline; gap: 6px; }
  .vale-sign-val strong { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 20px; font-weight: 600; color: var(--ink); letter-spacing: 0; }
  .vale-ribbon-footer {
    margin: 14px -12px 0; background: linear-gradient(135deg, #8e1e28, #a82934);
    color: #fff4e8; padding: 12px 20px; border-radius: 0 0 14px 14px;
    display: flex; align-items: center; justify-content: space-between;
    font-size: 10.5px; letter-spacing: 1.8px; font-weight: 700;
  }

  /* FINALE CARD WITH WREATH */
  .finale-wrap { width: 100%; max-width: 360px; text-align: center; padding-top: 44px; animation: riseSoft 0.5s ease; }
  .finale-card { background: #faf6ef; border-radius: 8px; padding: 12px; position: relative; box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45); }
  .finale-inner { border: 1px solid #ded2be; padding: 66px 22px 28px; position: relative; }
  .finale-wreath-wrap { position: absolute; top: -64px; left: 50%; transform: translateX(-50%); width: 132px; height: 132px; display: flex; align-items: center; justify-content: center; }
  .finale-wreath-img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; z-index: 3; }
  .finale-star-inside { width: 52px; height: 52px; object-fit: contain; position: relative; z-index: 2; }
  .finale-kicker { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 16.5px; color: #a9525e; margin: 0 0 8px; }
  .finale-title { font-family: 'Playfair Display', 'Cormorant Garamond', serif; font-size: 32px; font-weight: 600; color: var(--ink); margin: 0 0 14px; }
  .finale-text { font-family: 'Cormorant Garamond', serif; font-size: 20px; line-height: 1.5; color: #433b35; margin: 0 0 18px; }
  .finale-sign { font-family: 'Cormorant Garamond', serif; font-style: italic; font-size: 18px; color: #8c7f74; margin: 0; }
  .finale-back-btn {
    margin-top: 22px; background: #fff; color: var(--ink); border: none; border-radius: 999px;
    padding: 12px 28px; font-size: 14px; font-weight: 600; cursor: pointer;
    box-shadow: 0 10px 26px rgba(0, 0, 0, 0.25);
  }

  /* SHARE MODAL */
  .share-sheet {
    background: #fff; border-radius: 22px; width: 100%; max-width: 440px;
    padding: 22px 18px; position: relative; max-height: 90vh; overflow-y: auto;
    box-shadow: 0 24px 60px rgba(0,0,0,0.45);
  }
  .wa-preview {
    background: #e7ffdb; border-radius: 14px; padding: 12px; margin: 12px 0;
    border-left: 4px solid #25d366; font-size: 13px; color: #111b21; line-height: 1.45;
  }
</style>
</head>
<body>

<div id="app"></div>

<input type="file" id="globalSinglePhotoInput" accept="image/*" style="display:none" />
<input type="file" id="globalMultiPhotoInput" accept="image/*" multiple style="display:none" />
<input type="file" id="globalBackupInput" accept=".json,application/json" style="display:none" />
<input type="file" id="globalAudioInput" accept="audio/*" style="display:none" />

<script>
// =========================================================================
// PYTHON-PAINTED WATERCOLOR ART ASSETS (EMBEDDED HIGH-RES WEBP/JPEG)
// =========================================================================
const ASSETS = {"nightSky": "data:image/jpeg;base64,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", "dayLandscape": "data:image/jpeg;base64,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", "tree": "data:image/webp;base64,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", "star": "data:image/webp;base64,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", "garland": "data:image/webp;base64,UklGRvBFAABXRUJQVlA4WAoAAAAQAAAAVwIAbQAAQUxQSP8fAAABDMeNJClSpP9mDy0cfCNiAvRU93c/lKSbIaRcXGVaiYssy7S1aGuXjiE0BM2E0qR0rkwQSpV1a2hTOTEvpVRZl92CbEZJpawbHWZeC5sROp6hmjW0TaWGKt1stxsXN0sl9B+aeJmnh1nbP7dtZKlIUJqwG5ogQam3MgmIZPvsOliW3fuJF9dqOczWQTBE6eRjkwRE20tTAliccAEnp1uo+v1/VeikTouIgAXbVtXGmGCtQYT7PPdC+21b2jZHjSSlGkXMDTADTbU586jRbp+u9977vbK9hInVwHg/ggI0bQ4cVVlQQI93CJQIwTqppYiqP///z6QKolkXEbBgWwkbYTYRNcYKIoJNZ3+3fnL1Uuo75Ah+x9h6nab6jnjU/FXzu8U2S+Pwu+CBaoaDzzvqO8Wmq9wefPc7itPFLA6+U2ybjT0YBMt7jIukxPJKl2l44xeCAHNQZjf3lyJtTCQkZkZvEQffJSzbAASvtqyfoTqfD0x/Kxejq6/kaKOr2fGtG7xQwrJ1boFc1pEgni3SOOo0lRSa5tVsQ01WaMCP8jQx7b+5r+9ETstWBks9osK01FWBvrhS7c8HUa8XDU+GpqZc1vxWFQzIkZuOk734uKOW93JpVlS6PGX97npSyuUdCeKFNcigw6NO0PuXxdy8iqvCfC9icvJW5TGKWSmOKl+bjNNZfiNXoqQJstZV/oxtX69Ua3UvkHhkidKifTyrgJvh8iRJZzmwt7Yvj7gV1LLHTcAmbrjfiqhXVHp9fUoLSsSKJVY3HEltQ1pU/vrW1jcbrSYgzfI1dmwnY1AcG7w8uzf5sCAGCXmrUcv7gY+bEMjd3zTcOMUOKRMUIpN75gzhBVhmdUtFw1Ws59Zq9dbub3ZjOi5dY4fqpn8z3jsAeYeXZ/eXYuPcWqyyQeA8go+mlgJDqsfypVokNAkvwFKrGwxjR8cCegUePC1dY4fa3fzl7Z29/sFZKbQE63/WrZsy7SgsRl5YilLkqBl2bkDuR7wAS6xuSqYeFRHEswc3oq+eKfYPD3rNrYtfb0qq/9lFX/fMOLqOND+DxXoHh6EjIN1JFGDJ1e3cvEZOgIttdWOFh5T4nshWRrPZ9KDfvhXYCfajYVwMesTPELHpbBoWhEZ3GQVYOnXrjYV1htuejpHWvnseBzdSeEiiruBVrudrEUSRwwPVD6382dNBnLORElKCDqgWiz9N4GR0um90DQEhFnfdljjfPJgcHHcaAgCyQBBxjEzNnluRBD5wpFjM7iHnAaCuALqeLbq9yQyGieqjYDLEm+G40GxwxmGzQR9LbBRhLILxrc1rmLl2xlRo1Lewf8oE/wbcqDyfjQQA1OyYG0SDz5Ft7zxAm0YyhIIAjEjfg85fzO4hdqDs1nuVC9DV9UIdZjPTRG3PdRuA7HOm37ZoGv3WrfFUHyGBC+nutH34OHaib13/VHWeo+AXrnnFAKC+IXTTgvxVT9EPHwcM2/k8bMi+zy3gzled01IGL0g9jd6sWq8RdA0A6Im8iGYYRj6OIovsO5g+iRFNU0J7CPYxQilR58k6US+OY/wtHBpQvdkaxuFykSZRf1xoBgBBxEiv51FDwWmNoOIuz2C0zkdhU/b9Dt35YrFpKUaqB6Hlankg6gmjF4u8QHgfAD9C2by8+P3b6+lhNisqN9MjmmZGxoEPQQE27Oxu1GpYFUOkwDjK0MCCBXGTO6Nd2CiVCt0xAvRQQEX+gFGVo2RFLmiVLwVOw5ua9dvfFnCbsl3QPR7uJuO0IAcNW88sHY0/HI/Tat3TgB9hbF5OD8+vi6Np6eNcaW3diFY3bQT9OEaCbH529CSOmLkj5Bn7OwwNLDQQHCQtNXzki7n9wYtSi9lz05Wz7Gi5rgUYEckKrVidtBU3xl3mSrB/Ys3zxbD6bHS+OFzks3Q8uXdWVKgFu7tzU09V5It0PI71WQhGETjYo3pu1B6WN6ts2rQqmzc740MQY5zq0Hte/eeeYlpXhJt2oGtgYX3XiKnHS8NWwxCwzBh6PYsaW71w99Wyqul/ac1RD26M5zMeODBm1EpEElK6PZkzWn80X4Ixuzg7+uyNBvsqO8oLUw+Ip7yGnHgRJCaB9lYsP6xdc3akJhpJCDthP24/DRp1pe/7D6vGQKZaV+BtwI++oL5rJJ2ZdeUkApI9EsDh6oIx5C+tIXvr8W/f6roAt2wVgtWEeq/XDh9L9V6v17opCezIS9n2ZAejWaqRMPylDDsuiwcTU4+VmxpL5ke8RiNKA9fN2sPtXG67palyHhHrq0lUgg/x0HEfVK5HpF4ebhK2jevxLJ6aFLiYKeosxPIsG9vDFHoeqhdWWGgfoy3Z2tr5+KIER4sKxICrNp8NA6XI9mxW0LiUss6vaYkPqVWIQg7ZdzD37cnWG3ta8i7UmtoSpJ4g0IEdkS//stHw9Ku76Vz89u1utyub39iqSTwGms4ETbPe+vrzXz2XuLWuEPNw2ey8kUs2uA1PXZrbF8uz7O2OzchhJ+ITOMIfRlOflcYiPlrkLvuPozbr5dEeSbCzUYQothxDglMCAga6U7MV3VctZpAvRcx9e7KFOVm5sB1v3pT1kE3N2OHg0e9fhWYvN7r6737/3oef/uPo6B+POi987YUWEeOCQk8PXc6sO49Y7X712WyywWF4ItPMXL6KK9EGOnJSI4bhdjl1MMjMOxtGx4MoGhfa7GSfjTJO2NpJDMfQmG+rIXDg7mBfKbVXL2ZIa/scJB7ip3e4v95BIWxDazBOF97xi41TG/QN+HHy/hA8TtZulINHs8+PHp+cRuHoH91Xf9WU5rHZpB9AYzhio6uKBdG6X8FRsdyQfiVxez3RRlKkDcTw5EOj2Yu1wYsq9fL+lIKKCbwHgSWIIPbZBK4mn40yDiR2FhVNfAIQYSObL+4OxiAM68UNIXRr+1zgmSOvCDq9Ae6v44SAxKQI7xwfjD8ELVvnRX/khyl4XDyF3P7b0SlIOQWR2e2Gh8b4eExmrx7F40aGf/nzuwfjqNVoEFqyGrv2vDcYDdvffCph8aBnbaRtCFQ0Oz1Sr5ZUHFgL8GtdTA5ohklRaRvHRaI4ufJBQTyUspYvazmjWs6EzZLD5WfOtdRYP0qOU6y0jLe/8hvkTAPZtgOwN5rl0jLCzBkmJV6I8M6OuTLPfT/+Yl+eG/9xvcY3Xjs8JcLJJ39+V4KYGXSiacmP8uOB1RuM/vu//+3dy0TynKGf7BmbmxZ2P9uH0iGTqNTWaGGN8KNH+4GFLWZzWS8KLfZM469HtQ169GVOuNZAaaKbsBPNWe17KGVSE9fzD7rIYiKwe7bU1mE8bPu+HzQ96Z/+Sud11U9bK3/TjXXGdxXPtRJwhvWaSmuLz17enZb+XA50Neghq2sApmF050cfnVBwevxptw8UQkunut/bAzQYtF1kzF0+PR0EDllvsh6stolpZ/4FpFVequ8ppYZtWb68kd0ucagE1rp93SkyZxq23v/787yy6nYH0A8rBYHM5JPmdwgAUt9OamwbEjEId0I0CkF63hqMkRB12X74u+jj1kh/FcpTSBD+LqNAynZ7GH8KoEd6AvA7SIm37J2vLkv/fhJ0tddD9BEbMFNfHJ/S4fHRZGYBAn0eiz8uPLpQfQFjrswsDsSxAyJg68EHu5+P0WmnkMvMzcQonwacyqvP+0PIGIOgfEWzCUrPuVR0rm9XbZ7Ki8PJWWnResgIWJkutezqjGZqTQi127L+RE20VlIWkafdwWhMheHuNzezUmu/A5HZAI6IvJSlLhcyEnJqjPAjO9G3nIkp8UbdTcZg8Pq/ZcOR1bUNmJ2cssLMBiBTPDa69/ph2I4pFSuGCB7gtgMqwLnH9xrfDfFpx6si1eDcXxOrddSXzuyrAaZ0TX6/9E3MKw1ke1WrzOJxNjlaros4sDbT4GQ/UJ2mO/uCAI56vhtGcc23MIhFsgajGvpwnWHKQs8cJ2q1Xq+ll8sSmI3+XBJsIawzzX9PQj2AixkeP/PrK3fDrZ1mp/MHdHjr0z9iPODYAR2AQluvN36AwRiu7jc0BsW4HyOf9UQjuJjz2SxfwRM2B2hvDLpfCN0ha7CbIlFqPe9DAhSkLCmXfV6cLVJD8hqI/+Xgi1dFVfNYGMQAG9R4j5VXEDmbzHFwsBEYq2u4FBOYSAAHmcEWmHeLDoUFEQ4+MB2HgQFfwWQLf9xgEcI+OW3s9XjGA6wJ67VEEYAh/Xu+3mFoNXmdQbUgEq78dW06A5ZZXuXm+9m98e7une93Fc4YcW840h6seRR5CLc0H96WwHpkGzgYn5UiCLkT5+vNpv7HZeUQRjzwnUaj1TUHPo4Dda5RNEjCPIcDkpUstmD0tUt06iYeQ74KVWJBadCLtRE7PUa7+mCH+beCkWJMO76ryVE0rOd0c9QnM7Le/uEsiXpRcno6+rDojBi9wdK0LPAaaGft2JYPius0VDVX0JBByFbNGgjA4i+MMGjHIzvcxocinqEYGIiES5vncED+apUtsCc8V2uyKV/1JwmFST8wmTYGzB2xuKuPSKzeIFa/GEeHMUXq9YxsqhE+1+ujDayWr6KGCpK8fLf+L8XqjS/rQ6P1bMQuDxvpxTi7rjMZQ9w6WWlxddwK07IuQ9dTcqP3MFp+3oSc12are62CLRwwtCQPGuZFnV5cBnwFZIHBrnw+78Cp2KThYWIhNPkbjwxAAk2uEhKLmnaUWcOry8WLsEH811Hus5Sz9bzXaBhaMlEY/95w8Qh7x1ZuF1cZPjosNI1Zp1GSexZO7EzPo1aca+MBbQYhuvCDe16jXrR3l+RhhU24lyVsafpyPFiGbGG6NDow20GlZdTwRENH00Ysg8ixExaWcxh7IzYgG0e5/0qyCnMAi7WOjd4Qj+5XIWBIi+fd4FaUliJsBFMMjPSrV/TnWvzcH5oa7Z8GqBTSTRJ7PXSnvsjDQseh0fvnuSHsQOgLpsfdgrQwYA75HPEa1gQSepu65dHaiL9EolSUj/oJmfO9cWyq9+dQ4QIelYPaxlHuv/K8PLpHxqw3CKKIKKsPY+jlvT1I6EAvDsJGWQnzxoLY/DorTE86HydwL7NkC8apMNxDDesi6nRZkSBCN3qRrxZpMs591JNqJny7I2vARtxrBiYU7CQUpu//flfS2ojLglpWHn1cpr3t6N5Se/b44FaIk9Sraz4ylrrCnTWbHpR8Jr3BaPazS21R1rsfjHJhvPPOCTABTfXm2rZjN8kxCzyaW6fF4A1nG60tsY1qv60Y0+W7v7vdCUP+MDAnR5N7Z/kVTdEzBRV+rzmkk41vbb30y1tDPgW9W6Y3TqfTxycMOHkctcf26b//4uD0cno3yyvtJYKKylvtdDCSCjTeooeHJEfKwKw32Hb/vAQTJt5NSxGc5rnKCP6qDvyYJ317gzIb9tNrUzH7mltA9upyPh7n+svYDJ1/FtY1Ij95ueZPKM3Av7jZGJJmAuNqXvj5S5JPQVn/zqOpUcpBPwx7n9EOpOPPemHYP4iyLCbv/+u7ipNjcbADHr/Xb6jYc6gdnKTkw4rhVC7i1PB4OhLmVHPEg377t7BnB5NcWz6D29BkZSWJVBhqsCcT/4tttMjUEz/85GTw+EpoWcPDcLOClL5xh6M+drSj6XGSMSid/05bMf7MVjXfeLFlQMFWeatrAKrfaZacwoUffE5FTz7/wYWCU2p2QJal20b++VGhJTmied2AFHU3MiMql8AYIzdsHwg3ZurWdjtUTUQo8weJ1nT/W7vjDKjSzgTuMkRiTVa4UCEW8c8GsE8Pp/ZiZhq0Pmhvd/pgYEA0yaw6aciq2hLAonro1d2GbhKUPGUxdHfqIdwNYdYNxCfxAu/uF6hslOIGzBkXOlPWnHs4mUwGLxedXEas5111jB8nx8qN7U85kNVXcUNZZn68x5T/5W6UlpQcEZSGoK/2gTvtZFPpUPYMehlU8yVrpSROaLjdkxgka5uI5dzFjE1NIAmtLSH+C6xwwYtuS+z3i/jCS8MsMKVuHS8qa3kBbxL8lgJ7/HG5E9mT7TCcOXXBSLfhMT4RKi2klOTuLQMhKzVZRJRf3YkoCBoOPYgNBzpurnlA5ME5N+x05AtwA41wPHUwias4OTmJ65gcKM8RwNSXyTml3ZHqc+ZiFeLayBe717ediQMQR7P7SszCcuUx2MzDRrNj8R6il0ne552kyeoJWZ/H29Pbn3VJnTIrnTsOv4RQwTDLcUqcswiQMy/vn/MuyjZatCeIFxDqsYud4dS9Qnv0lrZsRFvC6J5MB8pcYTifa2MmMRsyXBlCWtQ2EmdT2g1I21KJtP32IG54mSXjQtN1aUr9KZFnde7eiC3AFkAW2/9Pjv/16Uef/ut4cgDcFvoMtN5Nr8/Hd0AX41eshyxv/MU+YuBCITWcDPYffjot3TSaLyDuH7S6Y1fadBHWM6VFRoKcHWHzMs9Lpw88cO4XEHQRIR+bbJzEJ3L+DHE57ShogSHDN3biuF+ZhkrQ9ipPBz9H7KxMdw8grUu45VrwembVPiFzSfdSvSjBSVaDliy6aKkkxAD6zwgH5nOxmjR6ryubmy/KUFuGa/m2YjCcEnm7vUDRBSNVbyH8k87NCzc7mv+mmhPYd4D3A9DFt/Ynk8PoMdqdDha3FNGAIXCfDNo7btRbwy8gv9zhUdiw5rjkgNYuORiNCk1mcylQ/g7MLvyZaz8/RE4DSdiCyRF2Ir17gXRcfxkJrFpe5c/cm2qfrOyMVzZpGp4QSSLJSiBgcMuR1iCJNdeE+AjdA6koiApx4WBd/fCkbK987A0xlIJti+A4WA1st10LQG889ZWmBB1iNvLeEoXwkMoDMhZpVBAXNJzP5DXejlH0nQWgizeKjXYnhOvTw0ffudSkQxIzZlJHAZk5Tga+LC/yyz0HzUQOslFymUxgfDUFI0uR5eqHSkgvMug6n0xwGEESBhDpU94rBYmnqDwnUAS3s/dpqNhABbfl+wA92Bhi1ovF0RRmefxMPD/IJEL3klS2bKJl2e7VoxbyUEwWeiTfoHgo4kByPmc16J04v7YmbQUoFwJxBsaFTfbQPHzbJ4qjziUaQTdQPP3s29tFB6xPe+0t7AENHCT0DzC3g8w0noxz7WvYex5JvhtWZAvI46WYYElFHTIOyCy5s34Aa0tg8DD+5VQWKAlrrWwmnuK9O8cdnUzoQBnB+X6jBadvhPSzuuk4Gpq2D1ro9YKdWJLYACOV9rF/2pi/Cj13monExdZSrOwwO1FTcaDnPf7GPiEtuEYXHEgIIZaInfHM9g2Qx6EXgSvfifrc8RWBkruMgCKbKzg3gO0bE2kHAbGX4QbLo0lWEtABgh39tORm2ZeBVDDdsEn3ZwlnjJJOsCSMzSwPSYJAVERcHEwKLYB+saPyjpq1ZsJzqvWeOdFuOgXnarnKhl17F+gFqZvQnJH9M70P6qZ8OXy8orP8dz69XPNUN2/jTOd3Di8IsUogQTOIIpDJlJU0AhI7BGXaafE39IlogS13I4mOvEBSlJIM2XkUrrxCBAWkFQ5zU6hWUyabCdOVWPGb+vdwgzO0ZSDw97cwQwp6jki3afllzI1g0c2232gzXwVDDJFy49iBfAAsFSen93EDAaVzG3MUpmCNOVxOqv2Skv6Nm/TJw/3A3sVOF6Kts5Yj0pYGdsJe+uWnS0250Kt2cJK5ceZkbILHZZfqywcLtBiYrir/1owWcH9SaKtdwpS+meetQlOOE/CnyywNyyLXneeA4EwyQqmJowbkizllCHPgJB5JvlICcwlXz9CmJaIl2Qro59pzI5gbJbS1ZaelyyV1iwbqgjMSZKsfSm1cXphapOEl2vk1Wx2m2d5uN+XKR64hE7QFfC5k0s+k7STNUa8+t07ysO+297APXceaOENlFn9hzQd4FhriAPVqJ2NbSFBSujDeco0S25bZ8NE9QBMgsspi/qUtz0cxMM3e5hSjQEAwYF8huDhElO1EFqpSgdrTvKqdeMTVl9f5ZFJQU85tAkrGESPCSJBFHPSb3/9dKWpx71+7Jb0E+01tUhSNun0hk6wt5fByvHREjE4y0Jv2sN9YfdpmGgCNA9UarqJoidAQUCJ2ntlVHHfQtREWG3rtnF4vbKveI5yR3X7oFs/Sb9I0w5Ec0A4fQ+0KDfQWznyrh91hShx7mXXO4krazz8ATX4ZHiyGrWUhkrX73OtsC6RU+be/e6NhMuowYzsyQPJfwO4OHgBtAmaXwzn/t8yoF5RpOtxtvxGLuFquzu6evZ8eCqplAVa5fauufUZYICo0+bUbv9KQ++vnoZKekMrtxG/exF9gZYyjOWsgQ0ftyg3iFmYs2HUXrYx6Pz2S8g3UNFCXGAEvslw9bCvq4JmC3v7+ovSCby2y9kY7BR9SSm+uzub2BgUEGyW09Y1a8B07VIwNoC4tDBP4vxFNo4ALM2cpP25gTZ1F9unD2z+7fXIwkRwiH4a6Y8h6FxyYuNCszP5VDIFwD4ktK3PexJpFHJlv9YbYQZmjP37LorhBa0AcdstrA1sJ40ekLvQNLJbkxjI+3d5a4x7EbdTK08xsw1Ctx94MR9YvW2XJGGTBKThgMq8LTqXjEJCakI4WJW7KMAG2ysPyd3WI6jz89d+WLrdANCGJjgehMSfFmnQ5D9vzkSN0/iApiO+uvahEtIv/1ULFcnRt4+0S4k3CUOuXe+VLGf0BMqYijRupAcRf/xGWVnlxdO9hJEFSavuFyuDQzrHUQn4KdO1OrvUbI0F9DhtmTN7+9sl+qyux+wCZLrHua2oO1X642pASlAYNEyDg5g6WOAX+8Kx08TQZLICUFUweeS+o1nWO+1IuWhcPzv+JpSDWv1NgD8dzYIYllG2TRB4AdyEdp6DfyLTSnpKWVlWcfbQt+tth+wVczRnIQO562HA61cVXjwHnObfRGp9fxovrbBBw7D7OATYV1zx3KQ3HtkEyWFnEAQkTSMANV2PC63CNb5JrVvtvLko6VooGHrzOae3BtkG80FKE8H8STlwNrjZxDQoaFHxlGSWsSvoDPLBvIJ21BuRb9AxetX7/sG2xQoGyMVbWD942N0b2P9t/eFhoIS/AWtuJC63ne904K9mOeSqehUpi9yglWAWylczfamLVQkpA2V1DFOw/+c0bbeOVjDp8bLRy+skfVxtmlrkCD/QcDSCTs3nbphM5rFqPhRLk1TlhGUdL6gURdF5LLkXQSxcxzWxQgElyuIroakxs4Ds5c0hsW65oHWbwRWkp3UpIY4zmIH6CgXsXJrADuw/wmpdJUr6fkt+WC+IFKdEUEUNEkdxZpYuj5wmVwKEveWSDyFVidbFBd54DYfKe1naje0JuC/bSmV1tF0eFIiY6ETRRS3uYYtdpOixPxXQ1wbI02bUGkQ/SgFMznSNn68gAWleYSwp3lzGiFAPT6F7NjruXwavb0/KLzKIETEg4E5BRDinXDE3TweEiqnP7j797KwiSQXTC6W9hTdRdpJZougi3XZrFu0weT97bIDHVExnO+Jp/YhN22M5GA9Ny+B2YT96bi1xSgQXHOYwdwYgtmBvulaN6U/NTE/BnJVeyZKrgSgS9NJnGTNOCBmE1aAdBchvquYV5WOURAcOc2Hinc0vbxtGSekEMnSOFLQ46YqlUpn1rj3lULqaOObEMrQUgTXJJ41xjcBL+EwKZlcw/SC92KmLSID/ZJ6WJhgxlGjetWlYwLrUJEjaL+n0lnm3YmDjQ5J9Zs4oTOUhGIlAbo46rRkMataPyOF9DjFw7bwppjCQriEVFs4PxPJ896wjfl3twVaDURADuqUoj6USMPW5aOTVQPrN8HSWfX2XvcsltSBrN5G8Zx6ZaZmsSfeF3PO4CbsBWwlRnZ3bhLE3GqGhdye92sB8PMb1DVGButRAp/AE4uIdvrhsI3mQq/QQr9hyloU8hJmA974XV9Yx1lk0cl4i49ETRtF2Yoa8J3EDSj8i3YD5E1Am6aekqlNg/3lGKjee9v1j/pefUPMNQ9tRUpoOAhXUWojQoBPnVdPWSsaGSr9nFiRwsA0eTfDEY0jB56ErCDSok6ZJyXUubJaKs3eYuoPUQ1qTeQHRaSD8zbC572FKN5bUTgoSQuTLlf+PVi53xbhmnrLGIRRZDU3TZYtIOs/Es3EBBm5Yh8jy7O7WJsKPjDqKpjsL6CJKAHd5Aav/mKntqSzUHQWary5lXSeh8hqsXW4SxjeMl8YIYmqKLkHaLOBDZeMoFMkNq3o6Npj8M200yYHZWNJutIwj4G+kNpMg24kQCLe9/0VF+70vPxYQ01tqELcJYxnF5SMnPRKK0h/C041OQP6cv1gTtFIMERhFNF8gQWNlZ0eQvjQgCTuNqIF22kcArI9ZfrAJ3eTqWS3y2pRg9oSjtIewojwJjOPzpWrn1qUzCln8Z6cYgYMtSDXjfX6zCLy5Z6JkE4nhJvGAyUHsrZsbP4PKna6JP6U3Y4t/Mu/H/T0O+w8AGPZKHUzlEBoqmSlu2MRwL6wvBJK/a+g7xsq/UJhFHZ1mjJqVLCNSMt343+89EU/hBHUIY0iJ0rmiyDSLfU140z1I5VAaKpk08ffcs0okTOWQGiq5WLsKhWJbD7Ci6UrlkSm18iuW0aq5osi24T0Y4kUNnzBdNtAX3yQhnOLsJl/dc0SRbcJ+McKokpyCKLpB9B09GOD7BmrdrdfK/ZjiUHDSWo87KApjsSpXkFFxE6NoTEk7lsDJWMahwSG7lcjyOrk5wYna10rQVDL7PFYLC8fYJdMWCKzUM3s4xIfd2MFQKQ1cquBq2vWqJ/SL+M/lS1WsPlY6uUPCofLXk5Ay2XYPfpqtGxTV0RYIrEMtnDF0yQmTyIKJidCWCb/7zTxUcWfkmCaj6Pzc/hPwYJPPSr27Dqst5svI4ROfpa6+6zat+/TS78khqho7r7RUPz6yo/nFOpdZWVuH//sOPz9saAFZQOCDKJQAAEIgAnQEqWAJuAD5JII1EoqIhFNntdCgEhKbuNC6COuQaNVLrUB1Lnf/d+cNaX9J+Jvyn5TywvOF6X/1v6vfqx8u/9f6m/1l7An6m/4v7U+5/5jf2J/Yf3mvTX/cfUE/qH+Z/+nYsegZ+vfpyfuJ8Ln9Y/4v7m/Ap+xn/t6wDhgv6B6EO/L854b+Rr5J9G+3B9WZb+qbNr+IvQfol/uvBf4//4/qBflv9K/3no//ZdoPt/mF+1X2j/sf4vyVNWjIB8vO+g9U9gHyWP8P9rfPd+k/7v2Cf1865XpOmVNngm4yCfpM0xW12SL9okX7RIsSoLqzvgxrogQ/pxZrz5rtVZ9a29T+jLCgb8gyR5x39ZFI0LOHkv0PJfoH9Esf8TPWXt9SjeHDFSy6cY1w+6sYJEiiWN1Syp/fOGtsf2C+lKVVoVtNuTtdqluha1kD8BkgL7+LD8kKCN+QQnlVu41crwX9jnG2Nrs7KWt7bRKILZeI7yHGt6RB4cJddY5Rc+0iAm2Sh/mvi5QnAEAcse2LVMsgfUD+zd94lWcTTUWs/u9TLkyqnTvH3+C4whih227zRvPqPn3tm+fpxoNwWJAoPJl+Qqe+eqG95K0AGDgizEnygWkvtlEDv86ylkUEqtE1z/oASgeMpm59qKz4c84/pcFQFaNiEVl6RJweqSXhaK4uyzI1Okd6uMpss+RNKrDMy5zc1YLCOzTAxqpEC6pgND9fY+sgDmqIWt0nAsU388vw8F4X0j0N7S1o9sdtTPd/JvuSeZHrBOsP3Tab0vgIPCwhZ/fSjzgVc5uYWAW3MwEWBE+PAfNEP8zJzFTgyd/CVh91pwrEdtcQHQX+WSSaW3C3txzyGg1hnNB3TuCdz9EKBhzi6pHAA/HqloHCthuwhxe3wNPK5Scjr6ppDK4uFAtx9d/h32WvIazzXhJ4JWwQY3nKjK0DdbvHm8mRp/jr2kNVd5UMpG+eey/JZv6nTrPXmJCXTTyuYHFdreKv2WQ7UeHLtnGzaqSlsvd58qx3vgwhqeXQNaNqcjiwbQd9k+RGdVles2/xZxL9Zfe3Xq7onOeQd6/63AkipaKxkF4+vaEdjVY+hwg9Y3DO8rFev91YmfogCfsh7whFfBcat/4GJLcrooSaE5l0Vd8O19L1aMf0DS5i3M8ZGNanQ33ObuOJP8t/VDmMfc860eZi2sP/FHpqtN+D3H1Qy3S4ejY6nEk/3QB2N50fwJjSk4ocmMG/9cDIqIaNjI5g1q9DWK+N8EvVk42z5pqze2eApUxHf5LH17VwjamsPnqpDO10NJRFQwMmCUlP/sMuC1kuc18OfILcFMsyyWY3VyiaM7/vSIgqbgkQTtiDaTvCg5+YjcYk72Or5dmW/XrscUbeOyuozW4tPwZbBuprZ5DnqrfQGyc3LXF1AK9Rg1tJ+FBvHHy+kfP5Dv9JSc2dvExWzCCo2bJd65F4YPUAA/uSkN56OTsdUO+Lbs/S2GmLaROVHnXfn64CqhTlZOFAWkNfySAmietfLHlsgJfft50E6wP+KhcvYkMMUk3RYBLD76/JL4+3VVXmF+/Y6fFnGQZuYYRWwB2jK84e9zj7zqVf8uLr0uYLBSuZchxaRorQABMjwIL8Tznbsr2IrEXDoRj11+IOrDoEaNTKliqulS4ZlP/uaJ+gJWzOhgNKCql/v8WuDretE9GaBBz+zdwpY9yUNHYSToXM4G9T4h9FeOK7jDyQYmowbB/VfrJC3qmPh7/jm0dEeSVhag+zSBgOmQC3tuDIWNHLgiO+/EGk4VILjnKGSKRNJn+LmJS5jRR8AMGDdzjMwTy0mWOgbR7oa9Vd+lLDrWlwpB9vA6taCOGlwwTyEVd/v0HxMKnnhZJC7wsIAM9rApM+1rGmm4XB8e6xq1J4bSGUdWU8/ifgvihq0J03q2viXl2uSZljPwXv6L073I2npVkm2z5wxZm+tHxy3sWWI7CTTqnClbUHG38wxy3q5eZr/MxP+TFWjPuW7clTmLVyiFMpMBBORdFYVD7h2k6wVQ9igfbEYReoQQmTbk28Tvgtz7QE+zAFyOHvnOd/Xfkf//XlU0HLuh//1c0drwXbN5ol951NGBWfNkoBwktsr5RuExzR7eGnECr17qju9hatTaWH+Ztr8HVoGg4dvSJhGc30gOmP/SIAAJ8pAICKmrOOFxJGqKhrLYM267wDGH3q+TmsDI9dHVghu6iHvWgdtMO4O0aoG1aMAzMBgYV/jUvzyF5XECvCsDVn/lXed+FAVGE9NBVAWd3DYmh5W8eZY+BlPoC5zFWb3g20RHidh/iEb/RiGsvV/c+gsZCcN6f61IpmY7vh/4sGvsXzoEwNhlx+bxaz+C9du6cbN/qlqwB2uT3Sm3oc+ftzCIIMnIiLxRH9P57FUvsVHNZnDAAqvxmUz+1NQUZwyjR0q4tOIo0AqqhPPYPd+QOjfXmsiGwEi3OSDv6GLqF1szTrUO8qVsftBswE/oBhx0THtj5/f0ITM3Q9xAHtYTLLLdeZvE+LzO0LOtgdCXoPhLak0V9OwV4LY1c/fdsXe57QIHgc9AQ3abOnjxNl2c6BjcZnDY9ESQA5V7ob2lvGyEnX8f1xpMANWo4aLeBG7yPAXir2SuBat6NPzyU69Pj+2etDXKeXooLJLXjqggsS4iuPGkI3N0mTKBGDNAsAgHNiR+gORX6rNX4R8hUhMNv5iX1gNsc1tY8XX4MNCqPOexRQBmg2yFmo2gxh9eR9M6g2DMsXAnZ8RblDDY/+XYsr4o2/XsqaHBlPx05X//o3meT6idHRBSM5pD6pb5HnO1r3XMk7SL3MtU6nhlN2XJhCgG/Slf9ZADwF9cFgtQEaPVzO3X+oCCCJJEZ0GMY5qWlrGUyaOeyLXxRCGKQy7S3Ducgsf8I+0s9g5oRQemkjHzSwHpsmZWFML1mX5eEaYfAnJVnX5gQsYzUcDHqkW8Hx275i6QjUNDxJ8aHjkRXlg0Hn5MYNhQ81KtYSDiEBvjN6zD5Jqwf3wew+5IPFTf8zogHSjbdjRqJ8V+p79MMSCXKMKIxRIJA98H4v13Tq18ipPCOL9/wuJCiRcCKt7Y8nF+AefzoT9UzfGPOSvWzoKSxBuOY6OR96wTMg6VOkNQIRiBY4l/Ol1UKo3CDm0kydxR3DGmOd9mnEK1HpM6QT3eqCa7JAihJ7MImM+RdB9tEoe8cyIeW2EhwIMOXYBcuVR5weqR9dmhLiS6UWHEw2gw5taSzvK9SjORCV3AUKJu3I1b5QF4plSYpK0YYeastMBnPoQC25YXcJFzBpc5doHdwCTDkUPlOOSsQ48hxFbkxjVSPSGivbgJmQb9ISGvkkiCrUWfFRcIZfDR+c0N85CrPOFC9V+m9LFJXkPd9b1mtSkqsWR6eJ+RRXIqFwA6nIguRxbLPops64BMnh1dirzXtdhFqvCGWU3moZq9IGYW8RKiu66GXyYTMadIJqeVtWFCyiWdH9bZ5AOAj4S4wTlOtXQWgo+BUW6w+bHn8oURbMXtWh8rlPq29aeoOyajjx3AKcmXsRGoo3eKpHJ+R9inAN8fF28Eo/oSppXBvwIa/LljOffliwtUjd/dEiiECTJXF8hm+eHKw9nHVydvry/7bZUMa46Q9VsOdTQt6X0oBYFBt8AWjHRtskDFM4kjoGZRVCu5z3Yk8s0cfoDQfKz78Q1pjy1EkCALOZ0/fFZ2mmMNxsLWblimjw3YboansRB/Bh3wid6oGb1u9UyilVWjeTwO4+fbpa+rAEOU0t9es7pMOE1jXT2oAT+qG1OiZ4PEnyS37hVzEXQ+VJtXcd63OhnVljouNc4YB3b9AvHeXPTu10kg4xckDSVf1FUaZsCBvqhic6mhVZs9cRT1SQxoW/V6TaYnRAMvCN543aT0NrX7kmrLtvcpXuh4eTuKpwRj/dF72S+cOl/sOGEqSkayoxz2cGntQDVu8zCheixMFxkAQwxRYxxL5eblLw/XfZmO976wJcCJpA6vSVgYrtDm7ZJ8eegUesuub/nvp8//tUa3ncgzryA/8VnHsjfyfHsxYU3WOtCw71iRw+z7sEO84CWmHZY6RBJmYRn5KwVyocUG3SxKTVtQhm6ntR5YHQmyrtrgb6cyokBKm9p0AAezARz7Q+lkx09ncFlAwF9ojpFM1Uclu1Vt1uOyjU+vdbXZmHORaSdaHM2YCGaLrimPXMPApHc2TQHP3eSk3ER5IRWfdwc3s1WDRIf6dGUe17YxdBHYFJKLLGnFI7Rutrx2tk/V943dV7FtDCyGipHIXPRT6F8TvUSEf+gEnsKMh/2eLBCmsDQy5ujK8hEL0CogG2UXfNIi6OCVyc2YrAEfbi6M9EysGk3TI0WmnD7Yx0EhPP0n4MsuA7rb1fcOrCqZ+2ZpwrHYDYLCPZddPNHlNtA8MCczN7LBWberOAK0o8QzUo8QO2d19S++FNESwQwgL+ZXk0+5KNnnDx3m2ddThyfNg3dktPLVXuHsCXWSxAplwSTihzsZ9hJ7prAIDCGh68E+0WkBPCZC91jdLTFNnqj94pkn+MmZ7nXETBctmTfHgoYHvsZk/X4dDFLAFNtOovVjiNGSsx70IOYGnIsSMHN3FaKnkaXdv4V4x9Nw1FMfB/XMIvUiU25DgcASlJY1VNpyr8oBG+9Y84eGw9PaJiKD75fibwYryvyN6J3rSFQIeb/0ypH5IQJk3766nBjySD+bFeZfbqjP9cSJ/1U48wtoY5fqQXBw88Yr9lDtjaIO7bbaTFuTCG42VQ3YILDw34fMJe5VTr1pQpu+gFQFUeosRqdtGd5eHo4d9djJYox4xk0vgIgItOBiOC2q+3DVjH7mvj/KFjKWdz2ydyOUEueShHiJ0r+eOLDCZj14Xi++H/MeUbJrB2BaOl9xSz7tKvMTMpY40k5MuxypEdR26M232WEd8tfQgmBwy0dRIwO2hUgXedB33scd/i+DyYjEOYjrEMbDssF/j/2ETBJaWJla7r+11IGrlF4TxHqY17+LJDep7LmYxS01GXHQ9ApPuQpPx/HsNvPhPlM/EYlWXa+Y/qevpy+9Cuo8f+Jht/CLA6e73lBB68V7KTGmXCyk4JC0xZ8VIXhO6ancsjsGBJwyYuwNNgMUwRYzfOh4WSLJNCwBFJJ2hQF2fI1rlkRg6ltjemp+tLJ9trJgTWyTVBRxeCwiYau03GyBxiM/BLreJBpMtRwmVHegcoq0WD8XQXKdc9+fRuylMA2cwX/CyXXY+DDtIby3NcUqXThVUqJWCAxd6UVf9ffOBCZIiNrY6jxmVxai4m2MetkxzchsBhRRrEmbqla4LKCGTq3iHQyKtMqsYDkPCDfIZTvgRnO/pT8mIaPRdzQh/AAhfH3JBpXfNPCD7W3Ra6INY1JrgLKYNIzbUl39xtGgOr0Om+GuSPGljfa5zfNotSoVKnU2iq8ImPawdHPYheZp0oM/2OosQZY+KRZmE6qcrr/hBOOfSpWbmFB0CLQJrchLmzrSz45byPh/Zhxdep1uTdIVvXceIUGIoZwGb7dADDox874RxwL8FoPzcoyO/3ZGE5YNaYe2PjFpp2LezUTLyU0UFKlLy06o1ZkuBYcS//HzR5FmH3jXFbSbndE2uu1dYQ/J00+lODFQdlJ+YOXgv0WDZnLHR6JeoCmUAg74BPVR+mL8QJ8Wi8+WD4V/pbvMQRUWSLe8b1r+Kybl1sav9Zuv4T6/mvxjzRaUAvEu17QuzrdYbO2VlET1QvCkDJZmIRcmfqfPph3FzP7kbNt7wR9e7QejfAOV9D71ikbcshYeBXDDio/6CNKGflhUDHwys9gsiv/a783qBOyZ0WAg+O11ucqMjPQBlyUPpiKpALQ8U52yZZfBJNf/kadsTbYWL4k1GySbb/EJHEQX4Ex07TS+owSjCUAbpbYzD+Shl/JBbx4YvW0X2eIcdOHQbQUQrgq92s6BL8MOG1g/KqRdHc9+B5R04z/X31ApacdSB3YDgMvNFHTXVWOC1g5K1nGHATRdeaq7TId31M/PXjogDF3i9nmvA/iC8GR3Ek2u+bLDLPNSKR0ucgqupt/6+WS1prplMKPYypPQBe9Y1SU7CV8gNU9z+wXNjCkAvyC0Iu91NDux971w1HaWsHVunHi2uR5pDLTgYUjtJ1bzW4lhTXW7ys1zf3PSDhfGcJgzd3ynMDgKFRZjn4rfGsgGdkQd+L266nUVu+HD2egOmfZvbR4f0+JBApqYftDnR7zI81w6CIANS6xPVdfRsyimP/IUgNR34R6V9BGvIc7CdloAXCMNgU767+nFavK41MuJDqsEkMa4VbiuxjbXYeZGIRYGN2w0P3KEbm6fM+C39jo8uCO31GOIKqoVAlv26PA7/bo4kA8ptXoOgCdua44J3rwSFcyIjdis0FcJpUFHG9ZZRFwGhymW2c+Jn9aLmpvi/jB47NrGP8/CaLT16PiSKfsYMG7WKLr/+XdnZaydmHNnQPAg5PWNoimVY8kCghXVKVM0iOxyUd+3MIXhb7QlPAY9RJk7xyE+hAffv431uZnJoWeO7wKQ+Z7z+HacGXXBuYueqCHZg4dyF7x8X6m9ISxp/0exr2pjRRkhaInAa3ZF7hxWTlGnJO5nqw+NQWOGMJOjH0nNoZOI1PtwxGhokYHsV6ynepCOWJecqWZrL4MM8uZHRYFoSDSm0mYXBpmLVUGiG158VT5Diq8IXeDo7Btfp6W9DpGFZgnDyf1iV7okcrCBKQ+kT/PqJ286slbT/UwGnFFlzW9MYd1DY/yfL2H5mX0ok9YU3+5Pi6lhjTZeHbedEP60cXbkAzUmvYZ5z53TNlpDkmW6SzIu+55NjXU/M911JHjK2qJ82H4G4GfmMCi5vlI0Z/+fgP+gsQuuPywU6qZqDrYF9RDQPvEHMkud+Upyg6VA3M4UfWfTu/sfv45NthxHuYltayMapJSsPaVL1MEi01dch/oLTcJ87nj53VIpi7V5pRCOmIa1wbFjvrI00KyBiSdfO6zUGLsgidbi5FwBCHjG+HWPbt4JVLppvMZwnFzDjBEdIHB6Jn9+uQTwgBk8nSPpdV7GQd+ypfpFZ/x6U5QRnkbHDABH8lq9AxLqIdTWxvm5fGjScgKFwacbw7aboEvmDTdWK/suWToNEfMI6fV3tQzh3MFsy+PlrCdzjj8P9hSOiOphGrLRoRdAfF0fm5o+bkv9uIyO/rNhwPkXRWrbE2dqF+vIakvQnn73TVhEhJDs0pxCVjKve+7Kly4ZyvTk4dXX6i9gdze6s9xUXZk0pHIIC8yFmXB0K5oDSDZFiPw8TLxw5a8Saw5hbAMwfEgQkLfdnaLVy4LAS6prLTGiUDrBNNll86jEIUQcelXhK3h1NhP798DgiZ7hGOMI/Q3kNBa4bG0nTlQJ0Yirl9FXw+2VV1rHHdZZxpLuISHr5oZ4KBCm4hqE/RBbqsEtmw1QYgvZerr7FHQhhNWFKRD8iaEs3O2fhOrapbp66/RNpNrSVSYYSZ04CM5q3pn5a/1nTKwCNUc32frgs021SMTuoKf3Zfxau5Lkaqdot3v3yU9eRoPLXtxRK1Mva/DagSKZDeKbNlYxU2vjIxXTdTF9X1RY3rrL2GlR5aETIMyYjVZFveOi1hBc4MIfcAEs/RYEiPW1Y0W6/HQu0RhOxxDSMHH4fj1FDv/Q/VaHd6Z9ICw9qHR0idWmOxNnzJ21GICepg6/1O73vspDeGKQstLf7rOxG/UNFDD5PC758p4D7iszn+WUFTARViUP5bYbqUrtPXX2V5mTHugDkNR+v/CSeeUShlAQ9rAvxMN+i7woX8QdyXrFtC59dW9rHABgQJro9TRkKlVXzaThODOgIFzFEbnPeRkAKtB5BbwuUM5UdEZheb/7jgGFGjvXbAmJtlwwAPCyljrshaRSDQ1srCY6rDhaghCN8yX3zVZG5gjgfimltFFqe+Fzwq++wtrA5Klr5IEk9ViP9JV46Qry9/Q0G6BSVSzLRnK1s5YDtNZBTCNOv7pcaQnYNz4mRE+0ho6vSSetTHXFr7jbz5Sfkm2PniXvb5IIGSzMWfv7My+elcUXVUYXQlaZ9coZeAX3mgRy/Iy2hxKYA7mVbDowu4G1AAiUwozgcQVIikt9SrwANhU15m2FfRCt/vDIKYgMj2PUkPAqVaxkj+1KMtq7mcUe8KwJ420m1uBN+jLrWOcj/2LScA3Kt/UJ9sfEcKUAeiZhdKNgb7BkHRXZx36gavEx3JaC0KlGCxc2fUtmDtl1L9dstH5HhBenchY67qnE9ZKKXCELzSf0o05isHyRy9e1xunyNNfVKDKvKqDcoA8N/KXG0PcJsTu7zS9SoChEIeY0YJHTpbLXu03vRTghz+HJVBa0EFIWFleGYviCib/BayvWeonPSBNn/TrHZdi8yQaJNCUkHD51rg5fQQsRvgUv3TU67g+xxadAtLH51Clkx2QxmFbrYSfVWRsU1SS24wcDBqv6h113c41by409MEw1flTo6Pb5Ow3gaJ///YAyHGw1GvYdMZreSqMypFgFZyQKeA6BMDsvVuXPM69+xAAU65DlcnDPryFhpUgMFNjxI/A/eNW26m9YjI82NR48sEDmaypS3K8DNbtVFBjuHxEHSfOrnxMyJBrCNyFAo2D31QAyytrZDRnRWA8nGCD/rWbSsBgJpG5b1lY7722jR1tj7pUaYE4LwfsjuaYvxW61p0yuhYhJ21OEpqplCrJ6a/gRNBBV5VmAciXjtlW1x3hbpMzl6oi8XpIX1bm9ytMSO0pot9V27vmSezCjTKodT1kpbmnenaSjsNy6enOb2DmigiAUumW0irzBvq/TheFjdqoqEzkd9Su13dRDNxlvNTbzsHwdcaQD/qXaoNTqhmiARb11C1vx/ghyglmxOyiYEHeSRET7cwajm9U1720pOqVKudSEucQ2NuP1jS9mM+cItt5aXvBYU4ZNvxldDH0rR4O/JzgNqNocwggQ/IXe0LCt36gyehM8ln3pBC9+Zjfbb1fNYEbK818FNV08jQMp8E8Sj+qti2jsaVrKLLAjYoJvluwnAYwTkHC94y0T/XmWxeReN1uq+5IhdLkErub/aX7KhE6ov3aejWJiaa9IKwkrEx04IMBqdVjMVc2zUmqQFhRm0b9R97TGCIhze0w2wYqBjMSVV2ALwv753ANuKE4BNeJo+dXcwYNWOys8Ah0KcvXztydLjQvxYgxXNngLmRCBFWY2uBOxx6CFFiRPupk+x89yMRPj7jKvwwB3GCFSX8O4DSpVQa/DTIwdiNKtt7FlJq99lkJ4Izy/u0sg4tJW6C7Rk0vjOM3FnMzsep0VC2S5QuH3f8wp0o3wNXRziij6+SMrMAsjeLMDcYfafZK/Sesas0Uk6OM1mpDcDNkZh9sM1YJ+eR1zL8CZdnwpeb8OWyf2Kl6fRjQjpx8UqZ0LwfBNxauG8Q6/fISbMcKXh5N3bkq11wPI/CFXjp+o11IquWqAFDfhz6fmto+euUx1IBw041XTKqDbRqlJPxnJiljuYaCIENj2KOQ9MS51x3T3pDObFiDUMf+cbVJZeVIx/wdQ4QihpTTiHO6YdXYTKNoYD3BUjy5GKVKd/9qkzFVAhAJjHDA7q66TZidrwCQ6lRX6gXRNX4JsNbN/eQBArL4glwkFVsnFMZZjpc0vzafE0cD3wk5+9HVo7xrDg0z7cN0VcdkG4mp5CPrSi/UlcIohqzmZTTFD0S4JD+w6/HLd6lDl2FzwwIoApjDjQTrVmjNFWgI6yHThSBwN+jmEMhYtAgLGTUoNOWYA1bv2Flr40G8tNxa8gyiUiwdc7li9oxt7mdMQBZFpsGvGGlIPjMUFfeiA+xM9IiQKQb1mNnFFXssRRdAQ6lyJUOoDNCqFbtZe1oK7SwB5Ud0t7HolGDAcxwYOyKL1SOHcKC/MWg+psLCk6WXOcCIkhH8ouJFpOAE/GXV58BCsUY01nEylElgCv7aPlpRkEstdCKLCYo/wRHAHcWkZNG7pys1tL0Xs3wvaMN6rnuo6NXo39RsGWCawBn+udE3K1eDjPjtxx0BjOu7tkr/t7ow6gWsjL1olTXRvqcPsSgtCShY8fLG9VRvSA7FpF/s5BW8E+ITerPk13yHNtl769p2Nt2NinR9fMXZTSdyWNLzV7POCqH4HS5DCcmvCsiwBNP+PiWZdVJZkDcb4U/fqHb3H1fOn1Eq//XejWc6Iqx2pLiZs/zoZCIosZ1pXtIoIX0KBexreChXR58KNWVpM4Rvmxu/Y8tYRF9LZ0h5i0t0ZNJ3vJLaS9dhrxdYemgdTw7Gp3X6XE3AXX4dFuFIomIiaSXP9Tstt1rNgHOgD2Fiwnyfn7ZGuusFRjyEmuPQ1/+YUGesrGdHWftB5oBsJe87WAvuvbXI6bHn0UaFUlAHHBdHF7hm7ymHsCroYKBE/lQ9gCZ2R3NGdameY8YsA6TGSQkvHyEPONrshueaiA09yb0nkgBksNiccpNqlVadU+uM3pJeP8iFeYoSGnbkVLGOUE59W44Htad0Zu4cBwu0+dYJbYA3Exc+bHszRYcsN23ZtmA4Y/7WlLS4xrpjsCrmzho1YLsJDuJUDObKAN5dJoXBc+mC4atdBelCCXKeAUPDdcb3eU4qjQGmOLH0QWEtc2YehIqY8jjsUiLtt7vrxrnm1FFnw7VVuk41/dMR/HasokZbbE+GJonZHtslDxUrBXor8YRVg8ihPswCFot17Su+UI0WH+uIEA3gattTVmoEsWhMn9KqR0b9rxEN81lPH2YN5+f1uuKkMZGQDu+xbBj6WmFgt8mfiddiKowULaAtfSivjSxLsSdqxIYVHq+VQTt9fwhwiuRAvPubn/XqtMRTGXq6ykIFG6oBWPRZtsDAbDbYv6Cmy3Y/2F9rnVEAnZmnYO93Nd5loAHxD3jH/hTRnOUZvpX478Xog4rWbzCxRP7kFEs1FLZybq+uZnRqZNO0z6baaxVYkReOL+BecMhYkDEq3r/uvlN//c5GNDaEtQWF6fPdK8b34n9oWvVCN+ON/uH48CgSLtYRmbzUZIB9EqZydEfYArHfHtCyYQR5gBqmnxt4+oz3Rw2d0e0zRPlESS0eusTRh/XdpMZvS3OsxZ8uM9u8kDmzBopSOw0TLOi0AfzZUDNxF93Cd/Y0bnD5o8/L51yAzMcEJqMMvYPUOGYljb+XMKiJYkIrLBtGkL7cB2ZqP0x2CegaiFTN2IpY9sT8I0sdmz7spjmT46zCVHK4tgsqrz6ECwWA15xtjUBXlPP3eQlpw+PA4vYZuO8faMDJp+qlHw+fY0ZP+D6brFQy7X6xPjvqaaE6Efq5WxfUdr0yQyHZk7sGwkqMGRXBKD+vBi7m9k84IfRPgbb9ClV9GFg9+mx8+F6cWKJVZxPxuUbyEFxhCGLzB3/g78eRm+LuPHblar6dZWanP7d/s4z6iFKp/QUrfMWETRCCPqvEJ6Yl0zU0/9AF/LLKe9VieW6DY3MUpIYXR6VK+4sneCAZ/BpG4mVJc3brJL1WWXwIsMgbwTzaSykrDHe9j+K2xGUfg3vmaU4y9O6OYM9wjg2xjWSDx5uO21Lji+haS2zYjyJX9/jmJFXl26AZjQqMJUmFPbBo6h/rktyON5mhRRBECUPrU4TKSLNmzDt4L8hewZ3naR1TA0Llxsnm5mZPgg5z+SwpTgTAbPu2GPtq+FB2ggJsdA1hkkjWQIwD4HUsTT+yfv5H81bM7XCIp92b4oukii+RT2H79Y4lIGJ6Z7eZ92SFcx0wAC0cQdI4IKrX3xUW7VrqIA1gseS17BS9XonSScuw2M0WD49ui9Kru9zRdhqY7xff/Sfqa+FrkpOSp2mZI4t2gC/+xiTm983XAnw5fvcvc43dB3VLQoPVtovmW0etQlcjc2RL9naD1fSbE3zvivmIdpfPJZh0bxbTSH1yo3Eu3EhYsti7D0TqmC9BDY48vM4TfIdcWciV1R1eeuevG91byuFG/zeRfnDbiJubnsV1y/caQxjiYsxGKrsgzRs4SKT3k0M6ByxdEInV4ZDEBhU3jUgCLilEx2ZdrGHmHad43lyhTbL7FEhQhd1OKOpIsvFzCjxCzUHewUFezf7v4UYVpTXpGJVyJZzR9EU/b3de0SGZ/bMf//xA2/54EUXkM8h47ywdMPKKXhd8pFd/tKZJ1PRRc+eFE4QrKbwrqrBMpedttzRIl2kXoQL1OAIPVL1mH92T49q6rPEMMyetYy4ZtFTZIWlz+EiAWK2a6DN7ocJfcWzyYOQmEtR9Ti2pYcB4GUUkFM775/jfwctmQyXnxlEkvY8qS8ZfcsOoHBQ7QhIxOwa4FrIUXiWmSm5gVp0FfilIviQPDc1/c9neTUKX+UPk+6XFbKsYOkYNj26YCu/fatmzcA1S+zHjYOsGKH1auDl19VSjPsfQjEAHQcUn0VI+yY+89VirQAbmYmltTgAAAAAAAAAoTwA0vErXmuoRwXxFZuklxvaVU55YnukLo2uHstLAh2Jm2TSxyaxU66mRg0X5deAF384RCla8Gu+kq1S90Jvaspjzu3D/95TB6hBgTn0lzBsAiX1JnNWiv81y0OLqTDSwf6q9HqWjhRygfi1yF2eESZmsn818Qwksibi3eToXD8f9RZvyR31aawG8nfvvKsBtc1uZ35UIu6Q5NjAEi1OLT62lWE+sWkBMDr8QG9nFzMHQNgWBFiEXcajWXvlgt2X41rY7GfHYOF5kmcCVB9zA81UD8vPubahWl+qg2f+wsAAADiwnJs4XfcHRx1BtXsTQMh8lUC+0tqd1zMAAAAAQGaHzkaNRuSVOY/MdNJWGVqo+tG56EGCuAHHhBaXcn621jEh7KFCWmDyhZBg76Gh3rQXB8ZQJi6WwDYvBrDzKjFOEoAAEmUGitzFu5PXAAAA=", "wreath": "data:image/webp;base64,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", "baubles": ["data:image/webp;base64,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", "data:image/webp;base64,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", "data:image/webp;base64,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", "data:image/webp;base64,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", "data:image/webp;base64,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"], "gifts": ["data:image/webp;base64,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", "data:image/webp;base64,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", "data:image/webp;base64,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", "data:image/webp;base64,UklGRn4EAABXRUJQVlA4WAoAAAAQAAAAkwAAkwAAQUxQSP0AAAABgFjbbtsGm3IIb/7T1ZBCgcAn4PQkIiZA/iCN6ZATJkNKeDsR3maFaZAbJkFWME4AY2KgQ16wk8GeGUCE0dxAg9TgSALH5AACuKaHMGQH7yB45wcEwL8CuKEAhJ5o/wShJQAiolYRQXAWCBe1C8KL0NHrQMdLQLR6RuHd0k1D5lX36dSdQ4Mn0WAGpbTBAXaljFNewzK0GJQ3jy5Ul2UZWJZFFUqejHYW09Khz2lZTpbu1TD4dwYpSQgLEspyhJbqztPn4i3M//77998PG63V0Wja2zpao2inhbQW14yVNKJSrzIpSRjLEdZShLoImTI1mT0dyXU6KZBEPuMBAFZQOCBaAwAA8BkAnQEqlACUAD5FHotEoqGnJSww2fDgCIlnBovsIGoyuqltyk3SYhB5tlj60/zJvh/MV52Xor/2e+V7y3/hJ2lTTE6Qcg5ByCCFD2pkwHKqNZBUWS1BZa8TAkbCN6+of6k8SkOP2hngj/Y1C8lgThP3naLBBLaJ6mlDWLiPDIQg37iPtEZSORLBur+Sh/6yYgpH1J6QZBnIh3Wil4KIiOO2R6Xm+kNVw+dysa/SX89JDrNYkeTOA0rIp1FqOd6dMwG7xE9TfB0Sis1A01alVwFOQDiV8y+AAP79230AVnEoq4b//6ULn//6gyAKkR42+yQqxLTJdkXlvusWp7MhisJ6BzbT2+P//01t3FCsC0HD/7R47+cwVOVeUq9FvhGvQwVJPkPpc+aHf/Ssv//0pRBt8f5eJYamknkVEhehUNUlSy9ncysrr+y4gK9Q1ZG13QwuPtXjSkmP0uCztz93Jd0QA5nDMbmYYyE5Dif7IhSGFIl025bv2qQQpgdh/gP/lqAGy9JUjEjqavezMGkuVsL0YEzS2nfB3gOZUaLkpMGUu/u1mT1EQq6IEiCukxfaG07ESiIfzmiMmrwoX/2iuc4fYM9XAGlJhcszFU3+0l8C8lyyFcD7pbEB0r5by2Zsng5QvrEMwvbJ8rZejvriUFjinHmPQ9Iq3O8Y5dKHUETpCWwUW0jtCxXe876/QwWmF3lgW023fU1ZF/43UyVpuv/+0x//2pN//7I2GjXjvfqEoD47fzf0pP+E+aYKHb1WGZOZMouLabMBWeQeomEqZY7BnYVPpiyIDaFZsRQcfHBcu+3/J6D1y2WhJbF1ZEdkUuU3hzLYatFER7nfrNeBsvUI9wb9DVIf52iFX+aEKBsgkmA4dmGguDvvi2m/IWH2XoiRrqX2NlB9RzcWayuc8Jt7roxnuejll7WiB/S0JHoLC3fMvvdz8BnStDIhXZ9aW3wyjRldt9pqiGSkLAM0uD2dY/ASHjUOOfArdT6Pj8FPJc25w5Bf9gZjIAh6l4D82cuuFLGgHJAqbY3PT1VOPl7Mm5wX0I3V//500kN8OrbudTqrjCCEtGO8IVwXo74qL//119wmCTsLuJxWyK5nsft9BwzXBpIvnUWQqT71bQJXwgs35bHAAAAA"]};

function makeSamplePhoto(title, c1, c2, emoji) {
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="600" height="600" viewBox="0 0 600 600">
    <defs>
      <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stop-color="${c1}"/>
        <stop offset="100%" stop-color="${c2}"/>
      </linearGradient>
    </defs>
    <rect width="600" height="600" fill="url(#g)"/>
    <circle cx="300" cy="245" r="142" fill="rgba(255,255,255,0.16)"/>
    <text x="300" y="282" font-size="132" text-anchor="middle">${emoji}</text>
    <text x="300" y="455" font-family="Georgia, serif" font-style="italic" font-size="34" fill="#ffffff" text-anchor="middle">${title}</text>
  </svg>`;
  return 'data:image/svg+xml;utf8,' + encodeURIComponent(svg);
}

const SAMPLE = {
  natal: makeSamplePhoto('Quadradinho de Natal', '#8f232c', '#c9963b', '🎄'),
  sunset: makeSamplePhoto('Pôr do Sol', '#9e3e29', '#e39a42', '🌅'),
  happy: makeSamplePhoto('Mais Feliz', '#255238', '#4c8c5e', '✨'),
  light: makeSamplePhoto('Menos Pesado', '#223b6e', '#5678b2', '💫'),
  roses: makeSamplePhoto('As Rosas', '#8f232c', '#c4525c', '🌹'),
  date1: makeSamplePhoto('1ª Foto de Namoro', '#5c2444', '#a84e78', '💑'),
  recent: makeSamplePhoto('Última Foto Juntos', '#1d3b5c', '#4a76a1', '❤️'),
  dinner: makeSamplePhoto('Jantar Romântico', '#783c1c', '#c47232', '🕯️'),
  perfume: makeSamplePhoto('Vale Presente', '#8f232c', '#c9963b', '🎁'),
  movie: makeSamplePhoto('Noite de Filme', '#2d244a', '#635196', '🍿')
};

const BAUBLE_COORDS = [
  { x: 51, y: 27 },
  { x: 42, y: 39 }, { x: 60, y: 38 },
  { x: 35, y: 50 }, { x: 50, y: 51 }, { x: 67, y: 50 },
  { x: 28, y: 63 }, { x: 44, y: 65 }, { x: 60, y: 64 }, { x: 74, y: 63 },
  { x: 24, y: 76 }, { x: 40, y: 77 }, { x: 56, y: 77 }, { x: 72, y: 76 }, { x: 82, y: 74 }
];

const GIFT_STYLE_NAMES = [
  'Vermelha de Bolinhas (c/ Pinha)',
  'Azul-Ardósia (c/ Coração)',
  'Rosa de Bolinhas (c/ Pinha)',
  'Rosa Clássico Suave'
];

const DEMO_CARDS = [
  {
    id: 'demo-vitoria-victor',
    roomCode: 'NATAL-AMIGOS',
    author: 'Victor',
    coupleNames: 'Victor e Vitória',
    editionText: 'nosso 1º Natal juntos',
    recipientName: 'Vitória',
    senderName: 'Victor',
    startDate: '2026-03-14',
    musicTheme: 'jingle-bells',
    customAudioData: '',
    customAudioName: '',
    letterTitle: 'Victor deixou uma carta para você',
    letterPhoto1: SAMPLE.date1,
    letterPhoto1Caption: 'nossa primeira foto de namoro',
    letterPhoto2: SAMPLE.recent,
    letterPhoto2Caption: 'nossa última foto juntos',
    letterBody: 'Escrevo essa carta pensando em como esse primeiro Natal ao seu lado já é o mais especial da minha vida. Desde o comecinho, com você eu fico mais alegre, mais feliz, e ao seu lado tudo parece menos pesado.\n\nGuardei aqui a nossa primeira foto de namoro e a nossa foto mais recente juntos, porque cada dia entre elas só aumentou a certeza de que quero celebrar muitos outros Natais com você. Que a nossa árvore cresça cada vez mais cheia de lembranças. Te amo muito!',
    ornaments: [
      { id: 'o1', title: 'Quadradinho de Natal', caption: 'Nosso primeiro Natal juntos iluminando tudo ao redor.', photo: SAMPLE.natal },
      { id: 'o2', title: 'Pôr do sol com você', caption: 'Qualquer fim de tarde fica muito mais bonito quando estou do seu lado.', photo: SAMPLE.sunset },
      { id: 'o3', title: 'Mais alegre e feliz', caption: 'Com você eu fico mais alegre, com você eu fico mais feliz todos os dias.', photo: SAMPLE.happy },
      { id: 'o4', title: 'Tudo menos pesado', caption: 'Ao seu lado tudo parece menos pesado e a vida fica muito mais leve.', photo: SAMPLE.light },
      { id: 'o5', title: 'As rosas', caption: 'Porque você merece flores e carinho em cada detalhe.', photo: SAMPLE.roses },
      { id: 'o6', title: 'O começo de tudo', caption: 'O momento em que a nossa história começou e mudou tudo para melhor.', photo: SAMPLE.date1 }
    ],
    vouchers: [
      { id: 'v1', boxStyle: 0, title: 'Jantar Romântico', subtitle: 'Uma noite inteira por minha conta no restaurante que você escolher.', photo: SAMPLE.dinner },
      { id: 'v2', boxStyle: 1, title: 'Presente à Escolha', subtitle: 'Pode escolher aquele presente especial que você está namorando há tempos!', photo: SAMPLE.perfume },
      { id: 'v3', boxStyle: 2, title: 'Noite de Filme e Pipoca', subtitle: 'Você escolhe o filme, os doces e eu garanto todo o carinho.', photo: SAMPLE.movie },
      { id: 'v4', boxStyle: 3, title: 'Passeio Especial a Dois', subtitle: 'Um dia inteiro dedicado só a nós dois do jeitinho que você quiser.', photo: SAMPLE.sunset }
    ],
    updatedAt: Date.now()
  }
];

// =========================================================================
// INDEXEDDB PERSISTENCE (COMPATIBLE WITH EXISTING SAVED CARDS & PHOTOS)
// =========================================================================
const DB_NAME = 'EstrelaNatalStudioDB';
const STORE_NAME = 'cards';

function openDB() {
  return new Promise((resolve, reject) => {
    const req = indexedDB.open(DB_NAME, 1);
    req.onupgradeneeded = (e) => {
      const db = e.target.result;
      if (!db.objectStoreNames.contains(STORE_NAME)) {
        db.createObjectStore(STORE_NAME, { keyPath: 'id' });
      }
    };
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

async function dbGetAllCards() {
  try {
    const db = await openDB();
    return await new Promise((resolve, reject) => {
      const tx = db.transaction(STORE_NAME, 'readonly');
      const req = tx.objectStore(STORE_NAME).getAll();
      req.onsuccess = () => resolve(req.result || []);
      req.onerror = () => reject(req.error);
    });
  } catch (e) { return []; }
}

async function dbSaveCard(card) {
  try {
    const db = await openDB();
    await new Promise((resolve, reject) => {
      const tx = db.transaction(STORE_NAME, 'readwrite');
      tx.objectStore(STORE_NAME).put(card);
      tx.oncomplete = () => resolve();
      tx.onerror = () => reject(tx.error);
    });
  } catch (e) {}
}

async function dbDeleteCard(id) {
  try {
    const db = await openDB();
    await new Promise((resolve, reject) => {
      const tx = db.transaction(STORE_NAME, 'readwrite');
      tx.objectStore(STORE_NAME).delete(id);
      tx.oncomplete = () => resolve();
      tx.onerror = () => reject(tx.error);
    });
  } catch (e) {}
}

// =========================================================================
// HIGH-DEFINITION PHOTO PROCESSOR (1080PX @ 92% QUALITY)
// =========================================================================
function processHighResImage(file, maxDim = 1080, quality = 0.92) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = (ev) => {
      const img = new Image();
      img.onload = () => {
        let w = img.width, h = img.height;
        if (w > maxDim || h > maxDim) {
          if (w > h) { h = Math.round((h * maxDim) / w); w = maxDim; }
          else { w = Math.round((w * maxDim) / h); h = maxDim; }
        }
        const canvas = document.createElement('canvas');
        canvas.width = w; canvas.height = h;
        const ctx = canvas.getContext('2d');
        ctx.imageSmoothingEnabled = true;
        ctx.imageSmoothingQuality = 'high';
        ctx.drawImage(img, 0, 0, w, h);
        resolve(canvas.toDataURL('image/jpeg', quality));
      };
      img.onerror = reject;
      img.src = ev.target.result;
    };
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}

// =========================================================================
// INTERACTIVE SOUND EFFECTS + CHRISTMAS MUSIC BOX + CUSTOM MP3 PLAYER
// =========================================================================
let audioCtx = null;
let musicTimer = null;
let customAudioEl = null;
let isMuted = false;

function ensureAudioCtx() {
  if (isMuted) return null;
  try {
    const AC = window.AudioContext || window.webkitAudioContext;
    if (!audioCtx) audioCtx = new AC();
    if (audioCtx.state === 'suspended') audioCtx.resume();
    return audioCtx;
  } catch (e) { return null; }
}

// 1. Subtle crisp musical tap for any UI button / arrow
function playUiClick() {
  const ctx = ensureAudioCtx();
  if (!ctx) return;
  try {
    const t = ctx.currentTime;
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = 'sine';
    osc.frequency.setValueAtTime(880, t);
    osc.frequency.exponentialRampToValueAtTime(1174.66, t + 0.045);
    gain.gain.setValueAtTime(0.001, t);
    gain.gain.exponentialRampToValueAtTime(0.055, t + 0.008);
    gain.gain.exponentialRampToValueAtTime(0.0001, t + 0.14);
    osc.connect(gain); gain.connect(ctx.destination);
    osc.start(t); osc.stop(t + 0.15);
  } catch (e) {}
}

// 2. Crystalline glass ornament chime when clicking any bauble (harmonic scale!)
function playBaubleSound(index = 0) {
  const ctx = ensureAudioCtx();
  if (!ctx) return;
  try {
    const scale = [523.25, 587.33, 659.25, 783.99, 880.00, 1046.50, 1174.66, 1318.51];
    const baseFreq = scale[index % scale.length];
    const t = ctx.currentTime;
    [baseFreq, baseFreq * 2].forEach((freq, hIdx) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = hIdx === 0 ? 'sine' : 'triangle';
      osc.frequency.setValueAtTime(freq, t);
      gain.gain.setValueAtTime(0.001, t);
      gain.gain.exponentialRampToValueAtTime(hIdx === 0 ? 0.11 : 0.04, t + 0.015);
      gain.gain.exponentialRampToValueAtTime(0.0001, t + 0.75);
      osc.connect(gain); gain.connect(ctx.destination);
      osc.start(t); osc.stop(t + 0.8);
    });
  } catch (e) {}
}

// 3. Magical ascending harp sparkle for Star & Envelope reveal
function playStarSparkle() {
  const ctx = ensureAudioCtx();
  if (!ctx) return;
  try {
    [523.25, 659.25, 783.99, 1046.5, 1318.5, 1567.98].forEach((freq, i) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'triangle';
      const t = ctx.currentTime + i * 0.055;
      osc.frequency.setValueAtTime(freq, t);
      gain.gain.setValueAtTime(0.001, t);
      gain.gain.exponentialRampToValueAtTime(0.085, t + 0.018);
      gain.gain.exponentialRampToValueAtTime(0.0001, t + 0.6);
      osc.connect(gain); gain.connect(ctx.destination);
      osc.start(t); osc.stop(t + 0.65);
    });
  } catch (e) {}
}

// 4. Festive gift box & voucher chord
function playGiftBoxSound() {
  const ctx = ensureAudioCtx();
  if (!ctx) return;
  try {
    [440, 554.37, 659.25, 880].forEach((freq, i) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = 'sine';
      const t = ctx.currentTime + i * 0.045;
      osc.frequency.setValueAtTime(freq, t);
      gain.gain.setValueAtTime(0.001, t);
      gain.gain.exponentialRampToValueAtTime(0.075, t + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, t + 0.55);
      osc.connect(gain); gain.connect(ctx.destination);
      osc.start(t); osc.stop(t + 0.6);
    });
  } catch (e) {}
}

// 5. Christmas Music Box & Custom Audio Playback
function startChristmasMusic(card) {
  stopChristmasMusic();
  if (isMuted || !card) return;

  // Check if user uploaded a custom song or pasted a custom audio URL
  const customSrc = card.customAudioData || card.customAudioUrl;
  if (customSrc) {
    try {
      customAudioEl = new Audio(customSrc);
      customAudioEl.loop = true;
      customAudioEl.volume = 0.75;
      const p = customAudioEl.play();
      if (p && p.catch) {
        p.catch(() => startBuiltInMelody(card.musicTheme));
      }
      return;
    } catch (e) {}
  }
  startBuiltInMelody(card.musicTheme);
}

function startBuiltInMelody(theme = 'jingle-bells') {
  stopBuiltInMelody();
  const ctx = ensureAudioCtx();
  if (!ctx) return;

  const melodies = {
    'jingle-bells': [
      [659.25, 0.28], [659.25, 0.28], [659.25, 0.52],
      [659.25, 0.28], [659.25, 0.28], [659.25, 0.52],
      [659.25, 0.28], [783.99, 0.28], [523.25, 0.38], [587.33, 0.22], [659.25, 0.85],
      [698.46, 0.28], [698.46, 0.28], [698.46, 0.38], [698.46, 0.22],
      [698.46, 0.28], [659.25, 0.28], [659.25, 0.28], [659.25, 0.22],
      [659.25, 0.28], [587.33, 0.28], [587.33, 0.28], [659.25, 0.28], [587.33, 0.5], [783.99, 0.65]
    ],
    'we-wish': [
      [392.00, 0.32], [523.25, 0.32], [523.25, 0.18], [587.33, 0.18], [523.25, 0.18], [493.88, 0.18],
      [440.00, 0.32], [440.00, 0.32], [440.00, 0.32], [587.33, 0.32], [587.33, 0.18], [659.25, 0.18],
      [587.33, 0.18], [523.25, 0.18], [493.88, 0.32], [392.00, 0.32], [392.00, 0.32], [659.25, 0.32],
      [659.25, 0.18], [698.46, 0.18], [659.25, 0.18], [587.33, 0.18], [523.25, 0.32], [440.00, 0.32]
    ],
    'silent-night': [
      [392.00, 0.48], [440.00, 0.22], [392.00, 0.34], [329.63, 0.68],
      [392.00, 0.48], [440.00, 0.22], [392.00, 0.34], [329.63, 0.68],
      [587.33, 0.48], [587.33, 0.34], [493.88, 0.68],
      [523.25, 0.48], [523.25, 0.34], [392.00, 0.68]
    ]
  };
  const seq = melodies[theme] || melodies['jingle-bells'];
  let idx = 0;

  function playNext() {
    if (isMuted || !audioCtx) return;
    const [freq, dur] = seq[idx % seq.length];
    idx++;
    const t = audioCtx.currentTime;
    // Celesta-like music box tone (fundamental + soft octave harmonic)
    [1, 2].forEach((mult, h) => {
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = h === 0 ? 'sine' : 'triangle';
      osc.frequency.setValueAtTime(freq * mult, t);
      gain.gain.setValueAtTime(0.001, t);
      gain.gain.exponentialRampToValueAtTime(h === 0 ? 0.065 : 0.018, t + 0.025);
      gain.gain.exponentialRampToValueAtTime(0.0001, t + dur * 1.5);
      osc.connect(gain); gain.connect(audioCtx.destination);
      osc.start(t); osc.stop(t + dur * 1.55);
    });
    musicTimer = setTimeout(playNext, dur * 1120);
  }
  playNext();
}

function stopBuiltInMelody() {
  if (musicTimer) { clearTimeout(musicTimer); musicTimer = null; }
}

function stopChristmasMusic() {
  stopBuiltInMelody();
  if (customAudioEl) {
    try { customAudioEl.pause(); customAudioEl.currentTime = 0; } catch (e) {}
    customAudioEl = null;
  }
}

// =========================================================================
// STATE
// =========================================================================
const state = {
  view: 'stage',
  giftOnlyMode: false,
  roomCode: localStorage.getItem('estrela_room') || 'NATAL-AMIGOS',
  userName: localStorage.getItem('estrela_user') || 'Victor',
  cards: [],
  activeCardId: null,
  editorStep: 1,
  saveStatus: '✓ Salvo automaticamente',
  // Stage interactive state
  treeLit: false,
  openedOrnaments: new Set(),
  openedVouchers: new Set(),
  activeOrnamentIdx: null,
  ornamentPhase: 'photo',
  activeVoucherIdx: null,
  voucherEnvelopeOpen: false,
  starModalOpen: false,
  letterOpen: false,
  finaleShown: false,
  finaleAlreadyTriggered: false,
  shareCardId: null
};

const EMBEDDED_GIFT_CARD = window.__EMBEDDED_GIFT_CARD__ || null;

function escapeHtml(str) {
  return String(str || '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

function getActiveCard() {
  return state.cards.find(c => c.id === state.activeCardId) || state.cards[0];
}

function splitCoupleNames(card) {
  const raw = card.coupleNames || `${card.senderName} e ${card.recipientName}`;
  const parts = raw.split(/\s*(?:❤️|♥|❤|&|\be\b)\s*/i).filter(Boolean);
  if (parts.length >= 2) return [parts[0], parts[1]];
  return [card.senderName || 'Victor', card.recipientName || 'Vitória'];
}

// =========================================================================
// STANDALONE PORTABLE GIFT EXPORTER (.HTML FOR GITHUB & WHATSAPP)
// =========================================================================
function buildStandaloneGiftHtml(card) {
  const safeJson = JSON.stringify(card).replace(/<\//g, '<\\/');
  const currentDocHtml = document.documentElement.outerHTML;
  const openTag = '<' + 'script>';
  const closeTag = '<' + '/script>';
  const injection = openTag + 'window.__EMBEDDED_GIFT_CARD__ = ' + safeJson + ';' + closeTag;
  const nl = String.fromCharCode(10);
  return '<!DOCTYPE html>' + nl + currentDocHtml.replace(openTag, injection + nl + openTag);
}

function downloadStandaloneGift(cardId) {
  playUiClick();
  const card = state.cards.find(c => c.id === cardId);
  if (!card) return;
  const html = buildStandaloneGiftHtml(card);
  const blob = new Blob([html], { type: 'text/html;charset=utf-8' });
  const slug = (card.coupleNames || 'presente').toLowerCase().replace(/[^a-z0-9]+/g, '-');
  const filename = `feliz-natal-${slug}.html`;
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = filename;
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 4000);
}

async function shareStandaloneGiftWhatsApp(cardId) {
  playUiClick();
  const card = state.cards.find(c => c.id === cardId);
  if (!card) return;
  const html = buildStandaloneGiftHtml(card);
  const slug = (card.coupleNames || 'presente').toLowerCase().replace(/[^a-z0-9]+/g, '-');
  const filename = `feliz-natal-${slug}.html`;
  const file = new File([html], filename, { type: 'text/html' });
  if (navigator.canShare && navigator.canShare({ files: [file] })) {
    try {
      await navigator.share({
        title: `Feliz Natal, ${card.recipientName}! 🎄✨`,
        text: `Montei uma árvore de Natal especial com as nossas fotos! Toque para abrir ✨❤️`,
        files: [file]
      });
      return;
    } catch (e) { if (e.name === 'AbortError') return; }
  }
  downloadStandaloneGift(cardId);
  alert(`Arquivo "${filename}" baixado! Envie no WhatsApp ou renomeie para index.html e suba no seu GitHub.`);
}

function exportFullStudioBackup() {
  playUiClick();
  const payload = { app: 'EstrelaDoNatal', exportedAt: new Date().toISOString(), roomCode: state.roomCode, userName: state.userName, cards: state.cards };
  const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url; a.download = `estrela-do-natal-backup-${Date.now()}.json`;
  document.body.appendChild(a); a.click(); a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 4000);
}

function triggerImportBackup() {
  playUiClick();
  const input = document.getElementById('globalBackupInput');
  input.value = '';
  input.onchange = (e) => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = async (ev) => {
      try {
        const data = JSON.parse(ev.target.result);
        const importedCards = Array.isArray(data) ? data : (data.cards || []);
        if (!importedCards.length) { alert('Nenhum cartão encontrado.'); return; }
        for (const c of importedCards) {
          await dbSaveCard(c);
          const idx = state.cards.findIndex(x => x.id === c.id);
          if (idx >= 0) state.cards[idx] = c; else state.cards.unshift(c);
        }
        render();
        alert(`✅ ${importedCards.length} cartão(ões) importado(s)!`);
      } catch (err) { alert('Erro ao ler backup JSON.'); }
    };
    reader.readAsText(file);
  };
  input.click();
}

// =========================================================================
// TIME COUNTER
// =========================================================================
function getElapsedBreakdown(dateStr) {
  const start = new Date((dateStr || '2026-03-14') + 'T00:00:00');
  const now = new Date();
  let years = now.getFullYear() - start.getFullYear();
  let months = now.getMonth() - start.getMonth();
  let days = now.getDate() - start.getDate();
  if (days < 0) {
    months--;
    days += new Date(now.getFullYear(), now.getMonth(), 0).getDate();
  }
  if (months < 0) { years--; months += 12; }
  if (years < 0) { years = 0; months = 0; days = 0; }
  const clock = [now.getHours(), now.getMinutes(), now.getSeconds()].map(v => String(v).padStart(2, '0')).join(':');
  const formattedDate = start.toLocaleDateString('pt-BR', { day: 'numeric', month: 'long', year: 'numeric' });
  return { years, months, days, clock, formattedDate };
}

let clockInterval = null;
function startLiveClock() {
  if (clockInterval) clearInterval(clockInterval);
  clockInterval = setInterval(() => {
    const el = document.getElementById('liveClockSpan');
    const card = getActiveCard();
    if (el && card) el.textContent = getElapsedBreakdown(card.startDate).clock;
  }, 1000);
}

// =========================================================================
// SNOWFALL + 4-POINT GOLDEN SKY SPARKLES + STARDUST BURST CANVAS
// =========================================================================
let fxAnimId = null;
let flakes = [];
let skyStars = [];
let sparks = [];

function triggerStardust(cx, cy, count = 65) {
  const cols = ['#fff6d6', '#f7d682', '#e0a944', '#ffffff'];
  for (let i = 0; i < count; i++) {
    const a = Math.random() * Math.PI * 2;
    const sp = Math.random() * 5.2 + 1.4;
    sparks.push({
      x: cx, y: cy, vx: Math.cos(a) * sp, vy: Math.sin(a) * sp - 1,
      r: Math.random() * 3.2 + 1.1, life: 1, decay: Math.random() * 0.02 + 0.012,
      col: cols[Math.floor(Math.random() * cols.length)]
    });
  }
}

function drawFourPointStar(ctx, x, y, r, alpha) {
  ctx.save();
  ctx.translate(x, y);
  ctx.fillStyle = `rgba(255, 244, 198, ${alpha})`;
  ctx.beginPath();
  ctx.moveTo(0, -r * 2.4);
  ctx.quadraticCurveTo(0, 0, r * 2.4, 0);
  ctx.quadraticCurveTo(0, 0, 0, r * 2.4);
  ctx.quadraticCurveTo(0, 0, -r * 2.4, 0);
  ctx.quadraticCurveTo(0, 0, 0, -r * 2.4);
  ctx.fill();
  ctx.restore();
}

function initSnowFx() {
  if (fxAnimId) cancelAnimationFrame(fxAnimId);
  const canvas = document.getElementById('snowFxCanvas');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  let w = canvas.width = window.innerWidth;
  let h = canvas.height = window.innerHeight;
  window.onresize = () => {
    const c = document.getElementById('snowFxCanvas');
    if (c) { w = c.width = window.innerWidth; h = c.height = window.innerHeight; }
  };

  flakes = Array.from({ length: 88 }, () => {
    const d = Math.random();
    return {
      x: Math.random() * w, y: Math.random() * h, d,
      r: d * 2.8 + 0.9, vy: d * 1.1 + 0.3, vx: (Math.random() - 0.5) * 0.4,
      ph: Math.random() * Math.PI * 2, a: d * 0.5 + 0.35
    };
  });

  // Delicate 4-point twinkling stars in upper twilight sky (matching image 13!)
  skyStars = Array.from({ length: 14 }, () => ({
    x: Math.random() * w,
    y: Math.random() * (h * 0.42),
    r: Math.random() * 2.4 + 1.4,
    ph: Math.random() * Math.PI * 2
  }));

  function tick() {
    ctx.clearRect(0, 0, w, h);
    const mult = state.treeLit ? 1.4 : 0.65;

    for (const st of skyStars) {
      st.ph += 0.03;
      const al = (0.35 + 0.6 * Math.abs(Math.sin(st.ph))) * (state.treeLit ? 0.85 : 0.65);
      drawFourPointStar(ctx, st.x, st.y, st.r, al);
    }

    for (const f of flakes) {
      f.ph += 0.02;
      f.y += f.vy * mult;
      f.x += f.vx + Math.sin(f.ph) * 0.35;
      if (f.y > h + 6) { f.y = -6; f.x = Math.random() * w; }
      if (f.x > w + 6) f.x = -6;
      if (f.x < -6) f.x = w + 6;
      ctx.beginPath();
      ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
      ctx.fillStyle = `rgba(255, 255, 255, ${f.a})`;
      ctx.fill();
    }

    for (let i = sparks.length - 1; i >= 0; i--) {
      const s = sparks[i];
      s.x += s.vx; s.y += s.vy; s.vy += 0.07; s.vx *= 0.985; s.life -= s.decay;
      if (s.life <= 0) { sparks.splice(i, 1); continue; }
      ctx.save();
      ctx.globalAlpha = s.life;
      ctx.fillStyle = s.col;
      ctx.shadowBlur = 8; ctx.shadowColor = s.col;
      ctx.beginPath(); ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2); ctx.fill();
      ctx.restore();
    }
    fxAnimId = requestAnimationFrame(tick);
  }
  tick();
}

let parallaxBound = false;
function bindParallax() {
  if (parallaxBound) return;
  parallaxBound = true;
  function setTilt(rx, ry) {
    const el = document.getElementById('treeBox3D');
    if (el && state.view === 'stage' && state.treeLit) {
      el.style.transform = `rotateX(${rx.toFixed(2)}deg) rotateY(${ry.toFixed(2)}deg)`;
    }
  }
  window.addEventListener('pointermove', (e) => {
    const nx = e.clientX / window.innerWidth - 0.5;
    const ny = e.clientY / window.innerHeight - 0.5;
    setTilt(-ny * 7, nx * 9);
  }, { passive: true });
  window.addEventListener('deviceorientation', (e) => {
    if (e.gamma === null || e.beta === null) return;
    setTilt(-Math.max(-7, Math.min(7, (e.beta - 45) * 0.2)), Math.max(-9, Math.min(9, e.gamma * 0.32)));
  }, { passive: true });
}

// =========================================================================
// MUTATIONS & NAVIGATION (ADD / REMOVE GIFTS & ORNAMENTS + CUSTOM MUSIC)
// =========================================================================
async function persistCard(card) {
  card.updatedAt = Date.now();
  state.saveStatus = 'Salvando...';
  await dbSaveCard(card);
  state.saveStatus = '✓ Salvo automaticamente';
  const b = document.getElementById('saveStatusBadge');
  if (b) b.textContent = state.saveStatus;
}

function addGiftVoucher() {
  playGiftBoxSound();
  const card = getActiveCard();
  if (!card) return;
  const nextStyle = card.vouchers.length % ASSETS.gifts.length;
  card.vouchers.push({
    id: 'v-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5),
    boxStyle: nextStyle,
    title: `Presente Especial #${card.vouchers.length + 1}`,
    subtitle: 'Válido para um desejo especial escolhido por você!',
    photo: SAMPLE.perfume
  });
  persistCard(card);
  render();
}

function removeGiftVoucher(idx) {
  playUiClick();
  const card = getActiveCard();
  if (!card) return;
  card.vouchers.splice(idx, 1);
  persistCard(card);
  render();
}

function addOrnamentBauble() {
  playBaubleSound(0);
  const card = getActiveCard();
  if (!card) return;
  if (card.ornaments.length >= 15) {
    alert('A árvore comporta até 15 bolas fotográficas.');
    return;
  }
  card.ornaments.push({
    id: 'o-' + Date.now() + '-' + Math.random().toString(36).slice(2, 5),
    title: `Lembrança #${card.ornaments.length + 1}`,
    caption: 'Um momento inesquecível guardado na nossa árvore.',
    photo: SAMPLE.natal
  });
  persistCard(card);
  render();
}

function removeOrnamentBauble(idx) {
  playUiClick();
  const card = getActiveCard();
  if (!card || card.ornaments.length <= 1) return;
  card.ornaments.splice(idx, 1);
  persistCard(card);
  render();
}

function triggerCustomAudioUpload() {
  playUiClick();
  const input = document.getElementById('globalAudioInput');
  input.value = '';
  input.onchange = (e) => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    if (file.size > 14 * 1024 * 1024) {
      alert('Escolha um arquivo de áudio de até 14 MB (MP3/M4A) para garantir que abra rápido no celular.');
      return;
    }
    const reader = new FileReader();
    reader.onload = async (ev) => {
      const card = getActiveCard();
      if (!card) return;
      card.customAudioData = ev.target.result;
      card.customAudioName = file.name;
      await persistCard(card);
      render();
      if (state.treeLit && !isMuted) startChristmasMusic(card);
    };
    reader.readAsDataURL(file);
  };
  input.click();
}

async function clearCustomAudio() {
  playUiClick();
  const card = getActiveCard();
  if (!card) return;
  card.customAudioData = '';
  card.customAudioName = '';
  card.customAudioUrl = '';
  await persistCard(card);
  render();
  if (state.treeLit && !isMuted) startChristmasMusic(card);
}

function createNewCard(preset = 'couple') {
  playUiClick();
  const presets = {
    couple: {
      coupleNames: `${state.userName} e Amor`, editionText: 'nosso 1º Natal juntos',
      recipientName: 'Meu Amor', senderName: state.userName,
      letterTitle: `${state.userName} deixou uma carta para você`,
      letterBody: 'Cada momento ao seu lado torna a minha vida muito mais leve e feliz. Que este Natal seja apenas mais um de infinitos que vamos celebrar juntos.\n\nTe amo muito!'
    },
    family: {
      coupleNames: `Família ${state.userName}`, editionText: 'nosso Natal em família',
      recipientName: 'Família', senderName: state.userName,
      letterTitle: `Uma carta de Natal de ${state.userName}`,
      letterBody: 'Obrigado por serem meu porto seguro, minha alegria e minha inspiração todos os dias.\n\nFeliz Natal para todos nós!'
    },
    friend: {
      coupleNames: `${state.userName} & Amizade`, editionText: 'Feliz Natal, amigo(a)',
      recipientName: 'Amigo(a)', senderName: state.userName,
      letterTitle: `${state.userName} preparou uma surpresa para você`,
      letterBody: 'Amizade verdadeira deixa qualquer ano mais bonito. Obrigado por estar sempre por perto!\n\nFeliz Natal e um ano novo incrível!'
    }
  };
  const p = presets[preset] || presets.couple;
  const newCard = {
    id: 'card-' + Date.now(), roomCode: state.roomCode, author: state.userName,
    coupleNames: p.coupleNames, editionText: p.editionText,
    recipientName: p.recipientName, senderName: p.senderName,
    startDate: '2026-03-14', musicTheme: 'jingle-bells',
    customAudioData: '', customAudioName: '', customAudioUrl: '',
    letterTitle: p.letterTitle, letterBody: p.letterBody,
    letterPhoto1: SAMPLE.date1, letterPhoto1Caption: 'o começo de tudo',
    letterPhoto2: SAMPLE.recent, letterPhoto2Caption: 'nosso momento atual',
    ornaments: [
      { id: 'o1', title: 'Quadradinho de Natal', caption: 'Uma lembrança inesquecível.', photo: SAMPLE.natal },
      { id: 'o2', title: 'Pôr do sol juntos', caption: 'Dias felizes que quero repetir mil vezes.', photo: SAMPLE.sunset },
      { id: 'o3', title: 'Mais feliz com você', caption: 'Sempre juntos em cada conquista.', photo: SAMPLE.happy }
    ],
    vouchers: [
      { id: 'v1', boxStyle: 0, title: 'Jantar Romântico', subtitle: 'Válido para uma noite especial no seu lugar favorito!', photo: SAMPLE.dinner },
      { id: 'v2', boxStyle: 1, title: 'Presente Especial', subtitle: 'Pode escolher o mimo que você quiser.', photo: SAMPLE.perfume }
    ],
    updatedAt: Date.now()
  };
  state.cards.unshift(newCard);
  persistCard(newCard);
  openEditor(newCard.id, 1);
}

function duplicateCard(cardId) {
  playUiClick();
  const orig = state.cards.find(c => c.id === cardId);
  if (!orig) return;
  const copy = JSON.parse(JSON.stringify(orig));
  copy.id = 'card-' + Date.now();
  copy.author = state.userName; copy.roomCode = state.roomCode;
  copy.coupleNames = orig.coupleNames + ' (Cópia)';
  state.cards.unshift(copy);
  persistCard(copy); render();
}

async function deleteCard(cardId) {
  playUiClick();
  if (state.cards.length <= 1) { alert('Mantenha pelo menos 1 cartão no mural.'); return; }
  if (!confirm('Deseja excluir este cartão?')) return;
  state.cards = state.cards.filter(c => c.id !== cardId);
  await dbDeleteCard(cardId);
  render();
}

function openEditor(cardId, step = 1) {
  playUiClick();
  stopChristmasMusic();
  state.activeCardId = cardId; state.editorStep = step; state.view = 'editor';
  render();
}

function openStage(cardId, giftMode = false) {
  playUiClick();
  state.activeCardId = cardId;
  state.giftOnlyMode = giftMode;
  state.view = 'stage';
  state.treeLit = false;
  state.openedOrnaments = new Set();
  state.openedVouchers = new Set();
  state.activeOrnamentIdx = null;
  state.activeVoucherIdx = null;
  state.voucherEnvelopeOpen = false;
  state.starModalOpen = false;
  state.letterOpen = false;
  state.finaleShown = false;
  state.finaleAlreadyTriggered = false;
  render();
  setTimeout(() => { initSnowFx(); bindParallax(); }, 40);
  startLiveClock();
}

function backToMural() {
  playUiClick();
  stopChristmasMusic();
  state.view = 'mural';
  render();
}

// Photo uploaders
function triggerSinglePhoto(targetType, index) {
  playUiClick();
  const input = document.getElementById('globalSinglePhotoInput');
  input.value = '';
  input.onchange = async (e) => {
    const file = e.target.files && e.target.files[0];
    if (!file) return;
    const card = getActiveCard();
    if (!card) return;
    const hd = await processHighResImage(file, 1080, 0.92);
    if (targetType === 'ornament' && card.ornaments[index]) card.ornaments[index].photo = hd;
    else if (targetType === 'voucher' && card.vouchers[index]) card.vouchers[index].photo = hd;
    else if (targetType === 'letter1') card.letterPhoto1 = hd;
    else if (targetType === 'letter2') card.letterPhoto2 = hd;
    await persistCard(card);
    render();
  };
  input.click();
}

function triggerMultiOrnamentPhotos() {
  playUiClick();
  const input = document.getElementById('globalMultiPhotoInput');
  input.value = '';
  input.onchange = async (e) => {
    const files = Array.from(e.target.files || []);
    if (!files.length) return;
    const card = getActiveCard();
    if (!card) return;
    for (const f of files) {
      if (card.ornaments.length >= 15) break;
      const hd = await processHighResImage(f, 1080, 0.92);
      card.ornaments.push({
        id: 'o-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
        title: `Lembrança #${card.ornaments.length + 1}`,
        caption: 'Um momento especial guardado na nossa árvore.',
        photo: hd
      });
    }
    await persistCard(card);
    render();
  };
  input.click();
}

// =========================================================================
// STAGE INTERACTIONS (EVERY CLICK HAS MUSICAL SOUND + SMOOTH TRANSITIONS)
// =========================================================================
function lightUpTree() {
  const card = getActiveCard();
  state.treeLit = true;
  playStarSparkle();
  startChristmasMusic(card);
  render();
  setTimeout(() => {
    initSnowFx();
    triggerStardust(window.innerWidth / 2, window.innerHeight * 0.24, 95);
  }, 40);
}

function openStarCounter() {
  playStarSparkle();
  state.starModalOpen = true;
  state.letterOpen = false;
  render();
}

let baubleRevealTimer = null;
function openOrnament(idx, skipSwing = false) {
  if (baubleRevealTimer) clearTimeout(baubleRevealTimer);
  const wasUnseen = !state.openedOrnaments.has(idx);
  state.activeOrnamentIdx = idx;
  state.openedOrnaments.add(idx);
  playBaubleSound(idx);

  if (wasUnseen && !skipSwing) {
    state.ornamentPhase = 'bauble';
    render();
    baubleRevealTimer = setTimeout(() => {
      if (state.activeOrnamentIdx === idx) {
        state.ornamentPhase = 'photo';
        triggerStardust(window.innerWidth / 2, window.innerHeight / 2, 36);
        render();
      }
    }, 640);
  } else {
    state.ornamentPhase = 'photo';
    render();
  }
}

function openGiftBox(idx) {
  playGiftBoxSound();
  state.activeVoucherIdx = idx;
  state.openedVouchers.add(idx);
  state.voucherEnvelopeOpen = false;
  render();
}

function openVoucherFromEnvelope() {
  playStarSparkle();
  triggerStardust(window.innerWidth / 2, window.innerHeight * 0.45, 55);
  state.voucherEnvelopeOpen = true;
  render();
}

function closeAllModals() {
  playUiClick();
  if (baubleRevealTimer) clearTimeout(baubleRevealTimer);
  const card = getActiveCard();
  state.activeOrnamentIdx = null;
  state.activeVoucherIdx = null;
  state.starModalOpen = false;
  state.letterOpen = false;
  state.voucherEnvelopeOpen = false;

  const total = card.ornaments.length + card.vouchers.length;
  const opened = state.openedOrnaments.size + state.openedVouchers.size;
  if (state.treeLit && total > 0 && opened >= total && !state.finaleAlreadyTriggered) {
    state.finaleAlreadyTriggered = true;
    state.finaleShown = true;
    playStarSparkle();
    triggerStardust(window.innerWidth / 2, window.innerHeight * 0.4, 110);
  }
  render();
}

// =========================================================================
// FAIRY LIGHTS OVERLAY SVG
// =========================================================================
function renderFairyLightsSvg() {
  const lights = [
    [48,22,4.5,'a'],[54,26,4,'b'],[44,32,4.5,'b'],[53,33,5,'a'],[61,35,4.2,'b'],
    [37,43,4.8,'a'],[46,45,5,'b'],[56,46,4.8,'a'],[65,44,4.5,'b'],
    [31,55,5,'b'],[41,57,5.2,'a'],[52,58,5.2,'b'],[62,57,5,'a'],[71,55,4.8,'b'],
    [25,68,5.2,'a'],[36,70,5.5,'b'],[47,71,5.2,'a'],[58,70,5.5,'b'],[68,69,5.2,'a'],[77,67,4.8,'b'],
    [20,80,5.2,'b'],[32,82,5.5,'a'],[44,83,5.2,'b'],[56,83,5.5,'a'],[68,82,5.2,'b'],[80,79,5,'a']
  ];
  return `
  <svg class="fairy-lights-svg" viewBox="0 0 100 100" preserveAspectRatio="none">
    <defs>
      <radialGradient id="lg" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="#fffdf0" stop-opacity="1"/>
        <stop offset="38%" stop-color="#ffe79e" stop-opacity="0.82"/>
        <stop offset="100%" stop-color="#ffd56b" stop-opacity="0"/>
      </radialGradient>
    </defs>
    <path d="M40 31 Q50 36 61 32 M32 45 Q50 51 67 44 M26 59 Q50 67 74 58 M20 73 Q50 82 81 72"
      stroke="rgba(255, 232, 168, 0.34)" stroke-width="0.35" fill="none"/>
    ${lights.map(([x, y, r, cls]) => `
      <circle class="fl-${cls}" cx="${x}" cy="${y}" r="${r * 0.52}" fill="url(#lg)"/>
      <circle class="fl-${cls}" cx="${x}" cy="${y}" r="${r * 0.14}" fill="#ffffff"/>
    `).join('')}
  </svg>`;
}

// =========================================================================
// RENDER VIEWS
// =========================================================================
function renderStage() {
  const card = getActiveCard();
  if (!card) return renderMural();
  const [name1, name2] = splitCoupleNames(card);
  const totalSurprises = card.ornaments.length + card.vouchers.length;
  const remaining = Math.max(0, totalSurprises - (state.openedOrnaments.size + state.openedVouchers.size));
  const elapsed = getElapsedBreakdown(card.startDate);

  return `
  <div class="stage ${state.treeLit ? 'lit' : ''}">
    <img class="bg-night-img" src="${ASSETS.nightSky}" alt="" />
    <img class="bg-day-img" src="${ASSETS.dayLandscape}" alt="" />
    <canvas id="snowFxCanvas"></canvas>

    <div class="stage-topbar">
      <button class="icon-btn" onclick="isMuted=!isMuted; playUiClick(); if(isMuted) stopChristmasMusic(); else if(state.treeLit) startChristmasMusic(getActiveCard()); render();" title="Som e Música">
        ${isMuted ? '🔇 Mudo' : '🔔 Som'}
      </button>
      <div style="display:flex; gap:6px;">
        ${!state.giftOnlyMode ? `
          <button class="icon-btn" onclick="openEditor('${card.id}', 1)">✏️ Editar</button>
          <button class="icon-btn" onclick="backToMural()">👥 Mural</button>
          <button class="icon-btn" onclick="playUiClick(); state.shareCardId='${card.id}'; render();">📲 Enviar</button>
        ` : ''}
      </div>
    </div>

    <!-- NIGHT INTRO -->
    <div class="night-intro">
      <button class="intro-star-wrap" onclick="lightUpTree()" aria-label="Acender a árvore">
        <div class="intro-star-rays"></div>
        <img class="intro-star-img" src="${ASSETS.star}" alt="Estrela" />
        <svg class="curved-arrow" viewBox="0 0 68 56" fill="none">
          <path d="M56 8 C58 26 42 40 12 36" stroke="rgba(255,250,242,0.9)" stroke-width="2" stroke-linecap="round"/>
          <path d="M20 29 L11 36 L20 42" stroke="rgba(255,250,242,0.9)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>

      <p class="intro-top-line">Feliz Natal, meu amor</p>
      <h1 class="intro-couple">
        <span>${escapeHtml(name1)}</span>
        <svg class="painted-heart" viewBox="0 0 36 32" fill="none">
          <defs>
            <linearGradient id="hGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#df5d6c"/>
              <stop offset="55%" stop-color="#b82c3b"/>
              <stop offset="100%" stop-color="#871925"/>
            </linearGradient>
          </defs>
          <path d="M18 30 C18 30 3 20.5 3 10.5 C3 5.2 7.2 1.5 12 1.5 C15 1.5 17 3.2 18 5.2 C19 3.2 21 1.5 24 1.5 C28.8 1.5 33 5.2 33 10.5 C33 20.5 18 30 18 30 Z" fill="url(#hGrad)"/>
        </svg>
        <span>${escapeHtml(name2)}</span>
      </h1>
      <p class="intro-edition">${escapeHtml(card.editionText || 'nosso 1º Natal juntos')}</p>
      <p class="intro-signature">com amor, ${escapeHtml(card.senderName)}</p>
      <div class="intro-tap-cue" onclick="lightUpTree()" style="cursor:pointer;">Toque na estrela para acender</div>
    </div>

    <!-- DAY HEADER (EXACTLY MATCHING watermarked_img_11449865549382386961.jpg) -->
    <div class="day-header">
      <h2 class="day-title">
        <span>${escapeHtml(name1)}</span>
        <svg class="painted-heart" style="width:26px;height:24px;" viewBox="0 0 36 32" fill="none">
          <path d="M18 30 C18 30 3 20.5 3 10.5 C3 5.2 7.2 1.5 12 1.5 C15 1.5 17 3.2 18 5.2 C19 3.2 21 1.5 24 1.5 C28.8 1.5 33 5.2 33 10.5 C33 20.5 18 30 18 30 Z" fill="#c43846"/>
        </svg>
        <span>${escapeHtml(name2)}</span>
      </h2>
      <p class="day-sub">
        ${remaining > 0
          ? (remaining === totalSurprises
              ? `${escapeHtml(card.senderName)} escondeu surpresas nesta árvore`
              : `Ainda tem ${remaining} ${remaining === 1 ? 'surpresa esperando' : 'surpresas esperando'} por você`)
          : `Você descobriu todas as surpresas ✨`}
      </p>
    </div>

    <!-- GROUNDED WATERCOLOR TREE & GIFTS WORLD -->
    <div class="tree-world">
      <div id="treeBox3D" class="tree-box">
        <button class="tree-top-star" onclick="openStarCounter()" title="Abrir carta e contador na estrela">
          <div class="tree-top-star-rays"></div>
          <img src="${ASSETS.star}" alt="Estrela" />
        </button>

        <img class="tree-art-img" src="${ASSETS.tree}" alt="Árvore de Natal em Aquarela" />
        ${renderFairyLightsSvg()}

        ${card.ornaments.map((o, idx) => {
          const pos = BAUBLE_COORDS[idx % BAUBLE_COORDS.length];
          const isOpened = state.openedOrnaments.has(idx);
          const baubleSrc = ASSETS.baubles[idx % ASSETS.baubles.length];
          return `
          <button class="bauble-node ${!isOpened ? 'unseen' : ''}"
            style="left:${pos.x}%; top:${pos.y}%; animation-delay:${(idx % 5) * 0.35}s;"
            onclick="openOrnament(${idx})" title="${escapeHtml(o.title)}">
            ${!isOpened
              ? `<img class="bauble-paint-img" src="${baubleSrc}" alt="Bola surpresa" />`
              : `<div class="bauble-gold-cap"></div><div class="bauble-photo-wrap"><img src="${o.photo}" alt="${escapeHtml(o.title)}" /></div>`}
          </button>`;
        }).join('')}
      </div>

      ${card.vouchers.length > 0 ? `
        <div class="gifts-base">
          ${card.vouchers.map((v, idx) => {
            const styleIdx = (typeof v.boxStyle === 'number') ? v.boxStyle : idx;
            const gSrc = ASSETS.gifts[styleIdx % ASSETS.gifts.length];
            const isOpened = state.openedVouchers.has(idx);
            return `
            <button class="gift-btn ${!isOpened ? 'unseen' : ''}" style="animation-delay:${idx * 0.38}s;"
              onclick="openGiftBox(${idx})" title="Abrir presente">
              <img src="${gSrc}" alt="Presente" />
            </button>`;
          }).join('')}
        </div>
      ` : ''}
    </div>

    ${state.starModalOpen ? renderStarModal(card, elapsed) : ''}
    ${state.activeOrnamentIdx !== null ? renderOrnamentModal(card) : ''}
    ${state.activeVoucherIdx !== null ? renderVoucherModal(card) : ''}
    ${state.finaleShown ? renderFinaleModal(card) : ''}
  </div>`;
}

function renderStarModal(card, elapsed) {
  const stampPhoto = card.letterPhoto1 || (card.ornaments[0] && card.ornaments[0].photo) || SAMPLE.date1;
  const p1Photo = card.letterPhoto1 || (card.ornaments[0] && card.ornaments[0].photo);
  const p2Photo = card.letterPhoto2 || (card.ornaments[card.ornaments.length - 1] && card.ornaments[card.ornaments.length - 1].photo);
  const paragraphs = (card.letterBody || '').split(/\n+/).filter(Boolean);

  return `
  <div class="milky-modal" onclick="if(event.target===this) closeAllModals()">
    <button class="close-circle" onclick="closeAllModals()">✕</button>
    ${!state.letterOpen ? `
      <div class="star-screen">
        <img class="star-counter-top" src="${ASSETS.star}" alt="Estrela" />
        <p class="star-shine-lbl">Nossa estrela brilha há</p>

        <div class="editorial-counter">
          <div>
            <div class="ec-num">${elapsed.years}</div>
            <div class="ec-lbl">${elapsed.years === 1 ? 'ANO' : 'ANOS'}</div>
          </div>
          <div>
            <div class="ec-num">${elapsed.months}</div>
            <div class="ec-lbl">${elapsed.months === 1 ? 'MÊS' : 'MESES'}</div>
          </div>
          <div>
            <div class="ec-num">${elapsed.days}</div>
            <div class="ec-lbl">${elapsed.days === 1 ? 'DIA' : 'DIAS'}</div>
          </div>
        </div>

        <div class="ec-clock-row">
          <span>e contando</span>
          <span id="liveClockSpan" class="ec-clock-val">${elapsed.clock}</span>
        </div>
        <p class="ec-since">desde ${elapsed.formattedDate}</p>
        <p class="ec-letter-cta">${escapeHtml(card.letterTitle)}</p>

        <div class="postal-envelope" onclick="state.letterOpen=true; playStarSparkle(); render();">
          <div class="holly-corner">🌿</div>
          <div class="postal-inner">
            <div class="twine-h"></div>
            <div class="twine-v"></div>
            <div class="twine-knot"></div>
            <div class="postmark">
              <span>CORREIO</span>
              <span style="font-size:11px;">★</span>
              <span>NATAL 2026</span>
            </div>
            <div class="photo-stamp"><img src="${stampPhoto}" alt="Selo" /></div>
            <div class="postal-address">
              <div><span class="postal-to">para</span><span class="postal-name">${escapeHtml(card.recipientName)}</span></div>
              <div class="postal-from">com amor, de ${escapeHtml(card.senderName)}</div>
            </div>
          </div>
        </div>
        <p style="font-size:12px; color:#8f847b; margin-top:14px;">Toque no envelope para ler a carta</p>
      </div>
    ` : `
      <div class="letter-paper">
        <div class="letter-frame">
          <img class="letter-garland-img" src="${ASSETS.garland}" alt="Guirlanda" />
          <div class="letter-date">Natal de 2026</div>
          <h3 class="letter-salutation">${escapeHtml(card.recipientName)},</h3>
          <div class="letter-prose">
            ${paragraphs.map((p, i) => `
              <p>${escapeHtml(p)}</p>
              ${i === 0 && p1Photo ? `
                <figure class="letter-polaroid">
                  <img src="${p1Photo}" alt="" />
                  <figcaption>${escapeHtml(card.letterPhoto1Caption || 'o começo de tudo')}</figcaption>
                </figure>
              ` : ''}
              ${i === 1 && p2Photo ? `
                <figure class="letter-polaroid right">
                  <img src="${p2Photo}" alt="" />
                  <figcaption>${escapeHtml(card.letterPhoto2Caption || 'nosso momento atual')}</figcaption>
                </figure>
              ` : ''}
            `).join('')}
            ${paragraphs.length === 1 && p2Photo ? `
              <figure class="letter-polaroid right">
                <img src="${p2Photo}" alt="" />
                <figcaption>${escapeHtml(card.letterPhoto2Caption || 'nosso momento atual')}</figcaption>
              </figure>
            ` : ''}
          </div>
          <div class="letter-sign">Com amor, ${escapeHtml(card.senderName)}</div>
        </div>
      </div>
    `}
  </div>`;
}

function renderOrnamentModal(card) {
  const idx = state.activeOrnamentIdx;
  const item = card.ornaments[idx];
  if (!item) return '';
  const total = card.ornaments.length;
  const prevIdx = (idx - 1 + total) % total;
  const nextIdx = (idx + 1) % total;
  const baubleSrc = ASSETS.baubles[idx % ASSETS.baubles.length];

  return `
  <div class="milky-modal" onclick="if(event.target===this) closeAllModals()">
    <button class="close-circle" onclick="closeAllModals()">✕</button>
    <div class="bauble-reveal-stage">
      ${state.ornamentPhase === 'bauble' ? `
        <div class="bauble-zoom-anim">
          <img src="${baubleSrc}" style="width:190px; height:auto; filter:drop-shadow(0 18px 26px rgba(0,0,0,0.22));" alt="" />
        </div>
      ` : `
        <div class="photo-reveal-card">
          <div class="photo-reveal-frame">
            <img src="${item.photo}" alt="${escapeHtml(item.title)}" />
          </div>
          <h3 class="photo-reveal-title">${escapeHtml(item.title)}</h3>
          <p class="photo-reveal-caption">${escapeHtml(item.caption)}</p>
          <div class="carousel-controls">
            <button class="btn btn-outline btn-sm" onclick="openOrnament(${prevIdx}, true)">‹ Anterior</button>
            <span style="font-size:12px; font-weight:700; color:var(--ink-muted);">${idx + 1} de ${total}</span>
            <button class="btn btn-primary btn-sm" onclick="openOrnament(${nextIdx}, true)">Próxima ›</button>
          </div>
        </div>
      `}
    </div>
  </div>`;
}

function renderVoucherModal(card) {
  const idx = state.activeVoucherIdx;
  const v = card.vouchers[idx];
  if (!v) return '';

  return `
  <div class="milky-modal" onclick="if(event.target===this) closeAllModals()">
    <button class="close-circle" onclick="closeAllModals()">✕</button>
    ${!state.voucherEnvelopeOpen ? `
      <div class="wax-envelope-wrap" onclick="openVoucherFromEnvelope()">
        <div class="wax-envelope-box">
          <div class="wax-envelope-flap"></div>
          <div class="wax-seal-star">★</div>
          <div class="wax-to-text">Para ${escapeHtml(card.recipientName)}</div>
        </div>
        <p style="font-size:12.5px; color:#7a6f66; margin-top:14px;">Toque no lacre de cera para abrir o vale</p>
      </div>
    ` : `
      <div class="vale-ticket">
        <div class="vale-inner">
          <div class="vale-year"><span>✦</span><span>NATAL DE 2026</span><span>✦</span></div>
          <h2 class="vale-big-word">Vale</h2>
          <p class="vale-intro-sub">Este vale dá direito a</p>
          <div class="vale-photo-box">
            <img src="${v.photo}" alt="${escapeHtml(v.title)}" />
          </div>
          <h3 class="vale-item-title">${escapeHtml(v.title)}</h3>
          <p class="vale-item-desc">${escapeHtml(v.subtitle)}</p>
          <div class="vale-sign-row">
            <div class="vale-sign-val"><span>PARA</span><strong>${escapeHtml(card.recipientName)}</strong></div>
            <div class="vale-sign-val"><span>DE</span><strong>${escapeHtml(card.senderName)}</strong></div>
          </div>
        </div>
        <div class="vale-ribbon-footer">
          <span>Nº 0${idx + 1}</span>
          <span>✦</span>
          <span>VÁLIDO PARA SEMPRE</span>
        </div>
      </div>
    `}
  </div>`;
}

function renderFinaleModal(card) {
  return `
  <div class="dark-modal" onclick="if(event.target===this) { playUiClick(); state.finaleShown=false; render(); }">
    <div class="finale-wrap">
      <div class="finale-card">
        <div class="finale-inner">
          <div class="finale-wreath-wrap">
            <img class="finale-wreath-img" src="${ASSETS.wreath}" alt="Guirlanda" />
            <img class="finale-star-inside" src="${ASSETS.star}" alt="Estrela" />
          </div>
          <p class="finale-kicker">A nossa árvore está completa</p>
          <h2 class="finale-title">Feliz Natal, ${escapeHtml(card.recipientName)}</h2>
          <p class="finale-text">
            Que venham muitos Natais com a nossa árvore cada vez mais cheia de lembranças. Te amo!
          </p>
          <p class="finale-sign">Com amor, ${escapeHtml(card.senderName)}</p>
        </div>
      </div>
      <button class="finale-back-btn" onclick="playUiClick(); state.finaleShown=false; render();">Voltar para a árvore</button>
    </div>
  </div>`;
}

function renderMural() {
  const roomCards = state.cards.filter(c =>
    !state.roomCode.trim() || (c.roomCode || '').toUpperCase() === state.roomCode.trim().toUpperCase()
  );
  return `
  <div class="app-shell">
    <header class="topbar">
      <div class="brand">
        <div class="brand-star"><img src="${ASSETS.star}" alt="" /></div>
        <div>
          <div class="brand-title">Estrela do Natal</div>
          <div class="brand-sub">Estúdio Colaborativo de Natal</div>
        </div>
      </div>
      <button class="btn btn-primary" onclick="createNewCard('couple')">+ Criar Árvore</button>
    </header>
    <main class="container">
      <section class="hero-card" style="background-image:url('${ASSETS.nightSky}');">
        <div class="hero-inner">
          <span class="hero-badge">🎨 Estética Aquarela Editorial • Som Interativo</span>
          <h1 class="hero-title">Uma árvore só de vocês, <em>cheia de surpresas.</em></h1>
          <p class="hero-desc">
            Adicione ou apague presentes e bolinhas livremente, escolha melodias de Natal ou suba sua própria música (MP3), e gere o presente pronto para enviar no WhatsApp ou publicar no GitHub.
          </p>
          <div style="display:flex; flex-wrap:wrap; gap:8px;">
            <button class="btn btn-gold" onclick="createNewCard('couple')">💑 Modelo Casal</button>
            <button class="btn btn-outline" onclick="createNewCard('family')">👨‍👩‍👧‍👦 Modelo Família</button>
            <button class="btn btn-outline" onclick="createNewCard('friend')">🥂 Modelo Amigos</button>
          </div>
        </div>
      </section>

      <section class="room-bar">
        <div class="room-fields">
          <div>
            <div style="font-size:10.5px;font-weight:700;color:var(--ink-muted);margin-bottom:3px;">SEU NOME</div>
            <input class="input-mini" value="${escapeHtml(state.userName)}" onchange="state.userName=this.value; localStorage.setItem('estrela_user', this.value);" />
          </div>
          <div>
            <div style="font-size:10.5px;font-weight:700;color:var(--ink-muted);margin-bottom:3px;">SALA DO GRUPO</div>
            <input class="input-mini" value="${escapeHtml(state.roomCode)}" oninput="state.roomCode=this.value.toUpperCase(); localStorage.setItem('estrela_room', state.roomCode); render();" />
          </div>
        </div>
        <div style="display:flex; gap:6px; flex-wrap:wrap;">
          <button class="btn btn-outline btn-sm" onclick="exportFullStudioBackup()">💾 Backup (.JSON)</button>
          <button class="btn btn-outline btn-sm" onclick="triggerImportBackup()">📂 Importar</button>
        </div>
      </section>

      <div class="section-head">
        <h2 class="section-title">Árvores do Grupo (${roomCards.length})</h2>
      </div>

      <div class="cards-grid">
        ${roomCards.map(c => {
          const p1 = (c.ornaments[0] && c.ornaments[0].photo) || SAMPLE.natal;
          const p2 = (c.ornaments[1] && c.ornaments[1].photo) || SAMPLE.sunset;
          return `
          <article class="gift-card">
            <div class="gift-card-cover" style="background-image:url('${ASSETS.dayLandscape}');">
              <span class="gift-tag">Por ${escapeHtml(c.author || 'Amigo')}</span>
              <div class="gift-card-avatars"><img src="${p1}" alt="" /><img src="${p2}" alt="" /></div>
            </div>
            <div class="gift-card-body">
              <h3 class="gift-card-title">${escapeHtml(c.coupleNames)}</h3>
              <div class="gift-card-meta">Para <strong>${escapeHtml(c.recipientName)}</strong> • ${c.ornaments.length} bolas • ${c.vouchers.length} presentes</div>
              <div class="gift-card-actions">
                <button class="btn btn-primary full" onclick="openStage('${c.id}', false)">🎄 Abrir Árvore</button>
                <button class="btn btn-outline btn-sm" onclick="openEditor('${c.id}', 1)">✏️ Editar</button>
                <button class="btn btn-whatsapp btn-sm" onclick="playUiClick(); state.shareCardId='${c.id}'; render();">📲 Enviar / Baixar</button>
                <button class="btn btn-ghost btn-sm" onclick="duplicateCard('${c.id}')">📋 Duplicar</button>
                <button class="btn btn-ghost btn-sm" style="color:#a82b2b;" onclick="deleteCard('${c.id}')">🗑️ Excluir</button>
              </div>
            </div>
          </article>`;
        }).join('')}
      </div>
    </main>
  </div>`;
}

function renderEditor() {
  const card = getActiveCard();
  if (!card) return renderMural();
  return `
  <div class="app-shell">
    <header class="topbar">
      <button class="btn btn-outline btn-sm" onclick="backToMural()">← Mural</button>
      <div style="text-align:center;">
        <div style="font-weight:700; font-size:14px;">${escapeHtml(card.coupleNames)}</div>
        <div id="saveStatusBadge" style="font-size:11px; color:#15803d; font-weight:600;">${state.saveStatus}</div>
      </div>
      <button class="btn btn-primary btn-sm" onclick="openStage('${card.id}', false)">👁️ Ver Árvore</button>
    </header>

    <div class="editor-wrap">
      <div class="stepper">
        <div class="step-pill ${state.editorStep===1?'active':''}" onclick="playUiClick(); state.editorStep=1; render();">1. Casal & Música</div>
        <div class="step-pill ${state.editorStep===2?'active':''}" onclick="playUiClick(); state.editorStep=2; render();">2. Bolas (${card.ornaments.length})</div>
        <div class="step-pill ${state.editorStep===3?'active':''}" onclick="playUiClick(); state.editorStep=3; render();">3. Carta</div>
        <div class="step-pill ${state.editorStep===4?'active':''}" onclick="playUiClick(); state.editorStep=4; render();">4. Presentes (${card.vouchers.length})</div>
      </div>

      ${state.editorStep === 1 ? `
        <div class="panel">
          <h3>✨ Nomes, Edição e Data</h3>
          <div class="field">
            <label>Nomes na abertura e no topo da árvore (ex: Victor e Vitória)</label>
            <input class="input" value="${escapeHtml(card.coupleNames)}" oninput="const c=getActiveCard(); c.coupleNames=this.value; persistCard(c);" />
          </div>
          <div class="field">
            <label>Subtítulo de abertura (ex: nosso 1º Natal juntos)</label>
            <input class="input" value="${escapeHtml(card.editionText || 'nosso 1º Natal juntos')}" oninput="const c=getActiveCard(); c.editionText=this.value; persistCard(c);" />
          </div>
          <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
            <div class="field">
              <label>Para (Destinatário)</label>
              <input class="input" value="${escapeHtml(card.recipientName)}" oninput="const c=getActiveCard(); c.recipientName=this.value; persistCard(c);" />
            </div>
            <div class="field">
              <label>De (Assinatura)</label>
              <input class="input" value="${escapeHtml(card.senderName)}" oninput="const c=getActiveCard(); c.senderName=this.value; persistCard(c);" />
            </div>
          </div>
          <div class="field">
            <label>Data do início (Contador na Estrela)</label>
            <input type="date" class="input" value="${escapeHtml(card.startDate)}" onchange="const c=getActiveCard(); c.startDate=this.value; persistCard(c);" />
          </div>
        </div>

        <div class="panel">
          <h3>🎵 Música de Natal (ou Sua Própria Música)</h3>
          <div class="field">
            <label>Melodia de Natal Integrada</label>
            <select class="select" onchange="const c=getActiveCard(); c.musicTheme=this.value; persistCard(c);">
              <option value="jingle-bells" ${card.musicTheme==='jingle-bells'?'selected':''}>🔔 Jingle Bells (Caixa de Música)</option>
              <option value="we-wish" ${card.musicTheme==='we-wish'?'selected':''}>🎄 Desejamos um Feliz Natal</option>
              <option value="silent-night" ${card.musicTheme==='silent-night'?'selected':''}>✨ Noite Feliz (Romântica)</option>
            </select>
          </div>
          <div class="field" style="background:var(--paper); padding:12px; border-radius:14px; border:1px solid var(--paper-border);">
            <label>Introduzir Música Nova (MP3/M4A do celular ou Link)</label>
            <div style="display:flex; flex-wrap:wrap; gap:8px; align-items:center; margin-bottom:8px;">
              <button class="btn btn-gold btn-sm" onclick="triggerCustomAudioUpload()">🎶 Escolher Arquivo de Música (.MP3)</button>
              ${card.customAudioData ? `
                <span style="font-size:12px; color:#15803d; font-weight:600;">✓ ${escapeHtml(card.customAudioName || 'Música carregada')}</span>
                <button class="btn btn-danger-soft btn-sm" onclick="clearCustomAudio()">🗑️ Remover música</button>
              ` : ''}
            </div>
            <input class="input" style="font-size:12.5px;" value="${escapeHtml(card.customAudioUrl || '')}"
              placeholder="Ou cole aqui um link direto (.mp3) opcional..."
              oninput="const c=getActiveCard(); c.customAudioUrl=this.value; persistCard(c);" />
          </div>
        </div>
      ` : ''}

      ${state.editorStep === 2 ? `
        <div class="panel">
          <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:12px; flex-wrap:wrap;">
            <h3 style="margin:0;">🔮 Bolas da Árvore (${card.ornaments.length}/15)</h3>
            <div style="display:flex; gap:6px; flex-wrap:wrap;">
              <button class="btn btn-outline btn-sm" onclick="addOrnamentBauble()">+ Nova Bola</button>
              <button class="btn btn-primary btn-sm" onclick="triggerMultiOrnamentPhotos()">📸 + Várias Fotos</button>
            </div>
          </div>
          <p style="font-size:12.5px; color:var(--ink-muted); margin-top:0;">
            Toque na foto para subir da sua galeria (HD 1080px). Cada clique na bola toca uma nota musical cristalina!
          </p>
          ${card.ornaments.map((o, idx) => `
            <div class="ornament-edit-item">
              <div class="thumb-btn" onclick="triggerSinglePhoto('ornament', ${idx})">
                <img src="${o.photo}" alt="" /><span>Trocar</span>
              </div>
              <div style="flex:1; min-width:0;">
                <input class="input" style="margin-bottom:6px; font-weight:600;" value="${escapeHtml(o.title)}"
                  placeholder="Título da foto" oninput="const c=getActiveCard(); c.ornaments[${idx}].title=this.value; persistCard(c);" />
                <input class="input" style="font-size:13px;" value="${escapeHtml(o.caption)}"
                  placeholder="Frase romântica..." oninput="const c=getActiveCard(); c.ornaments[${idx}].caption=this.value; persistCard(c);" />
              </div>
              ${card.ornaments.length > 1 ? `<button class="btn btn-danger-soft btn-sm" onclick="removeOrnamentBauble(${idx})" title="Apagar bola">🗑️</button>` : ''}
            </div>
          `).join('')}
        </div>
      ` : ''}

      ${state.editorStep === 3 ? `
        <div class="panel">
          <h3>💌 A Carta da Estrela & Polaroids</h3>
          <div class="field">
            <label>Chamada acima do envelope</label>
            <input class="input" value="${escapeHtml(card.letterTitle)}" oninput="const c=getActiveCard(); c.letterTitle=this.value; persistCard(c);" />
          </div>
          <div class="field">
            <label>Texto da carta</label>
            <textarea class="textarea" rows="7" oninput="const c=getActiveCard(); c.letterBody=this.value; persistCard(c);">${escapeHtml(card.letterBody)}</textarea>
          </div>
          <div class="ornament-edit-item">
            <div class="thumb-btn square" onclick="triggerSinglePhoto('letter1', 0)">
              <img src="${card.letterPhoto1 || SAMPLE.date1}" alt="" /><span>Trocar</span>
            </div>
            <div style="flex:1;">
              <label style="font-size:11.5px; font-weight:700; display:block; margin-bottom:4px;">Polaroid 1 da Carta (também vai no selo do envelope)</label>
              <input class="input" value="${escapeHtml(card.letterPhoto1Caption || 'nossa primeira foto de namoro')}"
                oninput="const c=getActiveCard(); c.letterPhoto1Caption=this.value; persistCard(c);" />
            </div>
          </div>
          <div class="ornament-edit-item">
            <div class="thumb-btn square" onclick="triggerSinglePhoto('letter2', 0)">
              <img src="${card.letterPhoto2 || SAMPLE.recent}" alt="" /><span>Trocar</span>
            </div>
            <div style="flex:1;">
              <label style="font-size:11.5px; font-weight:700; display:block; margin-bottom:4px;">Polaroid 2 da Carta</label>
              <input class="input" value="${escapeHtml(card.letterPhoto2Caption || 'nosso momento atual')}"
                oninput="const c=getActiveCard(); c.letterPhoto2Caption=this.value; persistCard(c);" />
            </div>
          </div>
        </div>
      ` : ''}

      ${state.editorStep === 4 ? `
        <div class="panel">
          <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px; flex-wrap:wrap; gap:8px;">
            <h3 style="margin:0;">🎁 Presentes na Base da Árvore (${card.vouchers.length})</h3>
            <button class="btn btn-gold btn-sm" onclick="addGiftVoucher()">+ Adicionar Presente</button>
          </div>
          <p style="font-size:12.5px; color:var(--ink-muted); margin-top:0;">
            Adicione ou apague quantos presentes quiser. Cada presente ganha automaticamente uma caixa em aquarela na árvore, envelope lacrado com cera e bilhete Vale!
          </p>
          ${card.vouchers.length === 0 ? `
            <div style="text-align:center; padding:22px; background:var(--paper); border-radius:14px; border:1px dashed var(--paper-border);">
              <p style="margin:0 0 10px; font-size:13px; color:var(--ink-muted);">Nenhum presente na base da árvore no momento.</p>
              <button class="btn btn-gold btn-sm" onclick="addGiftVoucher()">+ Adicionar 1º Presente</button>
            </div>
          ` : ''}
          ${card.vouchers.map((v, idx) => {
            const stIdx = (typeof v.boxStyle === 'number') ? v.boxStyle : idx;
            const boxImg = ASSETS.gifts[stIdx % ASSETS.gifts.length];
            return `
            <div class="ornament-edit-item">
              <div style="display:flex; flex-direction:column; align-items:center; gap:6px;">
                <div class="thumb-btn square" onclick="triggerSinglePhoto('voucher', ${idx})" title="Trocar foto do vale">
                  <img src="${v.photo}" alt="" /><span>Foto</span>
                </div>
                <img class="gift-preview-badge" src="${boxImg}" alt="Caixa" />
              </div>
              <div style="flex:1; min-width:0;">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px; gap:6px;">
                  <span style="font-size:11px; font-weight:700; color:var(--crimson);">VALE Nº 0${idx + 1}</span>
                  <select class="select" style="width:auto; padding:4px 8px; font-size:11.5px;"
                    onchange="playUiClick(); const c=getActiveCard(); c.vouchers[${idx}].boxStyle=Number(this.value); persistCard(c); render();">
                    ${GIFT_STYLE_NAMES.map((nm, sIdx) => `<option value="${sIdx}" ${(stIdx % ASSETS.gifts.length)===sIdx?'selected':''}>Caixa: ${nm}</option>`).join('')}
                  </select>
                </div>
                <input class="input" style="margin-bottom:6px; font-weight:600;" value="${escapeHtml(v.title)}"
                  placeholder="Ex: Jantar Romântico" oninput="const c=getActiveCard(); c.vouchers[${idx}].title=this.value; persistCard(c);" />
                <input class="input" style="font-size:13px;" value="${escapeHtml(v.subtitle)}"
                  placeholder="Detalhes do presente..." oninput="const c=getActiveCard(); c.vouchers[${idx}].subtitle=this.value; persistCard(c);" />
              </div>
              <button class="btn btn-danger-soft btn-sm" onclick="removeGiftVoucher(${idx})" title="Apagar presente">🗑️</button>
            </div>`;
          }).join('')}
        </div>
      ` : ''}
    </div>

    <footer class="editor-footer">
      ${state.editorStep > 1
        ? `<button class="btn btn-outline" onclick="playUiClick(); state.editorStep--; render();">← Anterior</button>`
        : `<button class="btn btn-outline" onclick="openStage('${card.id}', false)">Ver Árvore</button>`}
      ${state.editorStep < 4
        ? `<button class="btn btn-primary" onclick="playUiClick(); state.editorStep++; render();">Continuar →</button>`
        : `<button class="btn btn-whatsapp" onclick="playUiClick(); persistCard(getActiveCard()); state.shareCardId='${card.id}'; render();">✓ Concluir e Baixar / Enviar</button>`}
    </footer>
  </div>`;
}

function renderShareModal() {
  if (!state.shareCardId) return '';
  const card = state.cards.find(c => c.id === state.shareCardId);
  if (!card) return '';
  return `
  <div class="dark-modal" onclick="if(event.target===this) { playUiClick(); state.shareCardId=null; render(); }">
    <div class="share-sheet">
      <button class="close-circle" style="position:absolute; top:12px; right:12px;" onclick="playUiClick(); state.shareCardId=null; render();">✕</button>
      <h3 class="serif" style="font-size:26px; color:var(--crimson); margin:0 0 6px;">📲 Baixar Presente Pronto</h3>
      <p style="font-size:13px; color:var(--ink-muted); margin:0 0 10px;">
        Gera um arquivo único de <strong>${escapeHtml(card.coupleNames)}</strong> já com todas as suas fotos em alta definição, música, carta e Vales-Presente embutidos (sem botões de edição para quem receber).
      </p>
      <div class="wa-preview">
        <strong>🎄 Para ${escapeHtml(card.recipientName)}, com amor — de ${escapeHtml(card.senderName)}</strong><br/>
        "Montei uma árvore de Natal com as fotos de vocês. Toque na estrela e abra os presentes ✨❤️"
      </div>
      <div style="display:flex; flex-direction:column; gap:10px; margin-top:14px;">
        <button class="btn btn-gold" style="width:100%; padding:13px;" onclick="downloadStandaloneGift('${card.id}')">
          📥 Baixar Presente Pronto (.HTML)
        </button>
        <button class="btn btn-whatsapp" style="width:100%; padding:12px;" onclick="shareStandaloneGiftWhatsApp('${card.id}')">
          📲 Compartilhar Arquivo no WhatsApp
        </button>
      </div>
      <div style="margin-top:12px; padding:10px 12px; background:var(--paper); border-radius:12px; font-size:12px; color:var(--ink-muted); line-height:1.45;">
        <strong>💡 Para publicar no seu link do GitHub:</strong> Renomeie o arquivo baixado para <code>index.html</code> e suba em <strong>Jrgoesss/cartao-de-natal</strong> — ele abrirá direto na noite estrelada só para ela!
      </div>
    </div>
  </div>`;
}

// =========================================================================
// RENDER & BOOT
// =========================================================================
function render() {
  const root = document.getElementById('app');
  if (!root) return;
  let html = '';
  if (state.view === 'stage') html = renderStage();
  else if (state.view === 'editor') html = renderEditor();
  else html = renderMural();
  if (state.shareCardId) html += renderShareModal();
  root.innerHTML = html;
}

async function bootApp() {
  try {
    if (EMBEDDED_GIFT_CARD) {
      state.cards = [EMBEDDED_GIFT_CARD];
      openStage(EMBEDDED_GIFT_CARD.id, true);
      return;
    }
    const saved = await dbGetAllCards();
    if (saved && saved.length > 0) {
      state.cards = saved.sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0));
    } else {
      state.cards = DEMO_CARDS;
      for (const c of DEMO_CARDS) await dbSaveCard(c);
    }
    openStage(state.cards[0].id, false);
  } catch (err) {
    console.error(err);
    state.cards = DEMO_CARDS;
    openStage(DEMO_CARDS[0].id, false);
  }
}

bootApp();
</script>
</body>
</html>
