# Troubleshooting

- Missing preset or failed shader: verify supported shader syntax, inputs and the installed version; inspect compiler messages.
- No audio response: check the selected source, mixer activity and shader bindings.
- Missing Sight response: check producer/filter order and current channel freshness; ordinary shaders work without Sight.
- Linux is the primary renderer qualification target. Shader counts in historical test results do not establish current full-catalog, HDR or other-platform runtime support.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/hypershader/issues)

---

Documented against [public source 4cc3449](https://github.com/myrqyry/hypershader/tree/4cc34496a41f0151279a907327fd830784a4b2b7) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/hypershader/blob/main/README.md).
