<html><head></head><body><h1>Goonj CRM — Project Goal</h1>

  |  
-- | --
Project | Goonj CRM (CiviCRM on WordPress)
Stakeholder | Goonj
Prepared by | Tarun (Developer & Technical Lead, ColoredCow)
Timeline | Ongoing retainer, continuous improvement
Reference | Stakeholder Context Document (April 2026)
Date | April 2026


<hr>
<h2>The Gap</h2>
<p>The Stakeholder Context document captures where the Goonj CRM engagement stands today. The core gap is this: Goonj has a CRM that holds 400,000 contacts and serves as the operational backbone for a pan-India nonprofit — but the system's performance has degraded to the point where it creates friction instead of enabling efficiency. When the CRM is fast, everything works and the team is productive. When it slows down, the experience turns from satisfaction to frustration.</p>
<p>Performance is the main culprit. Heavy search kits spike the database. Mass emails slow the system for everyone. Storage is nearly full. These are not feature gaps — they are foundation problems. Every new feature, every new campaign, every new report built on top of a slow system will underperform.</p>
<p>At the same time, the value the CRM has already delivered since the Salesforce migration has never been made visible. Goonj switched to CiviCRM to reduce cost and automate processes that were previously manual. Whether that bet paid off — in operational efficiency, in data coverage, in scale — has never been demonstrated back to them. Without this narrative, the engagement stays anchored to problems and costs rather than impact and growth.</p>
<p>The monetary side of the CRM — receipts, donation tracking, financial reporting — is equally critical and needs focused attention to ensure accuracy and performance for Goonj's accounts and compliance needs.</p>
<hr>
<h2>The Goal</h2>
<blockquote>
<p><strong>Make the Goonj CRM fast, reliable, and visibly valuable — so that ground teams can depend on it daily, monetary operations run accurately, volunteer engagement is tracked end-to-end, and Goonj can see what the CRM has enabled since the switch from Salesforce.</strong></p>
</blockquote>
<p>This is not a feature roadmap. It is a commitment to fix the foundation, demonstrate value, and ensure the system keeps pace with Goonj's growth. New features matter — but they deliver value only when the system underneath them is fast and the data inside them is clean.</p>
<hr>
<h2>Primary Audiences</h2>
<h3>Ground Teams (Chapter and Field Staff)</h3>
<p>The daily users who create contacts, register camps, manage visits, run searches, and enter data. They need a CRM that responds quickly and works reliably. If the system is slow, they lose trust and revert to manual tracking — defeating the purpose of the platform. Their experience is the truest measure of whether the CRM is working.</p>
<h3>Goonj's Coordination and Accounts Layer</h3>
<p>Shivangi and the operational stakeholders who approve work and are accountable for CRM outcomes. The Accounts team that depends on monetary data — receipts, donations, reconciliation — for compliance and audits. They need the system to be accurate, the data to be clean, and the value to be demonstrable to leadership.</p>
<h3>Volunteers and Institutional Partners</h3>
<p>The people and organizations whose engagement Goonj recognizes and grows. They don't use the CRM directly, but they are the ultimate beneficiaries of accurate tracking. If their contributions are not captured and acknowledged correctly, Goonj's relationships with them degrade.</p>
<hr>
<h2>What the Project Must Do</h2>
<ul>
<li>
<p><strong>Fix CRM performance so ground teams can rely on it.</strong> This is the highest priority. Optimize the queries and search mechanisms that cause the database to spike. Manage mass email loads so they don't slow the system for everyone. Resolve storage pressure. Establish a performance baseline and monitor it continuously. The target: the system should be fast enough that no ground team member has to wait or work around it.</p>
</li>
<li>
<p><strong>Strengthen the monetary side of the CRM.</strong> Financial data — receipts, donations, reconciliation views — must be accurate, performant, and trustworthy. This directly serves Goonj's Accounts team and their compliance requirements.</p>
</li>
<li>
<p><strong>Surface CRM success metrics and make value visible.</strong> Extract and present the data that shows what the CRM has enabled since the Salesforce switch — camps tracked, volunteer engagement growth, data coverage, operational workflows now possible, cost comparison. We do not have this data packaged today. Building it is an active task. Once available, these metrics should be shared regularly to shift the conversation from cost to impact.</p>
</li>
<li>
<p><strong>Resolve data quality issues that undermine everything else.</strong> Clean the contacts missing critical data. Deduplicate records across chapters. Prevent incorrect data entry through better form design. Clean data is the prerequisite for every report, recognition effort, and metric Goonj wants to produce.</p>
</li>
<li>
<p><strong>Unblock server storage.</strong> Move media files to external storage and implement compression. The server is nearly full, preventing proper backups. This is not optional.</p>
</li>
<li>
<p><strong>Build consolidated volunteer tracking.</strong> Create a unified view of engagement history across all touchpoints. This enables the recognition and reporting that Goonj needs for both corporate partners and individual volunteers.</p>
</li>
<li>
<p><strong>Build delivery resilience.</strong> Onboard a new team member so the engagement does not depend on a single person. Implement structured intake, priority visibility, and capacity tracking so the stakeholder knows what's being worked on and the team can handle concurrent demands.</p>
</li>
</ul>
<hr>
<h2>Proposed Approach</h2>
<p>The work moves on two parallel tracks. Both must progress simultaneously because they reinforce each other — performance fixes are meaningless if the data is dirty, and value metrics cannot be surfaced if the system is slow.</p>
<p><strong>Track 1: System Health and Performance (Immediate, Continuous).</strong> Performance optimization is the first and ongoing priority. Query and search optimization, mass email load management, storage relief, monetary module accuracy. This is what the ground teams feel every day. Performance is not a one-time fix — it is continuously monitored and maintained.</p>
<p><strong>Track 2: Value Demonstration and Operational Improvement (Parallel, Ongoing).</strong> Surface CRM success metrics from existing data. Execute data cleanup. Build consolidated volunteer tracking. Each of these makes the CRM more valuable AND makes that value visible to Goonj's leadership.</p>
<p>The weekly call with Shivangi remains the governance mechanism: priority setting, progress review, and capacity alignment. Periodically, the team surfaces success metrics — shifting the narrative from "what's broken" to "what the CRM is enabling."</p>
<blockquote>
<p><strong>The underlying principle: every action we take should either make the CRM faster, make the data cleaner, or make the value more visible. If it does none of these, it can wait.</strong></p>
</blockquote>
<hr>
<h2>What This Goal Acknowledges but Does Not Resolve</h2>
<ul>
<li>
<p><strong>Code architecture quality.</strong> Standard CiviCRM upgrades break custom features due to non-compliant code patterns. A fundamental investment in code quality is needed. This goal focuses on operational stability first; architectural remediation is a separate conversation.</p>
</li>
<li>
<p><strong>Data archival.</strong> Old activity logs remain in the active database. A proper archival pipeline is needed but has not been designed. This goal addresses performance through query optimization first; archival is a medium-term investment.</p>
</li>
<li>
<p><strong>Beyond CRM.</strong> There are opportunities to serve Goonj beyond CiviCRM — reconciliation utilities, certificate generation, AI-native workflows. This goal focuses on making the CRM foundation solid. The broader technology partnership is the horizon this enables.</p>
</li>
</ul>
<hr>
<p><em>This goal names what must change, for whom, and why. It does not prescribe specific technical implementations — those belong in requirements and task decomposition. The goal is validated when Goonj agrees: yes, this is the right direction.</em></p>
<p><strong>Prepared by:</strong> Tarun, Developer &amp; Technical Lead (ColoredCow)
