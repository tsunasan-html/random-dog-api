<template>
  <div class="favorite">
    <h2 v-if="dogs.length === 0" class="empty-message">
      Your favorites list is empty
    </h2>
    <ul class="gallery">
      <li v-for="dog in dogs" :key="dog.id" class="gallery-item">
        <div class="img-wrapper">
          <img :src="dog.url" alt="" loading="lazy" />
          <button class="delete-btn" @click="deleteImg(dog.id)" aria-label="delete">
            <i class="fa-solid fa-trash"></i>
          </button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  props: {
    dogs: {
      type: Array,
      default: () => []
    }
  },
  methods: {
    deleteImg(id) {
      this.$emit("delete-img-id", id);
    }
  }
}
</script>

<style>
.empty-message {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
  font-size: 1.25rem;
  color: #111827;
  text-align: center;
}
.gallery {
  list-style: none;
  padding: 0;
  margin: 16px 0 0;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr)); 
  gap: 12px;
}
@media (min-width: 768px){
  .gallery {
    grid-template-columns: repeat(3, minmax(0, 1fr)); 
    gap: 16px;
  }
  .favorite {
    width: 100%;
    max-width: 1120px;
    margin: 0 auto;
  }
}

.gallery-item {
  background: #fff;
  border-radius: 16px;
  box-shadow: 0 6px 16px rgba(0,0,0,.08);
  overflow: hidden;
  position: relative;
}

.img-wrapper {
  position: relative;
  width: 100%;
  aspect-ratio: 1 / 1;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.delete-btn {
  position: absolute;
  top: 8px;
  right: 8px;
  background: rgba(0,0,0,0.6);
  border: none;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  color: #fff;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s ease;
}
</style>
