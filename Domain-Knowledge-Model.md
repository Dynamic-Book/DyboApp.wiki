# General principle

# Technical TODO
Describe the technical structure of a DKM in the Host system, particularly its files organization.

- Directory nomenclature per teaching domains, topics. For example, `Physics/Thermodynamic/GasSimulation`, `Mathematics/Geometry/InteractiveGeometry`.
- One DKM, one Cuis package
- Each DKM is in its own directory with its related data:

```bash
Physics/Thermodynamic/GasSimulation/
   GasSimulation.pck.st
   i18n/locale/fr/LC_MESSAGES/GasSimulation.mo
   i18n/po/GasSimulation.pot
   i18n/po/fr.po
```