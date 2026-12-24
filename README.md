# AFVS - AI-Based Facial Verification System

Airport entry/departure biometric verification using face matching and camera/NFC passport input.
Image quality enhancement and signed QR verification.
An AI-driven Red Team versus Blue Team cybersecurity framework that tests, detects and improves AFVS security. Red Team and Blue Team security evaluation is the primary research focus.

## Team Collaboration

1. **Cloning the repository:** Both developers clone the shared repository:
   `ash
   git clone <repository-url> C:\Projects\airport_ai_service
   cd C:\Projects\airport_ai_service
   `
2. **Checking out assigned branches:**
   - AI Engineer: git checkout ai-development
   - Cybersecurity Engineer: git checkout cybersecurity-development
3. **Committing changes:** Commit work locally with descriptive messages:
   `ash
   git add .
   git commit -m "Add feature description"
   `
4. **Pushing branches:** Push local branches to the remote repository:
   `ash
   git push origin <branch-name>
   `
5. **Creating pull requests:** Open Pull Requests on GitHub from i-development or cybersecurity-development into integration.
6. **Merging into integration:** Review and merge approved Pull Requests into the integration branch for testing.
7. **Resolving merge conflicts:** Fetch latest changes, rebase or merge integration into your feature branch locally, resolve conflicts in PyCharm, and commit.
8. **Updating the local project:** Keep local branches updated:
   `ash
   git checkout integration
   git pull origin integration
   `
9. **Keeping .env and private data out of Git:** Never stage or commit .env, genuine passport photos, biometric data, private keys, or .idea config files. .gitignore is configured to exclude these automatically.

## Shared Development and Testing Server

Future architecture overview:
- One shared development/testing server hosting the FastAPI backend.
- Shared test database and AI model integration.
- Red Team / Blue Team automated security testing environment.
- Secure private access for developers.
- Isolated local development environments for isolated testing.
- Secure remote server access will utilize a private VPN solution such as Tailscale.

## Developer Responsibilities

| Component | AI Engineer | Cybersecurity Engineer |
|---|---|---|
| Face Matching | Responsible | Integration testing |
| Image Enhancement | Responsible | Security testing |
| NFC Image Quality | Responsible | Input security review |
| Anti-Spoofing | Model development | Attack evaluation |
| Red Team | AI support when needed | Responsible |
| Blue Team Detector | Responsible | Threat definitions and evaluation |
| JWT and Authentication | Integration | Responsible |
| Rate Limiting | Integration testing | Responsible |
| Security Evaluation | Model metrics | Attack and defense metrics |
| Final Integration | Shared | Shared |