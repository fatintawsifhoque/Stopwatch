<template>
  <section
    class="h-screen w-screen flex flex-col items-center justify-center bg-linear-to-br from-[#410548] to-[#210328] relative overflow-hidden p-4 sm:p-6"
  >
    <!-- Animated background elements -->
    <div class="absolute inset-0 overflow-hidden pointer-events-none">
      <div class="absolute top-1/4 left-1/4 w-32 sm:w-64 h-32 sm:h-64 bg-purple-500 rounded-full mix-blend-soft-light opacity-20 animate-pulse"></div>
      <div class="absolute bottom-1/3 right-1/4 w-48 sm:w-96 h-48 sm:h-96 bg-pink-500 rounded-full mix-blend-soft-light opacity-20 animate-bounce"></div>
    </div>


    <h1 class="text-white font-extrabold text-4xl sm:text-6xl mb-8 sm:mb-11 relative z-10">⏱️ Stopwatch</h1>
    


    <div class="flex flex-col sm:flex-row gap-4 sm:gap-10 relative z-10">
      <input
        type="number"
        class="bg-white/10 backdrop-blur-md rounded-xl p-2 h-12 sm:h-14 w-full sm:w-20 no-spinner font-bold text-white text-xl text-center"
        placeholder="Hours"
        v-model.number="inputHours"
      />
      <input
        type="number"
        class="bg-white/10 backdrop-blur-md rounded-xl p-2 h-12 sm:h-14 w-full sm:w-24 no-spinner font-bold text-white text-xl text-center"
        placeholder="Minutes"
        v-model.number="inputMinutes"
      />
      <input
        type="number"
        class="bg-white/10 backdrop-blur-md rounded-xl p-2 h-12 sm:h-14 w-full sm:w-24 no-spinner font-bold text-white text-xl text-center"
        placeholder="Seconds"
        v-model.number="inputSeconds"
      />
    </div>
    
    <div
      class="h-14 sm:h-[70px] w-full sm:w-[400px] border-2 border-amber-200 mt-6 sm:mt-7 rounded-2xl flex items-center justify-center text-2xl sm:text-3xl font-extrabold text-white relative z-10 transition-all duration-500"
      :class="{ 'border-green-400 scale-105': showSuccess, 'border-amber-200': !showSuccess }"
    >
      {{ showHours }} : {{ showMinutes }} : {{ showSeconds }}
    </div>



    <div class="mt-6 sm:mt-7 flex flex-col sm:flex-row gap-4 sm:gap-10 relative z-10">
      <button
        v-if="!isRunning && !isPause"
        @click="start"
        class="start-grad font-bold text-lg cursor-pointer transform hover:scale-105 transition-transform w-full sm:w-auto"
      >
        Start
      </button>

      <button
        v-if="isRunning"
        @click="pause"
        class="pause-grad font-bold text-lg cursor-pointer transform hover:scale-105 transition-transform w-full sm:w-auto"
      >
        Pause
      </button>

      <button
        v-if="isPause"
        @click="resume"
        class="resume-grad font-bold text-lg cursor-pointer transform hover:scale-105 transition-transform w-full sm:w-auto"
      >
        Resume
      </button>

      <button @click="reset" class="stop-grad font-bold text-lg cursor-pointer transform hover:scale-105 transition-transform w-full sm:w-auto">
        Reset
      </button>
    </div>



    <!-- Signature -->
    <div class="absolute bottom-4 sm:bottom-6 left-0 right-0 text-center px-2">
      <p class="text-white/90 text-xl sm:text-2xl md:text-3xl font-bold mb-2 sm:mb-3 animate-fade-in">
        Made with ❤️ by <span class="text-amber-300">Fatin Tawsif Hoque</span>
      </p>
      <div class="flex justify-center space-x-4 sm:space-x-6 animate-fade-in">
        <a 
          href="https://github.com/fatintawsifhoque" 
          target="_blank"
          class="text-white/70 hover:text-white transition-all duration-300 transform hover:scale-110"
          aria-label="GitHub"
        >
          <i class="fab fa-github text-xl sm:text-2xl"></i>
        </a>
        <a 
          href="https://www.linkedin.com/in/fatintawsifhoque" 
          target="_blank"
          class="text-white/70 hover:text-white transition-all duration-300 transform hover:scale-110"
          aria-label="LinkedIn"
        >
          <i class="fab fa-linkedin-in text-xl sm:text-2xl"></i>
        </a>
      </div>
    </div>



    <!-- Success Modal -->
    <!-- Success Modal -->
