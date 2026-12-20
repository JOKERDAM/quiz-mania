<template>
  <div class="sport-quiz-container">
    <!-- Écran d'accueil -->
    <div v-if="currentScreen === 'start'" class="start-screen animated-background">
      <div class="sport-icons">
        <span class="sport-icon">⚽</span>
        <span class="sport-icon">🏀</span>
        <span class="sport-icon">🎾</span>
        <span class="sport-icon">🏊</span>
        <span class="sport-icon">🏃</span>
      </div>
      <h1 class="title pulse">Quiz Sportif</h1>
      <p class="subtitle">Défiez vos connaissances sur le monde du sport !</p>
      <div class="stats-preview">
        <div class="stat">
          <span class="stat-number">10</span>
          <span class="stat-label">Questions</span>
        </div>
        <div class="stat">
          <span class="stat-number">4</span>
          <span class="stat-label">Niveaux</span>
        </div>
        <div class="stat">
          <span class="stat-number">🏆</span>
          <span class="stat-label">Trophées</span>
        </div>
      </div>
      <button @click="startQuiz" class="start-btn bounce">
        <span class="btn-text">Commencer le défi</span>
        <span class="btn-icon">🎯</span>
      </button>
    </div>

    <!-- Écran du quiz -->
    <div v-else-if="currentScreen === 'quiz'" class="quiz-screen">
      <div class="quiz-header">
        <div class="header-content">
          <div class="timer" :class="{ 'warning': timeLeft < 10 }">
            ⏱️ {{ formatTime(timeLeft) }}
          </div>
          <div class="score-display">
            <span class="score-icon">⭐</span>
            <span class="score-current">{{ score }}</span>
          </div>
        </div>
        
        <div class="progress-container">
          <div class="progress-background">
            <div 
              class="progress-fill" 
              :style="{ width: `${(currentQuestionIndex / questions.length) * 100}%` }"
            ></div>
          </div>
          <div class="progress-text">
            Question {{ currentQuestionIndex + 1 }}/{{ questions.length }}
          </div>
        </div>
      </div>
      
      <div class="question-card slide-in">
        <div class="question-header">
          <span class="difficulty-badge" :class="currentQuestion.difficulty">
            {{ currentQuestion.difficulty }}
          </span>
          <span class="points">+{{ currentQuestion.points }} pts</span>
        </div>
        
        <p class="question-text">{{ currentQuestion.question }}</p>
        
        <div class="options-grid">
          <button 
            v-for="(option, index) in currentQuestion.options" 
            :key="index"
            @click="selectAnswer(index)"
            :class="{
              'option-card': true,
              'selected': selectedAnswer === index,
              'correct': showResult && index === currentQuestion.correctAnswer,
              'incorrect': showResult && selectedAnswer === index && index !== currentQuestion.correctAnswer,
              'pulse': selectedAnswer === index && !showResult
            }"
            :disabled="showResult"
          >
            <span class="option-number">{{ index + 1 }}</span>
            <span class="option-text">{{ option }}</span>
            <span v-if="showResult" class="result-icon">
              {{ index === currentQuestion.correctAnswer ? '✅' : selectedAnswer === index ? '❌' : '' }}
            </span>
          </button>
        </div>
        
        <div v-if="showResult" class="feedback-section">
          <div class="feedback" :class="selectedAnswer === currentQuestion.correctAnswer ? 'correct' : 'incorrect'">
            <div class="feedback-icon">
              {{ selectedAnswer === currentQuestion.correctAnswer ? '🎉' : '💡' }}
            </div>
            <div class="feedback-content">
              <h3>{{ selectedAnswer === currentQuestion.correctAnswer ? 'Excellent !' : 'Presque !' }}</h3>
              <p>{{ currentQuestion.explanation }}</p>
            </div>
          </div>
          
          <button @click="nextQuestion" class="next-btn glow">
            <span>{{ currentQuestionIndex < questions.length - 1 ? 'Question suivante' : 'Voir le classement' }}</span>
            <span class="arrow">→</span>
          </button>
        </div>
      </div>
      
      <!-- Animation de célébration -->
      <div v-if="showCelebration" class="celebration">
        <div class="confetti" v-for="n in 20" :key="n"></div>
      </div>
    </div>

    <!-- Écran des résultats -->
    <div v-else-if="currentScreen === 'results'" class="results-screen">
      <div class="results-container">
        <div class="trophy-section">
          <div class="trophy" :class="getTrophyClass()">
            {{ getTrophyEmoji() }}
          </div>
          <h1>Résultats Finaux</h1>
        </div>
        
        <div class="score-breakdown">
          <div class="final-score">
            <span class="score-label">Votre score</span>
            <span class="score-value">{{ totalScore }}/{{ maxPossibleScore }}</span>
          </div>
          
          <div class="stats-grid">
            <div class="stat-item">
              <span class="stat-icon">✅</span>
              <span class="stat-value">{{ correctAnswers }}</span>
              <span class="stat-label">Correctes</span>
            </div>
            <div class="stat-item">
              <span class="stat-icon">⚡</span>
              <span class="stat-value">{{ averageTime }}s</span>
              <span class="stat-label">Temps moyen</span>
            </div>
            <div class="stat-item">
              <span class="stat-icon">🏅</span>
              <span class="stat-value">{{ getRank() }}</span>
              <span class="stat-label">Classement</span>
            </div>
          </div>
        </div>
        
        <div class="performance-chart">
          <h3>Votre performance</h3>
          <div class="chart-bars">
            <div 
              v-for="(question, index) in questions" 
              :key="index"
              class="chart-bar"
              :class="userAnswers[index] === question.correctAnswer ? 'correct' : 'incorrect'"
              :style="{ height: `${(question.points / 10) * 100}%` }"
            >
              <span class="bar-label">Q{{ index + 1 }}</span>
            </div>
          </div>
        </div>
        
        <button @click="restartQuiz" class="restart-btn shine">
          <span class="restart-icon">🔄</span>
          Rejouer
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

