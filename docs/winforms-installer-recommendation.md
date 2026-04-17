# WinForms Setup Wizard: Reliable Install/Repair/Upgrade/Rollback

Your current setup appears to be created with the Visual Studio Setup Project + Installer Class custom actions.
That approach is common, but it has important limitations:

- **Repair/Modify UX is not fully controllable** from your custom code.
- **Rollback often fails** when custom actions do file/DB/service operations outside MSI transaction rules.
- Re-running the same MSI shows **"Another version is already installed"** instead of custom behavior.

## Why this happens

Windows Installer (MSI) decides install state using:

- **ProductCode** (exact product identity)
- **UpgradeCode** (family identity across versions)
- **ProductVersion** (major/minor/build rules)

If ProductCode/version logic is unchanged, MSI blocks reinstall with the exact message you saw.

## Recommended architecture (production-safe)

Use **WiX Toolset** (v4 preferred) and keep custom actions minimal.

1. **Prerequisites/Dependencies**: install with a **bootstrapper** (Burn) before MSI.
2. **Main app install**: pure MSI with components/files/shortcuts/registry.
3. **Repair/Modify/Uninstall**: let MSI standard actions handle these.
4. **Rollback-safe extras** (DB scripts, service configuration): use deferred custom actions with rollback companions only when absolutely required.

## Behavior you asked for and how to implement

### 1) Install dependencies first

Use a Burn bundle chain such as:

- .NET Desktop Runtime / .NET Framework
- VC++ redistributable
- SQL Express (if needed)
- Then your MSI package

Result: dependencies are checked/installed first, then MSI runs.

### 2) If same version already installed -> trigger Repair

For MSI, do one of these:

- Launch maintenance explicitly:
  - `msiexec /fa {PRODUCT-CODE}` (repair all files)
  - or `msiexec /i your.msi REINSTALL=ALL REINSTALLMODE=vomus`
- In Burn/EXE bootstrapper, detect installed package and route to **Repair** command instead of fresh install.

Important: double-clicking the same MSI usually gives maintenance or “already installed” behavior based on package metadata; a bootstrapper gives you nicer UX control.

### 3) Rollback support

- Avoid InstallerClass logic for critical transactional work.
- If custom actions are mandatory:
  - Use **deferred** execution for system changes.
  - Add matching **rollback custom action** before deferred action.
  - Add **commit custom action** only for post-commit tasks.
  - Ensure actions are idempotent and log everything.

## Versioning rules for upgrades

Use this policy every release:

- Keep **UpgradeCode constant** forever for this product line.
- Change **ProductCode for each major upgrade**.
- Increase **ProductVersion** correctly.
- Configure **MajorUpgrade** so old versions are removed/updated.

This gives clean detection: older version -> upgrade path; same version -> maintenance/repair path.

## Suggested migration from your current project

1. Keep your WinForms app as-is.
2. Create WiX MSI project and harvest app output.
3. Move prerequisites from VS Setup "Detected Dependencies" to Burn bundle.
4. Remove InstallerClass custom actions unless strictly needed.
5. Implement one test matrix:
   - Fresh machine install
   - Install same version again (expect Repair/Modify)
   - Upgrade old -> new version
   - Forced failure mid-install (verify rollback)
   - Uninstall cleanup

## Minimal command cheatsheet (for testing)

- Install: `msiexec /i App.msi /l*v install.log`
- Repair: `msiexec /fa {PRODUCT-CODE} /l*v repair.log`
- Uninstall: `msiexec /x {PRODUCT-CODE} /l*v uninstall.log`

## Practical warning about Visual Studio Setup Projects

You can still ship with it for simple cases, but for enterprise-grade install lifecycle
(repair + robust rollback + dependency orchestration + upgrades), **WiX is usually the better long-term choice**.

---

If you want, next step I can generate a **starter WiX v4 template** for your WinForms app with:

- MSI product file
- Burn bootstrapper with dependency checks
- Major upgrade configuration
- Example rollback/deferred custom action pattern
