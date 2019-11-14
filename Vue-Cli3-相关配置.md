### Node 版本要求
Vue CLI 需要 Node.js 8.9 或更高版本 

### 全局安装 安装
npm install -g @vue/cli

### 新建项目 // vue-cli3
vue create hello-world

![](https://github.com/ZhouHongYao/wikiImg/blob/master/cli3/1.png)

你可以选默认的包含了基本的 Babel + ESLint 设置的 preset，也可以选“手动选择特性”来选取需要的特性。

![](https://github.com/ZhouHongYao/wikiImg/blob/master/cli3/2.png)

1.在选择 CSS 预处理器后会提示选择哪一种预处理器：

Scss/Sass

Less

Stylus

2.以及 eslint 规范的选择：

ESLint with error prevention only

ESLint + Airbnb config

ESLint + Standard config

ESLint + Prettier

3.最后选择 Babel，PostCSS，ESLint 等自定义配置的存放位置：

In dedicated config files

In package.json

选择好后，可以把以上配置存储为预设值，以后通过 vue-cli 创建的其他项目将都采用刚才的配置。

确定后，等待下载依赖模块

### 启动项目
cd my-project 

npm run serve  

### vue.config.js 文件配置 
配置参考https://cli.vuejs.org/zh/config/

根目录下添加vue.config.js文件 设置本地开发代理

````
'use strict'
const path = require('path')

function resolve(dir) {
  return path.join(__dirname, dir)
}

// If your port is set to 80,
// use administrator privileges to execute the command line.
// For example, Mac: sudo npm run
// You can change the port by the following method:
// port = 9527 npm run dev OR npm run dev --port = 9527
const port = process.env.port || process.env.npm_config_port || 9527 // dev port

// All configuration item explanations can be find in https://cli.vuejs.org/config/
module.exports = {
  /**
   * You will need to set publicPath if you plan to deploy your site under a sub path,
   * for example GitHub Pages. If you plan to deploy your site to https://foo.github.io/bar/,
   * then publicPath should be set to "/bar/".
   * In most cases please use '/' !!!
   * Detail: https://cli.vuejs.org/config/#publicpath
   */
  publicPath: '/',
  outputDir: 'dist',
  assetsDir: 'static',
  lintOnSave: process.env.NODE_ENV === 'development',
  productionSourceMap: false,
  devServer: {
    port: port,
    open: true,
    overlay: {
      warnings: false,
      errors: true
    },
    proxy: {
      // detail: https://cli.vuejs.org/config/#devserver-proxy
      '/commonapi': { // 遇见/commonapi才做代理
        target: `http://apicommontest.hongyantu.com`, // 要访问的跨域的域名
        changeOrigin: true // 开启代理
        // ws:true, // 是否启用websockets
        // pathRewrite: { // commonapi 重写为 commonapi
        //   '^/commonapi': 'commonapi'
        // }
      }
    }
  },
  configureWebpack: {
    // provide the app's title in webpack's name field, so that
    // it can be accessed in index.html to inject the correct title.
    name: 'my-project',
    resolve: {
      alias: {
        '@': resolve('src')
      }
    }
  },
  chainWebpack(config) {
    config.plugins.delete('preload') // TODO: need test
    config.plugins.delete('prefetch') // TODO: need test

    // set svg-sprite-loader
    config.module
      .rule('svg')
      .exclude.add(resolve('src/icons'))
      .end()
    config.module
      .rule('icons')
      .test(/\.svg$/)
      .include.add(resolve('src/icons'))
      .end()
      .use('svg-sprite-loader')
      .loader('svg-sprite-loader')
      .options({
        symbolId: 'icon-[name]'
      })
      .end()

    // set preserveWhitespace
    config.module
      .rule('vue')
      .use('vue-loader')
      .loader('vue-loader')
      .tap(options => {
        options.compilerOptions.preserveWhitespace = true
        return options
      })
      .end()

    config
      // https://webpack.js.org/configuration/devtool/#development
      .when(process.env.NODE_ENV === 'development',
        config => config.devtool('cheap-source-map')
      )

    config
      .when(process.env.NODE_ENV !== 'development',
        config => {
          config
            .plugin('ScriptExtHtmlWebpackPlugin')
            .after('html')
            .use('script-ext-html-webpack-plugin', [{
            // `runtime` must same as runtimeChunk name. default is `runtime`
              inline: /runtime\..*\.js$/
            }])
            .end()
          config
            .optimization.splitChunks({
              chunks: 'all',
              cacheGroups: {
                libs: {
                  name: 'chunk-libs',
                  test: /[\\/]node_modules[\\/]/,
                  priority: 10,
                  chunks: 'initial' // only package third parties that are initially dependent
                },
                elementUI: {
                  name: 'chunk-elementUI', // split elementUI into a single package
                  priority: 20, // the weight needs to be larger than libs and app or it will be packaged into libs or app
                  test: /[\\/]node_modules[\\/]_?element-ui(.*)/ // in order to adapt to cnpm
                },
                commons: {
                  name: 'chunk-commons',
                  test: resolve('src/components'), // can customize your rules
                  minChunks: 3, //  minimum common number
                  priority: 5,
                  reuseExistingChunk: true
                }
              }
            })
          config.optimization.runtimeChunk('single')
        }
      )
  }
}

````

### 根目录下添加build目录其下添加index.js文件

````
const { run } = require('runjs')
const chalk = require('chalk')
const config = require('../vue.config.js')
const rawArgv = process.argv.slice(2)

const args = rawArgv.join(' ')

if (process.env.npm_config_preview || rawArgv.includes('--preview')) {
  const report = rawArgv.includes('--report')

  run(`vue-cli-service build ${args}`)

  const port = 9527
  const publicPath = config.publicPath

  var connect = require('connect')
  var serveStatic = require('serve-static')
  const app = connect()

  app.use(
    publicPath,
    serveStatic('./dist', {
      index: ['index.html', '/']
    })
  )

  app.listen(port, function() {
    // eslint-disable-next-line no-console
    console.log(chalk.green(`> Preview at  http://localhost:${port}${publicPath}`))
    if (report) {
      // eslint-disable-next-line no-console
      console.log(chalk.green(`> Report at  http://localhost:${port}${publicPath}report.html`))
    }
  })
} else {
  run(`vue-cli-service build ${args}`)
}
````
### package.json 文件配置

![](https://github.com/ZhouHongYao/wikiImg/blob/master/cli3/3.png)
添加依赖，设置运行命令    npm install

### 本地运行
npm run dev

### 打包正式环境
npm run build:prod

### 打包预发布环境
npm run build:stage

npm run preview
运行之后你就可以在 http://localhost:9527/report.html 页面看到具体的体积分布

### 检测代码 【根据根目录下 .eslintrc.js 文件中 eslint 规则】
npm run lint 

![](https://github.com/ZhouHongYao/wikiImg/blob/master/cli3/4.png)

### 项目结构
![](https://github.com/ZhouHongYao/wikiImg/blob/master/cli3/5.png)
