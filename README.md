<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Extraneous Solutions - Practice Quiz</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            padding: 40px;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .header h1 {
            color: #667eea;
            font-size: 2.2em;
            margin-bottom: 10px;
        }

        .header p {
            color: #718096;
            font-size: 1.1em;
        }

        .progress-bar {
            background: #e2e8f0;
            height: 8px;
            border-radius: 10px;
            margin: 20px 0;
            overflow: hidden;
        }

        .progress-fill {
            background: linear-gradient(90deg, #667eea, #764ba2);
            height: 100%;
            transition: width 0.3s ease;
        }

        .score-display {
            text-align: center;
            font-size: 1.2em;
            color: #4a5568;
            margin-bottom: 20px;
        }

        .question-container {
            background: #f7fafc;
            padding: 30px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #667eea;
        }

        .question-number {
            color: #667eea;
            font-weight: bold;
            font-size: 1.1em;
            margin-bottom: 15px;
        }

        .question-text {
            color: #2d3748;
            font-size: 1.3em;
            line-height: 1.6;
            margin-bottom: 25px;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option {
            background: white;
            border: 2px solid #cbd5e0;
            padding: 15px 20px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .option:hover {
            border-color: #667eea;
            background: #edf2f7;
            transform: translateX(5px);
        }

        .option-letter {
            background: #667eea;
            color: white;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            flex-shrink: 0;
        }

        .option-text {
            color: #2d3748;
            font-size: 1.1em;
        }

        .option.selected {
            border-color: #667eea;
            background: #edf2f7;
        }

        .option.correct {
            border-color: #48bb78;
            background: #f0fff4;
        }

        .option.correct .option-letter {
            background: #48bb78;
        }

        .option.incorrect {
            border-color: #f56565;
            background: #fff5f5;
        }

        .option.incorrect .option-letter {
            background: #f56565;
        }

        .option.disabled {
            cursor: not-allowed;
            opacity: 0.7;
        }

        .feedback {
            margin-top: 20px;
            padding: 20px;
            border-radius: 10px;
            display: none;
        }

        .feedback.show {
            display: block;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(-10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .feedback.correct {
            background: #f0fff4;
            border-left: 5px solid #48bb78;
        }

        .feedback.incorrect {
            background: #fff5f5;
            border-left: 5px solid #f56565;
        }

        .feedback h3 {
            margin-bottom: 10px;
            font-size: 1.2em;
        }

        .feedback.correct h3 {
            color: #22543d;
        }

        .feedback.incorrect h3 {
            color: #742a2a;
        }

        .feedback p {
            color: #2d3748;
            line-height: 1.6;
        }

        .navigation {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 30px;
        }

        .btn {
            padding: 15px 35px;
            border: none;
            border-radius: 10px;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-primary {
            background: #667eea;
            color: white;
        }

        .btn-primary:hover {
            background: #5568d3;
            transform: translateY(-2px);
        }

        .btn-secondary {
            background: #718096;
            color: white;
        }

        .btn-secondary:hover {
            background: #4a5568;
        }

        .btn:disabled {
            background: #cbd5e0;
            cursor: not-allowed;
            transform: none;
        }

        .results-container {
            text-align: center;
            padding: 40px;
        }

        .results-container h2 {
            color: #667eea;
            font-size: 2.5em;
            margin-bottom: 20px;
        }

        .score-circle {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea, #764ba2);
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 30px auto;
            color: white;
            font-size: 3.5em;
            font-weight: bold;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
        }

        .performance-message {
            font-size: 1.3em;
            color: #4a5568;
            margin: 20px 0;
            line-height: 1.6;
        }

        .review-list {
            text-align: left;
            background: #f7fafc;
            padding: 25px;
            border-radius: 10px;
            margin: 20px 0;
        }

        .review-list h3 {
            color: #2d3748;
            margin-bottom: 15px;
        }

        .review-item {
            padding: 10px;
            margin: 8px 0;
            background: white;
            border-radius: 5px;
            border-left: 3px solid #f56565;
        }

        .review-item.correct {
            border-left-color: #48bb78;
        }

        @media (max-width: 768px) {
            .container {
                padding: 20px;
            }

            .header h1 {
                font-size: 1.8em;
            }

            .question-text {
                font-size: 1.1em;
            }

            .navigation {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>📝 Extraneous Solutions Practice</h1>
            <p>Test your understanding before the assessment!</p>
        </div>

        <div id="quiz-section">
            <div class="score-display">
                Question <span id="current-q">1</span> of <span id="total-q">10</span> | 
                Score: <span id="score">0</span>/<span id="answered">0</span>
            </div>

            <div class="progress-bar">
                <div class="progress-fill" id="progress" style="width: 0%"></div>
            </div>

            <div class="question-container">
                <div class="question-number" id="q-number">Question 1</div>
                <div class="question-text" id="q-text"></div>
                <div class="options" id="options-container"></div>
                <div class="feedback" id="feedback"></div>
            </div>

            <div class="navigation">
                <button class="btn btn-secondary" id="prev-btn" onclick="previousQuestion()">← Previous</button>
                <button class="btn btn-primary" id="next-btn" onclick="nextQuestion()">Next →</button>
            </div>
        </div>

        <div id="results-section" style="display: none;">
            <div class="results-container">
                <h2>🎉 Quiz Complete!</h2>
                <div class="score-circle" id="final-score"></div>
                <div class="performance-message" id="performance-msg"></div>
                <div class="review-list" id="review-list"></div>
                <button class="btn btn-primary" onclick="restartQuiz()">Try Again</button>
            </div>
        </div>
    </div>

    <script>
        const questions = [
            {
                question: "What solution would be extraneous for the equation √(x + 2) = x, and why?",
                options: [
                    "x = -1, because it makes the equation false when substituted back",
                    "x = 2, because it's positive",
                    "x = -2, because it makes the radical negative",
                    "x = 0, because it's neither positive nor negative"
                ],
                correct: 0,
                explanation: "When we check x = -1: √(1) = 1, but -1 ≠ 1. This solution appeared during solving but doesn't satisfy the original equation, making it extraneous. x = 2 is the valid solution."
            },
            {
                question: "For the equation 2 + ∛(2x + 6) = 4, what is the value of x?",
                options: [
                    "x = 1",
                    "x = -1",
                    "x = -2.5",
                    "x = 2.5"
                ],
                correct: 1,
                explanation: "Isolate the radical: ∛(2x + 6) = 2. Cube both sides: 2x + 6 = 8. Solve: 2x = 2, so x = 1. Check: 2 + ∛(8) = 2 + 2 = 4 ✓"
            },
            {
                question: "When solving √(3x - 2) = x - 2, you get x = 6 and x = 1. Which is extraneous?",
                options: [
                    "x = 6 is extraneous",
                    "x = 1 is extraneous",
                    "Both are extraneous",
                    "Neither is extraneous"
                ],
                correct: 1,
                explanation: "Check x = 1: √(1) = -1 is false (√1 = 1, not -1). Check x = 6: √(16) = 4 ✓. Therefore, x = 1 is extraneous and x = 6 is the valid solution."
            },
            {
                question: "For the equation 2/(x+1) = 5/(x-3), what are the restricted values?",
                options: [
                    "x ≠ 2, x ≠ 5",
                    "x ≠ -1, x ≠ 3",
                    "x ≠ 1, x ≠ -3",
                    "No restricted values"
                ],
                correct: 1,
                explanation: "Denominators cannot equal zero. x + 1 = 0 when x = -1, and x - 3 = 0 when x = 3. Therefore, x ≠ -1 and x ≠ 3."
            },
            {
                question: "Why do extraneous solutions occur when squaring both sides of an equation?",
                options: [
                    "Calculators make rounding errors",
                    "Squaring is not a reversible operation - it loses sign information",
                    "The equation becomes too complicated",
                    "Negative numbers cannot be squared"
                ],
                correct: 1,
                explanation: "When we square both sides, we lose information about whether values were positive or negative, since (-a)² = a². This can introduce solutions that work for the squared equation but not the original."
            },
            {
                question: "For the equation 1/(x-2) + 1/(x+2) = 4/(x²-4), which values are restricted?",
                options: [
                    "x ≠ 1, x ≠ 4",
                    "x ≠ 2, x ≠ -2",
                    "x ≠ -4, x ≠ 4",
                    "x ≠ 0"
                ],
                correct: 1,
                explanation: "The denominators x - 2, x + 2, and x² - 4 = (x-2)(x+2) all equal zero when x = 2 or x = -2. These values make the equation undefined."
            },
            {
                question: "What is the FIRST step when solving 3/(x+1) = 5/(x-3)?",
                options: [
                    "Add the fractions",
                    "Identify restricted values: x ≠ -1, x ≠ 3",
                    "Multiply both sides by x",
                    "Subtract 3 from both sides"
                ],
                correct: 1,
                explanation: "Always identify restricted values first! Then you can cross multiply: 3(x-3) = 5(x+1), which gives 3x - 9 = 5x + 5, leading to x = -7."
            },
            {
                question: "Solve: √(x + 12) = x. What is the valid solution?",
                options: [
                    "x = -3",
                    "x = 4",
                    "x = -3 and x = 4",
                    "No solution"
                ],
                correct: 1,
                explanation: "Square both sides: x + 12 = x². Rearrange: x² - x - 12 = 0. Factor: (x-4)(x+3) = 0. Check both: x = 4 works (√16 = 4), but x = -3 is extraneous (√9 ≠ -3)."
            },
            {
                question: "True or False: You should ALWAYS check your solutions in the original equation when solving radical or rational equations.",
                options: [
                    "True - this is the only way to identify extraneous solutions",
                    "False - checking is optional",
                    "True - but only for radical equations",
                    "False - modern calculators prevent extraneous solutions"
                ],
                correct: 0,
                explanation: "TRUE! Checking is essential. It's the only reliable way to identify extraneous solutions that may have been introduced during the solving process."
            },
            {
                question: "After solving √(2x + 5) = x + 1, you get x = -1 and x = 2. Which is the valid solution?",
                options: [
                    "x = -1 only",
                    "x = 2 only",
                    "Both solutions are valid",
                    "Neither solution is valid"
                ],
                correct: 1,
                explanation: "Check x = -1: √3 ≠ 0, so extraneous. Check x = 2: √9 = 3 ✓. Only x = 2 satisfies the original equation."
            }
        ];

        let currentQuestion = 0;
        let score = 0;
        let answered = 0;
        let userAnswers = [];

        function loadQuestion() {
            const q = questions[currentQuestion];
            document.getElementById('current-q').textContent = currentQuestion + 1;
            document.getElementById('total-q').textContent = questions.length;
            document.getElementById('q-number').textContent = `Question ${currentQuestion + 1}`;
            document.getElementById('q-text').textContent = q.question;
            
            const optionsContainer = document.getElementById('options-container');
            optionsContainer.innerHTML = '';
            
            q.options.forEach((option, index) => {
                const optionDiv = document.createElement('div');
                optionDiv.className = 'option';
                optionDiv.innerHTML = `
                    <div class="option-letter">${String.fromCharCode(65 + index)}</div>
                    <div class="option-text">${option}</div>
                `;
                
                if (userAnswers[currentQuestion] !== undefined) {
                    optionDiv.classList.add('disabled');
                    if (index === q.correct) {
                        optionDiv.classList.add('correct');
                    }
                    if (index === userAnswers[currentQuestion] && index !== q.correct) {
                        optionDiv.classList.add('incorrect');
                    }
                } else {
                    optionDiv.onclick = () => selectAnswer(index);
                }
                
                optionsContainer.appendChild(optionDiv);
            });
            
            if (userAnswers[currentQuestion] !== undefined) {
                showFeedback();
            } else {
                document.getElementById('feedback').classList.remove('show');
            }
            
            updateProgress();
            updateNavButtons();
        }

        function selectAnswer(index) {
            if (userAnswers[currentQuestion] !== undefined) return;
            
            const q = questions[currentQuestion];
            userAnswers[currentQuestion] = index;
            answered++;
            
            if (index === q.correct) {
                score++;
            }
            
            document.getElementById('score').textContent = score;
            document.getElementById('answered').textContent = answered;
            
            const options = document.querySelectorAll('.option');
            options.forEach((opt, i) => {
                opt.classList.add('disabled');
                if (i === q.correct) {
                    opt.classList.add('correct');
                }
                if (i === index && i !== q.correct) {
                    opt.classList.add('incorrect');
                }
            });
            
            showFeedback();
        }

        function showFeedback() {
            const q = questions[currentQuestion];
            const feedback = document.getElementById('feedback');
            const isCorrect = userAnswers[currentQuestion] === q.correct;
            
            feedback.className = 'feedback show ' + (isCorrect ? 'correct' : 'incorrect');
            feedback.innerHTML = `
                <h3>${isCorrect ? '✓ Correct!' : '✗ Incorrect'}</h3>
                <p>${q.explanation}</p>
            `;
        }

        function nextQuestion() {
            if (currentQuestion < questions.length - 1) {
                currentQuestion++;
                loadQuestion();
            } else if (answered === questions.length) {
                showResults();
            }
        }

        function previousQuestion() {
            if (currentQuestion > 0) {
                currentQuestion--;
                loadQuestion();
            }
        }

        function updateProgress() {
            const progress = (answered / questions.length) * 100;
            document.getElementById('progress').style.width = progress + '%';
        }

        function updateNavButtons() {
            document.getElementById('prev-btn').disabled = currentQuestion === 0;
            const nextBtn = document.getElementById('next-btn');
            
            if (currentQuestion === questions.length - 1) {
                if (answered === questions.length) {
                    nextBtn.textContent = 'View Results';
                } else {
                    nextBtn.textContent = 'Next →';
                }
            } else {
                nextBtn.textContent = 'Next →';
            }
        }

        function showResults() {
            document.getElementById('quiz-section').style.display = 'none';
            document.getElementById('results-section').style.display = 'block';
            
            const percentage = Math.round((score / questions.length) * 100);
            document.getElementById('final-score').textContent = percentage + '%';
            
            let message = '';
            if (percentage >= 90) {
                message = '🌟 Outstanding! You\'re well-prepared for the assessment!';
            } else if (percentage >= 80) {
                message = '👍 Great job! Review the questions you missed and you\'ll be ready.';
            } else if (percentage >= 70) {
                message = '📚 Good effort! Spend some time reviewing the concepts below.';
            } else {
                message = '💪 Keep practicing! Review the material and try again.';
            }
            document.getElementById('performance-msg').textContent = message;
            
            const reviewList = document.getElementById('review-list');
            reviewList.innerHTML = '<h3>Question Review:</h3>';
            
            questions.forEach((q, index) => {
                const item = document.createElement('div');
                item.className = 'review-item';
                const isCorrect = userAnswers[index] === q.correct;
                if (isCorrect) item.classList.add('correct');
                
                item.textContent = `Q${index + 1}: ${isCorrect ? '✓' : '✗'} ${q.question.substring(0, 60)}...`;
                reviewList.appendChild(item);
            });
        }

        function restartQuiz() {
            currentQuestion = 0;
            score = 0;
            answered = 0;
            userAnswers = [];
            document.getElementById('score').textContent = '0';
            document.getElementById('answered').textContent = '0';
            document.getElementById('quiz-section').style.display = 'block';
            document.getElementById('results-section').style.display = 'none';
            loadQuestion();
        }

        // Initialize
        loadQuestion();
    </script>
</body>
</html>
