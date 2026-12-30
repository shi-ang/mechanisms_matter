# STATE checkpoint support

The [bundled STATE backend](../src/perturbations/models/state_gene/) already includes the CD4 Geneformer changes in `state_gene_cd4.patch`. The patch is retained for reference. Do not reapply it to this checkout.

See the [runtime tests](../test/models/test_state_gene_runtime.py) for coverage of shared context IDs, embedding validation, and checkpoint recovery.

The runner gives every seed a stable checkpoint directory. `last.ckpt` contains
the model, optimizer, Lightning loops and callbacks, sampling RNGs, and hashes of
the exact split data and embeddings. Resuming rejects mismatched data, model
settings, and seeds. A checkpoint saved after training completes can be reused
to regenerate predictions after a downstream evaluation interruption.
