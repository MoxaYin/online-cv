# Zhou Xinyi - Engineering Portfolio

**GitHub:** [MoxaYin](https://github.com/MoxaYin)  
**Project repository:** [ProjectRobot2_2026](https://github.com/MoxaYin/ProjectRobot2_2026)

This portfolio presents three engineering decisions from ProjectRobot2. Each case follows the same structure: problem, constraint, decision, evidence and reflection.

## Case study 1 - Separating vision from visible output

**Problem.** A camera result is only useful to the user when it becomes an understandable output on the physical robot.

**Constraint.** The K210 side processes camera observations, while the micro:bit has simple buttons and a 5 x 5 LED matrix. Sending a face image or storing a permanent identity would add unnecessary privacy and bandwidth risk.

**Decision.** I defined two processing roles. The K210 runs local recognition and session logic. Only a five-byte result message crosses UART to the micro:bit, which maps the result to digits 1, 2 or 3. Manual display mode is independent of recognition so a display fault can be distinguished from a vision fault.

**Evidence.** The repository contains the K210 entry point, micro:bit controller, shared protocol and architecture notes. The supplied hardware overview shows the camera, LCD, micro:bit, chassis and power arrangement. Nine automated tests cover the local protocol and session behaviour.

**Reflection.** Splitting the system by responsibility made testing and explanation easier. It also exposed the remaining integration dependency: the vendor K210 model adapter is a licensed laboratory asset and is not redistributed with the repository.

## Case study 2 - Designing for missing and invalid messages

**Problem.** A recognition result is probabilistic, but an illuminated digit looks definite. A stale digit after a missing message would create a misleading output.

**Constraint.** The link must stay small enough for a simple controller. It should reject malformed input and recover without keeping an old identity on screen.

**Decision.** I used a fixed five-byte frame: `START TYPE VALUE CHECKSUM END`. The controller checks both markers, defined message types, the 0-3 value range and the XOR checksum. NO_MATCH, CLEAR and FAULT clear the matrix. A valid result in vision mode expires after five seconds. The checksum is a basic integrity check for this short classroom link, not a security-grade authentication mechanism.

**Evidence.** Protocol tests cover round trip, invalid start, invalid checksum and bounded values. Session tests cover a known face, unknown face and low-quality rejection. The desktop demo records enrolment, match, unknown input, hash status and clear in one reproducible flow.

**Reflection.** The project showed that the failure path is part of the user interface. A clear display after uncertainty is more trustworthy than an old result that happens to remain visible.

## Case study 3 - Responsible handling of face data

**Problem.** Even a small educational robot may process information that belongs to a person and can affect participation or privacy.

**Constraint.** The prototype is intended only for a controlled classroom exercise with consenting participants. It should not create a permanent gallery, identify bystanders or make attendance, access or disciplinary decisions.

**Decision.** The session holds at most three normalised embeddings in volatile memory. It rejects low-quality input, requires a score threshold and checks separation from the next candidate. The raw crop is treated as transient input and discarded after processing. CLEAR removes the session and power removal clears volatility. SHA-256 is used only as a status and integrity indicator; the report states clearly that hashing does not anonymise a face.

**Evidence.** The session logic limits slots and implements clear and hash-status behaviour. Automated tests confirm the three-slot limit, low-quality rejection, 32-byte SHA-256 output, HASH_OK and session clearing. The technical report, privacy notes and socio-technical analysis explain the purpose limits and remaining risks.

**Reflection.** The strongest privacy decision was to reduce scope. Refusing permanent storage, network recognition and high-stakes decisions removed risks that a small prototype could not responsibly manage. A later version should add a dedicated physical consent/enrolment control and test recognition under varied lighting, people and head positions.

## Engineering practice demonstrated

- Acceptance conditions written before evidence is accepted
- Small, testable modules with deterministic automated checks
- A clear boundary between automated logic checks and physical hardware acceptance
- Git branches that preserve Product Owner, Scrum Master and Developer responsibilities
- Documentation of limitations, licensing and prohibited uses
- Plain-English reporting that distinguishes verified behaviour from future work

## Project artefacts

- [ProjectRobot2 repository](https://github.com/MoxaYin/ProjectRobot2_2026)
- [Architecture notes](https://github.com/MoxaYin/ProjectRobot2_2026/blob/main/docs/architecture.md)
- [Serial protocol](https://github.com/MoxaYin/ProjectRobot2_2026/blob/main/docs/serial_protocol.md)
- [Test plan](https://github.com/MoxaYin/ProjectRobot2_2026/blob/main/docs/test_plan.md)
- [Privacy and ethics](https://github.com/MoxaYin/ProjectRobot2_2026/blob/main/docs/privacy_and_ethics.md)
- [Recorded desktop demo](https://github.com/MoxaYin/ProjectRobot2_2026/blob/main/evidence/desktop-demo.txt)
