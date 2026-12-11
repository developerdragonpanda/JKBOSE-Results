<?php
declare(strict_types=1);

/* JKBOSE Class 10th Results - live records from the published JSON source. */
$jsonUrl = 'https://developerdragonpanda.github.io/JKBOSE-Results/converted.json';
$cacheFile = __DIR__ . '/.jkbose-results-cache.json';
$cacheTtl = 300; // Refresh cached source every 5 minutes.
$rawJson = false;
$dataError = '';

if (is_file($cacheFile) && (time() - (int) @filemtime($cacheFile) < $cacheTtl)) {
    $cached = @file_get_contents($cacheFile);
    if ($cached !== false && $cached !== '') {
        $rawJson = $cached;
    }
}

if ($rawJson === false) {
    $context = stream_context_create([
        'http' => [
            'method' => 'GET',
            'timeout' => 18,
            'ignore_errors' => true,
            'header' => "User-Agent: JKBOSE-Results-PHP/1.0\r\nAccept: application/json\r\n",
        ],
        'https' => [
            'method' => 'GET',
            'timeout' => 18,
            'ignore_errors' => true,
            'header' => "User-Agent: JKBOSE-Results-PHP/1.0\r\nAccept: application/json\r\n",
        ],
    ]);

    $download = @file_get_contents($jsonUrl, false, $context);

    // cURL fallback for hosts where allow_url_fopen is disabled.
    if (($download === false || $download === '') && function_exists('curl_init')) {
        $ch = curl_init($jsonUrl);
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_FOLLOWLOCATION => true,
            CURLOPT_CONNECTTIMEOUT => 10,
            CURLOPT_TIMEOUT => 20,
            CURLOPT_USERAGENT => 'JKBOSE-Results-PHP/1.0',
            CURLOPT_HTTPHEADER => ['Accept: application/json'],
            CURLOPT_SSL_VERIFYPEER => true,
            CURLOPT_SSL_VERIFYHOST => 2,
        ]);
        $download = curl_exec($ch);
        $httpCode = (int) curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_close($ch);
        if ($download === false || $httpCode < 200 || $httpCode >= 300) {
            $download = false;
        }
    }

    if ($download !== false && $download !== '') {
        $rawJson = $download;
        // Cache only valid JSON so a temporary source failure cannot poison the cache.
        json_decode($rawJson, true);
        if (json_last_error() === JSON_ERROR_NONE) {
            @file_put_contents($cacheFile, $rawJson, LOCK_EX);
        } else {
            $rawJson = false;
        }
    }
}

$students = [];
if ($rawJson !== false) {
    $pages = json_decode($rawJson, true);
    if (is_array($pages)) {
        /*
         * The published converted.json is an OCR export: each page has
         * {"page": number, "text": "..."}, rather than a ready-made
         * student array. Extract each roll/name/result triplet from page text.
         */
        foreach ($pages as $page) {
            if (!is_array($page) || !isset($page['text']) || !is_string($page['text'])) {
                continue;
            }

            $pageText = preg_replace('/\s+/u', ' ', $page['text']);
            if (!is_string($pageText) || $pageText === '') {
                continue;
            }

            $pattern = '/\b(\d{9})\s+(.+?)\s+(Q-[A-Z]\d\/\d+|NQ\/(?:\s+[A-Z]{2})*|Exam\s+Cancl\.)\s*(?=\d{9}\b|\d+\s+\(Q-Qualified|$)/iu';
            if (preg_match_all($pattern, $pageText, $matches, PREG_SET_ORDER)) {
                foreach ($matches as $match) {
                    $roll = trim($match[1]);
                    $name = trim(preg_replace('/\s+/u', ' ', $match[2]));
                    $result = strtoupper(trim(preg_replace('/\s+/u', ' ', $match[3])));
                    $name = preg_replace('/\s+/', ' ', $name);

                    // Basic validation avoids accidentally treating page metadata as a student.
                    if (!preg_match('/^\d{9}$/', $roll) || $name === '' || !preg_match('/^[\p{L}][\p{L} .\'-]*$/u', $name)) {
                        continue;
                    }

                    $students[$roll] = [$roll, $name, $result];
                }
            }
        }
    }
}

