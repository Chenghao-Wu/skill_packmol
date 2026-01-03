# Packmol Skill for Claude Code

A Claude Code skill for building initial configurations for molecular dynamics simulations using [Packmol](https://m3g.github.io/packmol/).

## Overview

This skill enables you to create Packmol input files through natural conversation with Claude Code. Instead of manually writing Packmol syntax, you can describe what you want in plain English, and Claude Code will generate the appropriate input files, calculate proper molecule counts, design spatial constraints, and help troubleshoot issues.

### Why Use Packmol with Claude Code?

- **Natural language interface**: Describe systems conversationally without memorizing Packmol syntax
- **Intelligent assistance**: Claude Code calculates densities, designs constraints, and optimizes parameters
- **Rapid prototyping**: Quickly iterate on system designs with instant feedback
- **Integrated workflow**: Create inputs, run Packmol, validate results, and iterate all in one session
- **Educational**: Learn Packmol concepts through interactive guidance

### Capabilities

The Packmol skill can help you:

- Generate Packmol input files for any molecular system
- Calculate appropriate molecule counts for target densities
- Design complex spatial constraints (boxes, spheres, cylinders, planes)
- Set up protein solvation with water and ions
- Build liquid-liquid and liquid-vapor interfaces
- Troubleshoot failed Packmol runs
- Optimize system parameters for convergence

## Installation

The skill is already installed in your Claude Code environment at:

```
.claude/skills/packmol/
```

### Prerequisites

Install Packmol (required):

```bash
pip install packmol
```

Verify installation:

```bash
packmol -h
```

## Getting Started

The Packmol skill activates automatically when you use phrases like:

- "Create a packmol input..."
- "Pack molecules with packmol..."
- "Solvate a protein..."
- "Build an initial configuration..."
- "Setup molecular dynamics..."
- Discuss molecular packing, solvation, or simulation starting structures

Simply start a conversation with Claude Code using one of these phrases, and the skill will be invoked.

## Conversation Examples

### Example 1: Simple Water Box

**Your prompt**:
```
Create a packmol input for a cubic water box with 1000 molecules
```

**Claude Code response**:
Claude Code will generate a Packmol input file with:
- Proper tolerance (2.0 Å for all-atom)
- 40×40×40 Å box dimensions
- 1000 water molecules
- Output file specification

Then offer to run it for you.

### Example 2: Protein Solvation

**Your prompt**:
```
Solvate my protein.pdb with water and add 0.15 M NaCl
```

**Claude Code response**:
Claude Code will:
1. Read your protein structure
2. Calculate appropriate box size
3. Determine number of water molecules needed
4. Calculate Na+ and Cl- ions for neutrality and concentration
5. Generate complete Packmol input with fixed protein position
6. Offer to run and validate

### Example 3: Interface System

**Your prompt**:
```
Build a water/benzene interface with periodic boundary conditions
```

**Claude Code response**:
Claude Code will:
1. Request benzene.pdb if not available (or offer to create it)
2. Calculate molecule counts for proper density in each phase
3. Set up plane constraints for interface (z=0)
4. Configure periodic boundary conditions
5. Generate input file with clear documentation

### Example 4: Custom Mixture

**Your prompt**:
```
Pack 500 ethanol and 1500 water molecules in a 50 Å cubic box
```

**Claude Code response**:
Claude Code will:
1. Verify molecule files exist
2. Calculate expected density
3. Generate input with both molecule types
4. Use appropriate constraints (both inside box)
5. Add comments about molar ratio

### Example 5: Troubleshooting

**Your prompt**:
```
Help me fix my packmol input, it's not converging
```

**Claude Code response**:
Claude Code will:
1. Read your input file
2. Analyze potential issues (density, constraints, tolerance)
3. Suggest specific fixes
4. Modify the file with your permission
5. Re-run and verify

## Code Examples

### Simple Water Box

**Input file** (`simple_box.inp`):
```text
tolerance 2.0
filetype pdb
output water_box.pdb

structure water.pdb
  number 1000
  inside box 0. 0. 0. 40. 40. 40.
end structure
```

**Run**:
```bash
packmol < simple_box.inp
```

**Output**: `water_box.pdb` with 3000 atoms (1000 water molecules)

### Binary Mixture (Water/Ethanol)

**Input file** (`mixture.inp`):
```text
tolerance 2.0
filetype pdb
output mixture.pdb

structure water.pdb
  number 800
  inside box 0. 0. 0. 40. 40. 40.
end structure

structure ethanol.pdb
  number 200
  inside box 0. 0. 0. 40. 40. 40.
end structure
```

**Run**:
```bash
packmol < mixture.inp
```

**Output**: `mixture.pdb` with 3600 atoms (800 water + 200 ethanol molecules)

### Liquid-Liquid Interface

**Input file** (`interface.inp`):
```text
tolerance 2.0
filetype pdb
output interface.pdb
pbc -20. -20. -30. 20. 20. 30.

structure water.pdb
  number 1000
  below plane 0. 0. 1. 0.
  chain W
end structure

structure benzene.pdb
  number 220
  above plane 0. 0. 1. 0.
  chain B
end structure
```

**Run**:
```bash
packmol < interface.inp
```

**Output**: `interface.pdb` with clear water/benzene interface at z=0

## Integration Examples

### Example 1: Create and Run Workflow

```bash
# Start conversation in Claude Code:
"I need a water box with 1500 molecules in a 45 Å cube"

# Claude Code generates input file
# Offer to run it - accept

# Claude Code runs:
packmol < water_box.inp

# Claude Code validates:
"Success! Generated water_box.pdb with 4500 atoms.
 Density: 1.02 g/cm³ (target: 1.0 g/cm³)"
```

### Example 2: Read, Modify, Run Workflow

```bash
# You have an existing input file:
cat my_system.inp

# Ask Claude Code:
"Double the number of ethanol molecules in my_system.inp"

# Claude Code uses Read tool to examine file
# Uses Edit tool to modify 'number' parameter
# Runs Packmol and validates new density
```

### Example 3: Multi-Step Protein Solvation

```bash
# Step 1: Analyze protein
"My protein is in protein.pdb, give me its dimensions"

# Claude Code: Reads structure, calculates dimensions

# Step 2: Setup solvation
"Solvate it with 15 Å padding and add NaCl to 0.15 M"

# Claude Code:
# - Calculates box size
# - Determines water count
# - Calculates ions for neutrality + concentration
# - Generates input

# Step 3: Run and validate
# Claude Code runs Packmol, checks density, verifies no overlaps
```

### Example 4: Iterative Optimization

```bash
# Initial attempt:
"Create a water/chloroform interface"

# Claude Code generates input

# Issue: Too few chloroform molecules
"The chloroform phase is too sparse, use 300 molecules"

# Claude Code edits file, re-runs, validates new density

# Issue: Interface mixing
"Add a 5 Å gap between phases at the interface"

# Claude Code adjusts plane constraints with offset
```

### Example 5: Validation Workflow

```bash
# Run Packmol via Claude Code
"Create and run a benzene/water mixture"

# Claude Code:
# 1. Generates input file
# 2. Runs: packmol < benzene_water.inp
# 3. Checks output for success message
# 4. Validates: "Total atoms: 5640 ✓"
# 5. Checks density: "Water: 1.01 g/cm³, Benzene: 0.88 g/cm³ ✓"
# 6. Visualizes interface: "Clear phase separation at z=0 ✓"
```

## Workflow Tutorials

### Tutorial 1: Creating Your First System

**Goal**: Create a simple water box using Claude Code

**Step 1**: Start a conversation in Claude Code:
```
Create a packmol input for a water box
```

**Step 2**: Claude Code will ask for specifications:
- Box size or molecule count
- Output filename

**Step 3**: Provide your requirements:
```
Use 1000 molecules in a 40 Å cube, output to water_box.pdb
```

**Step 4**: Claude Code generates the input file and displays it:
```text
tolerance 2.0
filetype pdb
output water_box.pdb

structure water.pdb
  number 1000
  inside box 0. 0. 0. 40. 40. 40.
end structure
```

**Step 5**: Run Packmol:
```
Please run it
```

**Step 6**: Review results:
- Claude Code confirms successful completion
- Shows atom count and density
- Offers to visualize or validate further

**Key Learnings**:
- Natural language input → structured Packmol file
- Automatic parameter calculation
- Integrated validation

### Tutorial 2: Solvating a Protein

**Goal**: Solvate a protein with water and ions for MD simulation

**Step 1**: Prepare your protein structure (e.g., `protein.pdb`)

**Step 2**: Start conversation:
```
Solvate my protein with water and add salt
```

**Step 3**: Claude Code will request:
- Protein filename
- Salt concentration
- Solvent shell thickness

**Step 4**: Provide specifications:
```
Use protein.pdb, add 0.15 M NaCl, 15 Å padding
```

**Step 5**: Claude Code analyzes the protein:
```
Reading protein.pdb...
- 2456 atoms
- Dimensions: 32.5 × 28.3 × 41.2 Å
- Charge: +4 e

Calculating solvation:
- Box size: 63 × 58 × 71 Å
- Water molecules: ~6500
- Na+ ions: 10 (4 for neutrality + 6 for concentration)
- Cl- ions: 6
```

**Step 6**: Review generated input:
```text
tolerance 2.0
filetype pdb
output solvated_protein.pdb

structure protein.pdb
  number 1
  fixed 0. 0. 0. 0. 0. 0.
  center
end structure

structure water.pdb
  number 6500
  inside box -15. -15. -15. 47.5 43.3 56.2
end structure

structure SOD.pdb
  number 10
  inside box -15. -15. -15. 47.5 43.3 56.2
end structure

structure CLA.pdb
  number 6
  inside box -15. -15. -15. 47.5 43.3 56.2
end structure
```

**Step 7**: Run and validate:
```
Run packmol and check the density
```

**Step 8**: Claude Code confirms:
```
Running packmol...
✓ Success: 21,966 atoms generated
✓ Density: 1.01 g/cm³ (water)
✓ No overlaps detected
✓ Ions distributed throughout water phase
```

**Key Learnings**:
- Automatic charge calculation for ion neutrality
- Concentration-based ion counting
- Box size calculation from protein dimensions
- Integrated validation workflow

### Tutorial 3: Building an Interface System

**Goal**: Create a water/benzene liquid-liquid interface

**Step 1**: Start conversation:
```
I need a water/benzene interface system
```

**Step 2**: Claude Code checks for required files:
```
Checking for benzene.pdb...
Found ✓

Checking for water.pdb...
Found ✓
```

**Step 3**: Specify system parameters:
```
40×40×60 Å box, interface at z=0, periodic boundaries
```

**Step 4**: Claude Code calculates molecule counts:
```
Water phase (z < 0): 48,000 Å³
- Target density: 1.0 g/cm³
- Water molecules: 1000

Benzene phase (z > 0): 48,000 Å³
- Target density: 0.88 g/cm³
- Benzene molecules: 220
```

**Step 5**: Review generated input:
```text
tolerance 2.0
filetype pdb
output benzene_water.pdb
pbc -20. -20. -30. 20. 20. 30.

structure water.pdb
  number 1000
  below plane 0. 0. 1. 0.
  chain W
end structure

structure benzene.pdb
  number 220
  above plane 0. 0. 1. 0.
  chain B
end structure
```

**Step 6**: Run the system:
```
Please run packmol and verify the interface
```

**Step 7**: Claude Code validates:
```
Running packmol...
✓ Success: 5,640 atoms

Verifying interface:
✓ Water atoms: z < 0 (range: -29.8 to -0.5 Å)
✓ Benzene atoms: z > 0 (range: 0.3 to 29.9 Å)
✓ Clear interface at z=0
✓ No gap between phases
✓ Densities: Water 1.02 g/cm³, Benzene 0.89 g/cm³
```

**Step 8**: (Optional) Visualize:
```
Can you show me the interface in a visualization script?
```

Claude Code generates a Python VMD/PyMOL script to visualize the system.

**Key Learnings**:
- Plane constraint syntax (below/above plane)
- Periodic boundary condition setup
- Chain identifiers for different phases
- Interface validation workflow

### Tutorial 4: Troubleshooting Failed Runs

**Goal**: Debug and fix a failing Packmol input

**Step 1**: Attempt to run your failing input:
```
My packmol run failed, can you help fix it?
```

**Step 2**: Provide the input file or path:
```
It's in failed_system.inp
```

**Step 3**: Claude Code reads and analyzes:
```
Reading failed_system.inp...

Detected issues:
1. Molecule density too high (2.5 g/cm³)
   - Expected: ~1.0 g/cm³ for water
   - Current: 2500 molecules in 40×40×40 Å box

2. Tolerance too small for system size
   - Current: 1.0 Å
   - Recommended: 2.0-2.5 Å for all-atom

3. Missing 'output' parameter
```

**Step 4**: Claude Code proposes fixes:
```
Suggested fixes:
1. Reduce water molecules to 1000-1200
2. Increase tolerance to 2.0
3. Add 'output system.pdb'

Shall I apply these fixes?
```

**Step 5**: Approve fixes:
```
Yes, please fix it
```

**Step 6**: Claude Code edits the file and re-runs:
```
Applied fixes:
✓ Reduced molecules to 1000
✓ Increased tolerance to 2.0
✓ Added output specification

Running packmol...
✓ Success: 3000 atoms generated
✓ Final violations: < 0.01
✓ Density: 1.02 g/cm³
```

**Key Learnings**:
- Automatic error diagnosis
- Parameter optimization suggestions
- Safe file editing with approval
- Iterative improvement workflow

## Skill Capabilities Reference

### Input File Generation
- Simple boxes and pure solvents
- Binary and ternary mixtures
- Protein solvation with ions
- Liquid-liquid and liquid-vapor interfaces
- Complex geometries (spheres, cylinders, ellipsoids)
- Membrane systems
- Nanotubes and pores

### Constraint Design
- Box constraints (rectangular regions)
- Sphere constraints (spherical regions)
- Cylinder constraints (cylindrical regions)
- Plane constraints (for interfaces)
- Ellipsoid constraints
- Atom-specific constraints
- Rotation constraints
- Fixed positioning

### Calculations
- Molecule counts from target density
- Box size from protein dimensions
- Ion counts for charge neutrality
- Salt concentrations
- Molar ratios for mixtures
- Solvent shell thickness

### Troubleshooting
- Density optimization
- Convergence issues
- Overlap detection
- Constraint conflict resolution
- File format validation
- Error diagnosis

### Optimization
- Tolerance adjustment
- Iteration limit tuning
- Distance scaling
- Seed selection for reproducibility
- Restart file strategies

## Tips & Best Practices

### Effective Prompting

**Be specific about parameters**:
```
✓ Good: "Create a water box with 1500 molecules in a 45 Å cubic box"
✗ Less clear: "Make a water system"
```

**Provide context when possible**:
```
✓ Good: "Solvate my protein for GROMACS simulation with CHARMM36 force field"
✓ Less clear: "Solvate a protein"
```

**Specify your goal**:
```
✓ Good: "Build a water/octanol interface for partition coefficient calculation"
✓ Less clear: "Create an interface"
```

### Common Workflows

**1. Quick Prototyping**
```
"Test a water/ethanol mixture with 20% ethanol, 40 Å box"
→ Claude Code generates input
→ Run and validate
→ "Try 30% ethanol"
→ Iterate rapidly
```

**2. Production Systems**
```
"I need a solvated protein for MD"
→ Claude Code sets up complete system
→ "Add 0.15 M KCl instead of NaCl"
→ "Increase padding to 20 Å"
→ Finalize and run
```

**3. Method Development**
```
"Create a spherical water droplet"
→ "Add a surfactant layer"
→ "Put it in vacuum"
→ "Calculate surface tension"
→ Build complex systems step-by-step
```

### Tips for Complex Systems

**Start simple, then add complexity**:
```
1. First: Simple water box
2. Then: Add one solute
3. Then: Add ions
4. Finally: Add membrane or interface
```

**Use validation at each step**:
```
After each change: "Check the density and look for overlaps"
```

**Save intermediate configurations**:
```
"Save the current state to intermediate.pdb before adding more molecules"
```

### Integration with MD Workflows

**GROMACS**:
```
"Generate a packmol input compatible with GROMACS"
→ Claude Code uses appropriate file format and atom naming
```

**AMBER**:
```
"Setup for AMBER with TIP3P water"
→ Claude Code uses AMBER-compatible water structure
```

**LAMMPS**:
```
"Create input for LAMMPS simulation"
→ Claude Code generates appropriate file format
```

## File Structure Reference

```
skill_packmol/
├── .claude/
│   └── skills/
│       └── packmol/
│           ├── SKILL.md                    # Main skill documentation
│           ├── examples/                   # Example input files
│           │   ├── basic/                  # Simple boxes and mixtures
│           │   │   ├── simple_box.inp
│           │   │   ├── mixture.inp
│           │   │   └── README.md
│           │   ├── solvation/              # Protein solvation
│           │   │   ├── water_box.inp
│           │   │   ├── protein_solvation.inp
│           │   │   └── README.md
│           │   ├── interface/              # Liquid interfaces
│           │   │   ├── liquid_liquid.inp
│           │   │   ├── benzene_water.inp
│           │   │   └── README.md
│           │   └── advanced/               # Complex systems
│           ├── templates/                  # Starting templates
│           │   ├── basic_template.inp
│           │   ├── solvation_template.inp
│           │   └── interface_template.inp
│           ├── scripts/                    # Helper scripts
│           │   ├── generate_input.py
│           │   ├── validate_input.py
│           │   ├── check_overlaps.py
│           │   ├── analyze_density.py
│           │   └── solvate_helper.py
│           └── references/                 # Detailed documentation
│               ├── constraints.md
│               ├── parameters.md
│               ├── file_formats.md
│               └── troubleshooting.md
├── benzene.pdb                             # Example molecule structures
├── water.pdb
├── ethanol.pdb
└── README.md                               # This file
```

## Additional Resources

### Documentation
- **[SKILL.md](.claude/skills/packmol/SKILL.md)** - Complete skill documentation
- **[Examples](.claude/skills/packmol/examples/)** - Detailed example README files
  - [Basic Examples](.claude/skills/packmol/examples/basic/README.md)
  - [Solvation Examples](.claude/skills/packmol/examples/solvation/README.md)
  - [Interface Examples](.claude/skills/packmol/examples/interface/README.md)
- **[Reference Documentation](.claude/skills/packmol/references/)** - In-depth references

### Official Packmol Resources
- [Packmol User Guide](https://m3g.github.io/packmol/userguide.shtml)
- [Packmol Examples](https://m3g.github.io/packmol/examples.shtml)
- [Packmol GitHub](https://github.com/m3g/packmol)
- [Packmol Paper](https://doi.org/10.1002/jcc.21224) - Martínez et al. J Comput Chem 2009

### Helper Scripts

The skill includes Python scripts for automation:

```bash
# Generate inputs programmatically
python .claude/skills/packmol/scripts/generate_input.py --help

# Validate input before running
python .claude/skills/packmol/scripts/validate_input.py input.inp

# Check for overlaps in output
python .claude/skills/packmol/scripts/check_overlaps.py output.pdb

# Analyze system density
python .claude/skills/packmol/scripts/analyze_density.py output.pdb

# Automatic protein solvation
python .claude/skills/packmol/scripts/solvate_helper.py protein.pdb --shell 15.0
```

## Getting Help

If you need help with the Packmol skill in Claude Code:

1. **Start with natural language**: Just describe what you want to build
2. **Ask for explanations**: "Explain the plane constraint syntax"
3. **Request examples**: "Show me an example of protein solvation"
4. **Troubleshoot**: "My Packmol run failed, can you help?"
5. **Iterate**: "Try with more molecules" or "Use a larger box"

Claude Code will guide you through the process, explain concepts, and help you successfully build your molecular simulation systems.

---

**Happy Simulations! 🧪**

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Ackonwledge
This package is developed alongside the AI coding tool.