<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Discogographie (V2.6)</title>

    <!-- Configuration PWA & Installation Smartphone (iOS / Android) -->
    <meta name="theme-color" content="#A842FC">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <meta name="apple-mobile-web-app-title" content="Discogographie">
    <meta name="mobile-web-app-capable" content="yes">
    <link id="pwa-manifest" rel="manifest" href="">
    <link id="apple-touch-icon" rel="apple-touch-icon" href="">

    <!-- Intégration de Leaflet pour la carte du monde interactive -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <style>
        :root {
            --bg-color: #ffffff; 
            --text-color: #000000;
            --text-muted: #666666; 
            --box-bg: #f9f9f9;
            --border-color: #e0e0e0;
            --btn-bg: #4ba3e3;
            --btn-text: #ffffff;
            --btn-hover: #3584c4;
            --danger-bg: #dc3545;
            --danger-hover: #bb2d3b;
            --edit-color: #6c757d;
            --edit-hover: #343a40;
        }

        [data-theme="dark"] {
            --bg-color: #1a1a1a;
            --text-color: #ffffff;
            --text-muted: #aaaaaa; 
            --box-bg: #2d2d2d;
            --border-color: #444444;
            --btn-bg: #f3e39d;
            --btn-hover: #e0cf88;
            --btn-text: #1a1a1a;
            --danger-bg: #bb2d3b;
            --danger-hover: #9a222e;
            --edit-color: #aaaaaa;
            --edit-hover: #ffffff;
        }

        * {
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            font-size: 12pt;
            line-height: 1.5;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            transition: background-color 0.3s, color 0.3s;
            overflow-x: hidden;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            width: 100%;
        }

        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid var(--border-color);
            padding-bottom: 12px;
            margin-bottom: 20px;
            flex-wrap: wrap;
            gap: 12px;
        }

        h1 {
            margin: 0;
            font-size: 22pt;
            font-weight: 700;
        }

        button {
            font-size: 11pt;
            background-color: var(--btn-bg);
            color: var(--btn-text);
            border: none;
            padding: 8px 14px;
            cursor: pointer;
            border-radius: 6px;
            font-weight: 400;
            transition: background-color 0.2s, color 0.2s, opacity 0.2s;
            font-family: inherit;
        }

        button:hover { background-color: var(--btn-hover); }
        button:disabled { opacity: 0.6; cursor: not-allowed; }

        .btn-icon {
            width: 32px;
            height: 32px;
            padding: 0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 6px;
            border: none;
            cursor: pointer;
            transition: background-color 0.2s, color 0.2s, transform 0.1s;
            flex-shrink: 0;
        }

        .btn-edit {
            background: transparent;
            color: var(--edit-color);
        }
        .btn-edit:hover {
            background: rgba(108, 117, 125, 0.15);
            color: var(--edit-hover);
        }

        .btn-danger { 
            background-color: var(--danger-bg); 
            color: #ffffff !important; 
        }
        .btn-danger:hover { background-color: var(--danger-hover); }

        /* Bannière d'installation PWA */
        #pwa-install-banner {
            display: none;
            justify-content: space-between;
            align-items: center;
            background-color: var(--box-bg);
            border: 1px solid #A842FC;
            border-radius: 8px;
            padding: 10px 14px;
            margin-bottom: 16px;
            gap: 10px;
            flex-wrap: wrap;
            font-size: 10.5pt;
        }

        /* Barre d'action accueil (+ Ajouter un artiste & Planning) */
        .home-action-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            margin-bottom: 15px;
            flex-wrap: wrap;
        }

        .btn-planning {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            font-weight: 500;
            font-size: 11pt;
            padding: 8px 14px;
        }

        .letter-header {
            font-size: 16pt;
            font-weight: bold;
            margin-top: 25px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 5px;
        }

        .artist-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: var(--box-bg);
            padding: 12px 15px;
            margin: 10px 0;
            border-radius: 6px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            gap: 10px;
        }

        .artist-main-info {
            display: flex;
            align-items: center;
            cursor: pointer;
            flex-grow: 1;
            min-width: 0;
        }

        .artist-main-info span {
            word-break: break-word;
        }

        .artist-meta {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-shrink: 0;
        }

        .country-badge, .album-count {
            font-weight: 500;
            opacity: 0.9;
            background-color: var(--border-color);
            padding: 4px 12px;
            border-radius: 12px;
            font-size: 9.5pt;
            white-space: nowrap;
        }

        .album-item {
            display: flex;
            background-color: var(--box-bg);
            padding: 15px; 
            margin: 15px 0;
            border-radius: 8px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            align-items: center;
        }

        .album-cover-wrapper {
            position: relative;
            margin-right: 20px;
            width: 100px;
            height: 100px;
            flex-shrink: 0;
        }

        .album-cover {
            width: 100px; 
            height: 100px;
            object-fit: cover;
            background-color: #ddd;
            border-radius: 4px;
            transition: transform 0.25s ease-in-out, box-shadow 0.25s ease-in-out;
            position: relative;
            z-index: 1;
            transform-origin: left center; 
        }

        .album-cover:hover {
            transform: scale(3.5); 
            box-shadow: 0 10px 25px rgba(0,0,0,0.4);
            z-index: 999;
        }

        .album-info { flex-grow: 1; min-width: 0; }
        .album-info h3 { word-break: break-word; }
        .album-type-text { margin: 3px 0 0 0; color: var(--text-muted); font-size: 11pt; }

        /* Modals */
        .modal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(0,0,0,0.55);
            justify-content: center;
            align-items: center;
            z-index: 1500;
            padding: 15px;
        }

        .modal-content {
            background-color: var(--box-bg);
            padding: 25px;
            border-radius: 8px;
            width: 100%;
            max-width: 470px;
            color: var(--text-color);
            max-height: 90vh;
            overflow-y: auto;
            box-shadow: 0 8px 30px rgba(0,0,0,0.3);
        }

        .form-group { margin-bottom: 15px; }
        .form-group label { display: block; margin-bottom: 5px; font-weight: 500; }
        .form-hint { font-size: 9pt; color: var(--text-muted); margin-top: 4px; }
        .radio-group label { font-weight: 400; margin-bottom: 6px; cursor: pointer; display: flex; align-items: center; gap: 8px; }
        
        .form-group input[type="text"], 
        .form-group input[type="password"],
        .form-group input[type="number"],
        .form-group input[type="date"],
        .form-group select {
            width: 100%; padding: 9px; box-sizing: border-box;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            background-color: var(--bg-color);
            color: var(--text-color);
            font-size: 11pt;
            font-family: inherit;
        }

        input[type="number"]::-webkit-outer-spin-button,
        input[type="number"]::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
        input[type="number"] { -moz-appearance: textfield; }

        #view-artist, #view-stats, #view-planning { display: none; }

        .top-controls {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .sync-badge {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            font-size: 9pt;
            padding: 3px 8px;
            border-radius: 10px;
            background-color: var(--border-color);
            color: var(--text-color);
        }

        /* Mode Nuit / Jour */
        .theme-switch-wrapper { display: flex; align-items: center; gap: 8px; }
        .theme-switch { display: inline-block; height: 24px; position: relative; width: 44px; }
        .theme-switch input { display:none; }
        .slider {
            background-color: #ccc; bottom: 0; cursor: pointer; left: 0;
            position: absolute; right: 0; top: 0; transition: .4s; border-radius: 24px;
        }
        .slider:before {
            background-color: #fff; bottom: 2px; content: ""; height: 20px; left: 2px;
            position: absolute; transition: .4s; width: 20px; border-radius: 50%;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }
        input:checked + .slider { background-color: #4ba3e3; }
        input:checked + .slider:before { transform: translateX(20px); }
        .icon-sun, .icon-moon { color: var(--text-color); fill: none; transition: color 0.3s; }

        /* Statistiques */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }
        .stat-card {
            background-color: var(--box-bg);
            padding: 20px;
            border-radius: 8px;
            text-align: center;
            border: 1px solid var(--border-color);
        }
        .stat-value { font-size: 24pt; font-weight: bold; color: var(--btn-bg); }
        .stat-label { font-size: 10.5pt; color: var(--text-muted); }

        .chart-container {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 24px;
            background-color: var(--box-bg);
            padding: 20px;
            border-radius: 8px;
            margin-bottom: 25px;
            border: 1px solid var(--border-color);
        }
        .pie-chart {
            width: 160px;
            height: 160px;
            border-radius: 50%;
            background: conic-gradient(#ccc 0% 100%);
            flex-shrink: 0;
        }
        .pie-legend {
            flex-grow: 1;
            list-style: none;
            padding: 0;
            margin: 0;
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 8px 18px;
        }
        .pie-legend li {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 10.5pt;
            min-width: 0;
        }
        .pie-legend li span:last-child {
            word-break: break-word;
        }
        .legend-color { width: 14px; height: 14px; border-radius: 3px; display: inline-block; flex-shrink: 0; }

        /* En-tête de la frise chronologique avec sélecteur Horizontal / Spirale */
        .timeline-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
            margin-bottom: 10px;
        }
        .timeline-header h3 {
            margin: 0;
        }
        .timeline-mode-toggle {
            display: inline-flex;
            background-color: var(--box-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 3px;
            gap: 4px;
        }
        .timeline-mode-btn {
            background: transparent;
            color: var(--text-color);
            padding: 5px 12px;
            font-size: 10pt;
            border-radius: 4px;
            font-weight: 500;
        }
        .timeline-mode-btn:hover {
            background-color: var(--border-color);
        }
        .timeline-mode-btn.active {
            background-color: var(--btn-bg);
            color: var(--btn-text);
        }

        /* Frise chronologique scrollable + Tooltip personnalisé */
        .timeline-wrapper {
            position: relative;
            background-color: var(--box-bg);
            padding: 20px 10px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            margin-bottom: 25px;
            overflow-x: auto;
            overflow-y: auto;
            scrollbar-width: thin;
            text-align: center;
        }
        #timeline-svg {
            display: block;
        }
        #timeline-svg.spiral-mode {
            margin: 0 auto;
            width: 100% !important;
            max-width: 680px;
            height: auto;
        }
        .timeline-node {
            cursor: pointer;
        }
        .timeline-node:hover circle {
            filter: brightness(1.15);
            stroke-width: 3px;
        }

        #timeline-tooltip {
            position: fixed;
            display: none;
            background-color: rgba(20, 20, 20, 0.94);
            color: #ffffff;
            padding: 10px 14px;
            border-radius: 6px;
            font-size: 10pt;
            line-height: 1.45;
            pointer-events: none;
            z-index: 2000;
            box-shadow: 0 6px 18px rgba(0,0,0,0.35);
            max-width: 340px;
            border: 1px solid rgba(255,255,255,0.15);
        }

        /* Carte du monde interactive (Leaflet) */
        .map-wrapper {
            position: relative;
            background-color: var(--box-bg);
            padding: 10px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            overflow: hidden;
        }

        #leaflet-map {
            width: 100%;
            height: 480px;
            border-radius: 6px;
            z-index: 1;
        }

        .map-status-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 9.5pt;
            color: var(--text-muted);
            margin-top: 8px;
            padding: 0 4px;
            gap: 10px;
            flex-wrap: wrap;
        }

        .leaflet-popup-content-wrapper, .leaflet-popup-tip {
            background-color: var(--bg-color);
            color: var(--text-color);
            box-shadow: 0 3px 14px rgba(0,0,0,0.3);
        }

        /* Section Planning des prochaines sorties */
        .planning-status-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: var(--box-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 10px 14px;
            margin-bottom: 14px;
            font-size: 10pt;
            color: var(--text-muted);
            gap: 10px;
            flex-wrap: wrap;
        }
        .planning-card {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background-color: var(--box-bg);
            padding: 14px 16px;
            margin: 12px 0;
            border-radius: 8px;
            border-left: 4px solid var(--btn-bg);
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            gap: 12px;
        }
        .planning-date-badge {
            display: inline-block;
            background-color: var(--btn-bg);
            color: var(--btn-text);
            font-weight: 600;
            font-size: 9.5pt;
            padding: 3px 10px;
            border-radius: 12px;
            margin-bottom: 5px;
        }
        .planning-auto-tag {
            display: inline-block;
            background-color: var(--border-color);
            color: var(--text-color);
            font-size: 8.5pt;
            padding: 2px 8px;
            border-radius: 10px;
            margin-left: 6px;
            vertical-align: middle;
        }
        .planning-actions {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-shrink: 0;
        }

        /* --- COMPATIBILITÉ SMARTPHONE (RESPONSIVE) --- */
        @media (max-width: 680px) {
            body {
                padding: 12px;
                font-size: 11pt;
            }

            header {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
            }

            h1 {
                font-size: 19pt;
            }

            .top-controls {
                width: 100%;
                gap: 6px;
            }

            .top-controls button {
                padding: 7px 10px;
                font-size: 10pt;
                flex: 1 1 auto;
                text-align: center;
            }

            .home-action-bar {
                width: 100%;
            }

            .home-action-bar button {
                flex: 1 1 auto;
                justify-content: center;
                font-size: 11pt !important;
            }

            .artist-item {
                flex-wrap: wrap;
                padding: 10px 12px;
            }

            .artist-main-info {
                width: 100%;
                margin-bottom: 6px;
            }

            .artist-meta {
                width: 100%;
                justify-content: flex-end;
                flex-wrap: wrap;
            }

            .album-item {
                padding: 12px;
                gap: 12px;
            }

            .album-cover-wrapper {
                width: 76px;
                height: 76px;
                margin-right: 0;
            }

            .album-cover {
                width: 76px;
                height: 76px;
            }

            .album-cover:hover {
                transform: scale(2.4);
            }

            .chart-container {
                flex-direction: column;
                align-items: center;
                text-align: left;
            }

            .pie-legend {
                width: 100%;
                grid-template-columns: 1fr;
            }

            #leaflet-map {
                height: 360px;
            }

            .planning-card {
                flex-direction: column;
                align-items: flex-start;
            }

            .planning-actions {
                width: 100%;
                justify-content: flex-end;
            }
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Discogographie</h1>
        <div class="top-controls">
            <!-- Mode Nuit / Jour -->
            <div class="theme-switch-wrapper">
                <svg class="icon-sun" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="5"></circle><line x1="12" y1="1" x2="12" y2="4"></line><line x1="12" y1="20" x2="12" y2="23"></line><line x1="1" y1="12" x2="4" y2="12"></line><line x1="20" y1="12" x2="23" y2="12"></line><line x1="4.22" y1="4.22" x2="6.34" y2="6.34"></line><line x1="17.66" y1="17.66" x2="19.78" y2="19.78"></line><line x1="4.22" y1="19.78" x2="6.34" y2="17.66"></line><line x1="17.66" y1="6.34" x2="19.78" y2="4.22"></line></svg>
                <label class="theme-switch">
                    <input type="checkbox" id="checkbox-theme" onchange="toggleTheme()">
                    <div class="slider"></div>
                </label>
                <svg class="icon-moon" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"></path></svg>
            </div>

            <!-- Bouton Statistiques -->
            <button onclick="goToStats()">Statistiques</button>
            <button onclick="downloadTextList()">Télécharger</button>
            <button onclick="exportData()">Exporter</button>
            <input type="file" id="import-file" style="display:none" onchange="importData(event)">
            <button onclick="document.getElementById('import-file').click()">Importer</button>
            <button onclick="openSyncModal()" id="btn-open-sync" title="Synchronisation GitHub Gist">Synchronisation</button>
        </div>
    </header>

    <!-- Bannière d'installation sur smartphone (PWA) -->
    <div id="pwa-install-banner">
        <span>📲 <strong>Installer Discogographie</strong> sur l'écran d'accueil de votre appareil :</span>
        <div style="display:flex; gap:8px;">
            <button id="btn-pwa-install" onclick="triggerPwaInstall()" style="padding:5px 12px; font-size:10pt; font-weight:600;">Installer</button>
            <button onclick="dismissPwaBanner()" style="padding:5px 10px; font-size:10pt; background:transparent; color:var(--text-muted);">✕</button>
        </div>
    </div>

    <!-- Page d'accueil : Liste des artistes -->
    <div id="view-home">
        <div class="home-action-bar">
            <button onclick="openAddArtistModal()" style="font-weight: bold; font-size: 13pt;">+ Ajouter un artiste</button>
            <div style="display:flex; align-items:center; gap:8px; flex-wrap:wrap;">
                <span id="header-sync-status" class="sync-badge">Synchro locale</span>
                <button onclick="goToPlanning()" class="btn-planning" title="Voir les prochaines sorties">
                    <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
                        <line x1="16" y1="2" x2="16" y2="6"></line>
                        <line x1="8" y1="2" x2="8" y2="6"></line>
                        <line x1="3" y1="10" x2="21" y2="10"></line>
                    </svg>
                    <span>Planning</span>
                </button>
            </div>
        </div>
        <div id="artist-list"></div>
    </div>

    <!-- Page de l'artiste : Liste des albums -->
    <div id="view-artist">
        <button onclick="goHome()">← Retour</button>
        <div style="display: flex; align-items: center; justify-content: space-between; margin: 20px 0 5px 0;">
            <h2 id="current-artist-name" style="margin:0;">Nom de l'artiste</h2>
            <div style="display: flex; gap: 8px;">
                <button class="btn-edit btn-icon" id="btn-edit-current-artist" title="Modifier l'artiste">
                    <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z"/></svg>
                </button>
                <button class="btn-danger btn-icon" id="btn-delete-current-artist" title="Supprimer l'artiste">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                </button>
            </div>
        </div>
        <p id="current-artist-location" style="margin: 0 0 15px 0; color: var(--text-muted); font-size: 11pt;"></p>
        <button onclick="openAlbumAddModal()" style="font-weight: bold; font-size: 13pt; margin-bottom: 15px;">+ Ajouter un album</button>
        <div id="album-list"></div>
    </div>

    <!-- Page des Statistiques -->
    <div id="view-stats">
        <button onclick="goHome()">← Retour</button>
        <h2 style="margin: 20px 0 10px 0;">Statistiques de la Discogographie</h2>
        
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-value" id="stat-total-artists">0</div>
                <div class="stat-label">Artistes écoutés</div>
            </div>
            <div class="stat-card">
                <div class="stat-value" id="stat-total-albums">0</div>
                <div class="stat-label">Œuvres écoutées</div>
            </div>
            <div class="stat-card">
                <div class="stat-value" id="stat-total-countries">0</div>
                <div class="stat-label">Pays représentés</div>
            </div>
        </div>

        <h3>Répartition par pays</h3>
        <div class="chart-container">
            <div class="pie-chart" id="pie-chart"></div>
            <ul class="pie-legend" id="pie-legend"></ul>
        </div>

        <!-- Frise chronologique (Horizontal ou Spirale) -->
        <div class="timeline-header">
            <h3>Frise chronologique</h3>
            <div class="timeline-mode-toggle">
                <button id="btn-timeline-horizontal" class="timeline-mode-btn active" onclick="setTimelineMode('horizontal')">Horizontal</button>
                <button id="btn-timeline-spiral" class="timeline-mode-btn" onclick="setTimelineMode('spiral')">Spirale</button>
            </div>
        </div>
        <div class="timeline-wrapper">
            <svg id="timeline-svg"></svg>
        </div>

        <!-- Carte du monde interactive -->
        <h3>Carte du monde</h3>
        <div class="map-wrapper">
            <div id="leaflet-map"></div>
            <div class="map-status-bar">
                <span id="map-status-text">Cliquez sur un marqueur pour voir les artistes originaires de ce lieu.</span>
                <button onclick="resetLeafletView()" style="padding: 4px 10px; font-size: 9.5pt;">Recentrer la carte</button>
            </div>
        </div>
    </div>

    <!-- Page Planning : Prochaines sorties -->
    <div id="view-planning">
        <button onclick="goHome()">← Retour</button>
        <div style="display: flex; justify-content: space-between; align-items: center; margin: 20px 0 10px 0; flex-wrap: wrap; gap: 10px;">
            <h2 style="margin: 0;">Planning des prochaines sorties</h2>
            <div style="display: flex; gap: 8px; flex-wrap: wrap;">
                <button id="btn-sync-planning" onclick="syncUpcomingReleases(true)" style="font-size: 10.5pt;">↻ Actualiser maintenant</button>
            </div>
        </div>
        <div class="planning-status-bar">
            <span id="planning-sync-status">Mise à jour automatique selon les artistes de votre base de données.</span>
        </div>
        <div id="planning-list"></div>
    </div>
