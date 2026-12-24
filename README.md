<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CS Recorder</title>
<style>
  :root { --ink:#14213d; --muted:#5b6478; --line:#dfe3ec; --brand:#3050d8; --soft:#eef1fd; --rec:#d92d3a; }
  * { box-sizing: border-box; }
  body { font-family: system-ui, "Segoe UI", Arial, sans-serif; font-size: 14px; color: var(--ink); background: #f4f6fb; margin: 0; padding: 16px; }
  main { max-width: 420px; margin: 0 auto; }
  h1 { font-size: 19px; margin: 0 0 2px; }
  .sub { color: var(--muted); margin: 0 0 14px; }
  .card { background: #fff; border: 1px solid var(--line); border-radius: 14px; padding: 14px; margin-bottom: 12px; }
  h2 { font-size: 13px; margin: 0 0 8px; }
  .mode { display: flex; gap: 10px; border: 1px solid var(--line); border-radius: 10px; padding: 10px; margin-top: 8px; cursor: pointer; }
  .mode:has(input:checked) { border-color: var(--brand); background: var(--soft); }
  .mode small { display: block; color: var(--muted); }
  input { accent-color: var(--brand); }
  .consent { display: flex; gap: 10px; cursor: pointer; }
  .live { text-align: center; }
  #time { font-size: 40px; font-weight: 700; font-variant-numeric: tabular-nums; margin: 4px 0; }
  #status { color: var(--muted); min-height: 20px; margin-bottom: 10px; }
  .recording #status { color: var(--rec); font-weight: 600; }
  .recording #status::before { content: "\25CF  "; }
  .buttons { display: flex; gap: 8px; }
  button { flex: 1; padding: 12px; border: 0; border-radius: 10px; font: inherit; font-weight: 600; cursor: pointer; }
  #start { background: var(--brand); color: #fff; }
  #stop { background: var(--rec); color: #fff; }
  #start:disabled, #stop:disabled { background: #e6e8ee; color: #98a0b0; cursor: default; }
  button:focus-visible, input:focus-visible { outline: 3px solid #f0a500; outline-offset: 2px; }
  #files a { display: block; padding: 10px; margin-top: 6px; border: 1px solid var(--line); border-radius: 10px; color: var(--brand); text-decoration: none; background: #fff; overflow-wrap: anywhere; }
</style>
</head>
<body>
<main>
  <h1>Meeting recorder</h1>
  <p class="sub">Client Servicing Command Centre</p>

  <div class="card" id="modes">
    <h2>1. Where is the call?</h2>
    <label class="mode"><input type="radio" name="mode" value="tab" checked><span>Chrome tab<small>Meet, Teams or Zoom in the browser</small></span></label>
    <label class="mode"><input type="radio" name="mode" value="system"><span>Desktop app<small>Share your screen with system audio</small></span></label>
    <label class="mode"><input type="radio" name="mode" value="mic"><span>Phone<small>Put it on speaker; records your mic</small></span></label>
  </div>

  <div class="card">
    <h2>2. Get consent</h2>
    <label class="consent"><input id="consent" type="checkbox"><span>Everyone on the call agreed to be recorded and processed by an AI tool</span></label>
  </div>

  <div class="card live" id="live">
    <div id="time">00:00</div>
    <div id="status" role="status">Ready to record</div>
    <div class="buttons">
      <button id="start">Start recording</button>
      <button id="stop" disabled>Stop</button>
    </div>
  </div>

  <div id="files"></div>
</main>

<script>
  var PART_MS = 10 * 60 * 1000;
  var desk = null, deskOrigin = null;
  var streams = [], ctx, recorder, timer, running = false, count = 0, stamp;
  var $ = function (id) { return document.getElementById(id); };

  // Only accept the desk that opened this window, served by Google Apps Script
  window.addEventListener('message', function (e) {
    if (e.source !== window.opener || !/^https:\/\/[\w-]+\.googleusercontent\.com$/.test(e.origin)) return;
    if (e.data.type !== 'cs-hello') return;
    desk = e.source;
    deskOrigin = e.origin;
    desk.postMessage({ type: 'cs-ready' }, deskOrigin);
  });

  async function getStreams(mode) {
    if (mode !== 'mic') {
      var shared = await navigator.mediaDevices.getDisplayMedia({ video: true, audio: true, systemAudio: 'include' });
      streams.push(shared);
      if (!shared.getAudioTracks().length) {
        throw new Error('No meeting audio. Start again and turn on "Share audio".');
      }
    }
    streams.push(await navigator.mediaDevices.getUserMedia({ audio: { echoCancellation: true } }));
  }

  var clock;
  function startClock() {
    var began = Date.now();
    $('time').textContent = '00:00';
    $('live').classList.add('recording');
    document.querySelectorAll('#modes input, #consent').forEach(function (i) { i.disabled = true; });
    clock = setInterval(function () {
      var sec = Math.floor((Date.now() - began) / 1000);
      $('time').textContent = String(Math.floor(sec / 60)).padStart(2, '0') + ':' + String(sec % 60).padStart(2, '0');
    }, 500);
  }

  function stopClock() {
    clearInterval(clock);
    $('live').classList.remove('recording');
    document.querySelectorAll('#modes input, #consent').forEach(function (i) { i.disabled = false; });
  }

  function release() {
    streams.forEach(function (s) { s.getTracks().forEach(function (t) { t.stop(); }); });
    streams = [];
    if (ctx) ctx.close();
    ctx = null;
  }

  // Each part is a new recorder, so every file plays and transcribes on its own
  function recordPart(mixed) {
    var chunks = [];
    var name = 'call-' + stamp + '-part' + (++count) + '.webm';
    recorder = new MediaRecorder(mixed, { mimeType: 'audio/webm;codecs=opus', audioBitsPerSecond: 32000 });
    recorder.ondataavailable = function (e) { chunks.push(e.data); };
    recorder.onstop = function () {
      clearTimeout(timer);
      deliver(name, new Blob(chunks, { type: 'audio/webm' }));
      if (running) recordPart(mixed); else release();
    };
    recorder.start(1000);
    timer = setTimeout(function () { recorder.stop(); }, PART_MS);
    $('status').textContent = 'Recording part ' + count + '...';
  }

  function deliver(name, blob) {
    var a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = name;
    a.textContent = 'Download ' + name;
    $('files').appendChild(a);
    if (desk && !desk.closed) desk.postMessage({ type: 'cs-audio', name: name, blob: blob }, deskOrigin);
  }

  function stop() {
    if (!running) return;
    running = false;
    stopClock();
    recorder.stop();
    $('start').disabled = false;
    $('stop').disabled = true;
    $('status').textContent = desk ? 'Stopped. Sent to the desk.' : 'Stopped. Download the files below.';
  }

  $('start').onclick = async function () {
    if (!$('consent').checked) { $('status').textContent = 'Get consent first, then tick the box.'; return; }
    $('start').disabled = true;
    try {
      await getStreams(document.querySelector('input[name=mode]:checked').value);
      ctx = new AudioContext();
      var out = ctx.createMediaStreamDestination();
      streams.forEach(function (s) {
        if (s.getAudioTracks().length) ctx.createMediaStreamSource(s).connect(out);
      });
      stamp = new Date().toISOString().slice(0, 19).replace(/[:T]/g, '-');
      count = 0;
      running = true;
      $('stop').disabled = false;
      startClock();
      recordPart(out.stream);
      // If screen sharing is ended from Chrome's bar, finish cleanly
      streams.forEach(function (s) { s.getTracks()[0].onended = stop; });
    } catch (err) {
      release();
      $('start').disabled = false;
      $('status').textContent = err.message;
    }
  };
  $('stop').onclick = stop;
  window.onbeforeunload = function () { if (running) return 'Recording in progress'; };
</script>
</body>
</html>
