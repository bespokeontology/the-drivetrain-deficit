# The Drivetrain Deficit

**Why Apple’s Neural-Compute Advantage Is Brute-Force Compensation for an Inferior Mobile AI Architecture**

## Abstract
The mobile industry evaluates AI performance through peak component specifications (TOPS, core counts, parameter counts). These metrics describe theoretical capacity, not system efficiency. This paper argues that Apple’s neural-compute advantage is technically incomplete because it describes the engine while concealing the drivetrain. For sustained voice-first AI workloads, Huawei’s HarmonyOS NEXT architecture consumes less total energy, generates less waste heat, and maintains more consistent performance by treating AI as a system-level intent layer rather than a sandboxed application.

## Read the Full Paper
👉 **[Read the full technical analysis here (`paper.md`)](./paper.md)**

## Key Claims
1. Peak neural throughput is a poor proxy for sustained voice-AI efficiency.
2. iOS imposes a heavier orchestration burden (middleware tax) than HarmonyOS NEXT.
3. Apple's cloud routing creates a "radio tax" that degrades mobile performance.
4. Huawei's weaker silicon forces better systems-level engineering and source-level thermal reduction.

## Falsification
This paper is intended to be a living technical argument. If you have empirical data, thermal telemetry, or network traces that contradict the implementation claims, please open an Issue or submit a Pull Request. 

## License
Released under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
