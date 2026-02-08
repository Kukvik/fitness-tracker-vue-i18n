<template>
  <div class="workout-form">
    <h2>{{ isEditing ? $t('form.editTitle') : $t('form.title') }}</h2>
    
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="type">{{ $t('form.type') }}</label>
        <select id="type" v-model="workoutData.type" required>
          <option value="">{{ $t('form.type') }}</option>
          <option value="cardio">{{ $t('workoutTypes.cardio') }}</option>
          <option value="strength">{{ $t('workoutTypes.strength') }}</option>
          <option value="yoga">{{ $t('workoutTypes.yoga') }}</option>
          <option value="hiit">{{ $t('workoutTypes.hiit') }}</option>
          <option value="other">{{ $t('workoutTypes.other') }}</option>
        </select>
      </div>
      
      <div class="form-group">
        <label for="duration">{{ $t('form.duration') }}</label>
        <input 
          type="number" 
          id="duration" 
          v-model.number="workoutData.duration" 
          min="1" 
          max="300" 
          required
        >
      </div>
      
      <div class="form-group">
        <label for="calories">{{ $t('form.calories') }}</label>
        <input 
          type="number" 
          id="calories" 
          v-model.number="workoutData.calories" 
          min="1" 
          required
        >
      </div>
      
      <div class="form-group">
        <label for="date">{{ $t('form.date') }}</label>
        <input 
          type="date" 
          id="date" 
          v-model="workoutData.date" 
          required
        >
      </div>
      
      <div class="form-group">
        <label for="notes">{{ $t('form.notes') }}</label>
        <textarea 
          id="notes" 
          v-model="workoutData.notes" 
          rows="3"
        ></textarea>
      </div>
      
      <div class="form-actions">
        <button type="submit" class="btn-save">
          {{ isEditing ? $t('form.update') : $t('form.save') }}
        </button>
        <button type="button" class="btn-cancel" @click="cancel">
          {{ $t('form.cancel') }}
        </button>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'WorkoutForm',
  props: {
    workout: {
      type: Object,
      default: null
    }
  },
  emits: ['save', 'cancel'],
  data() {
    return {
      isEditing: false,
      workoutData: {
        id: null,
        type: '',
        duration: 30,
        calories: 200,
        date: new Date().toISOString().split('T')[0],
        notes: ''
      }
    }
  },
  watch: {
    workout: {
      handler(newWorkout) {
        if (newWorkout) {
          this.isEditing = true
          this.workoutData = { ...newWorkout }
        } else {
          this.isEditing = false
          this.resetForm()
        }
      },
      immediate: true
    }
  },
  methods: {
    resetForm() {
      this.workoutData = {
        id: null,
        type: '',
        duration: 30,
        calories: 200,
        date: new Date().toISOString().split('T')[0],
        notes: ''
      }
    },
    handleSubmit() {
      this.$emit('save', { ...this.workoutData })
      if (!this.isEditing) {
        this.resetForm()
      }
    },
    cancel() {
      this.$emit('cancel')
      this.resetForm()
    }
  }
}
</script>

<style scoped>
.workout-form {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 30px;
}

.workout-form h2 {
  margin-top: 0;
  color: #333;
  border-bottom: 2px solid #42b983;
  padding-bottom: 10px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #555;
}

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #42b983;
}

.form-actions {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

.btn-save {
  background: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: 500;
}

.btn-save:hover {
  background: #3aa876;
}

.btn-cancel {
  background: #f5f5f5;
  color: #666;
  border: 1px solid #ddd;
  padding: 10px 20px;
  border-radius: 4px;
  cursor: pointer;
}

.btn-cancel:hover {
  background: #e9e9e9;
}
</style>