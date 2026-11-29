# Research evidence and reproducibility

This index links to public project documentation and separates implemented capabilities from research claims. The linked project records are the source of truth; this index is not a fresh benchmark or independent replication.

| Project | Evidence | Scope |
| --- | --- | --- |
| CyberSLM | [Structured-QA experiment](https://github.com/namgaydw-tech/CyberSLM/blob/main/reports/cyberslm_35m_structured_accuracy_v1.md) · [training receipt](https://github.com/namgaydw-tech/CyberSLM/blob/main/reports/cyberslm_35m_training_summary_public.json) · [CI configuration](https://github.com/namgaydw-tech/CyberSLM/blob/main/.github/workflows/ci.yml) | Scratch-built 35.2M model; reported neural exact-match and inference parity; not a production detector. |
| NEURO PREDICT SYS | [Architecture, evaluation and setup](https://github.com/namgaydw-tech/NEURO#readme) · [design strategy](https://github.com/namgaydw-tech/NEURO/blob/master/docs/design-strategy.md) · [dashboard verification script](https://github.com/namgaydw-tech/NEURO/blob/master/docs/verify_dashboard.py) | Real and synthetic data distinguished; not clinically validated. |
| AYEVA | [Architecture and setup documentation](https://github.com/namgaydw-tech/AYEVA#readme) · [security policy](https://github.com/namgaydw-tech/AYEVA/blob/main/SECURITY.md) · [build and type-check scripts](https://github.com/namgaydw-tech/AYEVA/blob/main/package.json) | Regulatory advisory prototype; independent legal reliability and security validation are not established by this portfolio. |
| Air Quality SLM | [Project and dataset methodology](https://github.com/namgaydw-tech/SLM-model-training-on-air-quality-dataset#readme) · [published dataset](https://huggingface.co/datasets/namgaydw-ai/Air_quality) · [baseline training code](https://github.com/namgaydw-tech/SLM-model-training-on-air-quality-dataset/blob/main/train.py) | Data preparation and conventional ML baseline are documented; SLM fine-tuning and final evaluation are not yet complete. |

## Review protocol

1. Read the project scope and limitations before interpreting metrics.
2. Check dataset provenance, split strategy and model configuration.
3. Reproduce the documented experiment or build in an isolated environment.
4. Compare outputs against recorded metrics and distinguish neural, deterministic and hybrid components.
5. Report differences, failure cases and environment details.

## Restricted research

ForgePath AI, CardioVision AI and Adversarial Multi-Agent AI have private source repositories. Portfolio illustrations summarize the scope of the projects, not independently reproducible public benchmarks. Source access and public disclosure remain subject to the project owners and research requirements.

## Release and licensing

Review each project's own licensing terms and third-party data/model licenses before reuse. A public repository does not automatically grant an open-source license. No new software releases or license grants are implied by this index.
