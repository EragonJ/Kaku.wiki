# For testers

```bash
npm run compile && ./node_modules/.bin/electron .
```

# For developers

1. Prepare assets first

```bash
npm run compile
```

2. Use one terminal to watch js change

```bash
./node_modules/.bin/webpack --watch
```

3. Use another terminal to run electron

```bash
./node_modules/.bin/electron .
```
