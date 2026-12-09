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

This section tracks DiD *methods* papers that introduce estimators, diagnostics, or inference procedures, that are implemented in software, or that survey the field. Applications of DiD methods are not included here since this is an ever expanding field.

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


---

## Books
Here are some books and book-length resources that are useful for modern DiD work. Print editions and free online texts are both included; links point to publisher or author pages where possible.

Clément de Chaisemartin, Xavier D'Haultfoeuille. [Causal Inference with Differences-in-Differences: Credible Answers to Hard Questions](https://press.princeton.edu/books/paperback/9780691264189/causal-inference-with-differences-in-differences). Princeton University Press print edition. See the online [coding solutions](https://credible-answers.github.io/did_book/).

Martin Huber (2023). [Causal Analysis: Impact Evaluation and Causal Machine Learning with Applications in R](https://mitpress.mit.edu/9780262545914/causal-analysis/).

Sylvain Chabé-Ferret (2025). [Statistical Tools for Causal Inference](https://chabefer.github.io/STCI/).

Nick Huntington-Klein (2025). [The Effect: An Introduction to Research Design and Causality (2nd ed.)](https://www.routledge.com/The-Effect-An-Introduction-to-Research-Design-and-Causality/Huntington-Klein/p/book/9781032580227). The free [online text](https://theeffectbook.net/) is also available.

Scott Cunningham (2026). [Causal Inference: The Remix (2nd ed.)](https://yalebooks.yale.edu/book/9780300272444/causal-inference/). The [online second edition](https://mixtape.scunning.com/) is a work in progress; the [first edition](https://mixtape-1ed.netlify.app/) remains available online.

Miguel Hernán, Jamie Robins (2020). [Causal Inference: What If](https://miguelhernan.org/whatifbook). Free online-only text, updated by the authors; includes code and data.

Paul J. Gertler et al. (2016). [Impact Evaluation in Practice (2nd ed.)](https://www.worldbank.org/en/programs/sief-trust-fund/publication/impact-evaluation-in-practice). A free World Bank book with a chapter on difference-in-differences.

Joshua D. Angrist, Jörn-Steffen Pischke (2009). [Mostly Harmless Econometrics: An Empiricist's Companion](https://www.mostlyharmlesseconometrics.com/). Chapter 5 covers fixed effects, difference-in-differences, and panel data.

Joshua D. Angrist, Jörn-Steffen Pischke (2014). [Mastering 'Metrics](https://www.masteringmetrics.com/).

Matheus Facure Alves (2023). [Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/landing-page.html).


---

## Blogs and notes

The blogs are sort of listed in terms of relevance. At least the first five entries can be considered as recommendations:

The [Credible Answers](https://credible-answers.github.io/) site brings together a [guide to choosing a DiD estimator](https://credible-answers.github.io/Which-Difference-in-Differences-estimator-should-I-use/), software and tutorials, online textbook resources, and the [DID you know that… blog](https://credible-answers.github.io/nextjs-blog/).

Scott Cunningham's [Scott's Mixtape Substack](https://causalinf.substack.com/) is probably the best place on the internet for current discussions on DiD innovations. 

Beatriz Gietner's [DiD Digest](https://substack.com/@diddigest) has some really amazing in depth entries on the mechanisms behind recent DiD innovations.

Pedro H.C. Sant'Anna's [DiD resources](https://psantanna.com/did-resources/) include a 14-lecture course, shorter overview decks, a practitioner checklist, and replication materials for the *Journal of Economic Literature* practitioner's guide.

Jonathan Roth's [DiD resources](https://www.jonathandroth.com/did-resources/) link to [Advanced DiD course materials](https://github.com/Mixtape-Sessions/Advanced-DID), including lecture slides and coding exercises on staggered treatment and violations of parallel trends.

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
