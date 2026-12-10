# Step 0 — Read project rules

1. Locate the repository root and read applicable agent instructions (such as `AGENTS.md`),
   then any instructions applying to the paths being changed. Follow the repository's command,
   security and contribution conventions. This workflow requires no other skills.
2. Locate and read the documentation index, current progress record and affected canonical specs
   where they exist. Read relevant glossary entries and ADRs. Missing optional documents are not
   blockers; do not create a documentation framework simply to satisfy this list.
3. Inspect the project's actual manifests, lockfiles, build/test configuration, CI and responsible
   code before selecting tools. Repository configuration owns command names and versions.

Discover the actual language, runtime, framework, persistence, styling and testing stack rather
than assuming one. Reuse the current architecture; a feature prompt is not permission to replace it.
Consult existing deployment and operations instructions only when infrastructure work is in scope.
Do not require a specific hosting provider, service, package manager or external account.

Use the repository's feature-document location and templates if established. Otherwise use this
workflow's bundled templates and default `docs/features/<FEATURE-ID>/` location. Adapt commands,
paths and environment setup to the project; do not copy template examples as observed facts.

Done when the task's governing rules, responsible modules, relevant specs and verification entry points
are identified. Record material conflicts with their source; follow instruction precedence.
