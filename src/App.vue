<template>
  <div class="site" @click="zoomImage">

    <!-- NAV -->
    <nav class="nav">
      <div class="nav-inner">
        <span class="wordmark">ORCHEX</span>
        <div class="nav-tabs">
          <button class="nav-tab" :class="activePage === 'features' && 'nav-tab-active'" @click="setActivePage('features')">Features</button>
          <button class="nav-tab" :class="activePage === 'pricing' && 'nav-tab-active'" @click="setActivePage('pricing')">Pricing</button>
          <button class="nav-tab" :class="activePage === 'faq' && 'nav-tab-active'" @click="setActivePage('faq')">FAQ</button>
          <button class="nav-tab" :class="activePage === 'about' && 'nav-tab-active'" @click="setActivePage('about')">About</button>
        </div>
        <a href="https://tally.so/r/dWABZA" target="_blank" class="nav-cta">Get in touch</a>
      </div>
    </nav>

    <!-- FEATURES PAGE -->
    <template v-if="activePage === 'features'">

    <!-- HERO -->
    <section class="hero">
      <div class="hero-head">
        <div class="hero-badge">Pilot applications close March 31, 2027</div>
        <h1 class="hero-title">
          Manage, monitor and secure <br />
          <span class="accent">every Microsoft 365 tenant from one place.</span>
        </h1>
      </div>
      <div class="hero-copy">
        <p class="hero-sub">
          Built after 8 years inside MSPs — cross-tenant from day one,
          opinionated by design, focused on what you actually do every day,
          not everything Microsoft exposes.
        </p>
        <div class="hero-actions">
          <a href="https://tally.so/r/dWABZA" target="_blank" class="btn-primary">Apply for Pilot</a>
          <a href="#features" class="btn-ghost">Explore features →</a>
        </div>
        <ul class="hero-checklist">
          <li>Standards enforcement &amp; remediation</li>
          <li>Active alerts across all tenants</li>
          <li>Scheduled security assessments</li>
        </ul>
      </div>
      <div class="hero-shot">
        <img src="/images/Dashboard-hero.png" alt="ORCHEX tenant dashboard" />
      </div>
    </section>

    <!-- HOW IT WORKS -->
    <section class="how-it-works">
      <div class="how-it-works-inner">
        <div class="how-header">
          <span class="feature-label">Why ORCHEX is different</span>
          <h2>What sets ORCHEX apart.</h2>
        </div>
        <div class="how-steps">
          <div class="how-step">
            <div class="how-step-num">01</div>
            <h3>Problems surface. You don't hunt for them.</h3>
            <p>Alerts, health warnings and expiring credentials come to you.</p>
          </div>
          <div class="how-step">
            <div class="how-step-num">02</div>
            <h3>Opinionated by design</h3>
            <p>Not everything Microsoft can do. What MSPs use every day, done well.</p>
          </div>
          <div class="how-step">
            <div class="how-step-num">03</div>
            <h3>Built with care for the details</h3>
            <p>Fewer clicks, fewer surprises, nothing to decode.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- FEATURES -->
    <section class="features" id="features">

      <!-- 3. Standards — cross-tenant automation, key differentiator -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Standards</span>
          <h2>Define once. Enforce across every tenant, automatically.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Ready-made security baselines in one click</li>
            <li>Drift gets fixed automatically</li>
            <li>Test on pilot tenants before rolling out</li>
            <li>See what changed, when, and what was put back</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 2.468">
            <img src="/images/Standards.png" alt="ORCHEX Standards Templates — enforce settings across all tenants" />
            <div class="feature-sub-caption">
              <strong>Standards Templates</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 2.38">
            <img src="/images/StandardsComplianceTrend.png" alt="ORCHEX Standards Compliance trend — daily compliance across all tenants" />
            <div class="feature-sub-caption">
              <strong>Compliance Trend</strong>
            </div>
          </div>
        </div>

      </div>

      <!-- 4. Security Alerting — urgent for MSPs -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Security Alerting</span>
          <h2>Detect it. Investigate it. Fix it. All in one place.</h2>
          <ul class="feature-list feature-list-cols">
            <li>50+ alert types, from break-glass sign-ins to new OAuth app consents</li>
            <li>Fix it right from the alert row</li>
            <li>One summary per tenant by email or webhook, not a flood</li>
            <li>Different rules per client: thresholds, exclusions and snooze</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 1.77">
            <img src="/images/AlertsTable.png" alt="ORCHEX Security Alerts — active alerts across all tenants" />
            <div class="feature-sub-caption">
              <strong>Active Alerts</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 1.69">
            <img src="/images/TenantAlertConfig.png" alt="ORCHEX Alert Configuration — per-alert-type settings and active checks" />
            <div class="feature-sub-caption">
              <strong>Alert Configuration</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- 6. Security Assessment — tenant security posture -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Security Assessment</span>
          <h2>Every tenant's security posture. One scheduled scan.</h2>
          <ul class="feature-list feature-list-cols">
            <li>90+ read-only checks: Exchange, Entra ID, Intune and Conditional Access</li>
            <li>Based on CISA SCuBA, CIS and Microsoft Zero Trust</li>
            <li>Finds expired credentials and risky app permissions</li>
            <li>See which findings a standard can fix for you</li>
            <li>Scheduled for all tenants, or on demand</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 2.601">
            <img src="/images/SecurityAssesment.png" alt="ORCHEX Security Assessment — checks across all tenants with pass results, and one check opened to show its trend since the start" />
          </div>
          <div class="feature-wide-img" style="flex: 1.76">
            <img src="/images/SecurityAssesmentConfig.png" alt="ORCHEX Security Assessment Config — toggle checks per category, with app exclusion lists for the application-security checks" />
          </div>
        </div>
      </div>

      <!-- 1. User Lifecycle — biggest MSP pain point -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">User Lifecycle</span>
          <h2>Onboard in minutes. Offboard safely.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Licenses, groups and Teams in one flow</li>
            <li>Copy the setup of an existing user</li>
            <li>Guided offboarding: mailbox, licenses and access</li>
            <li>Review everything before it runs</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--compact feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 1.66">
            <img src="/images/UserOnboard.png" alt="ORCHEX User Onboarding — results" />
            <div class="feature-sub-caption">
              <strong>Onboarding — Results</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 1.749">
            <img src="/images/UserOffboard.png" alt="ORCHEX User Offboarding — configure actions" />
            <div class="feature-sub-caption">
              <strong>Offboarding — Configure Actions</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- 7. Identity Management — day-to-day -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Identity Management</span>
          <h2>One row. Complete picture. Every number a filter.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Identity, mailbox and MFA in one row</li>
            <li>Search users across every tenant and edit them in place</li>
            <li>Click any stat card to filter the list</li>
            <li>Licenses and last sign-in at a glance</li>
          </ul>
        </div>
        <!-- flex grows track each shot's aspect ratio so the two images render
             at the same height despite different source dimensions. -->
        <div class="feature-wide-img-row feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 2.02">
            <img src="/images/UsersOverview.png" alt="ORCHEX Users Overview — clickable stat cards, MFA coverage, mailbox storage and user growth" />
            <div class="feature-sub-caption">
              <strong>Overview — click a card to filter the table</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 2.642">
            <img src="/images/Users.png" alt="ORCHEX Users — unified identity view" />
            <div class="feature-sub-caption">
              <strong>Users — the filtered result, one row per identity</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- 7. CA Health — security continues -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Conditional Access Health</span>
          <h2>30+ CA checks. No manual reviews.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Get alerted when a gap appears, instead of checking by hand</li>
            <li>A "How to Fix" guide for every finding</li>
            <li>One tenant in detail, or all of them in Security Assessment</li>
            <li>See which sign-ins no policy protects</li>
          </ul>
        </div>
        <div class="feature-wide-img feature-wide-img--narrow feature-wide-img--glow feature-wide-img--small">
          <img src="/images/CAHealth.png" alt="ORCHEX CA Health — 30+ checks grouped by severity with How to Fix guides and Sign-in Coverage" />
        </div>
      </div>

      <!-- 6. License Management — cost savings -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">License Management</span>
          <h2>Spot wasted spend at a glance.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Unused, expiring and overused licenses in one view</li>
            <li>Click any card to filter the table</li>
            <li>Per tenant or across all tenants</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 2.07">
            <img src="/images/LicensesOverview.png" alt="ORCHEX License Overview — unused licenses, idle seats, distribution and expiring subscriptions" />
            <div class="feature-sub-caption">
              <strong>Overview — click any card to filter the table</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 1.86">
            <img src="/images/Licenses.png" alt="ORCHEX License Management — usage, availability and seats per SKU" />
            <div class="feature-sub-caption">
              <strong>Licenses — usage, availability and seats per SKU</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- 5. User Forensics — moved up: strong differentiator -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">User Forensics</span>
          <h2>Analysis that knows your environment, not just the logs.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Risk-scored sign-in timeline with an interactive map</li>
            <li>Impossible travel that knows where your users should be</li>
            <li>Trusted locations and exceptions cut the noise</li>
            <li>Inbox rules, file and mailbox activity in one investigation</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--compact feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 1.63">
            <img src="/images/Forensic-impossible_travel.png" alt="ORCHEX User Forensics — sign-in timeline with impossible travel detection" />
            <div class="feature-sub-caption">
              <strong>Sign-In Analysis</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 1.68">
            <img src="/images/Forensic.png" alt="ORCHEX User Forensics — structured investigation checklist" />
            <div class="feature-sub-caption">
              <strong>Forensic Checklist</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- Intune — managed devices -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Intune</span>
          <h2>Every managed device, across every tenant.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Non-compliant, stale and unencrypted devices in one click</li>
            <li>Sync, reboot or retire straight from the list</li>
            <li>Windows lifecycle: out of support and ready for Windows 11</li>
            <li>Plus compliance and configuration policies, apps, scripts and Autopilot</li>
          </ul>
        </div>
        <div class="feature-wide-img feature-wide-img--narrow feature-wide-img--glow">
          <img src="/images/IntuneDevices.png" alt="ORCHEX Intune Devices — compliance, encryption and last sync with smart filters" />
        </div>
      </div>

      <!-- 9. Assisted Sign-in — unique support feature -->
      <div class="feature-row">
        <div class="feature-img feature-wide-img--glow">
          <img src="/images/AssistedSignin.png" alt="ORCHEX Assisted Sign-in — temporary support session with countdown and audit trail" />
        </div>
        <div class="feature-text">
          <span class="feature-label">Support Access</span>
          <h2>Sign in as a user to fix their problem — safely and temporarily.</h2>
          <ul class="feature-list">
            <li>Time-limited, revoked automatically</li>
            <li>Full audit trail of who, when and how long</li>
            <li>Revoke with one click</li>
          </ul>
        </div>
      </div>

      <!-- 10. Bulk Operations Hidden (2027-01-01) until there is a better pair of screenshots: remove v-if="false" to show it. -->
      <div v-if="false" class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Bulk Operations</span>
          <h2>Act on many records at once — safely.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Live success or failure for every item</li>
            <li>Copy results or export to CSV</li>
            <li>Guardrails: type-to-confirm and a hard limit</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--compact feature-wide-img-row--facing feature-wide-img-row--small">
          <div class="feature-wide-img" style="flex: 1.05">
            <img src="/images/BulkGroupDelete.png" alt="ORCHEX bulk delete — warning, groups in use skipped and type-to-confirm" />
            <div class="feature-sub-caption">
              <strong>Confirm — see what will happen first</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 1.04">
            <img src="/images/BulkMode.png" alt="ORCHEX bulk operations — live per-item results with inline copy and CSV export" />
            <div class="feature-sub-caption">
              <strong>Results — item by item</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- 16. AI Integration — advanced/future -->
      <div class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">AI Integration</span>
          <h2>Ask your AI about any tenant.</h2>
          <p>Connect any MCP-compatible AI client. Your data stays in your own Azure subscription.</p>
          <ul class="feature-list feature-list-cols">
            <li>"Who are the Global Admins in tenant X?"</li>
            <li>"Does user@contoso.com have MFA enabled?"</li>
            <li>"List disabled users that still have licenses"</li>
            <li>"Which tenant does josh@fabrikam.com belong to?"</li>
          </ul>
        </div>
      </div>

      <!-- 18. Teams Hidden (2026-12-31) to keep the page short: remove v-if="false" to show it. -->
      <div v-if="false" class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Teams</span>
          <h2>Every team, and the storage it is actually using.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Real storage and file count for every team</li>
            <li>Find teams with guests, no activity or many owners</li>
            <li>Per tenant or all tenants, with CSV export</li>
          </ul>
        </div>
        <div class="feature-wide-img-row feature-wide-img-row--facing">
          <div class="feature-wide-img" style="flex: 1.79">
            <img src="/images/TeamsOverview.png" alt="ORCHEX Teams Overview — tenant storage, visibility split and storage per team" />
            <div class="feature-sub-caption">
              <strong>Overview — storage per team, largest first</strong>
            </div>
          </div>
          <div class="feature-wide-img" style="flex: 1.70">
            <img src="/images/Teams.png" alt="ORCHEX Teams — members, owners, guests, channels and storage per team" />
            <div class="feature-sub-caption">
              <strong>Teams — owners, guests and channels in one row</strong>
            </div>
          </div>
        </div>
      </div>

      <!-- 8. User Details Hidden (2026-12-31) to keep the page short: remove v-if="false" to show it. -->
      <div v-if="false" class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">User Details</span>
          <h2>Every detail about a user, in one place.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Mailbox, MFA, licenses, sign-ins and roles in tabs</li>
            <li>Edit user properties in place</li>
            <li>Status cards show what needs attention</li>
          </ul>
        </div>
        <div class="feature-wide-img feature-wide-img--narrow feature-wide-img--glow feature-wide-img--small">
          <img src="/images/UserDetails.png" alt="ORCHEX User Details — tabbed per-user view with inline editing" />
        </div>
      </div>

      <!-- 12. Enterprise Applications — credential management . Hidden for now (2026-12-31) until there is a better screenshot: remove v-if="false" to show it. -->
      <div v-if="false" class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Enterprise Applications</span>
          <h2>Every app credential, across every tenant.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Certificates and secrets for every app</li>
            <li>See what is expired or expiring next</li>
            <li>Drill into credentials and owners from any row</li>
          </ul>
        </div>
        <div class="feature-wide-img feature-wide-img--narrow feature-wide-img--glow">
          <img src="/images/EnterpriseApps.png" alt="ORCHEX Enterprise Applications — credential expiry across all tenants" />
        </div>
      </div>

      <!-- 10. Quick Actions — efficiency. Hidden for now (2026-11-08), not removed: v-if="false" keeps the
           markup and the screenshot, and removing the attribute shows it again. -->
      <div v-if="false" class="feature-row">
        <div class="feature-text">
          <span class="feature-label">Quick Actions</span>
          <h2>Every action, one keystroke away.</h2>
          <p>A command palette for M365 management — 50+ actions, instantly searchable.</p>
          <ul class="feature-list">
            <li>Context-aware — auto-fills tenant and user when opened in context</li>
            <li>Pinnable quick action bar with your most-used actions</li>
            <li>Configurable — show, hide and reorder actions to fit your workflow</li>
          </ul>
        </div>
        <div class="feature-img">
          <img src="/images/QuickActions.png" alt="ORCHEX Quick Actions command palette" />
        </div>
      </div>

      <!-- 21. User Actions — UI detail. Hidden for now (2026-11-08), not removed: removing v-if="false" shows it again. -->
      <div v-if="false" class="feature-row">
        <div class="feature-text">
          <span class="feature-label">User Actions</span>
          <h2>All user actions, one panel.</h2>
          <ul class="feature-list">
            <li>Lock button — stays open between actions on the same user</li>
            <li>Switch users without closing the panel</li>
            <li>Pin your most-used actions for instant access</li>
            <li>Search across all available actions</li>
          </ul>
        </div>
        <div class="feature-img">
          <img src="/images/UserAction.png" alt="ORCHEX User Actions panel" style="max-width: 320px; margin: 0 auto; display: block;" />
        </div>
      </div>

      <!-- 22. Dual-mode Modals — UI detail. Hidden for now (2026-11-08), see User Actions above. -->
      <div v-if="false" class="feature-row feature-row-reverse">
        <div class="feature-text">
          <span class="feature-label">Dual-mode Modals</span>
          <h2>Context-aware actions, everywhere.</h2>
          <ul class="feature-list">
            <li>Pre-filled context when opened from a resource page</li>
            <li>Tenant switcher available when opened standalone</li>
            <li>Same modal, same experience — regardless of how it's opened</li>
            <li>Covers users, mailboxes, groups, licenses and more</li>
          </ul>
        </div>
        <div class="feature-img">
          <img src="/images/Modal.png" alt="ORCHEX dual-mode modal — Mailbox Permissions" style="max-width: 420px; margin: 0 auto; display: block;" />
        </div>
      </div>

      <!-- 20. Portal Health — internal ops Hidden (2026-12-31) to keep the page short: remove v-if="false" to show it. -->
      <div v-if="false" class="feature-wide">
        <div class="feature-wide-header">
          <span class="feature-label">Portal Health</span>
          <h2>A dedicated page for what's happening inside your portal.</h2>
          <ul class="feature-list feature-list-cols">
            <li>Critical issues and warnings at a glance</li>
            <li>30-day incident trend</li>
            <li>Resolves itself when the system recovers</li>
          </ul>
        </div>
        <div class="feature-wide-img feature-wide-img--glow feature-wide-img--small feature-wide-img--medium">
          <img src="/images/Health.png" alt="ORCHEX Portal Health — system task monitoring" />
        </div>
      </div>

      <div class="features-more">
        <h3>And much more</h3>
        <div class="features-more-grid">
          <div>
            <h4>Exchange Online</h4>
            <p>Message trace, quarantine, mailbox permissions and mail protection policies</p>
          </div>
          <div>
            <h4>SharePoint &amp; OneDrive</h4>
            <p>Sites, storage and sharing links you can revoke</p>
          </div>
          <div>
            <h4>Privileged access</h4>
            <p>JIT admin with approval, Entra roles &amp; PIM, break-glass account</p>
          </div>
          <div>
            <h4>Security &amp; reporting</h4>
            <p>Defender incidents, domain and DNS analysis, branded PDF client reports</p>
          </div>
        </div>
        <p class="features-more-note">Bulk actions with live per-item results and type-to-confirm. Built around what MSPs actually do every day.</p>
      </div>

    </section>

    </template><!-- end features page -->

    <!-- PRICING PAGE (hidden until launch) -->
    <template v-if="activePage === 'pricing'">
    <section class="pricing-page">

      <!-- Header -->
      <div class="pricing-header">
        <h1>Early access program.</h1>
        <p>The pilot is live. A few additional slots are open — everything included, preferential pricing locked in for 5 years.</p>
      </div>


      <!-- Cards -->
      <div class="pricing-cards">

        <!-- Pilot card -->
        <div class="pricing-card pricing-card--pilot">
          <div class="pricing-card-top">
            <span class="pricing-plan-name">Pilot Program</span>
            <p class="pricing-plan-desc">For MSPs that want to be involved early. Limited spots, applications close March 31, 2027.</p>
          </div>
          <div class="pricing-amount">
            <div class="pricing-amount-main">
              <span class="pricing-price-free">Free</span>
            </div>
            <div class="pricing-per-tenant-note">for the pilot period</div>
          </div>

          <!-- Pilot conversion rate callout — 30% off the standard annual rate, locked in for 5 years -->
          <div class="pricing-pilot-rate">
            <div class="pricing-pilot-rate-label">Then convert at your pilot rate</div>
            <div class="pricing-pilot-rate-price">
              <span class="pricing-pilot-rate-amount">$99</span>
              <span class="pricing-pilot-rate-period">/mo</span>
            </div>
            <div class="pricing-pilot-rate-compare">
              <span class="pricing-pilot-rate-strike">$150</span>
              <span>standard rate — locked in for 5 years</span>
            </div>
            <div class="pricing-pilot-rate-min">First 10 tenants included · then $8/tenant above 10 (standard: $12/tenant)</div>
          </div>

          <ul class="pricing-pilot-list">
            <li>All features fully unlocked</li>
            <li>Unlimited tenants for the pilot period</li>
            <li>Direct onboarding — we set it up together</li>
            <li>Your feedback shapes the roadmap</li>
          </ul>
          <a href="https://tally.so/r/dWABZA" target="_blank" class="btn-secondary pricing-cta">Apply for Pilot</a>
          <p class="pricing-pilot-note">Each application is reviewed manually.</p>
          <p class="pricing-pilot-note">Pilot partners commit to actively using ORCHEX and sharing feedback — a short monthly check-in and honest input on what works and what doesn't. This is a partnership, not a free trial.</p>
        </div>

        <!-- Standard card — hidden during pilot; remove v-if to restore -->
        <div class="pricing-card pricing-card--standard">
          <div class="pricing-card-top">
            <span class="pricing-plan-name">Standard</span>
            <p class="pricing-plan-desc">Everything included. Scales with your tenant count — no tier cliffs.</p>
          </div>

          <!-- Billing tabs -->
          <div class="pricing-billing-tabs">
            <button
              class="pricing-billing-tab"
              :class="billingCycle === 'annual' && 'pricing-billing-tab--active'"
              @click="billingCycle = 'annual'"
            >Annual <span class="pricing-save-badge">2 months free</span></button>
            <button
              class="pricing-billing-tab"
              :class="billingCycle === 'monthly' && 'pricing-billing-tab--active'"
              @click="billingCycle = 'monthly'"
            >Monthly</button>
          </div>

          <!-- Base price -->
          <div class="pricing-amount">
            <div class="pricing-amount-main">
              <span class="pricing-currency">$</span>
              <span class="pricing-price">{{ billingCycle === 'annual' ? '150' : '180' }}</span>
              <span class="pricing-period">/mo</span>
            </div>
            <div class="pricing-per-tenant-note pricing-per-tenant-note--emphasis">
              First {{ INCLUDED_TENANTS }} tenants included · then ${{ tiers[0].rate }}/tenant up to {{ tiers[0].upTo }}, ${{ tiers[1].rate }}/tenant from {{ tiers[0].upTo + 1 }} to {{ tiers[1].upTo }}{{ billingCycle === 'annual' ? ' · billed annually' : '' }}
            </div>
          </div>

          <!-- Live calculator -->
          <div class="pricing-calc">
            <div class="pricing-calc-header">
              <span class="pricing-calc-label">Your estimate</span>
              <span class="pricing-calc-tenants">{{ tenantCount }} tenants</span>
            </div>
            <input type="range" min="1" :max="CUSTOM_PRICING_THRESHOLD" step="1" v-model.number="tenantCount" class="pricing-slider" />
            <div class="pricing-calc-output">
              <span class="pricing-calc-price">${{ calcPrice }}<span class="pricing-calc-mo">/mo</span></span>
              <span class="pricing-calc-annual" v-if="billingCycle === 'annual'">${{ (calcPrice * 12).toLocaleString() }}/yr</span>
            </div>
            <p class="pricing-calc-equiv">
              That is the revenue of about <strong>{{ equivalentUsers }}</strong> managed {{ equivalentUsers === '1' ? 'user' : 'users' }}
              at $<input type="number" min="1" max="1000" step="5" v-model.number="pricePerUser" class="pricing-calc-input" aria-label="What you charge per user per month" /> a user a month.
            </p>
            <p v-if="tenantCount >= CUSTOM_PRICING_THRESHOLD" class="pricing-calc-max-hint">
              More than {{ CUSTOM_PRICING_THRESHOLD }} tenants? <a href="mailto:hello@orchex.app">Contact us</a> for custom pricing.
            </p>
          </div>

          <button class="btn-primary pricing-cta pricing-cta--disabled" disabled>Available after pilot</button>
          <p class="pricing-pilot-note">Direct signup opens when the pilot program ends.</p>
        </div>

      </div>

      <!-- FAQ -->
      <div class="pricing-faq">
        <h2>Common questions</h2>
        <div class="faq-list">
          <div class="faq-item">
            <h3>What does "runs in my Azure" mean?</h3>
            <p>ORCHEX deploys entirely into your own Azure subscription — nothing runs on shared or third-party servers. You pay your own Azure costs (typically $20–60/mo depending on usage), not us. <a href="#" @click.prevent="setActivePage('faq')">See the full infrastructure breakdown in the FAQ →</a></p>
          </div>
          <div class="faq-item">
            <h3>What is the pilot program?</h3>
            <p>The pilot is a partner program for MSPs that want to be involved early — not a self-serve trial. Each application is reviewed manually. Pilot partners get full access free of charge during the pilot period, direct setup support, and a locked-in rate when they convert to paid.</p>
          </div>
          <div class="faq-item">
            <h3>How many tenants can I connect?</h3>
            <p>There is no hard cap. Pilot partners convert at a preferential rate — locked in for 5 years.</p>
          </div>
          <div class="faq-item">
            <h3>Why isn't ORCHEX "unlimited tenants" for one flat price?</h3>
            <p>Some MSP tools advertise unlimited tenants — but check what that actually covers. Often it's on-demand tools only; monitoring and alerting (the part that actually protects your clients) is metered separately per tenant once you look past the headline. ORCHEX's price already includes everything — standards enforcement, alerting, forensics — for every tenant, with no separate metered add-on to discover later.</p>
          </div>
          <div class="faq-item">
            <h3>What kind of support do I get?</h3>
            <p>Email and async chat — direct access to the founder. You'll get faster, more personal support than any ticket queue, and your feedback directly shapes what gets built next.</p>
          </div>
          <div class="faq-item">
            <h3>Is the pilot rate locked in?</h3>
            <p>Yes. Pilot partners convert to paid at a preferential rate — locked in for 5 years regardless of future pricing changes. You keep it as long as you stay subscribed within that period.</p>
          </div>
        </div>
      </div>

    </section>
    </template><!-- end pricing page -->

    <!-- FAQ PAGE -->
    <template v-if="activePage === 'faq'">
    <section class="faq-page">

      <div class="faq-page-header">
        <h1>Frequently Asked Questions</h1>
        <p>Everything you need to know before getting started with ORCHEX.</p>
      </div>

      <div class="faq-accordion">
        <div
          v-for="(item, i) in faqItems"
          :key="i"
          class="faq-accordion-item"
          :class="{ 'faq-accordion-item--open': openFaq === i }"
          @click="openFaq = openFaq === i ? null : i"
        >
          <div class="faq-accordion-trigger">
            <span>{{ item.q }}</span>
            <svg class="faq-chevron" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>
          </div>
          <div class="faq-accordion-body" v-show="openFaq === i" v-html="item.a" />
        </div>
      </div>

    </section>
    </template><!-- end faq page -->

    <!-- FOUNDER -->
    <template v-if="activePage === 'about'">
    <section class="founder founder--page">
      <div class="founder-inner">
        <span class="feature-label">About the founder</span>
        <h2>Built by someone who's been there.</h2>

        <p>My name is Sasa Zelic. I've spent nearly two decades in IT, including the last 8 years working in the MSP industry, almost entirely within the Microsoft ecosystem — from on-premises infrastructure and Exchange to Microsoft 365 and Azure at MSP scale.</p>

        <p>Throughout those years, I built and deployed numerous custom automations and internal tools to solve problems that off-the-shelf products couldn't. Many of those solutions were tested, refined, and used in production long before ORCHEX existed, eventually becoming its foundation.</p>

        <p>ORCHEX was created around a simple principle: build the platform I always wished existed. Years of working inside MSP environments gave me a very clear — and admittedly opinionated — perspective on how software should work. ORCHEX is simply an expression of that perspective.</p>

        <p>I never set out to create software for everyone. I built the platform I always wished I had. If other MSPs recognize the same frustrations and appreciate the same approach, that's exactly who ORCHEX is for.</p>

        <p>That philosophy naturally extends into how I build. I'm someone who pays close attention to details others often overlook — unnecessary clicks, inconsistent experiences, and small inefficiencies that slowly add up over time.</p>


        <a href="https://www.linkedin.com/in/sasa-zelic-14a1533b/" target="_blank" class="founder-linkedin">
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
          Sasa Zelic on LinkedIn
        </a>
      </div>
    </section>
    </template>

    <!-- CONTACT -->
    <section class="contact">
      <h2>If this is the portal you've been looking for —</h2>
      <p>The pilot is live. Applications close March 31, 2027, with your pilot rate locked in for 5 years.</p>
      <a href="https://tally.so/r/dWABZA" target="_blank" class="btn-primary">Apply for Pilot</a>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
      <span class="wordmark wordmark-sm">ORCHEX</span>
      <span class="footer-copy">&copy; {{ year }} Orchex. All rights reserved.</span>
      <a href="mailto:hello@orchex.app" class="footer-email">hello@orchex.app</a>
    </footer>

    <div v-if="zoomed" class="zoom" role="dialog" aria-modal="true" :aria-label="zoomed.alt" @click="zoomed = null">
      <img :src="zoomed.src" :alt="zoomed.alt" />
    </div>

  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'
