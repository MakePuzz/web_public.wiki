### js初心者による Vue.js 開発において知っておいた方が良いこと一覧

1. 検索時は「JavaScript 〇〇」ではなく「Node 〇〇」などとすると良い
2. jsの関数定義は古い書き方と新しい書き方がある。これに限らず検索結果には古いものと新しいものが混在している点に注意。  

   古い書き方：
   ```js
   function hoge() {}
   ```
   新しい書き方：
   ```js
   hoge: () => {}
   ```
3. Vue.jsでは .vue ファイルにページ内容を記述していく。ここにhtmlやcssおよびjsの内容を記述する。htmlは`<template>`句，cssは`<style>`句，jsは`<script>`句で記述する。普通のjsと異なり行末のセミコロン「`;`」は不要
4. 新たなページ(.vue ファイル)を作成したら， routeの設定も必要。router.js に必要な情報を追記することでURLとページが紐づく。
5. jsの変数をhtml上で使用したい際は， `<template>`句では `{{hoge}}` と書き， `<script>`句では下記のように記述する。
   ```js
   export default {
     data () {
       return {
         hoge: "any object"
       }
     }
   }
   ```
6. jsの関数を.vue内で使用する際は、下記のように記述する（methods句に関数を定義し，それを`created()`や`mounted()`内で呼ぶ）：
   ```js
   export default {
     data () {
       return {
         hoge: "initial hoge"
       }
     },
     created () {
       //data()の変数が定義されてから呼ばれる
       console.log("created() has called")
     },
     mounted () {
       //vueファイルの情報が画面に表示されてから呼ばれる
       console.log("mounted() has called")
       this.hoge = myFunc()
     },
     methods: {
       myFunc: () => {return "replaced hoge")}
     }
   }
   ```
   `created()`や`mounted()`などがどのタイミングで呼ばれるのかについては，Vue.js のライフサイクルに関わる。[この記事(Qiita)](https://qiita.com/ksh-fthr/items/2a9f173c706ef6939f93)の表が参考になるだろう。
