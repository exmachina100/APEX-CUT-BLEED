# Native UI validation

A small, independent native window probe built from documented Blood UI primitives. It tests the frame-state boundary and headless activation, then compiles a native executable. It is not a media player or the editor design.

From this directory, with Blood 0.0.23:

```sh
blood pkg lock
blood test
blood check
blood lint
blood build native_probe.main -o native-probe
```

A real Windows GPU/window and input smoke test is a separate acceptance gate. The CI runner does not prove live rendering.

Source API reference: https://github.com/anomalyco/blood/blob/v0.0.23/pkg/ui/README.md
