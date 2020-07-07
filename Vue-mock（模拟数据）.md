### 安装mock
install mockjs

### 配置
新建文件夹 mock ，新建mock-server.js，新建 login.js

### login.js
````
const user = {
  account: 'admin',
  authGroup: [],
  group: 1,
  group_title: '超管员',
  name: '超级管理员',
  token: 'eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJ1aWQiOiIxIiwiZ3JvdXAiOjEsInZlcnNpb'
}

export default [
  {
    url: '/admin-api/login',
    type: 'post',
    res: user
  }
]
````

### mock-server.js
````
import Mock from 'mockjs'
import login from './login'
const mocks = [
  ...login
]
for (const i of mocks) {
  Mock.mock(new RegExp(i.url), i.type || 'get', () => {
    return i.res
  })
}
````
在页面调用 ‘/admin-api/login’方法时 mock就会拦截 返回 mock数据


