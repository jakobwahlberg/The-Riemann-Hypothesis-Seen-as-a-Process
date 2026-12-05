# Differentiation and the fine-structure constant

A synthesis of the work of 4–5 December 2026, which was a conversation between the author and an AI assistant (Claude). It is written so that someone who was not there can follow why each step was taken and how the result was reached.

## 1. What this document is

It describes a formula for a measured constant of physics, assembled from the pieces of a small philosophical framework called "differentiation". The formula uses no measured input and lands inside the current measurement.

It is a **fit, not a derivation**. The formula was found by trying readings of the framework and keeping the ones that landed. The readings kept were not arbitrary: each has a reason in the framework (section 10 gives them). But a reason is not a proof, and none of the reasons rules out the alternatives.

**Chance of a match by luck: between about 1 in 1,600 and a few per cent. Weak evidence.** Section 10 shows where those figures come from.

How to read it:

- Sections 2 to 4 give the question and the framework's rules.
- Sections 5 to 8 give the number, the formula and the comparison with measurement. They describe the formula; they do not explain it.
- Section 10 lists the choices that were not fixed in advance and what the other choices give.
- Section 11 says what would turn it into a derivation or sink it.
- Section 12 lists what else the framework gives from the same ingredients: several known results of physics, none of them new.

A reader should finish knowing both what was found and how little it yet proves.

## 2. The question

The fine-structure constant, written α, sets the strength of the electromagnetic pull between charged things. It is a pure number, with no units, and nobody knows why it has the value it has.

- It is usually quoted as its inverse, 1/α.
- The recommended measured value (CODATA 2022) is **137.035999177**, uncertain by 21 in the last two digits. That is 0.15 parts per billion.
- In the units physicists use for theory, the squared charge is 4πα. The 4π is the full sphere of directions. So the natural thing to compare a "share of the whole" with is **4πα = 0.0917012**.

## 3. The starting idea

The framework starts from one sentence:

> The whole cannot stay whole. It tells one direction apart from all the others, and whatever that makes must do the same.

The whole is not something that once existed and then split. It is a limit that every actual thing falls short of. Each part, taken as itself, is again a whole that cannot stay undivided, so there is always a further distinction to make. That repetition is what the framework calls differentiation.

A few words are used in a fixed sense.

| Word | Meaning here |
|---|---|
| The whole | The undivided limit. It has no preferred point or direction. It is never actual. |
| A break | One distinction made in the whole: one direction told apart. |
| Node | A coherent piece made by a break. |
| Range | The share of the whole a node can still cohere with. |
| Share | A fraction of the whole. All shares add up to one. |
| Instance | An attempt that falls outside the range. It becomes actual. Instances are what physics sees. |
| Tension | A twist that has not relaxed. In the framework it is the only form energy takes. |

## 4. The mechanics of differentiation

The starting sentence becomes a process with a handful of rules. This section walks through them once, because everything later is built from these pieces. The labels in brackets (P3, M4 and so on) are the rule numbers in the framework's axioms document.

### 4.1 The ledger

The whole counts as 1. At any moment it is split in two: what nodes hold, and what no node holds yet. The two always add up to 1. Nothing is ever spent. (P3)

### 4.2 An attempt has two outcomes

The node at the front of the process makes an attempt. An attempt is a number drawn evenly between 0 and 1, because nothing in the whole prefers one value to another. (M1)

- **Inside the node's range:** the attempt *coheres*. It becomes a new node, one level deeper.
- **Outside the range:** the attempt becomes an *instance*, something actual. It costs nothing and leaves the node exactly as it was, so the node simply tries again. (M3)

There are no other outcomes. (P11)

### 4.3 Funnelling: how the range is passed down

When a node with range r coheres, its child gets r / (1 + r) and the parent keeps the rest. This one rule is used at every level. (M4)

Starting from the whole, whose range is 1:

| Depth | Range of the front node | What it keeps after passing on | Instances it makes first, on average |
|---|---|---|---|
| 1 | 1/2 | 1/6 | 1 |
| 2 | 1/3 | 1/12 | 2 |
| 3 | 1/4 | 1/20 | 3 |
| … | … | … | … |

