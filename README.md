<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>AI Article Writer</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/marked/9.1.6/marked.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
  :root{
    --bg:#fff; --bg2:#f5f6f8; --text:#1a1a1a; --text2:#666;
    --border:#e0e0e0; --accent:#4f7cff; --accent2:#3a63d6;
    --sidebar:#f0f1f5; --bubble-user:#4f7cff; --bubble-ai:#f0f1f5;
    --danger:#e54848;
  }
  [data-theme="dark"]{
    --bg:#1b1c1f; --bg2:#202124; --text:#e8e8e8; --text2:#9aa0a6;
    --border:#33343a; --accent:#8ab4f8; --accent2:#669df6;
    --sidebar:#202124; --bubble-user:#3a5fcd; --bubble-ai:#2a2b2f;
    --danger:#f28b82;
  }
  *{box-sizing:border-box;margin:0;padding:0;}
  html,body{height:100%;}
  body{
    font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Arial,sans-serif;
    background:var(--bg); color:var(--text);
    display:flex; height:100vh; overflow:hidden;
  }
  /* SIDEBAR */
  #sidebar{
    width:280px; min-width:280px; background:var(--sidebar);
    border-right:1px solid var(--border); display:flex; flex-direction:column;
    transition:transform .25s ease; z-index:50;
  }
  #sidebar .side-header{
    padding:14px; display:flex; gap:8px; border-bottom:1px solid var(--border);
  }
  #newChatBtn{
    flex:1; background:var(--accent); color:#fff; border:none; border-radius:8px;
    padding:10px; font-size:14px; cursor:pointer; font-weight:600;
  }
  #newChatBtn:hover{background:var(--accent2);}
  #chatList{flex:1; overflow-y:auto; padding:8px;}
  .chat-item{
    display:flex; align-items:center; gap:6px; padding:10px 10px; border-radius:8px;
    cursor:pointer; margin-bottom:4px; font-size:14px; color:var(--text);
  }
  .chat-item:hover, .chat-item.active{background:var(--bg2);}
  .chat-item span.title{flex:1; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;}
  .chat-item .icon-btn{opacity:.6; padding:4px; border-radius:4px; background:none; border:none; color:var(--text); cursor:pointer; font-size:13px;}
  .chat-item .icon-btn:hover{opacity:1; background:var(--border);}
  #sidebarFooter{padding:10px; border-top:1px solid var(--border); display:flex; gap:8px;}
  .footer-btn{
    flex:1; background:none; border:1px solid var(--border); color:var(--text);
    padding:9px; border-radius:8px; cursor:pointer; font-size:13px;
  }
  .footer-btn:hover{background:var(--bg2);}

  /* MAIN */
  #main{flex:1; display:flex; flex-direction:column; min-width:0; height:100vh;}
  #topbar{
    display:flex; align-items:center; gap:10px; padding:10px 14px;
    border-bottom:1px solid var(--border); background:var(--bg);
  }
  #hamburger{
    display:none; background:none; border:none; font-size:22px; color:var(--text); cursor:pointer;
  }
  #chatTitle{font-weight:600; font-size:15px; flex:1; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;}
  .top-btn{
    background:none; border:1px solid var(--border); color:var(--text);
    padding:7px 10px; border-radius:8px; cursor:pointer; font-size:13px; white-space:nowrap;
  }
  .top-btn:hover{background:var(--bg2);}

  #messages{
    flex:1; overflow-y:auto; padding:18px; display:flex; flex-direction:column; gap:16px;
  }
  .msg-row{display:flex; gap:10px; max-width:900px; width:100%; margin:0 auto;}
  .msg-row.user{justify-content:flex-end;}
  .bubble{
    padding:12px 16px; border-radius:14px; max-width:80%; line-height:1.55; font-size:15px;
    word-wrap:break-word; overflow-wrap:break-word;
  }
  .msg-row.user .bubble{background:var(--bubble-user); color:#fff; border-bottom-right-radius:4px;}
  .msg-row.ai .bubble{background:var(--bubble-ai); color:var(--text); border-bottom-left-radius:4px;}
  .bubble pre{
    background:rgba(0,0,0,0.35); padding:10px; border-radius:8px; overflow-x:auto; margin:8px 0;
  }
  .bubble code{font-family:Consolas,Monaco,monospace; font-size:13px;}
  .bubble h1,.bubble h2,.bubble h3{margin:10px 0 6px;}
  .bubble p{margin:6px 0;}
  .bubble ul,.bubble ol{margin:6px 0 6px 20px;}
  .bubble table{border-collapse:collapse; margin:8px 0;}
  .bubble th,.bubble td{border:1px solid var(--border); padding:6px 10px;}
  .msg-actions{display:flex; gap:6px; margin-top:6px;}
  .msg-actions button{
    background:none; border:1px solid var(--border); color:var(--text2);
    font-size:11px; padding:3px 8px; border-radius:6px; cursor:pointer;
  }
  .msg-actions button:hover{background:var(--bg2); color:var(--text);}

  #emptyState{
    flex:1; display:flex; flex-direction:column; align-items:center; justify-content:center;
    color:var(--text2); text-align:center; padding:20px;
  }
  #emptyState h2{margin-bottom:8px; color:var(--text);}

  #inputArea{
    border-top:1px solid var(--border); padding:12px 14px calc(12px + env(safe-area-inset-bottom));
    background:var(--bg);
  }
  #inputWrap{
    max-width:900px; margin:0 auto; display:flex; gap:8px; align-items:flex-end;
    background:var(--bg2); border:1px solid var(--border); border-radius:14px; padding:8px 8px 8px 14px;
  }
  #userInput{
    flex:1; border:none; background:transparent; resize:none; outline:none;
    color:var(--text); font-size:15px; max-height:160px; min-height:24px; font-family:inherit;
    line-height:1.4;
  }
  #sendBtn{
    background:var(--accent); border:none; color:#fff; width:38px; height:38px; border-radius:10px;
    cursor:pointer; font-size:16px; flex-shrink:0; display:flex; align-items:center; justify-content:center;
  }
  #sendBtn:disabled{opacity:.5; cursor:not-allowed;}
  #stopBtn{
    background:var(--danger); border:none; color:#fff; width:38px; height:38px; border-radius:10px;
    cursor:pointer; font-size:14px; flex-shrink:0; display:none; align-items:center; justify-content:center;
  }
  #hint{text-align:center; font-size:11px; color:var(--text2); margin-top:6px;}

  /* MODAL */
  .modal-overlay{
    display:none; position:fixed; inset:0; background:rgba(0,0,0,.5);
    align-items:center; justify-content:center; z-index:200; padding:16px;
  }
  .modal-overlay.show{display:flex;}
  .modal{
    background:var(--bg); border-radius:14px; padding:22px; width:100%; max-width:440px;
    max-height:88vh; overflow-y:auto; border:1px solid var(--border);
  }
  .modal h3{margin-bottom:14px;}
  .modal label{display:block; font-size:13px; color:var(--text2); margin:14px 0 6px;}
  .modal input[type=text], .modal input[type=password], .modal textarea, .modal select{
    width:100%; padding:10px; border-radius:8px; border:1px solid var(--border);
    background:var(--bg2); color:var(--text); font-size:14px; font-family:inherit;
  }
  .modal textarea{resize:vertical; min-height:80px;}
  .modal .row{display:flex; gap:10px; margin-top:20px;}
  .modal .row button{
    flex:1; padding:11px; border-radius:8px; border:none; cursor:pointer; font-size:14px; font-weight:600;
  }
  .btn-primary{background:var(--accent); color:#fff;}
  .btn-primary:hover{background:var(--accent2);}
  .btn-secondary{background:var(--bg2); color:var(--text); border:1px solid var(--border) !important;}
  .btn-secondary:hover{background:var(--border);}
  .toggle-row{display:flex; align-items:center; justify-content:space-between; margin-top:16px;}
  .switch{position:relative; width:44px; height:24px;}
  .switch input{opacity:0; width:0; height:0;}
  .slider{position:absolute; cursor:pointer; inset:0; background:var(--border); border-radius:24px; transition:.2s;}
  .slider:before{content:"";position:absolute;height:18px;width:18px;left:3px;bottom:3px;background:#fff;border-radius:50%;transition:.2s;}
  input:checked + .slider{background:var(--accent);}
  input:checked + .slider:before{transform:translateX(20px);}
  small.note{display:block; margin-top:6px; color:var(--text2); font-size:12px;}

  #overlayBg{
    display:none; position:fixed; inset:0; background:rgba(0,0,0,.4); z-index:40;
  }
  #overlayBg.show{display:block;}

  @media (max-width:768px){
    #sidebar{position:fixed; top:0; left:0; bottom:0; transform:translateX(-100%);}
    #sidebar.open{transform:translateX(0);}
    #hamburger{display:block;}
    .bubble{max-width:88%;}
    #chatTitle{font-size:14px;}
  }
</style>
</head>
<body>

<div id="overlayBg"></div>

<div id="sidebar">
  <div class="side-header">
    <button id="newChatBtn">+ New Article Chat</button>
  </div>
  <div id="chatList"></div>
  <div id="sidebarFooter">
    <button class="footer-btn" id="themeToggleBtn">🌙 Theme</button>
    <button class="footer-btn" id="settingsBtn">⚙ Settings</button>
  </div>
</div>

<div id="main">
  <div id="topbar">
    <button id="hamburger">☰</button>
    <div id="chatTitle">New Chat</div>
    <button class="top-btn" id="sysPromptBtn">🧠 System</button>
    <button class="top-btn" id="exportPdfBtn">⬇ PDF</button>
  </div>

  <div id="messages"></div>
  <div id="emptyState" style="display:none;">
    <h2>✍️ AI Article Writer</h2>
    <p>Start a new chat and ask me to write, edit, or improve any article.</p>
  </div>

  <div id="inputArea">
    <div id="inputWrap">
      <textarea id="userInput" rows="1" placeholder="Article likhne ke liye topic ya instruction type karein..."></textarea>
      <button id="sendBtn" title="Send">➤</button>
      <button id="stopBtn" title="Stop">■</button>
    </div>
    <div id="hint">Enter = Send • Shift+Enter = New line</div>
  </div>
</div>

<!-- Settings Modal -->
<div class="modal-overlay" id="settingsModal">
  <div class="modal">
    <h3>⚙ Settings</h3>
    <label>OpenRouter API Key</label>
    <input type="password" id="apiKeyInput" placeholder="sk-or-v1-xxxxxxxxxxxxx">
    <small class="note">Get a free key at openrouter.ai. Stored only in your browser (localStorage).</small>

    <label>Model</label>
    <input type="text" id="modelInput" placeholder="deepseek/deepseek-r1:free">
    <small class="note">Default: deepseek/deepseek-r1:free — any OpenRouter model id works.</small>

    <div class="toggle-row">
      <span>Dark Mode</span>
      <label class="switch">
        <input type="checkbox" id="darkSwitch">
        <span class="slider"></span>
      </label>
    </div>

    <div class="row">
      <button class="btn-secondary" id="closeSettingsBtn">Cancel</button>
      <button class="btn-primary" id="saveSettingsBtn">Save</button>
    </div>
  </div>
</div>

<!-- System Prompt Modal -->
<div class="modal-overlay" id="sysPromptModal">
  <div class="modal">
    <h3>🧠 System Prompt</h3>
    <label>Applies to this chat (falls back to global if empty)</label>
    <textarea id="sysPromptChatInput" placeholder="e.g. Tum ek professional article writer ho. Hamesha SEO-friendly, well-structured, headings ke sath likho."></textarea>

    <label>Global Default System Prompt</label>
    <textarea id="sysPromptGlobalInput" placeholder="Default system prompt for all new chats..."></textarea>

    <div class="row">
      <button class="btn-secondary" id="closeSysBtn">Cancel</button>
      <button class="btn-primary" id="saveSysBtn">Save</button>
    </div>
  </div>
</div>

<!-- Rename Modal -->
<div class="modal-overlay" id="renameModal">
  <div class="modal">
    <h3>✏ Rename Chat</h3>
    <input type="text" id="renameInput" placeholder="Chat title">
    <div class="row">
      <button class="btn-secondary" id="closeRenameBtn">Cancel</button>
      <button class="btn-primary" id="saveRenameBtn">Save</button>
    </div>
  </div>
</div>

<script>
(function(){
"use strict";

/* ---------------- STATE ---------------- */
var LS_KEYS = {
  apiKey: 'aw_api_key',
  model: 'aw_model',
  chats: 'aw_chats',
  activeChat: 'aw_active_chat',
  theme: 'aw_theme',
  globalSysPrompt: 'aw_global_sys_prompt'
};

function safeGet(key, fallback){
  try{
    var v = localStorage.getItem(key);
    return v === null ? fallback : v;
  }catch(e){ return fallback; }
}
function safeSet(key, val){
  try{ localStorage.setItem(key, val); }catch(e){ console.warn('LS set failed', e); }
}
function safeGetJSON(key, fallback){
  try{
    var v = localStorage.getItem(key);
    if(!v) return fallback;
    var parsed = JSON.parse(v);
    return parsed === null || parsed === undefined ? fallback : parsed;
  }catch(e){ return fallback; }
}
function safeSetJSON(key, val){
  try{ localStorage.setItem(key, JSON.stringify(val)); }catch(e){ console.warn('LS set failed', e); }
}

var state = {
  apiKey: safeGet(LS_KEYS.apiKey, ''),
  model: safeGet(LS_KEYS.model, 'deepseek/deepseek-r1:free'),
  chats: safeGetJSON(LS_KEYS.chats, {}),   // { id: {id,title,messages:[{role,content}],systemPrompt} }
  activeChat: safeGet(LS_KEYS.activeChat, ''),
  theme: safeGet(LS_KEYS.theme, 'light'),
  globalSysPrompt: safeGet(LS_KEYS.globalSysPrompt, 'You are a professional, advanced-level article writer. Write well-structured, engaging, SEO-friendly articles with clear headings, an introduction, body, and conclusion. Use markdown formatting.'),
  streaming: false,
  abortController: null
};

if(typeof state.chats !== 'object' || state.chats === null || Array.isArray(state.chats)){
  state.chats = {};
}

/* ---------------- DOM REFS ---------------- */
function $(id){ return document.getElementById(id); }
var sidebar = $('sidebar');
var overlayBg = $('overlayBg');
var chatList = $('chatList');
var messagesEl = $('messages');
var emptyState = $('emptyState');
var chatTitleEl = $('chatTitle');
var userInput = $('userInput');
var sendBtn = $('sendBtn');
var stopBtn = $('stopBtn');

/* ---------------- INIT THEME ---------------- */
function applyTheme(){
  if(state.theme === 'dark'){
    document.documentElement.setAttribute('data-theme','dark');
  } else {
    document.documentElement.removeAttribute('data-theme');
  }
}
applyTheme();

/* ---------------- UTIL ---------------- */
function uid(){
  return 'c' + Date.now() + Math.random().toString(36).slice(2,8);
}
function escapeHtml(str){
  if(typeof str !== 'string') return '';
  return str.replace(/[&<>"']/g, function(c){
    return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];
  });
}
function renderMarkdown(text){
  try{
    if(typeof marked !== 'undefined'){
      if(marked.setOptions){ marked.setOptions({ breaks:true }); }
      var fn = (marked.parse || marked);
      return fn(text || '');
    }
  }catch(e){ console.warn('marked render failed', e); }
  return escapeHtml(text || '').replace(/\n/g,'<br>');
}

/* ---------------- CHAT PERSISTENCE ---------------- */
function persistChats(){ safeSetJSON(LS_KEYS.chats, state.chats); }
function persistActive(){ safeSet(LS_KEYS.activeChat, state.activeChat || ''); }

function createChat(){
  var id = uid();
  state.chats[id] = { id:id, title:'New Chat', messages:[], systemPrompt:'' };
  state.activeChat = id;
  persistChats();
  persistActive();
  renderChatList();
  renderMessages();
  return id;
}

function getActiveChat(){
  if(state.activeChat && state.chats[state.activeChat]) return state.chats[state.activeChat];
  var ids = Object.keys(state.chats);
  if(ids.length > 0){
    state.activeChat = ids[ids.length-1];
    persistActive();
    return state.chats[state.activeChat];
  }
  return null;
}

function deleteChat(id){
  if(!state.chats[id]) return;
  delete state.chats[id];
  persistChats();
  if(state.activeChat === id){
    var ids = Object.keys(state.chats);
    state.activeChat = ids.length ? ids[ids.length-1] : '';
    persistActive();
  }
  renderChatList();
  renderMessages();
}

function renameChat(id, newTitle){
  if(!state.chats[id]) return;
  newTitle = (newTitle||'').trim();
  if(!newTitle) return;
  state.chats[id].title = newTitle.slice(0,60);
  persistChats();
  renderChatList();
  updateChatTitleBar();
}

/* ---------------- RENDER SIDEBAR ---------------- */
function renderChatList(){
  chatList.innerHTML = '';
  var ids = Object.keys(state.chats).sort(function(a,b){
    return (state.chats[b]._ts||0) - (state.chats[a]._ts||0);
  });
  if(ids.length === 0){
    var empty = document.createElement('div');
    empty.style.cssText = 'padding:14px;color:var(--text2);font-size:13px;';
    empty.textContent = 'No chats yet. Click "New Article Chat".';
    chatList.appendChild(empty);
    return;
  }
  ids.forEach(function(id){
    var chat = state.chats[id];
    if(!chat) return;
    var item = document.createElement('div');
    item.className = 'chat-item' + (id === state.activeChat ? ' active' : '');

    var titleSpan = document.createElement('span');
    titleSpan.className = 'title';
    titleSpan.textContent = chat.title || 'Untitled';
    item.appendChild(titleSpan);

    var renameBtn = document.createElement('button');
    renameBtn.className = 'icon-btn';
    renameBtn.textContent = '✏';
    renameBtn.title = 'Rename';
    renameBtn.addEventListener('click', function(e){
      e.stopPropagation();
      openRenameModal(id);
    });
    item.appendChild(renameBtn);

    var delBtn = document.createElement('button');
    delBtn.className = 'icon-btn';
    delBtn.textContent = '🗑';
    delBtn.title = 'Delete';
    delBtn.addEventListener('click', function(e){
      e.stopPropagation();
      if(confirm('Delete this chat?')){ deleteChat(id); }
    });
    item.appendChild(delBtn);

    item.addEventListener('click', function(){
      state.activeChat = id;
      persistActive();
      renderChatList();
      renderMessages();
      closeSidebarMobile();
    });

    chatList.appendChild(item);
  });
}

function updateChatTitleBar(){
  var chat = getActiveChat();
  chatTitleEl.textContent = chat ? (chat.title || 'New Chat') : 'New Chat';
}

/* ---------------- RENDER MESSAGES ---------------- */
function renderMessages(){
  var chat = getActiveChat();
  messagesEl.innerHTML = '';
  updateChatTitleBar();

  if(!chat || !chat.messages || chat.messages.length === 0){
    emptyState.style.display = 'flex';
    messagesEl.style.display = 'none';
    return;
  }
  emptyState.style.display = 'none';
  messagesEl.style.display = 'flex';

  chat.messages.forEach(function(msg, idx){
    appendMessageDOM(msg.role, msg.content, idx);
  });
  scrollToBottom();
}

function scrollToBottom(){
  messagesEl.scrollTop = messagesEl.scrollHeight;
}

function appendMessageDOM(role, content, idx){
  var row = document.createElement('div');
  row.className = 'msg-row ' + (role === 'user' ? 'user' : 'ai');
  row.setAttribute('data-idx', idx);

  var wrap = document.createElement('div');
  wrap.style.maxWidth = '80%';

  var bubble = document.createElement('div');
  bubble.className = 'bubble';
  bubble.innerHTML = renderMarkdown(content);
  wrap.appendChild(bubble);

  if(role === 'assistant'){
    var actions = document.createElement('div');
    actions.className = 'msg-actions';

    var copyBtn = document.createElement('button');
    copyBtn.textContent = '📋 Copy';
    copyBtn.addEventListener('click', function(){
      try{
        navigator.clipboard.writeText(content);
        copyBtn.textContent = '✓ Copied';
        setTimeout(function(){ copyBtn.textContent = '📋 Copy'; }, 1500);
      }catch(e){}
    });
    actions.appendChild(copyBtn);

    var pdfBtn = document.createElement('button');
    pdfBtn.textContent = '⬇ PDF';
    pdfBtn.addEventListener('click', function(){
      exportTextToPdf(content);
    });
    actions.appendChild(pdfBtn);

    wrap.appendChild(actions);
  }

  row.appendChild(wrap);
  messagesEl.appendChild(row);
  return bubble;
}

/* ---------------- SIDEBAR TOGGLE (MOBILE) ---------------- */
function openSidebarMobile(){
  sidebar.classList.add('open');
  overlayBg.classList.add('show');
}
function closeSidebarMobile(){
  sidebar.classList.remove('open');
  overlayBg.classList.remove('show');
}
$('hamburger').addEventListener('click', function(){
  if(sidebar.classList.contains('open')) closeSidebarMobile();
  else openSidebarMobile();
});
overlayBg.addEventListener('click', closeSidebarMobile);

/* ---------------- NEW CHAT ---------------- */
$('newChatBtn').addEventListener('click', function(){
  createCh
