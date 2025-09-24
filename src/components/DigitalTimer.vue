<template>
  <div class="digital-timer">
    <div class="timer-display">
      <div class="time-segment">
        <span class="time-value">{{ formattedTime.hours }}</span>
        <span class="time-label">Hours</span>
      </div>
      <div class="separator">:</div>
      <div class="time-segment">
        <span class="time-value">{{ formattedTime.minutes }}</span>
        <span class="time-label">Minutes</span>
      </div>
      <div class="separator">:</div>
      <div class="time-segment">
        <span class="time-value">{{ formattedTime.seconds }}</span>
        <span class="time-label">Seconds</span>
      </div>
    </div>
    
    <div class="timer-controls">
      <button 
        @click="startTimer" 
        :disabled="isRunning"
        class="btn btn-start"
      >
        Start
      </button>
      <button 
        @click="pauseTimer" 
        :disabled="!isRunning"
        class="btn btn-pause"
      >
        Pause
      </button>
      <button 
        @click="resetTimer"
        class="btn btn-reset"
      >
        Reset
      </button>
    </div>
    
    <div class="timer-input">
      <label>Set Timer (minutes):</label>
      <input 
        type="number" 
        v-model="inputMinutes" 
        min="0" 
        max="999"
        :disabled="isRunning"
      >
      <button 
        @click="setCustomTime"
        :disabled="isRunning"
        class="btn btn-set"
      >
        Set
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DigitalTimer',
  data() {
    return {
      totalSeconds: 0,
      isRunning: false,
      intervalId: null,
      inputMinutes: 5
    }
  },
  computed: {
    formattedTime() {
      const hours = Math.floor(this.totalSeconds / 3600);
      const minutes = Math.floor((this.totalSeconds % 3600) / 60);
      const seconds = this.totalSeconds % 60;
      
      return {
        hours: hours.toString().padStart(2, '0'),
        minutes: minutes.toString().padStart(2, '0'),
        seconds: seconds.toString().padStart(2, '0')
      };
    }
  },
  methods: {
    startTimer() {
      if (this.totalSeconds <= 0) {
        this.setCustomTime();
      }
      
      this.isRunning = true;
      this.intervalId = setInterval(() => {
        if (this.totalSeconds > 0) {
          this.totalSeconds--;
        } else {
          this.timerFinished();
        }
      }, 1000);
    },
    
    pauseTimer() {
      this.isRunning = false;
      if (this.intervalId) {
        clearInterval(this.intervalId);
        this.intervalId = null;
      }
    },
    
    resetTimer() {
      this.pauseTimer();
      this.totalSeconds = 0;
    },
    
    setCustomTime() {
      this.totalSeconds = parseInt(this.inputMinutes) * 60;
    },
    
    timerFinished() {
      this.pauseTimer();
      alert('Time\'s up!');
    }
  },
  
  beforeUnmount() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
  }
}
</script>

<style scoped>
.digital-timer {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  color: white;
  font-family: 'Courier New', monospace;
}

.timer-display {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 2rem;
  background: rgba(0, 0, 0, 0.2);
  padding: 1.5rem;
  border-radius: 15px;
  backdrop-filter: blur(10px);
}

.time-segment {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 0 1rem;
}

.time-value {
  font-size: 3rem;
  font-weight: bold;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
  margin-bottom: 0.5rem;
}

.time-label {
  font-size: 0.8rem;
  opacity: 0.8;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.separator {
  font-size: 3rem;
  font-weight: bold;
  opacity: 0.7;
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 0.7; }
  51%, 100% { opacity: 0.2; }
}

.timer-controls {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.timer-input {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.timer-input label {
  font-weight: bold;
}

.timer-input input {
  width: 80px;
  padding: 0.5rem;
  border: none;
  border-radius: 8px;
  text-align: center;
  font-size: 1rem;
}

.btn {
  padding: 0.8rem 1.5rem;
  border: none;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-start {
  background: linear-gradient(45deg, #4CAF50, #45a049);
  color: white;
}

.btn-start:hover:not(:disabled) {
  background: linear-gradient(45deg, #45a049, #3d8b40);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(76, 175, 80, 0.4);
}

.btn-pause {
  background: linear-gradient(45deg, #FF9800, #F57C00);
  color: white;
}

.btn-pause:hover:not(:disabled) {
  background: linear-gradient(45deg, #F57C00, #E65100);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(255, 152, 0, 0.4);
}

.btn-reset {
  background: linear-gradient(45deg, #f44336, #d32f2f);
  color: white;
}

.btn-reset:hover:not(:disabled) {
  background: linear-gradient(45deg, #d32f2f, #b71c1c);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(244, 67, 54, 0.4);
}

.btn-set {
  background: linear-gradient(45deg, #2196F3, #1976D2);
  color: white;
}

.btn-set:hover:not(:disabled) {
  background: linear-gradient(45deg, #1976D2, #0D47A1);
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(33, 150, 243, 0.4);
}

/* Responsive design */
@media (max-width: 768px) {
  .digital-timer {
    padding: 1rem;
  }
  
  .time-value {
    font-size: 2rem;
  }
  
  .separator {
    font-size: 2rem;
  }
  
  .timer-controls {
    flex-wrap: wrap;
  }
  
  .btn {
    padding: 0.6rem 1rem;
    font-size: 0.9rem;
  }
}
</style>