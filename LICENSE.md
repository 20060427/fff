<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Minha Loja Feminina</title>
  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background-color: #fdfbf7;
      color: #000;
    }
    header {
      background-color: #001F3F;
      padding: 15px 30px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      color: #D4AF37;
    }
    header h1 {
      font-family: 'Georgia', serif;
      font-size: 24px;
      font-weight: lighter;
      color: #D4AF37;
    }
    nav a {
      margin: 0 10px;
      text-decoration: none;
      color: #D4AF37;
      font-weight: 300;
      transition: 0.3s;
    }
    nav a:hover {
      color: #fff;
    }
    .cart-icon {
      cursor: pointer;
      font-size: 20px;
      position: relative;
    }
    .cart-count {
      position: absolute;
      top: -8px;
      right: -10px;
      background: #D4AF37;
      color: #001F3F;
      font-size: 12px;
      padding: 2px 6px;
      border-radius: 50%;
    }
    .hero {
      text-align: center;
      padding: 60px 20px;
    }
    .hero h2 {
      font-size: 36px;
      font-weight: 300;
      color: #001F3F;
    }
    .produtos {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 40px;
    }
    .produto {
      background: #fff;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.05);
      text-align: center;
      padding: 20px;
      transition: transform 0.3s;
    }
    .produto:hover {
      transform: translateY(-5px);
    }
    .produto img {
      width: 100%;
      border-radius: 12px;
      transition: transform 0.3s;
    }
    .produto img:hover {
      transform: scale(1.05);
    }
    .produto h3 {
      font-weight: 300;
      margin: 10px 0;
    }
    .produto button {
      display: inline-block;
      margin-top: 10px;
      padding: 8px 15px;
      background: #001F3F;
      color: #D4AF37;
      border-radius: 20px;
      border: none;
      cursor: pointer;
      font-size: 14px;
    }
    .produto button:hover {
      background: #D4AF37;
      color: #001F3F;
    }
    footer {
      background: #001F3F;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
      color: #D4AF37;
    }
    footer p {
      font-size: 14px;
    }
    .cart-panel {
      position: fixed;
      right: -400px;
      top: 0;
      width: 350px;
      height: 100%;
      background: #fff;
      box-shadow: -2px 0 8px rgba(0,0,0,0.2);
      transition: right 0.3s;
      padding: 20px;
      overflow-y: auto;
      z-index: 1000;
    }
    .cart-panel.active {
      right: 0;
    }
    .cart-panel h2 {
      margin-top: 0;
      color: #001F3F;
    }
    .cart-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 10px 0;
      border-bottom: 1px solid #ddd;
      padding-bottom: 5px;
    }
    .cart-total {
      margin-top: 15px;
      font-weight: bold;
      font-size: 16px;
      color: #001F3F;
    }
    .checkout-btn {
      background: #D4AF37;
      color: #001F3F;
      padding: 10px;
      text-align: center;
      border: none;
      width: 100%;
      margin-top: 20px;
      border-radius: 8px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <header>
    <h1>Minha Loja</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#produtos">Produtos</a>
      <a href="#contato">Contato</a>
      <span class="cart-icon" onclick="toggleCart()">🛒<span class="cart-count" id="cart-count">0</span></span>
    </nav>
  </header>

  <section class="hero" id="home">
    <h2>Bolsa é mais que acessório, é estilo ✨</h2>
    <p>Descubra a coleção exclusiva de bolsas e acessórios femininos.</p>
  </section>

  <section class="produtos" id="produtos">
    <div class="produto">
      <img src="https://via.placeholder.com/250x200.png?text=Bolsa+1" alt="Bolsa 1">
      <h3>Bolsa Elegante</h3>
      <p>R$ 199,90</p>
      <button onclick="addToCart('Bolsa Elegante', 199.90)">Adicionar ao carrinho</button>
    </div>
    <div class="produto">
      <img src="https://via.placeholder.com/250x200.png?text=Bolsa+2" alt="Bolsa 2">
      <h3>Bolsa Casual</h3>
      <p>R$ 149,90</p>
      <button onclick="addToCart('Bolsa Casual', 149.90)">Adicionar ao carrinho</button>
    </div>
    <div class="produto">
      <img src="https://via.placeholder.com/250x200.png?text=Acessorio" alt="Acessório">
      <h3>Acessório Chic</h3>
      <p>R$ 89,90</p>
      <button onclick="addToCart('Acessório Chic', 89.90)">Adicionar ao carrinho</button>
    </div>
  </section>

  <div class="cart-panel" id="cart-panel">
    <h2>Meu Carrinho</h2>
    <div id="cart-items"></div>
    <p class="cart-total" id="cart-total">Total: R$ 0,00</p>
    <button class="checkout-btn" onclick="checkout()">Finalizar Pedido</button>
  </div>

  <footer id="contato">
    <p>📩 contato@minhaloja.com | 📱 WhatsApp: (11) 99999-9999</p>
    <p>Siga-nos no Instagram: @minhaloja</p>
  </footer>

  <script>
    let cart = [];

    function addToCart(product, price) {
      let existing = cart.find(item => item.product === product);
      if (existing) {
        existing.quantity++;
      } else {
        cart.push({ product, price, quantity: 1 });
      }
      updateCart();
    }

    function updateCart() {
      const cartCount = document.getElementById('cart-count');
      const cartItems = document.getElementById('cart-items');
      const cartTotal = document.getElementById('cart-total');

      let total = 0;
      let count = 0;
      cartItems.innerHTML = '';

      cart.forEach((item, index) => {
        total += item.price * item.quantity;
        count += item.quantity;

        cartItems.innerHTML += `
          <div class="cart-item">
            <span>${item.product} (x${item.quantity}) - R$ ${(item.price * item.quantity).toFixed(2)}</span>
            <button onclick="removeFromCart(${index})">❌</button>
          </div>
        `;
      });

      cartCount.textContent = count;
      cartTotal.textContent = "Total: R$ " + total.toFixed(2);
    }

    function removeFromCart(index) {
      if (cart[index].quantity > 1) {
        cart[index].quantity--;
      } else {
        cart.splice(index, 1);
      }
      updateCart();
    }

    function toggleCart() {
      document.getElementById('cart-panel').classList.toggle('active');
    }

    function checkout() {
      if(cart.length === 0){
        alert("Seu carrinho está vazio!");
        return;
      }
      let total = 0;
      let message = "Olá, gostaria de finalizar meu pedido:%0A%0A";
      cart.forEach(item => {
        message += `- ${item.product} (x${item.quantity}) - R$ ${(item.price * item.quantity).toFixed(2)}%0A`;
        total += item.price * item.quantity;
      });
      message += `%0ATotal: R$ ${total.toFixed(2)}`;
      
      let url = `https://wa.me/5599999999999?text=${message}`;
      window.open(url, '_blank');
    }
  </script>
</body>
</html>
