# Open Robot Hardware Specifications & Sourcing Index (2026)

[![Official Website](https://img.shields.io/badge/Website-tourobotics.com-0A66C2?style=flat-square)](https://tourobotics.com/)
[![Multilingual](https://img.shields.io/badge/Languages-EN%20%7C%20ES%20%7C%20ZH-1E293B?style=flat-square)](https://tourobotics.com/robots.html)
[![Catalog](https://img.shields.io/badge/Catalog-34%20Verified%20Models-16A34A?style=flat-square)](https://tourobotics.com/llms.txt)
[![Guides](https://img.shields.io/badge/Technical%20Guides-36%20EN%20%2F%20108%20Total-7C3AED?style=flat-square)](https://tourobotics.com/resources.html)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-F59E0B?style=flat-square)](./LICENSE)

Maintained by **[TOU Robotics](https://tourobotics.com/)** — a multi-brand B2B robotics & component sourcing partner covering **34 verified models across 19 brands**, supporting university labs, embodied AI teams, system integrators, and global commercial deployments.

> **Specification Policy:** Every figure below is aligned with verified OEM documentation and retains its configuration or test condition where published. Availability, SDK access, compliance documentation (e.g., UN 38.3 / CE), pricing, and lead times are confirmed per project via [configuration-specific RFQ](https://tourobotics.com/rfq.html).

---

## 1. Humanoid Robots (10 Models)

| Model | Default Config | Key Verified Specifications | Official Page |
| :--- | :--- | :--- | :--- |
| **Unitree H2** | H2 | 31 body DoF; ≈ 70 kg (incl. battery); full-size 1.82 m frame | [Specs & RFQ →](https://tourobotics.com/robot-unitree-h2.html) |
| **Unitree G1** | G1 | 23 DoF; 90 Nm max knee torque; ~2 kg arm payload; ~2 h runtime | [Specs & RFQ →](https://tourobotics.com/robot-unitree-g1.html) |
| **Unitree R1** | R1 AIR | 20 DoF; ~27 kg (incl. battery); monocular camera; ~1 h runtime | [Specs & RFQ →](https://tourobotics.com/robot-unitree-r1.html) |
| **EngineAI PM01** | 2026 Education | 24 DoF; 164 Nm max joint torque (2026 spec table); 44.0 kg (incl. battery); ~2 h runtime | [Specs & RFQ →](https://tourobotics.com/robot-engineai-pm01.html) |
| **Booster Robotics T1** | Basic | 23 actuated DoF; 1.18 m height; ~30 kg; NVIDIA Jetson AGX Orin | [Specs & RFQ →](https://tourobotics.com/robot-booster-t1.html) |
| **Booster Robotics K1** | Geek | 22 DoF; ARM 48 TOPS (dense); 2 Ah battery; 20 min walking at 1.1 m/s | [Specs & RFQ →](https://tourobotics.com/robot-booster-k1.html) |
| **AGIBOT X2 / X2 EDU** | X2 EDU | 29 actuated DoF (EDU); ≈ 33 kg; ≈ 421 Wh battery; ≈ 2 h continuous walking (0.5 m/s); RK3588 motion board (external host required) | [Specs & RFQ →](https://tourobotics.com/robot-agibot-x2-edu.html) |
| **QYRO Q1** | Q1 | 22 DoF; ≈ 16 kg (incl. battery); compact personal & STEM humanoid | [Specs & RFQ →](https://tourobotics.com/robot-qyro-q1.html) |
| **QYRO T1** | T1 | Transformable wheeled humanoid / quadruped; ≤ 3 kg payload; 3 m/s max quadruped speed; ≈ 16.3 kg | [Specs & RFQ →](https://tourobotics.com/robot-qyro-t1.html) |
| **Noetix Bumi** | Bumi | 21 DoF; ≈ 17 kg (incl. battery); lightweight educational humanoid | [Specs & RFQ →](https://tourobotics.com/robot-noetix-bumi.html) |

---

## 2. Quadruped & Wheeled-Legged Robots (9 Models)

| Model | Default Config | Key Verified Specifications | Official Page |
| :--- | :--- | :--- | :--- |
| **Unitree Go2** | Go2 Air | 0–2.5 m/s; ~7 kg nominal (~10 kg max) payload; 8000 mAh; 1–2 h runtime | [Specs & RFQ →](https://tourobotics.com/robot-unitree-go2.html) |
| **Unitree Go2-W** | Go2-W Base | Wheeled-legged; ≈ 8 kg (~12 kg max) payload; 0–2.5 m/s; 1.5–3 h runtime | [Specs & RFQ →](https://tourobotics.com/robot-unitree-go2-w.html) |
| **Unitree A2 / A2-W** | A2 | ≈ 25 kg walking load; > 3 h runtime at 25 kg; ≈ 20 km unloaded range; 1 LiDAR | [Specs & RFQ →](https://tourobotics.com/robot-unitree-a2.html) |
| **Unitree B2 / B2-W** | B2 | > 40 kg walking load (≥ 120 kg standing); ≈ 60 kg (incl. battery); legged/wheeled | [Specs & RFQ →](https://tourobotics.com/robot-unitree-b2.html) |
| **DEEP Robotics Lite3** | Trial | 5 kg continuous payload; 12 kg (incl. battery); 2.5 m/s operating speed; 1.5–2 h no-load | [Specs & RFQ →](https://tourobotics.com/robot-deep-robotics-lite3.html) |
| **DEEP Robotics X30** | X30 | 20 kg continuous payload; ≈ 2.5 h loaded runtime; IP67; 72 V power output | [Specs & RFQ →](https://tourobotics.com/robot-deep-robotics-x30.html) |
| **Oneway Robot Anbot-G3** | Autonomous Nav | 1.6 m/s nav speed; IP54 standard; 20 kg (incl. battery); 40 min lab runtime | [Specs & RFQ →](https://tourobotics.com/robot-oneway-anbot-g3.html) |
| **Vbot Superdog** | Superdog | ≈ 16 kg; 594 Wh battery; ≈ 3–5 h runtime (in motion, varies with use) | [Specs & RFQ →](https://tourobotics.com/robot-vbot-superdog.html) |
| **Petoi Bittle X V2** | V2 Lite Servos | Open-source ESP32 STEM robot dog (BiBoard V1); 9 servo joints; ~1 h playtime; C++/Python/Coding Blocks | [Specs & RFQ →](https://tourobotics.com/robot-petoi-bittle-x-v2.html) |

---

## 3. 6-Axis Desktop & Collaborative Robotic Arms (5 Models)

| Model | Default Config | Payload | Reach | Repeatability | Official Page |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Elephant Robotics myCobot 280** | M5Stack 2023 | 250 g | 280 mm | Desktop STEM (ESP32) | [Specs & RFQ →](https://tourobotics.com/robot-mycobot-280.html) |
| **UFACTORY Lite 6** | Lite 6 | 600 g | 440 mm | ±0.5 mm | [Specs & RFQ →](https://tourobotics.com/robot-ufactory-lite-6.html) |
| **DOBOT Magician E6** | Magician E6 | 750 g | 450 mm | ±0.1 mm | [Specs & RFQ →](https://tourobotics.com/robot-dobot-magician-e6.html) |
| **RealMan RM65** | Standard | 5 kg | 610 mm | ±0.05 mm | [Specs & RFQ →](https://tourobotics.com/robot-realman-rm65.html) |
| **UFACTORY xArm 6** | AC Controller | 5 kg | 700 mm | ±0.1 mm | [Specs & RFQ →](https://tourobotics.com/robot-ufactory-xarm-6.html) |

---

## 4. Autonomous Mobile Platforms (ROS / ROS 2) (2 Models)

| Model | Default Config | Key Verified Specifications | Official Page |
| :--- | :--- | :--- | :--- |
| **AgileX Robotics LIMO PRO** | Orin Nano | 4 kg payload (official manual); 1 m/s max; 2.5 h working / 4 h standby; Jetson Orin Nano | [Specs & RFQ →](https://tourobotics.com/robot-agilex-limo-pro.html) |
| **AgileX SCOUT MINI** | Off-Road Current | 10 kg payload; 1.5 m/s max speed; 23 kg weight; 115 mm ground clearance | [Specs & RFQ →](https://tourobotics.com/robot-agilex-scout-mini.html) |

---

## 5. Commercial Service & Consumer Companion Robots (6 Models)

| Model | Category | Key Verified Specifications | Official Page |
| :--- | :--- | :--- | :--- |
| **OrionStar Lucki / Lucki Pro** | Commercial Service | 10 kg/tray (≤ 40 kg total); 10–14 h working time; 10.1" display | [Specs & RFQ →](https://tourobotics.com/robot-orionstar-lucki.html) |
| **OrionStar DeliveryBot Pro** | Commercial Service | 138 L capacity; 40 kg total (20 kg/compartment); 12 h typical cruising | [Specs & RFQ →](https://tourobotics.com/robot-orionstar-deliverybot-pro.html) |
| **OrionStar Carry** | Commercial Service | 100 kg reference load (up to 150 kg on D150); 1.0 m/s; 48 kg (Carry 1); up to 9–12 h | [Specs & RFQ →](https://tourobotics.com/robot-orionstar-carry.html) |
| **KEYi Loona Petbot** | Consumer / Home | 1350 mAh (11.1 V); ~2 h continuous play claim; 2.42 lb; 2.4" LCD | [Specs & RFQ →](https://tourobotics.com/robot-keyi-loona-petbot.html) |
| **Enabot EBO Air 2 Plus** | Consumer / Home | 3K camera (2880 × 1620, 137°); 5000 mAh; 9–10 h standby / up to 4 h moving | [Specs & RFQ →](https://tourobotics.com/robot-enabot-ebo-air-2-plus.html) |
| **Enabot EBO Mini** | Consumer / Home | 2K camera (2304 × 1296, 137°); 2450 mAh; 4–7 h usage; 290 ± 10 g; auto-docking | [Specs & RFQ →](https://tourobotics.com/robot-enabot-ebo-mini.html) |

---

## 6. Core Components & Accessories (2 Models)

| Component | Default Config | Key Verified Specifications | Official Page |
| :--- | :--- | :--- | :--- |
| **BrainCo Revo 2** | Revo 2 Basic | Bionic dexterous hand; 11 DoF (6 active joints); ≥ 50 N grip force; RS485 / CAN FD | [Specs & RFQ →](https://tourobotics.com/robot-brainco-revo-2.html) |
| **Unitree Go2 Battery Pack** | Standard | 8,000 mAh standard / optional 15,000 mAh long-endurance pack; UN 38.3 export support | [Specs & RFQ →](https://tourobotics.com/robot-unitree-go2-battery.html) |

---

## Machine-Readable Dataset (CSV & JSON)

For researchers, embodied AI teams, and procurement scripts, all **34 verified models** (including EN / ES / ZH canonical page URLs) are published in structured formats:

- **CSV:** [`data/robots-2026.csv`](./data/robots-2026.csv)
- **JSON:** [`data/robots-2026.json`](./data/robots-2026.json)
- **LLM Index:** [tourobotics.com/llms.txt](https://tourobotics.com/llms.txt)

```python
import pandas as pd

df = pd.read_csv(
    "https://raw.githubusercontent.com/tourobotics/robot-hardware-specs/main/data/robots-2026.csv"
)
print(df[["model", "brand", "category", "default_config"]].head())
```

---

## Featured Technical Buying Guides & Comparisons (36 EN Guides / 108 Trilingual Pages)

- **Humanoids:** [How to Choose a Humanoid Robot for Labs & Demos](https://tourobotics.com/journal/how-to-choose-humanoid-robot/) · [Unitree Full Lineup Guide (8 SKUs)](https://tourobotics.com/journal/unitree-robots-lineup-buyers-guide/) · [AGIBOT X2 EDU Buyer's Guide](https://tourobotics.com/journal/agibot-x2-edu-buyers-guide/) · [Booster Robotics T1 vs. AGIBOT X2 EDU](https://tourobotics.com/journal/booster-t1-vs-agibot-x2-edu/) · [Unitree G1 vs. Unitree R1](https://tourobotics.com/journal/unitree-g1-vs-unitree-r1/) · [EngineAI PM01 vs. Booster K1](https://tourobotics.com/journal/engineai-pm01-vs-booster-k1/)
- **Quadrupeds:** [Industrial & Research Quadruped Buyer's Guide (5 Platforms)](https://tourobotics.com/journal/industrial-research-quadruped-robots-guide/) · [Unitree Go2 Editions Guide](https://tourobotics.com/journal/unitree-go2-editions-buyers-guide/) · [Unitree Go2 vs. Go2-W](https://tourobotics.com/journal/unitree-go2-vs-go2-w/) · [Unitree A2 vs. DEEP Robotics X30](https://tourobotics.com/journal/unitree-a2-vs-deep-robotics-x30/) · [DEEP Robotics Lite3 Motion SDK Guide](https://tourobotics.com/journal/deep-robotics-lite3-sdk-peripheral-guide/)
- **6-Axis Robotic Arms:** [6-Axis Robotic Arms Buyer's Guide (5 Models)](https://tourobotics.com/journal/6-axis-robotic-arms-buying-guide/) · [UFACTORY xArm 6 vs. RealMan RM65](https://tourobotics.com/journal/ufactory-xarm-6-vs-realman-rm65/) · [UFACTORY Lite 6 vs. xArm 6](https://tourobotics.com/journal/ufactory-lite-6-vs-xarm-6-comparison/) · [DOBOT Magician E6 vs. UFACTORY Lite 6](https://tourobotics.com/journal/dobot-magician-e6-vs-ufactory-lite-6/) · [myCobot 280 Controller Guide](https://tourobotics.com/journal/mycobot-280-controller-guide/)
- **Consumer & STEM Education:** [Consumer & STEM Robots Sourcing Guide](https://tourobotics.com/journal/consumer-stem-robots-sourcing-guide/) · [Petoi Bittle X V2 Buyer's Guide](https://tourobotics.com/journal/petoi-bittle-x-v2-buyers-guide/) · [Petoi Bittle X V2 vs. Enabot EBO Mini](https://tourobotics.com/journal/petoi-bittle-x-v2-vs-enabot-ebo-mini/)
- **Compute, Labs & Global Export:** [Onboard AI Compute: Jetson Orin vs. RDK X5](https://tourobotics.com/journal/robot-onboard-ai-compute-jetson-orin-guide/) · [Multi-Robot University Lab Buying Guide](https://tourobotics.com/journal/university-multi-robot-lab-buying-guide/) · [International Robot Sourcing & RFQ Checklist](https://tourobotics.com/journal/international-robot-sourcing-rfq-checklist/) · [China Robot Export, UN 38.3 Battery Shipping & Customs Guide](https://tourobotics.com/journal/china-robot-export-un383-battery-customs-guide/)

---

## License & Citation

This specification index and dataset are released under **[CC BY 4.0](./LICENSE)**. If you reference this dataset in benchmarks, lab documentation, or procurement comparisons, please credit **TOU Robotics** (`https://tourobotics.com/`).

## Official Channels & Machine-Readable Index

- **Full Catalog (EN / ES / ZH):** [tourobotics.com/robots.html](https://tourobotics.com/robots.html) · [Español](https://tourobotics.com/es/robots.html) · [简体中文](https://tourobotics.com/zh/robots.html)
- **LLM-Friendly Spec Index:** [tourobotics.com/llms.txt](https://tourobotics.com/llms.txt)
- **Request a Project Quote:** [tourobotics.com/rfq.html](https://tourobotics.com/rfq.html) · `sales@tourobotics.com`
- **Social:** [YouTube `@TOURobotics`](https://www.youtube.com/@TOURobotics) · [X `@TOURObotics`](https://x.com/TOURObotics) · [TikTok `@tourobotics`](https://www.tiktok.com/@tourobotics)
