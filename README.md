# PHYSX Mobile

A mobile-first engineering physics toolkit built with Expo and React Native.

## Current MVP (0.1)

- Dark, technical mobile interface
- Offline-ready local calculations
- Linear kinematics calculator (constant acceleration)
- Ideal DC Ohm's law and electrical power calculator
- Ideal projectile motion model
- SI units and explicit model assumptions
- No AI features, accounts, or network dependency

## Run locally

1. Install Node.js (LTS) and Git.
2. Install dependencies:

   ```bash
   npm install
   ```
3. Start Expo:

   ```bash
   npx expo start
   ```
4. Install Expo Go on your phone and scan the QR code, or use an iOS/Android simulator.

## Project structure

```text
physx-mobile/
├── App.tsx
├── app.json
├── package.json
├── tsconfig.json
├── README.md
└── .gitignore
```

## Engineering scope and limitations

The current calculations are educational/engineering utilities, not certified design software. They assume:
- Kinematics: constant acceleration in one dimension.
- Electrical: ideal DC resistive load; no AC impedance, harmonics, or power factor.
- Projectile motion: uniform gravity, no drag, same launch and landing elevation.

Before using results in safety-critical design, independently verify the model, inputs, units, and applicable codes/standards. Future modules should include dimensional checks, significant-figure controls, validated test vectors, and traceable equation references.

## Roadmap

- [ ] Unit system selector (SI / US customary)
- [ ] Dimensional analysis and input validation
- [ ] Calculation history and saved projects
- [ ] Circuit analysis (series/parallel networks, then AC)
- [ ] Torque, work, energy, momentum
- [ ] Interactive graph-based simulations
- [ ] Thermodynamics and fluid mechanics
- [ ] Advanced paid module entitlements (implemented only after core validation)

## GitHub

Create a repository named `physx-mobile`, then push this project:

```bash
git init
git add .
git commit -m "Initial PHYSX mobile MVP"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/physx-mobile.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.
