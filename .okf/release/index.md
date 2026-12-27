# Release & Publishing

* [CI/CD](ci-cd.md) - what `ci.yml` and `publish.yml` actually run, and why
* [Platform Packages](platform-packages.md) - why platform packages are scoped and the root package isn't
* [Publishing Auth](publishing-auth.md) - npm trusted publishing (OIDC) for all six packages, no stored token
* [Install-Scripts Policy](install-scripts-policy.md) - this package stays free of install hooks
* [Generated Files](generated-files.md) - `index.js` / `index.d.ts` are committed and CI-checked
* [Version Lockstep](version-lockstep.md) - `Cargo.toml`, `package.json`, and the `pkcore` dep must all agree