// État du quiz
const currentScreen = ref('start')
const currentQuestionIndex = ref(0)
const selectedAnswer = ref(null)
const showResult = ref(false)
const showCelebration = ref(false)
const score = ref(0)
const totalScore = ref(0)
const userAnswers = ref([])
const answerTimes = ref([])
const timeLeft = ref(30)
const timer = ref(null)

// Questions du quiz sportif
const questions = ref([
  {
    question: "Quel pays a remporté le plus de Coupes du Monde de football?",
    options: [
      "Allemagne",
      "Italie",
      "Brésil",
      "Argentine"
    ],
    correctAnswer: 2,
    explanation: "Le Brésil a remporté 5 Coupes du Monde (1958, 1962, 1970, 1994, 2002).",
    difficulty: "Facile",
    points: 5,
    time: 30
  },
  {
    question: "Quel athlète détient le record du monde du 100m?",
    options: [
      "Usain Bolt",
      "Carl Lewis",
      "Asafa Powell",
      "Justin Gatlin"
    ],
    correctAnswer: 0,
    explanation: "Usain Bolt détient le record avec 9.58 secondes établi en 2009.",
    difficulty: "Moyen",
    points: 8,
    time: 25
  },
  {
    question: "Combien de joueurs y a-t-il dans une équipe de water-polo?",
    options: [
      "5",
      "6",
      "7",
      "8"
    ],
    correctAnswer: 2,
    explanation: "Une équipe de water-polo compte 7 joueurs dans l'eau.",
    difficulty: "Difficile",
    points: 10,
    time: 20
  },
  {
    question: "Quel sport utilise un 'birdie' comme projectile?",
    options: [
      "Tennis",
      "Badminton",
      "Squash",
      "Ping-pong"
    ],
    correctAnswer: 1,
    explanation: "Au badminton, le projectile s'appelle un volant ou 'birdie'.",
    difficulty: "Moyen",
    points: 7,
    time: 25
  },
  {
    question: "Quelle nage est la plus rapide?",
    options: [
      "Brasse",
      "Papillon",
      "Dos crawlé",
      "Crawl"
    ],
    correctAnswer: 3,
    explanation: "Le crawl est la nage la plus rapide grâce à son mouvement continu.",
    difficulty: "Facile",
    points: 5,
    time: 30
  },
  {
    question: "Combien de sets sont joués dans un match de tennis masculin du Grand Chelem?",
    options: [
      "3 sets gagnants",
      "5 sets gagnants",
      "7 sets gagnants",
      "2 sets gagnants"
    ],
    correctAnswer: 1,
    explanation: "Les tournois du Grand Chelem masculin se jouent au meilleur des 5 sets.",
    difficulty: "Moyen",
    points: 8,
    time: 25
  },
  {
    question: "Quelle est la hauteur officielle d'un panier de basket?",
    options: [
      "2.75 mètres",
      "3.05 mètres",
      "3.50 mètres",
      "2.95 mètres"
    ],
    correctAnswer: 1,
    explanation: "La hauteur réglementaire est de 3.05 mètres (10 pieds).",
    difficulty: "Difficile",
    points: 10,
    time: 20
  },
  {
    question: "Quel pays a inventé le ski alpin?",
    options: [
      "Suisse",
      "Autriche",
      "Norvège",
      "Canada"
    ],
    correctAnswer: 2,
    explanation: "Le ski alpin moderne a été développé en Norvège au 19ème siècle.",
    difficulty: "Expert",
    points: 12,
    time: 15
  },
  {
    question: "Combien de joueurs composent une équipe de curling?",
    options: [
      "2",
      "3",
      "4",
      "5"
    ],
    correctAnswer: 2,
    explanation: "Une équipe de curling compte 4 joueurs.",
    difficulty: "Difficile",
    points: 10,
    time: 20
  },
  {
    question: "Quel sport est appelé 'le roi des sports'?",
    options: [
      "Football",
      "Tennis",
      "Athlétisme",
      "Natation"
    ],
    correctAnswer: 0,
    explanation: "Le football est souvent appelé 'le roi des sports' pour sa popularité mondiale.",
    difficulty: "Facile",
    points: 5,
    time: 30
  }
])

