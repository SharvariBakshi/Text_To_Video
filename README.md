# Text to Video (free models)

`text_to_video.py` turns a line of text into a short video using free AI models.

## Free models used

| Step | Model | Free tier |
| --- | --- | --- |
| Prompt expansion (optional, `--enhance`) | Google Gemini 2.5 Flash | Gemini API free tier |
| Video generation (default) | Google Veo 3.1 Fast | Gemini API free tier |
| Video generation (alternative) | Wan2.1-T2V-14B | Hugging Face Inference Providers free tier |

Free tiers have limits: a few videos per day, roughly 5–8 seconds per clip.
Clip length is set by the model, not by the script.

## Setup

```bash
python3 -m venv venv
./venv/bin/pip install google-genai huggingface_hub
```

(On systems where plain `pip install` is blocked, the virtual environment above
is the fix. Or install the two packages into your own environment instead.)

Get one free key (either is enough):

- Gemini: https://aistudio.google.com/apikey — then `export GEMINI_API_KEY=...`
- Hugging Face: https://huggingface.co/settings/tokens — then `export HF_TOKEN=...`

Keys are read only from environment variables and are never printed or saved.

## Use

```bash
python text_to_video.py "a baby dragon flying over snowy mountains at sunset"
python text_to_video.py "a fox and a bison in a jungle" --out fox.mp4 --enhance
python text_to_video.py --file prompt.txt --provider hf --out out.mp4
echo "a lighthouse in a storm" | python text_to_video.py
```

Options: `--provider auto|gemini|hf`, `--model <name>`, `--aspect-ratio 16:9|9:16`
(Gemini only), `--timeout <seconds>`.
