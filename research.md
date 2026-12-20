---
layout: default
title: Research | Naibao Zhao
tagline: 
description: quantitative marketing, empirical IO, applied micro, household finance.
---

<nav class="fs-sidenav" aria-label="Research sections">
  <div class="fs-sidenav-title active"><a href="/research">Research</a></div>
  <ul>
    <li><a href="#publications">Publications</a></li>
    <li><a href="#selected-working-papers">Working Papers</a></li>
  </ul>
</nav>

<div class="fs-mobile-nav" id="fs-mnav">
  <button class="fs-mobile-toggle" type="button" aria-label="Open research menu" aria-expanded="false" onclick="var n=this.parentNode;var o=n.classList.toggle('open');this.setAttribute('aria-expanded',o?'true':'false');">
    <span></span><span></span><span></span>
  </button>
  <div class="fs-mobile-menu">
    <a href="#publications">Publications</a>
    <a href="#selected-working-papers">Working Papers</a>
  </div>
</div>

<style>
html { scroll-behavior: smooth; scroll-padding-top: 20px; }
</style>

<!--
<div class="navbar">
    <div class="navbar-inner">
        <ul class="nav">
            <li><a href="#current">current courses</a></li>
            <li><a href="#shortcourses">short courses</a></li>
            <li><a href="#misc">misc lectures</a></li>
            <li><a href="#old">former courses</a></li>
        </ul>
    </div>
</div> -->
 
