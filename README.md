<!DOCTYPE html>

<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aprende a Detectar Phishing - Demostración Educativa</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

```
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
    }
    
    .warning-banner {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        background: #ff6b6b;
        color: white;
        padding: 12px;
        text-align: center;
        font-weight: bold;
        font-size: 16px;
        z-index: 10000;
        box-shadow: 0 2px 10px rgba(0,0,0,0.2);
    }
    
    .home-button {
        position: fixed;
        top: 60px;
        right: 20px;
        background: white;
        color: #667eea;
        padding: 12px 24px;
        border-radius: 25px;
        font-weight: bold;
        cursor: pointer;
        z-index: 9999;
        box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        border: none;
        font-size: 14px;
        transition: all 0.3s;
        display: none;
    }
    
    .home-button:hover {
        transform: scale(1.05);
        box-shadow: 0 6px 20px rgba(0,0,0,0.3);
    }
    
    .screen {
        display: none;
        min-height: 100vh;
        padding-top: 50px;
    }
    
    .screen.active {
        display: block;
        animation: fadeIn 0.5s;
    }
    
    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }
    
    /* PANTALLA 1: INICIO */
    .intro-screen {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        text-align: center;
        padding: 40px 20px;
    }
    
    .intro-content {
        background: white;
        padding: 60px 40px;
        border-radius: 20px;
        box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        max-width: 700px;
    }
    
    .intro-content h1 {
        font-size: 48px;
        color: #333;
        margin-bottom: 20px;
    }
    
    .intro-content .emoji-big {
        font-size: 80px;
        margin-bottom: 20px;
    }
    
    .intro-content p {
        font-size: 20px;
        color: #666;
        margin-bottom: 30px;
        line-height: 1.6;
    }
    
    .start-button {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 20px 50px;
        font-size: 24px;
        border: none;
        border-radius: 50px;
        cursor: pointer;
        font-weight: bold;
        box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        transition: all 0.3s;
    }
    
    .start-button:hover {
        transform: translateY(-5px);
        box-shadow: 0 15px 40px rgba(102, 126, 234, 0.6);
    }
    
    /* PANTALLA 2: GMAIL */
    .gmail-screen {
        background: #f5f5f5;
        padding-top: 50px;
    }
    
    .gmail-container {
        max-width: 1200px;
        margin: 0 auto;
        background: white;
        min-height: calc(100vh - 50px);
    }
    
    .gmail-header {
        background: #c2185b;
        color: white;
        padding: 15px 20px;
        display: flex;
        align-items: center;
        gap: 15px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    
    .gmail-logo {
        font-size: 28px;
        font-weight: bold;
    }
    
    .gmail-search {
        flex: 1;
        background: rgba(255,255,255,0.2);
        padding: 10px 20px;
        border-radius: 8px;
        color: white;
    }
    
    .gmail-body {
        display: flex;
        min-height: calc(100vh - 100px);
    }
    
    .gmail-sidebar {
        width: 250px;
        background: #f8f9fa;
        padding: 20px;
        border-right: 1px solid #e0e0e0;
    }
    
    .compose-button {
        background: white;
        color: #333;
        padding: 15px 20px;
        border-radius: 25px;
        border: none;
        cursor: pointer;
        font-weight: bold;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        margin-bottom: 20px;
        width: 100%;
        font-size: 14px;
    }
    
    .sidebar-item {
        padding: 10px 15px;
        margin-bottom: 5px;
        border-radius: 5px;
        cursor: pointer;
        transition: background 0.2s;
    }
    
    .sidebar-item:hover {
        background: #e8eaed;
    }
    
    .sidebar-item.active {
        background: #fce8e6;
        color: #c2185b;
        font-weight: bold;
    }
    
    .gmail-inbox {
        flex: 1;
        padding: 0;
    }
    
    .inbox-header {
        padding: 15px 20px;
        border-bottom: 1px solid #e0e0e0;
        background: #f8f9fa;
    }
    
    .inbox-header h2 {
        font-size: 20px;
        color: #333;
    }
    
    .email-list {
        background: white;
    }
    
    .email-item {
        display: flex;
        align-items: center;
        padding: 15px 20px;
        border-bottom: 1px solid #e0e0e0;
        cursor: pointer;
        transition: background 0.2s;
        background: white;
    }
    
    .email-item:hover {
        box-shadow: inset 0 0 0 1px #e0e0e0;
        background: #f8f9fa;
    }
    
    .email-item.unread {
        background: #f0f0f0;
        font-weight: bold;
    }
    
    .email-sender {
        width: 200px;
        font-weight: bold;
    }
    
    .email-subject {
        flex: 1;
    }
    
    .email-subject .badge-urgent {
        background: #ff4444;
        color: white;
        padding: 3px 8px;
        border-radius: 3px;
        font-size: 11px;
        margin-right: 8px;
    }
    
    .email-time {
        width: 100px;
        text-align: right;
        color: #666;
        font-size: 13px;
    }
    
    /* Email abierto */
    .email-view {
        display: none;
        padding: 30px;
        background: white;
        min-height: calc(100vh - 100px);
    }
    
    .email-view.active {
        display: block;
    }
    
    .email-view-header {
        border-bottom: 2px solid #e0e0e0;
        padding-bottom: 20px;
        margin-bottom: 30px;
    }
    
    .email-view-subject {
        font-size: 24px;
        font-weight: bold;
        color: #333;
        margin-bottom: 15px;
    }
    
    .email-view-meta {
        display: flex;
        align-items: center;
        gap: 15px;
        color: #666;
        font-size: 14px;
    }
    
    .email-from-box {
        display: flex;
        align-items: center;
        gap: 10px;
    }
    
    .email-avatar {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background: #c2185b;
        display: flex;
        align-items: center;
        justify-content: center;
        color: white;
        font-weight: bold;
    }
    
    .email-from-details {
        flex: 1;
    }
    
    .email-from-name {
        font-weight: bold;
        color: #333;
    }
    
    .email-from-address {
        color: #999;
        font-size: 12px;
    }
    
    .email-view-body {
        line-height: 1.8;
        color: #444;
        font-size: 15px;
    }
    
    .email-view-body p {
        margin-bottom: 20px;
    }
    
    .phishing-cta {
        display: inline-block;
        background: linear-gradient(135deg, #f44336 0%, #e91e63 100%);
        color: white;
        padding: 18px 40px;
        border-radius: 8px;
        text-decoration: none;
        font-weight: bold;
        font-size: 18px;
        margin: 30px 0;
        cursor: pointer;
        border: none;
        box-shadow: 0 5px 20px rgba(244, 67, 54, 0.4);
        transition: all 0.3s;
        animation: pulse-button 2s infinite;
    }
    
    .phishing-cta:hover {
        transform: scale(1.05);
        box-shadow: 0 8px 30px rgba(244, 67, 54, 0.6);
    }
    
    @keyframes pulse-button {
        0%, 100% { transform: scale(1); }
        50% { transform: scale(1.05); }
    }
    
    .email-footer {
        margin-top: 40px;
        padding-top: 20px;
        border-top: 1px solid #e0e0e0;
        font-size: 12px;
        color: #999;
    }
    
    /* PANTALLA 3: NAVEGADOR DIVIDIDO */
    .browser-screen {
        background: #2c3e50;
        padding-top: 50px;
    }
    
    .browser-container {
        max-width: 1600px;
        margin: 20px auto;
        background: #34495e;
        border-radius: 10px;
        overflow: hidden;
        box-shadow: 0 20px 60px rgba(0,0,0,0.5);
    }
    
    .browser-toolbar {
        background: #2c3e50;
        padding: 15px 20px;
        display: flex;
        align-items: center;
        gap: 10px;
    }
    
    .browser-dots {
        display: flex;
        gap: 8px;
    }
    
    .browser-dot {
        width: 12px;
        height: 12px;
        border-radius: 50%;
    }
    
    .dot-red { background: #ff5f56; }
    .dot-yellow { background: #ffbd2e; }
    .dot-green { background: #27c93f; }
    
    .browser-url {
        flex: 1;
        background: #1a252f;
        color: white;
        padding: 10px 20px;
        border-radius: 20px;
        font-family: monospace;
        font-size: 14px;
    }
    
    .browser-url .url-secure {
        color: #ff4444;
        margin-right: 5px;
    }
    
    .split-view {
        display: grid;
        grid-template-columns: 1fr 1fr;
        background: white;
    }
    
    .view-panel {
        position: relative;
    }
    
    .view-label {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        padding: 15px 20px;
        font-weight: bold;
        font-size: 18px;
        text-align: center;
        z-index: 100;
    }
    
    .view-label.victim {
        background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
        color: white;
    }
    
    .view-label.attacker {
        background: linear-gradient(135deg, #f44336 0%, #d32f2f 100%);
        color: white;
    }
    
    .victim-view {
        background: white;
        padding: 80px 40px 40px;
        border-right: 3px solid #34495e;
    }
    
    .attacker-view {
        background: #1a1a1a;
        padding: 80px 40px 40px;
    }
    
    /* Vista víctima - Formulario banco */
    .bank-page {
        max-width: 450px;
        margin: 0 auto;
    }
    
    .bank-header {
        text-align: center;
        margin-bottom: 40px;
    }
    
    .bank-logo-big {
        font-size: 60px;
        margin-bottom: 15px;
    }
    
    .bank-title {
        font-size: 28px;
        color: #0066cc;
        font-weight: bold;
        margin-bottom: 5px;
    }
    
    .bank-subtitle {
        color: #666;
        font-size: 14px;
    }
    
    .security-alert {
        background: #fff3cd;
        border-left: 4px solid #ffc107;
        padding: 15px;
        margin-bottom: 30px;
        border-radius: 5px;
    }
    
    .security-alert h4 {
        color: #856404;
        margin-bottom: 8px;
    }
    
    .security-alert p {
        color: #856404;
        font-size: 14px;
        margin: 0;
    }
    
    .form-group {
        margin-bottom: 20px;
    }
    
    .form-group label {
        display: block;
        margin-bottom: 8px;
        color: #333;
        font-weight: 600;
        font-size: 14px;
    }
    
    .form-group input {
        width: 100%;
        padding: 14px;
        border: 2px solid #ddd;
        border-radius: 8px;
        font-size: 15px;
        transition: border-color 0.3s;
    }
    
    .form-group input:focus {
        outline: none;
        border-color: #0066cc;
    }
    
    .verify-button {
        width: 100%;
        padding: 16px;
        background: linear-gradient(135deg, #0066cc 0%, #0052a3 100%);
        color: white;
        border: none;
        border-radius: 8px;
        font-size: 18px;
        font-weight: bold;
        cursor: pointer;
        transition: all 0.3s;
        margin-top: 10px;
    }
    
    .verify-button:hover {
        transform: translateY(-2px);
        box-shadow: 0 8px 20px rgba(0, 102, 204, 0.4);
    }
    
    .bank-footer {
        text-align: center;
        margin-top: 30px;
        padding-top: 20px;
        border-top: 1px solid #e0e0e0;
        color: #999;
        font-size: 12px;
    }
    
    /* Vista atacante - Terminal */
    .terminal {
        font-family: 'Courier New', monospace;
        color: #00ff00;
        font-size: 14px;
        height: 600px;
        overflow-y: auto;
    }
    
    .terminal-line {
        margin-bottom: 8px;
        opacity: 0;
        animation: terminalAppear 0.3s forwards;
    }
    
    @keyframes terminalAppear {
        to { opacity: 1; }
    }
    
    .terminal-prompt {
        color: #00ff00;
    }
    
    .terminal-data {
        color: #ff6b6b;
        font-weight: bold;
    }
    
    .terminal-warning {
        color: #ffbd2e;
    }
    
    .terminal-success {
        color: #27c93f;
    }
    
    .blinking-cursor {
        animation: blink 1s infinite;
    }
    
    @keyframes blink {
        0%, 49% { opacity: 1; }
        50%, 100% { opacity: 0; }
    }
    
    /* Mensaje de verificación */
    .verification-message {
        display: none;
        text-align: center;
        padding: 60px 20px;
    }
    
    .verification-message.active {
        display: block;
        animation: fadeIn 0.5s;
    }
    
    .verification-message .spinner {
        width: 80px;
        height: 80px;
        border: 8px solid #e3f2fd;
        border-top: 8px solid #0066cc;
        border-radius: 50%;
        margin: 0 auto 30px;
        animation: spin 1s linear infinite;
    }
    
    @keyframes spin {
        0% { transform: rotate(0deg); }
        100% { transform: rotate(360deg); }
    }
    
    .verification-message h3 {
        color: #0066cc;
        font-size: 28px;
        margin-bottom: 15px;
        font-weight: bold;
    }
    
    .verification-message p {
        color: #666;
        font-size: 16px;
        margin-bottom: 10px;
    }
    
    .verification-steps {
        margin-top: 30px;
        text-align: left;
        max-width: 400px;
        margin-left: auto;
        margin-right: auto;
    }
    
    .verification-step {
        display: flex;
        align-items: center;
        padding: 12px;
        margin-bottom: 10px;
        background: #f8f9fa;
        border-radius: 8px;
        opacity: 0.4;
        transition: all 0.3s;
    }
    
    .verification-step.active {
        opacity: 1;
        background: #e3f2fd;
        border-left: 4px solid #0066cc;
    }
    
    .verification-step.completed {
        opacity: 1;
        background: #e8f5e9;
        border-left: 4px solid #28a745;
    }
    
    .step-icon {
        width: 30px;
        height: 30px;
        margin-right: 15px;
        font-size: 20px;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    
    .step-text {
        flex: 1;
        font-size: 14px;
        color: #333;
    }
    
    .step-loader {
        width: 20px;
        height: 20px;
        border: 3px solid #f3f3f3;
        border-top: 3px solid #0066cc;
        border-radius: 50%;
        animation: spin 0.8s linear infinite;
    }
    
    .success-message {
        display: none;
        margin-top: 30px;
        padding: 20px;
        background: #d4edda;
        border: 2px solid #28a745;
        border-radius: 10px;
        color: #155724;
    }
    
    .success-message.active {
        display: block;
        animation: fadeIn 0.5s;
    }
    
    .success-message .check-icon {
        font-size: 50px;
        margin-bottom: 10px;
    }
    
    /* PANTALLA 4: EDUCACIÓN */
    .education-screen {
        background: white;
        padding: 80px 20px 40px;
    }
    
    .education-container {
        max-width: 1200px;
        margin: 0 auto;
    }
    
    .education-hero {
        text-align: center;
        margin-bottom: 60px;
    }
    
    .education-hero h1 {
        font-size: 48px;
        color: #28a745;
        margin-bottom: 20px;
    }
    
    .education-hero .emoji-big {
        font-size: 80px;
        margin-bottom: 20px;
    }
    
    .education-hero p {
        font-size: 20px;
        color: #666;
        max-width: 700px;
        margin: 0 auto;
    }
    
    .section-title {
        font-size: 36px;
        color: #333;
        margin: 60px 0 30px;
        text-align: center;
    }
    
    .warning-signs-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 25px;
        margin-bottom: 60px;
    }
    
    .warning-card {
        background: white;
        border: 2px solid #e0e0e0;
        border-radius: 12px;
        padding: 25px;
        transition: all 0.3s;
    }
    
    .warning-card:hover {
        border-color: #ff4444;
        box-shadow: 0 8px 25px rgba(255, 68, 68, 0.2);
        transform: translateY(-5px);
    }
    
    .warning-card .icon {
        font-size: 48px;
        margin-bottom: 15px;
    }
    
    .warning-card h3 {
        color: #ff4444;
        font-size: 20px;
        margin-bottom: 12px;
    }
    
    .warning-card p {
        color: #666;
        line-height: 1.6;
    }
    
    .warning-card .example {
        background: #f8f9fa;
        padding: 12px;
        border-radius: 6px;
        margin-top: 12px;
        font-size: 13px;
        color: #555;
        font-style: italic;
    }
    
    .protection-tips {
        background: linear-gradient(135deg, #28a745 0%, #20883c 100%);
        color: white;
        padding: 50px;
        border-radius: 20px;
        margin-bottom: 60px;
    }
    
    .protection-tips h2 {
        font-size: 36px;
        margin-bottom: 30px;
        text-align: center;
    }
    
    .tips-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 25px;
    }
    
    .tip-card {
        background: rgba(255,255,255,0.15);
        padding: 25px;
        border-radius: 12px;
        backdrop-filter: blur(10px);
    }
    
    .tip-card .emoji {
        font-size: 40px;
        margin-bottom: 15px;
    }
    
    .tip-card h3 {
        font-size: 20px;
        margin-bottom: 12px;
    }
    
    .tip-card p {
        font-size: 15px;
        line-height: 1.6;
        opacity: 0.95;
    }
    
    .real-examples {
        background: #f8f9fa;
        padding: 50px;
        border-radius: 20px;
        margin-bottom: 60px;
    }
    
    .real-examples h2 {
        font-size: 36px;
        color: #333;
        margin-bottom: 30px;
        text-align: center;
    }
    
    .example-box {
        background: white;
        border-left: 5px solid #ff4444;
        padding: 25px;
        margin-bottom: 25px;
        border-radius: 8px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    }
    
    .example-box h4 {
        color: #ff4444;
        font-size: 20px;
        margin-bottom: 12px;
    }
    
    .example-box p {
        color: #666;
        line-height: 1.7;
        margin-bottom: 12px;
    }
    
    .example-box .what-to-do {
        background: #e8f5e9;
        padding: 15px;
        border-radius: 6px;
        margin-top: 15px;
    }
    
    .example-box .what-to-do strong {
        color: #28a745;
    }
    
    .stats-section {
        text-align: center;
        padding: 50px 20px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        border-radius: 20px;
        margin-bottom: 60px;
    }
    
    .stats-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 40px;
        margin-top: 40px;
    }
    
    .stat-item h3 {
        font-size: 56px;
        margin-bottom: 10px;
    }
    
    .stat-item p {
        font-size: 18px;
        opacity: 0.9;
    }
    
    .action-section {
        text-align: center;
        padding: 60px 20px;
    }
    
    .action-section h2 {
        font-size: 36px;
        color: #333;
        margin-bottom: 20px;
    }
    
    .action-section p {
        font-size: 18px;
        color: #666;
        margin-bottom: 40px;
    }
    
    .action-buttons {
        display: flex;
        gap: 20px;
        justify-content: center;
        flex-wrap: wrap;
    }
    
    .action-button {
        padding: 18px 40px;
        font-size: 18px;
        font-weight: bold;
        border: none;
        border-radius: 50px;
        cursor: pointer;
        transition: all 0.3s;
    }
    
    .action-button.primary {
        background: linear-gradient(135deg, #28a745 0%, #20883c 100%);
        color: white;
        box-shadow: 0 5px 20px rgba(40, 167, 69, 0.4);
    }
    
    .action-button.primary:hover {
        transform: translateY(-3px);
        box-shadow: 0 8px 30px rgba(40, 167, 69, 0.6);
    }
    
    .action-button.secondary {
        background: white;
        color: #667eea;
        border: 2px solid #667eea;
    }
    
    .action-button.secondary:hover {
        background: #667eea;
        color: white;
    }
    
    @media (max-width: 968px) {
        .split-view {
            grid-template-columns: 1fr;
        }
        
        .victim-view {
            border-right: none;
            border-bottom: 3px solid #34495e;
        }
    }
</style>
```

