<template> 

    <div>
        
        
                <b>{{ book.title }}</b>
                <br>
                Year: {{ book.year }}
                <br>
                Published? {{ book.published }}



    </div>
</template>

<script>

export default {
  name: 'SingleBook',
  props:{
    book: Array
  }
};
</script>