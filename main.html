<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Filipino Traditional Arts Quiz</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .question-card {
            transition: all 0.3s ease;
            transform: translateY(0);
        }
        .question-card.answered {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        .option-button {
            transition: all 0.2s ease;
        }
        .option-button:hover {
            transform: translateX(4px);
        }
        .correct {
            background: linear-gradient(135deg, #10b981, #059669);
            color: white;
        }
        .incorrect {
            background: linear-gradient(135deg, #ef4444, #dc2626);
            color: white;
        }
        .progress-bar {
            transition: width 0.5s ease;
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen">
    <div class="container mx-auto px-4 py-8 max-w-4xl">
        <!-- Header -->
        <div class="text-center mb-8">
            <h1 class="text-4xl font-bold text-gray-800 mb-2">🎨 Filipino Traditional Arts Quiz</h1>
            <p class="text-gray-600 text-lg">Test your knowledge of traditional Filipino arts and their contemporary connections</p>
        </div>

        <!-- Student Information Form -->
        <div id="studentForm" class="max-w-md mx-auto mb-8">
            <div class="bg-white rounded-2xl p-8 shadow-lg">
                <h2 class="text-2xl font-bold text-gray-800 mb-6 text-center">Student Information</h2>
                <div class="space-y-4">
                    <div>
                        <label class="block text-gray-700 font-semibold mb-2">Full Name</label>
                        <input type="text" id="studentName" class="w-full p-3 border-2 border-gray-200 rounded-xl focus:border-indigo-500 focus:outline-none" placeholder="Enter your full name" required>
                    </div>
                    <div>
                        <label class="block text-gray-700 font-semibold mb-2">Grade Level</label>
                        <select id="gradeLevel" class="w-full p-3 border-2 border-gray-200 rounded-xl focus:border-indigo-500 focus:outline-none" required>
                            <option value="">Select your grade</option>
                            <option value="Grade 7">Grade 7</option>
                            <option value="Grade 8">Grade 8</option>
                            <option value="Grade 9">Grade 9</option>
                            <option value="Grade 10">Grade 10</option>
                            <option value="Grade 11">Grade 11</option>
                            <option value="Grade 12">Grade 12</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-gray-700 font-semibold mb-2">Section</label>
                        <input type="text" id="section" class="w-full p-3 border-2 border-gray-200 rounded-xl focus:border-indigo-500 focus:outline-none" placeholder="Enter your section" required>
                    </div>
                    <button onclick="startQuiz()" class="w-full bg-gradient-to-r from-blue-500 to-indigo-600 text-white py-3 rounded-xl font-semibold hover:from-blue-600 hover:to-indigo-700 transition-all duration-200 transform hover:scale-105">
                        Start Quiz
                    </button>
                </div>
            </div>
        </div>

        <!-- Quiz Section (Initially Hidden) -->
        <div id="quizSection" class="hidden">
            <!-- Progress Bar -->
            <div class="bg-white rounded-full p-1 mb-8 shadow-sm">
                <div id="progressBar" class="progress-bar bg-gradient-to-r from-blue-500 to-indigo-600 h-3 rounded-full" style="width: 0%"></div>
            </div>

            <!-- Score and Timer Display -->
            <div class="flex justify-center items-center gap-6 mb-6">
                <div class="inline-flex items-center bg-white rounded-full px-6 py-3 shadow-sm">
                    <span class="text-gray-600 mr-2">Score:</span>
                    <span id="score" class="font-bold text-2xl text-indigo-600">0</span>
                    <span class="text-gray-600 mx-2">/</span>
                    <span class="text-gray-600">10</span>
                </div>
                <div class="inline-flex items-center bg-white rounded-full px-6 py-3 shadow-sm">
                    <span class="text-gray-600 mr-2">⏱️ Time:</span>
                    <span id="timer" class="font-bold text-2xl text-orange-600">15</span>
                    <span class="text-gray-600 ml-1">s</span>
                </div>
            </div>
        </div>

            <!-- Quiz Container -->
            <div id="quizContainer" class="space-y-6">
                <!-- Questions will be inserted here -->
            </div>
        </div>

        <!-- Results Section -->
        <div id="resultsSection" class="hidden text-center mt-8">
            <div class="bg-white rounded-2xl p-8 shadow-lg">
                <div id="resultIcon" class="text-6xl mb-4"></div>
                <h2 id="resultTitle" class="text-3xl font-bold mb-4"></h2>
                <p id="resultMessage" class="text-gray-600 text-lg mb-6"></p>
                <button onclick="restartQuiz()" class="bg-gradient-to-r from-blue-500 to-indigo-600 text-white px-8 py-3 rounded-full font-semibold hover:from-blue-600 hover:to-indigo-700 transition-all duration-200 transform hover:scale-105">
                    Take Quiz Again
                </button>
            </div>
        </div>
    </div>

    <script>
        const questions = [
            {
                question: "The Bulakenyo art of folding leaf fronds, known as Puni, has a Malayan origin. What contemporary art technique is most similar to it?",
                options: ["Stitching", "Straw Folding", "Paper Maché", "Packaging"],
                correct: 1
            },
            {
                question: "The Japanese art of folding paper into different shapes and designs is called:",
                options: ["Origami", "Ikebana", "Calligraphy", "Bonsai"],
                correct: 0
            },
            {
                question: "The Singkaban of Bulacan, which uses bamboo arches for decorations, is related to what contemporary art process?",
                options: ["Dyeing and carving", "Bamboo Art", "Stitching", "Loom Weaving"],
                correct: 1
            },
            {
                question: "The art of Saniculas in Pampanga, where cookies are molded with religious imprints, is comparable to the use of:",
                options: ["Bamboo weaving", "Polvoron Molder", "Paper Maché", "Loom Bands"],
                correct: 1
            },
            {
                question: "The Pabalat tradition in San Miguel, Bulacan, is best connected to what modern-day art or industry?",
                options: ["Packaging Design", "Textile Embroidery", "Wood Carving", "Clay Pottery"],
                correct: 0
            },
            {
                question: "The papier-maché craft of Taka from Paete, Laguna, uses carved wooden molds. Its contemporary counterpart is:",
                options: ["Straw Folding", "Paper Maché", "Packaging", "Stitching"],
                correct: 1
            },
            {
                question: "The traditional embroidery from Taal, Batangas, known as Pagbuburda, mainly uses what basic process in its modern form?",
                options: ["Carving", "Stitching", "Folding", "Molding"],
                correct: 1
            },
            {
                question: "The colorful trend of Loom Bands, popular among youth, is associated with what traditional embroidery-related practice?",
                options: ["Pagbuburda", "Pabalat", "Puni", "Singkaban"],
                correct: 0
            },
            {
                question: "Which of the following traditional arts involves the use of bamboo arches to welcome people in fiestas or celebrations?",
                options: ["Taka", "Pabalat", "Singkaban", "Saniculas"],
                correct: 2
            },
            {
                question: "If you were to modernize Pabalat art into a business, which contemporary element would you most likely focus on?",
                options: ["Digital embroidery", "Food packaging design", "Bamboo carving", "Straw folding"],
                correct: 1
            }
        ];

        let currentQuestion = 0;
        let score = 0;
        let answered = false;
        let timeLeft = 15;
        let timerInterval = null;
        let studentInfo = {};

        function startQuiz() {
            const name = document.getElementById('studentName').value.trim();
            const grade = document.getElementById('gradeLevel').value;
            const section = document.getElementById('section').value.trim();

            if (!name || !grade || !section) {
                alert('Please fill in all fields before starting the quiz.');
                return;
            }

            studentInfo = { name, grade, section };
            
            document.getElementById('studentForm').style.display = 'none';
            document.getElementById('quizSection').classList.remove('hidden');
            
            initQuiz();
        }

        function initQuiz() {
            displayQuestion();
            updateProgress();
            startTimer();
        }

        function startTimer() {
            timeLeft = 15;
            updateTimerDisplay();
            
            if (timerInterval) {
                clearInterval(timerInterval);
            }
            
            timerInterval = setInterval(() => {
                timeLeft--;
                updateTimerDisplay();
                
                if (timeLeft <= 0) {
                    clearInterval(timerInterval);
                    if (!answered) {
                        timeUp();
                    }
                }
            }, 1000);
        }

        function updateTimerDisplay() {
            const timerElement = document.getElementById('timer');
            timerElement.textContent = timeLeft;
            
            // Change color based on time left
            if (timeLeft <= 5) {
                timerElement.className = 'font-bold text-2xl text-red-600';
            } else if (timeLeft <= 10) {
                timerElement.className = 'font-bold text-2xl text-yellow-600';
            } else {
                timerElement.className = 'font-bold text-2xl text-orange-600';
            }
        }

        function timeUp() {
            answered = true;
            const question = questions[currentQuestion];
            
            // Show correct answer when time runs out
            question.options.forEach((_, index) => {
                const button = document.getElementById(`option-${index}`);
                if (index === question.correct) {
                    button.classList.add('correct');
                } else {
                    button.style.opacity = '0.5';
                }
                button.disabled = true;
            });

            document.querySelector('.question-card').classList.add('answered');

            // Move to next question after delay
            setTimeout(() => {
                currentQuestion++;
                if (currentQuestion < questions.length) {
                    displayQuestion();
                    updateProgress();
                    startTimer();
                } else {
                    showResults();
                }
            }, 2000);
        }

        function displayQuestion() {
            const container = document.getElementById('quizContainer');
            const question = questions[currentQuestion];
            
            container.innerHTML = `
                <div class="question-card bg-white rounded-2xl p-8 shadow-lg">
                    <div class="mb-6">
                        <div class="flex items-center justify-between mb-4">
                            <span class="bg-indigo-100 text-indigo-800 px-3 py-1 rounded-full text-sm font-semibold">
                                Question ${currentQuestion + 1} of ${questions.length}
                            </span>
                        </div>
                        <h3 class="text-xl font-semibold text-gray-800 leading-relaxed">
                            ${question.question}
                        </h3>
                    </div>
                    <div class="space-y-3">
                        ${question.options.map((option, index) => `
                            <button 
                                onclick="selectAnswer(${index})" 
                                class="option-button w-full text-left p-4 rounded-xl border-2 border-gray-200 hover:border-indigo-300 hover:bg-indigo-50 transition-all duration-200 font-medium"
                                id="option-${index}"
                            >
                                <span class="inline-flex items-center justify-center w-8 h-8 bg-gray-100 text-gray-600 rounded-full mr-3 text-sm font-semibold">
                                    ${String.fromCharCode(65 + index)}
                                </span>
                                ${option}
                            </button>
                        `).join('')}
                    </div>
                </div>
            `;
            answered = false;
        }

        function selectAnswer(selectedIndex) {
            if (answered) return;
            
            answered = true;
            clearInterval(timerInterval);
            
            const question = questions[currentQuestion];
            const isCorrect = selectedIndex === question.correct;
            
            if (isCorrect) {
                score++;
                document.getElementById('score').textContent = score;
                
                // Add 3 seconds bonus time for next question
                timeLeft = Math.min(timeLeft + 3, 18); // Cap at 18 seconds max
                updateTimerDisplay();
                
                // Show bonus time animation
                showBonusTime();
            }

            // Show correct/incorrect styling
            question.options.forEach((_, index) => {
                const button = document.getElementById(`option-${index}`);
                if (index === question.correct) {
                    button.classList.add('correct');
                } else if (index === selectedIndex && !isCorrect) {
                    button.classList.add('incorrect');
                } else {
                    button.style.opacity = '0.5';
                }
                button.disabled = true;
            });

            document.querySelector('.question-card').classList.add('answered');

            // Move to next question after delay
            setTimeout(() => {
                currentQuestion++;
                if (currentQuestion < questions.length) {
                    displayQuestion();
                    updateProgress();
                    startTimer();
                } else {
                    showResults();
                }
            }, 2000);
        }

        function showBonusTime() {
            const timerElement = document.getElementById('timer');
            const bonusElement = document.createElement('div');
            bonusElement.textContent = '+3s';
            bonusElement.className = 'absolute -top-8 left-1/2 transform -translate-x-1/2 text-green-600 font-bold text-sm animate-bounce';
            
            const timerContainer = timerElement.parentElement;
            timerContainer.style.position = 'relative';
            timerContainer.appendChild(bonusElement);
            
            setTimeout(() => {
                bonusElement.remove();
            }, 1500);
        }

        function updateProgress() {
            const progress = ((currentQuestion) / questions.length) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
        }

        function showResults() {
            document.getElementById('quizContainer').style.display = 'none';
            document.getElementById('resultsSection').classList.remove('hidden');
            
            const percentage = (score / questions.length) * 100;
            const resultIcon = document.getElementById('resultIcon');
            const resultTitle = document.getElementById('resultTitle');
            const resultMessage = document.getElementById('resultMessage');

            if (percentage >= 80) {
                resultIcon.textContent = '🏆';
                resultTitle.textContent = 'Excellent!';
                resultTitle.className = 'text-3xl font-bold mb-4 text-green-600';
                resultMessage.textContent = `You scored ${score} out of ${questions.length}! You have great knowledge of Filipino traditional arts!`;
            } else if (percentage >= 60) {
                resultIcon.textContent = '👏';
                resultTitle.textContent = 'Good Job!';
                resultTitle.className = 'text-3xl font-bold mb-4 text-blue-600';
                resultMessage.textContent = `You scored ${score} out of ${questions.length}! You have a solid understanding of these art forms.`;
            } else {
                resultIcon.textContent = '📚';
                resultTitle.textContent = 'Keep Learning!';
                resultTitle.className = 'text-3xl font-bold mb-4 text-orange-600';
                resultMessage.textContent = `You scored ${score} out of ${questions.length}. There's always room to learn more about Filipino arts!`;
            }

            // Complete progress bar
            document.getElementById('progressBar').style.width = '100%';
            
            // Send results via email
            sendResults();
        }

        function sendResults() {
            const currentDate = new Date().toLocaleString();
            const percentage = Math.round((score / questions.length) * 100);
            
            const emailBody = `
Filipino Traditional Arts Quiz Results

Student Information:
- Name: ${studentInfo.name}
- Grade Level: ${studentInfo.grade}
- Section: ${studentInfo.section}
- Date Taken: ${currentDate}

Quiz Results:
- Score: ${score} out of ${questions.length} (${percentage}%)
- Performance Level: ${percentage >= 80 ? 'Excellent' : percentage >= 60 ? 'Good' : 'Needs Improvement'}

This quiz tested knowledge of traditional Filipino arts including Puni, Origami, Singkaban, Saniculas, Pabalat, Taka, Pagbuburda, and their contemporary connections.
            `.trim();

            const subject = `Quiz Results - ${studentInfo.name} (${studentInfo.grade} - ${studentInfo.section})`;
            const mailtoLink = `mailto:joel.rodriguez@deped.gov.ph?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(emailBody)}`;
            
            // Open email client
            window.open(mailtoLink, '_blank');
        }

        function restartQuiz() {
            currentQuestion = 0;
            score = 0;
            answered = false;
            timeLeft = 15;
            if (timerInterval) {
                clearInterval(timerInterval);
            }
            document.getElementById('score').textContent = '0';
            document.getElementById('quizSection').classList.add('hidden');
            document.getElementById('resultsSection').classList.add('hidden');
            document.getElementById('studentForm').style.display = 'block';
            
            // Clear form fields
            document.getElementById('studentName').value = '';
            document.getElementById('gradeLevel').value = '';
            document.getElementById('section').value = '';
        }
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'98059613952aa99f',t:'MTc1ODA4MDQ2OS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
