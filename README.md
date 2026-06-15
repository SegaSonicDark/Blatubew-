# Blatubew-
Blatubew es la plataforma de videos sin anuncios de SegaSonicDark Corporation, Disfrutalo crack 
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blatubew v2.0</title>
  <!-- Favicon con el ícono -->
  <link rel="icon" type="image/png" href="assets/icon.png">
  <style>
    /* ====== ESTILOS GENERALES ====== */
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #0a0a0a;
      color: #ffffff;
    }
    header {
      background-color: #8338ec;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px;
    }
    header img {
      height: 40px;
    }
    header input {
      flex: 1;
      margin: 0 10px;
      padding: 5px;
      border-radius: 5px;
      border: none;
    }
    header button {
      background-color: #ff006e;
      border: none;
      padding: 8px 12px;
      border-radius: 5px;
      color: #fff;
      cursor: pointer;
    }
    .sidebar {
      background-color: #111;
      padding: 10px;
      width: 200px;
      flex-shrink: 0;
    }
    .sidebar h3 {
      color: #ff006e;
    }
    .main {
      flex: 1;
      padding: 10px;
    }
    .container {
      display: flex;
      flex-direction: row;
    }
    .video-card {
      background-color: #1a1a1a;
      margin: 10px;
      padding: 10px;
      border-radius: 8px;
    }
    .video-card img {
      width: 100%;
      border-radius: 5px;
    }
    .video-card h4 {
      margin: 5px 0;
    }
    .chat-panel {
      background-color: #111;
      padding: 10px;
      width: 250px;
      flex-shrink: 0;
    }
    .chat-panel h3 {
      color: #8338ec;
    }
    .notification {
      position: relative;
      cursor: pointer;
    }
    .notification span {
      position: absolute;
      top: -5px;
      right: -5px;
      background: #ff006e;
      border-radius: 50%;
      padding: 2px 6px;
      font-size: 12px;
    }
    /* ====== MODAL LOGIN ====== */
    .modal {
      display: none;
      position: fixed;
      top:0; left:0;
      width:100%; height:100%;
      background: rgba(0,0,0,0.8);
      justify-content: center;
      align-items: center;
    }
    .modal-content {
      background: #1a1a1a;
      padding: 20px;
      border-radius: 8px;
      width: 300px;
    }
    .modal-content input {
      width: 100%;
      margin: 5px 0;
      padding: 8px;
      border: none;
      border-radius: 5px;
    }
    .modal-content button {
      width: 100%;
      margin-top: 10px;
      background: #ff006e;
      border: none;
      padding: 10px;
      border-radius: 5px;
      color: #fff;
      cursor: pointer;
    }
    /* ====== RESPONSIVE ====== */
    @media(max-width:768px){
      .container {
        flex-direction: column;
      }
      .sidebar, .chat-panel {
        width: 100%;
      }
    }
  </style>
</head>
<body>
  <!-- HEADER -->
  <header>
    <!-- Logo Blatubew -->
    <img src="assets/logo.png" alt="Blatubew Logo">
    <input type="text" id="search" placeholder="Buscar videos...">
    <button onclick="alert('Función Próximamente')">Subir</button>
    <div class="notification" onclick="alert('Notificaciones Próximamente')">
      🔔<span id="notifCount">0</span>
    </div>
    <button onclick="openModal()">Login</button>
  </header>

  <!-- CONTENEDOR PRINCIPAL -->
  <div class="container">
    <!-- SIDEBAR -->
    <div class="sidebar">
      <img src="assets/icon.png" alt="Blatubew Icon" style="width:50px; margin-bottom:10px;">
      <h3>Categorías</h3>
      <p>Gaming</p>
      <p>Música</p>
      <p>Noticias</p>
      <h3>Canales</h3>
      <p>Blatubew (vacío)</p>
      <p>Otros canales</p>
      <h3>Comunidad</h3>
      <p>Foros Próximamente</p>
      <h3>Corporación</h3>
      <img src="assets/segaSonicDark.png" alt="SegaSonicDark Corporation Logo" style="width:100%; margin-top:10px;">
    </div>

    <!-- FEED -->
    <div class="main" id="feed">
      <h2>Feed de Videos</h2>
      <!-- Ejemplo de video -->
      <div class="video-card">
        <img src="https://via.placeholder.com/300x180" alt="Miniatura">
        <h4>Título de Video</h4>
        <p>Canal: Usuario123</p>
        <p>Duración: 10:00</p>
        <button>👍 Like</button>
        <button>👎 Dislike</button>
        <button>Compartir</button>
        <button>Guardar</button>
        <button>Playlist</button>
      </div>
    </div>

    <!-- CHAT -->
    <div class="chat-panel">
      <h3>Chats</h3>
      <div id="chatBox"></div>
      <input type="text" id="chatInput" placeholder="Escribe...">
      <button onclick="sendChat()">Enviar</button>
    </div>
  </div>

  <!-- MODAL LOGIN -->
  <div class="modal" id="loginModal">
    <div class="modal-content">
      <h3>Blatubew Account</h3>
      <input type="email" id="email" placeholder="Email">
      <input type="password" id="password" placeholder="Contraseña">
      <input type="text" id="username" placeholder="Nombre de usuario">
      <button onclick="register()">Registrar / Login</button>
    </div>
  </div>

  <script>
    // ====== SISTEMA DE LOGIN ======
    function openModal(){
      document.getElementById('loginModal').style.display='flex';
    }
    function closeModal(){
      document.getElementById('loginModal').style.display='none';
    }

    function register(){
      const email = document.getElementById('email').value;
      const pass = document.getElementById('password').value;
      let user = document.getElementById('username').value;

      if(email === "tosorioguerra@gmail.com"){
        user = "SegaSonicDark";
      }
      localStorage.setItem('blatubewUser', JSON.stringify({email:email, pass:pass, user:user}));
      closeModal();
      alert("¡Hola, Blatubewr! Te damos la bienvenida a la Plataforma de videos sin anuncios de SegaSonicDark. Disfrútalo crack!!");
      loadInterface(email);
    }

    function loadInterface(email){
      if(email === "Blatubew.Soporte@gmail.com"){
        // Modo Admin
        const feed = document.getElementById('feed');
        feed.innerHTML = "<h2>Panel ADMIN</h2><button onclick='alert(\"Banear canal\")'>Banear</button><button onclick='alert(\"Bloquear canal\")'>Bloquear</button><button onclick='alert(\"Suspender canal\")'>Suspender</button><button onclick='alert(\"App exclusiva para admins\")'>App exclusiva para admins</button>";
      } else {
        // Usuario normal
        console.log("Modo usuario normal");
      }
    }

    // ====== CHAT ======
    function sendChat(){
      const msg = document.getElementById('chatInput').value;
      if(msg.trim()!==""){
        const chatBox = document.getElementById('chatBox');
        const p = document.createElement('p');
        p.textContent = msg;
        chatBox.appendChild(p);
        document.getElementById('chatInput').value="";
      }
    }
  </script>
</body>
</html>
