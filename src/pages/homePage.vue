<template>
    {{ title }}
    
    <button @click="loadTitle">
        Zagruzit dannye
    </button>
    <table>
        <tr>
            <td>ID</td>
            <td>Имя</td>
            <td>Фамилия</td>
            <td>Возраст</td>
        </tr>
        <tr
            v-for="user in users" 
            :key="user.id">
            <td>{{ user.id }}</td>
            <td>{{ user.firstname }}</td>
            <td>{{ user.secondname }}</td>
            <td>{{ user.age }}</td>
        </tr>
    </table>
    
    <form>
        <input 
            type="text" 
            placeholder="Имя" 
            v-model="firstname" />
        <input 
            type="text" 
            placeholder="Фамилия" 
            v-model="secondname" />
        <input 
            type="number" 
            placeholder="Возраст" 
            v-model ="age" />
        <button @click="addUser">Создать пользователя</button>
    </form>
</template>

<script>
import axios from 'axios';
    export default {
        data() {
            return {
                title: '',
                users: [
                    {
                        id: '',
                        users: [],
                        firstname: '',
                        secondname: '',
                        age: null
                    }
                ],
            }
        },
        methods: {
            async loadTitle() {
                const result = await axios.get('http://mysql.be/index.php')
                this.title = result.data.title
                this.users = result.data.users
            },
            async addUser() {
                const result = await axios.post('http://mysql.be/index.php', {
                    firstname: this.firstname,
                    secondname: this.secondname,
                    age: this.age
                })
            }
        }
    }
</script>

<style scoped>
    button {
        margin: 20px;
        padding: 10px;
        color: rgb(255, 255, 255);
        background-color: rgb(46, 163, 0);
        border-radius: 10px;
        font-size: 12px;
    } 

    table {
        border-collapse: collapse;
        background-color: rgb(179, 212, 255);
    }

    td {
        border: 1px solid black;
        padding: 5px;
        font-size: 14px;
        font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
    }

</style>