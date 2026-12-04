[BOM](https://github.com/regicollazo03-bot/ESP32-PaperShoot-Camera/blob/main/Manufacturing/Camara_digital.xlsx)

# Bill of Materials (BOM) & Costs

This section documents the electronic components selected for the ESP32 Paper Shoot Camera, as well as the costs associated with component procurement, PCB manufacturing, and assembly.

The project uses a combination of individually sourced electronic components and a professionally manufactured and assembled printed circuit board (PCB).

## 1. Component Procurement

Electronic components were sourced from different suppliers according to their technical specifications, availability, and compatibility with the hardware design.

### 1.1 UNIT Electronics

**Component:** OV2640 Camera Module  
**Description:** 120°/160° field of view, 3.6 mm lens  
**Quantity:** 1  
**Purchase cost:** $229.00 MXN

**Supplier:** UNIT Electronics

### 1.2 Mouser Electronics

The following components are identified in the available purchase selection:

**1. ESP32-S3-WROOM-1U-N8R8**
- Manufacturer: Espressif
- Quantity: 2
- Extended cost: $11.52 USD

**2. FFC/FPC Connector**
- Manufacturer: Amphenol
- Part number: F32R-1A7H1-11...
- Quantity: 2
- Extended cost: $4.26 USD

**3. microSD Connector**
- Manufacturer: Molex
- Part number: 1040310811
- Quantity: 2
- Extended cost: $1.67 USD

**4. Buck-Boost Converter**
- Manufacturer: Texas Instruments
- Part number: TPS63001DRCR
- Quantity: 2
- Extended cost: $3.24 USD

**5. 2.8 V Voltage Regulator**
- Manufacturer: Microchip
- Part number: MIC5504-2.8
- Quantity: 5
- Extended cost: $1.32 USD

**6. Linear Voltage Regulator**
- Manufacturer: Texas Instruments
- Part number: TLV75801
- Quantity: 5
- Extended cost: $0.45 USD

**7. USB Protection Device**
- Manufacturer: Tech Public
- Part number: USBLC6-2SC6Y
- Quantity: 5
- Extended cost: $1.02 USD

**Visible components subtotal: $23.48 USD**

*Note: This subtotal includes only the seven items visible in the provided purchase screenshots.*

### 1.3 DigiKey

The DigiKey invoice (No. 134853556) documents the purchase of passive components, connectors, and user-interface elements.

**Connectors and switches**

- USB Type-C Connector — GCT USB4105-GF-A-060
  - Quantity: 3
  - Cost: $2.40 USD

- Slide Switch SPDT — Same Sky SLW-121586-5A-D
  - Quantity: 5
  - Cost: $2.35 USD

- Push Button SPST-NO — Nidec TR1-01
  - Quantity: 3
  - Cost: $4.11 USD

**Inductor**

- 2.2 µH Inductor — Bourns SRN4018-2R2M
  - Quantity: 5
  - Cost: $2.00 USD

**Resistors**

- 10 kΩ — Yageo RC0402FR-0710KL
  - Quantity: 10
  - Cost: $0.21 USD

- 100 kΩ — Yageo RC0402FR-07100KL
  - Quantity: 10
  - Cost: $0.21 USD

- 330 Ω — Yageo RC0402FR-07330RL
  - Quantity: 10
  - Cost: $0.21 USD

- 33 Ω — Yageo RC0402FR-0733RL
  - Quantity: 10
  - Cost: $0.21 USD

- 22 Ω — TE CRGP2010F22R
  - Quantity: 10
  - Cost: $2.39 USD

- 7.5 kΩ — TE RN73C1J7K5BTDF
  - Quantity: 3
  - Cost: $2.82 USD

- 5.1 kΩ — Yageo RC0805JR-075K1L
  - Quantity: 10
  - Cost: $0.32 USD

- 4.7 kΩ — TE CRGP2010F4K7
  - Quantity: 10
  - Cost: $2.55 USD

- 100 Ω — TE CRG0603J100R
  - Quantity: 10
  - Cost: $0.27 USD

**Capacitors**

- 1 µF — KEMET C0603C105K4RACTU
  - Quantity: 10
  - Cost: $0.83 USD

- 10 µF — Samsung CL21B106KOQNNNE
  - Quantity: 10
  - Cost: $1.56 USD

- 0.1 µF — KEMET C0603C104K5RACTU
  - Quantity: 10
  - Cost: $0.77 USD

- 22 µF — Samsung CL21A226KOQNNNG
  - Quantity: 10
  - Cost: $2.69 USD

**DigiKey purchase summary**

- Components subtotal: $25.90 USD
- Shipping: $30.00 USD
- **Total purchase: $55.90 USD**

## 2. PCB Manufacturing and Assembly

The printed circuit boards were manufactured and assembled by JLCPCB using the submitted PCB design and component selection files.

The order included five rigid populated printed circuit boards.

**Manufacturing cost breakdown:**

- Five assembled PCBs: $147.33 USD
- Shipping: $32.92 USD
- Discount: -$4.91 USD
- **Total order: $175.34 USD**

**Cost per assembled PCB:**

$175.34 USD / 5 units = approximately $35.07 USD per unit.

**Supplier:** JLCPCB

The quoted unit cost includes the allocated shipping charge and discount from the order. It represents the average cost per assembled PCB for this five-unit batch.

## 3. Procurement Cost Summary

The documented purchases are summarized below:

**UNIT Electronics**
- OV2640 camera module: $229.00 MXN

**Mouser Electronics**
- Visible component selection: $23.48 USD

**DigiKey**
- Components and shipping: $55.90 USD

**JLCPCB**
- Five fabricated and assembled PCBs, including shipping and discount: $175.34 USD
- Average cost per assembled PCB: $35.07 USD

**Total documented purchases:**
- USD purchases: $254.72 USD
- Additional MXN purchase: $229.00 MXN

*These amounts represent procurement expenses, not the final cost of a single complete camera. They include components purchased in quantities greater than one unit, spare inventory, shipping charges, and PCB manufacturing and assembly.*

## 4. Cost Considerations

The procurement cost must be distinguished from the actual manufacturing cost of one complete camera.

The project includes different purchasing quantities and five assembled PCBs. Some electronic components were purchased in larger quantities than required for one unit, leaving additional inventory for future assembly, maintenance, and prototyping.

The final unit cost will depend on:

- Actual component quantities installed on each PCB.
- The average PCB fabrication and assembly cost.
- The OV2640 camera module cost.
- Allocation of shipping and procurement expenses.
- Additional mechanical, enclosure, and assembly costs, if applicable.

The current cost breakdown provides a record of the initial procurement and manufacturing expenses for the project.