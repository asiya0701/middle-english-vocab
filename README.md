<!DOCTYPE html>
<html lang="ko">
<head>
  <base target="_top">

  <style>
    :root {
      --blue: #1976d2;
      --purple: #4f46e5;
      --green: #16a34a;
      --red: #dc2626;
      --orange: #ea580c;
      --gray: #64748b;
      --line: #e2e8f0;
      --bg: #f4f7fb;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      color: #1f2937;
      background: var(--bg);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo",
        "Noto Sans KR", Arial, sans-serif;
    }

    header {
      padding: 26px 16px;
      color: white;
      text-align: center;
      background: linear-gradient(135deg, var(--blue), var(--purple));
    }

    h1 {
      margin: 0;
      font-size: 24px;
    }

    header p {
      margin: 8px 0 0;
      font-size: 14px;
      opacity: 0.9;
    }

    main {
      width: min(780px, calc(100% - 24px));
      margin: 18px auto 50px;
    }

    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 7px;
      margin-bottom: 15px;
    }

    .tab,
    button {
      border: 0;
      border-radius: 10px;
      padding: 12px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .tab {
      color: #64748b;
      background: white;
    }

    .tab.active {
      color: white;
      background: var(--blue);
    }

    .page {
      display: none;
      padding: 20px;
      border-radius: 18px;
      background: white;
      box-shadow: 0 5px 20px rgba(15, 23, 42, 0.08);
    }

    .page.active {
      display: block;
    }

    h2 {
      margin: 0 0 15px;
      font-size: 21px;
    }

    h3 {
      margin: 25px 0 12px;
      font-size: 17px;
    }

    label {
      display: block;
      margin: 11px 0 6px;
      font-size: 14px;
      font-weight: 700;
    }

    select,
    input {
      width: 100%;
      padding: 12px;
      border: 1px solid #cbd5e1;
      border-radius: 10px;
      background: white;
      font-size: 16px;
    }

    .hidden {
      display: none !important;
    }

    .primary {
      color: white;
      background: var(--blue);
    }

    .green {
      color: white;
      background: var(--green);
    }

    .red {
      color: white;
      background: var(--red);
    }

    .orange {
      color: white;
      background: var(--orange);
    }

    .gray {
      color: white;
      background: var(--gray);
    }

    .row {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 8px;
      margin-top: 15px;
    }

    .notice {
      padding: 12px;
      border-left: 4px solid var(--blue);
      border-radius: 10px;
      background: #eff6ff;
      font-size: 14px;
      line-height: 1.65;
    }

    .progress-text {
      display: flex;
      justify-content: space-between;
      gap: 10px;
      margin: 14px 0 7px;
      color: #64748b;
      font-size: 13px;
    }

    .progress {
      height: 10px;
      overflow: hidden;
      border-radius: 30px;
      background: #e2e8f0;
    }

    .progress > div {
      width: 0%;
      height: 100%;
      transition: width 0.25s;
      background: linear-gradient(90deg, var(--blue), var(--purple));
    }

    .word-card {
      min-height: 330px;
      margin-top: 17px;
      padding: 23px;
      text-align: center;
      border: 2px solid #dbeafe;
      border-radius: 18px;
      background: linear-gradient(145deg, white, #f5faff);
    }

    .word {
      color: var(--blue);
      font-size: clamp(32px, 8vw, 48px);
      font-weight: 800;
      word-break: break-word;
    }

    .meaning {
      display: none;
      margin-top: 15px;
      font-size: 22px;
      font-weight: 700;
    }

    .sentence {
      display: none;
      margin-top: 18px;
      padding: 14px;
      border-radius: 12px;
      background: #eff6ff;
      color: #1e3a8a;
      line-height: 1.7;
    }

    .source {
      margin-top: 7px;
      color: #64748b;
      font-size: 13px;
    }

    .type-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
      margin: 14px 0 20px;
    }

    .type-btn {
      min-height: 96px;
      color: #1e3a8a;
      border: 1px solid #bfdbfe;
      background: white;
    }

    .type-btn.selected {
      background: #eaf4ff;
      outline: 3px solid #93c5fd;
    }

    .quiz-box {
      min-height: 300px;
      padding: 22px 8px;
      text-align: center;
    }

    .guide {
      color: #64748b;
      font-size: 14px;
      line-height: 1.5;
    }

    .question {
      margin: 22px 0;
      color: var(--blue);
      font-size: 28px;
      font-weight: 800;
      line-height: 1.55;
      word-break: break-word;
    }

    .choice-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 10px;
    }

    .choice {
      min-height: 58px;
      color: #1e3a8a;
      border: 1px solid #bfdbfe;
      background: white;
      word-break: break-word;
    }

    .feedback {
      min-height: 52px;
      margin-top: 16px;
      line-height: 1.7;
      font-weight: 700;
    }

    .correct {
      color: var(--green);
    }

    .wrong {
      color: var(--red);
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .stat {
      padding: 14px 7px;
      border: 1px solid var(--line);
      border-radius: 12px;
      text-align: center;
    }

    .stat span {
      color: #64748b;
      font-size: 13px;
    }

    .stat strong {
      display: block;
      margin-top: 6px;
      color: var(--blue);
      font-size: 23px;
    }

    .wrong-item {
      margin: 9px 0;
      padding: 12px;
      border: 1px solid var(--line);
      border-left: 5px solid var(--red);
      border-radius: 10px;
      line-height: 1.6;
    }

    .loading {
      padding: 20px;
      color: #64748b;
      text-align: center;
    }

    @media (max-width: 540px) {
      .tabs {
        grid-template-columns: repeat(3, 1fr);
      }

      .choice-grid,
      .stats {
        grid-template-columns: 1fr;
      }

      .page {
        padding: 16px;
      }
    }
  </style>
</head>

<body>
  <header>
    <h1>📘 중1 영어 단어</h1>
    <p>교과서 예문 · 발음 · 테스트 · 오답 분석</p>
  </header>

  <main>
    <div class="tabs">
      <button class="tab active" data-page="study">📚 학습</button>
      <button class="tab" data-page="quiz">✏️ 테스트</button>
      <button class="tab" data-page="analysis">📊 오답 분석</button>
    </div>

    <!-- 단어 학습 -->
    <section id="study" class="page active">
      <h2>📚 단어 학습</h2>

      <div id="loadMessage" class="notice">
        단어장을 불러오는 중입니다.
      </div>

      <div id="studyContent" class="hidden">
        <label for="studyDay">학습할 Day</label>
        <select id="studyDay"></select>

        <div class="progress-text">
          <span id="studyCount"></span>
          <span id="studyUnit"></span>
        </div>

        <div class="progress">
          <div id="studyBar"></div>
        </div>

        <div class="word-card">
          <div id="studyWord" class="word"></div>

          <div class="row">
            <button class="primary" onclick="speakStudyWord()">
              🔊 단어 듣기
            </button>

            <button class="gray" onclick="showStudyAnswer()">
              뜻·예문 보기
            </button>
          </div>

          <div id="studyMeaning" class="meaning"></div>

          <div id="studySentenceBox" class="sentence">
            <div id="studySentence"></div>
            <div id="studySource" class="source"></div>

            <div class="row">
              <button class="primary" onclick="speakStudySentence()">
                🔊 예문 듣기
              </button>
            </div>
          </div>
        </div>

        <div id="studyButtons" class="row hidden">
          <button class="red" onclick="saveStudy(false)">
            😥 아직 어려워요
          </button>

          <button class="green" onclick="saveStudy(true)">
            😊 외웠어요
          </button>

          <button class="gray" onclick="nextStudy()">
            다음 단어 →
          </button>
        </div>
      </div>
    </section>

    <!-- 테스트 -->
    <section id="quiz" class="page">
      <h2>✏️ 테스트 유형</h2>

      <div class="type-grid">
        <button class="type-btn selected" data-type="krChoice">
          🇰🇷<br><br>한글 뜻 맞히기
        </button>

        <button class="type-btn" data-type="enChoice">
          🇬🇧<br><br>영단어 맞히기
        </button>

        <button class="type-btn" data-type="krInput">
          🇰🇷⌨️<br><br>한글 뜻 입력
        </button>

        <button class="type-btn" data-type="enInput">
          🇬🇧⌨️<br><br>영단어 입력
        </button>

        <button class="type-btn" data-type="blank">
          ✏️<br><br>문장 빈칸 입력
        </button>
      </div>

      <label for="quizDay">테스트할 Day</label>
      <select id="quizDay"></select>

      <label for="quizNumber">문제 수</label>
      <select id="quizNumber">
        <option value="10">10문제</option>
        <option value="20">20문제</option>
      </select>

      <div class="row" style="justify-content:flex-start">
        <button class="primary" onclick="startQuiz()">
          테스트 시작
        </button>
      </div>

      <div id="quizArea" class="hidden">
        <div class="progress-text">
          <span id="quizCount"></span>
          <span id="quizScore"></span>
        </div>

        <div class="progress">
          <div id="quizBar"></div>
        </div>

        <div class="quiz-box">
          <div id="quizGuide" class="guide"></div>
          <div id="quizQuestion" class="question"></div>

          <div id="choiceArea" class="choice-grid"></div>

          <div id="inputArea" class="hidden">
            <input
              id="quizInput"
              autocomplete="off"
              placeholder="답을 입력하세요"
            >

            <div class="row">
              <button class="primary" onclick="checkInputAnswer()">
                정답 확인
              </button>
            </div>
          </div>

          <div id="quizFeedback" class="feedback"></div>

          <button
            id="nextQuizButton"
            class="gray hidden"
            onclick="nextQuiz()"
          >
            다음 문제 →
          </button>
        </div>
      </div>
    </section>

    <!-- 오답 분석 -->
    <section id="analysis" class="page">
      <h2>📊 오답 분석</h2>

      <div class="stats">
        <div class="stat">
          <span>전체 풀이 수</span>
          <strong id="attemptCount">0</strong>
        </div>

        <div class="stat">
          <span>전체 정답률</span>
          <strong id="accuracy">0%</strong>
        </div>

        <div class="stat">
          <span>오답 단어 수</span>
          <strong id="wrongCount">0</strong>
        </div>
      </div>

      <h3>🔥 가장 많이 틀린 단어</h3>
      <div id="wrongList"></div>

      <div class="row">
        <button class="orange" onclick="startWrongQuiz()">
          오답 단어만 재시험
        </button>

        <button class="red" onclick="resetProgress()">
          학습 기록 초기화
        </button>
      </div>
    </section>
  </main>

  <script>
    let WORDS = [];
    let studyList = [];
    let studyIndex = 0;

    let testType = "krChoice";
    let quizList = [];
    let quizIndex = 0;
    let quizCorrect = 0;
    let currentQuizWord = null;
    let hasAnswered = false;

    const $ = (id) => document.getElementById(id);

    function normalize(text) {
      return String(text || "")
        .toLowerCase()
        .trim()
        .replace(/[.,!?'"“”‘’]/g, "")
        .replace(/\s+/g, " ");
    }

    function escapeHtml(text) {
      return String(text || "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    function escapeRegex(text) {
      return String(text || "")
        .replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
    }

    function speak(text) {
      window.speechSynthesis.cancel();

      const speech = new SpeechSynthesisUtterance(text);
      speech.lang = "en-US";
      speech.rate = 0.82;
      speech.pitch = 1;

      window.speechSynthesis.speak(speech);
    }

    function callServer(functionName, ...args) {
      return new Promise((resolve, reject) => {
        google.script.run
          .withSuccessHandler(resolve)
          .withFailureHandler((error) => {
            alert("오류가 발생했습니다.\n" + error.message);
            reject(error);
          })[functionName](...args);
      });
    }

    function getDays() {
      return [...new Set(WORDS.map((word) => word.day))]
        .sort((a, b) => a - b);
    }

    function randomItems(array, count) {
      return [...array]
        .sort(() => Math.random() - 0.5)
        .slice(0, count);
    }

    function setDayOptions() {
      const days = getDays();

      const options = days
        .map((day) => {
          const count = WORDS.filter((word) => word.day === day).length;
          return `<option value="${day}">Day ${day} (${count}개)</option>`;
        })
        .join("");

      $("studyDay").innerHTML = options;
      $("quizDay").innerHTML = options;
    }

    async function loadAllWords() {
      try {
        const days = await callServer("getDays");

        let allWords = [];

        for (const day of days) {
          const words = await callServer("getWordsByDay", day);
          allWords = allWords.concat(words);
        }

        WORDS = allWords;

        if (!WORDS.length) {
          $("loadMessage").textContent =
            "Words 시트에 단어가 없습니다.";
          return;
        }

        $("loadMessage").classList.add("hidden");
        $("studyContent").classList.remove("hidden");

        setDayOptions();
        prepareStudy();
        renderAnalysis();
      } catch (error) {
        $("loadMessage").textContent =
          "단어장을 불러오지 못했습니다. Words 시트 이름과 Apps Script 코드를 확인하세요.";
      }
    }

    /* 단어 학습 */

    function prepareStudy() {
      if (!WORDS.length) return;

      const day = Number($("studyDay").value);

      studyList = WORDS.filter((word) => word.day === day);
      studyIndex = 0;

      renderStudy();
    }

    function renderStudy() {
      if (!studyList.length) return;

      const item = studyList[studyIndex];

      $("studyWord").textContent = item.word;
      $("studyMeaning").textContent = item.meaning;
      $("studySentence").textContent = item.sentence;
      $("studySource").textContent =
        `교과서 출처: ${item.unit} · 단어 번호 ${item.no}`;

      $("studyMeaning").style.display = "none";
      $("studySentenceBox").style.display = "none";
      $("studyButtons").classList.add("hidden");

      $("studyCount").textContent =
        `${studyIndex + 1} / ${studyList.length}`;

      $("studyUnit").textContent = item.unit;

      $("studyBar").style.width =
        `${((studyIndex + 1) / studyList.length) * 100}%`;
    }

    function showStudyAnswer() {
      $("studyMeaning").style.display = "block";
      $("studySentenceBox").style.display = "block";
      $("studyButtons").classList.remove("hidden");
    }

    function speakStudyWord() {
      if (studyList[studyIndex]) {
        speak(studyList[studyIndex].word);
      }
    }

    function speakStudySentence() {
      if (studyList[studyIndex]) {
        speak(studyList[studyIndex].sentence);
      }
    }

    async function saveStudy(correct) {
      const item = studyList[studyIndex];

      await callServer("saveStudyResult", {
        wordNo: item.no,
        mode: "study",
        correct: correct
      });

      nextStudy();
    }

    function nextStudy() {
      studyIndex += 1;

      if (studyIndex >= studyList.length) {
        alert("오늘 선택한 Day의 단어를 모두 확인했어요! 🎉");
        studyIndex = 0;
      }

      renderStudy();
    }

    /* 테스트 */

    function makeChoices(correctWord, field) {
      const sameDayWords = WORDS.filter(
        (word) => word.day === correctWord.day && word.no !== correctWord.no
      );

      const choices = [
        correctWord,
        ...randomItems(sameDayWords, 3)
      ];

      return randomItems(choices, choices.length).map((word) => ({
        word,
        text: field === "meaning" ? word.meaning : word.word
      }));
    }

    function startQuiz(customWords = null) {
      if (!WORDS.length) {
        alert("단어장을 불러오는 중입니다.");
        return;
      }

      const day = Number($("quizDay").value);
      const count = Number($("quizNumber").value);

      const source =
        customWords || WORDS.filter((word) => word.day === day);

      quizList = randomItems(source, Math.min(count, source.length));
      quizIndex = 0;
      quizCorrect = 0;

      $("quizArea").classList.remove("hidden");
      renderQuiz();
    }

    function renderQuiz() {
      if (quizIndex >= quizList.length) {
        showQuizComplete();
        return;
      }

      currentQuizWord = quizList[quizIndex];
      hasAnswered = false;

      $("quizCount").textContent =
        `${quizIndex + 1} / ${quizList.length}번`;

      $("quizScore").textContent =
        `정답 ${quizCorrect}개`;

      $("quizBar").style.width =
        `${(quizIndex / quizList.length) * 100}%`;

      $("choiceArea").innerHTML = "";
      $("inputArea").classList.add("hidden");
      $("quizFeedback").textContent = "";
      $("quizFeedback").className = "feedback";
      $("nextQuizButton").classList.add("hidden");

      if (testType === "krChoice") {
        $("quizGuide").textContent =
          "영단어에 알맞은 한글 뜻을 고르세요.";

        $("quizQuestion").textContent =
          currentQuizWord.word;

        speak(currentQuizWord.word);

        renderChoices(makeChoices(currentQuizWord, "meaning"));
      }

      if (testType === "enChoice") {
        $("quizGuide").textContent =
          "한글 뜻에 알맞은 영단어를 고르세요.";

        $("quizQuestion").textContent =
          currentQuizWord.meaning;

        renderChoices(makeChoices(currentQuizWord, "word"));
      }

      if (testType === "krInput") {
        $("quizGuide").textContent =
          "영단어의 한글 뜻을 직접 입력하세요.";

        $("quizQuestion").textContent =
          currentQuizWord.word;

        speak(currentQuizWord.word);

        showInput("한글 뜻을 입력하세요");
      }

      if (testType === "enInput") {
        $("quizGuide").textContent =
          "한글 뜻에 알맞은 영단어를 직접 입력하세요.";

        $("quizQuestion").textContent =
          currentQuizWord.meaning;

        showInput("영단어를 입력하세요");
      }

      if (testType === "blank") {
        $("quizGuide").textContent =
          "교과서 문장의 빈칸에 들어갈 영단어를 입력하세요.";

        const target = currentQuizWord.word;
        const regex = new RegExp(
          escapeRegex(target)
            .replace(/~/g, ".+?")
            .replace(/\s+/g, "\\s+"),
          "i"
        );

        let sentence =
          currentQuizWord.sentence.replace(regex, "______");

        if (sentence === currentQuizWord.sentence) {
          sentence =
            `${currentQuizWord.sentence}<br><br>` +
            `<span style="font-size:15px;color:#64748b">` +
            `뜻: ${escapeHtml(currentQuizWord.meaning)}</span>`;
        }

        $("quizQuestion").innerHTML = sentence;

        showInput("영단어를 입력하세요");
      }
    }

    function renderChoices(choices) {
      $("choiceArea").innerHTML = "";

      choices.forEach((choice) => {
        const button = document.createElement("button");

        button.className = "choice";
        button.textContent = choice.text;

        button.addEventListener("click", () => {
          checkChoice(choice.word.no);
        });

        $("choiceArea").appendChild(button);
      });
    }

    function showInput(placeholder) {
      $("inputArea").classList.remove("hidden");
      $("quizInput").value = "";
      $("quizInput").placeholder = placeholder;

      setTimeout(() => {
        $("quizInput").focus();
      }, 100);
    }

    function checkChoice(answerNo) {
      if (hasAnswered) return;

      finishQuiz(answerNo === currentQuizWord.no);
    }

    function checkInputAnswer() {
      if (hasAnswered) return;

      const answer = normalize($("quizInput").value);

      if (!answer) {
        alert("답을 입력해 주세요.");
        return;
      }

      let correct = false;

      if (testType === "krInput") {
        const answers = currentQuizWord.meaning
          .split(/[,，·/()]/)
          .map((text) => normalize(text))
          .filter(Boolean);

        correct =
          answers.includes(answer) ||
          answer === normalize(currentQuizWord.meaning);
      } else {
        correct =
          answer === normalize(currentQuizWord.word);
      }

      finishQuiz(correct);
    }

    async function finishQuiz(correct) {
      hasAnswered = true;

      await callServer("saveStudyResult", {
        wordNo: currentQuizWord.no,
        mode: testType,
        correct: correct
      });

      if (correct) {
        quizCorrect += 1;

        $("quizFeedback").innerHTML = `
          ✅ 정답!<br>
          <small>${escapeHtml(currentQuizWord.sentence)}</small>
        `;

        $("quizFeedback").className = "feedback correct";
      } else {
        $("quizFeedback").innerHTML = `
          ❌ 오답<br>
          정답: <b>${escapeHtml(currentQuizWord.word)}</b>
          — ${escapeHtml(currentQuizWord.meaning)}<br>
          <small>${escapeHtml(currentQuizWord.sentence)}</small>
        `;

        $("quizFeedback").className = "feedback wrong";
      }

      $("quizScore").textContent =
        `정답 ${quizCorrect}개`;

      $("nextQuizButton").classList.remove("hidden");
    }

    function nextQuiz() {
      quizIndex += 1;
      renderQuiz();
    }

    function showQuizComplete() {
      const rate = Math.round(
        (quizCorrect / quizList.length) * 100
      );

      $("quizCount").textContent = "테스트 완료";
      $("quizScore").textContent =
        `${quizList.length}문제 중 ${quizCorrect}문제 정답`;

      $("quizBar").style.width = "100%";

      $("quizGuide").textContent =
        "위에서 다른 테스트 유형을 선택하고 테스트 시작을 누르면 다시 공부할 수 있어요.";

      $("quizQuestion").innerHTML = `
        🎉 테스트 완료!<br><br>
        <span style="font-size:22px">정답률 ${rate}%</span>
      `;

      $("choiceArea").innerHTML = "";
      $("inputArea").classList.add("hidden");
      $("quizFeedback").textContent = "";
      $("nextQuizButton").classList.add("hidden");

      renderAnalysis();
    }

    /* 오답 분석 */

    async function renderAnalysis() {
      try {
        const stats = await callServer("getStatistics");
        const wrongWords = await callServer("getWrongWords");

        $("attemptCount").textContent = stats.attempts;
        $("accuracy").textContent = `${stats.accuracy}%`;
        $("wrongCount").textContent = stats.wrongWords;

        if (!wrongWords.length) {
          $("wrongList").innerHTML =
            `<p style="color:#64748b">아직 오답이 없어요. 테스트를 시작해 보세요. 😊</p>`;

          return;
        }

        $("wrongList").innerHTML = wrongWords
          .slice(0, 30)
          .map((item) => {
            const rate = item.attempts
              ? Math.round((item.correct / item.attempts) * 100)
              : 0;

            return `
              <div class="wrong-item">
                <b>${escapeHtml(item.word)}</b>
                — ${escapeHtml(item.meaning)}<br>
                틀린 횟수: <b>${item.wrong}회</b>
                · 정답률: ${rate}%<br>
                <small>${escapeHtml(item.sentence)}</small>
              </div>
            `;
          })
          .join("");
      } catch (error) {
        console.error(error);
      }
    }

    async function startWrongQuiz() {
      const wrongWords = await callServer("getWrongWords");

      if (!wrongWords.length) {
        alert("아직 오답 단어가 없습니다.");
        return;
      }

      const usableWords = WORDS.filter((word) =>
        wrongWords.some((wrong) => wrong.no === word.no)
      );

      document.querySelector('[data-page="quiz"]').click();

      setTimeout(() => {
        startQuiz(usableWords);
      }, 100);
    }

    async function resetProgress() {
      const answer = confirm(
        "학습 기록과 오답 기록을 모두 초기화할까요?"
      );

      if (!answer) return;

      await callServer("resetMyProgress");

      renderAnalysis();

      alert("학습 기록을 초기화했어요.");
    }

    /* 탭 */

    document.querySelectorAll(".tab").forEach((tab) => {
      tab.addEventListener("click", () => {
        document.querySelectorAll(".tab").forEach((item) => {
          item.classList.remove("active");
        });

        document.querySelectorAll(".page").forEach((item) => {
          item.classList.remove("active");
        });

        tab.classList.add("active");
        $(tab.dataset.page).classList.add("active");

        if (tab.dataset.page === "analysis") {
          renderAnalysis();
        }
      });
    });

    /* 테스트 유형 */

    document.querySelectorAll(".type-btn").forEach((button) => {
      button.addEventListener("click", () => {
        document.querySelectorAll(".type-btn").forEach((item) => {
          item.classList.remove("selected");
        });

        button.classList.add("selected");
        testType = button.dataset.type;
      });
    });

    $("studyDay").addEventListener("change", prepareStudy);

    $("quizInput").addEventListener("keydown", (event) => {
      if (event.key === "Enter") {
        checkInputAnswer();
      }
    });

    window.addEventListener("load", loadAllWords);
  </script>
</body>
</html>
