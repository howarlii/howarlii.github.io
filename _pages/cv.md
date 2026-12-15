---
layout: single
title: "Curriculum Vitae"
permalink: /cv/
cv_pdf: /files/HuiLi_cv_261215.pdf
author_profile: true
redirect_from:
  - /resume
stylesheets:
  - /assets/css/pages/cv.css
---

<div class="cv-container">
  <div class="cv-download">
    <p><a href="{{ page.cv_pdf | relative_url }}">Download my CV (PDF)</a></p>
  </div>

  <div class="pdf-container">
    <iframe src="{{ page.cv_pdf | relative_url }}" title="Hui Li's curriculum vitae" width="100%" height="800" loading="lazy"></iframe>
  </div>
</div>
