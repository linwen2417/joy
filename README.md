# JoyOS-Lite
JoyOS-Lite is a cloud-assisted, modular AI runtime for ultra resource-constrained MCUs like ESP8266, featuring binary command execution, board-aware configuration, skill-based expansion, OTA evolution, and safety-first verification for connected embedded devices.
> Not an AI toy for a small circle of hackers. A path to bring AI into real appliances, real factories, and ordinary homes.

## Why This Project Exists

In the last few years, projects like MimiClaw and NanoClaw have shown that small devices can connect to large models and behave like agents. That is exciting, and it matters. But they also reveal a hard limit: many of these systems still depend on relatively expensive platforms such as `ESP32-S3`, higher-end SoCs, or even Raspberry Pi class hardware. That is fine for demos, dev boards, and hobby experiments. It is not fine if the goal is mass-market appliances.

Consumer appliance engineering is brutally **cost-sensitive**.

Whether an AI-enabled kettle, toothbrush, fan, rice cooker, or thermostat can ship at scale is usually not decided by whether it can run an impressive agent loop. It is decided by:
- Whether the BOM can stay low enough
- Whether RF, certification, and power costs stay acceptable
- Whether standby power fits product constraints
- Whether it can be integrated into an existing control board without a full redesign

If AI only works on relatively expensive chips, then it will remain a niche gadget for enthusiasts instead of becoming a standard capability across ordinary products.

## Our Thesis

**If we want AI to reach millions of homes, we have to start from the cheapest MCUs, not from the most comfortable developer hardware.**

But "cheapest" alone is not enough. We also need usable interaction.

There are three broad routes:

- Offline MCU: cheapest, but barely interactive
- Wi-Fi MCU: interactive, but noticeably more expensive and heavier to productize
- BLE MCU: interactive enough, much easier to control cost, and able to offload intelligence to the phone or gateway

That leads to the core position behind JoyOS-Lite:

**If you care about interaction, low cost, and realistic deployment at the same time, BLE-only MCUs are the most practical starting point.**

## Cost Comparison

The numbers below are not meant to claim perfect procurement precision. They are here to show the economic shape of the problem.

For cost-sensitive appliances, `~$1` and `~RMB 2-3` often belong to two completely different product worlds.

### 1. Offline MCUs

| Category | Chip | Resources | Public pricing snapshot | Takeaway |
|---|---|---|---|---|
| Offline MCU | CH32V003 | 16 KB Flash + 2 KB SRAM | As low as `$0.1385/chip` in volume | Extremely cheap, good for minimal control |
| Offline MCU | PY32F002A | Up to 20 KB Flash + 3 KB SRAM | `PY32F002AL15S6TU` around `$0.0815/chip` | Even cheaper, strong ultra-low-cost candidate |
| Offline MCU | STC8H1K08 | Up to 17 KB Flash | Volume price not expanded here | Typical low-cost controller class |
| Offline MCU | PMS150C | Around 1 KB program space | `10 pcs: $0.0447`, high volume can reach `$0.0235` | Extremely cheap, but barely suitable for intelligent interaction |

Conclusion: **offline MCUs are very cheap, but their usable AI interaction ceiling is extremely low.**

### 2. Wi-Fi MCUs and modules

| Category | Chip / Module | Notes | Public pricing snapshot | Takeaway |
|---|---|---|---|---|
| Wi-Fi SoC | ESP8266EX | Classic 2.4 GHz Wi-Fi SoC, needs external SPI Flash | `1 pc: about $1.3204`, `1000 pcs: about $0.8565` | Already much higher than ultra-low-cost MCUs |
| Wi-Fi SoC | ESP8285N08 | Essentially an ESP8266 variant with built-in Flash | `1 pc: about $1.3692`, `1000 pcs: about $0.8861` | Better integration, but still not cheap enough for many products |
| Wi-Fi module | ESP-01F-2M | Module based on ESP8285 | `1000+ pcs: about $1.45` | Faster to adopt, but pushes cost even higher |
| Wi-Fi + BLE | BL602 / Ai-WB2-M1 | A more modern low-cost wireless option | No equally stable public low-price reference used here | Interesting, but not our current lowest-cost baseline |

Notes:

