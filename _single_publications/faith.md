---
layout: publication_single
permalink: "/faith"
sitemap: false
noindex: true

title: "FAITH: Force-Driven Active Perception for Generalized Blind Insertion"
authors: '<b>Prasanna Sriganesh</b><sup>1</sup>, Juan Borbon<sup>2</sup>, Matthew Travers<sup>1</sup>, Dingqi Zhang<sup>2</sup>, Jiuguang Wang<sup>2</sup>'
conference: 'Carnegie Mellon University<sup>1</sup> &nbsp;&middot;&nbsp; Multiply Labs<sup>2</sup> &nbsp;&middot;&nbsp; Preliminary Results (Ongoing Work)'
---
{% include base_path %}

<style>
.faith-wrap {
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  color: #1e1e24;
}
.faith-status-banner {
  background: linear-gradient(135deg, #f4f7ff 0%, #eef2ff 100%);
  border: 1px solid #d7e1f8;
  border-left: 4px solid #00265e;
  border-radius: 10px;
  padding: 0.85rem 1.1rem;
  margin: 0 0 1.5rem 0;
  font-size: 0.94em;
  line-height: 1.55;
  color: #1f2937;
}
.faith-status-banner strong {
  color: #00265e;
}
.faith-section-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 0.5rem;
  width: 100%;
  border-bottom: 2px solid #e6ebf7;
  padding-bottom: 0.38rem;
  margin: 0 0 0.9rem 0;
}
.faith-section-title {
  margin: 0;
  font-size: 1.24em;
  font-weight: 700;
  color: #00265e;
  letter-spacing: -0.01em;
}
.faith-section-meta {
  font-size: 0.82em;
  font-weight: 600;
  color: #64748b;
}
.faith-lead {
  text-align: justify;
  margin: 0 0 0.9rem 0;
  color: #2b303a;
  line-height: 1.62;
}
.faith-pill-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.55rem;
  margin: 0.5rem 0 0.1rem 0;
  justify-content: center;
}
.faith-pill {
  display: inline-flex;
  align-items: center;
  padding: 0.34rem 0.82rem;
  border-radius: 999px;
  font-size: 0.82em;
  font-weight: 600;
  background: #f0f4fc;
  color: #00265e;
  border: 1px solid #d5e0f5;
}

/* Video showcase */
.faith-video-stack {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  width: 100%;
}
.faith-video-box {
  width: 100%;
  border-radius: 12px;
  overflow: hidden;
  background: #0b1120;
  box-shadow: 0 8px 22px rgba(0, 38, 94, 0.11);
  border: 1px solid #dce3f2;
}
.faith-video-box video {
  display: block;
  width: 100%;
  height: auto;
}
.faith-video-caption {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 0.45rem;
  padding: 0.7rem 1rem;
  background: #f8fafd;
  border-top: 1px solid #e5ebf5;
  font-size: 0.87em;
  line-height: 1.45;
  color: #374151;
}
.faith-tag {
  display: inline-block;
  padding: 0.14rem 0.55rem;
  border-radius: 999px;
  font-size: 0.75em;
  font-weight: 700;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  white-space: nowrap;
}
.faith-tag-gold {
  background: #fef3c7;
  color: #92400e;
  border: 1px solid #f3d27a;
}
.faith-tag-blue {
  background: #e0ebff;
  color: #1e3a8a;
  border: 1px solid #bfdbfe;
}
.faith-tag-dark {
  background: #0f172a;
  color: #f8fafc;
  border: 1px solid #334155;
}
.faith-tag-group {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  flex-wrap: wrap;
}
.faith-subhead {
  font-size: 0.8em;
  font-weight: 700;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  margin: 0.15rem 0 0.55rem 0;
}
.faith-divider {
  width: 100%;
  height: 1px;
  background: #e6ebf5;
  margin: 1.1rem 0 1.0rem 0;
}
.faith-tbar-fill {
  height: 100%;
  border-radius: 8px;
  background: #1e40af;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding-right: 0.48rem;
  box-sizing: border-box;
  font-size: 0.77em;
  font-weight: 700;
  color: #ffffff;
  font-variant-numeric: tabular-nums;
}

