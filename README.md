# clinicfront

## Documentation

[SOJO overview](docs/README.md) · [Find a therapist](docs/Find_A_Therapist.md)

With Python 3 and the `github-pages` Ruby gem installed, run these commands from the repository root to preview the site at <http://127.0.0.1:8000/>.

```sh
preview=$(mktemp -d)
github-pages build --source docs --destination "$preview"
python3 -m http.server 8000 --bind 127.0.0.1 --directory "$preview"
```

## Competitor Analysis

https://www.ycombinator.com/companies/somn

https://www.ycombinator.com/companies/arini


SOJO AI 2024 ALL RIGHTS RESERVED
