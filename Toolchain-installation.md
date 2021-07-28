## Drink This Frontend Toolchain

- Node.js: A Javascript runtime environment for you to run JavaScript without having to always deploy it, also is used to install other tools.
- NPM (Node Package Manager): The main tool we will be using to install and run scripts to compile and start a local web server to test with.
- Yarn: Package manager for JavaScript

### Steps for setting up

1. Install Node.js and NPM (Only what you need to do)

Use Brew to install node with these commands `brew update` then `brew install node`

To test to see if Node and npm has installed run `node -v` and you should see a version `v16.3.0` then run `npm -v` and you should see `6.14.12`

2. Install Yarn with `npm install --global yarn` this is a package manager for JavaScript. It's good to have on hand. We may not use it as much.

3. Clone the repo, run `npm install` at the root of the project directory.

### Boot the server locally
```sh
npm run start
```
### Run tests
```sh
npm run test
```
