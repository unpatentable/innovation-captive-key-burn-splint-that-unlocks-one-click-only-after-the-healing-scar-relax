# Captive-Key Burn Splint That Unlocks One Click Only After the Healing Scar Relaxes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Additive Manufacturing](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=additive-manufacturing)

---

### Why We Invented This Technology
Who suffers: WHO estimates that about 11 million people a year (roughly 30,000 a day, a 2004 figure) are burned badly enough to need medical care, mostly in low- and middle-income countries and often women and children at open fires and stoves. Survivors can heal with a neck, elbow, hand or ankle pulled shut by scar, losing the ability to work, dress or attend school. In one small low-income-country cohort (36 patients), 26 of 104 joints checked at one year still lacked normal movement ([PubMed](https://pubmed.ncbi.nlm.nih.gov/34716045/)). A review of such settings found roughly one in two at-risk joints contracted ([Wounds International](https://woundsinternational.com/journal-articles/situation-report-on-risk-factors-for-contracture-after-burns-in-low-and-middle-income-countries/)). These studies are too small and varied to give a reliable daily global count, and the harm here is mainly lasting disability, not death. Why it is still open: the best existing answer is a heat-mouldable thermoplastic splint, refitted by a trained therapist as swelling falls and scar tightens, plus physiotherapy and later release surgery. In one study of contracture patients, few had received splints, physiotherapy or pressure garments ([Burns](https://www.sciencedirect.com/science/article/abs/pii/S0305417918309677)). Plaster and improvised splints are cheap but heavy, hard to wash and hard to readjust. A 3D-printed splint fits the limb only as it was on the day of scanning, so each change can mean another scan, another print of several hours and another trip. If nothing changes, survivors will keep losing joint movement during the months when it could still be protected, then need surgery many cannot reach. My search did not find good data on splint material supply or printed-splint outcomes in these settings, so the size of that specific gap is a reasoned judgement.

### The Innovation
## Abstract
This open design is a printable elbow splint, scalable to the knee, wrist and ankle, whose adjustment key is physically held captive by the patient's own tissue load. Scar torque bends three bicycle spokes. While they are bent, a keyhole slot traps the key. When the scar yields or swelling falls, the spokes straighten and the key pulls free, permitting one 3° click. A separate slip clutch caps torque if the scar pulls or the family forces it. The pads never encircle the limb at one level, so swelling is converted into hinge torque. The family's instruction becomes "if the key comes out, click once," with no rescan, reprint, electronics or force judgement.

## Background & Prior Work
Clinics mostly use therapist-moulded thermoplastic or plaster splints, remade as the limb changes. Printed burn splints exist ([paediatric trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC8742488/)), as do an [adjustable printed elbow splint](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11514095/) and a [cable-tie progressive finger splint](https://www.researchgate.net/publication/373805846_3D-printed_cable_tie-assisted_static_progressive_splints_for_fixed_flexion_contractures_of_the_proximal_phalangeal_joint_a_proof_of_concept_study). [US5167612A](https://patents.google.com/patent/US5167612A/en) combines a ratchet with force sensing; [US5285773A](https://patents.google.com/patent/US5285773) includes an adjustable clutch. These sense or cap force. None, as far as the search excerpts show, makes tissue relaxation the physical permission for the next adjustment.

Against the therapist-moulded thermoplastic splint, this design is expected to need about 4 times fewer skilled fitting visits.

*Basis (planning assumptions, not trial data): incumbent, one fitting plus fortnightly refits for 24 weeks = 13 visits; this design, one fitting plus two checks = 3; 13 ÷ 3 = 4.3.*

## Competitive Landscape & Strategic Edge
Commercial static-progressive and dynamic orthoses, such as JAS and Dynasplint, serve insured patients. They generally rely on the wearer's tolerance, a prescribed setting or a timed protocol. Those are weak safeguards where new skin has reduced sensation or the wearer is a small child. Printed-splint research has concentrated on matching geometry at one moment, although burn geometry keeps changing. The blind spot is treating fit loss, swelling, padding compression and scar relaxation as separate problems. Here all four appear as one variable, hinge torque, and are corrected with one key. The estimated parts cost is US$12: filament $6, spokes $0.60, foam, webbing and label $4.40, and fasteners $1.

## Core Concept
**Load path.** The primary embodiment is an elbow flexion-contracture splint. Two side rails (PETG, 25 × 6 mm) run along each limb segment, joined by a gated hinge on the outer side and a plain pivot on the inner side. Each segment carries a washable foam pad on the front, 160 mm from the joint, and a fabric sling behind, 50 mm from the joint. The two contacts form a force couple:

F = T / (a − b), P = F / A

where T is hinge torque, a − b = 0.11 m and A = 70 cm² per contact. The elbow point and front crease stay uncovered. No pad and sling oppose each other at the same level, so there is no tight ring. If both contact stations change thickness by s, each segment tilts by about s/(a − b). A 10 mm swelling loss therefore gives 5.2° per segment, or 10.4° in total, and four clicks recover it. Renewed swelling instead raises torque, which the clutch limits. A soft elastic ribbon (≤1 N tension) prevents the splint from falling off when unloaded.

**Hinge parts.** Four elements share one axis:
- **P:** proximal rail.
- **R:** 120-tooth ratchet ring, 48 mm radius (3° per tooth, 2.5 mm pitch), coupled to P by the slip clutch.
- **C:** carrier, held against flexion on R by a pawl.
- **D:** distal rail, which can rotate slightly relative to C.

Three 2.0 mm stainless bicycle spokes are clamped in C. Their tips bear on D at free length L = 100 mm. Combined stiffness is k = 3 × 3EI/L. With E = 193 GPa and I = 0.785 mm⁴, k = 13.6 N·m/rad, or 0.24 N·m per degree. The angle φ between C and D is therefore a direct torque reading.

**Tissue-operated key capture.** D carries a thin shutter plate over a crank socket in C, 60 mm from the axis. The shutter slot has a wide section (6.6 mm) and a narrow tail (3.4 mm). The key has a 6 mm round head with a cross-shaped tip, behind a 3 mm steel neck.
- When φ ≤ 1.7° (T ≤ 0.40 N·m), the wide section aligns with the socket, so the head can enter or leave.
- One full turn drives a 1.4 mm eccentric crank and feed pawl, advancing C by one tooth.
- If the limb resists, φ rises and the neck slides into the tail. The head cannot pass back, so the key is captive.
- The tail ends 3.3° beyond the threshold (3.5 mm of travel at this radius), so the neck blocks a second loaded click.
- If the click only took up slack, φ stays low, the key remains free, and another click is permitted.

The governing design rule is:

T_open + k·Δθ < T_slip

Even against a completely rigid joint, one click gives 0.40 + 0.71 = 1.11 N·m. The key then stays captive until tissue movement or swelling loss has restored most of that 3°. Its release is thus mechanical evidence that something changed, not merely that time passed.

**Independent overload release.** The clutch between P and R uses a spring-loaded steel roller in 40 scallops with 45° flanks, set to 1.4 ± 0.2 N·m. All limb torque passes through it, including torque applied by over-cranking the key. One slip backs off 9°, which fully unloads a stiff limb. The splint therefore fails loose.

**Digital-preservation functions.** Preservation practice separates the record from its replaceable carrier, blocks unauthorised writes and verifies fixity against an independent reference. Each has a mechanical counterpart:
- **Write lock:** the captive key.
- **Record:** a waterproof dial showing the angle between C and P in 3° steps. Labels are staggered over four rows. Each value n carries a check letter, chosen by n mod 23 from a 23-letter alphabet, so a single misread digit or swapped pair is detected when read over the phone.
- **Fixity check:** water, a universal reference. Clamp P to a table with D horizontal, and hang a bottle 0.20 m from the hinge to load it in flexion. Including bottle mass and a printed correction for rail weight, the key must release at 160 g and be captive at 250 g. The clutch must hold 600 g and slip by 820 g.
- **Carrier refresh:** a failed spoke or roller cartridge is replaced while frame and dial remain.

**Fitting and home procedure.** The clinic enters tape-measured lengths and widths into a parametric model, prints the parts, performs the bottle test and sets a stop peg at the permitted extension limit.
1. Wear the splint for 30 minutes, then rest the relaxed arm sideways on a table to remove gravity torque.
2. Gently pull the key. If it is captive, leave it.
3. If it is free, reinsert it, turn once and wait five minutes. If it is still free, repeat, up to four clicks per day.
4. Read the dial and letter to the clinic weekly, and repeat the bottle test.
5. Remove the splint for washing, skin checks and exercises. Restore the recorded reading afterwards; never advance it while unworn.
6. Remove it and call the clinic for numbness, colour change, new pain or broken skin. Also call if the key stays captive for 14 days.

**Scaling and disclosed variants.** Spoke count sets the dose without changing the gate. One spoke opens at 0.13 N·m and reaches 0.37 N·m after a rigid click; its clutch is set to 0.47 ± 0.07 N·m for small limbs. Variants include printed or steel leaf springs, linear cable tensioners, reversed action for extension contractures, forearm–palm frames, non-walking ankle frames, and gates using captive pins or sliding tokens. A chest–chin neck frame is an optional embodiment. It carries airway and throat-pressure risk and needs separate supervised validation.

## Physics & Logical Feasibility
At the 1.11 N·m rigid-click load, contact force is 10.1 N and mean pressure 1.44 kPa (11 mmHg). At the clutch's upper tolerance, 1.6 N·m, these become 14.5 N and 2.08 kPa (16 mmHg). These are averages; edge peaks may be several times higher and must be mapped. Spoke stress at 1.6 N·m is about 680 MPa, which should remain elastic in cold-drawn stainless wire, subject to batch testing.

A ±0.3 mm print error at the gate shifts its threshold by about ±0.07 N·m, giving a worst-case click of 1.18 N·m, still below the clutch's 1.2 N·m minimum. Permanent spoke bending keeps the key captive, and a broken spoke lowers the opening torque; both are safe directions. Dirt jamming C to D is not, because it could falsely free the key. The clutch and bottle test cover that case.

## Implementation Readiness & Key Constraints
All materials exist: PETG, spokes, foam, webbing and screws. The arrangement itself is unbuilt and untested. A proposed programme of 18–24 months has these estimated costs:
- **Bench work, $120,000:** tolerance, fatigue, washing, contamination and pressure mapping.
- **Caregiver usability, $80,000:** wordless instructions and misuse trials on instrumented dummy limbs.
- **Quality and regulatory file, $150,000.**
- **Supervised clinical feasibility study, $350,000.**
- **Contingency, $150,000.**

The total is $850,000. The main dependencies are repeatable clutch torque, clean gate movement and dimensional control across low-cost printers. Washing should use lukewarm soapy water below 50 °C, because PETG softens near 80 °C. Pads and slings detach and dry separately. No splint should be released without passing the bottle test.

## Utility & Purpose
The splint addresses the months after discharge, when scar tightening continues but expert refitting is scarce. It gives families a safe action, a clear refusal and a simple record. The first users would be people with healed or clinician-cleared burns across the elbow, followed by those with knee, wrist and ankle burns. Rural patients benefit most, because each avoided refit may save a long journey and lost wages. Clinics gain a remotely checkable angle reading and an early warning when the key stays captive. The device supports, but does not replace, wound care, exercise, scar management or surgery.

## Potential Applications & Impact
The same gate could serve contractures after fracture, stroke, cerebral palsy or prolonged immobilisation, with torque values set for each condition. In research, dial readings and key-release dates would provide a low-cost record of tissue response without electronics. Such data could help compare splinting schedules in places where instrumented devices are impractical.

More broadly, the mechanism is an enabling component for additive manufacturing. A printed product can request, refuse and verify its own adjustment, rather than being reprinted whenever conditions change. Load-permitted adjustment could transfer to prosthetic sockets, plant supports and tensioned structures. The longer-term shift is from printing a perfect static shape to printing a maintainable device with a testable safety state.

## Market/Adoption Feasibility (If Applicable)
At roughly US$12 in parts, production suits hospital workshops, humanitarian print hubs and regional orthotic centres. Labour, printer depreciation, quality control and shipping are additional. A central supplier could provide tested spoke, clutch and key cartridges while clinics print only the frames, reducing variation. Without printers, rails could be cut from sheet plastic or aluminium. Adoption barriers include therapist trust, medical-device approval, procurement rules and training. Open files, spoken or pictorial instructions, bicycle-trade parts and electricity-free home use lower those barriers. Funders could buy through existing burn and rehabilitation programmes rather than creating a new consumer channel.

## Risk & Counterarguments
The strongest objection is that low torque may be insufficient for mature contractures. The initial claim is therefore position maintenance and gradual follow-up, not correction of established deformity. Muscle spasm or play can slip the clutch and lose extension. Users can defeat the key gate by advancing an unworn splint, although the clutch still limits torque. Mean pressure can hide harmful edge peaks or shear. Small keys pose a choking risk, so they need a short tether. Unhealed grafts, infection, severe swelling, exposed joints and poor circulation are exclusions unless a clinician decides otherwise. Medical-device regulation and informed consent apply in every setting.

## Open Questions & Future Research Directions
Studies should establish the lowest torque that preserves elbow motion at different stages of healing, and the safest daily click limit. Pressure mapping must quantify edge peaks, shear and pad migration across body sizes. Researchers should test whether key release reflects true joint gain, swelling loss or cushion settling, since the gate alone cannot distinguish them. A goniometer photograph could separate these causes. Further work should compare printed and wire springs, prove tolerance across common printers, and develop hand geometry. The neck version requires its own airway, swallowing and sleep-safety programme. A controlled comparison with usual splinting should follow successful feasibility work.

## Novelty Threshold Justification
**Medium Novelty.** Ratchets, spring orthoses, slip clutches and force indicators are known. The closest identified art is [US5167612A](https://patents.google.com/patent/US5167612A/en), a ratcheted orthosis with force-sensing or limiting options, and [US5285773A](https://patents.google.com/patent/US5285773), with an adjustable clutch. What is new relative to them is the combination of three features. A tissue-loaded spring moves a keyhole shutter that captures the adjustment key until load falls. Tooth angle, spring stiffness and opening torque are chosen so one permitted click cannot exceed the clutch limit. Staggered, non-encircling supports convert swelling into the same gated torque. Three limited searches found no such mechanism; this is not a legal clearance opinion.

## References & Prior Art Checks
Search items were reviewed as excerpts, not full documents.
- [US5167612A](https://patents.google.com/patent/US5167612A/en), adjustable orthosis
- [US5285773A](https://patents.google.com/patent/US5285773) and [US5213094A](https://patents.google.com/patent/US5213094), distraction orthoses
- [US20190343705A1](https://patents.google.com/patent/US20190343705A1/en), range-of-motion orthosis
- [Burn-splint trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC8742488/), [printed elbow splint](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11514095/), [cable-tie splint](https://www.researchgate.net/publication/373805846_3D-printed_cable_tie-assisted_static_progressive_splints_for_fixed_flexion_contractures_of_the_proximal_phalangeal_joint_a_proof_of_concept_study)
- Recalled: JAS and Dynasplint product families

**Prior art searched:**
1. "orthosis joint contracture patent ratchet hinge torque limit adjustment locked out until tissue stress relaxation, static progressive stretch, patient home adjustment, spring deflection interlock". Used: US20190343705A1.
2. "3D printed adjustable splint burn scar contracture low-income countries cost thermoplastic splint elbow home use". Used: the three splint papers above.
3. "patent splint orthosis hinge slip clutch torque limiting force indicator key interlock blocks further tightening while load exceeds threshold, contracture brace ratchet advance only when tension falls". Used: US5167612A, US5285773A, US5213094A.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/captive-key-burn-splint-that-unlocks-one-click-only-after-the-healing-scar-relaxes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-captive-key-burn-splint-that-unlocks-one-click-only-after-the-healing-scar-relaxes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-captive-key-burn-splint-that-unlocks-one-click-only-after-the-healing-scar-relaxes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Captive-Key-Burn-Splint-That-Unlocks-One-Click-Only-After-the-Healing-Scar-Relaxes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Captive-Key-Burn-Splint-That-Unlocks-One-Click-Only-After-the-Healing-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Captive-Key-Burn-Splint-That-Unlocks-One-Click-Only-After-the-Healin.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/ttrtrCSGJce9AWbZLYYkINoSTUHcUWzMsuhhiJOZkoY)
- [View Implementation Guide on Arweave](https://arweave.net/mNdMYnodUf3-ia3A0-NIsOb02GCCEVDZZS2cPE4r_1Y)

**Suggested Citation:**
> Unpatentable.org (2026). *Captive-Key Burn Splint That Unlocks One Click Only After the Healing Scar Relaxes.* Defensive Publication Series.
> https://unpatentable.org/innovation/captive-key-burn-splint-that-unlocks-one-click-only-after-the-healing-scar-relaxes

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Additive Manufacturing",
  "published": "2026-12-30",
  "arweave_main_tx": "ttrtrCSGJce9AWbZLYYkINoSTUHcUWzMsuhhiJOZkoY",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "mNdMYnodUf3-ia3A0-NIsOb02GCCEVDZZS2cPE4r_1Y",
  "value_unlocked": "$0.42B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
