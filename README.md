<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Work & Daily Life Words</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #2ecc71 0%, #3498db 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #27ae60, #2ecc71);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #27ae60, #2ecc71);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(39, 174, 96, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #e8f8ef, #e8f4f8);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #2ecc71;
            box-shadow: 0 4px 15px rgba(46, 204, 113, 0.2);
        }

        .word-bank h3 {
            color: #27ae60;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #2ecc71, #27ae60);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(46, 204, 113, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(46, 204, 113, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #2ecc71;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #27ae60;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #3498db;
            background: #e3f2fd;
        }

        .fill-blank.incorrect {
            border-color: #e74c3c;
            background: #fadbd8;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #2ecc71;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(46, 204, 113, 0.2);
        }

        .option.selected {
            background: #2ecc71;
            color: white;
            border-color: #2ecc71;
        }

        .option.correct {
            background: #3498db;
            color: white;
            border-color: #3498db;
        }

        .option.incorrect {
            background: #e74c3c;
            color: white;
            border-color: #e74c3c;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #27ae60;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #2ecc71;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(46, 204, 113, 0.2);
        }

        .match-item.selected {
            background: #e8f8ef;
            border-color: #2ecc71;
        }

        .match-item.matched {
            background: #3498db;
            color: white;
            border-color: #3498db;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #2ecc71, #27ae60);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(46, 204, 113, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(46, 204, 113, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #e74c3c, #c0392b);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(231, 76, 60, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(231, 76, 60, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #2ecc71, #27ae60);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(46, 204, 113, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #27ae60;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #2ecc71;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #2ecc71;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/18</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Work & Daily Life Words</h1>
            <p>Learn and practice these useful English words!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #27ae60;">Vocabulary Words and Meanings</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>less</h3>
                    <p><strong>Definition:</strong> A smaller amount of; not as much.</p>
                    <p><strong>Usage:</strong> Comparative form of "little"; opposite of "more".</p>
                    <p class="example"><strong>Example:</strong> "I need to eat less sugar for better health."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>lunch break</h3>
                    <p><strong>Definition:</strong> The period of time during the workday when employees stop working to eat lunch.</p>
                    <p><strong>Usage:</strong> Typically 30 minutes to 1 hour in the middle of the workday.</p>
                    <p class="example"><strong>Example:</strong> "During my lunch break, I usually go for a walk in the park."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>commute</h3>
                    <p><strong>Definition:</strong> To travel regularly between one's home and workplace.</p>
                    <p><strong>Usage:</strong> Usually refers to daily travel to and from work.</p>
                    <p class="example"><strong>Example:</strong> "My daily commute to the office takes about 45 minutes."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>miss</h3>
                    <p><strong>Definition:</strong> To fail to hit, reach, or attend something; to feel sadness at the absence of someone.</p>
                    <p><strong>Usage:</strong> Can mean physically missing a target or emotionally missing a person.</p>
                    <p class="example"><strong>Example:</strong> "I really miss my family when I'm traveling for work."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>moreover</h3>
                    <p><strong>Definition:</strong> In addition to what has been said; furthermore.</p>
                    <p><strong>Usage:</strong> Formal transition word used to add information in writing or speech.</p>
                    <p class="example"><strong>Example:</strong> "The project is behind schedule. Moreover, we're over budget."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>currently</h3>
                    <p><strong>Definition:</strong> At the present time; now.</p>
                    <p><strong>Usage:</strong> Used to describe what is happening at this moment.</p>
                    <p class="example"><strong>Example:</strong> "I'm currently working on a new marketing project."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">less</span>
                    <span class="word-option">lunch break</span>
                    <span class="word-option">commute</span>
                    <span class="word-option">miss</span>
                    <span class="word-option">moreover</span>
                    <span class="word-option">currently</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #27ae60;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="less" onclick="selectMatch(this)">less</div>
                    <div class="match-item" data-word="lunch break" onclick="selectMatch(this)">lunch break</div>
                    <div class="match-item" data-word="commute" onclick="selectMatch(this)">commute</div>
                    <div class="match-item" data-word="miss" onclick="selectMatch(this)">miss</div>
                    <div class="match-item" data-word="moreover" onclick="selectMatch(this)">moreover</div>
                    <div class="match-item" data-word="currently" onclick="selectMatch(this)">currently</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #27ae60;">Multiple Choice Questions</h2>
            
            <div class="question">
                <h3>1. What does "less" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">More than before</div>
                    <div class="option" onclick="selectOption(this, true)">A smaller amount</div>
                    <div class="option" onclick="selectOption(this, false)">Exactly the same</div>
                    <div class="option" onclick="selectOption(this, false)">Completely empty</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>2. What is a "lunch break"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A holiday from work</div>
                    <div class="option" onclick="selectOption(this, true)">Time during workday to eat lunch</div>
                    <div class="option" onclick="selectOption(this, false)">A breakfast meeting</div>
                    <div class="option" onclick="selectOption(this, false)">A dinner party</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>3. What does "commute" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To communicate with someone</div>
                    <div class="option" onclick="selectOption(this, true)">To travel between home and work</div>
                    <div class="option" onclick="selectOption(this, false)">To start a new job</div>
                    <div class="option" onclick="selectOption(this, false)">To take a vacation</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>4. What does "miss" NOT mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To fail to attend</div>
                    <div class="option" onclick="selectOption(this, true)">To always remember</div>
                    <div class="option" onclick="selectOption(this, false)">To feel sad about absence</div>
                    <div class="option" onclick="selectOption(this, false)">To fail to hit a target</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>5. What is the function of "moreover"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To contrast ideas</div>
                    <div class="option" onclick="selectOption(this, true)">To add additional information</div>
                    <div class="option" onclick="selectOption(this, false)">To give examples</div>
                    <div class="option" onclick="selectOption(this, false)">To show cause and effect</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>6. What does "currently" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">In the past</div>
                    <div class="option" onclick="selectOption(this, true)">At the present time</div>
                    <div class="option" onclick="selectOption(this, false)">In the future</div>
                    <div class="option" onclick="selectOption(this, false)">Occasionally</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>7. Which sentence uses "less" correctly?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">"I want less people at the party."</div>
                    <div class="option" onclick="selectOption(this, true)">"I want less sugar in my coffee."</div>
                    <div class="option" onclick="selectOption(this, false)">"She has less friends than me."</div>
                    <div class="option" onclick="selectOption(this, false)">"There were less cars on the road."</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>8. How long is a typical "lunch break"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">2-3 hours</div>
                    <div class="option" onclick="selectOption(this, true)">30 minutes to 1 hour</div>
                    <div class="option" onclick="selectOption(this, false)">15 minutes</div>
                    <div class="option" onclick="selectOption(this, false)">All morning</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>9. Which is a synonym for "commute"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Vacation</div>
                    <div class="option" onclick="selectOption(this, true)">Daily travel</div>
                    <div class="option" onclick="selectOption(this, false)">Work from home</div>
                    <div class="option" onclick="selectOption(this, false)">Weekend trip</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>10. What is the opposite of "currently"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Soon</div>
                    <div class="option" onclick="selectOption(this, true)">Previously</div>
                    <div class="option" onclick="selectOption(this, false)">Always</div>
                    <div class="option" onclick="selectOption(this, false)">Sometimes</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "less", text: "A smaller amount; not as much" },
            { meaning: "lunch break", text: "Time during workday to eat lunch" },
            { meaning: "commute", text: "To travel regularly between home and work" },
            { meaning: "miss", text: "To feel sadness at someone's absence" },
            { meaning: "moreover", text: "In addition; furthermore" },
            { meaning: "currently", text: "At the present time; now" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "I need to eat <input type='text' class='fill-blank' data-answer='less' placeholder='answer'> sugar for better health.", answer: "less" },
            { text: "During my <input type='text' class='fill-blank' data-answer='lunch break' placeholder='answer'>, I usually go for a walk in the park.", answer: "lunch break" },
            { text: "My daily <input type='text' class='fill-blank' data-answer='commute' placeholder='answer'> to the office takes about 45 minutes.", answer: "commute" },
            { text: "I really <input type='text' class='fill-blank' data-answer='miss' placeholder='answer'> my family when I'm traveling for work.", answer: "miss" },
            { text: "The project is behind schedule. <input type='text' class='fill-blank' data-answer='Moreover' placeholder='answer'>, we're over budget.", answer: "Moreover" },
            { text: "I'm <input type='text' class='fill-blank' data-answer='currently' placeholder='answer'> working on a new marketing project.", answer: "currently" },
            { text: "We have <input type='text' class='fill-blank' data-answer='less' placeholder='answer'> time than expected to finish the report.", answer: "less" },
            { text: "She takes her <input type='text' class='fill-blank' data-answer='lunch break' placeholder='answer'> at 1 PM every day.", answer: "lunch break" },
            { text: "His <input type='text' class='fill-blank' data-answer='commute' placeholder='answer'> is shorter now that he works from home twice a week.", answer: "commute" },
            { text: "Don't <input type='text' class='fill-blank' data-answer='miss' placeholder='answer'> the train or you'll be late for the meeting.", answer: "miss" },
            { text: "The hotel has great amenities. <input type='text' class='fill-blank' data-answer='Moreover' placeholder='answer'>, it's very affordable.", answer: "Moreover" },
            { text: "Our company is <input type='text' class='fill-blank' data-answer='currently' placeholder='answer'> hiring for three new positions.", answer: "currently" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences and take 6 (one for each word)
            const shuffledSentences = shuffleArray([...sentences]).slice(0, 6);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Fill in the blank ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                // Special handling for "moreover" which might have different capitalization
                const normalizedUserAnswer = userAnswer === "moreover" ? "Moreover" : userAnswer;
                const normalizedCorrectAnswer = correctAnswer === "moreover" ? "Moreover" : correctAnswer;
                
                if (normalizedUserAnswer === normalizedCorrectAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (normalizedUserAnswer === normalizedCorrectAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score from all sections (6 fill-blanks + 6 matching + 10 multiple choice = 22 max)
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
