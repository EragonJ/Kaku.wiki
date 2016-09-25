![Kaku Icon](http://i.imgur.com/c3KKQ9t.png)

Welcome to the Kaku wiki ! Please check right sidebar for any information that you want to know !

# Table of contents

- [Setup environment](#setup-environment)
- [Prerequisites before compiling](#prerequisites-before-compiling)
- [Compile](#compile)
- [Develop](#develop)
- [Test](#test)
- [Build](#build)
- [Translation](#translation)

# Setup environment

Because we use `npm` to maintain our third party libraries, you have to make sure before doing anything, these needed stuffs are all installed already.

1. Use `node 5.1.1 (npm 2.15.6)`
2. `npm i`
3. If you notice an error coming up related to `youtube-dl`, please try `npm i` again. (This is the way to fix for now, I'll find time to check this later)

**IMPORTANT NOTE :** If you are going to build Kaku for **Windows** build, you need to use the following command instead because some dependent modules need the flag to do some platform specific things.

```bash
NODE_PLATFORM=windows npm i
```

# Prerequisites before compiling

**This is IMPORTANT, please read this**

Please take a look at `config/`, you will notice there are some files named like `api_config.*.json`, remember to update them with correct config and rename them to `api_config.production.json`, then everything should work as perfect !

In order to make sure others can join the development without worrying too much about this config, I just added `api_config.development.json` for you guys ! If you don't want to register these services by yourself and want to jump to develop directly, please just copy the file and rename to `api_config.production.json` then you are done !

# Compile

## Compile everything

```bash
npm run compile # for development
```

or for production

```bash
NODE_ENV=production npm run compile # for production
```

## Compile less 

```bash
npm run compile:less
```

## Compile js

```bash
npm run compile:js
```

## Compile env

```bash
npm run compile:env
```

# Develop

For one-time tester

```bash
npm run compile && ./node_modules/.bin/electron .
```

For someone who wants to contribute and write features

A) Prepare assets first

```bash
npm run compile
```

B) Use one terminal to watch js change

```bash
./node_modules/.bin/webpack --watch
```

C) Use another terminal to run electron

```bash
./node_modules/.bin/electron .
```

# Test

## Unit test

```bash
npm test
```

## Linter

... to be continued

# Build

## Build 3 platforms at one time

```bash
npm run build # production build
```

or 

```bash
npm run build:development # development build
```

## Build Mac

```bash
npm run build:mac
```

## Build GNU/Linux

```bash
npm run build:linux
```

## Build Windows

```bash
npm run build:windows
```

# Translation

Because we use [Transifex](https://www.transifex.com/kaku/desktop-app/) to provide a cleaner and easy to use interface for translators, you need to install the command tool called [tx](http://docs.transifex.com/client/setup/) to update translations.

After installing, you don't need to setup anything else because they are all set up already under `.tx/config` ! You just need to use the command below to update translations !

```bash
tx pull -a --minimum-perc=90 # we only need any translation which has been translated > 90%
```