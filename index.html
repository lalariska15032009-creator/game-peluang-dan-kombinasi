```html
<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Candy Crush Math: Peluang, Permutasi &amp; Kombinasi</title>
    <!-- KaTeX untuk Render Rumus Matematika -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
    <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
    <script defer src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/contrib/auto-render.min.js" onload="renderMath()"></script>

    <style>
        /* =====================================================================
           1. VARIABEL TEMA & GAYA DASAR (TEMA CANDY CRUSH CERIA)
           ===================================================================== */
        :root {
            --bg-candy: radial-gradient(circle at 12% 10%, #ffe4f0 0%, #f3e8ff 50%, #e0f2fe 100%);
            --card-bg: #ffffff;
            --text-main: #1e1b4b;
            --text-muted: #575376;
            --border-soft: #f5d0e6;
            --pink-main: #ec4899;
            --pink-dark: #be185d;
            --purple-main: #7c3aed;
            --purple-dark: #5b21b6;
            --sky-main: #0284c7;
            --emerald-main: #059669;
            --amber-main: #d97706;
            --rose-main: #e11d48;
            --shadow-soft: 0 10px 26px -10px rgba(124, 58, 237, 0.16), 0 4px 10px -4px rgba(236, 72, 153, 0.12);
            --shadow-btn: 0 4px 0 rgba(30, 27, 75, 0.18);
            --radius-xl: 24px;
            --radius-lg: 18px;
            --radius-md: 12px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: "Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, Roboto, Helvetica, Arial, sans-serif;
            background: var(--bg-candy);
            color: var(--text-main);
            min-height: 100vh;
            line-height: 1.6;
            overflow-x: hidden;
        }

        button, input, textarea, select {
            font-family: inherit;
        }

        /* =====================================================================
           2. HEADER & NAVIGASI TAB
           ===================================================================== */
        .topbar {
            position: sticky;
            top: 0;
            z-index: 60;
            background: rgba(255, 255, 255, 0.94);
            backdrop-filter: blur(12px);
            border-bottom: 2px solid var(--border-soft);
            box-shadow: 0 4px 16px rgba(236, 72, 153, 0.08);
        }

        .topbar-inner {
            max-width: 1240px;
            margin: 0 auto;
            padding: 0.7rem 1rem;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.75rem;
        }

        .brand-btn {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            background: none;
            border: none;
            cursor: pointer;
            text-align: left;
        }

        .brand-badge {
            width: 42px;
            height: 42px;
            border-radius: 14px;
            background: linear-gradient(135deg, #ff5c93 0%, #8b5cf6 55%, #f59e0b 100%);
            color: #ffffff;
            display: grid;
            place-items: center;
            font-weight: 900;
            font-size: 1rem;
            box-shadow: inset 0 -3px 5px rgba(0,0,0,0.22), inset 0 3px 5px rgba(255,255,255,0.65), 0 4px 10px rgba(236,72,153,0.3);
            transform: rotate(-3deg);
            flex-shrink: 0;
        }

        .brand-name {
            font-weight: 900;
            font-size: 1rem;
            background: linear-gradient(90deg, #db2777, #7c3aed, #0284c7);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            line-height: 1.2;
        }

        .brand-caption {
            font-size: 0.72rem;
            font-weight: 600;
            color: var(--text-muted);
            display: block;
        }

        .tab-bar {
            display: none;
            align-items: center;
            gap: 0.3rem;
            background: #fdf2f8;
            padding: 0.28rem;
            border-radius: 15px;
            border: 1.5px solid var(--border-soft);
            flex-wrap: wrap;
        }

        .tab-btn {
            border: none;
            background: transparent;
            color: var(--text-main);
            font-weight: 700;
            font-size: 0.8rem;
            padding: 0.45rem 0.7rem;
            border-radius: 11px;
            cursor: pointer;
            transition: all 0.16s ease;
            white-space: nowrap;
        }

        .tab-btn:hover {
            background: rgba(255, 255, 255, 0.85);
            color: var(--pink-dark);
        }

        .tab-btn.active {
            background: linear-gradient(135deg, #ec4899, #7c3aed);
            color: #ffffff;
            box-shadow: 0 3px 10px rgba(236, 72, 153, 0.32);
        }

        .topbar-right {
            display: flex;
            align-items: center;
            gap: 0.45rem;
        }

        .score-chip {
            background: #fef3c7;
            border: 1.5px solid #fcd34d;
            color: #78350f;
            font-weight: 800;
            font-size: 0.78rem;
            padding: 0.38rem 0.7rem;
            border-radius: 999px;
            white-space: nowrap;
        }

        .sound-btn, .burger-btn {
            width: 36px;
            height: 36px;
            border-radius: 11px;
            border: 1.5px solid var(--border-soft);
            background: #ffffff;
            color: var(--text-main);
            font-weight: 800;
            font-size: 0.88rem;
            cursor: pointer;
            display: grid;
            place-items: center;
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            gap: 0.35rem;
            padding: 0.65rem 1rem 1rem;
            background: #ffffff;
            border-top: 1px solid var(--border-soft);
        }

        .mobile-menu.open {
            display: flex;
        }

        .mobile-tab-btn {
            text-align: left;
            padding: 0.68rem 0.85rem;
            border-radius: 12px;
            border: 1px solid #f5e1ec;
            background: #fff9fc;
            color: var(--text-main);
            font-weight: 700;
            font-size: 0.88rem;
            cursor: pointer;
        }

        .mobile-tab-btn.active {
            background: linear-gradient(135deg, #ec4899, #7c3aed);
            color: #ffffff;
            border-color: transparent;
        }

        @media (min-width: 1024px) {
            .tab-bar {
                display: flex;
            }
            .burger-btn, .mobile-menu {
                display: none !important;
            }
        }

        /* =====================================================================
           3. KARTU, TOMBOL 3D & TATA LETAK KONTEN
           ===================================================================== */
        .page-container {
            max-width: 1240px;
            margin: 0 auto;
            padding: 1.4rem 1rem 3.5rem;
        }

        .section-view {
            display: none;
            animation: fadeSlide 0.28s ease;
        }

        .section-view.active {
            display: block;
        }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hero-card {
            background: linear-gradient(125deg, #ec4899 0%, #7c3aed 55%, #0284c7 100%);
            color: #ffffff;
            border-radius: 26px;
            padding: 2rem 1.5rem;
            border: 3px solid rgba(255, 255, 255, 0.55);
            box-shadow: 0 18px 34px -12px rgba(124, 58, 237, 0.35);
            margin-bottom: 1.5rem;
        }

        @media (min-width: 768px) {
            .hero-card {
                padding: 2.5rem 2.25rem;
            }
        }

        .hero-tag {
            display: inline-block;
            background: rgba(255, 255, 255, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.35);
            padding: 0.28rem 0.8rem;
            border-radius: 999px;
            font-size: 0.78rem;
            font-weight: 700;
            margin-bottom: 0.8rem;
        }

        .hero-heading {
            font-size: clamp(1.65rem, 3.8vw, 2.65rem);
            font-weight: 900;
            line-height: 1.18;
            margin-bottom: 0.75rem;
        }

        .hero-sub {
            font-size: 0.96rem;
            color: #fdf4ff;
            max-width: 760px;
            margin-bottom: 1.25rem;
        }

        .surface-card {
            background: var(--card-bg);
            border: 2px solid var(--border-soft);
            border-radius: var(--radius-xl);
            padding: 1.4rem;
            box-shadow: var(--shadow-soft);
            margin-bottom: 1.5rem;
        }

        @media (min-width: 640px) {
            .surface-card {
                padding: 1.9rem;
            }
        }

        .card-title {
            font-size: 1.32rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 0.35rem;
        }

        .card-desc {
            font-size: 0.92rem;
            color: var(--text-muted);
            margin-bottom: 1.1rem;
        }

        .btn-candy {
            border: none;
            border-radius: 13px;
            padding: 0.7rem 1.15rem;
            font-weight: 800;
            font-size: 0.88rem;
            cursor: pointer;
            box-shadow: var(--shadow-btn);
            transition: transform 0.14s ease, filter 0.14s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.4rem;
        }

        .btn-candy:hover:not(:disabled) {
            transform: translateY(-2px);
            filter: brightness(1.04);
        }

        .btn-candy:active:not(:disabled) {
            transform: translateY(2px);
            box-shadow: 0 1px 0 rgba(30, 27, 75, 0.2);
        }

        .btn-candy:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        .btn-pink { background: linear-gradient(180deg, #f472b6, #db2777); color: #fff; }
        .btn-purple { background: linear-gradient(180deg, #8b5cf6, #6d28d9); color: #fff; }
        .btn-amber { background: linear-gradient(180deg, #fde047, #f59e0b); color: #451a03; }
        .btn-emerald { background: linear-gradient(180deg, #34d399, #059669); color: #fff; }
        .btn-sky { background: linear-gradient(180deg, #38bdf8, #0284c7); color: #fff; }
        .btn-white { background: #ffffff; color: var(--text-main); border: 1.5px solid #e2d9f3; }

        .grid-cols-2-resp {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.15rem;
        }
        @media (min-width: 820px) {
            .grid-cols-2-resp {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        .grid-cols-3-resp {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.1rem;
        }
        @media (min-width: 780px) {
            .grid-cols-3-resp {
                grid-template-columns: repeat(3, 1fr);
            }
        }

        .formula-strip {
            background: #fdf4ff;
            border: 1.5px dashed #d8b4fe;
            border-radius: 12px;
            padding: 0.7rem 0.9rem;
            text-align: center;
            margin: 0.7rem 0;
            overflow-x: auto;
        }

        .table-scroll {
            overflow-x: auto;
            border-radius: 16px;
            border: 1.5px solid var(--border-soft);
            margin-top: 0.6rem;
        }

        table.data-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.87rem;
            background: #ffffff;
        }

        table.data-table th, table.data-table td {
            padding: 0.75rem 0.85rem;
            border-bottom: 1px solid #f3e4ee;
            text-align: left;
            vertical-align: top;
        }

        table.data-table th {
            background: #4c1d95;
            color: #ffffff;
            font-weight: 800;
        }

        table.data-table th.col-comb { background: #be185d; }
        table.data-table th.col-perm { background: #b45309; }
        table.data-table th.col-prob { background: #0369a1; }

        /* =====================================================================
           4. SIMULASI KALKULATOR & SIMULATOR PELUANG PERMEN ACAK
           ===================================================================== */
        .lab-dark-card {
            background: linear-gradient(145deg, #2e1065 0%, #1e1b4b 100%);
            color: #ffffff;
            border: 2px solid #a78bfa;
            border-radius: var(--radius-xl);
            padding: 1.5rem;
            box-shadow: var(--shadow-soft);
            margin-bottom: 1.5rem;
        }

        .range-slider {
            width: 100%;
            accent-color: #facc15;
            cursor: pointer;
            margin-top: 0.35rem;
        }

        .steps-box {
            background: rgba(15, 23, 42, 0.55);
            border: 1px solid rgba(255, 255, 255, 0.16);
            border-radius: 14px;
            padding: 0.85rem 1rem;
            font-size: 0.84rem;
            color: #e9d5ff;
            margin-top: 0.75rem;
        }

        .candy-bag-preview {
            display: flex;
            flex-wrap: wrap;
            gap: 0.45rem;
            padding: 0.75rem;
            border-radius: 14px;
            background: #fff8fb;
            border: 1.5px solid var(--border-soft);
            margin: 0.75rem 0;
        }

        .mini-candy-pill {
            display: inline-flex;
            align-items: center;
            gap: 0.35rem;
            padding: 0.3rem 0.65rem;
            border-radius: 999px;
            font-size: 0.76rem;
            font-weight: 800;
            color: #ffffff;
            box-shadow: 0 2px 5px rgba(0,0,0,0.12);
        }

        .mini-candy-pill.lemon-pill {
            color: #422006;
        }

        /* =====================================================================
           5. GAME MATCH-3 PERMEN (PAPAN 6x6) + PANEL PELUANG & TANTANGAN
           ===================================================================== */
        .match3-layout {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.35rem;
            align-items: start;
        }

        @media (min-width: 960px) {
            .match3-layout {
                grid-template-columns: 1.12fr 0.88fr;
            }
        }

        .board-panel {
            background: #ffffff;
            border: 3px solid #f9a8d4;
            border-radius: 24px;
            padding: 1.15rem;
            box-shadow: var(--shadow-soft);
        }

        .hud-row {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 0.65rem;
            margin-bottom: 0.75rem;
            padding-bottom: 0.65rem;
            border-bottom: 1.5px solid #fce7f3;
        }

        .hud-stat {
            background: #fdf2f8;
            border: 1.5px solid #fbcfe8;
            border-radius: 12px;
            padding: 0.35rem 0.75rem;
            font-size: 0.82rem;
            font-weight: 800;
            color: var(--text-main);
        }

        .combo-status {
            min-height: 26px;
            text-align: center;
            font-weight: 800;
            font-size: 0.9rem;
            color: var(--pink-dark);
            margin-bottom: 0.45rem;
        }

        .grid-6x6 {
            display: grid;
            grid-template-columns: repeat(6, 1fr);
            gap: 0.42rem;
            background: linear-gradient(145deg, #ffe4ef 0%, #ede9fe 52%, #e0f2fe 100%);
            padding: 0.65rem;
            border-radius: 20px;
            border: 2px solid #f9a8d4;
            max-width: 450px;
            margin: 0 auto;
        }

        @media (min-width: 640px) {
            .grid-6x6 {
                gap: 0.55rem;
                padding: 0.8rem;
            }
        }

        .tile-btn {
            aspect-ratio: 1 / 1;
            border-radius: 14px;
            border: 2px solid rgba(255, 255, 255, 0.8);
            cursor: pointer;
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: #ffffff;
            font-weight: 900;
            user-select: none;
            touch-action: none;
            transition: transform 0.15s ease, box-shadow 0.15s ease;
            box-shadow: inset 0 -4px 6px rgba(0, 0, 0, 0.22), inset 0 3px 5px rgba(255, 255, 255, 0.65), 0 3px 7px rgba(0, 0, 0, 0.14);
        }

        .tile-btn::before {
            content: "";
            position: absolute;
            top: 10%;
            left: 16%;
            width: 34%;
            height: 18%;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.62);
            transform: rotate(-20deg);
            pointer-events: none;
        }

        .tile-btn:hover {
            transform: scale(1.05);
        }

        .tile-btn.selected {
            transform: scale(1.12);
            box-shadow: 0 0 0 3.5px #ffffff, 0 0 14px #ec4899;
            z-index: 2;
        }

        .tile-btn.pop-anim {
            animation: candyPopAnim 0.28s ease forwards;
        }

        @keyframes candyPopAnim {
            0% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.28); opacity: 0.85; }
            100% { transform: scale(0.1); opacity: 0; }
        }

        /* 6 Warna Permen Wajib */
        .candy-c0 { background: linear-gradient(145deg, #fb7185, #e11d48); } /* Merah Stroberi */
        .candy-c1 { background: linear-gradient(145deg, #38bdf8, #0284c7); } /* Biru Bluberi */
        .candy-c2 { background: linear-gradient(145deg, #fde047, #eab308); color: #422006; } /* Kuning Lemon */
        .candy-c3 { background: linear-gradient(145deg, #4ade80, #16a34a); } /* Hijau Apel */
        .candy-c4 { background: linear-gradient(145deg, #c084fc, #7e22ce); } /* Ungu Anggur */
        .candy-c5 { background: linear-gradient(145deg, #fb923c, #ea580c); } /* Oranye Jeruk */

        .tile-emoji {
            font-size: clamp(0.95rem, 2.4vw, 1.25rem);
            line-height: 1;
        }

        .tile-label {
            font-size: 0.6rem;
            margin-top: 2px;
            letter-spacing: 0.02em;
        }

        .board-stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 0.5rem;
            margin-top: 0.65rem;
        }

        .stat-color-box {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.35rem;
            background: #faf5ff;
            border: 1px solid #e9d5ff;
            border-radius: 12px;
            padding: 0.45rem 0.65rem;
            font-size: 0.78rem;
            font-weight: 700;
        }

        .color-dot {
            width: 11px;
            height: 11px;
            border-radius: 50%;
            display: inline-block;
            flex-shrink: 0;
        }

        .mini-challenge-box {
            background: #fffbeb;
            border: 2px solid #f59e0b;
            border-radius: 20px;
            padding: 1.15rem;
            margin-top: 1.1rem;
        }

        /* =====================================================================
           6. CONTOH SOAL, 15 LATIHAN SOAL & REFLEKSI AKHIR
           ===================================================================== */
        .example-item {
            border: 1.5px solid #e9d5ff;
            background: #ffffff;
            border-radius: 18px;
            padding: 1.15rem;
            margin-bottom: 1rem;
        }

        .step-drawer {
            display: none;
            background: #fdf4ff;
            border: 1.5px solid #e9d5ff;
            border-radius: 14px;
            padding: 0.9rem 1.1rem;
            margin-top: 0.75rem;
            font-size: 0.9rem;
        }

        .step-drawer.open {
            display: block;
        }

        .quiz-grid-layout {
            display: grid;
            grid-template-columns: 1fr;
            gap: 1.35rem;
            align-items: start;
        }

        @media (min-width: 900px) {
            .quiz-grid-layout {
                grid-template-columns: 310px 1fr;
            }
        }

        .q-num-grid {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 0.42rem;
            margin: 0.7rem 0 0.9rem;
        }

        .q-num-btn {
            height: 36px;
            border-radius: 10px;
            border: 1.5px solid #cbd5e1;
            background: #f8fafc;
            color: var(--text-main);
            font-weight: 800;
            font-size: 0.84rem;
            cursor: pointer;
        }

        .q-num-btn.active-q {
            outline: 2.5px solid var(--purple-main);
            outline-offset: 2px;
        }

        .q-num-btn.answered-q {
            background: #ddd6fe;
            border-color: #7c3aed;
            color: #4c1d95;
        }

        .q-num-btn.right-q {
            background: #10b981;
            border-color: #059669;
            color: #ffffff;
        }

        .q-num-btn.wrong-q {
            background: #f43f5e;
            border-color: #e11d48;
            color: #ffffff;
        }

        .choice-btn {
            width: 100%;
            text-align: left;
            padding: 0.8rem 0.95rem;
            border-radius: 14px;
            border: 2px solid #e2e8f0;
            background: #ffffff;
            color: var(--text-main);
            font-weight: 600;
            font-size: 0.92rem;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 0.7rem;
            margin-bottom: 0.6rem;
            transition: all 0.14s ease;
        }

        .choice-btn:hover:not(:disabled) {
            border-color: var(--pink-main);
            background: #fdf2f8;
        }

        .choice-btn.picked {
            border-color: var(--purple-main);
            background: #f5f3ff;
            font-weight: 700;
        }

        .choice-btn.is-correct {
            border-color: #059669;
            background: #ecfdf5;
            color: #064e3b;
            font-weight: 800;
        }

        .choice-btn.is-wrong {
            border-color: #e11d48;
            background: #fff1f2;
            color: #881337;
        }

        .choice-letter {
            width: 28px;
            height: 28px;
            border-radius: 8px;
            background: #f1f5f9;
            color: var(--text-main);
            font-weight: 800;
            font-size: 0.82rem;
            display: grid;
            place-items: center;
            flex-shrink: 0;
        }

        .hint-panel {
            background: #fffbeb;
            border: 2px solid #fbbf24;
            color: #78350f;
            border-radius: 14px;
            padding: 0.85rem 1rem;
            margin-top: 0.65rem;
            font-size: 0.88rem;
            display: none;
        }

        .hint-panel.open {
            display: block;
        }

        .explain-panel {
            background: #fdf4ff;
            border: 2px solid #c084fc;
            color: #3b0764;
            border-radius: 14px;
            padding: 0.95rem 1.1rem;
            margin-top: 0.75rem;
            font-size: 0.89rem;
            display: none;
        }

        .explain-panel.open {
            display: block;
        }

        .form-block {
            margin-bottom: 1rem;
        }

        .form-lbl {
            display: block;
            font-weight: 700;
            font-size: 0.86rem;
            margin-bottom: 0.35rem;
        }

        .txt-input, .txt-area {
            width: 100%;
            border: 1.5px solid #cbd5e1;
            border-radius: 12px;
            padding: 0.65rem 0.85rem;
            font-size: 0.9rem;
            background: #ffffff;
            color: var(--text-main);
        }

        .txt-input:focus, .txt-area:focus {
            outline: none;
            border-color: var(--purple-main);
            box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.14);
        }

        .reflect-summary-card {
            background: linear-gradient(145deg, #2e1065 0%, #1e1b4b 100%);
            color: #f5f3ff;
            border-radius: var(--radius-xl);
            padding: 1.45rem;
            border: 2px solid #a78bfa;
            box-shadow: var(--shadow-soft);
        }

        .reflect-pre {
            background: rgba(255, 255, 255, 0.08);
            border: 1px solid rgba(255, 255, 255, 0.18);
            border-radius: 14px;
            padding: 0.85rem;
            font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
            font-size: 0.78rem;
            white-space: pre-wrap;
            max-height: 360px;
            overflow-y: auto;
            margin: 0.75rem 0 1rem;
        }

        .site-foot {
            background: rgba(255, 255, 255, 0.92);
            border-top: 2px solid var(--border-soft);
            padding: 1.15rem 1rem;
            text-align: center;
            font-size: 0.84rem;
            color: var(--text-muted);
        }

        @media print {
            .topbar, .site-foot, .no-print { display: none !important; }
            .section-view { display: none !important; }
            #view-refleksi { display: block !important; }
            body { background: #ffffff !important; }
        }
    </style>
</head>
<body>

    <!-- =====================================================================
         1. HEADER & NAVIGASI TAB
         ===================================================================== -->
    <header class="topbar">
        <div class="topbar-inner">
            <button type="button" class="brand-btn" onclick="switchTab('beranda')">
                <div class="brand-badge">CCM</div>
                <div>
                    <span class="brand-name">Candy Crush Math</span>
                    <span class="brand-caption">Peluang, Permutasi &amp; Kombinasi</span>
                </div>
            </button>

            <nav class="tab-bar" aria-label="Navigasi Bagian Pembelajaran">
                <button type="button" class="tab-btn active" id="tab-beranda" onclick="switchTab('beranda')">Beranda &amp; Tujuan</button>
                <button type="button" class="tab-btn" id="tab-materi" onclick="switchTab('materi')">Materi &amp; Simulasi</button>
                <button type="button" class="tab-btn" id="tab-game" onclick="switchTab('game')">Game Match-3</button>
                <button type="button" class="tab-btn" id="tab-contoh" onclick="switchTab('contoh')">Contoh Soal (6)</button>
                <button type="button" class="tab-btn" id="tab-latihan" onclick="switchTab('latihan')">Latihan Soal (15)</button>
                <button type="button" class="tab-btn" id="tab-refleksi" onclick="switchTab('refleksi')">Refleksi Akhir</button>
            </nav>

            <div class="topbar-right">
                <div class="score-chip" id="header-badge-info">Skor Game: 0</div>
                <button type="button" class="sound-btn" id="sound-toggle-btn" onclick="toggleSound()" title="Suara Efek">🔊</button>
                <button type="button" class="burger-btn" onclick="toggleMobileMenu()" aria-label="Buka Menu">☰</button>
            </div>
        </div>

        <div class="mobile-menu" id="mobile-menu">
            <button type="button" class="mobile-tab-btn active" id="mtab-beranda" onclick="switchTab('beranda'); toggleMobileMenu();">1. Beranda &amp; Tujuan Pembelajaran</button>
            <button type="button" class="mobile-tab-btn" id="mtab-materi" onclick="switchTab('materi'); toggleMobileMenu();">2. Materi &amp; Simulasi Interaktif</button>
            <button type="button" class="mobile-tab-btn" id="mtab-game" onclick="switchTab('game'); toggleMobileMenu();">3. Game Match-3 Permen (6×6)</button>
            <button type="button" class="mobile-tab-btn" id="mtab-contoh" onclick="switchTab('contoh'); toggleMobileMenu();">4. Contoh Soal (6 Soal)</button>
            <button type="button" class="mobile-tab-btn" id="mtab-latihan" onclick="switchTab('latihan'); toggleMobileMenu();">5. Latihan Soal (15 Soal)</button>
            <button type="button" class="mobile-tab-btn" id="mtab-refleksi" onclick="switchTab('refleksi'); toggleMobileMenu();">6. Refleksi Akhir</button>
        </div>
    </header>

    <!-- =====================================================================
         KONTEN UTAMA
         ===================================================================== -->
    <main class="page-container">

        <!-- ----------------------------------------------------------------- -->
        <!-- TAB 1: BERANDA & TUJUAN PEMBELAJARAN                              -->
        <!-- ----------------------------------------------------------------- -->
        <section class="section-view active" id="view-beranda">
            <div class="hero-card">
                <div class="hero-tag">🍬 Media Pembelajaran Interaktif • Tema Permen Ceria</div>
                <h1 class="hero-heading">Candy Crush Math: Peluang, Permutasi &amp; Kombinasi</h1>
                <p class="hero-sub">
                    Belajar matematika terasa lebih hidup dengan warna-warni permen <strong>Merah Stroberi</strong>, <strong>Biru Bluberi</strong>, <strong>Kuning Lemon</strong>, <strong>Hijau Apel</strong>, <strong>Ungu Anggur</strong>, dan <strong>Oranye Jeruk</strong>. Kuasai cara menentukan peluang, kombinasi, dan membedakan kapan urutan penting atau tidak!
                </p>

                <div style="display:flex; flex-wrap:wrap; gap:0.7rem; align-items:center; max-width:720px;">
                    <input type="text" id="student-name-home" oninput="syncStudentName(this.value)" placeholder="Masukkan nama kamu (opsional)..." class="txt-input" style="flex:1; min-width:220px;">
                    <button type="button" class="btn-candy btn-amber" onclick="switchTab('materi')">📘 Mulai Materi &amp; Simulasi</button>
                    <button type="button" class="btn-candy btn-white" onclick="switchTab('game')">🎮 Main Game Match-3</button>
                </div>
            </div>

            <!-- Tujuan Pembelajaran -->
            <div class="surface-card">
                <h2 class="card-title">🎯 Tujuan Pembelajaran</h2>
                <p class="card-desc">Fokus utama pembelajaran pada modul dan permainan ini meliputi:</p>
                <div class="grid-cols-3-resp">
                    <div style="background:#f0f9ff; border:1.5px solid #bae6fd; border-radius:16px; padding:1.1rem;">
                        <strong style="color:#0369a1; display:block; margin-bottom:0.35rem;">1. Menentukan Peluang</strong>
                        <p style="font-size:0.88rem; color:#334155;">Menentukan ruang sampel $n(S)$, banyak kejadian $n(A)$, nilai peluang $P(A)=\frac{n(A)}{n(S)}$, peluang komplemen, serta peluang menggunakan kombinasi.</p>
                    </div>
                    <div style="background:#fdf2f8; border:1.5px solid #fbcfe8; border-radius:16px; padding:1.1rem;">
                        <strong style="color:#be185d; display:block; margin-bottom:0.35rem;">2. Menentukan Kombinasi</strong>
                        <p style="font-size:0.88rem; color:#334155;">Menghitung banyak pilihan tanpa memperhatikan urutan menggunakan rumus $C(n,r)=\frac{n!}{r!(n-r)!}$ serta membandingkannya dengan permutasi $P(n,r)$.</p>
                    </div>
                    <div style="background:#f5f3ff; border:1.5px solid #ddd6fe; border-radius:16px; padding:1.1rem;">
                        <strong style="color:#5b21b6; display:block; margin-bottom:0.35rem;">3. Membedakan Penggunaannya</strong>
                        <p style="font-size:0.88rem; color:#334155;">Menganalisis konteks soal untuk membedakan kapan menggunakan <strong>Kombinasi</strong> (urutan tidak penting) dan kapan menggunakan <strong>Permutasi</strong> (urutan penting).</p>
                    </div>
                </div>
            </div>

            <!-- Peta Konsep Visual Sederhana & Tombol Lompat -->
            <div class="surface-card">
                <h2 class="card-title">🗺️ Peta Konsep &amp; Pintasan Bagian</h2>
                <p class="card-desc">Hubungan antar konsep dan tombol akses langsung ke setiap bagian:</p>

                <div style="background:#fdf8ff; border:1.5px solid #e9d5ff; border-radius:16px; padding:1rem; margin-bottom:1.15rem; font-size:0.88rem; color:#3b0764;">
                    <strong>Alur Konsep Inti:</strong>
                    Ruang Sampel &amp; Pencacahan → <strong>Permutasi</strong> (urutan diperhatikan: $AB \neq BA$) vs <strong>Kombinasi</strong> (urutan tidak diperhatikan: $\{A,B\}=\{B,A\}$) → <strong>Peluang Kejadian</strong> ($P(A)=\frac{n(A)}{n(S)}$, termasuk peluang pengambilan acak dengan kombinasi).
                </div>

                <div class="grid-cols-3-resp">
                    <button type="button" class="btn-candy btn-pink" onclick="switchTab('materi')">1. Materi &amp; Simulasi →</button>
                    <button type="button" class="btn-candy btn-purple" onclick="switchTab('game')">2. Game Match-3 Permen →</button>
                    <button type="button" class="btn-candy btn-amber" onclick="switchTab('contoh')">3. Contoh Soal (6 Soal) →</button>
                    <button type="button" class="btn-candy btn-emerald" onclick="switchTab('latihan')">4. Latihan Soal (15 Soal) →</button>
                    <button type="button" class="btn-candy btn-sky" onclick="switchTab('refleksi')">5. Refleksi Akhir →</button>
                    <button type="button" class="btn-candy btn-white" onclick="switchTab('latihan')">Uji Pemahaman Sekarang</button>
                </div>
            </div>
        </section>

        <!-- ----------------------------------------------------------------- -->
        <!-- TAB 2: MATERI LENGKAP & SIMULASI INTERAKTIF                      -->
        <!-- ----------------------------------------------------------------- -->
        <section class="section-view" id="view-materi">
            <div class="surface-card">
                <span style="font-size:0.76rem; font-weight:800; color:#7c3aed; text-transform:uppercase;">Materi Lengkap</span>
                <h2 class="card-title" style="font-size:1.6rem;">Peluang, Kombinasi &amp; Permutasi</h2>
                <p class="card-desc">
                    Pelajari definisi, rumus, serta panduan praktis membedakan kapan urutan berpengaruh (Permutasi) atau tidak berpengaruh (Kombinasi).
                </p>

                <div class="grid-cols-3-resp">
                    <!-- Peluang -->
                    <div style="background:#f0f9ff; border:1.5px solid #7dd3fc; border-radius:16px; padding:1.15rem;">
                        <h3 style="font-weight:800; color:#075985; margin-bottom:0.35rem;">Peluang Kejadian</h3>
                        <p style="font-size:0.86rem; color:#334155;">
                            Jika ruang sampel $S$ berhingga dengan anggota sama mungkin terjadi dan $A$ adalah kejadian dalam $S$, maka peluang kejadian $A$ adalah:
                        </p>
                        <div class="formula-strip">$$P(A) = \frac{n(A)}{n(S)}$$</div>
                        <p style="font-size:0.8rem; color:#475569;">
                            Nilai peluang selalu memenuhi $0 \le P(A) \le 1$. Peluang komplemen (bukan $A$): $P(A^c) = 1 - P(A)$.
                        </p>
                    </div>

                    <!-- Kombinasi -->
                    <div style="background:#fdf2f8; border:1.5px solid #f9a8d4; border-radius:16px; padding:1.15rem;">
                        <h3 style="font-weight:800; color:#9d174d; margin-bottom:0.35rem;">Kombinasi (Urutan Tidak Penting)</h3>
                        <p style="font-size:0.86rem; color:#334155;">
                            Banyak cara memilih $r$ unsur dari $n$ unsur berbeda tanpa memperhatikan urutan ($\{A, B\} = \{B, A\}$):
                        </p>
                        <div class="formula-strip">$$C(n, r) = \frac{n!}{r!(n - r)!}$$</div>
                        <p style="font-size:0.8rem; color:#475569;">
                            Contoh permen: memilih <strong>paket isi toples</strong> berisi 3 rasa permen berbeda—urutan memasukkan ke toples tidak mengubah isi paket.
                        </p>
                    </div>

                    <!-- Permutasi -->
                    <div style="background:#fffbeb; border:1.5px solid #fcd34d; border-radius:16px; padding:1.15rem;">
                        <h3 style="font-weight:800; color:#92400e; margin-bottom:0.35rem;">Permutasi (Urutan Penting)</h3>
                        <p style="font-size:0.86rem; color:#334155;">
                            Banyak cara menyusun $r$ unsur dari $n$ unsur berbeda dengan memperhatikan urutan ($(A, B) \neq (B, A)$):
                        </p>
                        <div class="formula-strip">$$P(n, r) = \frac{n!}{(n - r)!}$$</div>
                        <p style="font-size:0.8rem; color:#475569;">
                            Contoh permen: menyusun <strong>antrean/barisan warna permen</strong> dari kiri ke kanan—posisi kiri dan kanan berbeda.
                        </p>
                    </div>
                </div>

                <!-- Panduan Praktis Membedakan Kombinasi vs Permutasi -->
                <div style="background:#faf5ff; border:1.5px solid #d8b4fe; border-radius:16px; padding:1.15rem; margin-top:1.15rem;">
                    <h3 style="font-weight:800; color:#5b21b6; margin-bottom:0.4rem;">💡 Panduan Praktis Membedakan Kombinasi vs. Permutasi</h3>
                    <p style="font-size:0.88rem; color:#334155; margin-bottom:0.45rem;">
                        Ajukan satu pertanyaan uji sebelum menghitung: <strong>"Jika dua objek yang terpilih ditukar posisinya, apakah hasilnya menjadi susunan baru atau tetap dianggap pilihan yang sama?"</strong>
                    </p>
                    <ul style="padding-left:1.25rem; font-size:0.86rem; color:#334155; display:grid; gap:0.3rem;">
                        <li><strong>Gunakan Kombinasi</strong> jika jawabannya <em>tetap sama</em> (misalnya: memilih paket isi toples permen, memilih tim tanpa jabatan, mengambil bola/kartu sekaligus).</li>
                        <li><strong>Gunakan Permutasi</strong> jika jawabannya <em>menjadi susunan baru</em> (misalnya: menyusun antrean/barisan warna permen, jabatan ketua-wakil-sekretaris, kode PIN/sandi).</li>
                    </ul>
                </div>

                <!-- Tabel Perbandingan Permutasi vs Kombinasi vs Peluang -->
                <h3 style="font-weight:800; color:var(--text-main); margin-top:1.35rem; margin-bottom:0.25rem;">📊 Tabel Perbandingan Permutasi, Kombinasi &amp; Peluang</h3>
                <div class="table-scroll">
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>Aspek</th>
                                <th class="col-perm">Permutasi $P(n,r)$</th>
                                <th class="col-comb">Kombinasi $C(n,r)$</th>
                                <th class="col-prob">Peluang $P(A)$</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td><strong>Makna Utama</strong></td>
                                <td>Banyak susunan berurutan dari $r$ unsur dari $n$ unsur.</td>
                                <td>Banyak pilihan kelompok (tanpa urutan) dari $r$ unsur dari $n$ unsur.</td>
                                <td>Kemungkinan terjadinya suatu kejadian $A$ dari seluruh ruang sampel $S$.</td>
                            </tr>
                            <tr>
                                <td><strong>Peran Urutan</strong></td>
                                <td><strong>Penting</strong> ($AB \neq BA$).</td>
                                <td><strong>Tidak penting</strong> ($\{A,B\} = \{B,A\}$).</td>
                                <td>Bergantung pada konteks kejadian (bisa memakai kombinasi untuk $n(S)$ atau $n(A)$).</td>
                            </tr>
                            <tr>
                                <td><strong>Rumus</strong></td>
                                <td>$P(n,r) = \dfrac{n!}{(n-r)!}$</td>
                                <td>$C(n,r) = \dfrac{n!}{r!(n-r)!}$</td>
                                <td>$P(A) = \dfrac{n(A)}{n(S)}$</td>
                            </tr>
                            <tr>
                                <td><strong>Contoh Kasus</strong></td>
                                <td>Barisan 3 warna permen di rak dari 6 warna ($P(6,3)=120$).</td>
                                <td>Paket 3 rasa permen dalam toples dari 6 rasa ($C(6,3)=20$).</td>
                                <td>Ambil 2 permen merah sekaligus dari 4 merah &amp; 2 biru: $\frac{C(4,2)}{C(6,2)} = \frac{6}{15}$.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- SIMULASI 1: KALKULATOR KOMBINASI & PERMUTASI -->
            <div class="lab-dark-card">
                <h2 class="card-title" style="color:#fde047;">🧮 Simulasi 1: Kalkulator Kombinasi &amp; Permutasi</h2>
                <p class="card-desc" style="color:#e9d5ff;">
                    Geser atau ketik nilai $n$ ($1 \le n \le 12$) dan $r$ ($0 \le r \le n$) untuk melihat visualisasi langkah faktorialnya.
                </p>

                <div class="grid-cols-2-resp" style="align-items:start;">
                    <div style="background:rgba(255,255,255,0.08); border:1px solid rgba(255,255,255,0.18); border-radius:16px; padding:1rem;">
                        <div class="form-block">
                            <label class="form-lbl" style="color:#fde047;" for="sim-n-range">Banyak Objek Tersedia ($n$): <span id="sim-n-label">6</span></label>
                            <input type="range" id="sim-n-range" min="1" max="12" value="6" class="range-slider" oninput="syncSimInputs('n', this.value)">
                            <input type="number" id="sim-n-num" min="1" max="12" value="6" class="txt-input" style="margin-top:0.4rem;" onchange="syncSimInputs('n', this.value)">
                        </div>

                        <div class="form-block" style="margin-bottom:0;">
                            <label class="form-lbl" style="color:#6ee7b7;" for="sim-r-range">Banyak Objek Dipilih/Disusun ($r$): <span id="sim-r-label">3</span></label>
                            <input type="range" id="sim-r-range" min="0" max="6" value="3" class="range-slider" oninput="syncSimInputs('r', this.value)">
                            <input type="number" id="sim-r-num" min="0" max="12" value="3" class="txt-input" style="margin-top:0.4rem;" onchange="syncSimInputs('r', this.value)">
                        </div>
                    </div>

                    <div class="grid-cols-2-resp">
                        <div style="background:rgba(236,72,153,0.18); border:1.5px solid rgba(244,114,182,0.5); border-radius:16px; padding:1rem;">
                            <div style="font-size:0.78rem; font-weight:800; color:#fbcfe8;">KOMBINASI $C(n,r)$</div>
                            <div id="sim-comb-val" style="font-size:1.9rem; font-weight:900; color:#ffffff; margin:0.2rem 0;">20</div>
                            <div id="sim-comb-steps" class="steps-box"></div>
                        </div>

                        <div style="background:rgba(245,158,11,0.18); border:1.5px solid rgba(251,191,36,0.5); border-radius:16px; padding:1rem;">
                            <div style="font-size:0.78rem; font-weight:800; color:#fde047;">PERMUTASI $P(n,r)$</div>
                            <div id="sim-perm-val" style="font-size:1.9rem; font-weight:900; color:#ffffff; margin:0.2rem 0;">120</div>
                            <div id="sim-perm-steps" class="steps-box"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- SIMULASI 2: SIMULATOR PELUANG AMBIL PERMEN ACAK -->
            <div class="surface-card">
                <h2 class="card-title">🍬 Simulasi 2: Simulator Peluang Ambil Permen Acak</h2>
                <p class="card-desc">
                    Dalam stoples terdapat <strong>12 permen</strong> (masing-masing 2 permen dari 6 warna: Merah Stroberi, Biru Bluberi, Kuning Lemon, Hijau Apel, Ungu Anggur, Oranye Jeruk). Peluang teoritis terambil 1 warna tertentu adalah $\frac{2}{12} = \frac{1}{6} \approx 16,7\%$. Lakukan uji coba acak (dengan pengembalian) dan bandingkan frekuensi empirisnya!
                </p>

                <div class="candy-bag-preview">
                    <span class="mini-candy-pill" style="background:#e11d48;">🍓 Stroberi ×2</span>
                    <span class="mini-candy-pill" style="background:#0284c7;">🫐 Bluberi ×2</span>
                    <span class="mini-candy-pill lemon-pill" style="background:#eab308;">🍋 Lemon ×2</span>
                    <span class="mini-candy-pill" style="background:#16a34a;">🍏 Apel ×2</span>
                    <span class="mini-candy-pill" style="background:#7e22ce;">🍇 Anggur ×2</span>
                    <span class="mini-candy-pill" style="background:#ea580c;">🍊 Jeruk ×2</span>
                </div>

                <div style="display:flex; flex-wrap:wrap; gap:0.6rem; align-items:center; margin-bottom:1rem;">
                    <button type="button" class="btn-candy btn-pink" onclick="runCandyDraws(1)">Ambil 1x</button>
                    <button type="button" class="btn-candy btn-purple" onclick="runCandyDraws(10)">Ambil 10x</button>
                    <button type="button" class="btn-candy btn-sky" onclick="runCandyDraws(60)">Ambil 60x</button>
                    <button type="button" class="btn-candy btn-white" onclick="resetCandyDraws()">Reset Uji Coba</button>
                    <span style="font-size:0.86rem; font-weight:800; margin-left:auto;">
                        Total Percobaan: <span id="bag-total-draws" style="color:#7c3aed;">0</span>
                    </span>
                </div>

                <div class="table-scroll">
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>Warna Permen</th>
                                <th>Muncul</th>
                                <th>Frekuensi Empiris</th>
                                <th>Peluang Teoritis</th>
                            </tr>
                        </thead>
                        <tbody id="bag-stats-tbody">
                            <!-- Diisi via JS -->
                        </tbody>
                    </table>
                </div>

                <div style="display:flex; justify-content:flex-end; margin-top:1.15rem;">
                    <button type="button" class="btn-candy btn-purple" onclick="switchTab('game')">Lanjut ke Game Match-3 Permen →</button>
                </div>
            </div>
        </section>

        <!-- ----------------------------------------------------------------- -->
        <!-- TAB 3: GAME MATCH-3 PERMEN (PAPAN 6x6)                            -->
        <!-- ----------------------------------------------------------------- -->
        <section class="section-view" id="view-game">
            <div class="match3-layout">
                <!-- Papan 6x6 -->
                <div class="board-panel">
                    <div class="hud-row">
                        <div>
                            <h2 style="font-size:1.18rem; font-weight:900;">🍬 Match-3 Permen (6×6)</h2>
                            <span style="font-size:0.78rem; color:var(--text-muted);">Cocokkan 3+ warna sejenis (horizontal/vertikal)</span>
                        </div>
                        <div style="display:flex; align-items:center; gap:0.45rem; flex-wrap:wrap;">
                            <div class="hud-stat">Skor: <span id="m3-score">0</span></div>
                            <div class="hud-stat">Combo Maks: ×<span id="m3-max-combo">1</span></div>
                            <button type="button" class="btn-candy btn-white" style="padding:0.4rem 0.75rem; font-size:0.78rem;" onclick="shuffleMatch3()">🔀 Acak</button>
                        </div>
                    </div>

                    <div class="combo-status" id="m3-combo-msg">Klik dua permen bersebelahan atau geser untuk menukar!</div>

                    <div class="grid-6x6" id="m3-grid" aria-label="Papan Permainan Match-3 6x6">
                        <!-- 36 Petak Permen via JS -->
                    </div>
                </div>

                <!-- Panel Statistik Peluang Real-Time & Tantangan Konsep Singkat -->
                <div>
                    <div class="surface-card" style="margin-bottom:1.15rem; padding:1.25rem;">
                        <h3 style="font-size:1.05rem; font-weight:900; color:#0369a1;">📈 Statistik &amp; Peluang Real-Time Papan ($n(S)=36$)</h3>
                        <p style="font-size:0.8rem; color:var(--text-muted); margin-top:0.2rem;">
                            Distribusi 36 petak permen saat ini dan peluang teoritis terambil 1 petak warna tertentu: $P(A) = \frac{n(A)}{36}$.
                        </p>
                        <div class="board-stats-grid" id="m3-prob-grid">
                            <!-- 6 Warna Permen via JS -->
                        </div>
                    </div>

                    <!-- Tantangan Konsep Singkat di Sela Permainan -->
                    <div class="mini-challenge-box">
                        <div style="display:flex; justify-content:space-between; align-items:center; gap:0.5rem; margin-bottom:0.4rem;">
                            <span style="font-size:0.74rem; font-weight:900; color:#92400e; text-transform:uppercase;">⚡ Tantangan Konsep Singkat</span>
                            <button type="button" class="btn-candy btn-amber" style="padding:0.35rem 0.7rem; font-size:0.75rem;" onclick="nextMiniChallenge()">Soal Berikutnya</button>
                        </div>
                        <p id="mc-question-text" style="font-size:0.88rem; font-weight:700; color:#1e1b4b; margin-bottom:0.65rem;"></p>
                        <div id="mc-options-wrap"></div>
                        <div id="mc-feedback-box" style="display:none; margin-top:0.6rem; padding:0.7rem 0.85rem; border-radius:12px; font-size:0.82rem; font-weight:600;"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ----------------------------------------------------------------- -->
        <!-- TAB 4: CONTOH SOAL (6 SOAL BERTAHAP)                              -->
        <!-- ----------------------------------------------------------------- -->
        <section class="section-view" id="view-contoh">
            <div class="surface-card">
                <span style="font-size:0.76rem; font-weight:800; color:#d97706; text-transform:uppercase;">Contoh Soal Bertahap</span>
                <h2 class="card-title" style="font-size:1.6rem;">6 Contoh Soal &amp; Langkah Penyelesaian</h2>
                <p class="card-desc">
                    Pelajari langkah demi langkah menentukan peluang dasar, menghitung kombinasi, membedakan permutasi vs kombinasi, serta peluang menggunakan kombinasi.
                </p>

                <div id="contoh-soal-list">
                    <!-- 6 Contoh Soal via JS -->
                </div>

                <div style="display:flex; justify-content:flex-end; margin-top:0.6rem;">
                    <button type="button" class="btn-candy btn-emerald" onclick="switchTab('latihan')">Lanjut ke 15 Latihan Soal →</button>
                </div>
            </div>
        </section>

        <!-- ----------------------------------------------------------------- -->
        <!-- TAB 5: LATIHAN SOAL (15 SOAL INTERAKTIF)                          -->
        <!-- ----------------------------------------------------------------- -->
        <section class="section-view" id="view-latihan">
            <div class="surface-card" style="padding:1.25rem 1.5rem;">
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:0.6rem;">
                    <div>
                        <span style="font-size:0.75rem; font-weight:800; color:#059669; text-transform:uppercase;">Latihan Interaktif</span>
                        <h2 class="card-title" style="margin-bottom:0;">15 Soal Peluang, Kombinasi &amp; Pembedaan Konsep</h2>
                    </div>
                    <div style="display:flex; align-items:center; gap:0.6rem; font-size:0.86rem; font-weight:800;">
                        <span>Terjawab: <span id="quiz-answered-count" style="color:#7c3aed;">0/15</span></span>
                        <button type="button" class="btn-candy btn-emerald" onclick="gradeAllFifteen()">Periksa &amp; Hitung Skor</button>
                    </div>
                </div>
            </div>

            <!-- Ringkasan Skor Akhir & Persentase Ketepatan -->
            <div class="surface-card" id="quiz-result-card" style="display:none; background:linear-gradient(135deg,#059669,#0284c7); color:#ffffff; border-color:rgba(255,255,255,0.45);">
                <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:1rem;">
                    <div>
                        <span style="background:rgba(255,255,255,0.2); padding:0.2rem 0.7rem; border-radius:999px; font-size:0.74rem; font-weight:800;">HASIL EVALUASI 15 SOAL</span>
                        <h3 id="quiz-result-heading" style="font-size:1.4rem; font-weight:900; margin-top:0.35rem;">Hasil Latihan Kamu</h3>
                        <p id="quiz-result-sub" style="font-size:0.88rem; color:#e0f2fe;"></p>
                    </div>
                    <div style="background:rgba(255,255,255,0.16); padding:0.85rem 1.2rem; border-radius:16px; text-align:center;">
                        <div style="font-size:0.72rem; font-weight:800;">SKOR &amp; KETEPATAN</div>
                        <div id="quiz-score-big" style="font-size:1.95rem; font-weight:900; color:#fde047;">0 / 100</div>
                        <div id="quiz-acc-text" style="font-size:0.8rem; font-weight:700;">Benar: 0/15 (0%)</div>
                    </div>
                </div>
                <div style="display:flex; flex-wrap:wrap; gap:0.65rem; margin-top:1rem;">
                    <button type="button" class="btn-candy btn-white" onclick="resetFifteenQuiz()">↻ Ulangi 15 Soal</button>
                    <button type="button" class="btn-candy btn-amber" onclick="switchTab('refleksi')">Lanjut ke Refleksi Akhir →</button>
                </div>
            </div>

            <div class="quiz-grid-layout">
                <!-- Navigasi Nomor 1 - 15 -->
                <div class="surface-card" style="margin-bottom:0; padding:1.15rem;">
                    <h3 style="font-size:0.96rem; font-weight:800;">Pilih Nomor Soal (1–15)</h3>
                    <div class="q-num-grid" id="quiz-num-buttons">
                        <!-- 15 Tombol via JS -->
                    </div>
                    <div style="font-size:0.75rem; color:var(--text-muted); display:grid; gap:0.25rem;">
                        <div>⬜ Belum dijawab</div>
                        <div>🟪 Sudah dipilih</div>
                        <div>🟩 Benar (setelah diperiksa)</div>
                        <div>🟥 Kurang tepat (setelah diperiksa)</div>
                    </div>
                </div>

                <!-- Kartu Soal Aktif -->
                <div class="surface-card" style="margin-bottom:0;">
                    <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:0.5rem; padding-bottom:0.65rem; margin-bottom:0.85rem; border-bottom:1.5px solid #fce7f3;">
                        <div style="display:flex; gap:0.45rem; align-items:center; flex-wrap:wrap;">
                            <span id="q15-num-pill" style="background:#7c3aed; color:#fff; font-weight:800; font-size:0.8rem; padding:0.25rem 0.7rem; border-radius:999px;">Soal 1 / 15</span>
                            <span id="q15-topic-pill" style="background:#fdf2f8; color:#be185d; font-weight:700; font-size:0.78rem; padding:0.25rem 0.7rem; border-radius:999px;">Topik</span>
                        </div>
                        <button type="button" class="btn-candy btn-amber" style="padding:0.38rem 0.78rem; font-size:0.78rem;" onclick="toggleCurrentHint()">
                            💡 Petunjuk (Hint)
                        </button>
                    </div>

                    <div id="q15-prompt" style="font-size:1rem; font-weight:600; margin-bottom:0.95rem;"></div>

                    <div id="q15-choices"></div>

                    <div class="hint-panel" id="q15-hint-panel">
                        <strong>💡 Petunjuk:</strong>
                        <div id="q15-hint-content" style="margin-top:0.25rem;"></div>
                    </div>

                    <div class="explain-panel" id="q15-explain-panel">
                        <strong>📘 Pembahasan:</strong>
                        <div id="q15-explain-content" style="margin-top:0.25rem;"></div>
                    </div>

                    <div style="display:flex; justify-content:space-between; gap:0.7rem; margin-top:1.15rem; padding-top:0.9rem; border-top:1.5px solid #fce7f3;">
                        <button type="button" class="btn-candy btn-white" id="q15-prev-btn" onclick="changeQuizIndex(-1)">← Sebelumnya</button>
                        <button type="button" class="btn-candy btn-purple" id="q15-next-btn" onclick="changeQuizIndex(1)">Selanjutnya →</button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ----------------------------------------------------------------- -->
        <!-- TAB 6: REFLEKSI AKHIR                                             -->
        <!-- ----------------------------------------------------------------- -->
        <section class="section-view" id="view-refleksi">
            <div class="surface-card">
                <span style="font-size:0.76rem; font-weight:800; color:#0284c7; text-transform:uppercase;">Refleksi Pembelajaran</span>
                <h2 class="card-title" style="font-size:1.6rem;">Refleksi Akhir Siswa</h2>
                <p class="card-desc">
                    Lakukan pengecekan pemahaman diri dan tuliskan refleksimu. Ringkasan di sebelah kanan terbarui otomatis dan dapat disalin atau dicetak/disimpan sebagai PDF.
                </p>

                <div class="grid-cols-2-resp" style="align-items:start;">
                    <div>
                        <div class="grid-cols-2-resp" style="gap:0.75rem;">
                            <div class="form-block">
                                <label class="form-lbl" for="ref-student-name">Nama Siswa</label>
                                <input type="text" id="ref-student-name" class="txt-input" placeholder="Nama lengkapmu..." oninput="syncStudentName(this.value)">
                            </div>
                            <div class="form-block">
                                <label class="form-lbl" for="ref-student-class">Kelas</label>
                                <input type="text" id="ref-student-class" class="txt-input" placeholder="Contoh: XII IPA 1 / XI-2" oninput="updateReflectionBox()">
                            </div>
                        </div>

                        <div class="form-block">
                            <span class="form-lbl">1. Checklist Pemahaman Diri</span>
                            <div style="background:#fdf8ff; border:1.5px solid #e9d5ff; border-radius:16px; padding:0.9rem; display:grid; gap:0.55rem; font-size:0.88rem;">
                                <label style="display:flex; gap:0.55rem; align-items:flex-start; cursor:pointer;">
                                    <input type="checkbox" class="refl-check" value="Saya mampu menentukan peluang kejadian tunggal, komplemen, dan peluang dengan kombinasi." onchange="updateReflectionBox()" style="margin-top:0.25rem; accent-color:#7c3aed;">
                                    <span>Saya mampu menentukan peluang kejadian tunggal, komplemen, dan peluang dengan kombinasi.</span>
                                </label>
                                <label style="display:flex; gap:0.55rem; align-items:flex-start; cursor:pointer;">
                                    <input type="checkbox" class="refl-check" value="Saya mampu menghitung nilai kombinasi C(n,r) serta membandingkannya dengan permutasi P(n,r)." onchange="updateReflectionBox()" style="margin-top:0.25rem; accent-color:#7c3aed;">
                                    <span>Saya mampu menghitung nilai kombinasi $C(n,r)$ serta membandingkannya dengan permutasi $P(n,r)$.</span>
                                </label>
                                <label style="display:flex; gap:0.55rem; align-items:flex-start; cursor:pointer;">
                                    <input type="checkbox" class="refl-check" value="Saya mampu membedakan kapan urutan penting (Permutasi) dan kapan urutan tidak penting (Kombinasi)." onchange="updateReflectionBox()" style="margin-top:0.25rem; accent-color:#7c3aed;">
                                    <span>Saya mampu membedakan kapan urutan penting (Permutasi) dan kapan urutan tidak penting (Kombinasi).</span>
                                </label>
                            </div>
                        </div>

                        <div class="form-block">
                            <label class="form-lbl" for="ref-most-understood">2a. Apa yang paling kamu pahami dari materi Peluang, Permutasi, dan Kombinasi hari ini?</label>
                            <textarea id="ref-most-understood" rows="2" class="txt-area" placeholder="Tuliskan bagian yang paling kamu pahami..." oninput="updateReflectionBox()"></textarea>
                        </div>

                        <div class="form-block">
                            <label class="form-lbl" for="ref-still-confusing">2b. Bagian mana yang masih membingungkan atau perlu kamu latih lagi?</label>
                            <textarea id="ref-still-confusing" rows="2" class="txt-area" placeholder="Tuliskan bagian yang masih menantang..." oninput="updateReflectionBox()"></textarea>
                        </div>

                        <div class="form-block" style="margin-bottom:0;">
                            <label class="form-lbl" for="ref-how-distinguish">2c. Bagaimana cara atau langkahmu membedakan kapan memakai Permutasi dan kapan memakai Kombinasi?</label>
                            <textarea id="ref-how-distinguish" rows="2" class="txt-area" placeholder="Jelaskan cara membedakannya menurut bahasamu sendiri..." oninput="updateReflectionBox()"></textarea>
                        </div>
                    </div>

                    <div class="reflect-summary-card">
                        <div style="display:flex; justify-content:space-between; align-items:center;">
                            <div>
                                <span style="font-size:0.72rem; font-weight:800; color:#fde047; text-transform:uppercase;">RINGKASAN REFLEKSI</span>
                                <h3 style="font-size:1.18rem; font-weight:900;">Catatan Belajar Siswa</h3>
                            </div>
                            <span style="font-size:1.5rem;">🌟</span>
                        </div>

                        <pre class="reflect-pre" id="reflection-output-pre"></pre>

                        <div class="no-print" style="display:flex; flex-wrap:wrap; gap:0.65rem;">
                            <button type="button" class="btn-candy btn-emerald" style="flex:1;" onclick="copyReflectionText()">📋 Salin Ringkasan Refleksi</button>
                            <button type="button" class="btn-candy btn-amber" style="flex:1;" onclick="window.print()">🖨️ Cetak / Simpan PDF</button>
                        </div>

                        <div id="copy-confirm-msg" style="display:none; margin-top:0.6rem; font-size:0.82rem; font-weight:700; color:#6ee7b7; text-align:center;">
                            ✓ Ringkasan refleksi berhasil disalin ke clipboard!
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- =====================================================================
         FOOTER
         ===================================================================== -->
    <footer class="site-foot">
        <strong>Candy Crush Math</strong> • Media Pembelajaran Interaktif Peluang, Permutasi &amp; Kombinasi
    </footer>

    <!-- =====================================================================
         JAVASCRIPT MANDIRI & LENGKAP
         ===================================================================== -->
    <script>
        /* -------------------------------------------------------------------
           1. RENDER RUMUS KATEX
           ------------------------------------------------------------------- */
        function renderMath() {
            if (typeof renderMathInElement === "function") {
                try {
                    renderMathInElement(document.body, {
                        delimiters: [
                            { left: "$$", right: "$$", display: true },
                            { left: "$", right: "$", display: false }
                        ],
                        throwOnError: false
                    });
                } catch (e) {
                    // Aman jika KaTeX sedang diproses
                }
            }
        }

        /* -------------------------------------------------------------------
           2. EFEK SUARA RINGAN (WEB AUDIO API)
           ------------------------------------------------------------------- */
        let soundActive = true;
        let webAudioCtx = null;

        function playEffectTone(freq, dur = 0.12, delay = 0, kind = "sine") {
            if (!soundActive) return;
            try {
                if (!webAudioCtx) webAudioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (webAudioCtx.state === "suspended") webAudioCtx.resume();
                const osc = webAudioCtx.createOscillator();
                const gain = webAudioCtx.createGain();
                osc.type = kind;
                osc.frequency.setValueAtTime(freq, webAudioCtx.currentTime + delay);
                gain.gain.setValueAtTime(0.07, webAudioCtx.currentTime + delay);
                gain.gain.exponentialRampToValueAtTime(0.001, webAudioCtx.currentTime + delay + dur);
                osc.connect(gain);
                gain.connect(webAudioCtx.destination);
                osc.start(webAudioCtx.currentTime + delay);
                osc.stop(webAudioCtx.currentTime + delay + dur);
            } catch (e) {}
        }

        function toggleSound() {
            soundActive = !soundActive;
            document.getElementById("sound-toggle-btn").textContent = soundActive ? "🔊" : "🔇";
        }

        /* -------------------------------------------------------------------
           3. NAVIGASI TAB & IDENTITAS SISWA
           ------------------------------------------------------------------- */
        const ALL_TABS = ["beranda", "materi", "game", "contoh", "latihan", "refleksi"];
        let activeStudentName = "";

        function switchTab(tabName) {
            ALL_TABS.forEach(name => {
                const viewEl = document.getElementById(`view-${name}`);
                const tabBtn = document.getElementById(`tab-${name}`);
                const mtabBtn = document.getElementById(`mtab-${name}`);
                const isSelected = name === tabName;
                if (viewEl) viewEl.classList.toggle("active", isSelected);
                if (tabBtn) tabBtn.classList.toggle("active", isSelected);
                if (mtabBtn) mtabBtn.classList.toggle("active", isSelected);
            });
            window.scrollTo({ top: 0, behavior: "smooth" });
            renderMath();
            if (tabName === "refleksi") updateReflectionBox();
        }

        function toggleMobileMenu() {
            document.getElementById("mobile-menu").classList.toggle("open");
        }

        function syncStudentName(val) {
            activeStudentName = val;
            const homeInp = document.getElementById("student-name-home");
            const refInp = document.getElementById("ref-student-name");
            if (homeInp && homeInp.value !== val) homeInp.value = val;
            if (refInp && refInp.value !== val) refInp.value = val;
            updateReflectionBox();
        }

        /* -------------------------------------------------------------------
           4. SIMULASI 1: KALKULATOR KOMBINASI & PERMUTASI
           ------------------------------------------------------------------- */
        function fact(num) {
            let out = 1;
            for (let i = 2; i <= num; i++) out *= i;
            return out;
        }

        function syncSimInputs(source, rawVal) {
            let n = parseInt(document.getElementById("sim-n-num").value, 10) || 1;
            let r = parseInt(document.getElementById("sim-r-num").value, 10) || 0;

            if (source === "n") {
                n = Math.min(12, Math.max(1, parseInt(rawVal, 10) || 1));
            } else {
                r = Math.min(12, Math.max(0, parseInt(rawVal, 10) || 0));
            }

            if (r > n) r = n;

            document.getElementById("sim-n-range").value = n;
            document.getElementById("sim-n-num").value = n;
            document.getElementById("sim-n-label").textContent = n;

            document.getElementById("sim-r-range").max = n;
            document.getElementById("sim-r-range").value = r;
            document.getElementById("sim-r-num").max = n;
            document.getElementById("sim-r-num").value = r;
            document.getElementById("sim-r-label").textContent = r;

            const nFact = fact(n);
            const rFact = fact(r);
            const nrFact = fact(n - r);

            const combVal = nFact / (rFact * nrFact);
            const permVal = nFact / nrFact;

            document.getElementById("sim-comb-val").textContent = combVal.toLocaleString("id-ID");
            document.getElementById("sim-comb-steps").innerHTML =
                `C(${n},${r}) = ${n}! / (${r}! × ${n - r}!)<br>` +
                `= ${nFact.toLocaleString("id-ID")} / (${rFact.toLocaleString("id-ID")} × ${nrFact.toLocaleString("id-ID")})<br>` +
                `= <strong>${combVal.toLocaleString("id-ID")}</strong>`;

            document.getElementById("sim-perm-val").textContent = permVal.toLocaleString("id-ID");
            document.getElementById("sim-perm-steps").innerHTML =
                `P(${n},${r}) = ${n}! / (${n - r}!)<br>` +
                `= ${nFact.toLocaleString("id-ID")} / ${nrFact.toLocaleString("id-ID")}<br>` +
                `= <strong>${permVal.toLocaleString("id-ID")}</strong>`;
        }

        /* -------------------------------------------------------------------
           5. SIMULASI 2: PELUANG AMBIL PERMEN ACAK (12 PERMEN, 6 WARNA)
           ------------------------------------------------------------------- */
        const CANDY_FLAVORS = [
            { id: 0, name: "Merah Stroberi", short: "Stroberi", emoji: "🍓", color: "#e11d48", cls: "candy-c0" },
            { id: 1, name: "Biru Bluberi", short: "Bluberi", emoji: "🫐", color: "#0284c7", cls: "candy-c1" },
            { id: 2, name: "Kuning Lemon", short: "Lemon", emoji: "🍋", color: "#eab308", cls: "candy-c2" },
            { id: 3, name: "Hijau Apel", short: "Apel", emoji: "🍏", color: "#16a34a", cls: "candy-c3" },
            { id: 4, name: "Ungu Anggur", short: "Anggur", emoji: "🍇", color: "#7e22ce", cls: "candy-c4" },
            { id: 5, name: "Oranye Jeruk", short: "Jeruk", emoji: "🍊", color: "#ea580c", cls: "candy-c5" }
        ];

        let bagTotal = 0;
        let bagCounts = [0, 0, 0, 0, 0, 0];

        function runCandyDraws(count) {
            playEffectTone(520, 0.1, 0, "sine");
            for (let i = 0; i < count; i++) {
                const pick = Math.floor(Math.random() * CANDY_FLAVORS.length);
                bagCounts[pick]++;
                bagTotal++;
            }
            renderBagTable();
        }

        function resetCandyDraws() {
            bagTotal = 0;
            bagCounts = [0, 0, 0, 0, 0, 0];
            renderBagTable();
        }

        function renderBagTable() {
            document.getElementById("bag-total-draws").textContent = bagTotal;
            const tbody = document.getElementById("bag-stats-tbody");
            tbody.innerHTML = CANDY_FLAVORS.map((f, idx) => {
                const c = bagCounts[idx];
                const emp = bagTotal > 0 ? `${(c / bagTotal).toFixed(3)} (${((c / bagTotal) * 100).toFixed(1)}%)` : "0.000 (0.0%)";
                return `
                    <tr>
                        <td><span class="color-dot" style="background:${f.color}; margin-right:6px;"></span><strong>${f.name}</strong></td>
                        <td>${c}</td>
                        <td><strong>${emp}</strong></td>
                        <td>2/12 = 1/6 (16.7%)</td>
                    </tr>
                `;
            }).join("");
        }

        /* -------------------------------------------------------------------
           6. GAME MATCH-3 PERMEN (PAPAN 6x6) + STATISTIK & TANTANGAN SINGKAT
           ------------------------------------------------------------------- */
        const GRID_N = 6;
        let m3Board = [];
        let m3Selected = null;
        let m3DragStart = null;
        let m3Busy = false;
        let m3Score = 0;
        let m3MaxCombo = 1;

        function initMatch3Board() {
            m3Board = Array.from({ length: GRID_N }, () => Array(GRID_N).fill(0));
            for (let r = 0; r < GRID_N; r++) {
                for (let c = 0; c < GRID_N; c++) {
                    let chosen;
                    do {
                        chosen = Math.floor(Math.random() * CANDY_FLAVORS.length);
                    } while (
                        (c >= 2 && m3Board[r][c - 1] === chosen && m3Board[r][c - 2] === chosen) ||
                        (r >= 2 && m3Board[r - 1][c] === chosen && m3Board[r - 2][c] === chosen)
                    );
                    m3Board[r][c] = chosen;
                }
            }
            renderMatch3Board();
            updateMatch3Stats();
        }

        function shuffleMatch3() {
            if (m3Busy) return;
            playEffectTone(480, 0.12);
            initMatch3Board();
            document.getElementById("m3-combo-msg").textContent = "Papan permen diacak ulang!";
        }

        function renderMatch3Board() {
            const gridEl = document.getElementById("m3-grid");
            gridEl.innerHTML = "";

            for (let r = 0; r < GRID_N; r++) {
                for (let c = 0; c < GRID_N; c++) {
                    const id = m3Board[r][c];
                    const flavor = CANDY_FLAVORS[id];
                    const isSel = m3Selected && m3Selected.r === r && m3Selected.c === c;

                    const btn = document.createElement("button");
                    btn.type = "button";
                    btn.dataset.r = r;
                    btn.dataset.c = c;
                    btn.className = `tile-btn candy-c${id}${isSel ? " selected" : ""}`;
                    btn.title = flavor.name;
                    btn.innerHTML = `<span class="tile-emoji">${flavor.emoji}</span><span class="tile-label">${flavor.short.slice(0, 3).toUpperCase()}</span>`;

                    btn.addEventListener("click", () => handleTileTap(r, c));
                    btn.addEventListener("pointerdown", (e) => {
                        m3DragStart = { r, c, x: e.clientX, y: e.clientY };
                    });
                    btn.addEventListener("pointerup", (e) => {
                        if (!m3DragStart) return;
                        const dx = e.clientX - m3DragStart.x;
                        const dy = e.clientY - m3DragStart.y;
                        if (Math.max(Math.abs(dx), Math.abs(dy)) > 20) {
                            let tr = m3DragStart.r;
                            let tc = m3DragStart.c;
                            if (Math.abs(dx) > Math.abs(dy)) tc += dx > 0 ? 1 : -1;
                            else tr += dy > 0 ? 1 : -1;
                            if (tr >= 0 && tr < GRID_N && tc >= 0 && tc < GRID_N) {
                                m3Selected = null;
                                swapMatch3Tiles(m3DragStart.r, m3DragStart.c, tr, tc);
                            }
                        }
                        m3DragStart = null;
                    });

                    gridEl.appendChild(btn);
                }
            }
        }

        function handleTileTap(r, c) {
            if (m3Busy) return;
            if (!m3Selected) {
                m3Selected = { r, c };
                playEffectTone(390, 0.07);
                renderMatch3Board();
                return;
            }
            if (m3Selected.r === r && m3Selected.c === c) {
                m3Selected = null;
                renderMatch3Board();
                return;
            }
            const dist = Math.abs(m3Selected.r - r) + Math.abs(m3Selected.c - c);
            if (dist === 1) {
                const r1 = m3Selected.r, c1 = m3Selected.c;
                m3Selected = null;
                swapMatch3Tiles(r1, c1, r, c);
            } else {
                m3Selected = { r, c };
                playEffectTone(390, 0.07);
                renderMatch3Board();
            }
        }

        function findLineMatches() {
            const coords = new Set();
            for (let r = 0; r < GRID_N; r++) {
                for (let c = 0; c < GRID_N - 2; c++) {
                    const v = m3Board[r][c];
                    if (v !== null && m3Board[r][c + 1] === v && m3Board[r][c + 2] === v) {
                        coords.add(`${r},${c}`);
                        coords.add(`${r},${c + 1}`);
                        coords.add(`${r},${c + 2}`);
                    }
                }
            }
            for (let c = 0; c < GRID_N; c++) {
                for (let r = 0; r < GRID_N - 2; r++) {
                    const v = m3Board[r][c];
                    if (v !== null && m3Board[r + 1][c] === v && m3Board[r + 2][c] === v) {
                        coords.add(`${r},${c}`);
                        coords.add(`${r + 1},${c}`);
                        coords.add(`${r + 2},${c}`);
                    }
                }
            }
            return coords;
        }

        async function swapMatch3Tiles(r1, c1, r2, c2) {
            m3Busy = true;
            [m3Board[r1][c1], m3Board[r2][c2]] = [m3Board[r2][c2], m3Board[r1][c1]];
            renderMatch3Board();

            if (findLineMatches().size === 0) {
                playEffectTone(200, 0.14, 0, "triangle");
                await new Promise(res => setTimeout(res, 200));
                [m3Board[r1][c1], m3Board[r2][c2]] = [m3Board[r2][c2], m3Board[r1][c1]];
                renderMatch3Board();
                m3Busy = false;
                return;
            }

            await processMatch3Chain(1);
            m3Busy = false;
        }

        async function processMatch3Chain(comboNum) {
            const matched = findLineMatches();
            if (matched.size === 0) return;

            playEffectTone(460 + comboNum * 75, 0.12, 0, "sine");
            if (comboNum > m3MaxCombo) m3MaxCombo = comboNum;
            const gained = matched.size * 10 * comboNum;
            m3Score += gained;

            document.getElementById("m3-score").textContent = m3Score;
            document.getElementById("m3-max-combo").textContent = m3MaxCombo;
            document.getElementById("header-badge-info").textContent = `Skor Game: ${m3Score}`;
            document.getElementById("m3-combo-msg").textContent =
                comboNum > 1 ? `🔥 Combo ×${comboNum}! +${gained} poin` : `✨ Cocok ${matched.size} permen! +${gained} poin`;

            matched.forEach(key => {
                const [r, c] = key.split(",").map(Number);
                const tile = document.querySelector(`#m3-grid [data-r="${r}"][data-c="${c}"]`);
                if (tile) tile.classList.add("pop-anim");
                m3Board[r][c] = null;
            });

            await new Promise(res => setTimeout(res, 260));

            for (let c = 0; c < GRID_N; c++) {
                let targetRow = GRID_N - 1;
                for (let r = GRID_N - 1; r >= 0; r--) {
                    if (m3Board[r][c] !== null) {
                        m3Board[targetRow][c] = m3Board[r][c];
                        if (targetRow !== r) m3Board[r][c] = null;
                        targetRow--;
                    }
                }
                for (let r = targetRow; r >= 0; r--) {
                    m3Board[r][c] = Math.floor(Math.random() * CANDY_FLAVORS.length);
                }
            }

            renderMatch3Board();
            updateMatch3Stats();
            await new Promise(res => setTimeout(res, 200));
            await processMatch3Chain(comboNum + 1);
        }

        function updateMatch3Stats() {
            const counts = [0, 0, 0, 0, 0, 0];
            for (let r = 0; r < GRID_N; r++) {
                for (let c = 0; c < GRID_N; c++) {
                    counts[m3Board[r][c]]++;
                }
            }

            const grid = document.getElementById("m3-prob-grid");
            grid.innerHTML = CANDY_FLAVORS.map((f, idx) => {
                const nA = counts[idx];
                const pct = ((nA / 36) * 100).toFixed(1);
                return `
                    <div class="stat-color-box">
                        <span style="display:flex; align-items:center; gap:0.35rem;">
                            <span class="color-dot" style="background:${f.color};"></span>
                            <span>${f.emoji} ${f.short}</span>
                        </span>
                        <span>${nA}/36 (${pct}%)</span>
                    </div>
                `;
            }).join("");
        }

        /* Tantangan Konsep Singkat di Sela Permainan */
        const MINI_CHALLENGES = [
            {
                q: "Menyusun 3 warna permen berbaris dari kiri ke kanan di etalase (urutan diperhatikan) memakai konsep ...",
                opts: ["Kombinasi", "Permutasi", "Komplemen"],
                ans: 1,
                why: "Karena urutan kiri ke kanan memengaruhi susunan barisan, digunakan Permutasi."
            },
            {
                q: "Memilih 3 rasa permen untuk dimasukkan ke dalam 1 toples campuran (urutan tidak penting) memakai konsep ...",
                opts: ["Kombinasi", "Permutasi", "Frekuensi Harapan"],
                ans: 0,
                why: "Isi toples dicampur tanpa urutan sehingga memakai Kombinasi."
            },
            {
                q: "Jika di papan terdapat 9 permen Merah Stroberi dari 36 petak, peluang terambil 1 Merah Stroberi secara acak adalah ...",
                opts: ["9/36 = 1/4", "1/9", "1/3"],
                ans: 0,
                why: "P(Merah) = n(Merah) / n(S) = 9 / 36 = 1/4."
            },
            {
                q: "Banyak paket kombinasi 2 rasa permen berbeda yang dipilih dari 5 rasa permen adalah ...",
                opts: ["5", "10", "20"],
                ans: 1,
                why: "C(5,2) = (5 × 4) / (2 × 1) = 10 paket."
            }
        ];

        let mcIdx = 0;

        function renderMiniChallenge() {
            const item = MINI_CHALLENGES[mcIdx];
            document.getElementById("mc-question-text").textContent = item.q;
            const fb = document.getElementById("mc-feedback-box");
            fb.style.display = "none";

            document.getElementById("mc-options-wrap").innerHTML = item.opts.map((opt, i) => `
                <button type="button" class="choice-btn" style="padding:0.6rem 0.85rem; font-size:0.86rem; margin-bottom:0.45rem;" onclick="answerMiniChallenge(${i})">
                    <span class="choice-letter">${i + 1}</span>
                    <span>${opt}</span>
                </button>
            `).join("");
        }

        function answerMiniChallenge(chosenIdx) {
            const item = MINI_CHALLENGES[mcIdx];
            const fb = document.getElementById("mc-feedback-box");
            fb.style.display = "block";
            if (chosenIdx === item.ans) {
                m3Score += 25;
                document.getElementById("m3-score").textContent = m3Score;
                document.getElementById("header-badge-info").textContent = `Skor Game: ${m3Score}`;
                playEffectTone(680, 0.14, 0, "sine");
                fb.style.background = "#ecfdf5";
                fb.style.border = "1.5px solid #34d399";
                fb.style.color = "#064e3b";
                fb.textContent = `Benar (+25 poin)! ${item.why}`;
            } else {
                playEffectTone(210, 0.14, 0, "triangle");
                fb.style.background = "#fff1f2";
                fb.style.border = "1.5px solid #fda4af";
                fb.style.color = "#881337";
                fb.textContent = `Belum tepat. ${item.why}`;
            }
        }

        function nextMiniChallenge() {
            mcIdx = (mcIdx + 1) % MINI_CHALLENGES.length;
            renderMiniChallenge();
        }

        /* -------------------------------------------------------------------
           7. CONTOH SOAL (6 SOAL BERTAHAP)
           ------------------------------------------------------------------- */
        const SIX_EXAMPLES = [
            {
                id: 1,
                title: "Contoh 1 — Menentukan Peluang Dasar",
                q: "Sebuah kantong berisi 6 permen Merah Stroberi dan 4 permen Hijau Apel. Jika diambil 1 permen secara acak, tentukan peluang terambilnya permen Hijau Apel!",
                steps: [
                    "Banyak seluruh permen (ruang sampel): $n(S) = 6 + 4 = 10$.",
                    "Banyak permen Hijau Apel: $n(A) = 4$.",
                    "Peluang terambil Hijau Apel: $P(A) = \\frac{n(A)}{n(S)} = \\frac{4}{10} = \\frac{2}{5}$."
                ]
            },
            {
                id: 2,
                title: "Contoh 2 — Menentukan Nilai Kombinasi",
                q: "Sebuah toko manisan menyediakan 7 rasa permen berbeda. Seorang pembeli ingin memilih 3 rasa berbeda untuk dimasukkan ke dalam satu paket toples. Berapa banyak pilihan paket yang mungkin?",
                steps: [
                    "Isi paket dalam satu toples tidak memedulikan urutan, sehingga digunakan Kombinasi dengan $n = 7$ dan $r = 3$.",
                    "$C(7, 3) = \\frac{7!}{3!(7-3)!} = \\frac{7 \\times 6 \\times 5}{3 \\times 2 \\times 1} = 35$ pilihan paket."
                ]
            },
            {
                id: 3,
                title: "Contoh 3 — Membedakan Permutasi vs. Kombinasi",
                q: "Dari 8 siswa dipilih 2 siswa untuk: (a) menjadi Ketua dan Wakil Ketua tim lomba; (b) menjadi dua anggota tim yang bertugas bersama tanpa jabatan. Tentukan banyak cara pada masing-masing kasus!",
                steps: [
                    "<strong>(a) Permutasi (urutan penting):</strong> Ketua dan Wakil memiliki kedudukan berbeda → $P(8,2) = \\frac{8!}{6!} = 8 \\times 7 = 56$ cara.",
                    "<strong>(b) Kombinasi (urutan tidak penting):</strong> Kedua anggota setara tanpa jabatan → $C(8,2) = \\frac{8!}{2!6!} = \\frac{56}{2} = 28$ cara."
                ]
            },
            {
                id: 4,
                title: "Contoh 4 — Kombinasi dengan Syarat Kategori",
                q: "Terdapat 5 permen rasa buah dan 4 permen rasa cokelat. Akan dibuat paket berisi 3 permen dengan syarat 2 permen rasa buah dan 1 permen rasa cokelat. Berapa banyak cara membuatnya?",
                steps: [
                    "Pilih 2 permen rasa buah dari 5: $C(5,2) = \\frac{5 \\times 4}{2 \\times 1} = 10$ cara.",
                    "Pilih 1 permen rasa cokelat dari 4: $C(4,1) = 4$ cara.",
                    "Gunakan aturan perkalian: $10 \\times 4 = 40$ cara."
                ]
            },
            {
                id: 5,
                title: "Contoh 5 — Peluang Pengambilan Sekaligus dengan Kombinasi",
                q: "Dalam sebuah stoples terdapat 5 permen Kuning Lemon dan 3 permen Ungu Anggur. Jika diambil 2 permen sekaligus secara acak, berapa peluang terambil keduanya Kuning Lemon?",
                steps: [
                    "Ruang sampel (mengambil 2 dari 8 permen sekaligus): $n(S) = C(8,2) = \\frac{8 \\times 7}{2 \\times 1} = 28$.",
                    "Kejadian terambil 2 Kuning Lemon dari 5 Kuning Lemon: $n(A) = C(5,2) = \\frac{5 \\times 4}{2 \\times 1} = 10$.",
                    "Peluang kejadian: $P(A) = \\frac{10}{28} = \\frac{5}{14}$."
                ]
            },
            {
                id: 6,
                title: "Contoh 6 — Peluang Komplemen",
                q: "Peluang munculnya permen Oranye Jeruk pada suatu pengambilan acak adalah $\\frac{1}{6}$. Tentukan peluang tidak terambil permen Oranye Jeruk!",
                steps: [
                    "Gunakan rumus komplemen kejadian: $P(A^c) = 1 - P(A)$.",
                    "$P(\\text{bukan Oranye Jeruk}) = 1 - \\frac{1}{6} = \\frac{5}{6}$."
                ]
            }
        ];

        function renderSixExamples() {
            const listEl = document.getElementById("contoh-soal-list");
            listEl.innerHTML = SIX_EXAMPLES.map(ex => `
                <div class="example-item">
                    <h3 style="font-size:1.02rem; font-weight:800; color:#4c1d95; margin-bottom:0.35rem;">${ex.title}</h3>
                    <p style="font-size:0.93rem; color:#1e293b;">${ex.q}</p>
                    <button type="button" class="btn-candy btn-white" style="margin-top:0.75rem; padding:0.45rem 0.85rem; font-size:0.8rem;" onclick="toggleExampleDrawer(${ex.id})">
                        ▼ Buka / Tutup Langkah Penyelesaian
                    </button>
                    <div class="step-drawer" id="ex-drawer-${ex.id}">
                        <ol style="padding-left:1.25rem; display:grid; gap:0.35rem;">
                            ${ex.steps.map(st => `<li>${st}</li>`).join("")}
                        </ol>
                    </div>
                </div>
            `).join("");
        }

        function toggleExampleDrawer(id) {
            const drawer = document.getElementById(`ex-drawer-${id}`);
            drawer.classList.toggle("open");
            renderMath();
        }

        /* -------------------------------------------------------------------
           8. LATIHAN SOAL (15 SOAL INTERAKTIF)
           ------------------------------------------------------------------- */
        const FIFTEEN_QUESTIONS = [
            {
                id: 1,
                topic: "Menentukan Peluang",
                q: "Sebuah dadu bersisi enam dilempar satu kali. Peluang muncul mata dadu genap adalah ...",
                opts: ["$\\frac{1}{6}$", "$\\frac{1}{3}$", "$\\frac{1}{2}$", "$\\frac{2}{3}$"],
                ans: 2,
                hint: "Mata dadu genap pada dadu 1–6 adalah 2, 4, dan 6 (3 hasil dari 6 total kemungkinan).",
                exp: "$n(S) = 6$ dan $n(A) = 3$, sehingga $P(A) = \\frac{3}{6} = \\frac{1}{2}$."
            },
            {
                id: 2,
                topic: "Menentukan Kombinasi",
                q: "Nilai dari kombinasi $C(6, 2)$ adalah ...",
                opts: ["12", "15", "30", "36"],
                ans: 1,
                hint: "Gunakan rumus $C(6,2) = \\frac{6 \\times 5}{2 \\times 1}$.",
                exp: "$C(6,2) = \\frac{6!}{2!4!} = \\frac{6 \\times 5}{2 \\times 1} = 15$."
            },
            {
                id: 3,
                topic: "Membedakan Permutasi & Kombinasi",
                q: "Menyusun 3 warna permen berbeda secara berbaris dari kiri ke kanan (susunan Merah–Biru–Kuning berbeda dengan Kuning–Biru–Merah) menggunakan konsep ...",
                opts: ["Kombinasi", "Permutasi", "Peluang komplemen", "Aturan penjumlahan saja"],
                ans: 1,
                hint: "Perhatikan kalimat dalam tanda kurung: urutan warna menghasilkan susunan yang berbeda.",
                exp: "Karena urutan diperhatikan, digunakan <strong>Permutasi</strong>."
            },
            {
                id: 4,
                topic: "Membedakan Permutasi & Kombinasi",
                q: "Memilih 3 rasa permen dari 5 rasa untuk dimasukkan ke dalam 1 toples campuran (urutan pemilihan tidak diperhatikan) menggunakan konsep ...",
                opts: ["Permutasi $P(5,3)$", "Kombinasi $C(5,3)$", "Permutasi $P(3,3)$", "Peluang tunggal"],
                ans: 1,
                hint: "Urutan memasukkan permen ke dalam toples yang sama tidak mengubah isi paket.",
                exp: "Karena urutan tidak penting, digunakan <strong>Kombinasi</strong> $C(5,3) = 10$."
            },
            {
                id: 5,
                topic: "Menentukan Kombinasi",
                q: "Nilai dari $C(8, 3)$ adalah ...",
                opts: ["24", "56", "112", "336"],
                ans: 1,
                hint: "Hitung $\\frac{8 \\times 7 \\times 6}{3 \\times 2 \\times 1}$.",
                exp: "$C(8,3) = \\frac{8 \\times 7 \\times 6}{3 \\times 2 \\times 1} = 56$."
            },
            {
                id: 6,
                topic: "Menentukan Peluang",
                q: "Dalam kotak terdapat 5 bola biru dan 5 bola kuning. Jika diambil 1 bola acak, peluang terambil bola kuning adalah ...",
                opts: ["$\\frac{1}{10}$", "$\\frac{1}{5}$", "$\\frac{1}{2}$", "$\\frac{4}{5}$"],
                ans: 2,
                hint: "Total bola ada 10 dan bola kuning ada 5.",
                exp: "$P(\\text{kuning}) = \\frac{5}{10} = \\frac{1}{2}$."
            },
            {
                id: 7,
                topic: "Membedakan Permutasi & Kombinasi",
                q: "Dalam rapat dihadiri 7 orang, setiap dua orang saling bersalaman tepat satu kali. Banyak salaman yang terjadi adalah ...",
                opts: ["14", "21", "42", "49"],
                ans: 1,
                hint: "A bersalaman dengan B sama dengan B bersalaman dengan A → Kombinasi $C(7,2)$.",
                exp: "Banyak salaman = $C(7,2) = \\frac{7 \\times 6}{2 \\times 1} = 21$."
            },
            {
                id: 8,
                topic: "Membedakan Permutasi & Kombinasi",
                q: "Dari 9 calon dipilih 3 orang untuk jabatan Ketua, Wakil Ketua, dan Bendahara. Banyak cara pemilihan tersebut adalah ...",
                opts: ["84", "168", "504", "729"],
                ans: 2,
                hint: "Tiap jabatan berbeda sehingga urutan penting → Permutasi $P(9,3) = 9 \\times 8 \\times 7$.",
                exp: "$P(9,3) = \\frac{9!}{6!} = 9 \\times 8 \\times 7 = 504$."
            },
            {
                id: 9,
                topic: "Peluang dengan Kombinasi",
                q: "Kotak berisi 4 permen Stroberi dan 2 permen Lemon. Diambil 2 permen sekaligus. Banyak ruang sampel $n(S)$ adalah ...",
                opts: ["6", "12", "15", "30"],
                ans: 2,
                hint: "Total permen = 6, diambil 2 sekaligus → $n(S) = C(6,2)$.",
                exp: "$n(S) = C(6,2) = \\frac{6 \\times 5}{2 \\times 1} = 15$."
            },
            {
                id: 10,
                topic: "Peluang dengan Kombinasi",
                q: "Dari kotak pada soal nomor 9 (4 Stroberi, 2 Lemon), diambil 2 permen sekaligus. Peluang terambil keduanya Stroberi adalah ...",
                opts: ["$\\frac{2}{5}$", "$\\frac{1}{3}$", "$\\frac{4}{15}$", "$\\frac{6}{15}$"],
                ans: 0,
                hint: "$n(A) = C(4,2) = 6$ dan $n(S) = C(6,2) = 15$. Sederhanakan $\\frac{6}{15}$.",
                exp: "$P(2\\text{ Stroberi}) = \\frac{C(4,2)}{C(6,2)} = \\frac{6}{15} = \\frac{2}{5}$."
            },
            {
                id: 11,
                topic: "Menentukan Peluang",
                q: "Jika peluang menang suatu permainan adalah $0,28$, maka peluang tidak menang adalah ...",
                opts: ["0,28", "0,62", "0,72", "0,82"],
                ans: 2,
                hint: "Gunakan komplemen: $1 - 0,28$.",
                exp: "$P(\\text{tidak menang}) = 1 - 0,28 = 0,72$."
            },
            {
                id: 12,
                topic: "Kombinasi dengan Syarat",
                q: "Dari 4 siswa putra dan 3 siswa putri dipilih 2 putra dan 1 putri untuk tim lomba. Banyak cara memilih adalah ...",
                opts: ["12", "18", "24", "36"],
                ans: 1,
                hint: "Kalikan $C(4,2)$ dengan $C(3,1)$.",
                exp: "$C(4,2) \\times C(3,1) = 6 \\times 3 = 18$ cara."
            },
            {
                id: 13,
                topic: "Menentukan Peluang",
                q: "Dua dadu dilempar bersama satu kali. Peluang muncul mata dadu berjumlah 6 adalah ...",
                opts: ["$\\frac{5}{36}$", "$\\frac{1}{6}$", "$\\frac{1}{9}$", "$\\frac{7}{36}$"],
                ans: 0,
                hint: "Pasangan berjumlah 6: (1,5), (2,4), (3,3), (4,2), (5,1) dari 36 kemungkinan.",
                exp: "$n(A) = 5$ dan $n(S) = 36$, maka $P(A) = \\frac{5}{36}$."
            },
            {
                id: 14,
                topic: "Membedakan Permutasi & Kombinasi",
                q: "Pernyataan yang paling tepat membedakan Kombinasi dan Permutasi adalah ...",
                opts: [
                    "Kombinasi selalu lebih kecil dari peluang",
                    "Kombinasi tidak memperhatikan urutan, sedangkan permutasi memperhatikan urutan",
                    "Permutasi hanya untuk angka, kombinasi hanya untuk huruf",
                    "Kombinasi selalu menggunakan penjumlahan dan permutasi selalu pembagian"
                ],
                ans: 1,
                hint: "Fokuskan pada peran urutan objek yang dipilih atau disusun.",
                exp: "Perbedaan pokoknya terletak pada urutan: <strong>Kombinasi</strong> mengabaikan urutan, sedangkan <strong>Permutasi</strong> memperhatikan urutan."
            },
            {
                id: 15,
                topic: "Peluang dengan Kombinasi",
                q: "Stoples berisi 3 permen Apel dan 3 permen Anggur. Diambil 2 permen sekaligus. Peluang terambil 1 Apel dan 1 Anggur adalah ...",
                opts: ["$\\frac{3}{5}$", "$\\frac{1}{2}$", "$\\frac{3}{10}$", "$\\frac{1}{5}$"],
                ans: 0,
                hint: "$n(S) = C(6,2) = 15$ dan $n(A) = C(3,1) \\times C(3,1) = 9$.",
                exp: "$P(1\\text{ Apel}, 1\\text{ Anggur}) = \\frac{3 \\times 3}{C(6,2)} = \\frac{9}{15} = \\frac{3}{5}$."
            }
        ];

        let q15Idx = 0;
        let q15Selected = Array(FIFTEEN_QUESTIONS.length).fill(null);
        let q15HintOpen = Array(FIFTEEN_QUESTIONS.length).fill(false);
        let q15Graded = false;

        function renderQuizNumGrid() {
            const wrap = document.getElementById("quiz-num-buttons");
            wrap.innerHTML = FIFTEEN_QUESTIONS.map((item, idx) => {
                let cls = "q-num-btn";
                if (idx === q15Idx) cls += " active-q";
                if (q15Graded) {
                    if (q15Selected[idx] === item.ans) cls += " right-q";
                    else cls += " wrong-q";
                } else if (q15Selected[idx] !== null) {
                    cls += " answered-q";
                }
                return `<button type="button" class="${cls}" onclick="renderQuizQuestion(${idx})">${item.id}</button>`;
            }).join("");
        }

        function renderQuizQuestion(idx) {
            q15Idx = idx;
            const item = FIFTEEN_QUESTIONS[idx];
            const letters = ["A", "B", "C", "D"];

            document.getElementById("q15-num-pill").textContent = `Soal ${item.id} / ${FIFTEEN_QUESTIONS.length}`;
            document.getElementById("q15-topic-pill").textContent = item.topic;
            document.getElementById("q15-prompt").innerHTML = item.q;

            document.getElementById("q15-choices").innerHTML = item.opts.map((opt, oIdx) => {
                let cls = "choice-btn";
                if (q15Graded) {
                    if (oIdx === item.ans) cls += " is-correct";
                    else if (q15Selected[idx] === oIdx) cls += " is-wrong";
                } else if (q15Selected[idx] === oIdx) {
                    cls += " picked";
                }

                return `
                    <button type="button" class="${cls}" ${q15Graded ? "disabled" : ""} onclick="selectQuizChoice(${oIdx})">
                        <span class="choice-letter">${letters[oIdx]}</span>
                        <span>${opt}</span>
                    </button>
                `;
            }).join("");

            const hintEl = document.getElementById("q15-hint-panel");
            if (q15HintOpen[idx]) {
                hintEl.classList.add("open");
                document.getElementById("q15-hint-content").innerHTML = item.hint;
            } else {
                hintEl.classList.remove("open");
            }

            const expEl = document.getElementById("q15-explain-panel");
            if (q15Graded) {
                expEl.classList.add("open");
                document.getElementById("q15-explain-content").innerHTML = `<strong>Kunci ${letters[item.ans]}:</strong> ${item.exp}`;
            } else {
                expEl.classList.remove("open");
            }

            document.getElementById("q15-prev-btn").disabled = idx === 0;
            document.getElementById("q15-next-btn").disabled = idx === FIFTEEN_QUESTIONS.length - 1;

            renderQuizNumGrid();
            renderMath();
        }

        function selectQuizChoice(oIdx) {
            if (q15Graded) return;
            q15Selected[q15Idx] = oIdx;
            playEffectTone(440, 0.08, 0, "sine");
            updateAnsweredCounter();
            renderQuizQuestion(q15Idx);
        }

        function toggleCurrentHint() {
            q15HintOpen[q15Idx] = !q15HintOpen[q15Idx];
            renderQuizQuestion(q15Idx);
        }

        function changeQuizIndex(delta) {
            const target = q15Idx + delta;
            if (target >= 0 && target < FIFTEEN_QUESTIONS.length) {
                renderQuizQuestion(target);
            }
        }

        function updateAnsweredCounter() {
            const count = q15Selected.filter(v => v !== null).length;
            document.getElementById("quiz-answered-count").textContent = `${count}/${FIFTEEN_QUESTIONS.length}`;
        }

        function gradeAllFifteen() {
            q15Graded = true;
            let rightCount = 0;
            FIFTEEN_QUESTIONS.forEach((item, idx) => {
                if (q15Selected[idx] === item.ans) rightCount++;
            });

            const total = FIFTEEN_QUESTIONS.length;
            const score = Math.round((rightCount / total) * 100);
            const pct = Math.round((rightCount / total) * 100);

            playEffectTone(660, 0.14, 0, "sine");
            playEffectTone(880, 0.2, 0.1, "sine");

            document.getElementById("quiz-result-card").style.display = "block";
            document.getElementById("quiz-score-big").textContent = `${score} / 100`;
            document.getElementById("quiz-acc-text").textContent = `Benar: ${rightCount}/${total} (${pct}%)`;
            document.getElementById("quiz-result-heading").textContent =
                pct >= 80 ? "Hebat! Pemahamanmu Sangat Kuat" : pct >= 60 ? "Bagus! Tingkatkan Ketelitianmu" : "Terus Berlatih! Cek Pembahasan Tiap Soal";
            document.getElementById("quiz-result-sub").textContent =
                "Pembahasan untuk setiap nomor soal sudah ditampilkan. Klik nomor 1–15 untuk meninjau.";

            renderQuizQuestion(q15Idx);
            updateReflectionBox();
        }

        function resetFifteenQuiz() {
            q15Graded = false;
            q15Selected = Array(FIFTEEN_QUESTIONS.length).fill(null);
            q15HintOpen = Array(FIFTEEN_QUESTIONS.length).fill(false);
            document.getElementById("quiz-result-card").style.display = "none";
            updateAnsweredCounter();
            renderQuizQuestion(0);
            updateReflectionBox();
        }

        /* -------------------------------------------------------------------
           9. REFLEKSI AKHIR & RINGKASAN HASIL BELAJAR
           ------------------------------------------------------------------- */
        function composeReflectionText() {
            const nameStr = (document.getElementById("ref-student-name").value || activeStudentName || "").trim() || "(Belum diisi)";
            const classStr = (document.getElementById("ref-student-class").value || "").trim() || "(Belum diisi)";
            const answered = q15Selected.filter(v => v !== null).length;

            let quizInfo = `Belum diperiksa (${answered}/15 terjawab)`;
            if (q15Graded) {
                const right = FIFTEEN_QUESTIONS.filter((item, i) => q15Selected[i] === item.ans).length;
                const sc = Math.round((right / FIFTEEN_QUESTIONS.length) * 100);
                const acc = Math.round((right / FIFTEEN_QUESTIONS.length) * 100);
                quizInfo = `${sc}/100 — Benar ${right}/15 (${acc}%)`;
            }

            const checkedBoxes = Array.from(document.querySelectorAll(".refl-check:checked")).map(el => `  [✓] ${el.value}`);
            const checklistStr = checkedBoxes.length > 0 ? checkedBoxes.join("\n") : "  (Belum ada checklist yang dicentang)";

            const pahami = (document.getElementById("ref-most-understood").value || "").trim() || "-";
            const bingung = (document.getElementById("ref-still-confusing").value || "").trim() || "-";
            const beda = (document.getElementById("ref-how-distinguish").value || "").trim() || "-";

            return [
                "=== REFLEKSI AKHIR • CANDY CRUSH MATH ===",
                `Nama Siswa       : ${nameStr}`,
                `Kelas            : ${classStr}`,
                `Skor Game Match-3: ${m3Score} poin`,
                `Latihan 15 Soal  : ${quizInfo}`,
                "",
                "1. CHECKLIST PEMAHAMAN:",
                checklistStr,
                "",
                "2. REFLEKSI TERBUKA:",
                `- Paling dipahami  : ${pahami}`,
                `- Masih membingungkan: ${bingung}`,
                `- Cara membedakan : ${beda}`,
                "=========================================="
            ].join("\n");
        }

        function updateReflectionBox() {
            const preEl = document.getElementById("reflection-output-pre");
            if (preEl) preEl.textContent = composeReflectionText();
        }

        function copyReflectionText() {
            const text = composeReflectionText();
            const helper = document.createElement("textarea");
            helper.value = text;
            helper.style.position = "fixed";
            helper.style.opacity = "0";
            document.body.appendChild(helper);
            helper.select();
            try {
                document.execCommand("copy");
                const msg = document.getElementById("copy-confirm-msg");
                msg.style.display = "block";
                setTimeout(() => { msg.style.display = "none"; }, 3000);
            } catch (e) {}
            document.body.removeChild(helper);
        }

        /* -------------------------------------------------------------------
           10. INISIALISASI SAAT HALAMAN DIMUAT
           ------------------------------------------------------------------- */
        window.addEventListener("DOMContentLoaded", () => {
            syncSimInputs("n", 6);
            renderBagTable();
            initMatch3Board();
            renderMiniChallenge();
            renderSixExamples();
            updateAnsweredCounter();
            renderQuizQuestion(0);
            updateReflectionBox();
            renderMath();
        });
    </script>
</body>
</html>
```