Two things to notice:

- The ranges are simply 1/2, 1/3, 1/4, … Each level is an equal share of everything above it.
- The amounts kept, 1/6 + 1/12 + 1/20 + …, add up to exactly 1/2. So the first half is taken up by structure, level by level, and is never used up at any finite depth.

### 4.4 One round, worked through

1. The whole passes 1/2 to the first node. Ledger: held 1/2, not held 1/2.
2. The node draws 0.8. That is outside its range of 0.5, so it is an instance. Nothing in the ledger changes.
3. The node draws 0.3. That is inside, so it coheres. The child gets 1/3 and the parent keeps 1/6. Held is still 1/2.
4. The child, with range 1/3, now draws. On average it makes two instances before it coheres in turn.

### 4.5 Structure and stuff

- A run of attempts down one line of nodes is a **stroke**.
- The nodes are **structure**: the scaffolding. The instances are **stuff**: what has become actual.
- Only a finished stroke counts as one actual event, made of all the instances along it.
- The framework's shares are therefore "pre-physics". Physics measures instances, not shares. This matters in section 10.

### 4.6 Rules about relation

- **Tether.** Every node stays connected to the whole it came from, through the line of nodes above it. (P7)
- **Self-resolution.** No node acts on another. Each only resolves itself. (P13)
- **Joining.** Strokes can connect, and connected strokes are one event. (P14)
- **No outside.** Parts exist only relative to each other and to the whole. (P2)

### 4.7 From shares to directions

A break picks a direction, not a place, because the whole has no places. (P4) So a range is a share of *directions*: the cone around a node's own direction inside which an attempt still coheres.

One geometric fact turns cones into shares. If a direction is chosen with nothing to prefer, the share of all directions within an angle t of a given one is sin²(t/2). This document calls it the **half rule**.

| Range | Cone angle |
|---|---|
| 1 (the whole) | 180°: every direction |
| 1/2 | 90°: half of all directions. This is the edge of coherence. |
| 1/3 | 70.53° |
| 1/4 | 60° |

The framework argues that there are exactly three independent directions, all alike until a break. That argument has not yet been independently checked.

### 4.8 Twist and tension

A tether can carry twist. In three directions, one full turn of twist cannot be undone, but two full turns can. (This is a known fact of geometry, often shown with a twisted belt.) Two consequences are used later:

- Relations turn at the **half-angle**: a thing must go round twice, 720°, to come back to where it started.
- A twist that has not relaxed is **tension**, and tension is the only form energy takes in the framework.

### 4.9 What is assumed

The framework has fifteen conceptual postulates and six mechanical ones. Each has a stated motivation, but none of them is derived from anything deeper, and some are choices (for example, which quantity is drawn evenly). Everything in this document inherits that.

## 5. The first number: k

**How it arises.** Before a break the whole is "equal among three" directions. A break tells one apart, and what carries on is "equal among two". Those two states are 35.26° apart. By the half rule, the share that no longer agrees is

k = (1 − √(2/3)) / 2 = **0.0917517**

Nothing was chosen to get this. It follows from three equal directions and the half rule.

**The same number from the mechanics.** The front node at depth 2 has range 1/3, a cone of 70.53° (section 4.7). Relations turn at the half-angle (section 4.8), which is 35.26°. The half rule at 35.26° gives k again.

**Why it was compared with α.** k is 0.055 % above 4πα. Read as a value of the constant, k gives 1/α = 136.9606, where the measurement gives 137.0360. That is close enough to notice and far too far to be right as it stands. The measurement is millions of times sharper than the difference.

So the question for these two days was whether the framework can account for that 0.055 % from its own rules.

## 6. The act and its parts

Before any arithmetic, the conversation settled what happens in one act of differentiation and what its parts are. The statements are the author's.

