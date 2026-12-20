# Multi-Agent Coverage Scheduling: Simulation & Optimisation

![CUMCM 2025](https://img.shields.io/badge/CUMCM_2025-First_Prize_(Guangdong%2C_top_5%25)-D4A017?style=flat-square)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![Optimisation](https://img.shields.io/badge/Optimisation-L--BFGS--B_·_grid_search_·_greedy-6A4CE2?style=flat-square)
![Reproducible](https://img.shields.io/badge/Results-reproduced_from_code-00B894?style=flat-square)
![Team](https://img.shields.io/badge/Team-3_people_·_72_hours-555555?style=flat-square)

> **In one sentence:** with a limited number of agents and resources, keep several moving targets covered for as long as possible, first making sure *every* target gets some cover, then spending what is left where it adds the most.

**Why it matters outside the contest.** This is a constrained resource-allocation problem: guarantee a minimum for every target, then allocate the remaining budget by marginal gain. The same logic applies to splitting a marketing budget across channels, scheduling delivery slots, or allocating stock across warehouses.

<p align="center">
  <img src="figures/results_by_question.png" width="680" alt="Cover time by sub-problem">
</p>

---

## The problem

*China Undergraduate Mathematical Contest in Modelling (CUMCM) 2025, Problem A.* Drones release smoke grenades; each burst forms a cloud that blocks the line of sight between an incoming missile and a protected target. We choose each drone's heading and speed, and when to release and detonate each grenade, to maximise the total blocked time.

| Object | Rules |
|---|---|
| Observers (missiles) | 300 m/s, straight line towards a decoy at the origin |
| Target | judged at its centre (0, 200, 5) |
| Agents (drones) | 70–140 m/s, constant altitude, straight line; heading and speed fixed once chosen |
| Resource (grenades) | ≤ 3 per drone, ≥ 1 s between releases; falls under gravity until it bursts |
| Cloud | sphere of radius 10 m, sinks at 3 m/s, effective for 20 s |
| **Objective** | maximise the total time the line of sight is blocked (overlaps counted once) |

## Results

| Sub-problem | Setting | Approach | Total cover |
|---|---|---|---:|
| **Q1** | 1 drone, 1 grenade, plan given | Exact simulation, 1 ms grid + bisection on interval edges | 1.435 s |
| **Q2** | 1 drone, 1 grenade, free plan | Smooth surrogate + multi-start L-BFGS-B, grid-search seeding | **4.726 s** (×3.3) |
| **Q3** | 1 drone, 3 grenades | 4,000 random plans → 1,200 local perturbations → fine re-evaluation | 5.390 s |
| **Q4** | 3 drones, 1 grenade each | Work backwards from the line of sight + combination search with collision checks | 8.390 s |
| **Q5** | 5 drones, 3 missiles | Two-stage greedy on marginal gain | **20.78 s** with only 8 of 15 grenades |

<p align="center">
  <img src="figures/q3_three_bursts.png" width="600" alt="Three sequential bursts placed along the line of sight">
  <br><sub>Q3: three bursts from one drone line up along the line of sight (dashed) and hand over cover to each other.</sub>
</p>

## Approach

**1. Model.** Closed-form positions for missile, drone, grenade (projectile motion) and cloud (uniform sinking). The target is hidden at time *t* when the cloud centre lies within 10 m of the segment from missile to target:

```math
\mathrm{cover}(t)=\mathbb{1}\left[\mathrm{dist}\left(C(t),\ \overline{M(t)T}\right)\le R\right]
```

Several clouds combine with a logical OR, so overlapping cover is never double-counted.

**2. Coarse to fine.** Search on a cheap 0.02 s grid, re-evaluate the best plan on a 0.002 s grid, then pin down each cover start and end by bisection. Results stop depending on the grid step.

**3. Making a step function optimisable (Q2).** The cover indicator is flat almost everywhere, so its gradient is zero. We replaced it with a sigmoid surrogate `1 / (1 + exp((d − R)/τ))`, ran multi-start L-BFGS-B, then re-scored every solution with the exact indicator.

**4. Work backwards (Q4).** Pick a burst point on the line of sight; release time, fuse delay, speed and heading then follow from projectile motion. A 12-dimensional search becomes a scan over (burst time, position on the line).

**5. Two-stage greedy (Q5).** Stage A gives every missile at least one grenade, hardest-to-cover first. Stage B repeatedly adds the candidate with the largest *net* increase in total cover, re-checking release gaps, locked headings and grenade-to-grenade distances after each pick.

## Reproducibility

All code is in [`code/All_Code.Rmd`](code/All_Code.Rmd) (R). Re-running it reproduces **every result in the paper exactly**: Q1 1.435082 s, Q2 4.726 s (same Top-20 table), Q3 5.390449 s, Q4 8.390 s and Q5 20.78 s (9.19 / 6.84 / 4.75 s per missile, 8 grenades). See [`code/README.md`](code/README.md) for packages and runtimes.

## Post-contest review

The results above are the ones we submitted within the 72-hour limit. When I re-ran the code afterwards, I found two things there had been no time to check:

- **Q4 safety check.** The check that a grenade stays clear of the drone that drops it always fails at the moment of release, because the grenade starts at the drone's position. The code therefore fell back to the best plan without that check. The plan still passes every grenade-to-grenade check, and the paper's assumption 3 already rules out a collision with the dropping drone.
- **Q4 table in the paper.** The coordinates in the paper's Table 4 do not match what the code outputs; the code output is the one to trust.

What I would do differently: write each constraint check with a small test case before running the search, and generate every results table directly from the code.

## Limitations

- Wind and air resistance are ignored; the cloud is a perfect sphere.
- Random search and greedy selection give good solutions, not a guaranteed global optimum.
- Heading and speed are fixed per drone, as the problem requires.

## Team & my role

Three-person team, 72 hours, 80-page paper (in Chinese). I worked on **model formulation** (3D coordinates, projectile motion, the line-of-sight test) and ran **simulations in R and MATLAB** to test and validate results.
