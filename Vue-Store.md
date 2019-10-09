通过 vuex + storejs 进行数据存储

npm install storejs -S

store.js 为跨浏览器 localStorage数据存储插件, 依赖 JSON 来序列化数据进行存储

在src目录下 新建store文件夹，其下新建state.js、actions.js、getters.js、mutations.js和index.js （把根目录下store.js 删除）

### state ：唯一数据源 
````
/**
 * 定义每页显示记录条数的下拉菜单选项
 * @type {Array}
 */
const pageSizes = [5, 10, 15, 20, 50, 100]

/**
 * pageSize：定义每页默认显示记录条数
 * @type {int}
 */
const pageSize = 10

/**
 * token
 * @type {string}
 */
const token = ''

/**
 * [user 用户登录信息]
 * @type {Object}
 */
const user = {
  userinfo: {},
  rules: []
}

const state = {
  pageSizes: pageSizes,
  pageSize: pageSize,
  token: token,
  user: user
}

export default state
````
### mutations ：进行状态更改的地方，并且它会接受 state 作为第一个参数
````
import state from './state'

// 导入LocalStorage的封装器，详细使用方式参考 Git上storejs
import LS from 'storejs'

// 定义数据仓库前缀，避免保存到LocalStorage中的数据节点冲突
var sysKeys = 'DB_VUE_VANTAPP_'

// mutations

/* 从本地存储读取数据 */
for (var item in state) {
  LS.get(sysKeys + item) ? state[item] = JSON.parse(LS.get(sysKeys + item)) : false
}

// 从组件中提交请求方法，写在此类下，注意保存时，一定要保存为json
const mutations = {
  setPageSize(state, payload) {
    state.pageSize = payload
    LS.set(sysKeys + 'pageSize', JSON.stringify(state.pageSize))
  },
  // 存储用户token
  setToken(state, payload) {
    state.token = payload
    LS.set(sysKeys + 'token', JSON.stringify(state.token))
  },
  // 存储用户信息
  setUserinfo(state, payload) {
    state.user = payload
    LS.set(sysKeys + 'user', JSON.stringify(state.user))
  }
}

export default mutations
````
### getters 过滤
````
const getters = {
  pageSizes: state => state.pageSizes,
  pageSize: state => state.pageSize,
  phone: state => state.user.userinfo.phone || '',
}

export default getters
````

### actions ：类似于 mutation
* Action 提交的是 mutation，而不是直接变更状态。
* Action 可以包含任意异步操作。
````
// 一个 store.dispatch 在不同模块中可以触发多个 action 函数。在这种情况下，只有当所有触发函数完成后，返回的 Promise 才会执行。
const actions = {
  setPageSize({ commit }, data) {
    commit('setPageSize', data)
  },
  // 存储用户TOKEN
  setToken({ commit }, data) {
    commit('setToken', data)
  },
  // 存储用户信息
  setUserinfo({ commit }, data) {
    commit('setUserinfo', data)
  }
}

export default actions
````
在index 中引入state、mutations 、getters、actions  创建 store 实例
````
import Vue from 'vue'
import Vuex from 'vuex'
import state from './state'
import mutations from './mutations'
import mutations from './getters'
import actions from './actions'

Vue.use(Vuex)

const store = new Vuex.Store({
  state,
  getters,
  mutations,
  actions
})

export default store
````
最后在mian.js vue实例中挂载
![](https://github.com/ZhouHongYao/wikiImg/blob/master/store/1.png)

项目庞大、逻辑繁杂时，就需要分割模块了。

在store文件夹下 新建module文件夹，其下新建模块js 列如tagsView.js
````
const tagsView = {
  state: {
    visitedViews: [],
    cachedViews: []
  },
  mutations: {
    ADD_VISITED_VIEW: (state, view) => {
      if (state.visitedViews.some(v => v.path === view.path)) return
      state.visitedViews.push(
        Object.assign({}, view, {
          title: view.meta.title || 'no-name'
        })
      )
    },
    ADD_CACHED_VIEW: (state, view) => {
      if (state.cachedViews.includes(view.name)) return
      if (!view.meta.noCache) {
        state.cachedViews.push(view.name)
      }
    }
  },
  actions: {
    addView({ dispatch }, view) {
      dispatch('addVisitedView', view)
      dispatch('addCachedView', view)
    },
    addVisitedView({ commit }, view) {
      commit('ADD_VISITED_VIEW', view)
    },
    addCachedView({ commit }, view) {
      commit('ADD_CACHED_VIEW', view)
    },
  }
}

export default tagsView
````
在index.js 中引入 
````
import tagsView from './modules/tagsView'
````
store中添加模块
````
const store = new Vuex.Store({
  modules: {
    tagsView
  },
  state,
  getters,
  mutations,
  actions
})
````
调用方法 
````
import { mapState, mapGetters } from "vuex"; //引入辅助函数
export default {
  data() {
    return {}
  },
  computed: {
    ...mapGetters(["phone"]),//返回 getter 的返回值[phone]
    ...mapState({ //返回 Vuex store 中的状态 state 
        token: state => state.token, 
       user: state => state.user
    })
    
  },
  created() {
    console.log(this.phone);  
    console.log(this.token);
  },
  methods: {
      login(){
          //dispatch提交
           this.$store.dispatch('setToken', rs.data.token).then(() => {
              this.getUserInfo()
            })
            //commit提交
            //this.$store.commit('setToken',rs.data.token);
      },
      getUserInfo(){
          this.$store.dispatch('setUserinfo', res.data).then(() => {
            this.$router.push('user')
          })
      }
  }
}
</script>
````
store 目录结构
````
└── store
    ├── index.js          # 我们组装模块并导出 store 的地方
    ├── actions.js        # 根级别的 action
    ├── mutations.js      # 根级别的 mutation
    ├── getters.js        # 根级别的 getters
    └── modules           
        └── tagsView.js
````