<!-- ============ 摘要展开功能的样式(只需保留一份) ============ -->
<style>
.pub-list { list-style: none; padding-left: 0; }
.pub-list > li { margin-bottom: 1em; line-height: 1.5; }
.pub-list > li::after { content: ""; display: block; height: 0.5em; clear: both; }
.pub-venue { font-size: 13.5px; }
.pub-list code { color: var(--text-muted); }
.abs-toggle { cursor: pointer; color: var(--accent); -webkit-user-select: none; user-select: none; }
.abs-toggle:hover { text-decoration: underline; }
.abs-arrow { display: inline-block; transition: transform .2s ease; margin-right: 2px; font-size: 0.85em; }
.abs-toggle.open .abs-arrow { transform: rotate(90deg); }
.abstract { max-height: 0; overflow: hidden; opacity: 0; transition: max-height .35s ease, opacity .25s ease, margin .35s ease; }
.abstract.open { max-height: 1600px; opacity: 1; margin-top: .55em; }
.abstract-body { background: var(--abstract-bg); border-left: 3px solid var(--accent); padding: 10px 14px; font-size: 13.5px; line-height: 1.6; text-align: justify; color: var(--text); }
.paper-fig { float: right; width: 260px; margin: 4px -20px 10px 20px; }
.paper-fig img { width: 100%; height: auto; display: block; background: var(--abstract-bg); border-radius: 6px; padding: 6px; cursor: zoom-in; box-sizing: border-box; }
.paper-fig-m { display: none; }
@media (max-width: 640px) {
  .paper-fig { display: none; }
  .paper-fig-m { display: block; margin: 10px 0 8px; }
  .paper-fig-m img { width: 100%; max-width: 420px; height: auto; display: block; background: var(--abstract-bg); border-radius: 6px; padding: 5px; cursor: zoom-in; box-sizing: border-box; }
}
.zoom-overlay { position: fixed; inset: 0; z-index: 9999; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 12px; padding: 24px; background: rgba(20, 24, 28, 0.9); cursor: zoom-out; }
.zoom-overlay img { max-width: 94vw; max-height: calc(100vh - 110px); object-fit: contain; background: #fff; border-radius: 6px; box-shadow: 0 10px 40px rgba(0,0,0,0.4); }
.zoom-overlay .zoom-cap { color: #fff; font-size: 14px; max-width: 94vw; text-align: center; }
.zoom-overlay .zoom-x { position: absolute; top: 14px; right: 20px; font-size: 32px; line-height: 1; background: transparent; border: none; cursor: pointer; color: #fff; padding: 0; }

.ri-box { margin: 10px 0 24px; font-size: 14px; position: relative; padding-left: 20px; }
.ri-box .ri-heading { margin: 0 0 10px 0; font-size: 1.5rem; color: var(--heading); font-family: "Cormorant", Georgia, "Times New Roman", serif; font-weight: 600; margin-left: -20px; }
.ri-row { display: flex; align-items: baseline; gap: 10px; margin-bottom: 8px; }
.ri-row:last-of-type { margin-bottom: 0; }
.ri-label { color: var(--text-muted); font-weight: 600; flex: 0 0 auto; min-width: 72px; }
.ri-row-upcoming { margin-top: -2px; }
.ri-upcoming-inline { color: var(--text-muted); font-style: italic; align-self: center; margin-right: 2px; }
.ri-tags { display: flex; flex-wrap: wrap; gap: 6px 8px; flex: 1 1 auto; }
.ri-tag { background: transparent; color: var(--text); border: 1px solid var(--table-border); border-radius: 999px; padding: 2px 10px; font: inherit; font-size: 13px; cursor: pointer; transition: background .15s, color .15s, border-color .15s; }
.ri-tag:hover { border-color: var(--accent); color: var(--accent); }
.ri-tag.active { background: var(--accent); color: #fff; border-color: var(--accent); }
.ri-tag .ri-count { opacity: 0.65; margin-left: 4px; font-size: 11.5px; }
.ri-tag.active .ri-count { opacity: 0.9; }
.ri-tag-upcoming { background: transparent; color: var(--text-muted); border: 1px dashed var(--table-border); cursor: default; }
.ri-tag-upcoming:hover { border-color: var(--table-border); color: var(--text-muted); }
.ri-clear { position: absolute; top: 18px; right: 18px; color: var(--accent); font-size: 12.5px; cursor: pointer; text-decoration: none; display: none; }
.ri-clear.visible { display: inline; }
.ri-clear:hover { text-decoration: underline; }
.pub-list > li.ri-hidden { display: none; }
</style>
 
<div class="ri-box" id="ri-box">
  <div class="ri-heading">Research Interests</div>
  <a class="ri-clear" id="ri-clear">show all</a>
  <div class="ri-row">
    <span class="ri-label">Fields:</span>
    <div class="ri-tags">
      <button class="ri-tag" data-tag="field-qm">Quantitative Marketing</button>
      <button class="ri-tag" data-tag="field-econ">Economics</button>
    </div>
  </div>
  <div class="ri-row">
    <span class="ri-label">Methods:</span>
    <div class="ri-tags">
      <button class="ri-tag" data-tag="method-structural">Structural Modeling and Estimation</button>
      <button class="ri-tag" data-tag="method-rfwt">Reduced Form with Theory</button>
      <button class="ri-tag" data-tag="method-causal">Causal Inference</button>
      <button class="ri-tag" data-tag="method-experiment">Field Experiment</button>
      <button class="ri-tag" data-tag="method-ml">Machine Learning</button>
    </div>
  </div>
  <div class="ri-row">
    <span class="ri-label">Topics:</span>
    <div class="ri-tags">
      <button class="ri-tag" data-tag="topic-contested">Contested Goods Marketing</button>
      <button class="ri-tag" data-tag="topic-methodsdev">Empirical Methods Development</button>
    </div>
  </div>
  <div class="ri-row ri-row-upcoming">
    <span class="ri-label" aria-hidden="true"></span>
    <div class="ri-tags">
      <span class="ri-upcoming-inline">Upcoming:</span>
      <span class="ri-tag ri-tag-upcoming">Social Media and Content Creator Marketing</span>
      <span class="ri-tag ri-tag-upcoming">Digital Platforms and Society</span>
    </div>
  </div>
</div>

<h2 id="publications"><a name="instructor"></a>Publications</h2>
 
<ul class="pub-list">
<li data-tags="field-econ method-causal">The Devil in the Air: Air Pollution and Dementia<br/>
  <code>with <a href="https://www.tru.ca/biogen/meng-sun.html" target="_blank">Meng Sun</a> and <a href="https://myweb.cuhk.edu.cn/emilyzheng" target="_blank">Emily Zheng</a></code><br/>
  <span class="pub-venue"><strong><em>Journal of Environmental Economics and Management (JEEM)</em></strong>, 2024.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="{{ BASE_PATH }}/research/dementia_final_JEEM.pdf" target="_blank">manuscript</a> | <a href="{{ BASE_PATH }}/research/dementia_2024_JEEM.pdf" target="_blank">online</a></code></span>
  <div class="abstract"><div class="abstract-body">We study the causal relationship between air pollution and dementia prevalence. Leveraging the strict air pollution regulations implemented during the 2008 Beijing Olympics and employing a Synthetic Difference-in-Differences (SDID) approach, we find that a 1 µg/m³ decrease in annual PM10 levels corresponds to a 0.82 percentage point reduction in dementia prevalence (equivalent to 2.39% of the mean). Analyses across demographics show a more pronounced impact on vulnerable groups. Moreover, an economic assessment suggests that a 10 µg/m³ reduction in China's air pollution in 2010 could generate up to 2.36 billion US dollars in benefits due to a lower dementia prevalence. These results highlight the potential public health gains achievable through air pollution regulations.</div></div>
</li>
<li data-tags="field-econ method-structural">Subjective Belief on Housing Return and Its Implications on the Asset Allocations of Chinese Households<br/>
  <code>with Yuting Wang, <a href="https://riem.swufe.edu.cn/info/2881/18761.htm" target="_blank">Bing Xu</a>, and <a href="https://riem.swufe.edu.cn/info/2881/18721.htm" target="_blank">Maxwell Pak</a></code><br/>
  <span class="pub-venue"><strong><em>Economic Research Journal (ERJ)</em></strong>, 2023.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a></code></span>
  <div class="abstract"><div class="abstract-body">Housing plays a dominant role in Chinese households' asset allocation, while the share of risky financial assets, particularly stocks, remains disproportionately low. Existing literature has largely documented the stylized fact of Chinese households' "heavy real estate, light risky financial assets" allocation pattern, but whether this allocation structure is efficient has not been thoroughly studied. Using data from the 2019 China Household Finance Survey and historical asset performance data, this paper first documents that the mean-variance of Chinese households' actual portfolio returns is inconsistent with the mean-variance of efficient portfolios predicted by classical portfolio theory, and proposes that households' biased subjective beliefs about housing return distributions may be a primary driver of this phenomenon. We further incorporate this hypothesis into a standard mean-variance portfolio theory framework, constructing a structural model of asset allocation with subjective beliefs, empirically testing this hypothesis and quantitatively examining its impact on Chinese households' asset allocation. Structural estimation results show that Chinese households generally overestimate the expected return on housing by an average of 2.8 percentage points. More importantly, households' cognitive biases regarding expected housing returns vary at the city level: households in first-tier cities underestimate expected housing returns, while households in non-first-tier cities overestimate expected housing returns by up to 4.9 percentage points. Counterfactual analysis shows that overestimating expected housing returns reduces Chinese households' wealth by an average equivalent to 5.2 percentage points of annual household income, and by up to 8.9 percentage points in non-first-tier cities.</div></div>
</li>
<li data-tags="field-econ method-structural">Uncertainty in Procurement Contracting with Time Incentives<br/>
  <code>with <a href="https://sites.google.com/view/wenzhenggao" target="_blank">Wenzheng Gao</a> and <a href="https://sites.google.com/view/daiqiang/home?authuser=0" target="_blank">Daiqiang Zhang</a></code><br/>
  <span class="pub-venue"><strong><em>International Economic Review (IER)</em></strong>, 2021.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="{{ BASE_PATH }}/research/ab_final_IER.pdf" target="_blank">manuscript</a> | <a href="{{ BASE_PATH }}/research/ab_2021_IER.pdf" target="_blank">online</a></code></span>
  <div class="abstract"><div class="abstract-body">This article studies cost-plus-time (A+B) procurement contracting with time incentives in the highway construction industry. In the presence of construction uncertainty, the contractor's actual completion time may deviate from the bid completion time, and the A+B contract design is not ex post efficient. Using data from highway procurement contracts in California, we show that an ex post efficient lane rental contract would reduce the social cost by $41.39 million (43.11%) on average. Moreover, the average commuter cost would decrease by $62.06 million (78.96%), suggesting a substantial reduction in the construction externality to commuters from lane rental contracts.</div></div>
</li>
<li data-tags="field-econ method-structural">Effects of Minimum Wage on Workers&rsquo; On-the-Job Effort and Labor Market Outcomes<br/>
  <code>with <a href="https://www.tru.ca/biogen/meng-sun.html" target="_blank">Meng Sun</a></code><br/>
  <span class="pub-venue"><strong><em>Economic Modelling</em></strong>, 2021.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="{{ BASE_PATH }}/research/minimum_wage_2021_EM.pdf" target="_blank">online</a></code></span>
  <div class="abstract"><div class="abstract-body">Can higher minimum wages motivate workers to work harder? If so, what are the effects of workers' on-the-job effort responses on the labor market outcomes? To answer these questions, we apply a model with directed on-the-job search and dynamic incentive contracts in a frictional labor market. The steady-state comparison of the calibrated model shows that a higher minimum wage increases workers' on-the-job effort. It also reduces the average hiring and layoff rates. Since the reduction in the hiring rate is higher than the reduction in the layoff rate, the unemployment rate increases, and hence lowers the aggregate output. Moreover, we find that the higher minimum wage has a spillover effect on higher-income workers. It suggests that agents' incentive decisions can provide a new explanation of the spillover effect of the minimum wage. Lastly, shutting down the effort channel leads to greater labor market impacts. These results suggest that workers' on-the-job effort responses have moderate offsetting effects on the cost of the higher minimum wage.</div></div>
</li>
<li data-tags="field-econ method-rfwt">Income Inequality, Liquidity Constraints and China&rsquo;s Household Savings Rate<br/>
  <code>with <a href="https://artsci.tamu.edu/economics/contact/profiles/li-gan.html" target="_blank">Li Gan</a> and <a href="https://riem.swufe.edu.cn/info/2881/18731.htm" target="_blank">Yongzhi Sun</a></code><br/>
  <span class="pub-venue"><strong><em>Economic Research Journal (ERJ)</em></strong>, 2018.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a></code></span>
  <div class="abstract"><div class="abstract-body">Using three independent nationally representative micro-level datasets — the China Household Finance Survey (CHFS), the China Family Panel Studies (CFPS), and the Chinese Household Income Project (CHIP) — this paper examines China's high household savings rate from the perspective of the interaction between income distribution and liquidity constraints. The findings show that: (1) high-income households have significantly higher savings rates than low-income households; (2) although all households may face liquidity constraints, low-income households face a much higher probability of being liquidity constrained than high-income households, and the presence of liquidity constraints significantly raises household savings rates; (3) widening income inequality and tightening liquidity constraints lead to higher aggregate household savings rates; (4) low-income households have a much higher marginal propensity to consume than high-income households. These empirical findings are not only consistent with the predictions of heterogeneous-agent intertemporal savings models, but also provide new insights for government policies aimed at boosting consumption: reducing income inequality is not only a viable policy for lowering China's household savings rate, but also a policy that promotes economic growth and structural transformation.</div></div>
</li>
</ul>
<!-- [In Chinese: "房产预期回报率视角下的中国家庭资产配置"，<strong>《经济研究》</strong>2023年第1期。] -->
<!-- [In Chinese: "收入不平等、流动性约束与中国家庭储蓄率"，<strong>《经济研究》</strong>2018年第12期。该文被人大复印报刊资料《国民经济管理》2019 年第 4 期全文转载。] -->
 
---
<h2 id="selected-working-papers"><a name="workingpapers"></a>Selected Working Papers</h2>
 
<ul class="pub-list">
<li data-tags="field-qm method-ml topic-methodsdev"><div class="paper-fig"><img class="zoomable" src="{{ BASE_PATH }}/research/web_targeting_waterfall.png" alt="Targeting Customers and Measuring Campaign Effects under Model Uncertainty" data-caption="Targeting Customers and Measuring Campaign Effects under Model Uncertainty"></div>Targeting Customers and Measuring Campaign Effects under Model Uncertainty<br/>
  <code>with Li Zheng</code><br/>
  <span class="pub-venue"><strong><em>Preparing for submission</em></strong>, 2026.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="{{ BASE_PATH }}/research/targeting_manuscript.pdf" target="_blank">manuscript</a></code></span>
  <div class="paper-fig-m"><img class="zoomable" src="{{ BASE_PATH }}/research/web_targeting_waterfall.png" alt="Targeting Customers and Measuring Campaign Effects under Model Uncertainty" data-caption="Targeting Customers and Measuring Campaign Effects under Model Uncertainty"></div>
  <div class="abstract"><div class="abstract-body">This paper examines how firms should estimate and act on heterogeneous treatment effects, or conditional average treatment effects (CATEs), when competing causal machine learning methods disagree. We propose a model averaging framework that addresses model uncertainty through three choices: the criterion for evaluating CATE estimates, the weights for combining them, and, for targeting, the customer characteristics used for treatment assignment. Effect-focused model averaging (EF-MA) selects weights to improve the accuracy of reported treatment-effect summaries, and value-focused model averaging (VF-MA) jointly selects customer characteristics and weights to maximize policy value. We establish oracle guarantees without requiring any candidate to be correctly specified and evaluate our methods in two real-world applications. In an e-mail experiment, EF-MA reduces the error of a two-group effect summary by about 25% relative to selecting the most accurate CATE model. In a promotion experiment, VF-MA increases targeting profit by 11% relative to selecting the most accurate CATE model and by 8% relative to selecting the most profitable one. Our methods offer firms an alternative approach to navigating model uncertainty, with the potential to improve the measurement of campaign effects and the economic value of customer targeting.</div></div>
</li>
<li data-tags="field-qm method-causal topic-contested"><div class="paper-fig"><img class="zoomable" src="{{ BASE_PATH }}/research/web_event_study.png" alt="Legal but Unwelcome: Recreational Cannabis Dispensaries and Consumer Patronage at Nearby Businesses" data-caption="Legal but Unwelcome: Recreational Cannabis Dispensaries and Consumer Patronage at Nearby Businesses"></div>Legal but Unwelcome: Recreational Cannabis Dispensaries and Consumer Patronage at Nearby Businesses<br/>
  <code>with <a href="https://poole.ncsu.edu/people/fangfei-guo/" target="_blank">Fangfei Guo</a> and <a href="https://mays.tamu.edu/directory/yan-lucy-liu/" target="_blank">Yan (Lucy) Liu</a></code><br/>
  <span class="pub-venue"><strong><em>Reject and Resubmit, Marketing Science</em></strong>, 2026.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7742780" target="_blank">SSRN</a> | <a href="{{ BASE_PATH }}/research/rcd_manuscript.pdf" target="_blank">New draft coming soon</a></code></span>
  <div class="paper-fig-m"><img class="zoomable" src="{{ BASE_PATH }}/research/web_event_study.png" alt="Legal but Unwelcome: Recreational Cannabis Dispensaries and Consumer Patronage at Nearby Businesses" data-caption="Legal but Unwelcome: Recreational Cannabis Dispensaries and Consumer Patronage at Nearby Businesses"></div>
  <div class="abstract"><div class="abstract-body">This study estimates the impacts of recreational cannabis dispensary licensing on consumer visits to nearby businesses. Using weekly foot traffic data from Los Angeles and a spatial stacked difference-in-differences design, we find that licensing reduces visits to businesses within 1.5 miles of a dispensary by 3.9%, relative to those located 1.5–2 miles away. The decline emerges gradually, persists over time, and diminishes with distance, but it becomes larger and extends farther where dispensaries are more concentrated. Changes in discretionary shopping, same-day trips, and online purchases are consistent with perceived disorder discouraging visits to nearby businesses. Our findings imply that the licensing of a socially contested retailer can impose negative spillovers on nearby businesses, even without direct product-market competition, highlighting an overlooked local consequence of cannabis legalization.</div></div>
</li>
<li data-tags="field-econ topic-methodsdev">Identification and Estimation of Binary Choice Models with Social Interactions and Unknown Group Structures<br/>
  <code>with <a href="https://people.tamu.edu/~yonghongan/" target="_blank">Yonghong An</a> and <a href="https://sites.google.com/view/wenzhenggao" target="_blank">Wenzheng Gao</a></code><br/>
  <span class="pub-venue"><strong><em>under review.</em></strong></span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7369873" target="_blank">SSRN</a> | <a href="{{ BASE_PATH }}/research/binarySI.pdf" target="_blank">manuscript</a></code></span>
  <div class="abstract"><div class="abstract-body">This paper studies identification and estimation of a game-theoretic binary choice model with social interactions where the group structure is latent. By exploiting two proxies for the group characteristics, we show that peer effects can be identified even though the group structures are unobservable. Based on the identification method, a semiparametric nonlinear least square estimator is proposed. Monte Carlo experiments demonstrate that the semiparametric estimator has good finite-sample performance. In the empirical application of our method, we find positive and significant peer effects among students in their choices regarding private schoolwork tutoring, and show that ignoring the latent group structures can lead to significant bias in the estimation of peer effects.</div></div>
</li>
<li data-tags="field-econ method-experiment">Empathy, Social Networks, and Academic Achievement: Experimental Evidence on Cross-Productivity in Skill Formation<br/>
  <code>with <a href="https://www.flaviocunha.com/" target="_blank">Fl&aacute;vio Cunha</a>, <a href="https://sites.google.com/view/qinyouhu" target="_blank">Qinyou Hu</a>, and <a href="https://sites.google.com/view/yimingxia/home?authuser=0" target="_blank">Yiming Xia</a></code><br/>
  <span class="pub-venue"><strong><em>under review.</em></strong></span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="https://www.nber.org/papers/w35370" target="_blank">NBER</a></code></span>
  <div class="abstract"><div class="abstract-body"> We evaluate a parent-directed empathy development program for middle school students in China using a randomized trial with 2,246 students. The four-month mobile app intervention produced short-run gains in empathy and reduced bullying but no immediate academic effects. Over the longer term, treatment students were 3.2 percentage points more likely to enter elite high schools and 2.5 percentage points less likely to miss the entrance exam. We trace these gains to improved self-beliefs and a restructuring of classroom friendship networks that reduced academic homophily, revealing a social channel of cross-productivity: non-cognitive investments can reshape peer relationships to improve academic outcomes.</div></div>
</li>
<li data-tags="field-econ method-structural">Potential Earnings Effects of Extending Compulsory Education and the Underlying Mechanisms<br/>
  <code>with Shiyu Xie and <a href="https://riem.swufe.edu.cn/info/2881/18761.htm" target="_blank">Bing Xu</a></code><br/>
  <span class="pub-venue"><strong><em>Revise and Resubmit, Economic Research Journal (ERJ)</em></strong>, 2026.</span><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a></code></span>
  <div class="abstract"><div class="abstract-body">The extension of compulsory education has been formally placed on the agenda of China's 15th Five-Year Plan. Because the policy is still under deliberation, its potential earnings effects can neither be assessed ex post nor verified in the short term through randomized controlled trials. Ex ante policy evaluation based on a structural model, by characterizing heterogeneity in individual ability and family background, can predict how households would adjust their educational choices under different institutional designs and how these adjustments would affect labor-market earnings, thereby providing quantitative evidence for policy deliberation. Using microdata from the China Family Panel Studies (CFPS), this paper builds a generalized Roy model of sequential educational choices and earnings that incorporates cognitive and non-cognitive abilities within a unified framework, and first estimates the returns at each educational choice node under the current system. Unlike conventional Mincer returns, the returns to educational choice estimated here consist of two components: the direct return to the credential and the continuation value. The estimates show that the direct returns to general and vocational high school differ only slightly, but choosing general high school yields a continuation value of 9.5% — the additional expected return gained from opening the path to further education. Meanwhile, about 21.8% of high school students would have a higher expected return from vocational high school, indicating that the income-maximizing educational pathway varies with individual endowments. Building on this, the paper simulates the earnings effects of two reform scenarios: extending compulsory education to 12 years while retaining academic–vocational tracking, and extending it to 12 years while abolishing tracking. With university admission quotas held fixed, the two reforms raise per capita annual earnings by 5.97% and 2.62%, respectively, so the reform that retains tracking has the larger average effect. Mechanism analysis shows that the earnings gains come mainly from correcting the educational mismatch of groups misallocated under the current system. Extending compulsory education brings into upper secondary school those individuals who would earn more by attending high school yet leave school too early, thereby correcting vertical mismatch; retaining academic–vocational tracking leaves room for individuals to choose between general and vocational high school according to their own circumstances, preventing horizontal mismatch from worsening. When university admission quotas are removed, the continuation value of general high school can be fully realized and the earnings effects of the two reforms become similar in magnitude, suggesting that the relative effectiveness of tracking depends on the structure of human capital and the scale of higher education.</div></div>
</li>
<li data-tags="field-econ method-experiment">Reducing Bullying: Evidence from a Parental Involvement Program on Empathy Education<br/>
  <code>with <a href="https://www.flaviocunha.com/" target="_blank">Fl&aacute;vio Cunha</a>, <a href="https://sites.google.com/view/qinyouhu" target="_blank">Qinyou Hu</a>, and <a href="https://sites.google.com/view/yimingxia/home?authuser=0" target="_blank">Yiming Xia</a></code><br/>
  <span class="pub-venue"><code><a class="abs-toggle" onclick="toggleAbs(this)"><span class="abs-arrow">&#9654;</span> abstract</a> | <a href="https://www.nber.org/papers/w30827" target="_blank">NBER</a><!-- | <a href="{{ BASE_PATH }}/research/empathy.pdf" target="_blank">New draft coming soon</a>--></code></span>
  <div class="abstract"><div class="abstract-body">According to UNESCO, one-third of the world's youths are victims of bullying, which deteriorates academic performance and mental health, and increases suicide ideation and the risk of committing suicide. This paper analyzes a four-month parent-directed intervention designed to foster empathy in middle schoolers in China. Our implementation and evaluation study enrolled 2,246 seventh and eighth graders and their parents, whom we assigned, at the classroom level, to the control or intervention condition randomly. We measured, before and after the intervention, parental investments, children's empathy, and self-reported bullying perpetration and victimization incidents. Our analyses show that the intervention increased investments and empathy and reduced bullying incidents. In addition, we measured costs and found that it costs $12.50 for our intervention to reduce one bullying incident. Our study offers a scalable and low-cost strategy that can inform public policy on bullying prevention in other similar settings.</div></div>
</li>
</ul>
<!-- - Sequential Private Experimentation Under Conclusive Bad News<br/>
  <code>with <a href="https://sites.google.com/view/wentaofu/home" target="_blank">Wentao Fu</a> and <a href="https://www.tru.ca/biogen/meng-sun.html" target="_blank">Meng Sun</a></code><br/><br/> -->
 
<!-- ============ 摘要展开功能的脚本(只需保留一份) ============ -->
<script>
(function(){
  var items = document.querySelectorAll('.pub-list > li[data-tags]');
  var tags = document.querySelectorAll('.ri-tag[data-tag]');
  var clearBtn = document.getElementById('ri-clear');
  // Count papers per tag
  var counts = {};
  items.forEach(function(li){
    (li.getAttribute('data-tags')||'').split(/\s+/).filter(Boolean).forEach(function(t){
      counts[t] = (counts[t]||0) + 1;
    });
  });
  tags.forEach(function(btn){
    var t = btn.getAttribute('data-tag');
    var c = counts[t] || 0;
    var sp = document.createElement('span');
    sp.className = 'ri-count';
    sp.textContent = '(' + c + ')';
    btn.appendChild(document.createTextNode(' '));
    btn.appendChild(sp);
  });
  var active = null;
  function apply(tag){
    if(active === tag) tag = null;
    active = tag;
    tags.forEach(function(b){ b.classList.toggle('active', b.getAttribute('data-tag') === active); });
    items.forEach(function(li){
      if(!active){ li.classList.remove('ri-hidden'); return; }
      var lis = (li.getAttribute('data-tags')||'').split(/\s+/);
      li.classList.toggle('ri-hidden', lis.indexOf(active) === -1);
    });
    clearBtn.classList.toggle('visible', !!active);
  }
  tags.forEach(function(btn){
    btn.addEventListener('click', function(){ apply(btn.getAttribute('data-tag')); });
  });
  clearBtn.addEventListener('click', function(e){ e.preventDefault(); apply(null); });
})();

document.addEventListener('click', function(e){
  var img = e.target.closest && e.target.closest('img.zoomable');
  if(!img) return;
  var o = document.createElement('div');
  o.className = 'zoom-overlay';
  o.setAttribute('role','dialog');
  var cap = img.getAttribute('data-caption') || img.alt || '';
  o.innerHTML = '<button class="zoom-x" aria-label="Close">&times;</button><img src="'+img.src+'" alt="'+(img.alt||'')+'"><div class="zoom-cap">'+cap+'</div>';
  document.body.appendChild(o);
  function close(){ o.remove(); document.removeEventListener('keydown', onKey); }
  function onKey(ev){ if(ev.key==='Escape') close(); }
  o.addEventListener('click', close);
  document.addEventListener('keydown', onKey);
});
function toggleAbs(el){
  var item = el.closest('li');
  if(!item) return;
  var abs = item.querySelector('.abstract');
  if(abs) abs.classList.toggle('open');
  el.classList.toggle('open');
}
</script>
