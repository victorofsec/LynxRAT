# Research observations and limitations

The following observations are grounded in the supplied screenshots. They are not independently validated test results.

## 01 — System dashboard

[View screenshot](../screenshots/01-system.png)

**Observation:** The interface displays one connected test endpoint, operating-system metadata and capability indicators.

**Defensive perspective:** How should endpoint inventory and session status be represented without exposing sensitive device identifiers?

**Limit:** Dashboard state is visible; multi-endpoint scalability and implementation quality are not established.

## 02 — Screen capture

[View screenshot](../screenshots/02-screen.png)

**Observation:** A test desktop displays a deliberately prepared message in Notepad.

**Defensive perspective:** Screen access can expose confidential information even when the underlying application is benign.

**Limit:** A captured image is visible. Continuous streaming is not demonstrated by this still.

## 03 — Camera access

[View screenshot](../screenshots/03-camera.png)

**Observation:** A camera image shows a phone displaying the word WEBCAM.

**Defensive perspective:** Camera access raises questions about consent, access transparency and privacy.

**Limit:** The still documents a test image, not sustained streaming or permission enforcement.

## 04 — Audio access

[View screenshot](../screenshots/04-audio.png)

**Observation:** The interface displays a received five-second recording and a playback control.

**Defensive perspective:** Microphone access requires clear consent and careful handling of recordings.

**Limit:** The screenshot shows a playback interface; the recording itself is not distributed.

## 05 — Keyboard input observation

[View screenshot](../screenshots/05-input-capture.png)

**Observation:** The interface shows a short, intentionally typed test phrase, with key-event markers.

**Defensive perspective:** Input monitoring can expose passwords and private communications; synthetic input is appropriate for demonstrations.

**Limit:** The visible phrase is test data. No claim is made about broader capture reliability.

## 06 — Command interface

[View screenshot](../screenshots/06-command-interface.png)

**Observation:** The screenshot shows responses to harmless test commands and a UI notice describing confirmation on the endpoint.

**Defensive perspective:** Remote execution should be subject to explicit consent, authorization and auditability.

**Limit:** The UI notice does not independently establish that consent is enforced.

## 07 — Startup behavior

[View screenshot](../screenshots/07-startup-behavior.png)

**Observation:** The interface reports an active startup configuration. Implementation details and local paths are withheld.

**Defensive perspective:** Unexpected startup entries are a useful category of endpoint security observations.

**Limit:** The screenshot reports a status; persistence across reboot is not independently verified.

## 08 — File-analysis observation

[View screenshot](../screenshots/08-detection-observation.png)

**Observation:** The supplied VirusTotal screenshot shows no malicious detections in a single report covering 55 engines.

**Defensive perspective:** A negative result is not proof of safety; file scanning and runtime behavior are distinct observations.

**Limit:** The sample identity is withheld. The report does not establish a general antivirus bypass or a reproducible security result.

## Unverified scope

The underlying code, number of lines, development duration, test configuration and authorship of individual components have not been independently reviewed. No claims are made about production readiness, comparative performance, or general antivirus bypass.
