---
"@sv443-network/userutils": minor

---

Updated the included library CoreUtils to [v3.10.0](https://github.com/Sv443-Network/CoreUtils/releases/tag/%40sv443-network%2Fcoreutils%403.10.0), which comes with the following changes:
- Minor Changes:
  - Added the option `pedanticDataLoad` to `DataStore` to make the methods `loadData()` and `getData()` throw errors instead of falling back to `defaultData`.
  - Added the new `DatedError` subclass `DataLoadError`, thrown when pedantically loaded `DataStore` instances fail to load data.
- Patch Changes:
  - Fixed `insertValues()` not working with more than 9 values.
  - Fixed `lightenColor()`, `darkenColor()` and `rgbToHex()` not preserving fully transparent alpha channels and misinterpreting decimal values without a `0` prefix.
  - Fixed `digitCount()` returning `-Infinity` when presented with negative values or scientific notation (e.g. `1e-5`)
  - `FileStorageEngine`'s `writeFile()` and `deleteStorage()` will no longer swallow errors.
