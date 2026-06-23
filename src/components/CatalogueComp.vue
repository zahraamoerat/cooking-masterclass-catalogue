<template>
  <div class="app-wrapper">
    <header class="app-header">
      <div class="header-content">
        <h1 class="logo">🍳 Cooking Masterclass</h1>
        <div class="wishlist-counter-badge">
          <span class="heart-icon">❤️</span> Wishlist: 
          <span class="counter-number">{{ wishlist.length }}</span>
        </div>
      </div>
    </header>

    <main class="catalogue-container">
      <h2 class="section-title">Available Workshops</h2>
      
      <div class="courses-grid">
        <div 
          v-for="course in courses" 
          :key="course.id" 
          class="course-card"
          :class="{ 'sold-out-card': !course.available }"
        >
          <div class="card-badge" :class="course.level.toLowerCase()">
            {{ course.level }}
          </div>

          <div class="card-content">
            <h3 class="course-title">{{ course.title }}</h3>
            <p class="chef-name">Hosted by <span>Chef {{ course.chef }}</span></p>
            
            <div class="course-meta">
              <span class="course-price">R{{ formatPrice(course.price) }}</span>
              <span v-if="!course.available" class="status-tag sold-out">Sold Out</span>
              <span v-else class="status-tag available">Available</span>
            </div>

            <button 
              v-if="course.available"
              @click="toggleWishlist(course.id)" 
              class="wishlist-btn"
              :class="{ 'in-wishlist': wishlist.includes(course.id) }"
            >
              {{ wishlist.includes(course.id) ? '❤️ Saved to Wishlist' : '🤍 Add to Wishlist' }}
            </button>
            
            <button v-else disabled class="wishlist-btn disabled-btn">
              Unavailable
            </button>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
export default {
  name: 'CatalogueComp',
  data() {
    return {
      // Clean local data setup 
      courses: [
        { id: 1, title: 'Artisanal Bread Baking', chef: 'Marco Pierre', price: 450, level: 'Beginner', available: true },
        { id: 2, title: 'Mastering French Pastries', chef: 'Dominique Ansel', price: 650, level: 'Advanced', available: true },
        { id: 3, title: 'Authentic Handmade Pasta', chef: 'Nadia Santini', price: 380, level: 'Beginner', available: false },
        { id: 4, title: 'Sushi Rolling Masterclass', chef: 'Jiro Ono', price: 890, level: 'Intermediate', available: true },
        { id: 5, title: 'Gourmet Plant-Based Cuisine', chef: 'Amanda Cohen', price: 520, level: 'Intermediate', available: true },
        { id: 6, title: 'The Ultimate Steakhouse Guide', chef: 'Gordon Ramsay', price: 750, level: 'Advanced', available: false }
      ],
      // Tracks the saved course IDs dynamically
      wishlist: []
    }
  },
  methods: {
    toggleWishlist(courseId) {
      const index = this.wishlist.indexOf(courseId);
      if (index === -1) {
        this.wishlist.push(courseId);
      } else {
        this.wishlist.splice(index, 1);
      }
    },
    formatPrice(value) {
      return value.toFixed(2);
    }
  }
}
</script>

<style scoped>
/* header */
.app-header {
  background-color: #ffffff;
  border-bottom: 1px solid #e2e8f0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1.25rem max(5vw, 1rem);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1a202c;
}

.wishlist-counter-badge {
  background-color: #1a202c;
  color: #ffffff;
  padding: 0.6rem 1.2rem;
  border-radius: 30px;
  font-weight: 600;
  font-size: 0.95rem;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}

.counter-number {
  color: #fc8181;
  font-weight: 800;
}

/* catalogue layout */
.catalogue-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem max(5vw, 1rem);
}

.section-title {
  font-size: 1.8rem;
  color: #2c3e50;
  margin-bottom: 2rem;
  font-weight: 600;
}

/* grid layout */
.courses-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
}

/* course card*/
.course-card {
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
  border: 1px solid #eef2f5;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
}

/* hover effects */
.course-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
}

.sold-out-card {
  opacity: 0.75;
}

.card-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: uppercase;
}

.card-badge.beginner { background: #e3f2fd; color: #0d47a1; }
.card-badge.intermediate { background: #fff3e0; color: #e65100; }
.card-badge.advanced { background: #fde8e8; color: #9b1c1c; }

.card-content {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.course-title {
  font-size: 1.25rem;
  color: #1a202c;
  margin: 0 0 0.5rem 0;
}

.chef-name {
  font-size: 0.9rem;
  color: #718096;
  margin-bottom: 1.5rem;
}

.chef-name span {
  font-weight: 600;
  color: #4a5568;
}

.course-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: auto;
  margin-bottom: 1.25rem;
}

.course-price {
  font-size: 1.4rem;
  font-weight: 700;
  color: #2d3748;
}

.status-tag {
  font-size: 0.8rem;
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-weight: 600;
}

.status-tag.available {
  background-color: #def7ec;
  color: #03543f;
}

.status-tag.sold-out {
  background-color: #fde8e8;
  color: #9b1c1c;
}

/* styling for the interactive buttons */
.wishlist-btn {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #e2e8f0;
  background-color: #ffffff;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.wishlist-btn:hover:not(:disabled) {
  background-color: #f7fafc;
  border-color: #cbd5e0;
}

.wishlist-btn.in-wishlist {
  background-color: #ffeef0;
  border-color: #feb2b2;
  color: #e53e3e;
}

.disabled-btn {
  background-color: #edf2f7;
  color: #a0aec0;
  cursor: not-allowed;
}
</style>