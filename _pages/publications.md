---
layout: archive
title: "Publications & Preprints"
permalink: /publications/
author_profile: true
stylesheets:
  - /assets/css/pages/publications.css
---

<div class="publication">
<div class="pub-title">SARIA: Persistence-Aware KV Caching with Coordinated DRAM–SSD Reload for LLM Agents</div>
<div class="pub-authors"><strong style="text-decoration-line: underline;">Hui Li</strong>, Qihui Zhou, Xiao Yan, Shumeng Zhang, Zijie Dai, Zequn Gong, Mingcong Song, Guoping Long, Hongjie Si, James Cheng</div>
<div class="pub-venue-links">
    <span class="pub-venue">In submission</span>
    <span class="pub-links">[<a href="https://arxiv.org/abs/2610.31169">Paper</a>]</span>
</div>
<p class="pub-tldr"><em>TL;DR</em> SARIA limits SSD writes to KV blocks that agents reuse frequently or that DRAM evicts repeatedly. To speed up cache reloads, it paces DRAM reads so SSD transfers can share the available GPU bandwidth.</p>
</div>

<div class="publication">
<div class="pub-title">DRIP: Cracking the Proximity Graph Index for Vector Search</div>
<div class="pub-authors"><strong style="text-decoration-line: underline;">Hui Li</strong>, Shiyuan Deng, Xiao Yan, Shangqi Lu, James Cheng</div>
<div class="pub-venue-links">
    <span class="pub-venue">Proceedings of VLDB'27</span>
    <span class="pub-links">[<a href="https://github.com/howarlii/DRIP">Code</a>]</span>
</div>
<p class="pub-tldr"><em>TL;DR</em> DRIP starts with an inexpensive IVF index and builds an HNSW-style graph as queries arrive, adding vectors from frequently visited clusters first. As the graph grows, query throughput approaches that of a prebuilt HNSW index.</p>
</div>

<div class="publication">
<div class="pub-title">SAQ: Pushing the Limits of Vector Quantization through CodeAdjustment and Dimension Segmentation</div>
<div class="pub-authors"><strong style="text-decoration-line: underline;">Hui Li</strong>, Shiyuan Deng, Xiao Yan, Xiangyu Zhi, James Cheng</div>
<div class="pub-venue-links">
    <span class="pub-venue">Proceedings of SIGMOD'2026</span>
    <span class="pub-links">[<a href="https://arxiv.org/pdf/2509.12086">Paper</a>] [<a href="https://github.com/howarlii/SAQ">Code</a>]</span>
</div>
<p class="pub-tldr"><em>TL;DR</em> SAQ assigns more bits to high-variance segments of PCA-projected vectors and refines codes one coordinate at a time. At 9 bits per dimension, it quantizes vectors 59–85× as fast as RaBitQ across four datasets.</p>
</div>

<div class="publication">
<div class="pub-title">Metis: Bridging Text and Code Memory for Self-Evolving Agents</div>
<div class="pub-authors">Zijie Dai, Siuhin He, <strong style="text-decoration-line: underline;">Hui Li</strong>, Qihui Zhou, Jiajun Li, Mingcong Song, Guoping Long, Hongjie Si, Xin Yao, Lin Zhang, James Cheng, Xiao Yan</div>
<div class="pub-venue-links">
    <span class="pub-venue">In submission</span>
    <span class="pub-links">[<a href="https://arxiv.org/abs/2606.24151">Paper</a>]</span>
</div>
<p class="pub-tldr"><em>TL;DR</em> Metis records agent experience as text and turns recurring plans into validated tools. On AppWorld's official split, it raises ReAct's task completion rate from 51.8% to 60.1% while using 13.5% fewer execution tokens.</p>
</div>

<div class="publication">
<div class="pub-title">DistVS: Large-scale Vector Search with Compute-Memory Disaggregation</div>
<div class="pub-authors">Peiqi Yin, Xiao Yan, Shiyuan Deng, <strong style="text-decoration-line: underline;">Hui Li</strong>, Yifan Zhu, Xiangyu Zhi, Jingqi Mao, Ran Xu, Wenliang Zhang, James Cheng</div>
<div class="pub-venue-links">
    <span class="pub-venue">Proceedings of NSDI'26</span>
    <span class="pub-links">[<a href="https://www.usenix.org/conference/nsdi26/presentation/yin">Paper</a>]</span>
</div>
<p class="pub-tldr"><em>TL;DR</em> DistVS filters candidates using low-precision vectors in local memory and higher-precision vectors in remote memory before fetching exact vectors from SSDs. At 95% recall, it achieves 1.29–2.11× the throughput of the best baseline.</p>
</div>

<div class="publication">
<div class="pub-title">Gorgeous: Revisiting the Data Layout for Disk-Resident High-Dimensional Vector Search</div>
<div class="pub-authors">Peiqi Yin, Xiao Yan, Qihui Zhou, <strong style="text-decoration-line: underline;">Hui Li</strong>, Xiaolu Li, Lin Zhang, Meiling Wang, Xin Yao, James Cheng</div>
<div class="pub-venue-links">
    <span class="pub-venue">Proceedings of SIGMOD'2026</span>
    <span class="pub-links">[<a href="https://arxiv.org/abs/2508.15290">Paper</a>] [<a href="https://github.com/yinpeiqi/Gorgeous">Code</a>]</span>
</div>
<p class="pub-tldr"><em>TL;DR</em> Gorgeous caches adjacency lists in memory and stores each vector with its neighbors' lists on SSD. Compared with Starling at the same recall, it reduces disk reads by 39% and increases query throughput by 60% on average.</p>
</div>
