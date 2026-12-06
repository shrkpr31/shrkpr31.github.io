---
layout: page
permalink: /publications/
title: publications
description: 6 journal articles and 2 discussion papers, listed newest first within each section.
nav: true
nav_order: 2
---

<!-- _pages/publications.md
     The papers themselves live in _bibliography/papers.bib.
     Each entry has pubtype={journal} or pubtype={discussion}, which decides its section below,
     and abbr={...}, which is the short badge on the left (colours are in _data/venues.yml). -->

<div class="publications">

<p>
  Full citation counts are on my
  <a href="https://scholar.google.com/citations?user=JR7jf4MAAAAJ" target="_blank">Google Scholar profile</a>.
  Click <strong>Abs</strong> to read an abstract, or <strong>DOI</strong> to open the paper.
</p>

<h1>Journal articles</h1>

{% bibliography --query @article[pubtype=journal] %}

<h1>Discussion papers</h1>

{% bibliography --query @article[pubtype=discussion] %}

</div>
