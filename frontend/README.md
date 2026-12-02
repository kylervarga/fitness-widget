# Vue 3 + Vite

This template should help get you started developing with Vue 3 in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about IDE Support for Vue in the [Vue Docs Scaling up Guide](https://vuejs.org/guide/scaling-up/tooling.html#ide-support).


In-Class Fetch Error Fix

# vite.config.json
    import { fileURLToPath, URL } from 'node:url'

    import { defineConfig, loadEnv } from 'vite'
    import vue from '@vitejs/plugin-vue'
    import vueDevTools from 'vite-plugin-vue-devtools'

    // https://vite.dev/config/
    export default defineConfig(({mode}) => {
    const env = loadEnv(mode, process.cwd(), "GYMFIT_");

    return {
        plugins: [
        vue(),
        vueDevTools(),
        ],
        server: {
        proxy: {
            "/api": {
            target: "https://api.gymfit-api.com",
            changeOrigin: true,
            rewrite: (path) => path.replace(/^\/api/, ""),
            headers: { "X-API-KEY": env.GYMFIT_API_KEY},
            },
        },
        },
        resolve: {
        alias: {
            '@': fileURLToPath(new URL('./src', import.meta.url)),
        },
        },
    };
    })

# app.vue (inside script)
const exercise = ref(null)

const loading = ref(true)
const error = ref(null)

async function fetchExercises(url) {
  try{
    const response = await fetch(`/api/v2/exercises/squat-barbell`)
    
    if(!response.ok){
      throw new Error('Error fetching data')
    }

    exercise.value = await response.json()
    console.log(exercise.value)

    
  } catch(error) {
    /* console.error(error) */
    throw error

  } finally {
    loading.value = false
  }
}

onMounted(()=>{
  fetchExercises()
})
