Vue.js does support Typescript, but the vue cli does not offer an official template for Typescript yet. Because of that I´ve created my own template which is available under https://github.com/ValerianWeiss/vue-webpack-simple-ts.

To create such a  template or set Vue.js up to use it with Typescript you have to do the following steps. you can use any official templates which are coiming with the Vue cli. In this case the webpack-simple template was used.
First of all you have to include the module loader in the **_webpack.config.js_** to the rules array in the module object.
```js
...
 module: {
    rules: [
      {
        test: /\.tsx?$/,
        loader: 'ts-loader',
        exclude: /node_modules/,
        options: {
          appendTsSuffixTo: [/\.vue$/],
        }
...
```
You also have to add a definition file for the exports of the .ts files, which contains the following code.

```js
declare module '*.vue' {
  import Vue from 'vue';
  export default Vue;
}
```
The next steps which you have to do, are to change the existing Vue files and the main.js to Typescript. To do that just rename the **_main.js_** to **_main.ts_** and replace the Javascript code in the Vue files with your Typescript code. This could look like in the following example.
```js
<script lang="ts">
import Vue from 'vue';
import Component from 'vue-class-component';

@Component({
    components: {}
})
export default class App extends Vue {
    constructor() {
        super();
    }
}
</script>
```
The for the last step you have to add a Typescript project file (_**tsconfig.json**_) to your Vue project. In my template the following config is used.

```js
{
    "compilerOptions": {
        "outDir": "./build/",
        "sourceMap": true,
        "strict": true,
        "strictPropertyInitialization": false,
        "noImplicitReturns": true,
        "noImplicitAny": true,
        "module": "es2015",
        "moduleResolution": "node",   
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true,
        "target": "es5",
        "lib": [
          "es2016",
          "dom"
      ]
    },
    "include": [
        "./src/"
    ]
  }
```