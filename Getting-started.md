![](https://iedema.me/elements.png)
***

Byteshift Elements is a microframework that allows you to build custom HTML elements as components. The library is designed to be used in TypeScript based projects, but working with native javascript works as well, although not officially supported.

## Installing the package

Using NPM:

```sh
$ npm i @byteshift/elements --save
```

Using Yarn:

```sh
$ yarn add @byteshift/elements
```

## Configuring rollup

Use [@rollup/plugin-commonjs](https://www.npmjs.com/package/@rollup/plugin-commonjs) and [@rollup/plugin-node-resolve](https://www.npmjs.com/package/@rollup/plugin-node-resolve) to embed the microframework into your compiled bundle.

```js
// rollup.config.js
import commonJS   from '@rollup/plugin-commonjs';
import resolve    from '@rollup/plugin-node-resolve';

export default {
    plugins: [
        resolve(),
        commonJS({
            include: 'node_modules/@byteshift/elements/**',
        }),
    ]
}
```
