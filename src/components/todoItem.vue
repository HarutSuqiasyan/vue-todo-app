<template>
    <div class="container">
        <div class="todo">
            <p>{{ todo.input }}</p>
            <p>{{ todo.year }}-{{ todo.month + 1 }}-{{ todo.day }}-{{ todo.hour }}:{{ todo.minute }}</p>
            <button @click="sendIndex">Delete</button>
        </div>
    </div>
</template>
<script setup>
const props = defineProps(['todo', 'index'])
const emit = defineEmits(['sendIndex'])
function sendIndex(){
    emit('delete',props.index)
}

</script>
<style scoped>
.todo{
    display: flex;
    align-items: center;
    width: 95%;
    height: 50px;
    border: 2px solid #0ea5e9;
    border-radius: 5px;
    background: #f0fbff;
    margin: 5px 0;
}
p{
    margin: 5px;
    color:#0ea5e9;
    line-height: 1
}
.container{
    display: flex;
    justify-content: center;
}
.todo:hover{
    transform: scale(1.03);
    transition: .4s;
    cursor: pointer;
}
button{
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 14px;
    height: 30px;

}
</style>
