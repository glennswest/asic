# Open-Source ASIC Fabrication Options

## Overview
This document covers open-source and low-cost ASIC fabrication services accessible to individuals, hobbyists, and researchers.

---

## 1. Google Open MPW Shuttle (via Efabless)

### Description
Google sponsors free ASIC fabrication through the Skywater 130nm open-source PDK. This program democratizes chip design by removing the cost barrier.

### Key Details
- **Cost**: FREE (fully sponsored by Google)
- **Process**: Skywater 130nm
- **Die Size**: ~10mm² typical allocation per design
- **Foundry**: SkyWater Technology Foundry (Bloomington, MN)
- **Frequency**: Quarterly shuttles
- **Application**: Competitive selection process

### Technical Specifications
- **Process Node**: 130nm
- **Voltage**: 1.8V/3.3V/5V support
- **Layers**: 5 metal layers
- **Package**: Typically QFN or similar, included in shuttle

### Toolchain (Fully Open-Source)
- **PDK**: SkyWater SKY130 PDK
- **Synthesis**: Yosys
- **Place & Route**: OpenROAD, Magic
- **Verification**: Magic DRC/LVS, Netgen
- **Simulation**: ngspice, Xyce
- **Full Flow**: OpenLane (automated RTL-to-GDSII)

### Links
- Platform: https://efabless.com
- Apply: https://efabless.com/open_shuttle_program
- Documentation: https://skywater-pdk.readthedocs.io
- OpenLane: https://github.com/efabless/openlane2

### Pros
- Completely free
- Full open-source toolchain
- Get physical chips delivered
- Active community support
- Professional-grade PDK

### Cons
- Competitive selection (not guaranteed acceptance)
- 130nm is larger/slower than modern nodes
- Limited die area
- Quarterly schedule (long wait times)
- Turnaround time: 6-9 months from submission to chips

---

## 2. TinyTapeout

### Description
A unique program that divides a single chip into hundreds of tiny design slots, making ASIC fabrication affordable for education and hobby projects.

### Key Details
- **Cost**: $100-$300 USD per slot (varies by run)
- **Process**: Skywater 130nm
- **Die Size**: ~100μm × 100μm per design (very small!)
- **Frequency**: Multiple runs per year
- **Guaranteed**: Pay and you're in (no selection process)

### Technical Specifications
- **Logic Cells**: ~1000-1500 equivalent gates per slot
- **I/O Pins**: 8 input, 8 output (shared/multiplexed on final chip)
- **Voltage**: 1.8V
- **Design Constraints**: Very small, suitable for learning/simple designs

### Toolchain
- **Design Entry**: Verilog/VHDL or visual tools (Wokwi)
- **Cloud Build**: Automated via GitHub Actions
- **Uses**: OpenLane toolchain
- **Beginner-Friendly**: Web-based design options available

### What You Get
- Your design on a shared chip
- Development PCB (PCBA with your chip mounted)
- USB interface to test your design
- Educational support and documentation

### Links
- Website: https://tinytapeout.com
- GitHub: https://github.com/TinyTapeout
- Documentation: https://tinytapeout.com/docs
- Discord: Active community support

### Pros
- Very affordable
- Guaranteed fabrication (no competition)
- Perfect for learning
- Fast turnaround (3-4 months typical)
- Includes dev board and testing interface
- Excellent documentation and tutorials
- Great for educational institutions

### Cons
- Extremely limited design size
- Shared I/O (multiplexed)
- Only suitable for simple designs
- Not for commercial products

### Use Cases
- Learning digital design
- Educational projects
- Simple state machines
- Retro CPU cores (6502, 8-bit)
- Digital logic demonstrations
- Portfolio projects

---

## 3. ChipFlow

### Description
Emerging commercial service aiming to streamline open-source ASIC flows with better automation and tooling.

### Key Details
- **Cost**: TBD/Variable (commercial service)
- **Process**: Skywater 130nm, potentially others
- **Status**: Early access/development phase
- **Focus**: Improving open-source ASIC accessibility

### Features
- Enhanced automation over raw OpenLane
- Better error reporting and debugging
- Managed IP libraries
- Professional support options

### Links
- Website: https://www.chipflow.io
- Status: Check website for current availability

### Pros
- Professional tooling layer
- Potentially faster development
- Commercial support available

### Cons
- Still emerging (limited track record)
- Costs not fully transparent
- Less community support than Efabless/TinyTapeout

---

## 4. IHP Open-Source PDK (IHP SG13G2)

### Description
German institute IHP offers an open-source 130nm BiCMOS PDK, particularly suited for mixed-signal and RF designs.

### Key Details
- **Process**: IHP SG13G2 130nm BiCMOS
- **Specialty**: Analog, mixed-signal, RF
- **Features**: High-speed bipolar transistors, varactors, inductors
- **Access**: Through European MPW programs or research collaborations

### Technical Specifications
- **BiCMOS**: Both CMOS and bipolar devices
- **RF**: Suitable for GHz-range designs
- **fT**: Bipolar transistors with >200 GHz fT
- **Analog**: Precision resistors, MIM capacitors

