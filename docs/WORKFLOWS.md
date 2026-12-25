# Configure repository checks

1. Protect `main` and release tags. Require CODEOWNERS review, dismiss stale
   approvals and restrict bypass.
2. Require `oss-ci / checks`, `oss-ci / coverage`, `oss-ci / compatibility`
   and `oss-security / audit` on pull requests and in the merge queue.
3. Give pull-request workflows read-only repository access. Keep tenant
   credentials out of workflow secrets.
4. Enable secret scanning and push protection. Verify the security and conduct
   contacts before opening the repository.
5. Review and record the initial tree and protection settings. Follow the
   [release steps](../RELEASING.md) to publish a reviewed revision.
