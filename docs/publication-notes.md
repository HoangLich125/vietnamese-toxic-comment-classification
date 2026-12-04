# Publication notes

Source: the supplied Colab notebook titled `XML-RoBERTa-TOXIC extension.ipynb`, a component of an earlier student research project.

## What changed

- Correct XLM-RoBERTa naming in new titles and documentation.
- Add Markdown sections, data-interface notes, run instructions, and metric definitions.
- Preserve all 12 original code cells, including prompts/sample texts, dataset split, thresholds, training arguments, checkpoint loading/saving, and evaluation logic.
- Reconstruct selected saved text outputs and embed the two original PNG outputs. Source code indentation spaces were recovered from the rendered Colab cells. This is a publication reconstruction, not a native notebook export; incidental package-download progress and some other output cells are omitted.
- Execution counters are unset to avoid implying a new execution order or rerun. Archived outputs are explicitly labeled.

The original Drive notebook and its files were not modified. No model or dataset was downloaded or uploaded, and no training/inference cell was executed.

## Verification

JSON parsing, code-cell syntax checks, original-to-published code comparisons, and PNG signature checks passed. Notebook schema validation is performed when nbformat is available in the preparation environment. No clean environment install, checkpoint inspection, or end-to-end model rerun was performed.

## Attribution and CV scope

This repo presents the XLM-RoBERTa component, not the full research team's work. Describe individual contributions accurately and credit collaborators in the complete research report. The notebook alone does not establish author roles, a publication, award, or a baseline comparison. The owner describes the data as team-collected from Facebook, YouTube, X, Threads, and Instagram; finer provenance details remain undocumented.

Possible CV wording, only if it matches the contributor's own work:

> Implemented an XLM-RoBERTa fine-tuning pipeline for Vietnamese toxic comment classification, including tokenization, stratified train-validation splitting, and evaluation using precision, recall, F1, and confusion matrices.

Do not describe historical validation F1 as test accuracy. Avoid claiming a verified deployable checkpoint until the LayerNorm key warning is resolved.

## Code fingerprints

- Cell 0: `7af084f1e43bb8c1b31f47345a8be11e55762c50462ff4e7301259280cacad92`
- Cell 1: `d0ba4d1801e89a1c090c7122c791184476559d80713fe11ef908f27a0762bd8b`
- Cell 2: `04e14e47b4feed899286134e1899cec26cca3670f45c23de48527d7a3a438b97`
- Cell 3: `630f981ad8fe81a1c6a3c217c994dda569258685d412974f72a412a458e9dec2`
- Cell 4: `f49cc57ac3801fb9b88e0b94375b62e915f3bb263f6b2d43327260338089db2e`
- Cell 5: `ac1c6534938af0e618f1b03612199a0344368277da30b83f887157f0a279efd1`
- Cell 6: `fe4a21fa5c54100cd463b32d83f5124fbca40bc362cd31b1622d135f424511c6`
- Cell 7: `1fec405449b7ed02bd9dca2dccba3021b95dfa5fd48b42732402bf4b0271adf6`
- Cell 8: `a2c3063cd5a534cfca2e804c13bc1931abfb77a8aab492c6ab2507ecdb8de9a1`
- Cell 9: `b6ff9d3bc7d4c9da9688b09cfd5f07bb1a7a56a86069bc13bdc0cb4787e05507`
- Cell 10: `1b76bb0dec071263e8efc123c44683ca09a17182ee47a73d7472a1b65d8d24e4`
- Cell 11: `d390176ae24b9e30ee98e3bfc6a79de515ad1d45931510d6117fc823c99e7ca1`
