<html><head></head><body><h1>Goonj CRM — Stakeholder Context</h1>

  |  
-- | --
Project | Goonj CRM (CiviCRM on WordPress)
Stakeholder | Goonj
Prepared by | Tarun (Developer & Technical Lead, ColoredCow)
Date | April 2026


<p>This document captures the context of the Goonj CRM engagement as understood from ongoing stakeholder interactions, weekly calls, and hands-on delivery experience. Its purpose is to establish a shared understanding of where the engagement stands today — the organization, its needs, what works, and what doesn't — before goals are defined.</p>
<hr>
<h2>The Organization</h2>
<p>Goonj is a large Indian nonprofit operating pan-India across disaster relief, community development, and material recycling and redistribution. Their operations span multiple states with field teams, volunteers, collection camps, dropping centers, and Goonj City Offices (GCOs). The organization manages material collection drives with corporate partners, coordinates volunteer engagement at scale, and tracks donations and field operations across the country.</p>
<p>ColoredCow built Goonj's CRM — migrating them from Salesforce to CiviCRM, an open-source platform running on WordPress and hosted on AWS. Goonj left Salesforce for two reasons: the cost was unsustainable, and they needed to move from manual processes to automated operational tracking. The CRM now holds approximately 4 lakh (400,000) contacts and serves as the operational backbone for Goonj's pan-India team — tracking volunteers, activities, collection camps, planned visits, donations, receipts, and field operations.</p>
<p>The engagement operates as an ongoing hourly retainer. ColoredCow shares cost estimates; Goonj approves work based on need. While monthly hours typically run around 50–60 hours, there is no fixed cap — when new work comes in, it goes beyond this range. The engagement covers both maintenance (bug fixes, support) and new enhancements (features, optimizations), with classification between the two kept transparent for billing.</p>
<hr>
<h2>Strategic Direction</h2>
<p>The CRM is not a side tool for Goonj — it is the operational backbone that enables their pan-India scale. Every collection camp, volunteer engagement, corporate partnership, donation, and field operation flows through this system. As Goonj grows — expanding to more states, deepening corporate partnerships, scaling volunteer programs — the CRM must grow with it.</p>
<p>Goonj's organizational priorities, as surfaced through weekly calls and operational patterns, point in three directions: strengthening how they track and recognize volunteer engagement across all touchpoints, improving data quality so that reporting is reliable for both internal decision-making and external stakeholder accountability, and ensuring the system's performance keeps pace with the organization's scale so that ground teams can rely on it daily.</p>
<p>There is also an emerging need for the CRM to serve external reporting. Shivangi has emphasized that all entities — office visits, contributions, volunteer activities — must carry unique identifiers to support accurate data extraction for third-party reporting tools. This signals that the CRM's role is expanding from internal operations toward becoming the single source of truth for Goonj's accountability to donors, partners, and the broader ecosystem.</p>
<blockquote>
<p><strong>One area that remains unaddressed:</strong> we have never systematically shown Goonj what the CRM has enabled since the switch from Salesforce. The success of the migration — in terms of operational efficiency, cost savings, data coverage, and scale — has not been surfaced as a narrative. This is a significant gap. If we cannot demonstrate CRM value, every conversation defaults to cost and complaints rather than impact and investment.</p>
</blockquote>
<hr>
<h2>What Exists Today</h2>
<h3>The CRM Platform</h3>
<p>CiviCRM running on WordPress and hosted on AWS. The system manages approximately 4 lakh contact records, volunteer tracking, collection camp registration, planned visits, activities, custom forms, search kits, monetary receipts, and email campaigns. It replaced Salesforce and is used daily by Goonj's chapter and field teams across the country.</p>
<h3>AWS Infrastructure</h3>
<p>Hosting is stabilized at approximately $250–350 per month following a billing crisis where costs spiked from $34 to over $1,000 due to unplanned server upgrades during a campaign period. This has been resolved: AWS issued a one-time refund, budget alarms are in place, and an SOP for cost management has been established.</p>
<h3>What Is Working</h3>
<p>The CRM is actively used pan-India for daily operations. Goonj's team is adaptive and genuinely open to process improvements. Communication flows through Discord, which works well. AWS costs are controlled. The overall experience with the CRM is positive — the platform does what it was built to do.</p>
<h3>Where It Breaks Down</h3>
<p>Performance. This is the single biggest pain point and the root cause of most frustration. When the CRM is fast, the team is productive and satisfied. When it slows down — during mass mailings, heavy search kit usage, or campaign periods — the experience degrades and trust erodes. The team has expressed that the system sometimes feels slower than Salesforce, and whether or not that comparison is fully accurate, it shapes how they feel about the platform.</p>
<p>The pattern is clear: performance is the main culprit. When it's good, everything works. When it dips, the happiness turns to frustration.</p>
<hr>
<h2>What Does Not Exist</h2>
<p><strong>CRM success metrics.</strong> We have never shown Goonj what the CRM has enabled. How many camps were organized before CRM vs. after? How has volunteer tracking improved? What operational workflows are now possible that weren't before? This data exists inside the system but has never been extracted, packaged, or presented. Without it, the conversation with Goonj stays anchored to problems and costs instead of value and growth. Building and sharing these metrics is essential for the health of the engagement.</p>
<p><strong>Consolidated volunteer tracking.</strong> There is no single view of a volunteer's complete history across all touchpoints — collection camps, dropping centers, GCO activities, planned visits. Data is scattered across modules.</p>
<p><strong>Data archival pipeline.</strong> Millions of old activity logs sit in the active database, contributing to the performance problem. No mechanism exists to move historical data to cold storage.</p>
<p><strong>Sustainable media storage.</strong> CRM photo uploads consume the majority of server storage with no compression or external storage solution. A migration to AWS S3 has been proposed but not yet approved.</p>
<hr>
<h2>What Has Been Tried</h2>
<p><strong>Salesforce (previous CRM).</strong> Goonj used Salesforce before migrating to CiviCRM with ColoredCow. They left for two reasons: the recurring licensing cost was unsustainable for an NGO, and they needed to automate operational processes that were still running manually. CiviCRM offered an open-source, self-hosted alternative that gave Goonj both automation and full control over their data.</p>
<p><strong>Reactive server scaling during campaigns.</strong> During high-demand campaigns, server instances were upgraded to handle heavy loads without pre-calculating costs or informing the client. This led to a billing crisis. The approach has been corrected through budget alarms and SOPs.</p>
<p><strong>AWS grant dependency.</strong> Goonj relied on an annual AWS nonprofit grant that masked actual hosting costs. When the grant was exhausted, billing had not been monitored. This blind spot has been addressed.</p>
<hr>
<h2>What We Have Committed and Delivered</h2>
<p>Tracking what we have promised and where those promises stand is part of building trust and maintaining accountability.</p>
<h3>Delivered</h3>
<ul>
<li>AWS billing crisis resolved: refund secured, costs stabilized at $250–350/month, budget alarms implemented</li>
<li>Email campaign management sorted: mass mailings batched by region and scheduled during off-peak hours to prevent CRM slowdown</li>
</ul>
<h3>In Progress</h3>
<ul>
<li>Search kit optimization: auditing and optimizing the most frequently used search kits to reduce database load</li>
<li>Data cleanup: preparing stateless contact lists and duplicate records for chapter teams to resolve</li>
</ul>
<h3>Committed but Not Yet Started</h3>
<ul>
<li>S3 media storage migration to relieve server storage pressure</li>
<li>Comprehensive volunteer tracking and reporting across all touchpoints</li>
<li>Data archival pipeline for old activity logs</li>
</ul>
<hr>
<h2>Stakeholder Investment Readiness</h2>
<h3>People</h3>
<p>On ColoredCow's side, Tarun handles the entire project lifecycle: client communication, requirement gathering, estimation, solution design, implementation, deployment, QA, bug fixing, AWS management, and performance monitoring. A new team member (Deepak Kandpal) is being onboarded to build delivery capacity.</p>
<p>On Goonj's side, Shivangi is the primary decision-maker and day-to-day coordinator. Operational requests come from Anita, Arpita, and Harshita. Goonj's team prefers to handle admin tasks themselves when possible to save billing hours — practical, though it sometimes creates bottlenecks when their team members are unavailable.</p>
<h3>Time</h3>
<p>No fixed project timeline. The engagement runs continuously with weekly calls to set priorities. Deadlines are driven by campaigns and founder requests, which carry implicit urgency because team appraisals are tied to completing them.</p>
<h3>Money</h3>
<p>Goonj operates on pre-approved budgets. Monthly hours typically run around 50–60 but go beyond when needed — there is no hard cap. Budget predictability matters — the surprise AWS bill underscored how seriously Goonj takes financial oversight.</p>
<h3>Organizational Attention</h3>
<p>The CRM is central to Goonj's operations. Shivangi's consistent involvement and her frustration with performance issues signals genuine organizational dependence. The CRM's performance directly affects how ground teams operate in the field.</p>
<hr>
<h2>Decision Structure</h2>
<p><strong>The Doer:</strong> Shivangi. Technical Project Coordinator. Day-to-day coordination, weekly calls, task approvals, requirement definition.</p>
<p><strong>The Decider:</strong> Shivangi for operational work. For strategic or major budget decisions, authority flows from the founder through the internal team.</p>
<p><strong>The Funder:</strong> Goonj's internal budget authority (separate from Shivangi). Pre-approved annual budgets. Surprise costs require internal justification.</p>
<p>The founder's requests carry invisible urgency — they are effectively the highest priority even when not explicitly labeled as such.</p>
<hr>
<h2>Whose Perspective Is in This Document</h2>
<p>This document is built from Tarun's hands-on delivery experience and weekly call recordings with the Goonj team. Shivangi's priorities are present indirectly through those calls, but this document has not been directly validated with her.</p>
<p>Perspectives that would strengthen this context:</p>
<ul>
<li>Shivangi's direct articulation of where she wants the CRM to be in 12 months</li>
<li>The founder's priorities for technology and expectations from the CRM</li>
<li>Field team perspective on daily friction and workarounds</li>
<li>Accounts team perspective on data quality, reconciliation, and audit needs</li>
</ul>
<hr>
<h2>Unvalidated Assumptions</h2>
<p><strong>Performance is the primary driver of stakeholder satisfaction.</strong> [Strong signal from calls] When the CRM runs well, the team is satisfied. When it slows down, trust erodes. If there are deeper dissatisfactions beyond performance, this assumption — and the prioritization it drives — would need to shift.</p>
<p><strong>CRM success metrics, once surfaced, will strengthen the engagement.</strong> [Untested] We believe showing Goonj what the CRM has enabled will shift the conversation from cost to value. This has never been tried.</p>
<p><strong>Data quality problems can be resolved through chapter-level cleanup.</strong> [Open] The plan has been discussed but not executed. Whether chapter teams have the bandwidth and CRM literacy to complete this at scale is unknown.</p>
<p><strong>A second developer can meaningfully reduce the delivery bottleneck.</strong> [In progress] Deepak Kandpal is being onboarded. Whether structured onboarding gets him to independent contribution quickly is the test.</p>

<hr>
<p><em>This document has been prepared from weekly call recordings, project context, and hands-on delivery experience. It has not yet been validated with the stakeholder.</em></p>
<p><strong>Prepared by:</strong> Tarun, Developer &amp; Technical Lead (ColoredCow)
<strong>Pending validation by:</strong> Shivangi, Technical Project Coordinator (Goonj)</p></body></html>