const year = new Date().getFullYear()
const activePage = ref('features')
function setActivePage(page) {
  activePage.value = page
  window.scrollTo(0, 0)
}
// A click on a screenshot shows it over the whole page; one listener covers every screenshot.
const zoomed = ref(null)
const ZOOMABLE = '.hero img, .feature-img img, .feature-wide-img img'
function zoomImage(event) {
  const img = event.target.closest(ZOOMABLE)
  if (img) zoomed.value = { src: img.getAttribute('src'), alt: img.alt }
}
function closeOnEscape(event) {
  if (event.key === 'Escape') zoomed.value = null
}
watch(zoomed, (image) => { document.body.style.overflow = image ? 'hidden' : '' })
onMounted(() => window.addEventListener('keydown', closeOnEscape))
onUnmounted(() => window.removeEventListener('keydown', closeOnEscape))
const openFaq = ref(null)
const billingCycle = ref('annual')
const tenantCount = ref(25)
const CUSTOM_PRICING_THRESHOLD = 100
const INCLUDED_TENANTS = 10
// Stepped: the first tenants are in the base price, each further band has its own per-tenant rate, and the
// rate falls as the count grows. The pilot rate ($8 above 10) stays below every band.
const PRICING = {
  annual:  { base: 150, tiers: [{ upTo: 50, rate: 12 }, { upTo: CUSTOM_PRICING_THRESHOLD, rate: 9 }] },
  monthly: { base: 180, tiers: [{ upTo: 50, rate: 14 }, { upTo: CUSTOM_PRICING_THRESHOLD, rate: 11 }] },
}
const tiers = computed(() => PRICING[billingCycle.value].tiers)
// What the price is in the MSP's own revenue: the managed users it takes to pay for it. The default is a typical
// per-user rate for managed services, and the visitor can set their own.
const pricePerUser = ref(125)
const equivalentUsers = computed(() => {
  const rate = Number(pricePerUser.value)
  if (!rate || rate < 1) return '—'
  const users = calcPrice.value / rate
  return users < 10 ? (Math.round(users * 10) / 10).toString() : Math.round(users).toString()
})
const calcPrice = computed(() => {
  const { base, tiers: bands } = PRICING[billingCycle.value]
  let total = base
  let from = INCLUDED_TENANTS
  for (const band of bands) {
    const inBand = Math.max(0, Math.min(tenantCount.value, band.upTo) - from)
    total += inBand * band.rate
    from = Math.max(from, band.upTo)
  }
  return Math.round(total)
})
// Deliberately describes the deployment by category (compute/storage/secrets), not by
// specific Azure product name — the underlying resources have already changed shape once
// this year, and buyers care that it's self-contained and theirs, not which SKU it is.
// $/mo figures are order-of-magnitude estimates; re-verify after the current architecture
// migration settles before treating them as precise.
const faqItems = [
  {
    q: 'Is ORCHEX right for my business?',
    a: `<p>ORCHEX is built for MSPs and Microsoft partners who manage multiple client Microsoft 365 tenants. How you connect a tenant depends on how you manage it:</p>
        <ul>
          <li><strong>Through Partner Center (GDAP)</strong> — the main path. You need an active Microsoft Partner Center account and a GDAP (Granular Delegated Admin Privileges) relationship with each client tenant.</li>
          <li><strong>Directly</strong> — for a tenant outside your Partner Center, such as your own second tenant, a client's tenant before GDAP is in place, or any tenant if you are not a CSP partner. Its Global Administrator signs in once to connect it.</li>
        </ul>
        <p>Either way you need an Azure subscription to host the ORCHEX infrastructure.</p>
        <p>A few features rely on GDAP's delegated access, so in a directly connected tenant some device standards report without changing settings, and Autopilot device actions are not available.</p>`
  },
  {
    q: 'What infrastructure does ORCHEX deploy?',
    a: `<p>ORCHEX deploys as a small set of standard Azure resources into your own Azure subscription, provisioned in a single guided deployment:</p>
        <ul>
          <li><strong>Compute</strong> — runs the ORCHEX application, portal and backend together. New versions are offered inside the portal and installed with one click — nothing for you to build or connect.</li>
          <li><strong>Storage</strong> — holds your portal data.</li>
          <li><strong>Secrets vault</strong> — stores app credentials and refresh tokens, accessible only to your own deployment.</li>
          <li><strong>Monitoring</strong> — telemetry and logging for your deployment.</li>
        </ul>
        <p>Everything runs in your environment. Client data never touches our servers or any shared infrastructure. Your Azure costs for these resources are typically <strong>$20–60/month</strong> depending on the number of tenants and usage.</p>`
  },
  {
    q: 'Is my data secure?',
    a: `<p>Yes — and the architecture is designed so you don't have to take our word for it. ORCHEX runs entirely in <strong>your own Azure subscription</strong>. Client data never touches our servers or any shared infrastructure. All secrets and refresh tokens are stored in your own secrets vault, accessible only to your own deployment.</p>
        <p>The ORCHEX codebase — both the API and frontend — is maintained in a private repository and goes through regular security reviews. The founder spent several years working exclusively in security architecture and holds a Certified Ethical Hacker certification — the codebase is reviewed with the same mindset: looking for what an attacker would.</p>`
  },
  {
    q: 'How does the setup work? Do I need to do it myself?',
    a: `<p>During the pilot phase, setup is handled together with the founder — you won't be left to figure it out alone. As ORCHEX moves toward general availability, full self-service documentation will be available.</p>
        <p>Either way, setup typically takes <strong>under an hour</strong> once the prerequisites are in place.</p>`
  },
  {
    q: 'What counts as a "tenant," and what happens if I cancel?',
    a: `<p>A "tenant" is one client Microsoft 365 organization you manage — regardless of how many users, mailboxes, or licenses exist inside it. There's no per-user metering; add as many users as you want within a tenant at no extra cost.</p>
        <p>Your Azure infrastructure and data always live in your own subscription, not ours. If you cancel or a license lapses, portal functionality is disabled once the license expires — but the underlying resources remain yours.</p>`
  },
  {
    q: 'What kind of support do I get?',
    a: `<p>Support during the pilot is direct and async, via email — you're reaching the founder, not a ticket queue. Typical response time is within one business day. As ORCHEX grows, a more formal support channel and SLA will be introduced.</p>`
  },
]
</script>

