# Feature guide

### Make reactive visuals
Select a shader with audio inputs, then configure its documented audio/FFT controls and test against actual audio. Global Overrides control host animation speed, opacity and blending independently of shader-specific properties. The Play dock exposes controls based on the chosen instrument; Library and Builder cover discovery and editing.

### Author a shader or graph
Start from a known working shader and use the metadata control reference for editable uniforms and inputs. For multi-pass effects, follow the pipeline and transition graph docs. Test a small effect in a private scene before applying to production; keep the original working preset.

### Reuse Sight signals
With a compatible Sight Tracking producer, enable shared snapshots in HyperShader and select the appropriate channel. For Hand Ripples, use Hands & gestures upstream on the same source, disable the producer overlay, select the hand channel and Sight: Hand Ripples. Absent or stale signals must not imply live tracking. Optional data-source routes depend on compatible producers.

## Detailed references

- [README](https://github.com/myrqyry/hypershader/blob/4cc34496a41f0151279a907327fd830784a4b2b7/README.md)
- [SHADER CAPABILITIES](https://github.com/myrqyry/hypershader/blob/4cc34496a41f0151279a907327fd830784a4b2b7/docs/SHADER-CAPABILITIES.md)
- [PIPELINE AUTHORING](https://github.com/myrqyry/hypershader/blob/4cc34496a41f0151279a907327fd830784a4b2b7/docs/PIPELINE-AUTHORING.md)
- [TRANSITION GRAPHS](https://github.com/myrqyry/hypershader/blob/4cc34496a41f0151279a907327fd830784a4b2b7/docs/TRANSITION-GRAPHS.md)
- [NATIVE SHADER API](https://github.com/myrqyry/hypershader/blob/4cc34496a41f0151279a907327fd830784a4b2b7/docs/NATIVE-SHADER-API.md)
- [SHARED CI](https://github.com/myrqyry/hypershader/blob/4cc34496a41f0151279a907327fd830784a4b2b7/docs/SHARED-CI.md)

---

Documented against [public source 4cc3449](https://github.com/myrqyry/hypershader/tree/4cc34496a41f0151279a907327fd830784a4b2b7) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/hypershader/blob/main/README.md).
