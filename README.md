# 1-6-24-
XG값과 승부예측
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>xG Lab | 기대득점 계산기 & 승부 예측</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght@400;500;600;700;800&display=swap');
    body {
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #0b1120;
      color: #f1f5f9;
    }
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    .glass-card {
      background: rgba(30, 41, 59, 0.75);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(148, 163, 184, 0.15);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- 상단 네비게이션 -->
  <header class="sticky top-0 z-40 bg-slate-900/90 backdrop-blur border-b border-slate-800">
    <div class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-lg bg-emerald-500 flex items-center justify-center font-extrabold text-slate-950 text-lg">
          xG
        </div>
        <div>
          <h1 class="font-bold text-lg tracking-tight text-white">xG Tactical Lab</h1>
          <p class="text-xs text-slate-400">기대득점 산출 & 경기 승부 예측 시스템</p>
        </div>
      </div>

      <nav class="flex items-center gap-2 bg-slate-800/80 p-1 rounded-xl border border-slate-700/60">
        <button id="navPage1" onclick="switchPage(1)" class="px-4 py-1.5 rounded-lg text-sm font-semibold bg-emerald-500 text-slate-950 transition">
          1. 선수/팀 xG 계산
        </button>
        <button id="navPage2" onclick="switchPage(2)" class="px-4 py-1.5 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition">
          2. 승부 예측 (<span id="savedCountBadge">0</span>)
        </button>
      </nav>

      <button onclick="toggleSettingsModal(true)" class="flex items-center gap-2 px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-sm font-medium transition">
        <span>⚙️ 설정</span>
        <span id="unitIndicator" class="px-2 py-0.5 text-xs rounded bg-emerald-500/20 text-emerald-400 font-bold">미터 (m)</span>
      </button>
    </div>
  </header>

  <!-- 설정 모달 -->
  <div id="settingsModal" class="fixed inset-0 z-50 hidden bg-black/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-md w-full p-6 shadow-2xl">
      <div class="flex items-center justify-between mb-4">
        <h2 class="text-lg font-bold text-white">⚙️ 거리 단위 설정</h2>
        <button onclick="toggleSettingsModal(false)" class="text-slate-400 hover:text-white text-xl">&times;</button>
      </div>
      <p class="text-sm text-slate-400 mb-5">
        골대와의 거리 입력 단위를 선택하세요. 야드(yd) 선택 시 내부 모델에서 자동으로 미터(1 yd = 0.9144 m)로 환산하여 정확한 xG를 산출합니다.
      </p>
      <div class="grid grid-cols-2 gap-3 mb-6">
        <button id="btnUnitM" onclick="setUnit('m')" class="p-4 rounded-xl border-2 border-emerald-500 bg-emerald-500/10 text-left transition">
          <div class="font-bold text-white text-base">미터 (m)</div>
          <div class="text-xs text-slate-400 mt-1">페널티 박스: 16.5m</div>
        </button>
        <button id="btnUnitYd" onclick="setUnit('yd')" class="p-4 rounded-xl border-2 border-slate-700 bg-slate-800/50 text-left transition">
          <div class="font-bold text-white text-base">야드 (yd)</div>
          <div class="text-xs text-slate-400 mt-1">페널티 박스: 18yd</div>
        </button>
      </div>
      <button onclick="toggleSettingsModal(false)" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold transition">
        확인
      </button>
    </div>
  </div>

  <!-- 메인 컨테이너 -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 py-6">

    <!-- ================= PAGE 1: xG 계산기 ================= -->
    <section id="page1" class="grid grid-cols-1 lg:grid-cols-12 gap-6">
      
      <!-- 좌측: 단일 슈팅 xG 입력 패널 -->
      <div class="lg:col-span-7 glass-card rounded-2xl p-6 space-y-6">
        <div class="flex items-center justify-between border-b border-slate-700/70 pb-4">
          <div>
            <h2 class="text-xl font-bold text-white">단일 슈팅 xG 계산기</h2>
            <p class="text-xs text-slate-400 mt-0.5">슈팅 조건을 입력해 개별 기대득점(xG)을 산출합니다.</p>
          </div>
          <span class="text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-300 border border-slate-700">
            현재 단위: <strong id="formUnitText" class="text-emerald-400">미터 (m)</strong>
          </span>
        </div>

        <!-- 1. 골대와의 거리 & 각도 -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800">
            <div class="flex justify-between items-center mb-2">
              <label class="text-sm font-semibold text-slate-200">골대와의 거리</label>
              <span class="text-xs text-emerald-400 font-bold"><span id="distValDisplay">11</span> <span class="unit-label">m</span></span>
            </div>
            <input type="number" id="shotDistance" value="11" min="0.5" max="100" step="0.5" oninput="syncDistanceSlider(this.value)"
              class="w-full px-3 py-2 rounded-lg bg-slate-800 border border-slate-700 text-white font-bold text-lg focus:outline-none focus:border-emerald-500 mb-2" />
            <input type="range" id="shotDistanceRange" value="11" min="1" max="45" step="0.5" oninput="syncDistanceInput(this.value)"
              class="w-full accent-emerald-500 cursor-pointer" />
            <div class="flex justify-between text-[11px] text-slate-500 mt-1">
              <span>골라인 근접</span>
              <span id="pkRefText">PK 지점 (11m)</span>
              <span>중거리</span>
            </div>
          </div>

          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800">
            <div class="flex justify-between items-center mb-2">
              <label class="text-sm font-semibold text-slate-200">골대와의 각도</label>
              <span class="text-xs text-emerald-400 font-bold"><span id="angleValDisplay">0</span>° (정면=0°)</span>
            </div>
            <input type="range" id="shotAngle" value="0" min="0" max="85" step="1" oninput="updateAngleDisplay(this.value)"
              class="w-full accent-emerald-500 cursor-pointer mt-2" />
            <!-- 간단한 피치 시야각 시각화 -->
            <div class="mt-3 flex justify-center">
              <svg width="180" height="68" viewBox="0 0 180 68" class="bg-emerald-950/50 rounded-lg border border-emerald-800/40">
                <!-- 골대 -->
                <line x1="70" y1="6" x2="110" y2="6" stroke="#ffffff" stroke-width="3" />
                <!-- 페널티 박스 라인 -->
                <rect x="35" y="6" width="110" height="42" fill="none" stroke="#34d399" stroke-opacity="0.3" stroke-width="1" />
                <!-- 슈팅 시야각 폴리곤 -->
                <polygon id="angleCone" points="70,6 110,6 90,52" fill="#10b981" fill-opacity="0.3" />
                <circle id="shooterDot" cx="90" cy="52" r="4" fill="#fbbf24" />
              </svg>
            </div>
          </div>
        </div>

        <!-- 2. 슈팅 부위 -->
        <div>
          <label class="block text-sm font-semibold text-slate-200 mb-2.5">슈팅 부위</label>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5" id="bodyPartGroup">
            <button type="button" data-val="strong_foot" onclick="selectOption('bodyPart', this)" class="opt-btn active-opt py-2.5 px-3 rounded-xl border border-emerald-500 bg-emerald-500/15 text-emerald-300 font-semibold text-sm transition">
              👟 주발
            </button>
            <button type="button" data-val="weak_foot" onclick="selectOption('bodyPart', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              👟 약발
            </button>
            <button type="button" data-val="header" onclick="selectOption('bodyPart', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              🗣️ 헤더
            </button>
            <button type="button" data-val="other" onclick="selectOption('bodyPart', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              ⚡ 그 외 (가슴/발리 등)
            </button>
          </div>
        </div>

        <!-- 3. 슈팅 상황 -->
        <div>
          <label class="block text-sm font-semibold text-slate-200 mb-2.5">슈팅 상황</label>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5" id="situationGroup">
            <button type="button" data-val="open_play" onclick="selectOption('situation', this)" class="opt-btn active-opt py-2.5 px-3 rounded-xl border border-emerald-500 bg-emerald-500/15 text-emerald-300 font-semibold text-sm transition">
              ⚽ 일반 오픈플레이
            </button>
            <button type="button" data-val="one_on_one" onclick="selectOption('situation', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              🧤 키퍼 1대1
            </button>
            <button type="button" data-val="corner" onclick="selectOption('situation', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              🚩 코너킥
            </button>
            <button type="button" data-val="penalty" onclick="selectOption('situation', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              🎯 패널티킥
            </button>
            <button type="button" data-val="freekick" onclick="selectOption('situation', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              🧱 직접 프리킥
            </button>
            <button type="button" data-val="custom" onclick="selectOption('situation', this)" class="opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition">
              ✍️ 기타 (직접 입력)
            </button>
          </div>

          <!-- 기타 직접 입력 필드 -->
          <div id="customSituationBox" class="hidden mt-3 p-3.5 rounded-xl bg-slate-900 border border-slate-700 grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="text-xs text-slate-400 block mb-1">상황 명칭</label>
              <input type="text" id="customSituationName" placeholder="예: 역습 컷백, 혼전 세컨볼" class="w-full px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-sm text-white" />
            </div>
            <div>
              <label class="text-xs text-slate-400 block mb-1">보정 배율 (기본 1.0배 / 유리할수록 높게)</label>
              <input type="number" id="customSituationMultiplier" value="1.15" min="0.2" max="3.0" step="0.05" class="w-full px-3 py-1.5 rounded-lg bg-slate-800 border border-slate-700 text-sm text-emerald-400 font-bold" />
            </div>
          </div>
        </div>

        <!-- 계산 실행 및 결과 박스 -->
        <div class="pt-2 border-t border-slate-800 flex flex-col sm:flex-row items-center gap-4">
          <button onclick="calculateSingleXG()" class="w-full sm:w-auto px-6 py-3.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-base shadow-lg shadow-emerald-500/20 transition">
            xG 값 계산하기
          </button>

          <div id="singleResultBox" class="flex-1 w-full bg-slate-900/90 border border-slate-700 rounded-xl px-4 py-3 flex items-center justify-between">
            <div>
              <span class="text-xs text-slate-400 block">산출된 슈팅 기대득점</span>
              <span id="currentSingleXG" class="text-2xl font-extrabold text-emerald-400">0.00</span>
              <span class="text-xs text-slate-400 ml-1">xG (<span id="currentSinglePct">0.0</span>%)</span>
            </div>
            <button id="applyToTeamBtn" onclick="applyShotToTeam()" disabled
              class="px-4 py-2.5 rounded-xl bg-sky-500 disabled:bg-slate-700 disabled:text-slate-500 hover:bg-sky-400 text-slate-950 font-bold text-sm transition">
              + 전체 계산에 적용
            </button>
          </div>
        </div>
      </div>

      <!-- 우측: 팀 한 경기 전체 슈팅 누적 & 저장소 -->
      <div class="lg:col-span-5 flex flex-col gap-6">
        <div class="glass-card rounded-2xl p-6 flex-1 flex flex-col">
          <div class="flex items-center justify-between border-b border-slate-700/70 pb-4 mb-4">
            <div>
              <h2 class="text-xl font-bold text-white">팀 한 경기 누적 슈팅</h2>
              <p class="text-xs text-slate-400 mt-0.5">적용된 슈팅들을 합산하여 팀 전체 xG를 산출합니다.</p>
            </div>
            <button onclick="clearCurrentShots()" class="text-xs text-rose-400 hover:text-rose-300 underline">초기화</button>
          </div>

          <!-- 슈팅 목록 -->
          <div id="shotListContainer" class="flex-1 min-h-[200px] max-h-[300px] overflow-y-auto space-y-2 pr-1">
            <div class="h-full flex flex-col items-center justify-center text-slate-500 text-sm py-10">
              <p>아직 적용된 슈팅이 없습니다.</p>
              <p class="text-xs mt-1">좌측에서 xG 계산 후 [전체 계산에 적용]을 눌러주세요.</p>
            </div>
          </div>

          <!-- 2번째 슈팅 이상일 때 등장하는 [팀 전체 xG값 계산하기] 버튼 -->
          <div id="calcTeamTotalArea" class="hidden mt-4 pt-4 border-t border-slate-700/70">
            <button onclick="calculateTeamTotalXG()" class="w-full py-3 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 font-extrabold text-sm shadow-lg shadow-amber-400/15 transition">
              📊 팀 전체 xG값 계산하기 (<span id="shotCountText">0</span>개 슈팅)
            </button>
          </div>

          <!-- 팀 전체 xG 결과 및 저장 영역 -->
          <div id="teamTotalResultBox" class="hidden mt-4 p-4 rounded-xl bg-slate-900 border border-emerald-500/40 space-y-3">
            <div class="flex items-center justify-between">
              <div>
                <span class="text-xs text-slate-400 block">팀 한 경기 총 기대득점 (Total xG)</span>
                <span id="teamTotalXGDisplay" class="text-3xl font-extrabold text-emerald-400">0.00</span>
                <span class="text-xs text-slate-400 ml-1">(슈팅 <span id="teamTotalShotsDisplay">0</span>회)</span>
              </div>
            </div>

            <div class="flex gap-2">
              <input type="text" id="teamSaveNameInput" placeholder="팀 이름 입력 (예: 아스널, 전북 현대)"
                class="flex-1 px-3 py-2 rounded-lg bg-slate-800 border border-slate-700 text-sm text-white focus:outline-none focus:border-emerald-500" />
              <button onclick="saveTeamXG()" class="px-4 py-2 rounded-lg bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-sm whitespace-nowrap transition">
                저장소에 저장
              </button>
            </div>
          </div>
        </div>

        <!-- 저장된 팀 기대득점 리스트 & 승부예측 이동 버튼 -->
        <div class="glass-card rounded-2xl p-5">
          <div class="flex items-center justify-between mb-3">
            <h3 class="font-bold text-sm text-slate-200">💾 저장된 팀 기대득점 목록</h3>
            <span class="text-xs text-slate-400">승부예측에서 좌/우 배치 가능</span>
          </div>
          <div id="savedTeamsMiniList" class="space-y-2 max-h-36 overflow-y-auto mb-4 text-xs">
            <p class="text-slate-500">저장된 팀 데이터가 없습니다.</p>
          </div>
          <button onclick="switchPage(2)" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-400 hover:from-emerald-400 hover:to-teal-300 text-slate-950 font-extrabold text-base shadow-lg transition">
            ⚔️ 승부예측 페이지로 이동 →
          </button>
        </div>
      </div>
    </section>

    <!-- ================= PAGE 2: 승부 예측 ================= -->
    <section id="page2" class="hidden space-y-6">
      
      <!-- 상단 저장소 슬롯 선택 바 -->
      <div class="glass-card rounded-2xl p-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-lg font-bold text-white">📂 저장소에서 팀 불러오기</h2>
            <p class="text-xs text-slate-400">저장된 팀을 클릭하여 좌측(Team A) 또는 우측(Team B) 슬롯에 배치하세요.</p>
          </div>
          <button onclick="switchPage(1)" class="text-xs text-emerald-400 hover:underline self-start sm:self-auto">
            + 새 팀 xG 계산하러 가기
          </button>
        </div>

        <div id="storageCardsContainer" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-3">
          <!-- 동적 생성 -->
        </div>
      </div>

      <!-- 경기장 선택 (세 버튼: A팀 홈, 중립구장, B팀 홈) -->
      <div class="glass-card rounded-2xl p-5">
        <label class="block text-center text-sm font-bold text-slate-300 mb-3">🏟️ 경기장 환경 선택</label>
        <div class="grid grid-cols-3 gap-3 max-w-2xl mx-auto">
          <button type="button" id="venue_A" onclick="setVenue('A')" class="venue-btn py-3 px-4 rounded-xl border-2 border-emerald-500 bg-emerald-500/15 text-emerald-300 font-bold text-sm transition">
            🏠 A팀 홈
          </button>
          <button type="button" id="venue_N" onclick="setVenue('N')" class="venue-btn py-3 px-4 rounded-xl border-2 border-slate-700 bg-slate-800/60 text-slate-300 font-bold text-sm transition">
            ⚖️ 중립구장
          </button>
          <button type="button" id="venue_B" onclick="setVenue('B')" class="venue-btn py-3 px-4 rounded-xl border-2 border-slate-700 bg-slate-800/60 text-slate-300 font-bold text-sm transition">
            ✈️ B팀 홈
          </button>
        </div>
      </div>

      <!-- 좌우 팀 비교 설정 영역 -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        
        <!-- TEAM A (좌측) -->
        <div class="glass-card rounded-2xl p-6 border-t-4 border-t-sky-500 space-y-5" id="panelTeamA">
          <div class="flex items-center justify-between border-b border-slate-700/70 pb-3">
            <div>
              <span class="text-xs font-bold text-sky-400 uppercase tracking-wider">TEAM A (좌측)</span>
              <h3 id="teamA_name" class="text-xl font-extrabold text-white mt-0.5">팀을 선택해주세요</h3>
            </div>
            <div class="text-right">
              <span class="text-xs text-slate-400 block">기본 경기 xG</span>
              <input type="number" id="teamA_xg" value="1.50" step="0.01" min="0" max="15"
                class="w-24 text-right px-2.5 py-1 rounded-lg bg-slate-900 border border-slate-700 text-sky-400 font-extrabold text-lg" />
            </div>
          </div>

          <!-- 팀 수준 (0~100) -->
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800">
            <div class="flex justify-between items-center mb-2">
              <label class="text-sm font-bold text-slate-200">팀 수준 (0 ~ 100)</label>
              <span id="teamA_levelLabel" class="text-xs font-bold text-sky-400">(70 / 5대 리그 중위권)</span>
            </div>
            <input type="number" id="teamA_level" value="70" min="0" max="100" oninput="updateLevelDisplay('A', this.value)"
              class="w-full px-3 py-2 rounded-lg bg-slate-800 border border-slate-700 text-white font-bold text-base focus:outline-none focus:border-sky-500" />
          </div>

          <!-- 최근 5경기 성적 (1: 승, 2: 무, 3: 패) -->
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800">
            <div class="flex justify-between items-center mb-2">
              <label class="text-sm font-bold text-slate-200">최근 5경기 성적</label>
              <span class="text-[11px] text-slate-400">1: 승리 · 2: 무승부 · 3: 패배</span>
            </div>
            <div class="grid grid-cols-5 gap-2" id="teamA_formInputs">
              <input type="text" maxlength="1" value="1" oninput="handleFormInput(this, 'A', 0)" class="form-box text-center py-2.5 rounded-lg bg-emerald-500/20 border border-emerald-500 text-emerald-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="1" oninput="handleFormInput(this, 'A', 1)" class="form-box text-center py-2.5 rounded-lg bg-emerald-500/20 border border-emerald-500 text-emerald-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="2" oninput="handleFormInput(this, 'A', 2)" class="form-box text-center py-2.5 rounded-lg bg-amber-500/20 border border-amber-500 text-amber-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="1" oninput="handleFormInput(this, 'A', 3)" class="form-box text-center py-2.5 rounded-lg bg-emerald-500/20 border border-emerald-500 text-emerald-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="3" oninput="handleFormInput(this, 'A', 4)" class="form-box text-center py-2.5 rounded-lg bg-rose-500/20 border border-rose-500 text-rose-300 font-extrabold text-base" />
            </div>
            <div id="teamA_formSummary" class="text-xs text-slate-400 mt-2 text-right">3승 1무 1패</div>
          </div>

          <!-- 선수 부상 여부 -->
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800 space-y-3">
            <div class="flex items-center justify-between">
              <label class="text-sm font-bold text-slate-200">🚑 선수 부상 여부</label>
              <button type="button" id="teamA_injuryToggle" onclick="toggleInjurySection('A')" class="px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-bold text-slate-200 transition">
                부상자 입력 열기
              </button>
            </div>

            <div id="teamA_injuryBox" class="hidden space-y-3 pt-2 border-t border-slate-800">
              <div class="flex items-center gap-3">
                <label class="text-xs text-slate-300">부상자 수 (명):</label>
                <input type="number" id="teamA_injuryCount" value="0" min="0" max="15" oninput="renderInjuryRows('A', this.value)"
                  class="w-20 px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-white font-bold text-sm" />
              </div>
              <div id="teamA_injuryList" class="space-y-2 max-h-48 overflow-y-auto"></div>
            </div>
          </div>
        </div>

        <!-- TEAM B (우측) -->
        <div class="glass-card rounded-2xl p-6 border-t-4 border-t-rose-500 space-y-5" id="panelTeamB">
          <div class="flex items-center justify-between border-b border-slate-700/70 pb-3">
            <div>
              <span class="text-xs font-bold text-rose-400 uppercase tracking-wider">TEAM B (우측)</span>
              <h3 id="teamB_name" class="text-xl font-extrabold text-white mt-0.5">팀을 선택해주세요</h3>
            </div>
            <div class="text-right">
              <span class="text-xs text-slate-400 block">기본 경기 xG</span>
              <input type="number" id="teamB_xg" value="1.25" step="0.01" min="0" max="15"
                class="w-24 text-right px-2.5 py-1 rounded-lg bg-slate-900 border border-slate-700 text-rose-400 font-extrabold text-lg" />
            </div>
          </div>

          <!-- 팀 수준 (0~100) -->
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800">
            <div class="flex justify-between items-center mb-2">
              <label class="text-sm font-bold text-slate-200">팀 수준 (0 ~ 100)</label>
              <span id="teamB_levelLabel" class="text-xs font-bold text-rose-400">(60 / 유럽 중소리그·챔피언십)</span>
            </div>
            <input type="number" id="teamB_level" value="60" min="0" max="100" oninput="updateLevelDisplay('B', this.value)"
              class="w-full px-3 py-2 rounded-lg bg-slate-800 border border-slate-700 text-white font-bold text-base focus:outline-none focus:border-rose-500" />
          </div>

          <!-- 최근 5경기 성적 -->
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800">
            <div class="flex justify-between items-center mb-2">
              <label class="text-sm font-bold text-slate-200">최근 5경기 성적</label>
              <span class="text-[11px] text-slate-400">1: 승리 · 2: 무승부 · 3: 패배</span>
            </div>
            <div class="grid grid-cols-5 gap-2" id="teamB_formInputs">
              <input type="text" maxlength="1" value="2" oninput="handleFormInput(this, 'B', 0)" class="form-box text-center py-2.5 rounded-lg bg-amber-500/20 border border-amber-500 text-amber-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="3" oninput="handleFormInput(this, 'B', 1)" class="form-box text-center py-2.5 rounded-lg bg-rose-500/20 border border-rose-500 text-rose-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="1" oninput="handleFormInput(this, 'B', 2)" class="form-box text-center py-2.5 rounded-lg bg-emerald-500/20 border border-emerald-500 text-emerald-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="2" oninput="handleFormInput(this, 'B', 3)" class="form-box text-center py-2.5 rounded-lg bg-amber-500/20 border border-amber-500 text-amber-300 font-extrabold text-base" />
              <input type="text" maxlength="1" value="1" oninput="handleFormInput(this, 'B', 4)" class="form-box text-center py-2.5 rounded-lg bg-emerald-500/20 border border-emerald-500 text-emerald-300 font-extrabold text-base" />
            </div>
            <div id="teamB_formSummary" class="text-xs text-slate-400 mt-2 text-right">2승 2무 1패</div>
          </div>

          <!-- 선수 부상 여부 -->
          <div class="bg-slate-900/70 p-4 rounded-xl border border-slate-800 space-y-3">
            <div class="flex items-center justify-between">
              <label class="text-sm font-bold text-slate-200">🚑 선수 부상 여부</label>
              <button type="button" id="teamB_injuryToggle" onclick="toggleInjurySection('B')" class="px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-600 text-xs font-bold text-slate-200 transition">
                부상자 입력 열기
              </button>
            </div>

            <div id="teamB_injuryBox" class="hidden space-y-3 pt-2 border-t border-slate-800">
              <div class="flex items-center gap-3">
                <label class="text-xs text-slate-300">부상자 수 (명):</label>
                <input type="number" id="teamB_injuryCount" value="0" min="0" max="15" oninput="renderInjuryRows('B', this.value)"
                  class="w-20 px-2.5 py-1 rounded-lg bg-slate-800 border border-slate-700 text-white font-bold text-sm" />
              </div>
              <div id="teamB_injuryList" class="space-y-2 max-h-48 overflow-y-auto"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- 최종 입력 버튼 -->
      <div class="flex justify-center">
        <button onclick="runMatchPrediction()" class="px-10 py-4 rounded-2xl bg-gradient-to-r from-emerald-500 via-teal-400 to-sky-500 hover:opacity-95 text-slate-950 font-extrabold text-lg shadow-xl shadow-emerald-500/20 transition transform active:scale-95">
          🎯 최종 입력 및 승부 예측 실행
        </button>
      </div>

      <!-- 승부 예측 결과 패널 -->
      <div id="predictionResultPanel" class="hidden glass-card rounded-2xl p-6 sm:p-8 border border-emerald-500/40 space-y-6">
        <div class="text-center">
          <span class="px-3 py-1 rounded-full bg-emerald-500/15 text-emerald-400 text-xs font-bold">POISSON & TACTICAL SIMULATION</span>
          <h3 class="text-2xl font-extrabold text-white mt-2">경기 승부 예측 리포트</h3>
        </div>

        <!-- 승/무/패 확률 바 -->
        <div class="space-y-2">
          <div class="flex justify-between text-sm font-extrabold">
            <span class="text-sky-400"><span id="resNameA">Team A</span> 승 <span id="probWinA">0%</span></span>
            <span class="text-slate-300">무승부 <span id="probDraw">0%</span></span>
            <span class="text-rose-400"><span id="probWinB">0%</span> <span id="resNameB">Team B</span> 승</span>
          </div>
          <div class="w-full h-5 rounded-full overflow-hidden flex bg-slate-800">
            <div id="barWinA" style="width: 33%" class="bg-sky-500 transition-all duration-700"></div>
            <div id="barDraw" style="width: 34%" class="bg-slate-500 transition-all duration-700"></div>
            <div id="barWinB" style="width: 33%" class="bg-rose-500 transition-all duration-700"></div>
          </div>
        </div>

        <!-- 보정 기대득점 및 최다 빈출 스코어 -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-center">
          <div class="bg-slate-900/80 p-4 rounded-xl border border-slate-800">
            <span class="text-xs text-slate-400 block">보정 후 예상 xG (Team A)</span>
            <span id="adjXgA" class="text-2xl font-extrabold text-sky-400 mt-1 block">0.00</span>
          </div>
          <div class="bg-slate-900/80 p-4 rounded-xl border border-emerald-500/40">
            <span class="text-xs text-emerald-400 font-bold block">가장 유력한 예상 스코어</span>
            <span id="mostLikelyScore" class="text-3xl font-extrabold text-white mt-1 block">1 - 1</span>
            <span id="mostLikelyScoreProb" class="text-xs text-slate-400">확률 0.0%</span>
          </div>
          <div class="bg-slate-900/80 p-4 rounded-xl border border-slate-800">
            <span class="text-xs text-slate-400 block">보정 후 예상 xG (Team B)</span>
            <span id="adjXgB" class="text-2xl font-extrabold text-rose-400 mt-1 block">0.00</span>
          </div>
        </div>

        <!-- 분석 코멘트 -->
        <div id="predictionSummaryText" class="p-4 rounded-xl bg-slate-900/60 border border-slate-800 text-sm text-slate-300 leading-relaxed">
        </div>
      </div>

    </section>
  </main>

  <script>
    // ================= 전역 상태 =================
    let currentUnit = 'm'; // 'm' 또는 'yd'
    let selectedBodyPart = 'strong_foot';
    let selectedSituation = 'open_play';
    let lastCalculatedSingle = null;
    let currentMatchShots = [];
    let savedTeams = JSON.parse(localStorage.getItem('xg_saved_teams') || '[]');
    let selectedVenue = 'A'; // 'A', 'N', 'B'

    // 초기 샘플 데이터 (저장소가 완전히 비어있을 때 편의용)
    if (savedTeams.length === 0) {
      savedTeams = [
        { id: 1, name: '맨체스터 시티 (샘플)', totalXG: 2.34, shotCount: 16 },
        { id: 2, name: 'FC 서울 (샘플)', totalXG: 1.42, shotCount: 11 }
      ];
      localStorage.setItem('xg_saved_teams', JSON.stringify(savedTeams));
    }

    // ================= 페이지 전환 & 모달 =================
    function switchPage(pageNum) {
      document.getElementById('page1').classList.toggle('hidden', pageNum !== 1);
      document.getElementById('page2').classList.toggle('hidden', pageNum !== 2);

      const nav1 = document.getElementById('navPage1');
      const nav2 = document.getElementById('navPage2');
      if (pageNum === 1) {
        nav1.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold bg-emerald-500 text-slate-950 transition';
        nav2.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition';
      } else {
        nav2.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold bg-emerald-500 text-slate-950 transition';
        nav1.className = 'px-4 py-1.5 rounded-lg text-sm font-semibold text-slate-300 hover:text-white transition';
        renderStorageCards();
      }
    }

    function toggleSettingsModal(show) {
      document.getElementById('settingsModal').classList.toggle('hidden', !show);
    }

    function setUnit(unit) {
      currentUnit = unit;
      const isM = unit === 'm';
      document.getElementById('unitIndicator').textContent = isM ? '미터 (m)' : '야드 (yd)';
      document.getElementById('formUnitText').textContent = isM ? '미터 (m)' : '야드 (yd)';
      document.querySelectorAll('.unit-label').forEach(el => el.textContent = unit);
      document.getElementById('pkRefText').textContent = isM ? 'PK 지점 (11m)' : 'PK 지점 (12yd)';

      document.getElementById('btnUnitM').className = isM
        ? 'p-4 rounded-xl border-2 border-emerald-500 bg-emerald-500/10 text-left transition'
        : 'p-4 rounded-xl border-2 border-slate-700 bg-slate-800/50 text-left transition';
      document.getElementById('btnUnitYd').className = !isM
        ? 'p-4 rounded-xl border-2 border-emerald-500 bg-emerald-500/10 text-left transition'
        : 'p-4 rounded-xl border-2 border-slate-700 bg-slate-800/50 text-left transition';
    }

    // ================= PAGE 1: xG 계산 로직 =================
    function syncDistanceSlider(val) {
      document.getElementById('distValDisplay').textContent = val;
      document.getElementById('shotDistanceRange').value = Math.min(45, Math.max(1, val));
    }
    function syncDistanceInput(val) {
      document.getElementById('distValDisplay').textContent = val;
      document.getElementById('shotDistance').value = val;
    }

    function updateAngleDisplay(deg) {
      document.getElementById('angleValDisplay').textContent = deg;
      // SVG 시야각 업데이트
      const rad = (deg * Math.PI) / 180;
      const r = 46;
      const x = 90 + Math.sin(rad) * r;
      const y = 6 + Math.cos(rad) * r;
      document.getElementById('shooterDot').setAttribute('cx', x.toFixed(1));
      document.getElementById('shooterDot').setAttribute('cy', y.toFixed(1));
      document.getElementById('angleCone').setAttribute('points', `70,6 110,6 ${x.toFixed(1)},${y.toFixed(1)}`);
    }

    function selectOption(group, btn) {
      const containerId = group === 'bodyPart' ? 'bodyPartGroup' : 'situationGroup';
      document.querySelectorAll(`#${containerId} .opt-btn`).forEach(b => {
        b.className = 'opt-btn py-2.5 px-3 rounded-xl border border-slate-700 bg-slate-800/60 text-slate-300 hover:bg-slate-800 font-semibold text-sm transition';
      });
      btn.className = 'opt-btn active-opt py-2.5 px-3 rounded-xl border border-emerald-500 bg-emerald-500/15 text-emerald-300 font-semibold text-sm transition';

      const val = btn.dataset.val;
      if (group === 'bodyPart') {
        selectedBodyPart = val;
      } else {
        selectedSituation = val;
        document.getElementById('customSituationBox').classList.toggle('hidden', val !== 'custom');
        if (val === 'penalty') {
          const pkDist = currentUnit === 'm' ? 11 : 12;
          syncDistanceInput(pkDist);
          document.getElementById('shotAngle').value = 0;
          updateAngleDisplay(0);
        }
      }
    }

    function calculateSingleXG() {
      const rawDist = parseFloat(document.getElementById('shotDistance').value) || 11;
      const distMeters = currentUnit === 'm' ? rawDist : rawDist * 0.9144;
      const angleDeg = parseFloat(document.getElementById('shotAngle').value) || 0;

      let xg = 0;

      if (selectedSituation === 'penalty') {
        xg = 0.78;
      } else {
        // 로지스틱 회귀 기반 xG 근사 모델
        const angleRad = (angleDeg * Math.PI) / 180;
        // 골문 시야각(라디안) 근사: 골대 폭 7.32m
        const goalWidth = 7.32;
        const effectiveDist = Math.max(0.8, distMeters);
        const visibleAngle = Math.atan2(goalWidth * Math.cos(angleRad), effectiveDist);

        // 기본 로짓 점수
        let logit = -1.35 + (visibleAngle * 3.1) - (effectiveDist * 0.115) - (angleDeg * 0.018);

        // 부위 보정
        const bodyMod = {
          strong_foot: 0.15,
          weak_foot: -0.22,
          header: -0.55,
          other: -0.40
        }[selectedBodyPart] || 0;

        // 상황 보정
        const sitMod = {
          open_play: 0,
          one_on_one: 0.85,
          corner: -0.25,
          freekick: -0.35,
          custom: 0
        }[selectedSituation] || 0;

        logit += bodyMod + sitMod;
        xg = 1 / (1 + Math.exp(-logit));

        if (selectedSituation === 'custom') {
          const mult = parseFloat(document.getElementById('customSituationMultiplier').value) || 1.0;
          xg = xg * mult;
        }
      }

      xg = Math.min(0.99, Math.max(0.01, xg));

      const bodyLabels = { strong_foot: '주발', weak_foot: '약발', header: '헤더', other: '그 외' };
      const sitLabels = {
        open_play: '오픈플레이',
        one_on_one: '키퍼 1대1',
        corner: '코너킥',
        penalty: '패널티킥',
        freekick: '프리킥',
        custom: document.getElementById('customSituationName').value.trim() || '기타 상황'
      };

      lastCalculatedSingle = {
        xg: Number(xg.toFixed(3)),
        dist: `${rawDist}${currentUnit}`,
        angle: `${angleDeg}°`,
        body: bodyLabels[selectedBodyPart],
        situation: sitLabels[selectedSituation]
      };

      document.getElementById('currentSingleXG').textContent = lastCalculatedSingle.xg.toFixed(2);
      document.getElementById('currentSinglePct').textContent = (lastCalculatedSingle.xg * 100).toFixed(1);
      document.getElementById('applyToTeamBtn').disabled = false;
    }

    function applyShotToTeam() {
      if (!lastCalculatedSingle) return;
      currentMatchShots.push({ ...lastCalculatedSingle, id: Date.now() });
      renderShotList();
    }

    function removeShot(id) {
      currentMatchShots = currentMatchShots.filter(s => s.id !== id);
      renderShotList();
    }

    function clearCurrentShots() {
      currentMatchShots = [];
      document.getElementById('teamTotalResultBox').classList.add('hidden');
      renderShotList();
    }

    function renderShotList() {
      const container = document.getElementById('shotListContainer');
      const totalArea = document.getElementById('calcTeamTotalArea');
      document.getElementById('shotCountText').textContent = currentMatchShots.length;

      // 2번째 슈팅 이상일 때 [팀 전체 xG값 계산하기] 버튼 표시
      totalArea.classList.toggle('hidden', currentMatchShots.length < 2);

      if (currentMatchShots.length === 0) {
        container.innerHTML = `
          <div class="h-full flex flex-col items-center justify-center text-slate-500 text-sm py-10">
            <p>아직 적용된 슈팅이 없습니다.</p>
            <p class="text-xs mt-1">좌측에서 xG 계산 후 [전체 계산에 적용]을 눌러주세요.</p>
          </div>`;
        return;
      }

      container.innerHTML = currentMatchShots.map((s, idx) => `
        <div class="flex items-center justify-between bg-slate-900/90 border border-slate-800 px-3.5 py-2.5 rounded-xl text-xs">
          <div class="flex items-center gap-2.5">
            <span class="w-5 h-5 rounded-full bg-slate-800 text-slate-300 flex items-center justify-center font-bold">${idx + 1}</span>
            <div>
              <span class="font-bold text-slate-200">${s.situation}</span>
              <span class="text-slate-400 ml-1.5">· ${s.body} · ${s.dist} · ${s.angle}</span>
            </div>
          </div>
          <div class="flex items-center gap-3">
            <span class="font-extrabold text-emerald-400 text-sm">${s.xg.toFixed(2)} xG</span>
            <button onclick="removeShot(${s.id})" class="text-slate-500 hover:text-rose-400 font-bold">&times;</button>
          </div>
        </div>
      `).join('');
    }

    function calculateTeamTotalXG() {
      if (currentMatchShots.length === 0) return;
      const sum = currentMatchShots.reduce((acc, cur) => acc + cur.xg, 0);
      document.getElementById('teamTotalXGDisplay').textContent = sum.toFixed(2);
      document.getElementById('teamTotalShotsDisplay').textContent = currentMatchShots.length;
      document.getElementById('teamTotalResultBox').classList.remove('hidden');
    }

    function saveTeamXG() {
      const nameInput = document.getElementById('teamSaveNameInput');
      const name = nameInput.value.trim() || `팀 #${savedTeams.length + 1}`;
      const totalXG = parseFloat(document.getElementById('teamTotalXGDisplay').textContent) || 0;

      savedTeams.unshift({
        id: Date.now(),
        name,
        totalXG,
        shotCount: currentMatchShots.length
      });

      localStorage.setItem('xg_saved_teams', JSON.stringify(savedTeams));
      nameInput.value = '';
      renderSavedMiniList();
      alert(`'${name}' (총 ${totalXG.toFixed(2)} xG) 데이터가 저장소에 저장되었습니다.`);
    }

    function renderSavedMiniList() {
      document.getElementById('savedCountBadge').textContent = savedTeams.length;
      const box = document.getElementById('savedTeamsMiniList');
      if (savedTeams.length === 0) {
        box.innerHTML = `<p class="text-slate-500">저장된 팀 데이터가 없습니다.</p>`;
        return;
      }
      box.innerHTML = savedTeams.map(t => `
        <div class="flex items-center justify-between bg-slate-900/80 border border-slate-800 px-3 py-2 rounded-lg">
          <span class="font-semibold text-slate-200">${t.name}</span>
          <div class="flex items-center gap-2">
            <span class="text-emerald-400 font-bold">${t.totalXG.toFixed(2)} xG</span>
            <button onclick="deleteSavedTeam(${t.id})" class="text-slate-500 hover:text-rose-400">&times;</button>
          </div>
        </div>
      `).join('');
    }

    function deleteSavedTeam(id) {
      savedTeams = savedTeams.filter(t => t.id !== id);
      localStorage.setItem('xg_saved_teams', JSON.stringify(savedTeams));
      renderSavedMiniList();
      renderStorageCards();
    }

    // ================= PAGE 2: 승부 예측 로직 =================
    function renderStorageCards() {
      const container = document.getElementById('storageCardsContainer');
      if (savedTeams.length === 0) {
        container.innerHTML = `<div class="col-span-full text-sm text-slate-400 py-4 text-center">저장된 팀이 없습니다. 1번 페이지에서 팀 xG를 먼저 저장해주세요.</div>`;
        return;
      }

      container.innerHTML = savedTeams.map(t => `
        <div class="bg-slate-900/90 border border-slate-700/80 rounded-xl p-3.5 flex flex-col justify-between gap-2.5">
          <div>
            <div class="font-bold text-white text-sm truncate">${t.name}</div>
            <div class="text-xs text-emerald-400 font-extrabold mt-0.5">${t.totalXG.toFixed(2)} xG <span class="text-slate-500 font-normal">(${t.shotCount}슈팅)</span></div>
          </div>
          <div class="grid grid-cols-2 gap-1.5 pt-1">
            <button onclick="assignTeamToSlot('A', ${t.id})" class="py-1.5 rounded-lg bg-sky-500/20 hover:bg-sky-500/30 border border-sky-500/50 text-sky-300 font-bold text-xs transition">
              ← A팀 배치
            </button>
            <button onclick="assignTeamToSlot('B', ${t.id})" class="py-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/30 border border-rose-500/50 text-rose-300 font-bold text-xs transition">
              B팀 배치 →
            </button>
          </div>
        </div>
      `).join('');
    }

    function assignTeamToSlot(side, id) {
      const team = savedTeams.find(t => t.id === id);
      if (!team) return;
      document.getElementById(`team${side}_name`).textContent = team.name;
      document.getElementById(`team${side}_xg`).value = team.totalXG.toFixed(2);
    }

    function setVenue(v) {
      selectedVenue = v;
      ['A', 'N', 'B'].forEach(code => {
        const btn = document.getElementById(`venue_${code}`);
        if (code === v) {
          btn.className = 'venue-btn py-3 px-4 rounded-xl border-2 border-emerald-500 bg-emerald-500/15 text-emerald-300 font-bold text-sm transition';
        } else {
          btn.className = 'venue-btn py-3 px-4 rounded-xl border-2 border-slate-700 bg-slate-800/60 text-slate-300 font-bold text-sm transition';
        }
      });
    }

    // 0~100 입력 시 10단위 및 1~5세부 구간 표시
    function getLevelDescription(val) {
      const n = Math.max(0, Math.min(100, parseInt(val, 10) || 0));
      if (n >= 95) return `${n} / 유럽 최정상·챔스 우승권`;
      if (n >= 90) return `${n} / 프리미어리그·빅리그 상위권`;
      if (n >= 80) return `${n} / 5대 리그 유럽대항전 경쟁권`;
      if (n >= 70) return `${n} / 5대 리그 중위권`;
      if (n >= 60) return `${n} / 유럽 중소리그 상위·챔피언십`;
      if (n >= 50) return `${n} / K리그1·J1리그 상위권`;
      if (n >= 40) return `${n} / 아시아 1부 중하위권`;
      if (n >= 30) return `${n} / 아시아 2부·유럽 3부 리그`;
      if (n >= 20) return `${n} / 신흥 세미프로 리그`;
      if (n >= 10) return `${n} / 군소 프로·지역 상위 리그`;
      if (n >= 5) return `${n} / 개발도상국 2부 리그`;
      if (n >= 1) return `${n} / 아프리카·오세아니아 하위 리그`;
      return `0 / 아마추어 최하위`;
    }

    function updateLevelDisplay(side, val) {
      document.getElementById(`team${side}_levelLabel`).textContent = `(${getLevelDescription(val)})`;
    }

    // 최근 5경기 입력 (1: 승, 2: 무, 3: 패) 및 자동 포커스 이동
    function handleFormInput(input, side, index) {
      const v = input.value.trim();
      if (!['1', '2', '3'].includes(v)) {
        input.value = '';
        input.className = 'form-box text-center py-2.5 rounded-lg bg-slate-800 border border-slate-700 text-white font-extrabold text-base';
        updateFormSummary(side);
        return;
      }

      if (v === '1') {
        input.className = 'form-box text-center py-2.5 rounded-lg bg-emerald-500/20 border border-emerald-500 text-emerald-300 font-extrabold text-base';
      } else if (v === '2') {
        input.className = 'form-box text-center py-2.5 rounded-lg bg-amber-500/20 border border-amber-500 text-amber-300 font-extrabold text-base';
      } else {
        input.className = 'form-box text-center py-2.5 rounded-lg bg-rose-500/20 border border-rose-500 text-rose-300 font-extrabold text-base';
      }

      updateFormSummary(side);

      // 다음 칸으로 자동 포커스
      const inputs = document.querySelectorAll(`#team${side}_formInputs input`);
      if (index < inputs.length - 1) {
        inputs[index + 1].focus();
      }
    }

    function updateFormSummary(side) {
      const inputs = document.querySelectorAll(`#team${side}_formInputs input`);
      let w = 0, d = 0, l = 0;
      inputs.forEach(inp => {
        if (inp.value === '1') w++;
        else if (inp.value === '2') d++;
        else if (inp.value === '3') l++;
      });
      document.getElementById(`team${side}_formSummary`).textContent = `${w}승 ${d}무 ${l}패`;
    }

    // 부상자 토글 및 동적 명단 생성
    function toggleInjurySection(side) {
      const box = document.getElementById(`team${side}_injuryBox`);
      const btn = document.getElementById(`team${side}_injuryToggle`);
      const isHidden = box.classList.contains('hidden');
      box.classList.toggle('hidden', !isHidden);
      btn.textContent = isHidden ? '부상자 입력 닫기' : '부상자 입력 열기';
    }

    function renderInjuryRows(side, countVal) {
      const count = Math.max(0, Math.min(15, parseInt(countVal, 10) || 0));
      const list = document.getElementById(`team${side}_injuryList`);
      let html = '';
      for (let i = 0; i < count; i++) {
        html += `
          <div class="grid grid-cols-12 gap-2 items-center bg-slate-800/80 p-2 rounded-lg border border-slate-700 text-xs">
            <span class="col-span-2 font-bold text-slate-400 text-center">#${i + 1}</span>
            <select class="inj-pos col-span-5 px-2 py-1.5 rounded bg-slate-900 border border-slate-700 text-white">
              <option value="FW">공격수 (FW)</option>
              <option value="MF">미드필더 (MF)</option>
              <option value="DF">수비수 (DF)</option>
              <option value="GK">골키퍼 (GK)</option>
            </select>
            <select class="inj-role col-span-5 px-2 py-1.5 rounded bg-slate-900 border border-slate-700 text-white">
              <option value="starter">주전</option>
              <option value="rotation">준주전</option>
              <option value="sub">후보</option>
            </select>
          </div>
        `;
      }
      list.innerHTML = html;
    }

    // 부상자 페널티 계산 (공격력 감소율 & 수비 불안으로 인한 상대 득점 증가율)
    function getInjuryImpact(side) {
      const box = document.getElementById(`team${side}_injuryBox`);
      if (box.classList.contains('hidden')) return { attackPenalty: 0, defenseLeak: 0 };

      const rows = document.querySelectorAll(`#team${side}_injuryList > div`);
      let attackPenalty = 0;
      let defenseLeak = 0;

      const roleWeight = { starter: 1.0, rotation: 0.55, sub: 0.15 };

      rows.forEach(row => {
        const pos = row.querySelector('.inj-pos').value;
        const role = row.querySelector('.inj-role').value;
        const w = roleWeight[role] || 0.5;

        if (pos === 'FW') {
          attackPenalty += 0.08 * w;
        } else if (pos === 'MF') {
          attackPenalty += 0.05 * w;
          defenseLeak += 0.04 * w;
        } else if (pos === 'DF') {
          defenseLeak += 0.08 * w;
        } else if (pos === 'GK') {
          defenseLeak += 0.11 * w;
        }
      });

      return {
        attackPenalty: Math.min(0.55, attackPenalty),
        defenseLeak: Math.min(0.65, defenseLeak)
      };
    }

    function getFormMultiplier(side) {
      const inputs = document.querySelectorAll(`#team${side}_formInputs input`);
      let points = 0;
      let validCount = 0;
      inputs.forEach(inp => {
        if (inp.value === '1') { points += 3; validCount++; }
        else if (inp.value === '2') { points += 1; validCount++; }
        else if (inp.value === '3') { points += 0; validCount++; }
      });
      if (validCount === 0) return 1.0;
      const ratio = points / (validCount * 3); // 0 ~ 1
      return 0.88 + (ratio * 0.24); // 0.88 ~ 1.12
    }

    // 푸아송 확률 질량 함수
    function poissonPMF(k, lambda) {
      let fact = 1;
      for (let i = 2; i <= k; i++) fact *= i;
      return (Math.pow(lambda, k) * Math.exp(-lambda)) / fact;
    }

    function runMatchPrediction() {
      const nameA = document.getElementById('teamA_name').textContent.replace('팀을 선택해주세요', 'Team A');
      const nameB = document.getElementById('teamB_name').textContent.replace('팀을 선택해주세요', 'Team B');

      let xgA = parseFloat(document.getElementById('teamA_xg').value) || 1.2;
      let xgB = parseFloat(document.getElementById('teamB_xg').value) || 1.2;

      const levelA = parseFloat(document.getElementById('teamA_level').value) || 50;
      const levelB = parseFloat(document.getElementById('teamB_level').value) || 50;

      // 1. 홈 어드밴티지 보정
      if (selectedVenue === 'A') {
        xgA *= 1.12;
        xgB *= 0.92;
      } else if (selectedVenue === 'B') {
        xgB *= 1.12;
        xgA *= 0.92;
      }

      // 2. 팀 수준 격차 보정 (수준 차이를 지수적으로 반영)
      const levelDiff = levelA - levelB;
      xgA *= Math.pow(1.016, levelDiff);
      xgB *= Math.pow(1.016, -levelDiff);

      // 3. 최근 5경기 폼 보정
      xgA *= getFormMultiplier('A');
      xgB *= getFormMultiplier('B');

      // 4. 부상자 보정 (자신의 공격 감소 + 상대 부상으로 인한 득점 기회 증가)
      const injA = getInjuryImpact('A');
      const injB = getInjuryImpact('B');

      xgA = xgA * (1 - injA.attackPenalty) * (1 + injB.defenseLeak);
      xgB = xgB * (1 - injB.attackPenalty) * (1 + injA.defenseLeak);

      xgA = Math.max(0.15, Math.min(8.0, xgA));
      xgB = Math.max(0.15, Math.min(8.0, xgB));

      // 5. 푸아송 분포 기반 승/무/패 및 스코어 매트릭스 (0~9골)
      let winA = 0, draw = 0, winB = 0;
      let maxProb = -1;
      let bestScore = '1 - 1';

      for (let gA = 0; gA <= 9; gA++) {
        const pA = poissonPMF(gA, xgA);
        for (let gB = 0; gB <= 9; gB++) {
          const pB = poissonPMF(gB, xgB);
          const p = pA * pB;

          if (gA > gB) winA += p;
          else if (gA === gB) draw += p;
          else winB += p;

          if (p > maxProb) {
            maxProb = p;
            bestScore = `${gA} - ${gB}`;
          }
        }
      }

      const totalP = winA + draw + winB;
      const pctA = ((winA / totalP) * 100).toFixed(1);
      const pctD = ((draw / totalP) * 100).toFixed(1);
      const pctB = ((winB / totalP) * 100).toFixed(1);

      // 결과 UI 반영
      document.getElementById('resNameA').textContent = nameA;
      document.getElementById('resNameB').textContent = nameB;
      document.getElementById('probWinA').textContent = `${pctA}%`;
      document.getElementById('probDraw').textContent = `${pctD}%`;
      document.getElementById('probWinB').textContent = `${pctB}%`;

      document.getElementById('barWinA').style.width = `${pctA}%`;
      document.getElementById('barDraw').style.width = `${pctD}%`;
      document.getElementById('barWinB').style.width = `${pctB}%`;

      document.getElementById('adjXgA').textContent = xgA.toFixed(2);
      document.getElementById('adjXgB').textContent = xgB.toFixed(2);
      document.getElementById('mostLikelyScore').textContent = bestScore;
      document.getElementById('mostLikelyScoreProb').textContent = `단일 스코어 확률 ${(maxProb * 100).toFixed(1)}%`;

      const venueText = selectedVenue === 'A' ? `${nameA} 홈` : selectedVenue === 'B' ? `${nameB} 홈` : '중립구장';
      const favorite = parseFloat(pctA) > parseFloat(pctB) + 5
        ? `<strong>${nameA}</strong>의 우세가 점쳐집니다.`
        : parseFloat(pctB) > parseFloat(pctA) + 5
        ? `<strong>${nameB}</strong>의 우세가 점쳐집니다.`
        : `두 팀 간 <strong>팽팽한 접전</strong>이 예상됩니다.`;

      document.getElementById('predictionSummaryText').innerHTML = `
        📍 <strong>경기 조건:</strong> ${venueText} | 팀 수준 격차 (${levelA} vs ${levelB})<br/>
        📊 <strong>전술 분석:</strong> 기본 xG에 경기장 환경, 최근 5경기 흐름, 부상자 포지션·주전 이탈 페널티를 반영한 결과 <strong>${nameA}(${xgA.toFixed(2)} xG)</strong> 대 <strong>${nameB}(${xgB.toFixed(2)} xG)</strong>의 기대득점 구도가 형성되었습니다. 전반적으로 ${favorite}
      `;

      const panel = document.getElementById('predictionResultPanel');
      panel.classList.remove('hidden');
      panel.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    // 초기화 실행
    renderSavedMiniList();
    updateLevelDisplay('A', 70);
    updateLevelDisplay('B', 60);
  </script>
</body>
</html>
