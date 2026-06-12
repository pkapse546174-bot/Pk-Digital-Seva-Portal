<!DOCTYPE html>
<html lang="mr">
<head>
    <meta charset="UTF-8">
    <meta id="myViewport" name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PK Digital Seva Portal - Hingoli</title>
    
    <meta name="description" content="PK Digital Seva Portal - Hingoli. विद्यार्थी व नागरिकांसाठी ऑनलाईन सेवा केंद्र.">
    <meta property="og:title" content="PK Digital Seva Portal - Hingoli">
    <meta property="og:description" content="विद्यार्थी व नागरिकांसाठी ऑनलाईन सेवा (Updated 2026 Rules)">
    <meta property="og:type" content="website">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Devanagari:wght@400;500;600;700;800&family=Poppins:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --bg-color: #f1f5f9; 
            --card-bg: #ffffff;
            --text-color: #1e293b;
            --header-grad: linear-gradient(135deg, #1e40af, #0f172a);
            --card-border: #d97706; 
            --btn-bg: #f1f5f9;
            --btn-text: #475569;
            --box-bg: #f8fafc;
            --box-border: #e2e8f0;
            --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
            --menu-bg: #ffffff;
            --scrollbar-thumb: #cbd5e1;
            --scrollbar-thumb-hover: #94a3b8;
            --modal-overlay: rgba(15, 23, 42, 0.5);
            --badge-bg: #fef3c7;
            --badge-color: #92400e;
            --status-ok: #10b981;
            --glow-color: rgba(217, 119, 6, 0.25);
            --card-hover-transform: translateY(-6px);
        }

        [data-theme="dark"] {
            --bg-color: #0f172a;
            --card-bg: #151f32;
            --text-color: #f1f5f9;
            --header-grad: linear-gradient(135deg, #1e3a8a, #020617);
            --card-border: #f59e0b;
            --btn-bg: #1e293b;
            --btn-text: #cbd5e1;
            --box-bg: #0f172a;
            --box-border: #334155;
            --shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.3), 0 10px 10px -5px rgba(0, 0, 0, 0.3);
            --menu-bg: #151f32;
            --scrollbar-thumb: #334155;
            --scrollbar-thumb-hover: #475569;
            --modal-overlay: rgba(2, 6, 23, 0.85);
            --badge-bg: #1e293b;
            --badge-color: #f59e0b;
            --status-ok: #34d399;
            --glow-color: rgba(245, 158, 11, 0.3);
        }
        
        * { 
            margin: 0; 
            padding: 0; 
            box-sizing: border-box; 
            font-family: 'Poppins', 'Noto Sans Devanagari', 'Segoe UI', sans-serif; 
            transition: background 0.2s ease, color 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease; 
        }
        
        body { 
            background: var(--bg-color); 
            color: var(--text-color); 
            line-height: 1.6; 
            display: flex; 
            flex-direction: column; 
            min-height: 100vh; 
            opacity: 0;
            animation: bodyLoad 0.4s ease-in forwards;
            position: relative;
        }

        /* 🖼️ DYNAMIC WATERMARK BACKGROUND STYLING FIXED */
        body::before {
            content: "";
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 450px; /* 👈 वॉटरमार्क लहान-मोठा करण्यासाठी ही साईझ बदला */
            height: 450px;
            background-image: url('image_861ddf2c.jpg'); /* 👈 तुझ्या लोगो फोटोचे नाव */
            background-size: contain;
            background-repeat: no-repeat;
            background-position: center;
            opacity: 0.06; /* 👈 वॉटरमार्क अजून फिका करण्यासाठी 0.04 करा, डार्क करण्यासाठी 0.1 करा */
            pointer-events: none;
            z-index: -1;
        }

        [data-theme="dark"] body::before {
            opacity: 0.04; /* डार्क मोडमध्ये वॉटरमार्क अजून हलका दिसेल */
        }

        @keyframes bodyLoad {
            to { opacity: 1; }
        }
        
        header { 
            background: var(--header-grad); 
            color: white; 
            text-align: center; 
            padding: 45px 20px 45px 20px; 
            box-shadow: 0 4px 20px rgba(0,0,0,0.15); 
            position: relative; 
        }

        header h1 { 
            font-size: 2.6rem; 
            font-weight: 800;
            margin-bottom: 8px; 
            letter-spacing: -0.5px;
            text-shadow: 0 2px 10px rgba(59, 130, 246, 0.3); 
        }

        header p {
            font-size: 1.1rem;
            opacity: 0.9;
            font-weight: 500;
        }
        
        #welcome-screen { 
            text-align: center; 
            margin: 30px auto 10px auto; 
            width: 90%;
        }
        #welcome-screen h3 {
            font-size: 1.6rem;
            font-weight: 800;
            color: var(--card-border);
            letter-spacing: -0.3px;
        }
      
        .right-actions-container {
            position: absolute;
            top: 20px;
            right: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            z-index: 100;
        }

        .lang-btn {
            background: rgba(255,255,255,0.15);
            border: 1px solid rgba(255,255,255,0.2);
            color: white;
            font-size: 0.9rem;
            font-weight: 700;
            padding: 8px 14px;
            border-radius: 8px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .three-dots { 
            background: rgba(255,255,255,0.1); 
            border: 1px solid rgba(255,255,255,0.1); 
            color: white; 
            font-size: 1.2rem; 
            padding: 8px 12px; 
            border-radius: 8px;
            cursor: pointer; 
        }
            
        .dropdown-menu { 
            display: none; 
            position: absolute; 
            top: 50px; 
            right: 0; 
            background: var(--menu-bg); 
            min-width: 210px; 
            box-shadow: var(--shadow); 
            border-radius: 12px; 
            z-index: 2000; 
            overflow: hidden; 
            border: 1px solid var(--box-border); 
        }
        .dropdown-menu.show { 
            display: block; 
        }
            
        .menu-item { 
            width: 100%; 
            padding: 12px 18px; 
            background: none; 
            border: none; 
            color: var(--text-color); 
            text-align: left; 
            font-size: 0.95rem; 
            cursor: pointer; 
            display: flex; 
            align-items: center; 
            gap: 12px; 
            font-weight: 600; 
        }
        .menu-item:hover { 
            background: var(--btn-bg); 
            color: var(--card-border); 
        }
        
        .notice-board { 
            background: #fffbeb; 
            border-bottom: 1px solid #fde68a; 
            color: #b45309; 
            padding: 12px; 
            display: flex; 
            align-items: center; 
            font-weight: 600; 
            font-size: 0.95rem; 
        }
        [data-theme="dark"] .notice-board {
            background: #1e1b4b;
            border-bottom: 1px solid #312e81;
            color: #c7d2fe;
        }
        
        .notice-badge { 
            background: #ef4444; 
            color: white; 
            padding: 3px 10px; 
            border-radius: 6px; 
            font-size: 0.8rem; 
            font-weight: 700;
            margin-right: 15px; 
            white-space: nowrap; 
        }

        .hero { 
            background: var(--card-bg); 
            padding: 30px 25px; 
            text-align: center; 
            margin: 20px auto; 
            max-width: 800px; 
            width: 90%; 
            border-radius: 16px; 
            box-shadow: var(--shadow); 
            border: 1px solid var(--box-border);
        }
        .hero h2 { font-size: 1.5rem; font-weight: 700; margin-bottom: 8px; }
        .hero p { color: var(--btn-text); font-weight: 500; font-size: 0.95rem; }

        .trending-alert-card {
            background: linear-gradient(135deg, #fffbeb, #fef3c7);
            border: 2px dashed var(--card-border);
            padding: 20px;
            border-radius: 16px;
            max-width: 800px;
            width: 90%;
            margin: 10px auto 25px auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 15px;
            flex-wrap: wrap;
            box-shadow: var(--shadow);
        }
        [data-theme="dark"] .trending-alert-card {
            background: linear-gradient(135deg, #451a03, #78350f);
            border-color: var(--card-border);
        }
        .trending-info { display: flex; align-items: center; gap: 15px; text-align: left; }
        .trending-info i { font-size: 2rem; color: var(--card-border); }
        .trending-info h4 { font-size: 1.1rem; font-weight: 800; }
        .trending-info p { font-size: 0.85rem; color: var(--btn-text); font-weight: 500; }
        .trending-btn {
            background: var(--card-border); color: white; border: none; padding: 10px 20px; font-weight: 700; border-radius: 50px; cursor: pointer; display: flex; align-items: center; gap: 8px; text-decoration: none;
        }
        .trending-btn:hover { opacity: 0.9; }

        .search-container {
            width: 90%;
            max-width: 650px;
            margin: 10px auto 30px auto;
            position: relative;
        }
        .search-container input {
            width: 100%;
            padding: 14px 20px 14px 50px;
            border-radius: 50px;
            border: 1px solid var(--box-border);
            background: var(--card-bg);
            color: var(--text-color);
            font-size: 1rem;
            outline: none;
            box-shadow: var(--shadow);
        }
        .search-container input:focus {
            border-color: var(--card-border);
            box-shadow: 0 0 0 3px rgba(217, 119, 6, 0.2);
        }
        .search-container i {
            position: absolute;
            left: 20px;
            top: 50%;
            transform: translateY(-50%);
            color: #94a3b8;
            font-size: 1.1rem;
        }

        .trust-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 15px;
            width: 90%;
            max-width: 850px;
            margin: 0 auto 30px auto;
        }
        .trust-badge {
            background: var(--card-bg);
            border: 1px solid var(--box-border);
            padding: 12px 20px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            gap: 12px;
            box-shadow: var(--shadow);
            flex: 1;
            min-width: 240px;
        }
        .trust-badge i {
            font-size: 1.4rem;
            color: var(--card-border);
            background: var(--badge-bg);
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 8px;
        }
        .trust-badge div { text-align: left; }
        .trust-badge h4 { font-size: 0.95rem; font-weight: 700; }
        .trust-badge p { font-size: 0.8rem; color: var(--btn-text); }

        .search-results-count {
            text-align: center; font-size: 0.85rem; margin-top: 8px; font-weight: 600; display: none;
        }
        
        .services { 
            display: grid; 
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr)); 
            gap: 25px; 
            padding: 20px; 
            max-width: 1240px; 
            width: 100%; 
            margin: 0 auto; 
            align-items: start; 
        }
        
        .card { 
            background: var(--card-bg); 
            padding: 30px 24px; 
            border-radius: 16px; 
            box-shadow: var(--shadow); 
            border: 1px solid var(--box-border);
            border-top: 4px solid var(--card-border); 
            display: flex; 
            flex-direction: column; 
            justify-content: space-between; 
            position: relative;
            opacity: 0;
            transform: translateY(15px);
            animation: cardFadeIn 0.5s ease-out forwards;
        }
        .card:nth-child(1) { animation-delay: 0.05s; }
        .card:nth-child(2) { animation-delay: 0.1s; }
        .card:nth-child(3) { animation-delay: 0.15s; }
        .card:nth-child(4) { animation-delay: 0.2s; }
        .card:nth-child(5) { animation-delay: 0.25s; }
        .card:nth-child(6) { animation-delay: 0.3s; }

        @keyframes cardFadeIn {
            to { opacity: 1; transform: translateY(0); }
        }

        .card:hover {
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08), 0 0 15px var(--glow-color); 
            border-color: var(--card-border);
            transform: var(--card-hover-transform);
        }
        .card.matching-glow {
            border-color: var(--status-ok) !important;
            box-shadow: 0 0 20px rgba(16, 185, 129, 0.2);
        }

        .card-tags { display: flex; gap: 6px; justify-content: center; margin-bottom: 12px; }
        .info-tag {
            font-size: 0.75rem; padding: 3px 10px; background: var(--btn-bg); color: var(--btn-text); border-radius: 6px; font-weight: 600; display: inline-flex; align-items: center; gap: 6px;
        }
        
        .card-header { text-align: center; margin-bottom: 20px; }
        .card i.main-icon { font-size: 2.4rem; color: var(--card-border); margin-bottom: 12px; } 
        .card h3 { font-size: 1.3rem; font-weight: 700; }
        
        .open-btn { 
            background: var(--btn-bg); color: var(--btn-text); padding: 14px 18px; border-radius: 10px; cursor: pointer; font-weight: 600; font-size: 0.95rem; display: flex; justify-content: space-between; align-items: center; border: 1px solid var(--box-border); width: 100%; margin-bottom: 12px; 
        }
        .open-btn:hover { background: var(--bg-color); border-color: var(--card-border); color: var(--card-border); }
        .open-btn.active { background: var(--badge-bg); color: var(--badge-color); border-color: var(--card-border); }
        .open-btn i.arrow-icon { transition: transform 0.3s; }
        .open-btn.active i.arrow-icon { transform: rotate(180deg); }
        
        /* 🚀 INNER DOCUMENT DYNAMIC SLIDE-UP ANIMATION FIXED */
        .docs-list { 
            display: none; 
            background: var(--box-bg); 
            padding: 18px; 
            margin-bottom: 15px; 
            border-radius: 12px; 
            border: 1px dashed var(--box-border); 
            text-align: left; 
            opacity: 0;
            transform: translateY(-10px);
            animation: slideDownMenu 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        
        @keyframes slideDownMenu {
            to { opacity: 1; transform: translateY(0); }
        }

        .docs-list.active { display: block !important; }
        .counter-badge { display: block; background: var(--badge-bg); color: var(--badge-color); padding: 6px 12px; font-size: 0.85rem; font-weight: 700; border-radius: 8px; margin-bottom: 12px; text-align: center; border: 1px solid var(--box-border); }

        .status-pill { display: inline-flex; align-items: center; gap: 6px; font-size: 0.75rem; font-weight: 700; color: white; background: var(--status-ok); padding: 2px 10px; border-radius: 50px; margin-bottom: 10px; }
        .status-pill::before { content: ''; width: 6px; height: 6px; background: white; border-radius: 50%; }
        
        .scrollable-docs-content { max-height: 250px; overflow-y: auto; padding-right: 8px; }
        .scrollable-docs-content::-webkit-scrollbar { width: 6px; }
        .scrollable-docs-content::-webkit-scrollbar-track { background: transparent; }
        .scrollable-docs-content::-webkit-scrollbar-thumb { background: var(--scrollbar-thumb); border-radius: 10px; }
            
        .docs-list ul { list-style: none; padding-left: 0; margin-bottom: 12px; }
        .docs-list ul li { display: flex; align-items: flex-start; gap: 10px; margin-bottom: 8px; cursor: pointer; font-size: 0.95rem; font-weight: 500; }
        .docs-list ul li input[type="checkbox"] { margin-top: 5px; cursor: pointer; accent-color: var(--card-border); }
        .docs-list ul li.checked-item { text-decoration: line-through; color: var(--status-ok) !important; opacity: 0.65; }
        
        .docs-list b { 
            display: block; margin-top: 12px; margin-bottom: 8px; color: var(--badge-color); font-size: 0.95rem; font-weight: 700; padding: 4px 8px; background: var(--badge-bg); border-radius: 6px; width: fit-content;
        }
        
        .action-buttons { display: flex; gap: 8px; margin-top: 12px; }
        .copy-btn, .share-btn, .help-btn { 
            background: transparent; border: 1px solid var(--box-border); color: var(--text-color); padding: 10px 14px; border-radius: 8px; font-size: 0.8rem; cursor: pointer; font-weight: 600; display: inline-flex; align-items: center; gap: 6px; width: 100%; justify-content: center; text-decoration: none;
        }
        .copy-btn:hover { background: var(--card-border); border-color: var(--card-border); color: white; }
        .share-btn { border-color: #25D366; color: #25D366; }
        .share-btn:hover { background: #25D366; color: white; border-color: #25D366; }
        .help-btn { border-color: #f59e0b; color: #d97706; margin-top: 10px; background: rgba(245, 158, 11, 0.03); }
        
        .apply-btn { 
            display: block; text-align: center; padding: 14px; background: var(--badge-bg); color: var(--badge-color); text-decoration: none; border-radius: 50px; font-weight: 700; font-size: 0.95rem; margin-top: 8px; border: 1px solid transparent; box-shadow: 0 4px 12px rgba(217, 119, 6, 0.1);
        }
        .card:hover .apply-btn { background: var(--card-border); color: white; box-shadow: 0 6px 16px var(--glow-color); }
        
        .contact { background: var(--card-bg); max-width: 550px; width: 90%; margin: 40px auto 20px auto; padding: 30px 24px; border-radius: 16px; box-shadow: var(--shadow); text-align: center; border: 1px solid var(--box-border); }
        .contact h2 { color: var(--text-color); font-size: 1.4rem; font-weight: 700; margin-bottom: 18px; }
        .contact p { margin: 14px 0; font-size: 1rem; font-weight: 600; display: flex; align-items: center; justify-content: center; gap: 10px; }
        .contact p i { font-size: 1.1rem; color: var(--card-border); width: 20px; }
        .contact a { color: var(--card-border); text-decoration: none; font-weight: 600; }
        
        .button-container { display: flex; justify-content: center; gap: 15px; width: 90%; max-width: 450px; margin: 10px auto 40px auto; }
        .whatsapp, .call-float { flex: 1; text-align: center; padding: 14px 20px; border-radius: 50px; text-decoration: none; font-weight: 700; box-shadow: 0 4px 14px rgba(0,0,0,0.1); display: flex; align-items: center; justify-content: center; gap: 8px; font-size: 1rem; color: white; }
        .whatsapp { background: #25D366; box-shadow: 0 4px 14px rgba(37, 211, 102, 0.2); }
        .whatsapp:hover { background: #22c55e; transform: translateY(-3px); }
        .call-float { background: var(--card-border); box-shadow: 0 4px 14px rgba(217, 119, 6, 0.2); }
        .call-float:hover { transform: translateY(-3px); }

        .toast { position: fixed; bottom: 100px; left: 50%; transform: translateX(-50%) translateY(100px); background: #0f172a; color: #ffffff; padding: 12px 28px; border-radius: 50px; font-weight: 600; font-size: 0.95rem; box-shadow: 0 10px 25px rgba(0,0,0,0.2); pointer-events: none; opacity: 0; z-index: 9999; transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275), opacity 0.3s; border: 1px solid #334155; }
        .toast.show { transform: translateX(-50%) translateY(0); opacity: 1; }

        .back-to-top { position: fixed; bottom: 95px; right: 25px; background: var(--card-border); color: white; border: none; width: 48px; height: 48px; border-radius: 50%; cursor: pointer; box-shadow: 0 4px 12px rgba(0,0,0,0.15); display: none; align-items: center; justify-content: center; font-size: 1.2rem; z-index: 1000; }
        footer { background: #0f172a; color: #94a3b8; text-align: center; padding: 25px 20px; font-size: 0.9rem; margin-top: auto; border-top: 1px solid var(--box-border); }

        /* 🚀 POPUP MODALS GRAPHIC ANIMATIONS CODING DEFINED EXPLICITLY */
        .modal-overlay { 
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; 
            background: var(--modal-overlay); backdrop-filter: blur(6px); 
            display: flex; align-items: center; justify-content: center; 
            opacity: 0; pointer-events: none; transition: opacity 0.3s cubic-bezier(0.4, 0, 0.2, 1); z-index: 5000; 
        }
        .modal-overlay.active { opacity: 1; pointer-events: auto; }
        
        .modal-box { 
            background: var(--card-bg); color: var(--text-color); padding: 30px; border-radius: 16px; 
            width: 90%; max-width: 460px; box-shadow: var(--shadow); position: relative; 
            border: 1px solid var(--box-border);
            transform: scale(0.85) translateY(20px);
            opacity: 0;
            transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1), opacity 0.3s ease;
        }
        .modal-overlay.active .modal-box { 
            transform: scale(1) translateY(0); 
            opacity: 1;
        }
        
        .modal-overlay.active .form-group, 
        .modal-overlay.active .submit-btn {
            animation: formFieldSlideUp 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
            opacity: 0;
        }
        
        .modal-overlay.active .form-group:nth-child(2) { animation-delay: 0.1s; } 
        .modal-overlay.active .form-group:nth-child(3) { animation-delay: 0.2s; } 
        .modal-overlay.active .submit-btn { animation-delay: 0.3s; } 

        @keyframes formFieldSlideUp {
            from { opacity: 0; transform: translateY(25px) scale(0.95); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }

        .modal-close { position: absolute; top: 20px; right: 20px; background: var(--btn-bg); border: none; color: var(--btn-text); width: 34px; height: 34px; border-radius: 50%; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 1.1rem; }
        .modal-close:hover { background: #ef4444; color: white; }
        .modal-box h3 { margin-bottom: 20px; color: var(--text-color); font-weight: 800; text-align: center; font-size: 1.4rem; }
        .form-group { margin-bottom: 18px; text-align: left; }
        .form-group label { display: block; font-weight: 700; margin-bottom: 6px; font-size: 0.9rem; color: var(--text-color); }
        .form-group input, .form-group select { width: 100%; padding: 12px; border-radius: 8px; border: 2px solid var(--box-border); background: var(--box-bg); color: var(--text-color); outline: none; font-size: 0.95rem; font-weight: 500; }
        .form-group input:focus, .form-group select:focus { border-color: var(--card-border); }
        
        .submit-btn { 
            width: 100%; padding: 14px; border: none; border-radius: 50px; 
            background: #25D366; color: white; font-weight: 800; font-size: 1.05rem; 
            cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 8px; 
            box-shadow: 0 4px 12px rgba(37, 211, 102, 0.2); 
            transition: all 0.2s ease;
        }
        .submit-btn:hover { background: #22c55e; transform: scale(1.02); box-shadow: 0 6px 15px rgba(37, 211, 102, 0.35); }
        
        .rating-stars-container { display: flex; gap: 10px; justify-content: center; margin: 15px 0; font-size: 1.8rem; color: #cbd5e1; }
        .rating-stars-container i { cursor: pointer; transition: color 0.2s; }
        .rating-stars-container i.selected-star { color: #f59e0b; }
    </style>
</head>
<body>

  <header>
      <h1 data-lang-mr="PK Digital Seva Portal" data-lang-en="PK Digital Seva Portal">PK Digital Seva Portal</h1>
      <p data-lang-mr="विद्यार्थी व नागरिकांसाठी ऑनलाईन सेवा केंद्र" data-lang-en="Online Service Center for Students & Citizens">विद्यार्थी व नागरिकांसाठी ऑनलाईन सेवा केंद्र</p>
      
      <div class="right-actions-container">
          <button class="lang-btn" onclick="toggleLanguage(event)">
              <i class="fa-solid fa-language"></i> <span id="langBtnText">EN</span>
          </button>
          
          <button class="three-dots" onclick="toggleMenu(event)">
              <i class="fa-solid fa-ellipsis-vertical"></i>
          </button>
          <div id="myDropdown" class="dropdown-menu">
              <button class="menu-item" onclick="toggleTheme(event)">
                  <i id="theme-icon" class="fa-solid fa-moon"></i> <span id="theme-text" data-lang-mr="डार्क मोड" data-lang-en="Dark Mode">डार्क मोड</span>
              </button>
              <button class="menu-item" onclick="toggleDesktopView(event)">
                  <i id="view-icon" class="fa-solid fa-desktop"></i> <span id="view-text" data-lang-mr="डेस्कटॉप व्ह्यू" data-lang-en="Desktop View">डेस्कटॉप व्ह्यू</span>
              </button>
              <button class="menu-item" onclick="openModal(event)">
                  <i class="fa-solid fa-plus"></i> <span data-lang-mr="अधिक सेवा" data-lang-en="More Services">अधिक सेवा</span>
              </button>
              <button class="menu-item" onclick="openFeedbackModal(event)">
                  <i class="fa-solid fa-star"></i> <span data-lang-mr="फीडबॅक द्या" data-lang-en="Give Feedback">फीडबॅक द्या</span>
              </button>
          </div>
      </div>
  </header>

  <div class="notice-board">
      <span class="notice-badge" data-lang-mr="नवीन अपडेट" data-lang-en="New Update">नवीन अपडेट</span>
      <marquee id="noticeText" scrollamount="5" onmouseover="this.stop();" onmouseout="this.start();" 
               data-lang-mr="🔥 ITI Admission ऑनलाईन नोंदणी सुरू! फॉर्म भरताना स्वतःचाच मोबाईल नंबर आणि ईमेल आयडी वापरणे बंधनकारक आहे." 
               data-lang-en="🔥 ITI Admission online registration is live! It is mandatory to use your own mobile number and email ID.">
          🔥 ITI Admission ऑनलाईन नोंदणी सुरू! फॉर्म भरताना स्वतःचाच मोबाईल नंबर आणि ईमेल आयडी वापरणे बंधनकारक आहे.
      </marquee>
  </div>

  <div id="welcome-screen">
    <h3>PK Digital Seva Portal</h3>
  </div>

  <div class="hero">
      <h2 data-lang-mr="पोर्टलवर आपले स्वागत आहे" data-lang-en="Welcome to the Portal">पोर्टलवर आपले स्वागत आहे</h2>
      <p data-lang-mr="सर्व शासकीय आणि शैक्षणिक ऑनलाईन फॉर्म अचूक दरात भरून मिळतील." data-lang-en="Get all government and academic online forms filled at accurate rates.">सर्व शासकीय आणि शैक्षणिक ऑनलाईन फॉर्म अचूक दरात भरून मिळतील.</p>
  </div>

  <div class="trending-alert-card">
      <div class="trending-info">
          <i class="fa-solid fa-fire-flame-simple"></i>
          <div>
              <h4 data-lang-mr="MHT-CET फॉर्म फिलिंग सेवा सुरू!" data-lang-en="MHT-CET Form Filling Live!">MHT-CET फॉर्म फिलिंग सेवा सुरू!</h4>
              <p data-lang-mr="इंजिनिअरिंग, फार्मसी आणि कृषी प्रवेश परीक्षांचे ऑनलाईन फॉर्म अचूक दरात भरून मिळतील." data-lang-en="Get Engineering, Pharmacy & Agri entrance exam forms filled with 100% accuracy.">इंजिनिअरिंग, फार्मसी आणि कृषी प्रवेश परीक्षांचे ऑनलाईन फॉर्म अचूक दरात भरून मिळतील.</p>
          </div>
      </div>
      <a href="#" onclick="openModal(event)" class="trending-btn">
          <span data-lang-mr="आत्ताच अर्ज करा" data-lang-en="Request Form">आत्ताच अर्ज करा</span> <i class="fa-solid fa-arrow-right"></i>
      </a>
  </div>

  <div class="search-container">
      <i class="fa-solid fa-magnifying-glass"></i>
      <input type="text" id="searchService" onkeyup="searchServices()" placeholder="ऑनलाईन सेवा शोधा (उदा. ITI, SSC, Railway)..." data-placeholder-mr="ऑनलाईन सेवा शोधा (उदा. ITI, SSC, Railway)..." data-placeholder-en="Search online services (e.g. ITI, SSC, Railway)...">
      <div id="searchCounterText" class="search-results-count"></div>
  </div>

  <div class="trust-container">
      <div class="trust-badge">
          <i class="fa-solid fa-circle-check"></i>
          <div>
              <h4 data-lang-mr="१००% अचूक काम" data-lang-en="100% Accurate Work">१००% अचूक काम</h4>
              <p data-lang-mr="फॉर्मची पडताळणी गॅरंटी" data-lang-en="Verified Form Filling">फॉर्मची पडताळणी गॅरंटी</p>
          </div>
      </div>
      <div class="trust-badge">
          <i class="fa-solid fa-shield-halved"></i>
          <div>
              <h4 data-lang-mr="नवीन नियमावली २०२६" data-lang-en="Latest 2026 Rules">नवीन नियमावली २०२६</h4>
              <p data-lang-mr="अद्ययावत कागदपत्रे यादी" data-lang-en="Updated Document Lists">अद्ययावत कागदपत्रे यादी</p>
          </div>
      </div>
      <div class="trust-badge">
          <i class="fa-solid fa-bolt"></i>
          <div>
              <h4 data-lang-mr="फास्ट डिजिटल सपोर्ट" data-lang-en="Fast Digital Support">Fast Digital Support</h4>
              <p data-lang-mr="थेट व्हॉट्सॲपवर संपर्क" data-lang-en="Direct WhatsApp Help">थेट व्हॉट्सॲपवर संपर्क</p>
          </div>
      </div>
  </div>

  <div class="services" id="servicesContainer">
      <div class="card" data-card-id="iti">
          <div class="card-tags">
              <span class="info-tag"><i class="fa-solid fa-clock"></i> <span data-lang-mr="प्रवेश सुरू" data-lang-en="Admission Open">प्रवेश सुरू</span></span>
              <span class="info-tag"><i class="fa-solid fa-graduation-cap"></i> <span data-lang-mr="शैक्षणिक" data-lang-en="Academic">शैक्षणिक</span></span>
          </div>
          <div class="card-header">
              <i class="fa-solid fa-book-open main-icon"></i>
              <h3 data-lang-mr="१) ITI प्रवेश (ITI Admission)" data-lang-en="1) ITI Admission">१) ITI प्रवेश (ITI Admission)</h3>
            </div>
          <button class="open-btn" onclick="toggleBox('iti-box', this, event)">
              <span data-lang-mr="आवश्यक कागदपत्रे पहा" data-lang-en="View Required Documents">आवश्यक कागदपत्रे पहा</span>
              <i class="fa-solid fa-chevron-down arrow-icon"></i>
          </button>
          <div id="iti-box" class="docs-list" onclick="event.stopPropagation()">
              <div class="status-pill" data-lang-mr="ऑनलाईन नोंदणी सुरू आहे" data-lang-en="Online Registration Live">ऑनलाईन नोंदणी सुरू आहे</div>
              <span class="counter-badge" id="iti-counter" data-prefix-mr="प्रगती: " data-prefix-en="Progress: " data-suffix-mr=" रेडी" data-suffix-en=" Ready">प्रगती: ०/१७ रेडी</span>
              <div class="scrollable-docs-content" id="iti-text">
                  <b data-lang-mr="OBC / NT / VJNT / SBC साठी:" data-lang-en="For OBC / NT / VJNT / SBC:">OBC / NT / VJNT / SBC साठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जात प्रमाणपत्र (Caste Certificate)" data-lang-en="Caste Certificate">जात प्रमाणपत्र (Caste Certificate)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="वैध नॉन-क्रीमी लेयर दाखला" data-lang-en="Valid Non Creamy Layer">वैध-नॉन क्रीमी लेयर दाखला</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड (मोबाईल लिंकसह)" data-lang-en="Aadhaar Card">आधार कार्ड (मोबाईल लिंकसह)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र" data-lang-en="Nationality & Domicile Certificate">राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी गुणपत्रिका व मूळ बोर्ड प्रमाणपत्र" data-lang-en="10th Marksheet & Board Certificate">१० वी गुणपत्रिका व मूळ बोर्ड प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="८ वी / ९ वी गुणपत्रिका (लागू असल्यास)" data-lang-en="8th / 9th Marksheet (If applicable)">८ वी / ९ वी गुणपत्रिका (लागू असल्यास)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="शाळा सोडल्याचा दाखला (LC)" data-lang-en="Leaving Certificate - LC">शाळा सोडल्याचा दाखला (LC)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="तहसीलदार उत्पन्नाचा दाखला" data-lang-en="Income Certificate by Tahsildar">तहसीलदार उत्पन्नाचा दाखला</span></li>
                </ul>
                <b data-lang-mr="SC / ST साठी:" data-lang-en="For SC / ST:">SC / ST साठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जात प्रमाणपत्र (Caste Certificate)" data-lang-en="Caste Certificate">जात प्रमाणपत्र (Caste Certificate)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड" data-lang-en="Aadhaar Card">आधार कार्ड</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र" data-lang-en="Nationality & Domicile Certificate">राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी गुणपत्रिका" data-lang-en="10th Marksheet">१० वी गुणपत्रिका</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="शाळा सोडल्याचा दाखला (LC)" data-lang-en="Leaving Certificate - LC">शाळा सोडल्याचा दाखला (LC)</span></li>
                </ul>
                <b data-lang-mr="Open - EWS साठी:" data-lang-en="For Open - EWS:">Open - EWS साठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="EWS पात्रता प्रमाणपत्र" data-lang-en="EWS Certificate">EWS पात्रता प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड" data-lang-en="Aadhaar Card">आधार कार्ड</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र" data-lang-en="Nationality & Domicile Certificate">राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी गुणपत्रिका" data-lang-en="10th Marksheet">१० वी गुणपत्रिका</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="शाळा सोडल्याचा दाखला (LC)" data-lang-en="Leaving Certificate - LC">शाळा सोडल्याचा दाखला (LC)</span></li>
                </ul>
              </div>
              <div class="action-buttons">
                  <button class="copy-btn" onclick="copyDocs('iti-text', this)"><i class="fa-solid fa-copy"></i> <span data-lang-mr="कॉपी" data-lang-en="Copy">कॉपी</span></button>
                  <button class="share-btn" onclick="shareList('१) ITI प्रवेश', 'iti-text')"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="शेअर" data-lang-en="Share">शेअर</span></button>
              </div>
          </div>
          <button onclick="whatsapp://('१) ITI प्रवेश', 'iti-box')" class="apply-btn" data-lang-mr="अर्ज करा" data-lang-en="Apply Now">अर्ज करा</button>
      </div>

      <div class="card" data-card-id="scholar">
          <div class="card-tags">
              <span class="info-tag"><i class="fa-solid fa-clock"></i> <span data-lang-mr="मुदत सुरू" data-lang-en="Timeline Active">मुदत सुरू</span></span>
              <span class="info-tag"><i class="fa-solid fa-bolt"></i> <span data-lang-mr="डायरेक्ट बेनिफिट" data-lang-en="Direct Benefit">डायरेक्ट बेनिफिट</span></span>
          </div>
          <div class="card-header">
              <i class="fa-solid fa-graduation-cap main-icon"></i>
              <h3 data-lang-mr="२) शिष्यवृत्ती (Scholarship)" data-lang-en="2) Scholarship">२) शिष्यवृत्ती (Scholarship)</h3>
          </div>
          <button class="open-btn" onclick="toggleBox('scholar-box', this, event)">
              <span data-lang-mr="आवश्यक कागदपत्रे पहा" data-lang-en="View Required Documents">आवश्यक कागदपत्रे पहा</span>
              <i class="fa-solid fa-chevron-down arrow-icon"></i>
          </button>
          <div id="scholar-box" class="docs-list" onclick="event.stopPropagation()">
              <div class="status-pill" data-lang-mr="MahaDBT पोर्टल अर्ज सुरू" data-lang-en="MahaDBT Applications Live">MahaDBT पोर्टल अर्ज सुरू</div>
              <span class="counter-badge" id="scholar-counter" data-prefix-mr="प्रगती: " data-prefix-en="Progress: " data-suffix-mr=" रेडी" data-suffix-en=" Ready">प्रगती: ०/२१ रेडी</span>
              <div class="scrollable-docs-content" id="scholar-text">
                  <b data-lang-mr="OBC / NT / VJNT / SBC साठी:" data-lang-en="For OBC / NT / VJNT / SBC:">OBC / NT / VJNT / SBC साठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जात प्रमाणपत्र (Caste Certificate)" data-lang-en="Caste Certificate">जात प्रमाणपत्र (Caste Certificate)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="वैध नान-क्रीमी लेयर दाखला" data-lang-en="Non Creamy Layer">वैध नॉन-क्रीमी लेयर दाखला</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड (बँक लिंक आणि NPCI मॅपिंगसह)" data-lang-en="Aadhaar Card (NPCI Linked)">आधार कार्ड (बँक लिंक आणि NPCI मॅपिंगसह)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="डोमिसाईल रहिवासी प्रमाणपत्र" data-lang-en="Domicile Certificate">डोमिसाईल रहिवासी प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी व १२ वी गुणपत्रिका (मागील सर्व उत्तीर्ण गुणपत्रिका)" data-lang-en="10th & 12th Marksheets">१० वी व १२ वी गुणपत्रिका (मागील सर्व उत्तीर्ण गुणपत्रिका)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="कॉलेज चालू वर्षाची फी पावती व बोनाफाईड" data-lang-en="College Fee Receipt & Bonafide">कॉलेज चालू वर्षाची फी पावती व बोनाफाईड</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="तहसीलदार दाखला (उत्पन्न मर्यादा ८ लाखांच्या आत)" data-lang-en="Income Certificate by Tahsildar">तहसीलदार दाखला (उत्पन्न मर्यादा ८ लाखांच्या आत)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="रेशन कार्ड (Ration Card - डिजिटल सहीचे)" data-lang-en="Ration Card">रेशन कार्ड (Ration Card - डिजिटल सहीचे)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="हॉस्टेल प्रमाणपत्र (लागू असल्यास)" data-lang-en="Hostel Certificate (If applicable)">हॉस्टेल प्रमाणपत्र (लागू असल्यास)</span></li>
                </ul>
                <b data-lang-mr="SC / ST साठी:" data-lang-en="For SC / ST:">SC / ST साठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जात प्रमाणपत्र" data-lang-en="Caste Certificate">जात प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार CARD (NPCI मॅपिंग बँक पासबुक)" data-lang-en="Aadhaar Card">आधार CARD (NPCI मॅपिंग बँक पासबुक)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी / १२ वी गुणपत्रिका" data-lang-en="10th / 12th Marksheet">१० वी / १२ वी गुणपत्रिका</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="उत्पन्नाचा दाखला (नियम २०२६ प्रमाणे)" data-lang-en="Income Certificate">उत्पन्नाचा दाखला (नियम २०२६ प्रमाणे)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="रेशन कार्ड आणि फी पावती" data-lang-en="Ration Card & Fee Receipt">रेशन कार्ड आणि फी पावती</span></li>
                </ul>
                <b data-lang-mr="Open - EWS (राजर्षी शाहू महाराज योजना) साठी:" data-lang-en="For Open - EWS:">Open - EWS (राजर्षी शाहू महाराज योजना) साठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="EWS किंवा अल्पभूधारक प्रमाणपत्र" data-lang-en="EWS Certificate">EWS किंवा अल्पभूधारक प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="तहसीलदार उत्पन्नाचा दाखला (८ लाखांच्या आत)" data-lang-en="Income Certificate">तहसीलदार उत्पन्नाचा दाखला (८ लाखांच्या आत)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड आणि रहिवासी दाखला" data-lang-en="Aadhaar Card & Domicile">आधार कार्ड आणि रहिवासी दाखला</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="रेशन कार्ड (पालकांच्या नावावर नाव असावे)" data-lang-en="Ration Card">रेशन कार्ड (पालकांच्या नावावर नाव असावे)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="मागील वर्षाची उत्तीर्ण गुणपत्रिका" data-lang-en="Previous Year Marksheet">मागील वर्षाची उत्तीर्ण गुणपत्रिका</span></li>
                </ul>
              </div>
              <div class="action-buttons">
                  <button class="copy-btn" onclick="copyDocs('scholar-text', this)"><i class="fa-solid fa-copy"></i> <span data-lang-mr="कॉपी" data-lang-en="Copy">कॉपी</span></button>
                  <button class="share-btn" onclick="shareList('२) शिष्यवृत्ती', 'scholar-text')"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="शेअर" data-lang-en="Share">शेअर</span></button>
              </div>
          </div>
          <button onclick="applyViaWhatsApp('२) शिष्यवृत्ती', 'scholar-box')" class="apply-btn" data-lang-mr="अर्ज करा" data-lang-en="Apply Now">अर्ज करा</button>
      </div>

      <div class="card" data-card-id="swadhar">
          <div class="card-tags">
              <span class="info-tag"><i class="fa-solid fa-wallet"></i> <span data-lang-mr="समाज कल्याण" data-lang-en="Social Welfare">समाज कल्याण</span></span>
              <span class="info-tag"><i class="fa-solid fa-building"></i> <span data-lang-mr="हॉस्टेल भत्ता" data-lang-en="Hostel Allowance">हॉस्टेल भत्ता</span></span>
          </div>
          <div class="card-header">
              <i class="fa-solid fa-house-user main-icon"></i>
              <h3 data-lang-mr="३) स्वाधार योजना (Swadhar Yojana)" data-lang-en="3) Swadhar Yojana">३) स्वाधार योजना (Swadhar Yojana)</h3>
          </div>
          <button class="open-btn" onclick="toggleBox('swadhar-box', this, event)">
              <span data-lang-mr="आवश्यक कागदपत्रे पहा" data-lang-en="View Required Documents">आवश्यक कागदपत्रे पहा</span>
              <i class="fa-solid fa-chevron-down arrow-icon"></i>
          </button>
          <div id="swadhar-box" class="docs-list" onclick="event.stopPropagation()">
              <div class="status-pill" data-lang-mr="नवीन कागदपत्र नियम लागू" data-lang-en="New Document Rules Applied">नवीन कागदपत्र नियम लागू</div>
              <span class="counter-badge" id="swadhar-counter" data-prefix-mr="प्रगती: " data-prefix-en="Progress: " data-suffix-mr=" रेडी" data-suffix-en=" Ready">प्रगती: ०/९ रेडी</span>
              <div class="scrollable-docs-content" id="swadhar-text">
                  <b data-lang-mr="आवश्यक कागदपत्रे:" data-lang-en="Required Documents:">आवश्यक कागदपत्रे:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जात प्रमाणपत्र (Caste Certificate)" data-lang-en="Caste Certificate">जात प्रमाणपत्र (Caste Certificate)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड" data-lang-en="Aadhaar Card">आधार कार्ड</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र (Domicile)" data-lang-en="Nationality & Domicile">राष्ट्रीयत्व आणि रहिवासी प्रमाणपत्र (Domicile)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी व १२ वी गुणपत्रिका (६०% गुणांची अट आवश्यक)" data-lang-en="10th & 12th Marksheets">१० वी व १२ वी गुणपत्रिका (६०% गुणांची अट आवश्यक)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="कॉलेज प्रवेश बोनाफाईड प्रमाणपत्र व मूळ फी पावती" data-lang-en="College Bonafide & Fee Receipt">कॉलेज प्रवेश बोनाफाईड प्रमाणपत्र व मूळ फी पावती</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="शाळा / कॉलेज सोडल्याचा दाखला (LC)" data-lang-en="Leaving Certificate - LC">शाळा / कॉलेज सोडल्याचा दाखला (LC)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="तहसीलदार उत्पन्नाचा दाखला (२.५ लाखांपेक्षा कमी)" data-lang-en="Income Certificate (< 2.5 Lakhs)">तहसीलदार उत्पन्नाचा दाखला (२.५ लाखांपेक्षा कमी)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="राष्ट्रीयकृत बँक पासबुक (Aadhaar Seeded)" data-lang-en="Bank Passbook">राष्ट्रीयकृत बँक पासबुक (Aadhaar Seeded)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="अधिकृत हॉस्टेल किंवा नोंदणीकृत भाडे करारपत्र (Rent Agreement)" data-lang-en="Hostel or Rent Agreement">अधिकृत हॉस्टेल किंवा नोंदणीकृत भाडे करारपत्र (Rent Agreement)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="गॅप प्रमाणपत्र (Gap Certificate - लागू असल्यास)" data-lang-en="Gap Certificate (If applicable)">गॅप प्रमाणपत्र (Gap Certificate - लागू असल्यास)</span></li>
                </ul>
              </div>
              <div class="action-buttons">
                  <button class="copy-btn" onclick="copyDocs('swadhar-text', this)"><i class="fa-solid fa-copy"></i> <span data-lang-mr="कॉपी" data-lang-en="Copy">कॉपी</span></button>
                  <button class="share-btn" onclick="shareList('३) स्वाधार योजना', 'swadhar-text')"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="शेअर" data-lang-en="Share">शेअर</span></button>
              </div>
          </div>
          <button onclick="applyViaWhatsApp('३) स्वाधार योजना', 'swadhar-box')" class="apply-btn" data-lang-mr="अर्ज करा" data-lang-en="Apply Now">अर्ज करा</button>
      </div>

      <div class="card" data-card-id="railway">
          <div class="card-tags">
              <span class="info-tag"><i class="fa-solid fa-train"></i> <span data-lang-mr="रेल्वे जॉब्स" data-lang-en="Railway Jobs">रेल्वे जॉब्स</span></span>
              <span class="info-tag"><i class="fa-solid fa-briefcase"></i> <span data-lang-mr="सरकारी नोकरी" data-lang-en="Govt Job">सरकारी नोकरी</span></span>
          </div>
          <div class="card-header">
              <i class="fa-solid fa-train main-icon"></i>
              <h3 data-lang-mr="४) रेल्वे भरती (Railway Recruitment)" data-lang-en="4) Railway Recruitment">४) रेल्वे भरती (Railway Recruitment)</h3>
          </div>
          <button class="open-btn" onclick="toggleBox('railway-box', this, event)">
              <span data-lang-mr="आवश्यक कागदपत्रे पहा" data-lang-en="View Required Documents">आवश्यक कागदपत्रे पहा</span>
              <i class="fa-solid fa-chevron-down arrow-icon"></i>
          </button>
          <div id="railway-box" class="docs-list" onclick="event.stopPropagation()">
              <div class="status-pill" data-lang-mr="नवीन जाहिरात प्रसिद्ध" data-lang-en="New Advertisement Released">नवीन जाहिरात प्रसिद्ध</div>
              <span class="counter-badge" id="railway-counter" data-prefix-mr="प्रगती: " data-prefix-en="Progress: " data-suffix-mr=" रेडी" data-suffix-en=" Ready">प्रगती: ०/८ रेडी</span>
              <div class="scrollable-docs-content" id="railway-text">
                  <b data-lang-mr="सर्वसाधारण कागदपत्रे:" data-lang-en="General Documents:">सर्वसाधारण कागदपत्रे:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड (स्पष्ट जन्मतारीख असलेले)" data-lang-en="Aadhaar Card">आधार कार्ड (स्पष्ट जन्मतारीख असलेले)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी गुणपत्रिका आणि मूळ बोर्ड प्रमाणपत्र" data-lang-en="10th Marksheet & Certificate">१० वी गुणपत्रिका आणि मूळ बोर्ड प्रमाणपत्र</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="ITI सर्व सेमिस्टर गुणपत्रिका व राष्ट्रीय व्यवसाय प्रमाणपत्र (NTC)" data-lang-en="ITI Marksheet & NTC Certificate">ITI सर्व सेमिस्टर गुणपत्रिका व राष्ट्रीय व्यवसाय प्रमाणपत्र (NTC)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="पासपोर्ट आकाराचा नवीन फोटो (White Background)" data-lang-en="Passport Size Photo">पासपोर्ट आकाराचा नवीन फोटो (White Background)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="उमेदवाराची सही (काळ्या किंवा निळ्या शाईमध्ये)" data-lang-en="Signature">उमेदवाराची सही (काळ्या किंवा निळ्या शाईमध्ये)</span></li>
                </ul>
                <b data-lang-mr="आरक्षित वर्गासाठी (Central Format):" data-lang-en="For Reserved Category:">आरक्षित वर्गासाठी (Central Format):</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="केंद्र शासनाच्या नमुन्यातील जात प्रमाणपत्र (Central Caste)" data-lang-en="Central Caste Certificate">केंद्र शासनाच्या नमुन्यातील जात प्रमाणपत्र (Central Caste)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="सेंट्रल नॉन-क्रीमी लेयर दाखला (OBC उमेदवारांसाठी)" data-lang-en="Central Non Creamy Layer">सेंट्रल नॉन-क्रीमी लेयर दाखला (OBC उमेदवारांसाठी)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="EWS प्रमाणपत्र (केंद्रीय नोकरीसाठी वैध)" data-lang-en="Central EWS Certificate">EWS प्रमाणपत्र (केंद्रीय नोकरीसाठी वैध)</span></li>
                </ul>
              </div>
              <div class="action-buttons">
                  <button class="copy-btn" onclick="copyDocs('railway-text', this)"><i class="fa-solid fa-copy"></i> <span data-lang-mr="कॉपी" data-lang-en="Copy">कॉपी</span></button>
                  <button class="share-btn" onclick="shareList('४) रेल्वे भरती', 'railway-text')"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="शेअर" data-lang-en="Share">शेअर</span></button>
              </div>
          </div>
          <button onclick="applyViaWhatsApp('४) रेल्वे भरती', 'railway-box')" class="apply-btn" data-lang-mr="अर्ज करा" data-lang-en="Apply Now">अर्ज करा</button>
      </div>

      <div class="card" data-card-id="ssc">
          <div class="card-tags">
              <span class="info-tag"><i class="fa-solid fa-shield-halved"></i> <span data-lang-mr="एसएससी" data-lang-en="SSC">एसएससी</span></span>
              <span class="info-tag"><i class="fa-solid fa-star"></i> <span data-lang-mr="लोकप्रिय" data-lang-en="Popular">लोकप्रिय</span></span>
          </div>
          <div class="card-header">
              <i class="fa-solid fa-building-columns main-icon"></i>
              <h3 data-lang-mr="५) एसएससी परीक्षा (SSC Examination)" data-lang-en="5) SSC Examination">५) एसएससी परीक्षा (SSC Examination)</h3>
          </div>
          <button class="open-btn" onclick="toggleBox('ssc-box', this, event)">
              <span data-lang-mr="आवश्यक कागदपत्रे पहा" data-lang-en="View Required Documents">आवश्यक कागदपत्रे पहा</span>
              <i class="fa-solid fa-chevron-down arrow-icon"></i>
          </button>
          <div id="ssc-box" class="docs-list" onclick="event.stopPropagation()">
              <div class="status-pill" data-lang-mr="लाईव्ह वेबकॅम फोटो आवश्यक" data-lang-en="Live Webcam Photo Required">लाईव्ह वेबकॅम फोटो आवश्यक</div>
              <span class="counter-badge" id="ssc-counter" data-prefix-mr="प्रगती: " data-prefix-en="Progress: " data-suffix-mr=" रेडी" data-suffix-en=" Ready">प्रगती: ०/६ रेडी</span>
              <div class="scrollable-docs-content" id="ssc-text">
                  <b data-lang-mr="आवश्यक कागदपत्रे:" data-lang-en="Required Documents:">आवश्यक कागदपत्रे:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड (लिंक मोबाईल नंबर सुरू असावा)" data-lang-en="Aadhaar Card">आधार कार्ड (लिंक मोबाईल नंबर सुरू असावा)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी गुणपत्रिका आणि रोल नंबर (One-Time Registration साठी)" data-lang-en="10th Marksheet & Roll Number">१० वी गुणपत्रिका आणि रोल नंबर (One-Time Registration साठी)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="उच्च शैक्षणिक पात्रता प्रमाणपत्र (१२ वी किंवा पदवी - लागू असल्यास)" data-lang-en="Highest Qualification Certificate">उच्च शैक्षणिक पात्रता प्रमाणपत्र (१२ वी किंवा पदवी - लागू असल्यास)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="लाईव्ह फोटो (ॲप्लिकेशनच्या वेळी वेबकॅमद्वारे चांगल्या प्रकाशात घेतला जाईल)" data-lang-en="Live Webcam Photo">लाईव्ह फोटो (ॲप्लिकेशनच्या वेळी वेबकॅमद्वारे चांगल्या प्रकाशात घेतला जाईल)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="स्वाक्षरी (Clear Signature - स्कॅन कॉपी)" data-lang-en="Signature">स्वाक्षरी (Clear Signature - स्कॅन कॉपी)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जात प्रमाणपत्र (आरक्षणाचा सवलतीचा लाभ घेण्यासाठी)" data-lang-en="Caste Certificate">जात प्रमाणपत्र (आरक्षणाचा सवलतीचा लाभ घेण्यासाठी)</span></li>
                </ul>
              </div>
              <div class="action-buttons">
                  <button class="copy-btn" onclick="copyDocs('ssc-text', this)"><i class="fa-solid fa-copy"></i> <span data-lang-mr="कॉपी" data-lang-en="Copy">कॉपी</span></button>
                  <button class="share-btn" onclick="shareList('५) एसएससी परीक्षा', 'ssc-text')"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="शेअर" data-lang-en="Share">शेअर</span></button>
              </div>
          </div>
          <button onclick="applyViaWhatsApp('५) एसएससी परीक्षा', 'ssc-box')" class="apply-btn" data-lang-mr="अर्ज करा" data-lang-en="Apply Now">अर्ज करा</button>
      </div>

      <div class="card" data-card-id="diploma">
          <div class="card-tags">
              <span class="info-tag"><i class="fa-solid fa-clock"></i> <span data-lang-mr="प्रवेश सुरू" data-lang-en="Admission Open">प्रवेश सुरू</span></span>
              <span class="info-tag"><i class="fa-solid fa-gears"></i> <span data-lang-mr="तांत्रिक" data-lang-en="Technical">तांत्रिक</span></span>
          </div>
          <div class="card-header">
              <i class="fa-solid fa-graduation-cap main-icon"></i>
              <h3 data-lang-mr="६) डिप्लोमा प्रवेश (Diploma Admission)" data-lang-en="6) Diploma Admission">६) डिप्लोमा प्रवेश (Diploma Admission)</h3>
          </div>
          <button class="open-btn" onclick="toggleBox('diploma-box', this, event)">
              <span data-lang-mr="आवश्यक कागदपत्रे पहा" data-lang-en="View Required Documents">आवश्यक कागदपत्रे पहा</span>
              <i class="fa-solid fa-chevron-down arrow-icon"></i>
          </button>
          <div id="diploma-box" class="docs-list" onclick="event.stopPropagation()">
              <div class="status-pill" data-lang-mr="ऑनलाईन कॅप राउंड नोंदणी सुरू" data-lang-en="Online CAP Round Live">ऑनलाईन कॅप राउंड नोंदणी सुरू</div>
              <span class="counter-badge" id="diploma-counter" data-prefix-mr="प्रगती: " data-prefix-en="Progress: " data-suffix-mr=" रेडी" data-suffix-en=" Ready">प्रगती: ०/१० रेडी</span>
              <div class="scrollable-docs-content" id="diploma-text">
                  <b data-lang-mr="सर्व प्रवर्गांसाठी आवश्यक कागदपत्रे:" data-lang-en="Mandatory for All Categories:">सर्व प्रवर्गांसाठी आवश्यक कागदपत्रे:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="१० वी मूळ गुणपत्रिका (10th Marksheet)" data-lang-en="10th Original Marksheet">१० वी मूळ गुणपत्रिका (10th Marksheet)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="शाळा सोडल्याचा मूळ दाखला (LC)" data-lang-en="Original Leaving Certificate">शाळा सोडल्याचा मूळ दाखला (LC)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="राष्ट्रीयत्व आणि रहिवासी दाखला (Domicile)" data-lang-en="Nationality & Domicile Certificate">राष्ट्रीयत्व आणि रहिवासी दाखला (Domicile)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="आधार कार्ड (स्पष्ट जन्मतारीख व मोबाईल लिंक असलेले)" data-lang-en="Aadhaar Card Linked to Mobile">आधार कार्ड (स्पष्ट जन्मतारीख व मोबाईल लिंक असलेले)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="पालकांचा चालू आर्थिक वर्षाचा तहसीलदार उत्पन्नाचा दाखला" data-lang-en="Income Certificate by Tahsildar">पालकांचा चालू आर्थिक वर्षाचा तहसीलदार उत्पन्नाचा दाखला</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="८ वी आणि ९ वी उत्तीर्ण गुणपत्रिका प्रमाणपत्र" data-lang-en="8th & 9th Passed Marksheets">८ वी आणि ९ वी उत्तीर्ण गुणपत्रिका प्रमाणपत्र</span></li>
                </ul>
                <b data-lang-mr="मागासवर्गीय उमेदवारांसाठी (OBC/NT/SBC/VJ):" data-lang-en="For Backward Categories (OBC/NT/SBC/VJ):">मागासवर्गीय उमेदवारांसाठी (OBC/NT/SBC/VJ):</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जातीचे प्रमाणपत्र (Caste Certificate)" data-lang-en="Caste Certificate">जातीचे प्रमाणपत्र (Caste Certificate)</span></li>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="चालू आर्थिक वर्षाचे वैध नॉन-क्रीमी लेयर प्रमाणपत्र" data-lang-en="Valid Non Creamy Layer">चालू आर्थिक वर्षाचे वैध NON-क्रीमी लेयर प्रमाणपत्र</span></li>
                </ul>
                <b data-lang-mr="SC / ST प्रवर्गासाठी:" data-lang-en="For SC / ST Categories:">SC / ST प्रवर्गासाठी:</b>
                <ul>
                    <li onclick="toggleCheck(this)"><input type="checkbox"> <span data-lang-mr="जातीचे प्रमाणपत्र (Caste Certificate)" data-lang-en="Caste Certificate">जातीचे प्रमाणपत्र (Caste Certificate)</span></li>
                </ul>
              </div>
              <div class="action-buttons">
                  <button class="copy-btn" onclick="copyDocs('diploma-text', this)"><i class="fa-solid fa-copy"></i> <span data-lang-mr="कॉपी" data-lang-en="Copy">कॉपी</span></button>
                  <button class="share-btn" onclick="shareList('६) डिप्लोमा प्रवेश', 'diploma-text')"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="शेअर" data-lang-en="Share">शेअर</span></button>
              </div>
          </div>
          <button onclick="applyViaWhatsApp('६) डिप्लोमा प्रवेश', 'diploma-box')" class="apply-btn" data-lang-mr="अर्ज करा" data-lang-en="Apply Now">अर्ज करा</button>
      </div>
  </div>

  <div class="contact">  
      <h2 data-lang-mr="संपर्क केंद्र (Helpdesk)" data-lang-en="Helpdesk Center">संपर्क केंद्र (Helpdesk)</h2>  
      <p><i class="fa-solid fa-location-dot"></i> <a href="https://maps.app.goo.gl/ijKgAUdTxMFEjLx99" target="_blank">Hingoli, Maharashtra</a></p>  
      <p><i class="fa-solid fa-phone"></i> <a href="tel:+917620691098">+91 7620691098</a> | <a href="tel:+919119533141">+91 9119533141</a></p>  
  </div>  

  <div class="button-container">  
      <a class="whatsapp" href="https://wa.me/917620691098" target="_blank">  
          <i class="fa-brands fa-whatsapp" style="font-size: 1.2rem;"></i> WhatsApp  
      </a>  
      <a class="call-float" href="tel:+917620691098">  
          <i class="fa-solid fa-phone"></i> <span data-lang-mr="कॉल करा" data-lang-en="Call Us">कॉल करा</span> 
      </a>  
  </div>  

  <div id="toastNotification" class="toast">यादी कॉपी झाली! ✅</div>

  <button id="backToTopBtn" class="back-to-top" onclick="scrollToTop()"><i class="fa-solid fa-arrow-up"></i></button>

  <div id="moreServicesModal" class="modal-overlay" onclick="closeModalOutside(event)">
      <div class="modal-box">
          <button class="modal-close" onclick="closeModal()"><i class="fa-solid fa-xmark"></i></button>
          <h3 data-lang-mr="नवीन सेवेसाठी विनंती करा" data-lang-en="Request New Service">नवीन सेवेसाठी विनंती करा</h3>
          <div class="form-group">
              <label data-lang-mr="तुमचे नाव:" data-lang-en="Your Name:">तुमचे नाव:</label>
              <input type="text" id="clientName" placeholder="नाव प्रविष्ट करा">
          </div>
          <div class="form-group">
              <label data-lang-mr="हवी असलेली सेवा:" data-lang-en="Required Service:">हवी असलेली सेवा:</label>
              <select id="requestedService">
                  <option value="MHT-CET Form" data-lang-mr="MHT-CET फॉर्म फिलिंग" data-lang-en="MHT-CET Form Filling">MHT-CET फॉर्म फिलिंग</option>
                  <option value="Pan Card" data-lang-mr="पॅन कार्ड (PAN Card)" data-lang-en="PAN Card Service">पॅन कार्ड (PAN Card)</option>
                  <option value="Income Certificate" data-lang-mr="उत्पन्नाचा दाखला" data-lang-en="Income Certificate">उत्पन्नाचा दाखला</option>
                  <option value="Other" data-lang-mr="इतर ऑनलाईन काम" data-lang-en="Other Online Work">इतर ऑनलाईन काम</option>
              </select>
          </div>
          <button class="submit-btn" onclick="submitServiceRequest()"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="व्हॉट्सॲपवर पाठवा" data-lang-en="Send to WhatsApp">व्हॉट्सॲपवर पाठवा</span></button>
      </div>
  </div>

  <div id="feedbackModal" class="modal-overlay" onclick="closeFeedbackModalOutside(event)">
      <div class="modal-box">
          <button class="modal-close" onclick="closeFeedbackModal()"><i class="fa-solid fa-xmark"></i></button>
          <h3 data-lang-mr="आपला अभिप्राय द्या" data-lang-en="Give Your Feedback">आपला अभिप्राय द्या</h3>
          <div class="form-group">
              <label data-lang-mr="तुमचे नाव:" data-lang-en="Your Name:">तुमचे नाव:</label>
              <input type="text" id="feedbackerName" placeholder="नाव लिहा">
          </div>
          <div class="form-group" style="text-align: center;">
              <label data-lang-mr="केंद्राला ❤ रेटिंग द्या:" data-lang-en="Rate Our Center:">केंद्राला रेटिंग द्या:</label>
              <div class="rating-stars-container">
                  <i class="fa-solid fa-star" onclick="rateStars(1)"></i>
                  <i class="fa-solid fa-star" onclick="rateStars(2)"></i>
                  <i class="fa-solid fa-star" onclick="rateStars(3)"></i>
                  <i class="fa-solid fa-star" onclick="rateStars(4)"></i>
                  <i class="fa-solid fa-star" onclick="rateStars(5)"></i>
              </div>
          </div>
          <div class="form-group">
              <label data-lang-mr="तुमचा संदेश (पर्यायी):" data-lang-en="Your Message (Optional):">तुमचा संदेश (पर्यायी):</label>
              <input type="text" id="feedbackMessage" placeholder="अनुभव कसा होता...">
          </div>
          <button class="submit-btn" onclick="submitFeedbackToWhatsApp()"><i class="fa-brands fa-whatsapp"></i> <span data-lang-mr="व्हॉट्सॲपवर अभिप्राय पाठवा" data-lang-en="Submit to WhatsApp">व्हॉट्सॲपवर रिव्ह्यू पाठवा</span></button>
      </div>
  </div>

  <footer>
      <p>© 2026 PK Digital Seva Portal. All Rights Reserved. Designed for High Performance.</p>
  </footer>

  <script>
      let isDesktopMode = false;
      let currentLang = 'mr'; 
      let selectedRating = 5; 

      function toggleLanguage(e) {
          if (e) e.stopPropagation();
          const langText = document.getElementById("langBtnText");
          
          if (currentLang === 'mr') {
              currentLang = 'en';
              langText.innerText = "मराठी";
              showToast("Switched to English!");
          } else {
              currentLang = 'mr';
              langText.innerText = "EN";
              showToast("मराठी भाषा निवडली! 🚩");
          }

          document.querySelectorAll('[data-lang-mr]').forEach(el => {
              el.innerText = el.getAttribute(`data-lang-${currentLang}`);
          });

          const marquee = document.getElementById("noticeText");
          if(marquee) {
              marquee.innerText = marquee.getAttribute(`data-lang-${currentLang}`);
          }

          const searchInput = document.getElementById("searchService");
          if (searchInput) {
              searchInput.placeholder = searchInput.getAttribute(`data-placeholder-${currentLang}`);
          }

          document.querySelectorAll('.card[data-card-id]').forEach(card => {
              updateCounter(card.getAttribute('data-card-id'));
          });
      }

      function toggleDesktopView(e) {
          if (e) e.stopPropagation();
          const viewport = document.getElementById("myViewport");
          const viewIcon = document.getElementById("view-icon");
          const viewText = document.getElementById("view-text");
          
          if (!isDesktopMode) {
              viewport.setAttribute("content", "width=1200, initial-scale=0.35, maximum-scale=2.0, user-scalable=yes");
              viewIcon.className = "fa-solid fa-mobile-screen-button";
              viewText.innerText = currentLang === 'mr' ? "मोबाईल व्ह्यू" : "Mobile View";
              isDesktopMode = true;
              showToast(currentLang === 'mr' ? "डेस्कटॉप व्ह्यू सुरू झाला! 🖥️" : "Desktop View Enabled! 🖥️");
          } else {
              viewport.setAttribute("content", "width=device-width, initial-scale=1.0");
              viewIcon.className = "fa-solid fa-desktop";
              viewText.innerText = currentLang === 'mr' ? "डेस्कटॉप व्ह्यू" : "Desktop View";
              isDesktopMode = false;
              showToast(currentLang === 'mr' ? "मोबाईल व्ह्यू सुरू झाला! 📱" : "Mobile View Enabled! 📱");
          }
          document.getElementById("myDropdown").classList.remove("show");
      }

      function showToast(message) {
          const toast = document.getElementById("toastNotification");
          toast.innerText = message;
          toast.classList.add("show");
          setTimeout(() => { toast.classList.remove("show"); }, 2000);
      }

      function toggleMenu(e) {
          e.stopPropagation();
          document.getElementById("myDropdown").classList.toggle("show");
      }

      window.onclick = function() {
          document.getElementById("myDropdown").classList.remove("show");
          document.querySelectorAll('.docs-list').forEach(list => list.classList.remove('active'));
          document.querySelectorAll('.open-btn').forEach(button => button.classList.remove('active'));
      }

      function toggleTheme(e) {
          if (e) e.stopPropagation();
          const body = document.body;
          const currentTheme = body.getAttribute("data-theme");
          const icon = document.getElementById("theme-icon");
          const text = document.getElementById("theme-text");
          
          if(currentTheme === "dark") {
              body.removeAttribute("data-theme");
              localStorage.setItem("theme", "light");
              icon.className = "fa-solid fa-moon";
              text.innerText = currentLang === 'mr' ? "डार्क मोड" : "Dark Mode";
          } else {
              body.setAttribute("data-theme", "dark");
              localStorage.setItem("theme", "dark");
              icon.className = "fa-solid fa-sun";
              text.innerText = currentLang === 'mr' ? "लाइट मोड" : "Light Mode";
          }
          document.getElementById("myDropdown").classList.remove("show");
      }

      function applySavedTheme() {
          if(localStorage.getItem("theme") === "dark") {
              document.body.setAttribute("data-theme", "dark");
              document.getElementById("theme-icon").className = "fa-solid fa-sun";
              document.getElementById("theme-text").innerText = "लाइट मोड";
          }
      }

      /* 🚀 RE-DEVELOPED AND BUG-FIXED BUTTON TOGGLE BOX FUNCTION WITH ANIMATION */
      function toggleBox(id, btn, e) {
          e.stopPropagation(); 
          const box = document.getElementById(id);
          const isCurrentlyActive = box.classList.contains("active");

          if (isCurrentlyActive) {
              box.classList.remove("active");
              btn.classList.remove("active");
          } else {
              document.querySelectorAll('.docs-list').forEach(list => list.classList.remove('active'));
              document.querySelectorAll('.open-btn').forEach(button => button.classList.remove('active'));
              box.classList.add("active");
              btn.classList.add("active");
              updateCounter(box.closest('.card').getAttribute('data-card-id'));
              
              setTimeout(() => {
                  box.closest('.card').scrollIntoView({ behavior: 'smooth', block: 'nearest' });
              }, 100);
          }
      }

      function toggleCheck(li) {
          const checkbox = li.querySelector('input[type="checkbox"]');
          if (checkbox) {
              checkbox.checked = !checkbox.checked;
              li.classList.toggle("checked-item");
              updateCounter(li.closest('.card').getAttribute('data-card-id'));
          }
      }

      document.querySelectorAll('.docs-list ul li input').forEach(input => {
          input.addEventListener('click', (e) => {
              e.stopPropagation();
              e.target.parentElement.classList.toggle("checked-item");
              updateCounter(e.target.closest('.card').getAttribute('data-card-id'));
          });
      });

      function updateCounter(cardId) {
          const card = document.querySelector(`[data-card-id="${cardId}"]`);
          if(!card) return;
          const total = card.querySelectorAll('input[type="checkbox"]').length;
          const checked = card.querySelectorAll('input[type="checkbox"]:checked').length;
          const counter = document.getElementById(`${cardId}-counter`);
          
          if(counter) {
              let prefix = counter.getAttribute(`data-prefix-${currentLang}`);
              let suffix = counter.getAttribute(`data-suffix-${currentLang}`);
              counter.innerText = `${prefix}${checked}/${total}${suffix}`;
          }
      }

      function applyViaWhatsApp(serviceName, boxId) {
          const box = document.getElementById(boxId);
          let checkedDocs = [];
          
          if (box) {
              box.querySelectorAll('ul li').forEach(li => {
                  const cb = li.querySelector('input[type="checkbox"]');
                  if (cb && cb.checked) {
                      const span = li.querySelector('span');
                      let txt = "";
                      if(span) {
                          txt = span.getAttribute(`data-lang-${currentLang}`) || span.innerText;
                      } else {
                          txt = li.innerText.trim();
                      }
                      checkedDocs.push(txt);
                  }
              });
          }

          let appliedService = currentLang === 'mr' ? serviceName : (document.querySelector(`[data-card-id="${boxId.split('-')[0]}"] h3`).getAttribute('data-lang-en'));
          let msg = currentLang === 'mr' ? `नमस्कार, मला *${appliedService}* चा फॉर्म भरायचा आहे.` : `Hello, I want to fill the form for *${appliedService}*.`;
          
          if (checkedDocs.length > 0) {
              msg += currentLang === 'mr' ? `\n\nमाझ्याकडे खालील आवश्यक कागदपत्रे उपलब्ध आहेत:\n` : `\n\nI have the following required documents ready:\n`;
              checkedDocs.forEach(doc => {
                  msg += `✅ ${doc}\n`;
              });
          }

          window.open(`https://wa.me/917620691098?text=${encodeURIComponent(msg)}`, '_blank');
      }

      window.onscroll = function() {
          const btn = document.getElementById("backToTopBtn");
          if (document.documentElement.scrollTop > 300) {
              btn.style.display = "flex";
          } else {
              btn.style.display = "none";
          }
      };

      function scrollToTop() {
          window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      function generateText(id) {
          const container = document.getElementById(id);
          let text = "";
          container.childNodes.forEach(node => {
              if (node.nodeName === "B") {
                  let bText = node.getAttribute(`data-lang-${currentLang}`) || node.innerText;
                  text += `\n*${bText}*\n`;
              } else if (node.nodeName === "UL") {
                  node.querySelectorAll('li').forEach(li => {
                      const isChecked = li.querySelector('input').checked ? "✅" : "❌";
                      const span = li.querySelector('span');
                      let liText = span ? (span.getAttribute(`data-lang-${currentLang}`) || span.innerText) : li.innerText;
                      text += `${isChecked} ${liText}\n`;
                  });
              }
          });
          return text.trim();
      }

      function copyDocs(id, buttonEl) {
          const text = generateText(id);
          navigator.clipboard.writeText(text).then(() => {
              const originalText = buttonEl.innerHTML;
              buttonEl.innerHTML = `<i class="fa-solid fa-check"></i> Copied!`;
              buttonEl.style.backgroundColor = "var(--status-ok)";
              buttonEl.style.color = "white";
              
              setTimeout(() => {
                  buttonEl.innerHTML = originalText;
                  buttonEl.style.backgroundColor = "transparent";
                  buttonEl.style.color = "var(--text-color)";
              }, 1500);
              
              showToast(currentLang === 'mr' ? "कागदपत्रांची यादी कॉपी झाली! 📋" : "Documents list copied! 📋");
          }).catch(err => console.error(err));
      }

      function shareList(serviceName, textId) {
          const textData = generateText(textId);
          let appliedService = currentLang === 'mr' ? serviceName : (document.querySelector(`[data-card-id="${textId.split('-')[0]}"] h3`).getAttribute('data-lang-en'));
          
          const title = currentLang === 'mr' ? `*📋 ${appliedService} साठी आवश्यक कागदपत्रे:*` : `*📋 Required Documents for ${appliedService}:*`;
          const footerTxt = currentLang === 'mr' ? `📍 *PK Digital Seva Center*\n📞 संपर्क: +917620691098` : `📍 *PK Digital Seva Center*\n📞 Contact: +917620691098`;
          
          const fullMessage = `${title}\n\n${textData}\n\n${footerTxt}`;
          window.open(`https://wa.me/?text=${encodeURIComponent(fullMessage)}`, '_blank');
      }

      function searchServices() {
          let input = document.getElementById('searchService').value.toLowerCase();
          let cards = document.getElementsByClassName('card');
          let counterText = document.getElementById('searchCounterText');
          let matchCount = 0;
          
          for (let i = 0; i < cards.length; i++) {
              let text = cards[i].innerText.toLowerCase();
              if (text.includes(input)) {
                  cards[i].style.display = "";
                  matchCount++;
                  cards[i].classList.toggle("matching-glow", input.length > 0);
              } else {
                  cards[i].style.display = "none";
                  cards[i].classList.remove("matching-glow");
              }
          }

          if (input.length > 0) {
              counterText.style.display = "block";
              if (matchCount > 0) {
                  counterText.innerText = currentLang === 'mr' ? `🔍 ${matchCount} ऑनलाईन सेवा सापडल्या.` : `🔍 ${matchCount} online services found.`;
                  counterText.style.color = "var(--status-ok)";
              } else {
                  counterText.innerText = currentLang === 'mr' ? `❌ एकही सेवा सापडली नाही. पुन्हा शोधा!` : `❌ No service found. Search again!`;
                  counterText.style.color = "#ef4444";
              }
          } else {
              counterText.style.display = "none";
          }
      }

      function openModal(e) { 
          if (e) e.stopPropagation();
          document.getElementById("moreServicesModal").classList.add("active"); 
          document.getElementById("myDropdown").classList.remove("show");
      }
      function closeModal() { document.getElementById("moreServicesModal").classList.remove("active"); }
      function closeModalOutside(e) { if(e.target.classList.contains('modal-overlay')) closeModal(); }

      function submitServiceRequest() {
          const name = document.getElementById("clientName").value || (currentLang === 'mr' ? "ग्राहक" : "Client");
          const service = document.getElementById("requestedService").value;
          
          let msg = currentLang === 'mr' 
              ? `नमस्कार, मी *${name}* बोलत आहे. मला आपल्या केंद्राकडून *${service}* या सेवेबद्दल माहिती हवी आहे / फॉर्म भरायचा आहे.`
              : `Hello, I am *${name}*. I need information / want to fill a form for *${service}* from your center.`;
              
          window.open(`https://wa.me/917620691098?text=${encodeURIComponent(msg)}`, '_blank');
          closeModal();
      }

      function openFeedbackModal(e) {
          if (e) e.stopPropagation();
          document.getElementById("feedbackModal").classList.add("active");
          document.getElementById("myDropdown").classList.remove("show");
          rateStars(5); 
      }
      function closeFeedbackModal() { document.getElementById("feedbackModal").classList.remove("active"); }
      function closeFeedbackModalOutside(e) { if(e.target.classList.contains('modal-overlay')) closeFeedbackModal(); }

      function rateStars(rating) {
          selectedRating = rating;
          const stars = document.querySelectorAll('.rating-stars-container i');
          stars.forEach((star, index) => {
              if (index < rating) {
                  star.classList.add('selected-star');
              } else {
                  star.classList.remove('selected-star');
              }
          });
      }

      function submitFeedbackToWhatsApp() {
          const name = document.getElementById("feedbackerName").value || (currentLang === 'mr' ? "ग्राहक" : "Client");
          const msg = document.getElementById("feedbackMessage").value || (currentLang === 'mr' ? "खूप छान सेवा मिळाली!" : "Excellent service!");
          let starsText = "⭐".repeat(selectedRating);
          
          let fullFeedbackMsg = currentLang === 'mr'
              ? `*PK Digital Seva Portal - अभिप्राय/Feedback*\n\n👤 *नाव:* ${name}\n✨ *रेटिंग:* ${starsText} (${selectedRating}/5)\n💬 *अनुभव:* ${msg}`
              : `*PK Digital Seva Portal - Feedback*\n\n👤 *Name:* ${name}\n✨ *Rating:* ${starsText} (${selectedRating}/5)\n💬 *Experience:* ${msg}`;
              
          window.open(`https://wa.me/917620691098?text=${encodeURIComponent(fullFeedbackMsg)}`, '_blank');
          closeFeedbackModal();
      }

      document.addEventListener("DOMContentLoaded", () => {
          applySavedTheme();
          document.querySelectorAll('.card[data-card-id]').forEach(card => updateCounter(card.getAttribute('data-card-id')));
      });
  </script>
</body>
</html>
