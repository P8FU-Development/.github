# Build instructions

Run these commands from the root of the Project Infinity source tree:

```bash
source build/envsetup.sh
lunch infinity_myron-userdebug
m bacon
```

The selected product configuration determines whether the build is GApps or vanilla. Build output is placed under `out/target/product/myron/`.