/* Legend */
.faith-legend {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 1.1rem;
  margin: 0 0 1.05rem 0;
  font-size: 0.84em;
  font-weight: 600;
  color: #334155;
}
.faith-legend-item {
  display: inline-flex;
  align-items: center;
  gap: 0.42rem;
}
.faith-swatch {
  width: 16px;
  height: 12px;
  border-radius: 4px;
  display: inline-block;
}
.faith-swatch-solid {
  background: #1e40af;
}
.faith-swatch-striped {
  background: repeating-linear-gradient(
    -45deg,
    #93c5fd,
    #93c5fd 4px,
    #dbeafe 4px,
    #dbeafe 8px
  );
  border: 1px solid #60a5fa;
}
.faith-swatch-shape {
  background: #0d9488;
}
.faith-swatch-pose {
  background: #1e40af;
}

/* Stacked E2E Bar Plot (Unified Legend-Matched Palette) */
.faith-chart-card {
  width: 100%;
  position: relative;
}
.faith-stacked-bars {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  width: 100%;
}
.faith-sbar-row {
  display: grid;
  grid-template-columns: 195px 1fr 112px;
  align-items: center;
  gap: 0.8rem;
  padding: 0.42rem 0.6rem;
  border-radius: 10px;
  border: 1px solid transparent;
}
.faith-sbar-row.is-faith {
  background: #f3f7ff;
  border-color: #d6e4fb;
}
@media (max-width: 680px) {
  .faith-sbar-row {
    grid-template-columns: 1fr 96px;
    gap: 0.3rem 0.55rem;
  }
  .faith-sbar-label {
    grid-column: 1 / -1;
  }
}
.faith-sbar-label {
  font-size: 0.89em;
  font-weight: 600;
  color: #334155;
  line-height: 1.25;
}
.faith-sbar-row.is-faith .faith-sbar-label {
  color: #00265e;
  font-weight: 800;
}
.faith-sbar-track {
  position: relative;
  width: 100%;
  height: 28px;
  background: #eef2f8;
  border-radius: 8px;
  overflow: hidden;
  display: flex;
  align-items: stretch;
  box-shadow: inset 0 1px 2px rgba(15, 23, 42, 0.05);
  background-image: linear-gradient(
    to right,
    transparent 24.8%, rgba(148, 163, 184, 0.25) 25%, transparent 25.2%,
    transparent 49.8%, rgba(148, 163, 184, 0.25) 50%, transparent 50.2%,
    transparent 74.8%, rgba(148, 163, 184, 0.25) 75%, transparent 75.2%
  );
}
.faith-seg-1,
.faith-seg-2 {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  box-sizing: border-box;
  font-size: 0.77em;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}
.faith-seg-1 {
  padding-right: 0.48rem;
  color: #ffffff;
  background: #1e40af;
  border-radius: 8px 0 0 8px;
}
.faith-seg-1.only {
  border-radius: 8px;
}
.faith-seg-2 {
  border-radius: 0 8px 8px 0;
  justify-content: center;
  font-size: 0.72em;
  background: repeating-linear-gradient(
    -45deg,
    #93c5fd,
    #93c5fd 5px,
    #dbeafe 5px,
    #dbeafe 10px
  );
  border-left: 2px solid #ffffff;
  color: #1e3a8a;
}

.faith-sbar-nums {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  line-height: 1.2;
  font-variant-numeric: tabular-nums;
}
.faith-sbar-total {
  font-size: 0.97em;
  font-weight: 800;
  color: #1e293b;
}
.is-faith .faith-sbar-total {
  color: #00265e;
  font-size: 1.04em;
}
.faith-sbar-delta {
  font-size: 0.74em;
  font-weight: 600;
  color: #475569;
  margin-top: 0.1rem;
}
.is-faith .faith-sbar-delta {
  color: #1e40af;
  font-weight: 700;
}

.faith-axis-row {
  display: grid;
  grid-template-columns: 195px 1fr 112px;
  gap: 0.8rem;
  width: 100%;
  box-sizing: border-box;
  padding: 0 0.6rem;
  margin-top: 0.25rem;
  font-size: 0.74em;
  font-weight: 600;
  color: #94a3b8;
}
@media (max-width: 680px) {
  .faith-axis-row {
    display: none;
  }
}
.faith-axis-ticks {
  display: flex;
  justify-content: space-between;
}

