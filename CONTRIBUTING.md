# Change workflow

Create a descriptive branch, make a focused change, and open a pull request into `main`. Leave the pull request open for the repository owner to inspect and merge manually. An assistant must not commit project changes directly to `main`, enable auto-merge, or merge without a separate explicit owner instruction.

The repository starts with a placeholder README on `main`; the research implementation is introduced through the initial portfolio pull request.

Documentation changes do not require a GPU rerun. Changes to data splitting, preprocessing, tokenization, model parameters, training, checkpoint loading, thresholds, or metric computation require suitable validation; do not present historical outputs as results of changed code.

When an assistant operates through the owner's account, GitHub identifies the owner as the PR author. Authors cannot approve their own PRs, but the owner can inspect the diff and merge manually. Requiring zero external approvals avoids needing a second collaborator. Branch rules cannot distinguish an assistant from the owner sharing that account.

Keep private data, credentials, and model weights out of commits. Attribute original research and third-party components accurately.
