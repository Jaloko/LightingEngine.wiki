### Introduction
The Lighting Engine uses [YUIDoc](https://github.com/yui/yuidoc) to generate API documentation from comments in JavaScript source code. YUIDoc is a Nodejs application and is installed using npm.
### Installation
1. If you haven't already you need to install [Nodejs](http://nodejs.org/#download)

2. Now YUIDoc can be installed using the following command
```
npm -g install yuidocjs
```
### Building
The documentation can now be built from the Lighting Engine root directory using
```
npm run build-docs
```
Or
```
yuidoc ./src
```

Your done! The documentation should output to a 'docs' folder.