.faith-footnote {
  margin: 1rem 0 0 0;
  padding: 0.65rem 0.9rem;
  background: #f8fafd;
  border: 1px solid #e6ecf6;
  border-radius: 9px;
  font-size: 0.84em;
  line-height: 1.5;
  color: #475569;
  width: 100%;
  box-sizing: border-box;
}

/* Separate Force-Geometry Grounding Chart (Strict 2-Color Teal + Navy Encoding) */
.faith-causal-list {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  width: 100%;
}
.faith-causal-row {
  display: grid;
  grid-template-columns: 195px 1fr;
  align-items: center;
  gap: 0.8rem;
  padding: 0.48rem 0.6rem;
  border-radius: 10px;
  border: 1px solid transparent;
}
.faith-causal-row.is-normal {
  background: #f3f7ff;
  border-color: #d6e4fb;
}
@media (max-width: 680px) {
  .faith-causal-row {
    grid-template-columns: 1fr;
    gap: 0.3rem;
  }
}
.faith-causal-label {
  font-size: 0.88em;
  font-weight: 700;
  color: #334155;
  line-height: 1.25;
}
.faith-causal-row.is-normal .faith-causal-label {
  color: #00265e;
}
.faith-causal-sub {
  display: block;
  font-size: 0.82em;
  font-weight: 500;
  color: #64748b;
  margin-top: 0.1rem;
}
.faith-pair-bars {
  display: flex;
  flex-direction: column;
  gap: 0.32rem;
  width: 100%;
}
.faith-mini-bar {
  display: grid;
  grid-template-columns: 1fr 48px;
  align-items: center;
  gap: 0.55rem;
}
.faith-mini-track {
  height: 13px;
  background: #eef2f8;
  border-radius: 999px;
  overflow: hidden;
  background-image: linear-gradient(
    to right,
    transparent 24.8%, rgba(148, 163, 184, 0.22) 25%, transparent 25.2%,
    transparent 49.8%, rgba(148, 163, 184, 0.22) 50%, transparent 50.2%,
    transparent 74.8%, rgba(148, 163, 184, 0.22) 75%, transparent 75.2%
  );
}
.faith-mini-fill {
  height: 100%;
  border-radius: 999px;
}
.faith-mini-fill.shape {
  background: #0d9488;
}
.faith-mini-fill.pose {
  background: #1e40af;
}
.faith-mini-val {
  font-size: 0.8em;
  font-weight: 700;
  text-align: right;
  font-variant-numeric: tabular-nums;
  color: #1e293b;
}
.faith-mini-val.shape-v {
  color: #0f766e;
}
.faith-mini-val.pose-v {
  color: #1e3a8a;
}
</style>