<div v-if="showSuccess" class="fixed inset-0 bg-black/70 flex items-center justify-center z-50 animate-fade-in">
  <div class="bg-linear-to-br from-purple-900 to-indigo-800 p-8 rounded-2xl max-w-md w-full text-center transform animate-bounce-in">
    <div class="text-6xl mb-4">🎉</div>
    <h2 class="text-2xl font-bold text-white mb-2">Time's Up!</h2>
    <p class="text-amber-200 mb-6">Your countdown has finished.</p>
    
    <div class="flex flex-col sm:flex-row gap-3 justify-center">
      <button @click="closeSuccess" class="bg-amber-500 hover:bg-amber-600 text-white font-bold py-2 px-6 rounded-full transition">
        OK
      </button>
      <button @click="stopSound" class="bg-red-500 hover:bg-red-600 text-white font-bold py-2 px-6 rounded-full transition">
        Stop Sound
      </button>
    </div>
  </div>
</div>



    <!-- Error Modal -->
    <div v-if="showError" class="fixed inset-0 bg-black/70 flex items-center justify-center z-50 animate-fade-in p-4">
      <div class="bg-linear-to-br from-red-900 to-rose-800 p-6 sm:p-8 rounded-2xl max-w-md w-full text-center transform animate-bounce-in">
        <div class="text-5xl sm:text-6xl mb-3 sm:mb-4">⚠️</div>
        <h2 class="text-xl sm:text-2xl font-bold text-white mb-2">Invalid Input!</h2>
        <p class="text-rose-200 mb-4 sm:mb-6">{{ errorMessage }}</p>
        <button @click="closeError" class="bg-rose-500 hover:bg-rose-600 text-white font-bold py-2 px-4 sm:px-6 rounded-full transition w-full sm:w-auto">
          OK
        </button>
      </div>
    </div>
  </section>
</template>








<script setup>
import { ref, onMounted, onUnmounted } from "vue";

// Audio context for beep sound
let audioContext = null;
const audioSource = ref(null);



// Inputs start empty (undefined)
const inputHours = ref();
const inputMinutes = ref();
const inputSeconds = ref();



// Display starts as "00"
const showHours = ref("00");
const showMinutes = ref("00");
const showSeconds = ref("00");

const isRunning = ref(false);
const isPause = ref(false);
const interv = ref(null);

const showSuccess = ref(false);
const showError = ref(false);
const errorMessage = ref("");



// Initialize from localStorage on mount
onMounted(() => {
  const saved = localStorage.getItem('stopwatchData');
  if (saved) {
    const data = JSON.parse(saved);
    const now = new Date().getTime();


    
    // Check if data is older than 48 hours
    if (now - data.timestamp < 172800000) {
      inputHours.value = data.inputHours;
      inputMinutes.value = data.inputMinutes;
      inputSeconds.value = data.inputSeconds;
      showHours.value = data.showHours;
      showMinutes.value = data.showMinutes;
      showSeconds.value = data.showSeconds;
      isRunning.value = data.isRunning;
      isPause.value = data.isPause;


      
      // Resume timer if it was running
      if (data.isRunning) {
        startTimer();
      }
    } else {
      // Data expired, clear it
      localStorage.removeItem('stopwatchData');
    }
  }
});



// Save to localStorage whenever data changes
const saveToStorage = () => {
  const data = {
    inputHours: inputHours.value,
    inputMinutes: inputMinutes.value,
    inputSeconds: inputSeconds.value,
    showHours: showHours.value,
    showMinutes: showMinutes.value,
    showSeconds: showSeconds.value,
    isRunning: isRunning.value,
    isPause: isPause.value,
    timestamp: new Date().getTime()
  };
  localStorage.setItem('stopwatchData', JSON.stringify(data));
};



// Play beep sound
const playBeep = () => {
  try {
    if (!audioContext) {
      audioContext = new (window.AudioContext || window.webkitAudioContext)();
    }
    
    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();
    
    oscillator.connect(gainNode);
    gainNode.connect(audioContext.destination);
    
    oscillator.frequency.value = 500;
    oscillator.type = 'sine';
    gainNode.gain.setValueAtTime(0.5, audioContext.currentTime);
    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 5);
    
    oscillator.start(audioContext.currentTime);
    oscillator.stop(audioContext.currentTime + 5);
    
    // Save reference to stop manually
    audioSource.value = oscillator;
  } catch (e) {
    console.warn('Audio not supported', e);
  }
};

