```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Расписание уроков</title>
  <style>
    /* ==========================================================================
       1. ДИЗАЙН-ТОКЕНЫ И ТЕМЫ (Apple / Linear / Notion Aesthetic)
       ========================================================================== */
    :root {
      --bg-page: #f5f5f7;
      --bg-card: #ffffff;
      --bg-subtle: #f2f2f5;
      --bg-hover: #ebebef;
      --bg-accent-soft: rgba(37, 99, 235, 0.08);
      --bg-break-soft: rgba(245, 158, 11, 0.1);
      --bg-success-soft: rgba(16, 185, 129, 0.1);

      --text-primary: #111827;
      --text-secondary: #6b7280;
      --text-tertiary: #9ca3af;
      --text-accent: #2563eb;
      --text-break: #d97706;
      --text-success: #059669;

      --border-color: rgba(0, 0, 0, 0.07);
      --border-strong: rgba(0, 0, 0, 0.12);
      --accent-primary: #2563eb;
      --accent-break: #f59e0b;
      --accent-success: #10b981;

      --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.04);
      --shadow-md: 0 8px 24px -4px rgba(0, 0, 0, 0.06), 0 2px 6px -1px rgba(0, 0, 0, 0.03);
      --radius-xl: 20px;
      --radius-lg: 14px;
      --radius-md: 10px;
      --radius-sm: 7px;

      --font-sans: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
      --transition: 0.2s cubic-bezier(0.2, 0.8, 0.2, 1);
    }

    [data-theme="dark"] {
      --bg-page: #0c0d10;
      --bg-card: #15171c;
      --bg-subtle: #1e2028;
      --bg-hover: #262933;
      --bg-accent-soft: rgba(59, 130, 246, 0.14);
      --bg-break-soft: rgba(251, 191, 36, 0.12);
      --bg-success-soft: rgba(52, 211, 153, 0.12);

      --text-primary: #f3f4f6;
      --text-secondary: #9ca3af;
      --text-tertiary: #6b7280;
      --text-accent: #60a5fa;
      --text-break: #fbbf24;
      --text-success: #34d399;

      --border-color: rgba(255, 255, 255, 0.08);
      --border-strong: rgba(255, 255, 255, 0.14);
      --accent-primary: #3b82f6;
      --accent-break: #fbbf24;
      --accent-success: #34d399;

      --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
      --shadow-md: 0 12px 32px -4px rgba(0, 0, 0, 0.45);
    }

    /* ==========================================================================
       2. БАЗОВЫЕ СТИЛИ И СЕТКА
       ========================================================================== */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-page);
      color: var(--text-primary);
      line-height: 1.45;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      padding: 24px 16px 48px;
      transition: background-color var(--transition), color var(--transition);
    }

    .app-container {
      width: 100%;
      max-width: 560px;
      transition: max-width 0.3s cubic-bezier(0.2, 0.8, 0.2, 1);
    }

    .app-container.week-mode {
      max-width: 1240px;
    }

    /* ==========================================================================
       3. ВЕРХНЯЯ ПАНЕЛЬ И ЖИВОЙ СТАТУС
       ========================================================================== */
    .widget-shell {
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow-md);
      overflow: hidden;
      transition: background-color var(--transition), border-color var(--transition);
    }

    .header {
      padding: 20px 22px 16px;
      border-bottom: 1px solid var(--border-color);
    }

    .header-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 14px;
    }

    .date-block h1 {
      font-size: 1.25rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .date-subtitle {
      font-size: 0.83rem;
      color: var(--text-secondary);
      margin-top: 2px;
      text-transform: capitalize;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-shrink: 0;
    }

    .clock-pill {
      font-family: var(--font-mono);
      font-size: 0.88rem;
      font-weight: 600;
      padding: 6px 11px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      color: var(--text-primary);
      letter-spacing: -0.02em;
    }

    .icon-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      height: 34px;
      padding: 0 11px;
      background: var(--bg-subtle);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-md);
      color: var(--text-primary);
      font-family: inherit;
      font-size: 0.8rem;
      font-weight: 500;
      cursor: pointer;
      transition: all var(--transition);
    }

    .icon-btn:hover {
      background: var(--bg-hover);
      border-color: var(--border-strong);
    }

    .icon-btn:active {
      transform: scale(0.97);
    }

    .icon-btn.icon-only {
      width: 34px;
      padding: 0;
    }

    .icon-btn svg {
      width: 16px;
      height: 16px;
      flex-shrink: 0;
    }

    /* Умный статус-виджет */
    .status-banner {
      display: flex;
      flex-direction: column;
      gap: 8px;
      padding: 12px 14px;
      border-radius: var(--radius-lg);
      background: var(--bg-subtle);
      border: 1px solid var(--border-color);
      transition: all var(--transition);
    }

    .status-banner.is-lesson {
      background: var(--bg-accent-soft);
      border-color: rgba(59, 130, 246, 0.25);
    }

    .status-banner.is-break {
      background: var(--bg-break-soft);
      border-color: rgba(245, 158, 11, 0.25);
    }

    .status-banner.is-done {
      background: var(--bg-success-soft);
      border-color: rgba(16, 185, 129, 0.22);
    }

    .status-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.85rem;
      font-weight: 500;
    }

    .status-left {
      display: flex;
      align-items: center;
      gap: 8px;
      min-width: 0;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--text-tertiary);
      flex-shrink: 0;
    }

    .is-lesson .status-dot {
      background: var(--accent-primary);
      box-shadow: 0 0 0 3px var(--bg-accent-soft);
      animation: pulse 2s infinite;
    }

    .is-break .status-dot {
      background: var(--accent-break);
      box-shadow: 0 0 0 3px var(--bg-break-soft);
      animation: pulse 2s infinite;
    }

    .is-done .status-dot {
      background: var(--accent-success);
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.6; transform: scale(1.18); }
    }

    .status-text {
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .status-meta {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      color: var(--text-secondary);
      flex-shrink: 0;
    }

    .is-lesson .status-meta { color: var(--text-accent); font-weight: 600; }
    .is-break .status-meta { color: var(--text-break); font-weight: 600; }

    .status-progress-track {
      width: 100%;
      height: 4px;
      background: rgba(128, 128, 128, 0.16);
      border-radius: 99px;
      overflow: hidden;
    }

    .status-progress-fill {
      height: 100%;
      width: 0%;
      border-radius: 99px;
      background: var(--accent-primary);
      transition: width 0.5s linear;
    }

    .is-break .status-progress-fill {
      background: var(--accent-break);
    }

    /* ==========================================================================
       4. ПАНЕЛЬ НАВИГАЦИИ ПО ДНЯМ НЕДЕЛИ
       ========================================================================== */
    .toolbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 12px 22px;
      border-bottom: 1px solid var(--border-color);
      background: var(--bg-card);
      flex-wrap: wrap;
    }

    .day-tabs {
      display: inline-flex;
      background: var(--bg-subtle);
      padding: 3px;
      border-radius: var(--radius-md);
      border: 1px solid var(--border-color);
      gap: 2px;
    }

    .day-tab {
      position: relative;
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-family: inherit;
      font-size: 0.84rem;
      font-weight: 600;
      padding: 6px 13px;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: all var(--transition);
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .day-tab:hover {
      color: var(--text-primary);
    }

    .day-tab.active {
      background: var(--bg-card);
      color: var(--text-primary);
      box-shadow: var(--shadow-sm);
    }

    .day-tab .today-indicator {
      width: 5px;
      height: 5px;
      border-radius: 50%;
      background: var(--accent-primary);
    }

    .toolbar-right {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-left: auto;
    }

    /* ==========================================================================
       5. СПИСОК УРОКОВ (ДНЕВНОЙ И НЕДЕЛЬНЫЙ ВИД)
       ========================================================================== */
    .content-area {
      padding: 18px 22px 22px;
    }

    .week-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
    }

    .app-container.week-mode .week-grid {
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      align-items: start;
    }

    .day-column {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .app-container.week-mode .day-column {
      background: var(--bg-subtle);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-lg);
      padding: 12px;
    }

    .app-container.week-mode .day-column.is-today-col {
      border-color: rgba(59, 130, 246, 0.35);
      background: var(--bg-card);
      box-shadow: var(--shadow-sm);
    }

    .day-column-header {
      display: none;
      align-items: center;
      justify-content: space-between;
      padding: 2px 4px 8px;
      border-bottom: 1px solid var(--border-color);
      margin-bottom: 2px;
    }

    .app-container.week-mode .day-column-header {
      display: flex;
    }

    .day-column-title {
      font-size: 0.92rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .today-badge {
      font-size: 0.68rem;
      font-weight: 600;
      padding: 2px 6px;
      border-radius: 99px;
      background: var(--bg-accent-soft);
      color: var(--text-accent);
    }

    /* Карточка урока */
    .lesson-card {
      position: relative;
      display: flex;
      align-items: stretch;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 14px;
      background: var(--bg-card);
      border: 1px solid var(--border-color);
      border-radius: var(--radius-lg);
      transition: all var(--transition);
      overflow: hidden;
    }

    .app-container:not(.week-mode) .lesson-card:hover {
      border-color: var(--border-strong);
      transform: translateY(-1px);
      box-shadow: var(--shadow-sm);
    }

    .lesson-card.is-past {
      opacity: 0.56;
    }

    .lesson-card.is-current {
      border-color: var(--accent-primary);
      background: var(--bg-accent-soft);
      opacity: 1;
    }

    .lesson-card.is-empty {
      background: transparent;
      border-style: dashed;
      opacity: 0.65;
    }

    .lesson-left {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      min-width: 0;
      flex: 1;
    }

    .lesson-num {
      width: 26px;
      height: 26px;
      border-radius: var(--radius-sm);
      background: var(--bg-subtle);
      border: 1px solid var(--border-color);
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
      margin-top: 1px;
    }

    .lesson-card.is-current .lesson-num {
      background: var(--accent-primary);
      color: #ffffff;
      border-color: var(--accent-primary);
    }

    .lesson-info {
      min-width: 0;
      flex: 1;
    }

    .lesson-subject {
      font-size: 0.94rem;
      font-weight: 600;
      color: var(--text-primary);
      line-height: 1.32;
      word-break: break-word;
    }

    .app-container.week-mode .lesson-subject {
      font-size: 0.85rem;
    }

    .lesson-card.is-empty .lesson-subject {
      color: var(--text-secondary);
      font-weight: 500;
      font-style: italic;
    }

    .lesson-time-row {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 4px;
      font-size: 0.77rem;
      color: var(--text-secondary);
      font-family: var(--font-mono);
    }

    .break-tag {
      font-family: var(--font-sans);
      font-size: 0.72rem;
      color: var(--text-tertiary);
    }

    .lesson-right {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      justify-content: space-between;
      flex-shrink: 0;
      gap: 6px;
    }

    .room-badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 4px 9px;
      border-radius: var(--radius-sm);
      background: var(--bg-subtle);
      border: 1px solid var(--border-color);
      font-size: 0.76rem;
      font-weight: 600;
      color: var(--text-primary);
      white-space: nowrap;
    }

    .lesson-card.is-current .room-badge {
      background: var(--bg-card);
      border-color: rgba(59, 130, 246, 0.3);
      color: var(--text-accent);
    }

    .live-pill {
      font-size: 0.68rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-accent);
    }

    /* Прогресс-бар внутри активной карточки урока */
    .card-progress {
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: rgba(59, 130, 246, 0.15);
    }

    .card-progress-bar {
      height: 100%;
      background: var(--accent-primary);
      transition: width 0.5s linear;
    }

    /* Индикатор активной перемены между карточками */
    .break-divider {
      display: flex;
      align-items: center;
      gap: 10px;
      padding: 6px 12px;
      border-radius: var(--radius-md);
      background: var(--bg-break-soft);
      border: 1px solid rgba(245, 158, 11, 0.25);
      color: var(--text-break);
      font-size: 0.78rem;
      font-weight: 600;
    }

    .break-divider-bar {
      flex: 1;
      height: 4px;
      background: rgba(245, 158, 11, 0.2);
      border-radius: 99px;
      overflow: hidden;
    }

    .break-divider-fill {
      height: 100%;
      background: var(--accent-break);
      transition: width 0.5s linear;
    }

    /* ==========================================================================
       6. НИЖНЯЯ ПАНЕЛЬ (ПОДВАЛ ВИДЖЕТА)
       ========================================================================== */
    .footer {
      padding: 12px 22px;
      border-top: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.77rem;
      color: var(--text-secondary);
      flex-wrap: wrap;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--text-primary);
      color: var(--bg-card);
      padding: 9px 16px;
      border-radius: 99px;
      font-size: 0.82rem;
      font-weight: 500;
      box-shadow: var(--shadow-md);
      opacity: 0;
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 100;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    /* ==========================================================================
       7. МОБИЛЬНАЯ АДАПТАЦИЯ
       ========================================================================== */
    @media (max-width: 520px) {
      body {
        padding: 12px 10px 32px;
      }

      .header, .toolbar, .content-area, .footer {
        padding-left: 14px;
        padding-right: 14px;
      }

      .header-top {
        flex-wrap: wrap;
      }

      .day-tabs {
        width: 100%;
        justify-content: space-between;
      }

      .day-tab {
        flex: 1;
        justify-content: center;
        padding: 7px 6px;
      }

      .toolbar-right {
        width: 100%;
        justify-content: space-between;
      }

      .toolbar-right .icon-btn {
        flex: 1;
      }

      .lesson-card {
        padding: 11px 12px;
        gap: 8px;
      }

      .room-badge {
        padding: 3px 7px;
        font-size: 0.73rem;
      }
    }
  </style>
</head>
<body>
  <main class="app-container" id="appContainer">
    <section class="widget-shell" aria-label="Школьное расписание">
      <!-- Верхняя панель -->
      <header class="header">
        <div class="header-top">
          <div class="date-block">
            <h1 id="headerDayTitle">Расписание</h1>
            <div class="date-subtitle" id="headerFullDate">Загрузка даты...</div>
          </div>

          <div class="header-actions">
            <div class="clock-pill" id="liveClock" title="Текущее время">00:00:00</div>
            <button class="icon-btn icon-only" id="themeToggleBtn" type="button" title="Переключить тему" aria-label="Переключить тему">
              <!-- Иконка подставляется через JS -->
            </button>
          </div>
        </div>

        <!-- Умный статус-виджет -->
        <div class="status-banner" id="statusBanner">
          <div class="status-row">
            <div class="status-left">
              <span class="status-dot"></span>
              <span class="status-text" id="statusText">Определение статуса...</span>
            </div>
            <span class="status-meta" id="statusMeta"></span>
          </div>
          <div class="status-progress-track" id="statusProgressTrack" style="display: none;">
            <div class="status-progress-fill" id="statusProgressFill"></div>
          </div>
        </div>
      </header>

      <!-- Навигация по дням и режимы -->
      <nav class="toolbar" aria-label="Выбор дня недели">
        <div class="day-tabs" id="dayTabs" role="tablist"></div>

        <div class="toolbar-right">
          <button class="icon-btn" id="viewModeBtn" type="button">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="3" y="3" width="7" height="7" rx="1"></rect>
              <rect x="14" y="3" width="7" height="7" rx="1"></rect>
              <rect x="14" y="14" width="7" height="7" rx="1"></rect>
              <rect x="3" y="14" width="7" height="7" rx="1"></rect>
            </svg>
            <span id="viewModeLabel">Вся неделя</span>
          </button>

          <button class="icon-btn" id="downloadBtn" type="button" title="Скачать автономный файл index.html">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
              <polyline points="7