</head>
<body>
    <div class="warning-banner">
        ⚠️ DEMOSTRACIÓN EDUCATIVA - ESTO NO ES REAL - PROPÓSITO: APRENDER A DETECTAR PHISHING ⚠️
    </div>

```
<button class="home-button" id="homeButton" onclick="goToEducation()">
    🏠 Ir a Prevención y Consejos
</button>

<!-- PANTALLA 1: INICIO -->
<div class="screen active" id="introScreen">
    <div class="intro-screen">
        <div class="intro-content">
            <div class="emoji-big">🎭</div>
            <h1>Aprende a Detectar Phishing</h1>
            <p>Bienvenido a esta demostración educativa interactiva. Vas a experimentar cómo funciona un ataque de phishing paso a paso para aprender a protegerte.</p>
            <p style="font-weight: bold; color: #ff4444;">⚠️ Recuerda: Esto es una simulación educativa con datos falsos</p>
            <button class="start-button" onclick="goToGmail()">
                🚀 Empezar Demostración
            </button>
        </div>
    </div>
</div>

<!-- PANTALLA 2: GMAIL -->
<div class="screen" id="gmailScreen">
    <div class="gmail-screen">
        <div class="gmail-container">
            <div class="gmail-header">
                <div class="gmail-logo">📧 Gmail</div>
                <div class="gmail-search">🔍 Buscar en el correo</div>
            </div>
            
            <div class="gmail-body">
                <div class="gmail-sidebar">
                    <button class="compose-button">✏️ Redactar</button>
                    <div class="sidebar-item active">📥 Recibidos (1)</div>
                    <div class="sidebar-item">⭐ Destacados</div>
                    <div class="sidebar-item">📤 Enviados</div>
                    <div class="sidebar-item">📝 Borradores</div>
                    <div class="sidebar-item">🗑️ Papelera</div>
                </div>
                
                <div class="gmail-inbox">
                    <div class="inbox-header">
                        <h2>📥 Recibidos</h2>
                    </div>
                    
                    <div class="email-list" id="emailList">
                        <div class="email-item unread" onclick="openEmail()">
                            <div class="email-sender">Banco Seguro</div>
                            <div class="email-subject">
                                <span class="badge-urgent">URGENTE</span>
                                Acción Requerida: Verifique su cuenta inmediatamente
                            </div>
                            <div class="email-time">Hace 5 min</div>
                        </div>
                        
                        <div class="email-item">
                            <div class="email-sender">Netflix</div>
                            <div class="email-subject">Nuevas series que te pueden gustar</div>
                            <div class="email-time">Ayer</div>
                        </div>
                        
                        <div class="email-item">
                            <div class="email-sender">Amazon</div>
                            <div class="email-subject">Tu pedido ha sido enviado</div>
                            <div class="email-time">23 nov</div>
                        </div>
                    </div>
                    
                    <div class="email-view" id="emailView">
                        <div class="email-view-header">
                            <div class="email-view-subject">
                                <span class="badge-urgent" style="font-size: 12px;">URGENTE</span>
                                Acción Requerida: Verifique su cuenta inmediatamente
                            </div>
                            
                            <div class="email-view-meta">
                                <div class="email-from-box">
                                    <div class="email-avatar">B</div>
                                    <div class="email-from-details">
                                        <div class="email-from-name">Banco Seguro - Seguridad</div>
                                        <div class="email-from-address">seguridad@bancosegur0.com</div>
                                    </div>
                                </div>
                                <div style="color: #999; margin-left: auto;">
                                    🕐 Hace 5 minutos
                                </div>
                            </div>
                        </div>
                        
                        <div class="email-view-body">
                            <p><strong>Estimado cliente,</strong></p>
                            
                            <p>Hemos detectado <strong style="color: #ff4444;">actividad inusual</strong> en su cuenta bancaria desde una ubicación no reconocida. Por motivos de seguridad, su cuenta ha sido <strong>temporalmente restringida</strong>.</p>
                            
                            <p>Para evitar el cierre permanente de su cuenta, debe verificar su identidad <strong style="color: #ff4444;">en las próximas 24 horas</strong>.</p>
                            
                            <p>⚠️ <strong>Si no completa la verificación:</strong></p>
                            <ul style="margin-left: 20px; color: #666;">
                                <li>No podrá acceder a su dinero</li>
                                <li>Sus tarjetas serán bloqueadas</li>
                                <li>Todos los pagos automáticos serán cancelados</li>
                            </ul>
                            
                            <p>Haga clic en el siguiente botón para acceder al área de verificación segura:</p>
                            
                            <button class="phishing-cta" onclick="goToBrowser()">
                                🔒 VERIFICAR MI CUENTA AHORA
                            </button>
                            
                            <div class="email-footer">
                                <p>Este correo ha sido enviado por el Departamento de Seguridad de Banco Seguro.</p>
                                <p>Por favor, no responda a este correo. Para contactar con nosotros llame al 900 XXX XXX</p>
                                <p style="margin-top: 15px; color: #ccc;">© 2024 Banco Seguro. Todos los derechos reservados.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- PANTALLA 3: NAVEGADOR DIVIDIDO -->
<div class="screen" id="browserScreen">
    <div class="browser-screen">
        <div class="browser-container">
            <div class="browser-toolbar">
                <div class="browser-dots">
                    <div class="browser-dot dot-red"></div>
                    <div class="browser-dot dot-yellow"></div>
                    <div class="browser-dot dot-green"></div>
                </div>
                <div class="browser-url">
                    <span class="url-secure">⚠️ No seguro</span> http://bancosegur0.com/verificacion
                </div>
            </div>
            
            <div class="split-view">
                <!-- Vista Víctima -->
                <div class="view-panel">
                    <div class="view-label victim">👤 VISTA DE LA VÍCTIMA (Lo que TÚ ves)</div>
                    <div class="victim-view">
                        <div class="bank-page" id="bankForm">
                            <div class="bank-header">
                                <div class="bank-logo-big">🏦</div>
                                <div class="bank-title">Banco Seguro</div>
                                <div class="bank-subtitle">Área de Clientes - Verificación de Seguridad</div>
                            </div>
                            
                            <div class="security-alert">
                                <h4>⚠️ Verificación de Seguridad Requerida</h4>
                                <p>Por favor, ingrese sus datos para confirmar su identidad y desbloquear su cuenta.</p>
                            </div>
                            
                            <form id="phishingForm">
                                <div class="form-group">
                                    <label>Número de DNI/NIE</label>
                                    <input type="text" id="dni" placeholder="12345678A">
                                </div>
                                
                                <div class="form-group">
                                    <label>Usuario de Banca Online</label>
                                    <input type="text" id="user" placeholder="Tu usuario">
                                </div>
                                
                                <div class="form-group">
                                    <label>Contraseña de Acceso</label>
                                    <input type="password" id="password" placeholder="Tu contraseña">
                                </div>
                                
                                <div class="form-group">
                                    <label>Número de Tarjeta</label>
                                    <input type="text" id="card" placeholder="1234 5678 9012 3456">
                                </div>
                                
                                <div class="form-group">
                                    <label>Código CVV</label>
                                    <input type="text" id="cvv" placeholder="123" maxlength="3">
                                </div>
                                
                                <button type="button" class="verify-button" onclick="submitPhishingForm()">
                                    ✓ Verificar Mi Identidad
                                </button>
                            </form>
                            
                            <div class="bank-footer">
                                🔒 Conexión segura certificada<br>
                                © 2024 Banco Seguro - Todos los derechos reservados
                            </div>
                        </div>
                        
                        <div class="verification-message" id="verificationMessage">
                            <div class="spinner"></div>
                            <h3>Verificando su identidad...</h3>
                            <p>Por favor espere mientras procesamos su información</p>
                            
                            <div class="verification-steps">
                                <div class="verification-step" id="step1">
                                    <div class="step-icon">⏳</div>
                                    <div class="step-text">Conectando con el servidor...</div>
                                    <div class="step-loader" style="display: none;"></div>
                                </div>
                                
                                <div class="verification-step" id="step2">
                                    <div class="step-icon">🔐</div>
                                    <div class="step-text">Verificando credenciales...</div>
                                    <div class="step-loader" style="display: none;"></div>
                                </div>
                                
                                <div class="verification-step" id="step3">
                                    <div class="step-icon">🏦</div>
                                    <div class="step-text">Validando datos bancarios...</div>
                                    <div class="step-loader" style="display: none;"></div>
                                </div>
                                
                                <div class="verification-step" id="step4">
                                    <div class="step-icon">💳</div>
                                    <div class="step-text">Confirmando tarjeta...</div>
                                    <div class="step-loader" style="display: none;"></div>
                                </div>
                                
                                <div class="verification-step" id="step5">
                                    <div class="step-icon">✅</div>
                                    <div class="step-text">Procesando verificación...</div>
                                    <div class="step-loader" style="display: none;"></div>
                                </div>
                            </div>
                            
                            <div class="success-message" id="successMessage">
                                <div class="check-icon">✓</div>
                                <h4 style="margin-bottom: 10px;">¡Verificación Completada!</h4>
                                <p>Sus datos han sido verificados correctamente</p>
                                <p style="margin-top: 10px; font-size: 13px;">Redirigiendo al panel de control...</p>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Vista Atacante -->
                <div class="view-panel">
                    <div class="view-label attacker">💀 VISTA DEL ATACANTE (Lo que ve el estafador)</div>
                    <div class="attacker-view">
                        <div class="terminal" id="terminal">
                            <div class="terminal-line">root@hacker:~$ ./phishing_server.py</div>
                            <div class="terminal-line"><span class="terminal-success">[✓] Servidor de phishing iniciado...</span></div>
                            <div class="terminal-line"><span class="terminal-success">[✓] Página falsa desplegada: bancosegur0.com</span></div>
                            <div class="terminal-line"><span class="terminal-success">[✓] Base de datos lista para captura</span></div>
                            <div class="terminal-line"><span class="terminal-warning">[!] Esperando víctimas...</span></div>
                            <div class="terminal-line" style="margin-top: 15px;"><span class="terminal-success">[✓] ¡VÍCTIMA DETECTADA!</span></div>
                            <div class="terminal-line"><span class="terminal-success">[+] IP: 192.168.1.105</span></div>
                            <div class="terminal-line"><span class="terminal-success">[+] Navegador: Chrome 120</span></div>
                            <div class="terminal-line"><span class="terminal-success">[+] Sistema: Windows 10</span></div>
                            <div class="terminal-line"><span class="terminal-success">[+] Ubicación: Valencia, España</span></div>
                            <div class="terminal-line" style="margin-top: 15px;"><span class="terminal-warning">[!] Esperando que complete el formulario...</span></div>
                            <div class="terminal-line" style="margin-top: 10px;"><span class="blinking-cursor">▋</span></div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- PANTALLA 4: EDUCACIÓN -->
<div class="screen" id="educationScreen">
    <div class="education-screen">
        <div class="education-container">
            <div class="education-hero">
                <div class="emoji-big">🛡️</div>
                <h1>¡Ahora sabes cómo funciona!</h1>
                <p>Has experimentado un ataque de phishing. Ahora aprende a protegerte y proteger a los demás.</p>
            </div>
            
            <h2 class="section-title">🚨 Señales de Alerta que NO debes ignorar</h2>
            
            <div class="warning-signs-grid">
                <div class="warning-card">
                    <div class="icon">📧</div>
                    <h3>Remitente Sospechoso</h3>
                    <p>Los estafadores usan direcciones parecidas a las oficiales pero con pequeñas diferencias.</p>
                    <div class="example">
                        <strong>Ejemplo:</strong> bancosegur<strong style="color: #ff4444;">0</strong>.com (con un cero en vez de 'o')
                    </div>
                </div>
                
                <div class="warning-card">
                    <div class="icon">⏰</div>
                    <h3>Urgencia Artificial</h3>
                    <p>Crean presión para que actúes sin pensar con frases como "en 24 horas", "inmediatamente", "urgente".</p>
                    <div class="example">
                        <strong>Ejemplo:</strong> "Su cuenta será bloqueada en 24 horas si no actúa ahora"
                    </div>
                </div>
                
                <div class="warning-card">
                    <div class="icon">😨</div>
                    <h3>Amenazas y Miedo</h3>
                    <p>Usan el miedo para manipularte: pérdida de acceso, bloqueo de cuenta, consecuencias graves.</p>
                    <div class="example">
                        <strong>Ejemplo:</strong> "No podrá acceder a su dinero" o "Cuenta suspendida"
                    </div>
                </div>
                
                <div class="warning-card">
                    <div class="icon">🔗</div>
                    <h3>Enlaces Sospechosos</h3>
                    <p>Los bancos NUNCA piden datos por email ni te envían enlaces para que inicies sesión.</p>
                    <div class="example">
                        <strong>Truco:</strong> Pasa el ratón sobre el enlace (sin hacer clic) para ver la URL real
                    </div>
                </div>
                
                <div class="warning-card">
                    <div class="icon">📝</div>
                    <h3>Solicitud de Datos Sensibles</h3>
                    <p>Piden contraseñas, PIN, CVV, número completo de tarjeta... datos que NUNCA debes compartir.</p>
                    <div class="example">
                        <strong>Recuerda:</strong> Ningún banco pide estos datos por email, teléfono o SMS
                    </div>
                </div>
                
                <div class="warning-card">
                    <div class="icon">❌</div>
                    <h3>Errores Ortográficos</h3>
                    <p>Aunque cada vez menos común, muchos phishing tienen errores de ortografía o gramática.</p>
                    <div class="example">
                        <strong>Ojo con:</strong> Mala redacción, espacios raros, traducciones automáticas
                    </div>
                </div>
            </div>
            
            <div class="protection-tips">
                <h2>✅ Cómo Protegerte del Phishing</h2>
                <div class="tips-grid">
                    <div class="tip-card">
                        <div class="emoji">🔍</div>
                        <h3>Verifica SIEMPRE el remitente</h3>
                        <p>Mira cuidadosamente la dirección de email completa. Un solo carácter diferente ya es sospechoso.</p>
                    </div>
                    
                    <div class="tip-card">
                        <div class="emoji">🚫</div>
                        <h3>NUNCA hagas clic directamente</h3>
                        <p>Si recibes un email de tu banco, no hagas clic en el enlace. Abre tu navegador y escribe tú mismo la dirección.</p>
                    </div>
                    
                    <div class="tip-card">
                        <div class="emoji">📞</div>
                        <h3>Llama directamente al banco</h3>
                        <p>Si tienes dudas, llama al número oficial de tu banco (el que está en tu tarjeta o extracto).</p>
                    </div>
                    
                    <div class="tip-card">
                        <div class="emoji">🔒</div>
                        <h3>Verifica la URL del sitio</h3>
                        <p>Comprueba que la dirección empiece con https:// y que sea EXACTAMENTE la correcta.</p>
                    </div>
                    
                    <div class="tip-card">
                        <div class="emoji">⏸️</div>
                        <h3>Tómate tu tiempo</h3>
                        <p>Los estafadores crean urgencia. Respira, piensa y verifica antes de actuar.</p>
                    </div>
                    
                    <div class="tip-card">
                        <div class="emoji">👥</div>
                        <h3>Consulta con alguien</h3>
                        <p>Si algo te parece raro, pregunta a un familiar, amigo o persona de confianza.</p>
                    </div>
                </div>
            </div>
            
            <h2 class="section-title">📚 Ejemplos Reales de Phishing</h2>
            
            <div class="real-examples">
                <div class="example-box">
                    <h4>🎯 Phishing Bancario</h4>
                    <p><strong>El engaño:</strong> Email que parece de tu banco diciendo que hay un problema con tu cuenta y pidiéndote que "verifiques" tus datos.</p>
                    <p><strong>Señales:</strong> Urgencia, enlace sospechoso, solicitud de contraseñas.</p>
                    <div class="what-to-do">
                        <strong>✓ Qué hacer:</strong> No hagas clic. Llama directamente a tu banco usando el número oficial.
                    </div>
                </div>
                
                <div class="example-box">
                    <h4>📦 Phishing de Paquetería</h4>
                    <p><strong>El engaño:</strong> SMS o email diciendo que tienes un paquete retenido y que debes pagar una pequeña cantidad (1-3€) para recibirlo.</p>
                    <p><strong>Señales:</strong> Solicitan datos de tarjeta para un pago pequeño, enlaces acortados.</p>
                    <div class="what-to-do">
                        <strong>✓ Qué hacer:</strong> Verifica en la app oficial de la empresa de mensajería o contacta con el remitente.
                    </div>
                </div>
                
                <div class="example-box">
                    <h4>💰 Phishing de la Agencia Tributaria</h4>
                    <p><strong>El engaño:</strong> Email diciendo que tienes una devolución de impuestos pendiente y que debes "confirmar" tus datos bancarios.</p>
                    <p><strong>Señales:</strong> Hacienda NUNCA pide datos por email ni envía enlaces.</p>
                    <div class="what-to-do">
                        <strong>✓ Qué hacer:</strong> Accede directamente a la web oficial de la Agencia Tributaria o llama al 901 33 55 33.
                    </div>
                </div>
                
                <div class="example-box">
                    <h4>📱 Phishing por WhatsApp</h4>
                    <p><strong>El engaño:</strong> Mensaje de alguien que dice ser un familiar pidiendo dinero urgentemente por una emergencia.</p>
                    <p><strong>Señales:</strong> Urgencia extrema, pide transferencias inmediatas, no quiere hablar por teléfono.</p>
                    <div class="what-to-do">
                        <strong>✓ Qué hacer:</strong> Llama directamente a esa persona para verificar. No transfieras dinero sin confirmar.
                    </div>
                </div>
            </div>
            
            <div class="stats-section">
                <h2 style="margin-bottom: 20px;">📊 Datos que debes conocer</h2>
                <p style="font-size: 18px; opacity: 0.9; max-width: 800px; margin: 0 auto 20px;">El phishing es una de las estafas más comunes en Internet</p>
                
                <div class="stats-grid">
                    <div class="stat-item">
                        <h3>90%</h3>
                        <p>De los ciberataques empiezan con phishing</p>
                    </div>
                    <div class="stat-item">
                        <h3>1.2M</h3>
                        <p>Ataques de phishing al año en España</p>
                    </div>
                    <div class="stat-item">
                        <h3>32%</h3>
                        <p>De personas mayores de 65 años han recibido intentos de phishing</p>
                    </div>
                </div>
            </div>
            
            <div class="action-section">
                <h2>🎯 ¿Qué hacer ahora?</h2>
                <p>Comparte este conocimiento con tus familiares y amigos para protegerlos también</p>
                
                <div class="action-buttons">
                    <button class="action-button primary" onclick="resetDemo()">
                        🔄 Volver a ver la demostración
                    </button>
                    <button class="action-button secondary" onclick="alert('¡Gracias por aprender sobre phishing! Comparte este conocimiento con otros.')">
                        📤 Compartir con otros
                    </button>
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    let currentScreen = 'intro';
    
    function showScreen(screenId) {
        document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
        document.getElementById(screenId + 'Screen').classList.add('active');
        currentScreen = screenId;
        
        // Mostrar botón home solo después de la intro
        if (screenId !== 'intro') {
            document.getElementById('homeButton').style.display = 'block';
        } else {
            document.getElementById('homeButton').style.display = 'none';
        }
    }
    
    function goToGmail() {
        showScreen('gmail');
    }
    
    function openEmail() {
        document.getElementById('emailList').style.display = 'none';
        document.getElementById('emailView').classList.add('active');
    }
    
    function goToBrowser() {
        showScreen('browser');
    }
    
    function goToEducation() {
        showScreen('education');
        window.scrollTo(0, 0);
    }
    
    function addTerminalLine(text, delay = 0) {
        setTimeout(() => {
            const terminal = document.getElementById('terminal');
            const line = document.createElement('div');
            line.className = 'terminal-line';
            line.innerHTML = text;
            terminal.appendChild(line);
            terminal.scrollTop = terminal.scrollHeight;
        }, delay);
    }
    
    function submitPhishingForm() {
        console.log('Función submitPhishingForm ejecutada');
        
        const dni = document.getElementById('dni').value;
        const user = document.getElementById('user').value;
        const password = document.getElementById('password').value;
        const card = document.getElementById('card').value;
        const cvv = document.getElementById('cvv').value;
        
        console.log('Datos capturados:', { dni, user, password, card, cvv });
        
        // Ocultar formulario y mostrar mensaje de verificación
        document.getElementById('bankForm').style.display = 'none';
        document.getElementById('verificationMessage').classList.add('active');
        
        // Función para activar un paso de verificación
        function activateStep(stepId, delay) {
            setTimeout(() => {
                const step = document.getElementById(stepId);
                step.classList.add('active');
                step.querySelector('.step-loader').style.display = 'block';
            }, delay);
        }
        
        // Función para completar un paso de verificación
        function completeStep(stepId, delay) {
            setTimeout(() => {
                const step = document.getElementById(stepId);
                step.classList.remove('active');
                step.classList.add('completed');
                step.querySelector('.step-loader').style.display = 'none';
                step.querySelector('.step-icon').textContent = '✓';
            }, delay);
        }
        
        // Secuencia de pasos de verificación (sincronizado con terminal)
        activateStep('step1', 500);
        completeStep('step1', 1200);
        
        activateStep('step2', 1300);
        completeStep('step2', 2200);
        
        activateStep('step3', 2300);
        completeStep('step3', 2900);
        
        activateStep('step4', 3000);
        completeStep('step4', 3600);
        
        activateStep('step5', 3700);
        completeStep('step5', 4500);
        
        // Mostrar mensaje de éxito
        setTimeout(() => {
            document.getElementById('successMessage').classList.add('active');
        }, 4600);
        
        // Actualizar terminal del atacante (sincronizado con pasos)
        addTerminalLine('', 500);
        addTerminalLine('<span class="terminal-success">[✓] CONEXIÓN ESTABLECIDA CON VÍCTIMA</span>', 700);
        addTerminalLine('<span class="terminal-warning">[!] Iniciando captura de datos...</span>', 1000);
        addTerminalLine('', 1300);
        addTerminalLine('<span class="terminal-data">[DATOS RECIBIDOS]</span>', 1500);
        addTerminalLine('<span class="terminal-warning">└─ Desencriptando información...</span>', 1700);
        addTerminalLine('', 2000);
        addTerminalLine(`<span class="terminal-success">[+] DNI/NIE: <span class="terminal-data">${dni}</span></span>`, 2200);
        addTerminalLine(`<span class="terminal-success">[+] Usuario: <span class="terminal-data">${user}</span></span>`, 2400);
        addTerminalLine(`<span class="terminal-success">[+] Contraseña: <span class="terminal-data">${password}</span></span>`, 2600);
        addTerminalLine(`<span class="terminal-success">[+] Tarjeta: <span class="terminal-data">${card}</span></span>`, 2900);
        addTerminalLine(`<span class="terminal-success">[+] CVV: <span class="terminal-data">${cvv}</span></span>`, 3100);
        addTerminalLine('', 3400);
        addTerminalLine('<span class="terminal-warning">[!] Validando datos contra base de datos bancaria...</span>', 3600);
        addTerminalLine('<span class="terminal-success">[✓] Todos los datos son válidos</span>', 4000);
        addTerminalLine('', 4300);
        addTerminalLine('<span class="terminal-warning">[!] Guardando en base de datos local...</span>', 4500);
        addTerminalLine('<span class="terminal-success">[✓] Datos almacenados: /var/victims/user_' + Date.now() + '.json</span>', 4800);
        addTerminalLine('<span class="terminal-success">[✓] Enviando a servidor remoto (185.220.101.xxx)...</span>', 5100);
        addTerminalLine('<span class="terminal-success">[✓] Transferencia completada</span>', 5400);
        addTerminalLine('', 5700);
        addTerminalLine('<span class="terminal-success" style="font-size: 16px; font-weight: bold;">╔═══════════════════════════════════╗</span>', 6000);
        addTerminalLine('<span class="terminal-success" style="font-size: 16px; font-weight: bold;">║   💰 ATAQUE EXITOSO 💰           ║</span>', 6100);
        addTerminalLine('<span class="terminal-success" style="font-size: 16px; font-weight: bold;">╚═══════════════════════════════════╝</span>', 6200);
        addTerminalLine('', 6400);
        addTerminalLine('<span class="terminal-warning">[!] Víctima completamente comprometida</span>', 6600);
        addTerminalLine('<span class="terminal-warning">[!] Saldo disponible estimado: 4,580.00 EUR</span>', 6800);
        addTerminalLine('<span class="terminal-warning">[!] Límite tarjeta: 3,000.00 EUR</span>', 7000);
        addTerminalLine('<span class="terminal-success">[+] Total potencial de robo: 7,580.00 EUR</span>', 7200);
        addTerminalLine('', 7500);
        addTerminalLine('<span class="terminal-success">[✓] Preparando transacciones automáticas...</span>', 7700);
        
        // Mostrar botón de continuar en el terminal
        setTimeout(() => {
            const terminal = document.getElementById('terminal');
            const continueBtn = document.createElement('div');
            continueBtn.className = 'terminal-line';
            continueBtn.innerHTML = `
                <div style="margin-top: 30px; text-align: center;">
                    <button onclick="goToEducation()" style="
                        background: linear-gradient(135deg, #ff4444 0%, #cc0000 100%);
                        color: white;
                        padding: 15px 40px;
                        border: none;
                        border-radius: 8px;
                        font-size: 16px;
                        font-weight: bold;
                        cursor: pointer;
                        box-shadow: 0 5px 15px rgba(255, 68, 68, 0.4);
                        transition: all 0.3s;
                    " onmouseover="this.style.transform='scale(1.05)'" onmouseout="this.style.transform='scale(1)'">
                        ⚠️ VER CÓMO PROTEGERTE DE ESTE ATAQUE →
                    </button>
                </div>
            `;
            terminal.appendChild(continueBtn);
            terminal.scrollTop = terminal.scrollHeight;
        }, 8000);
    }
    
    function resetDemo() {
        // Resetear formulario
        document.getElementById('phishingForm').reset();
        document.getElementById('bankForm').style.display = 'block';
        document.getElementById('verificationMessage').classList.remove('active');
        document.getElementById('successMessage').classList.remove('active');
        
        // Resetear pasos de verificación
        for (let i = 1; i <= 5; i++) {
            const step = document.getElementById('step' + i);
            step.classList.remove('active', 'completed');
            step.querySelector('.step-loader').style.display = 'none';
            // Restaurar iconos originales
            const icons = ['⏳', '🔐', '🏦', '💳', '✅'];
            step.querySelector('.step-icon').textContent = icons[i-1];
        }
        
        // Resetear Gmail
        document.getElementById('emailList').style.display = 'block';
        document.getElementById('emailView').classList.remove('active');
        
        // Resetear terminal
        const terminal = document.getElementById('terminal');
        terminal.innerHTML = `
            <div class="terminal-line">root@hacker:~$ ./phishing_server.py</div>
            <div class="terminal-line"><span class="terminal-success">[✓] Servidor de phishing iniciado...</span></div>
            <div class="terminal-line"><span class="terminal-success">[✓] Página falsa desplegada: bancosegur0.com</span></div>
            <div class="terminal-line"><span class="terminal-success">[✓] Base de datos lista para captura</span></div>
            <div class="terminal-line"><span class="terminal-warning">[!] Esperando víctimas...</span></div>
            <div class="terminal-line" style="margin-top: 15px;"><span class="terminal-success">[✓] ¡VÍCTIMA DETECTADA!</span></div>
            <div class="terminal-line"><span class="terminal-success">[+] IP: 192.168.1.105</span></div>
            <div class="terminal-line"><span class="terminal-success">[+] Navegador: Chrome 120</span></div>
            <div class="terminal-line"><span class="terminal-success">[+] Sistema: Windows 10</span></div>
            <div class="terminal-line"><span class="terminal-success">[+] Ubicación: Valencia, España</span></div>
            <div class="terminal-line" style="margin-top: 15px;"><span class="terminal-warning">[!] Esperando que complete el formulario...</span></div>
            <div class="terminal-line" style="margin-top: 10px;"><span class="blinking-cursor">▋</span></div>
        `;
        
        // Volver a intro
        showScreen('intro');
        window.scrollTo(0, 0);
    }
</script>
```

</body>
</html>
