### Vuex란?

![Vuex Flow](https://raw.githubusercontent.com/vuejs/vuex/dev/docs/.vuepress/public/vuex.png))
* Vue.js 애플리케이션에서 상태 관리 패턴을 지원하는 library.
* 애플리케이션 내부의 모든 component들이 공유하는 중앙집중화된 상태 정보 저장소 역할을 한다.
* 각 component가 공유하는 상태 데이터는 전역에서 관리함
   * prop, event를 사용하지 않아도 됨.
   * 따라서, Vuex 사용시, 코드가 단순화되어 유지보수, 디버깅이 더 쉬워짐

### Vuex 구성 요소
1. 저장소 (store)
   * 애플리케이션의 상태를 중앙집중화하여 관리하는 컨테이너
   * (일반적인 전역객체와 다르게) 반드시 변이(mutation)을 통해서 저장소의 상태를 변경
1. 저장소 > 상태(State) 

2. 저장소 > 변이 (mutation)
   * 기존 상태를 유지하고, 새로운 값을 생성. (just like Array 객체의 filter 메소드)
   * 그래서 상태의 변화를 추적 가능. 시간 추적 디버깅 가능 (Time Travel Debuggging)
      * Vue devtools로 아래 예제에서 확인 (추가 예정)
   * 변이의 목적은 상태의 변화이고, 이와 관련 없는 작업은 Action을 정의하여 비즈니스 로직이 실행되게 하고, 그 결과를 변이 쪽으로 commit.
   * 변이는 **동기적인 작업**. 비동기 처리는 변이를 통해서 수행할 수 없다.
4. 저장소 > Action

+ 전체적 흐름: Vue component가 나타내는 UI는 store의 **state**를 반영. Vue component UI에서 발생하는 행위는 **Action**을 통해 외부API를 호출함. API 실행 결과는 **mutation**을 통해서 다시 **state**를 변화. 
+ one way 흐름으로 관리되어서, 상태 변화의 추적이 용이하며 예측할 수 있는 방법으로 상태를 변경 가능.

> Simplest example 1
```javascript

// Make sure to call Vue.use(Vuex) first if using a module system

const store = new Vuex.Store({
  state: {
    count: 0
  },
  mutations: {
    increment (state) {
      state.count++
    }
  }
})
```
사용하기
```javascript
store.commit('increment')

console.log(store.state.count) // -> 1
```

***

[most basic Vuex counter app](https://jsfiddle.net/vz4swyop/1/) 테스트하기
code 구성
> HTML
```
<div id="app">
  <p>{{ count }}</p>
  <p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
  </p>
</div>
```
> vue file
```javascript
// make sure to call Vue.use(Vuex) if using a module system

const store = new Vuex.Store({
  state: {
    count: 0
  },
  mutations: {
    increment: state => state.count++,
    decrement: state => state.count--
  }
})

new Vue({
  el: '#app',
  computed: {
    count () {
      return store.state.count
    }
  },
  methods: {
    increment () {
      store.commit('increment')
    },
    decrement () {
      store.commit('decrement')
    }
  }
})
```
