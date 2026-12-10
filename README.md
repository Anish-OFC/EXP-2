# Experiment 2: OCC and Load Characteristics of a DC Shunt Generator

## Aim

1. Obtain the open-circuit characteristic (OCC) of a DC generator by recording generated voltage against field current at constant speed.
2. Obtain the external load characteristic of a DC shunt generator by recording terminal voltage against load current at constant speed.

## Apparatus

| No. | Apparatus | Use |
| ---: | --- | --- |
| 1 | DC shunt generator coupled to a prime mover | Test machine and drive |
| 2 | Three-point starter and motor field rheostat | Start and control the prime mover |
| 3 | DC voltmeter | Measure generated or terminal voltage |
| 4 | DC ammeter(s) | Measure field and load current |
| 5 | Generator field rheostat | Adjust field current |
| 6 | Adjustable DC field supply, if required by the lab rig | Excite the field for the OCC test |
| 7 | Resistive load bank or lamp bank | Apply load to the generator |
| 8 | Tachometer and connecting leads | Check speed and complete connections |

Use the voltage and current ranges printed on the lab equipment. The IIT Roorkee simulator used for the sample load table below displays 230 V voltmeters and 20 A ammeters.

## Theory

### Open-circuit characteristic

The OCC is the relationship between generated voltage `E₀` and field current `I_f` while the generator runs at a fixed speed and its armature is open-circuited except for the voltmeter. Residual magnetism produces a small voltage at low field current. Voltage then rises with field current and gradually levels off as the magnetic circuit saturates.

At constant speed, `E₀` is approximately proportional to the magnetic flux. The OCC is plotted with `I_f` on the horizontal axis and `E₀` on the vertical axis.

### Load characteristic

When a shunt generator supplies a load, the armature current supplies both the load and the shunt field:

```text
I_a = I_L + I_sh
I_sh = V_t / R_sh
E_g = V_t + I_a R_a
```

Here `I_a` is armature current, `I_L` is load current, `I_sh` is field current, `V_t` is terminal voltage, `R_sh` is shunt-field resistance, `E_g` is generated EMF, and `R_a` is armature resistance. As load current increases, terminal voltage usually falls because of armature resistance drop and armature reaction.

## Circuit diagrams

