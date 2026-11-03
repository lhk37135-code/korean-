[5_lesson_10.html](https://github.com/user-attachments/files/34298328/5_lesson_10.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>5학년 영어 Lesson 10. How Much Are These Socks? 스마트 퀴즈</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Jua&family=Noto+Sans+KR:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Noto Sans KR', sans-serif;
      background: linear-gradient(135deg, #e0f2fe 0%, #fef3c7 100%);
      min-height: 100vh;
    }
    .font-jua {
      font-family: 'Jua', sans-serif;
    }
    .shake {
      animation: shake 0.4s cubic-bezier(.36,.07,.19,.97) both;
    }
    @keyframes shake {
      10%, 90% { transform: translate3d(-1px, 0, 0); }
      20%, 80% { transform: translate3d(2px, 0, 0); }
      30%, 50%, 70% { transform: translate3d(-4px, 0, 0); }
      40%, 60% { transform: translate3d(4px, 0, 0); }
    }
    .pop-in {
      animation: popIn 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
    }
    @keyframes popIn {
      0% { transform: scale(0.85); opacity: 0; }
      100% { transform: scale(1); opacity: 1; }
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 8px;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 8px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, collection, addDoc, onSnapshot, deleteDoc, doc, getDocs } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'elem5-english-lesson10';
    const firebaseConfig = typeof __firebase_config !== 'undefined' 
      ? JSON.parse(__firebase_config) 
      : { apiKey: "demo", authDomain: "demo.firebaseapp.com", projectId: "demo" };

    let db = null;
    let auth = null;
    let firebaseUser = null;

    window.cloudRecords = [];

    async function initCloud() {
      try {
        const app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);

        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          const credentials = await signInWithCustomToken(auth, __initial_auth_token);
          firebaseUser = credentials.user;
        } else {
          const credentials = await signInAnonymously(auth);
          firebaseUser = credentials.user;
        }

        listenToCloudData();
      } catch (err) {
        console.warn("Cloud synchronization notice:", err);
      }
    }

    function listenToCloudData() {
      if (!db || !firebaseUser) return;
      
      // Strict Rule 1 Path: /artifacts/{appId}/public/data/quiz_results
      const quizCol = collection(db, 'artifacts', appId, 'public', 'data', 'quiz_results');
      
      onSnapshot(quizCol, (snapshot) => {
        const data = [];
        snapshot.forEach((d) => {
          data.push({ id: d.id, ...d.data() });
        });
        window.cloudRecords = data;
        if (typeof window.renderCloudViews === 'function') {
          window.renderCloudViews();
        }
      }, (error) => {
        console.error("Firestore snapshot error:", error);
      });
    }

    window.saveRecordToCloud = async function(record) {
      if (!db || !firebaseUser) {
        // Fallback local memory
        window.cloudRecords.push({ id: 'local_' + Date.now(), ...record });
        if (typeof window.renderCloudViews === 'function') window.renderCloudViews();
        return;
      }
      try {
        const quizCol = collection(db, 'artifacts', appId, 'public', 'data', 'quiz_results');
        await addDoc(quizCol, record);
      } catch (e) {
        console.error("Error saving score:", e);
      }
    };

    window.clearAllCloudRecords = async function() {
      if (!db || !firebaseUser) {
        window.cloudRecords = [];
        if (typeof window.renderCloudViews === 'function') window.renderCloudViews();
        return;
      }
      try {
        const quizCol = collection(db, 'artifacts', appId, 'public', 'data', 'quiz_results');
        const snapshot = await getDocs(quizCol);
        const promises = [];
        snapshot.forEach((docSnapshot) => {
          promises.push(deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'quiz_results', docSnapshot.id)));
        });
        await Promise.all(promises);
      } catch (e) {
        console.error("Error clearing records:", e);
      }
    };

    window.addEventListener('DOMContentLoaded', initCloud);
  </script>
