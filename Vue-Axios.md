Axios 是一个基于 promise 的 HTTP 库，可以用在浏览器和 node.js 中

### 执行 GET 请求
````
axios.get('/user', {
    params: {
      ID: 12345
    }
  })
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
  });

````
### 执行 POST 请求
````
axios.post('/user', {
    firstName: 'Fred',
    lastName: 'Flintstone'
  })
  .then(function (response) {
    console.log(response);
  })
  .catch(function (error) {
    console.log(error);
  });
````
### 执行多个并发请求
````
function getUserAccount() {
  return axios.get('/user/12345');
}

function getUserPermissions() {
  return axios.get('/user/12345/permissions');
}

axios.all([getUserAccount(), getUserPermissions()])
  .then(axios.spread(function (acct, perms) {
    // 两个请求现在都执行完成
  }));
````

Axios 封装 -  utils/fetch.js
src目录下新建 utils文件夹，其下新建 fetch.js
````
// 数据资源请求
import axios from 'axios'
import store from '@/store/index.js'
import { Toast } from 'vant'
import router from '@/router/index.js'
import qs from 'qs' // qs模块是防止跨域时，post请求转变成options请求

// 设置默认请求头 baseURL 可放在公共配置文件引入
axios.defaults.baseURL = process.env.NODE_ENV === 'development' ? '' : 'http://apicommontest.hongyantu.com'

// 请求拦截器
axios.interceptors.request.use(config => {
  return config
}, err => {
  return Promise.reject(err)
})

// 响应拦截器即异常处理
axios.interceptors.response.use(response => {
  return response
}, err => {
  if (err && err.response) {
    switch (err.response.status) {
      case 400:
        err.message = err.response.data || '错误请求'
        break
      case 401:
        err.message = err.response.data || '未授权，请重新登录'
        store.dispatch('setUserinfo', {})
        router.push({
          name: 'login'
        })
        break
      case 403:
        err.message = '您没有访问该内容的权限！'
        router.push({
          path: '/403'
        })
        break
      case 405:
        err.message = '数据接口不存在，请联系系统管理员进行排查！'
        break
      case 408:
        err.message = '数据请求超时，请检查您的网络是否有问题！'
        break
      case 500:
        err.message = '您请求的数据接口出错，请检查接口代码！'
        break
      case 501:
        err.message = '网络未实现'
        break
      case 502:
        err.message = '网络错误'
        break
      case 503:
        err.message = '服务不可用'
        break
      case 504:
        err.message = '网络超时'
        break
      case 505:
        err.message = 'http版本不支持该请求'
        break
      default:
        err.message = `连接错误${err.response.status}`
    }
  } else {
    err.message = '连接到服务器失败'
  }
  Toast.fail(err.message)

  return Promise.reject(err)
})

// 获取token
// function checktoken() {
//   let token
//   if (store && store.state.user && store.state.user.userinfo && store.state.user.userinfo.token) {
//     token = store.state.user.userinfo.token
//   }
//   return token
// }

axios.defaults.headers.post['Content-Type'] = 'application/x-www-form-urlencoded'
axios.defaults.headers.common['cache-control'] = 'no-cache'
axios.defaults.headers.common['X-Requested-With'] = 'XMLHttpRequest'

// qs处理输出类型
axios.defaults.transformRequest = [data => qs.stringify(data)]

export function fetch(options) {
  return new Promise((resolve, reject) => {
      // axios.defaults.headers.common['Authorization'] = checktoken()
    axios({
      url: options.url,
      data: options.data || null,
      method: options.method
    }).then((rs) => {
      if (rs.data && rs.data.data) {
        return resolve(rs.data.data)
      } else {
        reject({
          'err': rs.data ? rs.data : ''
        })
      }
    }).catch((err) => {
      reject({
        'err': err
      })
    })
  })
}

// get
export function fetch_get(options) {
    // axios.defaults.headers.common['Authorization'] = checktoken()
  return new Promise((resolve, reject) => {
    // 过滤筛选条件
    for (var val in options.params) {
      if (!options.params[val]) {
        delete options.params[val]
      }
    }
    axios({
      url: options.url,
      params: options.params || null,
      method: options.method,
      ifModified: true
    }).then((rs) => {
      if (rs.data && rs.data.data) {
        return resolve(rs.data.data)
      } else {
        reject({
          'err': rs.data ? rs.data : ''
        })
      }
    }).catch((err) => {
      reject({
        'err': err
      })
    })
  })
}
````

src目录下 新建 api文件夹
api文件夹下新建index.js
````
import { fetch, fetch_get } from '@/utils/fetch'

// post
export function modify(url, data) {
  return fetch({
    url: url,
    data: data,
    method: 'post'
  })
}

// get
export function read(url, data) {
  return fetch_get({
    url: url,
    params: data,
    method: 'get'
  })
}

````
api文件夹下新建 news 文件夹，其下新建index.js

````
/**
 * @author zhy 2019-10-08
 * @description 资讯-相关接口
 */
import { read } from '@/api'

export function newsList(params) { // 列表
  return read('/b2bapi?action=TuLiaoShe.GetNewsForzixun', params)
}
````
### 调用
````
<script>
import { newsList } from '@/api/news/index'
export default {
  data() {
    return {}
  },
  created() {
      this.getList()
  },
  methods: {
      getList(){
        newsList({
            perpage:10,
            page: 1
        })
        .then(rs => {
           console.log(rs) 
        })
        .catch(err => {
           console.log(err )
        })
      }
  }
}
</script>
````
### 目录结构
````
└── api                   # api 目录
    ├── news              # 子目录
        ├── index.js      # 具体相关接口
        └── search.js     # 具体相关接口
    └── index.js          # api 调用axios 封装 方法，分发不同调用事件[post、get 等]   
└── utils
    └── fetch.js          # axios 封装
````