### .browserslistrc
````
> 1%
last 2 versions
not ie <= 8
````
### babel.config.js 
````
module.exports = {
  presets: ['@vue/app', [
    '@babel/preset-env',
    {
      'targets': {
        'node': '8.10'
      },
      'corejs': '3', // 声明corejs版本
      'useBuiltIns': 'usage'
    }
  ]],
  plugins: ['@babel/plugin-transform-runtime']
}
````
### main.js 
````
import '@babel/polyfil'
````
### vue.config.js
````
chainWebpack(config) {
    config.entry.app = ['@babel/polyfil', './src/main.js']
}
````

### package.json
````
"@babel/polyfill": "^7.7.0",

"core-js": "^3.4.1",

"babel-loader": "^8.0.6",

"@babel/plugin-transform-runtime": "^7.6.2",

"@vue/babel-plugin-transform-vue-jsx": "^1.1.2",

"babel-plugin-transform-object-rest-spread": "^6.26.0",
````

简单配置

### package.json

"babel-polyfill": "^6.26.0",

"core-js": "^3.4.1",

### main.js 
````
import 'babel-polyfil'
````

### vue.config.js
````
chainWebpack(config) {
    config.entry.app = ['babel-polyfil', './src/main.js']
}
````



