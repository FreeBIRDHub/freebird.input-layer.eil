# freebird.eil67.input-layer.eil

Release `v4.0.2`.

The FINREP workspace now has 18 modules and 79 registered artefacts. The EIL input model is defined by its official ECB cube and structure-item CSVs, with 277 ASS relationships and 1,561 item mappings. SQLDeveloper is no longer a dependency. Six affected modules select `v4.0.2`; twelve unchanged modules and the test suite remain at `v4.0.0`. LDM generation is unchanged.

Earlier tags retain their historical SQLDeveloper references and require a saved repository backup after that repository is deleted. Use workspace `v4.0.2` for fresh imports.

## Dependencies

| Module | Version |
| --- | --- |
| [freebird.eil67.reference-definition-extensions.shared](https://github.com/FreeBIRDHub/freebird.eil67.reference-definition-extensions.shared/tree/v4.0.0) | `v4.0.0` |
| [freebird.eil67.reference-definitions.shared](https://github.com/FreeBIRDHub/freebird.eil67.reference-definitions.shared/tree/v4.0.0) | `v4.0.0` |

The module contains 117 EIL cubes and 1,765 structure items from the official ECB export, including the FreeBIRD synthetic IDs. The two dependency modules supply reference definitions and extensions. `dependency_types.derived_from` is empty.

Artifact checksums and original provenance are recorded in `module.json`; historical release details remain in `RELEASE_NOTES.md` and Git history.
