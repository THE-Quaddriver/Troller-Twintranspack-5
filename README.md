# Troller-Twintranspack-5
Start of the info for building the TP5
# Troller Autopulse Twin Transpak 5 — Technical Notes, Teardown & Bulletproofing BOM

## 1. Factory Architecture & Circuit Notes
* **Transformers & Protection:** Equipped with two identical **11 VA (~15 V AC RMS)** secondary transformers. Each secondary is protected by a **GTE/Sylvania `ESB60K1`** hermetically sealed glass-bottle bimetallic thermal protector (auto-resetting "clicker" breaker, ~1.0–1.5 A continuous hold).
* **Overload Lamp Wiring:** The `ESB60K1` thermal breaker and the front-panel overload indicator lamp are wired **in parallel** across two insulated solder tabs mounted directly on the transformer bobbin:
  * **Tab 1 (Hot Secondary Out):** Transformer secondary winding end + Breaker Leg 1 + Overload Lamp Lead 1.
  * **Tab 2 (Protected Output):** Breaker Leg 2 + Overload Lamp Lead 2 + Output lead to bridge rectifier / AC accessory tap.
  * *Operation:* Under normal load, the breaker shorts Tab 1 to Tab 2 (lamp dark). On a track short, the bimetal blade snaps open, routing trickle current through the overload lamp to illuminate it and keep the glass body warm until the short is cleared.
* **Rectifier Bridges:** Stock units use discrete **3 A, 50 V (`1N5400`)** axial diodes (4 per cab, 8 total) in DO-201AD packages.
* **Pulse Topology (Additive 60 Hz Autopulse):** Unlike the Momentum series (which uses three TO-92 transistors for a subtractive shunt pulse), the Twin Transpak 5 uses the non-momentum additive pulse circuit:
  * **Cab 2 (Dedicated Throttle):** Uses a **220 Ω, 1/2 W** resistor from one raw AC secondary leg to the Darlington base / throttle pot wiper.
  * **Cab 1 (Shared Throttle + Accessories):** Uses a **340 Ω, 1/2 W** resistor (replace with **330 Ω, 1 W–2 W**) to trim idle pulse shunt current by ~33%, leaving extra headroom on Cab 1's shared 11 VA transformer.

---

## 2. Bulletproofing & Reliability Upgrades
1. **External Heatsink + Sil-Pad Isolation:** Relocate both `TIP120` power Darlingtons onto an external heatsink using silicone insulator pads and nylon shoulder washers (eliminates internal heat buildup; verify zero continuity between collector tab and external heatsink).
2. **Emitter-to-Collector Flyback Clamp (`UF4007`):** Install an ultrafast **UF4007** diode directly across each `TIP120` (**Anode to Emitter**, **Banded Cathode to Collector**). This clamps motor back-EMF and sudden deceleration surges before they exceed the Darlington's ~5 V reverse emitter-base breakdown ($V_{EBO}$).
3. **Collector Bridge Filter Cap (`470 µF / 35 V–50 V`):** Add a **470 µF, 35 V or 50 V (105 °C Low-ESR / SMPS-grade)** electrolytic capacitor across each bridge output (`+` to `-`), matching the collector filtering used in Troller's Model 34 Momentum units. This handles high 120 Hz ripple current effortlessly, holds the collector valley floor solidly above emitter voltage, eliminates 120 Hz flicker on Cab 1's DC accessory rail, and still preserves the 60 Hz Autopulse kick over a steady DC baseline.
4. **Flameproof Pulse Resistors:** Replace the stock 1/2 W carbon-comp pulse resistors with **1 W–2 W flameproof metal film** resistors (`220 Ω` on Cab 2, `330 Ω` on Cab 1) raised slightly off the PCB to eliminate board scorching.
5. **Balanced Accessory Load Split (Optional):** Move the **16 V AC accessory output** onto **Cab 2's protected secondary (Tab 2)** while keeping the **12 V DC accessory tap** on **Cab 1's bridge (`+`/`-`)**, splitting accessory loads evenly across both 11 VA transformers. *(Note: Keep both accessory taps isolated from the track common rail.)*
6. **Plug-and-Play TO-220 Sockets:** Use **3-pin Molex KK 254** female crimp housings on trimmed `TIP120` leads (mark Pin 1 / Base clearly) for tool-free transistor swaps.

---

## 3. Complete Replacement & Upgrade BOM (Mouser Part Numbers)

| Circuit Role | Qty (2 Cabs) | Manufacturer & Mfr. Part # | Mouser Part # | Key Specifications |
| :--- | :---: | :--- | :--- | :--- |
| **Pass Power Darlington** | 2 | STMicroelectronics `TIP120` | `511-TIP120` | NPN Darlington, 60 V, 5 A, TO-220-3 |
| **E–C Flyback Diode** | 2 | Diotec `UF4007` *(or onsemi `UF4007`)* | `637-UF4007` *(or `512-UF4007`)* | 1000 V, 1 A, 75 ns Ultrafast, DO-41 |
| **Bridge Rectifier Diodes** *(if replacing)* | 8 | onsemi `1N5400G` | `863-1N5400G` | 50 V, 3 A, 200 A Surge, DO-201AD |
| **Collector Bridge Capacitor** | 2 | Nichicon `UPW1V471MPD` *(or `UPW1H471MHD`)* | `647-UPW1V471MPD` *(or `647-UPW1H471MHD`)* | 470 µF, 35 V *(or 50 V)*, 105 °C, High-Ripple Low-ESR PW Series |
| **60 Hz Pulse Resistor (Cab 2)** | 1 | Vishay Dale `CPF1220R00FKE36` | `71-CPF1220R00FKE36` | 220 Ω, 1 W, 1%, Flameproof Metal Film |
| **60 Hz Pulse Resistor (Cab 1)** | 1 | Yageo `FMP200FTF52-330R` | `603-FMP200FTF52-330R` | 330 Ω, 2 W, 1%, Flameproof Metal Film |
| **3-Pin TO-220 Plug Housing** | 2 | Molex `22-01-2037` | `538-22-01-2037` | Molex KK 254 (2695 Series), 3-pin, 2.54 mm |
| **Female Crimp Contacts** *(3 per plug)* | 6 | Molex `08-50-0114` *(cut tape)* | `538-08-50-0114` | Molex KK 254 (2759 Series), 22–30 AWG |
| **TO-220 Silicone Insulator Pad** | 2 | Laird `A15037103` | `739-A15037103` | Tgard 5000 Silicone Elastomer, TO-220 |
| **TO-220 Mounting Hardware Kit** | 2 | Keystone `4724` | `534-4724` | Includes nylon shoulder washer, insulator & screw |
| *(Optional)* **Breaker Substitute** | 2 | Bourns `MF-RX110/72-0` | `652-MF-RX110/72-0` | 1.10 A Hold / 2.20 A Trip, 72 V Radial PTC |
