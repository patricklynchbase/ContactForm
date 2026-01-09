<script setup>
import { reactive, ref } from 'vue';

//Form Fields
const formData = reactive({name: '', email: '', message: ''});
const errors = reactive({name: '', email: '', message: ''});
const submitted = ref(false);

//Validation Functions
function handleSubmit() {
  //Clear form
  submitted.value = false;
  errors.name = '';
  errors.email = '';
  errors.message = '';

  //Flag to check if form is valid
  let isValid = true;

  //checks if name is empty
  if (!formData.name) {
    errors.name = 'Name is required.';
    isValid = false;
  }

  //checks if email is valid, Follows XXXXXX@XXX.XXX
  const emailPattern = /\S+@\S+\.\S+/;
  if (!formData.email) {
    errors.email = 'Email is required.';
    isValid = false;
  } else if (!emailPattern.test(formData.email)) {
    errors.email = 'Email is invalid.';
    isValid = false;
  }

  //checks if message is empty
  if (!formData.message) {
    errors.message = 'Message is required.';
    isValid = false;    
  }

  if (isValid === false) {
    return;
  }

  //if no errors, submit the form
  submitted.value = true;
  console.log('Form submitted:', { ...formData });
  //Clear form
  formData.name = '';
  formData.email = '';
  formData.message = '';
}
</script>

<template>
 <div id="Contact-form">
  <form @submit.prevent="handleSubmit">
    <div>
      <label>Name:</label>
      <input v-model="formData.name" type="text" required />
      <span class="error" v-if="errors.name">{{ errors.name }}</span>  
    </div>

    <div>
      <label>Email:</label>
      <input v-model="formData.email" type="email" required />
      <span class="error" v-if="errors.email">{{ errors.email }}</span>
    </div>
    
    <div>
      <label>Message:</label>
      <textarea v-model="formData.message" required></textarea>
      <span class="error" v-if="errors.message">{{ errors.message }}</span>
    </div>

    <button type="submit">Submit</button>
  </form>
  <div v-if="submitted" class="success">
    Your message has been sent successfully!
  </div>

 </div>


</template>

<style scoped>
  #contact-form { max-width: 400px; margin: 2em auto; }
label { display: block; font-weight: bold; margin-top: 1em; }
input, textarea { width: 100%; padding: 0.5em; margin-top: 0.2em; }
.error { color: red; font-size: 0.9em; }
.success { margin-top: 1em; color: green; font-weight: bold; }
</style>
