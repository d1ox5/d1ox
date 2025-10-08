<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NΞX Hub</title>
<style>
  body, html {
    margin: 0;
    padding: 0;
    height: 100%;
    overflow: hidden;
    font-family: 'Arial', sans-serif;
    background: #000;
    color: #fff;
  }

  .background {
    position: fixed;
    width: 100%;
    height: 100%;
    background: url('https://i.ibb.co/0jqHpnp/aizen-bg.jpg') center/cover no-repeat;
    animation: moveBg 20s linear infinite;
  }

  @keyframes moveBg {
    0% { transform: scale(1) translate(0,0); }
    50% { transform: scale(1.05) translate(10px,10px); }
    100% { transform: scale(1) translate(0,0); }
  }

  .lightning {
    position: absolute;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }

  .flash {
    position: absolute;
    width: 100%;
    height: 100%;
    background: rgba(255,255,255,0.3);
    opacity: 0;
    animation: flash 1s infinite;
  }

  @keyframes flash {
    0%, 90%, 100% { opacity: 0; }
    95% { opacity: 1; }
  }

  .content {
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100%;
    text-align: center;
  }

  h1 {
    font-size: 4em;
    margin-bottom: 20px;
    text-shadow: 0 0 20px #00f, 0 0 40px #0ff;
  }

  .icons {
    display: flex;
    gap: 30px;
    margin-top: 30px;
  }

  .icons a img {
    width: 60px;
    height: 60px;
    transition: transform 0.3s;
  }

  .icons a img:hover {
    transform: scale(1.2);
  }
</style>
</head>
<body>

<div class="background"></div>
<div class="lightning">
  <div class="flash"></div>
</div>

<div class="content">
  <h1>NΞX</h1>
  <div class="icons">
    <a href="https://www.tiktok.com" target="_blank"><img src="https://i.ibb.co/TbRkH5v/tiktok.png" alt="TikTok"></a>
    <a href="https://www.instagram.com" target="_blank"><img src="https://i.ibb.co/7b1ZqFy/instagram.png" alt="Instagram"></a>
    <a href="https://discord.com" target="_blank"><img src="https://i.ibb.co/5x5T3Hx/discord.png" alt="Discord"></a>
    <a href="https://www.youtube.com" target="_blank"><img src="https://i.ibb.co/3dF6q3B/youtube.png" alt="YouTube"></a>
  </div>
</div>

<script>
  const flash = document.querySelector('.flash');
  setInterval(() => {
    flash.style.opacity = Math.random() * 0.7;
  }, 500 + Math.random() * 1000);
</script>

</body>
</html>
