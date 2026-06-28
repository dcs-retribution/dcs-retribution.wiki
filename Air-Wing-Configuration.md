---
name: Syria - Clash over Cyprus
theater: Syria
authors: Maxl
description: <p>Syria invades Cyprus, forcing NATO to act. The United States 6th fleet is the first to respond in the Mediterranean sea.</p>
version: "9.1"
recommended_player_faction: US Navy 1985
recommended_enemy_faction: Syria 1982
miz: Clash_over_Cyprus.miz
performance: 1
recommended_start_date: 1986-05-12
squadrons:
  #BLUFOR CVN
  Naval-1:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - VF-101
    - primary: BARCAP
      secondary: air-to-air  # can be "any", "air-to-air" or "air-to-ground"
      aircraft:
        - VF-102
    - primary: SEAD
      secondary: [SEAD Sweep, SEAD Escort]  # can be a list of flight-types
      aircraft:
        - A-4E Skyhawk
    - primary: Strike
      secondary:  # alternative way of defining a list of flight-types
        - OCA/Runway
        - OCA/Aircraft
      aircraft:
        - A-4E Skyhawk
    - primary: AEW&C
      aircraft:
        - VAW-125
    - primary: Refueling
      aircraft:
        - VS-35 (Tanker)
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - VS-35
  # Gazipasa
  41:
    - primary: AEW&C
      aircraft:
        - E-3A
    - primary: Refueling
      aircraft:
        - KC-135 Stratotanker
    - primary: Transport
      aircraft:
        - C-130
  # FOB Bozdogan
  FOB Bozdogan:
    - primary: Transport
      aircraft:
        - HSM-40
        - UH-1H Iroquois
  # FOB Latchi
  FOB Latchi:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - AH-1W SuperCobra
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - UH-1H Iroquois
  # Paphos
  46:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # Akrotiri
  44:
    - primary: AEW&C
      aircraft:
        - A-50
    - primary: Refueling
      aircraft:
        - IL-78M
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # FOB Morphou
  FOB Morphou:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
  # FOB Mari
  FOB Mari:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
  # Pinarbashi
  51:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
  # Ercan
  49:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-29S Fulcrum-C
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-24M Fencer-D
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # Larnaca
  47:
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: SEAD
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Strike
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
  # Bassel Al-Assad
  21:
    - primary: AEW&C
      aircraft:
        - A-50
    - primary: Refueling
      aircraft:
        - IL-78M
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-21bis Fishbed-N
    - primary: BARCAP
      secondary: air-to-air
      aircraft:
        - MiG-23MLD Flogger-K
    - primary: Anti-ship
      secondary: air-to-ground
      aircraft:
        - Su-17M4 Fitter-K
    - primary: Transport
      aircraft:
        - Mi-8MTV2 Hip
  # FOB Latakia
  FOB Latakia:
    - primary: CAS
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: CAS
      aircraft:
        - Mi-8MTV2 Hip
        - Mi-24P Hind-F
    - primary: Transport
      secondary: air-to-ground
      aircraft:
        - Mi-8MTV2 Hip
```


_Pro tip: for more information on the structure and format of the shown examples, go to:_
- [custom campaigns](Custom-campaigns)
- [custom factions](Custom-Factions)
- [custom squadrons & pilots](Squadrons-and-pilots)