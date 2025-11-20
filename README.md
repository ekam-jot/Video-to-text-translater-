# Video-to-text-translater-
// Video-to-Text Translator Webapp (single-file React component) // -------------------------------------------------------------- // What this file contains: // - A complete React component (default export) you can drop into a React app. // - UI (Tailwind) to paste a video URL or upload a video file, choose a target language, //   and request transcription + translation + key-point highlighting. // - Frontend-only logic for UI, preview, and calling backend endpoints. // // What you STILL need (backend): // - A server endpoint that accepts a video URL or uploaded file, performs speech-to-text //   transcription (e.g., Whisper, OpenAI Whisper API, AssemblyAI, Google Speech-to-Text), //   then optionally runs translation (or else the frontend can call a translation API), //   and returns JSON: { transcript: string, language: "en", translations: {"hi": "..."}, keyPoints: ["..."] } // - Suggested backend endpoints used by this frontend: //   POST /api/transcribe   -> multipart/form-data { videoFile } OR { videoUrl } //   Request body: { targetLanguages: ["hi","pa","en"], generateKeyPoints: true } //   Response example: { transcript: "...", detectedLanguage: "en", translations: { "pa": "..." }, keyPoints: ["...","..."] } // // If you want, I can also generate a Node/Express backend file that uses an open transcription API // (e.g., AssemblyAI or Whisper) and a translation API. Tell me which provider you'd like or if you // prefer an open-source local setup.

import React, { useState, useRef } from 'react';

