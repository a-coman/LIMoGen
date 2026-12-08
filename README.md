# LIMoGen

**LIMoGen** (**L**LM-based **I**nstance **Mo**del **Gen**eration) generates realistic and diverse UML object diagrams for UML class diagrams with an LLM, validates them with USE, and evaluates their diversity and realism.

**Paper**: "LLM-based Generation of Realistic and Diverse Domain Model Instances". [ArXiv Preprint](https://arxiv.org/pdf/2604.10350)

In order to maintain commit history, reproducibilty and ease of maintenance, the project is organized in different tools and repositories as follows:

## docs

It is the main documentation for the project and the reference copy of the data. The datasets inside `llm-evaluator` and `llm-viewer` are working copies of `docs/instances`. For easy access it contains:
- The 10 domain models used for the generation in the `models` folder.
- The instances generated with `llm-instancer`, and the metrics computed with `llm-evaluator`, `ged` and `graphdiff`, in the `instances` folder. `GPT_5_2` holds the instances and metrics reported in the paper. `GPT_4O` and `GPT_4O_old` hold two earlier experiments with GPT 4o and different prompts.
- The prompts in .txt format used for the generation and the llm-as-a-judge evaluation in the `ai-prompts` folder.
- The expert evaluation of the judge reasoning in `experts-judge/experts_judge_eval.xlsx`.
- The 48 OCL invariants derived from that evaluation in `experts-judge/added-ocl-constraints.xlsx`, and the domain models extended with them, as .use class diagrams, in the `experts-judge/models-with-ocl` folder.
- The review of the instances labeled realistic by the judge that violate at least one of the new invariants in `experts-judge/ocl-flagged-judge-realistic.xlsx`.
- The robustness of the judge in `experts-judge/judge-robustness.md`, computed from three re-runs of the judge on the 100 audited instances, whose responses and logs are in the `experts-judge/robustness` folder.
- Preliminary experiments that are not part of the paper (other LLMs, without USE, scalability...) in the `preliminary` folder (see its README).

## llm-instancer

[https://github.com/a-coman/llm-instancer](https://github.com/a-coman/llm-instancer)

Generates `.soil` instances of a UML class diagram. Simple prompting asks the model for one instance from the diagram. Chain-of-thought prompting analyzes the diagram, writes a list of scenarios, and instantiates each scenario. USE checks syntax and conformance while generating, and failed checks go back to the model. Scoring the finished instances is done by llm-evaluator.

Requires Java 21 and Maven. Put API keys in a `.env` file in the project root. Generation reads `OPENROUTER_API_KEY`, or `OPENAI_KEY`, or `DEEPSEEK_KEY`, or `GEMINI_KEY`, depending on the model selected in `Main`.

Set the model, strategy, domain, repetition count, and model set in `src/main/java/es/uma/Main.java`, then run:

```bash
mvn -q compile exec:java
```

The model set picks the class diagrams: `MODELS` reads `src/main/resources/models`, and `MODELS_WITH_OCL` reads `src/main/resources/models-with-ocl`. They are copies of `docs/models` and `docs/experts-judge/models-with-ocl`.

Instances are written to `src/main/resources/instances/<model>/<Simple|CoT>/<domain>/<time>/gen<N>/`, the same layout as `docs/instances`. Runs against `models-with-ocl` get an `-ocl` suffix on the time folder.

## llm-evaluator

[https://github.com/a-coman/llm-evaluator](https://github.com/a-coman/llm-evaluator)

Evaluate the instances produced by llm-instancer. It reads datasets from `src/main/resources/dataset/<model>/`, with `Simple` and `CoT` folders underneath, the same layout as `docs/instances`. Reports are written inside the dataset they were computed from.

It computes these families of metrics.

- Well-formedness and conformance. USE checks the syntax, multiplicities, and invariants of every instance.
- Realism. Domain-specific checks on attribute values, such as valid IBANs and BICs, or movies and addresses that exist (OMDB and Geoapify).
- Similarity. Exact match and Levenshtein distance on attribute values, inside one instance and across a run.
- Shannon entropy of those attribute values.
- Coverage of classes, associations, and attributes against the class diagram.
- Embedding distance on a hand-picked set of attributes per domain, such as `Address.city` or `Movie.title`. Gemini embeds the values and cosine distance says how far apart their meanings are.
- An LLM judge that scores whether an instance describes a realistic scenario.

It also renders every instance as a PDF object diagram, and `es.uma.JudgeAnalysis` compares the judge against the formal checks and the human evaluation.

Requires Java 21 and Maven. The judge and the semantic checks need `GEMINI_KEY` and `OPENROUTER_API_KEY` in a `.env` file, and the movie and address realism checks need `OMDB_KEY` and `GEOAPIFY_KEY`. `es.uma.Main` runs all of the metrics and the PDF export on the `GPT_5_2` dataset.

```bash
mvn -q compile exec:java
```

Class diagrams are read from `src/main/resources/models` and `src/main/resources/models-with-ocl`, the same copies llm-instancer uses.

## use
[https://github.com/a-coman/use](https://github.com/a-coman/use)

llm-instancer and llm-evaluator both run a modified build of [USE](https://github.com/useocl/use) 7.5.0. It is not an official release. It adds a headless `export` command, which writes an object diagram to PDF with auto-layout (`export --hierarchical`) and no GUI dialogs, so the stock USE releases cannot replace it. The source is at [a-coman/use](https://github.com/a-coman/use), cloned in `use`. We intend to contribute this change upstream.

Each tool uses `src/main/resources/use-7.5.0` in its own folder. If it is not there, the tool downloads the [v7.5.0-export release](https://github.com/a-coman/use/releases/tag/v7.5.0-export) and unzips it into that folder.

## ged

[https://github.com/a-coman/ged](https://github.com/a-coman/ged)

Bounds the labeled graph edit distance between object diagrams. Each SOIL file becomes an undirected labeled multigraph. Objects are nodes labeled by class. Links are edges labeled by association. Exact graph edit distance is NP-hard on this data, so the tool returns a certified interval. The upper bound is a bipartite assignment refined by IPFP and a local search. The lower bound is the BRANCH relaxation plus a label-multiset bound. The reported distance is the upper bound. A diversity score divides that distance by the cost of deleting one graph and building the other. Identical graphs score 0, and the score stays between 0 and 1.

Requires [uv](https://docs.astral.sh/uv/) and Python 3.13.

```bash
uv run main.py --dataset-root /path/to/dataset
```

The dataset root must contain directories laid out as `llm/experiment/system/time/genN` (same as docs or llm-instancer layout). Use `--llm` and `--system` to keep a subset. You can also set `GED_DATASET_ROOT`. Each experiment gets `ged_v2.md` and `ged_v2.json`.

```bash
uv run pytest -q
```

## graphdiff

[https://github.com/a-coman/graphdiff](https://github.com/a-coman/graphdiff)

A size-insensitive complement to GED. Converts SOIL instances to labeled graphs and compares them with GraKeL graph kernels. Each experiment directory receives a `grakel_sp.md` (shortest-path kernel) and a `grakel_wl.md` (Weisfeiler-Lehman subtree kernel). Each report covers two graph variants, one with only class labels on the nodes and one where every link becomes an extra node labeled by its association. Kernels are cosine-normalized, so they compare the proportions of patterns rather than their number, and the dissimilarity is the square root of one minus the normalized kernel.

Requires [uv](https://docs.astral.sh/uv/) and Python 3.13.

```bash
uv run main.py --dataset /path/to/dataset
```

## llm-viewer

[https://github.com/a-coman/llm-viewer](https://github.com/a-coman/llm-viewer)

The page is available online at: https://a-coman.github.io/llm-viewer/gpt_5_2/

Static site for reading the generated instances next to the metrics from the tools above. 

Requires Node.js. The dataset lives in `public/data/dataset`.

```bash
npm install
npm run dev
```

The dev server listens at `http://localhost:4321`. `npm run build` writes the site to `dist/`. 

## How to contribute and download the repo

As the repo is organized in different tools and repositories, with github submodules, the easiest way is:

clone:
```bash
git clone --recurse-submodules https://github.com/a-coman/LIMoGen.git
```

pull new updates:
```bash
git pull
git submodule update --init --recursive
```

commit:
```bash
cd {repo}
git switch main
git pull
{do things}
git add .
git commit -m "{commit}"
git push
cd ..
git add {repo}
git commit -m "Bump {repo}"
git push
```

## License
**LIMoGen** is copyright © 2026 Andrei Coman and its code is licensed under the **GNU General Public License v3.0 or later** (see `LICENSE`). llm-instancer, llm-evaluator, ged, graphdiff, and llm-viewer use the same license, each with its own `LICENSE` file. USE keeps its own license, the GNU GPL v2 or later (see `use/COPYING`), and so does each third-party library the tools depend on.

The data in `docs`, and its working copies in `llm-evaluator/src/main/resources/dataset` and `llm-viewer/public/data`, is licensed under the **Creative Commons Attribution-ShareAlike 4.0 International** license ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), see `docs/LICENSE`). This covers the generated instances, the metrics, the prompts, the expert evaluations, and the domain models created by the authors. The domain models adapted from ModelSet keep the terms of their original sources.
