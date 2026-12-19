<div align="center">

<img src="assets/profile_banner.png" alt="Fanwu-long · 3D Vision, World Models & ML Systems" width="100%"/>

<br/>

[![Live 3D Showcase](https://img.shields.io/badge/Live_3D_Showcase-Spatial--IMC-0ea5e9?style=for-the-badge)](https://fanwu-long.github.io/spatial-imc/)
[![RoboWorld WorldNav](https://img.shields.io/badge/Embodied_Nav-RoboWorld_WorldNav-f59e0b?style=for-the-badge)](https://fanwu-long.github.io/roboworld-worldnav/)
[![Kaggle Forensics](https://img.shields.io/badge/Showcase-Name_That_LLM-10b981?style=for-the-badge)](https://fanwu-long.github.io/name-that-llm/)
[![20 FPS Agent](https://img.shields.io/badge/Video_Demo-Spatial--GGA-6366f1?style=for-the-badge)](https://fanwu-long.github.io/spatial-gga/)

</div>

---

## Visual Showcase · Flagship Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Fanwu-long/spatial-imc">
        <img src="https://raw.githubusercontent.com/Fanwu-long/spatial-imc/main/docs/assets/ets_3d_turntable.gif" alt="Spatial-IMC 3D Reconstruction" width="100%"/>
      </a>
      <br/>
      <b><a href="https://github.com/Fanwu-long/spatial-imc">Spatial-IMC v3.7</a></b> · <a href="https://fanwu-long.github.io/spatial-imc/">Live 3D &amp; Video Portal ↗</a><br/>
      <sub>Multi-scene 3D reconstruction &amp; 3DGS ingest engine: Two-Pass Clean BA + <b>Depth Anything 3 (ICLR'26)</b> + <b>CGRSB</b> + Sim(3) submap fusion + Capture QA + FastAPI Binary <code>.PLY</code>/3DGS export. <b>13 datasets (1,945 imgs)</b>: <code>61.15</code> IMC25 (<code>+9.60</code>, <code>4.2×</code> faster), <code>-31%</code> VRAM, live CI.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Fanwu-long/roboworld-worldnav">
        <img src="https://raw.githubusercontent.com/Fanwu-long/roboworld-worldnav/main/docs/assets/worldnav_trajectory_demo.gif" alt="RoboWorld WorldNav SE(2) Trajectory Rollout" width="100%"/>
      </a>
      <br/>
      <b><a href="https://github.com/Fanwu-long/roboworld-worldnav">RoboWorld · WorldNav v2.0 (NeurIPS'26)</a></b> · <a href="https://fanwu-long.github.io/roboworld-worldnav/">Video Showcase ↗</a><br/>
      <sub>SE(2) forward/inverse kinematics &amp; embodied navigation across <b>15,306 episodes</b>: CodaBench <code>3.49 → 45.220</code> (<code>val_unseen = 59.475</code>), split-horizon discovery (<code>+15.18</code>), and serializable <code>VisionLengthRegressor</code> (<code>r = 0.30</code> vs text <code>0.00</code>).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Fanwu-long/name-that-llm">
        <img src="https://raw.githubusercontent.com/Fanwu-long/name-that-llm/main/docs/assets/forensics_case_study.png" alt="Name That LLM Case Study" width="100%"/>
      </a>
      <br/>
      <b><a href="https://github.com/Fanwu-long/name-that-llm">Name That LLM v2.0</a></b> · <a href="https://fanwu-long.github.io/name-that-llm/">Decision Portal ↗</a><br/>
      <sub>18-class LLM authorship forensics &amp; FastAPI auditing service: multi-backbone log-likelihoods (<code>Qwen3.8-27B</code>), Sinkhorn optimal transport, Hungarian injective matching, and zero-GPU 22-D/200k <code>OrthogonalStylometryClassifier</code> (<code>+0.0117</code> Gemini-4).</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Fanwu-long/spatial-gga">
        <img src="https://raw.githubusercontent.com/Fanwu-long/spatial-gga/main/docs/assets/gga_live_gameplay.gif" alt="Spatial-GGA Live 20 FPS Gameplay" width="100%"/>
      </a>
      <br/>
      <b><a href="https://github.com/Fanwu-long/spatial-gga">Spatial-GGA</a></b> · <a href="https://fanwu-long.github.io/spatial-gga/">20 FPS Video Portal ↗</a><br/>
      <sub>Non-blocking 20 FPS browser game agent &amp; deterministic offline simulator harness: <b><code>0.048 ms</code> P95 step latency</b> (<code>&gt;4,000×</code> margin under 200 ms budget), 736–827 turns/s, automatic reset and stall recovery.</sub>
    </td>
  </tr>
</table>

---

## All Public Engineering & Research Repositories

| Repository | Domain | Highlights | Live Link |
|---|---|---|---|
| [**`spatial-imc`**](https://github.com/Fanwu-long/spatial-imc) | 3D Reconstruction · 3DGS Ingest | `v3.7.0`: Two-Pass Clean BA + `DA3 (ICLR'26)` + `CGRSB` + Sim(3) fusion + Capture QA + FastAPI Binary `.PLY`/3DGS (`60` tests, Live CI, `6/6` Spec Gate) | [3D & Video Showcase](https://fanwu-long.github.io/spatial-imc/) |
| [**`roboworld-worldnav`**](https://github.com/Fanwu-long/roboworld-worldnav) | Embodied Navigation · World Models | `v2.0.0`: NeurIPS 2026 RoboPAD WorldNav — SE(2) forward/inverse kinematics + `VisionLengthRegressor` (`45.220` CodaBench, `15,306` eps, `17` tests, `5/5` Spec Gate) | [Trajectory Video Demo](https://fanwu-long.github.io/roboworld-worldnav/) |
| [**`name-that-llm`**](https://github.com/Fanwu-long/name-that-llm) | LLM Forensics · Optimal Transport | `v2.0.0`: Multi-backbone likelihoods + Sinkhorn + Hungarian matching + zero-GPU 22-D/200k `OrthogonalStylometryClassifier` & FastAPI (`31` tests, `5/5` Spec Gate) | [Decision Showcase](https://fanwu-long.github.io/name-that-llm/) |
| [**`spatial-gga`**](https://github.com/Fanwu-long/spatial-gga) | Real-Time Agents · Systems | 20 FPS vision-to-action control + offline protocol twin & Kaggle packager (`15` tests) | [20 FPS Video Demo](https://fanwu-long.github.io/spatial-gga/) |
| [**`airline-satisfaction`**](https://github.com/Fanwu-long/airline-satisfaction) | Calibration · Tabular ML | **ReviewFlow**: score calibration, conformal prediction & missingness under fixed review budgets (CI-verified) | [Study Index](https://github.com/Fanwu-long/airline-satisfaction/blob/main/docs/INDEX.md) |
| [**`EECS498`**](https://github.com/Fanwu-long/EECS498) | Computer Vision · Foundations | From-scratch PyTorch implementations (CNN, BN/Dropout, FCOS, Faster R-CNN, Transformers/ViT) | — |

---

## Engineering Focus & Stack

- **Data Science @ USTC (University of Science and Technology of China)** — 3D Vision, World Models, Novel View Synthesis, and ML Systems.
- **Core Stack:** `Python` · `PyTorch` · `CUDA` · `COLMAP` · `Depth Anything 3` · `LightGlue` · `DINOv2` · `FastAPI` · `Docker` · `scikit-learn` · `CatBoost`
