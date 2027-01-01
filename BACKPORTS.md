# luci-theme-argon 21.02 maintenance

This repository is a maintenance fork of
[`jerrykuku/luci-theme-argon`](https://github.com/jerrykuku/luci-theme-argon),
based on **v2.4.3** (`adcd445`). v2.4.3 is the last upstream release that uses
**Lua templates**, which is what OpenWrt/ImmortalWrt 21.02 LuCI requires.

Upstream v2.4.4 rewrote the templates to ucode and refactored the Less/CSS
layout. v3.x additionally requires ucode and modern LuCI JS facilities. Do not
merge upstream `master` into this branch and do not add `ucode/` templates.

## Branches / remotes

- `openwrt-21.02` — the only maintained branch (default branch).
- `origin` — this fork (`https://github.com/yangxu52/luci-theme-argon.git`).
- `upstream` — upstream reference (`https://github.com/jerrykuku/luci-theme-argon.git`).
- Base: `v2.4.3` (`adcd445`); upstream latest checked: `v3.2.3` / master `2480bac` (2027-01-01).
- `PKG_VERSION` stays `2.4.3`; `PKG_RELEASE` is bumped for fork snapshots.

## Build / runtime notes

- 21.02 `luci.mk` copies `htdocs/` directly and does not compile `less/`.
  Any fix that changes `less/` must also be mirrored into
  `htdocs/luci-static/argon/css/cascade.css` (or `dark.css`).
- `lessc 4.2.0 --compress` reproduces the upstream v2.4.3 compiled CSS
  byte-for-byte. Regenerate with:
  `npx --yes -p less@4.2.0 lessc --compress less/cascade.less htdocs/luci-static/argon/css/cascade.css`
  and the same for `less/dark.less` -> `css/dark.css`.
- Keep `luasrc/view/themes/argon/*.htm`; never add `ucode/` templates or
  `menu-argon.js`-style modules that need modern LuCI JS.
- 21.02 uses opkg (`USE_APK` is not set), so APK-only packaging changes do not apply.
- Firmware shipped with upstream 2.4.8; installing this 2.4.3-based ipk manually
  needs `opkg install --force-downgrade` (or replace files on the router for
  preview). Firmware builds include the chosen branch directly.

## Backport status

### Done (first batch)

| Upstream commit | Version | Fork commit | Files synced | Note |
|---|---|---|---|---|
| `825ac9b` | pre-2.4.4 | `d528673` | `less/cascade.less`; compiled CSS synced later via `e4cbe80` | dynlist indicate drop target |
| `fb8f021` | pre-2.4.4 | `9b630ce` | `less/cascade.less`; compiled CSS already had `user-select:text` | dynlist text select |
| `e4cbe80` | pre-2.4.4 | `0422b85` | `less/` + compiled CSS | select dropdown arrow and styling |

### Done (batch A1–A3, filtered for v2.4.3 compatibility)

| Upstream commit(s) | Fork commit | Notes |
|---|---|---|
| `136eb5d` | `a0ecfa3` | alert-message fade-in/fade-out transitions; 21.02 ui.js uses these classes |
| `8689de2` + `82e143f` (dark login), `4534b26`, `2272a16`, `1055e79` | `369bd45` | dark login backdrop restructure, dark spinning icon, dark table-title background, sysupgrade dialog contrast/wrapping |
| `fa0fbbc`, `9b2ac00`, `056e9b7`, `fe7b105` | `6541a51` | dropdown arrow color, selected dropdown text (light+dark), empty network selectors, tooltip transform |

CSS for all new commits is regenerated from Less with lessc 4.2.0.

### Done (batch A4, filtered for v2.4.3 compatibility)

| Upstream commit(s) | Fork commit | Notes |
|---|---|---|
| `74ed2e6`, `0fe018d`, `b7b6528`, `1bfbbd6`, `85dba34`, `f2c7dcd`, `8652e78` | `1d88f76` | dashboard version wrapping, dashboard DNS table layout, dashboard DHCP table width, reboot/poweroff button alignment, modal spinning position, channel-analysis inactive tab width, mwan3 status cards |

CDP verification (66d21d8): login light/dark OK; dark login footer is
`rgb(173,181,189)`; overview auto-loads in ~1.1s with 7 sections in a visible
window (the earlier spinner hang and white dark sidebar were Chrome hidden-tab
throttling of rAF/CSS transitions, not theme bugs); dark sidebar is `#333`;
`loading.gif` is 200 with no `loading.svg` request; no JS exceptions (only the
known `X-Frame-Options` meta warning from keeping that tag for 21.02).
Note: 21.02 `luci-app-mwan3` only exposes the config page (`/admin/network/mwan`);
`#mwan3-service-status` was not rendered on any 21.02 mwan3 route, so that
status-card rule is dormant (config page verified normal).

Follow-up after removing the `82e143f` wireless override and fixing `.control-group`:
wireless page and interface-config modal verified normal (no blank block;
`#cbi-wireless-wifi-device` back to `overflow:auto`); Passwall CBI action bar
verified `gap:16px`, button widths 96/54/54px, all radii 4px.



### 21.02-specific fixes (not upstream commits)

| Fork commit | Change |
|---|---|
| `ef005a1` | `.spinning::before` uses `/luci-static/resources/icons/loading.gif` (21.02 ships loading.gif, not loading.svg; avoids 404); dark login footer text set to `#adb5bd` for readability |
| `ebfdf99` | Exclude `.cbi-page-actions` and button-type `<input>` elements from `.control-group` input+button grouping, fixing joined 15.5rem-wide CBI Save & Apply/Save/Reset buttons (keeps opkg filter and password-reveal groups intact) |
| `ef003ba` | Reverted the `82e143f` wireless overflow/transform/height overrides: they break the 21.02 wireless page layout (blank area). The dark-login portion of `82e143f` remains in `369bd45`. |
| `a8e5765` | Added 1.25rem left/right padding to the autocore `21_ethinfo` overview port grid. Its inline `display: grid; ... grid-template-columns: repeat(...)` style contains whitespace, so the old compact-syntax selector did not match and the WAN/LAN ports touched the white section edge; target the unique inline `minmax(70px, 1fr)` track definition instead. |

Note: browser checks under a hidden/occluded Chrome tab show slow view loading
and a white dark-mode sidebar mid-transition. This is Chrome throttling
`requestAnimationFrame` / CSS transitions in hidden tabs, not a theme bug;
verify with the browser window visible.

Ethernet-info grid verification (`a8e5765`, 1440x900): section left edge 228px;
heading text and first WAN port both start at 248px; grid padding is 20px on
both sides; no horizontal overflow and port block heights unchanged.

### Reviewed but not applicable to v2.4.3

These upstream fixes address regressions introduced by the post-v2.4.3 style
refactor (e.g. fixed `#maincontent .alert-message` positioning), rely on CSS
variables/components that do not exist in v2.4.3, or fix behavior v2.4.3
already has. Do not port them without re-checking against the 21.02 DOM:

- Alerts/notifications: `f0c72bd`, `b527ca0`, `8115f7d`, `c70ed6b`, `866bcd9`
  (2.4.3 `.alert-message` is already static; the fixed-position rules these
  commits repair were introduced later; `866bcd9` also targets newer package
  manager pages)
- Dark/login: `5364e03` (2.4.3 dark tables are intentionally borderless; the
  white-line issue was introduced by the later cascade refactor), `540e0aa`
  (2.4.3 has no `:focus-visible` outline rule on login inputs to remove)
- Forms/ui: `b451cdb`, `131bcca`, `7048f74`, `972d65b`, `697beb7`, `06db78b`,
  `2aa1727`, `8ef99f2`, `e3af446`, `cfba2d2`, `a496b6e` (target v2.4.4+/v3.x
  CSS variables such as `--focus-ring`, `--field-gap`, `--radius-control` or
  already-fixed rules/structures not present in v2.4.3)
- Page-specific: `59cb650` (depends on an 82px width rule introduced later),
  `d91c689` / `e1d5f5c` (target `.cbi-title` not present in 21.02 JS views),
  `6945d29` (targets `#switch-vlan-view` absent in 21.02), `45a06e0` (3.x
  dropdown component), `82e143f` wireless overflow part (breaks 21.02 wireless
  page layout; reverted in `ef003ba`)

### Queued: hand-port generic CSS/Less fixes

> The lists below are the original candidate pool from before detailed
> compatibility review. Entries already resolved are recorded in the Done and
> "Reviewed but not applicable" sections above; use the lists as a starting
> point for the remaining A4/B items only.

These are UI fixes from upstream v2.4.4–v3.2.3 that mostly target generic
LuCI pages. They cannot be cherry-picked for the most part because the Less
structure changed after v2.4.3; port the relevant rules into this branch's
monolithic `less/cascade.less` and `htdocs/luci-static/argon/css/cascade.css`.

Overview / dashboard / tabs:
`74ed2e6`, `0fe018d`, `b7b6528`, `e1d5f5c`, `d91c689`, `6d8e382`, `0995d46`,
`e6d546a`, `da910b4`, `7da0555`, `6d9dd1a`, `858cd14`, `a032e03`, `815f0b2`,
`5c724d9`, `63310bf`, `8ef99f2`

Network / firewall / wireless:
`3de2698`, `056e9b7`, `e703b62` (generic table part), `6945d29`, `f2c7dcd`,
`4562d05`, `87673f5`, `e6c4b59`, `cb7670d`, `fe997f1`, `5c83e42`, `7b2faf2`,
`ab5f09c`, `2667ab0`, `9226c72`, `8538bc6`, `f92dd84`, `a4947cc`, `45a06e0`
(VLAN labels only), `c8488bd` (non-nftables part)

System pages:
`3a0571a`, `1603ccc`, `9ca3de7`, `bd16d1d`, `418364a`, `9611519`, `480690e`,
`9cc567f`, `13b2659`, `c13e500`, `57a9cd2`, `8fe7d07`, `a34b0ce`, `4a4eaab`,
`1a9f8a8`, `1ec9e82`, `59cb650`, `1bfbbd6`, `1055e79`, `8115f7d`, `5d3cffb`,
`30febad`, `667a330`, `fb29450`, `7bdfe9f`, `7afb367`

Forms / dropdowns / modals / alerts / dark mode / login:
`f0c72bd`, `b527ca0`, `136eb5d`, `8689de2`, `4534b26`, `2272a16`, `e3af446`,
`82e143f`, `fa0fbbc`, `9b2ac00`, `cfba2d2`, `a496b6e`, `5364e03`, `540e0aa`,
`fe7b105`, `b451cdb`, `131bcca`, `7048f74`, `972d65b`, `6883174`, `697beb7`,
`37642c0`, `de4df70`, `2aa1727`, `06db78b`, `c565b91`, `53dfb19`, `4c40bbe`,
`e2611f6`, `8897bca`, `92a1dc1`, `f3dfefb`, `bd41b59`, `18aebbe`, `111f060`
(optional), `d0e9608`/`866f16e` (optional, palette-dependent)

Apps installed in the target firmware:
- mwan3: `1d08ba8`, `bb45e54`, `8652e78`
- passwall: `4fc4b6b` (passwall part only; dockerman part skip)

### Optional non-CSS backports (need Lua/script adaptation)

- `9ee6b42` — `online_wallpaper` remove curl, use wget; `LUCI_DEPENDS` `+curl` → `+wget`.
  Cleanly applicable to the v2.4.3 shell script. Only relevant if online wallpaper is used.
- `0546f97` — template hardening (validate argon UCI colors/numbers/mode, load
  `dark.css` via `<link>`, accessible sidebar button). Must be hand-adapted to
  the Lua templates. CSS part belongs with the CSS list above.

### Do not backport

- ucode template rewrite and ucode-only logic: `8cb44de`, `3ac618d`, `b92b8a4`, `a12c294`, etc.
- Style architecture / icon / palette refactors: `3184b9f`, `29ea66f`, `b94847e`,
  `7b1fa20`, `2637cb2`, `f0fab4d`, `4ab9301`, `b5cdaaf`, `1e63dda`, `c21846e`
- New features: selectable login layouts (`ba32564`), custom logo/icons (`db0281e`),
  in-theme config/color pickers (`350ea70`, `b304a5f`, `4695ffd`), appearance switcher
  (`c4b38c8`), update checks (`8174810` etc.), online/glass wallpapers (`291b726`,
  `dd36493` etc.)
- New LuCI-only features: `menu-argon.js`, `9209a1e`, `argon-*.js`, `c9cd848`
- Apps not installed / not used: OpenClash, Tailscale, Dockerman, nftables, nlbwmon,
  smartdns LuCI, APK-specific commit (`2480bac` and other APK work)
- `43e74a1` (comment out X-Frame-Options) — 21.02 has no duplicate HTTP header conflict;
  keep the meta tag.
- CI / docs / release / translation-migration commits

## Workflow

1. `git fetch upstream --tags` and inspect `git log v2.4.3..upstream/master`.
2. Pick generic CSS/Less fixes relevant to pages/apps actually installed;
   skip refactors, new features, and app-specific work.
3. Port manually into this branch; keep the upstream commit hash in the commit
   message. For Less changes, sync compiled CSS in the same change.
4. Verify the package still contains Lua templates and no `ucode/` directory.
5. Update the status tables above.

## Preview without flashing

Build only the theme package and install it over SSH, or copy the theme files
to the router with backups, then restart `uhttpd` and hard-refresh the browser:

```sh
# on build host
cd /home/du/code/demo1231/feeds/luci/themes/luci-theme-argon
tar czf /tmp/argon-2.4.3.tar.gz htdocs luasrc root
scp /tmp/argon-2.4.3.tar.gz root@192.168.7.1:/tmp/

# on router (back up the current theme first)
mkdir -p /tmp/argon && cd /tmp/argon && tar xzf /tmp/argon-2.4.3.tar.gz
cp -a /www/luci-static/argon /root/argon-old-www
cp -a /usr/lib/lua/luci/view/themes/argon /root/argon-old-view
rm -rf /www/luci-static/argon /usr/lib/lua/luci/view/themes/argon
cp -a htdocs/luci-static/argon /www/luci-static/argon
cp -a luasrc/view/themes/argon /usr/lib/lua/luci/view/themes/argon
/etc/init.d/uhttpd restart
```

Use the existing `/luci-static/argon` path because v2.4.3's `header.htm` reads
`/www/luci-static/argon/css/dark.css` directly.
