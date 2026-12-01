# Changelog

## 1.0.0 (2026-12-01)


### ⚠ BREAKING CHANGES

* WTX_ROOT and WORKTREE_ROOT are ignored. `wtx move NAME` moves an old worktree into <repo>/.worktrees/<branch>.

### Features

* add wtx agent skill ([b57f812](https://github.com/martylouis/wtx/commit/b57f812fcd3d4d82e6dea98910c38b88235c1a80))
* add wtx move command ([11ac638](https://github.com/martylouis/wtx/commit/11ac6387c1d3a0ef5fb1bc1ebb5ddd17e6d60841))
* default the worktree root to .worktrees in the repo's parent folder ([#2](https://github.com/martylouis/wtx/issues/2)) ([21391ed](https://github.com/martylouis/wtx/commit/21391ed2c5f985cf677ce01e66f2d9d2b033921a))
* initial release of wtx ([6ef2f70](https://github.com/martylouis/wtx/commit/6ef2f7032cc0acd52be36d81baac5bec19bf2c0c))
