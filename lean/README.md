# Lean companion for surviving-multiple-losses

Selected claim lem:projection · complete · 8 declarations.

For a spanning list, survival of every permitted loss is equivalent to surjectivity of each kernel projection onto the entire lost coefficient space.

The selected list is finite and spans the ambient vector space. Each permitted loss F consists of at most k distinct indices in the vulnerable set. Safe purchases are retained. The argument works over any field.

Coefficient spaces and block maps are given directly, so no matrix conversion algorithm is required. Empty and total loss and the single-block specialization are checked separately. The field-size estimate and optimization algorithm are outside this lemma.

The import-only entry point is TavisRudd.Papers.SurvivingMultipleLosses.PaperInterface.
Verification.AxiomAudit prints every public type and axiom list.
The package pins Lean v4.32.0-rc1 and Mathlib 571b8a8e54219b4d393f75f4b8653fac08197fcc.
The proofs use no project axioms or native decisions.

From the paper repository root, check the source correspondence and
the tests for changes to statements, proofs and signatures with

~~~sh
make -C lean formal PYTHON=python3
~~~

For a kernel check, use the pinned package in `lean/` and elaborate
`TavisRudd.Papers.SurvivingMultipleLosses.PaperInterface` and
`TavisRudd.Papers.SurvivingMultipleLosses.Verification.AxiomAudit`.
Save the complete output of a fresh elaboration of the second module.
With `AXIOM_LOG` set to the absolute path of that file, compare the
reported types and axioms with the records in this package.

~~~sh
make -C lean formal-audit PYTHON=python3 AXIOM_LOG="$AXIOM_LOG"
~~~

Source checks alone cannot establish kernel acceptance.
See `verification/README.md` for the comparison.
