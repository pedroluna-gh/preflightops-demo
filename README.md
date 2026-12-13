# PreflightOps consumer demo

Review a fictional checkout change from a separate repository. The [workflow](.github/workflows/preflightops.yml) uses the [0.5.0rc1 evaluation revision](https://github.com/pedroluna-gh/preflightops/commit/e096492df33fd3decdc23fcc32cdc77d319dfbf3) with read-only permissions. No release or deployment approval is implied.

## Try the example

1. Use the synthetic files in this repository. Open **Actions → Advisory change review** and select **Run workflow**, or submit a proposed change in your own copy.
2. Read the job summary. With the original inputs the expected risk is **HIGH 75/100**, with one failed control and a **REVIEW** recommendation. A green job indicates that evaluation completed. The service owner still decides.
3. On a test branch, remove the configured `tfplan.json`. The review should stop because explicitly requested evidence is missing. Restore the file and repeat.
4. To remove the integration, disable the workflow or delete its invocation in your copy. Retain only permitted records.

Pull requests use explicit paths for `services.yaml`, `change.yaml`, `tfplan.json` and `k8s.yaml`. They require no write permission, secrets or publication. The manual example also generates the legacy Markdown, JSON, HTML and comment files and keeps the synthetic artifact for one day. `tfplan.txt` remains available for the text scanner.

The [original demo PR](https://github.com/pedroluna-gh/preflightops-demo/pull/1) is historical. Its automatic comment is outside the current read-only workflow. Review [installation and rollback](https://github.com/pedroluna-gh/preflightops/blob/e096492df33fd3decdc23fcc32cdc77d319dfbf3/docs/CONSUMER_INSTALL.md) before using your own approved data. Never paste customer data, private links or real tickets here.
