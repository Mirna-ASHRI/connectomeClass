![](figures/banner.png)

# connectome

**Given only who a neuron talks to, can you tell what kind of neuron it is?**

*C. elegans* is the only animal whose every neural connection has been mapped, and whose
neurons are named individually and found in the same place in every animal. That makes a
question answerable here that is not yet answerable anywhere else.

The answer is yes, partly — and the interesting part is how easy it is to overstate.

| | |
|---|---|
| **Connectivity predicts functional class** | 62% against a 40% majority-class baseline |
| **Split the neurons at random instead** | 70% — eight points of it borrowed |
| **Why** | almost every neuron has a near-identical left/right twin |
| **The wiring is not arbitrary** | clustering 2.75× a degree-preserving null, path length 1.17× |

Most neurons in this animal come as a left and a right copy with similar wiring. Split
them at random and a neuron's twin sits in the training fold while the neuron itself is
being tested. The model is rewarded for recognising a cell it has already seen. Keeping
twins on the same side of every split costs eight points of accuracy and buys a number
that means something.

## Data

Connectivity tables distributed by the OpenWorm c302 project, derived from the White
*et al.* reconstruction: **299 neurons, 2,279 directed chemical connections, 552 gap
junctions**. The notebook downloads and caches them; nothing else is needed.

Functional classes are derived from the same workbook rather than imported from a
curated list, using the textbook definition:

| class | definition | n |
|---|---|---|
| motor | synapses onto muscle | 113 |
| sensory | listed in the sensory table | 73 |
| interneuron | neither | 100 |
| polymodal | both | 13 |

The thirteen polymodal neurons are genuinely both, not a labelling error. A three-way
classifier has nowhere to put them, so they are reported and set aside rather than
quietly dropped. **No feature derives from muscle contact**, which is what defines the
motor class, so the labels and the evidence stay separate.

## Methods

**Two networks, kept apart.** Chemical synapses are directed and counted once per
direction. Gap junctions are not; the source lists 98% of them from both sides, which the
notebook verifies before symmetrising.

**Null model.** Clustering and path length are compared against 500 graphs that preserve
every neuron's degree exactly and shuffle everything else, by repeated double edge swaps.

**Grouping.** Neurons whose names differ only by a trailing L or R, where both exist, form
one group and are never split across folds. A stricter grouping that also merges serially
repeated classes is reported alongside.

**Evaluation.** Random forest, five-fold cross-validation repeated ten times. A
label-shuffled arm under the same grouping gives the floor.

**Importance.** Permutation importance computed on held-out folds and averaged across
them, so no single split decides the ordering.

## Results

One connected component of 299 neurons and 2,390 connections. The two wiring systems are
not alike — mean degree 7.6 against 3.7, and 28 neurons make no gap junctions at all.
Only 199 neuron pairs are joined both chemically and electrically.

### The wiring is not arbitrary

| | connectome | rewired | ratio |
|---|---|---|---|
| average clustering | 0.349 | 0.127 ± 0.004 | **2.75** |
| average path length | 2.700 | 2.311 ± 0.006 | **1.17** |

Clustering far above the null while path length barely moves is the small-world
signature; σ = 2.36. None of the 500 rewirings reached the observed clustering, so the
reported *p* = 0.002 is the floor the resampling allows, not a measured value.

### What a random split costs

| split | accuracy |
|---|---|
| random | 0.701 ± 0.015 |
| bilateral pairs kept together | **0.622 ± 0.023** |
| whole neuron classes kept together | 0.613 ± 0.023 |
| labels shuffled, classes kept together | 0.371 ± 0.018 |
| majority class | 0.395 |

Grouping more aggressively than bilateral pairs changes the answer by 0.009, which says
the leakage is almost entirely bilateral and that the fix is complete.

Motor neurons are recovered best (76%), sensory next (58%), interneurons worst (44%) —
expected, since interneuron is the residual category here, defined by what a neuron does
*not* do.

### What carries the signal

Two features survive: the mean degree of a neuron's partners (0.071 ± 0.028) and gap
junction strength (0.042 ± 0.022). The other eight span zero and are not separately
identifiable.

## Discussion

The gap between the random and grouped splits is the point. Bilateral duplication is a
property of the animal, not of the measurement, and any benchmark built on this
connectome that splits neurons at random reports a score it has not earned. This is the
same failure that inflates sequence benchmarks when homologues are split across folds;
the worm just makes it unusually easy to see and unusually easy to fix.

That one feature dominates is worth reading carefully. The mean degree of a neuron's
partners separates neurons wired into hubs from neurons wired to each other, which tracks
the sensory–interneuron–motor layering without encoding it directly. The classifier is
not recovering much beyond that layering, which is consistent with 62% rather than 90%.

## How stable is this?

The notebook was run twice in different environments — a reference container and Kaggle.
Worth recording, because not everything survived equally:

| | reference run | Kaggle | verdict |
|---|---|---|---|
| network statistics | identical | identical | deterministic |
| accuracy ladder | 0.702 / 0.624 / 0.609 | 0.701 / 0.622 / 0.613 | stable |
| features clearing zero | 4 | 2 | **not stable** |

The headline numbers move in the third decimal. The feature ranking does not hold up:
only `neighbour_degree` and `gap_strength` clear zero in both runs, so those are the only
two this README claims. Permutation importance over five folds and 286 neurons has more
run-to-run variance than its error bars suggest, which is a good argument for reporting
the spread rather than the ordering.

## Figures

![](figures/1_networks.png)
*Chemical and electrical wiring have different degree distributions and are only loosely
related per neuron.*

![](figures/2_smallworld.png)
*Against 500 degree-preserving rewirings. Clustering is 2.75 times the null, path length
only 1.17 times — the small-world signature.*

![](figures/3_prediction.png)
*Random splits inflate accuracy by eight points. Interneurons are the hardest class.*

![](figures/4_importance.png)
*Only two features have a spread that stays above zero.*

## Limitations

One reconstruction of one animal, so there is no biological replicate and no error bar on
the wiring itself. The sensory and muscle tables define the classes, so a neuron whose
muscle contact was too faint to record is labelled interneuron. Polymodal neurons are
excluded rather than modelled. The stricter class grouping uses a name-based rule that is
approximate for irregularly named classes, which is why the bilateral grouping, which is
exact, carries the headline.

## Reproducing

```
pip install -r requirements.txt
jupyter notebook connectome.ipynb
```

About four minutes end to end; the rewiring null is the slow part. Figures are written to
`figures/`.

## References

1. White, J. G., Southgate, E., Thomson, J. N. & Brenner, S. The structure of the nervous
   system of the nematode *Caenorhabditis elegans*. *Phil. Trans. R. Soc. Lond. B* **314**,
   1–340 (1986).
2. Varshney, L. R., Chen, B. L., Paniagua, E., Hall, D. H. & Chklovskii, D. B. Structural
   properties of the *C. elegans* neuronal network. *PLoS Comput. Biol.* **7**, e1001066 (2011).
3. Watts, D. J. & Strogatz, S. H. Collective dynamics of 'small-world' networks.
   *Nature* **393**, 440–442 (1998).
