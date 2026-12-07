<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0d0714" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <title>Vice Empire: Leonida Hustle — Complete Edition</title>
  <style>
    :root {
      --bg-dark: #0d0714;
      --panel-bg: #180e24;
      --panel-alt: #211330;
      --border-neon: #ff2a85;
      --cyan-neon: #00f0ff;
      --gold-neon: #ffbe0b;
      --green-cash: #00e676;
      --danger-red: #ff3b3b;
      --purple-prestige: #c77dff;
      --text-main: #f4f0fa;
      --text-muted: #a495b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: radial-gradient(circle at top, #23103a 0%, var(--bg-dark) 75%);
      color: var(--text-main);
      min-height: 100vh;
      padding: 12px;
      display: flex;
      justify-content: center;
      touch-action: manipulation;
    }

    .container {
      width: 100%;
      max-width: 1080px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      padding-bottom: 30px;
    }

    /* Header */
    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding: 14px 18px;
      background: linear-gradient(90deg, rgba(255,42,133,0.16), rgba(0,240,255,0.16));
      border: 1px solid var(--border-neon);
      border-radius: 12px;
      box-shadow: 0 0 20px rgba(255, 42, 133, 0.25);
    }

    header h1 {
      font-size: 1.55rem;
      letter-spacing: 1.5px;
      text-transform: uppercase;
      background: linear-gradient(90deg, #ff2a85, #ffbe0b, #00f0ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      font-weight: 900;
    }

    .rank-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      margin-top: 4px;
      font-size: 0.85rem;
    }

    .rank-badge {
      background: rgba(255, 190, 11, 0.18);
      color: var(--gold-neon);
      border: 1px solid var(--gold-neon);
      padding: 2px 8px;
      border-radius: 6px;
      font-weight: 800;
    }

    .notoriety-badge {
      background: rgba(199, 125, 255, 0.18);
      color: var(--purple-prestige);
      border: 1px solid var(--purple-prestige);
      padding: 2px 8px;
      border-radius: 6px;
      font-weight: 800;
    }

    .header-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
    }

    .save-badge {
      font-size: 0.75rem;
      color: var(--green-cash);
      background: rgba(0, 230, 118, 0.12);
      border: 1px solid rgba(0, 230, 118, 0.35);
      padding: 6px 9px;
      border-radius: 20px;
    }

    .btn-sm {
      padding: 7px 11px;
      font-size: 0.8rem;
      min-height: 36px;
      border-radius: 8px;
    }

    .btn-share {
      background: linear-gradient(135deg, #00e676, #00b0ff);
      color: #08121a;
    }

    .btn-sound {
      background: rgba(0, 240, 255, 0.15);
      color: var(--cyan-neon);
      border: 1px solid var(--cyan-neon);
    }

    .btn-reset {
      background: rgba(255, 59, 59, 0.15);
      color: var(--danger-red);
      border: 1px solid var(--danger-red);
    }

    /* Offline Modal */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(5, 2, 10, 0.85);
      backdrop-filter: blur(6px);
      z-index: 100;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }

    .modal-card {
      background: var(--panel-bg);
      border: 2px solid var(--cyan-neon);
      border-radius: 14px;
      padding: 22px;
      max-width: 440px;
      width: 100%;
      text-align: center;
      box-shadow: 0 0 30px rgba(0, 240, 255, 0.35);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .modal-card h2 {
      color: var(--cyan-neon);
      font-size: 1.35rem;
      text-transform: uppercase;
    }

    .offline-earnings-box {
      background: rgba(0,0,0,0.35);
      padding: 12px;
      border-radius: 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 1.05rem;
      font-weight: 800;
    }

    /* Alert Banners (Heist & Turf War) */
    .event-banner {
      display: none;
      border-radius: 12px;
      padding: 14px 16px;
      animation: pulseBorder 1.8s infinite;
    }

    .heist-banner {
      background: linear-gradient(135deg, #2d0b24, #1a1033);
      border: 2px solid var(--gold-neon);
    }

    .turf-banner {
      background: linear-gradient(135deg, #330909, #1f0d24);
      border: 2px solid var(--danger-red);
    }

    @keyframes pulseBorder {
      0% { opacity: 0.94; }
      50% { opacity: 1; }
      100% { opacity: 0.94; }
    }

    .event-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 6px;
    }

    .event-title {
      font-size: 1rem;
      font-weight: 900;
      text-transform: uppercase;
    }

    .event-timer {
      background: var(--danger-red);
      color: #fff;
      font-weight: 800;
      padding: 3px 9px;
      border-radius: 6px;
      font-size: 0.82rem;
    }

    .event-desc {
      font-size: 0.88rem;
      color: var(--text-main);
      margin-bottom: 10px;
    }

    .event-options {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 8px;
    }

    .btn-event-opt {
      background: #241438;
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.25);
      text-align: left;
      padding: 10px 12px;
      min-height: 50px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .opt-name {
      font-weight: 800;
      color: var(--gold-neon);
      font-size: 0.9rem;
    }

    .opt-meta {
      font-size: 0.78rem;
      color: var(--text-muted);
    }

    /* Sticky Stats Bar */
    .stats-grid {
      position: sticky;
      top: 6px;
      z-index: 20;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
      background: rgba(13, 7, 20, 0.94);
      backdrop-filter: blur(8px);
      padding: 8px;
      border-radius: 12px;
      border: 1px solid rgba(255, 255, 255, 0.1);
    }

    @media (max-width: 680px) {
      .stats-grid {
        grid-template-columns: repeat(2, 1fr);
      }
      header h1 {
        font-size: 1.35rem;
      }
    }

    .stat-card {
      background: var(--panel-bg);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 10px;
      padding: 9px 11px;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .stat-label {
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.7px;
      color: var(--text-muted);
    }

    .stat-value {
      font-size: 1.18rem;
      font-weight: 800;
    }

    .cash { color: var(--green-cash); }
    .dirty { color: var(--gold-neon); }
    .income { color: var(--cyan-neon); }

    .heat-bar-wrap {
      width: 100%;
      height: 9px;
      background: #2b1b3d;
      border-radius: 6px;
      overflow: hidden;
      margin-top: 4px;
    }

    .heat-bar-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #ffbe0b, #ff3b3b);
      transition: width 0.25s ease;
    }

    /* Core Street Controls */
    .panel {
      background: var(--panel-bg);
      border: 1px solid rgba(0, 240, 255, 0.22);
      border-radius: 12px;
      padding: 14px;
    }

    .panel h2 {
      font-size: 0.98rem;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--cyan-neon);
      margin-bottom: 10px;
      border-bottom: 1px solid rgba(255,255,255,0.08);
      padding-bottom: 6px;
    }

    .action-buttons {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    @media (max-width: 560px) {
      .action-buttons {
        grid-template-columns: 1fr;
      }
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 11px 13px;
      min-height: 44px;
      font-weight: 700;
      font-size: 0.88rem;
      user-select: none;
      touch-action: manipulation;
      transition: transform 0.08s, opacity 0.2s;
    }

    button:active:not(:disabled) {
      transform: scale(0.96);
    }

    button:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-hustle {
      background: linear-gradient(135deg, #ff2a85, #ff7b00);
      color: #fff;
    }

    .btn-launder {
      background: linear-gradient(135deg, #00c853, #00f0ff);
      color: #09121a;
    }

    .btn-bribe {
      background: #2e1d42;
      color: var(--gold-neon);
      border: 1px solid var(--gold-neon);
    }

    /* Main Navigation Tabs */
    .nav-tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .nav-tab {
      background: #221333;
      color: var(--text-muted);
      border: 1px solid rgba(255,255,255,0.12);
      padding: 10px 6px;
      font-size: 0.85rem;
    }

    .nav-tab.active {
      background: linear-gradient(135deg, rgba(255,42,133,0.28), rgba(0,240,255,0.22));
      color: #fff;
      border-color: var(--border-neon);
    }

    .tab-section {
      display: none;
    }

    .tab-section.active {
      display: block;
    }

    /* District Pills */
    .district-tabs {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 8px;
      margin-bottom: 10px;
      scrollbar-width: none;
    }
    .district-tabs::-webkit-scrollbar { display: none; }

    .district-btn {
      background: #241536;
      color: var(--text-main);
