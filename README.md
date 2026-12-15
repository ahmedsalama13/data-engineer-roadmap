```html
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>خارطة طريق مهندس البيانات | BIS الى Senior Data Engineer | Ahmed Salama</title>

    <style>
        /* ==================== DESIGN TOKENS & ORIGINAL STAGE PALETTES ==================== */
        :root {
            --bg-body: #f8fafc;
            --bg-card: #ffffff;
            --bg-card-alt: #f1f5f9;
            --bg-hover: #e2e8f0;
            --border-main: #cbd5e1;
            --border-subtle: #e2e8f0;
            --text-primary: #0f172a;
            --text-secondary: #334155;
            --text-muted: #64748b;

            /* Signature Stage Colors */
            --stage-1: #3b82f6;
            --stage-1-end: #6366f1;
            --stage-1-soft: rgba(59, 130, 246, 0.12);
            --stage-1-border: rgba(59, 130, 246, 0.35);

            --stage-2: #8b5cf6;
            --stage-2-end: #a855f7;
            --stage-2-soft: rgba(139, 92, 246, 0.12);
            --stage-2-border: rgba(139, 92, 246, 0.35);

            --stage-3: #10b981;
            --stage-3-end: #14b8a6;
            --stage-3-soft: rgba(16, 185, 129, 0.12);
            --stage-3-border: rgba(16, 185, 129, 0.35);

            --stage-4: #f59e0b;
            --stage-4-end: #f97316;
            --stage-4-soft: rgba(245, 158, 11, 0.12);
            --stage-4-border: rgba(245, 158, 11, 0.35);

            --shadow-sm: 0 2px 6px rgba(15, 23, 42, 0.05);
            --shadow-md: 0 10px 28px -6px rgba(15, 23, 42, 0.08);
            --shadow-lg: 0 20px 44px -10px rgba(15, 23, 42, 0.12);
        }

        html.dark {
            --bg-body: #0b1120;
            --bg-card: #131c31;
            --bg-card-alt: #19243e;
            --bg-hover: #223052;
            --border-main: #283655;
            --border-subtle: #1e2a45;
            --text-primary: #f8fafc;
            --text-secondary: #cbd5e1;
            --text-muted: #94a3b8;

            --stage-1-soft: rgba(59, 130, 246, 0.16);
            --stage-1-border: rgba(59, 130, 246, 0.4);
            --stage-2-soft: rgba(139, 92, 246, 0.16);
            --stage-2-border: rgba(139, 92, 246, 0.4);
            --stage-3-soft: rgba(16, 185, 129, 0.16);
            --stage-3-border: rgba(16, 185, 129, 0.4);
            --stage-4-soft: rgba(245, 158, 11, 0.16);
            --stage-4-border: rgba(245, 158, 11, 0.4);

            --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.35);
            --shadow-md: 0 12px 30px -6px rgba(0, 0, 0, 0.5);
            --shadow-lg: 0 24px 48px -10px rgba(0, 0, 0, 0.65);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Segoe UI', 'Cairo', 'Tajawal', system-ui, -apple-system, sans-serif;
            background-color: var(--bg-body);
            color: var(--text-primary);
            line-height: 1.65;
            min-height: 100vh;
            transition: background-color 0.25s ease, color 0.25s ease;
            overflow-x: hidden;
        }

        .ltr {
            direction: ltr;
            display: inline-block;
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Segoe UI', monospace;
        }

        .container {
            width: 100%;
            max-width: 1260px;
            margin: 0 auto;
            padding: 0 1rem;
        }

        @media (min-width: 768px) {
            .container { padding: 0 1.75rem; }
        }

        /* ==================== TOP NAVIGATION BAR ==================== */
        .topbar {
            position: relative;
            z-index: 10;
            background: rgba(19, 28, 49, 0.92);
            border-bottom: 1px solid var(--border-main);
        }

        html:not(.dark) .topbar {
            background: rgba(255, 255, 255, 0.95);
        }

        html:not(.dark) .topbar {
            background: rgba(255, 255, 255, 0.9);
        }

        .topbar-inner {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.75rem;
            min-height: 68px;
            padding: 0.5rem 0;
            flex-wrap: wrap;
        }

        .brand-area {
            display: flex;
            align-items: center;
            gap: 0.9rem;
        }

        .brand-icon {
            width: 46px;
            height: 46px;
            border-radius: 13px;
            background: linear-gradient(135deg, #3b82f6, #8b5cf6, #10b981);
            color: #ffffff;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            box-shadow: 0 4px 14px rgba(59, 130, 246, 0.35);
        }

        .brand-text-stack {
            display: flex;
            flex-direction: column;
            align-items: flex-start;
            gap: 0.25rem;
        }

        .brand-name {
            font-family: 'Cairo', 'Tajawal', 'Segoe UI', system-ui, -apple-system, sans-serif;
            font-weight: 800;
            font-size: 1.4rem;
            line-height: 1.25;
            color: var(--text-primary);
            letter-spacing: -0.2px;
        }

        @media (min-width: 768px) {
            .brand-name {
                font-size: 1.62rem;
            }
        }

        .brand-sub-track {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            direction: ltr;
            unicode-bidi: isolate;
            font-family: 'Plus Jakarta Sans', 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif;
            font-size: 0.9rem;
            font-weight: 700;
            letter-spacing: 0.3px;
            color: var(--text-secondary);
        }

        .brand-sub-track .track-from {
            color: #60a5fa;
            font-weight: 800;
        }

        html:not(.dark) .brand-sub-track .track-from {
            color: #2563eb;
        }

        .brand-sub-track .track-arrow {
            display: inline-flex;
            align-items: center;
            color: #8b5cf6;
        }

        .brand-sub-track .track-to {
            color: #34d399;
            font-weight: 800;
        }

        html:not(.dark) .brand-sub-track .track-to {
            color: #059669;
        }

        .topbar-controls {
            display: flex;
            align-items: center;
            gap: 0.6rem;
        }

        .autosave-pill {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            padding: 0.38rem 0.8rem;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 700;
            background: var(--stage-3-soft);
            color: #10b981;
            border: 1px solid var(--stage-3-border);
        }

        .autosave-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #10b981;
            box-shadow: 0 0 8px #10b981;
        }

        /* ==================== BUTTONS ==================== */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            padding: 0.55rem 1.05rem;
            border-radius: 12px;
            font-family: inherit;
            font-size: 0.85rem;
            font-weight: 700;
            border: 1px solid transparent;
            cursor: pointer;
            transition: all 0.18s ease;
            text-decoration: none;
        }

        .btn-primary {
            background: linear-gradient(135deg, #3b82f6, #6366f1);
            color: #ffffff;
            box-shadow: 0 4px 14px rgba(59, 130, 246, 0.3);
        }

        .btn-primary:hover {
            filter: brightness(1.08);
            transform: translateY(-1px);
        }

        .btn-secondary {
            background: var(--bg-card-alt);
            color: var(--text-primary);
            border-color: var(--border-main);
        }

        .btn-secondary:hover {
            background: var(--bg-hover);
        }

        .btn-danger {
            background: rgba(239, 68, 68, 0.12);
            color: #ef4444;
            border-color: rgba(239, 68, 68, 0.35);
        }

        .btn-danger:hover {
            background: #ef4444;
            color: #ffffff;
        }

        .btn-icon {
            width: 42px;
            height: 42px;
            padding: 0;
            position: relative;
            overflow: visible;
            border-radius: 13px;
        }

        /* Luminous Golden Sun Glow in Dark Mode */
        @keyframes sunHaloPulse {
            0%, 100% {
                box-shadow: 0 0 14px rgba(251, 191, 36, 0.45), 0 0 28px rgba(245, 158, 11, 0.25), inset 0 0 12px rgba(253, 224, 71, 0.25);
                transform: scale(1);
            }
            50% {
                box-shadow: 0 0 22px rgba(253, 224, 71, 0.72), 0 0 40px rgba(245, 158, 11, 0.45), inset 0 0 16px rgba(253, 224, 71, 0.4);
                transform: scale(1.03);
            }
        }

        @keyframes sunRaysSpin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        html.dark .theme-toggle-btn {
            background: radial-gradient(circle at center, rgba(253, 224, 71, 0.34) 0%, rgba(245, 158, 11, 0.14) 55%, rgba(19, 28, 49, 0.9) 100%);
            border: 1.5px solid rgba(251, 191, 36, 0.65);
            color: #fde047;
            animation: sunHaloPulse 3s ease-in-out infinite;
        }

        html.dark .theme-toggle-btn::before {
            content: '';
            position: absolute;
            inset: -6px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(253, 224, 71, 0.28) 0%, rgba(245, 158, 11, 0.08) 55%, transparent 75%);
            pointer-events: none;
            z-index: -1;
        }

        html.dark .theme-toggle-btn:hover {
            border-color: #fde047;
            box-shadow: 0 0 26px rgba(253, 224, 71, 0.85), 0 0 46px rgba(245, 158, 11, 0.55), inset 0 0 18px rgba(253, 224, 71, 0.45);
        }

        .sun-glow-svg {
            color: #fde047;
            filter: drop-shadow(0 0 6px rgba(253, 224, 71, 0.95)) drop-shadow(0 0 14px rgba(245, 158, 11, 0.85));
            animation: sunRaysSpin 28s linear infinite;
        }

        html:not(.dark) .theme-toggle-btn {
            background: radial-gradient(circle at center, rgba(99, 102, 241, 0.14) 0%, rgba(241, 245, 249, 0.95) 75%);
            border: 1.5px solid rgba(99, 102, 241, 0.4);
            color: #4f46e5;
            box-shadow: 0 0 14px rgba(99, 102, 241, 0.2);
        }

        html:not(.dark) .theme-toggle-btn:hover {
            box-shadow: 0 0 20px rgba(99, 102, 241, 0.35);
            border-color: #6366f1;
        }

        .moon-glow-svg {
            filter: drop-shadow(0 0 6px rgba(99, 102, 241, 0.55));
        }

        /* ==================== HERO SECTION ==================== */
        .main-content {
            padding-top: 1.75rem;
            padding-bottom: 3.5rem;
            display: flex;
            flex-direction: column;
            gap: 1.75rem;
        }

        .hero-card {
            background: var(--bg-card);
            border: 1px solid var(--border-main);
            border-radius: 24px;
            padding: 1.75rem 1.4rem;
            box-shadow: var(--shadow-lg);
            position: relative;
            overflow: hidden;
        }

        @media (min-width: 768px) {
            .hero-card { padding: 2.25rem 2.25rem; }
        }

        .hero-top-glow {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(90deg, #3b82f6, #8b5cf6, #10b981, #f59e0b);
        }

        .hero-header {
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.9rem;
            padding-bottom: 1.85rem;
            border-bottom: 1px solid var(--border-subtle);
        }

        /* Glowing English-Only Pill Badge Centered Above Title */
        .name-pill-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.65rem;
            padding: 0.55rem 1.75rem;
            border-radius: 999px;
            background: linear-gradient(135deg, rgba(59, 130, 246, 0.16), rgba(139, 92, 246, 0.16), rgba(16, 185, 129, 0.16));
            border: 1.5px solid rgba(99, 102, 241, 0.65);
            box-shadow: 0 0 24px rgba(59, 130, 246, 0.25);
        }

        .name-pill-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: linear-gradient(135deg, #3b82f6, #10b981);
            box-shadow: 0 0 10px #3b82f6;
        }

        .name-pill-text {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            font-size: 1.25rem;
            font-weight: 800;
            letter-spacing: 0.6px;
            color: var(--text-primary);
            direction: ltr;
        }

        @media (min-width: 768px) {
            .name-pill-text { font-size: 1.45rem; }
        }

        .hero-h1 {
            font-size: 1.95rem;
            font-weight: 900;
            line-height: 1.25;
            color: var(--text-primary);
            max-width: 960px;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 0.45rem;
            direction: ltr;
            unicode-bidi: isolate;
        }

        @media (min-width: 768px) {
            .hero-h1 { font-size: 2.65rem; }
        }

        .hero-h1 .main-role-title {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            letter-spacing: -0.4px;
            background: linear-gradient(135deg, #3b82f6, #8b5cf6, #10b981);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-tag-pill {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.38rem 1rem;
            border-radius: 999px;
            background: var(--bg-card-alt);
            border: 1px solid var(--border-main);
            font-size: 0.85rem;
            font-weight: 700;
            color: var(--text-secondary);
        }

        .hero-desc {
            max-width: 860px;
            font-size: 0.98rem;
            color: var(--text-secondary);
            line-height: 1.8;
        }

        /* ==================== LIVE DASHBOARD WIDGETS ==================== */
        .dashboard-top-grid {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.25rem;
            margin-top: 1.75rem;
        }

        @media (min-width: 900px) {
            .dashboard-top-grid {
                grid-template-columns: 1.15fr 1.35fr 1fr;
            }
        }

        .dash-panel {
            background: var(--bg-card-alt);
            border: 1px solid var(--border-subtle);
            border-radius: 18px;
            padding: 1.25rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            gap: 0.85rem;
        }

        .gauge-row {
            display: flex;
            align-items: center;
            gap: 1.1rem;
        }

        .gauge-wrap {
            position: relative;
            width: 84px;
            height: 84px;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .gauge-wrap svg {
            width: 84px;
            height: 84px;
            transform: rotate(-90deg);
        }

        .gauge-value {
            position: absolute;
            font-size: 1.05rem;
            font-weight: 900;
            color: var(--text-primary);
        }

        .panel-label {
            font-size: 0.8rem;
            font-weight: 700;
            color: var(--text-muted);
        }

        .panel-big-title {
            font-size: 1.1rem;
            font-weight: 800;
            color: var(--text-primary);
            margin: 0.15rem 0;
        }

        .panel-sub {
            font-size: 0.8rem;
            font-weight: 600;
            color: var(--text-secondary);
        }

        .progress-bg {
            width: 100%;
            height: 9px;
            border-radius: 999px;
            background: var(--bg-hover);
            overflow: hidden;
        }

        .progress-bar-fill {
            height: 100%;
            border-radius: 999px;
            transition: width 0.4s cubic-bezier(0.22, 1, 0.36, 1);
        }

        /* 4 Stage Mini Bars */
        .stage-bars-stack {
            display: flex;
            flex-direction: column;
            gap: 0.6rem;
        }

        .stage-mini-item {
            display: flex;
            flex-direction: column;
            gap: 0.25rem;
        }

        .stage-mini-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.8rem;
            font-weight: 700;
        }

        .stage-dot {
            display: inline-block;
            width: 9px;
            height: 9px;
            border-radius: 50%;
            margin-left: 0.4rem;
        }

        /* 50 SQL Counter Widget */
        .sql-counter-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.5rem;
        }

        .sql-input-group {
            display: flex;
            align-items: center;
            gap: 0.35rem;
        }

        .sql-num-input {
            width: 58px;
            text-align: center;
            padding: 0.35rem 0.25rem;
            border-radius: 9px;
            border: 1px solid var(--border-main);
            background: var(--bg-card);
            color: var(--text-primary);
            font-weight: 800;
            font-size: 0.9rem;
        }

        .btn-step {
            padding: 0.35rem 0.65rem;
            border-radius: 9px;
            border: 1px solid var(--border-main);
            background: var(--bg-card);
            color: var(--text-primary);
            font-weight: 800;
            font-size: 0.8rem;
            cursor: pointer;
            transition: all 0.15s ease;
        }

        .btn-step:hover {
            border-color: #3b82f6;
            color: #3b82f6;
        }

        .btn-step-primary {
            background: linear-gradient(135deg, #3b82f6, #6366f1);
            color: #ffffff;
            border-color: transparent;
        }

        .btn-step-primary:hover {
            color: #ffffff;
            filter: brightness(1.1);
        }

        .celebration-tag {
            display: inline-block;
            padding: 0.22rem 0.65rem;
            border-radius: 8px;
            background: var(--stage-3-soft);
            color: #10b981;
            border: 1px solid var(--stage-3-border);
            font-size: 0.78rem;
            font-weight: 800;
        }

        /* KPI Strip */
        .kpi-strip {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 0.85rem;
            margin-top: 1.15rem;
        }

        @media (min-width: 768px) {
            .kpi-strip { grid-template-columns: repeat(4, 1fr); }
        }

        .kpi-card {
            background: var(--bg-card-alt);
            border: 1px solid var(--border-subtle);
            border-radius: 14px;
            padding: 0.9rem 1.1rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.5rem;
        }

        .kpi-num {
            font-size: 1.2rem;
            font-weight: 900;
