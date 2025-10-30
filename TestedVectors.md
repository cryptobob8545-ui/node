# Tested Exploit Vectors

| Vector | Severity | Status | Notes |
| --- | --- | --- | --- |
| Unsanitized dependency tag injected into `versions.env` leading to code execution during Docker builds | High | Vulnerable | Release tag values are written into `versions.env` without sanitization (`dependency_updater/dependency_updater.go`) and are later sourced by Dockerfiles, enabling command injection. Reproduced by sourcing a crafted env file which executed payload (`/tmp/poc_rce`). |
