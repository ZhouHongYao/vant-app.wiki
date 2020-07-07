在根目录下创建 router 文件夹，创建路由 index.js

定义路由 创建 router 实例 

``````
import Vue from 'vue'
import Router from 'vue-router'
Vue.use(Router)

/* Layout */
import Layout from '@/views/layout/index'

export const constantRouterMap = [{
  path: '', // 匹配路径
  component: Layout, // 映射组件路径
  redirect: 'dashboard', // 重定向
  children: [{
    path: 'dashboard',
    component: () => import('@/views/dashboard/index'),
    name: 'dashboard',
    meta: {
      title: '面板'
    }
  }, {
    path: 'assort',
    name: 'assort',
    component: () => import('@/views/assort/index'),
    meta: { title: '分类' }
  }]
}, {
  path: '/login',
  name: 'login',
  component: () => import('@/views/login/index'),
  meta: {
    title: '登录'
  }
}]

export default new Router({
  mode: 'history', //默认 hash 模式，history：require service support
  routes: constantRouterMap
})
``````
注 ：一级路由除主路路 path : '' 外 ，其他需加 '/' （列如login路由） 。

在SRC目录下创建 路由拦截文件 permission.js

对登录状态、权限等判断，进行拦截、重定向操作

![](https://github.com/ZhouHongYao/wikiImg/blob/master/router/1.png)

在 mian.js 中引入 路由文件，路由拦截文件

创建和挂载根实例

![](https://github.com/ZhouHongYao/wikiImg/blob/master/router/2.png)

 App.vue 中添加渲染路径匹配到的视图组件 <router-view />

![](https://github.com/ZhouHongYao/wikiImg/blob/master/router/3.png)

### 路由 传值和获取参数
* 1.编程式的导航 router.push - 在 js 中调用 
* 2.声明式的导航 <router-link> - html 中使用
1. params 方式 
路由配置
````
{
     path: 'detail/:id',
     name: 'detail',
     component: () => import('@/views/news/detail'),
} 
````
传值
````
 <router-link :to="{ name: 'news', params: { : 123 }}">
    name 跳转 </router-link>
````
````
 this.$router.push({
    name: 'detail', //只能通过name 传值
    params: { id: 123 }
 })
````
  在detail 页面中 通过 this.$route.params.id 获取 id

2. query 方式
路由配置

````
 {
      path: 'detail',
      name: 'detail',
      component: () => import('@/views/news/detail'),
      props: (route) => ({ query: route.query.q }), // query 传值配置
      meta: { title: '资讯详情' }
 }
````
传值

````
<router-link :to="{ name: 'news', query: { id: 124 } }">
    name 跳转 </router-link>
<router-link :to="{ path: '/news/detail', query: { id: 124 } }">
    path 跳转 </router-link>
````
````
this.$router.push({
    name: 'detail',
    query: { id: 123 }
})
this.$router.push({
    path: '/news/detail',
    query: { : 123 }
})
````
  在detail 页面中 通过 this.$route.query.id 获取 id

### 扩展
当页面路由过多时，为方便后期维护可 按模块将路由拆分

路由文件下新建 modules 文件夹,其下 新建 news.js

````
import Layout from '@/views/layout/index'

const newsRouter = {
  path: 'news',
  name: 'news',
  component: Layout,
  redirect: { name: 'list' },
  meta: {
    title: '资讯'
  },
  children: [
    {
      path: 'list',
      name: 'list',
      component: () => import('@/views/news/list'),
      meta: { title: '资讯列表' }
    }, {
      path: 'detail',
      /* params 传值 路径配置
      * path : 'detail/:id' */
      name: 'detail',
      component: () => import('@/views/news/detail'),
      props: (route) => ({ query: route.query.q }), // query 传值配置
      meta: { title: '资讯详情' }
    }]
}

export default newsRouter
````
在主路由文件中 引入该文件 把 newsRouter 放进路由中
![](https://github.com/ZhouHongYao/wikiImg/blob/master/router/4.png)

### 动态过渡
给路由组件外添加 过渡&动画组件 使之每次切换路由有 相应动画效果
````
<transition>
  <router-view></router-view>
</transition> 
````
动态添加更多的路由 router.addRoutes(routes: Array<RouteConfig>)

一般用于 菜单权限控制

在路由index文件中 定义&抛出 动态路由数组
````
export const asyncRouterMap = [{
    path: '/admin',
    name: 'admin',
    redirect: { name: 'demo' },
    component: Layout,
    children: [{
        path: 'demo',
        name: 'demo',
        component: () => import('@/views/demo/index')
      }]
}]
````
在路由拦截文件中 permission.js 判断当前用户是否有查看该页面权限 过滤 asyncRouterMap ，再通 过router.addRoutes 方法把路由 添加进去

### 目录结构
````
└── router                # 路由目录
    ├── modules           # 路由子目录
        ├── news.js       # 子目录路由配置
    └── index.js          # 路由配置主入口   
└── permission.js         # 路由拦截
````