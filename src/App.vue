<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/favorite">Favorite</router-link> |
      <router-link to="/about">About</router-link>
    </nav>
    <router-view 
      @favorite="favorite"
      @delete-img-id="deleteImgId" 
      :dogs="dogArray"/>
  </div>
</template>

<script>
export default {
  data() {
    return {
      dogArray: []
    }
  },
  methods: {
    favorite(e) {
      this.dogArray.push(e);
    },
    deleteImgId(id) {
      this.dogArray = this.dogArray.filter(array => array.id !== id)
    }
  },
}
</script>
<style>
*,
*::before,
*::after {
  box-sizing: border-box;
}

html, body, #app {
  margin: 0;
  padding: 0;
  height: 100%;
}

nav {
  padding: 30px 30px 0 30px;
}

nav a {
  font-weight: bold;
  color: #111827;
}

nav a.router-link-exact-active {
  color: rgb(162, 141, 105);
}
</style>