<style scoped>
/* NAV */
.nav {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--bg-nav);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}
.nav-inner {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 2rem;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.wordmark {
  font-size: 1.25rem;
  font-weight: 800;
  letter-spacing: 0.12em;
  color: var(--text);
}
.wordmark-sm {
  font-size: 1rem;
}
.nav-cta {
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--accent);
  text-decoration: none;
  transition: color 0.2s;
}
.nav-cta:hover {
  color: var(--accent-hover);
}

/* HERO */
.hero {
  display: grid;
  grid-template-columns: minmax(0, 620px) minmax(0, 1fr);
  gap: 3rem;
  align-items: center;
  padding: 48px 0 96px max(2rem, calc((100vw - 1320px) / 2));
  overflow-x: clip;
}
.hero-head {
  grid-column: 1 / -1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  text-align: center;
  /* the grid has no right padding, so match the left one to centre on the page */
  padding-right: max(2rem, calc((100vw - 1320px) / 2));
}
.hero-copy {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 2rem;
}
.hero-shot {
  perspective: 1800px;
}
.hero-shot img {
  display: block;
  width: 96%;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.14);
  transform-origin: left center;
  transform: rotateY(-16deg) rotateX(5deg) rotateZ(1deg);
  box-shadow: -30px 40px 80px rgba(0, 0, 0, 0.55), 0 0 90px var(--accent-glow);
}
.hero-badge {
  display: inline-block;
  padding: 0.3rem 0.9rem;
  border-radius: 999px;
  border: 1px solid var(--accent);
  color: var(--accent);
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: var(--accent-glow);
}
.hero-title {
  font-size: clamp(2rem, 4vw, 3.5rem);
  font-weight: 800;
  line-height: 1.22;
  letter-spacing: -0.01em;
  color: var(--text);
}
.accent {
  color: var(--accent);
}
.hero-sub {
  font-size: 1.1rem;
  line-height: 1.85;
  color: var(--text-muted);
  max-width: 560px;
}

