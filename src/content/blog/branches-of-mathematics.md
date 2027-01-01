---
title: 'Branches of Mathematics'
description: 'Learn where each field of mathematics originates from'
pubDate: '01 Jan 2027'
---

I want to show you why a framework matters. It lets you see where the thing you are studying fits in the larger field. Everything in it has an origin, and what you study is not as independent as you might think.

Each field of mathematics has its own core idea, and our first job is to understand the core structure of what we are studying. Only then do we have a clear picture of what we are working with.

It's like cooking. We are taught how to cut and mince, but not what the meat is that we are cutting. I propose the opposite: first learn the thing you will work with, then the techniques. In mathematics, I take that thing to be **structure**. Every object we study is a structure.

## Where the branches come from

I want to show how every branch of mathematics is ultimately built from sets and logic. From them come the great branches, each a different kind of structure. There are six of them: algebra, number theory, geometry, topology, analysis and discrete math.

Everything else comes from special cases and combinations of ideas from these. Algebraic topology combines algebra and topology. Functional analysis combines linear algebra and analysis. Probability is built on analysis (measure theory).

In theory there could be countless structures. In practice we study mostly the ones that keep recurring, across mathematics and in the natural world, and that lead to deep results. That leaves a handful of core kinds of structure.

## What a structure is

A structure is a **set** of elements with something extra on it, such as **operations**, **relations**, or a chosen collection of subsets, that obeys specific **axioms**. That's it. Some combinations turn out so fascinating and important that they become centres of great study.

- **Operations** are what we do with the elements. We combine two of them and get another element of the same set, as in adding two numbers or joining two rotations into one.
- **Relations** are how the elements stand to each other. They don't produce anything new, but simply tell us yes or no, like 2 < 3, or whether two points are connected.
- **Axioms** are the rules the operations and relations must follow. We assume them to be true, no proof needed, like a + b = b + a. Everything else is built from there.

I'll talk more about axioms and proofs in a later post.

## The map

Since I'm into computer science in AI and machine learning, I've marked only the fields of math my area uses, and where they fit. ★ = crucial, ☆ = useful.

```
═════════════════════ MATHEMATICS ══════════════════════

 FOUNDATIONS: Logic · Set Theory ···· Category Theory
                          │
   ┌────────┬────────┬────┴────┬─────────┬─────────┐
Algebra  Number  Geometry  Topology  Analysis  Discrete
         Theory                                Math
★ Linear                             ★ Real    ☆ Combin-
  algebra                              funcs     atorics
   └────────┴────────┴────┬────┴─────────┴─────────┘
                          │
                     MIXED LAYER
         ┌────────────────┴───────────────┐
    Pure mixes                 Subject-defined fields
                                ★ Probability
                                ★ Statistics
                                ★ Optimization
                                ☆ Numerical analysis
                        │
                MATH OF OTHER SUBJECTS
                ★ Computer science
                ★ Operations research
                ☆ Information theory

       META: General · History · Math education
```

## Every area, placed in its branch

MSC2020 (the [Mathematics Subject Classification](https://msc2020.org)) officially gives every area of mathematics its own number. There are 63 top-level areas, each with a two-digit code.

Below, I've placed every MSC area into the branches we've divided math into. **The grouping is my own. MSC only lists the areas.**

### Foundations

- **03** Mathematical logic and foundations (incl. set theory)
- **18** Category theory; homological algebra

### Pillars

**Algebra**

- **06** Order, lattices, ordered algebraic structures
- **08** General algebraic systems
- **12** Field theory and polynomials
- **13** Commutative algebra
- **15** Linear and multilinear algebra; matrix theory ★
- **16** Associative rings and algebras
- **17** Nonassociative rings and algebras
- **19** K-theory
- **20** Group theory and generalizations

**Number theory**

- **11** Number theory

**Geometry**

- **51** Geometry
- **52** Convex and discrete geometry
- **53** Differential geometry

**Topology**

- **54** General topology
- **55** Algebraic topology
- **57** Manifolds and cell complexes

**Analysis**

- **26** Real functions ★
- **28** Measure and integration
- **30** Functions of a complex variable
- **31** Potential theory
- **32** Several complex variables and analytic spaces
- **33** Special functions
- **40** Sequences, series, summability
- **41** Approximations and expansions
- **42** Harmonic analysis on Euclidean spaces
- **43** Abstract harmonic analysis
- **44** Integral transforms, operational calculus
- **45** Integral equations

**Discrete math**

- **05** Combinatorics ☆

### Mixed layer

**Pure mixes**

- **14** Algebraic geometry
- **22** Topological groups, Lie groups
- **46** Functional analysis
- **47** Operator theory
- **58** Global analysis, analysis on manifolds

**Subject-defined**

- **34** Ordinary differential equations
- **35** Partial differential equations
- **37** Dynamical systems and ergodic theory
- **39** Difference and functional equations
- **49** Calculus of variations and optimal control; optimization ★
- **60** Probability theory and stochastic processes ★
- **62** Statistics ★
- **65** Numerical analysis ☆

### Math of other subjects

- **68** Computer science (incl. 68T: AI & machine learning) ★
- **70** Mechanics of particles and systems
- **74** Mechanics of deformable solids
- **76** Fluid mechanics
- **78** Optics, electromagnetic theory
- **80** Classical thermodynamics, heat transfer
- **81** Quantum theory
- **82** Statistical mechanics, structure of matter
- **83** Relativity and gravitational theory
- **85** Astronomy and astrophysics
- **86** Geophysics
- **90** Operations research, mathematical programming ★
- **91** Game theory, economics, finance, social and behavioral sciences
- **92** Biology and other natural sciences
- **93** Systems theory; control
- **94** Information and communication theory, circuits ☆

### Meta

- **00** General and overarching topics
- **01** History and biography
- **97** Mathematics education

## Closing

I hope this division of the branches gives you clarity about what you want to study, where it fits, and where it could lead you. Please enjoy mathematics as much as I have. I'll write more detailed posts on the ideas above, like axioms, structure, and the branches themselves. For now, I want to keep this one short and true to its title.

Best wishes\
vikibe k sumi

---

*While I've used AI to help edit and fact-check this post, the ideas and message are my own. I'm fairly confident the claims here are true. If you find anything to argue or correct, please reach out. I'd be very interested in the discussion.*
