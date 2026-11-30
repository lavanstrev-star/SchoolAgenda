<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pastel Rainbow School Agenda Organizer</title>
<style>
  :root {
    --bg: #181820;
    --card: #242430;
    --text: #f4f4f8;
    --subtext: #a6a6b8;
    --border: #363646;
    --input-bg: #2e2e3d;
    --red: #ffb3ba;
    --orange: #ffdfba;
    --yellow: #ffffba;
    --green: #baffc9;
    --blue: #bae1ff;
    --purple: #e0bbe4;
    --pink: #ffc8dd;
    --mint: #c4faf8;
    --dark-text: #1e1e26;
  }

  body.light-mode {
    --bg: #faf9fc;
    --card: #ffffff;
    --text: #22222b;
    --subtext: #68687a;
    --border: #e4e4ec;
    --input-bg: #f1f0f7;
  }

  * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }
  body {
    margin: 0;
    padding: 20px;
    background-color: var(--bg);
    color: var(--text);
    font-size: 17px;
    transition: background 0.3s, color 0.3s;
  }

  .container { max-width: 1050px; margin: 0 auto; }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    margin-bottom: 24px;
  }

  h1 {
    margin: 0;
    font-size: 1.85rem;
    background: linear-gradient(90deg, var(--red), var(--orange), var(--yellow), var(--green), var(--blue), var(--purple));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  button {
    border: none;
    border-radius: 12px;
    padding: 10px 16px;
    font-size: 0.95rem;
    font-weight: 600;
    color: var(--dark-text);
    cursor: pointer;
    transition: transform 0.15s, opacity 0.15s;
  }
  button:hover { transform: translateY(-2px); opacity: 0.92; }
  button:active { transform: scale(0.97); }

  .tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 24px;
  }

  .tab-btn { opacity: 0.72; }
  .tab-btn.active { opacity: 1; box-shadow: 0 4px 12px rgba(0,0,0,0.25); outline: 3px solid var(--text); }
  .tab-btn[data-color="red"] { background: var(--red); }
  .tab-btn[data-color="orange"] { background: var(--orange); }
  .tab-btn[data-color="yellow"] { background: var(--yellow); }
  .tab-btn[data-color="green"] { background: var(--green); }
  .tab-btn[data-color="blue"] { background: var(--blue); }
  .tab-btn[data-color="purple"] { background: var(--purple); }
  .tab-btn[data-color="pink"] { background: var(--pink); }
  .tab-btn[data-color="mint"] { background: var(--mint); }

  .panel { display: none; background: var(--card); padding: 24px; border-radius: 18px; border: 1px solid var(--border); }
  .panel.active { display: block; }

  .row { display: flex; gap: 10px; flex-wrap: wrap; margin-bottom: 18px; align-items: center; }
  input, select, textarea {
    background: var(--input-bg);
    color: var(--text);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 11px 14px;
    font-size: 0.95rem;
  }
  input[type="text"], input[type="url"] { flex: 1; min-width: 180px; }

  .item-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--input-bg);
    padding: 14px;
    border-radius: 12px;
    margin-bottom: 10px;
    gap: 12px;
    flex-wrap: wrap;
  }
  .item-card.done span.task-text { text-decoration: line-through; opacity: 0.55; }

  .badge {
    padding: 4px 10px;
    border-radius: 8px;
    font-size: 0.82rem;
    font-weight: 700;
    color: var(--dark-text);
  }
  .badge-Math { background: var(--blue); }
  .badge-Science { background: var(--green); }
  .badge-English { background: var(--pink); }
  .badge-History { background: var(--orange); }
  .badge-Languages { background: var(--purple); }
  .badge-Other { background: var(--yellow); }

  .week-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 14px;
  }
  .day-box {
    background: var(--input-bg);
    padding: 14px;
    border-radius: 14px;
    border-top: 5px solid var(--blue);
  }
  .day-box h4 { margin: 0 0 10px 0; }
  .day-box ul { padding-left: 18px; margin: 0; font-size: 0.92rem; }

  .month-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
  .month-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 8px;
  }
  .cal-day-name { text-align: center; font-weight: 700; color: var(--subtext); padding: 6px; font-size: 0.9rem; }
  .cal-cell {
    background: var(--input-bg);
    min-height: 85px;
    border-radius: 10px;
    padding: 8px;
    font-size: 0.85rem;
    border: 1px solid var(--border);
  }
  .cal-cell.today { outline: 2px solid var(--pink); }
  .cal-dot {
    display: block;
    background: var(--purple);
    color: var(--dark-text);
    border-radius: 5px;
    padding: 2px 5px;
    margin-top: 4px;
    font-size: 0.75rem;
    font-weight: 600;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .media-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 16px;
  }
  .media-card {
    background: var(--input-bg);
    padding: 14px;
    border-radius: 14px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .media-card img, .media-card video {
    width: 100%;
    max-height: 180px;
    object-fit: cover;
    border-radius: 10px;
  }
  .media-card audio { width: 100%; }
  .media-card a { color: var(--blue); word-break: break-all; font-weight: 600; }

  .timer-box {
    text-align: center;
    padding: 24px;
    background: var(--input-bg);
    border-radius: 16px;
    margin-bottom: 20px;
  }
  .timer-display {
    font-size: 3.2rem;
    font-weight: 800;
    color: var(--mint);
    margin: 10px 0;
  }

  .confetti {
    position: fixed;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    pointer-events: none;
    animation: pop 0.85s ease-out forwards;
    z-index: 9999;
  }
  @keyframes pop {
    0% { transform: translate(0, 0) scale(1); opacity: 1; }
    100% { transform: translate(var(--dx), var(--dy)) scale(0.3); opacity: 0; }
  }
</style>
</head>
<body>

<div class="container">
  <header>
    <h1>🎒 Pastel School Agenda</h1>
    <button id="themeToggle" style="background: var(--purple);">☀️ Light Mode</button>
  </header>

  <nav class="tabs">
    <button class="tab-btn active" data-tab="daily" data-color="red">📅 Daily Tasks</button>
    <button class="tab-btn" data-tab="weekly" data-color="orange">🗓️ Weekly</button>
    <button class="tab-btn" data-tab="monthly" data-color="yellow">📆 Monthly</button>
    <button class="tab-btn" data-tab="tests" data-color="green">📝 Tests & Exams</button>
    <button class="tab-btn" data-tab="vault" data-color="blue">📁 Study Vault</button>
    <button class="tab-btn" data-tab="games" data-color="purple">🎮 Game Tasks</button>
    <button class="tab-btn" data-tab="habits" data-color="pink">🔥 Habit Streaks</button>
    <button class="tab-btn" data-tab="focus" data-color="mint">⏱️ Study Timer & Grades</button>
  </nav>

  <!-- 1. DAILY TASKS BY DATE -->
  <section id="daily" class="panel active">
    <h2>📅 Daily Tasklist by Date</h2>
    <div class="row">
      <label for="selectedDate"><strong>Viewing Date:</strong></label>
      <input type="date" id="selectedDate">
      <button id="todayBtn" style="background: var(--mint);">Jump to Today</button>
    </div>
    <div class="row">
      <input type="text" id="taskInput" placeholder="Homework, reading, assignment...">
      <select id="taskSubject">
        <option value="Math">Math</option>
        <option value="Science">Science</option>
        <option value="English">English</option>
        <option value="History">History</option>
        <option value="Languages">Languages</option>
        <option value="Other">Other</option>
      </select>
      <button id="addTaskBtn" style="background: var(--green);">+ Add Task</button>
    </div>
    <div id="dailyTaskList"></div>
  </section>

  <!-- 2. WEEKLY VIEW -->
  <section id="weekly" class="panel">
    <h2>🗓️ Weekly Overview</h2>
    <p style="color: var(--subtext);">Showing tasks and tests for the selected date's week (Mon – Sun).</p>
    <div class="week-grid" id="weekGrid"></div>
  </section>

  <!-- 3. MONTHLY VIEW -->
  <section id="monthly" class="panel">
    <div class="month-header">
      <button id="prevMonthBtn" style="background: var(--orange);">◀ Prev</button>
      <h2 id="monthTitle" style="margin:0;">Month Year</h2>
      <button id="nextMonthBtn" style="background: var(--orange);">Next ▶</button>
    </div>
    <div class="month-grid" id="monthGrid"></div>
  </section>

  <!-- 4. TESTS & EXAMS -->
  <section id="tests" class="panel">
    <h2>📝 Upcoming Tests & Quizzes</h2>
    <div class="row">
      <input type="text" id="testTitle" placeholder="Test topic (e.g., Chapter 4 Biology Quiz)">
      <select id="testSubject">
        <option value="Math">Math</option>
        <option value="Science">Science</option>
        <option value="English">English</option>
        <option value="History">History</option>
        <option value="Languages">Languages</option>
        <option value="Other">Other</option>
      </select>
      <input type="date" id="testDate">
      <button id="addTestBtn" style="background: var(--red);">+ Add Test</button>
    </div>
    <div id="testList"></div>
  </section>

  <!-- 5. STUDY VAULT (IMAGES, VIDEOS, AUDIO, DOCS, LINKS) -->
  <section id="vault" class="panel">
    <h2>📁 Study Materials & Media Vault</h2>
    <p style="color: var(--subtext);">Upload images, videos, audio notes, documents, or save study links.</p>
    <div class="row">
      <input type="text" id="mediaTitle" placeholder="Title or note (e.g., Lecture Audio, Diagram)">
      <input type="file" id="mediaFile" accept="image/*,video/*,audio/*,.pdf,.doc,.docx,.ppt,.pptx,.txt">
      <button id="uploadFileBtn" style="background: var(--blue);">Upload File</button>
    </div>
    <div class="row">
      <input type="url" id="mediaLink" placeholder="Paste study link (https://...)">
      <button id="addLinkBtn" style="background: var(--purple);">+ Save Link</button>
    </div>
    <div class="media-grid" id="mediaGrid"></div>
  </section>

  <!-- 6. GAME TASKS & LINKS -->
  <section id="games" class="panel">
    <h2>🎮 Educational Games & Break Quests</h2>
    <p style="color: var(--subtext);">Upload educational game links (Kahoot, Quizlet, Blooket) or reward games after studying.</p>
    <div class="row">
      <input type="text" id="gameName" placeholder="Game name / task (e.g., Quizlet Vocab Match)">
      <input type="url" id="gameUrl" placeholder="Game URL (https://...)">
      <button id="addGameBtn" style="background: var(--purple);">+ Add Game Task</button>
    </div>
    <div id="gameList"></div>
  </section>

  <!-- 7. HABIT BUILDING STREAK -->
  <section id="habits" class="panel">
    <h2>🔥 Study Habit Streak Counter</h2>
    <div class="row">
      <input type="text" id="habitInput" placeholder="New school habit (e.g., Review notes 15 mins)...">
      <button id="addHabitBtn" style="background: var(--pink);">+ Add Habit</button>
    </div>
    <div id="habitList"></div>
  </section>

  <!-- 8. BONUS: POMODORO STUDY TIMER & GRADE TRACKER -->
  <section id="focus" class="panel">
    <h2>⏱️ Pomodoro Focus Timer</h2>
    <div class="timer-box">
      <div id="timerMode" style="font-weight:700; color:var(--yellow);">25-Minute Study Session</div>
      <div class="timer-display" id="timerDisplay">25:00</div>
      <div class="row" style="justify-content:center; margin-bottom:0;">
        <button id="startTimerBtn" style="background: var(--green);">▶ Start</button>
        <button id="pauseTimerBtn" style="background: var(--orange);">⏸ Pause</button>
        <button id="resetTimerBtn" style="background: var(--red);">↺ Reset</button>
        <button id="breakModeBtn" style="background: var(--blue);">☕ 5-Min Break</button>
      </div>
    </div>

    <h2>📊 Quick Grade Tracker</h2>
    <div class="row">
      <input type="text" id="gradeName" placeholder="Assignment / Exam name">
      <input type="number" id="gradeScore" placeholder="Score (%)" min="0" max="100" style="width:130px;">
      <button id="addGradeBtn" style="background: var(--mint);">+ Log Grade</button>
    </div>
    <p id="gradeAvg" style="font-weight:700; color:var(--green);">Average: N/A</p>
    <div id="gradeList"></div>
  </section>
</div>

<script>
  const todayStr = new Date().toISOString().split('T')[0];

  let state = JSON.parse(localStorage.getItem('pastelSchoolAgenda')) || {
    lightMode: false,
    selectedDate: todayStr,
    tasks: [
      { id: 1, date: todayStr, text: 'Complete Algebra worksheet', subject: 'Math', done: false },
      { id: 2, date: todayStr, text: 'Read Chapter 3 of History book', subject: 'History', done: false }
    ],
    tests: [
      { id: 1, title: 'Chemistry Periodic Table Quiz', subject: 'Science', date: todayStr }
    ],
    media: [],
    games: [
      { id: 1, name: 'Quizlet Flashcard Review', url: 'https://quizlet.com', done: false }
    ],
    habits: [
      { id: 1, name: 'Pack school bag night before', streak: 4, doneToday: false },
      { id: 2, name: '20 mins daily reading', streak: 6, doneToday: false }
    ],
    grades: []
  };

  let viewMonth = new Date(state.selectedDate + 'T00:00:00');

  function save() {
    try {
      localStorage.setItem('pastelSchoolAgenda', JSON.stringify(state));
    } catch (e) {
      alert('Storage limit reached for large uploaded files. Try smaller files or save links instead.');
    }
  }

  function celebrate(x, y) {
    const colors = ['#ffb3ba', '#ffdfba', '#ffffba', '#baffc9', '#bae1ff', '#e0bbe4'];
    for (let i = 0; i < 24; i++) {
      const dot = document.createElement('div');
      dot.className = 'confetti';
      dot.style.left = x + 'px';
      dot.style.top = y + 'px';
      dot.style.backgroundColor = colors[i % colors.length];
      const angle = (Math.PI * 2 * i) / 24;
      const dist = 40 + Math.random() * 70;
      dot.style.setProperty('--dx', Math.cos(angle) * dist + 'px');
      dot.style.setProperty('--dy', Math.sin(angle) * dist + 'px');
      document.body.appendChild(dot);
      setTimeout(() => dot.remove(), 900);
    }
  }

  // Theme Toggle
  const themeBtn = document.getElementById('themeToggle');
  function applyTheme() {
    document.body.classList.toggle('light-mode', state.lightMode);
    themeBtn.textContent = state.lightMode ? '🌙 Dark Mode' : '☀️ Light Mode';
  }
  themeBtn.onclick = () => {
    state.lightMode = !state.lightMode;
    applyTheme();
    save();
  };

  // Tabs
  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.onclick = () => {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
      btn.classList.add('active');
      document.getElementById(btn.dataset.tab).classList.add('active');
      if (btn.dataset.tab === 'weekly') renderWeekly();
      if (btn.dataset.tab === 'monthly') renderMonthly();
    };
  });

  // 1. Daily Tasks by Date
  const dateInput = document.getElementById('selectedDate');
  dateInput.value = state.selectedDate;
  dateInput.onchange = () => {
    state.selectedDate = dateInput.value;
    viewMonth = new Date(state.selectedDate + 'T00:00:00');
    save();
    renderDaily();
    renderWeekly();
    renderMonthly();
  };

  document.getElementById('todayBtn').onclick = () => {
    state.selectedDate = todayStr;
    dateInput.value = todayStr;
    viewMonth = new Date(todayStr + 'T00:00:00');
    save();
    renderDaily();
  };

  function renderDaily() {
    const list = document.getElementById('dailyTaskList');
    list.innerHTML = '';
    const filtered = state.tasks.filter(t => t.date === state.selectedDate);
    if (filtered.length === 0) {
      list.innerHTML = '<p style="color:var(--subtext);">No tasks scheduled for this date yet.</p>';
      return;
    }
    filtered.forEach(task => {
      const div = document.createElement('div');
      div.className = 'item-card' + (task.done ? ' done' : '');
      div.innerHTML = `
        <div style="display:flex; align-items:center; gap:12px;">
          <input type="checkbox" ${task.done ? 'checked' : ''} style="width:20px; height:20px; cursor:pointer;">
          <span class="task-text">${task.text}</span>
          <span class="badge badge-${task.subject}">${task.subject}</span>
        </div>
        <button style="background: var(--red); padding: 6px 12px;">✕</button>
      `;
      const cb = div.querySelector('input');
      cb.onchange = () => {
        task.done = cb.checked;
        if (task.done) {
          const r = cb.getBoundingClientRect();
          celebrate(r.left + 10, r.top + 10);
        }
        save();
        renderDaily();
      };
      div.querySelector('button').onclick = () => {
        state.tasks = state.tasks.filter(t => t.id !== task.id);
        save();
        renderDaily();
      };
      list.appendChild(div);
    });
  }

  document.getElementById('addTaskBtn').onclick = () => {
    const input = document.getElementById('taskInput');
    if (!input.value.trim()) return;
    state.tasks.push({
      id: Date.now(),
      date: state.selectedDate,
      text: input.value.trim(),
      subject: document.getElementById('taskSubject').value,
      done: false
    });
    input.value = '';
    save();
    renderDaily();
  };

  // 2. Weekly View
  function renderWeekly() {
    const grid = document.getElementById('weekGrid');
    grid.innerHTML = '';
    const base = new Date(state.selectedDate + 'T00:00:00');
    const dayOfWeek = base.getDay();
    const diffToMon = (dayOfWeek === 0 ? -6 : 1 - dayOfWeek);
    const monday = new Date(base);
    monday.setDate(base.getDate() + diffToMon);

    const colors = ['var(--red)', 'var(--orange)', 'var(--yellow)', 'var(--green)', 'var(--blue)', 'var(--purple)', 'var(--pink)'];
    const dayNames = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'];

    for (let i = 0; i < 7; i++) {
      const d = new Date(monday);
      d.setDate(monday.getDate() + i);
      const dStr = d.toISOString().split('T')[0];

      const dayTasks = state.tasks.filter(t => t.date === dStr);
      const dayTests = state.tests.filter(t => t.date === dStr);

      const box = document.createElement('div');
      box.className = 'day-box';
      box.style.borderTopColor = colors[i];
      let html = `<h4>${dayNames[i]} <span style="font-size:0.82rem; color:var(--subtext);">(${dStr})</span></h4><ul>`;
      dayTests.forEach(test => {
        html += `<li style="color:var(--red); font-weight:700;">📝 TEST: ${test.title}</li>`;
      });
      dayTasks.forEach(task => {
        html += `<li style="${task.done ? 'text-decoration:line-through; opacity:0.6;' : ''}">[${task.subject}] ${task.text}</li>`;
      });
      if (dayTasks.length === 0 && dayTests.length === 0) {
        html += `<li style="color:var(--subtext); list-style:none;">Free day</li>`;
      }
      html += '</ul>';
      box.innerHTML = html;
      grid.appendChild(box);
    }
  }

  // 3. Monthly View
  function renderMonthly() {
    const grid = document.getElementById('monthGrid');
    const title = document.getElementById('monthTitle');
    grid.innerHTML = '';

    const year = viewMonth.getFullYear();
    const month = viewMonth.getMonth();
    title.textContent = viewMonth.toLocaleString('default', { month: 'long', year: 'numeric' });

    ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'].forEach(dn => {
      const el = document.createElement('div');
      el.className = 'cal-day-name';
      el.textContent = dn;
      grid.appendChild(el);
    });

    const firstDay = new Date(year, month, 1).getDay();
    const daysInMonth = new Date(year, month + 1, 0).getDate();

    for (let i = 0; i < firstDay; i++) {
      grid.appendChild(document.createElement('div'));
    }

    for (let day = 1; day <= daysInMonth; day++) {
      const mStr = String(month + 1).padStart(2, '0');
      const dStr = String(day).padStart(2, '0');
      const fullDate = `${year}-${mStr}-${dStr}`;

      const cell = document.createElement('div');
      cell.className = 'cal-cell' + (fullDate === todayStr ? ' today' : '');
      cell.innerHTML = `<strong>${day}</strong>`;

      state.tests.filter(t => t.date === fullDate).forEach(test => {
        cell.innerHTML += `<span class="cal-dot" style="background:var(--red);">📝 ${test.title}</span>`;
      });
      state.tasks.filter(t => t.date === fullDate).forEach(task => {
        cell.innerHTML += `<span class="cal-dot">${task.text}</span>`;
      });

      cell.onclick = () => {
        state.selectedDate = fullDate;
        dateInput.value = fullDate;
        document.querySelector('[data-tab="daily"]').click();
        renderDaily();
      };
      grid.appendChild(cell);
    }
  }

  document.getElementById('prevMonthBtn').onclick = () => {
    viewMonth.setMonth(viewMonth.getMonth() - 1);
    renderMonthly();
  };
  document.getElementById('nextMonthBtn').onclick = () => {
    viewMonth.setMonth(viewMonth.getMonth() + 1);
    renderMonthly();
  };

  // 4. Tests & Exams
  document.getElementById('testDate').value = todayStr;
  function renderTests() {
    const list = document.getElementById('testList');
    list.innerHTML = '';
    const sorted = [...state.tests].sort((a, b) => a.date.localeCompare(b.date));
    sorted.forEach(test => {
      const diff = Math.ceil((new Date(test.date + 'T00:00:00') - new Date(todayStr + 'T00:00:00')) / (1000 * 60 * 60 * 24));
      const countdown = diff === 0 ? 'Today!' : diff > 0 ? `In ${diff} day(s)` : `${Math.abs(diff)} day(s) ago`;

      const div = document.createElement('div');
      div.className = 'item-card';
      div.innerHTML = `
        <div>
          <strong>${test.title}</strong> <span class="badge badge-${test.subject}">${test.subject}</span>
          <div style="color:var(--yellow); font-size:0.9rem; margin-top:4px;">📅 ${test.date} • ⏳ ${countdown}</div>
        </div>
        <button style="background: var(--red); padding: 6px 12px;">✕</button>
      `;
      div.querySelector('button').onclick = () => {
        state.tests = state.tests.filter(t => t.id !== test.id);
        save();
        renderTests();
      };
      list.appendChild(div);
    });
  }

  document.getElementById('addTestBtn').onclick = () => {
    const title = document.getElementById('testTitle');
    const date = document.getElementById('testDate').value;
    if (!title.value.trim() || !date) return;
    state.tests.push({
      id: Date.now(),
      title: title.value.trim(),
      subject: document.getElementById('testSubject').value,
      date: date
    });
    title.value = '';
    save();
    renderTests();
  };

  // 5. Study Vault (Images, Videos, Audio, Docs, Links)
  function renderMedia() {
    const grid = document.getElementById('mediaGrid');
    grid.innerHTML = '';
    state.media.forEach(item => {
      const card = document.createElement('div');
      card.className = 'media-card';
      let preview = '';
      if (item.kind === 'link') {
        preview = `<a href="${item.data}" target="_blank" rel="noopener">🔗 ${item.data}</a>`;
      } else if (item.mime.startsWith('image/')) {
        preview = `<img src="${item.data}" alt="${item.title}">`;
      } else if (item.mime.startsWith('video/')) {
        preview = `<video src="${item.data}" controls></video>`;
      } else if (item.mime.startsWith('audio/')) {
        preview = `<audio src="${item.data}" controls></audio>`;
      } else {
        preview = `<a href="${item.data}" download="${item.fileName}">📄 Download ${item.fileName}</a>`;
      }

      card.innerHTML = `
        <div style="display:flex; justify-content:space-between; align-items:center;">
          <strong>${item.title}</strong>
          <button style="background:var(--red); padding:4px 10px;">✕</button>
        </div>
        ${preview}
      `;
      card.querySelector('button').onclick = () => {
        state.media = state.media.filter(m => m.id !== item.id);
        save();
        renderMedia();
      };
      grid.appendChild(card);
    });
  }

  document.getElementById('uploadFileBtn').onclick = () => {
    const fileInput = document.getElementById('mediaFile');
    const titleInput = document.getElementById('mediaTitle');
    const file = fileInput.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = (e) => {
      state.media.push({
        id: Date.now(),
        kind: 'file',
        title: titleInput.value.trim() || file.name,
        fileName: file.name,
        mime: file.type || 'application/octet-stream',
        data: e.target.result
      });
      titleInput.value = '';
      fileInput.value = '';
      save();
      renderMedia();
    };
    reader.readAsDataURL(file);
  };

  document.getElementById('addLinkBtn').onclick = () => {
    const linkInput = document.getElementById('mediaLink');
    const titleInput = document.getElementById('mediaTitle');
    if (!linkInput.value.trim()) return;
    state.media.push({
      id: Date.now(),
      kind: 'link',
      title: titleInput.value.trim() || 'Study Resource Link',
      data: linkInput.value.trim()
    });
    linkInput.value = '';
    titleInput.value = '';
    save();
    renderMedia();
  };

  // 6. Game Tasks & Links
  function renderGames() {
    const list = document.getElementById('gameList');
    list.innerHTML = '';
    state.games.forEach(game => {
      const div = document.createElement('div');
      div.className = 'item-card' + (game.done ? ' done' : '');
      div.innerHTML = `
        <div style="display:flex; align-items:center; gap:12px; flex-wrap:wrap;">
          <input type="checkbox" ${game.done ? 'checked' : ''} style="width:20px; height:20px; cursor:pointer;">
          <span class="task-text"><strong>${game.name}</strong></span>
          ${game.url ? `<a href="${game.url}" target="_blank" rel="noopener" style="background:var(--blue); color:var(--dark-text); padding:5px 10px; border-radius:8px; text-decoration:none; font-weight:600;">▶ Play / Open Link</a>` : ''}
        </div>
        <button style="background: var(--red); padding: 6px 12px;">✕</button>
      `;
      const cb = div.querySelector('input');
      cb.onchange = () => {
        game.done = cb.checked;
        if (game.done) {
          const r = cb.getBoundingClientRect();
          celebrate(r.left + 10, r.top + 10);
        }
        save();
        renderGames();
      };
      div.querySelector('button').onclick = () => {
        state.games = state.games.filter(g => g.id !== game.id);
        save();
        renderGames();
      };
      list.appendChild(div);
    });
  }

  document.getElementById('addGameBtn').onclick = () => {
    const name = document.getElementById('gameName');
    const url = document.getElementById('gameUrl');
    if (!name.value.trim()) return;
    state.games.push({
      id: Date.now(),
      name: name.value.trim(),
      url: url.value.trim(),
      done: false
    });
    name.value = '';
    url.value = '';
    save();
    renderGames();
  };

  // 7. Habit Streaks
  function renderHabits() {
    const list = document.getElementById('habitList');
    list.innerHTML = '';
    state.habits.forEach(habit => {
      const row = document.createElement('div');
      row.className = 'item-card';
      row.innerHTML = `
        <div>
          <strong>${habit.name}</strong>
          <div style="color: var(--orange); font-size: 0.92rem;">🔥 ${habit.streak} day streak</div>
        </div>
        <div style="display:flex; gap:10px;">
          <button class="checkin-btn" style="background: ${habit.doneToday ? 'var(--green)' : 'var(--blue)'};">
            ${habit.doneToday ? '✓ Done Today' : 'Check In'}
          </button>
          <button class="del-btn" style="background: var(--red); padding: 8px 12px;">✕</button>
        </div>
      `;
      row.querySelector('.checkin-btn').onclick = (e) => {
        if (!habit.doneToday) {
          habit.doneToday = true;
          habit.streak += 1;
          celebrate(e.clientX, e.clientY);
        } else {
          habit.doneToday = false;
          habit.streak = Math.max(0, habit.streak - 1);
        }
        save();
        renderHabits();
      };
      row.querySelector('.del-btn').onclick = () => {
        state.habits = state.habits.filter(h => h.id !== habit.id);
        save();
        renderHabits();
      };
      list.appendChild(row);
    });
  }

  document.getElementById('addHabitBtn').onclick = () => {
    const input = document.getElementById('habitInput');
    if (!input.value.trim()) return;
    state.habits.push({ id: Date.now(), name: input.value.trim(), streak: 0, doneToday: false });
    input.value = '';
    save();
    renderHabits();
  };

  // 8. Bonus: Pomodoro Timer & Grade Tracker
  let timerSeconds = 25 * 60;
  let timerInterval = null;

  function updateTimerDisplay() {
    const mins = String(Math.floor(timerSeconds / 60)).padStart(2, '0');
    const secs = String(timerSeconds % 60).padStart(2, '0');
    document.getElementById('timerDisplay').textContent = `${mins}:${secs}`;
  }

  document.getElementById('startTimerBtn').onclick = () => {
    if (timerInterval) return;
    timerInterval = setInterval(() => {
      if (timerSeconds > 0) {
        timerSeconds--;
        updateTimerDisplay();
      } else {
        clearInterval(timerInterval);
        timerInterval = null;
        celebrate(window.innerWidth / 2, window.innerHeight / 2);
        alert('Time is up!');
      }
    }, 1000);
  };

  document.getElementById('pauseTimerBtn').onclick = () => {
    clearInterval(timerInterval);
    timerInterval = null;
  };

  document.getElementById('resetTimerBtn').onclick = () => {
    clearInterval(timerInterval);
    timerInterval = null;
    timerSeconds = 25 * 60;
    document.getElementById('timerMode').textContent = '25-Minute Study Session';
    updateTimerDisplay();
  };

  document.getElementById('breakModeBtn').onclick = () => {
    clearInterval(timerInterval);
    timerInterval = null;
    timerSeconds = 5 * 60;
    document.getElementById('timerMode').textContent = '5-Minute Break';
    updateTimerDisplay();
  };

  function renderGrades() {
    const list = document.getElementById('gradeList');
    const avgEl = document.getElementById('gradeAvg');
    list.innerHTML = '';
    if (state.grades.length === 0) {
      avgEl.textContent = 'Average: N/A';
      return;
    }
    const sum = state.grades.reduce((acc, g) => acc + Number(g.score), 0);
    avgEl.textContent = `Average: ${(sum / state.grades.length).toFixed(1)}%`;

    state.grades.forEach(g => {
      const div = document.createElement('div');
      div.className = 'item-card';
      div.innerHTML = `
        <span><strong>${g.name}</strong> — <span style="color:var(--mint); font-weight:700;">${g.score}%</span></span>
        <button style="background: var(--red); padding: 6px 12px;">✕</button>
      `;
      div.querySelector('button').onclick = () => {
        state.grades = state.grades.filter(item => item.id !== g.id);
        save();
        renderGrades();
      };
      list.appendChild(div);
    });
  }

  document.getElementById('addGradeBtn').onclick = () => {
    const name = document.getElementById('gradeName');
    const score = document.getElementById('gradeScore');
    if (!name.value.trim() || score.value === '') return;
    state.grades.push({ id: Date.now(), name: name.value.trim(), score: Number(score.value) });
    name.value = '';
    score.value = '';
    save();
    renderGrades();
  };

  // Init
  applyTheme();
  renderDaily();
  renderWeekly();
  renderMonthly();
  renderTests();
  renderMedia();
  renderGames();
  renderHabits();
  renderGrades();
</script>
</body>
</html>
