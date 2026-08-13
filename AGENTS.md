# Project instructions for coding agents

## Electronics library policy

- Prefer official KiCad-library footprints whenever an appropriate footprint exists.
- Do not create, derive, copy, or modify a custom footprint without explicit user approval.
- If no official footprint exists, stop and present the available manufacturer/community options and their risks before changing files.
- Any approved custom footprint must be checked against the manufacturer package drawing, pin numbering, land pattern, paste, mask, courtyard, and 3D/mechanical dimensions before use.
- Custom schematic symbols are allowed when required, but their pin mapping must be checked against the component datasheet and validated with ERC/netlist review.
- Never substitute a similar package merely because its pin count and pitch match.
