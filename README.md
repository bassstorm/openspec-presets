# Personal OpenSpec Presets

A collection of [OpenSpec presets](https://openspec.dev/docs/presets).

## Choosing a preset

| Preset | Posture |
| --- | --- |
| [progressive-spec](presets/progressive-spec.yaml) | Spec-driven without big-design-up-front: start minimal, sharpen detail as solutioning reveals it. |

## Using a preset in a project

Add to a project:

```
openspec preset add progressive-spec https://github.com/bassstorm/openspec-presets
openspec preset update
```

Sync with upstream:

```
openspec preset update
```
