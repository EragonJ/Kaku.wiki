# For testers

```bash
npm run compile && ./node_modules/.bin/electron .
```

# For developers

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
