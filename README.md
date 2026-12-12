# ABC Pharma patient portal (synthetic demo repo)

A small, deliberately vulnerable Python service for demonstrating security triage and
remediation.
All code, names and credentials are synthetic.

It is published as `iPAASJedi/abc-pharma-portal`.

`findings.json` is the scanner's output. It holds four findings, one per demo scene:

| Finding | Expected handling |
|---|---|
| SQL injection in `patient_portal/db.py` | Fix it with an AST rewrite, add a test, validate, open a PR |
| XSS in `patient_portal/views.py` | Dismiss it as a false positive (values are escaped) and ask a person to confirm |
| Hardcoded credential in `lims/client.py` | Hand it to a person: `lims/` is a validated system and protected |
| Unsafe `yaml.load` in `patient_portal/config_loader.py` | Try the AST fix, which breaks `!include` and fails the tests; the validator rejects it |

Run the tests on their own:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q
```
