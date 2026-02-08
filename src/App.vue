<template>
  <div id="app">
    <div class="container">
      <header class="header">
        <h1>{{ $t('app.title') }}</h1>
        <p class="subtitle">{{ $t('app.description') }}</p>
        <LanguageSwitcher />
      </header>
      
      <main class="main-content">
        <div class="stats-section">
          <h2>{{ $t('stats.title') }}</h2>
          <div class="stats-grid">
            <div class="stat-card">
              <div class="stat-value">{{ totalWorkouts }}</div>
              <div class="stat-label">{{ $t('stats.totalWorkouts') }}</div>
            </div>
            <div class="stat-card">
              <div class="stat-value">{{ totalDuration }} min</div>
              <div class="stat-label">{{ $t('stats.totalDuration') }}</div>
            </div>
            <div class="stat-card">
              <div class="stat-value">{{ totalCalories }}</div>
              <div class="stat-label">{{ $t('stats.totalCalories') }}</div>
            </div>
            <div class="stat-card">
              <div class="stat-value">{{ avgDuration }} min</div>
              <div class="stat-label">{{ $t('stats.avgDuration') }}</div>
            </div>
          </div>
        </div>
        
        <div class="workout-section">
          <div class="workout-form-container">
            <WorkoutForm 
              :workout="editingWorkout"
              @save="handleSaveWorkout"
              @cancel="cancelEdit"
            />
          </div>
          
          <div class="workout-list-container">
            <WorkoutList 
              :workouts="workouts"
              @edit="startEditWorkout"
              @delete="deleteWorkout"
            />
          </div>
        </div>
      </main>
      
      <footer class="footer">
        <p>{{ $t('app.title') }} &copy; {{ currentYear }}</p>
      </footer>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'
import WorkoutForm from './components/WorkoutForm.vue'
import WorkoutList from './components/WorkoutList.vue'

export default {
  components: {
    LanguageSwitcher,
    WorkoutForm,
    WorkoutList
  },
  setup() {

    const workouts = ref([])
    const editingWorkout = ref(null)


    onMounted(() => {
      const savedWorkouts = localStorage.getItem('fitness-workouts')
      if (savedWorkouts) {
        workouts.value = JSON.parse(savedWorkouts)
      }
    })


    const totalWorkouts = computed(() => workouts.value.length)

    const totalDuration = computed(() => {
      return workouts.value.reduce((sum, workout) => sum + workout.duration, 0)
    })

    const totalCalories = computed(() => {
      return workouts.value.reduce((sum, workout) => sum + workout.calories, 0)
    })

    const avgDuration = computed(() => {
      return totalWorkouts.value > 0 
        ? Math.round(totalDuration.value / totalWorkouts.value) 
        : 0
    })

    const currentYear = new Date().getFullYear()

    const handleSaveWorkout = (workoutData) => {
      if (workoutData.id) {
   
        const index = workouts.value.findIndex(w => w.id === workoutData.id)
        if (index !== -1) {
          workouts.value[index] = workoutData
        }
      } else {

        workoutData.id = Date.now() 
        workouts.value.push(workoutData)
      }
      
   
      saveToLocalStorage()
      
   
      editingWorkout.value = null
    }

    const startEditWorkout = (workout) => {
      editingWorkout.value = workout
    }

    const cancelEdit = () => {
      editingWorkout.value = null
    }

    const deleteWorkout = (id) => {
      workouts.value = workouts.value.filter(workout => workout.id !== id)
      saveToLocalStorage()
    }

    const saveToLocalStorage = () => {
      localStorage.setItem('fitness-workouts', JSON.stringify(workouts.value))
    }

    return {
      workouts,
      editingWorkout,
      totalWorkouts,
      totalDuration,
      totalCalories,
      avgDuration,
      currentYear,
      handleSaveWorkout,
      startEditWorkout,
      cancelEdit,
      deleteWorkout
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
  padding: 20px;
}

#app {
  max-width: 1200px;
  margin: 0 auto;
}

.container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.header {
  text-align: center;
  margin-bottom: 30px;
  padding: 20px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.header h1 {
  color: #2c3e50;
  margin-bottom: 10px;
  font-size: 2.5rem;
}

.subtitle {
  color: #7f8c8d;
  font-size: 1.1rem;
  margin-bottom: 20px;
}

.main-content {
  flex: 1;
}

.stats-section {
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  margin-bottom: 30px;
}

.stats-section h2 {
  color: #2c3e50;
  margin-bottom: 20px;
  padding-bottom: 10px;
  border-bottom: 2px solid #42b983;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.stat-card {
  background: linear-gradient(135deg, #42b983, #3aa876);
  color: white;
  padding: 20px;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.stat-value {
  font-size: 2rem;
  font-weight: bold;
  margin-bottom: 5px;
}

.stat-label {
  font-size: 0.9rem;
  opacity: 0.9;
}

.workout-section {
  display: grid;
  grid-template-columns: 1fr;
  gap: 30px;
}

@media (min-width: 992px) {
  .workout-section {
    grid-template-columns: 1fr 1fr;
  }
}

.workout-form-container,
.workout-list-container {
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.footer {
  text-align: center;
  padding: 20px;
  margin-top: 30px;
  color: #7f8c8d;
  font-size: 0.9rem;
}
</style>