</div>

<!-- Infobulle flottante de la frise chronologique -->
<div id="timeline-tooltip"></div>

<!-- Modal Synchronisation GitHub Gist -->
<div id="modal-sync" class="modal">
    <div class="modal-content">
        <h3>Synchronisation (GitHub Gist)</h3>
        <p style="font-size: 10pt; color: var(--text-muted); margin-top: 0;">
            Reliez votre ordinateur et votre téléphone à votre Gist privé pour mettre à jour votre base automatiquement.
        </p>
        <div class="form-group">
            <label>Gist ID :</label>
            <input type="text" id="input-gist-id" placeholder="Ex: a1b2c3d4e5f6...">
            <div class="form-hint">Identifiant situé à la fin de l'URL de votre Gist privé.</div>
        </div>
        <div class="form-group">
            <label>Personal Access Token :</label>
            <input type="password" id="input-gist-token" placeholder="Ex: ghp_xxxxxxxxxxxx...">
            <div class="form-hint">Stocké uniquement dans la mémoire locale de cet appareil.</div>
        </div>
        <div class="form-group radio-group" style="margin-bottom: 10px;">
            <label><input type="checkbox" id="input-auto-sync" checked> Synchroniser automatiquement à l'ouverture et après chaque modification</label>
        </div>
        <div id="sync-modal-feedback" style="font-size: 9.5pt; color: var(--text-muted); min-height: 20px; margin-bottom: 12px;"></div>
        <div style="display:flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; margin-top: 16px;">
            <div style="display:flex; gap: 8px;">
                <button onclick="pullFromGist(true)" style="font-size: 10pt; padding: 7px 11px;">↓ Télécharger</button>
                <button onclick="pushToGist(true)" style="font-size: 10pt; padding: 7px 11px;">↑ Envoyer</button>
            </div>
            <div style="display:flex; gap: 8px;">
                <button onclick="closeModal('modal-sync')" style="background: transparent; color: var(--text-color); border: 1px solid var(--border-color);">Fermer</button>
                <button onclick="saveSyncSettings()">Enregistrer</button>
            </div>
        </div>
    </div>