### Links
- PDK: https://github.com/IHP-GmbH/IHP-Open-PDK
- Documentation: Available on GitHub

### Pros
- Mixed-signal and RF capabilities
- Open-source PDK
- Professional-grade analog features

### Cons
- Limited shuttle access (mainly European)
- More complex than pure digital flows
- Requires analog design expertise

---

## Comparison Table

| Service | Cost | Process | Die Size | Difficulty | Turnaround |
|---------|------|---------|----------|------------|------------|
| **Google MPW** | FREE | SKY130 | ~10mm² | Medium | 6-9 months |
| **TinyTapeout** | $100-300 | SKY130 | 0.01mm² | Easy | 3-4 months |
| **ChipFlow** | Variable | SKY130+ | Variable | Medium | TBD |
| **IHP PDK** | Variable | SG13G2 | Variable | Hard | Varies |

---

## Getting Started Recommendations

### For Beginners
**Start with TinyTapeout**
1. Complete online tutorials
2. Design a simple digital circuit
3. Submit to next shuttle
4. Get hands-on experience with real silicon

### For Serious Projects
**Apply to Google Open MPW**
1. Learn OpenLane toolchain
2. Design and verify locally
3. Submit to next shuttle
4. Plan for 6+ month timeline

### For Analog/RF
**Explore IHP PDK**
1. Check research collaboration opportunities
2. Focus on mixed-signal expertise
3. Consider European MPW programs

---

## Essential Resources

### Learning Materials
- **Zero to ASIC Course**: https://zerotoasiccourse.com
- **OpenLane Documentation**: https://openlane.readthedocs.io
- **SkyWater PDK Docs**: https://skywater-pdk.readthedocs.io
- **TinyTapeout Tutorials**: https://tinytapeout.com/guides

### Communities
- **Efabless Platform**: Forums and support
- **TinyTapeout Discord**: Active beginner-friendly community
- **OpenROAD Users**: Google Group for toolchain questions
- **r/chipdesign**: Reddit community

### Open-Source Tools Installation
```bash
# OpenLane (full RTL-to-GDSII flow)
git clone https://github.com/efabless/openlane2
cd openlane2
python3 -m pip install --upgrade openlane

# Or use Docker
docker pull efabless/openlane2
```

### Design Flow Example (OpenLane)
```bash
# 1. Create project
openlane --create my_design

# 2. Add your Verilog
# Edit src/my_design.v

# 3. Configure
# Edit config.json

# 4. Run full flow
openlane my_design

# 5. Check results
# Output in runs/RUN_*/results/
```

---

## Cost Analysis

### TinyTapeout Economics
- **Cost per mm²**: ~$10,000-30,000/mm² (amortized)
- **Your cost**: $100-300 for 0.01mm² slot
- **Savings**: Shared wafer costs across 100+ designs

### Google MPW Economics
- **Actual fabrication cost**: $50,000-100,000 per shuttle
- **Google sponsorship**: Covers 100% of costs
- **Your investment**: Time and effort only

### Traditional ASIC Comparison
- **MPW (commercial)**: $10,000-50,000 minimum
- **Full wafer**: $500,000+ for 130nm
- **Modern node**: Millions of dollars

**The open-source revolution makes hobby ASIC design possible for the first time in history.**

---

## Timeline Expectations

### TinyTapeout
- Design submission: Rolling deadlines
- Fabrication: 8-10 weeks
- Packaging & PCB: 4-6 weeks
- **Total**: 3-4 months

### Google Open MPW
- Call for proposals: Quarterly
- Selection: 2-4 weeks
- Fabrication: 12-16 weeks
- Packaging: 8-12 weeks
- **Total**: 6-9 months

---

## Success Stories

### TinyTapeout Projects
- 8-bit CPUs (6502 cores)
- Retro gaming logic
- Educational state machines
- Cryptographic primitives (small-scale)

### Open MPW Projects
- RISC-V processors
- Neural network accelerators
- Custom cryptographic engines
- Research processor architectures
- Signal processing ASICs

---

## Next Steps

1. **Learn the basics**: Take Zero to ASIC course
2. **Start small**: Design a simple counter or FSM
3. **Simulate locally**: Use open-source tools
4. **Choose your path**:
   - TinyTapeout for learning/hobby
   - Open MPW for serious projects
5. **Join community**: Discord/forums for support
6. **Submit design**: Follow submission guidelines
7. **Wait patiently**: Fabrication takes months
8. **Test your chip**: When it arrives!

---

## Important Notes

- **Design Verification**: Critical! Bad designs waste shuttle slots
- **License**: Open MPW requires open-source license (Apache 2.0)
- **Expectations**: 130nm is slow by modern standards (~100-300 MHz typical)
- **Packaging**: Factor in package selection and testing requirements
- **Power**: 130nm is power-hungry compared to modern nodes
- **Learning Curve**: ASIC design is complex, start simple

---

*Last Updated: 2025-01-26*
