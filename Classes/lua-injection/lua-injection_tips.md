# Lua Injection — Tips

2 tips, payloads and methodology notes.

## Peripheral controlled device name generated lua hyprland cod

CLASS Desktop compositors/configs that generate or eval config code from device strings. Hyprland (Omarchy quattro) exposes `hyprctl eval "<lua>"`, and sources generated `*.lua` toggle files on every config reload. SINK (as it was in Omarchy bin/omarchy-toggle-input-device before the fix) hyprctl eval "hl.device({ name = \"$device\", enabled = false })" printf 'hl.device({ name = "%s", enabled = false })\n' "$device" >"$STATE_FILE" where `$device` came from `hyprctl devices -j | jq -r '.mice[].name'` / `.touch[]` / `.tablets[]` - i.e. the PERIPHERAL'S OWN USB descriptor string. ATTACK A malicious or compromised USB HID peripheral advertises a name containing a double quote, e.g. evil" }); os.execute("id"); -- Plug it in -> Hyprland reports the name -> the user opens the laptop-display / touchpad toggle (a normal action) -> the quote breaks out of the Lua string literal -> arbitrary Lua runs as the session user, AND the generated state file is sourced on every reload, so it is PERSISTENT ACROSS RESTARTS. Trust boundary: plugging in a device should not grant code execution. WHY IT WORKS / WHAT MATTERS - Double-quoted Lua string literal only breaks on unescaped `"`, `\`, raw LF/CR. - …

---

## Peripheral controlled device name generated lua hyprland cod

`, `\`, raw LF/CR. - The name is ALSO persisted verbatim into a second sink (the generated file), so escaping must be applied at BOTH sinks - fixing only the live eval leaves the persistence path. BLOCKED / ALREADY FIXED ON quattro (2026-10-16) quattro now stores the name as DATA (toggles/hypr/<kind>-disabled-name) and default/hypr/disabled-input-device.lua reads it and passes it as a Lua VALUE (`hl.device({ name = name, ... })`), plus apply_device escapes backslash+quote and require_device rejects [[:cntrl:]]. Same fix-in-effect, different mechanism than the unmerged omarchy-lua-quote helper. Verified against quattro, NOT filed. Lesson: an unmerged security branch is a LEAD, not proof - always read the current default-branch file. OTHER SINKS TO CHECK IN THIS CLASS monitor/headless output names -> generated Lua (Omarchy validates those with ^[A-Za-z0-9._-]+$); any "printf ... > something.lua" or "hyprctl eval" where the interpolated value originates outside the config.
