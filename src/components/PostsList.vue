<template>
    <div class="post" v-for="post in posts" :post="post" :key="post.id">
        <div>
            <div><strong>Title:</strong>{{ post.title }}</div>
            <div><strong>Description:</strong>{{ post.body }}</div>
        </div>
    </div>
</template>

<script>
import axios from 'axios';
export default {
    data() {
        return {
            posts: []
        }
    },
    methods: {
        async fetchPosts() {
            try {
                this.isPostsLoading = true;
                const response = await axios.get('http://localhost/api/posts', {
                    params: {
                        _page: 1,
                        _limit: 15
                    }
                });
                this.posts = response.data.data;
            } catch(e) {
                alert("Error")
            } finally {
                this.isPostsLoading = false;
            }
        },
    },
    mounted() {
        this.fetchPosts()
    },
}
</script>

<style scoped>
</style>
