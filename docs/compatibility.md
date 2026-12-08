# Reader and inspection compatibility

The reader foundation reads and inspects JSON `.chara` documents. Optional palette and appearance entries now interpret source-labelled swatches without changing the stored evidence; the main reader/inspection entry still does not load palettes or resolve items. Producer names are untrusted metadata. A supported character field is required; a type label alone and pose-only files are rejected. Recognized fields may be null, malformed, or missing in selective exports; inspection reports those states independently.

## Reviewed format snapshots

Sources were refreshed on **2026-10-22** through the official GitHub release APIs and release-tag/default-branch sources. These are format references, not producer binaries run by this project. Source hashes and release commits are recorded in [the fixture manifest](../fixtures/manifest.json); no upstream implementation is included. Four previously supplied real default exports remain test-only fixtures with permission; their exact application versions are unconfirmed. See [producer fixture validation](producer-fixture-validation.md).

| Producer | Latest stable release | Default-branch source commit | Format source |
| --- | --- | --- | --- |
| Anamnesis | [v7.57.0.3](https://github.com/imchillin/Anamnesis/releases/tag/v7.57.0.3), release/source `3d635757758ea9bd4e6d6d515cd6724bfabaa299` | `3d635757758ea9bd4e6d6d515cd6724bfabaa299` | [CharacterFile.cs](https://github.com/imchillin/Anamnesis/blob/3d635757758ea9bd4e6d6d515cd6724bfabaa299/Anamnesis/Files/CharacterFile.cs), [glasses converter](https://github.com/imchillin/Anamnesis/blob/3d635757758ea9bd4e6d6d515cd6724bfabaa299/Anamnesis/Serialization/Converters/GlassesSaveConverter.cs), [customization enums](https://github.com/imchillin/Anamnesis/blob/3d635757758ea9bd4e6d6d515cd6724bfabaa299/Anamnesis/Memory/ActorCustomizeMemory.cs) |
| Ktisis | [v0.4.1.2](https://github.com/ktisis-tools/Ktisis/releases/tag/v0.4.1.2), release `6f0fcf04fef28119d00645e253e6fbe3eb65d337` | `551bb23f5726ecffd1426ee3b540caf34feab18a` | [CharaFile.cs](https://github.com/ktisis-tools/Ktisis/blob/551bb23f5726ecffd1426ee3b540caf34feab18a/Ktisis/Data/Files/CharaFile.cs) |
| Brio | [v0.8.0.12](https://github.com/Etheirys/Brio/releases/tag/v0.8.0.12), release `b510c82f60dd5cd0d85b64ef88e33878a6ef496a` | `3f6f8e174ea447916c3ea4b86fdbedf56689f9c1` | [AnamnesisCharaFile.cs](https://github.com/Etheirys/Brio/blob/3f6f8e174ea447916c3ea4b86fdbedf56689f9c1/Brio/Files/AnamnesisCharaFile.cs) |

The listed export definitions are byte-identical to the previous 2026-10-19 references. Serializer settings and relevant vector/color converters were also compared with those previous commits: Anamnesis `SerializerService` and vector/color converters; Ktisis `JsonFile`, `JsonFileSerializer` and numeric converters; Brio `JsonSerializer`, `JsonDocumentBase` and actor enums. The reviewed release-tag and default-branch files match. Their field names/types, save modes, enum declarations, version markers and serialization behavior require no additional format revision adoption in this change. Ktisis still declares its own `CurrentVersion = 1`; this is not a shared revision number for all three producers.

This is a source comparison, not new testing of these producer binaries or export modes. No newer prerelease appeared after the latest stable release in the recent official release listings checked. Existing real-export fixtures retain their recorded provenance; regression tests for the alias below use authored input. Additional binary or export behavior remains unverified.

### Legacy `Helion` alias

Beta.3, published on 2026-10-22, accepts the exact tribe spelling `Helion` as an alias for canonical `Helions` (tribe ID 13), preserving `raw: "Helion"` and the original document. Canonical race becomes Hrothgar, so existing skin/hair palettes and fur-pattern interpretation work through the normalized tribe. Canonical `Helions`, numeric tribe IDs and case-sensitive unknown-value handling are unchanged.

This alias preserves a legacy spelling already supported by XIV Dye Tools; it does not claim that the latest producers export it or introduce a new `.chara` revision. Published `0.1.0-beta.2` does not contain the fix; `0.1.0-beta.3`, published on 2026-10-22, does. XIV Dye Tools adopted beta.4, which includes the fix, on 2026-10-26 (see the [integration plan](superpowers/plans/2026-10-22-xivdyetools-integration.md)).

## Appearance semantics reviewed in source (2026-10-23)

The snapshots above pin the serializer files. Appearance interpretation also depends on files that give two stored fields their meaning. Those were reviewed on 2026-10-23 and are pinned in [the manifest](../fixtures/manifest.json) (`sources` and `producerCompatibilityReview.semanticReview`), with one exception named under **Face paint** below. This is **source review only**: no producer binary was run, no new export was made, and in-game rendering was not observed.

| Meaning | Anamnesis `3d63575` | Ktisis `551bb23` | Brio `3f6f8e1` |
| --- | --- | --- | --- |
| Lip color enabled | `EnableLipColor => Mouth >= 128` (`ActorCustomizeMemory.cs`) | The lip checkbox toggles `0x80` of `LipStyle` (`CustomizeEditorTab.cs`) | `LipColorEnabled => (LipStyle & _toggleMask) != 0`, mask 128 (`ActorCustomize.cs`) |
| Face-paint mirror flag | Raw byte, no flip handling found (`ActorCustomizeMemory.cs`; `CustomizeEditor.xaml.cs`, not pinned) | `canFlip` for `Facepaint` edits `baseValue & ~0x80` and preserves the bit (`CustomizeEditorTab.cs`) | `RealFacepaint` strips and `FacepaintFlipped` tests bit 128 (`ActorCustomize.cs`) |
| Extended eye-color offsets | Left `0x40`, Right `0x50` (`ExtendedAppearanceMemory.cs`) | Not reviewed | Right `0x40`, Left `0x50` (`BrioHuman.cs`) |

**Lip color.** All three producers use bit `0x80` of `Mouth`. Policy version `1.0.0` ignored it and treated every lip index as enabled; version `1.1.0` treats a clear bit as a disabled lip. All four committed real exports store `Mouth` 2, so the bit is clear in each.

**Face paint.** Bit `0x80` of `FacePaint` is a mirror flag in Brio and Ktisis, and Anamnesis passes the raw byte through, so a mirrored export can store 128 or more. Policy version `1.0.0` treated any non-zero value as paint present, so `FacePaint` 128 (no paint, mirrored) showed a face-paint swatch; `1.1.0` looks at the low seven bits. Anamnesis' own handling was searched only in the pinned `ActorCustomizeMemory.cs` and, at `3d63575`, in `Anamnesis/Actor/Views/CustomizeEditor.xaml.cs`, which sets `FacePaint` from the selector with no flip handling. That second file is read but not pinned, so a change in it would not show as a changed hash; a refresh has to re-read it. No export with `FacePaint` of 128 or more is committed.

**Eye colors, Brio v0.7.2 and later.** Brio's shader block was reordered by the 7.5 update (commit `5bec2d07`, 2026-04-30; tag `v0.7.1.2` has Left `0x60` then Right `0x70`, tag `v0.7.2` has Right `0x40` then Left `0x50`). The committed real Brio export is consistent with a crossing: each extended eye color equals the opposite eye's shader color. The `HISTORICAL_EYE_PAIR_SWAP` correction, named when it was thought to be a legacy quirk, therefore corrects current Brio output; its public identifiers are unchanged. It swaps when both eyes land on the opposite shader, and on partial evidence when one eye does and the other has a custom color that fits neither shader (the result then carries an `EYE_PAIRING_INFERRED` warning); it never goes by producer label. With the correction disabled nothing is swapped and `EYE_PAIRING_UNCONFIRMED` marks both situations. When both eyes carry custom colors (neither within the tolerance of either shader) a crossing cannot be seen and the colors stay as stored, with no warning. Eyes that share an index cannot be detected. A file that stores the two colors uncrossed (in practice a Brio export from before v0.7.2) and has one eye on the other eye's shader beside a custom color would be swapped wrongly; the `EYE_PAIRING_INFERRED` warning is the signal and `historicalEyeCorrection: false` is the remedy, which also leaves every current Brio export uncorrected ([API](api.md#appearance-interpretation-xivcharakitappearance)).

Unverified: pre-7.5 Brio exports (expected uncrossed, not tested against a real export here), fresh Brio exports that carry a custom eye color (the regression test edits the committed real export), and how any producer renders these fields in game.

### Extended colors by producer (source review, 2026-10-24)

Extended colors change the result only when `IsExtendedAppearanceValid` is true ([API](api.md#appearance-interpretation-xivcharakitappearance)). The producers differ in whether they ever write it:

| Producer | Writes extended colors | Writes `IsExtendedAppearanceValid` |
| --- | --- | --- |
| Anamnesis `3d63575` | Yes, from its live extended appearance (null values omitted) | **Never.** `CharacterFile` and `FileBase` have no such property, and a code search of the repository for the flag finds nothing. Applying a file re-applies any non-null color. |
| Ktisis `551bb23` | No: the writer carries no extended block | Not applicable |
| Brio `3f6f8e1` | Yes | Yes, as a computed value: true when any extended color is present (`AnamnesisCharaFile.cs`) |

So off-grid and extended-only colors, live lip opacity and the eye-pair correction can only happen for Brio-shaped files. For an Anamnesis export the stored block is read as inactive evidence: the swatch is the indexed palette color with reason `extendedInactive`. The unmodified Anamnesis export with the flag added agrees with its palette colors on all six slots (distance 0), so the stored block is live captured data that the gate holds back. The lip shows it most, for a race whose lip is a palette index (every race but Hrothgar): with the lip-color bit (`0x80`) of `Mouth` set, an Anamnesis file shows the palette lip, where a Brio-shaped file whose stored opacity is 0 shows no lip (`noLip`) and one above 0 a composite. With the bit clear, as in all four committed exports (they store `Mouth` 2), both producers' files show `lipDisabled` and the gate has no effect on the lip; the zero-opacity file with the bit set is an authored edit of the real export, in the regression test. A Hrothgar's lip is a fur pattern and the bit does not matter: a stored lip color is held back without the flag and shown with it. The audit of 2026-10-23 found that XIV Dye Tools' own resolver applies a lip opacity of 0 whatever the flag says (not rechecked here), so adopting the library as it stands would change that for Anamnesis files whose lip-color bit is set.

This is a deliberate, tested policy (`appearance.test.ts`, `producer-exports.test.ts`); a change to it, such as a "presence" mode that matches Brio's own definition of the flag or an `unknown` activity state, has to ship as an explicit option or a policy-version bump, not as a new default.

Brio writes `SkinGloss`, `HairGloss` and `BustScale` as `null`: they default to `null` in its `AnamnesisCharaFile`, its writer never sets them and its serializer keeps nulls, and the committed export shows it. An Anamnesis export has no gloss fields and writes `BustScale` as a vector. Nothing in the library depends on this and it has not been validated as a way to tell producers or versions apart.

### Files pinned for what a field means (2026-10-24)

The format snapshots above pin the serializer files. These further files give the stored values their form and meaning, or are what a stated limit rests on, and are pinned in [the manifest](../fixtures/manifest.json) (`sources` and `producerCompatibilityReview.pinReview`), each with the SHA-256 of the raw file at the pinned commit, so that a refresh sees a change in them:

| Producer | File | What it defines |
| --- | --- | --- |
| Anamnesis `3d63575` | `FileBase.cs` | The metadata fields and the embedded image field |
| | `Color.cs`, `Color4.cs` | The color types the color converters read and write |
| | AetherToolsWpf `Math3D/Extensions/VectorExtensions.cs` (commit `8221958`, Anamnesis' `Lib/XivToolsWpf` submodule) | The vector text format and its separator |
| | `VersionConverter.cs` | `Version` as text, or a Ktisis-style integer read as `Ktisis_<n>` |
| | `ObjectTypes.cs` | The `ObjectKind` values |
| | `Actor/Pages/CharacterPage.xaml.cs` | Every export saves all sections; "Save with metadata" opens the metadata editor |
| | `Files/FileMetaEditor.xaml.cs` | Browsed images above 6 MiB are refused; a clipboard image has no check |
| Ktisis `551bb23` | `CustomizeContainer.cs` | The Gender and Age enum names |
| | `EntityCharaConverter.cs` | The writer of the file |
| | `FileDialogManager.cs` | Where the file is written |
| Brio `3f6f8e1` | `Files/Converters/VectorConverters.cs` | Vectors as comma-and-space separated invariant-culture decimals |
| | `Capabilities/Actor/ActorAppearanceCapability.cs` | `ExportAppearance` writes the whole file; the import options apply to import only |

The reader splits a vector on a comma and trims the whitespace around each part (a part may have at most 64 characters), so it accepts ", ", "," and exponent notation such as `1E-05`; any other separator (a semicolon, a plain space between numbers) makes the color `INVALID_FIELD`, and every extended color of a file would be lost. That is why the vector and color converters are pinned. A renamed enum value upstream (for example `Age.Old`) would otherwise appear only as `UNSUPPORTED_VALUE` on real files.

### Producer limits

- **Embedded images.** Anamnesis' metadata editor accepts browsed images up to 6 MiB and clipboard images without a limit. A 6 MiB image is 8,388,608 base64 characters, about 8.39 MB before any other content, and about 9.05 MB when `+` is written as `\u002B`. Until beta.3 the default read budget was 8 MiB, which such a file exceeded once its image was about 5.56 MiB (it failed with `INPUT_TOO_LARGE`). The maintainer raised the default to 16 MiB on 2026-10-24, so a file with a browsed image reads by default. A clipboard image has no upper bound in Anamnesis, and the largest `maxBytes` the library accepts is 64 MiB. The default is a documented trade-off ([threat model](security/THREAT_MODEL.md#proposed-resource-budgets)). The largest file in the maintainer's local corpus is 3,128,021 bytes. The demo reads files up to 16 MiB and says so when it refuses a file for its size.
- **Selective export.** None of Anamnesis (v7.57.0.3), Ktisis (v0.4.1.2) and Brio (v0.8.0.12) offers a selective export: every writer saves all sections, and the save modes or import options apply to import only. Selective exports are therefore not available to collect from the current builds; builds of Anamnesis before 2021-09-28 and the Ktisis v0.2 line had them and are not verified here.

### Refreshing the record: compare meaning, not only bytes

Byte-identical serializer files do not show that a stored value still means the same thing. A refresh therefore also reads the files listed in the two tables above (and the lip, face-paint and eye rows of the appearance semantics table) and checks, for each, that the field it defines is still read and written the way this document says, and records the result next to the commit it was checked at. A changed hash in any pinned file needs that reading before the pin is moved. See [AGENTS.md](../AGENTS.md#refresh-producer-compatibility-before-significant-changes).

## Field and presence matrix

Field names are case-sensitive, except the decoded `Base64Image` key is discarded case-insensitively at every depth. Known field normalization uses this matrix regardless of the declared producer.

| Group | Fields / shapes | Interpretation |
| --- | --- | --- |
| Metadata | `TypeName`, `$type`, `FileExtension`, `FileVersion`, `Author`, `Description`, `Version`, `Nickname`, `SaveMode`, `ObjectKind` | Stored strings; version/save/object-kind fields also accept unsigned 32-bit integers. No type instantiation, save-section filtering, or producer dispatch. Unknown save flag names remain stored evidence. |
| Identity | `Race`, `Tribe`, `Gender`, `Age`, `ModelType` | Known enum names or numeric IDs; `Lalafel`, `Miqote`, and `AuRa` have canonical race aliases. Legacy tribe `Helion` normalizes to `Helions` since beta.3; raw evidence is preserved. Supported Tribe determines canonical race; absent/null Tribe permits Race fallback, an unsupported/invalid Tribe does not. Declared Race remains independently visible. Age IDs 0/1/3/4 mean None/Normal/Old/Young. ModelType is uint32. |
| Byte customization | `Height`, `Head`, `Hair`, `Skintone`, `REyeColor`, `HairTone`, `Highlights`, `LimbalEyes`, `Eyebrows`, `LEyeColor`, `Eyes`, `Nose`, `Jaw`, `Mouth`, `LipsToneFurPattern`, `EarMuscleTailSize`, `TailEarsType`, `Bust`, `FacePaint`, `FacePaintColor` | Integers 0–255; inspection applies no palette interpretation or bit masking. Appearance reads bit `0x80` of `Mouth` as the lip-color enable and masks bit `0x80` of `FacePaint` as a mirror flag ([below](#appearance-semantics-reviewed-in-source-2026-10-23)). |
| Customization flags | `EnableHighlights`, `FacialFeatures` | Strict boolean; facial features accept a byte or known comma-separated enum names. |
| Extended colors | `SkinColor`, `SkinGloss`, `LeftEyeColor`, `RightEyeColor`, `LimbalRingColor`, `HairColor`, `HairGloss`, `HairHighlight`, `MouthColor` | Finite three-component vectors, four for mouth: comma-separated decimal strings, arrays, RGB(A) or XYZ(W) records. Stored source shape is retained. Components are not gamma converted, clamped, swapped, or declared active. Object/array shapes are admitted extensions; exact converter coverage remains a future compatibility gate. |
| Extended controls | `IsExtendedAppearanceValid`, `BustScale`, `Transparency`, `MuscleTone`, `HeightMultiplier` | Strict boolean, finite three-component vector, or finite number respectively. Missing validity flags stay absent. |
| Equipment | `MainHand`, `OffHand`, `HeadGear`, `Body`, `Hands`, `Legs`, `Feet`, `Ears`, `Neck`, `Wrists`, `LeftRing`, `RightRing` | Explicit slot records with `ModelBase`, `ModelVariant`, and weapon `ModelSet`. Lanes are uint16. Missing/null lanes are incomplete; they never default to zero. All-zero valid models are empty. Weapons with a positive set or base are worn. A `ModelBase` of 0 with a non-zero `ModelVariant` is empty for armor, and for a weapon unless its set is positive; the model keeps the stored variant. |
| Dyes | Per-slot `DyeId`, `DyeId2` | Independent uint16 evidence, including zero. Wider acceptance accommodates the Ktisis weapon shape; individual producers can impose narrower limits. A dye error does not discard a valid model. |
| Facewear | `Glasses: number` or `Glasses: { GlassesId: number }` | uint16; zero remains valid. Missing/invalid nested IDs never default to zero. |
| Unknown fields | Any other admitted JSON values | Preserved as recursively inert null-prototype records; unsupported top-level fields have bounded diagnostics. No configuration merging or executable content. |
| Images | `Base64Image` at any depth | Presence/type/path metadata only; payload omitted, without base64 decoding or image rendering. Non-string/non-null image fields are flagged and still structurally checked. |

Every inspected field has state `absent`, `null`, `valid`, `invalid`, or `unsupported`, optional raw evidence, and a value only when valid. Empty strings, false, and zero remain distinct. Equipment separately reports absent/null/invalid/empty/worn. Inspection retains the document by reference and does not mutate it; callers must treat shared evidence as untrusted read-only data.

Unknown fields are preserved without promising semantics for every historical/future producer, modded actor, producer-specific extra field, or alternate enum spelling. There is no claim that an admitted synthetic fixture was exported by the named application.

## Local corpus check

The maintainer supplied a private sample folder for read-only testing. On 2026-10-19, all 1,093 top-level `.chara` files were admitted and inspected: 1,837–3,128,021 bytes, 5,864,432 total bytes. There were no invalid/unsupported identity, customization, extended-color, or facewear values. The inspection reported 10,901 worn slots, 58 incomplete model records, and 99 unsupported-field diagnostics. Image-key presence was reported for 94 files; this count includes null/empty image fields, not only nonempty images.

These are aggregate compatibility observations, not independently reviewed expected values for each real character. No private samples, file names, producer metadata, images, or per-character results are committed. Reproduce locally with `pnpm exec tsx scripts/check-corpus.ts <sample-directory>`; the script prints aggregate counts only and performs no network I/O. Synthetic fixture hashes and hand-reviewed identity/facewear expectations use `pnpm verify-fixtures`.

## Pending compatibility gates

- Real producer-generated fixtures with explicit redistribution rights and independently reviewed complete expectations. See the [fixture validation checklist](producer-fixture-validation.md) for supported export modes and review requirements; purely equipment-only producer exports are not required.
- Broader independent visual/producer swatch expectations; real-source regeneration now matches the baseline exactly. See [appearance validation](security/appearance-validation.md) for implemented Tasks 3–4 and corpus observations.
- Additional browser engines/runtime versions beyond the [installed-package and demo matrix](security/distribution-validation.md). Chromium, module Web Worker, Node/Node Worker and local workerd now pass the pinned smoke cases; this does not establish exhaustive platform/version compatibility.
- Evercold free-color formats. This waits on the game's release and on the first Anamnesis, Ktisis and Brio builds for it; the [follow-up below](#evercold-color-picker-follow-up) lists what to watch and what to establish.

Release rights are no longer a pending gate: npm publishing is configured and the betas are published (see the [runbook](npm-publication-readiness.md)), and the maintainer elected to ship the bundled appearance palettes on 2026-10-21, as recorded in the [data review](data-redistribution-review.md#recorded-release-decision). Original code and original synthetic fixtures follow MIT, approved producer exports retain recorded permission, and dye names use optional API lookup. Separate game-derived rights notices remain applicable.

## Evercold color-picker follow-up

On 2026-10-21 the maintainer identified free color pickers for eyes, hair and skin as an anticipated Evercold change in 2027. This is a maintainer-supplied planning requirement, not verified support for a released game or producer format. It does not block the current beta or remove palette support for existing exports.

- Retain indexed appearance palettes for legacy documents and any future exports that still store palette indices.
- Review actual Anamnesis, Ktisis and Brio exports when available. Establish new field names, color encoding/ranges, presence and activation rules, and precedence when both indices and direct colors exist; do not assume the current extended-color fields are the new format.
- Add permissioned producer fixtures for eye, hair and skin free colors, including mixed legacy/new fields, and verify swatches against producer controls before claiming support.
- Keep stored values distinguishable from interpretation. Existing extended-color handling is useful infrastructure, but unknown future values must not be forced onto the nearest palette entry or given invented semantics.

### What the 2026-12-04 broadcast showed

A Letter from the Producer LIVE on 2026-12-04 showed the reworked character creator on its Skin Color step, and the maintainer supplied one frame of it. A frame shows the game's interface only. No game build, producer source or export has been examined for this, and nothing in this section is verified support.

- **The picker is HSB with a hex field.** A hue ring surrounds a saturation/brightness square, with H, S and B sliders (238, 35 and 74 in the frame), each carrying an `ORIGIN` marker. A `#` field holds a six-digit hex code (`7b7dbd`) and has two small buttons beside it. `ORIGIN` and `NEW` chips give RGB readouts (189, 149, 123 and 123, 125, 189).
- **The chosen skin is a blue-violet.** Neither readout is an exact entry in today's skin palettes as XIV Dye Tools holds them (6,144 entries across 32 clan-and-gender palettes). The `ORIGIN` color is about 2 RGB units from the nearest entry, so this frame does not tie it to a palette index; the new color is about 13 units from the nearest, which is a Hrothgar color.
- **The step list is longer than today's customize block.** It reads: body, face, jaw, skin color, hairstyle, hair color, eyes, eye color, eyelash color, eyebrows, eyebrow color, nose, mouth, lips, lip line, other features, tattoo, tattoo color, face paint 1, face paint 2, face paint 3, voice.

What this adds to the requirement above:

- **The scope may be wider than eyes, hair and skin.** Eyelash color, eyebrow color, lip line and a second and third face paint have no field in the [matrix](#field-and-presence-matrix) and no `AppearanceSlot`. Only the skin step was shown with the picker open, so the frame does not say which other steps use it. The broadcast's captions, read on 2026-12-05, name several ([below](#what-the-broadcasts-captions-add-read-2026-12-05)).
- **A picked color does not fit the stored index.** A six-digit hex code is a full RGB value, and the customize colors this library reads (`Skintone`, `HairTone`, `Highlights`, `REyeColor`, `LEyeColor`, `LimbalEyes`, `LipsToneFurPattern`, `FacePaintColor`) are one byte each. How the game will store the value is unknown, and so is whether any limit by clan remains.
- **`ORIGIN` implies that an existing color carries over.** Whether a character's current palette choice becomes a stored RGB value, and what an index in an older file means afterwards, is unknown.

### What the broadcast's captions add (read 2026-12-05)

On 2026-12-05 the maintainer supplied a caption file for the same broadcast, Letter from the Producer LIVE Part 94. It is machine speech recognition of the Japanese audio with the interpreter's English run into it, so words are misrecognized and some passages cannot be read. It is not the written notes that step 1 below asks for, and it is not committed. The file was read in full, each statement was re-checked against the captions, and the result was compared with the fields this library reads. XIV Dye Tools keeps the full record, with a caption timestamp and a confidence for each statement, in `docs/research/2026-12-04-evercold-color-picker/2026-12-05-broadcast-captions.md` in its repository.

Like the frame, this is the developer's statement about the game's interface. The captions say nothing on how a value is stored, and nothing in this subsection is verified support. They call the release 8.0 and give no release date for it. The name "Evercold" is captioned once, misrecognized as エヴーコールド (240:28), for a 7-inch single from the merchandise segment (223:39 to 223:46); エバーコール at 55:43, during a hair demonstration, may be the name too. Nothing in the captions says that Evercold is 8.0. That link, and the date 2027-02-23, are XIV Dye Tools' record.

What was said about each creator step, beside what this library reads today:

| Creator step | What the captions say | Nearest in this library today |
| --- | --- | --- |
| Skin color | A free picker, and the earlier palette mode stays. The palette, the skin palette by context, looks different but its contents are unchanged: its old display did not show the correct colors and was re-matched. | `Skintone`, `SkinColor`, slot `skin` |
| Hair color | The picker and the palette mode both. For Hrothgar, read through heavy garbling, the fur color "finally" supports the picker. | `HairTone`, `HairColor`, slot `hair` |
| Hair highlights | Adjusted finely in demonstrations. Picker or palette is never stated. | `Highlights`, `HairHighlight`, `EnableHighlights`, slot `highlights` |
| Eye color | The picker. It shows a color code that can be copied and pasted; the code's format is not given. The two eyes can differ. | `REyeColor`, `LEyeColor`, `LeftEyeColor`, `RightEyeColor`, slots `leftEye` and `rightEye` |
| Eyes | New: a pupil size with a limit that depends on race, and one strength for the eye highlight that applies to both eyes. | `Eyes`, whose high bit (0x80) Ktisis and Brio read as a small-iris switch, as Anamnesis does for values above 128 (the library reads the raw byte and masks nothing) |
| Eyelash color | New, and not on the picker: the color is chosen from a set. While a "same as hair color" switch is on, the choice has no effect. | none |
| Eyebrow color | A color whose name is cut off in the captions is said to come "from the palette too". That it means eyebrow color is likely, not certain. The frame's step list has an eyebrow color step either way. | none; `Eyebrows` is a shape |
| Lip color | The picker. New beside it: a color intensity, a gloss from matte to shiny, and a lip line that changes the edge of the lip color very slightly. | `LipsToneFurPattern`, `MouthColor`, the lip bit of `Mouth`, slot `lip` |
| Face paint 1 to 3 | Three can be worn at once, each with its own pattern and color and apparently its own intensity. Picker or palette is not stated. In 8.0, makeup options sit inside the face paint items. A category of its own is hoped for later, "not 8.1, somewhat further ahead" in the speaker's guess, and whether it belongs to the creator is undecided. | `FacePaint` with its mirror bit, `FacePaintColor`, slot `facePaint` |
| Ear ornament color | Can be chosen for a race captioned 見手 (almost certainly Miqo'te) and for Elezen. "Each race" gets what is captioned カラータイ, probably color support, on small details like it. Picker or palette is not stated. | Possibly `LimbalEyes`, slot `limbal`: XIV Dye Tools' glossary records today's tattoo-color palette as the Ear Clasp Color of Wildwood Elezen and female Keepers of the Moon. Whether this is that feature is not established. |
| Tattoo color, limbal ring | Not stated. | `LimbalEyes`, `LimbalRingColor`, slot `limbal` |

Other statements that bear on this library:

- **The picker has limits.** Very bright whites and extreme blacks are restricted for shader reasons. No threshold is given.
- **The picker lifts the limit by race.** Colors that could not be made "for each race and so on" can now be made. Whether the palette mode is still per clan and gender is not stated.
- **A benchmark comes first.** A benchmark that contains the 8.0 creator is released on 2026-12-07 at 17:00 JST, and part of its character creation has known bugs. A player on PC can save their current character-creation data and load it into the benchmark. The format of that data is not stated, and whether it has anything in common with a `.chara` file is unknown. Nothing here says a `.chara` file loads in the benchmark, or that this library can read what the benchmark saves.
- **Gear in 8.0 gets per-part options** in the same menu as the visor toggle: an option hides a part or changes its shape or size. Where an option's state is stored is not stated. From each equipment record this library reads a model and two dyes and nothing else.
- **Patch 8.1 adds contact lenses** in a slot of their own, "separate from face accessories" (nearest today: `Glasses`), **and switches for some racial features,** with Au Ra horns chosen independently of the face (nearest today: `FacialFeatures` and `Head`).
- **Not stated:** any new race, clan or gender, and any change to dyes or dye channels. Weapons are not mentioned; the shield that one gear option hides (194:03) is part of that piece.

What this changes in the section:

- **The scope is wider than eyes, hair and skin.** Lip color is on the picker, and the picker is said to be in "various places". The fixtures the requirement asks for should cover every step a producer turns out to write as a free color, not only those three.
- **Palettes are not only a legacy concern.** The requirement's first bullet stands as written. The palette mode stays in the creator for skin and hair, and eyelash color is chosen from a set. None of that says whether an export will store an index.
- **A question about the bundled palettes.** The creator and shader tables come from a 7.57 `human.cmp`. The captions say the 8.0 creator re-matched how a palette is displayed, by context the skin palette. Whether the bundled creator table matches what the 8.0 creator shows in palette mode is open, and it bears on the swatch expectations among the [pending gates](#pending-compatibility-gates). It can be checked by hand in the benchmark. Because that build has known bugs, a mismatch seen there is not by itself evidence about the release.
- **More color-bearing steps than slots.** Eyelash color and the colors of face paints 2 and 3 have no `AppearanceSlot`. Ear ornament color has none of its own, unless it is today's ear clasp color in `LimbalEyes`. Whether any of them becomes a stored field is unknown.

### TODO: watch the producers, then update the library

None of this can be built before the producers ship builds for Evercold, which XIV Dye Tools records as releasing on 2027-02-23. The reading in step 1 can start sooner. The work, in order:

1. **Read the broadcast's notes when they are out.** This section rests on one frame and, since 2026-12-05, on machine captions of the broadcast ([above](#what-the-broadcasts-captions-add-read-2026-12-05)). On 2026-12-04 no written notes for the broadcast could be found: no official digest on the Lodestone or the official forum, and no community summary. The captions do not replace them. When the notes are published, check the captions' statements against them. From 2026-12-07, read the notice that comes with the benchmark for its known character-creation bugs. Then, and again when the Evercold patch notes are out, look for anything on:
   - which creator steps take a free color, whether any limit by clan remains, and when the change ships;
   - how an existing character's colors carry over, and whether saved appearance data from before the change still loads;
   - new clans, genders, faces or customize options, which would add values this library has to recognize;
   - equipment slots, dye channels, facewear and weapons, which this library also reads.

   Add what the notes establish to this section, dated. It is the developer's statement about the game: it says what to expect from the producers and does not replace steps 2 to 4. XIV Dye Tools carries the same reminder in its note (step 6).
2. **Watch all three producers.** From the Evercold release on, check each new Anamnesis, Ktisis and Brio release, and any prerelease or branch that adds Evercold support, by running the refresh in [AGENTS.md](../AGENTS.md#refresh-producer-compatibility-before-significant-changes). Record each producer separately: they may change at different times and in different ways, and one may keep writing the old shape after another has moved.
3. **Read the files that give a customize color its meaning, not only the serializers.** These are already pinned in [the manifest](../fixtures/manifest.json):

   | Producer | Serializer | Where a customize color is defined or edited |
   | --- | --- | --- |
   | Anamnesis | `Anamnesis/Files/CharacterFile.cs` | `Anamnesis/Memory/ActorCustomizeMemory.cs`, `Anamnesis/Memory/ExtendedAppearanceMemory.cs`, and the vector and color converters under `Anamnesis/Serialization/Converters/` |
   | Ktisis | `Ktisis/Data/Files/CharaFile.cs` | `Ktisis/Structs/Characters/CustomizeContainer.cs`, `Ktisis/Editor/Characters/EntityCharaConverter.cs`, `Ktisis/Interface/Components/Chara/CustomizeEditorTab.cs` |
   | Brio | `Brio/Files/AnamnesisCharaFile.cs` | `Brio/Game/Actor/Appearance/ActorCustomize.cs`, `Brio/Game/Actor/Appearance/ActorEnums.cs`, `Brio/Game/Actor/Interop/BrioHuman.cs`, `Brio/Files/Converters/VectorConverters.cs` |

   A producer may add new files for the new colors. Pin any file a conclusion rests on.
4. **Establish for each producer, from source first and then from real exports:**
   - the field names for a free color, and for the steps that are new;
   - whether the one-byte indices are still written, and what they hold once a free color is set;
   - the encoding (a hex string, three bytes, or floats), the component range and color space, and whether there is an alpha component. Appearance resolution converts today's extended vectors with a gamma of 2, which may not hold for a new field;
   - which value wins when a file holds both an index and a direct color;
   - whether the lip-color bit of `Mouth` and the mirror bit of `FacePaint` survive;
   - any version marker that tells an Evercold file from an older one;
   - whether a limit by clan or gender still applies to any color;
   - what each step the captions name stores, if anything (added 2026-12-05; these are questions, not predictions): eyelash color and its same-as-hair switch; eyebrow color; the color and intensity of each of three face paints, and whether `FacePaint` and `FacePaintColor` keep their meaning for the first; lip intensity (whether it is the alpha of `MouthColor` or a new field), lip gloss and the lip line; pupil size and the eye-highlight strength, and whether the small-iris switch that Anamnesis, Ktisis and Brio read in the high bit of `Eyes` survives or is replaced by the pupil size; ear ornament color, and whether it is the ear clasp color that `LimbalEyes` holds today; and Hrothgar fur color, with whether the fur-pattern reading of `LipsToneFurPattern` changes;
   - whether a value outside the creator's restricted range (very bright whites, extreme blacks) can be written;
   - whether the state of a per-part gear option is written to a file at all;
   - from patch 8.1: where a contact lens is stored and whether `Glasses` keeps its meaning, and where the racial feature switches and Au Ra horns are stored and whether `FacialFeatures` or `Head` change meaning.
5. **Then change the library in one piece,** as the last rule in AGENTS.md requires. The code that assumes a one-byte index, a fixed set of slots or a palette chosen by clan and gender is: `BYTE_FIELDS` and `COLOR_FIELDS` (`field-spec.ts`); `CharaInspection.appearance` (`types.ts`); `AppearanceSlot`, `AppearanceSlotInspection` and the required `AppearanceOptions.palettes` (`appearance/types.ts`); the slot definitions, index ranges, grid address and the tribe-and-gender check for skin and hair (`appearance/resolve.ts`); and the palette lengths (`palettes/layout.ts`). Several of these are public types, and a consumer that matches on them exhaustively breaks when they widen, so decide the package version and the appearance policy version together with the change.
6. **Coordinate with XIV Dye Tools.** It pins this package to an exact version and maps the eight slots in a fixed order. Its side of the change is recorded in the note `docs/research/2026-12-04-evercold-color-picker/README.md` in its repository, and its reading of the broadcast's captions in `2026-12-05-broadcast-captions.md` beside that note. The captions name color-bearing steps beyond the eight slots, so a slot added here reaches its fixed list as well.
