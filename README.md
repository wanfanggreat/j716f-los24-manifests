# TB-J716F (Lenovo TB-J716F / p11_pro_plus) — LOS24 source snapshot manifests

Public manifest repository for reproducible checkouts of the LineageOS 24
(Android 17) source tree used by the TB-J716F development project.

## R3 baseline (2026-12-18 build, frozen 2026-12-19) — current

`manifests/los24-r3-20261218.xml` pins the exact 1,241 source revisions of the
successfully built R3 artifact set (source manifest derived from candidate
`los24-gapps-erofs-20261218.xml`; all project revisions are identical to that
candidate). It keeps every project on a full 40-character commit SHA. Relative
to the original candidate manifest, only fork project metadata is updated:
each of the 14 self-maintained repositories has `upstream` and `dest-branch`
pointing to its long-term branch.

Long-term maintenance branches:

| Project path | GitHub repository | Long-term branch |
| --- | --- | --- |
| `kernel/lenovo/sm8250` | `wanfanggreat/android_kernel_lenovo_sm8250` | `lineage-24` |
| `device/lenovo/p11_pro_plus` | `wanfanggreat/android_device_lenovo_p11_pro_plus` | `lineage-24` |
| `hardware/qcom-caf/bootctrl` | `wanfanggreat/android_hardware_qcom_bootctrl` | `lineage-24.0-caf` |
| `hardware/qcom-caf/sm8250/display` | `wanfanggreat/android_hardware_qcom_display` | `j716f/lineage-24.0-caf-sm8250` |
| `bionic` | `wanfanggreat/android_bionic` | `j716f/lineage-24.0` |
| `build/make` | `wanfanggreat/android_build` | `j716f/lineage-24.0` |
| `frameworks/av` | `wanfanggreat/android_frameworks_av` | `j716f/lineage-24.0` |
| `frameworks/base` | `wanfanggreat/android_frameworks_base` | `j716f/lineage-24.0` |
| `packages/modules/Bluetooth` | `wanfanggreat/android_packages_modules_Bluetooth` | `j716f/lineage-24.0` |
| `packages/modules/Connectivity` | `wanfanggreat/android_packages_modules_Connectivity_j716f` | `j716f/lineage-24.0` |
| `system/bpf` | `wanfanggreat/android_system_bpf_j716f` | `j716f/lineage-24.0` |
| `system/libbase` | `wanfanggreat/android_system_libbase` | `j716f/lineage-24.0` |
| `system/libhidl` | `wanfanggreat/android_system_libhidl` | `j716f/lineage-24.0` |
| `vendor/lineage` | `wanfanggreat/android_vendor_lineage` | `j716f/lineage-24.0` |

All 14 repositories carry annotated tag `los24-r3-20261218` at the exact
commit pinned by this manifest. Build/verification boundary: the R3 build
(`m bacon -j12`, incremental reuse of `out/`) and offline checks passed;
the device first-boot verification covered `boot_b` with the R3 kernel on
the existing `los24-gapps-fix-20261218` system, not a complete R3 OTA flash;
functional acceptance and clean-build/fresh-sync verification remain pending.
See the main TB-J716F repository for the full task record and evidence logs.

SHA-256: `bcb7e4d1daf0ddf72e64d78c1215d2ab3c4431eb3b3228608ec91cb93f829fec`
(1,241 projects, all full SHAs, no local paths/private remotes).

```sh
mkdir los24-r3 && cd los24-r3
repo init -u https://github.com/wanfanggreat/j716f-los24-manifests.git           -m manifests/los24-r3-20261218.xml
repo sync -c -j8
```

## E21 production baseline (2026-11-05) — current

`manifests/los24-production-e21-20261105.xml` pins the source state for the
device-verified E21 image combination. E21 only rebuilt `vendor` and
`recovery`; the device `system` remains E11.

| Partition | Image SHA-256 | Source |
| --- | --- | --- |
| `system_a` | `d6bfa3c125385177cca4b530ffbf6238caf71e1f518f6ff980213c871540e109` (sparse) | E11 manifest |
| `vendor_a` | `3526a5a74f8d7006a7ea8d9c4ca10cd37a5b882d2601f1769b0458df88e2ca95` (sparse) / raw `287da36951ec09db1193bf862459414ec9b144b6d04274e0d4afbbef49285034` | this manifest |
| `recovery_a` | `65ae449119b9e82fe1da0cbb2b8bcdf72c845b4370b1e387c54bc2a988d73ff7` | this manifest |
| `boot_a` | `f49fc7c6288f6564763ae1a5502e1d09039b5306b5ab45850d9d0be5afb98757` (E8, kernel `#18`) | E8 |
| `system_ext_a` | `5900f527ef12fe57a843c62f9d303ed132108d53dfe45e27930d5edd87162b59` (sparse) | E7 |

Relative to E11, exactly one project changes:

