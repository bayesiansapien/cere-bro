---
source: farmer/rss
feed: simon-willison
farmed: 2026-12-09T05:47:33.421986+00:00
title: "Earshot: speech to text that stays on your device"
url: https://simonwillison.net/2026/Dec/8/earshot/
published: 2026-12-08
author: 
---

# Earshot: speech to text that stays on your device

<p><strong><a href="https://robert.wittams.com/posts/earshot/">Earshot: speech to text that stays on your device</a></strong></p>
I <a href="https://simonwillison.net/2026/Dec/7/transcribe-2/">wrote about Cohere Transcript 2 Nano</a> yesterday, and how I was able to get it working for real time transcription on my Mac. That model is still 933MB though, so too big to comfortably run in WebAssembly in a browser...</p>
<p>... or so I thought. Robert Wittams used Opus 5.5 to help <a href="https://huggingface.co/rjwittams/cohere-transcribe-2-nano-onnx-q4">port the model to ONNX</a> and quantiz it to 4 bits, reducing it in size to ~290 MB. They he got it working in a browser - here's <a href="https://huggingface.co/spaces/rjwittams/earshot">the Hugging Face Spaces demo</a>, which loaded and successfully ran real time transcription through the model in Mobile Safari on my iPhone!

    <p><small></small>Via <a href="https://twitter.com/rjwittams/status/2130394749550924055">@rjwittams</a></small></p>


    <p>Tags: <a href="https://simonwillison.net/tags/ai">ai</a>, <a href="https://simonwillison.net/tags/webassembly">webassembly</a>, <a href="https://simonwillison.net/tags/generative-ai">generative-ai</a>, <a href="https://simonwillison.net/tags/llms">llms</a>, <a href="https://simonwillison.net/tags/claude">claude</a>, <a href="https://simonwillison.net/tags/cohere">cohere</a>, <a href="https://simonwillison.net/tags/coding-agents">coding-agents</a>, <a href="https://simonwillison.net/tags/speech-to-text">speech-to-text</a></p>
