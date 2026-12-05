# Changelog / 变更记录

## 0.1.0 — 2026-12-05 (Asia/Shanghai)

### Added / 新增

- 中文 README：社会与经济网络经济学课题摘要，含研究背景、待解命题、预期贡献、局限与风险、References、仓库结构与诚实边界。
- English README: social-and-economic networks topic abstract, aligned section by section with the Chinese version, covering background, proposition, expected contribution, limits and risks, references, repository structure and honesty boundary.
- `Topic.lean`: Lean 4 open-problem stub in `namespace NobelDaily`, with an unfinished proof goal marked by `sorry`.
- `lakefile.toml`: Lake configuration with default target and library `NobelDaily`.
- `lean-toolchain`: pinned to `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore`: ignore `.lake`, compiled artifacts and `lake-manifest.json`.

### Notes / 说明

- The `sorry` marks an open goal; it is not a completed proof, and the file is not verified against Mathlib in the cloud runtime.
- `sorry` 表示开放目标，不代表已完成证明；云端环境未安装 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过。
- Topic selection is based on public visibility and influence; it is not a prize prediction and does not represent original research results.
- 选题基于公开热度与影响力，不构成获奖预测，不代表原创科研结论。
