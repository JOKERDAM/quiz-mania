<template>
  <div class="quiz-menu-container">
    <!-- En-tête avec titre stylisé -->
    <header class="game-header">
      <h1 class="game-title">QUIZ<span class="pixel-font">MANIA</span></h1>
      <div class="subtitle">Choisis ton défi !</div>
    </header>

    <!-- Menu principal des quiz -->
    <main class="quiz-menu">
      <NuxtLink 
        v-for="(quiz, index) in quizzes" 
        :key="quiz.id"
        :to="quiz.lien"
        class="quiz-card"
        :class="{ 'locked': quiz.locked }"
        @click="handleQuizClick(quiz, $event)"
      >
        <!-- Icône du quiz -->
        <div class="quiz-icon" :style="{ backgroundColor: quiz.color }">
          <span class="pixel-font">{{ quiz.icon }}</span>
        </div>
        
        <!-- Informations du quiz -->
        <div class="quiz-info">
          <h3 class="quiz-title">{{ quiz.title }}</h3>
          <p class="quiz-description">{{ quiz.description }}</p>
          <div class="quiz-meta">
            <span class="questions-count">{{ quiz.questions }} questions</span>
            <span class="difficulty" :class="quiz.difficulty">{{ quiz.difficulty }}</span>
          </div>
        </div>
        
        <!-- Indicateur de sélection -->
        <div class="selection-indicator">
          <span v-if="quiz.locked" class="lock-icon">🔒</span>
          <span v-else class="enter-icon">▶</span>
        </div>
        
        <!-- Effet de bordure animé -->
        <div class="border-animation"></div>
      </NuxtLink>
    </main>

    <!-- Barre de statut en bas -->
    <footer class="status-bar">
      <div class="player-info">
        <span class="player-name">Joueur: {{ playerName }}</span>
        <span class="score">Score: {{ playerScore }}</span>
      </div>
      <div class="navigation-hint">
        <span>Utilise les flèches ou clique pour sélectionner</span>
      </div>
    </footer>

    <!-- Animation de fond style pixel art -->
    <div class="pixel-background"></div>
  </div>
</template>

<script setup>
// Import de la navigation Nuxt
const router = useRouter();

// Données des quiz avec liens
const quizzes = ref([
  {
    id: 1,
    title: "Quiz",
    description: " Quelques questions",
    icon: "?",
    questions: 10,
    difficulty: "facile",
    color: "#4CAF50",
    locked: false,
    lien: "/quiz/quiz" // Lien vers la page du quiz
  },
  {
    id: 2,
    title: "Java script",
    description: "Teste tes connaissances en Java Script",
    icon: "💻",
    questions: 10,
    difficulty: "moyen",
    color: "#F7DF1E",
    locked: false,
    lien: "/quiz/java"
  },
  {
    id: 3,
    title: "GABON",
    description: "Teste tes connaissances",
    icon: "🔬",
    questions: 10,
    difficulty: "difficile",
    color: "#2196F3",
    locked: false,
    lien: "/quiz/Gaboma"
  },
  {
    id: 4,
    title: "Basket",
    description: "Teste tes connaissances en basket",
    icon: "🏀",
    questions: 10,
    difficulty: "moyen",
    color: "#9C27B0",
    locked: true,
    lien: "/quiz/basket"
  },
  {
    id: 5,
    title: "Sport",
    description: "Quiz le sport",
    icon: "🏆",
    questions: 10,
    difficulty: "facile",
    color: "#F44336",
    locked: false,
    lien: "/quiz/sport"
  },
  {
    id: 6,
    title: "Jeux Vidéo",
    description: "Pour les vrais gamers",
    icon: "🔧",
    questions: 10,
    difficulty: "difficile",
    color: ['#00FF87', '#60EFFF'],
    locked: false,
    lien: "/quiz/jv"
  },
  {
    id: 7,
    title: "Animé (Naruto)",
    description: "Teste tes connaissances en Animé",
    icon: "🍥",
    questions: 10,
    difficulty: "difficile",
    color: "FF9500",
    locked: false,
    lien: "/quiz/shippuden"
  }
]);

// Données du joueur
const playerName = ref("Joueur1");
const playerScore = ref(1250);

// Navigation au clavier
const selectedQuizIndex = ref(0);

// Fonction pour gérer le clic sur un quiz
const handleQuizClick = (quiz, event) => {
  if (quiz.locked) {
    // Empêcher la navigation si le quiz est verrouillé
    event.preventDefault();
    
    // Animation de refus
    const quizCard = event.currentTarget;
    quizCard.classList.add('shake');
    setTimeout(() => {
      quizCard.classList.remove('shake');
    }, 500);
    return;
  }
  
  // La navigation est gérée automatiquement par NuxtLink
  // Vous pouvez ajouter des actions supplémentaires ici si nécessaire
  console.log(`Navigation vers: ${quiz.lien}`);
};

// Navigation au clavier
const handleKeydown = (event) => {
  switch(event.key) {
    case 'ArrowUp':
      event.preventDefault();
      selectedQuizIndex.value = Math.max(0, selectedQuizIndex.value - 1);
      break;
    case 'ArrowDown':
      event.preventDefault();
      selectedQuizIndex.value = Math.min(quizzes.value.length - 1, selectedQuizIndex.value + 1);
      break;
    case 'Enter':
      event.preventDefault();
      const selectedQuiz = quizzes.value[selectedQuizIndex.value];
      if (!selectedQuiz.locked) {
        router.push(selectedQuiz.lien);
      }
      break;
  }
};

// Gestion des événements clavier
onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});
</script>

<style scoped>
/* Styles généraux */
.quiz-menu-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  color: #fff;
  padding: 20px;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* Police pixelisée */
