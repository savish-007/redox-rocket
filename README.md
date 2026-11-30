# Redox Rocket: Launch

An offline, interactive **Class 11 & 12 Chemistry** educational game built in plain **HTML, CSS, and JavaScript** ([index.html](index.html)). Students fuel and launch a rocket across three planets by solving **15 balanced redox reactions** step by step.

---

## What the Game Teaches

1. **Balancing Redox Equations (Atoms & Charge):**
   - Predicting the chemically valid product of synthesis, metal-displacement, ionic, and acidic redox reactions while conserving both atom counts and total ionic charge (including polyatomic ions such as $\text{MnO}_4^-$ and $\text{Cr}_2\text{O}_7^{2-}$).
2. **Oxidation vs. Reduction & Oxidation Numbers:**
   - Identifying which species is **oxidised** (oxidation number increases, loses electrons, acts as the **reducing agent**) and which is **reduced** (oxidation number decreases, gains electrons, acts as the **oxidising agent**).
3. **Quantitative Electron Transfer:**
   - Connecting oxidation-number changes to the exact number of electrons ($2\,e^-$, $4\,e^-$, $5\,e^-$, or $6\,e^-$) transferred from the oxidised species to the reduced species in each balanced equation.
4. **Concept Retention via Immediate Feedback & Explanations:**
   - Every mistake gives targeted diagnostic feedback (why atom/charge balance or oxidation-state direction failed), and every completed or timed-out round ends with a **Reaction Explained** summary card.

---

## How the Game Teaches (Gameplay Flow)

### 1. 3D Rocket Inspection & Liftoff (`#dash`)
- Players start on an interactive **3D software-rendered rocket** dashboard (drag to rotate) whose exhaust displays real propellants and combustion products ($\text{H}_2$, $\text{O}_2$, $\text{H}_2\text{O}$, $\text{CO}_2$, $\text{Al}_2\text{O}_3$, etc.).
- Pressing **Launch** ignites the rocket and transitions to the mission planet, where the rocket touches down with a **`⚠ Low on fuel!`** alert.

### 2. Centered 4-Stage Mission Console (`#questionCard`)
Each mission runs on a **60-second countdown** (pulsing red with audio pips at $\le 10\,\text{s}$) and unlocks four sequential stages:

| Stage | Player Action | Learning & Feedback Mechanics | Score & Fuel |
| :--- | :--- | :--- | :--- |
| **Stage 1: Product** | Choose the balanced product from 4 animated **Fuel Cells** | Wrong picks trigger a **UFO scientist abduction**, deduct points, explain atom/charge balance, and **reshuffle the canisters** so players must read formulas rather than memorize positions. | `+50` / `−10` · **33% fuel** |
| **Stage 2: Oxidised / Reduced** | Drag (or tap/keyboard-select) the 2 **Chemical Jars** into **Oxidised** or **Reduced** | Correct drops tilt and pour glowing liquid into the chamber while showing the exact oxidation-number shift (e.g., `Fe: +2 → +3`). Wrong drops trigger a **`💥` reaction blast** and **shuffle the remaining jars and zones**. | `+25` each / `−5` · **66% fuel** |
| **Stage 3: Fire Electrons** | Click **⚡ Fire Electrons** | Fires the exact balanced count of `e⁻` particles (`2`, `4`, `5`, or `6`) across a `1 s` flight from **Oxidised** to **Reduced**, updating `Electrons transferred: k of N` live as each lands. | `+50` · **100% fuel** |
| **Stage 4: Launch** | Click **🚀 Launch Rocket** | Stops the timer, scrolls to the top, launches the rocket off the planet, and opens the **Reaction Explained** modal before moving to the next mission/planet. | Advances round |

### 3. Built-In Scaffolds & Motivation
- **Stage-Specific Clues (`💡 Mission Clue`):** Every question includes a collapsible clue tailored to the active stage (Stage 1 atom/charge check, Stage 2 oxidation-number rule, Stage 3 electron count) without giving away the answer outright.
- **Post-Round Reaction Explained Popup:** After every mission, students review the balanced equation, oxidised/reduced species with oxidation-state arrows, electron count, and a short real-world or NCERT-aligned takeaway.
- **Top-Right Leaderboard (`#leaderboardCard`):** Tracks the top 5 high scores locally on the device (`localStorage`).
- **Offline Space Music & SFX (`AudioFX`):** Synthesized in real time via the browser's Web Audio API (with a `🔊` / `🔇` mute toggle in the top header).

---

## 15-Reaction Progression

- **Level 1 — Planet Ferrox (*Everyday & Metal Reactions*):**
  1. $2\text{H}_2 + \text{O}_2 \to 2\text{H}_2\text{O}$ ($4\,e^-$)
  2. $2\text{Na} + \text{Cl}_2 \to 2\text{NaCl}$ ($2\,e^-$)
  3. $\text{Zn} + \text{CuSO}_4 \to \text{ZnSO}_4 + \text{Cu}$ ($2\,e^-$)
  4. $\text{Fe} + \text{CuSO}_4 \to \text{FeSO}_4 + \text{Cu}$ ($2\,e^-$)
  5. $2\text{Mg} + \text{O}_2 \to 2\text{MgO}$ ($4\,e^-$)
- **Level 2 — Planet Glacia (*Displacement & Ionic Redox*):**
  6. $2\text{Al} + \text{Fe}_2\text{O}_3 \to 2\text{Fe} + \text{Al}_2\text{O}_3$ ($6\,e^-$)
  7. $\text{Cu} + 2\text{AgNO}_3 \to \text{Cu(NO}_3)_2 + 2\text{Ag}$ ($2\,e^-$)
  8. $\text{Pb} + \text{CuSO}_4 \to \text{PbSO}_4 + \text{Cu}$ ($2\,e^-$)
  9. $2\text{Fe}^{2+} + \text{Cl}_2 \to 2\text{Fe}^{3+} + 2\text{Cl}^-$ ($2\,e^-$)
  10. $\text{Zn} + 2\text{HCl} \to \text{ZnCl}_2 + \text{H}_2$ ($2\,e^-$)
- **Level 3 — Planet Verdis (*Oxidising Agents in Acid*):**
  11. $2\text{Fe}^{3+} + \text{Zn} \to 2\text{Fe}^{2+} + \text{Zn}^{2+}$ ($2\,e^-$)
  12. $\text{MnO}_2 + 4\text{HCl} \to \text{MnCl}_2 + \text{Cl}_2 + 2\text{H}_2\text{O}$ ($2\,e^-$)
  13. $5\text{Fe}^{2+} + \text{MnO}_4^- + 8\text{H}^+ \to 5\text{Fe}^{3+} + \text{Mn}^{2+} + 4\text{H}_2\text{O}$ ($5\,e^-$) *(uses balanced $5\text{Fe}^{2+}$ so total charge $+17$ matches on both sides)*
  14. $\text{Cr}_2\text{O}_7^{2-} + 6\text{Fe}^{2+} + 14\text{H}^+ \to 2\text{Cr}^{3+} + 6\text{Fe}^{3+} + 7\text{H}_2\text{O}$ ($6\,e^-$)
  15. $\text{Pb} + \text{PbO}_2 + 2\text{H}_2\text{SO}_4 \to 2\text{PbSO}_4 + 2\text{H}_2\text{O}$ ($2\,e^-$)

---

## How to Run Offline

Open [index.html](index.html) directly in any modern desktop or mobile browser (`file://` supported, zero external libraries or internet connection required).
