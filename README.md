<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>RoomTalk · Мультимедиа мессенджер</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, 'Segoe UI', 'Roboto', 'Helvetica Neue', sans-serif;
        }

        body {
            background: linear-gradient(145deg, #1a2a3a 0%, #0f1a24 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .welcome-screen, .register-screen, .login-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .welcome-card, .register-card, .login-card {
            background: white;
            border-radius: 48px;
            padding: 48px 40px;
            max-width: 480px;
            width: 90%;
            text-align: center;
            box-shadow: 0 25px 50px rgba(0, 0, 0, 0.3);
            animation: fadeInUp 0.5s ease;
            position: relative;
        }

        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(30px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .help-icon {
            position: absolute;
            top: 20px;
            right: 20px;
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            padding: 8px;
            border-radius: 40px;
            transition: 0.2s;
            color: #667eea;
        }

        .help-icon:hover {
            background: #f0f0f0;
            transform: scale(1.05);
        }

        .welcome-card h1 {
            font-size: 48px;
            margin-bottom: 16px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .welcome-card p {
            color: #666;
            font-size: 18px;
            margin-bottom: 32px;
            line-height: 1.5;
        }

        .welcome-btn {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 16px 40px;
            font-size: 18px;
            font-weight: 600;
            border-radius: 40px;
            cursor: pointer;
            margin: 0 8px;
            transition: 0.2s;
        }

        .welcome-btn.outline {
            background: transparent;
            border: 2px solid #667eea;
            color: #667eea;
        }

        .welcome-btn.outline:hover {
            background: #667eea;
            color: white;
        }

        .welcome-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .input-group input {
            width: 100%;
            padding: 14px 16px;
            border: 2px solid #e0e0e0;
            border-radius: 28px;
            font-size: 16px;
        }

        .input-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        .input-group .optional-hint {
            font-size: 11px;
            color: #888;
            margin-top: 5px;
            display: block;
        }

        .register-btn, .login-btn {
            width: 100%;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 14px;
            font-size: 16px;
            font-weight: 600;
            border-radius: 40px;
            cursor: pointer;
            transition: 0.2s;
        }

        .register-btn:hover, .login-btn:hover {
            opacity: 0.9;
            transform: translateY(-2px);
        }

        .error-message {
            color: #e74c3c;
            font-size: 12px;
            margin-top: 8px;
            display: block;
        }

        .switch-form {
            margin-top: 24px;
            font-size: 14px;
        }

        .switch-form a {
            color: #667eea;
            cursor: pointer;
            text-decoration: none;
        }

        .switch-form a:hover {
            text-decoration: underline;
        }

        /* ОСНОВНОЙ МЕССЕНДЖЕР */
        .messenger {
            max-width: 1300px;
            width: 100%;
            height: 85vh;
            min-height: 600px;
            background: #f5f7fb;
            border-radius: 32px;
            box-shadow: 0 25px 45px rgba(0, 0, 0, 0.3);
            display: none;
            overflow: hidden;
        }

        .messenger.visible {
            display: flex;
        }

        .sidebar {
            width: 280px;
            background: #ffffffea;
            border-right: 1px solid rgba(0, 0, 0, 0.08);
            display: flex;
            flex-direction: column;
        }

        .user-info {
            padding: 24px 20px;
            background: #fff;
            border-bottom: 1px solid #eef2f6;
        }

        .user-details {
            background: #f0f4fa;
            padding: 12px;
            border-radius: 20px;
            font-size: 13px;
        }

        .logout-btn {
            margin-top: 12px;
            background: #ef4444;
            border: none;
            color: white;
            padding: 8px 16px;
            border-radius: 40px;
            cursor: pointer;
            width: 100%;
            transition: 0.2s;
        }

        .logout-btn:hover {
            background: #dc2626;
        }

        .rooms-header {
            padding: 20px 20px 8px 20px;
            display: flex;
            justify-content: space-between;
        }

        #addRoomBtn {
            background: none;
            border: none;
            font-size: 20px;
            cursor: pointer;
            color: #3b82f6;
            transition: 0.2s;
        }

        #addRoomBtn:hover {
            transform: scale(1.1);
        }

        .rooms-list {
            flex: 1;
            overflow-y: auto;
            padding: 0 12px 20px 12px;
        }

        .room-item {
            padding: 12px 16px;
            border-radius: 20px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            background: #f8fafc;
            margin-bottom: 6px;
            transition: 0.2s;
        }

        .room-item:hover {
            background: #eef2ff;
        }

        .room-item.active {
            background: #3b82f6;
            color: white;
        }

        .chat-area {
            flex: 1;
            display: flex;
            flex-direction: column;
            background: #ffffff;
        }

        .chat-header {
            padding: 18px 24px;
            border-bottom: 1px solid #eef2f8;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .help-btn {
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            padding: 8px;
            border-radius: 40px;
            transition: 0.2s;
        }

        .help-btn:hover {
            background: #f0f4fa;
            transform: scale(1.05);
        }

        .messages-container {
            flex: 1;
            overflow-y: auto;
            padding: 20px 24px;
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .message {
            max-width: 75%;
            display: flex;
            flex-direction: column;
            animation: fadeSlideUp 0.2s ease;
        }

        .message.own {
            align-self: flex-end;
        }

        .message.other {
            align-self: flex-start;
        }

        .message-bubble {
            padding: 10px 16px;
            border-radius: 24px;
            word-wrap: break-word;
        }

        .own .message-bubble {
            background: #3b82f6;
            color: white;
        }

        .other .message-bubble {
            background: #f1f5f9;
            color: #1e293b;
        }

        .message-media {
            max-width: 300px;
            max-height: 300px;
            border-radius: 16px;
            margin: 8px 0;
            cursor: pointer;
        }

        .message-video {
            max-width: 300px;
            border-radius: 16px;
        }

        .file-attachment {
            display: flex;
            align-items: center;
            gap: 12px;
            background: rgba(0,0,0,0.05);
            padding: 10px;
            border-radius: 16px;
            text-decoration: none;
            color: inherit;
        }

        .sticker {
            font-size: 48px;
            display: inline-block;
        }

        .message-meta {
            font-size: 10px;
            margin: 4px 12px;
            opacity: 0.7;
            display: flex;
            gap: 12px;
        }

        .input-area {
            background: white;
            border-top: 1px solid #eef2f6;
            padding: 18px 24px;
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        #messageInput {
            flex: 1;
            padding: 12px 20px;
            border: 1px solid #e2e8f0;
            border-radius: 40px;
            font-size: 15px;
        }

        #messageInput:focus {
            outline: none;
            border-color: #3b82f6;
        }

        .media-buttons {
            display: flex;
            gap: 8px;
        }

        .media-btn {
            background: #f0f4fa;
            border: none;
            width: 44px;
            height: 44px;
            border-radius: 44px;
            cursor: pointer;
            font-size: 20px;
            transition: 0.2s;
        }

        .media-btn:hover {
            background: #e2e8f0;
            transform: scale(1.05);
        }

        #sendBtn {
            background: #3b82f6;
            border: none;
            color: white;
            padding: 0 24px;
            height: 44px;
            border-radius: 44px;
            font-weight: 600;
            cursor: pointer;
            transition: 0.2s;
        }

        #sendBtn:hover {
            background: #2563eb;
        }

        .system-message {
            text-align: center;
            font-size: 12px;
            color: #6c7a89;
            background: #f1f5f9;
            padding: 6px 12px;
            border-radius: 30px;
            width: fit-content;
            margin: 6px auto;
        }

        .sticker-picker {
            position: fixed;
            bottom: 100px;
            right: 20px;
            background: white;
            border-radius: 28px;
            padding: 16px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            display: none;
            grid-template-columns: repeat(6, 1fr);
            gap: 12px;
            z-index: 100;
        }

        .sticker-picker.show {
            display: grid;
        }

        .sticker-option {
            font-size: 32px;
            cursor: pointer;
            transition: 0.1s;
            text-align: center;
        }

        .sticker-option:hover {
            transform: scale(1.2);
        }

        /* МОДАЛЬНОЕ ОКНО СПРАВКИ */
        .help-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            backdrop-filter: blur(4px);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 1001;
        }

        .help-modal.show {
            display: flex;
        }

        .help-content {
            background: white;
            border-radius: 40px;
            max-width: 550px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
            padding: 32px;
            animation: fadeInUp 0.3s ease;
        }

        .help-content h2 {
            font-size: 28px;
            margin-bottom: 8px;
            color: #333;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .help-content h3 {
            font-size: 18px;
            margin: 20px 0 10px 0;
            color: #667eea;
        }

        .help-content p {
            color: #555;
            line-height: 1.5;
            margin-bottom: 12px;
        }

        .help-section {
            border-bottom: 1px solid #eef2f6;
            padding-bottom: 16px;
            margin-bottom: 16px;
        }

        .shortcut {
            background: #f0f4fa;
            padding: 6px 12px;
            border-radius: 20px;
            font-family: monospace;
            font-size: 13px;
            display: inline-block;
            margin: 4px 4px 0 0;
        }

        .close-help {
            background: #667eea;
            color: white;
            border: none;
            padding: 12px 24px;
            border-radius: 40px;
            font-size: 16px;
            cursor: pointer;
            width: 100%;
            margin-top: 20px;
            transition: 0.2s;
        }

        .close-help:hover {
            background: #5a67d8;
            transform: scale(0.98);
        }

        @keyframes fadeSlideUp {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @media (max-width: 720px) {
            .messenger { flex-direction: column; }
            .sidebar { width: 100%; max-height: 260px; }
            .rooms-list { display: flex; overflow-x: auto; gap: 8px; }
            .room-item { min-width: 110px; }
            .media-buttons { order: -1; width: 100%; justify-content: center; }
            .welcome-card, .register-card, .login-card { padding: 40px 24px; }
            .welcome-card h1 { font-size: 36px; }
            .welcome-btn { padding: 12px 24px; font-size: 16px; }
        }
    </style>
</head>
<body>

<!-- ЭКРАН ПРИВЕТСТВИЯ -->
<div class="welcome-screen" id="welcomeScreen">
    <div class="welcome-card">
        <button class="help-icon" id="helpBtnWelcome">❓</button>
        <h1>✨ RoomTalk ✨</h1>
        <p>Мессенджер с фото, видео, файлами и стикерами!</p>
        <button class="welcome-btn" id="welcomeRegisterBtn">📝 Создать аккаунт</button>
        <button class="welcome-btn outline" id="welcomeLoginBtn">🔐 Войти</button>
    </div>
</div>

<!-- ЭКРАН РЕГИСТРАЦИИ -->
<div class="register-screen" id="registerScreen" style="display: none;">
    <div class="register-card">
        <button class="help-icon" id="helpBtnRegister">❓</button>
        <h2>📝 Регистрация</h2>
        <div class="input-group">
            <input type="text" id="regName" placeholder="Имя *">
        </div>
        <div class="input-group">
            <input type="text" id="regSurname" placeholder="Фамилия (необязательно)">
            <span class="optional-hint">Можно оставить пустым</span>
        </div>
        <div class="input-group">
            <input type="password" id="regPassword" placeholder="Пароль (латиница+цифры) *">
        </div>
        <span class="error-message" id="regPasswordError"></span>
        <button class="register-btn" id="createAccountBtn">Создать аккаунт</button>
        <div class="switch-form"><a id="switchToLoginFromReg">Уже есть аккаунт? Войти</a></div>
    </div>
</div>

<!-- ЭКРАН ВХОДА -->
<div class="login-screen" id="loginScreen" style="display: none;">
    <div class="login-card">
        <button class="help-icon" id="helpBtnLogin">❓</button>
        <h2>🔐 Вход</h2>
        <div class="input-group"><input type="text" id="loginName" placeholder="Имя"></div>
        <div class="input-group"><input type="text" id="loginSurname" placeholder="Фамилия (если есть)"></div>
        <div class="input-group"><input type="password" id="loginPassword" placeholder="Пароль"></div>
        <span class="error-message" id="loginError"></span>
        <button class="login-btn" id="doLoginBtn">Войти</button>
        <div class="switch-form"><a id="switchToRegFromLogin">Нет аккаунта? Создать</a></div>
    </div>
</div>

<!-- ОСНОВНОЙ МЕССЕНДЖЕР -->
<div class="messenger" id="messengerApp">
    <div class="sidebar">
        <div class="user-info">
            <div class="user-details" id="userProfileDisplay"></div>
            <button class="logout-btn" id="logoutBtn">🚪 Выйти</button>
        </div>
        <div class="rooms-header">
            <h4>📌 Комнаты</h4>
            <button id="addRoomBtn">+</button>
        </div>
        <div class="rooms-list" id="roomsList"></div>
    </div>

    <div class="chat-area">
        <div class="chat-header">
            <h2 id="currentRoomTitle">💬 Чат</h2>
            <button class="help-btn" id="helpBtnChat">❓</button>
        </div>
        <div class="messages-container" id="messagesContainer"></div>
        <div class="input-area">
            <input type="text" id="messageInput" placeholder="Сообщение или описание медиа...">
            <div class="media-buttons">
                <button class="media-btn" id="stickerBtn" title="Стикеры">😊</button>
                <button class="media-btn" id="photoBtn" title="Фото">📷</button>
                <button class="media-btn" id="videoBtn" title="Видео">🎥</button>
                <button class="media-btn" id="fileBtn" title="Файл">📎</button>
            </div>
            <button id="sendBtn">➤</button>
        </div>
    </div>
</div>

<!-- МОДАЛЬНОЕ ОКНО СПРАВКИ -->
<div class="help-modal" id="helpModal">
    <div class="help-content">
        <h2>❓ Как пользоваться RoomTalk</h2>
        
        <div class="help-section">
            <h3>📝 1. Начало работы</h3>
            <p>• Создайте аккаунт — укажите <strong>имя</strong> (обязательно) и <strong>фамилию</strong> (по желанию).</p>
            <p>• Пароль должен состоять только из <strong>латинских букв и цифр</strong> (например: myPass123).</p>
            <p>• После регистрации вы попадёте в главный чат.</p>
        </div>

        <div class="help-section">
            <h3>💬 2. Отправка сообщений</h3>
            <p>• Напишите текст в нижнее поле и нажмите <strong>➤ Отправить</strong> или клавишу <span class="shortcut">Enter</span>.</p>
            <p>• Ваши сообщения будут синими, сообщения других — серыми.</p>
        </div>

        <div class="help-section">
            <h3>📎 3. Мультимедиа</h3>
            <p><strong>📷 Фото</strong> — выберите изображение, добавьте описание (по желанию) и отправьте. Фото можно увеличить кликом.</p>
            <p><strong>🎥 Видео</strong> — отправьте видеофайл, оно будет проигрываться прямо в чате.</p>
            <p><strong>📎 Файл</strong> — отправьте любой документ (PDF, ZIP, DOC и т.д.). Ссылка на скачивание появится в чате.</p>
            <p><strong>😊 Стикеры</strong> — нажмите на кнопку стикеров, выберите понравившийся смайлик → он отправится мгновенно.</p>
        </div>

        <div class="help-section">
            <h3>🏠 4. Комнаты</h3>
            <p>• <strong>+</strong> — создать новую комнату (у каждой комнаты своя история сообщений).</p>
            <p>• <strong>🗑️</strong> — удалить комнату (все сообщения в ней будут стёрты навсегда).</p>
            <p>• Клик по названию комнаты — переключиться между ними.</p>
        </div>

        <div class="help-section">
            <h3>💾 5. Сохранение данных</h3>
            <p>• Все сообщения, фото, видео и файлы сохраняются в <strong>localStorage браузера</strong>.</p>
            <p>• Вы можете закрыть страницу, перезагрузить компьютер — ничего не пропадёт.</p>
            <p>• <strong>Важно:</strong> данные привязаны к конкретному браузеру на конкретном устройстве. В другом браузере будет новый аккаунт.</p>
        </div>

        <div class="help-section">
            <h3>🚪 6. Выход и вход</h3>
            <p>• Кнопка <strong>«Выйти из аккаунта»</strong> — возврат на экран приветствия.</p>
            <p>• При повторном входе используйте те же имя, фамилию и пароль.</p>
        </div>

        <button class="close-help" id="closeHelpBtn">Понятно, спасибо! ✨</button>
    </div>
</div>

<div class="sticker-picker" id="stickerPicker">
    <div class="sticker-option">😀</div><div class="sticker-option">😂</div><div class="sticker-option">🥰</div>
    <div class="sticker-option">😎</div><div class="sticker-option">🔥</div><div class="sticker-option">💯</div>
    <div class="sticker-option">🎉</div><div class="sticker-option">❤️</div><div class="sticker-option">👍</div>
    <div class="sticker-option">🤔</div><div class="sticker-option">😭</div><div class="sticker-option">😡</div>
    <div class="sticker-option">🐱</div><div class="sticker-option">🐶</div><div class="sticker-option">⭐</div>
    <div class="sticker-option">🍕</div><div class="sticker-option">🎸</div><div class="sticker-option">⚽</div>
</div>

<script>
    // ========== ХРАНИЛИЩЕ ==========
    const STORAGE_USERS_KEY = 'roomtalk_users';
    const STORAGE_CURRENT_USER_KEY = 'roomtalk_current_user';
    const STORAGE_ROOMS_KEY = 'roomtalk_rooms';
    
    let rooms = [];
    let currentUser = null;
    let currentRoomId = null;
    let pendingMedia = null;

    function generateId() { return Date.now() + '-' + Math.random().toString(36).substring(2, 8); }
    function isValidPassword(pwd) { return /^[a-zA-Z0-9]+$/.test(pwd); }

    function getUsers() { return JSON.parse(localStorage.getItem(STORAGE_USERS_KEY) || '[]'); }
    function saveUsers(users) { localStorage.setItem(STORAGE_USERS_KEY, JSON.stringify(users)); }
    
    function registerUserDb(name, surname, password) {
        const users = getUsers();
        const normalizedSurname = surname || '';
        const existing = users.find(u => u.name === name && (u.surname || '') === normalizedSurname);
        if (existing) return null;
        
        const newUser = { 
            id: generateId(), 
            name: name, 
            surname: normalizedSurname, 
            password, 
            createdAt: Date.now() 
        };
        users.push(newUser);
        saveUsers(users);
        return newUser;
    }
    
    function loginUserDb(name, surname, password) {
        const users = getUsers();
        const normalizedSurname = surname || '';
        return users.find(u => u.name === name && (u.surname || '') === normalizedSurname && u.password === password);
    }
    
    function setCurrentUser(user) { localStorage.setItem(STORAGE_CURRENT_USER_KEY, JSON.stringify(user)); currentUser = user; }
    function getCurrentUser() { return JSON.parse(localStorage.getItem(STORAGE_CURRENT_USER_KEY) || 'null'); }
    function clearCurrentUser() { localStorage.removeItem(STORAGE_CURRENT_USER_KEY); currentUser = null; }
    
    function getDisplayName(user) {
        if (user.surname && user.surname.trim() !== '') {
            return `${user.name} ${user.surname}`;
        }
        return user.name;
    }
    
    function loadRooms() {
        const stored = localStorage.getItem(STORAGE_ROOMS_KEY);
        rooms = stored ? JSON.parse(stored) : [{ id: 'room_main', name: 'Общий чат' }, { id: 'room_tech', name: '💻 Технологии' }];
        if (!rooms.length) rooms = [{ id: 'room_default', name: 'Основная' }];
        saveRooms();
    }
    function saveRooms() { localStorage.setItem(STORAGE_ROOMS_KEY, JSON.stringify(rooms)); }
    
    function getMessages(roomId) { return JSON.parse(localStorage.getItem(`messages_${roomId}`) || '[]'); }
    function saveMessages(roomId, msgs) { localStorage.setItem(`messages_${roomId}`, JSON.stringify(msgs)); }
    
    function addMessage(roomId, msg) {
        const msgs = getMessages(roomId);
        msgs.push(msg);
        saveMessages(roomId, msgs);
        if (currentRoomId === roomId) renderMessages();
    }
    
    function addSystemMessage(roomId, text) {
        addMessage(roomId, { id: generateId(), type: 'system', text, timestamp: Date.now() });
    }
    
    function addTextMessage(roomId, text, sender) {
        addMessage(roomId, { id: generateId(), type: 'text', text, sender, timestamp: Date.now() });
    }
    
    function addMediaMessage(roomId, mediaType, mediaData, caption, sender) {
        addMessage(roomId, { id: generateId(), type: mediaType, mediaData, caption, sender, timestamp: Date.now() });
    }
    
    function renderMessages() {
        const container = document.getElementById('messagesContainer');
        if (!container || !currentRoomId) return;
        const messages = getMessages(currentRoomId);
        if (!messages.length) { 
            container.innerHTML = '<div class="system-message">💬 Напишите первое сообщение!</div>'; 
            return; 
        }
        
        let html = '';
        for (const msg of messages) {
            if (msg.type === 'system') {
                html += `<div class="system-message">📢 ${escapeHtml(msg.text)}</div>`;
                continue;
            }
            const isOwn = msg.sender === getDisplayName(currentUser);
            const timeStr = new Date(msg.timestamp).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
            
            let content = '';
            
            if (msg.type === 'text') {
                content = `<div class="message-bubble">${escapeHtml(msg.text)}</div>`;
            } 
            else if (msg.type === 'sticker') {
                content = `<div class="sticker">${msg.mediaData}</div>`;
            } 
            else if (msg.type === 'photo') {
                content = `<img src="${msg.mediaData}" class="message-media" onclick="window.open(this.src)" alt="photo">`;
                if (msg.caption) content += `<div class="message-bubble" style="margin-top:8px">${escapeHtml(msg.caption)}</div>`;
            } 
            else if (msg.type === 'video') {
                content = `<video controls class="message-video"><source src="${msg.mediaData}"></video>`;
                if (msg.caption) content += `<div class="message-bubble" style="margin-top:8px">${escapeHtml(msg.caption)}</div>`;
            } 
            else if (msg.type === 'file') {
                content = `<a href="${msg.mediaData}" download class="file-attachment">📄 ${escapeHtml(msg.caption || 'Файл')}</a>`;
            }
            
            html += `
                <div class="message ${isOwn ? 'own' : 'other'}">
                    ${content}
                    <div class="message-meta">
                        <span>${escapeHtml(msg.sender)}</span>
                        <span>${timeStr}</span>
                    </div>
                </div>
            `;
        }
        container.innerHTML = html;
        container.scrollTop = container.scrollHeight;
    }
    
    function escapeHtml(str) { 
        if (!str) return ''; 
        return str.replace(/[&<>]/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;' }[m])); 
    }
    
    function renderRoomsList() {
        const container = document.getElementById('roomsList');
        if (!container) return;
        container.innerHTML = rooms.map(room => `
            <div class="room-item ${currentRoomId === room.id ? 'active' : ''}" data-id="${room.id}">
                <span>${escapeHtml(room.name)}</span>
                <button class="delete-room" data-id="${room.id}">🗑️</button>
            </div>
        `).join('');
        
        document.querySelectorAll('.room-item').forEach(el => {
            const id = el.dataset.id;
            el.addEventListener('click', (e) => { if (!e.target.classList.contains('delete-room')) switchRoom(id); });
            el.querySelector('.delete-room')?.addEventListener('click', (e) => { e.stopPropagation(); deleteRoomById(id); });
        });
    }
    
    function switchRoom(roomId) {
        if (!rooms.find(r => r.id === roomId)) return;
        currentRoomId = roomId;
        document.getElementById('currentRoomTitle').innerHTML = `💬 ${escapeHtml(rooms.find(r => r.id === roomId).name)}`;
        renderRoomsList();
        renderMessages();
        localStorage.setItem('roomtalk_last_room', roomId);
    }
    
    function createNewRoom() {
        let name = prompt('Название комнаты:', 'Новая комната');
        if (!name) return;
        name = name.trim().slice(0, 28);
        if (!name) name = 'Комната';
        const newId = generateId();
        rooms.push({ id: newId, name });
        saveRooms();
        addSystemMessage(newId, `✨ Создана комната "${name}"`);
        renderRoomsList();
        switchRoom(newId);
    }
    
    function deleteRoomById(roomId) {
        if (rooms.length === 1) { alert('Нельзя удалить последнюю комнату'); return; }
        if (!confirm('Удалить комнату? Все сообщения будут стёрты.')) return;
        localStorage.removeItem(`messages_${roomId}`);
        rooms = rooms.filter(r => r.id !== roomId);
        saveRooms();
        if (currentRoomId === roomId) switchRoom(rooms[0].id);
        else renderRoomsList();
    }
    
    function sendCurrentMessage() {
        if (!currentRoomId) return;
        const input = document.getElementById('messageInput');
        const text = input.value.trim();
        const sender = getDisplayName(currentUser);
        
        if (pendingMedia) {
            addMediaMessage(currentRoomId, pendingMedia.type, pendingMedia.data, text || pendingMedia.caption, sender);
            pendingMedia = null;
            input.value = '';
        } else if (text) {
            addTextMessage(currentRoomId, text, sender);
            input.value = '';
        }
    }
    
    function selectFile(type) {
        const input = document.createElement('input');
        input.type = 'file';
        if (type === 'photo') input.accept = 'image/*';
        else if (type === 'video') input.accept = 'video/*';
        else input.accept = '*/*';
        
        input.onchange = (e) => {
            const file = e.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                pendingMedia = { type, data: ev.target.result, caption: file.name };
                document.getElementById('messageInput').placeholder = `Введите описание для ${type === 'photo' ? 'фото' : type === 'video' ? 'видео' : 'файла'}...`;
                document.getElementById('messageInput').focus();
            };
            reader.readAsDataURL(file);
        };
        input.click();
    }
    
    function showStickers() {
        const picker = document.getElementById('stickerPicker');
        picker.classList.toggle('show');
        if (picker.classList.contains('show')) {
            setTimeout(() => document.addEventListener('click', function closePicker(e) {
                if (!picker.contains(e.target) && e.target.id !== 'stickerBtn') {
                    picker.classList.remove('show');
                    document.removeEventListener('click', closePicker);
                }
            }), 0);
        }
    }
    
    function addSticker(sticker) {
        addMediaMessage(currentRoomId, 'sticker', sticker, '', getDisplayName(currentUser));
        document.getElementById('stickerPicker').classList.remove('show');
    }
    
    // ========== АВТОРИЗАЦИЯ ==========
    function showWelcome() {
        document.getElementById('welcomeScreen').style.display = 'flex';
        document.getElementById('registerScreen').style.display = 'none';
        document.getElementById('loginScreen').style.display = 'none';
        document.getElementById('messengerApp').classList.remove('visible');
    }
    function showRegister() {
        document.getElementById('welcomeScreen').style.display = 'none';
        document.getElementById('registerScreen').style.display = 'flex';
        document.getElementById('loginScreen').style.display = 'none';
        document.getElementById('regPasswordError').innerText = '';
    }
    function showLogin() {
        document.getElementById('welcomeScreen').style.display = 'none';
        document.getElementById('registerScreen').style.display = 'none';
        document.getElementById('loginScreen').style.display = 'flex';
        document.getElementById('loginError').innerText = '';
    }
    
    function registerUser() {
        const name = document.getElementById('regName').value.trim();
        const surname = document.getElementById('regSurname').value.trim();
        const password = document.getElementById('regPassword').value;
        
        if (!name) { 
            alert('Пожалуйста, укажите имя'); 
            return; 
        }
        if (!isValidPassword(password)) { 
            document.getElementById('regPasswordError').innerText = '❌ Только латинские буквы и цифры!'; 
            return; 
        }
        if (password.length < 3) {
            document.getElementById('regPasswordError').innerText = '❌ Пароль должен быть не менее 3 символов';
            return;
        }
        
        const user = registerUserDb(name, surname, password);
        if (user) { 
            setCurrentUser(user); 
            startMessenger(); 
        } else {
            alert('Пользователь с таким именем уже существует');
        }
    }
    
    function loginUser() {
        const name = document.getElementById('loginName').value.trim();
        const surname = document.getElementById('loginSurname').value.trim();
        const password = document.getElementById('loginPassword').value;
        
        if (!name) {
            document.getElementById('loginError').innerText = 'Введите имя';
            return;
        }
        
        const user = loginUserDb(name, surname, password);
        if (user) { 
            setCurrentUser(user); 
            startMessenger(); 
        } else {
            document.getElementById('loginError').innerText = '❌ Неверные данные. Проверьте имя, фамилию и пароль.';
        }
    }
    
    function startMessenger() {
        currentUser = getCurrentUser();
        if (!currentUser) return;
        loadRooms();
        const lastRoom = localStorage.getItem('roomtalk_last_room');
        currentRoomId = lastRoom && rooms.find(r => r.id === lastRoom) ? lastRoom : rooms[0]?.id;
        
        document.getElementById('userProfileDisplay').innerHTML = `<p><strong>👤 ${escapeHtml(getDisplayName(currentUser))}</strong></p>`;
        
        document.getElementById('welcomeScreen').style.display = 'none';
        document.getElementById('registerScreen').style.display = 'none';
        document.getElementById('loginScreen').style.display = 'none';
        document.getElementById('messengerApp').classList.add('visible');
        renderRoomsList();
        if (currentRoomId) switchRoom(currentRoomId);
    }
    
    function logout() { clearCurrentUser(); showWelcome(); }
    
    function checkSession() {
        const user = getCurrentUser();
        if (user) { currentUser = user; startMessenger(); }
        else showWelcome();
    }
    
    // СПРАВКА
    function showHelp() {
        document.getElementById('helpModal').classList.add('show');
    }
    
    function closeHelp() {
        document.getElementById('helpModal').classList.remove('show');
    }
    
    // ИНИЦИАЛИЗАЦИЯ
    document.addEventListener('DOMContentLoaded', () => {
        checkSession();
        
        // Кнопки справки на всех экранах
        document.getElementById('helpBtnWelcome')?.addEventListener('click', showHelp);
        document.getElementById('helpBtnRegister')?.addEventListener('click', showHelp);
        document.getElementById('helpBtnLogin')?.addEventListener('click', showHelp);
        document.getElementById('helpBtnChat')?.addEventListener('click', showHelp);
        document.getElementById('closeHelpBtn')?.addEventListener('click', closeHelp);
        document.getElementById('helpModal')?.addEventListener('click', (e) => {
            if (e.target === document.getElementById('helpModal')) closeHelp();
        });
        
        // Кнопки навигации
        document.getElementById('welcomeRegisterBtn')?.addEventListener('click', showRegister);
        document.getElementById('welcomeLoginBtn')?.addEventListener('click', showLogin);
        document.getElementById('createAccountBtn')?.addEventListener('click', registerUser);
        document.getElementById('doLoginBtn')?.addEventListener('click', loginUser);
        document.getElementById('switchToLoginFromReg')?.addEventListener('click', showLogin);
        document.getElementById('switchToRegFromLogin')?.addEventListener('click', showRegister);
        document.getElementById('logoutBtn')?.addEventListener('click', logout);
        
        // Основные функции
        document.getElementById('sendBtn')?.addEventListener('click', sendCurrentMessage);
        document.getElementById('messageInput')?.addEventListener('keypress', (e) => { if (e.key === 'Enter') sendCurrentMessage(); });
        document.getElementById('addRoomBtn')?.addEventListener('click', createNewRoom);
        document.getElementById('photoBtn')?.addEventListener('click', () => selectFile('photo'));
        document.getElementById('videoBtn')?.addEventListener('click', () => selectFile('video'));
        document.getElementById('fileBtn')?.addEventListener('click', () => selectFile('file'));
        document.getElementById('stickerBtn')?.addEventListener('click', showStickers);
        
        // Стикеры
        document.querySelectorAll('.sticker-option').forEach(el => {
            el.addEventListener('click', () => addSticker(el.innerText));
        });
    });
</script>
</body>
</html>
