# clinicfront

## HIPAAPipeline

[HIPAAPipeline](hipaapipeline/) contains the original repository README and GitHub workflow definitions. No application pipeline is included.

## Documentation

[SOJO overview](docs/README.md) · [Find a therapist](docs/Find_A_Therapist.md)

With Python 3 and the `github-pages` Ruby gem installed, run these commands from the repository root to preview the site at <http://127.0.0.1:8000/>.

```sh
preview=$(mktemp -d)
github-pages build --source docs --destination "$preview"
python3 -m http.server 8000 --bind 127.0.0.1 --directory "$preview"
```

## Epic integration

[Epic integration](epic-integration/) contains a Python HTTP request example and its original [Apache-2.0 license](epic-integration/LICENSE). Credentials, endpoint and patient ID are placeholders; importing or running the module attempts network requests. No working Epic integration or clinical validation is supplied. The nested publishing workflow is inactive in ClinicFront; its [GitHub template notice](EPIC-INTEGRATION-NOTICE.md) is retained separately.

## Document service

[DocumentService](documentservice/) contains Python code for assessment forms and PDF generation. From the repository root, run `cd documentservice` so the relative paths in `json2pdf.py` resolve there. The Django code requires an external `assessment` package and templates.

## medpadLLM

[medpadLLM](medpadLLM/) preserves the original repository README and [Apache-2.0 license](medpadLLM/LICENSE). The source contains no application code, model, workflows or test suite.

## Therapist prompts

[Therapist copilot prompts](therapist-copilot-promps/) contains the original prompt example, GPT link and [Apache-2.0 license](therapist-copilot-promps/LICENSE). The prompt and contributing files are currently placeholders.

## Competitor Analysis

https://www.ycombinator.com/companies/somn

https://www.ycombinator.com/companies/arini


SOJO AI 2024 ALL RIGHTS RESERVED
