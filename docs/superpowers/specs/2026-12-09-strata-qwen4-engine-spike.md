# Spike: running Qwen4-35B-A3B on the strata backend

Date: 2026-12-09. Scope: code reading only, no downloads, no build. Checked against
`master` at c913af951 and the open PRs #13699, #13764. Upstream facts come from the public
Niko1221/Strata repo and its v0.2.29 release asset list (read through the GitHub API).

## Answers in short

1. **Not as it is.** Qwen4 has two upstream routes. The Unsloth GGUF runs on the
   "qwen4exp `strata`" engine, which is the same program family as the one the backend
   already starts. Strata's own `.strata` builds (Compact, Balanced, Ultra) run on a
   separate program, `strata-q4-lite`. The backend fetches neither a q4-lite package nor
   anything that proves the pinned Qwen engine knows the Qwen4 arch.
2. **Recommendation: option (a) + (b) in the hy4/inkling shape, in two steps.** Step 1
   needs no Go: try the GGUF through the existing `family:qwen` path. Step 2 adds
   `family:qwen4` with its own engine program `strata-q4-lite`, only for `.strata` builds.
3. Gallery: the 18 `qwen4-35b-a3b-*` entries and #13764 are llama-cpp on purpose. No
   strata entry exists yet and none should be added before step 1 or 2 is proven.
4. Do not add a second backend, do not drop `engine_path` overrides, do not ship Qwen4
   entries before one real load on a GPU host.

## Verified facts

### Backend shape

- Pure Go, child process, line protocol: `backend/go/strata/README.md:5`, `:61`;
  `Makefile:216` builds with `CGO_ENABLED=0`; the engine cannot be CGO-linked.
- The Qwen path passes the file options straight to engine flags:
  `options.go:92-98` (`native`, `ple_gguf`, `expert_profile`, `mtp`, ...) and
  `options.go:107-125` (`engineArgs`). `pack_tool:tokenizer` drops `--pack`
  (`options.go:194-202`, `noPackFlag` at `:74-76`). The Qwen3.6-35B-A3B gallery entry uses
  that mode (`gallery/models/index.yaml:2153`, `backend: strata`).
- `family` is a switch at `options.go:252-264`: `qwen` (default), `hy4`, `inkling`;
  `deepseek41` is refused. Each non-Qwen family returns early into its own parser
  (`options.go:277-282`: `parseHy4`, `parseInkling`) and its own arg builder
  (`options.go:107-112`).
- `family` also reaches the Python helper: `tokenizer.go:112-128` appends it as argv[3]
  only for deepseek41, hy4 and inkling; `tokenizer_helper.py:107-150` loads
  `frontend.use_family(...)` per family. `strata.go:125` passes `c.family` in;
  `strata.go:237-243` picks default EOS per family.
- The engine program is chosen by the launcher from env `STRATA_ENGINE_FAMILY`
  (`hy4.go:59-61`, set for inkling at `inkling.go:210-216`).
  `.github/bump_strata.sh:60` maps `ENGINE`, `HY4`, `INKLING` to program names;
  `Makefile:104` onwards holds `STRATA_INKLING_*` pins; `package.sh:26,36,52-53` copies
  `engines-hy4` and `engines-inkling` into the image.

### What already knows Qwen4

- `Makefile:326-330` and `:338,:355` ship `serve/qwen4_dialect.py` because
  `serve/frontend.py` imports it when it inspects a Qwen4 chat template (Strata v0.2.27).
  So the tokenizer helper and chat-template side is already present in the image; no
  new `family` is needed for it. The pin is `STRATA_VERSION?=v0.2.27` (`Makefile:42`);
  #13699 only moves it to v0.2.29 and states "No package pin changed".
- Qwen engine package pins are v0.2.25 / engine 0.1.73 (`Makefile:46-48` and following).
  Whether that binary reads arch `qwen4exp` is **not provable from this repo**.

### Upstream Strata (public repo, not cloned)

- README "Models" lists Qwen4-35B-A3B: three `.strata` packs (11.49, 22.64, 28.08 GB) and
  Unsloth UD-Q4_K_XL, UD-IQ4_XS, UD-IQ3_XXS.
- `app/host/server/qwen4.mjs:2-3`: `.strata` builds run on the component
  `strata-q4-lite` (arch `qwen4exp_q4_lite`), "the fourth native .strata family after
  Hy4-Flash, Inkling-2-Mini ..."; `:130` says the UD GGUF builds run on the "qwen4exp
  `strata`". Flags differ (`:47-48`, `:57`, `:268`: q4-lite has `--loop`, `--loop-file`,
  `--parallel`, `--vram-reserve`; the GGUF engine has its own spelling).
- v0.2.29 release assets include `strata-q4-lite-0.1.77-*` for linux x86_64 cuda12 and
  cuda13, linux aarch64 cuda13, macOS metal, and `0.1.78` SYCL ("port"). There is **no HIP
  (AMD) q4-lite package** in that list.
- #13764's body (the "Decision" section) says q4-lite flags are marked "NOT FINAL"
  upstream and that v0.2.29 was not verified. This spike did not verify that claim either.

### Gallery