</div>

<!-- Modal Ajouter/Modifier Artiste -->
<div id="modal-artist" class="modal">
    <div class="modal-content">
        <h3 id="modal-artist-title">Ajouter un artiste</h3>
        <div class="form-group">
            <label>Nom de l'artiste :</label>
            <input type="text" id="input-artist-name">
        </div>
        <div class="form-group">
            <label>Pays d'origine :</label>
            <input type="text" id="input-artist-country" placeholder="Ex: France, Angleterre, États-Unis...">
        </div>
        <div class="form-group">
            <label>Lieu d'origine :</label>
            <input type="text" id="input-artist-city" placeholder="Ex: Paris, Londres, New York...">
        </div>
        <div style="display:flex; justify-content: flex-end; gap: 10px; margin-top: 20px;">
            <button onclick="closeModal('modal-artist')">Annuler</button>
            <button onclick="saveArtistForm()">Valider</button>
        </div>
    </div>
</div>

<!-- Modal Ajouter/Modifier Album -->
<div id="modal-album" class="modal">
    <div class="modal-content">
        <h3 id="modal-album-title">Ajouter un album/EP</h3>
        <div class="form-group">
            <label>Nom de l'album :</label>
            <input type="text" id="input-album-name">
        </div>
        <div class="form-group">
            <label>Année de sortie :</label>
            <input type="number" id="input-album-year">
        </div>
        <div class="form-group radio-group">
            <label><input type="radio" name="album-type" value="Album" checked> Album</label>
            <label><input type="radio" name="album-type" value="EP"> EP</label>
            <label><input type="radio" name="album-type" value="Compilation"> Compilation</label>
            <label><input type="radio" name="album-type" value="Soundtrack"> Soundtrack</label>
        </div>
        <div class="form-group">
            <label>Pochette (fichier image) :</label>
            <input type="file" id="input-album-cover" accept="image/*">
        </div>
        <div style="display:flex; justify-content: flex-end; gap: 10px; margin-top: 20px;">
            <button onclick="closeModal('modal-album')">Annuler</button>
            <button id="btn-save-album" onclick="saveAlbumForm()">Valider</button>
        </div>
    </div>
</div>

<!-- Modal Modifier Sortie au Planning -->
<div id="modal-planning" class="modal">
    <div class="modal-content">
        <h3 id="modal-planning-title">Modifier la sortie prévue</h3>
        <div class="form-group">
            <label>Artiste (de votre base de données) :</label>
            <select id="input-planning-artist"></select>
        </div>
        <div class="form-group">
            <label>Titre de l'œuvre :</label>
            <input type="text" id="input-planning-title" placeholder="Nom du futur album / EP...">
        </div>
        <div class="form-group">
            <label>Date de sortie prévue :</label>
            <input type="date" id="input-planning-date">
        </div>
        <div class="form-group radio-group">
            <label><input type="radio" name="planning-type" value="Album" checked> Album</label>
            <label><input type="radio" name="planning-type" value="EP"> EP</label>
            <label><input type="radio" name="planning-type" value="Compilation"> Compilation</label>
            <label><input type="radio" name="planning-type" value="Soundtrack"> Soundtrack</label>
        </div>
        <div style="display:flex; justify-content: flex-end; gap: 10px; margin-top: 20px;">
            <button onclick="closeModal('modal-planning')">Annuler</button>
            <button onclick="savePlanningForm()">Valider</button>
        </div>
    </div>
</div>

