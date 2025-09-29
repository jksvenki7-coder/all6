# all6<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>JKS Group All-in-One Website</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #f7fafc;
    margin: 0;
    color: #205081;
  }
  .header {
    display: flex;
    justify-content: space-between;
    padding: 16px 36px;
    background: #e3effa;
    font-weight: 600;
    color: #2e6aa7;
    border-bottom: 3px solid #7fd0f0;
  }
  .main-menu {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 22px;
    margin: 20px auto 30px;
    width: 92%;
  }
  .menu-box {
    background: #f4fafe;
    border: 2px solid #85bbeb;
    border-radius: 10px;
    min-width: 180px;
    padding: 28px 25px;
    text-align: center;
    font-size: 1.1em;
    font-weight: 600;
    color: #205081;
    box-shadow: 0 2px 8px #dde8f9;
    cursor: pointer;
    transition: background 0.3s ease;
  }
  .menu-box:hover {
    background: #d0e6fb;
  }
  .section-container {
    max-width: 900px;
    margin: 0 auto 45px;
    background: #fff;
    border-radius: 10px;
    box-shadow: 0 3px 14px #d3d7dbcc;
    padding: 20px 30px 30px;
    display: none;
  }
  .section-container.active {
    display: block;
  }
  h2.section-title {
    text-align: center;
    font-size: 1.6em;
    font-weight: 700;
    color: #295bb6;
    margin-bottom: 24px;
  }
  .display-bar {
    margin: 20px auto 25px auto;
    width: 100%;
    text-align: center;
    border: 2px solid #5ba9d5;
    border-radius: 7px;
    background: #f6fdfe;
    padding: 17px 0;
    color: #284067;
    font-size: 1.15em;
    font-weight: 500;
  }
  .sections-grid {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 28px;
  }
  .box {
    background: #fcfdff;
    border: 2px solid #6eb7e7;
    border-radius: 11px;
    padding: 25px 20px 20px;
    min-width: 310px;
    max-width: 350px;
    box-shadow: 0 2px 14px #daeefd60;
    user-select: none;
  }
  .box-title {
    background: #479ede;
    color: #fff;
    font-size: 1.18em;
    font-weight: 600;
    padding: 10px 0;
    border-radius: 8px;
    text-align: center;
    margin-bottom: 18px;
  }
  ul {
    color: #273965;
    font-size: 1.05em;
    padding-left: 22px;
  }
  ul li {
    margin-bottom: 8px;
  }
  /* E-commerce form styles */
  form {
    max-width: 520px;
    margin: 0 auto;
  }
  label {
    font-weight: 600;
    margin-top: 20px;
    display: block;
    font-size: 1.05em;
  }
  input, textarea {
    width: 100%;
    padding: 12px 12px;
    border-radius: 6px;
    border: 1.6px solid #85bbeb;
    font-size: 1em;
  }
  textarea { min-height: 100px; resize: vertical; }
  button.submit-btn {
    background-color: #205081;
    border: none;
    color: white;
    padding: 15px 30px;
    border-radius: 10px;
    font-weight: 700;
    font-size: 1.12em;
    margin-top: 28px;
    width: 100%;
    cursor: pointer;
    transition: background-color 0.3s;
  }
  button.submit-btn:hover {
    background-color: #2e6aa7;
  }
  .success-message {
    margin-top: 18px;
    color: #0a6a33;
    font-weight: 600;
    text-align: center;
    display: none;
  }
  /* Footer */
  footer {
    background: #87ceeb;
    color: white;
    text-align: center;
    padding: 12px;
    font-weight: 600;
  }
  footer a {
    color: white;
    text-decoration: none;
  }
  footer a:hover {
    text-decoration: underline;
  }
</style>
</head>
<body>

<div class="header">
  <span>Profile</span>
  <span>Add Cash</span>
</div>

<!-- Navigation Menu -->
<div class="main-menu">
  <div class="menu-box" onclick="showSection('dashboard')">Dashboard Home</div>
  <div class="menu-box" onclick="showSection('ecommerce')">My E-commerce</div>
  <div class="menu-box" onclick="showSection('homeService')">Home Service & Accessories</div>
  <!-- Add more menu-box items for other sections -->
</div>

