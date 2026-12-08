# SatarkCall

SatarkCall is a standalone hackathon MVP demonstrating explainable scam-risk checks, browser audio measurements, a guardian-alert preview, and an in-app UPI cooldown simulation. It uses no build step or external service.

## Run locally

In PowerShell, from this folder:

```powershell
py -m http.server 8000
```

Open [http://localhost:8000/satarkcall_live_interactive_judge_prototype.html](http://localhost:8000/satarkcall_live_interactive_judge_prototype.html). If `py` is unavailable, use `python -m http.server 8000`.

The microphone requires permission and a secure browser context; `localhost` is supported. Audio files are measured in the browser. Raw audio and pasted conversation text are not saved. History contains summary metadata only and uses this browser's local storage.

## Demo

1. Choose any of the five sample conversations, or paste your own text and select **Analyze conversation**.
2. Review the risk band, matched signals, explanation, and score factors.
3. Configure a guardian contact and use **Simulate guardian alert** to preview the message. **Open SMS draft** opens the device's messaging composer; SatarkCall does not send an alert itself.
4. A critical score (81+) starts the 15-minute demo cooldown. Try a payment simulation, then unlock the in-app control with the demo PIN `4829`.
5. Upload an audio file or grant microphone access and record briefly. Only duration, RMS level, and zero-crossing rate are reported; there is no validated synthetic-voice detector.

The text detector is a transparent English/basic-Hindi keyword heuristic, not a trained AI model or a guarantee that a conversation is safe. The UPI control only affects the demo button and does not block Google Pay, PhonePe, Paytm, or bank transactions.

## Team

- Niraj Pingale — RA2511003011033
- Shashwat Kumar — RA2511003011035
