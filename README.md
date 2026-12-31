<div align="center">

# LYNX

### Endpoint Security Research

**Independent cybersecurity project · Windows · Client–server architecture**

[Research gallery](#research-gallery) · [Research notes](documentation/research-observations.md) · [Ethics & publication policy](ETHICS.md) · [Standalone presentation](index.html)

</div>

> [!WARNING]
> **⚠️ THIS IS FOR EDUCATIONAL PURPOSES ONLY. ⚠️**
>
> For security and abuse-prevention reasons, the original client, server, source code and executable files are not publicly available. This repository is a non-operational research portfolio.

## Project overview

A documentation-only case study of a Windows remote access trojan (RAT) research prototype, examined through software engineering, endpoint security and privacy.

The original project comprises a client and a server with a graphical dashboard. According to the author, experiments were conducted locally on personally owned systems. This public presentation contains historical screenshots and research commentary only; it is not an operational tool.

| Evidence in this repository | Scope |
| :--- | :--- |
| 8 historical screenshots | Interface, controlled test observations and file-analysis result |
| 1 connected endpoint shown | Local test environment reported by the author |
| 0 operational components distributed | No executable, client, server or deployment instructions |

## Research gallery

The images are taken from the original screenshots, with targeted redactions for personal identifiers and sensitive implementation details. The intentionally entered demonstration text is preserved. Each image links to its full-size version.

<table>
<tr>
<td width="50%" valign="top"><strong>01 / System dashboard</strong><br><br><a href="screenshots/01-system.png"><img src="screenshots/01-system.png" alt="System dashboard" width="100%"></a><br><br>The interface displays one connected test endpoint, operating-system metadata and capability indicators.<br><br><strong>Security perspective:</strong> How should endpoint inventory and session status be represented without exposing sensitive device identifiers?</td>
<td width="50%" valign="top"><strong>02 / Screen capture</strong><br><br><a href="screenshots/02-screen.png"><img src="screenshots/02-screen.png" alt="Screen capture" width="100%"></a><br><br>A test desktop displays a deliberately prepared message in Notepad.<br><br><strong>Security perspective:</strong> Screen access can expose confidential information even when the underlying application is benign.</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><strong>03 / Camera access</strong><br><br><a href="screenshots/03-camera.png"><img src="screenshots/03-camera.png" alt="Camera access" width="100%"></a><br><br>A camera image shows a phone displaying the word WEBCAM.<br><br><strong>Security perspective:</strong> Camera access raises questions about consent, access transparency and privacy.</td>
<td width="50%" valign="top"><strong>04 / Audio access</strong><br><br><a href="screenshots/04-audio.png"><img src="screenshots/04-audio.png" alt="Audio access" width="100%"></a><br><br>The interface displays a received five-second recording and a playback control.<br><br><strong>Security perspective:</strong> Microphone access requires clear consent and careful handling of recordings.</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><strong>05 / Keyboard input observation</strong><br><br><a href="screenshots/05-input-capture.png"><img src="screenshots/05-input-capture.png" alt="Keyboard input observation" width="100%"></a><br><br>The interface shows a short, intentionally typed test phrase, with key-event markers.<br><br><strong>Security perspective:</strong> Input monitoring can expose passwords and private communications; synthetic input is appropriate for demonstrations.</td>
<td width="50%" valign="top"><strong>06 / Command interface</strong><br><br><a href="screenshots/06-command-interface.png"><img src="screenshots/06-command-interface.png" alt="Command interface" width="100%"></a><br><br>The screenshot shows responses to harmless test commands and a UI notice describing confirmation on the endpoint.<br><br><strong>Security perspective:</strong> Remote execution should be subject to explicit consent, authorization and auditability.</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><strong>07 / Startup behavior</strong><br><br><a href="screenshots/07-startup-behavior.png"><img src="screenshots/07-startup-behavior.png" alt="Startup behavior" width="100%"></a><br><br>The interface reports an active startup configuration. Implementation details and local paths are withheld.<br><br><strong>Security perspective:</strong> Unexpected startup entries are a useful category of endpoint security observations.</td>
<td width="50%" valign="top"><strong>08 / File-analysis observation</strong><br><br><a href="screenshots/08-detection-observation.png"><img src="screenshots/08-detection-observation.png" alt="File-analysis observation" width="100%"></a><br><br>The supplied VirusTotal screenshot shows no malicious detections in a single report covering 55 engines.<br><br><strong>Security perspective:</strong> A negative result is not proof of safety; file scanning and runtime behavior are distinct observations.</td>
</tr>
</table>

## Engineering perspective

The screenshots document a dashboard that organizes endpoint state, several categories of resource access and test observations. The underlying engineering questions include interface design, client–server state representation, handling sensitive information and presenting security-relevant events.

## Interpreting the evidence

A screenshot is not a code audit, a scalability benchmark or proof of a universal antivirus bypass. The file-analysis result is a single reported observation, not a safety certification. [Read the evidence and limitations for each screenshot.](documentation/research-observations.md)

## Responsible publication

This portfolio does not distribute operational software, sample identifiers, deployment instructions or methods for evading security controls. Educational intent does not constitute permission to access another person's devices or data.

A potential next step is a separate defensive study of endpoint telemetry, using synthetic data and non-operational demonstrations. This is a proposed direction, not a completed component.

---

**LYNX / Research documentation only**
