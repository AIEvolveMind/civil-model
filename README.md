# civil-model
An Open-Ended Symbolic World for Long-Horizon Embodied Tasks
Civilization Model:
An Open-Ended Symbolic World
for Long-Horizon Embodied Tasks
— Design Principles, Runtime Mechanisms, Skill-Library Transfer, and a Robotic Coffee-Making Experiment
Author and affiliation: to be completed by the project lead　|　Version: 1.0　|　Based on project materials dated October–November 2026 (see §1.5 and Appendix C)
Abstract
Purpose　Long-horizon embodied tasks are constrained by two facts at once: dependency chains are too deep for random exploration, and hand-authored curricula are too narrow to cover open-ended outcomes. This paper reports the design principles and runtime mechanisms of the Civilization Model (Civ), and the path by which it is transferred to robots and to a skill-library agent.
Method　Civ hosts 40–500 embodied agents on a 120×120 grid and supplies only 21 materials, 26 virtual symbol keys and 62 preset recipes. Agents climb from stones to interstellar travel through gathering, crafting, reproduction, teaching, exchange and sailing. Four principles structure the model: open admission with maintained quality, structural deadlock before parameter tuning, metrics independent of implementation, and visible failures. The causal chain from resource scarcity to open-ended growth is written as observable assertions rather than narrative. After the four stages are complete, an open layer grows new recipes online, evolves combination rules and computes a ten-factor civilization potential; six access points connect the skill library to individual decisions.
Results　A 4,000-step, 500-agent run (seed 0, ablation A3) finished in 34,241.5 s. Stages jumped primitive→agricultural→industrial at step 49, reached information at 968 and open at 1,340. The four cross-stage chains reached 25/25, 10/12, 7/9 and 7/7. The run accumulated 130,099 event chapters, 11,115 self-grown knowledge items, 6 combination rules, 1 milestone and a civilization potential of 0.8264. The skill library grew from 60 preset entries to 2,235, with 125,370 admission events, 97,400 distinct entries, 45 verified items, 5,116 suggestions and 3,058 uses (hit rate 0.5977). For transfer we present a task-domain plugin layer, I1–I10 contract invariants and a three-layer cognition–execution–safety architecture. An agent built on the same 2,235-entry library contains 113,894 execution steps, 13,410 six-section slices, 83,341 folded steps and 12 semantic-collapse repair operators; all 77 end-to-end tests pass. In a simulated robotic coffee task, the full coffee_bean→served_coffee chain is solved by the planner in 16 steps with Φ rising monotonically from 0 to 1.0; over three episodes the success rates are 0.00 (random), 0.33 (masked random), 1.00 (greedy) and 1.00 (solver); all 26 curriculum tasks are statically solvable with witnesses.
Conclusions　Civ does not aim to reproduce civilization. It provides a reproducible, diagnosable and transferable knowledge-production pipeline that turns open-ended outcomes into an auditable recipe graph and a measurable skill pool, and then projects symbolic knowledge into semantic commands for behavior trees, VLA policies and local safety loops. Four structural constraints remain: super-linear growth of per-step cost, loss of module-level knowledge tables on resume, library scale growing faster than library utility, and the inaccessibility of the library in the default training MDP.
Keywords　open-ended learning; civilization evolution; skill library; embodied agents; task-domain plugin; behavior trees; robotic coffee; symbolic planning
1  Introduction
1.1  The double constraint
Making an embodied agent prepare a cup of coffee is no longer remarkable engineering. Vision-language-action (VLA) models regress actions directly from images; behavior trees compose atomic skills into procedures; a cloud model understands the sentence “make me a pour-over.” What is genuinely difficult is the dependency structure behind the task. A cup of coffee requires hot water; hot water requires a powered kettle; a powered kettle requires a working outlet. Without a filter you must change the plan; without ground coffee you must grind first; if the grinder is broken you must fall back to crushing beans between two boards. Stretch that chain a thousand times and you reach the problem Civ cares about: from a piece of flint to interstellar travel, there are 25 layers of dependency, seven disciplines, four stages, 62 preset recipes and tens of thousands of self-grown ones.
Such tasks impose two mutually antagonistic constraints. The first is a deep-chain constraint: for chains deeper than about 15 layers, the probability that a random policy stumbles through is effectively zero, so some form of goal-directed backward chaining and curriculum is mandatory. The second is an openness constraint: if the curriculum is written in advance by a human, the system can only learn what that human already imagined; genuine open-endedness requires the environment to grow new goals and new knowledge by itself. The first demands convergence, the second divergence; putting both into one system is the central engineering problem of this paper.
1.2  Three existing routes and their limits
The physics-simulation and world-model route pursues fidelity: rigid-body dynamics, differentiable rendering, or a latent world model that predicts future states, with policies trained inside. This route is extraordinarily strong for manipulation skills but cannot cope with civilization-scale tasks: putting 25 layers of dependency, social division of labor and institutional evolution into a physics engine is prohibitive in both compute and modeling effort, and physical fidelity does not buy structural fidelity.
The large-model-agent route pursues semantic generality: an LLM as controller, calling tools, retrieving memory and decomposing tasks. It is extremely strong at the semantic level but lacks three things: a verifiable dependency graph (models happily treat “market” as an action), an accumulable authoritative skill set (a practice that works today and fails tomorrow, with no bookkeeping), and a measurable open process (the episode ends when the task ends; there is no notion of whether civilization is advancing).
The autocurriculum and open-ended learning route pursues automatic generation: POET, XLand and multi-agent autocurricula generate curricula through environment–agent co-evolution. Their weakness is diagnosability: once the system stalls, it is hard to tell whether resources, knowledge or a mis-specified precondition is to blame. The worst outcome for an open system is not failure but failure that cannot be attributed.
1.3  This paper's approach
Civ takes a middle path: give up physical fidelity, keep structural fidelity.
• The world is symbolic: items, recipes, phases, disciplines and institutions are discrete symbols, and a crafting event is a deterministic set operation. This makes a 25-layer dependency statically auditable rather than something discovered only after a long run.
• Agents are embodied but do not perform low-level control: they have position, energy, health, age, vision/hearing/touch radii and genes, but movement and grasping are abstracted into “walk to a cell, pick up an item.”
• Knowledge is the only currency: once a recipe is discovered it enters the global knowledge table and diffuses through teaching, a public knowledge pool and cultural broadcast; the skill library records who discovered what, when, and how often it was used.
• The open layer does one thing: it tries combinations between existing products that no rule allows yet, and registers a new recipe and product when one succeeds. It presets neither milestones nor a step limit.
In one sentence: Civ is neither a world model nor a physics simulator, but a knowledge-production pipeline. It compresses open-ended outcomes into an auditable recipe graph and social processes into a measurable skill pool, and hands both to downstream robots and agents.
1.4  Contributions
1. An executable set of design principles. The judgment that “an open system cannot filter knowledge at the entrance” is turned into four principles and a dozen structural guards (10 audits, hash baseline, preset fingerprint, determinism constraints, 20 failure counters), so that the model remains diagnosable without preset roles, preset milestones or a step limit.
2. A reproducible open-ended world. A complete 4,000-step, 500-agent run reports phase transitions, four cross-stage chains, knowledge diffusion, role emergence, discipline ordering, economy, sailing/aviation and open-layer growth item by item, with a line-comparable golden log and snapshot.
3. A skill-library mechanism and its decision-path integration. Open admission + five maintenance mechanisms + capacity proportional to product scale + six access points + the three usable_for gates turn “the library is written but never read” into measurable deployment and hit rates.
4. A transfer path from model to robot. A task-domain plugin layer (taskdom) carries declarative domain packs; I1–I10 contracts constrain observation, action, reward and termination; a physical seam records real-robot failures; a three-layer architecture (cognition–execution–safety) and A/B tables draw the line between what the model may and may never output.
5. A skill-library-based agent and a coffee experiment. The 2,235 skills are restored into six-section executable semantics and 12 collapse operators expand “N consecutive combinatorial inventions” into executable nodes; on a simulated coffee domain we report a 16-step solve, 26/26 solvable curricula, a four-policy comparison and a from-scratch learning curve.
1.5  Materials, measurement basis and reproduction
All numbers in this paper come from seven primary documents. The priority order is code > textual design > report; when reports disagree, the acceptance report produced from the same run as the reported result takes precedence, and Appendix C explains every difference.
Short name	Document	Used for
Design	文明模型_完整开发设计方案.md (7 Oct 2026, 1,825 lines)	mechanisms, constants, trade-offs, code anchors
Acceptance	验收反馈报告_4000步.md (7 Oct 2026, 14:10)	item-by-item metrics of the 4,000-step run
Export	技能库导出_4000步.txt (2,235 entries)	skill-pool snapshot and entry fields
Code	文明模型_全流程完整代码_2026-10-07.txt (41,743 lines)	code, contracts, coffee domain, tests
Agent	Agent系统完整代码与数据_v1.4.txt (173,154 lines)	skill-library agent, six sections, collapse repair
Workflow	机器人做咖啡工作流.pdf	robot-side coffee workflow
Assets	机器人场景研究技术资产报告.pdf	frequency tiers, A/B tables, force representation, contracts