| Project | E11 | E21 | Change |
| --- | --- | --- | --- |
| `device/lenovo/p11_pro_plus` | `1dec41130f5d5fa9ace5108c85ab91245694ec7f` | `365a8e02a32447be9b48d60a8254c21e59898a60` (`j716f/bootctl-aidl`) | E20 QTI AIDL boot control for Android 17, E15 `watermark_scale_factor=120` experiment, E21 Goodix Ext SELinux mapping |

All other 1,240 projects keep the E11 revisions. Do **not** apply `patches/`
on top of this manifest.

```sh
mkdir los24-e21 && cd los24-e21
repo init -u https://github.com/wanfanggreat/j716f-los24-manifests.git \
          -m manifests/los24-production-e21-20261105.xml
repo sync -c -j8
```

SHA-256: `edb427bfa2b75996331d64d61c4328471450d19e5c42403033bf5a8f66899427`
(1,241 projects, all full SHAs, no local paths/private remotes).

Status: **SOURCE PINNED / DEVICE VERIFIED (vendor + recovery) /
CLEAN BUILD NOT VERIFIED / FRESH SYNC NOT VERIFIED**.
E21 vendor/recovery were flashed and verified: vold/update_engine use the
AIDL `IBootControl`, the checkpoint is marked booted successfully, and
fastbootd reports `current-slot=a`, `slot-count=2`,
`snapshot-update-status=none`. The Goodix fingerprint Ext interface is
registered. **WSF=120 is an E15 experiment; long-term OOM stability is NOT
verified.** Widevine `CBS_init`, F2 and F5 remain known issues.

Worktree audit note: during the E21 build, six system-side projects were
still on E9 snapshot diagnostic HEADs (`hardware/interfaces`, `system/apex`,
`system/core`, `system/netd`, `system/security`, `system/vold`). They do not
contribute to E21 vendor/recovery and are deliberately not pinned; pinning
them would reintroduce E9 diagnostics into the E11 system. See the manifest
header for their exact commits.

## E11 device-verified baseline (2026-11-03) — previous / system source baseline

`manifests/los24-production-20261103.xml` is the production-oriented
candidate derived from the E9 verified baseline. It keeps the device-specific
fixes E9 depends on and normalizes purely diagnostic local deviations:

| Project | Revision | Change |
| --- | --- | --- |
| `device/lenovo/p11_pro_plus` | `1dec41130f5d5fa9ace5108c85ab91245694ec7f` (`j716f/production-e11`) | remove inert LHDC vendor.prop property (0017) and the uninstalled `tools/drm_probe` diagnostic |
| `hardware/interfaces` | `13fc23dae0dcd24fc2411d74f54a407999eaf555` (upstream) | drop deprecated KeyMint `/nonsecure` rename (0003); verified images never installed it |
| `system/vold` | `11d8982f824d52e8122c7aa732207ba66b8f23c8` (upstream) | restore `vold` `reboot_on_failure` (0010) |
| `system/apex` | `ce2bb9f710183c864040401d859874b5723e44d8` (upstream) | restore `apexd`/`apexd-bootstrap` `reboot_on_failure` (0010) |
| `system/security` | `8ccaac9cc1c3d3bc15427e6ed55e0d774a647e70` (upstream) | drop P2-D0-S/P2-D2 diagnostic logging; native KeyMint TEE selection is upstream behavior |
| `system/core` | `65d661b1a536701e8b118be4e9728d7b5ca727c9` (upstream) | drop zero-net-diff diagnostic commits |
| `system/netd` | `fb7e47052620fd1139522e2b3d1343c8680f7c0f` (upstream) | drop zero-net-diff diagnostic commits |

Retained on purpose (device-specific or required by the 4.19 kernel):
bionic `close_range` fallback, kernel `NL80211_WPA_VERSION_3` backport,
wpa_supplicant SAE_PWE revert, libbase/libhidl legacy ABI, display ABI/DPPS,
AHandler compatibility, audio product strategy, LHDC default disable,
WPA3 SoftAP/GeoTZ, Connectivity 4.19 BPF kernel-version exemption, BPF
ringbuf/self-test workarounds and the `[p11-bpfdiag]` per-object loader.
The BPF diagnostics are retained until device evidence proves all five BPF
objects load and `reboot_on_failure` can be restored safely.

```sh
mkdir los24-prod && cd los24-prod
repo init -u https://github.com/wanfanggreat/j716f-los24-manifests.git \
          -m manifests/los24-production-20261103.xml
repo sync -c -j8
```

SHA-256: `9ebdda860084a9206243476c55b366131135d1189f054c2ee535f2d39d1cb232`
(1,241 projects, all full SHAs, no local paths/private remotes).

Status: **DEVICE VERIFIED STABLE BASELINE (2026-11-03)**.
E11 system/vendor flashed; boot/FBE/vold/apex/keystore/WPA2/WPA3/
SoftAP service layer passed, and the user confirmed PIN/fingerprint
unlock, Bluetooth A2DP, audio/Dolby, physical display/touch/rotation,
and SoftAP three modes with client DHCP/internet.
Residual: full BPF object summary not captured, Widevine `CBS_init`
pre-existing failure, F2 not fixed, clean build not verified.
The E9 manifest below is the previous baseline and rollback target.

