<template>
  <div class="quiz-container">
    <!-- Écran d'accueil -->
    <div v-if="currentScreen === 'start'" class="start-screen">
      <h1>Quiz</h1>
      <p>Testez vos connaissances!</p>
      <button @click="startQuiz" class="start-btn">Commencer le quiz</button>
    </div>

    <!-- Écran du quiz -->
    <div v-else-if="currentScreen === 'quiz'" class="quiz-screen">
      <div class="progress-container">
        <div class="progress-bar">
          <div class="progress" :style="{ width: `${(currentQuestionIndex / questions.length) * 100}%` }"></div>
        </div>
        <span class="progress-text">{{ currentQuestionIndex + 1 }}/{{ questions.length }}</span>
      </div>
      
      <div class="question-container">
        <h2 class="question-number">Question {{ currentQuestionIndex + 1 }}</h2>
        <p class="question-text">{{ currentQuestion.question }}</p>
        
        <div class="options-container">
          <button 
            v-for="(option, index) in currentQuestion.options" 
            :key="index"
            @click="selectAnswer(index)"
            :class="{
              'option-btn': true,
              'selected': selectedAnswer === index,
              'correct': showResult && index === currentQuestion.correctAnswer,
              'incorrect': showResult && selectedAnswer === index && index !== currentQuestion.correctAnswer
            }"
            :disabled="showResult"
          >
            <span class="option-letter">{{ String.fromCharCode(65 + index) }}.</span>
            <span class="option-text">{{ option }}</span>
          </button>
        </div>
        
        <div v-if="showResult" class="result-feedback">
          <p v-if="selectedAnswer === currentQuestion.correctAnswer" class="correct-feedback">
            ✅ Bonne réponse !
          </p>
          <p v-else class="incorrect-feedback">
            ❌ Mauvaise réponse. La bonne réponse était: 
            <strong>{{ String.fromCharCode(65 + currentQuestion.correctAnswer) }}. {{ currentQuestion.options[currentQuestion.correctAnswer] }}</strong>
          </p>
          <button @click="nextQuestion" class="next-btn">
            {{ currentQuestionIndex < questions.length - 1 ? 'Question suivante' : 'Voir les résultats' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Écran des résultats -->
    <div v-else-if="currentScreen === 'results'" class="results-screen">
      <h1>Résultats du Quiz</h1>
      <div class="score-container">
        <div class="score-circle">
          <span class="score">{{ score }}</span>
          <span class="score-total">/{{ questions.length }}</span>
        </div>
        <p class="score-message">{{ getScoreMessage() }}</p>
      </div>
      
      <div class="results-breakdown">
        <h3>Récapitulatif:</h3>
        <div v-for="(question, index) in questions" :key="index" class="question-result">
          <p class="question-summary"><strong>Q{{ index + 1 }}:</strong> {{ question.question }}</p>
          <p :class="userAnswers[index] === question.correctAnswer ? 'correct-answer' : 'wrong-answer'">
            Votre réponse: {{ String.fromCharCode(65 + userAnswers[index]) }}. {{ question.options[userAnswers[index]] }}
          </p>
          <p v-if="userAnswers[index] !== question.correctAnswer" class="correct-answer">
            Bonne réponse: {{ String.fromCharCode(65 + question.correctAnswer) }}. {{ question.options[question.correctAnswer] }}
          </p>
        </div>
      </div>
      
      <button @click="restartQuiz" class="restart-btn">Recommencer le quiz</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// État du quiz
const currentScreen = ref('start')
const currentQuestionIndex = ref(0)
const selectedAnswer = ref(null)
const showResult = ref(false)
const score = ref(0)
const userAnswers = ref([])

// Questions du quiz
const questions = ref([
  {
    question: "Quel est l'animal qui a la plus longue durée de vie?",
    options: [
      "La baleine boréale",
      "L'éléphant d'Afrique",
      "La tortue des Galapagos",
      "Le perroquet"
    ],
    correctAnswer: 0
  },
  {
    question: "Quelle planète a les anneaux les plus spectaculaires?",
    options: [
      "Jupiter",
      "Saturne",
      "Uranus",
      "Neptune"
    ],
    correctAnswer: 1
  },
  {
    question: "Quel est le plus grand organe du corps humain?",
    options: [
      "Le foie",
      "Le cerveau",
      "La peau",
      "L'intestin grêle"
    ],
    correctAnswer: 2
  },
  {
    question: "Quel pays a inventé le papier?",
    options: [
      "La Grèce",
      "L'Égypte",
      "La Chine",
      "L'Inde"
    ],
    correctAnswer: 2
  },
  {
    question: "Combien de temps la lumière du Soleil met-elle pour atteindre la Terre?",
    options: [
      "1 seconde",
      "8 minutes",
      "1 heure",
      "1 jour"
    ],
    correctAnswer: 1
  },
  {
    question: "Quel est l'océan le plus profond du monde?",
    options: [
      "L'océan Atlantique",
      "L'océan Indien",
      "L'océan Arctique",
      "L'océan Pacifique"
    ],
    correctAnswer: 3
  },
  {
    question: "Quel élément chimique est le plus abondant dans l'univers?",
    options: [
      "L'oxygène",
      "Le carbone",
      "L'hélium",
      "L'hydrogène"
    ],
    correctAnswer: 3
  },
  {
    question: "Quelle est la capitale de l'Australie?",
    options: [
      "Sydney",
      "Melbourne",
      "Canberra",
      "Perth"
    ],
    correctAnswer: 2
  },
  {
    question: "Quel est le plus grand désert du monde?",
    options: [
      "Le désert du Sahara",
      "Le désert d'Arabie",
      "Le désert de Gobi",
      "L'Antarctique"
    ],
    correctAnswer: 3
  },
  {
    question: "Qui a peint 'La Nuit étoilée'?",
    options: [
      "Pablo Picasso",
      "Vincent van Gogh",
      "Claude Monet",
      "Salvador Dalí"
    ],
    correctAnswer: 1
  }
])

const currentQuestion = computed(() => questions.value[currentQuestionIndex.value])

const startQuiz = () => {
  currentScreen.value = 'quiz'
  currentQuestionIndex.value = 0
  selectedAnswer.value = null
  showResult.value = false
  score.value = 0
  userAnswers.value = []
}

const selectAnswer = (index) => {
  if (showResult.value) return
  selectedAnswer.value = index
  showResult.value = true
  
  if (index === currentQuestion.value.correctAnswer) {
    score.value++
  }
  
  userAnswers.value[currentQuestionIndex.value] = index
}

const nextQuestion = () => {
  if (currentQuestionIndex.value < questions.value.length - 1) {
    currentQuestionIndex.value++
    selectedAnswer.value = null
    showResult.value = false
  } else {
    currentScreen.value = 'results'
  }
}

const getScoreMessage = () => {
  const percentage = (score.value / questions.value.length) * 100
  if (percentage >= 90) return "Excellent ! Vous êtes un véritable expert !"
  if (percentage >= 70) return "Très bien ! Vous avez de bonnes connaissances."
  if (percentage >= 50) return "Pas mal ! Vous avez des bases solides."
  return "Continuez à apprendre, vous progresserez !"
}

const restartQuiz = () => {
  currentScreen.value = 'start'
}
</script>

<style scoped>
.quiz-container {
  max-width: 100%;
  min-height: 100vh;
  margin: 0 auto;
  padding: 10px;
  font-family: 'Arial', sans-serif;
  background-color: #f5f5f5;
  box-sizing: border-box;
}

.start-screen, .quiz-screen, .results-screen {
  background: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  text-align: center;
  margin: 0 auto;
  max-width: 100%;
  box-sizing: border-box;
}

.start-screen h1 {
  color: #2c3e50;
  margin-bottom: 10px;
  font-size: clamp(1.5rem, 6vw, 2.5rem);
  line-height: 1.2;
}

.start-screen p {
  color: #7f8c8d;
  margin-bottom: 25px;
  font-size: clamp(0.9rem, 3.5vw, 1.1rem);
  line-height: 1.4;
}

.start-btn, .next-btn, .restart-btn {
  background-color: #3498db;
  color: white;
  border: none;
  padding: clamp(10px, 4vw, 15px) clamp(20px, 6vw, 30px);
  border-radius: 6px;
  font-size: clamp(0.9rem, 4vw, 1.1rem);
  cursor: pointer;
  transition: background-color 0.3s;
  width: 100%;
  max-width: 280px;
  margin: 0 auto;
  display: block;
}

.start-btn:hover, .next-btn:hover, .restart-btn:hover {
  background-color: #2980b9;
}

/* Barre de progression améliorée */
.progress-container {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.progress-bar {
  flex: 1;
  min-width: 120px;
  height: 8px;
  background-color: #ecf0f1;
  border-radius: 4px;
  overflow: hidden;
}

.progress {
  height: 100%;
  background-color: #3498db;
  transition: width 0.3s;
  min-width: 8px;
}

.progress-text {
  font-size: clamp(0.8rem, 3.5vw, 1rem);
  color: #7f8c8d;
  font-weight: bold;
  min-width: 50px;
}

.question-number {
  color: #7f8c8d;
  font-size: clamp(0.8rem, 3.5vw, 1rem);
  margin-bottom: 8px;
}

.question-text {
  font-size: clamp(1.1rem, 4.5vw, 1.4rem);
  color: #2c3e50;
  margin-bottom: 25px;
  font-weight: bold;
  line-height: 1.3;
  word-wrap: break-word;
}

.options-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 25px;
}

.option-btn {
  display: flex;
  align-items: flex-start;
  padding: clamp(12px, 4vw, 16px);
  border: 2px solid #bdc3c7;
  border-radius: 6px;
  background-color: white;
  cursor: pointer;
  transition: all 0.3s;
  text-align: left;
  width: 100%;
  box-sizing: border-box;
  min-height: 60px;
}

.option-btn:hover:not(:disabled) {
  border-color: #3498db;
  background-color: #f8f9fa;
}

.option-btn.selected {
  border-color: #3498db;
  background-color: #e1f0fa;
}

.option-btn.correct {
  border-color: #27ae60;
  background-color: #d5f4e6;
}

.option-btn.incorrect {
  border-color: #e74c3c;
  background-color: #fadbd8;
}

.option-letter {
  font-weight: bold;
  margin-right: 10px;
  color: #2c3e50;
  font-size: clamp(0.9rem, 4vw, 1.1rem);
  min-width: 25px;
  flex-shrink: 0;
}

.option-text {
  font-size: clamp(0.9rem, 4vw, 1rem);
  line-height: 1.3;
  text-align: left;
  word-wrap: break-word;
}

.result-feedback {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #ecf0f1;
}

.correct-feedback {
  color: #27ae60;
  font-weight: bold;
  font-size: clamp(0.9rem, 4vw, 1.1rem);
  margin-bottom: 15px;
}

.incorrect-feedback {
  color: #e74c3c;
  margin-bottom: 15px;
  font-size: clamp(0.9rem, 4vw, 1rem);
  line-height: 1.3;
}

/* Écran des résultats */
.score-container {
  margin-bottom: 25px;
}

.score-circle {
  background: #3498db;
  color: white;
  border-radius: 50%;
  width: clamp(80px, 25vw, 120px);
  height: clamp(80px, 25vw, 120px);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  margin: 0 auto 15px;
  padding: 10px;
}

.score {
  font-size: clamp(2rem, 10vw, 3rem);
  font-weight: bold;
  line-height: 1;
}

.score-total {
  font-size: clamp(0.9rem, 4vw, 1.1rem);
  opacity: 0.9;
}

.score-message {
  font-size: clamp(1rem, 4.5vw, 1.2rem);
  color: #7f8c8d;
  line-height: 1.3;
}

.results-breakdown {
  text-align: left;
  margin-bottom: 25px;
  max-height: 50vh;
  overflow-y: auto;
}

.results-breakdown h3 {
  font-size: clamp(1rem, 4.5vw, 1.2rem);
  margin-bottom: 15px;
  color: #2c3e50;
}

.question-result {
  margin-bottom: 15px;
  padding: 12px;
  border-left: 3px solid #bdc3c7;
  background-color: #f8f9fa;
  border-radius: 0 4px 4px 0;
}

.question-summary {
  font-size: clamp(0.8rem, 3.5vw, 0.95rem);
  margin-bottom: 8px;
  line-height: 1.3;
  color: #2c3e50;
}

.correct-answer {
  color: #27ae60;
  font-size: clamp(0.8rem, 3.5vw, 0.9rem);
  margin: 5px 0;
  line-height: 1.3;
}

.wrong-answer {
  color: #e74c3c;
  font-size: clamp(0.8rem, 3.5vw, 0.9rem);
  margin: 5px 0;
  line-height: 1.3;
}

/* Media queries spécifiques pour très petits écrans */
@media (max-width: 320px) {
  .quiz-container {
    padding: 5px;
  }
  
  .start-screen, .quiz-screen, .results-screen {
    padding: 15px;
    border-radius: 6px;
  }
  
  .option-btn {
    padding: 10px;
    min-height: 55px;
  }
  
  .option-letter {
    min-width: 20px;
    margin-right: 8px;
  }
  
  .progress-container {
    gap: 8px;
  }
  
  .progress-bar {
    min-width: 100px;
  }
}

/* Support pour l'orientation paysage sur mobile */
@media (max-height: 500px) and (orientation: landscape) {
  .quiz-container {
    min-height: auto;
    padding: 5px;
  }
  
  .start-screen, .quiz-screen, .results-screen {
    padding: 15px;
  }
  
  .options-container {
    gap: 8px;
  }
  
  .option-btn {
    min-height: 45px;
    padding: 8px 12px;
  }
  
  .results-breakdown {
    max-height: 40vh;
  }
}

/* Amélioration de la lisibilité sur tous les écrans */
@media (prefers-reduced-motion: reduce) {
  .option-btn, .progress {
    transition: none;
  }
}

/* Support pour le mode sombre */
@media (prefers-color-scheme: dark) {
  .quiz-container {
    background-color: #1a1a1a;
    color: #ffffff;
  }
  
  .start-screen, .quiz-screen, .results-screen {
    background: #2d2d2d;
    color: #ffffff;
  }
  
  .question-text {
    color: #ffffff;
  }
  
  .option-btn {
    background-color: #3d3d3d;
    border-color: #555;
    color: #ffffff;
  }
  
  .option-btn:hover:not(:disabled) {
    background-color: #4d4d4d;
  }
}

/* Empêcher le zoom sur l'input sur iOS */
@supports (-webkit-touch-callout: none) {
  .option-btn {
    font-size: 16px; /* Empêche le zoom sur iOS */
  }
}
</style>