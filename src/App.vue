<template>
  <div class="app-container">
    <header class="header">
      <div class="logo-area">
        <!-- Logo Icon: A cleaning/check circle style -->
        <div class="clean-icon">
          <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M20 6L9 17L4 12" stroke="white" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        <h1>ClearAlbum</h1>
      </div>
    </header>

    <main class="content">
      <div class="paper">
        <h2>Privacy Policy</h2>
        <p class="date">Last updated: October 27, 2023</p>

        <section>
          <h3>1. Overview</h3>
          <p>
            Welcome to <strong>ClearAlbum</strong>. We believe that your photos are your personal property. Our mission is to help you organize and clean up your gallery without compromising your privacy.
          </p>
          <p>
            <strong>The most important thing to know is:</strong> ClearAlbum is an offline application. We do not collect, store, or transmit any of your personal data to any external servers.
          </p>
        </section>

        <section>
          <h3>2. Permissions We Request</h3>
          <p>To function properly, ClearAlbum requires specific permissions on your device. Here is how we use them:</p>
          
          <div class="permission-box">
            <h4><span class="icon">📷</span> Photo Library Access (Read & Write)</h4>
            <p>
              <strong>Why we need it:</strong> The app needs to scan your library to display your photos and videos to you, allowing you to identify duplicates or unwanted items.
            </p>
            <p>
              <strong>Deletion Permission:</strong> When you choose to delete a photo, the app requires "Modification/Delete" permission. On iOS/Android, you will receive a system confirmation popup before any file is actually permanently removed.
            </p>
            <p>
              <strong>Privacy Guarantee:</strong> All scanning and organization happen locally on your device's processor. Your photos never leave your phone.
            </p>
          </div>
        </section>

        <section>
          <h3>3. Data Collection and Usage</h3>
          <p>
            We operate with a strict <strong>No-Internet Policy</strong> for data processing:
          </p>
          <ul>
            <li><strong>No Account Required:</strong> You do not need to create an account to use the app.</li>
            <li><strong>No Analytics:</strong> We do not use third-party analytics tools (like Google Analytics or Facebook Pixel) to track your behavior.</li>
            <li><strong>No Network Activity:</strong> The app does not have features that require connecting to a backend server.</li>
          </ul>
        </section>

        <section>
          <h3>4. Children's Privacy (Age 9+)</h3>
          <p>
            ClearAlbum is rated for users aged 9 and above.
          </p>
          <p>
            We are committed to protecting the privacy of children. Since <strong>we do not collect any personal data whatsoever</strong>, our application is safe for use by children and does not pose a risk to their digital privacy. We do not knowingly collect personally identifiable information from anyone, including children under the age of 13.
          </p>
        </section>

        <section>
          <h3>5. Changes to This Policy</h3>
          <p>
            Although significant changes are unlikely given our offline nature, we may update this Privacy Policy to reflect changes in legal requirements. We will notify you of any changes by posting the new Privacy Policy on this page.
          </p>
        </section>

        <section>
          <h3>6. Contact Us</h3>
          <p>If you have any questions about how ClearAlbum works or about this Privacy Policy, please contact us:</p>
          <p>By email: <a href="mailto:cosyjfwan@gmail.com">cosyjfwan@gmail.com</a></p>
        </section>
      </div>
    </main>

    <footer class="footer">
      <p>&copy; {{ new Date().getFullYear() }} ClearAlbum Team. All rights reserved.</p>
    </footer>
  </div>
</template>

<script setup>
// No logic required for this static page
</script>

<style>
/* Global Reset */
body {
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  background-color: #ecfdf5; /* Very light green background */
  color: #064e3b;
  line-height: 1.6;
}

/* Layout */
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* Header */
.header {
  background: #ffffff;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  padding: 1rem 0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo-area {
  max-width: 800px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  align-items: center;
  gap: 12px;
}

/* New Clean Icon Style */
.clean-icon {
  width: 36px;
  height: 36px;
  border-radius: 8px;
  background: linear-gradient(135deg, #10b981, #059669); /* Emerald Gradient */
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 5px rgba(16, 185, 129, 0.4);
}

.clean-icon svg {
  width: 20px;
  height: 20px;
}

.header h1 {
  margin: 0;
  font-size: 1.5rem;
  color: #065f46;
  font-weight: 800;
  letter-spacing: -0.5px;
}

/* Content */
.content {
  flex: 1;
  padding: 40px 20px;
  width: 100%;
  box-sizing: border-box;
}

.paper {
  max-width: 800px;
  margin: 0 auto;
  background: #fff;
  padding: 40px;
  border-radius: 16px;
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
}

h2 {
  font-size: 2rem;
  margin-top: 0;
  color: #064e3b;
  border-bottom: 2px solid #d1fae5;
  padding-bottom: 15px;
}

.date {
  color: #6ee7b7; /* Light green text */
  color: #6b7280;
  font-size: 0.9rem;
  margin-bottom: 30px;
  font-style: italic;
}

section {
  margin-bottom: 35px;
}

h3 {
  color: #047857;
  font-size: 1.35rem;
  margin-bottom: 15px;
  font-weight: 700;
}

h4 {
  margin: 0 0 10px 0;
  color: #065f46;
  font-size: 1.1rem;
}

p, ul {
  color: #374151;
  margin-bottom: 15px;
}

/* Permission Box Styling */
.permission-box {
  background-color: #f0fdf4; /* Light mint bg */
  border: 1px solid #bbf7d0;
  border-radius: 8px;
  padding: 20px;
  margin-top: 15px;
}

.permission-box .icon {
  margin-right: 8px;
}

ul {
  padding-left: 20px;
}

li {
  margin-bottom: 8px;
}

strong {
  color: #065f46;
}

a {
  color: #10b981;
  text-decoration: none;
  font-weight: 600;
  transition: color 0.2s;
}

a:hover {
  color: #047857;
  text-decoration: underline;
}

/* Footer */
.footer {
  text-align: center;
  padding: 25px;
  color: #6b7280;
  font-size: 0.875rem;
  border-top: 1px solid #e5e7eb;
  background-color: #fff;
}

/* Mobile Responsiveness */
@media (max-width: 600px) {
  .paper {
    padding: 25px 20px;
  }
  
  h2 {
    font-size: 1.75rem;
  }
  
  .clean-icon {
    width: 32px;
    height: 32px;
  }
}
</style>