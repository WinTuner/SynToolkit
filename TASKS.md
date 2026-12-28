# TASKS

## T1. December 2026 feature-flag tweaks (ViVeTool-style toggles)

Status: ready for implementation
Spec author: Claude (lead). Implementer: opencode. Reviewer: Claude reviews the diff before any PR.

### Goal

Add five toggles that turn on Windows 11 features hidden behind feature IDs, the same way
`vivetool /enable` does, without shipping ViVeTool.exe:

| Key | Feature | Feature IDs (User priority) | Section |
|---|---|---|---|
| `WinUiSearch` | Redesigned WinUI Windows Search (Win + S) | 58381341 | `TweaksInterfaceSubMenu` |
| `ModernRunDialog` | Modern WinUI Run dialog (Win + R) | 58381341, 58527096, 57156807, 57259990 + Settings toggle value | `TweaksInterfaceSubMenu` |
| `PointerIndicator` | Pointer Indicator (find-my-cursor) | 27829265, 61457898 | `TweaksInterfaceSubMenu` |
| `XboxModeQuickSettings` | Quick Settings in Xbox mode Task View | 59956305 | `TweaksPerformanceSubMenu`, Games icon |
| `LowLatencyProfile` | Low Latency Profile (short CPU boost for shell UI) | 58989092 | `TweaksPerformanceSubMenu` |

Out of scope: the NIC tuner work in the tweaks tab (Kwantek owns it, do not touch those files),
any ViVeTool GUI, any "feature bundle" ID such as 61161304.

### Where the IDs come from (checked 2026-12-28)

- **58381341 (Search):** thewincentral.com (Dec 2026), windowslatest.com (Dec 14 2026), pureinfotech.com. Needs the
  December 2026 cumulative update: build **26200.10248** (25H2) or **26300.10248** (26H2) or later per Windows Latest.
  Fallback sets differ between sources (61161304, or 59210771/59210767/57259990), so we do **not** ship a fallback.
- **58381341, 58527096, 57156807, 57259990 (Run):** thewincentral.com, pureinfotech.com, windowslatest.com all agree.
  After the IDs, Windows also needs the **Settings > System > Advanced > Run dialog** toggle. One source
  (thewindowsclub.com) maps it to `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\TaskbarDeveloperSettings`
  value `Run` (DWORD 1 on / 0 off). That mapping is single-source, so step V0 below confirms it before coding.
- **27829265 (+ 61457898) (Pointer Indicator):** thewincentral.com gives 27829265 alone for the December update.
  pureinfotech.com lists 27829265 for the December update and 27829265 + 61457898 for the modernized indicator with
  "Keep indicator visible until dismissed". We ship both IDs. Settings live under Accessibility > Mouse pointer and touch.
- **59956305 (Xbox mode Quick Settings):** thewincentral.com and pureinfotech.com ("Xbox mode Task View Quick Settings UI",
  December update GA). **Caution:** pureinfotech also lists the same ID as "new Quick Settings flyout" on 26H2 Insider
  builds, so on those builds it may change the normal desktop Quick Settings too. The description string says so.
  Only meaningful on devices that have Xbox mode (full screen experience).
- **58989092 (Low Latency Profile):** neowin.net, guru3d.com, pureinfotech.com, allthings.how. Shipped in the June 2026
  update: build **26100.8655** (24H2) or **26200.8655** (25H2) or later (guru3d). pureinfotech lists a 4-ID set
  (58989092, 60716524, 48433719, 61391826) and a newer single ID 62816659 (Nov 2026). Ship 58989092 alone; step V5
  decides whether more IDs are needed. Microsoft is rolling it out gradually, so on many PCs it is already on with no
  override; our toggle means "forced on by SynToolkit".
- Note: sites disagree on the December KB number (KB5135566 vs KB5132057). Gate on build + UBR only, never on a KB.

### Design

ViVe (thebookisclosed/ViVe) is GPL-3.0 and SynToolkit is GPL-3.0 (`LICENSE`), so porting a small part of it is allowed.
Keep ViVe's copyright header on ported code and add a ViVe section to `THIRD-PARTY-NOTICES.md`.

