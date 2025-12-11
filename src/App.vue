<template>
<div class="p-6">
<h1>Uptime Monitor</h1>
<select v-model="selectedEmail" @change="onSelect">
<option value="">Select client email</option>
<option v-for="c in clients" :key="c.id" :value="c.email">{{ c.email }}</option>
</select>


<ul v-if="websites.length">
<li v-for="w in websites" :key="w.id">
<a href="#" @click.prevent="confirmVisit(w.url)" target="_blank">{{ w.url }}</a>
</li>
</ul>
</div>
</template>


<script>
import axios from 'axios'
export default {
data(){
return { clients: [], selectedEmail: '', websites: [] }
},
async created(){
const res = await axios.get('http://127.0.0.1:8000/api/clients')
this.clients = res.data
},
methods: {
async onSelect(){
if (!this.selectedEmail) { this.websites = []; return }

const client = this.clients.find(c => c.email === this.selectedEmail)
if (client && client.id) {
const res = await axios.get(`http://127.0.0.1:8000/api/clients/${client.id}`)
this.websites = res.data.websites || []
}
},
confirmVisit(url){
if (confirm(`You are about to visit ${url}. Do you want to continue?`)) {
window.open(url, '_blank')
}
}
}
}
</script>