</head>
<body class="p-3 sm:p-5 flex flex-col justify-between">

  <!-- Header Header Navigation -->
  <header class="max-w-4xl w-full mx-auto flex items-center justify-between pb-3 border-b-2 border-sky-200">
    <div class="flex items-center gap-2">
      <span class="text-3xl">🧦</span>
      <div>
        <span class="bg-sky-500 text-white font-jua text-xs px-2.5 py-0.5 rounded-full shadow-sm">초등 5학년 영어</span>
        <h1 class="text-xl sm:text-2xl font-jua text-sky-900 tracking-tight">Lesson 10. How Much Are These Socks?</h1>
      </div>
    </div>
    
    <!-- Teacher Mode Button -->
    <button onclick="openTeacherAuthModal()" class="flex items-center gap-1.5 bg-indigo-600 hover:bg-indigo-700 text-white font-jua px-3.5 py-2 rounded-2xl shadow-md transition transform active:scale-95 text-xs sm:text-sm">
      <span>👩‍🏫</span>
      <span>선생님 관리자 모드</span>
    </button>
  </header>

  <!-- Main Workspace -->
  <main class="max-w-3xl w-full mx-auto bg-white/95 backdrop-blur-md rounded-3xl shadow-xl border-4 border-sky-200 p-5 sm:p-8 flex-1 flex flex-col justify-center my-4">
    
    <!-- 1. START SCREEN -->
    <div id="start-screen" class="space-y-6 py-2">
      <div class="text-center space-y-2">
        <div class="text-5xl sm:text-6xl my-2 flex justify-center gap-3">
          <span>🧤</span><span>🕶️</span><span>🧢</span><span>🏷️</span>
        </div>
        <h2 class="text-2xl sm:text-3xl font-jua text-sky-950">물건의 가격과 수량을 묻고 답하는 단원 복습!</h2>
        <p class="text-gray-600 text-sm sm:text-base leading-relaxed">
          총 <b>20문제</b>의 퀴즈가 준비되어 있어요.<br>
          <span class="inline-block bg-emerald-100 text-emerald-800 font-bold px-2 py-0.5 rounded-md text-xs">하 6문제</span>
          <span class="inline-block bg-amber-100 text-amber-800 font-bold px-2 py-0.5 rounded-md text-xs">중 7문제</span>
          <span class="inline-block bg-rose-100 text-rose-800 font-bold px-2 py-0.5 rounded-md text-xs">상 7문제</span><br>
          스피드와 정답률로 실시간 클래스 순위에 도전해 보세요!
        </p>
      </div>

      <!-- Student Registration Form -->
      <div class="bg-sky-50/80 p-5 rounded-2xl border-2 border-sky-200 space-y-4">
        <div>
          <label class="block font-jua text-sky-900 text-base mb-1.5">
            🏫 학급(반)을 선택해 주세요
          </label>
          <div class="grid grid-cols-4 gap-2">
            <button type="button" onclick="selectClass('1반')" id="class-btn-1반" class="class-select-btn py-2.5 rounded-xl border-2 border-sky-300 bg-white font-jua text-sky-900 hover:bg-sky-100 transition shadow-sm">1반</button>
            <button type="button" onclick="selectClass('2반')" id="class-btn-2반" class="class-select-btn py-2.5 rounded-xl border-2 border-sky-300 bg-white font-jua text-sky-900 hover:bg-sky-100 transition shadow-sm">2반</button>
            <button type="button" onclick="selectClass('3반')" id="class-btn-3반" class="class-select-btn py-2.5 rounded-xl border-2 border-sky-300 bg-white font-jua text-sky-900 hover:bg-sky-100 transition shadow-sm">3반</button>
            <button type="button" onclick="selectClass('4반')" id="class-btn-4반" class="class-select-btn py-2.5 rounded-xl border-2 border-sky-300 bg-white font-jua text-sky-900 hover:bg-sky-100 transition shadow-sm">4반</button>
          </div>
          <input type="hidden" id="student-class" value="1반">
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label for="student-number" class="block font-jua text-sky-900 text-sm sm:text-base mb-1">
              🔢 번호 (선택)
            </label>
            <input type="number" id="student-number" min="1" max="40" placeholder="예: 12" 
              class="w-full px-4 py-2.5 rounded-xl border-2 border-sky-300 focus:outline-none focus:border-sky-500 font-jua text-base text-gray-800 shadow-inner">
          </div>
          <div>
            <label for="student-name" class="block font-jua text-sky-900 text-sm sm:text-base mb-1">
              ✏️ 학생 이름 <span class="text-rose-500">*</span>
            </label>
            <input type="text" id="student-name" placeholder="예: 김민준" 
              class="w-full px-4 py-2.5 rounded-xl border-2 border-sky-300 focus:outline-none focus:border-sky-500 font-jua text-base text-gray-800 shadow-inner"
              onkeypress="if(event.key==='Enter') startQuiz()">
          </div>
        </div>
        <p id="name-error" class="hidden text-xs text-rose-600 font-bold">⚠️ 이름을 입력해야 퀴즈를 시작할 수 있습니다!</p>
      </div>

      <!-- Key Words Summary Banner -->
      <div class="bg-amber-50 p-4 rounded-2xl border border-amber-200 text-xs sm:text-sm text-amber-950 space-y-1">
        <h3 class="font-jua text-amber-900 text-sm flex items-center gap-1">
          <span>💡 10단원 핵심 단어 & 핵심 표현 미리보기</span>
        </h3>
        <p>• <b>단어:</b> socks, sale, size, cost, live, cheap, free, large, gloves, sunglasses, won, small, hundred, thousand</p>
        <p>• <b>표현:</b> How much are these gloves? / They're 10,000 won. / What size do you want? / Small, please.</p>
      </div>

      <button onclick="startQuiz()" class="w-full py-4 bg-sky-500 hover:bg-sky-600 text-white font-jua text-xl rounded-2xl shadow-lg hover:shadow-xl transition transform active:scale-95 flex items-center justify-center gap-2">
        <span>🚀 퀴즈 시작하기!</span>
      </button>
    </div>

    <!-- 2. QUIZ SCREEN -->
    <div id="quiz-screen" class="hidden flex-col h-full justify-between space-y-5">
      <!-- Top Status Bar -->
      <div>
        <div class="flex justify-between items-center text-xs sm:text-sm font-jua text-sky-800 mb-2">
          <span id="question-number" class="bg-sky-100 text-sky-900 px-3 py-1 rounded-full border border-sky-300">문제 1 / 20</span>
          <span id="timer-display" class="bg-amber-100 text-amber-900 px-3 py-1 rounded-full border border-amber-300 font-bold">⏱️ 0.0초</span>
          <span id="score-text" class="bg-emerald-100 text-emerald-900 px-3 py-1 rounded-full border border-emerald-300">점수: 0점</span>
        </div>
        <div class="w-full bg-gray-200 rounded-full h-3 overflow-hidden shadow-inner">
          <div id="progress-bar" class="bg-sky-500 h-3 rounded-full transition-all duration-300" style="width: 5%"></div>
        </div>
      </div>

      <!-- Question Header & Difficulty Badge -->
      <div class="space-y-3">
        <div class="flex items-center justify-between flex-wrap gap-2">
          <div class="flex items-center gap-2">
            <span id="difficulty-badge" class="text-xs font-jua px-3 py-1 rounded-full border shadow-sm">
              난이도
            </span>
            <span id="question-type-badge" class="bg-gray-100 text-gray-700 text-xs font-jua px-3 py-1 rounded-full border border-gray-300">
              유형
            </span>
          </div>
          
          <button id="tts-btn" onclick="speakCurrentQuestion()" class="hidden items-center gap-1 text-xs bg-amber-100 hover:bg-amber-200 text-amber-900 font-jua px-3 py-1 rounded-full border border-amber-300 transition shadow-sm">
            <span>🔊 발음 들기 (TTS)</span>
          </button>
        </div>

        <h3 id="question-text" class="text-lg sm:text-xl font-bold text-gray-800 leading-relaxed pt-1">
          질문 텍스트 영역입니다.
        </h3>
      </div>

      <!-- Interactive Answer Area -->
      <div id="answer-area" class="min-h-[200px] flex flex-col justify-center space-y-3 my-2">
        <!-- Content inserted dynamically via JavaScript -->
      </div>

      <!-- Feedback Area -->
      <div id="feedback-container" class="hidden p-4 rounded-2xl text-center font-jua text-base sm:text-lg pop-in">
        <div id="feedback-text"></div>
        <div id="explanation-text" class="text-xs sm:text-sm font-normal mt-1 opacity-90"></div>
      </div>

      <!-- Next Question Button -->
      <button id="next-btn" onclick="nextQuestion()" class="hidden w-full py-3 bg-emerald-500 hover:bg-emerald-600 text-white font-jua text-lg rounded-2xl shadow-md transition transform active:scale-95">
        다음 문제로 ▶
      </button>
    </div>

    <!-- 3. RESULT SCREEN -->
    <div id="result-screen" class="hidden text-center space-y-5 py-2">
      <div class="text-6xl" id="result-emoji">🎉</div>
      <div>
        <div class="inline-block bg-sky-100 text-sky-900 font-jua text-xs sm:text-sm px-3 py-1 rounded-full mb-1">
          👤 학생: <span id="learner-name-display" class="font-bold text-sky-950"></span>
        </div>
        <h2 class="text-2xl sm:text-3xl font-jua text-sky-900 mb-1" id="result-title">수고하셨습니다!</h2>
        <p class="text-gray-600 text-sm">Lesson 10 단어와 핵심 표현 복습을 마쳤습니다.</p>
      </div>

      <div class="bg-gradient-to-r from-sky-50 to-amber-50 border-2 border-sky-200 p-4 rounded-2xl space-y-2 shadow-sm">
        <div class="text-3xl sm:text-4xl font-jua text-sky-600" id="final-score">0 / 2000</div>
        <div class="text-2xl" id="star-rating">⭐⭐⭐</div>
        <p id="result-comment" class="text-sm font-bold text-sky-800">정말 멋져요!</p>
      </div>

      <!-- Tabs for Review vs Class Leaderboard -->
      <div class="flex border-b border-gray-200 font-jua text-sm">
        <button id="tab-review-btn" onclick="switchResultTab('review')" class="flex-1 py-2.5 border-b-2 border-sky-600 text-sky-700 font-bold transition">
          📝 내 맞힌/틀린 문제 보기
        </button>
        <button id="tab-ranking-btn" onclick="switchResultTab('ranking')" class="flex-1 py-2.5 border-b-2 border-transparent text-gray-500 hover:text-sky-600 transition">
          🏆 명예의 전당 (실시간 순위)
        </button>
      </div>

      <!-- Tab 1: Detailed Student Review -->
      <div id="tab-review-content" class="space-y-3 text-left">
        <div class="flex justify-between items-center px-1">
          <span class="text-xs text-gray-500 font-jua">클릭하여 문제별 정답과 오답 해설을 확인하세요.</span>
          <span id="score-summary-badge" class="text-xs bg-sky-100 text-sky-800 px-2 py-1 rounded-md font-bold"></span>
        </div>
        <div id="review-list" class="space-y-2 max-h-64 overflow-y-auto pr-1">
          <!-- Filled dynamically -->
        </div>
      </div>

      <!-- Tab 2: Class Leaderboard (ThinkerBell style) -->
      <div id="tab-ranking-content" class="hidden space-y-3 text-left">
        <div class="bg-sky-50/70 border border-sky-200 rounded-2xl p-3">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <h4 class="font-jua text-sky-900 text-sm flex items-center gap-1">
              <span>🥇 실시간 반별 랭킹</span>
            </h4>
            <div class="flex gap-1">
              <button onclick="setLeaderboardFilter('ALL')" id="filter-btn-ALL" class="px-2 py-1 rounded-lg text-xs font-jua bg-sky-500 text-white shadow">전체</button>
              <button onclick="setLeaderboardFilter('1반')" id="filter-btn-1반" class="px-2 py-1 rounded-lg text-xs font-jua bg-white text-sky-900 border border-sky-300">1반</button>
              <button onclick="setLeaderboardFilter('2반')" id="filter-btn-2반" class="px-2 py-1 rounded-lg text-xs font-jua bg-white text-sky-900 border border-sky-300">2반</button>
              <button onclick="setLeaderboardFilter('3반')" id="filter-btn-3반" class="px-2 py-1 rounded-lg text-xs font-jua bg-white text-sky-900 border border-sky-300">3반</button>
              <button onclick="setLeaderboardFilter('4반')" id="filter-btn-4반" class="px-2 py-1 rounded-lg text-xs font-jua bg-white text-sky-900 border border-sky-300">4반</button>
            </div>
          </div>
          <p class="text-[11px] text-sky-800 mb-2 font-jua">⚡ 정확하게 맞히고 빠른 시간 내에 제출할수록 스피드 보너스 점수가 더 높아집니다!</p>
          <div class="max-h-60 overflow-y-auto">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead>
                <tr class="border-b border-sky-200 text-sky-800 font-jua">
                  <th class="py-1.5 px-1 w-12 text-center">순위</th>
                  <th class="py-1.5 px-1">반 / 학생 이름</th>
                  <th class="py-1.5 px-1 text-center">정답 개수</th>
                  <th class="py-1.5 px-1 text-center">풀이 시간</th>
                  <th class="py-1.5 px-1 text-right">최종 점수</th>
                </tr>
              </thead>
              <tbody id="leaderboard-body" class="divide-y divide-sky-100 font-jua">
                <!-- Filled dynamically -->
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <div class="pt-2 flex gap-2">
        <button onclick="restartQuiz()" class="flex-1 py-3 bg-sky-500 hover:bg-sky-600 text-white font-jua text-base rounded-2xl shadow-md transition transform active:scale-95">
          🔄 다른 이름으로 변경
        </button>
        <button onclick="rechallengeSameUser()" class="flex-1 py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-jua text-base rounded-2xl shadow-md transition transform active:scale-95">
          ⚡ 다시 도전하기
        </button>
      </div>
    </div>

  </main>

  <!-- 4. TEACHER / ADMIN MODAL & DASHBOARD -->
  <!-- Auth Modal -->
  <div id="teacher-auth-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-sm z-50 flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl p-6 max-w-sm w-full shadow-2xl border-4 border-indigo-200 space-y-4 font-jua">
      <div class="text-center space-y-1">
        <span class="text-4xl">👩‍🏫</span>
        <h3 class="text-xl text-indigo-950">담임교사 전용 로그인</h3>
        <p class="text-xs text-gray-500 font-sans">모든 학생들의 평가 결과 및 오답 제출 내역을 관리합니다.</p>
      </div>
      <div>
        <label for="teacher-pin" class="block text-xs text-indigo-900 mb-1">비밀번호</label>
        <input type="password" id="teacher-pin" placeholder="비밀번호 입력" 
          class="w-full px-4 py-2.5 rounded-xl border-2 border-indigo-200 focus:outline-none focus:border-indigo-500 text-center text-lg tracking-widest font-sans"
          onkeypress="if(event.key==='Enter') verifyTeacherPin()">
        <p id="pin-error" class="hidden text-xs text-rose-600 font-sans mt-1">⚠️ 비밀번호가 맞지 않습니다.</p>
      </div>
      <div class="flex gap-2">
        <button onclick="closeTeacherAuthModal()" class="flex-1 py-2.5 bg-gray-200 hover:bg-gray-300 text-gray-800 rounded-xl">취소</button>
        <button onclick="verifyTeacherPin()" class="flex-1 py-2.5 bg-indigo-600 hover:bg-indigo-700 text-white rounded-xl">확인</button>
      </div>
    </div>
  </div>

  <!-- Full Teacher Admin Dashboard Modal -->
  <div id="teacher-dashboard-modal" class="hidden fixed inset-0 bg-slate-900/70 backdrop-blur-md z-50 flex items-center justify-center p-2 sm:p-5 overflow-y-auto">
    <div class="bg-white rounded-3xl max-w-4xl w-full max-h-[90vh] flex flex-col shadow-2xl border-4 border-indigo-300 overflow-hidden">
      <!-- Admin Header -->
      <div class="bg-indigo-700 text-white p-4 flex justify-between items-center">
        <div class="flex items-center gap-2">
          <span class="text-2xl">📊</span>
          <div>
            <h3 class="font-jua text-lg sm:text-xl">띵커벨 스타일 - 학급 평가 결과 관리 시스템</h3>
            <p class="text-xs text-indigo-200 font-sans">Lesson 10. How Much Are These Socks? 전체 평가 현황</p>
          </div>
        </div>
        <button onclick="closeTeacherDashboard()" class="text-indigo-200 hover:text-white font-bold text-2xl px-2">✕</button>
      </div>

      <!-- Admin Toolbar -->
      <div class="p-4 bg-indigo-50/60 border-b border-indigo-100 flex flex-wrap justify-between items-center gap-3 font-jua text-xs sm:text-sm">
        <div class="flex items-center gap-2 flex-wrap">
          <span class="text-indigo-900">필터:</span>
          <select id="admin-class-filter" onchange="renderAdminDashboard()" class="px-3 py-1.5 rounded-xl border-2 border-indigo-200 bg-white text-indigo-900 font-jua">
            <option value="ALL">전체 학급</option>
            <option value="1반">1반</option>
            <option value="2반">2반</option>
            <option value="3반">3반</option>
            <option value="4반">4반</option>
          </select>
        </div>

        <div class="flex items-center gap-2">
          <button onclick="exportToCsv()" class="bg-emerald-600 hover:bg-emerald-700 text-white px-3 py-1.5 rounded-xl transition shadow-sm">
            📥 CSV 다운로드
          </button>
          <button onclick="confirmClearRecords()" class="bg-rose-600 hover:bg-rose-700 text-white px-3 py-1.5 rounded-xl transition shadow-sm">
            🗑️ 전체 기록 초기화
          </button>
        </div>
      </div>

      <!-- Admin Content Body -->
      <div class="p-4 sm:p-6 overflow-y-auto flex-1 space-y-5">
        <!-- Class Summary Cards -->
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
          <div class="bg-sky-50 border border-sky-200 p-3 rounded-2xl text-center font-jua">
            <div class="text-xs text-sky-700">총 응시 학생</div>
            <div class="text-2xl text-sky-950 font-bold" id="admin-stat-total">0명</div>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 p-3 rounded-2xl text-center font-jua">
            <div class="text-xs text-emerald-700">평균 점수</div>
            <div class="text-2xl text-emerald-950 font-bold" id="admin-stat-avg-score">0점</div>
          </div>
          <div class="bg-amber-50 border border-amber-200 p-3 rounded-2xl text-center font-jua">
            <div class="text-xs text-amber-700">평균 정답률</div>
            <div class="text-2xl text-amber-950 font-bold" id="admin-stat-avg-acc">0%</div>
          </div>
          <div class="bg-purple-50 border border-purple-200 p-3 rounded-2xl text-center font-jua">
            <div class="text-xs text-purple-700">평균 풀이시간</div>
            <div class="text-2xl text-purple-950 font-bold" id="admin-stat-avg-time">0초</div>
          </div>
        </div>

        <!-- Student Submission Table -->
        <div class="bg-white border border-gray-200 rounded-2xl overflow-hidden shadow-sm">
          <div class="p-3 bg-gray-50 border-b border-gray-200 font-jua text-sm text-gray-800 flex justify-between items-center">
            <span>📋 학생별 제출 현황 (이름을 클릭하면 문항별 오답 상세 분석이 나옵니다)</span>
            <span id="admin-record-count" class="text-xs bg-indigo-100 text-indigo-800 px-2 py-0.5 rounded-full font-bold"></span>
          </div>
          <div class="max-h-72 overflow-y-auto">
            <table class="w-full text-left text-xs sm:text-sm">
              <thead class="bg-gray-100 text-gray-700 font-jua sticky top-0">
                <tr>
                  <th class="py-2 px-3">학급 / 번호</th>
                  <th class="py-2 px-3">학생 이름</th>
                  <th class="py-2 px-3 text-center">정답수 / 총문항</th>
                  <th class="py-2 px-3 text-center">정답률</th>
                  <th class="py-2 px-3 text-center">풀이시간</th>
                  <th class="py-2 px-3 text-right">최종 점수</th>
                  <th class="py-2 px-3 text-center">상세보기</th>
                </tr>
              </thead>
              <tbody id="admin-table-body" class="divide-y divide-gray-100 font-jua">
                <!-- Filled dynamically -->
              </tbody>
            </table>
          </div>
        </div>

        <!-- Student Detailed Breakdown Panel -->
        <div id="student-detail-panel" class="hidden bg-indigo-50/70 border-2 border-indigo-200 p-4 rounded-2xl space-y-3">
          <div class="flex justify-between items-center border-b border-indigo-200 pb-2">
            <h4 class="font-jua text-indigo-950 text-base" id="detail-student-title">학생 상세 결과</h4>
            <button onclick="closeStudentDetail()" class="text-xs bg-gray-200 hover:bg-gray-300 text-gray-800 font-jua px-2.5 py-1 rounded-lg">닫기</button>
          </div>
          <div id="detail-questions-container" class="space-y-2 max-h-56 overflow-y-auto pr-1">
            <!-- Questions breakdown -->
          </div>
        </div>
      </div>

      <!-- Admin Footer -->
      <div class="p-3 bg-gray-50 border-t border-gray-200 text-right">
        <button onclick="closeTeacherDashboard()" class="px-5 py-2 bg-indigo-700 hover:bg-indigo-800 text-white font-jua rounded-xl text-sm">
          관리자 화면 닫기
        </button>
      </div>
    </div>
  </div>

  <footer class="text-center text-xs text-sky-800/70 py-2">
    5th Grade English • Lesson 10 "How Much Are These Socks?" Interactive Quiz & Teacher Admin
  </footer>

  <script>
    // 20 Questions (Difficulty: High 7, Medium 7, Low 6)
    // Types: mc (Multiple Choice), unscramble_word, unscramble_sentence, input_word, match_pairs
    const questions = [
      // --- [하 LEVEL - 6 Questions] ---
      {
        id: 1,
        difficulty: '하',
        type: 'mc',
        badge: '단어 뜻 고르기',
        question: "'양말'을 뜻하는 영어 단어는 무엇일까요?",
        options: ["socks", "gloves", "cap", "shoes"],
        answer: 0,
        explanation: "socks는 '양말'이라는 뜻입니다.",
        speak: "socks"
      },
      {
        id: 2,
        difficulty: '하',
        type: 'mc',
        badge: '뜻 고르기',
        question: "영어 단어 'cheap'의 올바른 한국어 뜻은 무엇일까요?",
        options: ["값이 싼, 저렴한", "비싼", "큰", "작은"],
        answer: 0,
        explanation: "cheap은 '값이 싼, 저렴한'이라는 뜻입니다.",
        speak: "cheap"
      },
      {
        id: 3,
        difficulty: '하',
        type: 'mc',
        badge: '단어 뜻 고르기',
        question: "옷의 치수(크기) 중 '큰, 치수가 대형인'을 뜻하는 단어는?",
        options: ["large", "small", "hundred", "cheap"],
        answer: 0,
        explanation: "large는 '큰, 라지(치수)'를 의미합니다.",
        speak: "large"
      },
      {
        id: 4,
        difficulty: '하',
        type: 'unscramble_word',
        badge: '철자 조합하기',
        question: "글자 조각을 순서대로 터치하여 '크기, 치수'를 뜻하는 단어를 완성하세요.",
        target: "size",
        explanation: "size : 크기, 치수",
        speak: "size"
      },
      {
        id: 5,
        difficulty: '하',
        type: 'mc',
        badge: '단어 뜻 고르기',
        question: "'무료의, 공짜의'를 뜻하는 영어 단어는 무엇일까요?",
        options: ["free", "sale", "cost", "live"],
        answer: 0,
        explanation: "free는 '무료의, 공짜의'라는 뜻입니다.",
        speak: "free"
      },
      {
        id: 6,
        difficulty: '하',
        type: 'mc',
        badge: '단어 뜻 고르기',
        question: "'할인 판매, 세일'을 뜻하는 영어 낱말은?",
        options: ["sale", "socks", "won", "size"],
        answer: 0,
        explanation: "sale은 '할인 판매, 세일'을 의미합니다.",
        speak: "sale"
      },

      // --- [중 LEVEL - 7 Questions] ---
      {
        id: 7,
        difficulty: '중',
        type: 'input_word',
        badge: '단어 영어로 쓰기',
        question: "'장갑'을 뜻하는 영어 단어를 알파벳으로 쓰세요.",
        correctAnswers: ["gloves", "glove"],
        explanation: "gloves : 장갑 (양손에 끼므로 보통 s를 붙여 gloves라고 써요)",
        speak: "gloves"
      },
      {
        id: 8,
        difficulty: '중',
        type: 'mc',
        badge: '빈칸 채우기',
        question: "양말의 가격을 물어볼 때 빈칸에 들어갈 알맞은 단어는?\n\"How _______ are these socks?\"",
        options: ["much", "many", "old", "big"],
        answer: 0,
        explanation: "가격을 묻는 질문은 \"How much are ~?\"를 사용합니다.",
        speak: "How much are these socks?"
      },
      {
        id: 9,
        difficulty: '중',
        type: 'mc',
        badge: '빈칸 채우기',
        question: "원하는 치수를 물어볼 때 빈칸에 들어갈 말은?\n\"What _______ do you want? - Small, please.\"",
        options: ["size", "color", "cost", "sale"],
        answer: 0,
        explanation: "원하는 크기/치수를 물어볼 때는 \"What size do you want?\"라고 합니다.",
        speak: "What size do you want?"
      },
      {
        id: 10,
        difficulty: '중',
        type: 'unscramble_sentence',
        badge: '문장 배열하기',
        question: "단어를 터치하여 '이 선글라스는 얼마인가요?' 문장을 완성하세요.",
        words: ["sunglasses?", "much", "these", "are", "How"],
        correctOrder: ["How", "much", "are", "these", "sunglasses?"],
        explanation: "How much are these sunglasses? (이 선글라스는 얼마인가요?)",
        speak: "How much are these sunglasses?"
      },
      {
        id: 11,
        difficulty: '중',
        type: 'input_word',
        badge: '단어 영어로 쓰기',
        question: "'선글라스'를 뜻하는 영어 단어를 정확히 쓰세요.",
        correctAnswers: ["sunglasses", "sunglass"],
        explanation: "sunglasses : 선글라스",
        speak: "sunglasses"
      },
      {
        id: 12,
        difficulty: '중',
        type: 'mc',
        badge: '빈칸 채우기',
        question: "한국 화폐 단위인 '원'을 나타내는 영어 단어는?\n\"They're 10,000 _______.\"",
        options: ["won", "dollar", "yen", "sale"],
        answer: 0,
        explanation: "won은 한국의 화폐 단위인 '원'을 뜻합니다.",
        speak: "They're 10,000 won."
      },
      {
        id: 13,
        difficulty: '중',
        type: 'mc',
        badge: '단어 뜻 고르기',
        question: "숫자 '백(100)'을 뜻하는 영어 단어는 무엇일까요?",
        options: ["hundred", "thousand", "cheap", "sale"],
        answer: 0,
        explanation: "hundred : 백(100) (예: 500 won - five hundred won)",
        speak: "hundred"
      },

      // --- [상 LEVEL - 7 Questions] ---
      {
        id: 14,
        difficulty: '상',
        type: 'mc',
        badge: '문장 완성하기',
        question: "단수 물건(모자 1개)의 가격을 대답할 때 빈칸에 알맞은 표현은?\n\"How much is this cap? - _______ 3,000 won.\"",
        options: ["It's", "They're", "I'm", "You're"],
        answer: 0,
        explanation: "이 모자(단수)처럼 1개의 가격을 대답할 때는 \"It's + 가격.\"으로 답합니다.",
        speak: "It's 3,000 won."
      },
      {
        id: 15,
        difficulty: '상',
        type: 'unscramble_sentence',
        badge: '문장 배열하기',
        question: "단어 조각을 연결하여 '어떤 치수를 원하시나요?' 문장을 만드세요.",
        words: ["do", "size", "want?", "What", "you"],
        correctOrder: ["What", "size", "do", "you", "want?"],
        explanation: "What size do you want? (어떤 치수를 원하시나요?)",
        speak: "What size do you want?"
      },
      {
        id: 16,
        difficulty: '상',
        type: 'input_word',
        badge: '빈칸 단어 쓰기',
        question: "상점의 '1개 사면 1개 공짜!' 이벤트 문구의 빈칸을 채우세요.\n\"BUY 1, GET 1 _______!\"",
        correctAnswers: ["free"],
        explanation: "Buy 1, Get 1 free는 '1+1 (하나 사면 하나 무료)' 행사 표현입니다.",
        speak: "Buy 1, get 1 free!"
      },
      {
        id: 17,
        difficulty: '상',
        type: 'mc',
        badge: '어법/표현 고르기',
        question: "장갑(gloves)처럼 짝을 이루는 복수 물건의 가격을 묻는 올바른 표현은?",
        options: ["How much are these gloves?", "How much is these gloves?", "How many is these gloves?", "How size are these gloves?"],
        answer: 0,
        explanation: "gloves는 복수 형태이므로 be동사 'are'와 'these'를 사용하여 \"How much are these gloves?\"라고 물어요.",
        speak: "How much are these gloves?"
      },
      {
        id: 18,
        difficulty: '상',
        type: 'input_word',
        badge: '빈칸 단어 쓰기',
        question: "'천(1,000)'을 뜻하는 영어 단어를 알파벳으로 쓰세요. (예: 5,000 won = five _______ won)",
        correctAnswers: ["thousand", "Thousand"],
        explanation: "thousand : 천(1,000) (예: 5,000 won - five thousand won)",
        speak: "thousand"
      },
      {
        id: 19,
        difficulty: '상',
        type: 'unscramble_sentence',
        badge: '문장 배열하기',
        question: "단어들을 조합하여 '그것들은 10,000원입니다.' 대답 문장을 완성하세요.",
        words: ["won.", "10,000", "They're"],
        correctOrder: ["They're", "10,000", "won."],
        explanation: "They're 10,000 won. (그것들은 10,000원입니다.)",
        speak: "They're 10,000 won."
      },
      {
        id: 20,
        difficulty: '상',
        type: 'mc',
        badge: '상황 종합 표현',
        question: "점원이 \"Can I help you?\"라고 물었을 때, 모자를 찾고 작은 치수를 요청하는 연결 대답으로 올바른 것은?",
        options: [
          "Yes, please. I'm looking for a hat. - Small, please.",
          "No, thanks. They're 5,000 won. - Large, please.",
          "Yes, please. How much is this? - They're cheap.",
          "No, thanks. What size do you want? - Small, please."
        ],
        answer: 0,
        explanation: "점원의 도움 제안에 \"Yes, please. I'm looking for ~\"로 원하는 물건을 말하고, 치수를 물으면 \"Small, please.\"처럼 답합니다.",
        speak: "Yes, please. I'm looking for a hat."
      }
    ];

    // State Variables
    let currentIdx = 0;
    let score = 0;
    let correctCount = 0;
    let userOrder = [];
    let isAnswered = false;

    let currentStudentClass = "1반";
    let currentStudentNumber = "";
    let currentStudentName = "";
    let questionResults = [];
    let activeFilter = 'ALL';

    // Timer Variables
    let questionStartTime = 0;
    let totalSolveTimeSec = 0;
    let timerInterval = null;
    let currentQuestionTimeSec = 0;

    // Teacher Passcode
    const TEACHER_PIN = "1234";

    function selectClass(className) {
      currentStudentClass = className;
      document.getElementById('student-class').value = className;
      document.querySelectorAll('.class-select-btn').forEach(btn => {
        btn.classList.remove('bg-sky-500', 'text-white', 'border-sky-600', 'shadow-md');
        btn.classList.add('bg-white', 'text-sky-900', 'border-sky-300');
      });
      const selectedBtn = document.getElementById(`class-btn-${className}`);
      if (selectedBtn) {
        selectedBtn.classList.remove('bg-white', 'text-sky-900', 'border-sky-300');
        selectedBtn.classList.add('bg-sky-500', 'text-white', 'border-sky-600', 'shadow-md');
      }
    }

    window.addEventListener('load', () => {
      selectClass('1반');
    });

    function playAudioFx(type) {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        if (type === 'correct') {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(523.25, ctx.currentTime);
          osc.frequency.exponentialRampToValueAtTime(659.25, ctx.currentTime + 0.1);
          osc.frequency.exponentialRampToValueAtTime(783.99, ctx.currentTime + 0.2);
          gain.gain.setValueAtTime(0.2, ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.35);
          osc.connect(gain); gain.connect(ctx.destination);
          osc.start(); osc.stop(ctx.currentTime + 0.35);
        } else if (type === 'wrong') {
          const osc = ctx.createOscillator();
          const gain = ctx.createGain();
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(220, ctx.currentTime);
          osc.frequency.linearRampToValueAtTime(140, ctx.currentTime + 0.25);
          gain.gain.setValueAtTime(0.2, ctx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3);
          osc.connect(gain); gain.connect(ctx.destination);
          osc.start(); osc.stop(ctx.currentTime + 0.3);
        } else if (type === 'fanfare') {
          [523.25, 659.25, 783.99, 1046.50].forEach((freq, i) => {
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.type = 'sine';
            osc.frequency.value = freq;
            gain.gain.setValueAtTime(0.15, ctx.currentTime + i * 0.12);
            gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + i * 0.12 + 0.3);
            osc.connect(gain); gain.connect(ctx.destination);
            osc.start(ctx.currentTime + i * 0.12);
            osc.stop(ctx.currentTime + i * 0.12 + 0.3);
          });
        }
      } catch(e){}
    }

    function speakText(text) {
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
        const msg = new SpeechSynthesisUtterance(text);
        msg.lang = 'en-US';
        msg.rate = 0.85;
        window.speechSynthesis.speak(msg);
      }
    }

    function speakCurrentQuestion() {
      const q = questions[currentIdx];
      if (q.speak) speakText(q.speak);
    }

    // Timer Logic
    function startTimer() {
      stopTimer();
      questionStartTime = Date.now();
      currentQuestionTimeSec = 0;
      updateTimerUI();
      timerInterval = setInterval(() => {
        currentQuestionTimeSec = (Date.now() - questionStartTime) / 1000;
        updateTimerUI();
      }, 100);
    }

    function stopTimer() {
      if (timerInterval) {
        clearInterval(timerInterval);
        timerInterval = null;
      }
    }

    function updateTimerUI() {
      const timerEl = document.getElementById('timer-display');
      if (timerEl) {
        timerEl.innerText = `⏱️ ${currentQuestionTimeSec.toFixed(1)}초`;
      }
    }

    // Quiz Lifecycle
    function startQuiz() {
      const nameInput = document.getElementById('student-name');
      const numInput = document.getElementById('student-number');
      const nameErr = document.getElementById('name-error');
      const inputVal = nameInput.value.trim();

      if (!inputVal) {
        nameErr.classList.remove('hidden');
        nameInput.focus();
        return;
      }
      nameErr.classList.add('hidden');
      currentStudentClass = document.getElementById('student-class').value;
      currentStudentName = inputVal;
      currentStudentNumber = numInput.value ? `${numInput.value}번` : '';

      document.getElementById('start-screen').classList.add('hidden');
      document.getElementById('quiz-screen').classList.remove('hidden');
      document.getElementById('quiz-screen').classList.add('flex');
      
      currentIdx = 0;
      score = 0;
      correctCount = 0;
      totalSolveTimeSec = 0;
      questionResults = [];
      showQuestion();
    }

    function showQuestion() {
      isAnswered = false;
      userOrder = [];
      const q = questions[currentIdx];

      document.getElementById('question-number').innerText = `문제 ${currentIdx + 1} / ${questions.length}`;
      document.getElementById('score-text').innerText = `점수: ${score}점`;
      document.getElementById('progress-bar').style.width = `${((currentIdx + 1) / questions.length) * 100}%`;
      
      // Difficulty Badge Color
      const diffBadge = document.getElementById('difficulty-badge');
      if (q.difficulty === '하') {
        diffBadge.className = "text-xs font-jua px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 border border-emerald-300 shadow-sm";
        diffBadge.innerText = "난이도: 하 🌱";
      } else if (q.difficulty === '중') {
        diffBadge.className = "text-xs font-jua px-3 py-1 rounded-full bg-amber-100 text-amber-800 border border-amber-300 shadow-sm";
        diffBadge.innerText = "난이도: 중 ⭐⭐";
      } else {
        diffBadge.className = "text-xs font-jua px-3 py-1 rounded-full bg-rose-100 text-rose-800 border border-rose-300 shadow-sm";
        diffBadge.innerText = "난이도: 상 🔥🔥🔥";
      }

      document.getElementById('question-type-badge').innerText = q.badge;
      document.getElementById('question-text').innerText = q.question;

      const ttsBtn = document.getElementById('tts-btn');
      if (q.speak) {
        ttsBtn.classList.remove('hidden');
        ttsBtn.classList.add('flex');
      } else {
        ttsBtn.classList.add('hidden');
      }

      document.getElementById('feedback-container').classList.add('hidden');
      document.getElementById('next-btn').classList.add('hidden');

      const answerArea = document.getElementById('answer-area');
      answerArea.innerHTML = '';

      if (q.type === 'mc') {
        renderMultipleChoice(q, answerArea);
      } else if (q.type === 'unscramble_word') {
        renderUnscrambleWord(q, answerArea);
      } else if (q.type === 'unscramble_sentence') {
        renderUnscrambleSentence(q, answerArea);
      } else if (q.type === 'input_word') {
        renderInputWord(q, answerArea);
      }

      startTimer();
    }

    // 1. Multiple Choice Renderer
    function renderMultipleChoice(q, container) {
      const optionsWithOrig = q.options.map((opt, i) => ({ text: opt, isCorrect: i === q.answer }));
      // Shuffle options slightly
      for (let i = optionsWithOrig.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [optionsWithOrig[i], optionsWithOrig[j]] = [optionsWithOrig[j], optionsWithOrig[i]];
      }

      const grid = document.createElement('div');
      grid.className = "grid grid-cols-1 sm:grid-cols-2 gap-3";

      optionsWithOrig.forEach((optObj) => {
        const btn = document.createElement('button');
        btn.className = "w-full py-3.5 px-4 bg-sky-50/70 hover:bg-sky-100 border-2 border-sky-200 hover:border-sky-400 rounded-2xl font-jua text-base sm:text-lg text-gray-800 text-left transition transform active:scale-95 shadow-sm whitespace-pre-line";
        btn.innerText = optObj.text;
        btn.onclick = () => checkMultipleChoice(optObj.isCorrect, btn, q, optObj.text);
        grid.appendChild(btn);
      });

      container.appendChild(grid);
    }

    function checkMultipleChoice(isCorrect, btn, q, selectedText) {
      if (isAnswered) return;
      isAnswered = true;
      stopTimer();

      const correctText = q.options[q.answer];

      if (isCorrect) {
        btn.className = "w-full py-3.5 px-4 bg-emerald-100 border-2 border-emerald-500 rounded-2xl font-jua text-base sm:text-lg text-emerald-900 text-left shadow-sm";
        handleCorrect(q, selectedText, correctText);
      } else {
        btn.className = "w-full py-3.5 px-4 bg-rose-100 border-2 border-rose-500 rounded-2xl font-jua text-base sm:text-lg text-rose-900 text-left shake shadow-sm";
        handleWrong(q, "", selectedText, correctText);
      }
    }

    // 2. Word Unscramble Renderer
    function renderUnscrambleWord(q, container) {
      const letters = q.target.split('');
      const shuffled = [...letters].sort(() => Math.random() - 0.5);

      const wrapper = document.createElement('div');
      wrapper.className = "space-y-4 text-center";

      const selectedBox = document.createElement('div');
      selectedBox.id = "selected-box";
      selectedBox.className = "min-h-[60px] p-2 bg-sky-50 border-2 border-dashed border-sky-300 rounded-2xl flex flex-wrap justify-center items-center gap-2";
      wrapper.appendChild(selectedBox);

      const poolBox = document.createElement('div');
      poolBox.id = "pool-box";
      poolBox.className = "flex flex-wrap justify-center gap-2";

      shuffled.forEach((char) => {
        const tile = document.createElement('button');
        tile.className = "w-11 h-11 bg-white border-2 border-sky-400 text-sky-950 font-jua text-xl rounded-xl shadow hover:bg-sky-100 transform active:scale-90 transition";
        tile.innerText = char;
        tile.onclick = () => {
          if (isAnswered) return;
          if (tile.parentElement === poolBox) {
            selectedBox.appendChild(tile);
            userOrder.push(char);
          } else {
            poolBox.appendChild(tile);
            const idx = userOrder.indexOf(char);
            if (idx > -1) userOrder.splice(idx, 1);
          }
          if (userOrder.length === letters.length) {
            checkUnscrambleWord(q);
          }
        };
        poolBox.appendChild(tile);
      });

      wrapper.appendChild(poolBox);
      container.appendChild(wrapper);
    }

    function checkUnscrambleWord(q) {
      if (isAnswered) return;
      isAnswered = true;
      stopTimer();

      const userWord = userOrder.join('');
      if (userWord === q.target) {
        handleCorrect(q, userWord, q.target);
      } else {
        handleWrong(q, `정답 철자: "${q.target}"`, userWord || "(미입력)", q.target);
      }
    }

    // 3. Sentence Unscramble Renderer
    function renderUnscrambleSentence(q, container) {
      const shuffledWords = [...q.words].sort(() => Math.random() - 0.5);

      const wrapper = document.createElement('div');
      wrapper.className = "space-y-4 text-center";

      const selectedBox = document.createElement('div');
      selectedBox.id = "selected-box";
      selectedBox.className = "min-h-[64px] p-2 bg-sky-50 border-2 border-dashed border-sky-300 rounded-2xl flex flex-wrap justify-center items-center gap-2";
      wrapper.appendChild(selectedBox);

      const poolBox = document.createElement('div');
      poolBox.id = "pool-box";
      poolBox.className = "flex flex-wrap justify-center gap-2";

      shuffledWords.forEach((word) => {
        const btn = document.createElement('button');
        btn.className = "px-4 py-2 bg-white border-2 border-sky-400 text-sky-900 font-jua text-base sm:text-lg rounded-xl shadow hover:bg-sky-100 transform active:scale-90 transition";
        btn.innerText = word;
        btn.onclick = () => {
          if (isAnswered) return;
          if (btn.parentElement === poolBox) {
            selectedBox.appendChild(btn);
            userOrder.push(word);
          } else {
            poolBox.appendChild(btn);
            const idx = userOrder.indexOf(word);
            if (idx > -1) userOrder.splice(idx, 1);
          }
          if (userOrder.length === q.correctOrder.length) {
            checkUnscrambleSentence(q);
          }
        };
        poolBox.appendChild(btn);
      });

      wrapper.appendChild(poolBox);
      container.appendChild(wrapper);
    }

    function checkUnscrambleSentence(q) {
      if (isAnswered) return;
      isAnswered = true;
      stopTimer();

      const userSentence = userOrder.join(' ');
      const correctSentence = q.correctOrder.join(' ');
      
      if (userSentence === correctSentence) {
        handleCorrect(q, userSentence, correctSentence);
      } else {
        handleWrong(q, `올바른 순서: ${correctSentence}`, userSentence || "(미입력)", correctSentence);
      }
    }

    // 4. Input Word Writing Renderer
    function renderInputWord(q, container) {
      const box = document.createElement('div');
      box.className = "space-y-3 text-center";

      const input = document.createElement('input');
      input.type = "text";
      input.id = "word-text-input";
      input.placeholder = "영어 단어 입력 후 엔터키 또는 제출 버튼";
      input.className = "w-full max-w-md mx-auto px-4 py-3 rounded-2xl border-2 border-sky-300 focus:outline-none focus:border-sky-500 font-jua text-lg text-center text-gray-800 shadow-inner";
      input.onkeypress = (e) => {
        if (e.key === 'Enter') checkInputWord(q);
      };

      const submitBtn = document.createElement('button');
      submitBtn.className = "px-6 py-2.5 bg-sky-500 hover:bg-sky-600 text-white font-jua text-base rounded-xl shadow-md transition transform active:scale-95";
      submitBtn.innerText = "정답 제출 🎯";
      submitBtn.onclick = () => checkInputWord(q);

      box.appendChild(input);
      box.appendChild(submitBtn);
      container.appendChild(box);

      setTimeout(() => input.focus(), 100);
    }

    function checkInputWord(q) {
      if (isAnswered) return;
      const inputEl = document.getElementById('word-text-input');
      if (!inputEl) return;
      
      const userVal = inputEl.value.trim().toLowerCase();
      if (!userVal) return;

      isAnswered = true;
      stopTimer();

      const isCorrect = q.correctAnswers.some(ans => ans.toLowerCase() === userVal);
      const targetDisplay = q.correctAnswers[0];

      if (isCorrect) {
        handleCorrect(q, userVal, targetDisplay);
      } else {
        handleWrong(q, `정답: "${targetDisplay}"`, userVal, targetDisplay);
      }
    }

    function handleCorrect(q, userAns, correctAns) {
      playAudioFx('correct');
      if (q.speak) speakText(q.speak);

      const solveTime = currentQuestionTimeSec;
      totalSolveTimeSec += solveTime;
      correctCount++;

      // Base Score by Difficulty: 상(100), 중(80), 하(60) + Speed Bonus (Max 30)
      let basePoints = 60;
      if (q.difficulty === '중') basePoints = 80;
      if (q.difficulty === '상') basePoints = 100;

      const speedBonus = Math.max(0, Math.floor(30 - (solveTime * 2)));
      const pointsEarned = basePoints + speedBonus;
      score += pointsEarned;

      document.getElementById('score-text').innerText = `점수: ${score}점`;

      questionResults.push({
        num: currentIdx + 1,
        question: q.question,
        difficulty: q.difficulty,
        isCorrect: true,
        userAns: userAns || correctAns,
        correctAns: correctAns,
        explanation: q.explanation,
        solveTime: solveTime,
        speak: q.speak
      });

      const feedback = document.getElementById('feedback-container');
      feedback.className = "p-4 rounded-2xl text-center font-jua text-base sm:text-lg bg-emerald-100 text-emerald-900 border border-emerald-300 pop-in block";
      document.getElementById('feedback-text').innerText = `⭕ 정답입니다! (+${pointsEarned}점 / 스피드 보너스: +${speedBonus}점)`;
      document.getElementById('explanation-text').innerText = q.explanation;

      document.getElementById('next-btn').classList.remove('hidden');
    }

    function handleWrong(q, extraInfo = "", userAns = "", correctAns = "") {
      playAudioFx('wrong');

      const solveTime = currentQuestionTimeSec;
      totalSolveTimeSec += solveTime;

      questionResults.push({
        num: currentIdx + 1,
        question: q.question,
        difficulty: q.difficulty,
        isCorrect: false,
        userAns: userAns || "오답",
        correctAns: correctAns,
        explanation: q.explanation,
        solveTime: solveTime,
        speak: q.speak
      });

      const feedback = document.getElementById('feedback-container');
      feedback.className = "p-4 rounded-2xl text-center font-jua text-base sm:text-lg bg-rose-100 text-rose-900 border border-rose-300 pop-in block";
      document.getElementById('feedback-text').innerText = "❌ 아쉬워요! 다음 문제를 맞춰봐요.";
      document.getElementById('explanation-text').innerText = `${extraInfo} ${q.explanation}`;

      document.getElementById('next-btn').classList.remove('hidden');
    }

    function nextQuestion() {
      currentIdx++;
      if (currentIdx < questions.length) {
        showQuestion();
      } else {
        showResults();
      }
    }

    function showResults() {
      stopTimer();
      document.getElementById('quiz-screen').classList.add('hidden');
      document.getElementById('quiz-screen').classList.remove('flex');
      document.getElementById('result-screen').classList.remove('hidden');

      playAudioFx('fanfare');

      const fullStudentName = `${currentStudentClass} ${currentStudentNumber} ${currentStudentName}`.trim();
      document.getElementById('learner-name-display').innerText = fullStudentName;
      document.getElementById('final-score').innerText = `${score.toLocaleString()} 점`;

      const ratio = correctCount / questions.length;
      let stars = "⭐⭐⭐";
      let comment = "완벽합니다! Lesson 10 단어 및 가격 표현 마스터! 🏆";
      let emoji = "🥳";

      if (ratio < 0.6) {
        stars = "⭐☆☆";
        comment = "조금 더 연습해 볼까요? 단어를 다시 복습해봐요!";
        emoji = "🐥";
      } else if (ratio < 0.9) {
        stars = "⭐⭐☆";
        comment = "아주 훌륭해요! 조금만 더 공부하면 100점!";
        emoji = "👏";
      }

      document.getElementById('star-rating').innerText = stars;
      document.getElementById('result-comment').innerText = comment;
      document.getElementById('result-emoji').innerText = emoji;

      const now = new Date();
      const timeStr = `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`;

      const userRecord = {
        className: currentStudentClass,
        studentNumber: currentStudentNumber,
        name: currentStudentName,
        correctCount: correctCount,
        totalQuestions: questions.length,
        totalSolveTime: Number(totalSolveTimeSec.toFixed(1)),
        score: score,
        time: timeStr,
        timestamp: now.getTime(),
        answers: questionResults
      };

      if (window.saveRecordToCloud) {
        window.saveRecordToCloud(userRecord);
      }

      renderReviewList();
      setLeaderboardFilter(currentStudentClass);
      switchResultTab('ranking');
    }

    function renderReviewList() {
      const container = document.getElementById('review-list');
      container.innerHTML = '';

      document.getElementById('score-summary-badge').innerText = `맞힌 문제: ${correctCount} / ${questions.length} (총 ${totalSolveTimeSec.toFixed(1)}초)`;

      questionResults.forEach((res) => {
        const card = document.createElement('div');
        const borderColor = res.isCorrect ? "border-emerald-300 bg-emerald-50/60" : "border-rose-300 bg-rose-50/60";
        const icon = res.isCorrect ? "⭕" : "❌";
        
        card.className = `p-3 rounded-xl border ${borderColor} text-xs sm:text-sm space-y-1 transition hover:shadow-sm`;
        card.innerHTML = `
          <div class="flex items-start justify-between">
            <div class="flex items-center space-x-1.5 font-bold text-gray-800">
              <span class="text-base">${icon}</span>
              <span>문제 ${res.num}. [${res.difficulty}] ${res.question}</span>
            </div>
            ${res.speak ? `<button onclick="speakText('${res.speak.replace(/'/g, "\\'")}')" class="text-xs bg-amber-200 hover:bg-amber-300 text-amber-900 font-jua px-2 py-0.5 rounded-md flex-shrink-0">🔊 발음</button>` : ''}
          </div>
          <div class="pl-6 space-y-0.5 text-gray-700">
            <div><b>내가 낸 답:</b> <span class="${res.isCorrect ? 'text-emerald-700 font-bold' : 'text-rose-600 line-through'}">${res.userAns}</span> <span class="text-xs text-gray-400">(${res.solveTime.toFixed(1)}초)</span></div>
            ${!res.isCorrect ? `<div class="text-emerald-800 font-bold"><b>정답:</b> ${res.correctAns}</div>` : ''}
            <div class="text-gray-500 text-xs italic mt-0.5">💡 ${res.explanation}</div>
          </div>
        `;
        container.appendChild(card);
      });
    }

    function setLeaderboardFilter(filterVal) {
      activeFilter = filterVal;
      ['ALL', '1반', '2반', '3반', '4반'].forEach(f => {
        const btn = document.getElementById(`filter-btn-${f}`);
        if (!btn) return;
        if (f === filterVal) {
          btn.className = "px-2 py-1 rounded-lg text-xs font-jua bg-sky-500 text-white shadow";
        } else {
          btn.className = "px-2 py-1 rounded-lg text-xs font-jua bg-white text-sky-900 border border-sky-300 hover:bg-sky-100";
        }
      });
      renderLeaderboard();
    }

    window.renderCloudViews = function() {
      renderLeaderboard();
      renderAdminDashboard();
    };

    function renderLeaderboard() {
      const tbody = document.getElementById('leaderboard-body');
      if (!tbody) return;
      tbody.innerHTML = '';

      let list = [...(window.cloudRecords || [])];

      // Sort: Highest Score -> Shortest Time -> Latest
      list.sort((a, b) => b.score - a.score || a.totalSolveTime - b.totalSolveTime || b.timestamp - a.timestamp);

      if (activeFilter !== 'ALL') {
        list = list.filter(item => item.className === activeFilter);
      }

      if (list.length === 0) {
        tbody.innerHTML = '<tr><td colspan="5" class="py-4 text-center text-gray-400 font-jua">등록된 참가 기록이 없습니다.</td></tr>';
        return;
      }

      list.forEach((entry, idx) => {
        const tr = document.createElement('tr');
        const isCurrent = entry.name === currentStudentName && entry.className === currentStudentClass && entry.score === score;
        
        if (isCurrent) {
          tr.className = "bg-amber-100 text-amber-950 font-bold";
        } else {
          tr.className = "hover:bg-sky-50/50";
        }

        let rankBadge = `${idx + 1}위`;
        if (idx === 0) rankBadge = "🥇 1위";
        else if (idx === 1) rankBadge = "🥈 2위";
        else if (idx === 2) rankBadge = "🥉 3위";

        tr.innerHTML = `
          <td class="py-2 px-1 text-center font-bold">${rankBadge}</td>
          <td class="py-2 px-1">${entry.className || ''} ${entry.studentNumber || ''} ${entry.name} ${isCurrent ? '<span class="text-[10px] bg-sky-200 text-sky-900 px-1 rounded">나</span>' : ''}</td>
          <td class="py-2 px-1 text-center font-bold text-emerald-700">${entry.correctCount || 0}/${entry.totalQuestions || 20}</td>
          <td class="py-2 px-1 text-center text-gray-600">${entry.totalSolveTime ? entry.totalSolveTime.toFixed(1) + '초' : '-'}</td>
          <td class="py-2 px-1 text-right font-bold text-sky-700">${(entry.score || 0).toLocaleString()}점</td>
        `;
        tbody.appendChild(tr);
      });
    }

    function switchResultTab(tabName) {
      const reviewBtn = document.getElementById('tab-review-btn');
      const rankingBtn = document.getElementById('tab-ranking-btn');
      const reviewContent = document.getElementById('tab-review-content');
      const rankingContent = document.getElementById('tab-ranking-content');

      if (tabName === 'review') {
        reviewBtn.className = "flex-1 py-2.5 border-b-2 border-sky-600 text-sky-700 font-bold transition";
        rankingBtn.className = "flex-1 py-2.5 border-b-2 border-transparent text-gray-500 hover:text-sky-600 transition";
        reviewContent.classList.remove('hidden');
        rankingContent.classList.add('hidden');
      } else {
        rankingBtn.className = "flex-1 py-2.5 border-b-2 border-sky-600 text-sky-700 font-bold transition";
        reviewBtn.className = "flex-1 py-2.5 border-b-2 border-transparent text-gray-500 hover:text-sky-600 transition";
        rankingContent.classList.remove('hidden');
        reviewContent.classList.add('hidden');
      }
    }

    function restartQuiz() {
      document.getElementById('result-screen').classList.add('hidden');
      document.getElementById('start-screen').classList.remove('hidden');
      document.getElementById('student-name').value = "";
    }

    function rechallengeSameUser() {
      document.getElementById('result-screen').classList.add('hidden');
      document.getElementById('quiz-screen').classList.remove('hidden');
      document.getElementById('quiz-screen').classList.add('flex');
      
      currentIdx = 0;
      score = 0;
      questionResults = [];
      showQuestion();
    }

    // --- TEACHER / ADMIN SYSTEM LOGIC ---
    function openTeacherAuthModal() {
      document.getElementById('teacher-auth-modal').classList.remove('hidden');
      document.getElementById('teacher-pin').value = '';
      document.getElementById('pin-error').classList.add('hidden');
      setTimeout(() => document.getElementById('teacher-pin').focus(), 100);
    }

    function closeTeacherAuthModal() {
      document.getElementById('teacher-auth-modal').classList.add('hidden');
    }

    function verifyTeacherPin() {
      const pin = document.getElementById('teacher-pin').value;
      if (pin === TEACHER_PIN) {
        closeTeacherAuthModal();
        openTeacherDashboard();
      } else {
        document.getElementById('pin-error').classList.remove('hidden');
      }
    }

    function openTeacherDashboard() {
      document.getElementById('teacher-dashboard-modal').classList.remove('hidden');
      renderAdminDashboard();
    }

    function closeTeacherDashboard() {
      document.getElementById('teacher-dashboard-modal').classList.add('hidden');
    }

    function renderAdminDashboard() {
      const filter = document.getElementById('admin-class-filter').value;
      let records = [...(window.cloudRecords || [])];

      if (filter !== 'ALL') {
        records = records.filter(r => r.className === filter);
      }

      // Stats
      const totalStudents = records.length;
      document.getElementById('admin-stat-total').innerText = `${totalStudents}명`;

      if (totalStudents > 0) {
        const avgScore = Math.round(records.reduce((acc, r) => acc + (r.score || 0), 0) / totalStudents);
        const avgCorrect = (records.reduce((acc, r) => acc + (r.correctCount || 0), 0) / (totalStudents * 20)) * 100;
        const avgTime = (records.reduce((acc, r) => acc + (r.totalSolveTime || 0), 0) / totalStudents).toFixed(1);

        document.getElementById('admin-stat-avg-score').innerText = `${avgScore}점`;
        document.getElementById('admin-stat-avg-acc').innerText = `${avgCorrect.toFixed(1)}%`;
        document.getElementById('admin-stat-avg-time').innerText = `${avgTime}초`;
      } else {
        document.getElementById('admin-stat-avg-score').innerText = '0점';
        document.getElementById('admin-stat-avg-acc').innerText = '0%';
        document.getElementById('admin-stat-avg-time').innerText = '0초';
      }

      document.getElementById('admin-record-count').innerText = `총 ${totalStudents}개 제출 기록`;

      const tbody = document.getElementById('admin-table-body');
      tbody.innerHTML = '';

      if (totalStudents === 0) {
        tbody.innerHTML = '<tr><td colspan="7" class="py-6 text-center text-gray-400 font-jua">제출된 평가 내역이 없습니다.</td></tr>';
        return;
      }

      // Sort: Score desc
      records.sort((a, b) => b.score - a.score || a.totalSolveTime - b.totalSolveTime);

      records.forEach((r, idx) => {
        const accRatio = Math.round(((r.correctCount || 0) / (r.totalQuestions || 20)) * 100);
        const tr = document.createElement('tr');
        tr.className = "hover:bg-indigo-50/50 cursor-pointer transition";
        tr.onclick = () => viewStudentDetail(r);

        tr.innerHTML = `
          <td class="py-2.5 px-3">${r.className || '1반'} ${r.studentNumber || ''}</td>
          <td class="py-2.5 px-3 font-bold text-indigo-900">${r.name}</td>
          <td class="py-2.5 px-3 text-center font-bold text-emerald-700">${r.correctCount || 0} / ${r.totalQuestions || 20}</td>
          <td class="py-2.5 px-3 text-center">${accRatio}%</td>
          <td class="py-2.5 px-3 text-center text-gray-600">${r.totalSolveTime ? r.totalSolveTime.toFixed(1) + '초' : '-'}</td>
          <td class="py-2.5 px-3 text-right font-bold text-indigo-700">${(r.score || 0).toLocaleString()}점</td>
          <td class="py-2.5 px-3 text-center">
            <button onclick="event.stopPropagation(); viewStudentDetail(${JSON.stringify(r).replace(/"/g, '&quot;')})" class="bg-indigo-100 hover:bg-indigo-200 text-indigo-900 px-2 py-1 rounded-lg text-xs font-bold">
              🔍 오답보기
            </button>
          </td>
        `;
        tbody.appendChild(tr);
      });
    }

    function viewStudentDetail(record) {
      const panel = document.getElementById('student-detail-panel');
      const container = document.getElementById('detail-questions-container');
      panel.classList.remove('hidden');

      document.getElementById('detail-student-title').innerText = `👤 [${record.className} ${record.studentNumber || ''} ${record.name}] 학생 문항별 세부 제출 내역`;
      container.innerHTML = '';

      if (!record.answers || record.answers.length === 0) {
        container.innerHTML = '<div class="text-xs text-gray-500 font-jua">세부 오답 기록이 저장되지 않은 이전 데이터입니다.</div>';
        return;
      }

      record.answers.forEach((ans) => {
        const div = document.createElement('div');
        const isRight = ans.isCorrect;
        div.className = `p-2.5 rounded-xl border text-xs ${isRight ? 'bg-emerald-50 border-emerald-200' : 'bg-rose-50 border-rose-200'}`;
        
        div.innerHTML = `
          <div class="flex justify-between items-center font-bold">
            <span>${isRight ? '⭕' : '❌'} 문제 ${ans.num}. [${ans.difficulty}] ${ans.question}</span>
            <span class="text-gray-400 font-normal">소요시간: ${ans.solveTime ? ans.solveTime.toFixed(1) : 0}초</span>
          </div>
          <div class="mt-1 pl-4 space-y-0.5">
            <div>학생 답안: <span class="${isRight ? 'text-emerald-700 font-bold' : 'text-rose-600 font-bold line-through'}">${ans.userAns}</span></div>
            ${!isRight ? `<div class="text-emerald-800 font-bold">정답: ${ans.correctAns}</div>` : ''}
            <div class="text-gray-500 italic">💡 ${ans.explanation}</div>
          </div>
        `;
        container.appendChild(div);
      });
    }

    function closeStudentDetail() {
      document.getElementById('student-detail-panel').classList.add('hidden');
    }

    function confirmClearRecords() {
      if (confirm("정말로 모든 학생의 평가 기록을 삭제하고 초기화하시겠습니까?")) {
        if (window.clearAllCloudRecords) {
          window.clearAllCloudRecords();
        }
      }
    }

    function exportToCsv() {
      const records = window.cloudRecords || [];
      if (records.length === 0) {
        alert("다운로드할 데이터가 없습니다.");
        return;
      }

      let csvContent = "data:text/csv;charset=utf-8,\uFEFF";
      csvContent += "학급,번호,이름,정답수,총문항,정답률(%),풀이시간(초),최종점수,제출시간\n";

      records.forEach(r => {
        const acc = Math.round(((r.correctCount || 0) / (r.totalQuestions || 20)) * 100);
        csvContent += `"${r.className || ''}","${r.studentNumber || ''}","${r.name}",${r.correctCount || 0},${r.totalQuestions || 20},${acc},${r.totalSolveTime || 0},${r.score || 0},"${r.time || ''}"\n`;
      });

      const encodedUri = encodeURI(csvContent);
      const link = document.createElement("a");
      link.setAttribute("href", encodedUri);
      link.setAttribute("download", `5학년_영어_Lesson10_평가결과_${new Date().toISOString().slice(0,10)}.csv`);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    }
  </script>
</body>
</html>
