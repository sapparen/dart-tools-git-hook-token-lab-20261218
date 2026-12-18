# dart-lang/tools Git hook boundary lab

Researcher-owned lab modeling the `package:boring` refresh job in
`dart-lang/tools`.

The workflow installs the configured supplier repository without a Git ref,
runs the installed `report` command, and then invokes the exact pinned
`peter-evans/create-pull-request` action used by the target workflow. The
workflow runs only against this repository's ephemeral `GITHUB_TOKEN`.

The supplier URL points to
`sapparen/dart-ecosystem-supplier-lab-20261218`. All values and repository
state are synthetic.
