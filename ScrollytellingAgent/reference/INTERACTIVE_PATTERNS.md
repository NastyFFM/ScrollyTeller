# Interactive Element Pattern Library

This document contains reusable interactive element patterns. Each pattern includes full HTML, CSS, and JavaScript. Adapt the content to the specific profession — never use the Data Analytics examples verbatim.

---

## Pattern 1: Orbital Source Diagram

**Best for:** Showing inputs, tools, data sources, team connections, skill areas

**Description:** Central node with 6 satellite nodes orbiting around it. Nodes fade in sequentially. Hovering shows tooltips. SVG connector lines animate between nodes and center.

### HTML Structure

```html
<div class="sources-visual reveal reveal-delay-2">
  <svg class="connector-svg" id="connectorSvg"></svg>
  <div class="central-db">[EMOJI]</div>
  <div class="source-node" data-tip="[Tooltip text describing this source]">[EMOJI]<span>[Label]</span></div>
  <div class="source-node" data-tip="[Tooltip text]">[EMOJI]<span>[Label]</span></div>
  <div class="source-node" data-tip="[Tooltip text]">[EMOJI]<span>[Label]</span></div>
  <div class="source-node" data-tip="[Tooltip text]">[EMOJI]<span>[Label]</span></div>
  <div class="source-node" data-tip="[Tooltip text]">[EMOJI]<span>[Label]</span></div>
  <div class="source-node" data-tip="[Tooltip text]">[EMOJI]<span>[Label]</span></div>
</div>
```

### CSS

```css
.sources-visual {
  position: relative;
  height: 430px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.central-db {
  width: 96px; height: 96px;
  border-radius: 50%;
  background: rgba(8,12,28,0.85);
  backdrop-filter: blur(10px);
  border: 2px solid var(--cyan);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 32px;
  box-shadow: 0 0 40px rgba(0,229,255,0.25), inset 0 0 20px rgba(0,229,255,0.05);
  position: relative;
  z-index: 2;
  animation: dbPulse 3.5s ease-in-out infinite;
}
@keyframes dbPulse {
  0%,100% { box-shadow: 0 0 30px rgba(0,229,255,0.2); }
  50%     { box-shadow: 0 0 60px rgba(0,229,255,0.5), 0 0 120px rgba(0,229,255,0.1); }
}
.source-node {
  position: absolute;
  width: 68px; height: 68px;
  border-radius: 12px;
  background: rgba(8,12,28,0.8);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(0,229,255,0.12);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  font-size: 22px;
  cursor: pointer;
  transition: all 0.3s;
  opacity: 0;
}
.source-node:hover {
  border-color: var(--cyan);
  box-shadow: 0 0 24px rgba(0,229,255,0.25);
  transform: scale(1.12) !important;
}
.source-node span {
  font-family: 'Space Mono', monospace;
  font-size: 7.5px;
  color: var(--muted);
  letter-spacing: 1px;
}
.source-node.visible { opacity: 1; }

/* Positions: 6 nodes around center */
.source-node:nth-child(2) { top: 10px; left: 50%; transform: translateX(-50%); }
.source-node:nth-child(3) { top: 75px; right: 18px; }
.source-node:nth-child(4) { bottom: 75px; right: 18px; }
.source-node:nth-child(5) { bottom: 10px; left: 50%; transform: translateX(-50%); }
.source-node:nth-child(6) { bottom: 75px; left: 18px; }
.source-node:nth-child(7) { top: 75px; left: 18px; }

.connector-svg {
  position: absolute;
  inset: 0;
  width: 100%; height: 100%;
  pointer-events: none;
  z-index: 1;
}
.connector-line {
  stroke: var(--cyan);
  stroke-width: 1;
  stroke-dasharray: 4 6;
  opacity: 0;
  transition: opacity 0.6s;
  animation: dashMove 2s linear infinite;
}
.connector-line.visible { opacity: 0.25; }
@keyframes dashMove {
  to { stroke-dashoffset: -20; }
}
```

### JavaScript