**The act.** The whole twists against itself. A twist cannot sit evenly in something round, so it gathers, and where it gathers the body narrows. It turns until it becomes two. One part departs. One part remains, tied to what it came from.

**The four components.**

| Component | What it is in the act | Share of the whole |
|---|---|---|
| Light | What comes off and leaves. It carries no tension. | the rest: 0.9082483 |
| Configuration | What stays. | k: 0.0917517 |
| …of which the constant as read | The part that has settled. | to be found |
| …of which energy | The tension that has not relaxed. | to be found |
| Gravity | The pull of that unrelaxed tension. | no share of its own |

**The key statement.** The author's sentence was: "Configuration takes our constant's part plus energy, light takes the rest."

This changed the question. The 0.055 % is not an error to be corrected. It is a part with a name: the energy held in the configuration. If everything relaxed, the constant would read k. It reads below k because something has not relaxed.

The remaining task was to find the size of that energy from the framework alone.

## 7. From the act to a formula

Three ideas give the formula. Each has a reason in the framework's terms. Each also had alternatives with reasons just as good, and the ones kept are the ones that fit. Section 10 sets the alternatives side by side.

**Idea 1: the energy is the constant's own act, taken twice.** The constant spread over the sphere of directions is c/4π, where c is the constant as read. An event needs something to come off and something to go back, so that share is taken twice: (c/4π)². The framework's log already identified this as the share an instance has by being in relation.

**Idea 2: one step, used at every level.** Funnelling (section 4.3) says something with range r passes on r/(1 + r). Read slightly more generally, an amount passing a level of range x arrives as the amount divided by (1 + x). The formula uses only this step.

**Idea 3: three levels, in the order of the act, and no last level.**

1. When one direction of three is told apart, two thirds lie along the rest: **2/3**.
2. The share that no longer agrees: **k**.
3. The constant taken twice: **(c/4π)²**.

Each passes through the one before. And because differentiation has no last level, the first rests on the last, so the three repeat without end.

**The formula.** With E the energy and c the constant as read:

- E = (c/4π)² / ( 1 + k / ( 1 + (2/3) / (1 + E) ) )
- c = k − E
- α = c / 4π

There is no adjustable number in it. The only ingredients are k, 2/3, the sphere and the step.

**Worked through once**, so the sizes can be seen:

| Step | Value |
|---|---|
| the constant taken twice, (c/4π)² | 0.0000532514 |
| the rest, 2/3, resting on the energy: (2/3)/(1 + E) | 0.666633 |
| k passed through that: k / 1.666633 | 0.0550521 |
| the constant-twice passed through that: 0.0000532514 / 1.0550521 | 0.0000504727 = E |
| the constant as read: k − E | 0.0917012368 |
| 1/α = 4π / 0.0917012368 | **137.035999198** |

The equation refers to itself (E and c appear on both sides), so it is solved by repeating the steps until the numbers stop changing. They settle within a few rounds.

## 8. The result against measurement

| Measurement | Value of 1/α | Formula minus measurement | In units of its uncertainty |
|---|---|---|---|
| CODATA 2022 | 137.035999177 (21) | +0.15 ppb | 1.0 |
| Rubidium recoil, 2020 | 137.035999206 (11) | −0.06 ppb | 0.7 |
| Electron magnetic moment, 2023 | 137.035999166 (15) | +0.23 ppb | 2.1 |
| Caesium recoil, 2018 | 137.035999046 (27) | +1.11 ppb | 5.6 |

"ppb" is parts per billion. All four values were checked against their sources (listed in section 14). The rubidium and caesium results disagree with each other by 5.4 of their combined uncertainties, which is a known open problem in the measurements.

For scale: with the three levels resting on nothing (no repetition), the formula gives 137.035999277, about five uncertainties away. With no levels at all, it gives 137.040147, thirty parts per million away.

## 9. How it was reached

The route matters as much as the result, because it shows how much searching went into it.

The work was a conversation. The author steered with short statements and corrections. The AI did the computing and, after each near match, audited the steps for coherence.

