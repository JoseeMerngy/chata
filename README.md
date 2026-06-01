<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Joseph's Chat Room</title>
    <style>
        body {
            background-color: #f2f9ff;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            padding: 0;
        }
        .container {
            max-width: 500px;
            margin: 50px auto;
            background: #ffffff;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.2);
            padding: 20px;
        }
        h2 {
            text-align: center;
            color: #0a58ca;
        }
        input, button {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-size: 16px;
        }
        button {
            background-color: #0a58ca;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background-color: #084298;
        }
        .link-btn {
            background: none;
            border: none;
            color: #0a58ca;
            cursor: pointer;
            text-decoration: underline;
        }
        .chat-box {
            height: 300px;
            overflow-y: auto;
            border: 1px solid #ccc;
            padding: 10px;
            margin-top: 10px;
        }
        .message.sent {
            text-align: right;
            color: #0a58ca;
            margin: 5px;
        }
        .message.received {
            text-align: left;
            color: #dc3545;
            margin: 5px;
        }
        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <div class="container" id="home">
        <h2>Welcome to ChatApp</h2>
        <div id="login-section">
            <input type="text" id="login-id" placeholder="Enter your 4-digit ID">
            <input type="text" id="login-name" placeholder="Enter your Name">
            <button onclick="loginUser()">Login</button>
            <p>Don't have an account? <button class="link-btn" onclick="showRegister()">Create one</button></p>
        </div>

        <div id="register-section" style="display:none;">
            <input type="text" id="register-id" placeholder="Create 4-digit ID">
            <input type="text" id="register-name" placeholder="Enter your Name">
            <button onclick="registerUser()">Register</button>
            <button onclick="showLogin()">Back to Login</button>
        </div>

        <div id="dashboard" style="display:none;">
            <div class="top-bar">
                <strong id="welcome-msg"></strong>
                <button onclick="logout()">Logout</button>
            </div>
            <input type="text" id="search-user" placeholder="Search user to chat with">
            <button onclick="searchUser()">Search</button>
            <div id="search-results"></div>
        </div>

        <div id="chat-section" style="display:none;">
            <div class="top-bar">
                <strong id="chat-with"></strong>
                <button onclick="backToDashboard()">Back</button>
            </div>
            <div class="chat-box" id="chat-box"></div>
            <input type="text" id="message-input" placeholder="Type your message here">
            <button onclick="sendMessage()">Send</button>
        </div>
    </div>

    <script>
        const users = {}; // simulate cloud database
        const messages = [];
        let currentUser = null;
        let chattingWith = null;

        function showRegister() {
            document.getElementById('login-section').style.display = 'none';
            document.getElementById('register-section').style.display = 'block';
        }

        function showLogin() {
            document.getElementById('register-section').style.display = 'none';
            document.getElementById('login-section').style.display = 'block';
        }

        function registerUser() {
            const id = document.getElementById('register-id').value;
            const name = document.getElementById('register-name').value;
            if (id.length === 4 && name) {
                users[id] = name;
                alert("Registered successfully!");
                showLogin();
            } else {
                alert("Invalid input");
            }
        }

        function loginUser() {
            const id = document.getElementById('login-id').value;
            const name = document.getElementById('login-name').value;
            if (users[id] && users[id] === name) {
                currentUser = { id, name };
                document.getElementById('login-section').style.display = 'none';
                document.getElementById('dashboard').style.display = 'block';
                document.getElementById('welcome-msg').innerText = `Hello, ${name}`;
            } else {
                alert("Invalid login");
            }
        }

        function logout() {
            currentUser = null;
            document.getElementById('dashboard').style.display = 'none';
            document.getElementById('login-section').style.display = 'block';
        }

        function searchUser() {
            const keyword = document.getElementById('search-user').value.toLowerCase();
            const resultBox = document.getElementById('search-results');
            resultBox.innerHTML = '';
            for (let id in users) {
                if (users[id].toLowerCase().includes(keyword) && id !== currentUser.id) {
                    const btn = document.createElement('button');
                    btn.textContent = `${users[id]} (${id})`;
                    btn.onclick = () => openChat(id);
                    resultBox.appendChild(btn);
                }
            }
        }

        function openChat(id) {
            chattingWith = id;
            document.getElementById('dashboard').style.display = 'none';
            document.getElementById('chat-section').style.display = 'block';
            document.getElementById('chat-with').innerText = `Chatting with ${users[id]}`;
            renderChat();
        }

        function backToDashboard() {
            chattingWith = null;
            document.getElementById('chat-section').style.display = 'none';
            document.getElementById('dashboard').style.display = 'block';
        }

        function sendMessage() {
            const content = document.getElementById('message-input').value;
            if (content.trim()) {
                messages.push({ from: currentUser.id, to: chattingWith, text: content });
                document.getElementById('message-input').value = '';
                renderChat();
            }
        }

        function renderChat() {
            const box = document.getElementById('chat-box');
            box.innerHTML = '';
            messages.forEach(msg => {
                if ((msg.from === currentUser.id && msg.to === chattingWith) ||
                    (msg.from === chattingWith && msg.to === currentUser.id)) {
                    const div = document.createElement('div');
                    div.className = 'message ' + (msg.from === currentUser.id ? 'sent' : 'received');
                    div.textContent = msg.text;
                    box.appendChild(div);
                }
            });
            box.scrollTop = box.scrollHeight;
        }
    </script>
</body>
</html>
