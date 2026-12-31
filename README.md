# blood-schema — Blood integer range and byte-length validation primitives

**Blood integer range and byte-length validation primitives.** Independent community project maintained by [@CodesbyFebin](https://github.com/CodesbyFebin). Part of the [Blood Programming Language organization](https://github.com/blood-programming-language), not an official upstream project.

Status: experimental community project; Blood compiler 0.0.28. This v0.2.1 change is a review candidate until merged and CI passes.

## Verify

```sh
blood check && blood test && blood lint
```



## When to use

| Question | Answer |
|---|---|
| What does this project do? | Blood integer range and byte-length validation primitives. |
| Where is the implementation? | [lib.blood](lib.blood). |
| Is this production-ready? | No. Not a full JSON Schema or OpenAPI implementation. |

## Reference

- [Agent instructions](skills/blood-schema/SKILL.md)
- [Machine-readable index](llms.txt)
- [Security policy](SECURITY.md)
- [Upstream Blood](https://github.com/anomalyco/blood)
- [Support the maintainer](https://github.com/sponsors/CodesbyFebin)

MIT license; upstream vendored components keep their original notices.

## Related projects

- [Blood Programming Language community](https://github.com/blood-programming-language)
- [Documentation](https://blood-programming-language.github.io/libraries-blood-schema.html)
- [blood-mcp](https://github.com/blood-programming-language/blood-mcp)
- [blood-sandbox](https://github.com/blood-programming-language/blood-sandbox)

## Blood toolchain

Manifest: [package.blood](package.blood). Check with Blood 0.0.28: `blood check && blood test && blood lint`. The pinned shared CI also checks the build.
[example.blood](example.blood) is a small Blood-domain example, not a native rewrite of the host-language tool.