| Stage | What was tried | Outcome |
|---|---|---|
| 1 | Shapes: how much each new level overlaps the one it came from | Numbers drifted with depth and depended on arbitrary choices of shape. Set aside. |
| 2 | One step from the framework alone | Gives k at every level. Solid, but leaves the 0.055 %. |
| 3 | Hiding by finer levels; counting turns in place of directions; light meeting structure some acts apart | Each lowers k the right way, and each needs a count the framework does not give. |
| 4 | The author's split: the gap is energy, the tension left | Right in kind. The amount was still open. |
| 5 | A tower of levels with alternating signs | Came within 3 ppb. An audit found five incoherences, and it was withdrawn. |
| 6 | The pull as joining, as relaxing, as a twist, as the tip of a bubble relaxing | A seven-step version reached 0.5 parts per million. Its last step kept changing its justification. |
| 7 | The author's reminder: it is self-similar, and the simplest coherent version should be the right one | Led to the short formula of section 7. |

Two habits kept the work honest and are worth keeping:

- State the rule before computing, then compute once.
- After any near match, audit the steps for coherence. Several close results did not survive this.

## 10. Why this is a fit and not a derivation

A derivation would fix every choice before looking at the target, so that the rules could be read only one way. Here five choices were open.

**The choices were motivated, not arbitrary.** Each one kept has a reason in the framework or in the author's statements. This table gives the reason, and then what the reason leaves open.

| Choice | Why it was made | What the reason does not settle |
|---|---|---|
| "Taken twice" means squaring | The author's statement of the act: something comes off and something goes back. Both must happen for there to be an event. Shares in the framework are chances (section 4.2), and the chance of two things both happening is the product. The framework's log had already said light gets the tilt twice, and that the share an instance has by being in relation is a square. | Whether the two are independent, which is what multiplying assumes. If they were two parts of one thing, they would add. |
| The order: 2/3, then k, then the constant twice | It is the order of the act. First one direction of three is told apart, leaving 2/3 along the rest. Then the share that no longer agrees, k, falls out. Then the energy sits in what remains. The author's sequence was: configuration releases, light comes off, energy imbues, the pull back affects all. | Which level passes through which. The act gives a sequence in time. It does not say that "later" means "nested inside". |
| The chain loops | The framework's first rule: each part is again a whole that cannot stay undivided (section 3). So there is no last level, and a chain that stopped would be claiming one. The author's reminder was that it is self-similar. | Where the loop closes. Resting on the energy gives 137.035999198. Resting on the constant taken twice gives 137.035999194. |
| The energy is subtracted | The author's split: the configuration is the constant's part plus the energy. Shares add and nothing is spent (section 4.1). So the constant as read is k minus the energy. | Nothing further, once the split is accepted. But the split itself is the hypothesis. |
| The step is amount / (1 + x) | It is funnelling (section 4.3): a node with range r passes on r divided by (1 + r), the same at every level. The step keeps the division and lets the amount passing differ from the range it passes. | Funnelling as written only covers the case where the two are equal. The wider reading is an extension, not a quotation. |

The first choice stands apart from the other four. Squaring was not introduced for this formula. The half rule is itself a square, and the same squaring had already given the Bell limit and gravity's speed factor on 1 December (section 12). So it had a dated use before the target was in view.

So the honest description is this. Each choice had a reason before it was kept. But each reason left room for at least one other reading, and in every case it was the number that picked between them. The table below shows what the other readings give.

| Choice | What was kept | An equally natural alternative | What the alternative gives |
|---|---|---|---|
| What "taken twice" means | squaring | doubling | 1/α = 157.6 |
| The order of the levels | 2/3 below, k above | k below, 2/3 above | 137.0100 (190 ppm off) |
| Whether the chain loops | it rests on its own top | it rests on nothing | 137.035999277 (five uncertainties off) |
| How the energy is removed | subtracted, c = k − E | divided out, or scaled out | 136.9675 (500 ppm off) |
| The step itself | amount / (1 + x), a wider reading of funnelling | funnelling as written; or amount × (1 − x) | 137.0401 (30 ppm off); 137.0358 (1.7 ppm off) |