<div class="faith-wrap">

  <!-- Status Banner -->
  <div class="faith-status-banner" style="margin-bottom: 1.1rem; padding: 0.7rem 1rem;">
    <strong>Early Preview:</strong> Initial zero-shot UR5e hardware demos and preliminary simulation results from our ongoing work on <strong>FAITH</strong>. Full technical details will be released in our upcoming paper.
  </div>

  <!-- 1. Hero Overview Figure + Compact 3-Sentence Pitch -->
  <div class="pastel-card-inner" style="display: flex; flex-direction: column; align-items: center; margin-bottom: 1.5rem; padding: 1.25rem 1.5rem;">
    <img class="project_pic" style="width: 100%; max-width: 740px; height: auto; border-radius: 10px; margin: 0 0 0.85rem 0;" src="/images/faith/teaser_rollout.png" alt="FAITH zero-shot UR5e blind insertion on held-out Cross peg with real-time 3D belief convergence" />
    <p class="faith-lead" style="margin-bottom: 0.55rem; font-size: 0.96em;">
      Inserting an unfamiliar part without vision under wide pose uncertainty is ambiguous because identical wrist force-torque (F/T) wrenches can arise across distinct 3D shapes and 6D poses. Given candidate 3D shapes and coarse pose priors, <strong>FAITH</strong> uses a contact-belief estimator with a learned contact world model to guide a <strong>co-adapted RL active search policy</strong>&mdash;selecting multi-step disambiguating probes rather than myopic single-step MPC. Once shape and 6D pose uncertainty narrow, FAITH hands off to a local compliant blind insertion policy across unseen peg-held and bore-held parts (including held-out Cross, Ellipse, and US Charger families).
    </p>
    <div class="faith-pill-row" style="margin-top: 0.1rem;">
      <span class="faith-pill">No Online Vision</span>
      <span class="faith-pill">Co-Adapted RL Active Search</span>
      <span class="faith-pill">64 Unseen 3D Part Pairs</span>
      <span class="faith-pill">Zero-Shot UR5e Transfer</span>
    </div>
  </div>

  <!-- 2. Real-Robot Zero-Shot UR5e Demonstrations (Autoplay, Muted, Looping — Above the Fold!) -->
  <div class="pastel-card-inner" style="display: flex; flex-direction: column; align-items: flex-start; margin-bottom: 1.55rem;">
    <div class="faith-section-header">
      <h2 class="faith-section-title">Zero-Shot UR5e Hardware Rollouts</h2>
      <span class="faith-section-meta">Full FAITH Deploy &middot; 1&times; Real-Time &middot; No Vision &middot; No Real Fine-Tuning</span>
    </div>

    <div class="faith-video-stack">
      <div class="faith-video-box">
        <video autoplay muted loop playsinline controls preload="auto" poster="/images/faith/faith_cross_poster.jpg">
          <source src="/images/faith/faith_cross_demo.mp4" type="video/mp4" />
          Your browser does not support HTML5 video.
        </video>
        <div class="faith-video-caption">
          <span><strong>Cross Peg (2 Full-Deploy Trials):</strong> Robot view (<em>left</em>), live 3D candidate belief over unseen geometries and poses (<em>center</em>), and belief &amp; wrist F/T traces (<em>right</em>).</span>
          <span class="faith-tag-group">
            <span class="faith-tag faith-tag-dark">1&times; Real-Time</span>
            <span class="faith-tag faith-tag-gold">Held-Out Family</span>
          </span>
        </div>
      </div>

      <div class="faith-video-box">
        <video autoplay muted loop playsinline controls preload="auto" poster="/images/faith/faith_rectangle_poster.jpg">
          <source src="/images/faith/faith_rectangle_demo.mp4" type="video/mp4" />
          Your browser does not support HTML5 video.
        </video>
        <div class="faith-video-caption">
          <span><strong>Rectangle Peg (2 Full-Deploy Trials):</strong> Active wrist F/T probing narrows candidate shape and orientation uncertainty before blind insertion.</span>
          <span class="faith-tag-group">
            <span class="faith-tag faith-tag-dark">1&times; Real-Time</span>
            <span class="faith-tag faith-tag-blue">Zero-Shot Sim-to-Real</span>
          </span>
        </div>
      </div>
    </div>
  </div>

  <!-- 3. Preliminary End-to-End Results (Updated Numbers + Median Task Time) -->
  <div class="pastel-card-inner" style="display: flex; flex-direction: column; align-items: flex-start; margin-bottom: 1.55rem;">
    <div class="faith-section-header">
      <h2 class="faith-section-title">Preliminary Simulation Results: End-to-End Blind Seating</h2>
      <span class="faith-section-meta">Simulation &middot; 64 Unseen Peg &amp; Bore Pairs &middot; 511 Trials</span>
    </div>

    <p class="faith-lead" style="margin-bottom: 0.7rem; font-size: 0.94em;">
      Each simulation episode places the robot blind over an unseen peg-held or bore-held part alongside three unseen distractor shapes, requiring it to identify the true shape and 6D pose from wrist F/T alone before seating. To isolate the impact of learned active search, Random Probing and MPC Probing use the same estimator and insertion controller as FAITH.
    </p>

    <div class="faith-pill-row" style="justify-content: flex-start; margin: 0 0 0.85rem 0;">
      <span class="faith-pill">Initial Prior: up to &plusmn;10&nbsp;mm XY, &plusmn;5&deg; tilt, &plusmn;180&deg; yaw</span>
      <span class="faith-pill">4 Unseen Candidate Shapes &middot; 32 Hypotheses</span>
    </div>

    <div class="faith-subhead">Seating Success Rate (Higher is Better &uarr;)</div>
    <div class="faith-legend">
      <span class="faith-legend-item"><span class="faith-swatch faith-swatch-solid"></span>1st Attempt Seating</span>
      <span class="faith-legend-item"><span class="faith-swatch faith-swatch-striped"></span>+ 2nd Attempt (Belief-Guided Retry)</span>
    </div>

    <div class="faith-chart-card">
      <div class="faith-stacked-bars">

        <div class="faith-sbar-row is-faith">
          <div class="faith-sbar-label">FAITH (RL Active Search + Insert)</div>
          <div class="faith-sbar-track">
            <div class="faith-seg-1" style="width: 94.5%;">94.5%</div>
            <div class="faith-seg-2" style="width: 3.3%;" title="+3.3% on 2nd attempt"></div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">97.8%</span>
            <span class="faith-sbar-delta">+3.3% 2nd try</span>
          </div>
        </div>

        <div class="faith-sbar-row">
          <div class="faith-sbar-label">Random Probing + Estimator</div>
          <div class="faith-sbar-track">
            <div class="faith-seg-1" style="width: 78.7%;">78.7%</div>
            <div class="faith-seg-2" style="width: 9.6%;" title="+9.6% on 2nd attempt">+9.6%</div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">88.3%</span>
            <span class="faith-sbar-delta">78.7% 1st try</span>
          </div>
        </div>

        <div class="faith-sbar-row">
          <div class="faith-sbar-label">MPC Probing + Estimator</div>
          <div class="faith-sbar-track">
            <div class="faith-seg-1" style="width: 76.9%;">76.9%</div>
            <div class="faith-seg-2" style="width: 10.6%;" title="+10.6% on 2nd attempt">+10.6%</div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">87.5%</span>
            <span class="faith-sbar-delta">76.9% 1st try</span>
          </div>
        </div>

        <div class="faith-sbar-row">
          <div class="faith-sbar-label">Insertion Only (No Search)</div>
          <div class="faith-sbar-track">
            <div class="faith-seg-1 only" style="width: 15.7%;">15.7%</div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">15.7%</span>
            <span class="faith-sbar-delta">No search / retry</span>
          </div>
        </div>

      </div>

      <div class="faith-axis-row">
        <div></div>
        <div class="faith-axis-ticks">
          <span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span>
        </div>
        <div></div>
      </div>
    </div>

    <div class="faith-divider"></div>

    <div class="faith-subhead">Median Total Task Time: Search + Insertion (Lower is Better &darr;)</div>
    <div class="faith-chart-card">
      <div class="faith-stacked-bars">

        <div class="faith-sbar-row faith-tbar-row is-faith">
          <div class="faith-sbar-label">FAITH (RL Active Search + Insert)</div>
          <div class="faith-sbar-track">
            <div class="faith-tbar-fill" style="width: 33.8%;">5.4 s</div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">5.4 s</span>
            <span class="faith-sbar-delta">&gt;2&times; faster</span>
          </div>
        </div>

        <div class="faith-sbar-row faith-tbar-row">
          <div class="faith-sbar-label">MPC Probing + Estimator</div>
          <div class="faith-sbar-track">
            <div class="faith-tbar-fill" style="width: 73.1%;">11.7 s</div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">11.7 s</span>
            <span class="faith-sbar-delta">2.2&times; slower</span>
          </div>
        </div>

        <div class="faith-sbar-row faith-tbar-row">
          <div class="faith-sbar-label">Random Probing + Estimator</div>
          <div class="faith-sbar-track">
            <div class="faith-tbar-fill" style="width: 83.1%;">13.3 s</div>
          </div>
          <div class="faith-sbar-nums">
            <span class="faith-sbar-total">13.3 s</span>
            <span class="faith-sbar-delta">2.5&times; slower</span>
          </div>
        </div>

      </div>

      <div class="faith-axis-row">
        <div></div>
        <div class="faith-axis-ticks">
          <span>0 s</span><span>4 s</span><span>8 s</span><span>12 s</span><span>16 s</span>
        </div>
        <div></div>
      </div>
    </div>

    <div class="faith-footnote">
      <strong>What is a 2nd attempt?</strong> When exterior contacts leave symmetric alignments indistinguishable (for example, 180&deg;-rotated parts), FAITH retains both modes in its belief&mdash;if insertion fails on the top-ranked mode, it retracts and tries the next highest-ranked mode without restarting search.<br />
      <strong>MPC probing:</strong> Selects probes by evaluating a BALD information-gain objective with our learned contact world model (using the same estimator without co-adapted RL search).
    </div>
  </div>

  <!-- 4. Separate Section: Force-Geometry Grounding Check -->
  <div class="pastel-card-inner" style="display: flex; flex-direction: column; align-items: flex-start; margin-bottom: 1.65rem;">
    <div class="faith-section-header">
      <h2 class="faith-section-title">Force&ndash;Geometry Grounding Check</h2>
      <span class="faith-section-meta">Simulation &middot; Causal Interventions on Identical Rollouts (511 Trials)</span>
    </div>

    <p class="faith-lead" style="margin-bottom: 0.8rem; font-size: 0.94em;">
      To verify the estimator relies on 3D geometry&ndash;force correspondence rather than kinematic shortcuts, we apply test-time causal interventions to identical active-probing rollouts.
    </p>

    <div class="faith-legend">
      <span class="faith-legend-item"><span class="faith-swatch faith-swatch-shape"></span>Shape Accuracy (Top-1 Design)</span>
      <span class="faith-legend-item"><span class="faith-swatch faith-swatch-pose"></span>Exact Shape + Pose Retrieval (R@1)</span>
    </div>

    <div class="faith-causal-list">

      <div class="faith-causal-row is-normal">
        <div class="faith-causal-label">
          Normal Active Probing
          <span class="faith-causal-sub">Unperturbed F/T, geometry &amp; pose</span>
        </div>
        <div class="faith-pair-bars">
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill shape" style="width: 93.9%;"></div></div>
            <span class="faith-mini-val shape-v">93.9%</span>
          </div>
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill pose" style="width: 89.0%;"></div></div>
            <span class="faith-mini-val pose-v">89.0%</span>
          </div>
        </div>
      </div>

      <div class="faith-causal-row">
        <div class="faith-causal-label">
          Zero Wrist F/T
          <span class="faith-causal-sub">Removes force sensing at test time</span>
        </div>
        <div class="faith-pair-bars">
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill shape" style="width: 34.2%;"></div></div>
            <span class="faith-mini-val shape-v">34.2%</span>
          </div>
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill pose" style="width: 11.0%;"></div></div>
            <span class="faith-mini-val pose-v">11.0%</span>
          </div>
        </div>
      </div>

      <div class="faith-causal-row">
        <div class="faith-causal-label">
          Geometry Swap
          <span class="faith-causal-sub">Replaces candidate 3D shapes</span>
        </div>
        <div class="faith-pair-bars">
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill shape" style="width: 36.8%;"></div></div>
            <span class="faith-mini-val shape-v">36.8%</span>
          </div>
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill pose" style="width: 23.3%;"></div></div>
            <span class="faith-mini-val pose-v">23.3%</span>
          </div>
        </div>
      </div>

      <div class="faith-causal-row">
        <div class="faith-causal-label">
          Pose Perturbation
          <span class="faith-causal-sub">Perturbs candidate pose anchors</span>
        </div>
        <div class="faith-pair-bars">
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill shape" style="width: 93.5%;"></div></div>
            <span class="faith-mini-val shape-v">93.5%</span>
          </div>
          <div class="faith-mini-bar">
            <div class="faith-mini-track"><div class="faith-mini-fill pose" style="width: 1.2%;"></div></div>
            <span class="faith-mini-val pose-v">0.8%</span>
          </div>
        </div>
      </div>

    </div>

    <div class="faith-axis-row" style="grid-template-columns: 195px 1fr 48px; gap: 0.55rem 0.8rem;">
      <div></div>
      <div class="faith-axis-ticks">
        <span>0%</span><span>25%</span><span>50%</span><span>75%</span><span>100%</span>
      </div>
      <div></div>
    </div>

    <div class="faith-footnote">
      Zeroing F/T or swapping candidate geometries collapses both shape and pose retrieval, whereas perturbing candidate poses keeps shape identification intact (93.5%) while collapsing exact pose retrieval (0.8%).
    </div>
  </div>

  <!-- 5. Ongoing Work -->
  <div class="pastel-card-inner" style="display: flex; flex-direction: column; align-items: flex-start; margin-bottom: 1rem;">
    <div class="faith-section-header">
      <h2 class="faith-section-title">What&rsquo;s Next</h2>
    </div>
    <p class="faith-lead" style="margin-bottom: 0;">
      Ongoing work focuses on continuous off-grid localization across wide priors, quantitative UR5e trials on held-out peg-held and bore-held parts, and comparisons against reactive blind-insertion baselines.
    </p>
  </div>

</div>
