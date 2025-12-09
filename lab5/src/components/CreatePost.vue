<template>
  <div>
    <h2 class="text-secondary mb-3">Tạo bài viết mới</h2>
    <form @submit.prevent="submitPost">
      <div class="mb-3">
        <label for="postTitle" class="form-label">Tiêu đề bài viết</label>
        <input 
          v-model="title" 
          type="text" 
          id="postTitle" 
          class="form-control" 
          placeholder="Tiêu đề bài viết"
          required
        />
      </div>

      <div class="mb-3">
        <label for="postAuthor" class="form-label">Tên tác giả</label>
        <input 
          v-model="author" 
          type="text" 
          id="postAuthor" 
          class="form-control" 
          placeholder="Tên tác giả"
          required
        />
      </div>

      <div class="mb-3">
        <label for="postContent" class="form-label">Nội dung bài viết</label>
        <textarea 
          v-model="content" 
          id="postContent" 
          class="form-control" 
          rows="4" 
          placeholder="Nội dung bài viết"
          required
        ></textarea>
      </div>

      <button type="submit" class="btn btn-primary">
        Đăng bài
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref, defineEmits } from 'vue';

const emit = defineEmits(['add-post']);

const title = ref('');
const content = ref('');
const author = ref('');

const submitPost = () => {
  if (title.value && content.value && author.value) {
    const newPost = {
      title: title.value,
      content: content.value,
      author: author.value,
    };

    emit('add-post', newPost);

    // Reset fields
    title.value = '';
    content.value = '';
    author.value = '';
  }
};
</script>
