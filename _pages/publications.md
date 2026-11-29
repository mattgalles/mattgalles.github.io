---
layout: page
permalink: /publications/
title: Publications
description: Grouped by type, newest first.
nav: true
nav_order: 1
---

{% comment %}
  Each section lists the entries in _bibliography/papers.bib whose `category` field matches
  (journal, peer-reviewed, conference, presentation, report). Sections with no entries are commented out:
  remove the comment/endcomment around one once it has entries. Entries appear in file order.
{% endcomment %}

<style>
  /* pubs-wide: the publication list gets more room than the rest of the site (930px),
     which keeps long citations on fewer lines. The menu bar and footer widen with it so everything lines up. Other pages keep the narrower width for readable prose. */
  .container[role="main"],
  header .navbar .container,
  footer .container { max-width: 1140px; }
</style>

{% include bib_search.liquid %}

<div class="publications">

<h2>Journal articles</h2>
{% bibliography --group_by none --query @*[category=journal] %}

{% comment %}
<h2>Peer-reviewed conference papers</h2>
{% bibliography --group_by none --query @*[category=peer-reviewed] %}
{% endcomment %}

<h2>Conference papers</h2>
{% bibliography --group_by none --query @*[category=conference] %}

<h2>Presentations</h2>
{% bibliography --group_by none --query @*[category=presentation] %}

<h2>Technical reports &amp; theses</h2>
{% bibliography --group_by none --query @*[category=report] %}

</div>
