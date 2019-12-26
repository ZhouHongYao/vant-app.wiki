在store目录下，新建modules文件夹

modules下面新建user.ts 用户缓存模块

````
import { VuexModule, Module, Mutation, Action, getModule } from 'vuex-module-decorators'
import store from '@/store'

export interface IUserState {
  userInfo: {
    name: string | null
    nickName: string | null
    phone?: number | null
    sex?: number | null
    email?: string | null
    address?: string | null
    [propName: string]: any
  },
  roles: any[]
}

@Module({ dynamic: true, store, name: 'User' })
class User extends VuexModule implements IUserState {
  public userInfo = {
    name: null,
    nickName: null
  }
  public roles = []

  @Mutation
  private SET_USER(userInfo: any) {
    this.userInfo = userInfo
  }

  @Action
  public setUser(userInfo: any) {
    this.SET_USER(userInfo)
  }
}

export const UserModule = getModule(User)
````
在store目录下，新建index.ts 
````
import Vue from 'vue'
import Vuex from 'vuex'
import { IUserState } from './modules/user'

Vue.use(Vuex)

export interface IRootState {
  user: IUserState
}

// Declare empty store first, dynamically register all modules later.
export default new Vuex.Store<IRootState>({})
````
在页面获取、设置
````
<script lang="ts">
import { Component, Vue } from 'vue-property-decorator'
import { UserModule } from '@/store/modules/user'

@Component
export default class Dashboard extends Vue {
  activated() {
    this.set()
  }
  
  get userInfo() {
    return UserModule.userInfo
  }

  set() {
    const userInfo = {
      name: 'admin',
      nickName: 'admin'
    }
    UserModule.setUser(userInfo)
  }
}
</script>
````

