# Test Coverage Analysis — LayoutTracker

## Current State

**The project has zero automated tests.** There is no test target in the Xcode project, no testing framework linked, and no test files anywhere in the repository. This analysis identifies the areas where tests would provide the most value, ordered by priority.

---

## Priority 1 — Critical Logic (High Impact, High Risk)

### 1. `AMAppInfo` equality and hashing (`AMAppInfo.m:103-133`)

The `isEqual:` / `isEqualToAppInfo:` / `hash` implementation is **the most important code to test** because `AMAppInfo` is used as a dictionary key in `_applicationInputSourceMap`. A broken equality contract will silently corrupt the entire app-to-layout mapping.

**Current bugs found:**
- **Constant hash value** (`AMAppInfo.m:130-133`): `hash` returns the same value for every instance (`(NSUInteger)(void *)[AMAppInfo class]`). This means all `AMAppInfo` keys hash-collide, degrading `NSDictionary` from O(1) to O(n) lookups. While functionally correct, it is a performance bug and should be fixed.
- **No nil-safety in `isEqualToAppInfo:`** (`AMAppInfo.m:117-128`): If either `localizedName` or `path` is nil, calling `isEqualToString:` on nil returns NO silently, but calling it *with* a nil argument crashes. Two `AMAppInfo` objects with nil paths would not be considered equal even though they should be.

**Recommended tests:**
- Two objects with same path and name are equal
- Two objects with different paths are not equal
- Two objects with different names are not equal
- Identity equality (`a == a`)
- Equality with nil and non-AMAppInfo objects
- Hash consistency: equal objects produce equal hashes
- Hash distribution: unequal objects ideally produce different hashes (currently fails)
- Nil path or nil localizedName edge cases

### 2. `AMAppDelegate` layout persistence round-trip (`AMAppDelegate.m:165-190`)

`saveLayout` / `loadLayout` serialize the entire app-to-layout mapping through `NSKeyedArchiver`. If serialization breaks, all user preferences are lost.

**Recommended tests:**
- Round-trip: save a known mapping, load it back, verify identical contents
- Load with no saved data (first launch) — should produce empty dictionary
- Load with corrupted/invalid data — should not crash
- Save with empty dictionary — should succeed
- Save with many entries — verify no truncation

### 3. `AMAppDelegate.activeAppDidChange:` notification handler (`AMAppDelegate.m:123-146`)

This is the core feature — switching input sources when the active app changes. It has multiple branches:

**Recommended tests:**
- When disabled (`_disabled == YES`), no input source change occurs
- When app has a stored mapping, the correct input source is selected
- When app has no stored mapping, the default input source is used
- When `initWithInputSourceID:` returns nil (unknown layout), behavior is graceful (currently it would call `inputSourceRef` on nil, returning NULL, then pass NULL to `TISSelectInputSource` — undefined behavior)

### 4. `AMAppDelegate.systemSelectedInputSourceDidChange:` (`AMAppDelegate.m:148-158`)

When the user manually switches keyboard layout, the mapping is updated.

**Recommended tests:**
- When disabled, no mapping update occurs
- When enabled, mapping is updated for the current active app
- `saveLayout` is called after the update
- `sourceID` returning nil doesn't corrupt the dictionary

---

## Priority 2 — Model Layer (Medium Impact, Easy to Test)

### 5. `AMAppInfo` NSCoding conformance (`AMAppInfo.m:64-87`)

Serialization is used by `saveLayout`/`loadLayout` to persist mappings.

**Recommended tests:**
- Encode then decode preserves `path`, `localizedName`, `bundleIdentifier`
- Icon is reconstructed from path on decode (not serialized directly)
- Decoding with missing keys doesn't crash
- `copyWithZone:` returns the same instance (current implementation is `[self retain]`)

### 6. `AMInputSource` initialization and property access (`AMInputSource.m:24-58`)

**Recommended tests:**
- `initWithInputSourceID:` with a valid ID returns a non-nil object
- `initWithInputSourceID:` with an invalid/unknown ID returns nil
- `sourceID` returns nil when `_ref` is NULL
- `localizedName` lazy initialization returns consistent results across calls
- `icon` lazy initialization returns a 16x16 image
- Memory: `dealloc` calls `CFRelease` on `_ref` (test that no over-release occurs)

### 7. `AMInputSource` cache behavior (`AMInputSource.m:122-161`)

The static `NSCache` in `inputSourceWithID:` is shared across all instances and never invalidated.

**Recommended tests:**
- First call populates cache from TIS API
- Second call with same ID returns cached result
- Cache miss for a new ID triggers a fresh TIS lookup
- Thread safety: concurrent calls to `inputSourceWithID:` don't crash (dispatch_once protects cache init, but not cache reads/writes — `NSCache` is thread-safe, so this should be fine)

---

## Priority 3 — Edge Cases and Robustness (Lower Impact, Prevents Crashes)

### 8. `AMAppInfo.init` with no active application (`AMAppInfo.m:37-51`)

If no running application is active (e.g., during logout), `indexOfObjectPassingTest:` returns `NSNotFound`, and `[runningApps objectAtIndex:NSNotFound]` throws an `NSRangeException`.