/* HERO ACTIONS */
.hero-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.hero-checklist {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.hero-checklist li {
  font-size: 0.85rem;
  color: var(--text-muted);
  padding-left: 1.3rem;
  position: relative;
}
.hero-checklist li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--accent);
  font-weight: 700;
}

/* HERO: stacked on narrow screens */
@media (max-width: 1000px) {
  .hero {
    grid-template-columns: minmax(0, 1fr);
    max-width: 780px;
    margin: 0 auto;
    padding: 32px 2rem;
    text-align: center;
  }
  .hero-head {
    padding-right: 0;
  }
  .hero-copy {
    align-items: center;
  }
  .hero-actions {
    justify-content: center;
  }
  .hero-checklist {
    align-items: center;
  }
  .hero-shot img {
    width: 100%;
    transform: none;
  }
}

/* BUTTON */
.btn-primary {
  display: inline-block;
  padding: 0.75rem 1.75rem;
  background: var(--accent);
  color: #fff;
  font-size: 0.95rem;
  font-weight: 600;
  border-radius: 8px;
  text-decoration: none;
  transition: background 0.2s, box-shadow 0.2s;
}
.btn-primary:hover {
  background: var(--accent-hover);
  box-shadow: 0 0 24px var(--accent-glow);
}

/* GHOST BUTTON */
.btn-ghost {
  display: inline-block;
  padding: 0.75rem 1.25rem;
  color: var(--text-muted);
  font-size: 0.95rem;
  font-weight: 500;
  text-decoration: none;
  transition: color 0.2s;
}
.btn-ghost:hover {
  color: var(--text);
}

