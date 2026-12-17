# Marussa Metocharaki

**Independent Researcher in Deterministic Supervisory Robotics & Robot Ethics · Greece**

[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--4100--9881-green)](https://orcid.org/0009-0009-4100-9881)
[![Zenodo](https://zenodo.org/badge/DOI/10.5281/zenodo.25065123.svg)](https://doi.org/10.5281/zenodo.25065123)
[![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-brightgreen)](https://index.ros.org/p/qerra_core/#jazzy)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

I design and maintain **QERRA-v2 Classical** (`qerra_core`): an open-source, deterministic supervisory velocity gate and assistive reflex companion for autonomous mobile robots (AMRs) in ROS 2 Jazzy.

---

### Engineering Principle: Simplex Runtime Assurance

For people to safely and comfortably share spaces with 70–100 kg mobile robots, safety cannot rely on statistical hope that an AI model or navigation planner will never lag, hallucinate, or drop a thread.

I build software that enforces strict **authority separation (Doer-Checker)** at the motor controller boundary:
* **Upstream Planners Propose:** Navigation stacks (Nav2, behavior trees, neural networks) optimize for paths and missions. In safety architecture, they operate outside the physical safety boundary as unverified proposal sources.
* **The Supervisory Gate Decides:** An independent, pure-function referee holding exclusive write authority over `/cmd_vel_safe`. It evaluates physical stopping limits and timing invariants before commands reach the wheels. If an invariant is violated, the default is an immediate fail-closed stop.

---

### Core Architecture

* **Layer 1A — Supervisory Gate (`gate/` v0.6 | Apache-2.0):** Pure Python standard-library integer state machine. Enforces dynamic stopping envelopes ($d_{stop} = \lceil v_{ref}^2 / (2a_{design}) \rceil + \lceil v_{ref} \cdot t_{react} \rceil + margin$ with $v_{ref} = \max(v_{cmd}, v_{meas})$), 150 ms proposer freshness watchdogs, 10-point LaserScan metadata validation, and fail-closed latched recovery with operator reset. Logs every 32 ms tick to a rolling SHA-256 flight recorder with offline bit-for-bit replay audit capabilities (`verify_log.py`).
* **Layer 1B — Assistive Safety Reflex (QERRA-HSR v0.1 | Apache-2.0):** Informative reference to ISO 13482 for mobile personal care robots. Evaluates distress telemetry, human isolation, and environmental proximity to clamp motor commands in a single 32 ms tick, with stream monitoring (sequence order & frozen perception frame detection) and Property HSR-5 human-in-the-loop recovery directives.
* **ROS 2 Integration (`qerra_gate_node` v0.4.0):** Deployed on ROS 2 Jazzy with Pattern B topic interception, `Twist` / `TwistStamped` support, and `/odom` freshness watchdogs.
* **Advisory Deliberation Research (Layers 2 & 3 | Apache-2.0):** High-level task screening (SEMEV-12 moral filter & QERRA-THRIVE social etiquette ranker) that evaluates instructions at the mission planning level. **These layers have zero motor actuator authority.**

---

### Verified Testing & Falsification Baseline

* **Host & Container CI:** Over 360 host unit and invariant property tests (>117,000 state transitions), plus 94 integration tests in official `ros:jazzy` GitHub Actions containers.
* **Demo 11 Falsification Suite (ROS 2 Jazzy):** Evaluated against a mock differential-drive controller across 49 trials:
  * **S1 (Process Termination):** 20/20 PASS — controller timeout stopped wheels within 0.22–0.24 s after Gate `SIGKILL`.
  * **S2 (Process Freeze):** 5-second `SIGSTOP`/`SIGCONT` — 0 command leaks after resume (documented 3/15 diagnostic state frame leak on `/gate/state`).
  * **S3 (Deceleration Sweep):** 12/12 complete — verified envelope boundaries across configured decelerations from 0.50 to 0.05 m/s².
  * **Raw Evidence Archive:** Publicly published with SHA-256 flight logs and traces (`results/demo11_evidence_bundle.zip`).
* **Simulation Testbed:** Webots R2025a physics simulation on a PAL Robotics TIAGo base across Demos 1–10 (obstacle stops, fault injection, acute distress reflexes, frozen-frame stream recovery).

---

### Open Source Licensing

The entire project is licensed under the permissive **[Apache License 2.0](https://opensource.org/licenses/Apache-2.0)** for academic, research, and commercial robotics adoption.

*QERRA is an experimental research and middleware reference. It is not a certified safety system and does not replace certified hardware emergency stops, safety PLCs, or certified safety laser scanners.*

---

### Contact & Links

* **Repository:** [github.com/marunigno-ship-it/QERRA-v2-classical](https://github.com/marunigno-ship-it/QERRA-v2-classical)
* **ROS 2 Package Index:** [index.ros.org/p/qerra_core/#jazzy](https://index.ros.org/p/qerra_core/#jazzy)
* **Permanent DOI:** [10.5281/zenodo.25065123](https://doi.org/10.5281/zenodo.25065123)
* **Email:** marunigno@gmail.com
