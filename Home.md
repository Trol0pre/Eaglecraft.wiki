<body><header>
  <nav class="aa-nav">
  <div class="aa-nav-icon-container">
    <a href="/"><img class="aa-nav-icon" src="/assets/img/socials/ubg100.png" alt="UBG100"></a>
  </div>
  <div class="aa-nav-items">
    <span class="aa-nav-item"><a href="/" target="_top">Home</a></span>
    <span class="aa-nav-item"><a href="/games.html" target="_top">Games</a></span>
    <span class="aa-nav-item"><a href="/faq.html" target="_top">FAQ</a></span>
    <span class="aa-nav-item"><a href="/changelog.html" target="_top">Changelog</a></span>
    <span class="aa-nav-item"><a href="/settings.html" target="_top">Settings</a></span>
    <span class="aa-nav-item"><div class="users-online"><i class="fas fa-users"></i> <span id="user-count"></span></div></span>
  </div>
  </nav>
  
  <div class="aa-hamburger-menu collapsed" id="hamburgerMenu" onclick="toggleMenu()">
  <span class="aa-icon-bar"></span>
  <span class="aa-icon-bar"></span>
  <span class="aa-icon-bar"></span>
  </div>
  
  <div class="aa-mobile-overlay">
  <ul class="aa-mobile-nav-items">
    <li><a href="/" target="_top">Home</a></li>
    <li><a href="/games.html" target="_top">Games</a></li>
    <li><a href="/faq.html" target="_top">FAQ</a></li>
    <li><a href="/changelog.html" target="_top">Changelog</a></li>
    <li><a href="/changelog.html" target="_top">Settings</a></li>
  </ul>
  </div></header>
	<div class="content-wrapper">
		<div class="main-content">
			<section class="content">
				<div class="content-container">
					<iframe src="/games/eaglercraft/index.html" allowfullscreen="" scrolling="no"></iframe>
					<script>
						const game = document.getElementsByTagName("iframe")[0];

						window.addEventListener('DOMContentLoaded', (event) => {
							game.focus();
							game.contentDocument.addEventListener('click', () => {
								game.focus();
							});
							game.addEventListener("focusout", function () {
								window.onbeforeunload = null;
							});
						});
					</script>
					<div class="bar">
						<div class="bar-left">
							<h1 id="content-title">Eaglercraft</h1>
							<h3 id="content-creator">by LAX1DUDE</h3>
						</div>
						<button onclick="iFullscreen()">
							<i class="fas fa-expand fa-2x"></i>
						</button>
					</div>
				</div>

				<div class="othergames-container"><div class="adDiv"><script async="" src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-5287266392597979" crossorigin="anonymous"></script><ins class="adsbygoogle" style="display:block;width:250px;height:250px; margin: auto;" data-ad-client="ca-pub-5287266392597979" data-ad-slot="2600269721"><iframe id="aswift_0" style="height: 1px !important; max-height: 1px !important; max-width: 1px !important; width: 1px !important;"><iframe id="google_ads_frame0"></iframe></iframe></ins><script>(adsbygoogle = window.adsbygoogle || []).push({});</script></div>
					<h1 class="othergames-header">Recommended<hr class="othergames-hr"></h1>
					<div class="og-wrap"><div class="og-item"><div class="img-container"><a href="/snake.html"><img class="hover-center" src="/assets/img/games/snake.jpg" alt="Snake"></a></div><div class="grid-card-text"><p class="game-name">Snake</p><h1 class="game-developer">by Google</h1></div></div><div class="og-item"><div class="img-container"><a href="/douchebag-workout.html"><img class="hover-center" src="/assets/img/games/dw.jpg" alt="Douchebag Workout"></a></div><div class="grid-card-text"><p class="game-name">Douchebag Workout</p><h1 class="game-developer">by Pyrozen</h1></div></div></div>
				</div>
			</section>
			<div class="desc">
				<h1>Description</h1>
				<p id="content-desc">Eaglercraft is real Minecraft 1.5.2 that you can play in any regular web browser. That includes school chromebooks, it works on all chromebooks. You can join real Minecraft 1.5.2 servers with it through a custom proxy based on Bungeecord.<br>    <br>    If your keyboard inputs aren't registering, try refreshing the page.<br><br>    Want to join more servers? You can find supported servers here: https://g.eags.us/eaglercraft/servers</p>

				<br>

				<h1>Controls</h1>
				<ul id="content-controls"><li>Controls can be modified ingame</li></ul>
			</div>
		</div>

    <footer class="footer"><div class="footer__container">
  <div class="footer-content">
      <div class="footer-content__left">
          <h2 class="footer-content__title">
              <span class="footer-content__title_span1">UBG</span><span class="footer-content__title_span2">100</span>
              <img src="/assets/img/socials/ubg100.png" alt="UBG100">
          </h2>
          <p class="footer-content__text">
              Free games for everyone.
          </p>
          <div class="socials">
              <div class="socials__inner">
                  <a href="https://instagram.com/officialubg100/" target="_blank" class="socials__link" rel="noreferrer">
                      <img src="/assets/img/socials/instagram.svg" alt="Instagram">
                  </a>                
                  <a href="https://tiktok.com/@officialubg100" target="_blank" class="socials__link" rel="noreferrer">
                      <img src="/assets/img/socials/tiktok.svg" alt="TikTok">
                  </a>
                  <a href="https://discord.gg/yXJgyuByYZ" target="_blank" class="socials__link" rel="noreferrer">
                      <img src="/assets/img/socials/discordicon.svg" alt="Discord">
                  </a>
                  <a href="mailto:help.ubg100@gmail.com" target="_blank" class="socials__link" rel="noreferrer">
                      <img src="/assets/img/socials/gmail.svg" alt="Email">
                  </a>
                  <a href="https://www.youtube.com/watch?v=dQw4w9WgXcQ" target="_blank" class="socials__link" rel="noreferrer">
                      <img src="/assets/img/socials/youtube.svg" alt="Youtube">
                  </a>
              </div>
          </div>
          <div class="footer__visits"><i class="fas fa-eye"></i><span id="visit-count">0</span></div>
          <a href="/changelog.html" target="_top" class="footer__version"><i class="fas fa-code-branch"></i><div class="version">v1.4.0</div></a>
          
      </div> 
      <div class="footer-content__right">
          <div class="footer-content__wrapper">
              <nav class="footer-content__nav">
                  <a class="footer-content__nav-link" href="/" target="_top">Home</a>
                  <a class="footer-content__nav-link" href="/games.html" target="_top">Games</a>
                  <a class="footer-content__nav-link" href="/faq.html" target="_top">FAQ</a>
                  <a class="footer-content__nav-link" href="/terms.html" target="_top">Terms of Service</a>
              </nav>
              <nav class="footer-content__nav">
                  <a class="footer-content__nav-link" href="/changelog.html" target="_top">Changelog</a>
                  <a class="footer-content__nav-link" href="/settings.html" target="_top">Settings</a>
                  <a class="footer-content__nav-link" href="/dmca.html" target="_top">DMCA</a>
                  <a class="footer-content__nav-link" href="/privacy.html" target="_top">Privacy Policy</a>
              </nav>
          </div>
      </div>
  </div>
  <div class="footer-copyright">
      <p class="footer-copyright__text">Copyright UBG100 © 2019-2024. All rights reserved to respective owners</p>
  </div>
  </div></footer></div>
	<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
	<script src="/assets/js/main.js"></script><div class="banner"><p>Site Outdated. Use&nbsp;<a href="https://weblfg.com/">weblfg.com</a>&nbsp;or join the&nbsp;<a href="https://discord.gg/yXJgyuByYZ">Discord</a>&nbsp;if the link doesn't work.</p></div>
	<script src="/assets/js/games/games.js"></script>
	<script src="/assets/js/contentpage.js"></script>
	<script src="/assets/js/gads/gads.js"></script>

</body>