- `ESP8266EX` and `ESP8285` are very similar in performance.
- The key difference is integration: `ESP8285` includes built-in SPI Flash, while `ESP8266EX` usually requires external Flash.
- In product reality, Wi-Fi cost is not just chip cost. It also pulls in antenna decisions, power design, certification burden, standby power considerations, and more.

Conclusion: **Wi-Fi gives better direct connectivity, but it is still too expensive for a large part of the appliance market.**

### 3. BLE MCUs and modules

| Category | Chip / Module | Notes | Public pricing snapshot | Takeaway |
|---|---|---|---|---|
| BLE MCU | N32WB031KEQ6-2 | 64 MHz, BLE 5.1, supports SIG Mesh | `1+: RMB 4.72`, `980+: RMB 2.75` | Volume pricing is already highly competitive |
| BLE module | PB-03 | Easier integration module form | `1+: RMB 7.55`, `500+: RMB 4.01` | More expensive than bare chip, but faster to ship |

Conclusion: **BLE is far more interactive than offline-only MCUs, and far easier to keep within appliance cost targets than Wi-Fi-heavy designs.**

## Why We Prioritize BLE

BLE lets us split the system into two layers:

- The phone, gateway, or cloud handles natural language understanding, planning, and heavy policy reasoning
- The MCU handles safe execution, state reporting, firmware update, and board-level control

That changes everything:

- The device MCU can stay very cheap
- The firmware can stay tiny, stable, and highly trimable
- The expensive intelligence does not need to live on the appliance board
- Existing appliance control boards become much easier to upgrade

In other words:

**JoyOS-Lite is not trying to cram a large model into an MCU. It is trying to deliver AI control capability into the cheapest MCU that real products can afford.**

## Real Product Context

If you look at actual mass-market appliances, even products with displays, temperature control, or multi-stage logic often still use very cheap controllers.

Typical real-world controller cost bands look like this:

- Low-cost 8-bit MCUs: around `$0.22-$0.45`
- Very low-cost 32-bit MCUs: around `$0.14` class

That tells us something important:

**If your AI architecture cannot fit into the controller cost band of the product category, it probably cannot fit into the product definition either.**

JoyOS-Lite is built with products like these in mind:

- Kettles
- Electric toothbrushes
- Fans
- Night lights
- Thermostats
- Low-cost kitchen appliances

## What JoyOS-Lite Is

JoyOS-Lite is a trimable AI runtime for ultra-resource-constrained MCUs.

It borrows inspiration from projects such as OpenClaw and MimiClaw, especially the idea of `Agent + Tools + OTA`, but it changes the direction in a fundamental way:

- The device does not process heavy text
- The device receives compact binary commands
- The device focuses on `ingress -> verify -> execute`
- Local hard rules enforce first-line safety
- Cloud or gateway policy can be consulted for higher-risk actions
- Features are trimmed through compile-time switches and board-level profiles

So this project is closer to a mass-deployable **AI execution kernel** than a flashy demo running on comfortable hardware.

## What Is In This Repository

- `firmware/`: minimal firmware skeleton in pure C with static memory and trimable feature flags
- `tools/board_studio/`: a board configuration GUI for chips, features, and pin mapping
- `examples/`: sample board profiles
- `docs/ARCHITECTURE_ZH.md`: architecture design
- `docs/PHASE1_PLAN.md`: first phase implementation plan
- `Reference/mimiclaw-main/`: reference baseline

## Our Position

We are not saying ESP32-S3, Raspberry Pi, or Linux-based agent boxes are useless.

They are useful for prototyping, for demos, for fast iteration, and for some premium devices.

But if the mission is to bring AI into the majority of real appliances, then we need to be honest about where the real battlefield is:

**Not in stronger SoCs. In cheaper MCUs.**

The team that can adapt AI control to the cheapest, most common, most unglamorous controllers will have a much better chance of bringing AI into ordinary homes at real scale.

## Notes

- The prices and device information above are compiled from public references and are used mainly to reason about cost bands, not as procurement advice.
- Actual production cost will vary with volume, package, lead time, certification, module integration, and supply-chain conditions.
- This project is still early, but the direction is clear: **start with the cheapest realistic MCU path first.**
