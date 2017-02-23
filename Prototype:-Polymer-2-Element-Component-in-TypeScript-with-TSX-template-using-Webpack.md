# Prototype: Polymer 2 Element Component in TypeScript with TSX template using Webpack

NerdyComponents aim to align Web Components with today's advanced tooling trends geared towards large-scale applications. Some assumptions behind NerdyComponents are that such applications: 1) benefit from features like ES2015 imports and other features making transpilation and bundling necessary, 2) involve many files and large teams making it essential to rely on smart editing features like intellisense, 3) often use third-party component or reuse components across projects requiring mechanisms for component modularity.

## Proof of Concept

This is a very basic demo of a `<hello-world>` web component using an ES2015 class that defines the createdCallback method, a property, a click handler, and a template (which binds to the property and handler declaratively), in less than 20 lines of code (for component's class). It was authored as a single TypeScript tsx file and leverages the power of Polymer 2.0 under the hood. It is intended to be bundled with Webpack and this results in a single `app.js` bundle that is loaded using a normal script tag by `index.html`.

## Source Code

### hello-world.tsx
```tsx
import { NerdyElement, NerdyTemplate, BindingFunction, createElement, customElement } from './nerdy-components';

@customElement
export default class HelloWorld extends NerdyElement {

    public static counter = 0;

    public static get nerdyTemplate() {
        return NerdyTemplate.define(HelloWorld, ($: BindingFunction = BindingFunction.Polymer) => (
            <template class="class" id='hello-world-component-nerdy-template'>
                <h1 id={$`id`} onclick={$`clickHandler`}>{(this as any).name} {$`counter`}</h1>
                <pre><b>> </b>{$`message`}</pre>
            </template>
        ));
    }

    public message: string;
    public counter: number = ((this.constructor as any).counter = ((this.constructor as any).counter || 0) + 1);

    public attached() {
        console.log(`${this.constructor.name}#attached()!`, this);
    }

    public clickHandler() {
        console.log(`${this.constructor.name}#clickHandler`, { arguments, this: this }, this);
    }

}
```

### hello-world-demo.tsx
```tsx
HelloWorld.runDemo = function demo() {
    const className = this.name, tagName = this.is, container = document.createElement('div');
    container.appendChild(<pre style="background: rgb(255, 192, 0); display: block; padding: 1em; border-radius: 0.25em;">This has only been reliably tested in Chrome (56.0.2924.87)</pre>);
    container.innerHTML = container.innerHTML + `<${tagName} message="this element was created by appending <${tagName} ...></${tagName}> to a <div></div>"></${tagName}>`;
    const elements = {
        declared: container.getElementsByTagName(tagName)[0],
        transpiled: <this message={`this element was transpiled from tsx using <${className} ...></${className}>`}></this>,
        created: Object.assign(document.createElement(tagName), { message: `this element was created by calling document.createElement('${tagName}')` }),
        constructed: (new this()).assign({ message: `this element was created by calling new ${className}()` }),
    };

    console.info(`${className}::test()`, {
        '[class.constructor]': this, '[class.prototype]': this.prototype,
        '[element.prototype]': window.customElements.get(tagName),
        '[elements]': elements,
    });

    for (const key of Object.keys(elements)) if (elements[key] instanceof HTMLElement) container.appendChild(elements[key]);

    document.body.appendChild(container);
}

HelloWorld.runDemo();
```

### hello-world.html
```html
<script defer> 
    require('./hello-world.tsx'); 
    require('./hello-world-demo.tsx');
</script>
```

### index.ts
```ts
import './components/hello-world.html';
```

### index.html
```html
<head>
    <script> /* Load webcomponentsjs polyfill if browser does not support native Web Components </script>
</head>
<body>
    <script src="app.js" defer></script>
</body>
```

## Configuration

### tsconfig.json
```json
    "compilerOptions": {
        "module": "commonjs",
        "target": "es6",
        "jsx": "react",
        "jsxFactory": "createElement",
        "sourceMap": true,
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true,
        "lib": ["es2017"]
    },
```

### webpack.config.js
```js
var webpack = require('webpack');

module.exports = {
    entry: './index.ts',
    output: { filename: 'app.js', },
    module: {
        loaders: [
            { test: /\.tsx?$/, loader: 'ts-loader' },
            { test: /\.html$/, loader: 'wc-loader', }
        ]
    },
    resolve: { extensions: ['.ts', '.tsx', 'js'] },
    plugins: [ new webpack.optimize.UglifyJsPlugin({ sourceMap: true, mangle: false, beautify: false }) ],
    devtool: 'source-map'
}
```

After using the UglifyJS plugin, the `app.js` bundle that was only 80.4 kB and this included Polymer, Polymer.Element, the NerdyComponents layer and the HelloWorld component.

## What's next?

Getting from source to this bundle is only ideal for development purposes and makes it possible to benefit from things like hot module replacement and source maps, however, this may not be the best place to be for publishing reusable components.

More work has to be done to try to generate a different output, possibly transpiling to standalone and fully-encapsulated importable HTML modules and type definitions files.

* Further exploring the notion that web components can be authored JSX/TSX by better optimizing TypeScript (or maybe Babel).
* Devising a new type of bundling plugin that will take those abstractions and transpile them into standards-compliant HTML/CSS/JS files with proper decelarative references to frameworks and dependencies (for Webpack and other bundling tools).

## Resources

#### Working Branch

[NerdyStackClient#feature/Nerdy_Components_Prototype_1](https://github.com/daflair/nerdy-stack-client/tree/feature/Nerdy_Components_Prototype_1)

#### CodePen

[NerdyComponents: Implementing Polymer 2.0 Components using TypeScript, JSX and Webpack](http://codepen.io/daflair/pen/bgyJaJ/)

#### Gist

[NerdyComponents: Implementing Polymer 2.0 Components using TypeScript, JSX and Webpack.](https://gist.github.com/daflair/ccaf74520480cfb8f7979e337d905f3f)