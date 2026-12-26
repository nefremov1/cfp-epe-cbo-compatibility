# CFP + EPE + CBO Compatibility (Beta)

**Version:** 0.6.0 · **Game:** Crusader Kings III 1.21.x · **Status:** Beta / visual testing in progress

An unofficial compatibility add-on for Community Flavor Pack (CFP), Ethnicities and Portraits Expanded (EPE), CBO Unofficial and related portrait mods. It resolves conflicts between overlapping portrait definitions, appearance genes, historical character DNA, asset references and localization, without modifying the installed original mods.

## What this patch does

- Combines conflicting CFP, EPE and CBO portrait/accessory gene definitions.
- Updates obsolete accessory references and restores missing historical character DNA definitions using current upstream definitions where available.
- Restores missing DNA gene entries; where no character-specific author value exists, uses a deterministic weighted median of the relevant author-provided ethnicity distribution.
- Resolves duplicate and obsolete portrait asset definitions.
- Retains the intentional Congenital Beauty game-rule localization instead of conflicting EPE entries.
- Adds experimental global anti-clipping adjustments: fixes the visual response of `gene_bs_shoulders` to 0% and `gene_bs_upper_body_muscle` to 25%. These affect all characters regardless of clothing, without changing their stored DNA, and may reduce visual body-shape variation.

This is an add-on, not a replacement for the upstream mods or their existing compatibility patches. It contains text overrides only, not the original model, texture or animation packages.

## Supported configuration and load order

The following exact configuration was used for the compatibility audit. Versions are those tested or supplied in the audit snapshot, not claims of compatibility with newer releases.

| Order | Mod | Version | Role |
| --- | --- | --- | --- |
| 1 | [Community Flavor Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=2220098919) | 3.3.9 | Core |
| 2 | [Ethnicities and Portraits Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2507209632) | 1.0 | Core |
| 3 | [CFP + EPE Compatibility Patch](https://steamcommunity.com/sharedfiles/filedetails/?id=2996881191) | 6.8.0 | Core compatibility patch |
| 4 | [Carnalitas](https://gitgud.io/cherisong/carnalitas) | 1.21.1.1 | Tested playset |
| 5 | [CBO Unofficial Base](https://github.com/csirke128/CBO-Base) | 1.14.1 | Core |
| 6 | [CBO Unofficial Mesh](https://github.com/csirke128/CBO-Mesh) | 1.14.1 | Core |
| 7 | [CBO Unofficial Animation](https://github.com/csirke128/CBO-Animation) | 1.14.1 | Core |
| 8 | CFP CBO Patch | 2.10 | Core compatibility patch |
| 9 | EPE CBO Patch | 4.7 | Core compatibility patch |
| 10 | [Congenital Beauty](https://steamcommunity.com/sharedfiles/filedetails/?id=2695438942) | 4.1 | Required for the included localization override |
| 11 | [Carnalitas Love Reimagined](https://github.com/pharaox/carnalitas_sex) | 0.13.0 | Tested playset |
| 12 | [Carnalitas Slavery Reimagined](https://github.com/pharaox/carnalitas_x) | 0.33.0 | Tested playset |
| 13 | [Carnalitas Prostitution Reimagined](https://github.com/pharaox/carnalitas_pr) | 0.9.1 | Tested playset |
| 14 | [Carnalitas Historical Prostitution Doctrines](https://github.com/pharaox/carnalitas_pr) | 0.5.0 | Tested playset |
| 15 | [Skimpy Accessories](https://github.com/PerplexedPeach/skimpy_accessories) | 0.2.5 | Related portrait mod |
| 16 | Skimpy Accessories CBO Compatibility | 0.2.5 (generated) | Related compatibility patch |
| 17 | Skimpy Accessories CFP Compatibility | 0.2.5 (generated) | Related compatibility patch |
| 18 | **CFP EPE CBO Compatibility (this mod)** | **0.6.0** | **Load last** |

Keep both CFP CBO Patch and EPE CBO Patch enabled. Physical Attributes Unofficial and the older duplicate Lazy's Skimpy Accessories were disabled during the audit. The tested Congenital Beauty installation also had its separate, previously verified obsolete lip-color reference fix. The Skimpy Accessories patches were generated with the compatibility generator at commit `2822d36f8cec240a79cce8f552cfa09ba4a2609a`. A reduced playset or other versions have not been independently certified.

## Installation

1. Download the repository as a ZIP and extract it.
2. Copy the `CFP EPE CBO Compatibility` folder and `CFP EPE CBO Compatibility.mod` into your CK3 user mod directory (the `mod` folder under Documents/Paradox Interactive/Crusader Kings III).
3. Enable the patch in the launcher and place it **last** in the playset.
4. Start a new test game. Check the map entry, portraits, clothing and the game's error log.

To uninstall, disable the patch. To revert only the 0.6.0 body-muscle adjustment, remove the patch's `common/genes/muscles gene.txt` (not the upstream CBO file) and restore version 0.5.0.

## Testing and limitations

- Version 0.4.0 was verified in-game: the normalized error log matched the previous reference (146 known error records, 90 unique errors including context, 69 unique error headers); no new errors remained at that stage.
- Versions 0.5.0 and 0.6.0 add experimental clothing-clipping mitigations; full visual and runtime regression testing remains ongoing.
- The upstream CBO components and CBO compatibility patches declare CK3 1.20.* in their descriptors, even though this combination is being audited on CK3 1.21.
- All models, textures and animations must be provided by the original mods. Their full visual compatibility is not yet confirmed.
- Known baseline errors unrelated to the patch are intentionally left untouched.

Please report issues with your game version, exact mod versions/load order, a screenshot showing the affected portrait or clothing, and relevant error-log entries.

## Credits

This is an unofficial compatibility project. All credit for the original game, mods, assets and designs belongs to their respective authors. No ownership of upstream content is claimed. This repository does not grant a new license for third-party content.
