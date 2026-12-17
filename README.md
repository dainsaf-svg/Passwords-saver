
<h1 align="center">🔐 Passwords-saver</h1>

<p align="center">
  A physical open-source password manager built with ESP32-S3.
</p>

<br>

<h2>🚀 Features</h2>

<ul>
  <li>🔐 Store passwords locally (no cloud)</li>
  <li>⌨️ Type passwords automatically (HID keyboard emulation)</li>
  <li>👤 Username / Password / Username + TAB + Password modes</li>
  <li>🔢 Built-in TOTP (2FA) generator</li>
  <li>📟 On-device UI (screen + buttons)</li>
  <li>⚙️ Settings page (add / edit / delete passwords)</li>
  <li>🔑 Generate strong random passwords</li>
  <li>🌐 Wi-Fi assisted time sync for TOTP</li>
</ul>

<br>

<h2>🧠 Concept</h2>

<p>
  This project is inspired by hardware crypto wallets.
</p>

<p>
  Instead of trusting cloud services, your passwords are stored
  in a physical device that you control.
</p>

<br>

<h2>🛠️ Hardware</h2>

<h3>Main board</h3>

<ul>
  <li>ESP32-S3 (recommended)</li>
</ul>

<h3>Optional parts</h3>

<ul>
  <li>RTC module (for offline time keeping)</li>
  <li>Compact USB adapter (for flash-drive style form factor)</li>
</ul>

<br>

<h2>⚡ How it works</h2>

<h3>🔐 Password Mode</h3>

<ul>
  <li>Select account</li>
  <li>Choose device type:
    <ul>
      <li>Username</li>
      <li>Password</li>
      <li>Both automatically</li>
    </ul>
  </li>
</ul>

<h3>🔢 TOTP Mode</h3>

<ul>
  <li>Generates 2FA codes (like Google Authenticator)</li>
  <li>Works based on time + secret key</li>
  <li>Can auto-type the code via USB</li>
</ul>

<h3>⚙️ Settings Mode</h3>

<ul>
  <li>Connect to device Wi-Fi</li>
  <li>Open local page</li>
  <li>Add / edit / delete accounts</li>
  <li>Generate passwords</li>
</ul>
