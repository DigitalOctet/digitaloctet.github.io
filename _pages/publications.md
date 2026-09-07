---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: false
---

<!-- {% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %} -->

<p>
  <b style="font-size: 20px;">Efficient Fault Tolerance for Stateful Serverless Computing with Asymmetric Logging</b><br>
  Sheng Qi, <b>Haoyu Feng</b>, Xuanzhe Liu, Xin Jin<br>
  ACM Transactions on Computer Systems (<a href="https://dl.acm.org/journal/tocs">TOCS</a>), 2025.<br>
  [<a href="/files/Qi-TOCS25.pdf">PDF</a>] [<a href="https://doi.org/10.1145/3725985">DOI</a>]
</p>

<p>
  <b style="font-size: 20px;">GPU-Accelerated Belief Propagation for Program Analysis</b><br>
  <b>Haoyu Feng</b>, Xin Zhang<br>
  In Proceedings of the 41st IEEE/ACM International Conference on Automated Software Engineering (<a href="https://conf.researchr.org/home/ase-2026">ASE '26</a>).<br>
  [<a href="/files/Feng-ASE26.pdf">PDF</a>] [<a href="https://doi.org/10.1145/3832783.3834444">DOI</a>] [<a href="https://arxiv.org/abs/2509.22337">arXiv</a>] [<a href="https://doi.org/10.5281/zenodo.21188278">Artifact</a>]
</p>

<!-- New style rendering if publication categories are defined -->
<!-- {% if site.publication_category %}
  {% for category in site.publication_category  %}
    {% assign title_shown = false %}
    {% for post in site.publications reversed %}
      {% if post.category != category[0] %}
        {% continue %}
      {% endif %}
      {% unless title_shown %}
        <h2>{{ category[1].title }}</h2><hr />
        {% assign title_shown = true %}
      {% endunless %}
      {% include archive-single.html %}
    {% endfor %}
  {% endfor %}
{% else %}
  {% for post in site.publications reversed %}
    {% include archive-single.html %}
  {% endfor %}
{% endif %} -->