Reproduction conventions: PYTHONHASHSEED=0 is mandatory (set iteration order changes history); commands are listed in Appendix B; the 4,000-step log is reports/accept4000.out, and the snapshot and skill export share the same origin.
2  Related work
2.1  Open-ended learning and autocurricula
Open-endedness research aims to keep producing problems that are novel and learnable. POET generates curricula by co-evolving environments and agents; XLand trains generally capable agents over a task distribution with large-scale multi-agent learning; Leibo et al.'s autocurricula program treats social interaction as a source of innovation. These works establish the feasibility of automatic curricula, but their evaluation focuses on policy generalization rather than on whether knowledge is accumulated and auditable. Civ differs in that a curriculum item is not a sampled task parameter but the next product on the recipe graph that no agent has made yet, and evaluation uses structural metrics—chain depth, chain completeness, event chapters, deployment and hit rates—rather than return curves.
2.2  Embodied agents and large-model controllers
SayCan grounds language-model affordances with a value function; Code as Policies uses programs as policy representations; RT-2, OpenVLA and π0 transfer web knowledge into robot actions. These systems are strong at “one sentence to a short action sequence” but generally lack explicit long-horizon dependency management: task decomposition stays at the level of natural language, without verifiable preconditions, rollback on failure, or an accumulable skill ledger. Civ and its agent layer do not replace VLA; they provide an upstream “task operating system” that says what depends on what, what is missing now, and where to fall back when a step fails.
2.3  Symbolic planning, behavior trees and safety constraints
PDDL provides the classical precondition–effect representation; SMT solvers such as Z3 check numeric constraints; behavior trees have become the de facto standard for robot task orchestration; ROS 2 and MoveIt 2 supply middleware and motion planning. Civ does not invent a new planner. Its contribution is that the planner's input comes from a self-evolving knowledge graph: the recipe table is simultaneously the world rule, the plan library and the index of the skill library.
On the safety side, ISO 10218-1 and ISO/TS 15066 specify industrial and collaborative-robot safety requirements, and the collision-detection and force-control literature (e.g., Haddadin et al.'s survey) shows that millisecond-level local loops cannot be outsourced to the cloud. This matches Assets: the model may emit semantic commands only; current, torque, impedance and e-stop must be mapped and limited by local software.
2.4  Cumulative cultural evolution
Cultural-evolution research stresses that the human advantage is not individual intelligence but the ratchet effect of knowledge: innovations are preserved, transmitted and recombined. Tomasello's joint attention and shared reference, Boyd and Richerson's transmission mechanisms and Henrich's “collective brain” all point to the same claim: the carrier and the transmission channels of knowledge matter more than the capability of a single individual. Civ engineers this insight: three channels correspond to three levels of transmission fidelity; the skill library corresponds to an “authority set”; and “knowledge enters the library unconditionally at death” corresponds to “the death of an individual is not the death of knowledge.”
2.5  Positioning
Compared with the work above, Civ is neither a stronger policy nor a larger model but a middleware-style experimental platform: upward it produces executable skills and verifiable plans; downward it consumes instance data written back by robots; inward it uses structural audits and failure counters to ensure that “when it stops, we can say why.” This paper therefore reports design principles, runtime mechanisms, results, robot transfer, agent operation and the coffee experiment as one whole, rather than reporting a single score.
3  Design principles
3.1  What the model is meant to verify: a five-stage causal chain
Civ is not positioned as “a simulation of civilization” but as “a civilization-scale world in which one causal chain can be verified”:
resource scarcity → knowledge thresholds → goal-directed labor → social division of labor → open-ended self-growth
The chain must be an observable assertion, not a narrative. The model gives every link a code anchor and an observable evidence item (Table 1). Whether the model is “really evolving” is judged by whether these five links light up in order; if any link goes dark, a corresponding counter in the report explains why.
Table 1. Anchors and evidence for the five-stage causal chain
Link	Mechanism anchor	Observable evidence (4,000-step run)
Resource scarcity	Per-capita regrowth: FOOD_PER_CAPITA=1.2, MATERIAL_PER_CAPITA=0.35, MATERIAL_FLOOR=8; per-step refill cap max(6, n//8)	Material regrowth becomes the binding constraint on long chains; combine_fail_prereq=209,401
Knowledge threshold	recipe_usable (phase / prerequisite / ownership / tactile / discipline gates) + discipline_ok	discipline_gate=83; all six active disciplines reach levels 1–3
Goal-directed labor	plan_missing → craft_step → pick_missing	Production chain 25/25; combine_success=25,927
Social division of labor	Seven-dimensional role engine + three knowledge channels	Roles grow from 2 (forager/explorer) to 14 labels; 16,515 alliances
Open-ended self-growth	try_self_grow + ten-factor potential + milestones	11,115 self-grown items; potential 0.8264; 3 new combination rules

The chain is not the order the designer hopes for but the order in the code: regrowth determines scarcity, scarcity determines crafting failures, failures determine whether an agent must plan backward, planning failure determines whether it researches a discipline, and discipline and phase unlocks determine whether the open layer may start. If any link is written out of order, the chain breaks at its weakest point.
3.2  Six design principles
Design lists 21 principles in Chapter 4. Six of them determine the mechanisms: the first four answer “how does an open system stay diagnosable,” the last two answer “how is a long-horizon task actually completed.”
Principle 1: open admission, maintained quality. The entrance to the skill library must have no gate. Any condition of the form “a writer must verify N times” or “an entry must be held by N agents” backfires when the population is sparse: early on there are only a few dozen agents, qualified writers barely exist, and the knowledge source dries up. Quality assurance belongs to maintenance—revalidation sampling, pruning and deduplication, capacity eviction. The engineering meaning is: the entrance is an event stream, the library is a state machine; admission records that something happened, promotion expresses that it has been verified.
Principle 2: structural deadlock is more lethal than parameter tuning. One line of code that cuts the knowledge source or the reproduction path cannot be rescued by any parameter. The model therefore audits structure before running the simulation: reachability, acyclicity of the DAG, chain consistency, satisfiability of phase gates, discipline deadlock, existence of junctions. Three defects in practice—a cyclic contract recipe, a product (machine) with no recipe, and a phase-locked overseas_trade—were found by audit, not by running.
Principle 3: metrics must be independent of implementation. Every metric needs its own numerator and denominator, and its measurement basis must be stated. “Deployment rate,” for example, cannot mean “is the entry still in the pool” (that is retention); it must mean “uses / admission events.” Once the basis changes, historical data are no longer comparable—something the skill-library changes demonstrated repeatedly.
Principle 4: failures must be visible. Every failed action must be countable, classifiable and loggable. Civ keeps 20 failure counters: take failure, crafting with missing prerequisites, crafting with missing items, insufficient mating energy, no partner, miscarriage, exchange without partner, without medium, without institution, sailing without boat/compass/port, aviation without engine/fuel/navigation, research failure, and discipline-gate interception. Without them, “the chain is not moving” is a symptom rather than a diagnosis.
Principle 7: from random search to goal direction. The probability of stumbling through a 15-layer chain is zero, so backward chaining is mandatory and randomness is only the last resort. In the decision chain this becomes: backward planning before opportunistic crafting, opportunistic crafting before random walk.
Principle 18: chain depth must be defined identically everywhere. Chain depth is the number of nodes on the dependency path from the most basic resource to the target product, inclusive. Gates, design and acceptance must share one definition; otherwise “reaching 9 layers” admits three mutually contradictory readings. Civ uses a single DEPTH_INDEX for phase gates, chain completeness and skill ordering alike.
Table 2. Principles, mechanisms and failure modes
Principle	Mechanism	What happens if violated (observed)
Open admission	deposit has no precondition; death deposits unconditionally	In sparse phases there are no qualified writers and the knowledge source dries up
Maintained quality	Revalidation 10% every 500 steps, pruning, capacity eviction, demotion, verified cap	Almost every entry is promoted and the “authority set” disappears (once 59/60)
Structure before parameters	10 audits + gate satisfiability checks	No parameter helps, because flow is cut at the source
Independent metrics	Dual denominators (alive/cumulative), new deployment-rate basis	Changing an implementation changes the metric, so “the metric moved” proves nothing
Visible failures	20 counters + per-channel chapters	A broken chain appears only as “not moving” and cannot be attributed
Goal direction	plan_missing + 120-step goal commitment	Deep chains never finish; once 19,340 failures at stone_flake
One depth definition	A single DEPTH_INDEX	Gates and acceptance disagree and phase transitions are not reproducible

3.3  Formalization: recipe graph, chains and phase gates
Let M be the set of materials (21), V the set of virtual symbol keys (26), T⊂ V the tactile keys (4), and P_0 the preset products (60). A recipe is a triple
r = (a, b) → p,   a, b ∈ M ∪ V ∪ P,   p ∈ P
with a phase ph(r) and a prerequisite set pre(r)⊆ P∪ V. Input pairs are unordered (a=b denotes pairing an item with itself). All recipes form a knowledge graph G=(V_G,E_G) with V_G=M∪ V∪ P; E_G is given by the recipes and by the gatherability relation. The 62 preset recipes generate the closure of P_0.
Definition 1 (chain). A chain is a node sequence C=(c_1,…,c_n) with c_i∈ V_G such that for every i>1 there is a recipe producing c_i from elements of c_1,…,c_i-1, or c_i is a gatherable material. n is the chain length.
Definition 2 (chain depth). The chain depth d(p) of a product p is the largest position at which p appears in any chain (1-based). The model maintains a global DEPTH_INDEX shared by phase gates, chain completeness and skill ordering.
Definition 3 (completed prefix and completeness). Given the produced set P_t (including virtual-key hits), the completed prefix of chain C is the number of consecutive hits from the head,
π(C, P_t) = max { k : c_1, …, c_k are all present in P_t }
and chain completeness is κ(C,P_t)=π(C,P_t)/|C|; phase completeness is the arithmetic mean over the phase's key chains.
Definition 4 (phase gate). The graduation criterion of phase s (satisfied, the model enters s+1) is the two-part condition
κ_s ≥ τ_s   ∧   max_{C∈C_s} π(C, P_t) ≥ δ_s
where C_s is the set of key chains of phase s, τ_s the completeness threshold and δ_s the depth threshold. Table 3 gives the parameters for the four base phases. At phase s the craftable range is allowed(s)=min(s+1,4): the current phase always permits products of the next phase, because otherwise no phase could ever be left.
Table 3. Phase gates and key chains
Phase	Name	Completeness τ	Depth δ	Key chains	Representative endpoints
0	primitive	0.50	7	5	fire, cooking, call, sentence
1	agricultural	0.50	7	8	plant_knowledge, institution, exchange, market
2	industrial	0.50	7	12	textile, currency, contract, boat, port
3	information	0.70	9	14	writing, global_market, e_commerce, submarine_cable, satellite
4	open	—	—	—	self-grown products (no preset endpoint)

Four cross-stage chains tie the phases together: production with 25 nodes (ending at intelligent_network), trade with 12 (e_commerce), sailing with 9 (submarine_cable) and aviation with 7 (interstellar_travel). The four chains exchange dependencies at three junctions—national_market, global_market and overseas_trade—and audit item 10 checks exactly these.
Definition 5 (civilization potential). The open layer uses a weighted sum of ten factors:
Φ_civ = Σ_{k=1}^{10}(w_k f_k) / Σ_{k=1}^{10} w_k,    Σ w_k = 8.5
with weights: knowledge breadth 1.0, tool variety 1.0, social complexity 0.8, information bandwidth 0.8, population 0.6, energy 0.6, production chain 1.2, trade chain 0.9, sailing chain 0.8, aviation chain 0.8. Φ_civ is not a “civilization score” but a scalar projection for comparing runs; its ten-factor decomposition is more diagnostic than the total.
3.4  Five-layer architecture and module boundaries
The package declaration fixes the architecture at five layers (Figure 1): the civilization layer (World) owns the grid, resources, inventory, phases and main chains; the social layer owns reproduction, reputation, alliances, gifting, joint attention and exchange; the individual layer (Agent) owns perception, decision-making, planning and recipe discovery; the evolutionary layer owns genes, mutation, recombination and knowledge inheritance; the open layer owns self-growth, potential and milestones. The skill library spans all five layers and is the only knowledge store; metrics and guards hang outside as read-only observers.

Figure 1. Five-layer architecture and cross-layer stores. Arrows show dependency in the main loop; the skill library receives writes from every layer and influences decisions through six access points; metrics and guards only read world state and are never imported by the mechanism layer.
One hard rule governs module boundaries: dependencies point downward, and any reverse reference must live inside a function body with a stated reason. civ.world may import agent, skills and openlayer, but agent may not import world; when skills needs goal_requirements it imports it lazily inside a function, because a top-level import would create a world→skills→agent→… load cycle. The payoff is not stylistic but testability: the skill library can be unit-tested without advancing a world, and the planner without a skill library.
3.5  Structural guards: turning “not moving” into “explainably not moving”
Civ maintains six guards outside the simulation. Together they answer one question: when the system stops advancing, is it resources, knowledge, or a coding error?
1. Structural audit (10 checks): recipe inputs reachable, prerequisites reachable, DAG acyclic, chain nodes reachable and lengths matching Design, layer-by-layer prerequisite progression, phase gates satisfiable at full production, complete mapping of phase key chains, at least one chain per phase reaching the depth threshold, existence of the three junctions, and discipline structural feasibility. Any failure means the simulation need not run.
2. Hash baseline: SHA-256 over 25 files in civ/ and robociv/, so any change outside the declared mechanism is visible.
3. Preset fingerprint: a blake2b fingerprint over the recipe, product, chain and depth tables, checked at every training reset; online self-growth and multi-environment parallelism are mutually exclusive by design.
4. Determinism guard: the same seed must yield the same trajectory, and cross-process results must not depend on PYTHONHASHSEED. This is not pedantry: one seed once produced two histories, 24/25 at step 900 in one and 17/25 in the other, because a set was iterated.
5. Golden-log comparison: reproduction logs are compared line by line with historical logs, with only budget= and wall-time fields whitelisted.
6. Visible failures: 20 counters enter the final report; every zero must be explainable as “it truly did not happen” or “the counter is broken.”
3.6  Design methodology: three meta-regularities
Design records 30 trade-offs. The methodology behind them compresses into three statements that may be more useful to builders than any particular constant.
First, fix structure before tuning parameters. The canonical example is intermediate products being thrown away: even when stones were placed at the agent's feet (127 stones gathered in 300 steps), stone_flake stayed at 2/6, because every two flakes were eaten by off-chain recipes. This was not a gathering-speed problem but a structural one—off-chain products were allowed to consume on-chain inputs. Only after adding the goal_needs_input and on_goal_chain brakes did the chain move.
Second, isolation experiments beat guessing. Several conclusions came from single-variable arms: raising per-capita material to 6.0 (probe_rich), placing stones at the agent's feet (probe_near), and disabling opportunistic crafting (probe_near nocombo). The finding that raising per-capita material made things worse (stone stock fell from 85 to 0) falsified the intuition “if material is short, give more material”: the binding constraint is the per-step refill cap.
Third, probe scale is not the real scenario. In a 40-agent probe, agents “could not find stones and died of energy loss,” but that was an artifact of probe scale; a full run has 500 agents and proportionally more supply. Writing probe conclusions into the resource model would break the system.
4  Runtime mechanisms
4.1  The world layer: how scarcity is manufactured
The world is a 120×120 discrete grid (14,400 cells) with 40 initial agents and a ceiling of 500. Terrain is generated as blobs—forest, water, mountain, coast, plain—with blob count and radius scaled by map edge length so that terrain proportions do not drift with size. Five terrain types determine which resources may spawn: stone, flint, iron, coal, silicon, copper, tin and bone appear only in mountains; water is impassable; movement cost is multiplied by a terrain coefficient.
Resource regrowth is not a fixed probability but tracks per-capita holdings:
target_food = max(20, ⌊1.2n⌋),   target_mat = max(8, ⌊0.35n⌋),   refill = max(6, ⌊n/8⌋)
where n is the number of living agents. The design came from a failure: with fixed-probability regrowth, once the population reached the food ceiling every agent foraged all day and civilization stayed primitive forever. With per-capita targets the environment expands with the population. The binding constraint, however, is refill, not the target—raising MATERIAL_PER_CAPITA from 0.35 to 6.0 made stone stock fall from 85 to 0, because the amount that can enter per step is capped by refill.
Inventory is deliberately two-tier: inventory is a single slot (one item in hand, being carried) and storage is a multi-slot dictionary capped at 30 real items. A single slot can permanently block gathering—no second item can be picked up—so do_take has a patch: if the hand is occupied, try to store; if storage is full, place the item in a neighboring cell; only if that fails record hands_full. Placement tries a 3×3 neighborhood rather than only the current cell, because the current cell often holds the very item the agent is about to pick up.
Perception is tri-modal: vision radius 3+⌊ 3v⌋, hearing 5+⌊ 5h⌋, touch 1+⌊ t⌋, with medium/low/high precision mapping to observation confidence 0.75/0.45/0.98. The POMDP layer only lowers confidence and flips item type with probability 0.05; positions pass through unchanged. This is a contract that is easy to break by accident: once a position is perturbed, every action based on exact coordinates fails permanently. Tactile labels are generated from four material properties (hardness, moisture, temperature, texture); tactile keys are a restricted subset of virtual keys and tactile knowledge is not inherited—otherwise “you must have touched it yourself” loses meaning.
4.2  The main loop: nine global steps and fifteen individual steps
The order inside a step (run_step) is not interchangeable (Table 4). Three positions matter most. Self-growth must come after the agent turns, so that products made this step become visible only on the next step; otherwise “produce and consume in the same step” breaks determinism. Capacity enforcement must run every step, not once per 500-step revalidation; otherwise the pool overshoots to 1.5× capacity. Dead-agent cleanup must come last, because _by_aid is a step-start snapshot and agents that died during the step must still be found.
Table 4. Execution order of run_step and turn
#	run_step (global)	#	turn (individual)
1	step += 1	1	clear skill_intent (prevents leakage from the previous step)
2	rebuild the aid → agent index	2	try_eat (when energy < 60)
3	call turn(ag) on a copied list	3	try_heal (energy > 55 and health < 100)
4	global_tick: pool / broadcast / revalidation	4	try_migrate (stalled > 25 steps and random < 0.3)
5	skills.enforce_capacity()	5	try_gift (5% × social)
6	regrow (per-capita)	6	try_mate (pairing + conception feasibility)
7	regrow_wildfire (separate channel)	7	try_joint_attention (origin of the language chain)
8	openlayer.tick (potential / milestones / plateau)	8	try_use_virtual
9	remove dead agents	9	perception.perceive
		10	choose_action_with_goal
		11	execute (combos record an approach only)
		12	try_implicit_combine
		13	try_craft (repeat crafting and self-growth)
		14	try_store / domain actions / marks / metacognition / teaching
		15	step_update (decay, starvation, age, death)

One easily overlooked design is “decide first, execute second, store last.” A combo returned by the decision stage does not craft anything; it only records an approach. Crafting happens later in the same turn, inside try_implicit_combine → try_craft. This separates “what the agent wanted” from “what the world allowed”: approach counts intentions and combine_success counts outcomes, and the difference is execution failure.
4.3  Individual decisions: one fixed priority chain
choose_action_with_goal is the hottest function in the model and the one with the most scars. It returns actions in a fixed order (Figure 2), and the order is itself the design:
1. Physiology first. Energy below 60 with no food in hand means “find food”; otherwise an agent works on a goal chain until it starves.
2. Priority 0.5: skill replay (added 2026-10-06). Ask the skill library first; if usable_for passes all three gates, return that combination. It outranks the agent's own plan because “a practice the group has verified” is usually more reliable than an ad-hoc plan—but the library only advises and never bypasses a gate.
3. Goal maintenance. Once selected, a goal is kept until 120 consecutive steps pass without goal-internal progress. Progress is reset by three event classes: an on-goal craft, picking up an input the goal needs, and a skill-library hit or support decision.
4. Priority 1: the next operation on the goal chain. It must precede opportunistic crafting; otherwise greedy crafting consumes the materials that the chain needs (steel turned into currency, engines or aircraft) and the intermediate products never accumulate—once measured at 19,340 failures at stone_flake.
5. Priority 1.4: research. If the goal chain is blocked by a discipline and the agent is eligible, research the lowest prerequisite discipline, recursively down to one that can actually be started.
6. Priority 1.5: opportunistic crafting. Craft only what can be made right now; a known non-repeatable recipe does not count as immediately craftable, or agents would never leave priority 1 to gather.
7. Priority 2: fetch missing inputs. Seek the deficit with a pursuit lock, switching only when a strictly closer target appears in view.
8. Priority 3: random walk. Randomness is the last resort, modulated by curiosity and biased toward unseen cells.

Figure 2. One fixed priority chain for action selection. Higher entries outrank lower ones; the right-hand boxes give the criterion or the date the level was added. Combos returned by levels 0.5/1/1.5 record an approach only; crafting is performed by try_implicit_combine/try_craft.
4.4  Goal direction: planning backward from what is in hand
Long chains are completed not by smarter search but by backward chaining. plan_missing expands the target product along recipes into an operation sequence, then back-propagates the deficit against the agent's actual stock, returning a deficit dictionary and a remaining-operation count. The function went through three corrections, each driven by a counter-intuitive failure.
Correction 1: validate the whole chain first. Checking only up to the first deficit lets an agent pursue institution (depth 12) because it lacks a piece of clay. Only “missing discipline” may not discard the goal—that is precisely the source of “stuck but the population survives”: if the goal is silently dropped, nobody ever researches.
Correction 2: consume stock during the backward pass. The same product can appear as an output several times (stone_flake feeds both blade and knife); each expansion must zero the corresponding need, or demand is double-counted.
Correction 3: report only the next operation's deficit. space_station needs six stone_flake; reporting the whole batch forces the agent to accumulate 12 stones before acting, while one gathering trip yields one stone and costs more than ten steps—so the 120-step commitment expires first. In a probe, 148 of 150 steps were stuck on “missing input.” Changing the deficit from {'stone': 12} to {'stone': 1..2} and capping production at make = min(todo, inputs) made the chain move.
Three brakes accompany the planner: wants_product (is the product still worth making), goal_needs_input (is this pair still needed by the goal chain) and on_goal_chain (is this product on the goal chain). Without them, off-chain products keep eating on-chain intermediates: with stones placed at the agent's feet (127 stones in 300 steps), stone_flake still stalled at 2/6.
4.5  Knowledge: recipes, virtual keys and three diffusion channels
The unit of knowledge is the recipe. The 62 preset recipes cover 60 products plus 26 virtual keys. A virtual key has two semantics: it can be a partner and is not consumed, and it does not occupy inventory. Tactile keys are a restricted subset (touch_hard/smooth/wet/hot), require that the agent has actually touched the item, and are not inherited. Entries that are both product and virtual key (call/word/sentence/exchange) must first be discovered by the individual; without that rule the language and exchange chains are skipped.
Knowledge has a single write entrance: discover. On first discovery the agent records an event chapter, receives a novelty reward 1.0+0.5d(p), appends to global knowledge and the discovery order, and deposits the skill unconditionally. Learning through teaching, pool or broadcast earns 0.5 chapters. Six channels are distinguished: craft (first crafting), repeat (repeat crafting), teach, pool, broadcast and self_grow. Channel bookkeeping is the key diagnostic for “where knowledge comes from”: in the 4,000-step run, teaching contributed 61,555 chapters against 3,814 from crafting, showing that diffusion, not discovery, is the main source of the knowledge stock.
Table 5. The three knowledge-diffusion channels
Channel	Trigger	Range / probability	Ordering	Gate
Teaching	Every step, every agent	radius 3, probability 0.25×imitation	phase descending → depth descending	teacher has more knowledge; prerequisites satisfied
Public knowledge pool	Every 20 steps	global; 0.55 pass, then 0.15 per agent	depth-weighted, product name as tiebreaker	prerequisites satisfied
Cultural broadcast	Every 3 steps	global; 5 random pairs, 2 items each	phase → depth → product name	prerequisites satisfied

All three channels pass prereqs_ok_for: check the discipline, then each prerequisite product (tactile keys via tactile knowledge, virtual keys via discovery, physical prerequisites via the global produced set). Discipline transmission is a separate channel: the pool transmits a set of products without disciplines, so disciplines are registered globally; teaching and broadcast use inherit_disciplines and do not transmit when prerequisite disciplines are unmet.
Information bandwidth is measured in four dimensions (teaching / pool / broadcast / composite) on a rolling growth basis rather than a cumulative one: new chapters per step within a 50-step window. Historical observations therefore show a non-monotonic sequence such as 27.16 → 0.84 → 47.84 → 39.58—the first wave of diffusion saturates and falls back, then the open layer pushes it up again. The knowledge-diffusion half-life is the number of steps until half of the living agents know a product; the 4,000-step run averages 118.32 steps over 210 samples.
4.6  The social layer: reproduction, reputation and role emergence
Reproduction is a three-stage process: pairing → mating → birth. Pairing requires another agent within radius 2, of the opposite mating type, not pregnant and alive; the father-side energy gate is 50, and the mother side adds a conception-feasibility condition 40+20+15=75. This addition came from a measurement: the design's gate of 50 only ensures that “mating is affordable,” but after mating (−20) and pregnancy (−15) the mother has 15 left, below the miscarriage threshold of 40, so nearly every mating ended in miscarriage. With the feasibility condition the pairing→birth conversion still fell from 0.2113 to 0.1015 in this run (the historical run recorded in Design started from 0.2817); the main cause is mate_fail_energy=998,597, far larger than mate_fail_no_partner=658,328.
Children inherit 90% of knowledge (by phase descending and depth descending, taking the first 90%); tactile knowledge is excluded, and disciplines follow a separate inheritance path. Each gene locus comes from either parent with probability 50%, with an 8% chance of a small mutation. Mate choice weights six terms: energy ratio 0.20, ability reputation 0.15, trust reputation 0.15, holding any item 0.15, storage ratio 0.15 and knowledge (40 items = full) 0.20.
Reputation has four dimensions: ability/trust/exchange/other. Crafting and teaching raise ability, gifting raises trust on both sides, exchange raises exchange. In the 4,000-step run ability averages 2.78 and exchange 2.04, while trust and other are zero at every quantile: try_gift fires with probability 0.05×social and requires a non-virtual item in hand plus another agent within radius 1. The trigger surface is too narrow, so the trust dimension never activates. This is an entrance problem, not a weighting problem, and it is recorded as a known limitation rather than a defect.
Roles are not preset; they are produced by seven-dimensional quantiles: knowledge, behavior, social, tools, spatial, reproduction and energy, with more than 40 indicators, labeling any agent above mean + one standard deviation and allowing multiple labels per agent. The final snapshot of the 4,000-step run contains 14 labels (artisan 120, scholar 91, aviator 58, parent 40, explorer 38, forager 27, merchant 24, student 17, hoarder 8, teacher 4, diplomat 4, settler 2, trader 1, none 66), and the historical cumulative set contains 17 (adding leader, inventor, banker and sailor). The “unexpected roles” list is empty, indicating that the observed role set covers the run; but none=66 also shows that about 13% of agents fall near the mean on every dimension.
4.7  Disciplines and phases: translating “missing resources” into “missing knowledge”
Seven disciplines form a partial order: mathematics → physics → chemistry → materials → engineering, with biology and information attached separately. Each discipline declares prerequisite disciplines and levels, a prerequisite discovery (a global product) and the minimum phase at which research may start. Because disciplines are not parallel, the bottleneck shifts from “missing resources” to “missing knowledge”: lacking stone is a symptom; lacking chemical purification is the disease.
Gating has two channels. Explicit overrides assign a discipline and level to specific products (e.g., steam_engine→physics 1, interstellar_travel→engineering 3). Automatic binding by phase applies only to phases 2 and 3 (phase 2 → chemistry, phase 3 → materials) and never to phase 4—self-grown products all have phase 4, and automatic gating would freeze thousands of chains on the spot.
Research is deficit-driven, not random: the only entrance is “the goal chain is blocked by a discipline and the agent is eligible.” It must also recurse to the lowest prerequisite discipline that can be researched. can_research only checks whether this discipline is eligible; when engineering 2 is missing it stays false until materials and physics reach level 1, and no product directly gates mathematics—without recursion the first discipline never starts. This is a logical deadlock, not something tuning can fix.
Phase transitions run as a while loop: one production event that satisfies several gates jumps several phases and writes a timeline entry for each. In the 4,000-step run, primitive→agricultural→industrial all occurred at step 49 (completeness 1.0, depth 7), industrial→information at step 968 (completeness 0.95, depth 7) and information→open at step 1,340 (completeness 0.7687, depth 9).
4.8  The open layer: letting the model write its own recipes
The open layer starts only when all four phases are complete and open_ended is enabled. Every step it computes the potential, advances milestones and tracks the plateau; on the agent side, crafting attempts self-growth with probability 2%.
Self-growth proceeds as follows. The candidate pool is the agent's non-tactile items plus ordinary virtual keys; a double loop generates candidate pairs; each pair is filtered—skip if a recipe already exists, require storage ≥ 2 for same-item pairs, apply sole-copy protection, skip products the agent has not discovered. After shuffling, only the first eight pairs are tried; each pair is classified by a combination rule, and disallowed rules are still tried with probability 0.25 to preserve exploration. A hit registers a new recipe, product, phase (max(phase(a),phase(b),world.stage)) and depth (max(d(a),d(b))+1), and deposits the knowledge unconditionally.
Combination rules themselves evolve: three initial rules (same phase, adjacent phase, chain upstream), and a disallowed rule that is tried accumulates hits until three hits promote it to a new rule. The 4,000-step run added three: cross_phase_0_4@1357, cross_phase_1_4@1375 and cross_phase_0_2@2670.
Sole-copy protection is the most important guard in the open layer. It fires when all of the following hold: not a virtual key, in the preset product set, phase ≥ 2, and the agent holds exactly one copy. The reason is an expensive measurement: after global_shipping was eaten by invent_global_shipping_current at step 2,814, submarine_cable was never produced by step 4,000; after space_station was eaten at step 3,217, interstellar_travel suffered the same fate. Once the sole copy is consumed, frontier candidates no longer include products already produced, so the chain's only copy never reappears and the chain must be rebuilt from zero. The 4,000-step run recorded open_protect_skips=234,374, showing that the guard fires frequently.
The ten potential factors are given in §3.3. The information factor needs a separate explanation: bandwidth_factor is defined as “chapters added since the previous tick / 8,” and it must not be divided by cumulative steps (that would decay bandwidth monotonically to zero); but in steady state the per-step increment itself tends to zero, so the factor stays at zero late in the open layer. A potential below 1.0 is therefore not “the run did not get there” but a consequence of the measurement basis and of the last two chain links.
4.9  The skill library: open admission, maintained quality, decision access
The skill library is the model's only cross-layer knowledge store and the interface to the agent and robot parts of this paper. It has three parts: entries, maintenance and access.
Entries. Each skill records the combination (a,b), product, phase, weight, creation step, last validation step, status (candidate/verified/quarantined/archived), deployment count, successes and failures, consecutive failures, failed agents, holder count, demotion count, revalidation count, chain depth, discoverers, and three bookkeeping fields for suggestions, uses and last use.
Maintenance. Admission has no gate: first discovery deposits, death deposits unconditionally, self-growth deposits, and a use of a missing entry creates it. Quality is maintained by five mechanisms:
• Promotion: a candidate with at least two successful deployments becomes verified; when the verified pool is full, only a candidate strictly better than the weakest verified entry (by weight then depth) may replace it—ties do not swap.
• Revalidation: every 500 steps, sample 10% of verified entries, at most three; if no living agent satisfies the prerequisites, quarantine; success multiplies weight by 1.05, failure by 0.8, and three distinct failing agents trigger quarantine.
• Pruning: keep only the highest-weight entry per product; remove anything with weight < 0.2.
• Capacity eviction: when over capacity, evict non-verified entries in ascending weight and depth.
• Verified cap: the number of verified entries may not exceed half the capacity.
Capacity was changed on 2026-10-06 to scale with the current product set:
K = max(60, round(0.20·|P_t|)),   K_verified = max(30, round(0.50·K))
The reason was that a fixed capacity of 60 was overwhelmed in the open layer: the run accumulated 125,370 admission events and 97,400 distinct entries, and a capacity of 60 would have retained 60 of them (about 0.06%). With the proportional rule, the capacity at 4,000 steps is exactly round(0.20× 11,175)=2,235, matching the observed pool size. The sieve did not change; only the basket grew: admission, promotion, pruning, revalidation and eviction ordering are untouched.
Access. Before the change, the library was written but never read—execution consulted only the agent's own discovered set, and the old deployment rate measured “is the entry still in the pool,” so it was necessarily zero. Six positions now connect the library to the decision path (Table 6).
Table 6. Six access points to the skill library
#	Location	Behavior	Purpose
1	choose_action_with_goal, priority 0.5	after physiology, before goal maintenance, call skill_step; on a hit return (combo,a,b)	let group-verified practice outrank individual plans
2	craft_step	ask the library first (using the per-step cache)	reuse verified recipes while working a goal chain
3	instant_combo	ask the library, then run the original enumeration	reuse verified recipes in opportunistic crafting
4	repeat_craft	_repeat_skill takes usable_for by descending depth, checks need_make/consume, then crafts directly	repeat crafting no longer depends only on individual memory
5	frontier_target	when no frontier candidate exists, _skill_targets adds up to four deepest library products	a fuse against target fallback when the frontier is empty
6	refresh_goal	if the goal cannot currently be planned but the library supports it, keep the commitment	prevents premature abandonment of deep goals

usable_for has three gates, all required: wants_product (is the product still worth making), holds_pair (are the inputs actually in hand) and recipe_usable (phase, prerequisites, ownership, tactile labels and discipline, all checked). The library only advises and never bypasses a rule. Four disciplines limit side effects: advice only, with no change to individual knowledge; no gate bypassed; a reward of only 0.05 (far below a first-discovery reward); and intent valid for the current step only (cleared both at the start of the decision and at the start of the turn).
Hot-path overhead is held to roughly ten percent: lookups start from “what is in hand” and consult an {item: skills} index instead of scanning the pool; caches are per step; a single decision inspects at most eight entries; and one agent records at most one suggestion per step.
4.10  Metrics: the measurement basis matters more than the number
The metric layer follows “independent of implementation”: every metric has its own numerator and denominator, and the basis is written into the field name. Several are critical:
• Dual denominators. Mean event chapters, mean novelty reward and mean knowledge are reported both per living agent and per cumulative agent (including the dead). In the 4,000-step run mean knowledge is 265.00 versus 106.94, a factor of 2.5; any statement about “knowledge per agent” must say which basis it uses.
• Deployment rate. The old basis asked whether a self-grown entry was still in the pool (retention); the new basis is uses / max(1, total_entries) (real use). The two are not comparable across versions.
• Hit rate. uses / suggestions, naturally ≤ 1.
• Self-grown use share. self_grown_uses / uses. It is 0 in the 4,000-step run, while all 3,058 uses concentrate on preset products such as barter, trade and steel—direct evidence for the “scale grows faster than utility” finding discussed later.
• Visible failures. All 20 counters enter the report; every zero must be explained.
5  Results: a 4,000-step autonomous run
5.1  Setup and reproducibility
The main result is one complete 4,000-step autonomous run (Acceptance). Table 7 gives the configuration. Four thousand steps were chosen because the open layer starts at step 1,340 and the four chains stabilize by step 2,000: the horizon is long enough to observe how knowledge grows after the open layer starts, yet short enough that per-step cost does not turn the experiment into tens of hours.
Table 7. Configuration of the 4,000-step run
Item	Value
Command	python -u main.py --budget 4000 --open-ended --all --seed 0 --log-every 1000 --save <snapshot>
Ablation	A3 (revalidation on, POMDP on)
Initial / maximum population	40 / 500 (ceiling reached before step 1,000)
World	120×120 grid, 5 terrains, 21 materials, 26 virtual keys, 62 recipes, 60 preset products
Runtime	Python 3.12 + numpy; PYTHONHASHSEED=0
Steps / stop reason	4,000 / budget
Wall time	34,241.5 s (8.560 s/step)
Phase	open
Products (preset + self-grown)	11,175 (60 + 11,115)

Reproducibility rests on three things: the same seed yields the same trajectory (PYTHONHASHSEED=0); the structural audit returns fail=[] with only two whitelisted warnings from narrative junctions; and the preset knowledge tables are not polluted at runtime (the training path has its own fingerprint guard). It should be noted that this run and the other 4,000-step run cited in Design are not the same trajectory (open-layer start 1,340 versus 2,420); §5.11 and Appendix C explain the difference and how it is handled.
5.2  Phase transitions and the four chains
Phase transitions show a compressed–accumulate–burst rhythm (Table 8). Step 49 jumps two phases at once, which can be read as the primitive and agricultural gates being satisfied simultaneously once language and fire are lit; step 968 satisfies the industrial gate (completeness 0.95, depth 7), and step 1,340 satisfies the information gate (completeness 0.7687, depth 9). The “depth” column is the depth of the phase being completed, not of the target phase—this is the most commonly misread feature of a two-part gate: it judges whether the current phase graduates, not whether the next phase is eligible.
Table 8. Phase transitions and chain depth
Step	Transition	Completeness	Depth	Note
49	primitive → agricultural	1.0000	7	simultaneous with the next jump
49	agricultural → industrial	1.0000	7	while loop
968	industrial → information	0.9500	7	industrial gate satisfied
1,340	information → open	0.7687	9	information gate satisfied; open layer starts

At 4,000 steps the four cross-stage chains stand at: production 25/25 (intelligent_network), trade 10/12 (missing global_market and e_commerce), sailing 7/9 (missing global_shipping and submarine_cable) and aviation 7/7 (interstellar_travel first discovered at step 1,443). Two chains complete, two incomplete, unlike the historical baseline in which all four completed; §5.11 explains why.

Figure 3. The 4,000-step run: chains and open-layer growth. (a) completion of the four cross-stage chains over time; (b) self-grown knowledge, with the potential stable after step 2,000 (final value 0.8264). Data from Acceptance.
5.3  Population, reproduction and energy
The population reaches 500 before step 1,000 and stays at the ceiling. Over 4,000 steps there are 1,199 births and 739 deaths, a net gain of 460; 11,816 successful pairings, a pairing→birth conversion of 0.1015 and 2,691 miscarriages. Conversion falls monotonically over time (0.2113 → 0.1376 → 0.1092 → 0.1015). Mechanically, as knowledge grows agents spend more time crafting and teaching and less time in mating windows; at the same time mate_fail_energy reaches 998,597, so “not enough energy” rather than “no partner” (658,328) is the main cause of pairing failure.
Final mean energy is 53.17, with quantiles 24.01 (10%), 36.14 (25%), 52.32 (50%), 71.30 (75%) and 85.01 (90%). The distribution sits above the survival line: even the 10% quantile holds 24 energy, so the population is not on the edge of famine and can sustain both long-chain labor and reproduction.
5.4  Knowledge diffusion: diffusion matters more than discovery
The run accumulates 130,099 event chapters: teaching 61,555, public pool 42,783, self-growth 11,115, broadcast 10,832 and first crafting 3,814. Teaching alone contributes 47.3% and is the main source of the knowledge stock; self-growth contributes 8.5%, broadcast 8.3%, and “discovered it myself by crafting” only 2.9%. The distribution supports a counter-intuitive judgment: in a long-horizon civilization model, the efficiency of diffusion constrains frontier progress more than individual discovery does.
Composite bandwidth is 52.4 (a rolling estimate of new chapters per step) and the knowledge-diffusion half-life is 118.32 steps over 210 samples. Half-life here means the steps needed for a product to be known by half of the living agents; 118 steps against a 4,000-step horizon is a fast diffusion rate, indicating that the three channels' gates are not blocking knowledge.
5.5  Social structure and roles
Social complexity is 58.11, with 16,515 alliances, an exchange frequency of 6.37 and a trade frequency of 11.83. The final role snapshot contains 14 labels and the cumulative set 17; artisan (1,538 cumulative), forager (1,408), explorer (1,313) and parent (1,672) are the four most stable roles, while scholar (685), inventor (848) and aviator (878) are clearly knowledge-and-tool-driven. sailor appears only between steps 1,000 and 3,500 (cumulative 16, peak 11), consistent with the stalled sailing chain; banker accumulates 62 but has a final peak of 0, indicating that contract behavior is pulsed.
none=66 deserves attention: about 13% of agents exceed mean + one standard deviation on no dimension. This is not a defect but a necessary consequence of quantile labeling—at any moment some agents sit in the middle of every distribution—but it reminds us that role emergence is a relative judgment, not an absolute taxonomy.
5.6  Disciplines: six activated, one inert
Discipline levels (living agents) are: mathematics level 1 for 500 agents, physics level 2 for 500, chemistry level 1 for 500, materials level 2 for 500, engineering level 3 for 500 and information level 1 for 500—six disciplines per agent and ten levels in total. Cumulative research actions are only 325, with research_fail=0 and discipline_gate=83. This shows a “research once, then broadcast” mechanism rather than repeated research, and confirms that the discipline gate actually intercepts (83 times) rather than idling.
Biology remains at level 0 for everyone and gates no product. This is by design, not a defect: it is retained for the completeness of the discipline partial order and as a future attachment point.
5.7  Economy, sailing and aviation: counts versus first-discovery steps
On the economic side, there are 749 markets, 4 currencies and 3 contracts; the national market is reached at step 1,006, while the global market and e-commerce are not. On the sailing side every count field is 0, yet the “overseas trade reached” step is 968. On the aviation side there are 31 combustion engines, 25 airplanes, 4 rockets and 4 satellites, while space stations and interstellar travel have counts of 0 but reached steps of 1,341 and 1,443 respectively.
These apparently contradictory numbers come from two bases: counts are cumulative manufactures, whereas reached steps are first discoveries (reached). A first discovery can occur through teaching, the public pool or broadcast without the agent ever manufacturing the item. It is therefore coherent that “overseas trade is known at step 968 while the sailing count is 0”: knowledge diffuses first and manufacturing lags. Conversely, this shows that a reached step cannot be used as a capability metric—another instance of the paper's recurring point that the measurement basis matters more than the number.
The actual sailing bottleneck is the boat: sail_no_boat=80,747, against sail_no_compass=424 and sail_no_port=1,399. The only real aviation gap is fuel: aero_no_fuel=72,578, with aero_no_engine=0 and aero_no_nav=0. These numbers turn “what is missing” from narrative into an operational diagnosis.
5.8  The open layer: 11,115 new items and a potential of 0.8264
The open layer starts at step 1,340 and accumulates 11,115 self-grown items by step 4,000, an average of 2.78 per step; the deepest self-grown chain is 80; there are 6 combination rules, 3 of them new in this run; and one milestone (M1: social potential @1,340, potential 0.8808, six strong factors).
The final potential is 0.8264, with ten factors: knowledge 1.0000, tools 0.9333, social 1.0000, information 0.0000, population 1.0000, energy 0.5317, production chain 1.0000, trade chain 0.8333, sailing chain 0.7778 and aviation chain 1.0000. The composition is clear: knowledge, tools, social, population, production and aviation are full or near full, while energy (0.53) and information (0) are the main losses, and trade and sailing are the last two unfinished links. Given the measurement basis of the information factor (§4.8), 0.8264 is in fact close to the ceiling under that basis.
5.9  The skill library: from 60 to 2,235 entries
The evolution of the library is the single most important result of this run (Table 9).
Table 9. Skill-library evolution over 4,000 steps
Metric	Value	Note
Capacity / occupancy	2,235 / 2,235	capacity = round(0.20 × 11,175)
candidate / verified	2,190 / 45	verified share 2.0%
Admission events / distinct	125,370 / 97,400	distinct = pruned 49,461 + evicted 45,704 + resident 2,235 (closes exactly)
Promotions	58	at least two successful deployments and strictly better than the weakest verified
Revalidations (success/failure)	24 (24/0)	10% every 500 steps, at most 3
Pruned / evicted / demoted	49,461 / 45,704 / 13	deduplicated per product; ascending weight and depth
Mean weight / max depth	0.5003 / 80	most entries were never verified and stay at the initial weight
Suggested / used	5,116 / 3,058	hit rate 0.5977, deployment rate 0.0244
Use split (first/repeat)	258 / 2,800	repeat use 91.6%
Self-grown uses	0	all 3,058 uses fall on preset products

Three conclusions follow.
First, the capacity change works. With a fixed capacity of 60, only 60 of 97,400 distinct entries could survive (0.06%); proportional capacity retains 2,235 (2.3%), about 37 times more. The price is eviction pressure and time: this run evicted 45,704 entries, and in the same-parameter comparison at step 3,000 the change added about 11% to wall time (3,211 s → 3,581.5 s).
Second, scale and utility are decoupled. Of 2,235 entries only 45 are verified, and 98% of weights sit at 0.5; all 3,058 uses concentrate on preset products such as barter, trade and steel, with zero self-grown uses. Open admission does let knowledge flow in, but maintained quality has not yet refined self-grown knowledge into reusable authoritative skills. This is the paper's most important negative result and the first future-work item in §9.5.
Third, repeat use vastly exceeds first use (2,800 versus 258). This fits the library's role as a reproduction mechanism: it mainly helps agents repeat reliably what has already been verified rather than teach them something new. Judging the library by first-use rate therefore badly underestimates it.
5.10  Visible failures: the story told by 20 counters
Table 10. Principal failure counters (4,000 steps)
Counter	Value	Reading
combine_fail_prereq	209,401	crafting fails mainly because prerequisites are unmet, not because items are missing (that counter is 0)
mate_fail_energy	998,597	the main pairing failure is the energy gate
mate_fail_no_partner	658,328	“no partner” is second
sail_no_boat	80,747	the sailing bottleneck is the boat
aero_no_fuel	72,578	fuel is the only real aviation gap
exchange_no_partner	38,597	exchange lacks a partner
exchange_no_medium	1,717	no exchange medium
miscarriage	2,691	matches the miscarriage count
discipline_gate	83	intercepts by the discipline gate
research_fail	0	research never fails
take_gone / hands_full / storage_full	0 / 0 / 0	eliminated by the single-slot patch and nearby placement

The contrast between combine_fail_prereq=209,401 and combine_fail_items=0 is the most informative: the model is not short of things but of prerequisites. That redirects optimization from “give more resources” to “supply prerequisites”—and prerequisites are precisely knowledge, disciplines and phase. research_fail=0 likewise shows that the discipline path is not blocked by failed research; what blocks is the judgment of whether to research at all.
5.11  Comparisons and ablations: what three changes altered
Capacity change. In the same-parameter comparison at step 3,000, the pool before the change was 60/60 with candidate 30, verified 30 and 16,639 evictions; after the change it was 658/658 with candidate 619, verified 39 and 12,656 evictions; wall time for the segment rose from 3,211 s to 3,581.5 s (+11%); cross_sail moved from 8/9 to 9/9, self-growth from 3,078 to 3,229 and potential from 0.834 to 0.8432. In the preset phase (60 products) behavior is field-for-field identical to history—the acceptance basis for the “floor plus ratio” design.
Access change. Over 400 in-process steps: 567 suggestions, 411 uses, hit rate 0.7249 and deployment rate 0.2753, with the most-used entries being barter (314) → trade (20) → steel (2); before the change no skill on this path was ever read (deployment rate identically zero). In a quiet environment, 800 steps cost 69.19 s with the library versus 62.67 s without—an increase of 6.52 s, about 10%. At 4,000 steps the hit rate falls to 0.5977, showing that access remains effective over long runs while the hit proportion declines as the pool grows.
Trajectory divergence. Both changes alter individual behavior and therefore macroscopic trajectories. Compared with the historical baseline (real_full.out, 9,000 steps), this run (after the access change) has the same production chain at 25/25; trade 12/12 → 10/12; sailing 9/9 → 7/9; potential peak 0.874 → 0.8264; self-growth 20,523 → 11,115; open-layer start 2,420 → 1,340; submarine_cable reached historically at steps 6,000–7,000 but not here; interstellar_travel reached historically at 6,000–7,000 but here already at 1,443. The access change is not a neutral performance patch but a policy perturbation: it advances aviation and delays sailing. For such systems, “identical before and after” can only be demanded in the preset phase; once the open layer starts, any change to the decision path legitimately forks the trajectory.
5.12  Discussion of results: three conclusions
Conclusion 1: long-horizon knowledge production can be driven by structure plus goal direction rather than by stronger search. A completed 25-layer production chain, six activated disciplines and 11,115 self-grown items do not come from more compute or a smarter policy but from four structural devices: a recipe graph, backward chaining, phase gates and discipline ordering. Civ's contribution is to write these devices as auditable code.
Conclusion 2: the bottleneck has moved from resources to knowledge, institutions and fuel. Failure counters show zero missing items, 209,000 missing prerequisites, 80,000 missing boats, 72,000 missing fuel and 83 discipline interceptions. Civilization is no longer stuck on “not enough stone” but on “we know it and cannot build it,” “we can build it but lack the institution,” and “we have an engine but no fuel”—exactly the last three links of the five-stage chain.
Conclusion 3: library access changes macroscopic trajectories but not yet the knowledge structure. Access makes skills genuinely used (3,058 times) and moves deployment from 0 to 0.0244, but almost everything reproduced is a preset skill; self-grown knowledge still flows in without flowing out. The next step is not to enlarge capacity further but to let self-grown knowledge enter the verified set and be genuinely deployed.
6  Grafting the model onto robots
6.1  Three breaks
Connecting a symbolic world such as Civ to a real robot requires crossing three breaks.
The semantic–geometric break. A “stone” in Civ is a symbol; a stone in a robot's world is a point cloud, a grasp pose and a set of force readings. The mapping from symbol to geometry cannot rely on a large model “looking at a picture”; it needs a scene graph as an intermediate layer—an object inventory, attributes, spatial relations and affordances. This is what VLM + 3DSG (3D scene graph) work does.
The discrete–continuous break. Civ's actions are discrete (take, place, craft, research); a robot's actions are continuous (joint trajectories, torques, impedance). Discrete actions must be translated into “skill primitive + parameters” and then executed by a low-level controller; the translation layer must handle the fact that the same discrete action takes different parameters on different objects.
The cognition–safety break. A large model can plan “put the kettle on the stove,” but it cannot decide at what current the breaker must trip. Safety requires hard real-time behavior (milliseconds) and determinism (not sampling), whereas cognition is seconds-scale and probabilistic. Mixing the two sacrifices either safety or intelligence.
6.2  A three-layer grafting architecture
The frequency tiers in Assets—millisecond local safety loops, 10–100 ms local perception and gait, second-scale cloud semantics—can be merged with the cognition–execution split in Workflow into one diagram (Figure 4). The cognition layer (seconds, networked) understands, retrieves, decomposes, orchestrates and validates constraints. The execution layer (10–100 ms) turns semantic actions into trajectories and forces. The safety layer (milliseconds, 100% local) handles overcurrent, torque limits, impulse, slip, tilt, e-stop and action atomicity.

Figure 4. Three-layer grafting: cognition, execution and safety. The cognition layer emits only semantic commands and task-level parameters; the execution layer translates those parameters into trajectories and forces; the safety layer backs everything with local hard constraints. The three exchange data through interface contracts, and the model never writes current, torque, impedance or e-stop fields directly.
The architecture has one non-negotiable boundary, stated verbatim in Assets:
The model may output only semantic-level commands or task-level parameters; it may not directly output current, torque, impedance parameters or e-stop commands. Safety judgments use hard thresholds or conservative quantiles, and may not be replaced by light/medium/heavy fuzzy membership.
The engineering meaning is that the cognition layer's output must be inspectable by software, not directly executable by an actuator. The model says “pour 250 g at 92–96 °C,” not “pump voltage 3.3 V”; it says “light/medium/heavy/unknown,” not “joint 3 torque 12 N·m.”
6.3  The task-domain plugin layer: a new task as a new domain pack
Civ itself is one domain (the civilization domain), but robot tasks are diverse. The model is therefore wrapped in a task-domain plugin layer (taskdom). A new task is a new domain pack containing item and material tables, n-ary recipes, an action table, observation encoding, rewards and potential, a curriculum, feasibility auditing, a skill list and adapters; the generic layer (action-table construction, observation assembly, contract audit, curriculum sampling, feasibility, option interface, baselines, adapters, datasets) knows nothing about the specific domain.
Declarativeness shows up in three places: recipes are n-ary (1-ary means extraction, e.g., cabinet → coffee_bean; 3-ary means “grounds + water + machine → coffee”), actions carry preconditions and writes (brew requires water_hot, pour requires a person at the machine), and success modes are selectable (hold/deliver/store/discover). The same assert_contract runs on the civilization domain, the coffee domain and a template domain, which shows the abstraction was not tailored to one domain.
Contract invariants I1–I10 are the executable criteria of this layer:
Table 11. Task-domain contract invariants
ID	Criterion	Consequence of violation
I1	observation shape and dtype match the declaration	policy input misaligned
I2	action mask written twice (obs["mask"] and info["action_mask"] from one source)	sampling illegal actions
I3	info fields complete	no diagnostics on the training side
I4	same seed + same actions → same trajectory	experiments not reproducible
I5	illegal actions do not raise; they consume a step and incur a penalty	sampler crash or free steps
I6	terminated and truncated are mutually exclusive	episode statistics corrupted
I7	Φ and the shaping term agree	PBRS precondition broken
I8	at least one legal action exists at every step	policy pinned
I9	per-step cost independent of step count (ratio of last to first 200 steps ≤ 1.5)	throughput collapses over time
I10	no global leakage in observations	train/test leakage

The physical seam is the layer's cleverest device. step(action, physical=False) means “the policy emitted an action but the real robot failed to execute it”; mark_physical_failure(i) records it in failure_counts, consumes a step and returns the same termination/truncation semantics. “Success in simulation, failure on hardware” thus stops being two incomparable worlds and becomes two transition classes in the same MDP. For training this provides positive examples of physical failure; for acceptance it lets the success rate decompose into decision success × physical success.
6.4  From the skill library to a behavior tree: plan, execute, write back
Workflow decomposes “make a pour-over” into a six-stage behavior tree: prepare the cup (take cup, place on scale, tare, put the dripper on) → insert the filter (take a filter, fold the seam, place it, rinse, discard rinse water) → beans and grinding (open the canister, scoop, weigh 15 g, pour into the grinder, select medium-fine, grind, pour grounds into the dripper, tap level) → boil water (fill the kettle, return to the base, switch on, wait for 92–96 °C) → pour and extract (30 g bloom for 30 s, staged pours to 250 g, wait for drawdown) → finish and deliver (remove the dripper, discard the filter and grounds, check the level, lift the cup, hand it over).
The tree is not hand-written; it is expanded after retrieval from the skill library. The LLM agent treats the library as an API signature, retrieves the open-layer skill “make a cup of coffee” and expands it into those nodes. Every node must ground out in a real vessel, ingredient and sensor rather than in an abstract primitive—the correction of an earlier round that “wrote the execution layer as generic skill primitives and lost the physical detail of coffee.”
The interface from skills to execution is option_api: option_table() lists options, validate(index) checks preconditions, and plan_options() translates the static plan of a full chain into a sequence of OptionSpecs that a real robot executes as written. The convention is explicit: call env.step(index) only if the physical action succeeded; call env.step(index, physical=False) if it failed. SIMULATED_ONLY=True is an honest marker: the option interface has been validated in simulation only, and real-robot integration requires replacing the implementation rather than pretending the path is connected.
Execution must also write back. Workflow requires writing the actual dripper model, dose, water mass, temperature, extraction time and retry count back to the instance layer of the skill library, rather than recording only “coffee skill succeeded.” This is structurally identical to Civ's library: the entry layer records the method, the instance layer records this occurrence, and keeping them separate preserves generality without losing concrete experience.
6.5  The execution layer: dividing work between VLA and MoveIt 2
The division of labor is one sentence: semantically dense actions with moderate precision go to VLA; precision force and trajectory actions go to classical control; logic and monitoring actions go to behavior-tree leaves.
Table 12. Execution mode and frequency for coffee actions
Action	Execution	Feedback	Frequency
Grasp cup, place on scale	VLA visual servo grasp + force-controlled placement	wrist camera, gripper force, scale zeroed	vision 10–30 Hz; placement force 100–200 Hz
Seat dripper on cup	precision force control + visual alignment	gripper force, side camera	200 Hz
Extract one filter	VLA thin-sheet grasp + suction/friction	visual separation check, thickness sensor	10–20 Hz
Fold filter seam	dual-arm or fixture cooperation + trajectory planning	visual keypoints, force feedback	100 Hz
Rinse filter	low-flow pouring from kettle	visual level, scale increase	20–50 Hz
Open bean canister	contact operation (twist or lift lid)	lid-type vision, torque feedback	200 Hz
Scoop and weigh 15 g	scooping with scale closed loop	electronic scale	scale 10 Hz, scoop 5–10 Hz
Grind	hand crank or electric switch	torque, speed, hopper vision	discrete for electric; 2–5 Hz for hand crank
Pour grounds into dripper	VLA pour + tap	bed evenness vision, weight	10–20 Hz
Fill kettle	align to tap + visual level	visual level, weight	10 Hz
Press kettle switch	contact press	force feedback, indicator light	discrete + visual confirmation
Bloom with 30 g	circular trajectory + flow control	live weight, bed vision	trajectory 50–100 Hz, scale 10 Hz
Staged pours to 250 g	as above, staged by scale reading	scale, level vision, time	50–100 Hz
Wait for drawdown	wait + visual/scale monitoring	stable scale, level vision	1–5 Hz
Remove dripper, discard	VLA grasp + move to bin	vision, force control	10–30 Hz
Carry and deliver cup	mobile base + arm stabilization	vision, IMU, force control against spill	base 10–20 Hz, arm 100–200 Hz

The scientific value of the table is that it breaks “can a large model make coffee” into 16 actions, each with an execution mode, a feedback signal and a frequency. Every action has an answer to “who executes it” and “what closes the loop,” rather than a single sentence “VLA does it.”
6.6  The safety layer: A/B tables, the force representation family and interface contracts
The safety layer can be summarized as three tables.
The first is the A/B split. Table A covers scenario-inherent risks that must be closed locally: sensor noise, drift and temperature drift, overcurrent, torque limiting, slip, leg jam, load-center offset, contact impulse, material yield pressure, thermal power limiting and action atomicity. Table B covers cloud-amplified risks addressed through communication, contracts and checks: cloud-side force-semantic review, token cost, output randomness, API rate limits, force-data privacy and context overflow. Quadrupeds and humanoids need separate tables because contact modes and instability mechanisms differ: a quadruped watches foot six-axis force, joint current, cargo IMU and strap tension, while a humanoid watches plantar pressure distribution, ZMP/capture point and fall protection.
The second is the layered placement of the force representation family. The same “force” has different representations at different layers:
Table 13. Layered placement of the force representation family
Layer	Representation	Main use	May the model output it?
Sensor	force → voltage / frequency / ADC	raw acquisition, range, resolution, noise	no
Actuation	force → current / torque	current-loop limiting, overcurrent protection	no
Control	force → impedance / admittance	compliant control, contact loop	no (task-level parameters only)
Safety	force → slip rate / impulse / conservative quantile	hard decisions on slip, collision, instability	no
Policy / learning	force → distribution / membership / reward / information gain	semantic review, active exploration, training	only light/medium/heavy/unknown
Theory	force → cotangent vector	unified description	no new field

The table answers a very practical question: why can't a large model output torque directly? Because torque is an actuation-layer representation whose units, limits, temperature compensation and frame are fixed by hardware; even if the model “says the right number,” it cannot guarantee that the number is safe at the current temperature, load and joint limit. Layering the representation is what decouples “semantically correct” from “physically safe.”
The third is the interface contract. A contract must state units, frame, acquisition timestamp, range, resolution, noise, confidence, validity, maximum age, timeout action, calibration identifier, calibration temperature, update rate and maximum latency. A real force-sensor record looks like this:
unit: N                  frame_id: ft_sensor_link
stamp: acquisition_time  range: [0, 500]
resolution: 0.1          noise_sigma: 0.05
confidence: 0.95         valid: true
max_age_ms: 10           timeout_action: safe_stop
calibration_id: ...      temp_at_cal: 25.0
The torque-command field is explicitly marked source: controller_only with the note “the model may not write this field”; the force-semantics field is marked cloud/policy-only with the enum ["light","medium","heavy","unknown"], schema: strict and local action validate_or_discard. The contract plays the role of the law of integration: it is not advice but an admission threshold, and fields that fail it are discarded locally.
6.7  Body self-identification and capability gates
The agent reference implementation contains a module that is easy to overlook but essential: body self-identification and body allocation. The system recognizes hands, arms, feet, wheels and head; “take” is allocated to the left hand, right hand or both, and “walk” to feet or wheels; generated behavior-tree nodes carry a body_part; if the robot lacks the part, the node returns blocked rather than faking execution.
This corresponds directly to the discrete–continuous break in §6.1: the same skill (“take the cup”) maps to different effectors on different bodies; a humanoid without hands cannot take, only push or ask for help. The demonstration profile of the reference implementation is a biped with hands=0 arms=0 legs=2 wheels=0 mobility=biped; it has no hands, so taking tasks are correctly blocked while walking tasks are allocated normally. The stance “better blocked than falsely successful” is the same value as Civ's “failures must be visible.”
6.8  Semantic-collapse repair: turning skill text into executable nodes
Skills in the library are written in natural language, and compiling them directly into behavior trees produces “semantic collapse”: several actions in one sentence, abstract nouns in action positions, the same word serving as target and material, step numbers out of step with actual positions. The agent layer repairs this with 12 operators (Table 14), each with a signal, an operator and an acceptance criterion.
Table 14. Twelve classes of semantic collapse and their repair operators
ID	Name	Signal	Operator	Acceptance
C0	information collapse	missing slots / ambiguous reference / constraint conflict	AskClarification	all critical slots present
C0b	clarification collapse	hypotheses indistinguishable / dependency unconfirmed	AskMinimalSufficient	≤ 6 turns and hypotheses distinguishable
C1	folding collapse	“repeat / perform N combinatorial inventions”	ExpandFold	expanded count = N
C2	abstraction collapse	market / institution / radio in an action position	GroundAbstract	no abstract node in an action position
C3	reference collapse	one word as target, material and trigger	BindRole	unique role
C4	instance collapse	the same node appears several times	Instantiate	unique instance_id
C5	level collapse	depth inconsistent with step count	RebuildLevel	levels = topology
C6	index collapse	step N does not match its actual position	RebindDependency	100% of dependencies resolvable
C7	coverage collapse	an item in the eight-class list is missing	BuildCoverage	unhandled=0
C8	pragmatic collapse	term stacking / invalid verb-object	GroundTerm	node executable and observable
C9	temporal collapse	parallel written as serial or vice versa	LayerTopology	acyclic / intra-layer parallel
C10	risk collapse	risk items lost or not injected	InjectRisk	every risk has a landing point

Take SG-0001 (a water-flow derived skill). Its 86 linear steps contain 70 “N consecutive combinatorial inventions” (C1), 14 abstract nouns in action positions (C2) and 2 step-index mismatches (C6). After repair it becomes an executable plan with 86 steps, 70 folded nodes, 2 risks, 41 coverage items, unhandled=0 and confidence 0.9. Without this layer, a skill library is just a pile of readable but unrunnable text.
6.9  Write-back and the flywheel
Grafting is not one-way “model to robot.” Write-back happens at three levels:
1. Instance-level write-back: dose, water mass, temperature, extraction time and retry count return to the library for future retrieval.
2. Failure-case write-back: “task → root cause → patch” enters a failure-case library supporting similar-case hits, cross-task and cross-application reuse, patch retry and verification, and degradation of stale patches.
3. Contract write-back: calibration error, latency quantiles and force-tracking error enter acceptance data for the next round of threshold calibration.
These three levels mirror Civ's “event chapters—knowledge table—skill library”: individual experience (instances), group knowledge (skill entries) and system constraints (contracts) are stored separately, each with its own invalidation and update mechanism.
6.10  Acceptance metrics for grafting
Robot-side acceptance cannot rest on task success rate alone. Following Assets and Workflow, an operational set is: latency p50/p95/p99; e-stop trigger rate; false-positive and false-negative rates; task success rate; safety-failure rate; tokens per kilometer; force-tracking error RMS and p95; slip-detection delay p95; leg-jam detection delay; overcurrent trigger delay; impulse detection rate; load-offset false alarms and misses; force-semantic review accuracy; and entropy reduction rate.
What these metrics share is that each can be described in terms of who measures it, how, and for how long. Latency, for example, needs separate timeout thresholds for dangerous and low-risk actions rather than one global “800 ms”; force-tracking error must be compared within one calibration identifier and one temperature band, or drift contaminates the conclusion. The methodological point is not the metrics themselves but that every metric must correspond to a contract field—a metric without a contractual basis cannot be accepted even if it is measured.
7  An agent built on the civilization-model skill library
§6 described the interface through which grafting happens; this section describes how the agent actually runs after grafting. The reference implementation is a self-contained single package (Agent v1.4): at build time the skill library is loaded into SQLite, and at run time the agent depends only on agent.db and reads no external skill file.
7.1  System form: build time separated from run time
The package is layered as follows:
• T0, the general task engine: a 2,235-entry skill library, six-section semantic restoration, semantic-collapse repair, long-horizon decomposition, behavior-tree compilation, action primitives, vision–language interaction, and execution monitoring and learning.
• T1, general support: a SQLite world model, a fuzzy-signal engine, a case/failure/patch/regression flywheel, safety gates and a model gateway.
• A1/A2, applications: a companion application (content, voice, memory, personality, touch, NFC) and an execution application (behavior trees + a placeholder for the low-level controller + safety supervision); there is also a home-medical vertical (13-step consultation, negative-symptom detection, ACS escalation, deterministic department suggestion, strict JSON validation) sharing the same model gateway.
• Hardware interface: DeviceAdapter handles audio, expression, vibration, TTS and network state; touch events go to touch_events; NFC and voiceprint are software stubs.
Separating build time from run time makes the system auditable: once the database is built, run time is unaffected by external files; the SHA-256 and build time of agent.db (about 107 MB) are recorded in the archive, so any run can be traced to one knowledge base.
7.2  The data foundation: how 2,235 skills become a library
Table 15. Agent data foundation (v1.4)
Table / metric	Value	Meaning
Skills	2,235	matches the skill-pool size of the 4,000-step acceptance run
Execution steps	113,894	total linear steps across all skills
Six-section slices	13,410	2,235 × 6 = 13,410; exactly six slices per skill
Folded steps	83,341	total folded “N consecutive combinatorial inventions”
Instances	184,490	instantiations of the same node at different steps
Coverage items	73,898	entries in the eight-class coverage matrix
Risk items	4,425	including 4,380 step-index mismatches
Collapse rules	12	C0–C10 plus C0b
Fuzzy signals / membership functions / rules	10 / 21 / 8	distance, angle, blur, confidence, TTC, SNR, RTT, jitter, force, speed
Clinical modules / steps / red flags	12 / 13 / 6	home-medical vertical
Capabilities / rooms / household objects	10 / 5 / 9	home semantics and world model
Hardware profiles	1	e.g., hands=0 arms=0 legs=2 wheels=0 mobility=biped

The most important point is the common origin of the library. The number 2,235 matches the pool size in Export exactly, and so do the entry fields: weight 0.500, deployment 0, success 0, failure 0, holders 1, revalidations 0. Judging from the number and the field values, the agent is not using “another body of knowledge” but the Chinese translation of the very 2,235 skills that Civ had deposited by step 4,000. This is the strongest evidence for “skill-library transfer”: what is transferred is neither an algorithm nor a prompt but a set of knowledge that has already been produced, filtered and accounted for in an open world.
7.3  Six-section semantic restoration
Each skill is restored into six slices (definition / depth / layers / execution / risk / summary), the core data structure for going from text to execution.
Table 16. Fields and uses of the six sections
Section	Content	Use
definition	skill ID, title, phase, direct recipe, original identifier	identify what this is
depth	true semantic dependency depth, original encoding length, linear steps, folded steps	estimate execution cost
layers	L1 materials and natural observation / L2 language and cognition / L3 social exchange and institutions / L4 communication and technology / L5 final composition	determine which prerequisite world is needed
execution	expanded linear steps, including ExpandFold(n=k) nodes	compile the behavior tree
risk	blocked dependencies and step-index mismatches	inject recovery nodes
summary	one-sentence summary	retrieval and explanation

For SG-0001: it belongs to the open layer, its direct recipe is “discovery + previous products of this chain → this product,” the true semantic dependency depth is about 28 layers, the original encoding length is 80, the linear step count is 86 and the folded-step total is 70. The layer split gives nine materials and seven natural observations in L1, seven language nodes in L2, four social-institution nodes in L3, radio in L4 and “water flow” in L5. Of the 86 execution steps, 70 are folded nodes (for example, “18 consecutive combinatorial inventions”). The risk section lists two blocked dependencies (step 8, barter depends on market; step 18, institution depends on market) and marks their index mismatches.
A contrasting case is SG-2191 (a computer-derived skill): information layer, direct recipe “broadcast + silicon → computer,” depth about 22 layers, only one linear step, zero folds, and the risk note “a single-step recipe, constrained only by the availability of its two inputs.” The same six-section schema describes an 86-step complex skill and a one-step simple skill—which is exactly why it works as a general intermediate representation.
7.4  Retrieval and planning: from one sentence to one tree
The run-time path is:
1. Intent parsing: speech or text to intent and slots. On the speech side, VAD plus Whisper transcription, with TTS announcing key milestones; text goes straight to the router.
2. Skill retrieval: a full-text index (Chinese is tokenized into single and double characters) returns candidate skill_ids with six-section summaries.
3. Feasibility gate: the capability registry checks whether this machine has hands, water, expression or playback; without the capability the result is blocked, not a fabricated action.
4. Task decomposition: the execution section is compiled into a behavior tree; folded nodes become repeated sub-nodes, abstract nodes map to the action whitelist, and risk nodes insert recovery branches.
5. Constraint validation: numeric constraints (dose, water, temperature, time) go to PDDL/SMT; if unsatisfiable, the counterexample is fed back to the planner for recomposition.
6. Execution and monitoring: the behavior-tree engine executes step by step, closing the loop with sensors (scale, vision, force); failure triggers local retry or a fallback branch.
7. Write-back: instance parameters, failure root causes and patches return to the database.
The action whitelist is the safety valve of this path. Only whitelisted primitives may enter a behavior tree: CheckSceneResources, ObserveAndConfirm, ConfirmReferentWithHuman, SocialPrecondition, CheckCommunicationLink, ExpandFold, InjectRiskRecovery, OpenInterface, PreconditionCheck, NavigateTo, ObserveScene, DetectObject, SelectTarget, PlanGrasp, ExecuteGrasp, VerifyGrasp, DeliverTo, ConfirmCompletion and Compose. Anything outside the whitelist is not executed—this both prevents the model from inventing a nonexistent action and guarantees that every action has an observable feedback channel.
7.5  What collapse repair does at run time
§6.8 defined the 12 operators; three run-time details complete the picture.
First, repair prefers deterministic rules and uses the model only for rewriting. “18 consecutive combinatorial inventions,” for example, must expand into 18 ExpandFold children—a deterministic transformation requiring no model. Only pragmatic problems such as an invalid verb-object pair are rewritten by the model, and the rewrite must pass the coverage matrix: if unhandled is non-empty, the plan is not released.
Second, repair produces auditable counts. The repair report for SG-0001 is C1_fold=70, C2_abstract=14, C6_index_mismatch=2, C7_unhandled=0, with 86 steps, 70 folded nodes, 2 risks, confidence 0.9 and human_review=false. These numbers make “was the repair good” a comparable measurement rather than a matter of opinion.
Third, repair is coupled to the coverage matrix. The matrix maps each dependency to an operator and a location: materials → CheckSceneResources, language nodes → ConfirmReferentWithHuman, natural observations → ObserveAndConfirm, social nodes → SocialPrecondition, technology nodes → CheckCommunicationLink, risks → InjectRiskRecovery, open-layer interfaces → OpenInterface. All 41 coverage items of SG-0001 have a landing point and unhandled=0—that is the criterion for release.
7.6  Execution trustworthiness: never fake completion
The agent inherits a principle from Civ: better blocked than falsely successful. It is implemented in four places:
• Capability gate: no corresponding body part → blocked; partial capability → partial (a wheeled robot without hands can only smile when asked to “pour water and smile”).
• Dependency topology: the home-task executor runs in depends_on topological order; if a prerequisite fails, subsequent tasks are skipped, and a skip is never recorded as completion.
• Perception self-correction: under low confidence, blur or occlusion, the agent runs reobserve → change_viewpoint → clarify → escalate, first re-observing or changing viewpoint itself and only then asking; known information is not asked again.
• Failure-case library: failures are not swallowed but written as “task → root cause → patch”; patches are retried and verified, and stale patches are degraded.
This is the same principle as Civ's “failures must be visible” at two scales: Civ uses 20 counters so that “why civilization is not moving” can be attributed; the agent uses blocked/partial/skipped so that “why the robot did not finish” can be explained.
7.7  Fuzzy signals: making light/medium/heavy computable
Many robot-side judgments are fuzzy: is the distance close, is the image blurred, is the force large, is the network lagging. The agent uses 10 signals, 21 membership functions and 8 rules:
• Signals: distance (m), angle (deg), blur (0–1), detection confidence (0–1), time-to-collision (s), SNR (dB), RTT (ms), jitter (ms), end-effector force (N) and speed (m/s).
• Membership functions: trapezoidal or triangular, e.g., distance near/mid/far, force safe/over, RTT smooth/lag.
• Rules: “near + aligned → reachable,” “severe blur + low confidence → reobserve,” “dangerous TTC → danger,” “force over → force alarm.”
The key constraint is that fuzzy inference serves the policy and semantic review only and never enters hard safety. Excessive force triggers a “force alarm” for the upper layer, not an e-stop; the e-stop is decided by local hard thresholds. This matches the layered force representation in §6.6.
7.8  The experience flywheel: turning failures into assets
The flywheel has three tables: failure_cases, case_hits and perception_attempts. The run-time loop is:
1. A task fails; the failure detector classifies the root cause (planning, execution, perception, capability or safety).
2. Patch candidates are generated (change parameters, switch branches, add precondition checks, relax confidence thresholds).
3. The patch is retried and verified; on success it is stored, on failure it is degraded or discarded.
4. A similar task hits an existing case and reuses its patch directly; reuse also works across tasks and applications.
5. A stale patch (environment changed, hardware replaced) degrades automatically instead of continuing to mislead.
This loop mirrors Civ's library maintenance: open admission (every failure is recorded) and maintained quality (patches must be verified and stale ones degraded). The difference is only that Civ maintains methods while the agent maintains lessons.
7.9  Safety and the boundaries of multiple applications
The package carries companion, household and home-medical applications, so the boundaries must be fixed:
• Medical does not configure a separate API; it shares the model gateway with the main agent, and changing the provider changes medical behavior automatically.
• Medical output always carries “advisory only, not a substitute for a licensed physician's diagnosis”; red flags go through a deterministic gate, ACS is locked to emergency care by deterministic rules and may not be overridden by an LLM; no prescriptions, no doses, no ICD codes and no color-coded triage labels.
• Privacy and tenant isolation: bearer tokens, tenant/user isolation, request-size and rate limits, auditing of sensitive endpoints, and full data deletion.
• Permissions and injection: PII redaction, injection marking, output guards and structured JSON validation.
These constraints look unrelated to the civilization model, but they are an extension of the same methodology: put the unreliable part (the model) inside reliable structures (contracts, gates, whitelists).
7.10  Operational evidence
Table 17. Operational evidence for the agent reference implementation
Item	Result
End-to-end tests	all 77 pass, in 3.566 s
Test coverage	skill counts, SG-0001 six sections, planning and behavior trees, fuzzy logic, clinical red flags, API auth, compound commands, capability gates, failure-case library, perception self-correction, cross-task experience, stale-patch degradation, body allocation, blocked without body parts, touch gestures, data deletion, and more
Build artifact	agent.db 107,474,944 bytes, SHA-256 prefix e2254f3e…
Entry points	cli health / demo / serve; HTTP /healthz, /v1/skills/search, /v1/tasks, /v1/fuzzy, /v1/jobs
Demonstration profile	biped, no hands: hands=0 arms=0 legs=2 wheels=0; taking tasks are correctly blocked

Passing all 77 tests does not mean “the system is ready for production,” but it does mean the structure is self-consistent: skills, semantics, planning, execution, safety and privacy do not contradict one another. For transfer work, self-consistency is harder to achieve than raw performance.
8  A simulated robotic coffee task
8.1  Why coffee
“Make a cup of coffee” looks small, but it has four properties that make it valuable for testing:
1. n-ary recipes. ground_coffee + water + brewer → brewed_coffee is a ternary recipe that tests whether the abstraction truly avoids assuming binary inputs; cabinet → coffee_bean is a unary extraction that tests the “device as input” semantics.
2. Presence constraints at facilities. Grinding must happen at the grinder, brewing at the machine, pouring at the machine and delivery at the user. This drives the probability of “random walk stumbles through” close to zero.
3. Virtual flags. opened_cabinet / grinder_ready / water_hot / user_ready are not physical items; they cannot be picked up and can only be written by actions. This tests whether symbolic conditions are represented properly.
4. Delivery semantics. Success is not “it is made” but “it is in the user's hands,” testing whether the success mode (deliver versus hold) is switchable.
More importantly, coffee is the task that Workflow has already decomposed down to “every action grounded in a vessel, ingredient and sensor.” Using it as a simulation test allows a direct comparison with the real workflow: the simulated domain verifies structure and the workflow verifies physics; together they constitute robotic coffee-making.
8.2  Environment and task domain
The coffee domain is a 32×32 symbolic world with five products, six materials/facilities, nine action types and six subgoals (Table 18). The world is deterministic: the same seed and the same action sequence produce the same trajectory; there is a single learner, no global state, and no import of civ or robociv at run time.
Table 18. Symbol table of the coffee domain
Category	Content
Product chain	coffee_bean → ground_coffee → brewed_coffee → filled_cup → served_coffee
Materials / facilities	cabinet, grinder, water, brewer, cup, user
Recipes	1-ary: cabinet → coffee_bean (requires opened_cabinet); 2-ary: coffee_bean + grinder → ground_coffee; 3-ary: ground_coffee + water + brewer → brewed_coffee (requires water_hot); 2-ary: brewed_coffee + cup → filled_cup; 2-ary: filled_cup + user → served_coffee
Actions (9)	wait(0) / navigate(1) / open(2) / pick(3) / place(4) / grind(5) / brew(6) / pour(7) / deliver(8); wait is always legal and is a no-op
Virtual flags	opened_cabinet / grinder_ready / water_hot / user_ready (not spawned, not consumed, written by action writes)
Sticky progress flags	cabinet_found / bean_taken / ground_done / brew_done / cup_filled / delivered (serve Φ only, never in recipes)
Observation	vec=(27,): inventory, coordinates, four flags, six subgoals, progress, step fraction; known=(11,); goal=(5,)

Φ is a weighted sum of six subgoals whose weights equal their operational cost: cabinet_found 12, bean_taken 9, ground_done 8, brew_done 15, cup_filled 5, delivered 8 (total 57). The weights are not arbitrary: brew_done is heaviest (15) because it requires walking to the machine, confirming hot water, pressing start and waiting; cup_filled is lightest (5) because it is a single pouring action. Weighting by operational cost makes Φ a measure of “how much work has been done,” not just “how many subgoals are ticked.”
8.3  Curriculum: six levels by four difficulty axes
The curriculum has 26 tasks organized into six levels (Table 19), each with a difficulty vector and a start state.
Table 19. Six-level coffee curriculum
Level	Goal	Start (start_ratio)	Success mode	Action entries	Variants
L0 bean	coffee_bean	0.00 from scratch	hold	4	near/mid/far
L1 grind	ground_coffee	0.50 beans in hand	hold	7	+decoy
L2 brew	brewed_coffee	0.70 grounds ready	hold	12	+decoy
L3 pour	filled_cup	0.85 water hot	hold	15	+decoy
L4 deliver	served_coffee	0.95 cup filled	deliver	17	+decoy
L5 full chain	served_coffee	0.00 from scratch	deliver	17	near/mid/far/decoy/decoy_far/fog/fog_far

Difficulty has four axes plus scratch: number of subgoals (action entries/17), search distance (near/mid/far → 0/0.5/1), operational complexity (Σ estimated steps/60), distraction ((decoys + obstacles)/12), and scratch = 1 - start_ratio. Start states are declared by the domain (scratch / bean_in_stock / ground_in_stock / brew_ready / cup_filled); the generic layer selects one by start_ratio and calls apply_start_state.
Solvability is guaranteed by static auditing plus the witness method: every task must either yield an executable action sequence (a witness) or be judged unsolvable and excluded from the curriculum. In the end all 26/26 are solvable, with the longest witness 16 steps and the shortest 2. This step matters: prove solvability before discussing learning; if unsolvable tasks were mixed in, the later success curve would be meaningless.
8.4  Protocol
Four experiments:
1. Full-chain policy comparison: smoke_coffee.py --compare --episodes 3, comparing random, masked random, greedy and solver.
2. Curriculum audit: build_curriculum_coffee.py generates 26 tasks and audit_coffee.py --explain runs the eight static rules, domain rules and the witness method.
3. Throughput and cost: bench_coffee.py measures steps/s, the ratio of last to first 200-step cost, and environment construction cost.
4. Learning from scratch: train_coffee_ppo.py implements REINFORCE in numpy (--ppo requires torch), training per curriculum level and measuring success.
All four share the same contract and determinism conventions: PYTHONHASHSEED=0, same seed + same actions → same trajectory, and episode data can be replayed after being written to disk.
8.5  Results
First, the full chain is solvable, and the solution matches the shortest witness. The solver solves coffee_bean → served_coffee in 16 steps with Φ rising monotonically from 0 to 1.0 and every action legal; greedy also takes 16 steps. Sixteen is the longest curriculum witness as well, so it is close to the lower bound at this action granularity rather than a lucky walk.
Second, the policy comparison discriminates. Over three episodes, success rates are random 0.00 (0/3), masked random 0.33 (1/3), greedy 1.00 (3/3) and solver 1.00 (3/3). Random's total failure confirms that presence constraints really do suppress accidental success; masked random's 1/3 shows that legality is not sufficient for a long chain—the mask solves legality, not direction; greedy and solver both solve it, with the solver's advantage being predictable step counts.
Third, 26/26 curriculum tasks are solvable. Every task has a witness, the longest 16 steps and the shortest 2. This gives later training an “upper bound known” curriculum: the learner's question is not whether the task can be solved but how many samples it takes to approach the bound.
Fourth, learning from scratch is easy on shallow chains and hard on deep ones. L0/L1/L2 reach 100% within 120 episodes; the L5 full chain is 0% at 120 episodes and 31% at 600. The solver's upper bound is 16 steps. The signal is learnable (otherwise L0–L2 would not reach 100%), but deep chains are extremely sample-hungry (31% after 600 episodes)—exactly why curriculum, planner and skill library must be combined: pure RL is not sample-efficient enough on deep chains.
Fifth, throughput and construction cost support training. A single coffee environment runs at about 1.7×10³ steps/s (different documents record 1,660–1,790), the ratio of last to first 200-step cost is 1.067 (or 0.84 depending on machine load), and construction costs 3.28–3.7 ms; the civilization domain, by contrast, runs at 1,028 steps/s with construction at 89.34–90 ms (about 27 times more expensive). A domain that brings its own world decouples per-step cost from step count—the empirical evidence for invariant I9.

Figure 5. The simulated robotic coffee task: domain, policy comparison and learning curve. (a) five-product chain, nine actions, n-ary recipes and virtual flags; (b) four-policy comparison over three episodes; (c) success rates when learning from scratch. Data from Code and Design.
8.6  Contracts, determinism and isolation
Half the value of the coffee test lies in engineering evidence rather than scores:
• Contracts: the civ, coffee and demo domains all return ok=True under the same assert_contract; their product/material/action/observation dimensions are 60/21/4/109, 5/6/9/27 and 1/2/3/5. One auditor running three differently shaped domains shows the abstraction was not shaped around coffee.
• Determinism: same seed + same actions → same trajectory, independent of PYTHONHASHSEED; reset is idempotent and world state is reproducible.
• Replay: the dataset schema is taskdom-episode/1; write → read → replay matches field for field, and a schema mismatch fails loudly, as does a cross-domain mismatch.
• Isolation: after the coffee domain runs (including physical-failure accounting), the step-level fingerprint and preset fingerprint of pure civ are completely unchanged, len(RECIPES) stays 62, and the coffee domain imports neither civ nor robociv. This is hard evidence that the plugin layer does not perturb the model.
• Layered validation: the eight L7 modules pass 9+4+4+6+3+11+8+3 tests.
8.7  What may and may not be generalized
The distinction between what the simulated domain verified and what it did not must be kept explicit.
Verified: structural solvability (26/26 with witnesses), semantic completeness of the action set (nine actions cover a five-product chain), contract consistency (three domains under one I1–I10), determinism, replay, isolation, discrimination between policies, and the order of magnitude of sample efficiency when learning from scratch.
Not verified: real physics. The simulated domain has no water-temperature curve, no grind setting, no pouring trajectory, no bed evenness, no cup center of mass and no anti-spill control; these are exactly what Workflow describes with 16 actions, multiple frequencies and multiple sensors. The simulated brew is one discrete action; the real brew is “press the switch, wait for 92–96 °C, confirm the indicator.” The simulated pour is a single tipping action; the real pour is “circular motion at 50–100 Hz, scale feedback at 10 Hz, staged to 250 g.”
Therefore the correct reading is: the coffee test demonstrates that Civ's skill and task-domain abstractions can carry a real household task, and that the task is structurally solvable, acceptable and reproducible; it does not demonstrate that a robot can already make coffee. Between “structurally solvable” and “physically done” lies the three-layer grafting of §6 and real-robot calibration. This is why §6 and §8 are separate: one is the interface, the other is the evidence; neither substitutes for the other.
9  Discussion
9.1  Positioning: not stronger intelligence, but a more diagnosable open system
On a spectrum of current work, Civ sits neither at the “larger model” end nor at the “stronger policy” end but at the “more diagnosable open system” end. Its central claim is that the hard part of open-endedness is not generating novelty but making novelty accumulable, verifiable and explainable. It does three things toward that end:
1. It turns knowledge into an auditable graph (recipes, chains, phases, disciplines), so that “where it is stuck” can be located statically.
2. It turns society into a set of measurable processes (teaching, pool, broadcast, roles, reputation), so that “how knowledge flows” can be observed.
3. It turns skill into a maintainable library (admission, maintenance, access, bookkeeping), so that “whether experience is reused” can be measured.
None of these is new in isolation; putting them into one reproducible system and connecting them through a real 4,000-step run is the paper's main engineering contribution.
9.2  Threats to validity
Construct validity. “Civilization potential,” “deployment rate,” “role emergence” and “event chapters” are operational definitions, not their literal meanings. Potential is a weighted projection of ten factors, not “the degree of civilization”; deployment rate measures “real uses / admission events,” not skill quality; a role is a relative label at mean + one standard deviation, not an occupation. The text states the measurement basis wherever possible, but a reader should not read 0.8264 as “civilization is 82.64% complete.”
Internal validity. The 4,000-step run uses one seed, one machine and one parameter set; two skill-library changes altered the macroscopic trajectory (§5.11), so this run and the historical baseline cannot be causally attributed item by item. The paper therefore compares field by field only in the preset phase (60 products) and, after the open layer starts, reports phenomena and mechanism-level explanations without claiming “change X caused Y.”
External validity. The model was run on one machine with 500 agents for 4,000 steps; different seeds, machines and population sizes will change the numbers. Conclusions about mechanisms (for example, “missing prerequisites are the main cause of crafting failure”) are more robust than conclusions about numbers, because the former are supported by several independent lines of evidence (failure counters, phase gates, depth distribution).
Statistical validity. The policy comparison has only three episodes and the 26 curriculum tasks are deterministic; learning from scratch is a single training curve. These numbers support qualitative conclusions (“the comparison discriminates,” “learnable but sample-hungry”) but not quantitative ones such as “31% is the standard success rate of this method.” Multi-seed repetitions with confidence intervals are needed.
9.3  Comparison with the world-model route
The world-model route (Ha and Schmidhuber; the Dreamer series) holds that an agent should learn environment dynamics in a latent space and plan there. Civ goes the opposite way: it does not learn dynamics; it writes them down as symbolic rules. This is not a question of which is more advanced but of different trade-offs:
• World models generalize to unseen observations but struggle to guarantee long-horizon correctness—a 25-step rollout in latent space accumulates error.
• Symbolic worlds have exact, auditable and reproducible long-horizon dependencies but suffer a gap between symbols and perception—exactly the layer §6 supplies.
A sensible division of labor is: the symbolic world decides what to do, in what order and what is missing; the world model or VLA decides how to do it. Civ is a reference implementation of the former.
9.4  The dual identity of engineering and science
Civ is both an engineering system and a scientific instrument, and the two identities conflict: engineering wants stability, performance and maintainability; science wants reproducibility, explainability and falsifiability. The paper resolves this by putting diagnosability above both:
• For engineering: 20 failure counters, 10 structural audits, a 25-file hash baseline, preset fingerprints and golden-log comparison make breakage immediately visible.
• For science: measurement bases written into field names, dual denominators, determinism constraints and single-variable isolation experiments make conclusions reproducible by others.
A concrete example is chain depth: if different modules used different definitions for convenience, “9 layers” could never mean one thing scientifically. Principle 18's demand for a single definition is, at bottom, a way of protecting the comparability of scientific claims.
9.5  Limitations and future work
Table 20. Current limitations and next steps
#	Limitation	Evidence	Next step
1	Per-step cost grows super-linearly with product scale	Segment costs 0.394 → 2.836 → 11.862 → 19.149 s/step; the cause is that every self-grown recipe registration clears six planner caches wholesale (about 5–6 times per step)	Switch to targeted invalidation: maintain a product→consumer reverse index and invalidate only the affected subgraph, or attach an epoch to cache entries
2	Resume does not restore module-level knowledge tables	After --resume, K.PRODUCTS falls back to 60 and enforce_capacity cuts the skill pool back to 60	Persist RECIPES / PRODUCTS / PRODUCT_PHASE / DEPTH_INDEX in --save and restore them in --resume
3	Library scale grows faster than utility	Only 45 of 2,235 entries are verified; self-grown uses are 0; uses concentrate on barter/trade/steel	Give self-grown entries a path to reproduction and verification (sample by goal-chain demand, prioritize replay), and fix the self-grown-use accounting
4	The library is unreachable in the default training MDP	With auto_craft=False, 543 steps give 0 suggestions and 0 uses; with automatic crafting, 800 steps give 4 and 4	Add a skill action to the robociv action space (spec/env/obs/option_api), changing the action contract and observation encoding
5	Some social dimensions never activate	trust is zero at every quantile; biology is level 0 for all; none roles are 13%	Widen the gifting trigger surface, attach products to biology, refine role assignment
6	The physical layer is not closed	SIMULATED_ONLY=True; VLA and MoveIt 2 not integrated; real-robot calibration, force control and A/B thresholds uncalibrated	Land the contract fields of §6.6; run Table A bench acceptance (e-stop, overcurrent, impulse, slip) before whole-robot tasks
7	One seed, one machine	No multi-seed variance or confidence intervals	Repeat over seeds and report mean and variance; separate mechanism claims from numerical claims

The first item is the most urgent: at the current slope, going from step 4,000 to step 10,000 would take tens of hours, which keeps long-horizon open-layer research behind a compute wall. The third is the most scientifically interesting: it reframes the problem from “how to generate more knowledge” to “how to turn generated knowledge into authoritative skills”—precisely the other half of Principle 1, since maintenance must actually work after open admission.
9.6  Ethics and safety
Civ is a simulation and does not control physical devices directly, but the skills and plans it produces are consumed by downstream agents and robots, so three boundaries must be declared:
1. Execution boundary: the model emits semantic commands and task-level parameters only; current, torque, impedance and e-stop are mapped and limited by local software. Any attempt to wire the model directly to an actuator violates the architectural premise of this paper.
2. Safety-acceptance boundary: before real-robot deployment, Table A acceptance must be completed (overcurrent, torque limiting, impulse, slip, leg jam, tipping, e-stop chain, action atomicity) and degradation paths verified by fault injection; light/medium/heavy judgments may not replace millisecond thresholds.
3. Application boundary: the home-medical vertical offers advisory health information only—no diagnosis, no prescriptions, no ICD codes; red flags go through a deterministic gate and ACS may not be overridden by a model; user data can be deleted, migrated and requires consent.
10  Conclusion
This paper has reported the design principles, runtime mechanisms, 4,000-step results, robot-transfer path, skill-library agent and simulated coffee experiment of the Civilization Model. Four conclusions follow.
First, long-horizon knowledge production can be driven by structure plus goal direction. A completed 25-layer production chain, six activated disciplines and 11,115 self-grown items do not come from stronger search but from a recipe graph, backward chaining, phase gates and discipline ordering. The model writes these four devices as auditable code and uses 10 structural audits and 20 failure counters so that “when it stops, we can say why.”
Second, the costs and benefits of openness arrive together. Once self-growth starts, knowledge rises from 0 to 11,115 items and potential from 0 to 0.8264, but per-step cost rises from 0.394 s to 19.149 s. Open-endedness is not free; its main cost is that, as the global knowledge table grows, every agent replans against a larger and larger set.
Third, library access changes behavior but not yet the knowledge structure. Six access points make skills genuinely used 3,058 times with a hit rate of 0.5977, but only 45 of 2,235 entries are verified and self-grown uses are zero. Scale growing faster than utility is the most promising direction for the next stage.
Fourth, there is still one layer of grafting between “structurally solvable” and “physically done.” The coffee domain demonstrates structural solvability, contract consistency and reproducibility with 16 steps, 26/26 curricula and a four-policy comparison; actually making a cup of coffee still requires a VLM + 3DSG scene graph, behavior-tree orchestration, a division of labor between VLA and MoveIt 2, and a millisecond local safety loop. The three-layer architecture, A/B tables, force representation family and interface contracts given here are an executable draft of that layer, not a finished engineering product.
In one sentence: Civ turns civilization from a narrative object into a reproducible, diagnosable and transferable knowledge-production pipeline; its next step is not to run longer, but to make the knowledge it grows actually be used.
Appendix A  Glossary
Term	Meaning
Recipe	a rule that combines two inputs (possibly the same item) into one product, optionally with a phase and prerequisites
Product	a symbolic item produced by a recipe; 60 are preset and the open layer may add more
Virtual key	a symbol that may be a partner, is never consumed and never occupies inventory (e.g., fire, word, market)
Tactile key	a restricted subset of virtual keys that requires the agent to have touched the item; not inherited
Chain	a dependency node sequence from a basic resource to a target product
Chain depth	the largest position at which a product appears in any chain (1-based)
Phase	primitive / agricultural / industrial / information / open
Discipline	mathematics, physics, chemistry, materials, biology, engineering, information; partially ordered, levels 1–4
Skill	a library entry: combination, product, weight, status, deployments/successes/failures, depth, etc.
Skill library	the cross-layer knowledge store; open admission with five maintenance mechanisms
usable_for	availability filter: wants_product → holds_pair → recipe_usable
Event chapter	the unit of knowledge acquisition; 1.0 for first discovery, 0.5 when taught/pool/broadcast
Civilization potential	a weighted projection of ten factors with total weight 8.5
Domain	a taskdom domain pack: products, recipes, actions, observations, rewards, curriculum, audit, skill list
Physical seam	step(action, physical=False) plus mark_physical_failure, recording real-robot failures in the same MDP
Six sections	definition / depth / layers / execution / risk / summary
Semantic collapse	a structural defect that makes skill text non-executable; 12 classes
A/B tables	A = scenario-inherent risk (local loop); B = cloud-amplified risk (contracts and checks)
Force representation family	force as voltage/current/impedance/slip rate/membership/cotangent vector across layers

Appendix B  Reproduction commands
# Environment
set PYTHONHASHSEED=0
python -m civ.audit                          # structural audit (seconds)
python -m unittest discover -s tests -t .    # 117 tests
 
# 4,000-step acceptance run
python -u main.py --budget 4000 --open-ended --all --seed 0 \
  --log-every 1000 --save reports/run_4000_final.pkl
python tools/export_skills.py --state reports/run_4000_final.pkl \
  --out reports/skills_4000
 
# Layered validation and zero-modification proof
python tools/run_all_checks.py
python tools/check_core_untouched.py
 
# Coffee domain
python tools/check_domain_contract.py --domain coffee --domain civ --domain demo
python tools/smoke_coffee.py --compare --episodes 3
python tools/build_curriculum_coffee.py
python tools/audit_coffee.py --explain
python tools/bench_coffee.py
python tools/replay_coffee.py
python tools/train_coffee_ppo.py
 
# Agent package
python scripts/build_db.py --source "文明模型技能库_中文全译.txt" --db data/agent.db
python -m agent.cli health --db data/agent.db
python -m unittest discover -s tests -v
Appendix C  Data provenance and conflicting measurement bases
The materials contain two different “4,000-step” artifacts, and they are not the same trajectory:
Item	4,000-step run cited in Design	4,000-step run in Acceptance (the main result here)
Open-layer start	2,420	1,340
Production / trade / sailing / aviation	25/25, 12/12, 8/9, 6/7	25/25, 10/12, 7/9, 7/7
Self-growth	7,242 (at step 4,000)	11,115
Potential	0.8461	0.8264
Per-step cost	8.82 s (including about 2 h of machine suspension)	8.560 s (34,241.5 s / 4,000)
Skill pool	60/60 (old fixed-capacity basis)	2,235/2,235 (proportional capacity)

The root cause of the divergence is the skill-library access change: priority 0.5 altered action selection and therefore the entire trajectory. The paper therefore uses Acceptance only for the numbers of “this run” and Design only for mechanisms and trade-offs; the two are never mixed.
Four further measurement-basis issues require care:
1. capacity=60 coexisting with size=2,235. The capacity field in the report comes from an offline snapshot (after unpacking, K.PRODUCTS holds only the 60 presets), whereas size is the real run-time pool. The correct capacity is round(0.20 × 11,175) = 2,235.
2. Zero counts coexisting with non-zero reached steps. Counts are cumulative manufactures; reached steps are first discoveries. Knowledge can diffuse before manufacturing follows.
3. self_grown_uses=0. All 3,058 uses fall on preset products, so self-grown knowledge has not entered the usable set of the decision path.
4. Two throughput figures, 1,660 and 1,790. They come from measurements at different times and machine loads; the paper uses “about 1.7×10³ steps/s” and notes the range.
Data availability
Model code, tests, curriculum files and run logs are provided with the project repository; the 4,000-step log, snapshot and skill-library export cited here are repository artifacts. The agent package is delivered as a SQLite database together with its build script and schema. The primary documents (design, acceptance report, code compilation, skill export and the two PDFs) are the factual sources of this paper and were not modified.
Competing interests
The author declares no competing interests. The system described is a research reference implementation and does not constitute a product-readiness claim; robot-safety conclusions require independent bench and field acceptance before deployment.


References
[1] SUTTON R S, BARTO A G. Reinforcement Learning: An Introduction[M]. 2nd ed. Cambridge, MA: MIT Press, 2018.
[2] NG A Y, HARADA D, RUSSELL S. Policy invariance under reward transformations: Theory and application to reward shaping[C]//Proceedings of the 16th International Conference on Machine Learning. 1999: 278-287.
[3] SILVER D, HUBERT T, SCHRITTWIESER J, et al. A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play[J]. Science, 2018, 362(6419): 1140-1144.
[4] ECOFFET A, HUIZINGA J, LEHMAN J, et al. First return, then explore[J]. Nature, 2021, 590(7847): 580-586.
[5] LEHMAN J, STANLEY K O. Abandoning objectives: Evolution through the search for novelty alone[J]. Evolutionary Computation, 2011, 19(2): 189-223.
[6] MOURET J B, CLUNE J. Illuminating search spaces by mapping elites[EB/OL]. arXiv:1504.04909, 2015.
[7] CULLY A, CLUNE J, TARAPORE D, et al. Robots that can adapt like animals[J]. Nature, 2015, 521(7553): 503-507.
[8] WANG R, LEHMAN J, CLUNE J, et al. Paired open-ended trailblazer (POET): Endlessly generating increasingly complex and diverse learning environments and their solutions[EB/OL]. arXiv:1901.01753, 2019.
[9] LEIBO J Z, HUGHES E, ANIL C, et al. Autocurricula and the emergence of innovation from social interaction: A manifesto for multi-agent intelligence research[EB/OL]. arXiv:1903.00742, 2019.
[10] OPEN-ENDED LEARNING TEAM, STOOKE A, MAHAJAN A, et al. Open-ended learning leads to generally capable agents[EB/OL]. arXiv:2107.12808, 2021.
[11] BAKER B, KANITSCHEIDER I, MARKOV T, et al. Emergent tool use from multi-agent autocurricula[C]//International Conference on Learning Representations. 2020.
[12] PATHAK D, AGRAWAL P, EFROS A A, et al. Curiosity-driven exploration by self-supervised prediction[C]//Proceedings of the 34th International Conference on Machine Learning. 2017: 2778-2787.
[13] OUDEYER P Y, KAPLAN F. What is intrinsic motivation? A typology of computational approaches[J]. Frontiers in Neurorobotics, 2007, 1: 6.
[14] BEDAU M A, MCCASKILL J S, PACKARD N H, et al. Open problems in artificial life[J]. Artificial Life, 2000, 6(4): 363-376.
[15] TOMASELLO M, CARPENTER M, CALL J, et al. Understanding and sharing intentions: The origins of cultural cognition[J]. Behavioral and Brain Sciences, 2005, 28(5): 675-691.
[16] BOYD R, RICHERSON P J. Culture and the Evolutionary Process[M]. Chicago: University of Chicago Press, 1985.
[17] HENRICH J. The Secret of Our Success: How Culture Is Driving Human Evolution, Domesticating Our Species, and Making Us Smarter[M]. Princeton: Princeton University Press, 2016.
[18] ARTHUR W B. The Nature of Technology: What It Is and How It Evolves[M]. New York: Free Press, 2009.
[19] NEWELL A. Unified Theories of Cognition[M]. Cambridge, MA: Harvard University Press, 1990.
[20] ANDERSON J R. How Can the Human Mind Occur in the Physical Universe?[M]. New York: Oxford University Press, 2007.
[21] SIMON H A. The Sciences of the Artificial[M]. Cambridge, MA: MIT Press, 1969.
[22] HA D, SCHMIDHUBER J. World models[EB/OL]. arXiv:1803.10122, 2018.
[23] HAFNER D, PASUKONIS J, BA J, et al. Mastering diverse control tasks through world models[EB/OL]. arXiv:2301.04104, 2023.
[24] MNIH V, KAVUKCUOGLU K, SILVER D, et al. Human-level control through deep reinforcement learning[J]. Nature, 2015, 518(7540): 529-533.
[25] AHN M, BROHAN A, BROWN N, et al. Do as I can, not as I say: Grounding language in robotic affordances[C]//Conference on Robot Learning. 2022.
[26] LIANG J, HUANG W, XIA F, et al. Code as policies: Language model programs for embodied control[C]//IEEE International Conference on Robotics and Automation. 2023.
[27] BROHAN A, BROWN N, CARBAJAL J, et al. RT-2: Vision-language-action models transfer web knowledge to robotic control[C]//Conference on Robot Learning. 2023.
[28] KIM M J, PERTSCH K, KARAMCHETI S, et al. OpenVLA: An open-source vision-language-action model[C]//Conference on Robot Learning. 2024.
[29] BLACK K, BROWN N, DRIESS D, et al. π0: A vision-language-action flow model for general robot control[EB/OL]. arXiv:2410.24164, 2024.
[30] RADFORD A, KIM J W, XU T, et al. Robust speech recognition via large-scale weak supervision[C]//Proceedings of the 40th International Conference on Machine Learning. 2023: 28492-28518.
[31] MCDERMOTT D, GHALLAB M, HOWE A, et al. PDDL—The Planning Domain Definition Language[R]. New Haven: Yale Center for Computational Vision and Control, 1998.
[32] DE MOURA L, BJØRNER N. Z3: An efficient SMT solver[C]//Tools and Algorithms for the Construction and Analysis of Systems. 2008: 337-340.
[33] MACENSKI S, FOOTE T, GERKEY B, et al. Robot Operating System 2: Design, architecture, and uses in the wild[J]. Science Robotics, 2022, 7(66): eabm6074.
[34] COLEMAN D, SUCAN I, CHITTA S, et al. Reducing the barrier to entry of complex robotic software: a MoveIt! case study[J]. Journal of Software Engineering for Robotics, 2014, 5(1): 3-16.
[35] IOVINO M, SCUKINS E, STYRUD J, et al. A survey of behavior trees in robotics and AI[J]. Robotics and Autonomous Systems, 2022, 154: 104096.
[36] COLLEDANCHISE M, ÖGREN P. Behavior Trees in Robotics and AI: An Introduction[M]. Boca Raton: CRC Press, 2018.
[37] HADDADIN S, DE LUCA A, ALBU-SCHÄFFER A. Robot collisions: A survey on detection, isolation, and identification[J]. IEEE Transactions on Robotics, 2017, 33(6): 1292-1312.
[38] International Organization for Standardization. ISO 10218-1:2011 Robots and robotic devices — Safety requirements for industrial robots — Part 1: Robots[S]. Geneva: ISO, 2011.
[39] International Organization for Standardization. ISO/TS 15066:2016 Robots and collaborative robots — Safety requirements[S]. Geneva: ISO, 2016.
[40] SUMERS T R, YAO S, NARASIMHAN K, et al. Cognitive architectures for language agents[EB/OL]. arXiv:2309.02427, 2023.
[41] WANG L, MA C, FENG X, et al. A survey on large language model based autonomous agents[J]. Frontiers of Computer Science, 2024, 18(6): 186345.
[42] YAO S, ZHAO J, YU D, et al. ReAct: Synergizing reasoning and acting in language models[C]//International Conference on Learning Representations. 2023.
