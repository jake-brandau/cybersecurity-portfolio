# Jacob Brandau — Cybersecurity Portfolio

I'm Jacob Brandau. I got into security the practical way: I started on a networking help
desk, moved into network security, and then taught myself penetration testing well enough to
build out a pen-testing practice inside a cybersecurity firm. This portfolio covers my work
in the National Cyber League (NCL) Fall 2026 season, which I competed in through SANS.edu's
BACS 3001.

## My NCL experience

NCL covers a wide range of security skills. I worked the Gymnasium, the Practice Game, the
Individual Game, and the Team Game, and spent real time in each category:

- **Cryptography** — classical ciphers (substitution, transposition, Vigenère, Morse, A1Z26)
  and RSA, plus reverse-engineering a custom LFSR-based stream cipher from a protocol capture.
- **Password Cracking** — pulling hashes from decrypted TLS traffic and cracking
  sha512crypt, NTLM, WinZip-AES, and Office hashes. Using a known password policy to shrink
  the wordlist turned a GPU-only job into a quick CPU crack.
- **Forensics** — file carving, image and ISO analysis, and reading encrypted documents once
  the key was recovered.
- **Log Analysis** — catching data exfiltration by its behavior (fixed-size, periodic
  transfers) rather than by volume.
- **OSINT** — tracing real-world identifiers like barcodes, metadata, and public records back
  to their source.
- **Network Traffic Analysis, Scanning & Reconnaissance, Web App Exploitation, and
  Enumeration & Exploitation** — multi-step chains from service enumeration to a final
  objective.

The main thing I took from it was process over tricks: enumerate thoroughly before committing
to a path, read a tool's source when it won't run instead of guessing, and don't force
anything the environment will hand you if you look. I also kept disciplined notes on every
challenge, which paid off whenever a later problem resembled an earlier one.

Per NCL's Rules of Conduct, this portfolio doesn't include step-by-step walkthroughs,
commands, or flags from NCL challenges. It describes skills and results only.

## Highlights

- Completed the full NCL Gymnasium across every category.
- Reverse-engineered a custom LFSR keystream cipher from raw protocol frames, recovering the
  feedback polynomials and the clock-controlled structure from a capture.
- Built a repeatable password-cracking workflow: decrypt traffic, extract hashes, filter
  candidates by the target's password policy, then crack.
- Caught a low-and-slow data exfiltration by its beaconing pattern, which volume-based
  detection would miss.
- Worked full enumeration-to-objective chains: SMB enumeration, credential recovery, a
  service-account pivot, and a privileged read through a misconfigured sudo wrapper.

## NCL performance

My NCL Scouting Reports and participation certificates from the Fall 2026 season:

- Individual Game Scouting Report — [`reports/individual-game-scouting-report.pdf`](reports/individual-game-scouting-report.pdf)
- Team Game Scouting Report — [`reports/team-game-scouting-report.pdf`](reports/team-game-scouting-report.pdf)
- Individual Game Certificate — [`reports/individual-game-certificate.pdf`](reports/individual-game-certificate.pdf)
- Team Game Certificate — [`reports/team-game-certificate.pdf`](reports/team-game-certificate.pdf)

---

*National Cyber League Fall 2026, via SANS.edu BACS 3001.*