const stopSound = () => {
  if (audioSource.value) {
    audioSource.value.stop();
    audioSource.value = null;
  }
  closeSuccess();
};



// Common countdown logic
const countdown = () => {
  let h = parseInt(showHours.value) || 0;
  let m = parseInt(showMinutes.value) || 0;
  let s = parseInt(showSeconds.value) || 0;

  if (s > 0) {
    s--;
  } else if (m > 0) {
    m--;
    s = 59;
  } else if (h > 0) {
    h--;
    m = 59;
    s = 59;
  } else {
    // Time is up!
    finishTimer();
    return;
  }



  showHours.value = String(h).padStart(2, '0');
  showMinutes.value = String(m).padStart(2, '0');
  showSeconds.value = String(s).padStart(2, '0');
  

  saveToStorage();
};

const startTimer = () => {
  interv.value = setInterval(countdown, 1000);
};




const start = () => {
  const hours = inputHours.value ?? 0;
  const minutes = inputMinutes.value ?? 0;
  const seconds = inputSeconds.value ?? 0;

  if (
    hours < 0 || hours > 100 ||
    minutes < 0 || minutes > 59 ||
    seconds < 0 || seconds > 59
  ) {
    showError.value = true;
    errorMessage.value = "Please enter valid time (H: 0-100, M/S: 0-59).";
    return;
  }

  if (hours === 0 && minutes === 0 && seconds === 0) {
    showError.value = true;
    errorMessage.value = "Please enter a time greater than zero.";
    return;
  }

  showHours.value = String(hours).padStart(2, '0');
  showMinutes.value = String(minutes).padStart(2, '0');
  showSeconds.value = String(seconds).padStart(2, '0');

  isRunning.value = true;
  isPause.value = false;
  startTimer();
  saveToStorage();
};



const pause = () => {
  clearInterval(interv.value);
  isRunning.value = false;
  isPause.value = true;
  saveToStorage();
};



const resume = () => {
  isRunning.value = true;
  isPause.value = false;
  startTimer();
  saveToStorage();
};



const finishTimer = () => {
  clearInterval(interv.value);
  isRunning.value = false;
  isPause.value = false;
  showSuccess.value = true;
  playBeep();
  localStorage.removeItem('stopwatchData');
};



const reset = () => {
  clearInterval(interv.value);
  isRunning.value = false;
  isPause.value = false;

  inputHours.value = undefined;
  inputMinutes.value = undefined;
  inputSeconds.value = undefined;

  showHours.value = "00";
  showMinutes.value = "00";
  showSeconds.value = "00";
  localStorage.removeItem('stopwatchData');
};

const closeSuccess = () => {
  showSuccess.value = false;
};

const closeError = () => {
  showError.value = false;
};

// Cleanup on unmount
onUnmounted(() => {
  if (interv.value) clearInterval(interv.value);
  if (audioContext) {
    audioContext.close();
  }
});
</script>







<style scoped>
@keyframes fade-in {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes bounce-in {
  0% { transform: scale(0.5); opacity: 0; }
  70% { transform: scale(1.1); }
  100% { transform: scale(1); opacity: 1; }
}

.animate-fade-in {
  animation: fade-in 0.3s ease-out;
}

.animate-bounce-in {
  animation: bounce-in 0.5s ease-out;
}

.no-spinner::-webkit-inner-spin-button,
.no-spinner::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

/* button styles */
.start-grad, .pause-grad, .resume-grad, .stop-grad {
  margin: 10px;
  padding: 15px 45px;
  text-align: center;
  text-transform: uppercase;
  transition: 0.5s;
  background-size: 200% auto;
  color: white;
  border-radius: 10px;
  display: block;
  font-weight: bold;
  font-size: 1.125rem;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(0,0,0,0.3);
}

.start-grad:hover,
.pause-grad:hover,
.resume-grad:hover,
.stop-grad:hover {
  background-position: right center;
  color: #fff;
  text-decoration: none;
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(0,0,0,0.4);
}
.start-grad {
  background-image: linear-gradient(to right, #000000 0%, #0f9b0f 51%, #000000 100%);
}

.pause-grad {
  background-image: linear-gradient(to right, #16222a 0%, #3a6073 51%, #16222a 100%);
}

.resume-grad {
  background-image: linear-gradient(to right, #000000 0%, #53346d 51%, #000000 100%);
}

.stop-grad {
  background-image: linear-gradient(to right, #870000 0%, #190a05 51%, #870000 100%);
}
</style>