Universal Communicator (Free)

Tap Start listening. The app hears any spoken language, works out which one it is (no language menu), and shows and speaks the translation. It runs entirely on the visitor's phone. There is no account, no API key, no server and no usage charge.
Output is in English. If the visitor uses Chrome with its built-in translator available, the output is in the phone's language instead.
The first use downloads a speech model (about 77 MB, once). Use Wi-Fi.
Accuracy and speed depend on the phone. Use headphones so the voice isn't picked up again.

Troubleshooting

Nothing happens after Start: Wait for the download bar on first use, and use Wi-Fi.
Mic blocked: You're probably inside Instagram's or Facebook's built-in browser. Open the link in Safari or Chrome.
No sound: Turn off silent mode and raise the volume.
Output is English, not your language: Your browser has no offline translator. This is expected on most phones.
Slow or wrong words: The model is small and runs on the phone itself. Speak in short phrases and reduce background noise.
How this was checked

The script parses without errors, and every element it references exists.
I loaded it in headless Chromium with a fake microphone and a stand-in speech model. It started, captured audio, cut a phrase, ran the translate task, displayed the result, and stopped cleanly with no script errors.
Not tested: the real model download, real translation quality, iPhone Safari, and the Instagram and Facebook in-app browsers.
Sources and licences

Transformers.js by Hugging Face v3.7.5, served by jsDelivr: https://github.com/huggingface/transformers.js (Apache-2.0, open source)
ONNX Runtime Web, inside Transformers.js: https://onnxruntime.ai (MIT, open source)
Whisper speech model, ONNX build Xenova/whisper-base: https://huggingface.co/Xenova/whisper-base (Whisper is MIT. Check the model page for the conversion's terms.)
Chrome Translator API, used only when present: https://developer.chrome.com/docs/ai/translator-api (built into Chrome)
Web Speech synthesis and Web Audio: https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API (browser built-ins)
jsDelivr CDN: https://www.jsdelivr.com (free service)
GitHub and Vercel: free-tier hosting, proprietary services
GitHub Pages docs: https://docs.github.com/en/pages
Vercel GitHub docs: https://vercel.com/docs/git/vercel-for-github
Your own code here is MIT licensed, with no warranty.