```javascript
// Trigger when chapter scrolls into view:
const nodes = document.querySelectorAll('.source-node');
nodes.forEach((n, i) => setTimeout(() => {
  n.classList.add('visible');
  n.style.transition = 'opacity 0.5s, transform 0.3s, border-color 0.3s, box-shadow 0.3s';
}, i * 160));
setTimeout(drawConnectors, 1000);

function drawConnectors() {
  const svg = document.getElementById('connectorSvg');
  const wrap = svg.parentElement;
  const W = wrap.offsetWidth, H = wrap.offsetHeight;
  svg.setAttribute('viewBox', `0 0 ${W} ${H}`);
  const cx = W / 2, cy = H / 2;
  const nodes = wrap.querySelectorAll('.source-node');
  nodes.forEach((n, i) => {
    const nx = n.offsetLeft + n.offsetWidth / 2;
    const ny = n.offsetTop + n.offsetHeight / 2;
    const line = document.createElementNS('http://www.w3.org/2000/svg', 'line');
    line.setAttribute('x1', cx); line.setAttribute('y1', cy);
    line.setAttribute('x2', nx); line.setAttribute('y2', ny);
    line.classList.add('connector-line');
    svg.appendChild(line);
    setTimeout(() => line.classList.add('visible'), i * 150);
  });
}
```

### Adaptation examples:
- **Creative Design:** Central node = "Final Design", sources = Brief, Research, Moodboard, Typography, Color, Photography
- **Media Planning:** Central node = "Media Plan", sources = TV, Digital, Print, OOH, Social, Influencer
- **HR:** Central node = "Employee", sources = Recruiting, Onboarding, Training, Benefits, Culture, Offboarding

---

## Pattern 2: Error-Fix Table

**Best for:** QA, data cleaning, proofreading, debugging, compliance checking

**Description:** Interactive spreadsheet table where user must find and fix errors. Errors highlight in magenta with warning icons. Clicking fixes them (turns green). Auto-fix button runs all fixes sequentially.

### HTML Structure

```html
<div class="dirty-table-wrapper reveal reveal-delay-3">
  <div class="table-toolbar">
    <span class="toolbar-title">// [FILENAME] — [ROW_COUNT] rows</span>
    <span class="toolbar-badge" id="errorBadge">[ERROR_ICON] [N] errors detected</span>
  </div>
  <table class="dirty-table">
    <thead>
      <tr>
        <th>#</th><th>[Col1]</th><th>[Col2]</th><th>[Col3]</th><th>[Col4]</th><th>[Col5]</th>
      </tr>
    </thead>
    <tbody>
      <!-- Normal row -->
      <tr>
        <td style="color:var(--muted);font-size:10px">001</td>
        <td>[value]</td><td>[value]</td><td>[value]</td><td>[value]</td><td>[value]</td>
      </tr>
      <!-- Row with error cell -->
      <tr>
        <td style="color:var(--muted);font-size:10px">002</td>
        <td>[value]</td>
        <td class="error-cell" data-id="e1" data-fix="[correct value]">[wrong value]</td>
        <td>[value]</td><td>[value]</td><td>[value]</td>
      </tr>
      <!-- More rows with errors spread across different columns... -->
    </tbody>
  </table>
  <div class="clean-progress">
    <div class="progress-track"><div class="progress-fill" id="cleanProgress"></div></div>
    <div class="progress-pct" id="cleanPct">0%</div>
  </div>
  <button class="fix-btn" id="fixBtn" onclick="autoFix()">[RUN_ICON] Run [Process Name]</button>
  <div id="cleanMsg">
    > [Step 1 description]...<br>
    > [Step 2 description]...<br>
    > [Step 3 description]...<br>
    <span style="color:var(--cyan)">[SUCCESS_ICON] [Completion message]</span>
  </div>
</div>
```

### CSS

