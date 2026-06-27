<template>
  

  <div v-if="!isLoggedIn" class="container">
    <h2> Login Box</h2>
    <br>
    <form @submit.prevent="login"> 

        <div> 
          <label> Password: </label>
          <input type="password" v-model="password" placeholder="Enter password" autocomplete="current-password" required/>

        </div>

      <button type="submit"> Login </button>
    </form>
    <p v-if="errorMessage" class="error"> {{ errorMessage }}</p>
  </div>

  <div v-if="isLoggedIn" class="container success">

    <h2> Login Successful</h2>
    <p> You have successfully logged in</p>
    <h2> Books </h2>
    <BookBox :books=books />

  </div>
  
 
</template>

<script>
import BookBox from './components/BookBox.vue';

export default {
  name: 'App',

  components: {
    BookBox
  },

  data(){
    return{
       books : [],
       password: '',
       isLoggedIn: false,
       errorMessage:''

    }
  },
  methods: {


     async login(){
          const res= await fetch("https://cis255.vercel.app/api",{

            method: 'POST',
            headers:{
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({ password: this.password })

          });

          // console.log(res);
          if(res.ok){
            
            const data = await res.json();
            this.books = data.books;
            console.log(this.books);

            this.isLoggedIn= true; 
            this.errorMessage='';
          }else{
            const error = await res.json()
            this.errorMessage = error.message || 'Login failed. Please try again.';
          }



     }
    
  },
  mounted() {
  this.password = "cardinals";
}

}
</script>
<style>
/* Import Google Font */
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300&display=swap');

 {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}


body {
  font-family: 'Montserrat', sans-serif;
}


.container {
  max-width: 90%;           
  margin: 30px auto;        
  overflow: auto;           
  min-height: 300px;        
  border: 0.3em solid black;
  padding: 10px;            
  border-radius: 5px;       
}


div {
  margin-bottom: 0.5em;
}


input {
  width: 100%;               
  padding: 10px;             
  margin: 10px 0;            
  border: 1px solid #ddd;   
  border-radius: 4px;        
}

/* Style for buttons */
button {
  width: 100%;                
  padding: 10px;              
  background-color: #4CAF50; 
  color: white;               
  border: none;               
  border-radius: 4px;         
  cursor: pointer;            
  font-size: 16px;            
}


button:hover {
  background-color: #45a049;  
}

.error {
  color: red;                 
  margin-top: 10px;           
}


.success {
  background-color: #d4edda;
  border-color: #28a745;    
  color: #155724;           
  text-align: center;        
}


.success h2 {
  color: #28a745;       
  margin-bottom: 15px;   
}
</style>