.pixel-font {
  font-family: 'Courier New', monospace;
  letter-spacing: 1px;
}

/* En-tête du jeu */
.game-header {
  text-align: center;
  margin-bottom: 30px;
  position: relative;
  z-index: 2;
}

.game-title {
  font-size: clamp(2rem, 8vw, 4rem);
  font-weight: 800;
  text-transform: uppercase;
  margin-bottom: 10px;
  text-shadow: 3px 3px 0 #000, 6px 6px 0 rgba(255, 0, 128, 0.7);
  background: linear-gradient(45deg, #ff00cc, #3333ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.subtitle {
  font-size: clamp(1rem, 4vw, 1.5rem);
  color: #a0a0ff;
  text-shadow: 1px 1px 0 #000;
}

/* Menu des quiz */
.quiz-menu {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  position: relative;
  z-index: 2;
  flex-grow: 1;
}

/* Carte de quiz */
.quiz-card {
  background: rgba(30, 30, 46, 0.8);
  border: 2px solid #4a4a6a;
  border-radius: 8px;
  padding: 15px;
  display: flex;
  align-items: center;
  gap: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  text-decoration: none;
  color: inherit;
}

.quiz-card:hover {
  transform: translateY(-5px);
  border-color: #6c63ff;
  box-shadow: 0 8px 16px rgba(108, 99, 255, 0.3);
}

.quiz-card.locked {
  opacity: 0.6;
  cursor: not-allowed;
}

.quiz-card.locked:hover {
  transform: none;
  border-color: #4a4a6a;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
}

/* Icône du quiz */
.quiz-icon {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  flex-shrink: 0;
  border: 2px solid rgba(255, 255, 255, 0.2);
}

/* Informations du quiz */
.quiz-info {
  flex-grow: 1;
}

.quiz-title {
  font-size: 1.2rem;
  font-weight: 700;
  margin-bottom: 5px;
  color: #fff;
}

.quiz-description {
  font-size: 0.9rem;
  color: #b0b0d0;
  margin-bottom: 10px;
}

.quiz-meta {
  display: flex;
  justify-content: space-between;
  font-size: 0.8rem;
}

.difficulty {
  padding: 2px 8px;
  border-radius: 10px;
  font-weight: bold;
}

.difficulty.facile {
  background-color: #4CAF50;
  color: white;
}

.difficulty.moyen {
  background-color: #FF9800;
  color: white;
}

.difficulty.difficile {
  background-color: #F44336;
  color: white;
}

/* Indicateur de sélection */
.selection-indicator {
  font-size: 1.5rem;
  color: #6c63ff;
  flex-shrink: 0;
}

/* Animation de bordure */
.border-animation {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, transparent, #6c63ff, transparent);
  transition: left 0.5s;
}

.quiz-card:hover .border-animation {
  left: 100%;
}

/* Animation de secousse pour les quiz verrouillés */
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-5px); }
  40%, 80% { transform: translateX(5px); }
}

.shake {
  animation: shake 0.5s ease-in-out;
}

/* Barre de statut */
.status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  background: rgba(20, 20, 35, 0.9);
  border-top: 2px solid #4a4a6a;
  margin-top: 30px;
  font-size: 0.9rem;
  position: relative;
  z-index: 2;
}

.player-info {
  display: flex;
  gap: 20px;
}

.navigation-hint {
  color: #a0a0ff;
}

/* Fond pixel art */
.pixel-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    radial-gradient(circle at 10% 20%, rgba(108, 99, 255, 0.1) 0%, transparent 20%),
    radial-gradient(circle at 90% 80%, rgba(255, 0, 128, 0.1) 0%, transparent 20%);
  z-index: 1;
  pointer-events: none;
}

/* Responsive design */
@media (max-width: 768px) {
  .quiz-menu {
    grid-template-columns: 1fr;
  }
  
  .status-bar {
    flex-direction: column;
    gap: 10px;
    text-align: center;
  }
  
  .quiz-card {
    padding: 12px;
  }
  
  .quiz-icon {
    width: 50px;
    height: 50px;
    font-size: 20px;
  }
}

@media (max-width: 480px) {
  .quiz-menu-container {
    padding: 10px;
  }
  
  .quiz-card {
    flex-direction: column;
    text-align: center;
    gap: 10px;
  }
  
  .quiz-meta {
    flex-direction: column;
    gap: 5px;
    align-items: center;
  }
  
  .player-info {
    flex-direction: column;
    gap: 5px;
  }
}

@media (max-width: 300px) {
  .quiz-menu-container {
    padding: 5px;
  }
  
  .quiz-card {
    padding: 8px;
  }
  
  .quiz-icon {
    width: 40px;
    height: 40px;
    font-size: 16px;
  }
  
  .quiz-title {
    font-size: 1rem;
  }
  
  .quiz-description {
    font-size: 0.8rem;
  }
  
  .status-bar {
    font-size: 0.8rem;
    padding: 8px 10px;
  }
}

/* Animation d'entrée pour les cartes */
.quiz-card {
  animation: fadeInUp 0.5s ease-out forwards;
  opacity: 0;
  transform: translateY(20px);
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Délai d'animation pour chaque carte */
.quiz-card:nth-child(1) { animation-delay: 0.1s; }
.quiz-card:nth-child(2) { animation-delay: 0.2s; }
.quiz-card:nth-child(3) { animation-delay: 0.3s; }
.quiz-card:nth-child(4) { animation-delay: 0.4s; }
.quiz-card:nth-child(5) { animation-delay: 0.5s; }
.quiz-card:nth-child(6) { animation-delay: 0.6s; }
</style>