## For Testers Who Want To Build Kaku And Give It A Try

This is for one-time tester, you can just directly build the clean Kaku and directly run
the code and see how it works.

```bash
npm run start:dev
```

## For Developers Who Need To Test Your Patches

You can use the command to create a daemon that would keep watching changes and rebuild
Kaku by webpack. After building, Kaku will be automatically reloaded and the changes would
be reflected on UI directly.

```bash
gulp watch
```