The reference screenshots below are from the [provided EXP-2 example repository](https://github.com/aathish-16/EXP-2). Its screenshots may use different readings; the sample tables and graphs in this report remain based on the values stated here.

### Open-circuit test

The armature is unloaded; the voltmeter is connected across its terminals. Adjust field current gradually while maintaining rated speed.

![Open-circuit test circuit from the example](https://github.com/user-attachments/assets/8ecc0437-aab4-430a-b591-bfd975a247a4)

### Load test

The shunt field and adjustable load are connected across the generator terminals. The load ammeter is in series with the load, and the voltmeter is connected across the terminals.

![Load-test circuit from the example](https://github.com/user-attachments/assets/75cce81a-a850-4d24-9c82-c8b16fee49a3)

## Procedure

### A. Open-circuit test

1. Keep the prime-mover supply off and make the connections shown for the lab rig.
2. Keep the generator armature open except for the voltmeter. Set the field rheostat to its prescribed starting position.
3. Start the prime mover using its starter and bring the generator to rated speed.
4. Record the residual/open-circuit voltage at the initial field setting.
5. Increase field current in small steps. At each step, record `I_f` and `E₀` without changing speed.
6. Stop before the machine or instruments exceed their rated limits. Return the controls to their initial settings before switching off.

### B. Load test

1. With the prime mover off, connect the shunt field and load as shown in the load-test diagram.
2. Set the load to its minimum and set the field rheostat to the prescribed starting position.
3. Start the prime mover and adjust it to rated speed. Set the generator terminal voltage to its rated no-load value.
4. Increase the load in steps. At every step, record load current and terminal voltage; keep speed and field setting as directed by the lab procedure.
5. Do not exceed the generator, load-bank, or meter ratings. Reduce the load to zero before stopping the prime mover.

## Observations

### A. Open-circuit test readings

The table contains a sample virtual-lab run. These are simulated reference values, not physical meter readings. If you performed the test on a lab machine, replace them with your own readings.

| Reading | Field current `I_f` (A) | Open-circuit voltage `E₀` (V) |
| ---: | ---: | ---: |
| 1 | 0.00 | 0 |
| 2 | 0.16 | 115 |
| 3 | 0.18 | 120 |
| 4 | 0.20 | 126 |
| 5 | 0.21 | 129 |
| 6 | 0.23 | 133 |
| 7 | 0.24 | 135 |
| 8 | 0.28 | 138 |
| 9 | 0.30 | 142 |

Plot `E₀` against `I_f`. The graph below uses the simulated reference values in this table.

![OCC graph from the sample virtual-lab readings](diagrams/occ-shape.svg)

![OCC tabulation screenshot from the example repository](https://github.com/user-attachments/assets/ce5d8bec-81a7-4184-90ec-690e5330c250)

![OCC model graph screenshot from the example repository](https://github.com/user-attachments/assets/b105b8eb-058f-40e9-ad60-f112a4084a48)

### B. Load-test readings from the virtual simulator

The following values are the simulator's sample output for lamp settings 1–10. They are simulated data, not physical laboratory measurements. For a bench experiment, replace them with the values measured on your equipment.

| Lamp setting | Load current `I_L` (A) | Terminal voltage `V_t` (V) |
| ---: | ---: | ---: |
| 1 | 1.2 | 220 |
| 2 | 2.8 | 212 |
| 3 | 3.2 | 208 |
| 4 | 3.6 | 205 |
| 5 | 5.5 | 200 |
| 6 | 7.0 | 195 |
| 7 | 8.1 | 189 |
| 8 | 10.2 | 184 |
| 9 | 11.0 | 179 |
| 10 | 12.7 | 176 |

![Virtual simulator load characteristic, terminal voltage versus load current](diagrams/load-characteristic.svg)

![Load-test tabulation screenshot from the example repository](https://github.com/user-attachments/assets/f4eea13a-0f5a-4499-a7cd-61be5b7a0cd8)

![Load-characteristic graph screenshot from the example repository](https://github.com/user-attachments/assets/2a07c362-fd12-436e-b069-307dd5b2fb33)

Example output-power calculation at lamp setting 1:

```text
P_out = V_t × I_L = 220 × 1.2 = 264 W
```

## Precautions

1. Make or change connections only with the supply switched off.
2. Keep the starter in its OFF position before applying supply.
3. Use the rheostat starting positions prescribed for the specific trainer.
4. Keep generator speed steady while taking OCC and load readings.
5. Increase field current and load gradually; do not exceed equipment ratings.
6. Remove the load before stopping the prime mover, then return rheostats to their initial positions.

## Result

The sample OCC readings show generated voltage increasing with field current. The load-test simulation shows terminal voltage decreasing as load current increases. These tables contain simulator reference values; use actual machine readings when reporting a physical lab run.

## Virtual laboratory

The OCC example follows the [IIT Roorkee Virtual Labs magnetisation-characteristics experiment](https://ems-iitr.vlabs.ac.in/exp/magnetization-characteristics-dcshunt/), which records voltage and field current while adjusting the rheostat. The load-table sample follows the [DC shunt-generator load-characteristics simulation](https://ems-iitr.vlabs.ac.in/exp/load-characteristics-dc-shunt/); its [procedure](https://ems-iitr.vlabs.ac.in/exp/load-characteristics-dc-shunt/procedure.html) describes increasing lamp load, recording current and voltage, and plotting the characteristic.

The following simulation screenshots are from the linked example repository and are included as visual references.

![Virtual Lab OCC simulation screenshot from the example](https://github.com/user-attachments/assets/44c700f0-edea-4e89-849d-8ce79831f421)

![Virtual Lab load-test simulation screenshot from the example](https://github.com/user-attachments/assets/c9bf33c2-aa13-4154-b6a2-938988b45696)