// If the live request fails, use a still-valid cached copy if one exists.
if (!$students && is_file($cacheFile)) {
    $cached = @file_get_contents($cacheFile);
    if ($cached !== false && $cached !== '') {
        $pages = json_decode($cached, true);
        if (is_array($pages)) {
            foreach ($pages as $page) {
                if (!is_array($page) || !isset($page['text']) || !is_string($page['text'])) continue;
                $pageText = preg_replace('/\s+/u', ' ', $page['text']);
                $pattern = '/\b(\d{9})\s+(.+?)\s+(Q-[A-Z]\d\/\d+|NQ\/(?:\s+[A-Z]{2})*|Exam\s+Cancl\.)\s*(?=\d{9}\b|\d+\s+\(Q-Qualified|$)/iu';
                if (preg_match_all($pattern, $pageText, $matches, PREG_SET_ORDER)) {
                    foreach ($matches as $match) {
                        $roll = trim($match[1]);
                        $name = trim(preg_replace('/\s+/u', ' ', $match[2]));
                        $result = strtoupper(trim(preg_replace('/\s+/u', ' ', $match[3])));
                        if (preg_match('/^\d{9}$/', $roll) && $name !== '' && preg_match('/^[\p{L}][\p{L} .\'-]*$/u', $name)) {
                            $students[$roll] = [$roll, $name, $result];
                        }
                    }
                }
            }
        }
    }
}

