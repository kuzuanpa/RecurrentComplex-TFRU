# RecurrentComplex-TFRU

Fork of Recurrent Complex adapted for TFRU.

## Fork focus
This fork focuses on TerraFirmaCraft/TFRU structure compatibility, especially making world generation behave better in TFC worlds, while also preserving a buildable development setup.

## Notable changes
- Added TFRU version tagging and explicit TFC adaptation work.
- Introduced and refined a TFC-oriented transformer path so structures can mix more naturally with TFC world blocks.
- Fixed a specific NaturalTransformer metadata issue involving TFC blocks.
- Restored or improved developer workflow by making `gradle runClient` behave normally and keeping the branch buildable.
- Retained a substantial set of upstream fixes around remapping, maze generation, command behavior, lightweight mode, and structure-generation correctness.

## Build / publish notes
- Repository includes Gradle build metadata.
- Recent commits explicitly call out buildability and TFC adaptation work.
- The README documents the fork's adaptation goals rather than the full upstream mod manual.

## License

This TFRU fork is distributed under the [GNU Affero General Public License v3.0](LICENSE). The original [Recurrent Complex](https://github.com/Ivorforce/RecurrentComplex) code by Lukas Tenbrink remains available under the [MIT license](LICENSE-MIT). Retain the upstream copyright and permission notice when redistributing it.
