### Hi, I'm Ilya

I build AI-agent workflows that help research scientists turn open problems into working simulation code.

**Current project — coupled physics of a relativistic jet**

Five processes solved together in one computable scheme: MHD, particle acceleration, radiative transfer, pair production/annihilation and feedback. None of the 2024–2026 papers I checked does all five at once.

- Method: large-particle Monte Carlo with statistical weights instead of an energy grid
- Stack: Python + numba, overnight runs on ordinary office machines, not a cluster
- Process: one agent writes the code, a second one reviews every change, analytic benchmarks are re-derived independently before any result is trusted

**Earlier work**

- [t3n-adk-pilot](https://github.com/mrakgi/t3n-adk-pilot) — end-to-end walkthrough of the Terminal 3 ADK on testnet: 13 findings with reproductions

X: [@Mrakgi](https://x.com/Mrakgi)