/* SHOWCASE */
.showcase {
  max-width: 1100px;
  margin: 0 auto;
  padding: 60px 2rem 80px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3rem;
}
.showcase-header {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  max-width: 680px;
}
.showcase-header h2 {
  font-size: clamp(1.6rem, 3vw, 2.2rem);
  font-weight: 700;
  letter-spacing: -0.02em;
}
.showcase-header p {
  font-size: 0.95rem;
  line-height: 1.75;
  color: var(--text-muted);
}
.showcase-badges {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
  justify-content: center;
  margin-top: 0.5rem;
}
.badge-stat {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1rem 1.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
  min-width: 130px;
}
.badge-num {
  font-size: 2rem;
  font-weight: 800;
  color: var(--accent);
  line-height: 1;
}
.badge-label {
  font-size: 0.78rem;
  color: var(--text-muted);
  text-align: center;
}

/* MOCKUP */
.mockup-wrap {
  position: relative;
  width: 100%;
  max-width: 1000px;
  margin-top: 1rem;
}
.browser-frame {
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid var(--border);
  box-shadow: 0 32px 80px rgba(0, 0, 0, 0.6), 0 0 0 1px rgba(255,255,255,0.04);
}
.browser-bar {
  background: #2e2e32;
  padding: 0.6rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  border-bottom: 1px solid var(--border);
}
.browser-dots {
  display: flex;
  gap: 6px;
}
.browser-dots span {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}
.browser-dots span:nth-child(1) { background: #ff5f57; }
.browser-dots span:nth-child(2) { background: #febc2e; }
.browser-dots span:nth-child(3) { background: #28c840; }
.browser-url {
  flex: 1;
  background: #1c1c1e;
  border-radius: 6px;
  padding: 0.25rem 0.75rem;
  font-size: 0.78rem;
  color: var(--text-muted);
  text-align: center;
  max-width: 300px;
  margin: 0 auto;
}
.browser-body {
  max-height: 480px;
  overflow: hidden;
}
.browser-body img {
  width: 100%;
  display: block;
}
.mockup-fade {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 160px;
  background: linear-gradient(to bottom, transparent, var(--bg));
  border-radius: 0 0 12px 12px;
  pointer-events: none;
}

/* HOW IT WORKS */
.how-it-works {
  padding: 28px 2rem;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  background: var(--bg-card);
}
.how-it-works-inner {
  max-width: 1100px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}
.how-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}
.how-header h2 {
  font-size: clamp(1.2rem, 2vw, 1.5rem);
  font-weight: 700;
  letter-spacing: -0.02em;
}
.how-header p {
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--text-muted);
}
.how-steps {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}
.how-step {
  display: grid;
  grid-template-columns: auto 1fr;
  column-gap: 0.75rem;
  row-gap: 0.35rem;
  align-content: start;
  align-items: baseline;
}
.how-step-num {
  font-size: 1.25rem;
  font-weight: 800;
  color: var(--accent);
  line-height: 1;
  opacity: 0.4;
}
.how-step h3 {
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--text);
}
.how-step p {
  grid-column: 2;
  font-size: 0.88rem;
  line-height: 1.6;
  color: var(--text-muted);
}
@media (max-width: 768px) {
  .how-steps {
    grid-template-columns: 1fr;
  }
}

