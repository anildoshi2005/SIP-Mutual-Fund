# SIP-Mutual-Fund
We are one of the largest Mutual Fund Distributor. Connecting with thousands of families to create their wealth. 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IndoInvesting | Mutual Fund Distributor</title>
  <meta name="description" content="IndoInvesting – AMFI registered Mutual Fund Distributor offering SIP, goal-based investment & portfolio review." />

  <style>
    :root{
      --primary:#0f4c81;
      --secondary:#1b6ca8;
      --dark:#08365d;
      --light:#f7f9fc;
    }

    body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--light);color:#333;line-height:1.6}
    header{background:linear-gradient(135deg,var(--primary),var(--secondary));color:#fff;padding:35px 20px;text-align:center}
    header h1{margin:0;font-size:2.3rem}
    header p{margin:8px 0 0;font-size:1.1rem}

    nav{background:var(--dark);padding:10px;text-align:center}
    nav a{color:#fff;margin:0 12px;text-decoration:none;font-weight:bold}

    .container{max-width:1100px;margin:auto;padding:30px 20px}
    .section{margin-bottom:45px}
    .section h2{color:var(--primary)}

    .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
    .card{background:#fff;padding:20px;border-radius:10px;box-shadow:0 2px 8px rgba(0,0,0,.08)}

    .cta{background:var(--secondary);color:#fff;padding:30px;text-align:center;border-radius:10px}

    form input, form select, form button{
      width:100%;padding:10px;margin:8px 0;border-radius:5px;border:1px solid #ccc
    }
    form button{background:var(--primary);color:#fff;border:none;font-weight:bold}

    .whatsapp{
      position:fixed;bottom:20px;right:20px;
      background:#25D366;color:#fff;
      padding:12px 18px;border-radius:50px;
      text-decoration:none;font-weight:bold;
    }

    footer{background:var(--dark);color:#fff;text-align:center;padding:20px;font-size:.9rem}
  </style>
</head>

<body>

<header>
  <h1>IndoInvesting</h1>
  <p>AMFI Registered Mutual Fund Distributor</p>
  <p><strong>ARN:</strong> XXXXX | <strong>EUIN:</strong> XXXXXX</p>
</header>

<nav>
  <a href="#about">About</a>
  <a href="#services">Services</a>
  <a href="#sip">SIP Calculator</a>
  <a href="#contact">Contact</a>
</nav>

<div class="container">

<section id="about" class="section">
  <h2>About IndoInvesting</h2>
  <p>Helping investors grow wealth through disciplined mutual fund investing.</p>
</section>

<section id="services" class="section">
  <h2>Our Services</h2>
  <div class="cards">
    <div class="card">SIP & Lumpsum Investments</div>
    <div class="card">Goal Based Planning</div>
    <div class="card">Portfolio Review</div>
    <div class="card">Tax Saving (ELSS)</div>
  </div>
</section>

<section id="sip" class="section">
  <h2>SIP Calculator</h2>
  <input id="sipAmount" placeholder="Monthly SIP Amount">
  <input id="sipRate" placeholder="Annual Return %">
  <input id="sipYears" placeholder="Years">
  <button onclick="calculateSIP()">Calculate</button>
  <p id="sipResult"></p>
</section>

<section id="contact" class="section">
  <h2>Contact</h2>
  <p>📞 9867835465</p>
  <p>📧 reinsurancetime@gmail.com</p>
  <p style="font-size:12px">
    Mutual Fund investments are subject to market risks. Please read all scheme related documents carefully.
  </p>
</section>

</div>

<a class="whatsapp" href="https://wa.me/919867835465">WhatsApp Invest Now</a>

<footer>
  © 2026 IndoInvesting
</footer>

<script>
function calculateSIP(){
  let P = sipAmount.value;
  let r = sipRate.value/100/12;
  let n = sipYears.value*12;
  let fv = P*((Math.pow(1+r,n)-1)/r)*(1+r);
  sipResult.innerHTML = "Estimated Value ₹ " + Math.round(fv);
}
</script>

</body>
</html>

