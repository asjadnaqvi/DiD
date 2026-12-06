---
layout: default
title: Resources
nav_order: 5
has_children: false
image: "/assets/images/DiD.png"
permalink: /docs/resources/
---

# Resources
{: .no_toc }

This section contains a miscellaneous collection of lecture notes, videos, papers, workshops, etc. Please feel free to suggest additional references.


<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Papers

**Scope.** This section tracks *methods*: papers that introduce estimators, diagnostics, or inference procedures, that are implemented in software, or that survey the field. Applications of DiD methods are deliberately out of scope — the applied literature now grows faster than any hand-curated list can track. See [The applied literature](#the-applied-literature) below for how to find it.

Papers are organized by topic rather than by year, and a paper can appear under more than one topic. All entries live in a structured data file, [`_data/papers.yml`](https://github.com/asjadnaqvi/DiD/blob/main/_data/papers.yml) — corrections and additions via pull request are very welcome: add one YAML block and this page updates itself.

{% assign all_papers = site.data.papers | sort: "year" | reverse %}

### Start here

If you are new to modern DiD, this shortlist is the fastest route in:
{% for p in all_papers %}{% if p.core %}
- {{ p.authors }} ({{ p.year }}). {% if p.url %}[{{ p.title }}]({{ p.url }}){% else %}{{ p.title }}{% endif %}{% if p.venue %}. *{{ p.venue }}*{% endif %}{% unless p.venue %}{% if p.status == "wp" %}. Working paper{% elsif p.status == "preprint" %}. Preprint{% endif %}{% endunless %}{% if p.software %}. Software: {% for s in p.software %}`{{ s }}`{% unless forloop.last %}, {% endunless %}{% endfor %}{% endif %}.
{%- endif %}{% endfor %}

{% for topic in site.data.topics %}
### {{ topic.title }}

*{{ topic.blurb }}*
{% for p in all_papers %}{% if p.topics contains topic.id %}
- {{ p.authors }} ({{ p.year }}). {% if p.url %}[{{ p.title }}]({{ p.url }}){% else %}{{ p.title }}{% endif %}{% if p.venue %}. *{{ p.venue }}*{% endif %}{% unless p.venue %}{% if p.status == "wp" %}. Working paper{% elsif p.status == "preprint" %}. Preprint{% endif %}{% endunless %}{% if p.software %}. Software: {% for s in p.software %}`{{ s }}`{% unless forloop.last %}, {% endunless %}{% endfor %}{% endif %}.{% if p.note %} {{ p.note }}{% endif %}
{%- endif %}{% endfor %}
{% endfor %}

### The applied literature

Applications of DiD methods are no longer listed here. The fastest way to find them — complete and current every day — is to browse the papers citing the canonical methods, for example:

- Callaway & Sant'Anna (2021): [citing papers on Semantic Scholar](https://api.semanticscholar.org/10.1016/j.jeconom.2020.12.001)
- Goodman-Bacon (2021): [citing papers on Semantic Scholar](https://api.semanticscholar.org/10.1016/j.jeconom.2021.03.014)
- de Chaisemartin & D'Haultfoeuille (2020): [citing papers on Semantic Scholar](https://api.semanticscholar.org/10.1257/aer.20181169)
- Sun & Abraham (2021): [citing papers on Semantic Scholar](https://api.semanticscholar.org/10.1016/j.jeconom.2020.09.006)

On any of those pages, open the *Citations* tab and filter by year or field. Google Scholar's "Cited by" on the same papers works equally well. Christine Cai also maintains a [working document](https://christinecai.github.io/PublicGoods/applied_micro_methods.pdf) listing recent applied-micro papers by method.

---

## Books
Here are some books and book-length resources that are useful for modern DiD work:

Clément de Chaisemartin, Xavier D'Haultfoeuille (2024). [Credible Answers to Hard Questions: Differences-in-Differences for Natural Experiments](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4487202). Working textbook under contract with Princeton University Press.

Martin Huber (2023). [Causal Analysis: Impact Evaluation and Causal Machine Learning with Applications in R](https://mitpress.mit.edu/9780262545914/causal-analysis/).

Sylvain Chabé-Ferret (2025). [Statistical Tools for Causal Inference](https://chabefer.github.io/STCI/).

Miguel Hernán, Jamie Robins (2022). [Causal Inference: What If](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/).

Nick Huntington-Klein (2021). [The Effect](https://theeffectbook.net/).

Scott Cunningham (2020). [Causal Inference: The Mix Tape](https://mixtape.scunning.com/).

Joshua D. Angrist, Jörn-Steffen Pischke (2014). [Mastering 'Metrics](https://www.masteringmetrics.com/).

Matheus Facure (2023). [Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/landing-page.html).


---

## Blogs and notes

The blogs are sort of listed in terms of relevance. At least the first five entries can be considered as recommendations:

Scott Cunningham's [Scott's Mixtape Substack](https://causalinf.substack.com/) is probably the best place on the internet for current discussions on DiD innovations. 

Beatriz Gietner's [DiD Digest](https://substack.com/@diddigest) has some really amazing in depth entries on the mechanisms behind recent DiD innovations.

Pedro Sant'Anna has shared a comprehensive list of [DiD resources](https://psantanna.com/did-resources/) on his personal website.

Jonathan Roth has shared a comprehensive list of [DiD resources](https://www.jonathandroth.com/did-resources/) on his personal website.

Christine Cai has a [working document](https://christinecai.github.io/PublicGoods/applied_micro_methods.pdf) which lists recent papers using different methods including DiDs.

Carlos Mendez has a post on [DiD in R](https://carlos-mendez.org/post/r_did/).

Matteo Courthoud. [Medium blog on Causal inference](https://medium.com/@matteo.courthoud)

Kyle Butts. [Personal blog with DiD entries](https://www.kylebutts.com/blog/).

Matheus Facure. [Causal Inference for The Brave and True](https://matheusfacure.github.io/python-causality-handbook/landing-page.html)

Davis Schönholzer has a series of lectures on DiD [here](https://www.davidschonholzer.com/teaching.html).

The World Bank's [Development Impact](https://blogs.worldbank.org/impactevaluations) blog has several entries on DiD:

*   24 Jan 2022: [Explaining why we should believe your DiD assumptions](https://blogs.worldbank.org/impactevaluations/explaining-why-we-should-believe-your-did-assumptions)
*   10 Jan 2022: [A new synthesis and key lessons from the recent difference-in-differences literature](https://blogs.worldbank.org/impactevaluations/new-synthesis-and-key-lessons-recent-difference-differences-literature)
*   04 Nov 2021: [DiD you see Beta? Beta who? Part 2](https://blogs.worldbank.org/impactevaluations/did-you-see-beta-beta-who-part-2)
*   02 Nov 2021: [DiD you see Beta? Beta who? Part 1](https://blogs.worldbank.org/impactevaluations/did-you-see-beta-beta-who-part-1)
*   30 Sep 2019: [What Are We Estimating When We Estimate Difference-in-Differences?](https://blogs.worldbank.org/impactevaluations/what-are-we-estimating-when-we-estimate-difference-differences)


An [Introduction to DiD with Multiple Time Periods](https://cran.r-project.org/web/packages/did/vignettes/multi-period-did.html) by Brantly Callaway, Pedro H.C. Sant'Anna.

Jeffrey Wooldridge has several notes on DiD which are shared on his [Dropbox](https://www.dropbox.com/sh/zj91darudf2fica/AADj_jaf5ZuS1muobgsnxS6Za?dl=0) including Stata dofiles.

Fernando Rios-Avila has a great explainer for the Callaway and Sant'Anna (2020) CS-DID logic on his [blog](https://friosavila.github.io/playingwithstata/main_csdid.html).


Andrew C. Baker has notes on [Difference-in-Differences Methodology](https://andrewcbaker.netlify.app/2019/09/25/difference-in-differences-methodology/) with supporting material on [GitHub](https://github.com/andrewchbaker).


---

## Videos and online lectures


Jonas Peters has a four part lecture series on YouTube:
* [Lecture 1](https://www.youtube.com/watch?v=zvrcyqcN9Wo)
* [Lecture 2](https://www.youtube.com/watch?v=bHOGP5o3Vu0)
* [Lecture 3](https://www.youtube.com/watch?v=Jp4UcgpVA2I)
* [Lecture 4](https://www.youtube.com/watch?v=ytnr_2dyyMU)

Yiqing Xu has a series of lecture on his [YouTube](https://www.youtube.com/@xuyiqing) channel.

Pedro H.C. Sant'Anna. [Triple Differences Research Designs at Causal Solutions](https://www.youtube.com/watch?v=LTuBEwASEJQ).

Brady Neal. [A brief introduction to causal inference](https://www.youtube.com/watch?v=DXBPtpBhGqo).

Nick Huntington-Klein has series of short videos on DiD literature on [YouTube](https://www.youtube.com/watch?v=yQXqdmenc6M&list=PLcTBLulJV_AK1hKtnO0-kYrU0D09K-kj8) as part of [The Effect](https://www.theeffectbook.net/) book series.

Ben Elsner has a [YouTube lecture series](https://www.youtube.com/playlist?list=PLyvUJLHD8IsJCB7ALqwjRG1BjL5JxE__H) on causal inference including the new DiD literature.

Jorge Perez Perez has a [YouTube lecture series](https://www.youtube.com/playlist?list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx) with his co-authors (see `xtevent` in the Stata section for paper and package) on event studies with the following sequence of videos:

* Jesse Shapiro, Christian Hansen: [Introduction to Linear Panel Event-Study Designs](https://www.youtube.com/watch?v=hOIB3PwntYg&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=1)
* Jorge Perez Perez: [Event-Study Plots: Basics](https://www.youtube.com/watch?v=pAOhWWiuhM8&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=2)
* Simon Freyaldenhoven: [Event-Study Plots: Suggestions](https://www.youtube.com/watch?v=PfMXAC3OGow&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=3)
* Simon Freyaldenhoven: [Approaches without Proxies or Instruments](https://www.youtube.com/watch?v=pXJisUpHi7Q&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=4)
* Jorge Perez Perez: [Approaches with Proxies or Instrumental Variables](https://www.youtube.com/watch?v=-HvaBoLhIMc&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=5)
* Jorge Perez Perez: [Performance of Different Estimators](https://www.youtube.com/watch?v=aZCXxwUQH7U&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=6)
* Simon Freyaldenhoven: [Heterogeneous Policy Effects](https://www.youtube.com/watch?v=P-nAUIyhujY&list=PLg-LvQ_7SfMD9d8kbSd_Ig_HB-5h6HCTx&index=7)

Josh Angrist (MIT) has an [animated video on DiD here](https://www.youtube.com/watch?v=eiffOVbYvNc).

Paul Goldsmith-Pinkham has a brilliant set of [slides on empirical methods including DiD on GitHub](https://github.com/paulgp/applied-methods-phd). These are also supplemented by his [YouTube lecture series](https://www.youtube.com/playlist?list=PLWWcL1M3lLlojLTSVf2gGYQ_9TlPyPbiJ).

Scott Cunningham: [CodeChella](https://causalinf.substack.com/p/codechella-announcement), one of the first DiD workshops, in July 2021. The recordings from the workshop are available at [YouTube](https://www.youtube.com/user/scunning/videos).

Taylor J. Wright organized an online [DiD reading group](https://taylorjwright.github.io/did-reading-group/) in the summer of 2021. The lectures can be viewed on [YouTube](https://www.youtube.com/channel/UCA7Idy0MfpP-uAjOebsFVuA/videos). Here is a playlist in the order they appear:

* Andrew Goodman-Bacon: [Difference-in-Differences with Variation in Treatment Timing](https://www.youtube.com/watch?v=m1xSMNTKoMs&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE). *27 April 2021*.
* Jonathan Roth: [Testing and Sensitivity Analysis for Parallel Trends](https://www.youtube.com/watch?v=F8C1xaPoRvM&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=2). *10 May 2021*.
* Pedro H.C. Sant'Anna: [Difference-in-Differences with Multiple Time Periods](https://www.youtube.com/watch?v=VLviaylakAo&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=3). *15 May 2021*.
* Akash Issar: [Two-way fixed effects estimators with heterogeneous treatment effects](https://www.youtube.com/watch?v=xA8dmXfucoE&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=4). *11 June 2021*.
* Kirill Borusyak: [Revisiting Event Study Designs: Robust and Efficient Estimation](https://www.youtube.com/watch?v=rdfTxWnudt4&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=5). *13 June 2021*.
* Kyle Butts: [Difference-in-Differences with Spatial Spillovers](https://www.youtube.com/watch?v=nZrsaqG9FI4&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=6). *29 June 2021*.
* John Gardner: [Two-stage differences in differences](https://www.youtube.com/watch?v=6mVfQkmpghY&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=7). *11 July 2021*.
* Brantly Callaway: [Difference-in-Differences with a Continuous Treatment](https://www.youtube.com/watch?v=mbEJuCFCgXo&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=8). *6 August 2021*.
* Clément de Chaisemartin: [Two-way Fixed Effects Regressions with Several Treatments](https://www.youtube.com/watch?v=UHeJoc27qEM&list=PLVObvb_htcuBt8mV9yNagt7hK9FL5KXeE&index=9). *4 September 2021*.