// Computed properties
const currentQuestion = computed(() => questions.value[currentQuestionIndex.value])
const correctAnswers = computed(() => userAnswers.value.filter((answer, index) => 
  answer === questions.value[index].correctAnswer
).length)
const maxPossibleScore = computed(() => questions.value.reduce((sum, q) => sum + q.points, 0))
const averageTime = computed(() => {
  if (answerTimes.value.length === 0) return 0
  return (answerTimes.value.reduce((a, b) => a + b, 0) / answerTimes.value.length).toFixed(1)
})

// Méthodes
const startQuiz = () => {
  currentScreen.value = 'quiz'
  currentQuestionIndex.value = 0
  selectedAnswer.value = null
  showResult.value = false
  score.value = 0
  totalScore.value = 0
  userAnswers.value = []
  answerTimes.value = []
  startTimer()
}

const startTimer = () => {
  timeLeft.value = currentQuestion.value.time
  if (timer.value) clearInterval(timer.value)
  timer.value = setInterval(() => {
    timeLeft.value--
    if (timeLeft.value <= 0) {
      handleTimeUp()
    }
  }, 1000)
}

const handleTimeUp = () => {
  clearInterval(timer.value)
  if (!showResult.value) {
    selectedAnswer.value = null
    showResult.value = true
    userAnswers.value[currentQuestionIndex.value] = -1 // -1 pour temps écoulé
  }
}

const selectAnswer = (index) => {
  if (showResult.value) return
  
  clearInterval(timer.value)
  const timeUsed = currentQuestion.value.time - timeLeft.value
  answerTimes.value.push(timeUsed)
  
  selectedAnswer.value = index
  showResult.value = true
  
  if (index === currentQuestion.value.correctAnswer) {
    const pointsEarned = Math.max(1, Math.floor(currentQuestion.value.points * (timeLeft.value / currentQuestion.value.time)))
    score.value += pointsEarned
    totalScore.value += pointsEarned
    showCelebration.value = true
    setTimeout(() => showCelebration.value = false, 2000)
  }
  
  userAnswers.value[currentQuestionIndex.value] = index
}

