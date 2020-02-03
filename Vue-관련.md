## img src 동적으로 bind 하기
### v-bind 이용 
https://vuejs.org/v2/api/#v-bind
#### a.vue
```vue
<img v-bind:src="url" />
//짧게 <img :src="url" />
```
#### b.vue
```vue
<template>
<a-example url="../assets/image.png"></a-example>
</template>

<script>
import a from '../components/a'

  export default {
    components: {
      'a-example': a
    }
  }
</script>
```