```css
.dirty-table-wrapper { width: 100%; max-width: 880px; }

.table-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(6,8,18,0.85);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(0,229,255,0.12);
  border-bottom: none;
  border-radius: 10px 10px 0 0;
  padding: 12px 20px;
}
.toolbar-title {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--cyan);
  letter-spacing: 2px;
}
.toolbar-badge {
  background: rgba(255,45,120,0.12);
  border: 1px solid rgba(255,45,120,0.28);
  color: var(--magenta);
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  padding: 4px 10px;
  border-radius: 20px;
  letter-spacing: 1px;
}
.dirty-table {
  width: 100%;
  border-collapse: collapse;
  background: rgba(8,10,22,0.82);
  backdrop-filter: blur(14px);
  border: 1px solid rgba(0,229,255,0.1);
  border-radius: 0 0 10px 10px;
  overflow: hidden;
}
.dirty-table th {
  background: rgba(6,8,16,0.9);
  padding: 12px 16px;
  text-align: left;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  color: var(--muted);
  text-transform: uppercase;
  border-bottom: 1px solid rgba(0,229,255,0.08);
}
.dirty-table td {
  padding: 11px 16px;
  font-family: 'Space Mono', monospace;
  font-size: 12px;
  border-bottom: 1px solid rgba(255,255,255,0.025);
  transition: all 0.5s;
}

.error-cell {
  color: var(--magenta);
  cursor: pointer;
  position: relative;
}
.error-cell::after {
  content: ' \26A0';
  font-size: 11px;
  animation: warnBlink 1.4s ease-in-out infinite;
}
@keyframes warnBlink {
  0%,100% { opacity: 1; }
  50%     { opacity: 0.2; }
}
.error-cell.fixed { color: var(--green); }
.error-cell.fixed::after { content: ' \2713'; animation: none; }

.fix-btn {
  width: 100%;
  margin-top: 16px;
  padding: 14px;
  background: transparent;
  border: 1px solid var(--cyan);
  color: var(--cyan);
  font-family: 'Space Mono', monospace;
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.3s;
  backdrop-filter: blur(10px);
}

#cleanMsg {
  margin-top: 14px;
  font-family: 'Space Mono', monospace;
  font-size: 11px;
  color: var(--muted);
  line-height: 2.2;
  background: rgba(6,8,18,0.7);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(0,229,255,0.08);
  border-radius: 8px;
  padding: 16px 20px;
  display: none;
}
```

### JavaScript

```javascript
const TOTAL_ERRORS = 5; // adjust to actual count
let errorCount = TOTAL_ERRORS;

document.querySelectorAll('.error-cell').forEach(cell => {
  cell.addEventListener('click', function() {
    if (!this.classList.contains('fixed')) {
      this.classList.add('fixed');
      this.textContent = this.dataset.fix;
      errorCount--;
      updateClean();
    }
  });
});

function updateClean() {
  const fixed = TOTAL_ERRORS - errorCount;
  const pct = Math.round(fixed / TOTAL_ERRORS * 100);
  document.getElementById('cleanProgress').style.width = pct + '%';
  document.getElementById('cleanPct').textContent = pct + '%';
  const badge = document.getElementById('errorBadge');
  if (errorCount === 0) {
    badge.textContent = '\u2713 All errors fixed';
    badge.style.cssText = 'background:rgba(0,255,159,.1);border:1px solid rgba(0,255,159,.3);color:var(--green)';
    document.getElementById('fixBtn').disabled = true;
    document.getElementById('fixBtn').textContent = '\u2713 [Success Message]';
  } else {
    badge.textContent = '\u26A0 ' + errorCount + ' error' + (errorCount > 1 ? 's' : '') + ' remaining';
  }
}

function autoFix() {
  const cells = document.querySelectorAll('.error-cell:not(.fixed)');
  const msg = document.getElementById('cleanMsg');
  let delay = 0;
  cells.forEach((cell, i) => {
    setTimeout(() => {
      cell.classList.add('fixed');
      cell.textContent = cell.dataset.fix;
      errorCount--;
      updateClean();
      if (i === cells.length - 1) setTimeout(() => { msg.style.display = 'block'; }, 300);
    }, delay);
    delay += 520;
  });
  document.getElementById('fixBtn').disabled = true;
  document.getElementById('fixBtn').textContent = '\u2713 [Success Message]';
}
```

