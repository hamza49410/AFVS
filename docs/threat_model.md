# Threat Model

| Attack | Target | Expected defense |
|---|---|---|
| Printed photo | Anti-spoofing | Liveness/texture check |
| Screen replay | Anti-spoofing | Moire/reflection check |
| Look-alike face | Face matching | Calibrated matching threshold |
| Request flooding | API | Rate limiting |
| Stolen or forged token | JWT | Signature + expiry |
| Forged QR | /validate-qr | HMAC signature |
| Replayed valid request | Verification API | Nonce, timestamp and replay protection |
| Adversarial image manipulation | Image processing | Image integrity and robustness checks |
| Malformed image input | Image processing | Input validation and safe decoding |
| Unauthorized API access | API | Authentication and authorization |
| Repeated biometric attempts | Face verification | Attempt limits and anomaly detection |
| Adaptive attack behavior | AFVS security | Red Team testing and Blue Team detection |