The loop is the clearest case. The version without it was tried first, missed by five uncertainties, and the loop was adopted afterwards.

**A test of how much the fit proves.** If the constant had some other value, could an equally well-told chain have been found for it? This was run with a fixed vocabulary: 17 numbers the framework uses, combined once or twice by the same step and by products (1,499 recognisable values), with 96 ways of reading what a target needs. For 20,000 arbitrary targets within 500 parts per million of the real one:

- 54 % could be matched to within one part per million.
- 6.1 % could be matched to within five measurement uncertainties.
- 1.6 % could be matched to within one measurement uncertainty.

So at the level of parts per million the framework stops nothing: a story is nearly always available. At the level of the measurement it is uncommon but far from rare, and this vocabulary is narrower than the one actually searched over two days. The fit is therefore weak evidence at best.

**An independent check (5 December).** A second, separate check was made of how likely such a match is by luck.

- *A blind family.* 14,169 variants of the same shape were built: 7 numbers from the framework, stacked in 0 to 3 levels, with or without the loop, with 3 readings of "taken twice", 3 ways of removing the energy and 2 versions of the step. The formula of section 7 is the only one of the 14,169 inside the measurement uncertainty, and its value was reproduced. For random targets within 500 ppm, some member of the family hit the target 0.043 % of the time (0.063 % if a match to the rubidium or electron-moment value also counts). That is about 1 in 1,600. Had the family been written down before anyone looked at the target, that would be notable.
- *But the search was steered.* The needed energy is 0.948 of the constant squared, which made squaring the natural choice. The remaining factor needs 0.6000153, and 3/5 is off by 2.5 parts in 100,000, which is the no-loop version at 4.8 uncertainties. The last fix needs only a nudge about the size of the constant squared, and the framework's other small quantities are all about that size: of 10 natural nudges, 3 land inside the uncertainty and 2 more within 3. So once 3/5 was in hand, the final step was close to a coin flip.
- *What the evidence comes down to.* Two moderate coincidences: the energy being close to the constant squared, and a simple fraction sitting near the needed value.
- *The weight of it.* If the formula were true it would land inside the uncertainty about 68 % of the time. Against luck, that is at most about 1,000 to 1 in its favour, and realistically 10 to 50 to 1, because the search was steered. That is not enough to overcome the low starting odds that a verbal framework fixes this constant to ten digits.
- *What would change it.* A second constant predicted by the same rule with nothing adjusted. Even at 1 in 1,000 each, two such hits multiply.

Taken together with the test above, the chance of a match by luck lies between about 1 in 1,600 and a few per cent, toward the few-per-cent end. The match is evidence, but weak evidence.

The other reasons for caution:

- **The order of discovery was the wrong way round.** Each piece of the final formula was recognised after seeing what the number needed. The ratio 3/5 was noticed first, then traced to 2/3 and the funnelling step. The closure was tried after seeing that the remaining mismatch was the size of the energy.
- **Many formulas were tried.** Over two days, dozens of expressions were tested against the same target.
- **Other formulas for this constant have matched before, and none has meant anything.** Eddington argued in the 1930s that 1/α is exactly 137. In 1969 Wyler gave a formula built only from π and whole numbers, with a geometric argument behind it. It gives 137.0360824, which agreed with the measurements of its day to about 1.5 parts per million. Within months a physicist ran a computer search and found five other expressions of the same kind that did equally well. Later measurements left Wyler's value about 0.6 parts per million off, which is about 4,000 times today's uncertainty. This document's formula is in the same position Wyler's was in 1969: inside the measurement of its day, with a story attached.
- **The constant changes with energy.** The measured value rises from 1/137.036 at low energy to about 1/128 at the Z-boson scale. The formula has no energy in it, so it can only be read as the low-energy limit, where the change stops. That reading is an assumption, and the framework does not yet account for the change itself.
- **It is not derived.** There is no argument from the framework's rules for why these three levels, in this order, with the step read in this more general way.
- **There is no second constant.** The formula holds only two independent numbers: k and the energy. Its outputs that have a role (light, configuration, constant, energy, and the ratios between them) were compared with the pure numbers physics measures for energy and gravity. There was no match. The closest was energy over configuration, 1 in 1,817.85, against the electron-to-proton mass ratio, 1 in 1,836.15. That is 1.0 % off, it was noticed before the test was fixed, and the framework has not yet reached mass at all. Section 12 lists what else the framework gives; all of it is physics already known.
- **The measurement can no longer help.** Inside the uncertainty, a better fit is no evidence. Two variants of the closure differ by 0.03 ppb, which cannot be told apart.
- **A ruling was bent.** The author's own rule is that the framework's shares are "pre-physics" and cannot be set directly against measured numbers (section 4.5). The split in section 6 is what permits the comparison here, and that permission is itself part of the hypothesis.

