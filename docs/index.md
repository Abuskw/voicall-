---
layout: default
title: Xen Limited — VoiceCall
---

<style>
  :root {
    --bg: #f8fafc;
    --card: #ffffff;
    --text: #0f172a;
    --muted: #475569;
    --border: #e2e8f0;
    --accent: #0f766e;
    --accent-soft: #f0fdfa;
    --warn-bg: #fffbeb;
    --warn-border: #f59e0b;
    --warn-text: #92400e;
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #0b0f19;
      --card: #111827;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --border: #1e293b;
      --accent: #2dd4bf;
      --accent-soft: rgba(45, 212, 191, 0.1);
      --warn-bg: rgba(245, 158, 11, 0.1);
      --warn-border: #d97706;
      --warn-text: #fde68a;
    }
  }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
    line-height: 1.6;
    margin: 0;
    padding: 2rem 1rem;
  }

  /* Override default Jekyll theme wrapper padding/width if needed */
  .container-lg, .markdown-body {
    max-width: 780px !important;
    margin: 0 auto !important;
    background: transparent !important;
  }

  .vc-wrap {
    max-width: 780px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
  }

  .vc-hero {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 2.25rem 2rem;
    text-align: center;
  }

  .vc-hero h1 {
    font-size: 2rem;
    margin: 0 0 0.5rem;
    letter-spacing: -0.02em;
    border: none;
  }

  .vc-tagline {
    color: var(--accent);
    font-weight: 600;
    font-size: 1.05rem;
    margin: 0 0 0.75rem;
  }

  .vc-hero p {
    color: var(--muted);
    margin: 0 auto;
    max-width: 560px;
  }

  .vc-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 1.5rem 1.75rem;
  }

  .vc-card h2 {
    font-size: 1.2rem;
    margin: 0 0 1rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--border);
  }

  .vc-table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 0.5rem;
  }

  .vc-table td {
    padding: 0.65rem 0.5rem;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
    font-size: 0.95rem;
  }

  .vc-table tr:last-child td {
    border-bottom: none;
  }

  .vc-table td:first-child {
    font-weight: 600;
    color: var(--muted);
    width: 38%;
  }

  .vc-badge {
    display: inline-block;
    background: var(--accent-soft);
    color: var(--accent);
    padding: 0.3rem 0.75rem;
    border-radius: 999px;
    font-size: 0.85rem;
    font-weight: 600;
    margin: 0.5rem 0 1rem;
  }

  .vc-notice {
    background: var(--warn-bg);
    border-left: 4px solid var(--warn-border);
    color: var(--warn-text);
    padding: 0.85rem 1rem;
    border-radius: 8px;
    font-size: 0.92rem;
    margin-top: 1rem;
  }

  .vc-links {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
  }

  .vc-links a {
    display: inline-block;
    padding: 0.5rem 1rem;
    border-radius: 8px;
    border: 1px solid var(--border);
    color: var(--text);
    text-decoration: none;
    font-weight: 500;
    font-size: 0.9rem;
    transition: border-color 0.15s ease;
  }

  .vc-links a:hover {
    border-color: var(--accent);
    color: var(--accent);
  }

  .vc-footer {
    text-align: center;
    color: var(--muted);
    font-size: 0.88rem;
    padding: 0.75rem 0 1.5rem;
  }
</style>

<div class="vc-wrap">

  <div class="vc-hero">
    <h1>Xen Limited</h1>
    <p class="vc-tagline">VoiceCall — Call your people over data. No airtime. No chat. Just calls.</p>
    <p>VoiceCall is a voice-over-internet (VoIP) Android calling app built for Nigeria — a product of <strong>Xen Limited</strong>, a company registered in Nigeria.</p>
  </div>

  <div class="vc-card">
    <h2>About Xen Limited</h2>
    <p>Xen Limited is a Nigerian technology company. Our flagship product is <strong>VoiceCall</strong> — an Android voice calling app that lets users call other VoiceCall users over Wi-Fi or mobile data.</p>
    <table class="vc-table">
      <tr>
        <td>Registered name</td>
        <td>Xen Limited</td>
      </tr>
      <tr>
        <td>RC / BN number</td>
        <td>10088447</td>
      </tr>
      <tr>
        <td>Registered address</td>
        <td>No 3 Tudun Wada<br>Katsina, Katsina, Nigeria</td>
      </tr>
      <tr>
        <td>Country</td>
        <td>Nigeria</td>
      </tr>
      <tr>
        <td>Email</td>
        <td><a href="mailto:xentechnologies@gmail.com">xentechnologies@gmail.com</a></td>
      </tr>
      <tr>
        <td>Phone</td>
        <td><a href="tel:08132048409">08132048409</a></td>
      </tr>
    </table>
  </div>

  <div class="vc-card">
    <h2>Product: VoiceCall</h2>
    <p>VoiceCall is a voice-over-internet (VoIP) calling app for Android.</p>
    <p><strong>Use case:</strong> Personal voice calls between VoiceCall users in Nigeria — over Wi-Fi or mobile data, without using airtime. No chat, no status, no social feed. Just one-to-one voice calls.</p>

    <span class="vc-badge">Data usage: ~0.6 MB per minute</span>

    <p><strong>How it works:</strong></p>
    <ol>
      <li>Install VoiceCall on your Android phone</li>
      <li>Verify your phone number</li>
      <li>Find friends already on VoiceCall from your contacts</li>
      <li>Tap to call — the other person's phone rings</li>
      <li>Talk over Wi-Fi or mobile data</li>
    </ol>

    <p><strong>Key features:</strong></p>
    <ul>
      <li>Voice calls over Wi-Fi or mobile data — <strong>no airtime used</strong></li>
      <li>End-to-end encrypted audio (DTLS-SRTP) — only you and the other person can hear the call</li>
      <li>No chat, no status, no social feed — just calls</li>
      <li>Call history, favourites, and quick contact access</li>
      <li>Block and report for safety</li>
      <li>Available for Android</li>
    </ul>

    <div class="vc-notice">
      <strong>Important:</strong> VoiceCall is not a replacement for your phone's dialer. VoiceCall cannot connect emergency services. In an emergency in Nigeria, dial <strong>112</strong>.
    </div>
  </div>

  <div class="vc-card">
    <h2>Contact</h2>
    <p>For support, business enquiries, or abuse reports:</p>
    <table class="vc-table">
      <tr>
        <td>Company</td>
        <td>Xen Limited</td>
      </tr>
      <tr>
        <td>Email</td>
        <td><a href="mailto:xentechnologies@gmail.com">xentechnologies@gmail.com</a></td>
      </tr>
      <tr>
        <td>Phone</td>
        <td><a href="tel:08132048409">08132048409</a></td>
      </tr>
      <tr>
        <td>Address</td>
        <td>No 3 Tudun Wada, Katsina, Nigeria</td>
      </tr>
    </table>
  </div>

  <div class="vc-card">
    <h2>Legal</h2>
    <div class="vc-links">
      <a href="https://voicecall.com.ng/terms">Terms of Service</a>
      <a href="https://voicecall.com.ng/privacy">Privacy Policy</a>
    </div>
  </div>

  <div class="vc-footer">
    <em>VoiceCall is a product of Xen Limited — Nigeria</em>
  </div>

</div>