**Recommended tests:**
- Verify behavior when no app is active (should return nil or handle gracefully, not crash)

### 9. `AMInputSource.sourceID` memory safety (`AMInputSource.m:97-105`)

The `sourceID` getter returns a `CFStringRef` cast to `NSString*` without retaining it. This is a toll-free bridge but the caller has no ownership — the string could be deallocated if `_ref` is released.

**Recommended tests:**
- `sourceID` returns a valid string for a valid input source
- The returned string remains valid after being stored (retain/copy behavior)

### 10. `AMPreferencesController` table data source (`AMPreferencesController.m:65-99`)

Dictionary key ordering via `allKeys` is non-deterministic. The table view may show rows in different orders across launches.

**Recommended tests:**
- `numberOfRowsInTableView:` returns 0 when map is nil
- `numberOfRowsInTableView:` returns correct count
- `objectValueForTableColumn:row:` returns attributed strings with icons
- Invalid row index doesn't crash
- `initWithInputSourceID:` returning nil in the Layout column doesn't crash (currently calls `fillCell:nil` which calls `[nil icon]` returning nil, then `setImage:nil` — probably safe but untested)

### 11. `AMPreferencesController` view switching (`AMPreferencesController.m:133-161`)

**Recommended tests:**
- Switching from General (tag 0) to About (tag 1) works
- Switching to an invalid tag defaults to General view
- `calculateNewFrame:` keeps the window's top-left corner anchored
- Window animation completes without error

### 12. `LaunchAtLoginController` (`LaunchAtLoginController.m:46-123`)

**Recommended tests:**
- `init` creates a valid `LSSharedFileListRef`
- `findItemWithURL:inFileList:` returns NULL for NULL inputs
- `setLaunchAtLogin:YES` adds the app to login items
- `setLaunchAtLogin:NO` removes the app from login items
- `launchAtLogin` returns correct state after set
- KVO notifications fire on external changes (via `sharedFileListDidChange`)

### 13. `AboutView` RTF loading (`AboutView.m:13-24`)

**Recommended tests:**
- When Credits.rtf exists, text view is populated
- When Credits.rtf is missing, text view remains empty (no crash)

---

## Recommended Testing Infrastructure

### Test target setup
1. Add an XCTest target (`LayoutTrackerTests`) to the Xcode project
2. Link against the same frameworks (Cocoa, Carbon)
3. Include source files under test in the test target's compile sources

### Testing strategy by layer

| Layer | Approach | Framework |
|-------|----------|-----------|
| Models (`AMAppInfo`, `AMInputSource`) | Pure unit tests | XCTest |
| Persistence (`saveLayout`/`loadLayout`) | Unit tests with mock `NSUserDefaults` | XCTest + protocol-based mocking |
| Notification handling (`activeAppDidChange:` etc.) | Integration tests posting notifications | XCTest |
| TIS API interactions | Tests with protocol wrapper around TIS calls | XCTest + dependency injection |
| UI (`AMPreferencesController`, `AboutView`) | Minimal smoke tests | XCTest |
| Login items (`LaunchAtLoginController`) | Integration tests (requires system access) | XCTest |

### Suggested first tests to write (quick wins)
1. **`AMAppInfo` equality** — pure logic, no system dependencies, catches a real bug
2. **`AMAppInfo` NSCoding round-trip** — pure logic, validates persistence foundation
3. **`AMAppDelegate` save/load round-trip** — validates data isn't silently lost
4. **`AMInputSource` init with nil/invalid ID** — validates graceful failure

### Refactoring needed for testability
The current code tightly couples to system APIs (`TISSelectInputSource`, `NSWorkspace`, `LSSharedFileList`). To unit-test the logic in isolation:
- Introduce a protocol (e.g., `AMInputSourceProvider`) wrapping TIS calls, allowing test doubles
- Inject `NSUserDefaults` instead of using `[NSUserDefaults standardUserDefaults]` directly
- Inject `NSWorkspace` to control which apps appear "running" in tests

---

## Summary

| Priority | Area | # of Test Cases | Effort |
|----------|------|-----------------|--------|
| P1 | AMAppInfo equality/hash | ~8 | Low |
| P1 | Layout persistence round-trip | ~5 | Low |
| P1 | Active app change handler | ~4 | Medium |
| P1 | Input source change handler | ~4 | Medium |
| P2 | AMAppInfo NSCoding | ~4 | Low |
| P2 | AMInputSource init/properties | ~6 | Medium |
| P2 | AMInputSource caching | ~4 | Medium |
| P3 | AMAppInfo init edge case | ~1 | Low |
| P3 | sourceID memory safety | ~2 | Low |
| P3 | Preferences table data source | ~5 | Medium |
| P3 | Preferences view switching | ~4 | Medium |
| P3 | LaunchAtLoginController | ~6 | High |
| P3 | AboutView RTF loading | ~2 | Low |
| **Total** | | **~55** | |

The highest-value first step is adding the XCTest target and writing tests for `AMAppInfo` equality — it's pure logic, has zero system dependencies, and validates correctness of a contract the entire app relies on.
