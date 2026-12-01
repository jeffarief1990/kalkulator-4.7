# Changelog

## [4.7]
- A line that ends with an operator (e.g. "100+100+") now keeps showing the result of the part before the operator (200); the Total counts it too. Calc.eval itself is unchanged.
- Settings: the numpad color section (group picker, color wheel, brightness, HEX, slots) is now a collapsible dropdown, closed by default.
- Added transparency sliders (0-100%, 100 = fully transparent, default 0) for the number-key background, function-key background, number-key text and function-key text (`leftBgTransp`, `rightBgTransp`, `numKeyTransp`, `funcKeyTransp` in CalcPrefs).
- Enter (and other keys that move the cursor) now re-sends the scroll command shortly after (`SCROLL_RETRY_MS`, 200 ms) so the list scrolls to the new line at once. Tap-to-select behavior is unchanged.
- Added a "thousands separator" switch (`thousandSep`, default off): results and Total show a comma every three digits (10,000); decimal stays a dot; typed text and parsing are unchanged.
- Version, app name, APK and artifact names updated to 4.7.

## [4.6]
- Key colors are now per group instead of per key: one color for all number keys (`numKeyColor`) and one color for all function/operator keys (`funcKeyColor`). The color wheel, brightness, HEX input and the four color slots remain and apply to the selected group. Note text color and note operator color stay separate. Old per-key colors (`keyColor_*`) are no longer read but not deleted. On first read the two new colors copy the current note text / operator colors, so the look does not change after updating.
- The "0" key no longer differs from the other numbers.
- Enter key symbol changed to a bold check mark.
- Added a "Tampilkan Total" switch in Settings (default off). When off, the Total row is hidden and the note area is taller. Stored in CalcPrefs (`showTotal`).
- Replaced the "00" key with a "%" key (function color). The calculator engine already supported percent.
- Note list: all data used to draw rows is now swapped in one step, to avoid half-old/half-new data while tapping or scrolling. Tap behavior is unchanged (tapping a row still moves the cursor to the end of that row).
- Version, app name, APK and artifact names updated to 4.6; the workflow step name no longer contains a version number.

## [4.5]
- Removed the small control row (A-/A+/T-/T+/Tombol/Atur) from the top of the widget, so the note area is taller.
- Added to Settings: note font size slider (8-30sp), one free key-box height slider for all keys (16-120dp), and a show/hide keypad checkbox. Settings is opened by launching the app.
- Key height starts from the previous T level, so the look does not change after updating. Stored in CalcPrefs (`keyHeightDp`); notes and other settings untouched.

## [4.4]
- Keypad key box height is now fixed and controlled only by the T-/T+ buttons; the number and operator font-size sliders no longer enlarge the key boxes.
- Font size shown on the widget is limited so the symbol always fits inside the key box (raise T+ to allow larger symbols). Slider range and saved values are unchanged.
- Key boxes in the same row now share one height.
- Carried over the 4.3 fix: compile error in SettingsActivity (transparency SeekBar context).

## [4.3]
- Added independent keypad font-size sliders for numeric keys and operator/function keys (12sp–200sp).
- Added an HSV color wheel with a separate brightness control and HEX input validation (#RRGGBB / #AARRGGBB).
- Added per-key text colors for every keypad key, plus four reusable color slots (tap to apply, long-press to save).
- Moved display preferences to SharedPreferences `CalcPrefs`; existing display preferences are migrated from `catatan_prefs` on first launch. Note content remains in `catatan_prefs`.
- Preserved the existing calculator, note editor, widget layout, and prior display settings.
- Fixed compile error in SettingsActivity (transparency SeekBar used `this` of SeekBar instead of the Activity context).

## [4.2]
- Updated keypad layout grid to 5 columns x 4 rows matching visual specification:
  - Row 1: 7 | 8 | 9 | Backspace | Enter
  - Row 2: 4 | 5 | 6 | * | /
  - Row 3: 1 | 2 | 3 | + | -
  - Row 4: 0 | 00 | . | Left Arrow | Right Arrow
- Added dynamic background color settings in SettingsActivity:
  - Keypad Left Color (Numbers)
  - Keypad Right Color (Operators/Controls)
- Fully backward compatible with Calc engine, line cache, and GitHub Actions build workflow.
