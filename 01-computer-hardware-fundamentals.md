# Computer Hardware Fundamentals & Legacy Storage

*First-class study notes from Computer Hardware & Diagnostics training at CIT.*

---

## 1. CPU & Processor Architecture
* **CPU (Central Processing Unit):** The primary processing chip of the computer responsible for executing instructions and processing data.
* **Intel x86 (32-bit):** A 32-bit processor architecture using a 32-bit data bus (limited to addressing up to ~4 GB of RAM).
* **AMD64 / x64 (64-bit):** A 64-bit processor architecture using a 64-bit data bus, supporting much larger amounts of RAM and faster data handling.

---

## 2. How a Computer Works: Input → Process → Output
Every computer system follows a basic data flow cycle:
1. **Input Devices (Send data into the PC):**
   * Keyboard (`K.B.`), Mouse, Scanner, Camera, Game Controller, CD/DVD Reader
2. **Processing:**
   * Handled by the **CPU** (working alongside RAM and the motherboard).
3. **Output Devices (Deliver processed results to the user):**
   * Monitor / Screen, Speakers / Headphones, Printer (printed images/documents)

---

## 3. CPU Installation & Cooling
* **ZIF (Zero Insertion Force):** A type of motherboard CPU socket that uses a small retention lever so the processor drops into place without requiring physical downward pressure that could bend pins.
* **Thermal Paste:** A thermally conductive compound applied between the CPU heat spreader and the heatsink/cooler to fill microscopic air gaps and transfer heat efficiently.

---

## 4. Legacy Storage Interfaces & Diagnostics
* **ATA / PATA (Parallel ATA):** An older hard drive and optical drive interface replaced by modern SATA and NVMe.
  * **Data Cable:** Wide ribbon cable known as **IDE** (Integrated Drive Electronics).
  * **Power Cable:** 4-pin **Molex** power connector from the power supply (PSU).
* **CrystalDiskInfo:** A hardware diagnostic utility used to monitor hard drive and SSD health, temperature, and **S.M.A.R.T.** status.
