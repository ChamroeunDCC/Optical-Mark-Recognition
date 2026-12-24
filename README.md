# OMR Grader — User Guideline

**Optical Mark Recognition (OMR) System** — a Java Swing desktop app that grades
multiple-choice bubble sheets from a photo.
Course: Digital Image Processing and Analysis · Student: Dara Cheychamroeun · Royal University of Phnom Penh

It uses only standard Java (no OpenCV, no machine learning, no extra libraries).

---

## 1. What you need

| Item | Requirement |
|---|---|
| Java | JDK 11 or newer (tested with JDK 17) — check with `java -version` and `javac -version` |
| Computer | Windows, macOS or Linux with a screen (it is a desktop app) |
| Printer (optional) | Only for testing with a real printed sheet |

## 2. Run the program

### Option A: Command line
**Windows (Command Prompt):**
```bat
cd OMRGrader
dir /s /b src\*.java > sources.txt
javac -d out @sources.txt
java -cp out com.dip.omr.Main
```
**macOS / Linux:**
```bash
cd OMRGrader
javac -d out $(find src -name "*.java")
java -cp out com.dip.omr.Main
```

### Option B: IntelliJ IDEA or Eclipse
1. Open the `OMRGrader` folder as a Java project.
2. Mark `src/main/java` as the **Sources Root**.
3. Run the class `com.dip.omr.Main`.

The window title is **Optical Mark Recognition (OMR) - Bubble Answer Sheet Grader**.

## 3. Quick start (2 minutes, no printer)

1. Leave the default settings (20 questions, 4 choices, key `CCDABBCDCADBADCCADAB`) and click **Apply Configuration**.
2. Click **Generate Sample Filled+Photographed Sheet (for testing)**.
3. Click **Run OMR: Detect + Warp + Grade**.
4. The graded sheet appears on the right and the score appears under **Results**.

## 4. Step-by-step guide

### Step 1: Set the exam (top bar)
| Field | Meaning |
|---|---|
| Questions | Number of questions (1–100) |
| Choices per question | Number of choices (2–6, meaning A to F) |
| Answer Key | One letter per question, for example `ABCD...` (length must equal Questions) |

Click **Apply Configuration** after any change.

### Step 2: Get a sheet (right panel, "1. Get a Sheet")
| Button | What it does |
|---|---|
| **Generate Blank Template (to print)** | Saves a printable blank answer sheet (PNG) |
| **Generate Sample Filled+Photographed Sheet (for testing)** | Creates a test sheet with a simulated photo and loads it |
| **Load Photo of a Filled Sheet...** | Opens your own photo or scan (`.jpg`, `.jpeg`, `.png`, `.bmp`) |

### Step 3: Grade ("2. Grade")
Click **Run OMR: Detect + Warp + Grade**. The program finds the 4 corner markers, straightens the
sheet, reads every bubble and grades it.

### Step 4: Read the results ("3. Results")
- **Left panel:** the loaded photo. **Right panel:** the straightened, graded sheet.
- **Green ring** = the correct answer. **Red ring** = the student's wrong mark.
- **`-`** in the table = blank answer. **`*`** = multiple or unclear marks.
- The table shows Question, Detected, Correct and Result, with the score above it.

### Step 5: Export
Click **Export Results to CSV...** to save the table as a `.csv` file (opens in Excel).

## 5. Using a real printed sheet

1. Click **Generate Blank Template (to print)** and save the PNG.
2. Print on A4 at **100% scale** (not "fit to page"). All **4 black corner squares** must print.
3. Fill each chosen bubble **completely** with a dark pen or pencil. One mark per question.
4. Photograph the sheet on a plain surface with even light. **All 4 corners must be in the photo.**
5. In the app, use the **same Questions and Choices** as the printed sheet, enter the answer key,
   click **Load Photo of a Filled Sheet...**, then **Run OMR**.

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `javac` is not recognized | Install a JDK (not only a JRE) and make sure it is on your PATH |
| Program behaves like an old version | Delete the `out` folder (or *Rebuild Project* in the IDE) and run again |
| "Could not find corner markers" or unreadable sheet | Make sure all 4 black squares are visible and not cut off, covered or blurred; retake the photo with even light |
| Many answers wrong or shifted | The Questions and Choices in the app must match the printed sheet; reprint at 100% scale and do not edit the sheet image |
| Light pencil marks show as blank (`-`) | Fill the bubbles darker and completely |
| Two marks on one question show `*` | Erase the extra mark; only one bubble per question |
| Answer key error message | The key must have exactly as many letters as Questions, using only the available choices |

## 7. Folder structure

```
OMRGrader/
  README.md
  src/main/java/com/dip/omr/
    Main.java                       Starts the program
    ui/MainFrame.java               Window and buttons
    model/ExamConfig.java           Questions, choices, answer key
    model/GradingResult.java        Results for each question and the sheet
    core/BubbleGridLayout.java      Positions of markers and bubbles
    core/ImageOps.java              Grayscale, thresholds, flood fill, bilinear sampling
    core/PerspectiveTransform.java  Homography (DLT) and warping
    core/SheetGenerator.java        Blank and sample sheets
    core/OMRGrader.java             Corner detection, warping, bubble scoring
```

## 8. How it works (short)

Photo → grayscale → dark threshold (< 100) → flood fill finds the 4 corner markers →
homography (DLT) → bilinear warp to a flat 1000 × 1400 sheet → Otsu threshold →
bubble ink density → answer (blank if best fill < 0.35, unclear if top two within 0.12) → score.

More detail, formulas and test results: see `README_detailed.md`.

## 9. Limitations

- Needs all 4 printed corner markers visible; it does not detect page edges.
- Thresholds (0.35 and 0.12) were tuned on a limited number of sheets.
- No shadow or lighting correction yet.
