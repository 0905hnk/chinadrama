<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>中国ドラマ 視聴記録</title>
    
    <link rel="apple-touch-icon" href="https://i.postimg.cc/sDVNrGbg/IMG-5386.jpg">
    <link rel="apple-touch-icon-precomposed" href="https://i.postimg.cc/sDVNrGbg/IMG-5386.jpg">
    <link rel="shortcut icon" href="https://i.postimg.cc/sDVNrGbg/IMG-5386.jpg">

    <style>
        :root { 
            --primary: #9e1b1b; 
            --primary-light: #fdf2f2;
            --bg: #f8f9fc; 
            --surface: #ffffff;
            --text-main: #2c3e50;
            --text-sub: #7f8c8d;
            --border: #eaeded;
        }
        
        body { font-family: system-ui, -apple-system, BlinkMacSystemFont, "Helvetica Neue", Arial, sans-serif; background-color: var(--bg); margin: 0; padding: 20px 15px; color: var(--text-main); -webkit-font-smoothing: antialiased; }
        
        h1 { color: var(--primary); text-align: center; font-size: 22px; margin-bottom: 25px; font-weight: 800; letter-spacing: 0.5px; }
        
        /* メインタブ */
        .tabs-container { display: flex; justify-content: center; margin-bottom: 20px; }
        .tabs { display: inline-flex; background: #e9ecef; border-radius: 12px; padding: 4px; }
        .tab-btn { padding: 8px 24px; border: none; background: transparent; cursor: pointer; border-radius: 8px; font-size: 14px; font-weight: 600; color: var(--text-sub); transition: 0.3s; min-width: 120px; }
        .tab-btn.active { background: var(--surface); color: var(--primary); box-shadow: 0 2px 4px rgba(0,0,0,0.05); }

        .content { display: none; max-width: 900px; margin: 0 auto; }
        .content.active { display: block; }

        /* アクションバー (検索とアイコン) */
        .action-bar { display: flex; gap: 8px; margin-bottom: 20px; align-items: center; justify-content: flex-end; }
        
        /* ビヨーンと伸びる検索バー */
        .search-container { display: flex; align-items: center; background: var(--surface); border: 1px solid var(--border); border-radius: 17px; height: 34px; width: 34px; transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); overflow: hidden; box-shadow: 0 2px 5px rgba(0,0,0,0.02); margin-right: auto; }
        .search-container.expanded { width: 100%; flex: 1; border-color: var(--primary); }
        .search-icon { min-width: 34px; height: 34px; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 15px; color: var(--text-sub); transition: 0.2s; }
        .search-container.expanded .search-icon { color: var(--primary); }
        .search-input { border: none; outline: none; background: transparent; width: 100%; padding: 0 10px 0 0; font-size: 14px; color: var(--text-main); opacity: 0; transition: opacity 0.2s; pointer-events: none; }
        .search-container.expanded .search-input { opacity: 1; pointer-events: auto; }

        .icon-btn-small { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; width: 34px; height: 34px; display: flex; align-items: center; justify-content: center; font-size: 15px; cursor: pointer; transition: 0.2s; box-shadow: 0 2px 5px rgba(0,0,0,0.02); flex-shrink: 0; }
        .icon-btn-small:hover { background: #f0f2f5; }
        .icon-btn-small:active { transform: scale(0.95); }

        .view-toggle-bar { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
        .view-toggle { display: inline-flex; background: #e9ecef; border-radius: 20px; padding: 3px; }
        .view-toggle-btn { padding: 6px 16px; border: none; background: transparent; cursor: pointer; border-radius: 18px; font-size: 12px; font-weight: 600; color: var(--text-sub); transition: 0.2s; }
        .view-toggle-btn.active { background: var(--surface); color: var(--text-main); box-shadow: 0 1px 4px rgba(0,0,0,0.05); }

        .drama-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(110px, 1fr)); gap: 15px; }
        .drama-card { background: var(--surface); border-radius: 14px; overflow: hidden; cursor: pointer; transition: all 0.2s ease; display: flex; flex-direction: column; box-shadow: 0 3px 10px rgba(0,0,0,0.04); border: 1px solid rgba(0,0,0,0.02); }
        .drama-card:hover { box-shadow: 0 6px 16px rgba(0,0,0,0.08); transform: translateY(-3px); }
        .drama-poster { width: 100%; height: 160px; object-fit: cover; background: #f0f2f5; display: flex; justify-content: center; align-items: center; color: #aab7c4; font-size: 12px; font-weight: 500;}
        .drama-title { padding: 10px; text-align: center; font-size: 13px; word-break: break-all; line-height: 1.4; flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; color: var(--text-main); font-weight: 700;}

        .table-responsive { width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; border-radius: 14px; background: var(--surface); box-shadow: 0 3px 10px rgba(0,0,0,0.04); }
        table { width: 100%; border-collapse: collapse; min-width: 500px; }
        th, td { padding: 14px 12px; text-align: left; vertical-align: middle; font-size: 14px; border-bottom: 1px solid var(--border); }
        th { background-color: var(--surface); color: var(--text-sub); font-size: 12px; font-weight: 600; border-bottom: 2px solid var(--border); user-select: none; }
        tr:last-child td { border-bottom: none; }
        th.sortable { cursor: pointer; transition: 0.2s; }
        th.sortable:hover { color: var(--text-main); }
        .sort-icon { font-size: 10px; color: var(--primary); margin-left: 5px; }
        .icon-btn { cursor: pointer; background: #f8f9fc; border: none; font-size: 16px; border-radius: 50%; width: 32px; height: 32px; display: flex; align-items: center; justify-content: center; transition: 0.2s; margin: 0 auto;}
        
        ruby { font-size: 14px; font-weight: 600; } rt { color: var(--text-sub); font-size: 9px; font-weight: 400; }
        .actor-link { color: var(--text-main); cursor: pointer; text-decoration: none; border-bottom: 1px solid transparent; transition: 0.2s; }
        .actor-link:hover { color: var(--primary); border-bottom-color: var(--primary); }

        select.custom-select { padding: 10px 14px; border-radius: 12px; border: 1px solid var(--border); font-size: 14px; background: var(--surface); cursor: pointer; outline: none; box-shadow: 0 2px 5px rgba(0,0,0,0.02); -webkit-appearance: none; appearance: none; padding-right: 35px; background-image: url('data:image/svg+xml;utf8,<svg fill="%237f8c8d" height="24" viewBox="0 0 24 24" width="24" xmlns="http://www.w3.org/2000/svg"><path d="M7 10l5 5 5-5z"/><path d="M0 0h24v24H0z" fill="none"/></svg>'); background-repeat: no-repeat; background-position-x: 95%; background-position-y: center; font-weight: 600; color: var(--text-main); transition: 0.2s; }
        
        .actor-dropdowns { display:flex; justify-content:center; gap:10px; margin-bottom:20px; flex-wrap:wrap; }
        .actor-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(110px, 1fr)); gap: 15px; }
        .actor-card { background: var(--surface); border-radius: 14px; padding: 15px 10px; text-align: center; cursor: pointer; transition: all 0.2s ease; box-shadow: 0 3px 10px rgba(0,0,0,0.04); border: 1px solid rgba(0,0,0,0.02); }
        .actor-card:hover { transform: translateY(-3px); box-shadow: 0 6px 16px rgba(0,0,0,0.08); }
        .actor-img { width: 75px; height: 75px; object-fit: cover; border-radius: 50%; background: #f0f2f5; margin-bottom: 8px; display: inline-block; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }

        /* モーダルデザイン */
        .modal-overlay { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.4); backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px); justify-content: center; align-items: center; z-index: 1000; padding: 15px; box-sizing: border-box; opacity: 0; transition: opacity 0.2s; }
        .modal { background: var(--surface); padding: 25px; border-radius: 20px; width: 100%; max-width: 420px; max-height: 85vh; overflow-y: auto; box-sizing: border-box; position: relative; box-shadow: 0 20px 40px rgba(0,0,0,0.15); transform: translateY(20px); transition: transform 0.2s; }
        .modal-overlay.show { opacity: 1; }
        .modal-overlay.show .modal { transform: translateY(0); }
        
        .modal-form label { display: flex; justify-content: space-between; align-items: center; margin-top: 15px; font-weight: 600; font-size: 13px; color: var(--text-sub); }
        .modal-form input[type="text"], .modal-form textarea { width: 100%; padding: 12px; margin-top: 6px; border: 1px solid var(--border); border-radius: 10px; box-sizing: border-box; font-size: 15px; background: var(--bg); outline: none;}
        .modal-form input[type="text"]:focus, .modal-form textarea:focus { border-color: var(--primary); background: var(--surface); }
        .modal-form textarea { height: 100px; resize: vertical; line-height: 1.5; }
        
        .poster-hero { width: 100%; min-height: 120px; background: var(--bg); border-radius: 12px; margin-bottom: 15px; display: flex; justify-content: center; align-items: center; overflow: hidden; border: 1px solid var(--border); }
        .poster-hero img { width: 100%; max-height: 350px; object-fit: contain; background: #000; }
        .file-upload-box { background: var(--bg); padding: 12px; border-radius: 10px; margin-top: 6px; border: 1px solid var(--border); }
        .file-upload-box input[type="file"] { width: 100%; font-size: 13px; margin-bottom: 10px; }
        .clear-img-btn { background: #e74c3c; color: white; border: none; padding: 4px 10px; border-radius: 6px; font-size: 11px; font-weight: bold; cursor: pointer; }

        .modal-actions { margin-top: 25px; display: flex; justify-content: flex-end; gap: 10px; }
        .delete-btn { background: #fdf2f2; color: #e74c3c; border: 1px solid #fadbd8; padding: 10px 15px; border-radius: 8px; cursor: pointer; font-size: 13px; font-weight: 600; margin-right: auto; }
        .close-btn { background: #f0f2f5; color: var(--text-main); border: none; padding: 10px 15px; border-radius: 8px; cursor: pointer; font-size: 13px; font-weight: 600; }
        .save-btn { background: var(--primary); color: white; border: none; padding: 10px 20px; border-radius: 8px; cursor: pointer; font-size: 13px; font-weight: 600; }
        
        /* 汎用ボタン */
        .add-btn { background: var(--primary); color: white; border: none; padding: 10px 16px; border-radius: 8px; cursor: pointer; font-size: 14px; font-weight: 600; transition: 0.2s; }
        .backup-btn { background: var(--text-sub); }

        /* 視聴予定リストのデザイン */
        .watchlist-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; background: var(--bg); border-radius: 10px; margin-bottom: 8px; border: 1px solid var(--border); }
        .watchlist-item span { font-weight: bold; font-size: 14px; }
        .watchlist-done-btn { background: #27ae60; color: white; border: none; padding: 6px 12px; border-radius: 6px; font-size: 12px; font-weight: bold; cursor: pointer; }

        @media (max-width: 600px) { body { padding: 15px 10px; } }
    </style>
</head>
<body>

    <h1>🎬 中国ドラマ 視聴記録</h1>

    <div class="tabs-container">
        <div class="tabs">
            <button class="tab-btn active" onclick="switchTab('dramas')">視聴済み一覧</button>
            <button class="tab-btn" onclick="switchTab('actors')">俳優一覧</button>
        </div>
    </div>

    <datalist id="title-list"></datalist>
    <datalist id="actor-list"></datalist>

    <div id="tab-dramas" class="content active">
        
        <!-- アクションバー (検索＆アイコン) -->
        <div class="action-bar">
            <!-- ビヨーンと伸びる検索バー -->
            <div class="search-container" id="search-container">
                <div class="search-icon" onclick="toggleSearch()">🔍</div>
                <input type="search" id="search-box" class="search-input" placeholder="タイトルや俳優名..." oninput="renderDramas()">
            </div>
            
            <button class="icon-btn-small" onclick="openModal('watchlist-modal')" title="視聴予定 / 視聴中">📝</button>
            <button class="icon-btn-small" onclick="openModal('settings-modal')" title="設定・データ管理">⚙️</button>
        </div>

        <div class="view-toggle-bar">
            <div style="font-size: 13px; color: var(--text-sub); font-weight: 600;">全 <span id="drama-count" style="color:var(--text-main); font-weight:800;">0</span> 作品</div>
            <div class="view-toggle">
                <button class="view-toggle-btn table active" onclick="setView('table')">リスト</button>
                <button class="view-toggle-btn grid" onclick="setView('grid')">カード</button>
            </div>
        </div>

        <div class="table-responsive" id="table-view">
            <table>
                <thead>
                    <tr>
                        <th class="sortable" onclick="setSort('id')" style="width: 50px; text-align:center;">詳細</th>
                        <th class="sortable" onclick="setSort('title')">タイトル <span class="sort-icon" id="icon-title"></span></th>
                        <th class="sortable" onclick="setSort('actor')">男主 <span class="sort-icon" id="icon-actor"></span></th>
                        <th class="sortable" onclick="setSort('actress')">女主 <span class="sort-icon" id="icon-actress"></span></th>
                    </tr>
                </thead>
                <tbody id="drama-list"></tbody>
            </table>
        </div>

        <div class="drama-grid" id="grid-view" style="display: none;"></div>
    </div>

    <!-- ===== 俳優一覧タブ ===== -->
    <div id="tab-actors" class="content">
        <div class="actor-dropdowns">
            <select id="actor-filter-select" class="custom-select" onchange="setActorFilter(this.value)">
                <option value="all">👥 すべての俳優</option>
                <option value="male">🚹 男優のみ</option>
                <option value="female">🚺 女優のみ</option>
            </select>
            <select id="actor-sort-select" class="custom-select" onchange="setActorSort(this.value)">
                <option value="count">🏆 出演数順</option>
                <option value="name">🔤 五十音順</option>
            </select>
        </div>
        <div class="actor-grid" id="actor-grid"></div>
    </div>

    <!-- ===== 隠しモーダル：視聴予定 / 視聴中 ===== -->
    <div class="modal-overlay" id="watchlist-modal">
        <div class="modal">
            <h2 style="margin-top:0; font-size:18px; text-align:center;">📝 視聴予定 / 視聴中</h2>
            
            <div style="display:flex; gap:8px; margin-bottom:20px;">
                <input type="text" id="new-watchlist-title" placeholder="作品名を入力..." style="flex:1; padding:10px; border-radius:8px; border:1px solid var(--border); outline:none;">
                <button class="add-btn" onclick="addWatchlist()">追加</button>
            </div>
            
            <div id="watchlist-items" style="max-height: 40vh; overflow-y: auto; padding-right:5px;">
                <!-- ここに視聴予定リストが並びます -->
            </div>

            <div class="modal-actions">
                <button type="button" class="close-btn" onclick="closeModal('watchlist-modal')">閉じる</button>
            </div>
        </div>
    </div>

    <!-- ===== 隠しモーダル：設定・CSV・バックアップ ===== -->
    <div class="modal-overlay" id="settings-modal">
        <div class="modal">
            <h2 style="margin-top:0; font-size:18px; text-align:center;">⚙️ 設定・データ管理</h2>
            
            <div id="sync-status" style="text-align: center; font-size: 12px; color: var(--text-sub); height: 16px; margin-bottom: 15px; font-weight: 600;"></div>

            <div style="margin-bottom: 25px; padding-bottom:20px; border-bottom:1px solid var(--border);">
                <strong style="font-size:14px; display:block; margin-bottom:10px;">📁 CSVファイルから一括登録</strong>
                
                <div style="display:flex; gap:10px; margin-bottom:10px;">
                    <select id="csv-target-list" class="custom-select" style="flex:1; padding:8px; font-size:12px;">
                        <option value="watched">🎬 視聴済みに登録</option>
                        <option value="watchlist">📝 視聴予定に登録</option>
                    </select>
                    <!-- ★ 文字化け対策！文字コードを選択可能に ★ -->
                    <select id="csv-encoding" class="custom-select" style="flex:1; padding:8px; font-size:12px;">
                        <option value="UTF-8">文字コード: UTF-8</option>
                        <option value="Shift_JIS">文字コード: Shift_JIS</option>
                    </select>
                </div>
                
                <input type="file" id="csv-file" accept=".csv" style="width:100%; padding:8px; border:1px solid var(--border); border-radius:8px; margin-bottom:10px;">
                <button class="add-btn" style="width:100%;" onclick="importCSV()">CSVを読み込む</button>
            </div>
            
            <div style="margin-bottom: 25px; padding-bottom:20px; border-bottom:1px solid var(--border);">
                <strong style="font-size:14px; display:block; margin-bottom:10px;">☁️ クラウド同期 (強制)</strong>
                <p style="font-size:12px; color:var(--text-sub); margin-top:0;">※ 普段は<strong style="color:var(--primary);">完全自動保存</strong>です。<br>機種変更時など、手動でデータを送受信したい場合に使います。</p>
                <div style="display:flex; gap:10px;">
                    <button class="add-btn" style="flex:1; background:var(--text-main);" onclick="manualSaveToCloud()">手動保存</button>
                    <button class="add-btn" style="flex:1; background:var(--surface); color:var(--text-main); border:1px solid var(--border);" onclick="manualLoadFromCloud()">手動読込</button>
                </div>
            </div>

            <div>
                <strong style="font-size:14px; display:block; margin-bottom:10px;">🔄 ファイルでのバックアップ</strong>
                <button class="add-btn backup-btn" style="width:100%; margin-bottom:10px;" onclick="exportData()">💾 バックアップを保存</button>
                <input type="file" id="backup-file" accept=".json" style="width:100%; padding:8px; border:1px solid var(--border); border-radius:8px; margin-bottom:10px;">
                <button class="add-btn backup-btn" style="width:100%;" onclick="importBackup()">📂 ファイルから復元</button>
            </div>

            <div class="modal-actions">
                <button type="button" class="close-btn" onclick="closeModal('settings-modal')">閉じる</button>
            </div>
        </div>
    </div>

    <!-- ===== 作品詳細モーダル ===== -->
    <div class="modal-overlay" id="drama-modal">
        <div class="modal">
            <input type="hidden" id="edit-drama-id">
            <div class="poster-hero" id="poster-preview"><span>NO IMAGE</span></div>
            <div class="modal-form">
                <label>タイトル</label>
                <input type="text" id="edit-title" placeholder="タイトルを入力" list="title-list">
                <label>あらすじ・感想</label>
                <textarea id="edit-synopsis" placeholder="感想やあらすじを自由にメモ..."></textarea>
                <label>男主</label>
                <input type="text" id="edit-actor" list="actor-list" placeholder="漢字(フリガナ)">
                <label>女主</label>
                <input type="text" id="edit-actress" list="actor-list" placeholder="漢字(フリガナ)">
                
                <label>
                    <span>ポスター画像</span>
                    <button type="button" class="clear-img-btn" onclick="clearPosterImage()">✖ 消す</button>
                </label>
                <div class="file-upload-box">
                    <input type="file" id="edit-poster-file" accept="image/*">
                    <input type="text" id="edit-poster" placeholder="画像のURLを貼る場合はこちら" style="background:var(--surface);">
                </div>
            </div>
            <div class="modal-actions">
                <button type="button" class="delete-btn" onclick="deleteDramaFromModal()">削除</button>
                <button type="button" class="close-btn" onclick="closeModal('drama-modal')">キャンセル</button>
                <button type="button" class="save-btn" onclick="saveDramaDetails()">保存</button>
            </div>
        </div>
    </div>

    <!-- ===== 俳優詳細モーダル ===== -->
    <div class="modal-overlay" id="actor-modal">
        <div class="modal">
            <h2 id="actor-modal-name" style="text-align:center; color:var(--text-main); margin-top:0;">俳優名</h2>
            <div class="modal-form">
                <div style="text-align: center; margin-bottom: 15px;">
                    <img id="actor-photo-preview" class="actor-img" src="" alt="写真" style="display:none; width:110px; height:110px;">
                </div>
                
                <label>
                    <span>プロフィール画像</span>
                    <button type="button" class="clear-img-btn" onclick="clearActorImage()">✖ 消す</button>
                </label>
                <div class="file-upload-box">
                    <input type="file" id="actor-photo-file" accept="image/*">
                    <input type="text" id="actor-photo-url" placeholder="画像のURLを貼る場合はこちら" style="background:var(--surface);">
                </div>
                <label style="margin-top:20px; border-bottom:1px solid var(--border); padding-bottom:5px;">視聴済みの作品</label>
                <ul id="actor-works-list" style="margin-top:10px; padding-left:20px; font-size:14px; line-height:1.7; color:var(--text-main);"></ul>
            </div>
            <div class="modal-actions">
                <button type="button" class="close-btn" onclick="closeModal('actor-modal')">閉じる</button>
                <button type="button" class="save-btn" onclick="saveActorDetails()">保存</button>
            </div>
        </div>
    </div>

    <script>
        const GAS_URL = 'https://script.google.com/macros/s/AKfycbzezGzqznnFcGBw4tIwHL_44eWGwJ19tIx1IwUnj-lgDjIiCByya0vjNhZLP6dyKBDN/exec';

        let dramas = JSON.parse(localStorage.getItem('cDramaList')) || [];
        let actorDetails = JSON.parse(localStorage.getItem('cActorDetails')) || {};
        
        let sortKey = 'id';
        let sortAsc = true; 
        let currentActorFilter = 'all'; 
        let actorSortKey = 'count'; 
        let currentView = 'table'; 

        // 初回読み込み時の自動読込処理
        window.onload = function() {
            if (dramas.length === 0) {
                silentLoadFromCloud();
            }
        };

        async function silentLoadFromCloud() {
            try {
                const response = await fetch(GAS_URL);
                const data = await response.json();
                if(data.dramas && data.dramas.length > 0) dramas = data.dramas;
                if(data.actors && Object.keys(data.actors).length > 0) actorDetails = data.actors;
                localStorage.setItem('cDramaList', JSON.stringify(dramas));
                localStorage.setItem('cActorDetails', JSON.stringify(actorDetails));
                renderDramas();
                renderActors();
            } catch(e) { console.error("Silent load failed", e); }
        }

        renderDramas();
        renderActors();

        // 虫眼鏡をクリックした時の処理
        function toggleSearch() {
            const container = document.getElementById('search-container');
            const input = document.getElementById('search-box');
            container.classList.toggle('expanded');
            if (container.classList.contains('expanded')) {
                input.focus();
            } else {
                input.value = '';
                renderDramas();
            }
        }

        async function manualLoadFromCloud() {
            if(!confirm("クラウド上のデータで、スマホのデータを強制的に上書き復元しますか？\n（注意：スマホにしかない新しいデータは消えてしまいます）")) return;
            
            document.getElementById('sync-status').innerText = '☁️ 読み込み中...';
            try {
                const response = await fetch(GAS_URL);
                const data = await response.json();
                if(data.dramas && data.dramas.length > 0) dramas = data.dramas;
                if(data.actors && Object.keys(data.actors).length > 0) actorDetails = data.actors;
                
                localStorage.setItem('cDramaList', JSON.stringify(dramas));
                localStorage.setItem('cActorDetails', JSON.stringify(actorDetails));
                
                renderDramas();
                renderActors();
                document.getElementById('sync-status').innerText = '✅ 読み込み完了！';
                setTimeout(() => document.getElementById('sync-status').innerText = '', 3000);
            } catch(e) {
                console.error(e);
                document.getElementById('sync-status').innerText = '⚠️ 読み込みエラー';
                alert('読み込みに失敗しました。');
            }
        }

        function manualSaveToCloud() {
            saveToCloud(true);
        }

        function saveToCloud(isManual = false) {
            let oversizedItems = [];
            dramas.forEach(d => { if (d.poster && d.poster.length > 45000) oversizedItems.push(`・[ポスター] ${d.title}`); });
            for (let key in actorDetails) { if (actorDetails[key].photo && actorDetails[key].photo.length > 45000) oversizedItems.push(`・[俳優] ${key}`); }

            if (oversizedItems.length > 0) {
                alert('⚠️ 【エラー】以下の画像データが大きすぎます！\n\n' + oversizedItems.join('\n') + '\n\n詳細画面から画像を消し、URLを貼り直してください。');
                document.getElementById('sync-status').innerText = '⚠️ 保存失敗';
                return;
            }

            if(isManual) document.getElementById('sync-status').innerText = '☁️ 保存中...';
            
            fetch(GAS_URL, {
                method: 'POST',
                mode: 'no-cors',
                headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                body: JSON.stringify({ dramas: dramas, actors: actorDetails })
            }).then(() => {
                if(isManual) {
                    document.getElementById('sync-status').innerText = '✅ 保存完了！';
                    setTimeout(() => document.getElementById('sync-status').innerText = '', 3000);
                }
            }).catch(e => {
                if(isManual) {
                    document.getElementById('sync-status').innerText = '⚠️ 保存エラー';
                    alert('保存に失敗しました。');
                }
            });
        }

        function switchTab(tabId) {
            document.querySelectorAll('.content').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
            document.getElementById(`tab-${tabId}`).classList.add('active');
            event.target.classList.add('active');
            if(tabId === 'actors') renderActors();
        }

        function setView(viewMode) {
            currentView = viewMode;
            document.getElementById('table-view').style.display = viewMode === 'table' ? 'block' : 'none';
            document.getElementById('grid-view').style.display = viewMode === 'grid' ? 'grid' : 'none';
            document.querySelectorAll('.view-toggle-btn').forEach(btn => btn.classList.remove('active'));
            document.querySelector(`.view-toggle-btn.${viewMode}`).classList.add('active');
        }

        function formatActorName(name) {
            if (!name) return '';
            const match = name.match(/(.+?)[\(（](.+?)[\)）]/);
            if (match) { return `<ruby>${escapeHTML(match[1].trim())}<rt>${escapeHTML(match[2].trim())}</rt></ruby>`; }
            return escapeHTML(name);
        }

        const getActorSpan = (name) => {
            if(!name) return '<span style="color:#bdc3c7;">-</span>';
            const safeName = escapeHTML(name.trim());
            return `<a class="actor-link" data-name="${safeName}" onclick="event.stopPropagation(); openActorModal(this.getAttribute('data-name'))">${formatActorName(name)}</a>`;
        };

        function setSort(key) {
            if (sortKey === key) { sortAsc = !sortAsc; } else { sortKey = key; sortAsc = true; }
            renderDramas();
        }

        function renderDramas() {
            const tbody = document.getElementById('drama-list');
            const gridView = document.getElementById('grid-view');
            tbody.innerHTML = ''; gridView.innerHTML = '';

            const searchBox = document.getElementById('search-box');
            const query = searchBox ? searchBox.value.trim().toLowerCase() : '';
            
            // W_を含まないもの（視聴済み）だけを抽出して表示
            let filtered = dramas.filter(d => {
                if (String(d.id).startsWith('W_')) return false;
                return (d.title && d.title.toLowerCase().includes(query)) ||
                       (d.actor && d.actor.toLowerCase().includes(query)) ||
                       (d.actress && d.actress.toLowerCase().includes(query));
            });

            document.getElementById('drama-count').innerText = filtered.length;

            filtered.sort((a, b) => {
                let valA = a[sortKey]; let valB = b[sortKey];
                if (sortKey === 'id') {
                    valA = Number(String(valA).replace('W_', '')) || 0;
                    valB = Number(String(valB).replace('W_', '')) || 0;
                    return sortAsc ? valA - valB : valB - valA;
                }
                valA = valA || ''; valB = valB || '';
                return sortAsc ? valA.localeCompare(valB, 'ja') : valB.localeCompare(valA, 'ja');
            });

            document.querySelectorAll('.sort-icon').forEach(el => el.textContent = '');
            const activeIcon = document.getElementById(`icon-${sortKey}`);
            if(activeIcon) { activeIcon.textContent = sortAsc ? '▲' : '▼'; }

            filtered.forEach(drama => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td style="text-align:center;"><button class="icon-btn" onclick="openDramaModal('${drama.id}')">✏️</button></td>
                    <td style="font-weight:700;">${escapeHTML(drama.title)}</td>
                    <td>${getActorSpan(drama.actor)}</td>
                    <td>${getActorSpan(drama.actress)}</td>
                `;
                tbody.appendChild(tr);

                const card = document.createElement('div');
                card.className = 'drama-card';
                card.onclick = () => openDramaModal(drama.id);
                const posterHtml = drama.poster ? `<img src="${drama.poster}" class="drama-poster">` : `<div class="drama-poster">NO IMAGE</div>`;
                card.innerHTML = `${posterHtml}<div class="drama-title"><strong>${escapeHTML(drama.title)}</strong></div>`;
                gridView.appendChild(card);
            });

            updateDatalists(); 
        }

        // ★ 視聴予定 / 視聴中 用のレンダリング処理
        function renderWatchlist() {
            const listContainer = document.getElementById('watchlist-items');
            listContainer.innerHTML = '';
            const wList = dramas.filter(d => String(d.id).startsWith('W_'));
            
            if(wList.length === 0) {
                listContainer.innerHTML = '<div style="text-align:center; color:var(--text-sub); padding:20px;">リストは空です</div>';
                return;
            }

            wList.forEach(drama => {
                const item = document.createElement('div');
                item.className = 'watchlist-item';
                item.innerHTML = `
                    <span>🎬 ${escapeHTML(drama.title)}</span>
                    <button class="watchlist-done-btn" onclick="markAsWatched('${drama.id}')">視聴済へ</button>
                `;
                listContainer.appendChild(item);
            });
        }

        function addWatchlist() {
            const title = document.getElementById('new-watchlist-title').value.trim();
            if (!title) return;
            dramas.push({ id: 'W_' + Date.now(), title: title, actor: '', actress: '', synopsis: '', poster: '' });
            document.getElementById('new-watchlist-title').value = '';
            saveData();
            renderWatchlist();
        }

        function markAsWatched(idStr) {
            const drama = dramas.find(d => String(d.id) === String(idStr));
            if(drama) {
                drama.id = String(drama.id).replace('W_', '');
                saveData();
                renderWatchlist();
                renderDramas();
            }
        }

        // モーダル開閉の共通処理
        function openModal(modalId) {
            if(modalId === 'watchlist-modal') renderWatchlist();
            const overlay = document.getElementById(modalId);
            overlay.style.display = 'flex';
            setTimeout(() => overlay.classList.add('show'), 10);
        }

        function closeModal(modalId) { 
            const overlay = document.getElementById(modalId);
            overlay.classList.remove('show');
            setTimeout(() => { overlay.style.display = 'none'; }, 200);
        }

        function openDramaModal(id) {
            const drama = dramas.find(d => String(d.id) === String(id));
            if(!drama) return;

            document.getElementById('edit-drama-id').value = drama.id;
            document.getElementById('edit-title').value = drama.title;
            document.getElementById('edit-actor').value = drama.actor || '';
            document.getElementById('edit-actress').value = drama.actress || '';
            document.getElementById('edit-synopsis').value = drama.synopsis || '';
            document.getElementById('edit-poster').value = drama.poster || '';
            document.getElementById('edit-poster-file').value = ''; 
            updatePosterPreview(drama.poster);
            openModal('drama-modal');
        }

        function saveDramaDetails() {
            const idStr = document.getElementById('edit-drama-id').value;
            const drama = dramas.find(d => String(d.id) === idStr);
            const newTitle = document.getElementById('edit-title').value.trim();
            if (!newTitle) {
                const isNew = confirm("新しい作品を登録しますか？\n（タイトルが入力されていませんが、そのまま登録しますか？）");
                if (!isNew) return;
            }

            if(drama) {
                drama.title = newTitle || "タイトル未設定";
                drama.actor = document.getElementById('edit-actor').value.trim();
                drama.actress = document.getElementById('edit-actress').value.trim();
                drama.synopsis = document.getElementById('edit-synopsis').value;
                drama.poster = document.getElementById('edit-poster').value;
            } else {
                // 新規追加
                const newDrama = { 
                    id: Date.now(), 
                    title: newTitle || "タイトル未設定", 
                    actor: document.getElementById('edit-actor').value.trim(), 
                    actress: document.getElementById('edit-actress').value.trim(), 
                    synopsis: document.getElementById('edit-synopsis').value, 
                    poster: document.getElementById('edit-poster').value 
                };
                dramas.push(newDrama);
            }
            
            saveData();
            renderDramas(); 
            renderActors(); 
            closeModal('drama-modal');
        }

        function deleteDramaFromModal() {
            const idStr = document.getElementById('edit-drama-id').value;
            if (idStr && confirm('本当にこの作品を削除しますか？')) {
                dramas = dramas.filter(d => String(d.id) !== String(idStr));
                saveData(); 
                closeModal('drama-modal');
                renderDramas();
            }
        }

        function clearPosterImage() {
            document.getElementById('edit-poster').value = '';
            document.getElementById('edit-poster-file').value = '';
            updatePosterPreview('');
        }

        function clearActorImage() {
            document.getElementById('actor-photo-url').value = '';
            document.getElementById('actor-photo-file').value = '';
            const preview = document.getElementById('actor-photo-preview');
            preview.src = ''; 
            preview.style.display = 'none';
        }

        function updatePosterPreview(url) {
            const preview = document.getElementById('poster-preview');
            preview.innerHTML = url ? `<img src="${url}">` : `<span style="color:#bdc3c7; font-weight:600;">NO IMAGE</span>`;
        }

        function updateDatalists() {
            const actorList = document.getElementById('actor-list');
            const titleList = document.getElementById('title-list');
            actorList.innerHTML = ''; titleList.innerHTML = '';
            const names = new Set(); const titles = new Set();
            dramas.forEach(d => {
                if(d.actor) names.add(d.actor);
                if(d.actress) names.add(d.actress);
                if(d.title) titles.add(d.title);
            });
            names.forEach(name => { const option = document.createElement('option'); option.value = name; actorList.appendChild(option); });
            titles.forEach(title => { const option = document.createElement('option'); option.value = title; titleList.appendChild(option); });
        }

        function setActorFilter(type) { currentActorFilter = type; renderActors(); }
        function setActorSort(key) { actorSortKey = key; renderActors(); }

        function renderActors() {
            const grid = document.getElementById('actor-grid');
            grid.innerHTML = '';
            const actorsMap = new Map(); const actorCounts = new Map();
            
            dramas.forEach(d => {
                if(d.actor) {
                    const name = d.actor.trim();
                    if(!actorsMap.has(name)) actorsMap.set(name, 'male');
                    else if(actorsMap.get(name) === 'female') actorsMap.set(name, 'both');
                    actorCounts.set(name, (actorCounts.get(name) || 0) + 1); 
                }
                if(d.actress) {
                    const name = d.actress.trim();
                    if(!actorsMap.has(name)) actorsMap.set(name, 'female');
                    else if(actorsMap.get(name) === 'male') actorsMap.set(name, 'both');
                    actorCounts.set(name, (actorCounts.get(name) || 0) + 1); 
                }
            });

            let sortedNames = Array.from(actorsMap.keys());
            if (actorSortKey === 'count') {
                sortedNames.sort((a, b) => {
                    const diff = actorCounts.get(b) - actorCounts.get(a);
                    return diff !== 0 ? diff : a.localeCompare(b, 'ja');
                });
            } else {
                sortedNames.sort((a, b) => a.localeCompare(b, 'ja'));
            }

            sortedNames.forEach(name => {
                const gender = actorsMap.get(name);
                if (currentActorFilter === 'male' && gender === 'female') return;
                if (currentActorFilter === 'female' && gender === 'male') return;

                const details = actorDetails[name] || {};
                const photoUrl = details.photo || '';
                const imgTag = photoUrl ? `<img src="${photoUrl}" class="actor-img">` : `<div class="actor-img" style="line-height:75px; font-size:24px; color:#bdc3c7;">👤</div>`;
                const count = actorCounts.get(name); 

                const card = document.createElement('div');
                card.className = `actor-card ${gender}`;
                card.onclick = () => openActorModal(name);
                card.innerHTML = `${imgTag}
                    <div style="font-weight:700; font-size: 14px; word-break: break-all; margin-top:5px; line-height: 1.3;">${formatActorName(name)}</div>
                    <div style="font-size:11px; color:var(--text-sub); margin-top:6px; font-weight:700;">🎬 ${count}作品</div>`;
                grid.appendChild(card);
            });
        }

        function openActorModal(name) {
            document.getElementById('actor-modal-name').innerHTML = formatActorName(name);
            document.getElementById('actor-modal-name').setAttribute('data-name', name);
            const details = actorDetails[name] || {};
            
            document.getElementById('actor-photo-url').value = details.photo || '';
            document.getElementById('actor-photo-file').value = '';
            const photoPreview = document.getElementById('actor-photo-preview');
            photoPreview.src = details.photo || '';
            photoPreview.style.display = details.photo ? 'inline-block' : 'none';

            const worksList = document.getElementById('actor-works-list');
            worksList.innerHTML = '';
            const works = dramas.filter(d => d.actor === name || d.actress === name);
            works.sort((a, b) => {
                const idA = Number(String(a.id).replace('W_','')) || 0;
                const idB = Number(String(b.id).replace('W_','')) || 0;
                return idA - idB;
            });
            works.forEach(w => {
                const li = document.createElement('li');
                const prefix = String(w.id).startsWith('W_') ? '📝 ' : '🎬 ';
                li.innerText = prefix + w.title; 
                worksList.appendChild(li); 
            });
            openModal('actor-modal');
        }

        function saveActorDetails() {
            const name = document.getElementById('actor-modal-name').getAttribute('data-name');
            const photoUrl = document.getElementById('actor-photo-url').value;
            actorDetails[name] = { photo: photoUrl };
            saveData();
            renderActors();
            closeModal('actor-modal');
        }

        function setupImageCompression(inputId, outputId, previewFn) {
            document.getElementById(inputId).addEventListener('change', function(e) {
                const file = e.target.files[0];
                if (!file) return;
                const reader = new FileReader();
                reader.onload = function(event) {
                    const img = new Image();
                    img.onload = function() {
                        const canvas = document.createElement('canvas');
                        const MAX_SIZE = 300; 
                        let width = img.width; let height = img.height;
                        if (width > height) { if (width > MAX_SIZE) { height *= MAX_SIZE / width; width = MAX_SIZE; } } 
                        else { if (height > MAX_SIZE) { width *= MAX_SIZE / height; height = MAX_SIZE; } }
                        canvas.width = width; canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, width, height);
                        const dataUrl = canvas.toDataURL('image/jpeg', 0.6); 
                        document.getElementById(outputId).value = dataUrl;
                        previewFn(dataUrl);
                    }
                    img.src = event.target.result;
                };
                reader.readAsDataURL(file);
            });
        }

        setupImageCompression('edit-poster-file', 'edit-poster', updatePosterPreview);
        setupImageCompression('actor-photo-file', 'actor-photo-url', function(url) {
            const preview = document.getElementById('actor-photo-preview');
            preview.src = url; preview.style.display = url ? 'inline-block' : 'none';
        });

        document.getElementById('edit-poster').addEventListener('input', (e) => updatePosterPreview(e.target.value));
        document.getElementById('actor-photo-url').addEventListener('input', (e) => {
            const preview = document.getElementById('actor-photo-preview');
            preview.src = e.target.value; preview.style.display = e.target.value ? 'inline-block' : 'none';
        });

        function exportData() {
            const dataToSave = { dramas: dramas, actors: actorDetails };
            const jsonStr = JSON.stringify(dataToSave, null, 2);
            const blob = new Blob([jsonStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            const date = new Date();
            const dateStr = `${date.getFullYear()}${(date.getMonth()+1).toString().padStart(2,'0')}${date.getDate().toString().padStart(2,'0')}`;
            a.download = `drama_backup_${dateStr}.json`;
            document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
        }

        function importBackup() {
            const fileInput = document.getElementById('backup-file');
            const file = fileInput.files[0];
            if (!file) { alert('ファイルを選択してください。'); return; }
            if (!confirm('現在のデータは上書きされます。本当によろしいですか？')) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const importedData = JSON.parse(e.target.result);
                    if (importedData.dramas && typeof importedData.actors === 'object') {
                        dramas = importedData.dramas; actorDetails = importedData.actors;
                        saveData();
                        renderDramas(); renderActors();
                        alert('データを無事に復元しました！');
                        closeModal('settings-modal');
                    } else { alert('ファイル形式が正しくありません。'); }
                } catch (err) { alert('ファイルの読み込みに失敗しました。'); }
                fileInput.value = '';
            };
            reader.readAsText(file);
        }

        // ★ CSV読み込みの超・強化版！エラー回避と文字化け対策 ★
        function importCSV() {
            const fileInput = document.getElementById('csv-file');
            const file = fileInput.files[0];
            if (!file) { alert('CSVファイルを選択してください。'); return; }
            
            const targetList = document.getElementById('csv-target-list').value;
            const encoding = document.getElementById('csv-encoding').value;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const text = e.target.result;
                    // ★ 改行コードの違い（Mac・Windows・iPhone）に完全対応
                    const rows = text.split(/\r\n|\n|\r/);
                    let count = 0;
                    
                    const parseRow = (row) => {
                        const result = []; let cell = ''; let inQuotes = false;
                        for (let i = 0; i < row.length; i++) {
                            const char = row[i];
                            if (char === '"' && row[i+1] === '"') { cell += '"'; i++; } 
                            else if (char === '"') { inQuotes = !inQuotes; } 
                            else if (char === ',' && !inQuotes) { result.push(cell.trim()); cell = ''; } 
                            else { cell += char; }
                        }
                        result.push(cell.trim()); return result;
                    };

                    rows.forEach((row, index) => {
                        if(!row.trim()) return;
                        if(index === 0 && row.includes('タイトル')) return; 
                        const cols = parseRow(row);
                        if(cols[0]) {
                            count++;
                            const prefix = (targetList === 'watchlist') ? 'W_' : '';
                            dramas.push({
                                id: prefix + (Date.now() + count), title: cols[0] || '', actor: cols[1] || '', actress: cols[2] || '',
                                synopsis: cols[3] || '', poster: cols[4] || '' 
                            });
                            if (cols[1] && cols[5]) { actorDetails[cols[1].trim()] = { photo: cols[5].trim() }; }
                            if (cols[2] && cols[6]) { actorDetails[cols[2].trim()] = { photo: cols[6].trim() }; }
                        }
                    });

                    if (count === 0) {
                        alert('読み込めるデータがありませんでした。\n「文字コード」を【Shift_JIS】に変更して再度お試しください。');
                        return;
                    }

                    saveData();
                    renderDramas();
                    alert(`${count}件のデータを読み込みました！`);
                    fileInput.value = ''; 
                    closeModal('settings-modal');
                } catch (err) {
                    alert('エラーが発生しました: ' + err.message);
                }
            };
            
            // ★ 選んだ文字コードで読み込む
            reader.readAsText(file, encoding);
        }

        function saveData() {
            localStorage.setItem('cDramaList', JSON.stringify(dramas));
            localStorage.setItem('cActorDetails', JSON.stringify(actorDetails));
            saveToCloud(); 
        }

        function escapeHTML(str) {
            if(!str) return '';
            return str.replace(/[&<>'"]/g, tag => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', "'": '&#39;', '"': '&quot;' }[tag]));
        }

        window.onclick = function(event) { 
            if (event.target.classList.contains('modal-overlay')) { closeModal(event.target.id); } 
        }
    </script>
</body>
</html>

