# Brother QL-570 CUPS Filter (`brother_ql`)

A lightweight, self-contained CUPS filter and PPD setup that uses Python's `brother_ql` library to print accurately to a **Brother QL-570** thermal label printer over CUPS / IPP.

It solves common issues found in legacy `ptouch-driver` (`rastertoptch`) setups—such as off-center pin alignment on narrow rolls (`12 mm`), unintended proportional scaling, and stretched cut lengths—while automatically detecting both **continuous (endless)** and **pre-sized (die-cut)** Brother DK rolls.

---

## Features

- **1:1 Pixel Mapping (Zero Scaling):** Crops incoming 300 DPI PDFs to the exact `dots_printable` width required by `brother_ql` so labels are never scaled or distorted.
- **Automatic Roll & Die-Cut Detection:** Detects standard continuous rolls (`12 mm`, `18 mm`, `29 mm`, `38 mm`, `50 mm`, `62 mm`) as well as standard Brother die-cut DK labels (`29×90 mm`, `62×29 mm`, `62×100 mm`, etc.) so the QL-570's optical media sensor never triggers a mismatch error.
- **Accurate Continuous Cut Lengths:** Automatically crops the physical ~3 mm guillotine cutter feed gap from both ends of continuous rolls so a `50 mm` template in `gLabels` cuts at an exact `50 mm` strip.
- **Orientation Aware:** Honors explicit CUPS IPP orientation flags (`orientation-requested` / `landscape`) and automatically rotates landscape continuous labels to feed lengthwise through the printhead.
- **Easy Top-Level Configuration:** Tune cutter end-margins and printhead alignment in millimeters directly at the top of the filter script without restarting CUPS.

---

## Prerequisites

Install the required dependencies on your CUPS print server:

### Arch Linux / Arch ARM
```bash
sudo pacman -S --needed cups poppler python python-pillow
# Install brother_ql (e.g., python-brother-ql from AUR)
yay -S python-brother_ql
```

### Debian / Ubuntu / Raspberry Pi OS
```bash
sudo apt update
sudo apt install -y cups poppler-utils python3 python3-pil python3-venv
python3 -m venv /opt/brother_ql
/opt/brother_ql/bin/pip install brother_ql
```
*(Note: If using a virtual environment, update the shebang on line 1 of `brother_ql_filter` to `#!/opt/brother_ql/bin/python3`).*

---

## Step-by-Step Installation

### 1. Install the CUPS Filter
Copy `brother_ql_filter` into CUPS's filter directory and set strict `root:root` `755` permissions (required by CUPS for security):

```bash
sudo cp brother_ql_filter /usr/lib/cups/filter/brother_ql_filter
sudo chown root:root /usr/lib/cups/filter/brother_ql_filter
sudo chmod 755 /usr/lib/cups/filter/brother_ql_filter
```

### 2. Connect the Printer to CUPS
Determine your printer backend URI (either directly via USB or via a raw socket queue):

* **Direct USB:**
  ```bash
  lpinfo -v | grep -i brother
  # Example URI: usb://Brother/QL-570?serial=000A1B2C3D4E
  ```
* **Raw Socket Queue** *(useful if sharing the raw USB device with Windows/VirtualBox alongside Linux)*:
  ```bash
  # Example URI: socket://127.0.0.1:9100
  ```

Register the CUPS printer using the included `brother-ql-570.ppd` file:

```bash
sudo lpadmin -p Brother-QL-570-Linux \
  -E \
  -v "usb://Brother/QL-570?serial=YOUR_SERIAL" \
  -P brother-ql-570.ppd \
  -o printer-is-shared=true

sudo systemctl restart cups
```

---

## Usage

### Printing from Linux Desktop Applications (`gLabels`, LibreOffice, etc.)
1. Ensure `avahi-daemon` and `cups-browsed` are running so clients on the local network auto-discover **`Brother-QL-570-Linux`** over IPP/AirPrint.
2. In **gLabels** (`glabels-qt`), select the matching Brother DK template (e.g., `DK-22214` for `12 mm` continuous tape, or `DK-11201` for `29×90 mm` die-cut labels).
3. Set print scaling to **100% / None** and print to **`Brother-QL-570-Linux`**.
4. **Design tip for continuous rolls:** Keep text inside gLabels' `3.0 mm` end-margin lines—anything placed beyond those lines falls into the QL-570's physical cutter feed zone and will be cropped cleanly at the cut edge.

### Printing from the Command Line
```bash
lp -d Brother-QL-570-Linux label.pdf
```

---

## Configuration & Calibration

Open `/usr/lib/cups/filter/brother_ql_filter` to adjust the top-level constants (changes take effect immediately on the next print job without restarting CUPS):

```python
# Physical cutter margin cropped from both ends of CONTINUOUS rolls only (mm).
# Cancels out the QL-570's mandatory ~3.0 mm feed-before-cut hardware gap.
END_CUT_MARGIN_MM = 2.8

# Fine-tune physical printhead placement across 12mm tape width (mm).
# Shifts brother_ql's right_margin_dots directly (positive = inward, negative = outward).
TAPE_12MM_SHIFT_MM = 0.0

# Tolerance (in pixels at 300 DPI) when matching incoming PDF size to die-cut DK labels.
# Keep tight (~12 px / 1 mm) so narrow continuous labels do not falsely match die-cut sizes.
DIECUT_MATCH_TOLERANCE_PX = 12
```

---

## Troubleshooting

- **Printer blinks red after sending a job:**
  The QL-570's optical media sensor detected a mismatch between the loaded DK roll and the job's media header. Press the **Power/Feed** button once on the printer to clear the error, then verify your document dimensions match the installed roll.
- **`Filter failed` in CUPS:**
  Check ownership and permissions on `/usr/lib/cups/filter/brother_ql_filter` (`-rwxr-xr-x root root`) and inspect the CUPS error log:
  ```bash
  sudo grep -A 15 "brother_ql_filter" /var/log/cups/error_log | tail -n 25
  ```