/* FEATURES */
.features {
  max-width: 1100px;
  margin: 0 auto;
  padding: 40px 2rem 100px;
  display: flex;
  flex-direction: column;
  gap: 100px;
}
.feature-wide {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}
.feature-wide-header {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.feature-wide-header p {
  font-size: 0.95rem;
  line-height: 1.75;
  color: var(--text-muted);
}
.feature-list-cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  column-gap: 3rem;
  row-gap: 0.5rem;
  margin-top: 0.25rem;
}
.feature-wide-img img {
  width: 100%;
  border-radius: 10px;
  border: 1px solid var(--border);
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.4);
}
/* A lone shot that is dense but not wide: full column width made it larger than its
   content earns, so it is held narrower and centred under the text. */
.feature-wide-img--narrow {
  max-width: 820px;
  width: 100%;
  margin-left: auto;
  margin-right: auto;
}
/* A single shot: the same blue glow as the paired ones, tipped slightly back */
.feature-wide-img--glow {
  perspective: 1800px;
}
.feature-img.feature-wide-img--glow img,
.feature-wide-img--glow img {
  box-shadow: 0 36px 70px rgba(0, 0, 0, 0.55), 0 0 70px var(--accent-glow);
  transform: rotateX(7deg);
}
@media (max-width: 768px) {
  .feature-wide-img--glow img {
    transform: none;
  }
}
.feature-wide-img--small {
  width: 100%;
  margin-left: auto;
  margin-right: auto;
  max-width: 620px;
}
.feature-wide-img--medium {
  max-width: 760px;
}
.feature-wide-img-row {
  display: flex;
  gap: 1.5rem;
  /* Break out wider than the 1100px text column so two side-by-side shots
     don't read as tiny next to the full-width single images elsewhere. */
  width: min(1400px, 94vw);
  margin-left: 50%;
  transform: translateX(-50%);
}
.feature-wide-img-row .feature-wide-img {
  flex: 1;
  min-width: 0;
}
/* Two upright shots side by side grow much taller than a landscape pair does —
   540px against the 300-400px everywhere else — because height is what the row's
   width buys when both images are portrait. Hold the row nearer the text column
   so the section keeps the page's rhythm. */
/* Two shots turned toward each other, over a soft blue glow */
.feature-wide-img-row--facing {
  gap: 2rem;
  align-items: center;
  perspective: 2000px;
}
.feature-wide-img-row--facing img {
  box-shadow: 0 36px 70px rgba(0, 0, 0, 0.55), 0 0 70px var(--accent-glow);
}
.feature-wide-img-row--facing .feature-wide-img:first-child img {
  transform: rotateY(16deg);
}
.feature-wide-img-row--facing .feature-wide-img:last-child img {
  transform: rotateY(-16deg);
}
@media (max-width: 768px) {
  .feature-wide-img-row--facing .feature-wide-img img {
    transform: none;
  }
}
.feature-wide-img-row--compact {
  width: min(1050px, 94vw);
}
/* Dialog shots are small on screen already, so their row stays narrow */
.feature-wide-img-row--small {
  width: min(620px, 94vw);
}
.feature-wide-img .feature-sub-caption {
  margin-top: 1rem;
}
.features-more {
  text-align: center;
  padding: 2rem;
  border: 1px solid var(--border);
  border-radius: 12px;
  background: var(--bg-card);
}
.features-more h3 {
  font-size: 1.15rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
}
.features-more-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
  text-align: left;
}
.features-more h4 {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--accent);
  margin-bottom: 0.4rem;
}
.features-more p {
  font-size: 0.875rem;
  line-height: 1.65;
  color: var(--text-muted);
}
.features-more .features-more-note {
  margin-top: 1.5rem;
}
@media (max-width: 768px) {
  .features-more-grid {
    grid-template-columns: 1fr 1fr;
  }
}
@media (max-width: 480px) {
  .features-more-grid {
    grid-template-columns: 1fr;
  }
}

