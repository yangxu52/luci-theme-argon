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
| `825ac9b` | pre-2.4.4 | `d528673` | `less/cascade.less` + compiled CSS (`e753d13`) | dynlist indicate drop target |
| `fb8f021` | pre-2.4.4 | `9b630ce` | `less/cascade.less` (CSS already had `user-select:text`) | dynlist text select |
| `e4cbe80` | pre-2.4.4 | `0422b85` | `less/` + compiled CSS | select dropdown arrow and styling |

### Queued: hand-port generic CSS/Less fixes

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
