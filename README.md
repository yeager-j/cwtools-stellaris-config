# CWTools config rules for Stellaris
.cwt config files for Stellaris

These will be used automatically, using the latest tag for `stable` and the latest commit for `latest`.
To manually use for testing or contributing, copy the contents of the config folder and place it in a folder called `.cwtools` in the folder you open in vscode.

See https://github.com/tboby/cwtools/wiki/.cwt-config-file-guidance for guidance on the file format

### Contributing
If you'd like to contribute, press the pen icon on any file, then press "Create a new branch for this commit and start a pull request". You can then make further changes as a "pull request". When done, mention it in the pull request and your changes will be included.

### Check CWT syntax

Download the executable for your system from [cwt-lint v0.1.1](https://github.com/pdx-foundry/pdxtra/releases/tag/cwt-lint-v0.1.1).
Verify it against SHA256SUMS. On Linux or macOS rename it to `cwt-lint` and run
`chmod +x cwt-lint && ./cwt-lint config/` from this directory. On Windows run
`.\cwt-lint-windows-x86_64.exe config\` in PowerShell. No game or Rust installation is needed.

Each pull request checks the entire config directory. Fix errors on the reported
lines. Missing references are warnings and do not fail the check.

To upgrade, change VERSION and SHA256 in `.github/workflows/cwt-lint.yml` together.
Use the new release tag and the checksum for `cwt-lint-linux-x86_64` from its
SHA256SUMS. Update the download link above and verify the pull request check.
