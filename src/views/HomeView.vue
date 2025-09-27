<template>
    <div class="container">
      <h1 class="title">Random Dog</h1>

      <div class="actions">
        <button
          class="btn btn-outline"
          :disabled="!dogImg || isLoading || isDone"
          @click="emitFavorite">
          ★ Favorite
        </button>

        <button class="btn" :disabled="isLoading" @click="randomDogImg">
          Next Dog
        </button>
      </div>

      <div class="card">
        <div class="img-wrap">
          <transition name="fade">
            <img v-if="dogImg" :src="dogImg" class="dog-img" />
          </transition>
        
          <div v-if="isLoading" class="loading-overlay" aria-live="polite" aria-busy="true">
            <div class="loader" aria-hidden="true"></div>
            <span class="sr-only">Loading…</span>
          </div>
        
          <div v-if="isLoading && !dogImg" class="skeleton"></div>
        </div>
      </div>

      <p class="hint">Powered by dog.ceo</p>
    </div>

</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      dogImg: null,
      isLoading: false,
      isDone: false
    }
  },
  methods: {
    emitFavorite() {
      if (!this.dogImg) return;
      this.isDone = true;
      this.$emit('favorite', {
        id: this.dogImg,
        url: this.dogImg,
      });
    },
    async randomDogImg() {
      if (this.isLoading) return;
      this.isLoading = true;
      try {
        const url = "https://dog.ceo/api/breeds/image/random";
        const res = await fetch(url);
        const data = await res.json();
        this.dogImg = data.message;
      } catch (e) {
        console.error(e);
      }
      this.isLoading = false;
      this.isDone = false;
    }
  },
  mounted() {
    this.randomDogImg();
  }
}
</script>

<style>
*,
*::before,
*::after { box-sizing: border-box; }

html, body, #app {
  margin: 0;
  padding: 0;
  height: 100%;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #1f2937;
  background:
    radial-gradient(1200px 600px at 20% -10%, #f0f7ff 0%, transparent 60%) no-repeat,
    linear-gradient(180deg, #ffffff, #f7f9fc);
  display: grid;
  place-items: center;
  padding: 18px;
  min-height: 100vh;
}
@media (min-width: 768px){
  #app { padding: 24px; }
}

.container {
   text-align: center;
  }
@media (min-width: 768px){
  .container { width: min(92vw, 720px); }
}

.title {
  font-size: 28px;
  font-weight: 800;
  letter-spacing: 0.4px;
  margin: 0 0 16px;
}

.actions {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 12px;
  margin: 12px 0 20px;
  flex-wrap: wrap;
}

@media (max-width: 767px) {
  .actions {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }
  .actions .btn {
    width: 100%;
    height: 48px;
    font-size: 16px;
  }
}

@media (min-width: 768px) {
  .actions .btn {
    min-width: 160px;
    height: 44px;
    font-size: 15px;
  }
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 140px;
  height: 44px;
  padding: 0 16px;
  border: none;
  border-radius: 9999px;
  background: #111827;
  color: #fff;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 8px 24px rgba(17,24,39,0.15);
  transition: transform .06s ease, box-shadow .2s ease, opacity .2s ease;
}
.btn:hover { transform: translateY(-1px); }
.btn:active { transform: translateY(0); }
.btn:disabled {
  opacity: .6;
  cursor: not-allowed;
  box-shadow: 0 4px 16px rgba(17,24,39,0.08);
}

.btn-outline {
  background: #ffffff;
  color: #111827;
  border: 2px solid #111827;
}
.btn-outline:disabled {
  opacity: .5;
  cursor: not-allowed;
}

.card {
  margin: 20px auto 8px;
  padding: 12px;
  border-radius: 16px;
  background: #fff;
  box-shadow: 0 20px 40px rgba(16,24,40,0.12);
  display: grid;
  place-items: center;
}

.img-wrap {
  position: relative;
  width: 100%;
  max-width: 560px;
  display: grid;
  place-items: center;
}

.dog-img {
  width: 100%;
  max-width: 560px;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: 12px;
  user-select: none;
}
@media (max-width: 767px){
  .dog-img { 
    max-width: 100%;
    display: block;
   }
  .actions {
    margin: 12px 12px 20px 12px;
  }
}

.fade-enter-active, .fade-leave-active { transition: opacity .28s ease; }
.fade-enter, .fade-leave-to { opacity: 0; }

.loading-overlay {
  position: absolute;
  inset: 0;
  background: rgba(255,255,255,0.6);
  display: grid;
  place-items: center;
  z-index: 2;
  backdrop-filter: blur(1px);
}

.loader {
  width: 56px;
  height: 56px;
  border: 4px solid transparent;
  border-top-color: #9ca3af;
  border-right-color: #9ca3af;
  border-radius: 50%;
  animation: spin .7s linear infinite;
}

@keyframes spin { to { transform: rotate(360deg); } }

.skeleton {
  width: 100%;
  max-width: 560px;
  aspect-ratio: 4 / 3;
  border-radius: 12px;
  background: linear-gradient(90deg, #f2f4f7 25%, #e6eaf0 37%, #f2f4f7 63%);
  background-size: 400% 100%;
  animation: shimmer 1.2s ease-in-out infinite;
}
@keyframes shimmer {
  0% { background-position: 100% 0; }
  100% { background-position: 0 0; }
}

.hint {
  color: #6b7280;
  font-size: 12px;
  margin: 4px 0 0;
}
</style>
