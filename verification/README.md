# Proof dependencies and evidence

The projection criterion (`lem:projection`) equates resilience of a
spanning list with surjectivity of each permitted projection of its
relation space. Its [formal comparison](../lean/verification/README.md)
describes the correspondence between coefficient tuples and columns.
The seed lemma and the minimum-price algorithm are proved in the text.
Neither is covered by the formal proof of the projection criterion.

The manuscript graph records all four numbered results. Solid arrows
run from a result to a proof that uses it. The projection criterion
ensures that the tested polynomials are nonzero and verifies
resilience at termination. The seed lemma ensures that one scan tries
the rows needed for a short optimum. The target theorem uses the full
algorithm at full dimension and adapts the seed proof to a proper
purchased span. Its two scans and the decoding criterion are proved
in the text alone. Space Cover supplies a comparison of problem
definitions. No running time is imported from that comparison.

Dotted arrows identify arguments adapted in the selection theorem.
The proofs of the size bounds for matroid elements motivate taking
successive batches of whole purchases. The weighted representative
family argument preserves a possible completion of the marked columns.
The paper checks why that completion also respects the simultaneous
loss tests. The source records give the passages and translate their
notation. The comparison with the one-loss algorithm supplies no
additional proof premise.

The evidence registry is empty. No proof requires a numerical experiment,
a search certificate or the output of a program.
