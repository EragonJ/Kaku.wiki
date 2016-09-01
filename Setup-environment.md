Because we use npm to maintain our third party libraries, you have to make sure before doing anything, these needed stuffs are all installed already.

1. Use `node 5.1.1 (npm 2.15.6)`
2. `npm i`
3. If you notice an error coming up related to `youtube-dl`, please try `npm i` again. (This is the way to fix for now, I'll find time to check this later)

**IMPORTANT NOTE :** If you are going to build Kaku for **Windows** build, you need to use the following command instead because some dependent modules need the flag to do some platform specific things.

```bash
NODE_PLATFORM=windows npm i
```

## Prerequistiques

**This is IMPORTANT, please read this**

Please take a look at `config/`, you will notice there are some files named like `api_config.*.json`, remember to update them with correct config and rename them to `api_config.production.json`, then everything should work as perfect !

In order to make sure others can join the development without worrying too much about this config, I just added `api_config.development.json` for you guys ! If you don't want to register these services by yourself and want to jump to develop directly, please just copy the file and rename to `api_config.production.json` then you are done !