<!-- Dashboard Section -->
<div id="dashboard" class="section-container active">
  <h2 class="section-title">JKS Group Dashboard</h2>
  <div class="display-bar">Add (or) product display</div>
  <div class="sections-grid">
    <div class="box" onclick="showSection('ecommerce')">My E-commerce</div>
    <div class="box">My Event & Catering</div>
    <div class="box">My Courier & My Riders</div>
    <div class="box">My Job Consultancy & My Services</div>
    <div class="box">Recharge & Pay Bills</div>
    <div class="box">Tours & My Travels</div>
    <div class="box">Real Estate & Construction</div>
    <div class="box">Investments & Business</div>
    <div class="box">My Franchise & My Micro Money</div>
    <div class="box">My Loans & My Insurance</div>
    <div class="box">My Games & My Entertainment</div>
  </div>
</div>

<!-- E-commerce Section -->
<div id="ecommerce" class="section-container">
  <h2 class="section-title">My E-commerce Order Form</h2>
  <form id="orderForm">
    <label for="name">Full Name</label>
    <input type="text" id="name" name="name" placeholder="Enter your full name" required />
    <label for="mobile">Mobile Number</label>
    <input type="tel" id="mobile" name="mobile" placeholder="Enter mobile number" pattern="[0-9]{10,15}" required />
    <label for="orderDetails">Order Details</label>
    <textarea id="orderDetails" name="orderDetails" placeholder="Write your order details here" required></textarea>
    <label for="address">Delivery Address</label>
    <textarea id="address" name="address" placeholder="Enter your delivery address" required></textarea>
    <button type="submit" class="submit-btn">Submit Order via WhatsApp</button>
    <p id="successMsg" class="success-message">Your order message has been prepared in WhatsApp.</p>
  </form>
</div>

<!-- Home Service & Accessories Section -->
<div id="homeService" class="section-container">
  <h2 class="section-title">Home Service and Accessories</h2>
  <div>
    <h3>Car & Vehicle</h3>
    <ul>
      <li>Car wash & repair (mechanic)</li>
      <li>Bike wash & repair</li>
      <li>Barber shop (male & female)</li>
      <li>16th boundary service</li>
      <li>Car driver (lease)</li>
      <li>General car driver</li>
    </ul>
    <h3>Home & Technical Services</h3>
    <ul>
      <li>Computer tailor</li>
      <li>Electrical technician / electrician</li>
      <li>Helpers (home need)</li>
      <li>Home cleaning & shifting</li>
      <li>Plumber (tools & equipment)</li>
      <li>Painter (brushes, paints, etc.)</li>
      <li>Technician services (wiring, tools etc.)</li>
    </ul>
    <h3>Technology Repairs & Installation</h3>
    <ul>
      <li>CC camera installation</li>
      <li>Computer repair</li>
      <li>Mobile repair</li>
    </ul>
    <h3>Culinary Services</h3>
    <ul>
      <li>Chefs / Cooking specialists</li>
    </ul>
  </div>
</div>

<footer>
  Contact us: <a href="tel:+918977143043">+91 89771 43043</a> | WhatsApp: <a href="https://wa.me/918977143043" target="_blank">+91 89771 43043</a>
</footer>

<script>
  // Show only the selected section
  function showSection(id) {
    document.querySelectorAll('.section-container').forEach(sec => sec.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    clearSuccessMessage();
    document.getElementById('orderForm').reset();
  }

  // Handle e-commerce form submission to WhatsApp
  const orderForm = document.getElementById('orderForm');
  const successMsg = document.getElementById('successMsg');
  successMsg.style.display = 'none';

  orderForm.addEventListener('submit', e => {
    e.preventDefault();
    const name = e.target.name.value.trim();
    const mobile = e.target.mobile.value.trim();
    const orderDetails = e.target.orderDetails.value.trim();
    const address = e.target.address.value.trim();

    if (!name || !mobile || !orderDetails || !address) {
      alert('Please fill all fields.');
      return;
    }

    const whatsappNumber = '918977143043'; // Put your WhatsApp number here
    const message = `Hello, I would like to place an order.
Name: ${name}
Mobile: ${mobile}
Order Details: ${orderDetails}
Delivery Address: ${address}
`;

    const whatsappURL = `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;
    successMsg.style.display = 'block';
    // Open WhatsApp chat in new tab
    window.open(whatsappURL, '_blank');
    e.target.reset();
  });

  function clearSuccessMessage() {
    successMsg.style.display = 'none';
  }

  // Initialize app by showing dashboard section
  showSection('dashboard');
</script>

</body>
</html>
