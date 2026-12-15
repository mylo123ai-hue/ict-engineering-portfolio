![ICT Engineering Portfolio banner](docs/readme-showcase/banner.svg)

# ICT Engineering Portfolio

## Project at a glance

Five synthetic case types share a decision and evidence loop. All scenarios are synthetic; the charts use recorded README evidence, not a new test run.

### Existing visual evidence

[![Portfolio desktop](docs/screenshots/final-cycle/homepage-desktop.jpg)](docs/screenshots/final-cycle/homepage-desktop.jpg)

[![Rollback workflow](docs/screenshots/final-cycle/maintenance-rollback.jpg)](docs/screenshots/final-cycle/maintenance-rollback.jpg)


### Five engineering case studies

![Five engineering case studies: INFRASTRUCTURE: Diagnose and verify service recovery; SECURITY: Prioritize findings and remediation; HELPDESK: Capture impact and resolve tickets; NETWORK: Isolate the fault boundary; CHANGE CONTROL: Validate changes and verify rollback](docs/readme-showcase/feature-story.svg)

Existing README, The applications. All cases are synthetic.

<details>
<summary>Recovery is a separate check — illustrated detail</summary>

![Recovery is a separate check: VALIDATION FAILS: Execute rollback; VERIFY RECOVERY: Compare with pre-change baseline; CLOSE CHANGE: Only after separate recovery check](docs/readme-showcase/technical-view.svg)

Source: synthetic ERP patch case, existing README.

</details>

![ICT ENGINEERING conceptual workflow: Signal or request → Investigate → Choose action → Verify outcome](docs/readme-showcase/workflow.svg)

<details>
<summary>Text and Mermaid workflow</summary>

```mermaid
flowchart TD
  A["Signal or request"]
  B["Investigate"]
  C["Choose action"]
  D["Verify outcome"]
  A --> B
  B --> C
  C --> D
```

</details>



### Recorded verification

![Recorded test suite breakdown: 27 Node and 73 Python tests](docs/readme-showcase/evidence.svg)

| Suite | Tests |
|---|---:|
| Node | 27 |
| Python | 73 |

Existing README, Verification evidence. Historical reported counts.

---


## One sentence to five working ICT demos

I started with a one-sentence brief: build something an ICT engineering hiring manager would find impressive. I chose the direction and scope; my AI workflow turned that brief into five interactive demos covering infrastructure health, security triage, helpdesk, network fault isolation, and change control.

I built this portfolio to show how I use OpenClaw Lab and AI tools to take a small brief through to working software with evidence. The recorded build used Prompt Perfect to structure the brief, Designer to propose options, Luna 6 High for the initial implementation, and Codex Cloud for the final refinement. I directed the project; AI implemented the code.

