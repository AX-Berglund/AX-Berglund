## Axel Berglund

I train models and ship them.

Most of what I build lives between research code and something you can actually run —
taking a model from a paper or a dataset, getting it to train reliably, then doing the
less glamorous half: packaging it, testing it, and making it small enough to be useful
on hardware people already own.

Right now I'm mostly working on **audio and speech ML**, and on how far a well-chosen
small model gets you compared to a large one.

### Recent work

**[app-review-preflight](https://github.com/AX-Berglund/app-review-preflight)** — reads a
built iOS archive and reports what Apple's submission gates will ask about: what the build
ships, what changed since the last release, verdicts from a rule pack that cites Apple's own
pages, and an intake pack written for whoever signs off. Most of the work turned out to be
deciding what counts as a finding, not finding it.

**[speakerdex](https://github.com/AX-Berglund/speakerdex)** — speaker diarization tells
you *someone* spoke; it doesn't tell you *who*, and it forgets between files. speakerdex
is a local voice registry that resolves per-file speaker clusters to persistent named
identities across an entire archive.

**[Neural networks from scratch](https://github.com/AX-Berglund/DD2424-DeepLearning)** —
backprop, CNNs and RNNs implemented in NumPy, with analytical gradients checked against
PyTorch. Writing an optimizer by hand changes how you read training curves afterwards.

**[Transfer learning on Oxford-IIIT Pets](https://github.com/AX-Berglund/DD2424-DeepLearning-Project)** —
fine-tuning pretrained CNNs for fine-grained classification, extended with semi-supervised
pseudo-labeling to use the unlabeled half of the data.

**[Robust key-value store](https://github.com/AX-Berglund/RobustKeyValueStore-SLR-P2)** —
a fault-tolerant multi-writer/multi-reader atomic register built on the actor model. A
useful antidote to thinking of distributed state as a solved problem.

### Working with

`Python` · `PyTorch` · `NumPy` · `TypeScript` · `Postgres`/`pgvector` · `C++` · `Docker`

---

<sub>I keep a running list of things I want to build. Most of them start as an irritation
with a tool I use every day.</sub>
