<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CS Recorder</title>
<style>
  body { font-family: Arial, sans-serif; font-size: 14px; max-width: 420px; margin: 16px auto; padding: 0 16px; }
  select, button { width: 100%; padding: 9px; margin-top: 8px; font: inherit; }
  #status { margin-top: 12px; font-weight: bold; }
  a { display: block; margin-top: 6px; }
</style>
</head>
<body>
  <label>Call type
    <select id="mode">
      <option value="tab">Meeting in a Chrome tab</option>
      <option value="system">Desktop app (share screen + system audio)</option>
      <option value="mic">Phone on speaker (mic only)</option>
    </select>
  </label>
  <label><input id="consent" type="checkbox"> Everyone agreed to be recorded</label>
  <button id="start">Start recording</button>
  <button id="stop" disabled>Stop</button>
  <div id="status">Not recording</div>
  <div id="files"></div>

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
    recorder.stop();
    $('start').disabled = false;
    $('stop').disabled = true;
    $('status').textContent = desk ? 'Stopped. Sent to the desk.' : 'Stopped. Download the files below.';
  }

  $('start').onclick = async function () {
    if (!$('consent').checked) { $('status').textContent = 'Get consent first, then tick the box.'; return; }
    $('start').disabled = true;
    try {
      await getStreams($('mode').value);
      ctx = new AudioContext();
      var out = ctx.createMediaStreamDestination();
      streams.forEach(function (s) {
        if (s.getAudioTracks().length) ctx.createMediaStreamSource(s).connect(out);
      });
      stamp = new Date().toISOString().slice(0, 19).replace(/[:T]/g, '-');
      count = 0;
      running = true;
      $('stop').disabled = false;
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