**Start here: [Failed ERP patch and verified rollback](docs/case-studies.md#5--change-control--erp-security-patch).** In this synthetic case, a failed validation triggers rollback. The change stays open until a separate check confirms recovery against the pre-change baseline. See the [verification record](docs/verification.md) for test results and limitations.

[Open the public browser demo](https://mylo123ai-hue.github.io/ict-engineering-portfolio/) · [See the workflow screenshots](docs/screenshots.md)

**Vanilla JavaScript · Python standard library · SQLite · five applications · synthetic scenarios only**

[![Portfolio homepage in a local Chromium session](docs/screenshots/homepage-desktop.jpg)](docs/screenshots/homepage-desktop.jpg)

## The applications

Each lab follows a realistic decision path: interpret a signal or request, gather evidence, select an action, and record the result. The data and outcomes are synthetic; no lab connects to live systems.

| Application | What it demonstrates |
| --- | --- |
| **Infrastructure Health Monitor** | Correlate service and host signals, record a cause and action, then verify recovery. |
| **Security Findings Dashboard** | Prioritize by exposure and impact, assign an owner, and close with remediation evidence. |
| **IT Helpdesk Ticket System** | Capture impact, assign a ticket, track first response, and enforce lifecycle and resolution evidence. |
| **Network Fault Isolation Tool** | Test client, gateway, DNS, and upstream boundaries; hand findings to the service desk. |
| **Maintenance Approval & Rollback** | Gate approval on readiness, confirm the window, validate the change, and record recovery when checks fail. |

## Screenshots

These are optimized captures from the running application in headless Chromium, using the local Python API and synthetic SQLite casebook. They show the application itself, including two workflow outcomes. Select any image to inspect its full-resolution capture.

### Application views

| Infrastructure health | Security findings |
| --- | --- |
| [![Infrastructure Health Monitor](docs/screenshots/health-desktop.jpg)](docs/screenshots/health-desktop.jpg) | [![Security Findings Dashboard](docs/screenshots/security-desktop.jpg)](docs/screenshots/security-desktop.jpg) |

| IT helpdesk | Network fault isolation |
| --- | --- |
| [![IT Helpdesk Ticket System](docs/screenshots/helpdesk-desktop.jpg)](docs/screenshots/helpdesk-desktop.jpg) | [![Network Fault Isolation Tool](docs/screenshots/network-desktop.jpg)](docs/screenshots/network-desktop.jpg) |

| Maintenance approval and rollback | Mobile homepage |
| --- | --- |
| [![Maintenance Approval and Rollback](docs/screenshots/maintenance-desktop.jpg)](docs/screenshots/maintenance-desktop.jpg) | [![Portfolio homepage at a mobile viewport](docs/screenshots/homepage-mobile.jpg)](docs/screenshots/homepage-mobile.jpg) |

### Mobile application view

[![Network fault isolation form at a 390-pixel phone viewport](docs/screenshots/network-mobile.jpg)](docs/screenshots/network-mobile.jpg)

### Workflow evidence

| Multi-site packet-loss diagnosis | Change failure and recorded rollback |
| --- | --- |
| [![Synthetic network fault isolation result](docs/screenshots/network-isolation-result.jpg)](docs/screenshots/network-isolation-result.jpg) | [![Synthetic maintenance rollback workflow](docs/screenshots/maintenance-rollback.jpg)](docs/screenshots/maintenance-rollback.jpg) |

The network result compares client, gateway, and upstream loss, then proposes a test at the fault boundary. The change record keeps rollback execution open until a separate service check passes against the pre-change baseline.

All names, requests, hosts, alerts, findings, metrics, timestamps, and outcomes shown in these images are fictional.

## Engineering approach

The project keeps a small, inspectable architecture and places validation at both the browser and API boundaries.

```mermaid
flowchart LR
  Browser[Vanilla JavaScript app] -->|same-origin JSON and revision| API[Python standard-library API]
  Browser -->|offline recovery copy| Cache[Browser local storage]
  API -->|validated snapshot and history| DB[(SQLite casebook)]
  DB -->|verified consistent copy| Backup[SQLite backup]
```

- Domain transitions and synthetic fixtures live in `src/model.js`; `src/app.js` renders the workflows and synchronizes state; `src/styles.css` supplies the responsive interface.
- The Python server validates casebook shape and workflow gates, compares revisions before writes, and commits the snapshot and bounded revision history atomically.
- Stale edits return `409 Conflict`. The browser keeps an unsynced recovery copy and offers deliberate retry, download, or server-copy actions.
- Revision history can be inspected and restored through the local API. The backup utility verifies integrity and history consistency before atomically creating a new backup without overwriting an existing file.
- Keyboard navigation, labeled controls, focus-managed dialogs, reduced-motion support, and narrow-screen layouts are included. Browser checks found no horizontal overflow across the six routes at 320, 390, 768, and 1440 pixels; this is not a formal accessibility audit.

The SQLite file is outside the repository by default. The server binds to `127.0.0.1` and has no authentication. Keep it local or use a private SSH tunnel; it is not a public service. Scenarios are rule-based examples, not monitoring, security scanning, or network probes.

## Architecture and local run

Requires Python 3.10+ and Node.js 20+ for the test commands. There are no application dependencies to install.

```sh
npm test
npm run check
npm start
```

Open <http://127.0.0.1:4173>. Direct routes are `#health`, `#security`, `#helpdesk`, `#network`, and `#maintenance`. Set `ICT_PORTFOLIO_DB` to select a different SQLite file.

See [case studies](docs/case-studies.md) for the decisions modeled in each lab, the [screenshot gallery](docs/screenshots.md) for individual captures, and the [verification record](docs/verification.md) for checks and limitations.

## Verification evidence

The integrated build passes:

- `npm test`: 27 Node model and accessibility tests, plus 73 Python API/preview tests.
- `npm run check`: syntax checks for both JavaScript modules.
- `node --test --experimental-test-coverage`: 100% model line coverage and 90.21% branch coverage.
- Chromium verified all six routes at 320, 390, 768, and 1440 px, with no overflow, unnamed visible buttons, page errors, or failed requests; a network isolation action also persisted to the temporary SQLite casebook. Earlier workflow, restore, conflict, and backup checks are recorded in [verification evidence](docs/verification.md).

The test suite uses built-in Node.js and Python libraries. Browser automation used the environment-provided Playwright and Chromium; neither was added as an application dependency.

## Project timeline and attribution

| Stage | Time | Work and attribution |
| --- | --- | --- |
| Prompt and selection | Not recorded | Prompt Perfect structured the request; Designer presented options using the configured engineering principles; the owner selected this portfolio. |
| Original implementation | Separate from the improvement budget | Luna 6 High implemented the original project. |
| Frontend refinement | 3 hours | First completed improvement cycle, directed by the owner. |
| Backend engineering | 3 hours | Second completed improvement cycle, directed by the owner. |
| Final engineering refinement | 3 h 59 min 55 sec recorded | Codex Cloud completed the final cycle on `final-four-hour-cycle`; its separately developed polish branch was reconciled into the integrated result. |

The three improvement cycles total 9 h 59 min 55 sec of recorded work (approximately 10 hours): 3 hours of frontend refinement, 3 hours of backend engineering, and 3 h 59 min 55 sec of final refinement. The original build and subsequent branch integration are separate from that total.

```mermaid
flowchart LR
  Prompt[Owner's project prompt] --> Perfect[Prompt Perfect structures the request]
  Perfect --> Designer[Designer applies configured principles and presents options]
  Designer --> Choice[Owner selects the ICT Engineering Portfolio]
  Choice --> Luna[Luna 6 High implements the original project and first two improvement cycles]
  Luna --> Codex[Codex Cloud completes the final engineering refinement]
```

The owner set the direction and selected the project. The named AI systems implemented the code attributed to their stages.

## Limits

This repository and its GitHub Pages browser demo are public. The public demo is a static preview using browser-local state; it does not run the Python API or SQLite backend. To try the backend and its revision and backup features, run the project locally as described above. The local server is unauthenticated and should not be exposed publicly.

All operational scenarios and test records are synthetic. This is a portfolio demonstration, not an operational control plane. It does not connect to live infrastructure, send real notifications, or provide cloud persistence.
