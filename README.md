# Book-Your-Combo-Tickets-Here
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Market Day Ticket Booking</title>
<style>
  body { font-family: Arial, sans-serif; margin: 0; background: #fff8e7; text-align: center; }
  header { background: #ff6f61; color: white; padding: 20px; }
  section { padding: 30px; }
  select, input[type=number], button { padding: 10px; margin: 10px; font-size: 16px; }
  #ticket { margin: 20px auto; border: 2px dashed #ff6f61; border-radius: 10px; padding: 20px; background: #fff3e0; width: 105mm; height: 148mm; box-sizing: border-box; display: none; text-align: left; }
  #ticket h2 { text-align: center; }
  button.download { background: #ff6f61; color: white; border: none; cursor: pointer; }
  button.download:hover { background: #ff3b2e; }
</style>
</head>
<body>
<header>
  <h1>Market Day Ticket Booking</h1>
  <p>Choose your combo and download your one-time-use ticket!</p>
</header>

<section>
  <label for="combo">Select Your Ticket Combo:</label>
  <select id="combo">
    <option value="Sweet Starter Pack">Sweet Starter Pack – R18.75</option>
    <option value="Drink & Treat Combo">Drink & Treat Combo – R30</option>
    <option value="Raffle Fun Pack">Raffle Fun Pack – R33.75</option>
    <option value="Adventure Pack">Adventure Pack – R56.25</option>
    <option value="Full Market Day Experience">Full Market Day Experience – R93.75</option>
  </select>

  <label for="quantity">Quantity:</label>
  <input type="number" id="quantity" value="1" min="1">

  <button onclick="generateTicket()">Book Now</button>
</section>

<div id="ticket"></div>
<button class="download" onclick="downloadTicket()" style="display:none;">Download Ticket</button>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script>
const combos = {
  "Sweet Starter Pack": { price: 18.75, items: ["1 Donut", "2 Shockers/Sweets"] },
  "Drink & Treat Combo": { price: 30, items: ["1 Cool Drink", "1 Donut", "2 Shockers/Sweets"] },
  "Raffle Fun Pack": { price: 33.75, items: ["1 Donut", "2 Shockers/Sweets", "1 Raffle Entry"] },
  "Adventure Pack": { price: 56.25, items: ["1 Cool Drink", "1 Donut", "2 Shockers/Sweets", "1 Parachute Rocket Ride", "1 Raffle Entry"] },
  "Full Market Day Experience": { price: 93.75, items: ["2 Cool Drinks", "2 Donuts", "2 Shockers/Sweets", "1 Parachute Rocket Ride", "1 Raffle Entry"] }
};

function generateTicket() {
  const comboName = document.getElementById('combo').value;
  const qty = parseInt(document.getElementById('quantity').value);
  const combo = combos[comboName];
  const total = combo.price * qty;
  const ticketId = 'MDT' + Math.floor(Math.random() * 100000); // unique one-time ID

  const ticketDiv = document.getElementById('ticket');
  ticketDiv.style.display = 'block';
  ticketDiv.innerHTML = `
    <h2>Market Day Ticket</h2>
    <p><strong>Ticket ID:</strong> ${ticketId}</p>
    <p><strong>Date:</strong> 7 Nov 2025</p>
    <p><strong>Combo:</strong> ${comboName}</p>
    <p><strong>Items:</strong></p>
    <ul>${combo.items.map(item => `<li>${item}</li>`).join('')}</ul>
    <p><strong>Quantity:</strong> ${qty}</p>
    <p><strong>Total Price:</strong> R${total.toFixed(2)}</p>
    <p><strong>Note:</strong> Show this ticket at the entrance – One-time use only.</p>
  `;
  document.querySelector('button.download').style.display = 'inline-block';
}

function downloadTicket() {
  html2canvas(document.getElementById('ticket')).then(canvas => {
    const link = document.createElement('a');
    link.download = 'MarketDay_Ticket.png';
    link.href = canvas.toDataURL();
    link.click();
  });
}
</script>
</body>
</html>
