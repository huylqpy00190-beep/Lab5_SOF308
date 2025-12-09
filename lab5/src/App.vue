<template>
  <div id="app" class="container mt-4">
    <h1 class="text-center mb-4">📚 Lab 5</h1>

    <div class="mb-4 p-3 bg-light rounded shadow-sm">
      <h3 class="mb-3">Chọn Bài Tập:</h3>
      <div class="d-flex flex-wrap gap-2">
        <button 
          @click="currentBai = 'Bai1'" 
          :class="['btn', currentBai === 'Bai1' ? 'btn-primary' : 'btn-outline-primary']"
        >
          Bài 1: Data Binding
        </button>
        <button 
          @click="currentBai = 'Bai2'" 
          :class="['btn', currentBai === 'Bai2' ? 'btn-primary' : 'btn-outline-primary']"
        >
          Bài 2: v-model (Two-way Binding)
        </button>
        <button 
          @click="currentBai = 'Bai3'" 
          :class="['btn', currentBai === 'Bai3' ? 'btn-primary' : 'btn-outline-primary']"
        >
          Bài 3: Nhập & Hiển Thị Thông Tin
        </button>
        <button 
          @click="currentBai = 'Bai4'" 
          :class="['btn', currentBai === 'Bai4' ? 'btn-primary' : 'btn-outline-primary']"
        >
          Bài 4: Blog App (Class/Style Binding)
        </button>
      </div>
    </div>
    
    <hr/>

    <div class="card p-4 shadow-lg">
      <h2 class="text-info mb-3">Nội Dung Bài Tập</h2>
      
      <div v-if="currentBai === 'Bai1'">
        <h3 class="text-success">Bài 1: Data Binding và Reactivity</h3>
        <p class="fs-5">{{ message }}</p>
        <button class="btn btn-dark" @click="updateMessage">Thay đổi thông điệp</button>
      </div>

      <div v-else-if="currentBai === 'Bai2'">
        <h3 class="text-success">Bài 2: Two-way Data Binding với v-model</h3>
        <input v-model="userInput" placeholder="Nhập dữ liệu vào đây" class="form-control mb-2" />
        <p>Giá trị bạn nhập: <strong>{{ userInput }}</strong></p>
      </div>

      <div v-else-if="currentBai === 'Bai3'">
        <h3 class="text-success">Bài 3: Nhập và hiển thị thông tin cá nhân</h3>
        <div class="row">
          <div class="col-md-6">
            <h4 class="text-secondary">Thông tin cá nhân</h4>
            <div class="mb-3">
              <label class="form-label">Họ và Tên:</label>
              <input v-model="userInfo.name" type="text" class="form-control" placeholder="Nhập họ và tên" />
            </div>
            <div class="mb-3">
              <label class="form-label">Tuổi:</label>
              <input v-model.number="userInfo.age" type="number" class="form-control" placeholder="Nhập tuổi" />
            </div>
            <div class="mb-3">
              <label class="form-label">Email:</label>
              <input v-model="userInfo.email" type="email" class="form-control" placeholder="Nhập email" />
            </div>
          </div>
          
          <div class="col-md-6">
            <div class="info-display mt-3 p-3 bg-dark text-white rounded">
              <h4 class="text-warning">Thông tin đã nhập:</h4>
              <p><strong>Họ và Tên:</strong> {{ userInfo.name }}</p>
              <p><strong>Tuổi:</strong> {{ userInfo.age }}</p>
              <p><strong>Email:</strong> {{ userInfo.email }}</p>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="currentBai === 'Bai4'">
        <h3 class="text-success">Bài 4: Ứng dụng Blog (Class và Style Binding)</h3>
        
        <div class="card p-4 shadow-sm mb-4">
          <CreatePost @add-post="addPost" />
        </div>

        <h4 class="mb-3 text-primary">Danh sách bài viết</h4>
        <PostList :posts="posts" />
      </div>

      <div v-else class="text-center text-muted">
        <p class="fs-4">Vui lòng chọn một Bài tập từ thanh điều hướng ở trên.</p>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';
// Nhập 2 components của Bài 4
import CreatePost from './components/CreatePost.vue';
import PostList from './components/PostList.vue'; 

// Biến điều khiển việc hiển thị bài tập hiện tại
const currentBai = ref(null); // Mặc định không chọn bài nào

// --- Logic Bài 1: Data Binding ---
const message = ref('Thông điệp ban đầu');
const updateMessage = () => {
  message.value = 'Thông điệp đã được thay đổi!';
};

// --- Logic Bài 2: v-model ---
const userInput = ref('FPT');

// --- Logic Bài 3: Thông tin cá nhân ---
const userInfo = reactive({
  name: '',
  age: null,
  email: '',
});

// --- Logic Bài 4: Blog App ---
const posts = ref([
    { title: 'Bí kíp học Vue 3', content: 'Học Vue 3 với Composition API rất đơn giản và mạnh mẽ.', author: 'Admin', highlighted: true, backgroundColor: '#f0f9ff', textColor: '#0c4a6e' }
]);

const addPost = (newPost) => {
  posts.value.unshift({ 
    ...newPost,
    // Thêm logic binding mẫu cho Bài 4
    highlighted: newPost.title.length > 20, 
    backgroundColor: '#fff0f0', 
    textColor: '#9a3412' 
  });
};
</script>

<style>
#app {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
}
</style>