## 11. What would settle it

- **A derivation.** The five choices of section 10 fixed from the framework's rules alone, with reasons that rule out the alternatives, written before any further comparison. Then the number is computed once and checked.
- **A second number.** The same rule, with nothing changed, giving another measured quantity.
- **Future measurement.** The formula commits to 137.035999198. It sits with the rubidium result and against the caesium one. When that disagreement is resolved, or the uncertainty shrinks, the formula can fail.

It has no free number left to adjust. That is its one real strength: it can be wrong.

## 12. What else the framework gives

The formula for α is not the only thing that comes out of the framework. Work on 1 to 4 December reached a number of known results of physics. This section keeps only those that can be obtained from the same ingredients the α formula uses, and says for each what had to be added. Every number here was recomputed on 5 December.

**The ingredients**

1. There are three directions, all alike, and a break picks one with nothing to prefer.
2. The half rule: the share of directions within an angle t is sin²(t/2). This follows from ingredient 1.
3. A share taken twice is squared.
4. Light leaves and has two ends: something comes off and something goes back. What stays is tied, at one end, to what it came from.
5. Shares add and nothing is spent.

### A. Follows with nothing added

| Result | Uses | What comes out |
|---|---|---|
| Several of the framework's inputs reduce to one | 1 | A random direction in three dimensions gives the even draw between 0 and 1, the average 1/3 along any axis, the average 1/6 of u(1 − u), the spread 1/12, and the half rule itself. This works only in three dimensions. |
| Light times configuration | 2, 5 | K × k = 1/12 exactly. |
| Light turns as a spin-1 thing | 2, 3 | The half-turn amount, squared, is the known rule for how a spin-1 particle keeps or flips its handedness when its direction is turned, at every angle. The photon is spin 1. At the gap angle of 35.26°, keep is K = 0.9082483 and flip is k = 0.0917517. |
| Telling two states apart | 2 | K is the best possible chance of telling apart two states that overlap by 1/3 (a known bound in quantum theory). |
| Equal among two, and among three | 1, 2 | 0.853553 and 0.788675. These are the known best success rates of the two simplest quantum random access codes. |
| The Bell limit | 2, 3 | 2.828427 = 2√2, and 5.19615 on the three-setting test. Both are the quantum values. Without the squaring the result is 2, the classical limit. |
| The inverse square | 1, 2 | The share of directions that meet a far-off body is its cross-section divided by the whole sphere at that distance, 4πR². It falls as 1/R². |

### B. Follows with one added reading

| Result | Uses | Added reading | What comes out |
|---|---|---|---|
| Light bends twice as much as matter | 4 | Gravity's tilt is taken at each end. The shape of the tilt with distance is borrowed from general relativity's weak-field form. | 0.8756″ once and 1.7512″ twice, at the Sun's edge. The measured value is about 1.75″. |
| Gravity's speed factor | 3, 4 | A moving thing has a squared share that behaves as light. This squared share is the AI's reading, not the author's statement. | 1 + v²/c², which is general relativity's factor at every speed. |
| Mercury's orbit | 3, 4 | The same, plus "independent chances multiply". The standard formula for comparing gravity theories is borrowed. | 42.98″ per century. Observed: about 43.0″. The two other combinations give 57.3″ and 28.7″. |
| Pull in proportion to amount | 1, 2 | A joining reaches everything along its direction. | With the inverse square above, the shape of Newton's law. |
| No two alike for what stays, no such limit for light | tether | Swapping two things is a full turn of the tether. | The known difference between matter and light. |
| The electron's magnetic excess | 2 | The constant itself is put in. | 0.0072974 rad per loop against 0.0072863 observed. Right to first order only (0.15 % off). The next term is not produced. |