export default function VideoToTextTranslator() { const [videoUrl, setVideoUrl] = useState(''); const [fileName, setFileName] = useState(''); const [selectedFile, setSelectedFile] = useState(null); const [loading, setLoading] = useState(false); const [transcript, setTranscript] = useState(''); const [detectedLang, setDetectedLang] = useState(''); const [translations, setTranslations] = useState({}); const [targetLang, setTargetLang] = useState('pa'); const [keyPoints, setKeyPoints] = useState([]); const [error, setError] = useState(null); const fileInputRef = useRef(null);

// Small list of languages (extend as needed) const LANGS = [ { code: 'en', name: 'English' }, { code: 'hi', name: 'Hindi' }, { code: 'pa', name: 'Punjabi' }, { code: 'es', name: 'Spanish' }, { code: 'fr', name: 'French' }, { code: 'de', name: 'German' } ];

function onFileChange(e) { const f = e.target.files[0]; if (!f) return; setSelectedFile(f); setFileName(f.name); setVideoUrl(''); }

function onPasteUrl(e) { setVideoUrl(e.target.value); setSelectedFile(null); setFileName(''); }

async function handleTranscribe() { setError(null); setTranscript(''); setTranslations({}); setKeyPoints([]); setDetectedLang('');

if (!selectedFile && !videoUrl) {
  setError('Upload a video file or paste a video URL.');
  return;
}

setLoading(true);
try {
  // Build form data if file provided
  const form = new FormData();
  if (selectedFile) {
    form.append('videoFile', selectedFile);
  } else {
    form.append('videoUrl', videoUrl);
  }
  // requested languages (frontend requests translations for targetLang and English)
  form.append('targetLanguages', JSON.stringify([targetLang]));
  form.append('generateKeyPoints', 'true');

  // NOTE: update this URL to your server implementation
  const res = await fetch('/api/transcribe', {
    method: 'POST',
    body: form
  });

  if (!res.ok) {
    const txt = await res.text();
    throw new Error(txt || 'Server returned an error');
  }

  const data = await res.json();
  // Expected: { transcript, detectedLanguage, translations: {pa: '...'}, keyPoints: [...] }
  setTranscript(data.transcript || '');
  setDetectedLang(data.detectedLanguage || '');
  setTranslations(data.translations || {});
  setKeyPoints(data.keyPoints || []);
} catch (err) {
  console.error(err);
  setError(err.message || 'Failed to transcribe');
} finally {
  setLoading(false);
}

}

// Quick client-side summarizer to highlight sentences that look like key points. // This is a fallback when the backend doesn't provide keyPoints. It picks sentences with // named-entity-like heuristics or that are short and likely to be 'punchlines'. function clientKeyPointExtractor(text, maxPoints = 6) { if (!text) return []; // split into sentences (simple split) const sents = text.split(/(?<=[.!?])\s+/); // score sentences by length and presence of keywords const keywords = ['important', 'note', 'remember', 'key', 'because', 'therefore', 'but', 'however', 'first', 'finally']; const scored = sents.map(s => { const norm = s.toLowerCase(); let score = 0; const len = norm.split(' ').length; // prefer medium length if (len >= 6 && len <= 30) score += 10; // keyword boost for (const k of keywords) if (norm.includes(k)) score += 6; // numbers or percentages often indicate points if (/[0-9]+(%|\b)/.test(s)) score += 4; // proper nouns heuristic (capitalized words inside) const caps = (s.match(/[A-Z][a-z]{2,}/g) || []).length; score += Math.min(caps, 3); return { s, score }; }); scored.sort((a, b) => b.score - a.score); return scored.slice(0, maxPoints).map(x => x.s.trim()); }

// If backend didn't return keyPoints, compute them here when user presses 'Extract Key Points' function handleClientExtract() { const points = clientKeyPointExtractor(transcript, 8); setKeyPoints(points); }

return ( <div className="min-h-screen bg-gradient-to-br from-slate-50 to-white p-6"> <div className="max-w-4xl mx-auto bg-white p-6 rounded-2xl shadow-lg"> <h1 className="text-2xl font-bold mb-4">Video → Text + Translate + Key Points</h1> <p className="mb-4 text-sm text-slate-600">Paste a video URL (YouTube/HTTP) or upload a video file, choose a language to translate into, then click <span className="font-medium">Transcribe & Translate</span>.</p>

<div className="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
      <div>
        <label className="block text-sm font-medium">Paste video URL</label>
        <input value={videoUrl} onChange={onPasteUrl} placeholder="https://... or youtube.com/..." className="mt-1 w-full border rounded p-2" />
        <p className="text-xs text-slate-500 mt-1">Or</p>
        <label className="block text-sm font-medium mt-2">Upload video file</label>
        <input ref={fileInputRef} onChange={onFileChange} type="file" accept="video/*" className="mt-1 w-full" />
        {fileName && <div className="text-xs mt-1 text-slate-600">Selected: {fileName}</div>}
      </div>

      <div>
        <label className="block text-sm font-medium">Translate to</label>
        <select className="mt-1 w-full border rounded p-2" value={targetLang} onChange={e => setTargetLang(e.target.value)}>
          {LANGS.map(l => <option key={l.code} value={l.code}>{l.name}</option>)}
        </select>

        <label className="block text-sm font-medium mt-4">Options</label>
        <div className="mt-2 flex gap-2">
          <button onClick={handleTranscribe} disabled={loading} className="px-3 py-2 rounded bg-indigo-600 text-white disabled:opacity-50">{loading ? 'Processing...' : 'Transcribe & Translate'}</button>
          <button onClick={handleClientExtract} disabled={!transcript} className="px-3 py-2 rounded border">Extract Key Points</button>
        </div>
        {error && <div className="text-red-600 mt-3">{error}</div>}
      </div>
    </div>

    <div className="mt-6">
      <h2 className="text-lg font-semibold">Detected language: <span className="font-normal">{detectedLang || '—'}</span></h2>
    </div>

    <div className="mt-4 grid grid-cols-1 lg:grid-cols-2 gap-6">
      <div>
        <h3 className="font-semibold mb-2">Transcript</h3>
        <div className="min-h-[200px] p-3 border rounded overflow-auto whitespace-pre-wrap bg-slate-50">{transcript || <span className="text-slate-400">No transcript yet</span>}</div>
      </div>

      <div>
        <h3 className="font-semibold mb-2">Translation ({LANGS.find(l=>l.code===targetLang)?.name})</h3>
        <div className="min-h-[200px] p-3 border rounded overflow-auto whitespace-pre-wrap bg-slate-50">{translations[targetLang] || <span className="text-slate-400">No translation yet</span>}</div>
      </div>
    </div>

    <div className="mt-6">
      <h3 className="font-semibold mb-2">Key Points</h3>
      {keyPoints.length === 0 ? (
        <div className="text-slate-400">No key points detected. Click <em>Extract Key Points</em> or ensure your backend returns <code>keyPoints</code>.</div>
      ) : (
        <ul className="list-disc pl-6">
          {keyPoints.map((k, i) => <li key={i} className="mb-2">{k}</li>)}
        </ul>
      )}
    </div>

    <div className="mt-6 text-sm text-slate-500">
      <strong>Notes for deployers:</strong>
      <ul className="list-disc pl-6 mt-2">
        <li>Transcription is heavy — use asynchronous processing for large videos and return a job ID to the frontend to poll.</li>
        <li>You can implement the backend with AssemblyAI, OpenAI Whisper API, or a local Whisper server. For translation, use cloud translation APIs or the same provider if it supports translation.</li>
        <li>Consider using pre-signed upload URLs (S3) for large files so your server doesn't buffer entire videos in memory.</li>
        <li>Protect the API with API keys and rate limits. Transcription & translation cost money — inform users and consider quotas.</li>
      </ul>
    </div>

  </div>
</div>

); }
