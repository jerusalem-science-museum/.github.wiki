# Exhibit Setup Template

Use this template when documenting a new exhibit. Copy the sections below into a new wiki page or into [[Various Individual Exhibits]].

---

## [Exhibit Name]

### Photo
<!-- Add a photo of the exhibit -->

### Hardware

| Component | Details |
|-----------|---------|
| Microcontroller | e.g. Arduino Uno, PIC, Raspberry Pi |
| Power supply | e.g. 5V 2A adapter |
| Sensors/Actuators | e.g. button, laser, motor |
| Other | e.g. USB cable, enclosure |

### Software

- **Repository:** [link to GitHub repo]
- **Language:** e.g. Python, Arduino/C++, JavaScript

### Setup Steps

> Make sure you've completed the [[Kiosk Base Setup]] first.

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd <repo-folder>
   ```
2. Run the exhibit setup script:
   ```bash
   ./setup.sh
   ```
3. Reboot:
   ```bash
   sudo reboot
   ```

### How to Test

Describe how to verify the exhibit is working (what should appear on screen, what hardware behavior to expect, etc.)

### Troubleshooting

List common issues and their solutions specific to this exhibit.
