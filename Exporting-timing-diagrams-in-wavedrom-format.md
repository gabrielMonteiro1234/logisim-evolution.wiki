## The issue
The issue corresponds to the enhancement feature request [#1609](https://github.com/logisim-evolution/logisim-evolution/issues/1609) on the [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) GitHub repository. The chronogram (Timing Diagram) in Logisim-evolution is a crucial tool for visualizing the behavior of digital circuits over time. Before this issue was closed, users could only export these timing diagrams as static images (PNG, SVG, GIF, JPEG and TikZpicture). However, once exported as an image, the data becomes static and cannot be easily embedded, modified, or styled programmatically in external documentation tools.

The community requested the ability to export the simulated timing diagrams into the **WaveDrom format (.json)**. [WaveDrom](https://wavedrom.com/) is an industry-standard application that renders digital timing diagrams directly from JSON files. By exporting to this format, users can easily integrate their Logisim simulations into external documents while retaining the ability to modify colors, add annotations, or adjust the time scale without having to re-simulate the entire circuit.

## Requirements
Based on the issue description and the required workflow within the desktop application, the following requirement and corresponding acceptance criteria were established:

**As a user**, I want to be able to select "WaveDrom (*.json)" as an export format when saving a Chronogram (Timing Diagram), so that I can easily edit the output to create annotated documentation.

### Acceptance criteria

* Given a completed simulation in the Chronogram tab, when the user selects export, then "WaveDrom (*.json)" is an available option.

* The exported JSON file accurately reflects the exact logic states (0, 1, High-Z) generated during the simulation.

* Multi-bit data bus values are accurately represented and synchronized to the timeline.

It was also identified the following system constraint:

* **System Constraint**: The system must ensure that the WaveDrom export option is only processed if the user is actively viewing a Chronogram. Attempting to export a standard schematic circuit into a WaveDrom format should be prevented.

## Design of the fix

### High-Level Behavior:
The feature's workflow is strictly tied to the chronogram view. The following UML Activity Diagram illustrates the user journey, from simulating the circuit to exporting the file.

<img alt="activityDiagram" src="https://github.com/user-attachments/assets/e81af6d5-207e-4794-bbf7-f9d298aebf10" />

As illustrated, the core of this workflow relies on contextual validation. While users can freely navigate the workspace after a simulation, the system must perform an active check when the export menu is triggered. The WaveDrom export option is only populated if the Chronogram is the actively viewed tab, effectively preventing errors from attempting to export static schematics.

### Low-Level Architecture:
To achieve this behavior cleanly, a new format constant was introduced to the general export handler (**ExportImage.java**). To act as a defensive fail-safe, a base method was implemented in **PrintHandler.java** that triggers a warning dialog if a user somehow attempts to export a non-chronogram view to JSON.

The actual logic is executed inside **ChronoPanel.java**. When the export is triggered, the panel provides an anonymous implementation of the PrintHandler that overrides the base method. This overridden method directly accesses the Chronogram **Model** to retrieve temporal boundaries. It then iterates through each Signal using the inner **Signal.Iterator** class to step through the timeline and extract the exact logic values tick by tick.

<img alt="classDiagram" src="https://github.com/user-attachments/assets/0513998c-d14f-45f9-9a0a-f0557de1843a" />

The exact algorithm used to export these timing diagrams and format them into JSON (to be used by wavedrom) is detailed in the UML Sequence Diagram below.

<img  alt="sequenceDiagram" src="https://github.com/user-attachments/assets/be58ecca-69ad-45ee-a260-cb433fdf4c33" />

#### Sequence Diagram Breakdown
The sequence diagram above illustrates the complete execution flow of the WaveDrom export feature across the application's components. While the core extraction engine resides in **ChronoPanel.java**, the diagram maps the full end-to-end interaction starting from the user's input until the file exportation. The execution is divided into four main phases:

1. **Initialization and Context Routing**

The process begins when the user confirms the export from the GUI. The **PrintHandler** receives this request and routes it to the active context. Because the user is in the timing diagram view, the execution is successfully delegated to the **ChronoPanel** via its overridden **exportWaveDrom(dest)** method. The **ChronoPanel** then initializes the JSON structure by writing the opening **{"signal": [**. It then accesses the simulation **Model** to retrieve the temporal boundaries of the chronogram: the start time (t0), end time (t1), and the time step duration (timeScale). It also gets the number of signals that exist in the Model.


2. **Outer Loop: Signal Iteration**

The algorithm iterates over every Signal currently tracked by the model. For each signal, it prepares a new JSON object containing the signal's display name and an empty "wave" string. It then instantiates a Signal.Iterator starting at t0 to traverse that specific signal's history.


3. **Inner Loop: Time Traversal and Translation**

This is the core of the extraction engine. The iterator steps through the simulation timeline tick-by-tick (incrementing by timeScale) until it reaches t1. At each tick, the raw Logisim formatted value is retrieved and processed:

* **Syntax Translation:** The raw value is mapped to WaveDrom characters. Logic LOW and HIGH become 0 and 1 respectively. Error or uninitialized states (like E, U, x) are mapped to the WaveDrom error character x. Multi-bit bus data is mapped to 2, and the literal string value is temporarily saved to a dataList array.

* **State Compression:** To prevent excessively large JSON files and unreadable diagrams, a compression check is applied. If the current translated character and underlying value are identical to the character on the previous time tick, the code simply appends a . (period) to the wave string. This instructs WaveDrom to horizontally stretch the previous state without drawing a new transition.

4. **Finalization**

Once the timeline for a signal is fully traversed, the accumulated **"wave"** string is written to the file. If the signal was a **multi-bit bus** (meaning the dataList is not empty), the array of literal values is formatted as a JSON array (**e.g: "data": ["0010", "0011"]**) and appended to the object. It does the same for all other existing signals.

Finally, the main JSON array is closed, the file is saved to the destination path, and the UI confirms the successful export back to the user.

## Source code files
The source files modified to resolve this issue were:

* src/main/java/com/cburch/logisim/gui/main/ExportImage.java - Added the WaveDrom format constant.

* src/main/java/com/cburch/logisim/gui/menu/PrintHandler.java - Added the GUI file filter and the base fail-safe export method.

* src/main/java/com/cburch/logisim/gui/chrono/ChronoPanel.java - Overrode the export method to implement the JSON extraction algorithm.


## Fix source code

The fix utilizes standard Java file writing and string manipulation features. First, the new format was registered in the **ExportImage** configuration:

```java
  public static final int FORMAT_GIF = 0;
  public static final int FORMAT_PNG = 1;
  public static final int FORMAT_JPG = 2;
  public static final int FORMAT_TIKZ = 3;
  public static final int FORMAT_SVG = 4;
  public static final int FORMAT_WAVEDROM = 5;

 public static ImageFileFilter getFilter(int fmt) {
    switch (fmt) {
      case FORMAT_GIF:
        return new ImageFileFilter(fmt, S.getter("exportGifFilter"), new String[] {"gif"});
      case FORMAT_PNG:
        return new ImageFileFilter(fmt, S.getter("exportPngFilter"), new String[] {"png"});
      case FORMAT_JPG:
        return new ImageFileFilter(
            fmt,
            S.getter("exportJpgFilter"),
            new String[] {"jpg", "jpeg", "jpe", "jfi", "jfif", "jfi"});
      case FORMAT_TIKZ:
        return new ImageFileFilter(fmt, S.getter("exportTikZFilter"), new String[] {"tex"});
      case FORMAT_SVG:
        return new ImageFileFilter(fmt, S.getter("exportSvgFilter"), new String[] {"svg"});
      case FORMAT_WAVEDROM:
        return new ImageFileFilter(fmt, S.getter("exportWaveDromFilter"), new String[] {"json"});
      default:
        logger.error("Unexpected image format; aborted!");
        return null;
    }
  }

```
As shown in the changes above, a new constant **FORMAT_WAVEDROM = 5** was added. Additionally, the **getFilter** method was updated to handle this new format case by returning an **ImageFileFilter** configured specifically for .json files.

To ensure this new format appears correctly in the application's file save dialog, the filter requires a display string. Instead of hardcoding the text into the Java class, the implementation respects the application's internationalization architecture by using **S.getter("exportWaveDromFilter")** to dynamically fetch the localized string from the **resource bundle**.

<img  alt="{8AD983AA-D804-43A9-B99F-17DC9FC4FA6E}" src="https://github.com/user-attachments/assets/3b6144f1-a7e9-4e44-9ad4-3b2b2f138798" />

In **PrintHandler.java**, a fail-safe method was added to ensure the application does not crash if somehow the export is invoked outside of the Timing Diagram context:

```java
 public void exportImage() {
    ImageFileFilter[] filters = {
      ExportImage.getFilter(ExportImage.FORMAT_PNG),
      ExportImage.getFilter(ExportImage.FORMAT_GIF),
      ExportImage.getFilter(ExportImage.FORMAT_JPG),
      ExportImage.getFilter(ExportImage.FORMAT_TIKZ),
      ExportImage.getFilter(ExportImage.FORMAT_SVG),
      ExportImage.getFilter(ExportImage.FORMAT_WAVEDROM)
    };
    // ...
      if (!ff.accept(dest)) {
      if (ff == filters[0]) dest = new File(dest + ".png");
      else if (ff == filters[1]) dest = new File(dest + ".gif");
      else if (ff == filters[2]) dest = new File(dest + ".jpg");
      else if (ff == filters[3]) dest = new File(dest + ".tex");
      else if (ff == filters[4]) dest = new File(dest + ".svg");
      else if (ff == filters[5]) dest = new File(dest + ".json");

    }
    //...
     final var fmt =
            (ff == filters[0] ? ExportImage.FORMAT_PNG
                    : ff == filters[1] ? ExportImage.FORMAT_GIF
                    : ff == filters[2] ? ExportImage.FORMAT_JPG
                    : ff == filters[3] ? ExportImage.FORMAT_TIKZ
                    : ff == filters[4] ? ExportImage.FORMAT_SVG
                    : ff == filters[5] ? ExportImage.FORMAT_WAVEDROM : ExportImage.FORMAT_SVG);
    exportImage(dest, fmt);
 }
 public void exportImage(File dest, int fmt) {
    final var d = getExportImageSize();
    if (d == null) {
      showErr("couldNotCreateImage");
      return;
    }
    if (fmt == ExportImage.FORMAT_WAVEDROM) {
      exportWaveDrom(dest);
      return;
    }
    //...
 }
 public void exportWaveDrom(File dest) {
    OptionPane.showMessageDialog(
            KeyboardFocusManager.getCurrentKeyboardFocusManager().getActiveWindow(),
            "WaveDrom export is only supported for Timing Diagrams.",
            "Unsupported Format",
            OptionPane.WARNING_MESSAGE);
  }

```


The core data processing occurs in the overridden **exportWaveDrom** method within **ChronoPanel.java**. The system iterates through the simulation time steps based on the model's timeScale. During each tick, Logisim values are translated into WaveDrom syntax (0, 1, 2, x).

Crucially, a state-compression loop is implemented to optimize the output. If a signal's value does not change between ticks, a . (period) is appended to the wave string instead of repeating the value. This instructs the WaveDrom engine to stretch the previous state horizontally, preventing visual glitches and drastically reducing file size.

```java
 @Override
        public void exportWaveDrom(File dest) {
          try (PrintWriter writer = new PrintWriter(dest, StandardCharsets.UTF_8)) {
            writer.println("{");
            writer.println("  \"signal\": [");

            final var t0 = model.getStartTime();
            final var t1 = model.getEndTime();
            final var timeScale = model.getTimeScale();
            final var numSignals = model.getSignalCount();

            for (int i = 0; i < numSignals; i++) {
              final var signal = model.getSignal(i);
              writer.print("    { \"name\": \"" + signal.info.getDisplayName() + "\", \"wave\": \"");

              final var cur = signal.new Iterator(t0);
              final var wave = new StringBuilder();
              final var dataList = new ArrayList<String>();

              String lastWChar = "";
              String lastValStr = "";

              for (long t = t0; t <= t1; t += timeScale) {

                while (cur.value != null && (cur.time + cur.duration <= t)) {
                  if (!cur.advance()) break;
                }

                final var v = (cur.value != null) ? cur.getFormattedValue() : "x";
                String wChar;
                String wData = null;

                if (v.contains("E") || v.contains("x") || v.contains("U")) {
                  wChar = "x";
                } else if (v.equals(signal.getFormattedMinValue())) {
                  wChar = "0";
                } else if (v.equals(signal.getFormattedMaxValue())) {
                  wChar = "1";
                } else {
                  wChar = "2";
                  wData = v;
                }

                if (wChar.equals(lastWChar) && v.equals(lastValStr)) {
                  wave.append(".");
                } else {
                  wave.append(wChar);
                  if (wData != null) dataList.add(wData);
                  lastWChar = wChar;
                  lastValStr = v;
                }
              }

              writer.print(wave.toString() + "\"");

              if (!dataList.isEmpty()) {
                writer.print(", \"data\": [");
                for (int d = 0; d < dataList.size(); d++) {
                  writer.print("\"" + dataList.get(d) + "\"");
                  if (d < dataList.size() - 1) writer.print(", ");
                }
                writer.print("]");
              }

              if (i < numSignals - 1) {
                writer.println(" },");
              } else {
                writer.println(" }");
              }
            }

            writer.println("  ]");
            writer.println("}");
          } catch (Exception e) {
            e.printStackTrace();
          }
        }
```


Finally, the generated strings and corresponding dataList arrays (used to populate bus values) are written directly to the .json destination file using a PrintWriter.

## Demonstration of the feature

**Creation of the timing diagram**

<img alt="{B31CB9B2-5995-4229-8735-8DF378837573}" src="https://github.com/user-attachments/assets/a7538dfd-de47-4742-a7f5-610fdc046ef9" />

**Simulation of the timing diagram**

<img alt="{6050E9BB-087B-4FCA-B3C3-CDBF7BD4A6D3}" src="https://github.com/user-attachments/assets/2dd4c30a-5dbf-4672-a718-64559b5355b8" />

**Exportation of the timing diagram**

<img alt="{147874FC-948E-48AA-814F-0383EC0ECCD7}" src="https://github.com/user-attachments/assets/66418293-b48e-44de-87b8-ebf51aa1d2d3" />

**Results on the wavedrom app**

<img alt="{518C2706-AA3A-4EEA-9873-9821F3AF6E78}" src="https://github.com/user-attachments/assets/38cca85e-9fe1-4efb-89e7-7f3a95d26eb7" />


## Submit the fix

The fix was submitted as a Pull Request to the main Logisim-evolution repository. After successfully passing all CI/CD pipelines, including **Checkstyle linter** validations for **Google Java Style** compliance, the implementation was reviewed and accepted by the core maintainers.
The pull request can be found at https://github.com/logisim-evolution/logisim-evolution/pull/2524.
