![](https://iedema.me/elements.png)

***

Byteshift Elements is a tiny WebComponents microframework which allows you to build simple, reactive, self-contained custom elements. Byteshift Elements is a zero-dependency library, and is designed to be incorporated inside bundled javascript packages.

The library is designed to be used with TypeScript. Apart from the TypeScript compiler, there is no additional compilation step necessary for your components to run. Custom elements designed with Byteshift Elements are running on native Javascript inside the browser, utilizing native DOM manipulation API's without custom parsing / rendering techniques that would otherwise degrade the performance of your application.

Although this library shares some functionality with libraries like Vue, it tries to solve a different problem: Being able to design components that utilize the ShadowDOM entirely to minimize compatibility issues or styling conflicts on existing websites. While being reasonably small, Byteshift Elements is designed to be bundled with your own bundled javascript library, as it doesn't have any dependencies by itself, nor does it leak or expose data to the window/global scope.