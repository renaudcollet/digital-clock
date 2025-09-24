<template>
  <div class="digital-clock">
    <div class="clock-display">
      <div class="time-section">
        <div class="time-segment">
          <span class="time-value">{{ formattedTime.hours }}</span>
          <span class="time-label">Hours</span>
        </div>
        <div class="separator" :class="{ 'blink': showSeconds }">:</div>
        <div class="time-segment">
          <span class="time-value">{{ formattedTime.minutes }}</span>
          <span class="time-label">Minutes</span>
        </div>
        <div class="separator" :class="{ 'blink': showSeconds }" v-if="showSeconds">:</div>
        <div class="time-segment" v-if="showSeconds">
          <span class="time-value">{{ formattedTime.seconds }}</span>
          <span class="time-label">Seconds</span>
        </div>
        <div class="ampm" v-if="!use24Hour">
          {{ formattedTime.ampm }}
        </div>
      </div>
      
      <!-- Alarm Status Display -->
      <div class="alarm-status" v-if="alarmSet">
        <div class="alarm-info" :class="{ 'alarm-active': isAlarmRinging }">
          <span class="alarm-icon">🔔</span>
          <span>Alarm set for {{ formatAlarmTime }}</span>
          <button @click="cancelAlarm" class="btn-cancel">✕</button>
        </div>
      </div>
      
      <div class="date-section">
        <div class="date-display">
          {{ formattedDate.full }}
        </div>
        <div class="day-display">
          {{ formattedDate.day }}
        </div>
      </div>
    </div>
    
    <!-- Alarm Settings -->
    <div class="alarm-settings">
      <h3>Set Alarm</h3>
      <div class="alarm-inputs">
        <div class="time-inputs">
          <input 
            type="time" 
            v-model="alarmTime"
            :disabled="alarmSet"
            class="time-input"
          >
        </div>
        <div class="alarm-buttons">
          <button 
            @click="setAlarm"
            :disabled="alarmSet || !alarmTime"
            class="btn btn-set-alarm"
          >
            Set Alarm
          </button>
          <button 
            @click="cancelAlarm"
            :disabled="!alarmSet"
            class="btn btn-cancel-alarm"
          >
            Cancel Alarm
          </button>
        </div>
      </div>
    </div>
    
    <div class="clock-controls">
      <button 
        @click="toggleSeconds"
        class="btn btn-toggle"
      >
        {{ showSeconds ? 'Hide' : 'Show' }} Seconds
      </button>
      <button 
        @click="toggle24Hour"
        class="btn btn-toggle"
      >
        {{ use24Hour ? '12 Hour' : '24 Hour' }}
      </button>
      <button 
        @click="toggleTheme"
        class="btn btn-toggle"
      >
        {{ isDarkTheme ? 'Light' : 'Dark' }} Theme
      </button>
    </div>
    
    <!-- Alarm Modal -->
    <div v-if="isAlarmRinging" class="alarm-modal" @click="stopAlarm">
      <div class="alarm-content" @click.stop>
        <div class="alarm-animation">🔔</div>
        <h2>ALARM!</h2>
        <p>{{ formatAlarmTime }}</p>
        <button @click="stopAlarm" class="btn btn-stop-alarm">
          Stop Alarm
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DigitalClock',
  data() {
    return {
      currentTime: new Date(),
      intervalId: null,
      showSeconds: true,
      use24Hour: true,
      isDarkTheme: true,
      // Alarm properties
      alarmTime: '',
      alarmSet: false,
      isAlarmRinging: false,
      alarmAudio: null
    }
  },
  computed: {
    formattedTime() {
      const hours24 = this.currentTime.getHours();
      const minutes = this.currentTime.getMinutes();
      const seconds = this.currentTime.getSeconds();
      
      let hours = hours24;
      let ampm = '';
      
      if (!this.use24Hour) {
        ampm = hours24 >= 12 ? 'PM' : 'AM';
        hours = hours24 % 12;
        hours = hours ? hours : 12; // 0 should be 12
      }
      
      return {
        hours: hours.toString().padStart(2, '0'),
        minutes: minutes.toString().padStart(2, '0'),
        seconds: seconds.toString().padStart(2, '0'),
        ampm: ampm
      };
    },
    
    formattedDate() {
      const options = { 
        weekday: 'long', 
        year: 'numeric', 
        month: 'long', 
        day: 'numeric' 
      };
      
      const dayOptions = { weekday: 'long' };
      
      return {
        full: this.currentTime.toLocaleDateString('en-US', options),
        day: this.currentTime.toLocaleDateString('en-US', dayOptions)
      };
    },
    
    formatAlarmTime() {
      if (!this.alarmTime) return '';
      
      const [hours24, minutes] = this.alarmTime.split(':');
      let hours = parseInt(hours24);
      let ampm = '';
      
      if (!this.use24Hour) {
        ampm = hours >= 12 ? ' PM' : ' AM';
        hours = hours % 12;
        hours = hours ? hours : 12;
      }
      
      return `${hours.toString().padStart(2, '0')}:${minutes}${ampm}`;
    }
  },
  methods: {
    updateTime() {
      this.currentTime = new Date();
      this.checkAlarm();
    },
    
    toggleSeconds() {
      this.showSeconds = !this.showSeconds;
    },
    
    toggle24Hour() {
      this.use24Hour = !this.use24Hour;
    },
    
    toggleTheme() {
      this.isDarkTheme = !this.isDarkTheme;
    },
    
    setAlarm() {
      if (!this.alarmTime) return;
      
      this.alarmSet = true;
      this.isAlarmRinging = false;
      
      // Create audio for alarm (optional - uses system beep if no audio file)
      try {
        this.alarmAudio = new Audio('data:audio/wav;base64,UklGRnoGAABXQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQoGAACBhYqFbF1fdJivrJBhNjVgodDbq2EcBj+a2/LDciUFLIHO8tiJNwgZaLvt559NEAxQp+PwtmMcBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+DyvmkyBSuGzvPBcyUELIHO8tiJOQgZZrbt4ZxPEAxPqOPwtmQdBjiP2fLNeSsFJHfH8N2QQAoUXrPq66hWFApGnt/yv2kyBSuCzvPBcyUEK4DN8tiKOQgZZbPt4Z1PEAxOp+PwuGcdBzuAyf/ttGQdBjiP2fLNeSsFJHfH8N2QQAoUXrPq66hWFApGnt/yv2k');
      } catch (e) {
        console.log('Audio not supported');
      }
    },
    
    cancelAlarm() {
      this.alarmSet = false;
      this.isAlarmRinging = false;
      this.alarmTime = '';
      if (this.alarmAudio) {
        this.alarmAudio.pause();
        this.alarmAudio = null;
      }
    },
    
    stopAlarm() {
      this.isAlarmRinging = false;
      this.alarmSet = false;
      if (this.alarmAudio) {
        this.alarmAudio.pause();
        this.alarmAudio = null;
      }
    },
    
    checkAlarm() {
      if (!this.alarmSet || this.isAlarmRinging) return;
      
      const currentHours = this.currentTime.getHours().toString().padStart(2, '0');
      const currentMinutes = this.currentTime.getMinutes().toString().padStart(2, '0');
      const currentTimeString = `${currentHours}:${currentMinutes}`;
      
      if (currentTimeString === this.alarmTime) {
        this.triggerAlarm();
      }
    },
    
    triggerAlarm() {
      this.isAlarmRinging = true;
      
      // Play alarm sound
      if (this.alarmAudio) {
        this.alarmAudio.loop = true;
        this.alarmAudio.play().catch(e => {
          console.log('Audio play failed:', e);
        });
      }
      
      // Browser notification (if permission granted)
      if ('Notification' in window && Notification.permission === 'granted') {
        new Notification('Alarm!', {
          body: `Time: ${this.formatAlarmTime}`,
          icon: '🔔'
        });
      }
      
      // Vibrate if supported
      if ('vibrate' in navigator) {
        navigator.vibrate([200, 100, 200, 100, 200]);
      }
    }
  },
  
  mounted() {
    this.updateTime();
    this.intervalId = setInterval(this.updateTime, 1000);
    
    // Request notification permission
    if ('Notification' in window && Notification.permission === 'default') {
      Notification.requestPermission();
    }
  },
  
  beforeUnmount() {
    if (this.intervalId) {
      clearInterval(this.intervalId);
    }
    if (this.alarmAudio) {
      this.alarmAudio.pause();
    }
  }
}
</script>

