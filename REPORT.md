# Freefall v0.6.0-signed verification

**Blocked.** GitHub write credentials were unavailable for `Code-Manager-Factory-Apps/freefall-msi-commit-attached-workflow-ve`. Remote main was at `1ad70d45c84c832c49c5f2c2f10aa462ef60dfa7` and the signed release tag was absent. No new run or verified assets are available.

[Run 53012808747](https://github.com/Code-Manager-Factory-Apps/freefall-msi-commit-attached-workflow-ve/actions/runs/53012808747) failed at commit `0f071bf4995951a7f82d7f562e6808b931e8682e`. The [diagnostic log](https://raw.githubusercontent.com/Code-Manager-Factory-Apps/freefall-msi-commit-attached-workflow-ve/diag/out/build.log) identifies scripts/verify-and-scan-msi.ps1 line 126, character 40.

> `"MpCmdRun.exe exited with code $exitCode: $rawOutput"`

Local commit `ff7cfdb839c01227d6e50ce6377eed6f01cb1db8` restores the workflow and verifier from the two byte-checked attachments. The verifier uses `${exitCode}:`. The build and comparison scripts match b1901ba9.

The [strict gate](release-verification-report.json) passed five local checks. Seven checks lack release or Windows evidence, and all three reviews cover six categories but withhold approval. A successful build alone cannot satisfy those reviews.
