<template>
  <div class="row">
    <div 
      v-for="(post, index) in posts" 
      :key="index"
      class="col-12 mb-4"
    >
      <div 
        class="card post-item shadow-sm"
        :class="{ 'border-warning border-3 highlighted-post': post.highlighted }"
        :style="{ backgroundColor: post.backgroundColor, color: post.textColor }"
      >
        <div class="card-body">
          <h3 class="card-title text-success">{{ post.title }}</h3>
          <h5 class="card-subtitle mb-2 text-danger">{{ post.author }}</h5>
          <p class="card-text">{{ post.content }}</p>
          
          <div class="mt-3">
            <button @click="toggleHighlight(post)" class="btn btn-sm btn-outline-secondary me-2">
              {{ post.highlighted ? 'Bỏ đánh dấu' : 'Đánh dấu' }}
            </button>
            <button @click="changeStyle(post)" class="btn btn-sm btn-outline-info">
              Đổi màu nền
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
  posts: {
    type: Array,
    required: true,
  },
});

// Hàm mẫu để thay đổi trạng thái (sử dụng tính năng reactivity của Vue)
const toggleHighlight = (post) => {
    post.highlighted = !post.highlighted;
};

const changeStyle = (post) => {
    // Đổi màu nền ngẫu nhiên
    const randomColor = '#' + Math.floor(Math.random()*16777215).toString(16).padStart(6, '0');
    post.backgroundColor = randomColor;
    // Đặt màu chữ trắng nếu màu nền tối, hoặc màu đen nếu màu nền sáng
    post.textColor = isDark(randomColor) ? '#fff' : '#333';
}

// Hàm kiểm tra màu tối/sáng (Đảm bảo chữ dễ đọc - bonus)
function isDark(hex) {
    const r = parseInt(hex.substring(1, 3), 16);
    const g = parseInt(hex.substring(3, 5), 16);
    const b = parseInt(hex.substring(5, 7), 16);
    // Tính Luminance (theo công thức Rec. 709)
    const luminance = (0.2126 * r + 0.7152 * g + 0.0722 * b) / 255;
    return luminance < 0.5;
}
</script>

<style scoped>
.post-item {
  border-radius: 8px;
  transition: all 0.3s ease;
}
.highlighted-post {
    border: 2px solid #ffc107 !important; /* Màu viền cảnh báo của Bootstrap */
}
</style>