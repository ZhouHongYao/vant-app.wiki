https://sentry.io/signup/ 网站，进行注册。

安装 sentry 依赖
````
npm install --save @sentry/browser @sentry/integrations @sentry/tracing

npm install sentry-cli-binary -g
npm install --save-dev @sentry/webpack-plugin
````

将下面的代码拷到你的 main.js，放在 new Vue() 之前
````
import * as Sentry from "@sentry/browser";
import { Vue as VueIntegration } from "@sentry/integrations";
import { Integrations } from "@sentry/tracing";

Sentry.init({
  dsn: "xxxxx", // 这里是你的 dsn 地址，注册完就有
  integrations: [
    new VueIntegration({
      Vue,
      tracing: true,
      logErrors: true
    }),
    new Integrations.BrowserTracing(),
  ],

  // We recommend adjusting this value in production, or using tracesSampler
  // for finer control
  tracesSampleRate: 1.0,
});

````
左边的菜单栏选择 Settings -> Projects -> 点击自己的项目 -> Client Keys(DSN)

上传 sourcemap 

创建 auth token

项目根目录创建一个 .sentryclirc 文件（不要忘了在 .gitignore 把这个文件添加上，以免暴露 token）
````
[auth]
token=xxx

[defaults]
url=https://sentry.io/
org= 组织名
project=项目名
````

vue.config.js 中 添加和修改相关配置
````
const SentryWebpackPlugin = require('@sentry/webpack-plugin')
module.exports = {
    productionSourceMap: true,
    configureWebpack：{
      plugins: [
            new SentryWebpackPlugin({
                include: './dist', // 打包后的目录
                configFile: './sentryclirc',
                ignore: ['node_modules', 'vue.config.js', 'babel.config.js']
            })
        ],
     }
}
````



