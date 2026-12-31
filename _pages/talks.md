
---
layout: page
title: Talks
permalink: /talks/
description: Featured talks, invited lectures, and educational workshops.
nav: true
nav_order: 3
---

<style>
.talk-entry {
  display: flex;
  align-items: flex-start;
  gap: 25px;
  margin-bottom: 30px;
}

.talk-image {
  flex: 0 0 32%;
  min-width: 0;
}

.talk-image img {
  display: block;
  width: 100%;
  height: auto;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.talk-content {
  flex: 1;
  min-width: 0;
}

.talk-content h4 {
  margin-top: 0;
  margin-bottom: 10px;
  font-size: 1.2rem;
  font-weight: 500;
}

@media (max-width: 576px) {
  .talk-entry {
    flex-direction: column;
    gap: 15px;
  }

  .talk-image {
    width: 100%;
    flex: none;
  }
}
</style>

## 2026

<div class="talk-entry">
  <div class="talk-image">
    <img src="{{ '/assets/img/talks/2026_KIITFE.jpg' | relative_url }}"
         alt="AI and Sensor Data Fusion for Geotechnical Monitoring">
  </div>
  <div class="talk-content">
    <h4>AI and Sensor Data Fusion for Geotechnical Monitoring: Self-Supervised Learning and Its Application</h4>
    <p>
      <strong>Workshop on AI-based Semiconductor Sensor Applications</strong><br>
      Korea Institute of Information &amp; Telecommunication Facilities Engineering<br>
      October 13, 2026
    </p>
    <p>
      This talk explores self-supervised learning and sensor data fusion for intelligent geotechnical monitoring, highlighting SSPM and GM-SIF applications at Busan New Port.
    </p>
    <ul>
      <li><strong>SSPM:</strong> Cross-site settlement prediction using limited early-stage observations.</li>
      <li><strong>GM-SIF:</strong> Integration of satellite PS-InSAR measurements and sparse ground settlement observations.</li>
    </ul>
  </div>
</div>

<hr>

<div class="talk-entry">
  <div class="talk-image">
    <img src="{{ '/assets/img/talks/2026_fomlig.jpg' | relative_url }}"
         alt="Introduction to Machine Learning and Deep Learning">
  </div>
  <div class="talk-content">
    <h4>Introduction to Machine Learning and Deep Learning for Geotechnical Engineers</h4>
    <p>
      <strong>GEO-AI One-Day Class</strong><br>
      Korean Geotechnical Society (KGS), FOMLIG<br>
      August 26, 2026
    </p>
    <p>
      A hands-on educational workshop introducing fundamental AI methodologies and their practical applications in geotechnical engineering.
    </p>
    <ul>
      <li>Machine learning and AutoML for pile bearing capacity estimation.</li>
      <li>Artificial neural networks for engineering prediction.</li>
      <li>Recurrent neural networks for settlement monitoring.</li>
      <li>Data leakage, overfitting, and site-wise validation.</li>
    </ul>
    <p><em>Appointed FOMLIG Council Lecturer for 2026.</em></p>
  </div>
</div>