### Adaptation examples:
- **Creative Design:** Table = design spec sheet with errors (wrong color codes, missing bleed, wrong resolution, incorrect font, bad file format)
- **Social Media:** Table = post schedule with errors (wrong platform tags, missing hashtags, weekend posts on B2B, wrong image ratios)
- **Account Management:** Table = client brief with inconsistencies (budget doesn't match scope, conflicting deadlines, missing KPIs)

---

## Pattern 3: Quiz / Knowledge Check

**Best for:** Testing understanding at the end of a chapter or section

### HTML Structure

```html
<div class="scene-content quiz-container">
  <div class="quiz-number">Q1</div>
  <div class="quiz-badge">[ICON] Knowledge Check</div>
  <p class="quiz-question reveal">
    [Scenario-based question that tests real professional knowledge]
  </p>
  <div class="quiz-options reveal reveal-delay-1" id="quizOptions">
    <button class="quiz-option" onclick="answerQuiz(this, false)">
      <div class="option-letter">A</div>[Wrong answer - plausible mistake]
    </button>
    <button class="quiz-option" onclick="answerQuiz(this, true)">
      <div class="option-letter">B</div>[Correct answer]
    </button>
    <button class="quiz-option" onclick="answerQuiz(this, false)">
      <div class="option-letter">C</div>[Wrong answer - common misconception]
    </button>
    <button class="quiz-option" onclick="answerQuiz(this, false)">
      <div class="option-letter">D</div>[Wrong answer - oversimplification]
    </button>
  </div>
  <div class="quiz-feedback correct-fb" id="feedbackCorrect">
    <div class="fb-icon">[SUCCESS_ICON]</div>
    <div class="fb-text">
      <strong>[Affirmation].</strong> [Detailed explanation of why this is correct
      and what professional principle it demonstrates.]
    </div>
  </div>
  <div class="quiz-feedback wrong-fb" id="feedbackWrong">
    <div class="fb-icon">[ERROR_ICON]</div>
    <div class="fb-text">
      <strong>[Gentle correction].</strong> [Explanation of the common mistake
      and redirect to the correct thinking.]
    </div>
  </div>
  <button class="quiz-next" id="quizNext" onclick="scrollToOutro()">Next Chapter [ARROW]</button>
</div>
```

### CSS (see DESIGN_SYSTEM.md for quiz-specific styles)

### JavaScript

```javascript
function answerQuiz(btn, correct) {
  document.querySelectorAll('.quiz-option').forEach(o => o.classList.add('answered'));
  if (correct) {
    btn.classList.add('correct');
    document.getElementById('feedbackCorrect').classList.add('show');
  } else {
    btn.classList.add('wrong');
    document.getElementById('feedbackWrong').classList.add('show');
    // Highlight correct answer — update the index!
    document.querySelectorAll('.quiz-option')[CORRECT_ANSWER_INDEX].classList.add('correct');
  }
  document.getElementById('quizNext').classList.add('show');
}
```

### Quiz Question Design Rules:
1. Always scenario-based, never trivia
2. Scenario should be something that actually happens at Cheil
3. Correct answer should demonstrate professional thinking/approach
4. Wrong answers should be plausible mistakes a non-expert would make:
   - A: The "act first, think later" mistake
   - C: The "shortcut" answer that seems reasonable
   - D: The "it doesn't matter" dismissal
5. Feedback should teach, not just say right/wrong

---

## Pattern 4: Process Pipeline (NEW)

**Best for:** Workflows, approval chains, production processes, campaign lifecycles

**Description:** Horizontal or vertical pipeline with stages. Each stage lights up as user scrolls. Clicking a stage reveals details.

### HTML Structure

```html
<div class="pipeline-visual reveal reveal-delay-2">
  <div class="pipeline-stage" data-detail="[Detail text for stage 1]">
    <div class="stage-icon">[EMOJI]</div>
    <div class="stage-label">[Stage Name]</div>
    <div class="stage-line"></div>
  </div>
  <div class="pipeline-stage" data-detail="[Detail text for stage 2]">
    <div class="stage-icon">[EMOJI]</div>
    <div class="stage-label">[Stage Name]</div>
    <div class="stage-line"></div>
  </div>
  <!-- Repeat for each stage -->
  <div class="pipeline-stage final" data-detail="[Detail text for final stage]">
    <div class="stage-icon">[EMOJI]</div>
    <div class="stage-label">[Stage Name]</div>
  </div>
  <div class="pipeline-detail" id="pipelineDetail">
    <p>Click a stage to learn more</p>
  </div>
</div>
```

### CSS

```css
.pipeline-visual {
  display: flex;
  align-items: center;
  gap: 0;
  max-width: 900px;
  width: 100%;
  flex-wrap: wrap;
  justify-content: center;
}

.pipeline-stage {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  position: relative;
  cursor: pointer;
  opacity: 0.35;
  transition: all 0.5s;
  padding: 16px 24px;
}
.pipeline-stage.lit {
  opacity: 1;
}
.pipeline-stage.active {
  opacity: 1;
}
.pipeline-stage.active .stage-icon {
  transform: scale(1.2);
  filter: drop-shadow(0 0 12px var(--cyan));
}

.stage-icon {
  width: 64px; height: 64px;
  border-radius: 50%;
  background: rgba(8,12,28,0.85);
  backdrop-filter: blur(10px);
  border: 2px solid rgba(0,229,255,0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 26px;
  transition: all 0.3s;
}
.pipeline-stage.lit .stage-icon {
  border-color: var(--cyan);
  box-shadow: 0 0 20px rgba(0,229,255,0.2);
}

.stage-label {
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  color: var(--muted);
  letter-spacing: 1px;
  text-transform: uppercase;
  text-align: center;
}
.pipeline-stage.lit .stage-label {
  color: var(--cyan);
}

.stage-line {
  position: absolute;
  right: -20px;
  top: 48px;
  width: 40px;
  height: 2px;
  background: rgba(0,229,255,0.15);
}
.pipeline-stage.lit .stage-line {
  background: var(--cyan);
  box-shadow: 0 0 8px rgba(0,229,255,0.3);
}

.pipeline-detail {
  width: 100%;
  margin-top: 24px;
  background: rgba(6,8,18,0.7);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(0,229,255,0.1);
  border-radius: 10px;
  padding: 20px 24px;
  font-family: 'Space Mono', monospace;
  font-size: 12px;
  color: var(--text);
  line-height: 1.8;
  min-height: 60px;
}
```

### JavaScript

```javascript
// Light up stages sequentially when section scrolls into view
function lightPipeline() {
  const stages = document.querySelectorAll('.pipeline-stage');
  stages.forEach((s, i) => setTimeout(() => s.classList.add('lit'), i * 300));
}

// Click to show details
document.querySelectorAll('.pipeline-stage').forEach(stage => {
  stage.addEventListener('click', function() {
    document.querySelectorAll('.pipeline-stage').forEach(s => s.classList.remove('active'));
    this.classList.add('active');
    document.getElementById('pipelineDetail').innerHTML = `<p>${this.dataset.detail}</p>`;
  });
});
```

---

## Pattern 5: Before/After Comparison (NEW)

**Best for:** Design review, editing, optimization, A/B testing results

**Description:** Two side-by-side panels showing "before" and "after" states. The divider can be dragged to reveal more of either side.

### HTML Structure

```html
<div class="comparison-wrapper reveal reveal-delay-2">
  <div class="comparison-container" id="comparison">
    <div class="comparison-before">
      <div class="comparison-label before-label">[BEFORE_LABEL]</div>
      <div class="comparison-content">
        <!-- Before content: could be text, a mock interface, etc. -->
      </div>
    </div>
    <div class="comparison-after">
      <div class="comparison-label after-label">[AFTER_LABEL]</div>
      <div class="comparison-content">
        <!-- After content -->
      </div>
    </div>
    <div class="comparison-divider" id="compDivider">
      <div class="divider-handle"></div>
    </div>
  </div>
</div>
```

### CSS

```css
.comparison-container {
  position: relative;
  width: 100%;
  max-width: 800px;
  height: 400px;
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(0,229,255,0.15);
  background: var(--bg2);
}

.comparison-before, .comparison-after {
  position: absolute;
  inset: 0;
  overflow: hidden;
}
.comparison-before {
  z-index: 1;
  clip-path: inset(0 50% 0 0); /* Clips to left half */
}
.comparison-after {
  z-index: 0;
}

.comparison-label {
  position: absolute;
  top: 16px;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  text-transform: uppercase;
  padding: 4px 10px;
  border-radius: 4px;
  z-index: 3;
}
.before-label {
  left: 16px;
  background: rgba(255,45,120,0.15);
  border: 1px solid rgba(255,45,120,0.3);
  color: var(--magenta);
}
.after-label {
  right: 16px;
  background: rgba(0,255,159,0.1);
  border: 1px solid rgba(0,255,159,0.3);
  color: var(--green);
}

.comparison-divider {
  position: absolute;
  top: 0; bottom: 0;
  left: 50%;
  width: 4px;
  background: var(--cyan);
  z-index: 5;
  cursor: ew-resize;
  box-shadow: 0 0 12px rgba(0,229,255,0.4);
}
.divider-handle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 32px; height: 32px;
  border-radius: 50%;
  background: var(--cyan);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 0 20px rgba(0,229,255,0.4);
}
.divider-handle::before {
  content: '\2194';
  color: #000;
  font-size: 14px;
  font-weight: bold;
}
```

### JavaScript

```javascript
const divider = document.getElementById('compDivider');
const container = document.getElementById('comparison');
const beforePanel = container.querySelector('.comparison-before');
let isDragging = false;

divider.addEventListener('mousedown', () => isDragging = true);
document.addEventListener('mouseup', () => isDragging = false);
document.addEventListener('mousemove', (e) => {
  if (!isDragging) return;
  const rect = container.getBoundingClientRect();
  let x = ((e.clientX - rect.left) / rect.width) * 100;
  x = Math.max(5, Math.min(95, x));
  divider.style.left = x + '%';
  beforePanel.style.clipPath = `inset(0 ${100 - x}% 0 0)`;
});
```

---

## Pattern 6: Budget/Resource Allocator (NEW)

**Best for:** Media planning, budget allocation, resource distribution, time management

**Description:** Set of sliders where user distributes a total (e.g., budget or hours) across categories. Visual feedback shows the distribution.

### HTML Structure

```html
<div class="allocator-wrapper reveal reveal-delay-2">
  <div class="allocator-header">
    <span class="allocator-total">Total: <strong id="totalRemaining">[TOTAL]</strong> [UNIT] remaining</span>
  </div>
  <div class="allocator-items">
    <div class="allocator-item" data-max="[MAX]">
      <div class="allocator-item-label">[EMOJI] [Category Name]</div>
      <input type="range" min="0" max="[MAX]" value="0" class="allocator-slider" data-category="[name]">
      <div class="allocator-value">0 [UNIT]</div>
      <div class="allocator-bar"><div class="allocator-fill"></div></div>
    </div>
    <!-- Repeat for each category -->
  </div>
  <div class="allocator-feedback" id="allocatorFeedback">
    Distribute the [TOTAL_DESCRIPTION] across categories
  </div>
</div>
```

### Key behavior:
- Sliders are linked: total cannot exceed the budget
- Visual bar fills proportionally
- Color changes: cyan when within budget, magenta when overallocated
- Feedback message changes based on distribution quality

---

## When to Use Which Pattern

| Pattern | Best For | Interactivity Level |
|---------|----------|-------------------|
| Orbital Diagram | Showing connections/sources | Medium (hover) |
| Error-Fix Table | QA, cleaning, debugging | High (click to fix) |
| Quiz | Knowledge testing | Medium (click to answer) |
| Process Pipeline | Workflows, stages | Medium (click + auto-animate) |
| Before/After | Comparisons, improvements | High (drag slider) |
| Resource Allocator | Budget, time, resources | High (multiple sliders) |
