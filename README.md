# Bloom Bakery
<html lang="en"><head>
 <meta charset="UTF-8">
    <title>Bloom Bakery / home</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head><body><h1>&gt;Welcome to Bloom Bakery</h1>
    <nav>
        <a href="about.html">About Us</a>
        </nav>
         <ul>
         <li>AT Bloom Bakery We bake fresh bread every morning.
        </li><li>AT Bloom Bakery We produces and sells flour-based foods cooked with dry heat in an oven.<br></li>
        <li>AT  Bloom Bakery We sell a variety of baked goods, such as bread, cakes, pastries, cookies, and pies. .</li>
        </ul>
<h2>About Me</h2>
<p>My name is Emmanuel Okwuchukwuka,i am Hard-working and determined Science Laboratory Technology graduate with practical experience supporting laboratory operations in a hospital setting. Experienced in assisting with sample collection and preparation, operating laboratory equipment under supervision, maintaining accurate records, and following laboratory safety and quality procedures. Eager to contribute reliability, attention to detail, and a commitment to continuous learning within a professional team.And i am also Frontend web Developer,i ive in Lagos,Nigeria.
i enjoy learning new things It is so Much <em>important</em> to me.</p>
<h2>MY HOBBIES</h2>
<ul>
    <li>Reading</li>
    <li>Writing</li>
    <li>Traveling</li>
    <li>Cooking</li>
    <li>Playing Music</li>
</ul>
<h2>MY SHOPPING LIST</h2>
<ul>
    <li>Milk</li>
    <li>Bread</li>
    <li>Eggs</li>
    <li>Chicken</li>
    <li>Rice</li>
</ul>
<h2>MY MORNING ROUTINE</h2>
<ol>
    <li>Wake up</li>
    <li>Brush teeth</li>
    <li>Take a shower</li>
    <li>Get dressed</li>
    <li>Go to the Gym</li>
    <li>Have breakfast</li>
</ol>
<nav>
    <a href="products.html">Products</a>
</nav>
<h2>SAMPLES OF OUR BAKED BREAD PRODUCTS</h2>
<ol>
<li>SLICE BREAD</li>   
 <img src="Bakery 3.png.jpg" alt="Bread" width="300">
 <li>SANDWICH BREAD</li>
 <img src="bakery 4.png.jpg" alt="Bread" width="300">
 <li>LOAF BREAD</li>
 <img src="bakery 0.jpg" alt="Bread" width="300">
</ol>
<footer>
    <p>© 2024 Bloom Bakery. All rights reserved.</p>
</footer>
<h3>BAKERY PRICE LIST</h3><ul>
     <li>Slice Bread NGN 1500</li>
      </ul><ul>
      <li>Sandwich Bread NGN 800</li>
    </ul><ul>
      <li>Loaf Bread NGN 499</li>
     </ul><table>
    
    <thead>
    <tr>
      <th scope="col">Product</th>
      <th scope="col">Price (NGN)</th>
      </tr>
    </thead>
     </table>
<form>
    <a href="#contact">Contact Us</a>
    <p><label id="name">Name:</label>
    <input id="text" =="" "name"="" name="name" required=""></p>
    <label for="email">Email:</label>
    <input id="email" name="BloomBakery@gmail.com" required="">
     <p><label for="name">Name:</label>
     <select id="product" name="BloomBakery"></select>
      <option value="BloomBakery">Bloom Bakery</option>
    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="4" cols="50" required=""></textarea><br><br>
    <input type="submit" value="Submit">
    </p></form>
   
<!-- Code injected by live-server -->
<script>
	// <![CDATA[  <-- For SVG support
	if ('WebSocket' in window) {
		(function () {
			function refreshCSS() {
				var sheets = [].slice.call(document.getElementsByTagName("link"));
				var head = document.getElementsByTagName("head")[0];
				for (var i = 0; i < sheets.length; ++i) {
					var elem = sheets[i];
					var parent = elem.parentElement || head;
					parent.removeChild(elem);
					var rel = elem.rel;
					if (elem.href && typeof rel != "string" || rel.length == 0 || rel.toLowerCase() == "stylesheet") {
						var url = elem.href.replace(/(&|\?)_cacheOverride=\d+/, '');
						elem.href = url + (url.indexOf('?') >= 0 ? '&' : '?') + '_cacheOverride=' + (new Date().valueOf());
					}
					parent.appendChild(elem);
				}
			}
			var protocol = window.location.protocol === 'http:' ? 'ws://' : 'wss://';
			var address = protocol + window.location.host + window.location.pathname + '/ws';
			var socket = new WebSocket(address);
			socket.onmessage = function (msg) {
				if (msg.data == 'reload') window.location.reload();
				else if (msg.data == 'refreshcss') refreshCSS();
			};
			if (sessionStorage && !sessionStorage.getItem('IsThisFirstTime_Log_From_LiveServer')) {
				console.log('Live reload enabled.');
				sessionStorage.setItem('IsThisFirstTime_Log_From_LiveServer', true);
			}
		})();
	}
	else {
		console.error('Upgrade your browser. This Browser is NOT supported WebSocket for Live-Reloading.');
	}
	// ]]>
</script>
</body>
</html>
