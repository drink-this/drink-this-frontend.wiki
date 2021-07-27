### Drink This Frontend Toolchain

- Node.js: A Javascript runtime environment for you to run JavaScript without having to always deploy it, also is used to install other tools.
- NPM (Node Package Manager): The main tool we will be using to install and run scripts to compile and start a local web server to test with.
- Webpack: A JavaScript module bundler. It is made primarily for JavaScript, but it can transform front-end assets such as HTML, CSS, and images if the corresponding loaders are included.
- Babel: Transpiler for ES6 JS syntax to ES5 JS syntax.
- Yarn: Package manager for JavaScript

#### Steps for setting up

1. Install Node.js and NPM (Only what you need to do)

Use Brew to install node with these commands `brew update` then `brew install node`

To test to see if Node and npm has installed run `node -v` and you should see a version `v16.3.0` then run `npm -v` and you should see `6.14.12`

2. Install Yarn with `npm install --global yarn` this is a package manager for JavaScript. It's good to have on hand. We may not use it as much.

#### Initial steps for the main project (What you should know but don't need to do)

1. Installing / Enabling Babel

using npm babel was installed with this command `npm install --save @babel/core @babel/cli @babel/preset-env nodemon rimraf`
This is a one time thing but it was used to initialize the project with.

Additionally webpack was installed with `npm install --save-dev webpack`

