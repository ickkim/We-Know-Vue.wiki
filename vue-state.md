### Single State Tree
* Vuex는 single state tree를 사용한다.
* this single object contains all your application level state and serves as the "single source of truth".
* 한 개 application에 오직 한 개의 store 사용. 

***

### this.$store.state.count 써야하는 이유.
아래 코드는 문제가 있다. 자식 component에서 저 store를 import 해야한다. 또한 mocking도 필요하다.(?)
this pattern causes the component to rely on the global store singleton. When using a module system, it requires importing the store in every component that uses store state, and also requires mocking when testing the component.
```javascript
// let's create a Counter component
const Counter = {
  template: `<div>{{ count }}</div>`,
  computed: {
    count () {
      return store.state.count
    }
  }
}
```
해결하려면 this.$store.state.count를 대신 쓴다. 그리고 vue component에 store 옵션을 추가한다.
Vuex provides a mechanism to "inject" the store into all child components from the root component with the store option (enabled by Vue.use(Vuex)):
```javascript
const app = new Vue({
  el: '#app',
  // provide the store using the "store" option.
  // this will inject the store instance to all child components.
  store,
  components: { Counter },
  template: `
    <div class="app">
      <counter></counter>
    </div>
  `
})
```

```javascript
const Counter = {
  template: `<div>{{ count }}</div>`,
  computed: {
    count () {
      return this.$store.state.count
    }
  }
}
```

