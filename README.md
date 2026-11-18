# Moksha BCI prototype

Give this brief to Codex and ask it to implement the milestones in order. Start with the browser demo and UNO Q event path.

## Goal and budget

Build one original Moksha scene where a sealed door responds to a command generated from replayed EEG. Spend $0 using an Arduino UNO Q, a laptop, local Wi-Fi, and public recordings. Use a browser before integrating with Roblox or VR. The first release is a read-only EEG replay demo. The live headset is a later milestone.

## 1. Browser and UNO Q

- Build a simple door scene with open, reset, and connection status. Display the input mode as Manual or Recorded EEG.
- Host the scene and a lightweight Python web service on the UNO Q's Debian Linux side. Open it from the laptop over the local network. Start with localhost for development.
- Define one command, `OPEN_DOOR`. Use a local manual trigger to verify it can travel from the board to the browser. A server-sent events stream is sufficient. Reset closes and rearms the door. Reconnecting should preserve current state without replaying old commands.
- Document setup and startup for both the laptop and UNO Q. Use the [official UNO Q docs](https://docs.arduino.cc/hardware/uno-q) for board setup. Keep the demo on a trusted local network.

## 2. Recorded EEG

- Use the [PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/). Start with one participant and runs 4, 8, and 12. In those runs T1 marks imagined left-fist movement, T2 imagined right-fist movement, and T0 rest. Use T1 and T0 for the first classifier.
- Train on the laptop with MNE and scikit-learn. Start with bandpower features from sensorimotor channels around C3, Cz, and C4 and a logistic regression baseline. Use fixed windows inside labeled intervals. Keep sampling rate, channel names and order, preprocessing, and window length consistent in training and replay.
- Split by whole recording run before windowing. For example, train on run 4, tune on run 8, and evaluate once on run 12. Fit scaling only on training windows. During evaluation, use annotations only for scoring, never to control when inference runs or when the door opens.
- Export the model and preprocessing settings. Replay a held-out recording continuously at its original rate on the UNO Q. A configurable confidence threshold and consecutive positive windows can debounce the signal. Log detector events even when the door is already open so the UI latch does not hide false triggers.
- Report balanced accuracy, attempted detections during imagined-movement trials, false triggers per minute of annotated rest, and detection latency for successful trials. Report results as subject-specific and offline. Keep raw dataset files out of Git and provide download instructions.

## 3. Live input after the replay demo

Borrow a wireless, battery-powered EEG system designed for scalp recording with raw data access and sensorimotor electrode coverage. Check channel mapping and sample rate, then collect new calibration data and evaluate on a separate live session. Keep electrodes connected only to the EEG system and follow the manufacturer's instructions. Leave stimulation and direct electrode connections to the UNO Q out of scope.

## Definition of done

- The laptop browser shows the door responding to a manual UNO Q command and supports reset.
- The UNO Q runs held-out EEG replay and sends the same command path used by manual mode.
- The README includes reproducible setup and evaluation commands, input mode descriptions, and measured results or a clear record of any blocked hardware checks.