<script>
    // --- ICÔNE MINIMALISTE VIOLETTE (#A842FC) AVEC ONDE BLANCHE (STYLE AM / UNKNOWN PLEASURES) ---
    function generateMinimalistWaveIconSvg() {
        // Génère plusieurs lignes d'onde d'inspiration "Unknown Pleasures" / "AM" en blanc pur sur fond #A842FC
        const rows = [
            { y: 155, amp: 6,  freq: 0.032, phase: 0.4,  w: 2.2 },
            { y: 195, amp: 13, freq: 0.038, phase: 1.3,  w: 2.5 },
            { y: 235, amp: 24, freq: 0.044, phase: 2.2,  w: 2.8 },
            { y: 275, amp: 38, freq: 0.050, phase: 3.1,  w: 3.2 },
            { y: 315, amp: 26, freq: 0.045, phase: 4.0,  w: 2.8 },
            { y: 355, amp: 11, freq: 0.036, phase: 5.0,  w: 2.4 }
        ];

        const startX = 96;
        const endX = 416;
        const midX = (startX + endX) / 2;
        const halfSpan = (endX - startX) / 2;

        const paths = rows.map(row => {
            let d = '';
            const samples = 120;
            for (let i = 0; i <= samples; i++) {
                const u = i / samples;
                const x = startX + u * (endX - startX);
                // Enveloppe en cloche centrée pour reproduire l'onde caractéristique
                const normDist = (x - midX) / halfSpan;
                const envelope = Math.exp(-3.4 * normDist * normDist);
                const wave = Math.sin(x * row.freq + row.phase) * 0.65 + Math.cos(x * (row.freq * 1.9) - row.phase) * 0.35;
                const y = row.y - Math.abs(wave) * row.amp * envelope;
                d += (i === 0 ? 'M ' : ' L ') + x.toFixed(1) + ' ' + y.toFixed(1);
            }
            return `<path d="${d}" fill="none" stroke="#FFFFFF" stroke-width="${row.w}" stroke-linecap="round" stroke-linejoin="round"/>`;
        }).join('\n                ');

        return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
                <rect width="512" height="512" rx="116" fill="#A842FC"/>
                ${paths}
            </svg>`;
    }

    // --- INITIALISATION PWA (MANIFESTE & SERVICE WORKER EMBARQUÉS) ---
    let deferredInstallPrompt = null;

    function setupEmbeddedPWA() {
        try {
            const iconSvg = generateMinimalistWaveIconSvg();
            const iconDataUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(iconSvg);
            const appleIcon = document.getElementById('apple-touch-icon');
            if (appleIcon) appleIcon.href = iconDataUrl;

            const manifestObj = {
                name: "Discogographie",
                short_name: "Discogographie",
                description: "Base de données musicale personnelle, statistiques et planning des sorties",
                start_url: window.location.href.split('#')[0],
                display: "standalone",
                background_color: "#A842FC",
                theme_color: "#A842FC",
                icons: [
                    {
                        src: iconDataUrl,
                        sizes: "512x512",
                        type: "image/svg+xml",
                        purpose: "any maskable"
                    }
                ]
            };
            const manifestBlob = new Blob([JSON.stringify(manifestObj)], { type: 'application/manifest+json' });
            const manifestLink = document.getElementById('pwa-manifest');
            if (manifestLink) manifestLink.href = URL.createObjectURL(manifestBlob);

            if ('serviceWorker' in navigator && window.location.protocol.startsWith('http')) {
                const swCode = `
                    const CACHE_NAME = 'discogographie-v2-6';
                    self.addEventListener('install', (e) => {
                        self.skipWaiting();
                    });
                    self.addEventListener('activate', (e) => {
                        e.waitUntil(clients.claim());
                    });
                    self.addEventListener('fetch', (e) => {
                        if (e.request.method !== 'GET') return;
                        e.respondWith(
                            fetch(e.request).then((res) => {
                                const resClone = res.clone();
                                caches.open(CACHE_NAME).then((cache) => cache.put(e.request, resClone)).catch(() => {});
                                return res;
                            }).catch(() => caches.match(e.request))
                        );
                    });
                `;
                const swBlob = new Blob([swCode], { type: 'application/javascript' });
                const swUrl = URL.createObjectURL(swBlob);
                navigator.serviceWorker.register(swUrl).catch(() => {});
            }
        } catch (err) {
            console.warn("Configuration PWA :", err);
        }
    }

    window.addEventListener('beforeinstallprompt', (e) => {
        e.preventDefault();
        deferredInstallPrompt = e;
        if (!localStorage.getItem('discogographiePwaDismissed')) {
            const banner = document.getElementById('pwa-install-banner');
            if (banner) banner.style.display = 'flex';
        }
    });

    async function triggerPwaInstall() {
        if (!deferredInstallPrompt) return;
        deferredInstallPrompt.prompt();
        const { outcome } = await deferredInstallPrompt.userChoice;
        if (outcome === 'accepted') {
            document.getElementById('pwa-install-banner').style.display = 'none';
        }
        deferredInstallPrompt = null;
    }

    function dismissPwaBanner() {
        document.getElementById('pwa-install-banner').style.display = 'none';
        localStorage.setItem('discogographiePwaDismissed', '1');
    }

    // --- BASE DE DONNÉES INDEXEDDB ---
    const DB_NAME = 'DiscographieDB';
    const DB_VERSION = 1;
    const STORE_NAME = 'discographie_store';

    let db = {};
    let planningList = [];
    let geoCache = JSON.parse(localStorage.getItem('maDiscographieGeoCache')) || {};
    let syncConfig = JSON.parse(localStorage.getItem('discogographieSyncConfig')) || {
        gistId: '',
        token: '',
        autoSync: true,
        lastUpdated: ''
    };

    let currentArtistId = null;
    let currentAlbumEditId = null;
    let editingArtistId = null;
    let editingPlanningId = null;
    let timelineMode = 'horizontal';
    let isSyncingPlanning = false;
    let isSyncingGist = false;

    // Variables Leaflet
    let leafletMap = null;
    let markersLayer = null;

    function openIndexedDB() {
        return new Promise((resolve, reject) => {
            const request = indexedDB.open(DB_NAME, DB_VERSION);
            request.onupgradeneeded = (e) => {
                const idb = e.target.result;
                if (!idb.objectStoreNames.contains(STORE_NAME)) {
                    idb.createObjectStore(STORE_NAME);
                }
            };
            request.onsuccess = (e) => resolve(e.target.result);
            request.onerror = (e) => reject(e.target.error);
        });
    }

    async function saveData(skipAutoPush = false) {
        try {
            const idb = await openIndexedDB();
            const tx = idb.transaction(STORE_NAME, 'readwrite');
            const store = tx.objectStore(STORE_NAME);
            store.put(db, 'maData');
            store.put(planningList, 'maPlanning');
            await new Promise((resolve, reject) => {
                tx.oncomplete = () => resolve();
                tx.onerror = () => reject(tx.error);
            });

            if (!skipAutoPush && syncConfig.autoSync && hasGistCredentials()) {
                pushToGist(false);
            }
        } catch (e) {
            alert("Erreur de sauvegarde dans IndexedDB : " + e.message);
        }
    }

    async function loadData() {
        try {
            const idb = await openIndexedDB();
            const tx = idb.transaction(STORE_NAME, 'readonly');
            const store = tx.objectStore(STORE_NAME);
            const reqData = store.get('maData');
            const reqPlan = store.get('maPlanning');
            return new Promise((resolve, reject) => {
                tx.oncomplete = () => {
                    db = reqData.result || {};
                    planningList = reqPlan.result || [];
                    resolve();
                };
                tx.onerror = () => reject(tx.error);
            });
        } catch (e) {
            console.error("Erreur de chargement IndexedDB", e);
            db = {};
            planningList = [];
        }
    }

    function generateId() {
        return Math.random().toString(36).substr(2, 9);
    }

    function getSortName(name) {
        return name.replace(/^The\s+/i, '').trim().toUpperCase();
    }

    function escapeHtml(text) {
        if (!text) return '';
        return text.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function getDistinctColor(index) {
        const hue = (index * 137.508) % 360; 
        const saturation = 75 + (index % 3) * 5; 
        const lightness = 45 + (index % 2) * 10; 
        return `hsl(${hue.toFixed(1)}, ${saturation}%, ${lightness}%)`;
    }

    function processImage(file, callback) {
        if (!file) { callback(null); return; }
        const reader = new FileReader();
        reader.onload = function(e) {
            callback(e.target.result);
        };
        reader.onerror = function() { callback(null); };
        reader.readAsDataURL(file);
    }

    // --- SYNCHRONISATION GITHUB GIST ---
    function hasGistCredentials() {
        return !!(syncConfig.gistId && syncConfig.gistId.trim() && syncConfig.token && syncConfig.token.trim());
    }

    function updateSyncStatusBadge(customText = null) {
        const badge = document.getElementById('header-sync-status');
        if (!badge) return;
        if (customText) {
            badge.textContent = customText;
            return;
        }
        if (!hasGistCredentials()) {
            badge.textContent = 'Synchro non configurée';
        } else if (syncConfig.lastUpdated) {
            badge.textContent = `Gist synchronisé (${syncConfig.lastUpdated})`;
        } else {
            badge.textContent = 'Gist prêt';
        }
    }

    function openSyncModal() {
        document.getElementById('input-gist-id').value = syncConfig.gistId || '';
        document.getElementById('input-gist-token').value = syncConfig.token || '';
        document.getElementById('input-auto-sync').checked = syncConfig.autoSync !== false;
        document.getElementById('sync-modal-feedback').textContent = syncConfig.lastUpdated
            ? `Dernière synchronisation : ${syncConfig.lastUpdated}`
            : '';
        openModal('modal-sync');
    }

    async function saveSyncSettings() {
        const gistId = document.getElementById('input-gist-id').value.trim();
        const token = document.getElementById('input-gist-token').value.trim();
        const autoSync = document.getElementById('input-auto-sync').checked;

        syncConfig.gistId = gistId;
        syncConfig.token = token;
        syncConfig.autoSync = autoSync;
        localStorage.setItem('discogographieSyncConfig', JSON.stringify(syncConfig));
        updateSyncStatusBadge();

        const feedback = document.getElementById('sync-modal-feedback');
        if (gistId && token) {
            feedback.textContent = "Paramètres enregistrés. Synchronisation en cours...";
            await pullFromGist(false);
            if (Object.keys(db).length > 0) {
                await pushToGist(false);
            }
            feedback.textContent = `Synchronisé (${syncConfig.lastUpdated || 'OK'}).`;
        } else {
            feedback.textContent = "Paramètres enregistrés en local.";
        }
    }

    function applyImportedPayload(parsed) {
        if (parsed && parsed.artists && typeof parsed.artists === 'object') {
            db = parsed.artists;
            planningList = Array.isArray(parsed.planning) ? parsed.planning : [];
        } else if (parsed && typeof parsed === 'object') {
            db = parsed;
            planningList = [];
        }
    }

    async function pullFromGist(showAlert = false) {
        if (!hasGistCredentials()) {
            if (showAlert) alert("Veuillez renseigner votre Gist ID et votre Personal Access Token.");
            return false;
        }
        if (isSyncingGist) return false;
        isSyncingGist = true;
        updateSyncStatusBadge('Téléchargement Gist...');

        const feedback = document.getElementById('sync-modal-feedback');
        try {
            const url = `https://api.github.com/gists/${encodeURIComponent(syncConfig.gistId.trim())}`;
            const response = await fetch(url, {
                headers: {
                    'Authorization': `Bearer ${syncConfig.token.trim()}`,
                    'Accept': 'application/vnd.github+json'
                }
            });
            if (!response.ok) {
                throw new Error(`Erreur GitHub (${response.status})`);
            }
            const gistData = await response.json();
            const files = gistData.files || {};
            const targetFile = files['discogographie.json'] || Object.values(files)[0];

            if (targetFile && targetFile.content && targetFile.content.trim() !== '{}' && targetFile.content.trim() !== '') {
                const parsed = JSON.parse(targetFile.content);
                const hasRemoteArtists = parsed && (
                    (parsed.artists && Object.keys(parsed.artists).length > 0) ||
                    (!parsed.artists && Object.keys(parsed).length > 0)
                );
                if (hasRemoteArtists) {
                    applyImportedPayload(parsed);
                    await saveData(true);
                    renderArtists();
                    if (currentArtistId && db[currentArtistId]) renderAlbums();
                    if (document.getElementById('view-planning').style.display === 'block') renderPlanning();
                    if (document.getElementById('view-stats').style.display === 'block') renderStats();
                }
            }

            const nowStr = new Date().toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });
            syncConfig.lastUpdated = nowStr;
            localStorage.setItem('discogographieSyncConfig', JSON.stringify(syncConfig));
            updateSyncStatusBadge();
            if (feedback) feedback.textContent = `Données récupérées depuis GitHub à ${nowStr}.`;
            if (showAlert) alert("Données synchronisées depuis votre Gist !");
            return true;
        } catch (err) {
            console.warn("Erreur pull Gist :", err);
            updateSyncStatusBadge('Erreur synchro');
            if (feedback) feedback.textContent = `Échec : ${err.message}`;
            if (showAlert) alert(`Impossible de télécharger depuis le Gist : ${err.message}`);
            return false;
        } finally {
            isSyncingGist = false;
        }
    }

    async function pushToGist(showAlert = false) {
        if (!hasGistCredentials()) {
            if (showAlert) alert("Veuillez renseigner votre Gist ID et votre Personal Access Token.");
            return false;
        }
        if (isSyncingGist) return false;
        isSyncingGist = true;
        updateSyncStatusBadge('Envoi vers Gist...');

        const feedback = document.getElementById('sync-modal-feedback');
        try {
            const payload = JSON.stringify({
                artists: db,
                planning: planningList
            });

            const url = `https://api.github.com/gists/${encodeURIComponent(syncConfig.gistId.trim())}`;
            const response = await fetch(url, {
                method: 'PATCH',
                headers: {
                    'Authorization': `Bearer ${syncConfig.token.trim()}`,
                    'Accept': 'application/vnd.github+json',
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify({
                    files: {
                        'discogographie.json': {
                            content: payload
                        }
                    }
                })
            });

            if (!response.ok) {
                throw new Error(`Erreur GitHub (${response.status})`);
            }

            const nowStr = new Date().toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });
            syncConfig.lastUpdated = nowStr;
            localStorage.setItem('discogographieSyncConfig', JSON.stringify(syncConfig));
            updateSyncStatusBadge();
            if (feedback) feedback.textContent = `Base envoyée vers GitHub à ${nowStr}.`;
            if (showAlert) alert("Base de données envoyée vers votre Gist !");
            return true;
        } catch (err) {
            console.warn("Erreur push Gist :", err);
            updateSyncStatusBadge('Erreur synchro');
            if (feedback) feedback.textContent = `Échec : ${err.message}`;
            if (showAlert) alert(`Impossible d'envoyer vers le Gist : ${err.message}`);
            return false;
        } finally {
            isSyncingGist = false;
        }
    }

    // --- THEME ---
    function toggleTheme() {
        const body = document.body;
        const checkbox = document.getElementById('checkbox-theme');
        if (checkbox.checked) {
            body.setAttribute('data-theme', 'dark');
            localStorage.setItem('maDiscographieTheme', 'dark');
        } else {
            body.removeAttribute('data-theme');
            localStorage.setItem('maDiscographieTheme', 'light');
        }
    }

    // --- NAVIGATION ---
    function hideAllViews() {
        document.getElementById('view-home').style.display = 'none';
        document.getElementById('view-artist').style.display = 'none';
        document.getElementById('view-stats').style.display = 'none';
        document.getElementById('view-planning').style.display = 'none';
        document.getElementById('timeline-tooltip').style.display = 'none';
    }

    function goHome() {
        hideAllViews();
        document.getElementById('view-home').style.display = 'block';
        currentArtistId = null;
        renderArtists();
    }

    function goToArtist(id) {
        currentArtistId = id;
        const artist = db[id];
        hideAllViews();
        document.getElementById('view-artist').style.display = 'block';
        
        document.getElementById('current-artist-name').innerText = artist.name;
        document.getElementById('btn-edit-current-artist').onclick = () => openEditArtistModal(id);
        document.getElementById('btn-delete-current-artist').onclick = () => deleteArtist(id, true);
        
        const country = artist.country ? artist.country : '';
        const city = artist.city ? artist.city : '';
        document.getElementById('current-artist-location').innerText = `${city}${city && country ? ', ' : ''}${country}`.trim();
        
        renderAlbums();
    }

    function goToStats() {
        hideAllViews();
        document.getElementById('view-stats').style.display = 'block';
        renderStats();
    }

    function goToPlanning() {
        hideAllViews();
        document.getElementById('view-planning').style.display = 'block';
        renderPlanning();
        syncUpcomingReleases(false);
    }

    // --- MODALS ---
    function openModal(id) { document.getElementById(id).style.display = 'flex'; }
    function closeModal(id) { document.getElementById(id).style.display = 'none'; }

    // --- GESTION ARTISTES ---
    function openAddArtistModal() {
        editingArtistId = null;
        document.getElementById('modal-artist-title').innerText = "Ajouter un artiste";
        document.getElementById('input-artist-name').value = '';
        document.getElementById('input-artist-country').value = '';
        document.getElementById('input-artist-city').value = '';
        openModal('modal-artist');
    }

    function openEditArtistModal(id) {
        editingArtistId = id;
        const artist = db[id];
        document.getElementById('modal-artist-title').innerText = "Modifier l'artiste";
        document.getElementById('input-artist-name').value = artist.name;
        document.getElementById('input-artist-country').value = artist.country || '';
        document.getElementById('input-artist-city').value = artist.city || '';
        openModal('modal-artist');
    }

    async function saveArtistForm() {
        const name = document.getElementById('input-artist-name').value.trim();
        const country = document.getElementById('input-artist-country').value.trim();
        const city = document.getElementById('input-artist-city').value.trim();

        if (!name) {
            alert("Veuillez saisir le nom de l'artiste.");
            return;
        }

        let targetArtistId = editingArtistId;
        if (editingArtistId) {
            db[editingArtistId].name = name;
            db[editingArtistId].country = country;
            db[editingArtistId].city = city;
        } else {
            targetArtistId = generateId();
            db[targetArtistId] = { name, country, city, albums: [] };
        }

        await saveData();
        closeModal('modal-artist');
        
        if (currentArtistId) {
            goToArtist(currentArtistId);
        } else {
            renderArtists();
        }

        if (!editingArtistId && targetArtistId) {
            fetchArtistUpcomingReleases(targetArtistId, db[targetArtistId]).then(async (addedCount) => {
                if (addedCount > 0) await saveData();
            });
        }
    }

    async function deleteArtist(id, redirectHome = false) {
        const artist = db[id];
        if (!artist) return;

        if (confirm(`Voulez-vous vraiment supprimer l'artiste "${artist.name}" ainsi que tous ses albums ?`)) {
            delete db[id];
            planningList = planningList.filter(p => p.artistId !== id);
            await saveData();
            if (redirectHome || currentArtistId === id) {
                goHome();
            } else {
                renderArtists();
            }
        }
    }

    function renderArtists() {
        const listDiv = document.getElementById('artist-list');
        listDiv.innerHTML = '';

        const sortedArtists = Object.entries(db).sort((a, b) => {
            return getSortName(a[1].name).localeCompare(getSortName(b[1].name));
        });

        let currentLetter = '';

        sortedArtists.forEach(([id, artist]) => {
            const firstLetter = getSortName(artist.name).charAt(0);
            
            if (firstLetter !== currentLetter) {
                currentLetter = firstLetter;
                const letterHeader = document.createElement('div');
                letterHeader.className = 'letter-header';
                letterHeader.innerText = currentLetter;
                listDiv.appendChild(letterHeader);
            }

            const artistDiv = document.createElement('div');
            artistDiv.className = 'artist-item';

            const albumCount = artist.albums ? artist.albums.length : 0;
            const countryBadge = artist.country ? `<span class="country-badge">${escapeHtml(artist.country)}</span>` : '';

            artistDiv.innerHTML = `
                <div class="artist-main-info" onclick="goToArtist('${id}')">
                    <span style="font-size: 13pt; font-weight: 500;">${escapeHtml(artist.name)}</span>
                </div>
                <div class="artist-meta">
                    ${countryBadge}
                    <span class="album-count">${albumCount} album${albumCount > 1 ? 's' : ''}</span>
                    <button class="btn-edit btn-icon" onclick="event.stopPropagation(); openEditArtistModal('${id}')" title="Modifier l'artiste">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z"/></svg>
                    </button>
                    <button class="btn-danger btn-icon" onclick="event.stopPropagation(); deleteArtist('${id}')" title="Supprimer l'artiste">
                        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                    </button>
                </div>
            `;
            listDiv.appendChild(artistDiv);
        });
    }

    // --- GESTION ALBUMS / ŒUVRES ---
    function openAlbumAddModal() {
        currentAlbumEditId = null;
        document.getElementById('modal-album-title').innerText = "Ajouter une œuvre";
        document.getElementById('input-album-name').value = '';
        document.getElementById('input-album-year').value = '';
        const radios = document.getElementsByName('album-type');
        for (let r of radios) { r.checked = (r.value === 'Album'); }
        document.getElementById('input-album-cover').value = '';
        openModal('modal-album');
    }

    function openEditAlbumModal(albumId) {
        currentAlbumEditId = albumId;
        const album = db[currentArtistId].albums.find(a => a.id === albumId);
        
        document.getElementById('modal-album-title').innerText = "Modifier l'œuvre";
        document.getElementById('input-album-name').value = album.name;
        document.getElementById('input-album-year').value = album.year;
        
        const radios = document.getElementsByName('album-type');
        for (let r of radios) { if (r.value === album.type) r.checked = true; }

        document.getElementById('input-album-cover').value = '';
        openModal('modal-album');
    }

    function saveAlbumForm() {
        try {
            const nameInput = document.getElementById('input-album-name');
            const yearInput = document.getElementById('input-album-year');
            const fileInput = document.getElementById('input-album-cover');
            
            const name = nameInput ? nameInput.value.trim() : '';
            const year = yearInput ? yearInput.value.trim() : '';
            
            const typeRadio = document.querySelector('input[name="album-type"]:checked');
            const type = typeRadio ? typeRadio.value : 'Album';

            if (!name || !year) {
                alert("Veuillez remplir au moins le nom et l'année de sortie.");
                return;
            }

            if (!db[currentArtistId]) {
                alert("Erreur : artiste introuvable.");
                return;
            }

            if (!db[currentArtistId].albums) {
                db[currentArtistId].albums = [];
            }

            const albums = db[currentArtistId].albums;

            const applyAlbumSave = async (coverData) => {
                if (currentAlbumEditId) {
                    const album = albums.find(a => a.id === currentAlbumEditId);
                    if (album) {
                        album.name = name;
                        album.year = year;
                        album.type = type;
                        if (coverData !== null) {
                            album.cover = coverData;
                        }
                    }
                } else {
                    const newAlbum = {
                        id: generateId(),
                        name: name,
                        year: year,
                        type: type,
                        cover: coverData || ''
                    };
                    albums.push(newAlbum);
                }

                await saveData();
                renderAlbums();
                closeModal('modal-album');
            };

            if (fileInput && fileInput.files && fileInput.files[0]) {
                processImage(fileInput.files[0], (fullResBase64) => {
                    applyAlbumSave(fullResBase64);
                });
            } else {
                applyAlbumSave(null);
            }

        } catch (err) {
            alert("Erreur lors de la validation : " + err.message);
        }
    }

    async function deleteAlbum(albumId) {
        if (confirm("Voulez-vous vraiment supprimer cette œuvre ?")) {
            db[currentArtistId].albums = db[currentArtistId].albums.filter(a => a.id !== albumId);
            await saveData();
            renderAlbums();
        }
    }

    function renderAlbums() {
        const listDiv = document.getElementById('album-list');
        listDiv.innerHTML = '';

        const albums = db[currentArtistId].albums || [];
        albums.sort((a, b) => parseInt(a.year) - parseInt(b.year));

        albums.forEach(album => {
            const albumDiv = document.createElement('div');
            albumDiv.className = 'album-item';
            
            const coverSrc = album.cover ? album.cover : 'data:image/svg+xml;charset=UTF-8,%3Csvg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"%3E%3Crect fill="%23ddd" width="100" height="100"/%3E%3Ctext fill="%23888" x="50" y="50" dominant-baseline="middle" text-anchor="middle" font-size="12"%3EPochette%3C/text%3E%3C/svg%3E';

            albumDiv.innerHTML = `
                <div class="album-cover-wrapper">
                    <img src="${coverSrc}" class="album-cover" alt="Pochette">
                </div>
                <div class="album-info">
                    <h3 style="margin: 0 0 5px 0;">${escapeHtml(album.name)}</h3>
                    <p style="margin: 0; font-weight: bold;">${album.year}</p>
                    <p class="album-type-text">${escapeHtml(album.type)}</p>
                </div>
                <div style="display:flex; gap: 8px; flex-shrink: 0;">
                    <button class="btn-edit btn-icon" onclick="openEditAlbumModal('${album.id}')" title="Modifier">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z"/></svg>
                    </button>
                    <button class="btn-danger btn-icon" onclick="deleteAlbum('${album.id}')" title="Supprimer">
                        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                    </button>
                </div>
            `;
            listDiv.appendChild(albumDiv);
        });
    }

    // --- GESTION DU PLANNING AUTOMATIQUE (PROCHAINES SORTIES) ---
    function mapMusicBrainzType(rg) {
        const primary = (rg['primary-type'] || '').toLowerCase();
        const secondary = (rg['secondary-types'] || []).map(s => s.toLowerCase());
        if (secondary.includes('soundtrack')) return 'Soundtrack';
        if (secondary.includes('compilation')) return 'Compilation';
        if (primary === 'ep') return 'EP';
        return 'Album';
    }

    async function fetchArtistUpcomingReleases(artistId, artist) {
        if (!artist || !artist.name) return 0;
        const todayIso = new Date().toISOString().slice(0, 10);
        const query = `artist:"${artist.name}" AND (primarytype:album OR primarytype:ep) AND date:[${todayIso} TO 2035-12-31]`;
        const url = `https://musicbrainz.org/ws/2/release-group/?query=${encodeURIComponent(query)}&fmt=json&limit=10`;

        try {
            const response = await fetch(url, {
                headers: { 'Accept': 'application/json' }
            });
            if (!response.ok) return 0;
            const data = await response.json();
            const groups = data['release-groups'] || [];

            let added = 0;
            const existingAlbumsLower = (artist.albums || []).map(a => a.name.toLowerCase().trim());

            groups.forEach(rg => {
                const title = (rg.title || '').trim();
                const firstDate = (rg['first-release-date'] || '').trim();
                if (!title || !firstDate) return;

                const credits = rg['artist-credit'] || [];
                const matchesArtist = credits.some(c =>
                    (c.name || '').toLowerCase().trim() === artist.name.toLowerCase().trim() ||
                    (c.artist && (c.artist.name || '').toLowerCase().trim() === artist.name.toLowerCase().trim())
                );
                if (!matchesArtist) return;

                let normalizedDate = firstDate;
                if (/^\d{4}$/.test(firstDate)) normalizedDate = `${firstDate}-12-31`;
                else if (/^\d{4}-\d{2}$/.test(firstDate)) normalizedDate = `${firstDate}-01`;

                if (normalizedDate < todayIso) return;

                if (existingAlbumsLower.includes(title.toLowerCase())) return;
                const alreadyInPlan = planningList.some(p =>
                    p.artistId === artistId && p.title.toLowerCase().trim() === title.toLowerCase()
                );
                if (alreadyInPlan) return;

                planningList.push({
                    id: generateId(),
                    artistId: artistId,
                    title: title,
                    releaseDate: normalizedDate,
                    type: mapMusicBrainzType(rg),
                    autoDetected: true
                });
                added++;
            });

            return added;
        } catch (err) {
            console.warn("Recherche sorties à venir échouée pour :", artist.name, err);
            return 0;
        }
    }

    async function syncUpcomingReleases(force = false) {
        if (isSyncingPlanning) return;
        const statusEl = document.getElementById('planning-sync-status');
        const syncBtn = document.getElementById('btn-sync-planning');

        const artistEntries = Object.entries(db);
        if (artistEntries.length === 0) {
            if (statusEl) statusEl.innerText = "Ajoutez d'abord des artistes dans votre base de données pour détecter leurs prochaines sorties.";
            return;
        }

        const lastSync = parseInt(localStorage.getItem('discogographieLastPlanningSync') || '0', 10);
        const now = Date.now();
        if (!force && (now - lastSync) < 2 * 60 * 60 * 1000) {
            if (statusEl && lastSync > 0) {
                const d = new Date(lastSync);
                statusEl.innerText = `Synchronisé automatiquement avec vos ${artistEntries.length} artiste(s) (dernière vérification à ${d.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })}).`;
            }
            return;
        }

        isSyncingPlanning = true;
        if (syncBtn) syncBtn.disabled = true;

        let totalAdded = 0;
        for (let i = 0; i < artistEntries.length; i++) {
            const [artistId, artist] = artistEntries[i];
            if (statusEl) {
                statusEl.innerText = `Recherche automatique des prochaines sorties (${i + 1}/${artistEntries.length}) : ${artist.name}...`;
            }
            const added = await fetchArtistUpcomingReleases(artistId, artist);
            if (added > 0) {
                totalAdded += added;
                await saveData();
                renderPlanning();
            }
            if (i < artistEntries.length - 1) {
                await new Promise(r => setTimeout(r, 1100));
            }
        }

        localStorage.setItem('discogographieLastPlanningSync', Date.now().toString());
        isSyncingPlanning = false;
        if (syncBtn) syncBtn.disabled = false;

        if (statusEl) {
            const timeStr = new Date().toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });
            statusEl.innerText = totalAdded > 0
                ? `${totalAdded} nouvelle(s) sortie(s) détectée(s) automatiquement à ${timeStr}.`
                : `À jour selon vos ${artistEntries.length} artiste(s) (vérifié à ${timeStr}).`;
        }
        renderPlanning();
    }

    function populatePlanningArtistsSelect(selectedArtistId = '') {
        const select = document.getElementById('input-planning-artist');
        select.innerHTML = '';

        const sortedArtists = Object.entries(db).sort((a, b) => {
            return getSortName(a[1].name).localeCompare(getSortName(b[1].name));
        });

        sortedArtists.forEach(([id, artist]) => {
            const opt = document.createElement('option');
            opt.value = id;
            opt.textContent = artist.name;
            if (id === selectedArtistId) opt.selected = true;
            select.appendChild(opt);
        });
    }

    function openEditPlanningModal(planId) {
        const item = planningList.find(p => p.id === planId);
        if (!item) return;
        editingPlanningId = planId;
        document.getElementById('modal-planning-title').innerText = "Modifier la sortie prévue";
        populatePlanningArtistsSelect(item.artistId);
        document.getElementById('input-planning-title').value = item.title;
        document.getElementById('input-planning-date').value = item.releaseDate;
        const radios = document.getElementsByName('planning-type');
        for (let r of radios) { if (r.value === item.type) r.checked = true; }
        openModal('modal-planning');
    }

    async function savePlanningForm() {
        const artistId = document.getElementById('input-planning-artist').value;
        const title = document.getElementById('input-planning-title').value.trim();
        const releaseDate = document.getElementById('input-planning-date').value;
        const typeRadio = document.querySelector('input[name="planning-type"]:checked');
        const type = typeRadio ? typeRadio.value : 'Album';

        if (!artistId || !db[artistId] || !title || !releaseDate) {
            alert("Veuillez renseigner tous les champs.");
            return;
        }

        if (editingPlanningId) {
            const item = planningList.find(p => p.id === editingPlanningId);
            if (item) {
                item.artistId = artistId;
                item.title = title;
                item.releaseDate = releaseDate;
                item.type = type;
            }
        }

        await saveData();
        closeModal('modal-planning');
        renderPlanning();
    }

    async function deletePlanningItem(planId) {
        if (confirm("Supprimer cette sortie du planning ?")) {
            planningList = planningList.filter(p => p.id !== planId);
            await saveData();
            renderPlanning();
        }
    }

    async function markPlanningAsReleased(planId) {
        const item = planningList.find(p => p.id === planId);
        if (!item || !db[item.artistId]) return;

        const year = item.releaseDate ? item.releaseDate.split('-')[0] : new Date().getFullYear().toString();
        if (confirm(`Ajouter "${item.title}" (${year}) à la discographie de ${db[item.artistId].name} et le retirer du planning ?`)) {
            if (!db[item.artistId].albums) db[item.artistId].albums = [];
            db[item.artistId].albums.push({
                id: generateId(),
                name: item.title,
                year: year,
                type: item.type,
                cover: ''
            });
            planningList = planningList.filter(p => p.id !== planId);
            await saveData();
            renderPlanning();
        }
    }

    function formatDateFr(isoDate) {
        if (!isoDate) return '';
        const parts = isoDate.split('-');
        if (parts.length !== 3) return isoDate;
        return `${parts[2]}/${parts[1]}/${parts[0]}`;
    }

    function renderPlanning() {
        const container = document.getElementById('planning-list');
        container.innerHTML = '';

        const validItems = planningList.filter(item => db[item.artistId]);
        if (validItems.length !== planningList.length) {
            planningList = validItems;
            saveData(true);
        }

        if (planningList.length === 0) {
            container.innerHTML = `<div style="background-color: var(--box-bg); padding: 20px; border-radius: 8px; border: 1px solid var(--border-color); color: var(--text-muted); text-align: center;">
                Aucune sortie à venir détectée pour le moment parmi les artistes de votre base de données.
            </div>`;
            return;
        }

        const sorted = [...planningList].sort((a, b) => a.releaseDate.localeCompare(b.releaseDate));

        sorted.forEach(item => {
            const artist = db[item.artistId];
            const autoTag = item.autoDetected ? `<span class="planning-auto-tag">Détecté auto</span>` : '';
            const card = document.createElement('div');
            card.className = 'planning-card';
            card.innerHTML = `
                <div>
                    <span class="planning-date-badge">${formatDateFr(item.releaseDate)}</span>${autoTag}
                    <h3 style="margin: 2px 0;">${escapeHtml(item.title)}</h3>
                    <div style="font-size: 10.5pt; color: var(--text-muted);">
                        <strong style="color: var(--text-color); cursor: pointer; text-decoration: underline;" onclick="goToArtist('${item.artistId}')">${escapeHtml(artist.name)}</strong> • ${escapeHtml(item.type)}
                    </div>
                </div>
                <div class="planning-actions">
                    <button onclick="markPlanningAsReleased('${item.id}')" style="font-size: 9.5pt; padding: 6px 10px;" title="Transférer dans la discographie de l'artiste">✓ Ajouté</button>
                    <button class="btn-edit btn-icon" onclick="openEditPlanningModal('${item.id}')" title="Modifier">
                        <svg width="19" height="19" viewBox="0 0 24 24" fill="currentColor"><path d="M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z"/></svg>
                    </button>
                    <button class="btn-danger btn-icon" onclick="deletePlanningItem('${item.id}')" title="Supprimer">
                        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                    </button>
                </div>
            `;
            container.appendChild(card);
        });
    }

    // --- STATISTIQUES, FRISE CHRONOLOGIQUE ET CARTE DU MONDE ---
    // Croissance continue des sphères à chaque ajout d'album (1, 2, 4... jusqu'à 25+ albums)
    function computeSphereRadius(count, base = 6, step = 2.6) {
        return base + Math.max(0, count - 1) * step;
    }

    function setTimelineMode(mode) {
        timelineMode = mode;
        document.getElementById('btn-timeline-horizontal').classList.toggle('active', mode === 'horizontal');
        document.getElementById('btn-timeline-spiral').classList.toggle('active', mode === 'spiral');
        document.getElementById('timeline-tooltip').style.display = 'none';
        renderTimeline();
    }

    function renderStats() {
        const artistsList = Object.values(db);
        const totalArtists = artistsList.length;
        let totalWorks = 0;
        
        const countryCounts = {};

        artistsList.forEach(artist => {
            const workCount = artist.albums ? artist.albums.length : 0;
            totalWorks += workCount;

            if (artist.country) {
                const displayCountry = artist.country.trim();
                countryCounts[displayCountry] = (countryCounts[displayCountry] || 0) + workCount;
            }
        });

        document.getElementById('stat-total-artists').innerText = totalArtists;
        document.getElementById('stat-total-albums').innerText = totalWorks;
        document.getElementById('stat-total-countries').innerText = Object.keys(countryCounts).length;

        const pieChart = document.getElementById('pie-chart');
        const pieLegend = document.getElementById('pie-legend');
        pieLegend.innerHTML = '';

        const countries = Object.keys(countryCounts);

        if (totalWorks === 0 || countries.length === 0) {
            pieChart.style.background = '#ccc';
            pieLegend.innerHTML = '<li>Aucune donnée disponible.</li>';
        } else {
            let currentPct = 0;
            let gradientParts = [];

            const sortedCountries = countries.sort((a, b) => countryCounts[b] - countryCounts[a]);

            sortedCountries.forEach((cName, index) => {
                const count = countryCounts[cName];
                const pct = (count / totalWorks) * 100;
                const color = getDistinctColor(index);
                
                const start = currentPct;
                currentPct += pct;
                gradientParts.push(`${color} ${start}% ${currentPct}%`);

                const li = document.createElement('li');
                li.innerHTML = `
                    <span class="legend-color" style="background-color: ${color}"></span>
                    <span><strong>${escapeHtml(cName)}</strong>: ${pct.toFixed(1)}% (${count} œuvre${count > 1 ? 's' : ''})</span>
                `;
                pieLegend.appendChild(li);
            });

            pieChart.style.background = `conic-gradient(${gradientParts.join(', ')})`;
        }

        renderTimeline();
        renderInteractiveWorldMap();
    }

    function attachTimelineNodeEvents(g, items, tooltip) {
        const showTooltip = (clientX, clientY) => {
            const sortedItems = [...items].sort((a, b) => a.artistName.localeCompare(b.artistName));
            const listHtml = sortedItems.map(item => 
                `• ${escapeHtml(item.albumName)} - ${escapeHtml(item.artistName)} (${item.year})`
            ).join('<br>');
            tooltip.innerHTML = listHtml;
            tooltip.style.display = 'block';

            const offset = 14;
            let left = clientX + offset;
            let top = clientY + offset;

            const rect = tooltip.getBoundingClientRect();
            if (left + rect.width > window.innerWidth - 10) {
                left = Math.max(10, clientX - rect.width - offset);
            }
            if (top + rect.height > window.innerHeight - 10) {
                top = Math.max(10, clientY - rect.height - offset);
            }

            tooltip.style.left = left + 'px';
            tooltip.style.top = top + 'px';
        };

        g.addEventListener('mouseenter', (e) => showTooltip(e.clientX, e.clientY));
        g.addEventListener('mousemove', (e) => showTooltip(e.clientX, e.clientY));
        g.addEventListener('mouseleave', () => {
            tooltip.style.display = 'none';
        });
        g.addEventListener('click', (e) => {
            e.stopPropagation();
            showTooltip(e.clientX, e.clientY);
        });
    }

    function renderTimeline() {
        const svg = document.getElementById('timeline-svg');
        const tooltip = document.getElementById('timeline-tooltip');
        svg.innerHTML = '';

        const yearData = {};
        Object.values(db).forEach(artist => {
            if (artist.albums) {
                artist.albums.forEach(album => {
                    const yr = parseInt(album.year);
                    if (!isNaN(yr)) {
                        if (!yearData[yr]) yearData[yr] = [];
                        yearData[yr].push({
                            albumName: album.name,
                            artistName: artist.name,
                            year: yr
                        });
                    }
                });
            }
        });

        const years = Object.keys(yearData).map(Number).sort((a, b) => a - b);

        if (years.length === 0) {
            svg.classList.remove('spiral-mode');
            svg.style.width = '100%';
            svg.style.height = '120px';
            svg.setAttribute('viewBox', '0 0 800 120');
            const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            text.setAttribute('x', '400');
            text.setAttribute('y', '65');
            text.setAttribute('text-anchor', 'middle');
            text.setAttribute('fill', 'var(--text-muted)');
            text.setAttribute('font-size', '12');
            text.textContent = 'Aucune œuvre enregistrée pour composer la frise.';
            svg.appendChild(text);
            return;
        }

        if (timelineMode === 'spiral') {
            renderSpiralTimeline(svg, years, yearData, tooltip);
        } else {
            renderHorizontalTimeline(svg, years, yearData, tooltip);
        }
    }

    function renderHorizontalTimeline(svg, years, yearData, tooltip) {
        svg.classList.remove('spiral-mode');

        let minYear = years[0];
        let maxYear = years[years.length - 1];

        if (minYear === maxYear) {
            minYear = minYear - 1;
            maxYear = maxYear + 1;
        }

        const maxCount = Math.max(...years.map(y => yearData[y].length));
        const maxRadiusSeen = computeSphereRadius(maxCount, 6, 3.2);

        const yearSpan = maxYear - minYear + 1;
        const minStepWidth = Math.max(76, maxRadiusSeen * 2.4);
        const totalWidth = Math.max(800, yearSpan * minStepWidth);
        const height = Math.max(150, Math.ceil(maxRadiusSeen * 2 + 95));
        const paddingX = Math.max(55, Math.ceil(maxRadiusSeen + 20));
        const lineY = Math.max(75, Math.ceil(maxRadiusSeen + 40));
        const availableWidth = totalWidth - (paddingX * 2);

        svg.style.width = totalWidth + 'px';
        svg.style.height = height + 'px';
        svg.setAttribute('viewBox', `0 0 ${totalWidth} ${height}`);

        const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
        line.setAttribute('x1', paddingX - 20);
        line.setAttribute('y1', lineY);
        line.setAttribute('x2', totalWidth - paddingX + 20);
        line.setAttribute('y2', lineY);
        line.setAttribute('stroke', 'var(--btn-bg)');
        line.setAttribute('stroke-width', '4');
        line.setAttribute('stroke-linecap', 'round');
        svg.appendChild(line);

        years.forEach(yr => {
            const items = yearData[yr];
            const count = items.length;
            const pct = (yr - minYear) / (maxYear - minYear);
            const cx = paddingX + pct * availableWidth;
            const r = computeSphereRadius(count, 6, 3.2);

            const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
            g.setAttribute('class', 'timeline-node');
            
            const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
            circle.setAttribute('cx', cx);
            circle.setAttribute('cy', lineY);
            circle.setAttribute('r', r);
            circle.setAttribute('fill', 'var(--btn-bg)');
            circle.setAttribute('stroke', 'var(--bg-color)');
            circle.setAttribute('stroke-width', '2');

            const textYear = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            textYear.setAttribute('x', cx);
            textYear.setAttribute('y', lineY + r + 18);
            textYear.setAttribute('text-anchor', 'middle');
            textYear.setAttribute('fill', 'var(--text-color)');
            textYear.setAttribute('font-size', '10pt');
            textYear.setAttribute('font-weight', '600');
            textYear.textContent = yr;

            const textCount = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            textCount.setAttribute('x', cx);
            textCount.setAttribute('y', lineY - r - 8);
            textCount.setAttribute('text-anchor', 'middle');
            textCount.setAttribute('fill', 'var(--btn-bg)');
            textCount.setAttribute('font-size', '9.5pt');
            textCount.setAttribute('font-weight', 'bold');
            textCount.textContent = count;

            g.appendChild(circle);
            g.appendChild(textYear);
            g.appendChild(textCount);

            attachTimelineNodeEvents(g, items, tooltip);
            svg.appendChild(g);
        });
    }

    function renderSpiralTimeline(svg, years, yearData, tooltip) {
        svg.classList.add('spiral-mode');
        svg.style.height = '';

        const maxCount = Math.max(...years.map(y => yearData[y].length));
        const maxNodeR = computeSphereRadius(maxCount, 6, 2.4);

        const minRadius = 38;
        const maxRadius = 215;
        const size = Math.max(560, Math.ceil((maxRadius + maxNodeR + 40) * 2));
        const center = size / 2;
        svg.setAttribute('viewBox', `0 0 ${size} ${size}`);

        const n = years.length;
        const turns = Math.min(3.5, Math.max(1.5, n / 7));
        const maxTheta = turns * 2 * Math.PI;

        const pathPoints = [];
        const steps = Math.max(160, n * 18);
        for (let s = 0; s <= steps; s++) {
            const t = s / steps;
            const theta = -Math.PI / 2 + t * maxTheta;
            const r = minRadius + t * (maxRadius - minRadius);
            const x = center + r * Math.cos(theta);
            const y = center + r * Math.sin(theta);
            pathPoints.push(`${s === 0 ? 'M' : 'L'} ${x.toFixed(1)} ${y.toFixed(1)}`);
        }

        const spiralPath = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        spiralPath.setAttribute('d', pathPoints.join(' '));
        spiralPath.setAttribute('fill', 'none');
        spiralPath.setAttribute('stroke', 'var(--btn-bg)');
        spiralPath.setAttribute('stroke-width', '3');
        spiralPath.setAttribute('stroke-opacity', '0.55');
        spiralPath.setAttribute('stroke-linecap', 'round');
        svg.appendChild(spiralPath);

        years.forEach((yr, idx) => {
            const items = yearData[yr];
            const count = items.length;
            const t = n === 1 ? 0.5 : idx / (n - 1);
            const theta = -Math.PI / 2 + t * maxTheta;
            const spiralR = minRadius + t * (maxRadius - minRadius);

            const cx = center + spiralR * Math.cos(theta);
            const cy = center + spiralR * Math.sin(theta);
            const nodeR = computeSphereRadius(count, 6, 2.4);

            const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
            g.setAttribute('class', 'timeline-node');

            const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
            circle.setAttribute('cx', cx);
            circle.setAttribute('cy', cy);
            circle.setAttribute('r', nodeR);
            circle.setAttribute('fill', 'var(--btn-bg)');
            circle.setAttribute('stroke', 'var(--bg-color)');
            circle.setAttribute('stroke-width', '2');

            const labelR = spiralR + nodeR + 12;
            const lx = center + labelR * Math.cos(theta);
            const ly = center + labelR * Math.sin(theta) + 4;

            const textYear = document.createElementNS('http://www.w3.org/2000/svg', 'text');
            textYear.setAttribute('x', lx);
            textYear.setAttribute('y', ly);
            textYear.setAttribute('text-anchor', 'middle');
            textYear.setAttribute('fill', 'var(--text-color)');
            textYear.setAttribute('font-size', '9pt');
            textYear.setAttribute('font-weight', '600');
            textYear.textContent = yr;

            g.appendChild(circle);
            g.appendChild(textYear);

            if (count > 1) {
                const textCount = document.createElementNS('http://www.w3.org/2000/svg', 'text');
                textCount.setAttribute('x', cx);
                textCount.setAttribute('y', cy + 3.5);
                textCount.setAttribute('text-anchor', 'middle');
                textCount.setAttribute('fill', 'var(--btn-text)');
                textCount.setAttribute('font-size', Math.min(13, 8.5 + count * 0.25) + 'pt');
                textCount.setAttribute('font-weight', 'bold');
                textCount.textContent = count;
                g.appendChild(textCount);
            }

            attachTimelineNodeEvents(g, items, tooltip);
            svg.appendChild(g);
        });
    }

    // --- CARTE DU MONDE INTERACTIVE (OPENSTREETMAP SANS CLÉ API) ---
    async function geocodeLocation(query) {
        const key = query.toLowerCase().trim();
        if (geoCache[key]) return geoCache[key];

        try {
            const url = `https://nominatim.openstreetmap.org/search?format=json&limit=1&q=${encodeURIComponent(query)}`;
            const response = await fetch(url, {
                headers: { 'Accept-Language': 'fr' }
            });
            const data = await response.json();
            if (data && data.length > 0) {
                const coords = {
                    lat: parseFloat(data[0].lat),
                    lon: parseFloat(data[0].lon)
                };
                geoCache[key] = coords;
                localStorage.setItem('maDiscographieGeoCache', JSON.stringify(geoCache));
                return coords;
            }
        } catch (err) {
            console.warn("Erreur géocodage pour :", query, err);
        }
        return null;
    }

    function resetLeafletView() {
        if (leafletMap) {
            leafletMap.setView([25, 10], 2);
        }
    }

    async function renderInteractiveWorldMap() {
        const statusText = document.getElementById('map-status-text');

        if (!leafletMap) {
            leafletMap = L.map('leaflet-map', {
                worldCopyJump: true
            }).setView([25, 10], 2);

            L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a>',
                maxZoom: 18
            }).addTo(leafletMap);

            markersLayer = L.layerGroup().addTo(leafletMap);
        }

        setTimeout(() => {
            leafletMap.invalidateSize();
        }, 150);

        markersLayer.clearLayers();

        const locationsMap = {};
        Object.values(db).forEach(artist => {
            const city = artist.city ? artist.city.trim() : '';
            const country = artist.country ? artist.country.trim() : '';
            if (!city && !country) return;

            const locationQuery = city && country ? `${city}, ${country}` : (city || country);
            const displayLabel = city && country ? `${city} (${country})` : (city || country);
            const normKey = locationQuery.toLowerCase();

            if (!locationsMap[normKey]) {
                locationsMap[normKey] = {
                    query: locationQuery,
                    label: displayLabel,
                    artists: []
                };
            }
            locationsMap[normKey].artists.push({
                name: artist.name,
                workCount: artist.albums ? artist.albums.length : 0
            });
        });

        const locations = Object.values(locationsMap);
        if (locations.length === 0) {
            statusText.innerText = "Renseignez le pays ou la ville d'origine de vos artistes pour les voir apparaître sur la carte.";
            return;
        }

        statusText.innerText = "Localisation des artistes sur la carte en cours...";

        for (let i = 0; i < locations.length; i++) {
            const loc = locations[i];
            const wasCached = !!geoCache[loc.query.toLowerCase().trim()];
            
            const coords = await geocodeLocation(loc.query);
            if (coords) {
                const artistsHtml = loc.artists
                    .sort((a, b) => a.name.localeCompare(b.name))
                    .map(a => `• <strong>${escapeHtml(a.name)}</strong> (${a.workCount} œuvre${a.workCount > 1 ? 's' : ''})`)
                    .join('<br>');

                const marker = L.circleMarker([coords.lat, coords.lon], {
                    radius: Math.min(7 + loc.artists.length * 1.5, 16),
                    fillColor: '#4ba3e3',
                    color: '#1d4ed8',
                    weight: 2,
                    opacity: 1,
                    fillOpacity: 0.85
                });

                marker.bindPopup(`
                    <div style="font-family: inherit; font-size: 10.5pt; line-height: 1.4;">
                        <div style="font-weight: 700; margin-bottom: 5px; border-bottom: 1px solid #ccc; padding-bottom: 3px;">
                            ${escapeHtml(loc.label)}
                        </div>
                        ${artistsHtml}
                    </div>
                `);

                marker.bindTooltip(`${escapeHtml(loc.label)} (${loc.artists.length} artiste${loc.artists.length > 1 ? 's' : ''})`);
                marker.addTo(markersLayer);
            }

            if (!wasCached && i < locations.length - 1) {
                await new Promise(r => setTimeout(r, 1050));
            }
        }

        statusText.innerText = `${locations.length} lieu${locations.length > 1 ? 'x' : ''} répertorié${locations.length > 1 ? 's' : ''}. Cliquez sur un point bleu pour voir les artistes.`;
    }

    // --- IMPORT / EXPORT / DOWNLOAD ---
    function downloadTextList() {
        let textContent = "DISCOGOGRAPHIE - MA COLLECTION MUSICALE\n========================================\n\n";
        const sortedArtists = Object.entries(db).sort((a, b) => getSortName(a[1].name).localeCompare(getSortName(b[1].name)));

        sortedArtists.forEach(([id, artist]) => {
            const country = artist.country || '';
            const city = artist.city || '';
            textContent += `${artist.name.toUpperCase()} [${city}${city && country ? ', ' : ''}${country}]\n`;
            textContent += "-".repeat(artist.name.length) + "\n";

            const albums = artist.albums || [];
            albums.sort((a, b) => parseInt(a.year) - parseInt(b.year));

            if (albums.length === 0) {
                textContent += "  (Aucune œuvre enregistrée)\n";
            } else {
                albums.forEach(a => textContent += `  • [${a.year}] ${a.name} (${a.type})\n`);
            }
            textContent += "\n";
        });

        const blob = new Blob([textContent], { type: 'text/plain;charset=utf-8' });
        const a = document.createElement('a'); a.href = URL.createObjectURL(blob);
        a.download = 'Discogographie.txt'; a.click();
    }

    function exportData() {
        const exportPayload = {
            artists: db,
            planning: planningList
        };
        const blob = new Blob([JSON.stringify(exportPayload)], { type: 'application/json' });
        const a = document.createElement('a'); a.href = URL.createObjectURL(blob);
        a.download = 'Discogographie_Sauvegarde.json'; a.click();
    }

    function importData(event) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = async function(e) {
            try {
                const parsed = JSON.parse(e.target.result);
                applyImportedPayload(parsed);
                await saveData();
                goHome();
                alert("Données importées avec succès !");
            } catch (err) { alert("Erreur d'importation. Fichier JSON invalide."); }
        };
        reader.readAsText(file);
    }

    // --- INITIALISATION ASYNCHRONE ---
    async function initApp() {
        setupEmbeddedPWA();
        const savedTheme = localStorage.getItem('maDiscographieTheme') || 'light';
        if (savedTheme === 'dark') {
            document.body.setAttribute('data-theme', 'dark');
            document.getElementById('checkbox-theme').checked = true;
        }
        await loadData();
        renderArtists();
        updateSyncStatusBadge();

        if (syncConfig.autoSync && hasGistCredentials()) {
            pullFromGist(false);
        }
    }

    // Fermer l'infobulle tactile au clic ailleurs sur mobile
    document.addEventListener('click', () => {
        const tooltip = document.getElementById('timeline-tooltip');
        if (tooltip) tooltip.style.display = 'none';
    });

    initApp();
</script>

</body>
</html>
