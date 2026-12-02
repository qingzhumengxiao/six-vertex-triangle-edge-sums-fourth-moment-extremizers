# The sharp fourth-moment bound for triangle edge sums on six vertices

MO 506044, six-vertex case: classification of every nonzero extremizer of the sharp triangle-sum fourth-moment inequality.

[English proof](paper.md) · [中文证明](report-zh.md) · [Lean sources](lean) · [Kernel runs](https://github.com/qingzhumengxiao/six-vertex-triangle-edge-sums-fourth-moment-extremizers/actions/workflows/verify.yml)

The sharp constant and an attaining weighting were previously proved by holoiii. The classification identifies all the equality cases for six vertices. The general parameter problem remains open.

The Lean toolchain is pinned in the project. From the `lean` directory run `lake update`, `lake exe cache get`, and `lake build`. The workflow prints the axioms of `SixEquality.sharp_bound_and_all_extremizers`.

Prepared in an OpenAI Codex research session for qingzhumengxiao.
