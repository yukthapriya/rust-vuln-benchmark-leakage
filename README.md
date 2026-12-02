Machine-learning models for software vulnerability
detection often report very high performance on Rust bench-
marks, but it is unclear whether these scores reflect genuine
memory-safety understanding or dataset artifacts. This paper
audits the Rust-LLVM-IR Vulnerability Dataset (RLVD), a bal-
anced corpus of 1,074 Rust files drawn from 431 crates that
was built in our own earlier work, and traces its near-perfect
reported performance to a single construction artifact. Fine-
tuned CodeBERT attains F1 = 1.0000 with zero variance across
three random seeds. A four-condition input ablation localizes the
cause precisely: trained on the 260-character metadata header
alone, with all Rust code deleted, both a linear baseline and
CodeBERT still separate the classes perfectly (accuracy = 1.0000,
Matthews correlation coefficient (MCC) = 1.0000); conversely,
deleting only that header while retaining every other comment
drives CodeBERT to chance (accuracy 0.5003 ± 0.0012, MCC
0.0052±0.0041). To test whether this is a property of our dataset
or of the construction pattern itself, we build an independent
control benchmark of 155 function-level vulnerable/repaired
pairs derived from 81 advisories in RustXec, in which both halves
of a pair are the same function in the same crate before and
after the advisory’s fix commit. On these pairs performance falls
to chance (TF–IDF F1 = 0.5591, MCC = 0.0392; CodeBERT
collapses to a single class in four of five folds). Injecting our
header templates into those same files restores F1 = 1.0000 and
MCC = 1.0000: the manipulation is causal, and it reproduces
on third-party, advisory-linked data. We close with construction
requirements for future Rust vulnerability benchmarks.
