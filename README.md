# ASIC Design Project

Resources and documentation for exploring open-source ASIC fabrication and chip design.

## Overview

This directory contains information and resources for getting started with ASIC (Application-Specific Integrated Circuit) design using open-source tools and low-cost fabrication services.

## Documentation

- **[opensource-fabrication.md](opensource-fabrication.md)** - Comprehensive guide to open-source ASIC fabrication options including:
  - Google Open MPW Shuttle (FREE)
  - TinyTapeout ($100-300)
  - ChipFlow
  - IHP Open-Source PDK
  - Comparison tables, getting started guides, and toolchain information

## Quick Start

### For Beginners
1. Start with **TinyTapeout** - most accessible option
2. Take the [Zero to ASIC Course](https://zerotoasiccourse.com)
3. Design a simple digital circuit in Verilog
4. Submit to next TinyTapeout shuttle ($100-300)

### For Serious Projects
1. Learn the **OpenLane** toolchain
2. Use the **Skywater 130nm PDK**
3. Apply to **Google Open MPW** shuttle (FREE but competitive)
4. Plan for 6-9 month turnaround

## Key Resources

- **Efabless Platform**: https://efabless.com
- **TinyTapeout**: https://tinytapeout.com
- **OpenLane**: https://github.com/efabless/openlane2
- **SkyWater PDK**: https://skywater-pdk.readthedocs.io

## Open-Source Toolchain

All tools are free and open-source:
- **Synthesis**: Yosys
- **Place & Route**: OpenROAD
- **Layout**: Magic
- **Simulation**: ngspice
- **Full Flow**: OpenLane (RTL-to-GDSII)

## Installation

```bash
# Install OpenLane
python3 -m pip install --upgrade openlane

# Or use Docker
docker pull efabless/openlane2
```

## Cost Comparison

| Option | Cost | Turnaround | Best For |
|--------|------|------------|----------|
| Google Open MPW | FREE | 6-9 months | Serious projects, research |
| TinyTapeout | $100-300 | 3-4 months | Learning, education, hobby |
| Traditional MPW | $10k-50k+ | 3-6 months | Commercial projects |

## Process Technology

Most open-source options use **Skywater 130nm**:
- 5 metal layers
- 1.8V/3.3V/5V support
- ~100-300 MHz typical clock speeds
- Full open-source PDK

## Next Steps

1. Read [opensource-fabrication.md](opensource-fabrication.md) for detailed information
2. Choose your path (TinyTapeout for learning, Open MPW for projects)
3. Join the community (Discord, forums)
4. Start designing!

## Community

- **TinyTapeout Discord**: Active beginner-friendly support
- **Efabless Forums**: Technical discussions
- **r/chipdesign**: Reddit community
- **OpenROAD Users**: Google Group for toolchain help

---

*This directory created: 2025-01-26*
