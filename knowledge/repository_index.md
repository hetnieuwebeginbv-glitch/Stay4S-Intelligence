# Stay4S Repository Index

## GitHub Repositories

| Repository | Purpose | Language | Status |
|-----------|---------|----------|--------|
| android_device_nothing_asteroids | LineageOS device tree for Nothing Phone 3a | Makefile/Kotlin | Active |
| android_kernel_nothing_sm7635 | Kernel source for Nothing Phone 3a | C | Forked |
| Stay4S-Intelligence | Prompt Suite + Knowledge Management | Markdown | Active |
| opencode-worker-fleet | Boss/Worker orchestration | TypeScript/Python | Active |

## External Repositories Used

| Repository | Source | Purpose |
|-----------|--------|---------|
| proprietary_vendor_nothing_asteroids | NullDebris | Vendor blobs |
| hardware_dolby | NullDebris | Dolby audio |
| ParanoidGlyph | NullDebris | Glyph interface |
| GlyphAdapter | NullDebris | Glyph adapter |
| android_kernel_nothing_sm7635-devicetrees | carlyle-felix | Kernel DT |
| android_kernel_nothing_sm7635-modules | carlyle-felix | Kernel modules |

## Repository Relationship Map

```
android_device_nothing_asteroids
  ├── depends on: proprietary_vendor_nothing_asteroids
  ├── depends on: android_kernel_nothing_sm7635
  ├── depends on: hardware_dolby
  └── integrates: ParanoidGlyph, GlyphAdapter

Stay4S-Intelligence
  └── indexes: All other repositories
```
