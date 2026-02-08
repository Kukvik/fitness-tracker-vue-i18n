<template>
  <div class="workout-list">
    <h2>{{ $t('workouts.title') }}</h2>
    
    <div v-if="workouts.length === 0" class="empty-state">
      <p>{{ $t('workouts.empty') }}</p>
    </div>
    
    <div v-else>
      <div class="workout-item" v-for="workout in workouts" :key="workout.id">
        <div class="workout-type">
          <span class="type-badge" :class="workout.type">
            {{ getWorkoutTypeLabel(workout.type) }}
          </span>
        </div>
        
        <div class="workout-details">
          <div class="workout-meta">
            <span class="duration">
              ⏱️ {{ workout.duration }} {{ $t('workouts.duration') }}
            </span>
            <span class="calories">
              🔥 {{ workout.calories }} {{ $t('workouts.calories') }}
            </span>
            <span class="date">
              📅 {{ formatDate(workout.date) }}
            </span>
          </div>
          
          <div v-if="workout.notes" class="workout-notes">
            {{ workout.notes }}
          </div>
        </div>
        
        <div class="workout-actions">
          <button @click="editWorkout(workout)" class="btn-edit">
            {{ $t('buttons.edit') }}
          </button>
          <button @click="deleteWorkout(workout.id)" class="btn-delete">
            {{ $t('buttons.delete') }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WorkoutList',
  props: {
    workouts: {
      type: Array,
      required: true
    }
  },
  emits: ['edit', 'delete'],
  methods: {
    getWorkoutTypeLabel(type) {
      const types = {
        cardio: this.$t('workoutTypes.cardio'),
        strength: this.$t('workoutTypes.strength'),
        yoga: this.$t('workoutTypes.yoga'),
        hiit: this.$t('workoutTypes.hiit'),
        other: this.$t('workoutTypes.other')
      }
      return types[type] || type
    },
    formatDate(dateString) {
      const date = new Date(dateString)
      return date.toLocaleDateString()
    },
    editWorkout(workout) {
      this.$emit('edit', workout)
    },
    deleteWorkout(id) {
      if (confirm(this.$t('messages.deleted'))) {
        this.$emit('delete', id)
      }
    }
  }
}
</script>

<style scoped>
.workout-list h2 {
  color: #333;
  border-bottom: 2px solid #42b983;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

.empty-state {
  text-align: center;
  padding: 40px;
  background: #f9f9f9;
  border-radius: 8px;
  color: #666;
}

.workout-item {
  display: flex;
  align-items: center;
  padding: 15px;
  background: white;
  border-radius: 8px;
  margin-bottom: 15px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  transition: transform 0.2s;
}

.workout-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.workout-type {
  flex: 0 0 120px;
}

.type-badge {
  display: inline-block;
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
  color: white;
}

.type-badge.cardio {
  background: #42b983;
}

.type-badge.strength {
  background: #647eff;
}

.type-badge.yoga {
  background: #ff7c5c;
}

.type-badge.hiit {
  background: #ff4757;
}

.type-badge.other {
  background: #a55eea;
}

.workout-details {
  flex: 1;
  padding: 0 20px;
}

.workout-meta {
  display: flex;
  gap: 20px;
  margin-bottom: 8px;
  color: #666;
  font-size: 14px;
}

.workout-notes {
  color: #555;
  font-style: italic;
  padding-top: 5px;
  border-top: 1px dashed #eee;
}

.workout-actions {
  display: flex;
  gap: 10px;
}

.btn-edit {
  background: #647eff;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn-edit:hover {
  background: #4d6bfa;
}

.btn-delete {
  background: #ff4757;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn-delete:hover {
  background: #ff3742;
}
</style>