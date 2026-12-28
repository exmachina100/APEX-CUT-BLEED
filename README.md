# APEX-CUT-BLEED

Independent native Blood video editor port of Apex Cut. Blood 0.0.23, Windows first. Existing Apex Cut is untouched.

- [Port roadmap](docs/ROADMAP.md)
- [Original product requirements](reference/apex-cut/docs/apex/PRD.md)
- [Original development plan](reference/apex-cut/docs/apex/PLAN.md)
- [Approved screen specification](reference/apex-cut/docs/apex/SCREENS.md)
- [Original parity evidence](reference/apex-cut/docs/apex/PARITY-CHECK.md)

The root is a compiler smoke program. native-probe is a verified headless UI probe. studio is the candidate editor: native layout and demo timeline commands, not a functional media player. Its build and tests must pass before a release. Bloodshot is not yet integrated.

```sh
cd studio
blood pkg lock
blood test
blood check
blood lint
blood build apex_bleed.main -o target/apex-bleed
```

On Windows, use the documented Blood installer and native LLVM/MSVC prerequisites. Reference documents and assets are retained privately with upstream notices. No provider credentials are needed for this batch.
