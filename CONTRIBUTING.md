# Contributing to Hydrogen Bomb

Follow the [shared contribution guidelines](https://github.com/prprnya/.github/blob/main/CONTRIBUTING.md) and the project-specific requirements below.

[data-final-fixes.lua](data-final-fixes.lua) defines the prototypes and selects the item warning based on legendary quality availability. Keep prototype names aligned with the locale keys, including the achievement ID `a-thousand-suns`.

## In-game verification

Use a disposable Space Age save. Record the Factorio version and enabled mods. Check the affected cases with Quality enabled and disabled.

- Compare research prerequisites, science packs, crafting time, and ingredients with [Progression](README.md#progression). Check that research unlocks the recipe in both configurations.
- Inspect the item warning in each configuration. Check that the Quality-disabled text renders without references to unavailable prototypes.
- Test the rocket launcher, Spidertron, and rocket turret at maximum range against the [documented range limits](README.md#safety). Check a closer target as well. For visual changes, compare the affected surfaces.
- Fire the ammunition in a save eligible for the achievement and check its unlock and localized name.

## Documentation and localization

Keep the [README](README.md) focused on players. When changing visible text, compare the section names and keys in [each locale](locale/) against [English](locale/en/). Check translated names, descriptions, and any rich text in the game.

## Commit messages

Write commit messages in English and follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Packaging and release

1. Set the release version in [info.json](info.json) and add a matching dated entry at the top of [changelog.txt](changelog.txt). Review the short description and README together. The Mod Portal displays them as the summary and full description.
2. A branch push runs [Package](.github/workflows/package.yml). It reads the mod name and version from the selected commit and uses `git archive` with the repository's [export rules](.gitattributes). Inspect `<name>_<version>.zip` for a single matching top-level directory, metadata, Lua files, locales, and assets. Test the packaged mod before tagging.
3. **Pushing a tag matching `v*.*.*` triggers publication.** Tag the verified commit as `v<version>`. For a manual [Release](.github/workflows/release.yml), supply the existing tag's version **without** the `v` prefix. Both paths package the tagged revision and check its version against the requested release.
4. Release uses the `FACTORIO_MOD_PORTAL_TOKEN` secret to upload the ZIP and then update the listing. Verify the published version, download, summary, and description. If the listing update fails, check whether the upload already succeeded before retrying.