$students = array_values($students);
if (!$students) {
    $dataError = 'Unable to load student records at the moment. Please try again later.';
}
$studentsJson = json_encode($students, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_HEX_TAG | JSON_HEX_AMP | JSON_HEX_APOS | JSON_HEX_QUOT);
if ($studentsJson === false) {
    $studentsJson = '[]';
    $dataError = 'Student records could not be prepared. Please try again later.';
}
?>
<style>
  .main {
    max-width: 420px;
    margin: 20px auto;
    background: #fff;
    padding: 15px 18px;
    border-radius: 8px;
    box-shadow: 0 0 8px rgba(0,0,0,.1);
    font-family: Arial, sans-serif;
    font-size: 13px;
    box-sizing: border-box;
  }

  .main * { box-sizing: border-box; }

  .main table {
    width: 100%;
    border-collapse: collapse;
  }

  .main td {
    padding: 6px;
    vertical-align: middle;
  }

  .text-center { text-align: center; }
  .text-right { text-align: right; }

  .form-control {
    width: 100%;
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 5px;
    font-size: 13px;
    font-family: Arial, sans-serif;
    outline: none;
  }

  .form-control:focus {
    border-color: #0056b3;
    box-shadow: 0 0 3px rgba(0,86,179,.2);
  }

  .form-control:disabled {
    background: #eee;
    color: #777;
    cursor: not-allowed;
  }

  .btn {
    padding: 7px 14px;
    font-size: 13px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-family: Arial, sans-serif;
  }

  .btn-primary {
    background: #0056b3;
    color: #fff;
  }

  .btn-primary:hover { background: #003d82; }

  .btn:disabled {
    opacity: .7;
    cursor: not-allowed;
  }

  .or-text {
    text-align: center;
    font-weight: bold;
    color: #555;
    padding: 3px !important;
  }

  #errorMsg {
    color: maroon;
    margin-top: 8px;
    font-size: 12px;
    text-align: center;
  }

  /* CAPTCHA */
  .captcha-section { margin-top: 10px; }

  .captcha-label {
    font-size: 12px;
    margin-bottom: 6px;
    display: block;
  }

  .captcha-row {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  #captchaCanvas {
    display: block;
    width: 200px;
    max-width: calc(100% - 38px);
    height: 43px;
    border: 1px solid #aaa;
    border-radius: 5px;
    background: #f3f3f3;
  }

  .captcha-refresh {
    width: 30px;
    height: 30px;
    border: none;
    background: transparent;
    cursor: pointer;
    padding: 5px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .captcha-refresh svg {
    width: 21px;
    height: 21px;
    fill: #0056b3;
  }

  .captcha-refresh:hover svg {
    transform: rotate(90deg);
    transition: transform .25s ease;
  }

  #captchaInput { margin-top: 7px; }

  /* LOADING - SPINNER ONLY */
  #loadingScreen {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(255,255,255,.94);
    z-index: 999999;
    align-items: center;
    justify-content: center;
  }

  .loading-spinner {
    width: 46px;
    height: 46px;
    border: 4px solid #dce7f5;
    border-top: 4px solid #0056b3;
    border-radius: 50%;
    animation: jkboseSpin .8s linear infinite;
  }

  @keyframes jkboseSpin {
    to { transform: rotate(360deg); }
  }

  /* NAME SEARCH RESULTS */
  #nameResultsView { display: none; }

  .student-list-head {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    gap: 10px;
    align-items: center;
    margin-top: 15px;
    padding: 8px 11px;
    border: 1px solid #d7e0ec;
    border-radius: 5px 5px 0 0;
    background: #f5f7fa;
    color: #333;
    font-size: 11px;
    font-weight: bold;
  }

  .student-list-head span:last-child {
    text-align: right;
  }

  .student-list {
    margin-top: 0;
  }

  .student-item {
    display: grid;
    grid-template-columns: minmax(0, 1fr) auto;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 11px;
    margin-bottom: 0;
    border: 1px solid #ddd;
    border-top: 0;
    cursor: pointer;
    background: #fff;
    font-size: 13px;
  }

  .student-item:last-child {
    border-radius: 0 0 5px 5px;
  }

  .student-item:hover {
    background: #f2f7ff;
    border-color: #0056b3;
  }

  .student-item strong {
    color: #222;
    overflow-wrap: anywhere;
    min-width: 0;
  }

  .student-roll {
    color: #0056b3;
    white-space: nowrap;
    font-weight: bold;
  }

  .no-result {
    text-align: center;
    padding: 15px;
    color: #a00000;
  }

  /* COMMON EXAMINATION HEADER */
  .exam-header {
    text-align: center;
    padding-bottom: 12px;
    margin-bottom: 12px;
  }

  .exam-header img {
    width: 75px;
    height: auto;
    object-fit: contain;
  }

  .exam-header .jkbose-name {
    color: #ad0303;
    font-size: 20px;
    font-weight: bold;
    margin: 7px 0;
  }

  .exam-header .exam-name {
    font-size: 13px;
    font-weight: bold;
    margin: 5px 0;
  }

  .exam-header .class-name {
    display: inline-block;
    color: #ad0303;
    font-size: 17px;
    font-weight: bold;
    padding: 5px 12px;
    border: 1px solid #ead0d0;
    border-radius: 4px;
    margin: 5px 0;
  }

  .exam-header .session-name {
    font-size: 12px;
    margin: 4px 0;
  }

  .list-header {
    border-bottom: 2px solid #0056b3;
  }

  /* RESULT CARD */
  #resultView { display: none; }

  .marks-card {
    border: 1px solid #bbb;
    background: #fff;
    padding: 12px;
    margin-top: 8px;
  }

  .marks-header {
    text-align: center;
    border-bottom: 2px solid #0056b3;
    padding-bottom: 12px;
    margin-bottom: 12px;
  }

  .marks-header img {
    width: 75px;
    height: auto;
    object-fit: contain;
  }

  .marks-header .jkbose-name {
    color: #ad0303;
    font-size: 20px;
    font-weight: bold;
    margin: 7px 0;
  }

  .marks-header .exam-name {
    font-size: 13px;
    font-weight: bold;
    margin: 5px 0;
  }

  .marks-header .class-name {
    display: inline-block;
    color: #ad0303;
    font-size: 17px;
    font-weight: bold;
    padding: 5px 12px;
    border: 1px solid #ead0d0;
    border-radius: 4px;
    margin: 5px 0;
  }

  .marks-header .session-name {
    font-size: 12px;
    margin: 4px 0;
  }

  .student-details {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 12px;
  }

  .student-details td {
    padding: 9px 6px;
    border: 1px solid #ddd;
    font-size: 12px;
    overflow-wrap: anywhere;
  }

  .student-details td:first-child {
    width: 42%;
    font-weight: bold;
    background: #f5f7fa;
  }

   .student-details .result-value {
     font-weight: bold;
     color: #16803c;
   }

   .student-details .result-value.result-fail {
     color: #ad0303;
   }

  .result-box {
    border: 1px solid #ddd;
    padding: 13px;
    text-align: center;
    background: #f8faff;
    border-radius: 5px;
    margin-top: 12px;
  }

  .result-code {
    display: inline-block;
    font-size: 19px;
    font-weight: bold;
    color: #0056b3;
    padding: 8px 14px;
    border: 1px solid #cbdcf1;
    border-radius: 5px;
    background: #fff;
    overflow-wrap: anywhere;
  }

  .result-status {
    font-size: 17px;
    font-weight: bold;
    margin-top: 10px;
  }

  .status-pass { color: #16803c; }
  .status-fail { color: #ad0303; }

  .score-section {
    text-align: center;
    margin-top: 14px;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 5px;
    background: #fff;
  }

  .score-number {
    font-size: 20px;
    font-weight: bold;
    color: #0056b3;
  }

  .disclaimer {
    margin-top: 18px;
    padding-top: 12px;
    border-top: 1px solid #ddd;
    font-size: 11px;
    line-height: 1.6;
    color: #222;
    text-align: justify;
  }

  .disclaimer-title {
    color: #ad0303;
    font-weight: bold;
    font-size: 12px;
  }

  .generated-note {
    color: #ad0303;
    font-weight: bold;
    text-align: center;
    font-size: 11px;
    line-height: 1.5;
    margin-top: 12px;
  }

  .back-btn {
    display: block;
    margin: 15px auto 2px;
    min-width: 100px;
  }

  @media print {
    body { zoom: 1; }

    .main { box-shadow: none; }

    #searchView,
    #nameResultsView,
    #backBtn,
    #loadingScreen {
      display: none !important;
    }

    #resultView { display: block !important; }
  }
</style>

<div class="main">

  <!-- SEARCH FORM -->
  <div id="searchView">
    <table>
      <tbody>
        <tr>
          <td colspan="2" class="text-center">
            <img src="https://spirostudy.unaux.com/wp-content/uploads/2026/12/JKBOSE-PRESULTS-ICON-SPLASH.png" width="100" alt="JKBOSE Banner">

            <h4 style="color:#ad0303;">
              <b>CLASS 10TH<br>Session Annual Regular Oct-Nov 2026</b>
            </h4>
          </td>
        </tr>

        <tr>
          <td class="text-right">Enter Roll No</td>
          <td>
            <input type="text" maxlength="10" id="txtrollno" class="form-control" placeholder="Roll Number" autocomplete="off">
          </td>
        </tr>

        <tr>
          <td colspan="2" class="or-text">OR</td>
        </tr>

        <tr>
          <td class="text-right">Enter Name</td>
          <td>
            <input type="text" maxlength="60" id="txtname" class="form-control" placeholder="Student Name" autocomplete="off">
          </td>
        </tr>

        <tr>
          <td></td>
          <td>
            <div class="captcha-section">
              <label class="captcha-label" for="captchaInput">
                Enter Characters As Shown In Image
              </label>

              <div class="captcha-row">
                <canvas id="captchaCanvas" width="200" height="43"></canvas>

                <button type="button" id="reloadCaptcha" class="captcha-refresh" aria-label="Refresh CAPTCHA">
                  <svg viewBox="0 0 24 24">
                    <path d="M17.65 6.35A7.95 7.95 0 0 0 12 4a8 8 0 1 0 7.93 9h-2.02A6 6 0 1 1 12 6c1.66 0 3.14.69 4.22 1.78L13 11h7V4l-2.35 2.35z"></path>
                  </svg>
                </button>
              </div>

              <input type="text" id="captchaInput" maxlength="6" class="form-control" placeholder="Enter Captcha" autocomplete="off">
            </div>
          </td>
        </tr>

        <tr>
          <td></td>
          <td class="text-center">
            <button type="button" id="submitBtn" class="btn btn-primary">
              Submit
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <div id="errorMsg"></div>
  </div>

  <!-- NAME SEARCH RESULTS SCREEN -->
  <div id="nameResultsView">

    <div class="exam-header list-header">
      <img src="https://spirostudy.unaux.com/wp-content/uploads/2026/12/JKBOSE-PRESULTS-ICON-SPLASH.png" alt="JKBOSE Banner">

      <div class="exam-name">SECONDARY SCHOOL EXAMINATION</div>
      <div class="class-name">CLASS 10TH</div>
      <div class="session-name">Session Annual Regular Oct-Nov 2026</div>
    </div>

    <div class="student-list-head" aria-hidden="true">
      <span>Student Name</span>
      <span>Roll Number</span>
    </div>
    <div id="studentList" class="student-list"></div>

    <button type="button" id="listBackBtn" class="btn btn-primary back-btn">
      Back
    </button>
  </div>

  <!-- RESULT CARD -->
  <div id="resultView">
    <div class="marks-card">

      <div class="marks-header">
        <img src="https://spirostudy.unaux.com/wp-content/uploads/2026/12/JKBOSE-PRESULTS-ICON-SPLASH.png" alt="JKBOSE Banner">

        <div class="jkbose-name">JKBOSE</div>
        <div class="exam-name">SECONDARY SCHOOL EXAMINATION</div>
        <div class="class-name">CLASS 10TH</div>
        <div class="session-name">Session Annual Regular Oct-Nov 2026</div>
      </div>

      <table class="student-details">
        <tbody>
          <tr>
            <td>Name</td>
            <td id="cardName"></td>
          </tr>

          <tr>
            <td>Roll Number</td>
            <td id="cardRoll"></td>
          </tr>

          <tr>
            <td>Examination</td>
            <td>Secondary School Examination (Class 10th)</td>
          </tr>

          <tr>
            <td>Session</td>
            <td>Annual Regular Oct-Nov 2026</td>
          </tr>
          <tr>
            <td>Result</td>
            <td id="cardResult" class="result-value"></td>
          </tr>
        </tbody>
      </table>

      <div class="score-section" id="scoreSection">
        <div class="score-number" id="cardScore"></div>
      </div>

      <div class="disclaimer">
         <span class="disclaimer-title">Disclaimer: </span>KASHMIRI DEVELOPERS has made every effort to present the result information accurately. However, we shall not be responsible for any inadvertent errors, omissions, or discrepancies in the information published on this JKBOSE Results App. This result is provided for informational purposes only and should not be treated as an official marks statement. For verification and confirmation, students are advised to consult the concerned official gazette issued by the Jammu and Kashmir Board of School Education.
       </div>

      <div class="generated-note">
        This is generated marks sheet and shall not be used for admission purpose
      </div>

    </div>

    <button type="button" id="backBtn" class="btn btn-primary back-btn">
      Back
    </button>
  </div>

</div>

<!-- SPINNER ONLY -->
<div id="loadingScreen">
  <div class="loading-spinner"></div>
</div>

<script>
(function () {
  "use strict";

  const students = <?= $studentsJson ?: '[]' ?>;
  const dataError = <?= json_encode($dataError, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES) ?>;


  const rollInput = document.getElementById("txtrollno");
  const nameInput = document.getElementById("txtname");
  const captchaInput = document.getElementById("captchaInput");
  const canvas = document.getElementById("captchaCanvas");
  const ctx = canvas.getContext("2d");

  const submitBtn = document.getElementById("submitBtn");
  const reloadCaptcha = document.getElementById("reloadCaptcha");
  const errorMsg = document.getElementById("errorMsg");

  const searchView = document.getElementById("searchView");
  const nameResultsView = document.getElementById("nameResultsView");
  const resultView = document.getElementById("resultView");

  const studentList = document.getElementById("studentList");
  const loadingScreen = document.getElementById("loadingScreen");

  const backBtn = document.getElementById("backBtn");
  const listBackBtn = document.getElementById("listBackBtn");

  let captchaText = "";
  let isProcessing = false;
  let currentView = "search";

  function normalize(value) {
    return value.trim().toUpperCase().replace(/\s+/g, " ");
  }

  /* CAPTCHA */
  function generateCaptcha() {
    const characters = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
    captchaText = "";

    for (let i = 0; i < 6; i++) {
      captchaText += characters.charAt(
        Math.floor(Math.random() * characters.length)
      );
    }

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    const gradient = ctx.createLinearGradient(0, 0, canvas.width, 0);
    gradient.addColorStop(0, "#e3e3e3");
    gradient.addColorStop(1, "#ffffff");

    ctx.fillStyle = gradient;
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    for (let i = 0; i < 35; i++) {
      ctx.fillStyle = "rgba(0,0,0,0.12)";
      ctx.beginPath();
      ctx.arc(
        Math.random() * canvas.width,
        Math.random() * canvas.height,
        Math.random() * 1.5,
        0,
        Math.PI * 2
      );
      ctx.fill();
    }

    for (let i = 0; i < 5; i++) {
      ctx.strokeStyle = "rgba(0,70,150,0.35)";
      ctx.lineWidth = 1;
      ctx.beginPath();
      ctx.moveTo(
        Math.random() * canvas.width,
        Math.random() * canvas.height
      );
      ctx.lineTo(
        Math.random() * canvas.width,
        Math.random() * canvas.height
      );
      ctx.stroke();
    }

    for (let i = 0; i < captchaText.length; i++) {
      ctx.save();
      ctx.translate(20 + i * 29, 27);
      ctx.rotate((Math.random() - 0.5) * 0.35);
      ctx.font = "bold 21px Arial";
      ctx.fillStyle = "#172b4d";
      ctx.fillText(captchaText[i], 0, 0);
      ctx.restore();
    }
  }

  reloadCaptcha.addEventListener("click", function () {
    if (isProcessing) return;
    generateCaptcha();
    captchaInput.value = "";
    errorMsg.textContent = "";
  });

  /* MUTUALLY EXCLUSIVE FIELDS */
  function updateFields() {
    const hasRoll = rollInput.value.trim().length > 0;
    const hasName = nameInput.value.trim().length > 0;

    rollInput.disabled = hasName;
    nameInput.disabled = hasRoll;
  }

  function clearMessages() {
    errorMsg.textContent = "";
  }

  rollInput.addEventListener("input", function () {
    if (rollInput.value.trim()) {
      nameInput.value = "";
    }
    updateFields();
    clearMessages();
  });

  nameInput.addEventListener("input", function () {
    if (nameInput.value.trim()) {
      rollInput.value = "";
    }
    updateFields();
    clearMessages();
  });

  /* SPINNER */
  function showLoading(callback) {
    if (isProcessing) return;

    isProcessing = true;
    submitBtn.disabled = true;
    loadingScreen.style.display = "flex";

    setTimeout(function () {
      loadingScreen.style.display = "none";
      isProcessing = false;
      submitBtn.disabled = false;

      if (typeof callback === "function") {
        callback();
      }
    }, 900);
  }

  /* PARSE RESULT DATA */
  function getResultInfo(rawResult) {
    const value = (rawResult || "").trim().toUpperCase();

    if (value.startsWith("Q-")) {
      const parts = value.split("/");
      const category = parts[0].trim();
      const scoreText = parts.length > 1 ? parts[1].trim() : "";
      const score = /^\d+$/.test(scoreText) ? Number(scoreText) : null;

      return {
        category: category,
        status: "Qualified",
        score: score
      };
    }

    if (value.startsWith("NQ")) {
       return {
         category: value.replace(/\s*\/\s*/g, " / ").trim(),
         status: "Not Qualified",
         score: null
       };
     }

    return {
      category: value || "N/A",
      status: "Not Qualified",
      score: null
    };
  }

  /* DISPLAY RESULT CARD */
  function showStudent(student) {
    const result = getResultInfo(student[2]);

    document.getElementById("cardName").textContent = student[1];
    document.getElementById("cardRoll").textContent = student[0];

    const resultElement = document.getElementById("cardResult");
    resultElement.textContent = result.category + " (" + result.status + ")";
    resultElement.classList.toggle("result-fail", result.status === "Not Qualified");

    const scoreSection = document.getElementById("scoreSection");
    const scoreElement = document.getElementById("cardScore");

    if (result.score !== null) {
      scoreElement.textContent = result.score + "/500";
      scoreSection.style.display = "block";
    } else {
      scoreElement.textContent = "";
      scoreSection.style.display = "none";
    }

    searchView.style.display = "none";
    nameResultsView.style.display = "none";
    resultView.style.display = "block";
    currentView = "result";

    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  /* NAME MATCHING LIST */
  function createStudentList(matches) {
    studentList.innerHTML = "";

    matches.forEach(function (student) {
      const item = document.createElement("div");
      item.className = "student-item";
      item.tabIndex = 0;
      item.setAttribute("role", "button");

      const studentName = document.createElement("strong");
      studentName.textContent = student[1];

      const studentRoll = document.createElement("span");
      studentRoll.className = "student-roll";
      studentRoll.textContent = student[0];

      item.appendChild(studentName);
      item.appendChild(studentRoll);

      function selectStudent() {
        showLoading(function () {
          showStudent(student);
        });
      }

      item.addEventListener("click", selectStudent);

      item.addEventListener("keydown", function (event) {
        if (event.key === "Enter" || event.key === " ") {
          event.preventDefault();
          selectStudent();
        }
      });

      studentList.appendChild(item);
    });

    searchView.style.display = "none";
    resultView.style.display = "none";
    nameResultsView.style.display = "block";
    currentView = "list";

    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  /* SUBMIT SEARCH */
  function searchStudent() {
    if (isProcessing) return;

    clearMessages();

    if (dataError || !students.length) {
      errorMsg.textContent = dataError || "Student records are temporarily unavailable. Please try again later.";
      return;
    }

    const roll = rollInput.value.trim();
    const name = normalize(nameInput.value);
    const captcha = normalize(captchaInput.value);

    if ((!roll && !name) || (roll && name)) {
      errorMsg.textContent = "Please enter your search details.";
      return;
    }

    if (!captcha) {
      errorMsg.textContent = "Please enter Captcha.";
      captchaInput.focus();
      return;
    }

    if (captcha !== captchaText) {
      errorMsg.textContent = "Invalid Captcha. Try again.";
      captchaInput.value = "";
      generateCaptcha();
      captchaInput.focus();
      return;
    }

    if (roll) {
      const student = students.find(function (item) {
        return item[0] === roll;
      });

      if (!student) {
        errorMsg.textContent = "No matching student found.";
        captchaInput.value = "";
        generateCaptcha();
        return;
      }

      showLoading(function () {
        showStudent(student);
      });

      return;
    }

    if (name) {
      const matches = students.filter(function (item) {
        return normalize(item[1]).includes(name);
      });

      if (!matches.length) {
        errorMsg.textContent = "No matching student found.";
        captchaInput.value = "";
        generateCaptcha();
        return;
      }

      showLoading(function () {
        createStudentList(matches);
      });
    }
  }

  submitBtn.addEventListener("click", searchStudent);

  [rollInput, nameInput, captchaInput].forEach(function (input) {
    input.addEventListener("keydown", function (event) {
      if (event.key === "Enter") {
        event.preventDefault();
        searchStudent();
      }
    });
  });

  /* RETURN TO SEARCH FORM */
  function returnToSearch() {
    resultView.style.display = "none";
    nameResultsView.style.display = "none";
    searchView.style.display = "block";

    rollInput.value = "";
    nameInput.value = "";
    captchaInput.value = "";

    studentList.innerHTML = "";
    errorMsg.textContent = "";

    updateFields();
    generateCaptcha();

    currentView = "search";

    window.scrollTo({ top: 0, behavior: "smooth" });
  }

  backBtn.addEventListener("click", returnToSearch);
  listBackBtn.addEventListener("click", returnToSearch);

  /* INITIALIZE */
  updateFields();
  generateCaptcha();

})();
</script>