### C. Does not carry over

- **The constant changing with scale.** On 4 December the gap between k and 4πα was read as a change with scale, with k the value at a momentum of 2.30 electron masses. That was dropped: the author's statement is that the constant is the same at every depth. In the present account the gap is energy. Translated into the language of physics, the formula's energy equals the standard change of α from rest up to 2.2994 electron masses. That is the same gap said twice, not a second result.
- **The full coefficient of that change**, written as (1/6) × 2 / 2π². It reproduces the textbook value exactly, but it was assembled knowing the target.

### D. Tried and failed

- A colour rule read as a thermal spectrum: it cannot give one.
- A stepped ledger for screening: ruled out by the hydrogen Lamb shift.
- The second term of the electron's magnetic excess: −0.13 or +0.12 against −0.3285.
- Shares for dark energy and dark matter, and a share of ½ for electromagnetism among the forces.
- The α formula's other outputs set against the numbers physics measures for energy and gravity: no match (section 10).

### What this is worth

- **None of it is new.** Everything in A and B is something physics already derives. The framework reaches it; it does not predict it.
- **Several rows of A are one fact seen from different sides.** The entries with K and k all come from the single identity K = (1 + √(2/3))/2.
- **The order was right.** For most of these the rule, and often the expected result, was written down before the run. That is what the α formula lacks.
- **The squaring is shared.** The same step that gives the Bell limit and the speed factor is the first choice in the α formula.
- **What would count.** The same ingredients giving something physics does not already have, stated before it is measured.

## 13. Exact facts found on the way

These are not fits. They hold whatever becomes of the formula.

- k is the range 1/3 seen at the half-angle. The same rule reproduces the framework's shares for joined strokes, with one level equal to two strokes.
- 1/k is exactly 6 + 2√6. A turn of k per round nearly returns to its start after 11, 98, 109, 970, 1079, … rounds, and each miss is exactly k/(1 − k) of the miss two steps before.
- Carrying a direction once round the edge of coherence (the cone at 90°) turns it by exactly one full turn, so two rounds are needed to return. Round the 35.26° cone it is turned by 2k of a turn.
- k times (1 − k) is exactly 1/12. In the framework's ledger of relaxations, the first release is also 1/12, and 1/12 is what the node at depth 2 keeps (section 4.3).

## 14. To reproduce it

Start with c = 0.0917 and E = 0. Repeat until nothing changes:

1. a = c / 4π
2. E = a² / (1 + k / (1 + (2/3)/(1 + E)))
3. c = k − E

Then 1/α = 4π / c, with k = (1 − √(2/3)) / 2.

Sources for the measured values:

- CODATA 2022 recommended value, 137.035999177(21): NIST, physics.nist.gov/cuu/pdf/wallet_2022.pdf
- Rubidium recoil, 137.035999206(11): Morel et al., Nature 2020 (CNRS summary: news.cnrs.fr/ZSy)
- Electron magnetic moment, 137.035999166(15): Fan et al., Physical Review Letters 130, 071801 (2023), arxiv.org/abs/2209.13084
- Caesium recoil, 137.035999046(27): Parker et al., Science 2018, arxiv.org/abs/1812.04130

Sources for the history in section 10:

- Wyler's constant, 1/137.0360824, and its agreement to 1.5 ppm when proposed: mathworld.wolfram.com/WylersConstant.html
- The computer search that found five other expressions: R. Roskies, letter in Physics Today, November 1971