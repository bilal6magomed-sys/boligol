<!DOCTYPE html>  
<html>  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Boli.Gol</title>  
    <style>  
        *{margin:0;padding:0;box-sizing:border-box;font-family:sans-serif}  
        body{background:#0b141a;color:#fff;height:100vh;display:flex;justify-content:center;align-items:center}  
        .app{width:100%;max-width:420px;height:100vh;max-height:800px;background:#0b141a;display:flex;flex-direction:column}  
        .header{background:#1a2a3a;padding:15px 20px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #2a3a4a}  
        .header h1{font-size:22px;background:linear-gradient(135deg,#f7971e,#ffd200);-webkit-background-clip:text;-webkit-text-fill-color:transparent}  
        .header .user-info{display:flex;align-items:center;gap:10px;font-size:13px}  
        .logout-btn{background:0;border:0;color:#e74c3c;font-size:18px;cursor:pointer}  
        .auth-screen{flex:1;display:flex;flex-direction:column;justify-content:center;padding:30px 24px;background:linear-gradient(160deg,#0b141a,#1a2a3a)}  
        .auth-screen .logo{text-align:center;margin-bottom:30px}  
        .auth-screen .logo h1{font-size:42px;background:linear-gradient(135deg,#f7971e,#ffd200);-webkit-background-clip:text;-webkit-text-fill-color:transparent}  
        .auth-screen .logo p{color:#6b7f8e;font-size:14px}  
        .auth-box{background:#1a2a3a;border-radius:20px;padding:24px}  
        .auth-box input{width:100%;padding:14px 16px;margin:6px 0;border-radius:14px;border:2px solid #2a3a4a;background:#0b141a;color:#fff;font-size:16px}  
        .auth-box input:focus{border-color:#f7971e;outline:0}  
        .auth-box .btn{width:100%;padding:14px;margin:6px 0;border-radius:14px;border:0;font-size:17px;font-weight:700;cursor:pointer}  
        .auth-box .btn:active{transform:scale(.97)}  
        .btn-register{background:linear-gradient(135deg,#f7971e,#ffd200);color:#0b141a}  
        .btn-login{background:linear-gradient(135deg,#00b894,#00cec9);color:#fff}  
        .auth-box .error{color:#e74c3c;text-align:center;font-size:14px;margin-top:8px;min-height:20px}  
        .auth-box .divider{text-align:center;color:#6b7f8e;font-size:13px;margin:4px 0}  
        .main-screen{flex:1;display:none;flex-direction:column}  
        .main-screen.active{display:flex}  
        .tabs{flex:1;display:flex;flex-direction:column;overflow:hidden}  
        .tab-content{flex:1;display:none;overflow-y:auto;padding:10px 16px}  
        .tab-content.active{display:block}  
        .contact-item,.chat-item{display:flex;align-items:center;padding:12px 14px;background:#1a2a3a;border-radius:14px;margin-bottom:8px;cursor:pointer;gap:12px}  
        .contact-item:active,.chat-item:active{background:#2a3a4a;transform:scale(.98)}  
        .contact-item .avatar,.chat-item .avatar{width:44px;height:44px;border-radius:50%;background:linear-gradient(135deg,#f7971e,#ffd200);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:18px;color:#0b141a;flex-shrink:0}  
        .contact-item .info,.chat-item .info{flex:1;min-width:0}  
        .contact-item .info .name,.chat-item .info .name{font-weight:600;font-size:15px}  
        .contact-item .info .preview,.chat-item .info .preview{font-size:13px;color:#6b7f8e}  
        .status-dot{width:8px;height:8px;border-radius:50%;display:inline-block;margin-left:6px}  
        .status-dot.online{background:#2ecc71}  
        .status-dot.offline{background:#6b7f8e}  
        .empty-state{text-align:center;color:#6b7f8e;padding:40px 0}  
        .chat-view{display:none;flex-direction:column;flex:1;background:#0b141a}  
        .chat-view.active{display:flex}  
        .chat-view .chat-header{background:#1a2a3a;padding:12px 16px;display:flex;align-items:center;gap:12px;border-bottom:1px solid #2a3a4a}  
        .chat-view .chat-header .back{font-size:24px;cursor:pointer;color:#f7971e;font-weight:700}  
        .chat-view .chat-header .chat-name{flex:1;font-weight:600;font-size:17px}  
        .chat-view .chat-header .call-btn{font-size:22px;cursor:pointer;background:0;border:0;color:#f7971e}  
        .chat-view .messages{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:6px}  
        .chat-view .messages .msg{max-width:80%;padding:10px 14px;border-radius:18px;font-size:15px;animation:fadeIn .2s ease}  
        @keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}  
        .chat-view .messages .msg.own{align-self:flex-end;background:linear-gradient(135deg,#f7971e,#ffd200);color:#0b141a;border-bottom-right-radius:4px}  
        .chat-view .messages .msg.other{align-self:flex-start;background:#1a2a3a;color:#fff;border-bottom-left-radius:4px}  
        .chat-view .messages .msg .time{font-size:11px;opacity:.6;margin-top:4px}  
        .chat-view .input-area{display:flex;gap:8px;padding:10px 16px;background:#1a2a3a;border-top:1px solid #2a3a4a}  
        .chat-view .input-area input{flex:1;padding:12px 16px;border-radius:24px;border:2px solid #2a3a4a;background:#0b141a;color:#fff;font-size:15px}  
        .chat-view .input-area input:focus{border-color:#f7971e;outline:0}  
        .chat-view .input-area button{padding:12px 20px;border-radius:24px;border:0;background:linear-gradient(135deg,#f7971e,#ffd200);color:#0b141a;font-weight:700;font-size:18px;cursor:pointer}  
        .bottom-nav{display:flex;background:#1a2a3a;border-top:1px solid #2a3a4a;padding:6px 0 10px}  
        .bottom-nav .nav-item{flex:1;display:flex;flex-direction:column;align-items:center;gap:2px;background:0;border:0;color:#6b7f8e;font-size:10px;cursor:pointer;padding:4px 0}  
        .bottom-nav .nav-item .icon{font-size:24px}  
        .bottom-nav .nav-item.active{color:#f7971e}  
        .toast{position:fixed;bottom:80px;left:50%;transform:translateX(-50%);background:#1a2a3a;color:#fff;padding:10px 20px;border-radius:30px;font-size:14px;display:none;z-index:100;max-width:90%;text-align:center;border:1px solid #2a3a4a;animation:slideUp .3s ease}  
        @keyframes slideUp{from{opacity:0;transform:translateX(-50%) translateY(20px)}to{opacity:1;transform:translateX(-50%) translateY(0)}}  
        .ai-btn{background:linear-gradient(135deg,#6c5ce7,#a29bfe);color:#fff;border:0;border-radius:12px;padding:12px 20px;margin:6px 0;cursor:pointer;font-weight:600;width:100%}  
        .ai-btn:active{transform:scale(.97)}  
        .password-hint{color:#6b7f8e;font-size:11px;text-align:right;margin-top:-4px;margin-bottom:6px}  
        @media(max-width:420px){.app{max-height:100vh}}  
    </style>  
</head>  
<body>  
<div class="app" id="app">  
    <div class="toast" id="t"></div>  
    <div class="header" id="h" style="display:none"><h1>Boli.Gol</h1><div class="user-info"><span id="un">User</span><button class="logout-btn" id="lo">✕</button></div></div>  
    <div class="auth-screen" id="as">  
        <div class="logo"><h1>Boli.Gol</h1><p>Войди или создай аккаунт</p></div>  
        <div class="auth-box">  
            <input type="text" id="loginInput" placeholder="Логин (от 3 символов)">  
            <input type="password" id="passwordInput" placeholder="Пароль (от 4 символов)">  
            <div class="password-hint" id="passHint">Минимум 4 символа</div>  
              
            <button class="btn btn-register" id="registerBtn">🚀 Создать аккаунт</button>  
            <div class="divider">— или —</div>  
            <button class="btn btn-login" id="loginBtn">🔓 Войти</button>  
              
            <div class="error" id="authError"></div>  
        </div>  
    </div>  
    <div class="main-screen" id="ms">  
        <div class="tabs">  
            <div class="tab-content active" id="tc"><div id="cl"><div class="empty-state"><p>Нет чатов</p><button class="ai-btn" id="aiChatBtn">🤖 Чат с ИИ</button></div></div></div>  
            <div class="tab-content" id="tco"><div style="margin-bottom:12px"><input type="text" id="searchInput" placeholder="Поиск по логину..."></div><div id="contactsList"><div class="empty-state"><p>Нет других пользователей</p></div></div></div>  
            <div class="tab-content" id="tca"><div id="callsList"><div class="empty-state"><p>Нет звонков</p></div></div></div>  
        </div>  
        <div class="bottom-nav">  
            <button class="nav-item active" data-tab="tc"><span class="icon">💬</span>Чаты</button>  
            <button class="nav-item" data-tab="tco"><span class="icon">👤</span>Контакты</button>  
            <button class="nav-item" data-tab="tca"><span class="icon">📞</span>Звонки</button>  
        </div>  
    </div>  
    <div class="chat-view" id="cv">  
        <div class="chat-header"><span class="back" id="chatBack"><</span><span class="chat-name" id="chatName">Чат</span><button class="call-btn" id="chatCallBtn">📞</button></div>  
        <div class="messages" id="chatMessages"><div class="empty-state"><p>Напишите сообщение</p></div></div>  
        <div class="input-area"><input type="text" id="msgInput" placeholder="Сообщение..."><button id="sendBtn">➤</button></div>  
    </div>  
</div>  
<script>  
const DB = {  
    get(key) {  
        try { return JSON.parse(localStorage.getItem('bg_' + key)); } catch { return null; }  
    },  
    set(key, val) {  
        localStorage.setItem('bg_' + key, JSON.stringify(val));  
    },  
    getUsers() { return this.get('users') || {}; },  
    saveUsers(u) { this.set('users', u); },  
    getMessages() { return this.get('messages') || {}; },  
    saveMessages(m) { this.set('messages', m); },  
    getCurrentUser() { return this.get('user'); },  
    setCurrentUser(u) { this.set('user', u); },  
    logout() { localStorage.removeItem('bg_user'); }  
};  
  
let state = {  
    user: DB.getCurrentUser(),  
    chat: null,  
    isAI: false  
};  
  
const $ = id => document.getElementById(id);  
const loginInput = $('loginInput');  
const passwordInput = $('passwordInput');  
const registerBtn = $('registerBtn');  
const loginBtn = $('loginBtn');  
const authError = $('authError');  
const passHint = $('passHint');  
const authScreen = $('as');  
const mainScreen = $('ms');  
const header = $('h');  
const userNameDisplay = $('un');  
const logoutBtn = $('lo');  
const chatsList = $('cl');  
const contactsList = $('contactsList');  
const callsList = $('callsList');  
const searchInput = $('searchInput');  
const chatView = $('cv');  
const chatBack = $('chatBack');  
const chatName = $('chatName');  
const chatMessages = $('chatMessages');  
const msgInput = $('msgInput');  
const sendBtn = $('sendBtn');  
const chatCallBtn = $('chatCallBtn');  
const toast = $('t');  
const aiChatBtn = $('aiChatBtn');  
  
let toastTimer = null;  
  
function showToast(text, duration = 2500) {  
    toast.textContent = text;  
    toast.style.display = 'block';  
    clearTimeout(toastTimer);  
    toastTimer = setTimeout(() => toast.style.display = 'none', duration);  
}  
  
passwordInput.addEventListener('input', function() {  
    const val = this.value;  
    if (val.length > 0 && val.length < 4) {  
        passHint.textContent = '⚠️ Минимум 4 символа (сейчас ' + val.length + ')';  
        passHint.style.color = '#e74c3c';  
    } else if (val.length >= 4) {  
        passHint.textContent = '✅ ' + val.length + ' символов';  
        passHint.style.color = '#2ecc71';  
    } else {  
        passHint.textContent = 'Минимум 4 символа';  
        passHint.style.color = '#6b7f8e';  
    }  
});  
  
registerBtn.addEventListener('click', function() {  
    const username = loginInput.value.trim();  
    const password = passwordInput.value.trim();  
    const users = DB.getUsers();  
      
    authError.textContent = '';  
      
    if (!username || !password) {  
        authError.textContent = 'Заполни все поля!';  
        return;  
    }  
    if (username.length < 3) {  
        authError.textContent = 'Логин минимум 3 символа!';  
        return;  
    }  
    if (password.length < 4) {  
        authError.textContent = 'Пароль минимум 4 символа!';  
        return;  
    }  
      
    if (users[username]) {  
        authError.textContent = 'Такой пользователь уже есть! Войди.';  
        return;  
    }  
      
    users[username] = password;  
    DB.saveUsers(users);  
    state.user = username;  
    DB.setCurrentUser(username);  
    showToast('✅ Аккаунт ' + username + ' создан!');  
    enterApp();  
});  
  
loginBtn.addEventListener('click', function() {  
    const username = loginInput.value.trim();  
    const password = passwordInput.value.trim();  
    const users = DB.getUsers();  
      
    authError.textContent = '';  
      
    if (!username || !password) {  
        authError.textContent = 'Заполни все поля!';  
        return;  
    }  
      
    if (!users[username]) {  
        authError.textContent = 'Пользователь не найден! Создай аккаунт.';  
        return;  
    }  
      
    if (users[username] !== password) {  
        authError.textContent = 'Неверный пароль!';  
        return;  
    }  
      
    state.user = username;  
    DB.setCurrentUser(username);  
    showToast('👋 Добро пожаловать, ' + username + '!');  
    enterApp();  
});  
  
loginInput.addEventListener('keydown', function(e) {  
    if (e.key === 'Enter') registerBtn.click();  
});  
passwordInput.addEventListener('keydown', function(e) {  
    if (e.key === 'Enter') registerBtn.click();  
});  
  
function enterApp() {  
    authScreen.style.display = 'none';  
    mainScreen.style.display = 'flex';  
    header.style.display = 'flex';  
    userNameDisplay.textContent = state.user;  
    loadContacts();  
    loadChats();  
    loadCalls();  
    switchTab('tc');  
}  
  
logoutBtn.addEventListener('click', function() {  
    if (confirm('Выйти?')) {  
        DB.logout();  
        state.user = null;  
        state.chat = null;  
        state.isAI = false;  
        mainScreen.style.display = 'none';  
        header.style.display = 'none';  
        authScreen.style.display = 'flex';  
        chatView.classList.remove('active');  
        showToast('До встречи!');  
    }  
});  
  
document.querySelectorAll('.nav-item').forEach(function(btn) {  
    btn.addEventListener('click', function() {  
        switchTab(this.dataset.tab);  
    });  
});  
  
function switchTab(tabId) {  
    document.querySelectorAll('.tab-content').forEach(function(t) {  
        t.classList.remove('active');  
    });  
    document.querySelectorAll('.nav-item').forEach(function(n) {  
        n.classList.remove('active');  
    });  
    const tab = document.getElementById(tabId);  
    if (tab) tab.classList.add('active');  
    const navBtn = document.querySelector('.nav-item[data-tab="' + tabId + '"]');  
    if (navBtn) navBtn.classList.add('active');  
    if (tabId === 'tc') loadChats();  
    if (tabId === 'tco') loadContacts();  
    if (tabId === 'tca') loadCalls();  
}  
  
function loadContacts() {  
    const users = DB.getUsers();  
    const current = state.user;  
    let html = '';  
    let found = false;  
    for (const u in users) {  
        if (u === current) continue;  
        found = true;  
        html += '<div class="contact-item" data-user="' + u + '"><div class="avatar">' + u[0].toUpperCase() + '</div><div class="info"><div class="name">' + u + '<span class="status-dot online"></span></div><div class="preview">Онлайн</div></div></div>';  
    }  
    if (!found) {  
        html = '<div class="empty-state"><p>Нет других пользователей</p><p style="font-size:13px;margin-top:8px;">Пригласи друзей!</p></div>';  
    }  
    contactsList.innerHTML = html;  
    contactsList.querySelectorAll('.contact-item').forEach(function(el) {  
        el.addEventListener('click', function() {  
            state.isAI = false;  
            openChat(this.dataset.user);  
        });  
    });  
}  
  
searchInput.addEventListener('input', function() {  
    const query = this.value.toLowerCase().trim();  
    const items = contactsList.querySelectorAll('.contact-item');  
    items.forEach(function(item) {  
        const name = item.dataset.user.toLowerCase();  
        item.style.display = name.includes(query) ? 'flex' : 'none';  
    });  
});  
  
function loadChats() {  
    const messages = DB.getMessages();  
    const current = state.user;  
    const users = DB.getUsers();  
    const chats = {};  
    for (const chatId in messages) {  
        if (chatId.includes(current)) {  
            const parts = chatId.split('__');  
            const other = parts[0] === current ? parts[1] : parts[0];  
            if (users[other] || other === 'ai') {  
                const msgs = messages[chatId];  
                if (msgs && msgs.length > 0) {  
                    chats[other] = { chatId: chatId, lastMsg: msgs[msgs.length - 1] };  
                }  
            }  
        }  
    }  
    let html = '';  
    const sorted = Object.keys(chats).sort(function(a, b) {  
        return chats[b].lastMsg.time - chats[a].lastMsg.time;  
    });  
    if (sorted.length === 0) {  
        html = '<div class="empty-state"><p>Нет чатов</p><button class="ai-btn" id="aiChatBtn2">🤖 Чат с ИИ</button></div>';  
    } else {  
        for (const other of sorted) {  
            const chat = chats[other];  
            const prev = chat.lastMsg.text || '';  
            const tm = chat.lastMsg.time ? new Date(chat.lastMsg.time).toLocaleTimeString('ru-RU', { hour: '2-digit', minute: '2-digit' }) : '';  
            const icon = other === 'ai' ? '🤖' : other[0].toUpperCase();  
            html += '<div class="chat-item" data-user="' + other + '"><div class="avatar" style="background:' + (other === 'ai' ? 'linear-gradient(135deg,#6c5ce7,#a29bfe)' : 'linear-gradient(135deg,#f7971e,#ffd200)') + '">' + icon + '</div><div class="info"><div class="name">' + (other === 'ai' ? '🤖 ИИ' : other) + '</div><div class="preview">' + prev + ' <span style="float:right;color:#6b7f8e;">' + tm + '</span></div></div></div>';  
        }  
        html += '<button class="ai-btn" id="aiChatBtn2" style="margin-top:12px;">🤖 Чат с ИИ</button>';  
    }  
    chatsList.innerHTML = html;  
    chatsList.querySelectorAll('.chat-item').forEach(function(el) {  
        el.addEventListener('click', function() {  
            const user = this.dataset.user;  
            if (user === 'ai') {  
                openAI();  
            } else {  
                state.isAI = false;  
                openChat(user);  
            }  
        });  
    });  
    const btn2 = document.getElementById('aiChatBtn2');  
    if (btn2) btn2.addEventListener('click', function() { openAI(); });  
}  
  
function openChat(other) {  
    state.chat = other;  
    state.isAI = false;  
    const chatId = [state.user, other].sort().join('__');  
    chatView.classList.add('active');  
    chatName.textContent = other;  
    msgInput.disabled = false;  
    msgInput.focus();  
    renderMessages(chatId, other);  
}  
  
function renderMessages(chatId, other) {  
    const messages = DB.getMessages();  
    const msgs = messages[chatId] || [];  
    const current = state.user;  
    if (msgs.length === 0) {  
        chatMessages.innerHTML = '<div class="empty-state"><p>Нет сообщений</p></div>';  
        return;  
    }  
    let html = '';  
    for (const msg of msgs) {  
        const isOwn = msg.from === current;  
        const tm = msg.time ? new Date(msg.time).toLocaleTimeString('ru-RU', { hour: '2-digit', minute: '2-digit' }) : '';  
        const name = msg.from === 'ai' ? '🤖 ИИ' : (isOwn ? 'Я' : msg.from);  
        html += '<div class="msg ' + (isOwn || msg.from === 'ai' ? 'own' : 'other') + '">' + msg.text + '<div class="time">' + name + ' · ' + tm + '</div></div>';  
    }  
    chatMessages.innerHTML = html;  
    chatMessages.scrollTop = chatMessages.scrollHeight;  
}  
  
function sendMessage() {  
    const text = msgInput.value.trim();  
    if (!text || !state.chat) return;  
      
    const other = state.chat;  
    const chatId = state.isAI ? 'ai__' + state.user : [state.user, other].sort().join('__');  
    const messages = DB.getMessages();  
    if (!messages[chatId]) messages[chatId] = [];  
    messages[chatId].push({ from: state.user, to: other, text: text, time: Date.now() });  
    DB.saveMessages(messages);  
    msgInput.value = '';  
    renderMessages(chatId, state.isAI ? 'ai' : other);  
    loadChats();  
      
    if (state.isAI) {  
        askAI(text, chatId);  
    }  
}  
  
sendBtn.addEventListener('click', sendMessage);  
msgInput.addEventListener('keydown', function(e) {  
    if (e.key === 'Enter') sendMessage();  
});  
  
async function askAI(text, chatId) {  
    const messages = DB.getMessages();  
    if (!messages[chatId]) messages[chatId] = [];  
    showToast('🤖 ИИ думает...');  
    try {  
        const response = await fetch('https://api.popcat.xyz/chatbot?msg=' + encodeURIComponent(text));  
        const data = await response.json();  
        let reply = data.response || 'Извини, я не понял. Попробуй ещё раз.';  
        messages[chatId].push({ from: 'ai', to: state.user, text: reply, time: Date.now() });  
        DB.saveMessages(messages);  
        if (state.isAI) renderMessages(chatId, 'ai');  
        loadChats();  
        showToast('🤖 ИИ ответил!');  
    } catch (e) {  
        messages[chatId].push({ from: 'ai', to: state.user, text: 'Извини, я временно недоступен. Попробуй ещё раз! 😊', time: Date.now() });  
        DB.saveMessages(messages);  
        if (state.isAI) renderMessages(chatId, 'ai');  
        loadChats();  
        showToast('❌ Ошибка ИИ');  
    }  
}  
  
function openAI() {  
    state.isAI = true;  
    state.chat = 'ai';  
    const chatId = 'ai__' + state.user;  
    const messages = DB.getMessages();  
    if (!messages[chatId]) {  
        messages[chatId] = [];  
        messages[chatId].push({ from: 'ai', to: state.user, text: 'Привет! Я умный ИИ-помощник. Задай мне любой вопрос! 😊', time: Date.now() });  
        DB.saveMessages(messages);  
    }  
    chatView.classList.add('active');  
    chatName.textContent = '🤖 ИИ';  
    msgInput.disabled = false;  
    msgInput.focus();  
    renderMessages(chatId, 'ai');  
}  
  
aiChatBtn.addEventListener('click', openAI);  
  
chatCallBtn.addEventListener('click', function() {  
    if (!state.chat) return;  
    const contact = state.chat;  
    showToast('📞 Звоним ' + (state.isAI ? 'ИИ' : contact) + '...');  
    setTimeout(function() {  
        const ans = Math.random() > 0.3;  
        const calls = DB.get('calls') || {};  
        const cur = state.user;  
        if (!calls[cur]) calls[cur] = [];  
        calls[cur].push({ with: state.isAI ? 'ИИ' : contact, from: cur, to: state.isAI ? 'ИИ' : contact, answered: ans, time: Date.now() });  
        DB.set('calls', calls);  
        if (ans) {  
            showToast('✅ ' + (state.isAI ? 'ИИ' : contact) + ' ответил! Разговор...');  
            setTimeout(function() { showToast('Разговор завершён'); loadCalls(); }, 3000);  
        } else {  
            showToast('❌ ' + (state.isAI ? 'ИИ' : contact) + ' не ответил');  
        }  
        loadCalls();  
    }, 2000);  
});  
  
function loadCalls() {  
    const cur = state.user;  
    const calls = DB.get('calls') || {};  
    const uc = calls[cur] || [];  
    let html = '';  
    if (uc.length === 0) {  
        html = '<div class="empty-state"><p>Нет звонков</p></div>';  
    } else {  
        for (const call of uc.slice().reverse()) {  
            const icon = call.answered ? '✅' : '❌';  
            const type = call.from === cur ? 'Исходящий' : 'Входящий';  
            const tm = call.time ? new Date(call.time).toLocaleString('ru-RU') : '';  
            html += '<div class="contact-item" style="cursor:default"><div class="avatar" style="background:' + (call.answered ? '#2ecc71' : '#e74c3c') + '">📞</div><div class="info"><div class="name">' + call.with + '</div><div class="preview">' + type + ' · ' + tm + ' ' + icon + '</div></div></div>';  
        }  
    }  
    callsList.innerHTML = html;  
}  
  
chatBack.addEventListener('click', function() {  
    chatView.classList.remove('active');  
    state.chat = null;  
    state.isAI = false;  
    msgInput.disabled = true;  
});  
  
setInterval(function() {  
    if (state.user) {  
        loadChats();  
        if (state.chat) {  
            const chatId = state.isAI ? 'ai__' + state.user : [state.user, state.chat].sort().join('__');  
            renderMessages(chatId, state.isAI ? 'ai' : state.chat);  
        }  
    }  
}, 3000);  
  
if (state.user) {  
    const users = DB.getUsers();  
    if (users[state.user]) {  
        enterApp();  
    } else {  
        DB.logout();  
        state.user = null;  
    }  
}  
  
console.log('✅ Boli.Gol загружен!');  
console.log('📝 Регистрация: логин (3+), пароль (4+)');  
console.log('🔓 Вход: логин + пароль');  
console.log('🤖 Нажми "Чат с ИИ" для общения');  
</script>  
</body>  
</html>  
