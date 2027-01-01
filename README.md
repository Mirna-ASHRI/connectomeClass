# connectomeClass

**What a neuron connects to, and what that says about what it does.**

*C. elegans* is the only animal whose every neural connection has been mapped, and every
neuron has a name that means the same thing in every animal. That makes it possible to ask
whether connectivity alone identifies a neuron's functional class, and to measure how much
of any such answer is an artefact of the worm's bilateral symmetry.

Connectivity predicts functional class well above chance: 62% against a 40% majority-class
baseline. Splitting the neurons at random instead reports 70%, because most neurons have a
near-identical left/right twin that can sit in the training fold while its partner is being
tested. The 8-point gap is the cost of ignoring that.

## Data

Connectivity tables distributed by the OpenWorm c302 project, derived from the
White *et al.* reconstruction: 299 neurons, 2,279 directed chemical connections and 552
gap junctions. The notebook downloads them and caches locally; nothing else is required.

Functional classes are derived from the same workbook rather than taken from a curated
list. A neuron that synapses onto muscle is motor, a neuron in the sensory table is
sensory, and a neuron that does neither is an interneuron. Thirteen neurons are both
sensory and motor; they are reported and set aside rather than forced into one class,
leaving 113 motor, 100 interneurons and 73 sensory.

No feature derives from muscle contact, which is what defines the motor class, so the
labels and the evidence stay separate.

## Methods

**Two networks.** Chemical synapses are directed and counted once per direction.
Gap junctions are undirected; the source lists 98% of them from both sides, which the
notebook checks before symmetrising.

**Null model.** Clustering and path length are compared against 500 graphs that preserve
every neuron's degree exactly and shuffle everything else, by repeated double edge swaps.

**Grouping.** Neurons whose names differ only by a trailing L or R, where both exist, are
treated as one group and never split across folds. A stricter grouping that also merges
serially repeated classes is reported alongside.

**Evaluation.** Random forest, five-fold cross-validation repeated ten times, accuracy
averaged across repeats. A label-shuffled arm under the same grouping gives the floor.

**Importance.** Permutation importance computed on held-out folds and averaged across
them, so no single split decides the ordering.

## Results

The combined network is one connected component of 299 neurons and 2,390 connections.
Chemical and electrical wiring differ: mean degree 7.6 against 3.7, and 28 neurons make no
gap junctions at all. Only 199 neuron pairs are joined both ways.

| | connectome | rewired | ratio |
|---|---|---|---|
| average clustering | 0.349 | 0.127 ± 0.004 | 2.75 |
| average path length | 2.700 | 2.311 ± 0.006 | 1.17 |

None of the 500 rewirings reached the observed clustering, so the reported *p* = 0.002 is
the floor the resampling allows rather than a measured value. Clustering far above the
null with path length barely above it is the small-world signature; σ = 2.36.

| split | accuracy |
|---|---|
| random | 0.702 ± 0.014 |
| bilateral pairs kept together | 0.624 ± 0.016 |
| whole neuron classes kept together | 0.609 ± 0.019 |
| labels shuffled, classes kept together | 0.363 ± 0.011 |
| majority class | 0.395 |

Motor neurons are recovered best (75%), sensory next (64%), interneurons worst (49%) —
expected, since interneuron here is the residual category, defined by what a neuron does
not do.

One feature carries most of the signal: the mean degree of a neuron's partners
(0.093 ± 0.028). Gap junction strength, betweenness and chemical in-degree follow and
stay above zero; the remaining six span zero and are not separately identifiable.

## Discussion

The gap between the random and grouped splits is the point of the project. Bilateral
duplication is a property of the animal, not of the measurement, and any benchmark built
on this connectome that splits neurons at random will report a score it has not earned.
Grouping by bilateral pair removes the effect; grouping more aggressively by whole neuron
class changes the answer by 0.015, which says the leakage is almost entirely bilateral.

That a single feature dominates is worth reading carefully. The mean degree of a neuron's
partners separates neurons wired into hubs from neurons wired to each other, which tracks
the sensory–interneuron–motor layering without encoding it directly. The classifier is
not recovering much beyond that layering, which is consistent with 62% rather than 90%.

## Figures

![](figures/1_networks.png)
*Chemical and electrical wiring have different degree distributions and are only loosely
related per neuron.*

![](figures/2_smallworld.png)
*Against 500 degree-preserving rewirings. Clustering is 2.75 times the null, path length
only 1.17 times.*

![](figures/3_prediction.png)
*Random splits inflate accuracy by 8 points. Interneurons are the hardest class.*

![](figures/4_importance.png)
*Only four features have a spread that stays above zero.*

## Limitations

The connectome is one reconstruction of one animal, so there is no biological replicate and
no error bar on the wiring itself. The sensory and muscle tables define the classes, so a
neuron that contacts muscle too faintly to have been recorded is labelled interneuron.
Polymodal neurons are excluded rather than modelled. The stricter class grouping uses a
name-based rule that is approximate for irregularly named classes, which is why the
bilateral grouping, which is exact, carries the headline.

## Reproducing

```
pip install -r requirements.txt
jupyter notebook connectome.ipynb
```

Runs end to end in about four minutes; the rewiring null is the slow part.

## References

1. White, J. G., Southgate, E., Thomson, J. N. & Brenner, S. The structure of the nervous
   system of the nematode *Caenorhabditis elegans*. *Phil. Trans. R. Soc. Lond. B* **314**,
   1–340 (1986).
2. Varshney, L. R., Chen, B. L., Paniagua, E., Hall, D. H. & Chklovskii, D. B. Structural
   properties of the *C. elegans* neuronal network. *PLoS Comput. Biol.* **7**, e1001066 (2011).
3. Watts, D. J. & Strogatz, S. H. Collective dynamics of 'small-world' networks.
   *Nature* **393**, 440–442 (1998).# Connectome