.feature-sub-caption {
  display: block;
  font-size: 0.85rem;
  line-height: 1.65;
  text-align: center;
}
.feature-sub-caption strong {
  font-weight: 600;
  color: var(--text);
}
.feature-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}
.feature-row-wide-img {
  grid-template-columns: 2fr 3fr;
}
.feature-row-reverse .feature-img {
  grid-column: 1;
  grid-row: 1;
}
.feature-row-reverse .feature-text {
  grid-column: 2;
  grid-row: 1;
}
.feature-label {
  display: inline-block;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--accent);
  margin-bottom: 0.75rem;
}
.feature-text {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.feature-text h2 {
  font-size: clamp(1.4rem, 2.5vw, 1.9rem);
  font-weight: 700;
  line-height: 1.25;
  letter-spacing: -0.02em;
}
.feature-text p {
  font-size: 0.95rem;
  line-height: 1.75;
  color: var(--text-muted);
}
.feature-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: 0.25rem;
}
.feature-list li {
  font-size: 0.9rem;
  color: var(--text-muted);
  padding-left: 1.25rem;
  position: relative;
}
.feature-list li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.55em;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--accent);
}
.feature-img img {
  width: 100%;
  border-radius: 10px;
  border: 1px solid var(--border);
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.4);
}
.feature-img-stack {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.feature-img-placeholder .placeholder-screen {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.placeholder-bar {
  height: 28px;
  background: var(--border);
  border-radius: 6px;
  width: 60%;
}
.placeholder-row {
  height: 44px;
  background: rgba(255,255,255,0.03);
  border-radius: 6px;
  border: 1px solid var(--border);
}
@media (max-width: 768px) {
  .feature-row {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  .feature-row-reverse .feature-img {
    grid-column: auto;
    grid-row: auto;
  }
  .feature-row-reverse .feature-text {
    grid-column: auto;
    grid-row: auto;
  }
  .feature-wide-img-row {
    flex-direction: column;
    width: 100%;
    margin-left: 0;
    transform: none;
  }
}

/* FOUNDER */
.founder {
  padding: 80px 2rem;
  background: rgba(79, 142, 247, 0.05);
  border-top: 1px solid rgba(79, 142, 247, 0.15);
  border-bottom: 1px solid rgba(79, 142, 247, 0.15);
}
.founder--page {
  min-height: calc(100vh - 64px);
  border: none;
  padding: 120px 2rem;
}
.founder-inner {
  max-width: 780px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.founder-inner h2 {
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 700;
  letter-spacing: -0.02em;
  line-height: 1.2;
}
.founder-inner p {
  font-size: 1rem;
  line-height: 1.75;
  color: var(--text-muted);
}
.founder-linkedin {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 0.5rem;
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--accent);
  text-decoration: none;
  transition: color 0.2s;
}
.founder-linkedin:hover {
  color: var(--accent-hover);
}

/* CONTACT */
.contact {
  background: var(--bg-card);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  text-align: center;
  padding: 20px 2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
}
.contact h2 {
  font-size: clamp(1.5rem, 3vw, 2rem);
  font-weight: 700;
}
.contact p {
  color: var(--text-muted);
  max-width: 580px;
  line-height: 1.7;
}

/* FOOTER */
.footer {
  padding: 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 1100px;
  margin: 0 auto;
  width: 100%;
}
.footer-copy {
  font-size: 0.8rem;
  color: var(--text-muted);
}
.footer-email {
  font-size: 0.8rem;
  color: var(--text-muted);
  text-decoration: none;
  transition: color 0.2s;
}
.footer-email:hover {
  color: var(--accent);
}

@media (max-width: 600px) {
  .footer {
    flex-direction: column;
    gap: 0.5rem;
    text-align: center;
  }
}

/* NAV TABS */
.nav-tabs {
  display: flex;
  gap: 0.25rem;
}
.nav-tab {
  background: none;
  border: none;
  cursor: pointer;
  font-family: inherit;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-muted);
  padding: 0.4rem 0.9rem;
  border-radius: 6px;
  transition: color 0.2s, background 0.2s;
}
.nav-tab:hover {
  color: var(--text);
  background: rgba(255,255,255,0.05);
}
.nav-tab-active {
  color: var(--text);
  background: rgba(255,255,255,0.08);
}

/* PRICING PAGE */
.pricing-page {
  max-width: 860px;
  margin: 0 auto;
  padding: 72px 2rem 120px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 72px;
}

.pricing-header {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
  max-width: 600px;
}
.pricing-header h1 {
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.15;
}
.pricing-header p {
  font-size: 1.05rem;
  color: var(--text-muted);
  line-height: 1.7;
}

.pricing-card-wrap {
  width: 100%;
  max-width: 480px;
}

/* Two-card layout */
.pricing-cards {
  display: flex;
  gap: 1.5rem;
  width: 100%;
  max-width: 860px;
  margin: 0 auto;
  align-items: stretch;
  justify-content: center;
}
.pricing-card--pilot {
  flex: none;
  width: 420px;
  border-color: var(--accent);
  box-shadow: 0 0 0 1px var(--accent), 0 8px 32px rgba(99,102,241,0.10);
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
}
.pricing-card--pilot:hover {
  box-shadow: 0 0 0 1px var(--accent), 0 8px 20px rgba(99,102,241,0.10);
}
.pricing-card--standard {
  flex: none;
  width: 420px;
  border-color: var(--border);
}
.pricing-card--disabled {
  opacity: 0.7;
  pointer-events: none;
}

.pricing-plan-name-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  flex-wrap: wrap;
}
.pricing-early-badge {
  font-size: 0.7rem;
  font-weight: 600;
  background: rgba(99,102,241,0.15);
  color: var(--accent);
  padding: 0.15rem 0.5rem;
  border-radius: 99px;
  letter-spacing: 0.02em;
  white-space: nowrap;
}
.pricing-future-note {
  display: block;
  font-size: 0.75rem;
  color: var(--text-muted);
  margin-top: 0.2rem;
  opacity: 0.8;
}
.pricing-cta--disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: var(--border);
  color: var(--text-muted);
  box-shadow: none;
}

/* Billing tabs inside card */
.pricing-billing-tabs {
  display: flex;
  gap: 0.5rem;
  background: rgba(255,255,255,0.04);
  border-radius: 8px;
  padding: 0.25rem;
}
.pricing-billing-tab {
  flex: 1;
  padding: 0.45rem 0.75rem;
  border-radius: 6px;
  border: none;
  background: transparent;
  color: var(--text-muted);
  font-size: 0.85rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
}
.pricing-billing-tab--active {
  background: var(--bg-card);
  color: var(--text);
  font-weight: 600;
  box-shadow: 0 1px 3px rgba(0,0,0,0.2);
}

/* Billing toggle */
.pricing-toggle-wrap {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  justify-content: center;
  margin-bottom: 2rem;
}
.pricing-toggle-label {
  font-size: 0.9rem;
  color: var(--text-muted);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}
.pricing-toggle-label--active {
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--text);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}
.pricing-toggle {
  position: relative;
  width: 44px;
  height: 24px;
  background: var(--border);
  border-radius: 99px;
  border: none;
  cursor: pointer;
  transition: background 0.2s;
  flex-shrink: 0;
}
.pricing-toggle--on {
  background: var(--accent);
}
.pricing-toggle-knob {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 18px;
  height: 18px;
  background: #fff;
  border-radius: 50%;
  transition: transform 0.2s;
  display: block;
}
.pricing-toggle--on .pricing-toggle-knob {
  transform: translateX(20px);
}
.pricing-save-badge {
  background: rgba(99,102,241,0.12);
  color: var(--accent);
  font-size: 0.7rem;
  font-weight: 700;
  padding: 0.15rem 0.5rem;
  border-radius: 99px;
  letter-spacing: 0.02em;
}

/* Pilot-specific */
.pricing-price-free {
  font-size: 4rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  color: var(--text);
  line-height: 1;
}
.pricing-per-tenant-note {
  font-size: 0.85rem;
  color: var(--text-muted);
  font-weight: 400;
}
.pricing-per-tenant-note--emphasis {
  font-size: 0.95rem;
  color: var(--text);
  font-weight: 600;
}
.pricing-pilot-rate {
  background: rgba(99,102,241,0.08);
  border: 1px solid rgba(99,102,241,0.2);
  border-radius: 10px;
  padding: 1rem 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}
.pricing-pilot-rate-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent);
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
.pricing-pilot-rate-price {
  display: flex;
  align-items: baseline;
  gap: 0.25rem;
}
.pricing-pilot-rate-amount {
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--text);
  letter-spacing: -0.02em;
  line-height: 1;
}
.pricing-pilot-rate-period {
  font-size: 0.875rem;
  color: var(--text-muted);
  font-weight: 500;
}
.pricing-pilot-rate-compare {
  font-size: 0.775rem;
  color: var(--text-muted);
  display: flex;
  align-items: center;
  gap: 0.35rem;
}
.pricing-pilot-rate-strike {
  text-decoration: line-through;
  opacity: 0.6;
}
.pricing-pilot-rate-min {
  font-size: 0.72rem;
  color: var(--text-muted);
  opacity: 0.6;
  margin-top: 0.1rem;
}

.pricing-pilot-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}
.pricing-pilot-list li {
  font-size: 0.875rem;
  color: var(--text-muted);
  padding-left: 1.2rem;
  position: relative;
}
.pricing-pilot-list li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--accent);
  font-weight: 700;
}
.pricing-pilot-note {
  font-size: 0.775rem;
  color: var(--text-muted);
  text-align: center;
  margin-top: -0.75rem;
}