<style scoped>
.digital-clock {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  color: white;
  font-family: 'Courier New', monospace;
  transition: all 0.3s ease;
}

.digital-clock {
  background: v-bind('isDarkTheme ? "linear-gradient(135deg, #2c3e50 0%, #34495e 100%)" : "linear-gradient(135deg, #ecf0f1 0%, #bdc3c7 100%)"');
  color: v-bind('isDarkTheme ? "white" : "#2c3e50"');
}

.clock-display {
  background: v-bind('isDarkTheme ? "rgba(0, 0, 0, 0.2)" : "rgba(255, 255, 255, 0.3)"');
  padding: 2rem;
  border-radius: 15px;
  backdrop-filter: blur(10px);
  margin-bottom: 2rem;
}

.time-section {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.time-segment {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 0 0.5rem;
}

.time-value {
  font-size: 3.5rem;
  font-weight: bold;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
  margin-bottom: 0.5rem;
  min-width: 80px;
}

.time-label {
  font-size: 0.8rem;
  opacity: 0.8;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.separator {
  font-size: 3.5rem;
  font-weight: bold;
  opacity: 0.7;
  margin: 0 0.5rem;
}

.separator.blink {
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 0.7; }
  51%, 100% { opacity: 0.2; }
}

.ampm {
  font-size: 1.5rem;
  font-weight: bold;
  margin-left: 1rem;
  opacity: 0.9;
}

.date-section {
  text-align: center;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  padding-top: 1rem;
}

.date-display {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
  opacity: 0.9;
}

.day-display {
  font-size: 1.5rem;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 2px;
  opacity: 0.8;
}

.clock-controls {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  padding: 0.8rem 1.2rem;
  border: none;
  border-radius: 25px;
  font-size: 0.9rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn-toggle {
  background: v-bind('isDarkTheme ? "linear-gradient(45deg, #3498db, #2980b9)" : "linear-gradient(45deg, #e74c3c, #c0392b)"');
  color: white;
}

.btn-toggle:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(52, 152, 219, 0.4);
}

/* Alarm settings styles */
.alarm-settings {
  background: v-bind('isDarkTheme ? "rgba(0, 0, 0, 0.2)" : "rgba(255, 255, 255, 0.3)"');
  padding: 1.5rem;
  border-radius: 15px;
  margin-bottom: 2rem;
  backdrop-filter: blur(10px);
}

.alarm-settings h3 {
  text-align: center;
  margin-bottom: 1rem;
  font-size: 1.2rem;
  opacity: 0.9;
}

.alarm-inputs {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.time-inputs {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.time-input {
  padding: 0.8rem;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-family: 'Courier New', monospace;
  background: v-bind('isDarkTheme ? "#34495e" : "#ecf0f1"');
  color: v-bind('isDarkTheme ? "white" : "#2c3e50"');
  text-align: center;
  min-width: 120px;
}

.time-input:disabled {
  opacity: 0.5;
}

.alarm-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  justify-content: center;
}

.btn-set-alarm {
  background: linear-gradient(45deg, #27ae60, #2ecc71);
  color: white;
}

.btn-cancel-alarm {
  background: linear-gradient(45deg, #e74c3c, #c0392b);
  color: white;
}

.alarm-status {
  margin-bottom: 1rem;
}

.alarm-info {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.8rem;
  border-radius: 25px;
  background: linear-gradient(45deg, #f39c12, #e67e22);
  color: white;
  font-weight: bold;
  position: relative;
}

.alarm-info.alarm-active {
  animation: pulse 1s infinite;
  background: linear-gradient(45deg, #e74c3c, #c0392b);
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.alarm-icon {
  font-size: 1.2rem;
}

.btn-cancel {
  background: rgba(255, 255, 255, 0.2);
  border: none;
  border-radius: 50%;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 0.8rem;
  margin-left: auto;
}

.btn-cancel:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* Alarm Modal */
.alarm-modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.alarm-content {
  background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
  padding: 3rem;
  border-radius: 20px;
  text-align: center;
  color: white;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
}

.alarm-animation {
  font-size: 4rem;
  animation: shake 0.5s infinite;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-10px); }
  75% { transform: translateX(10px); }
}

.alarm-content h2 {
  font-size: 2.5rem;
  margin: 1rem 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.alarm-content p {
  font-size: 1.5rem;
  margin-bottom: 2rem;
  opacity: 0.9;
}

.btn-stop-alarm {
  background: linear-gradient(45deg, #2ecc71, #27ae60);
  color: white;
  padding: 1rem 2rem;
  font-size: 1.2rem;
}

/* Responsive design */
@media (max-width: 768px) {
  .digital-clock {
    padding: 1rem;
  }
  
  .time-value {
    font-size: 2.5rem;
    min-width: 60px;
  }
  
  .separator {
    font-size: 2.5rem;
    margin: 0 0.25rem;
  }
  
  .ampm {
    font-size: 1.2rem;
    margin-left: 0.5rem;
  }
  
  .time-section {
    gap: 0.25rem;
  }
  
  .btn {
    padding: 0.6rem 1rem;
    font-size: 0.8rem;
  }
  
  .date-display {
    font-size: 1rem;
  }
  
  .day-display {
    font-size: 1.2rem;
  }
  
  .alarm-inputs {
    gap: 0.8rem;
  }
  
  .time-input {
    min-width: 100px;
    font-size: 1rem;
  }
  
  .alarm-buttons {
    flex-direction: column;
    align-items: center;
  }
  
  .alarm-content {
    margin: 1rem;
    padding: 2rem;
  }
  
  .alarm-content h2 {
    font-size: 2rem;
  }
  
  .alarm-content p {
    font-size: 1.2rem;
  }
}

@media (max-width: 480px) {
  .time-value {
    font-size: 2rem;
    min-width: 50px;
  }
  
  .separator {
    font-size: 2rem;
  }
  
  .time-section {
    flex-direction: column;
    gap: 1rem;
  }
  
  .time-segment {
    margin: 0;
  }
  
  .clock-controls {
    flex-direction: column;
    align-items: center;
  }
}
</style>