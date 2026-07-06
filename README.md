# Robust-P2P-Stream

A small HTML-based demo project for experimenting with robust peer-to-peer (P2P) streaming in the browser.

This repository contains a simple, lightweight demo and resources to explore P2P streaming approaches that aim to be resilient to interruptions and network variability.

## Contents

- index.html — the demo entry point (open in a browser or serve from a static web server)
- assets/ — optional folder for media or supporting files (if present)

(Repository currently primarily uses HTML files; check the repo root for available pages.)

## Features

- Browser-based demo (static HTML) for experimenting with P2P streaming concepts
- Intended for rapid testing and local development

## Requirements

- A modern web browser (Chrome, Firefox, Edge, Safari) with WebRTC support
- Optional: a simple static web server to avoid mixed-content or file:// restrictions when testing (recommended)

## Run locally

1. Clone the repository:

   git clone https://github.com/pikaschool1957-tech/Robust-P2P-Stream.git

2. Serve the folder from a static web server, for example using Python 3's built-in server:

   cd Robust-P2P-Stream
   python -m http.server 8000

3. Open your browser and visit:

   http://localhost:8000/

Or, if the demo is purely static, you can open `index.html` directly in the browser; however some features may require serving over HTTP/HTTPS.

## Usage & Specification

This section describes a minimal usage specification for the demo's expected P2P behavior and message formats. Include or adapt a signaling server as needed — the code in this repo is demo-first and may require adding signaling or TURN support for real-world networks.

1) High-level flow

- Client A and Client B connect to a signaling channel (WebSocket or HTTP long-poll).
- Exchange SDP offers/answers and ICE candidates via signaling.
- Establish a WebRTC peer connection and negotiate media or data channels used for streaming.
- Use small chunked data or media streams with retransmission/fec at the application layer to improve robustness.

2) Signaling message types (JSON examples)

- offer
  {
    "type": "offer",
    "from": "peer-id-A",
    "to": "peer-id-B",
    "sdp": "...SDP blob..."
  }

- answer
  {
    "type": "answer",
    "from": "peer-id-B",
    "to": "peer-id-A",
    "sdp": "...SDP blob..."
  }

- ice-candidate
  {
    "type": "ice-candidate",
    "from": "peer-id-A",
    "to": "peer-id-B",
    "candidate": { /* RTCIceCandidate dictionary */ }
  }

- keepalive / ping
  {
    "type": "ping",
    "from": "peer-id-A",
    "ts": 1680000000000
  }

3) Peer connection options (recommended)

- Use a conservative RTCPeerConnection configuration with STUN servers listed; add TURN for NAT traversal when testing across restrictive networks.

Example configuration:

const pcConfig = {
  iceServers: [
    { urls: ["stun:stun.l.google.com:19302"] }
    // add TURN servers here if available
  ],
  iceCandidatePoolSize: 10
};

4) Robustness practices

- Chunk media or data payloads into small frames and implement sequence numbering so peers can request retransmission or skip missing frames gracefully.
- Use a short keepalive/ping interval on the signaling channel to detect disconnects quickly.
- If a direct P2P connection fails, fall back to relaying via a TURN server or fallback HTTP relay if available.
- Consider using application-layer Forward Error Correction (FEC) or redundant transmission of critical metadata to reduce the impact of lost packets.

5) Example message flow

- A -> signaling: {type: "join", peerId: "A"}
- B -> signaling: {type: "join", peerId: "B"}
- A -> signaling: {type: "offer", from: "A", to: "B", sdp: "..."}
- B -> signaling: {type: "answer", from: "B", to: "A", sdp: "..."}
- A/B exchange ice-candidate messages until connection established
- A/B open a datachannel or media stream; start sending frames with sequence numbers

6) Configuration & environment variables (if you add a signaling server)

- SIGNALING_URL — WebSocket URL for signaling server (e.g. wss://example.com/signaling)
- TURN_URL / TURN_USER / TURN_PASS — TURN credentials if a TURN server is used
- LOG_LEVEL — debug/info/warn for verbose logging during development

## Development

- Edit the HTML files, add assets, or wire up additional signaling/server code if you want to test real-world P2P connections.
- If you add server-side components (signaling, TURN/STUN), include setup instructions and configuration details in the repo.

## Contributing

Contributions, issues, and feature requests are welcome. Please open an issue to discuss larger changes before submitting pull requests.

## License (MIT)

Copyright (c) 2026 pikaschool1957-tech

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

## Contact

For questions or help, open an issue in this repository.