What ViVeTool does for `/enable` (ViVe `FeatureManager.cs`), which we copy:

1. **Runtime store:** `ntdll!RtlSetFeatureConfigurations(ref ulong changeStamp, RTL_FEATURE_CONFIGURATION_TYPE.Runtime (1), updates[], count)`
   with one `RTL_FEATURE_CONFIGURATION_UPDATE` per ID: Priority = User (8), EnabledState = Enabled (2),
   EnabledStateOptions = None (0), Operation = FeatureState (1). Reset uses Operation = ResetState (4).
2. **Boot store (survives restart):** registry key
   `HKLM\SYSTEM\CurrentControlSet\Control\FeatureManagement\Overrides\8\{ObfuscateFeatureId(id)}`
   with DWORD `EnabledState` = 2 and DWORD `EnabledStateOptions` = 0. Reset deletes that key.
   `ObfuscateFeatureId(id) = RotateRight32(SwapBytes(id ^ 0x74161A4E) ^ 0x8FB23D4F, -1) ^ 0x833EA8FF`
   (port `ObfuscationHelpers.cs` as is; note C# masks the shift count, so `-1` is a rotate-left by 1).

**Important:** do the boot-store writes through `RegistryHelper.SetValue` / `RegistryHelper.DeleteKey`
(`SynToolkit/Utils/RegistryHelper.cs`), not `Registry.LocalMachine`, so `TweakJournalCapture` records them and
Tweak History undo works. The runtime call is not journaled; that is fine because the boot store wins after restart.

#### New files

1. `SynToolkit/Services/FeatureFlags/FeatureFlagNative.cs`
   - Ported from ViVe `NativeStructs.cs` / `NativeEnums.cs` / the ntdll P/Invoke: only
     `RTL_FEATURE_CONFIGURATION`, `RTL_FEATURE_CONFIGURATION_UPDATE`, the enums it needs,
     `RtlQueryFeatureConfiguration`, `RtlSetFeatureConfigurations`. Keep the exact struct layout from ViVe.
2. `SynToolkit/Services/FeatureFlags/FeatureIdObfuscation.cs` — ported `ObfuscateFeatureId` / `DeobfuscateFeatureId`.
3. `SynToolkit/Services/FeatureFlags/FeatureStore.cs` (static or injected, your choice; match neighbours)
   - `const string BootOverridesRoot = @"HKLM\SYSTEM\CurrentControlSet\Control\FeatureManagement\Overrides\8"`
     but take the root as a constructor/method parameter so tests can point it at
     `HKCU\Software\SynToolkitTests\{guid}`.
   - `void Enable(IReadOnlyList<uint> ids)`: runtime set (log the NTSTATUS, do not throw if only the runtime call
     fails), then boot store writes. Throw if any boot-store write fails.
   - `void Reset(IReadOnlyList<uint> ids)`: runtime reset + `RegistryHelper.DeleteKey` per ID.
   - `bool HasEnabledBootOverride(uint id)`: key exists and `EnabledState` == 2.
   - `FeatureState GetRuntimeState(uint id)` (Default / Disabled / Enabled / Unknown) via `RtlQueryFeatureConfiguration`,
     used only for logging and the status line.
4. `SynToolkit/Services/FeatureFlags/FeatureFlagOwnership.cs`
   - Shared IDs: 58381341 is used by both `WinUiSearch` and `ModernRunDialog`. Track owners in
     `HKLM\SOFTWARE\SynToolkit\Services\FeatureFlags\{id}` as REG_MULTI_SZ `Owners` (tweak keys), written with
     `RegistryHelper` so it is journaled.
   - `Acquire(string tweakKey, ids)` adds the owner; `Release(string tweakKey, ids)` removes it and returns the IDs whose
     owner list is now empty. Only those IDs get `FeatureStore.Reset`. Delete the owner key when empty.
   - Pure function `ComputeIdsToReset(currentOwners, tweakKey, ids)` so it is unit-testable.
5. `SynToolkit/Services/FeatureFlags/FeatureFlagRequirement.cs`
   - `record FeatureFlagRequirement(IReadOnlyList<(int Build, int MinUbr)> Builds, int AnyUbrFromBuild)`
     with `bool IsMet(int build, int ubr)`: met if `build >= AnyUbrFromBuild`, or `build` matches an entry and
     `ubr >= MinUbr`. Uses `WindowsVersionService.Build` / `.Ubr` (`SynToolkit/Services/WindowsVersionService.cs`).
   - `string Describe()` for the message, e.g. "Needs Windows 11 build 26200.10248 or 26300.10248 or later".
6. `SynToolkit/Services/ConfigurationServices/FeatureFlagConfigurationServiceBase.cs` : `IConfigurationService`
   - Abstract: `string TweakKey`, `IReadOnlyList<uint> FeatureIds`, `FeatureFlagRequirement Requirement`.
   - Virtual hooks `OnEnabled()` / `OnDisabled()` (no-op by default) for extra registry values.
   - Constructor takes the keyed `ConfigurationStore` like `SnapLayoutsConfigurationService`.
   - `IsEnabled()`: if `!Requirement.IsMet(...)` throw `PlatformNotSupportedException(Requirement.Describe())`.
     The existing probe path (`ConfigurationItemViewModel.ApplyProbeFailure`) then disables the card and shows
     "Unavailable: Needs ...". Otherwise return true only if `HasEnabledBootOverride` is true for **every** ID
     and `HKLM\SOFTWARE\SynToolkit\Services\{TweakKey}\state` == 1.
   - `Enable()`: requirement check (throw the same exception), set `state` = 1, `Ownership.Acquire`,
     `FeatureStore.Enable(FeatureIds)`, `OnEnabled()`, update the store's `CurrentSetting`,
     then `App.ContentDialogCaller("restart")` (same pattern as `DynamicTickConfigurationService`).
   - `Disable()`: set `state` = 0, `Ownership.Release` → `FeatureStore.Reset(idsToReset)`, `OnDisabled()`,
     update `CurrentSetting`, restart dialog.
   - Reset means "back to Microsoft's default", never an explicit Disabled override.
7. Five services in `SynToolkit/Services/ConfigurationServices/`:
   - `WinUiSearchConfigurationService` — IDs `[58381341]`; requirement `{(26200, 10248), (26300, 10248)}`, any UBR from 26301.
   - `ModernRunDialogConfigurationService` — IDs `[58381341, 58527096, 57156807, 57259990]`; same requirement as Search.
     `OnEnabled`: `RegistryHelper.SetValue(@"HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced\TaskbarDeveloperSettings", "Run", 1, DWord)`.
     `OnDisabled`: `RegistryHelper.DeleteValue(same key, "Run")`. `IsEnabled` additionally requires `Run` == 1.
     If V0 shows a different key/value, use what V0 found and note it in the PR.
   - `PointerIndicatorConfigurationService` — IDs `[27829265, 61457898]`; same requirement as Search.
   - `XboxModeQuickSettingsConfigurationService` — IDs `[59956305]`; same requirement as Search.
   - `LowLatencyProfileConfigurationService` — IDs `[58989092]`; requirement `{(26100, 8655), (26200, 8655)}`, any UBR from 26300.

#### Wiring (follow `SnapLayout` exactly)

- `SynToolkit/HostBuilder/AddStoresHostBuilderExtensions.cs`: `services.AddKeyedSingleton<ConfigurationStore>("<Key>")` ×5.
- `SynToolkit/HostBuilder/AddServicesHostBuilderExtensions.cs`: `services.AddKeyedTransient<IConfigurationService, <Service>>("<Key>")` ×5.
- `SynToolkit/HostBuilder/AddViewModelsHostBuilderExtensions.cs`, `configurationDictionary` in
  `AddConfigurationItemViewModels`: add the five entries **in one block at the end** of the dictionary (after
  `AmdCrashDefender`) to keep merges with other open branches simple:
  - `["WinUiSearch"] = new(App.GetValueFromItemList("WinUiSearch"), "WinUiSearch", ConfigurationType.TweaksInterfaceSubMenu)`
  - `["ModernRunDialog"] = ... ConfigurationType.TweaksInterfaceSubMenu`
  - `["PointerIndicator"] = ... ConfigurationType.TweaksInterfaceSubMenu`
  - `["XboxModeQuickSettings"] = ... ConfigurationType.TweaksPerformanceSubMenu, "ms-appx:///assets/Icons/Games.png"`
  - `["LowLatencyProfile"] = ... ConfigurationType.TweaksPerformanceSubMenu`
- Do not touch `NavigationNewBadgeService`; it tracks tabs, not single tweaks.

#### Strings

Add `<Key>` and `<Key>Description` to `SynToolkit/lang/en_us.json` **and** `SynToolkit/lang/th_th.json`
(`ThaiStringsTests.MatchEnglish` fails otherwise). Other languages fall back to English through
`App.GetValueFromItemList`; leave them alone.

| Key | en_us | th_th |
|---|---|---|
| `WinUiSearch` | New Windows Search | Windows Search แบบใหม่ |
| `WinUiSearchDescription` | Turns on the redesigned WinUI Search from the December 2026 update. Restart required. | เปิด Search แบบ WinUI ที่ออกแบบใหม่จากอัปเดตเดือนธันวาคม 2026 ต้องรีสตาร์ต |
| `ModernRunDialog` | Modern Run dialog | กล่อง Run แบบใหม่ |
| `ModernRunDialogDescription` | Replaces the classic Win + R box with the new WinUI Run dialog. Restart required. | เปลี่ยนกล่อง Win + R แบบเดิมเป็น Run แบบ WinUI ใหม่ ต้องรีสตาร์ต |
| `PointerIndicator` | Pointer Indicator | ตัวชี้ตำแหน่งเมาส์ |
| `PointerIndicatorDescription` | Adds the new Pointer Indicator that shows where the mouse is. Set it up in Accessibility > Mouse pointer and touch. Restart required. | เพิ่ม Pointer Indicator ที่ช่วยบอกตำแหน่งเมาส์ ตั้งค่าได้ที่ Accessibility > Mouse pointer and touch ต้องรีสตาร์ต |
| `XboxModeQuickSettings` | Xbox mode Quick Settings | Quick Settings ใน Xbox mode |
| `XboxModeQuickSettingsDescription` | Adds Quick Settings to Xbox mode Task View. On some Insider builds it also changes the desktop Quick Settings. Restart required. | เพิ่ม Quick Settings ใน Task View ของ Xbox mode ใน Insider บางบิลด์จะเปลี่ยน Quick Settings ปกติด้วย ต้องรีสตาร์ต |
| `LowLatencyProfile` | Force Low Latency Profile | บังคับเปิด Low Latency Profile |
| `LowLatencyProfileDescription` | Forces on the short CPU boost Windows uses when opening Start, Search and other shell UI. Restart required. | บังคับเปิดการเร่ง CPU ช่วงสั้น ๆ ตอนเปิด Start, Search และ UI อื่นของ Windows ต้องรีสตาร์ต |

Strings must contain no `{0}` placeholders (none of the English ones do).

#### THIRD-PARTY-NOTICES.md

Add a `## ViVe` section: project URL https://github.com/thebookisclosed/ViVe, "Copyright (C) 2019-2025 @thebookisclosed",
GPL-3.0, list the ported files.

### Unit tests (`SynToolkit.SystemInformationTests`, custom runner in `Program.cs`)

Add `FeatureFlagTests.cs` and register each with `Run("...", ...)` in `Program.cs`:

1. Obfuscation vectors (computed from ViVe's formula; V1 confirms them on a real PC):
   58381341 → 1002834574, 58527096 → 4034135182, 57156807 → 2384866959, 57259990 → 2902469775,
   27829265 → 589803146, 61457898 → 3588598927, 59956305 → 2748832398, 58989092 → 1213986446.
   Plus `Deobfuscate(Obfuscate(x)) == x` for those and for 0, 1, uint.MaxValue.
2. `FeatureFlagRequirement.IsMet`: 26200.10247 false, 26200.10248 true, 26300.10248 true, 26100.20000 false for Search;
   26100.8655 true, 26100.8654 false, 26300.1 true for Low Latency Profile; 22631.x false for both.
3. `ComputeIdsToReset`: owners {58381341: [WinUiSearch, ModernRunDialog]}; releasing ModernRunDialog with its 4 IDs
   returns the 3 Run-only IDs and keeps 58381341; then releasing WinUiSearch returns 58381341.
4. Boot store write/reset against `HKCU\Software\SynToolkitTests\{guid}` (pattern: `TweakJournalWiringTests.WithTestKey`):
   Enable writes subkey `{obfuscated}` with `EnabledState`=2, `EnabledStateOptions`=0; Reset deletes it; both
   appear as journal changes when run inside `TweakJournalRuntime.Run`.
   Do not call the ntdll runtime API in unit tests (inject a no-op runtime setter for tests).

Build and run: `dotnet build SynToolkit.sln -c Release` then run the test project; paste the pass/fail summary in the PR.

### Runtime verification on a real PC (required, with measured evidence)

Use a test machine or a restore point first. Record `winver` (build.UBR) at the top of the evidence.
Download ViVeTool v0.3.4 from its GitHub releases **only as a cross-check tool**; it is not shipped.

- **V0 – Run toggle mapping (before coding `ModernRunDialog.OnEnabled`):** with the 4 Run IDs enabled by ViVeTool and a
  restart, export `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced` before and after flipping
  Settings > System > Advanced > Run dialog. Diff the two .reg files and confirm `TaskbarDeveloperSettings\Run`.
  Then `vivetool /reset` those IDs and restart, so the PC is clean.
- **V1 – Store writes match ViVeTool:** toggle each tweak on in SynToolkit. For each ID run `vivetool /query /id:<id>`
  and paste the output: Priority must read User (8), State Enabled, for both runtime and boot. Also
  `reg query HKLM\SYSTEM\CurrentControlSet\Control\FeatureManagement\Overrides\8 /s` and confirm the subkey names equal
  the obfuscated values from the unit test.
- **V2 – Search:** after restart, press Win + S. Capture the window with the UIA rig (top-level window ClassName,
  process name, BoundingRectangle) with the tweak off and on. Add a screenshot of each.
- **V3 – Run:** press Win + R. Off: the classic dialog is ClassName `#32770` titled "Run". On: it must not be `#32770`.
  Capture both with UIA and screenshots.
- **V4 – Pointer Indicator / Xbox mode Quick Settings:** show the new option in Accessibility > Mouse pointer and touch
  (screenshot), and trigger the indicator once. For Xbox mode Quick Settings: if the PC has no Xbox mode, record
  "not testable on this PC" with the reason; also screenshot the normal desktop Quick Settings before and after to
  show whether 59956305 changed it.
- **V5 – Low Latency Profile:** sample `\Processor Information(_Total)\% Processor Performance` at 1 s
  (`Get-Counter -SampleInterval 1 -MaxSamples 30`) while opening and closing Start 10 times, with the tweak off and on
  (restart between). Report the peak and mean for both runs in a small table. If the "on" run shows no boost on a PC
  where the feature was not already on, try adding 60716524 and 61391826 (not 48433719, which other features share),
  repeat, and record which set worked.
- **V6 – Revert and shared ID:** turn on Search and Run, then turn Run off and restart: the 3 Run-only override keys
  are gone, 58381341 is still present and Win + S still opens the new Search. Turn Search off and restart: no
  SynToolkit overrides remain (`reg query` output), Win + R is `#32770` again.
- **V7 – Unsupported build:** on a build below the gate (or by temporarily faking the requirement in a debug build),
  the card is disabled and shows "Unavailable: Needs Windows 11 build ...". Screenshot.
- **V8 – Tweak History:** the History page lists the boot-store writes; undoing an entry from History removes the
  override key. Screenshot plus `reg query`.
- **V9 – Memory/regression check:** RAM after a full tab lap stays within ±10 MB of main (same method as PR #63).

Put the evidence in the PR description (tables + screenshots), not in the repo.

### Done when

- [ ] Five toggles appear in the right sections with en/th strings, and nothing else in the tweaks tab changed.
- [ ] Unit tests above pass; existing tests still pass.
- [ ] V0–V9 evidence collected.
- [ ] `THIRD-PARTY-NOTICES.md` has the ViVe section.
- [ ] Claude has reviewed the diff.
- [ ] PR to Synergy-Tweaks/SynToolkit opened only after Natto says yes.
