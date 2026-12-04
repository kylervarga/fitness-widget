<script setup>
// Vue functions
import {ref, onMounted } from "vue"

// API base url 
const base_url = "https://api.gymfit-api.com/v2/";
const API_KEY = import.meta.env.GYMFIT_API_KEY

const exercises = ref([]);

// Fetch excersise data from GymFit API
const searchQuery = ref('');
const selectMuscle = ref('');
const selectEquipment = ref('');
const selectedCategory = ref('');
const selectedDifficulty = ref('');

// API filter options
const muscleGroups = ref([]);
const equipmentOptions = ref([]);
const categories = ref([]);

// API filter options
const muscleGroups = ref([]);
const equipmentOptions = ref([]);
const categories = ref([]);

// search status
const isLoading = ref(false);
const errorMessage = ref('');
const hasSearched = (false);

let searchTimer;
let suggestionRequest = 0;

// create reusabel API function 
async function fetchAPI(endpoint) {
  const response = await fetch(`/api/v2/${endpoint}`)
  
  if (!response.ok) {
    throw new Error('API error: ${response.status}')
  }
  const data = await response.json

  return data;
}


// Fetch exercise data from GymFit API
/* async function fetchExercises(){
    try{
    const response = await fetch(`/api/v2/exercises/squat-barbell`)
    
    if(!response.ok){
      throw new Error('Error fetching data')
    }

    exercise.value = await response.json()
    console.log(exercise.value)

    
  } catch(error) {
    console.error(error)
    throw error

  } finally {
    loading.value = false
  }
}

onMounted(()=>{
  fetchExercises()
})
*/

</script>


<template>
  <h1>Fitness Widget</h1>
  <p v-if="loading">Loading...</p>
  <p v-else-if="error">{{ error }}</p>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
  <p>{{ exercise }}</p>
</template>
