<template>

<div class="bookbox"> 



    <div class="bookRow">

        <div v-for="book of books" :key="book.id" class="row-flex">
            
            <SingleBook :book=book /> 
        </div>
    </div>
</div>

</template>

<script>
import SingleBook from './SingleBook.vue';
export default {
  name: 'BookBox',
  props:{
    books: Array
  },
  components:{
    SingleBook
  }
};

</script>

<style scoped>
.bookbox{
    height: fit-content;
    margin: 0em;
    padding: 0em;
    background: lightskyblue;
    text-align: center;
}

.bookRow {
  display: flex;
  flex-wrap: wrap;
  
}

.row-flex {
  flex: 0 0 calc(33.333% - 10px);
  margin: 5px;
  background: #0600FF;
  color: white;
  padding: 15px;
  text-align: center;
  border-radius: 5px;
  box-sizing: border-box;
}
grid-template-columns: 1fr 1fr 1fr;
grid-template-rows: auto;
</style>