keep-alive是Vue提供的一个抽象组件，用来对组件进行缓存

在需要缓存的router-view组件上包裹keep-alive组件
````
<keep-alive>
   <!-- 所有路径匹配到的视图组件都会被缓存！ -->
   <router-view /> 
</keep-alive>
````

被keep-alive包含的组件，会多出两个生命周期的钩子:activated、deactivated

被keep-alive包含的组件不会被再次初始化，也就意味着不会重走生命周期函数

其被切换时组件的activated、deactivated这两个生命周期钩子函数会被执行

如果要在每次进入页面的时候获取最新的数据，需要在activated阶段获取数据，承担原来created钩子中获取数据的任务

2.1.0 版本后新增属性include 、exclude

Props：
* include - 字符串或正则表达式。只有名称匹配的组件会被缓存。
* exclude - 字符串或正则表达式。任何名称匹配的组件都不会被缓存。
* max - 数字。最多可以缓存多少组件实例。（ 2.5.0 新增）
````
<!-- 逗号分隔字符串 -->
<keep-alive include="a,b">
  <component :is="view"></component>
</keep-alive>

<!-- 正则表达式 (使用 `v-bind`) -->
<keep-alive :include="/a|b/">
  <component :is="view"></component>
</keep-alive>

<!-- 数组 (使用 `v-bind`) -->
<keep-alive :include="['a', 'b']">
  <component :is="view"></component>
</keep-alive>
````
### 如果只想要router-view里面的某个组件被缓存
````
// routes 配置
export default [
  {
    path: '/',
    name: 'home',
    component: Home,
    meta: {
      keepAlive: true // 需要被缓存
    }
  }, {
    path: '/profile',
    name: 'profile',
    component: Profile,
    meta: {
      keepAlive: false // 不需要被缓存
    }
  }
]
````
````
<keep-alive>
    <router-view v-if="$route.meta.keepAlive">
        <!-- 这里是会被缓存的视图组件，比如 Home！ -->
    </router-view>
</keep-alive>
<!-- 这里是不会被缓存的视图组件，比如 Profile！ -->
<router-view v-if="!$route.meta.keepAlive" />
````
### activated  ：keep-alive 组件激活时调用，该钩子在服务器端渲染期间不被调用。
### deactivated  ：keep-alive 组件停用时调用，该钩子在服务器端渲染期间不被调用。
生命周期图示
![](https://github.com/ZhouHongYao/wikiImg/blob/master/keepAlive/1.png)