- 18 entries `qwen4-35b-a3b-*` (`gallery/models/index.yaml:108791-109502+`): every
  `backend:` in that range is `llama-cpp`, files under `llama-cpp/models/...`, options
  `use_jinja:true`, `spec_type:draft-mtp` (`:108830` area). Strata entries
  (`qwen3.8-flash-next-*`, `swift-1.5-*`, `qwen3.6-35b-a3b-*-strata`) use
  `backend: strata` and `strata/models/...`.
- #13764 adds two more llama-cpp entries (`qwen4-35b-a3b-iq4-xs`, `-iq3-xxs`), same shape.
  It is correct for llama.cpp and does nothing for strata.
- `core/gallery/strata_entries_test.go:256` ("lists every model Strata documents") means a
  new strata entry also needs a docs row in `docs/content/models/engines/strata.md`.

## Options compared (question 2)

| Option | Fits? | Why |
|---|---|---|
| (a) new `family:qwen4` | yes, for step 2 | The repo's own pattern: `options.go:252`, one parser, one args builder, helper argv. |
| (b) new engine program / variant | yes, together with (a) | hy4 and inkling each ship a separate program and pin set (`Makefile`, `package.sh`, `bump_strata.sh:60`). q4-lite is exactly that. |
| (c) two backends | no | Duplicates the image, the pin bot and the tokenizer helper for one family. hy4 and inkling were not split either. |
| (d) selectable `engine_path` | already exists | `engine_path` is honoured today (`options.go:265-276`); fine for testing, wrong as the product path (no image, no pins). |

Precedents: #13389 (hy4: `hy4.go`, `parseHy4`, `Makefile` pins, `package.sh`,
`bump_strata.sh`, helper, gallery, docs, `strata_entries_test.go`,
`scripts/build/strata-pins_test.sh`) and #13410 (inkling: same list plus
`inkling.go`). Both are merged and are the template to copy.

## Recommendation and plan

**Step 0 (cheap, no code).** On a GPU host with the current image, write a model YAML
for the UD-IQ4_XS GGUF using `family:qwen`, `native:`, `ple_gguf:` (if the GGUF has a
separate table), `mtp:` and `pack_tool:tokenizer` (the Qwen3.6 entry is the template,
`gallery/models/index.yaml:2153+`). Expect either a working load or an engine error that
names the arch. Decide on that outcome.

**Step 1 (if step 0 loads).** Add strata gallery entries for the UD GGUF quants, tag
`experimental`, docs row, `strata_entries_test.go` pass. Files: `gallery/models/index.yaml`,
`gallery/index.yaml` (generated), `docs/content/models/engines/strata.md`. Probably
also bump the pin (#13699) if v0.2.25 predates the qwen4exp arch.

**Step 1b (if step 0 fails on the arch).** Bump the Qwen engine pins to a package that
carries qwen4exp (`Makefile`, via the bump bot), then repeat step 0.

**Step 2 (only for `.strata` builds).** `family:qwen4`, program `strata-q4-lite`:
- `options.go` (family const, switch, early return), new `qwen4.go` + `qwen4_test.go`
  (flags from `qwen4.mjs`, `--info` probe like `inkling.go`), `tokenizer.go:122` and
  `tokenizer_helper.py` (`use_family` only if q4-lite needs it; the dialect file is
  already shipped), `strata.go` (prepare hook, EOS defaults).
- `Makefile` (`STRATA_Q4LITE_*` pins per package), `package.sh` (`engines-q4lite`),
  `.github/bump_strata.sh:60` (new key), `scripts/build/strata-pins_test.sh`,
  `backend/go/strata/README.md`, `docs/content/models/engines/strata.md`.
- Per the repo rules, do not touch `.github/workflows/`; `bump_strata.sh` lives under
  `.github/` but is not a workflow file; any change to `bump_deps.yaml` needs the owner.

Estimate: step 0 half a day with a GPU host; step 1 half a day; step 2 two to three days
(hy4 and inkling are the size reference), plus a GPU test per target.

## Risks and what not to do

- Do not add strata Qwen4 gallery entries without a real load. The current engine may
  accept the file and then fail late, or run slowly through the CPU expert path.
- Do not point an entry at q4-lite while its flags are "NOT FINAL" upstream; pin a
  version and re-read `qwen4.mjs` on each bump.
- No AMD q4-lite package: a `family:qwen4` image for ROCm would have no engine. The
  launcher and the gallery tags (`gpu`, `rocm`) must say so, as the Qwen3.6 entry does for
  Intel and Apple.
- Do not turn the 18 llama-cpp entries into strata ones. llama.cpp serves them, and users
  keep a working path while strata stays experimental.
- Do not widen the `family` check in `tokenizer.go:122` to all families; only families
  with their own helper rules belong in argv.
- Do not trust this note on arch support: nothing here ran an engine.

## Open points

- Does engine 0.1.73 (v0.2.25) read arch `qwen4exp`? Needs step 0.
- Which pin first carries qwen4exp for the GGUF route, and is it the one in #13699?
- Does the Unsloth Qwen4 GGUF have the same `per_layer_token_embd` split as Flash-Next, so
  `ple_gguf` is needed? `docs/content/models/engine-settings.md:137` says Qwen4 models have
  a per-layer table.
- q4-lite exact flag set and whether `--serve` speaks the same GEN/T/DONE protocol
  (inkling needed a check; do it from `--info` and `--help` of the package).
- Whether #13764's note ("v0.2.29 was not verified") is stale: v0.2.29 does ship q4-lite
  0.1.77/0.1.78 packages, but the Makefile does not fetch them.
