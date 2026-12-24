# CWTools config rules for Stellaris
.cwt config files for Stellaris

These will be used automatically, using the latest tag for `stable` and the latest commit for `latest`.
To manually use for testing or contributing, copy the contents of the config folder and place it in a folder called `.cwtools` in the folder you open in vscode.

See https://github.com/tboby/cwtools/wiki/.cwt-config-file-guidance for guidance on the file format

### Contributing
If you'd like to contribute, press the pen icon on any file, then press "Create a new branch for this commit and start a pull request". You can then make further changes as a "pull request". When done, mention it in the pull request and your changes will be included.

### Check CWT syntax

Download the executable for your system from [cwt-lint v0.2.0](https://github.com/pdx-foundry/pdxtra/releases/tag/cwt-lint-v0.2.0).
Verify it against SHA256SUMS. On Linux or macOS rename it to `cwt-lint` and run
`chmod +x cwt-lint && ./cwt-lint config/` from this directory. On Windows run
`.\cwt-lint-windows-x86_64.exe config\` in PowerShell. No game or Rust installation is needed.

Each pull request checks the entire config directory. Fix errors on the reported
lines. Missing references are warnings and do not fail the check.

To include the [shared plugin rules](https://github.com/DragonKnightOfBreeze/Paradox-Language-Support/tree/0b3ece4ae4afb7f44e3ee3f75b8c31a4947cd6fe/cwt/core)
used by the pull request check, run these commands from the config repository.

```sh
git clone --filter=blob:none --sparse https://github.com/DragonKnightOfBreeze/Paradox-Language-Support.git ../pls
git -C ../pls sparse-checkout set cwt/core
git -C ../pls checkout 0b3ece4ae4afb7f44e3ee3f75b8c31a4947cd6fe
./cwt-lint config/ --core ../pls/cwt/core
```

On Windows, use `.\cwt-lint-windows-x86_64.exe` for the last command.
The linter reads the top-level CWT files in core and resolves references against
both sets of rules. It warns when a local single alias, type declaration or type
body also exists in core. Each warning gives both locations and says whether
the definitions match. Comparison includes options and rule order, and ignores
ordinary comments and formatting. Review differences before removing an override.
Omit `--core` to check only local files.

To update the shared rules, change the plugin checkout ref in the workflow and
the revision in the link and command above. Review the new warnings.

To upgrade, change VERSION and SHA256 in `.github/workflows/cwt-lint.yml` together.
Use the new release tag and the checksum for `cwt-lint-linux-x86_64` from its
SHA256SUMS. Update the download link above and verify the pull request check.