const nextQuestion = () => {
  if (currentQuestionIndex.value < questions.value.length - 1) {
    currentQuestionIndex.value++
    selectedAnswer.value = null
    showResult.value = false
    startTimer()
  } else {
    currentScreen.value = 'results'
  }
}

const formatTime = (seconds) => {
  return `${seconds}s`
}

const getTrophyClass = () => {
  const percentage = (totalScore.value / maxPossibleScore.value) * 100
  if (percentage >= 90) return 'gold'
  if (percentage >= 70) return 'silver'
  if (percentage >= 50) return 'bronze'
  return 'participant'
}

const getTrophyEmoji = () => {
  const percentage = (totalScore.value / maxPossibleScore.value) * 100
  if (percentage >= 90) return '🏆'
  if (percentage >= 70) return '🥈'
  if (percentage >= 50) return '🥉'
  return '🎯'
}

const getRank = () => {
  const percentage = (totalScore.value / maxPossibleScore.value) * 100
  if (percentage >= 90) return 'Champion'
  if (percentage >= 70) return 'Expert'
  if (percentage >= 50) return 'Amateur'
  return 'Débutant'
}

const restartQuiz = () => {
  currentScreen.value = 'start'
}

// Nettoyage
onUnmounted(() => {
  if (timer.value) clearInterval(timer.value)
})
</script>

<style scoped>
.sport-quiz-container {
  max-width: 100%;
  min-height: 100vh;
  margin: 0 auto;
  padding: 10px;
  font-family: 'Arial', sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  box-sizing: border-box;
}

/* Écran d'accueil */
.start-screen {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 30px 20px;
  text-align: center;
  margin: 20px auto;
  max-width: 500px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
}

.animated-background {
  background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
  background-size: 400% 400%;
  animation: gradient 15s ease infinite;
}

@keyframes gradient {
  0% { background-position: 0% 50% }
  50% { background-position: 100% 50% }
  100% { background-position: 0% 50% }
}

.sport-icons {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 20px;
}

.sport-icon {
  font-size: 2.5rem;
  animation: bounce 2s infinite;
}