/* btn-secondary */
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.75rem 1.5rem;
  background: transparent;
  border: 1.5px solid var(--border);
  color: var(--text);
  border-radius: 8px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: border-color 0.2s, color 0.2s, background 0.2s;
  text-decoration: none;
}
.btn-secondary:hover {
  border-color: var(--accent);
  color: var(--accent);
  background: rgba(99,102,241,0.05);
}
.pricing-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}
.pricing-card-top {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}
.pricing-plan-name {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text);
}
.pricing-plan-desc {
  font-size: 0.825rem;
  color: var(--text-muted);
  margin-top: 0.3rem;
  line-height: 1.5;
}
.pricing-spots {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  font-size: 0.75rem;
  font-weight: 500;
  color: #f59e0b;
  white-space: nowrap;
  flex-shrink: 0;
}
.pricing-spots-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #f59e0b;
  flex-shrink: 0;
}

.pricing-amount {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}
.pricing-amount-main {
  display: flex;
  align-items: baseline;
  gap: 0.15rem;
}
.pricing-currency {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-muted);
  align-self: flex-start;
  margin-top: 0.4rem;
}
.pricing-price {
  font-size: 4rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  color: var(--text);
  line-height: 1;
}
.pricing-period {
  font-size: 1.1rem;
  color: var(--text-muted);
  font-weight: 500;
}

.pricing-cta {
  text-align: center;
}
.pricing-annual {
  text-align: center;
  font-size: 0.8rem;
  color: var(--text-muted);
}

/* PRICING CALCULATOR */
.pricing-calc {
  background: rgba(255,255,255,0.03);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 1rem 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.pricing-calc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.pricing-calc-label {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.07em;
}
.pricing-calc-tenants {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--accent);
}
.pricing-slider {
  width: 100%;
  appearance: none;
  -webkit-appearance: none;
  height: 4px;
  border-radius: 99px;
  background: var(--border);
  outline: none;
  cursor: pointer;
}
.pricing-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--accent);
  cursor: pointer;
  box-shadow: 0 0 0 3px rgba(99,102,241,0.25);
}
.pricing-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--accent);
  cursor: pointer;
  border: none;
  box-shadow: 0 0 0 3px rgba(99,102,241,0.25);
}
.pricing-calc-output {
  display: flex;
  align-items: baseline;
  gap: 0.75rem;
}
.pricing-calc-price {
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--text);
  letter-spacing: -0.02em;
  line-height: 1;
}
.pricing-calc-mo {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-muted);
}
.pricing-calc-annual {
  font-size: 0.8rem;
  color: var(--text-muted);
}
.pricing-calc-equiv {
  font-size: 0.8rem;
  color: var(--text-muted);
  margin: 0 0 0.5rem;
}
.pricing-calc-equiv strong {
  color: var(--text);
}
.pricing-calc-input {
  width: 3.6rem;
  padding: 0.1rem 0.3rem;
  font: inherit;
  color: var(--text);
  background: transparent;
  border: 1px solid var(--border);
  border-radius: 4px;
  text-align: right;
  /* The browser draws the spin arrows in its own colours, which do not follow the site's dark theme */
  -moz-appearance: textfield;
  appearance: textfield;
}
.pricing-calc-input::-webkit-outer-spin-button,
.pricing-calc-input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
.pricing-calc-max-hint {
  font-size: 0.775rem;
  color: var(--text-muted);
  margin: 0;
}
.pricing-calc-max-hint a {
  color: var(--accent);
  font-weight: 600;
  text-decoration: none;
}
.pricing-calc-max-hint a:hover {
  text-decoration: underline;
}

/* INCLUDES */
.pricing-includes {
  width: 100%;
  text-align: center;
}
.pricing-includes h2 {
  font-size: 1.6rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
}
.pricing-includes-sub {
  color: var(--text-muted);
  margin-bottom: 2rem;
  font-size: 0.95rem;
}
.pricing-features-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.875rem;
  text-align: left;
}
.pricing-feature-item {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  font-size: 0.875rem;
  color: var(--text-muted);
  line-height: 1.5;
}
.pricing-check {
  width: 16px;
  height: 16px;
  color: var(--accent);
  flex-shrink: 0;
  margin-top: 2px;
}

/* FAQ */
.pricing-faq {
  width: 100%;
}
.pricing-faq h2 {
  font-size: 1.6rem;
  font-weight: 800;
  margin-bottom: 1.75rem;
  text-align: center;
}
.faq-list {
  display: flex;
  flex-direction: column;
  gap: 0;
}
.faq-item {
  padding: 1.25rem 0;
  border-bottom: 1px solid var(--border);
}
.faq-item:first-child {
  border-top: 1px solid var(--border);
}
.faq-item h3 {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 0.5rem;
}
.faq-item p {
  font-size: 0.875rem;
  color: var(--text-muted);
  line-height: 1.7;
}
.faq-item p a {
  color: var(--accent);
  font-weight: 600;
  text-decoration: none;
}
.faq-item p a:hover {
  text-decoration: underline;
}

@media (max-width: 600px) {
  .pricing-features-grid {
    grid-template-columns: 1fr;
  }
  .pricing-card-top {
    flex-direction: column;
  }
  .nav-tabs {
    display: none;
  }
}

/* FAQ PAGE */
.faq-page {
  max-width: 960px;
  margin: 0 auto;
  padding: 72px 2rem 120px;
  display: flex;
  flex-direction: column;
  gap: 56px;
}
.faq-page-header {
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.faq-page-header h1 {
  font-size: clamp(1.75rem, 4vw, 2.5rem);
  font-weight: 800;
  letter-spacing: -0.02em;
}
.faq-page-header p {
  font-size: 1.05rem;
  color: var(--text-muted);
}
.faq-accordion {
  display: flex;
  flex-direction: column;
  gap: 0;
}
.faq-accordion-item {
  border-bottom: 1px solid var(--border);
  cursor: pointer;
  user-select: none;
}
.faq-accordion-item:first-child {
  border-top: 1px solid var(--border);
}
.faq-accordion-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.1rem 1.25rem;
  font-size: 1rem;
  font-weight: 600;
  color: var(--text);
  transition: color 0.15s, background 0.15s;
  background: rgba(255, 255, 255, 0.04);
  border-radius: 8px;
  margin: 4px 0;
}
.faq-accordion-item--open .faq-accordion-trigger {
  color: var(--accent);
}
.faq-chevron {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
  color: var(--text-muted);
  transition: transform 0.2s ease;
}
.faq-accordion-item--open .faq-chevron {
  transform: rotate(180deg);
  color: var(--accent);
}
.faq-accordion-body {
  padding: 0.5rem 1.25rem 1.5rem 2.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}
.faq-accordion-body :deep(p) {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.55);
  line-height: 1.8;
}
.faq-accordion-body :deep(ul) {
  list-style: disc;
  padding-left: 1rem;
  margin-left: 3rem;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}
.faq-accordion-body :deep(li) {
  font-size: 0.82rem;
  color: rgba(255, 255, 255, 0.38);
  line-height: 1.7;
  display: list-item;
}
.faq-accordion-body :deep(strong) {
  color: rgba(255, 255, 255, 0.85);
  font-weight: 600;
}
.faq-page-cta {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}
.faq-page-cta p {
  color: var(--text-muted);
  font-size: 0.95rem;
}
/* Screenshot zoom */
.hero img,
.feature-img img,
.feature-wide-img img {
  cursor: zoom-in;
}
.zoom {
  position: fixed;
  inset: 0;
  z-index: 200;
  display: flex;
  overflow: auto;
  overscroll-behavior: contain;
  padding: 16px;
  background: rgba(0, 0, 0, 0.9);
  cursor: zoom-out;
}
/* margin: auto centres the image and, unlike align-items, keeps its start reachable when it overflows. */
.zoom img {
  margin: auto;
  max-width: 100%;
  max-height: 100%;
}
/* Fitted to a phone screen the shot would be no larger than on the page, so it is panned instead. */
@media (max-width: 768px) {
  .zoom img {
    flex-shrink: 0;
    max-width: 250vw;
    max-height: none;
  }
}
</style>