## E9 verified baseline (2026-11-03)

`manifests/los24-lock-20261103.xml` pins the exact source tree that produced
the device-verified P3-E9 system:

| Partition | Image SHA-256 (sparse) | Source |
| --- | --- | --- |
| `system_a` | `14ed1c02bc22be6689c67463c0dcea52e1446557aa9ec3f9a179338ac63b098b` | this manifest |
| `vendor_a` | `3301cc936f9389d7b11491a2da224de1961867cb6c000d8080e7e750437e36d9` | this manifest (E8) |
| `boot_a` | `f49fc7c6288f6564763ae1a5502e1d09039b5306b5ab45850d9d0be5afb98757` | this manifest (E8 kernel `38a4166`) |

It is the 2026-10-30 workspace snapshot with exactly three revisions changed:

| Project | Revision | Change |
| --- | --- | --- |
| `bionic` | `1800befe3661960bfe1df66a7539cfc2ea95a459` | `close_range(2)` ENOSYS fallback (`patches/0024`, E9 SoftAP) |
| `kernel/lenovo/sm8250` | `38a416623600883e93bf45daf884036df9ee6116` | `NL80211_WPA_VERSION_3` backport (`patches/0022`, E8) |
| `external/wpa_supplicant_8` | `02657e83c57f96f74242e080a76e21685a2d486c` | revert SAE_PWE workaround (`patches/0023`, E8) |

```sh
mkdir los24 && cd los24
repo init -u https://github.com/wanfanggreat/j716f-los24-manifests.git \
          -m manifests/los24-lock-20261103.xml
repo sync -c -j8
```

The manifest is self-contained: all remotes use absolute URLs, all 1,241
projects are pinned to full 40-character SHAs, and no local path or private
remote is referenced. `bionic` is the 20th project pinned to a public
`wanfanggreat` fork (`android_bionic`).

Status: **SOURCE COMPLETE / FETCHABLE PASS**. A clean rebuild from this
manifest has **not** been executed, and the device is not re-verified by the
manifest itself.

## Workspace snapshot (2026-10-30)

`manifests/los24-workspace-snapshot-20261030.xml` pins the **actual working
tree** of the development checkout after the P3-E7 repair campaign: 1,241
projects, every revision a full 40-character commit that is publicly
fetchable.

This is a *source snapshot*, not a device-verified build and not the
production baseline. It deliberately contains experimental and diagnostic
state (for example the WPA3 SoftAP RRO and the Dolby Codec2 AHandler
compatibility layer) exactly as it is built locally.

```sh
mkdir los24 && cd los24
repo init -u https://github.com/wanfanggreat/j716f-los24-manifests.git \
          -m manifests/los24-workspace-snapshot-20261030.xml
repo sync -c -j8
```

The repositories that carry local changes are pinned to public snapshots
under <https://github.com/wanfanggreat> on branch
`snapshot/local-source-20261030`:

| Project path | Snapshot repository |
| --- | --- |
| `build/make` | `android_build` |
| `device/lenovo/p11_pro_plus` | `android_device_lenovo_p11_pro_plus` |
| `external/wpa_supplicant_8` | `android_external_wpa_supplicant_8` |
| `frameworks/av` | `android_frameworks_av` |
| `frameworks/base` | `android_frameworks_base` |
| `hardware/interfaces` | `android_hardware_interfaces` |
| `hardware/qcom-caf/sm8250/display` | `android_hardware_qcom_display` |
| `kernel/lenovo/sm8250` | `android_kernel_lenovo_sm8250` |
| `packages/modules/Bluetooth` | `android_packages_modules_Bluetooth` |
| `packages/modules/Connectivity` | `android_packages_modules_Connectivity_j716f` |
| `system/apex` | `android_system_apex` |
| `system/bpf` | `android_system_bpf_j716f` |
| `system/core` | `android_system_core` |
| `system/libbase` | `android_system_libbase` |
| `system/libhidl` | `android_system_libhidl` |
| `system/netd` | `android_system_netd` |
| `system/security` | `android_system_security_j716f` |
| `system/vold` | `android_system_vold` |
| `vendor/lineage` | `android_vendor_lineage` |
| `bionic` (E9 baseline only) | `android_bionic` |

Three repositories use a `_j716f` suffix because a same-named private
repository already existed on the account; the project *path* is unchanged.

## Patches are already included

The TB-J716F `patches/` files are kept for history, but their effect is
already contained in the pinned commits. Do **not** apply them again on top
of this manifest.

## Verification status

- E21: source pinned; E21 vendor/recovery device verified; clean build and
  fresh sync NOT verified.
- E9/E11: source snapshot PASS; E11 was the device functional baseline;
  clean build NOT verified.
- Fetchable manifest: all 1,241 revisions were fetched from the pinned
  remotes during verification.
- Device: E21 vendor/recovery verified; E21 `system` remains E11.