.sport-icon:nth-child(2) { animation-delay: 0.2s; }
.sport-icon:nth-child(3) { animation-delay: 0.4s; }
.sport-icon:nth-child(4) { animation-delay: 0.6s; }
.sport-icon:nth-child(5) { animation-delay: 0.8s; }

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.title {
  font-size: clamp(2rem, 8vw, 3.5rem);
  background: linear-gradient(45deg, #FF6B6B, #4ECDC4, #45B7D1, #96CEB4);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 10px;
  font-weight: 900;
}

.pulse {
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

.subtitle {
  font-size: clamp(1rem, 4vw, 1.2rem);
  color: #666;
  margin-bottom: 30px;
}

.stats-preview {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 30px;
}

.stat {
  text-align: center;
}

.stat-number {
  display: block;
  font-size: 2rem;
  font-weight: bold;
  color: #4ECDC4;
}

.stat-label {
  font-size: 0.9rem;
  color: #666;
}

.start-btn {
  background: linear-gradient(45deg, #FF6B6B, #FF8E53);
  color: white;
  border: none;
  padding: 15px 30px;
  border-radius: 50px;
  font-size: 1.2rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 auto;
  box-shadow: 0 10px 20px rgba(255, 107, 107, 0.3);
}

.bounce:hover {
  animation: bounce 0.5s;
}

/* Écran du quiz */
.quiz-screen {
  max-width: 600px;
  margin: 0 auto;
}

.quiz-header {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 15px;
  margin-bottom: 20px;
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.timer {
  font-size: 1.2rem;
  font-weight: bold;
  color: #4ECDC4;
  background: #f8f9fa;
  padding: 5px 15px;
  border-radius: 20px;
}

.timer.warning {
  color: #FF6B6B;
  animation: blink 1s infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.score-display {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 1.2rem;
  font-weight: bold;
  color: #FFD700;
}

.progress-container {
  position: relative;
}

.progress-background {
  height: 8px;
  background: #e9ecef;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #4ECDC4, #44A08D);
  border-radius: 4px;
  transition: width 0.3s ease;
}

.progress-text {
  text-align: center;
  font-size: 0.9rem;
  color: #666;
  margin-top: 5px;
}

.question-card {
  background: white;
  border-radius: 20px;
  padding: 25px;
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.slide-in {
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.question-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.difficulty-badge {
  padding: 5px 15px;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: bold;
  color: white;
}

.difficulty-badge.Facile { background: #4ECDC4; }
.difficulty-badge.Moyen { background: #FFD166; }
.difficulty-badge.Difficile { background: #FF6B6B; }
.difficulty-badge.Expert { background: #9B5DE5; }

.points {
  font-weight: bold;
  color: #4ECDC4;
}

.question-text {
  font-size: clamp(1.2rem, 5vw, 1.5rem);
  color: #2c3e50;
  margin-bottom: 25px;
  line-height: 1.4;
  font-weight: 600;
}

.options-grid {
  display: grid;
  gap: 12px;
  margin-bottom: 20px;
}

.option-card {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px 20px;
  border: 2px solid #e9ecef;
  border-radius: 12px;
  background: white;
  cursor: pointer;
  transition: all 0.3s;
  text-align: left;
}

.option-card:hover:not(:disabled) {
  border-color: #4ECDC4;
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(78, 205, 196, 0.2);
}

.option-card.selected {
  border-color: #4ECDC4;
  background: #f0fffe;
  transform: scale(1.02);
}

.option-card.correct {
  border-color: #4ECDC4;
  background: #d4f4f1;
  animation: correctGlow 0.5s;
}

.option-card.incorrect {
  border-color: #FF6B6B;
  background: #ffeaea;
}

@keyframes correctGlow {
  0% { box-shadow: 0 0 0 0 rgba(78, 205, 196, 0.7); }
  70% { box-shadow: 0 0 0 10px rgba(78, 205, 196, 0); }
  100% { box-shadow: 0 0 0 0 rgba(78, 205, 196, 0); }
}

.option-number {
  width: 30px;
  height: 30px;
  background: #4ECDC4;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  flex-shrink: 0;
}

.option-text {
  flex: 1;
  font-size: clamp(0.9rem, 4vw, 1rem);
}

.result-icon {
  font-size: 1.2rem;
}

.feedback-section {
  margin-top: 25px;
  padding-top: 20px;
  border-top: 1px solid #e9ecef;
}

.feedback {
  display: flex;
  align-items: flex-start;
  gap: 15px;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.feedback.correct {
  background: #d4f4f1;
  border-left: 4px solid #4ECDC4;
}

.feedback.incorrect {
  background: #ffeaea;
  border-left: 4px solid #FF6B6B;
}

.feedback-icon {
  font-size: 2rem;
}

.feedback-content h3 {
  margin: 0 0 5px 0;
  color: #2c3e50;
}

.feedback-content p {
  margin: 0;
  color: #666;
  font-size: 0.9rem;
}

.next-btn {
  background: linear-gradient(45deg, #4ECDC4, #44A08D);
  color: white;
  border: none;
  padding: 12px 25px;
  border-radius: 25px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 auto;
}

.glow:hover {
  animation: glow 1s infinite;
}

@keyframes glow {
  0%, 100% { box-shadow: 0 0 5px #4ECDC4; }
  50% { box-shadow: 0 0 20px #4ECDC4; }
}

.celebration {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1000;
}

.confetti {
  position: absolute;
  width: 10px;
  height: 10px;
  background: #FF6B6B;
  animation: confettiFall 5s linear infinite;
}

@keyframes confettiFall {
  0% {
    transform: translateY(-100px) rotate(0deg);
    opacity: 1;
  }
  100% {
    transform: translateY(100vh) rotate(360deg);
    opacity: 0;
  }
}

/* Écran des résultats */
.results-screen {
  max-width: 600px;
  margin: 0 auto;
}

.results-container {
  background: white;
  border-radius: 20px;
  padding: 30px 20px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.trophy-section {
  text-align: center;
  margin-bottom: 30px;
}

.trophy {
  font-size: 4rem;
  margin-bottom: 15px;
  animation: bounce 2s infinite;
}

.trophy.gold { color: #FFD700; }
.trophy.silver { color: #C0C0C0; }
.trophy.bronze { color: #CD7F32; }
.trophy.participant { color: #4ECDC4; }

.score-breakdown {
  text-align: center;
  margin-bottom: 30px;
}

.final-score {
  margin-bottom: 25px;
}

.score-label {
  display: block;
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 5px;
}

.score-value {
  font-size: 3rem;
  font-weight: bold;
  background: linear-gradient(45deg, #FF6B6B, #4ECDC4);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.stat-item {
  text-align: center;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 10px;
}

.stat-icon {
  font-size: 1.5rem;
  display: block;
  margin-bottom: 5px;
}

.stat-value {
  display: block;
  font-size: 1.5rem;
  font-weight: bold;
  color: #4ECDC4;
}

.stat-label {
  font-size: 0.8rem;
  color: #666;
}

.performance-chart {
  margin-bottom: 30px;
}

.performance-chart h3 {
  text-align: center;
  margin-bottom: 15px;
  color: #2c3e50;
}

.chart-bars {
  display: flex;
  justify-content: space-between;
  align-items: end;
  height: 100px;
  gap: 5px;
}

.chart-bar {
  flex: 1;
  background: #e9ecef;
  border-radius: 5px 5px 0 0;
  position: relative;
  transition: height 0.3s;
  min-height: 20px;
}

.chart-bar.correct {
  background: linear-gradient(to top, #4ECDC4, #44A08D);
}

.chart-bar.incorrect {
  background: linear-gradient(to top, #FF6B6B, #FF8E53);
}

.bar-label {
  position: absolute;
  bottom: -25px;
  left: 0;
  right: 0;
  text-align: center;
  font-size: 0.7rem;
  color: #666;
}

.restart-btn {
  background: linear-gradient(45deg, #FF6B6B, #FF8E53);
  color: white;
  border: none;
  padding: 15px 30px;
  border-radius: 25px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 auto;
}

.shine {
  position: relative;
  overflow: hidden;
}

.shine::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(45deg, transparent, rgba(255,255,255,0.3), transparent);
  transform: rotate(45deg);
  animation: shine 3s infinite;
}

@keyframes shine {
  0% { transform: translateX(-100%) rotate(45deg); }
  100% { transform: translateX(100%) rotate(45deg); }
}

/* Responsivité */
@media (max-width: 480px) {
  .sport-quiz-container {
    padding: 5px;
  }
  
  .start-screen, .question-card, .results-container {
    padding: 20px 15px;
    border-radius: 15px;
  }
  
  .stats-preview {
    gap: 10px;
  }
  
  .stat-number {
    font-size: 1.5rem;
  }
  
  .options-grid {
    gap: 8px;
  }
  
  .option-card {
    padding: 12px 15px;
  }
  
  .stats-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }
  
  .chart-bars {
    height: 80px;
  }
}

@media (max-width: 320px) {
  .sport-icons {
    gap: 8px;
  }
  
  .sport-icon {
    font-size: 2rem;
  }
  
  .start-btn, .next-btn, .restart-btn {
    padding: 12px 20px;
    font-size: 1rem;
  }
  
  .option-card {
    padding: 10px 12px;
  }
  
  .option-number {
    width: 25px;
    height: 25px;
    font-size: 0.8rem;
  }
}
</style>