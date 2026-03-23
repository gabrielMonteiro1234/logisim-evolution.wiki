## The issue
The issue corresponds to the enhancement feature request [#1609](https://github.com/logisim-evolution/logisim-evolution/issues/1609) on the [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) GitHub repository. The chronogram (Timing Diagram) in Logisim-evolution is a crucial tool for visualizing the behavior of digital circuits over time. Currently, users can only export these timing diagrams as static images (PNG, SVG, GIF, JPEG and TicZpicture). However, once exported as an image, the data becomes static and cannot be easily embedded, modified, or styled programmatically in external documentation tools.

The community requested the ability to export the simulated timing diagrams into the **WaveDrom format (.json)**. [WaveDrom](https://wavedrom.com/) is an industry-standard application that renders digital timing diagrams directly from JSON text files. By exporting to this format, users can easily integrate their Logisim simulations into external documents while retaining the ability to modify colors, add annotations, or adjust the time scale without having to re-simulate the entire circuit.

## Requirements
Based on the issue description and the required workflow within the desktop application, the following requirements were established:
* **As a user**, I want to be able to build a logic circuit, run a simulation to record signal changes over time, and export that specific simulation data.

* **As a user**, when I am in the Chronogram (Timing Diagram) tab and choose to export the view, I want to select "WaveDrom (*.json)" as an available file format.

* **As a user**, I expect the exported JSON file to accurately reflect the exact logic states (0, 1, High-Z) and data bus values generated during the simulation, preserving timeline synchronization.

It was also identified the following system constraint:

* **System Constraint**: The system must ensure that the WaveDrom export option is only processed if the user is actively viewing a Chronogram. Attempting to export a standard schematic circuit into a WaveDrom format should be prevented.

## Design of the fix
To fulfill the established requirements, the solution leverages Object-Oriented principles to safely extend the application's existing export pipeline.

### High-Level Behavior:
The feature's workflow is strictly tied to the chronogram view. The following UML Activity Diagram illustrates the user journey, from simulating the circuit to exporting the file.

<img width="445" height="533" alt="activityDiagram" src="https://github.com/user-attachments/assets/7dfbce19-e7ad-4df6-a6b5-3d52b69355e1" />

### Low-Level Architecture:
To achieve this behavior cleanly, an Object-Oriented approach was taken by leveraging inheritance. A new format constant was introduced to the general export handler (**ExportImage.java**). To act as a defensive fail-safe, a base method was implemented in **PrintHandler.java** that triggers a warning dialog if a user somehow attempts to export a non-chronogram view to JSON.

The actual logic was implemented by overriding this method inside **ChronoPanel.java**. This overridden method directly accesses the Chronogram **Model** to retrieve temporal boundaries. It then iterates through each Signal using the inner **Signal.Iterator** class to step through the timeline and extract the exact logic values tick by tick.

<img width="733" height="571" alt="classDiagram" src="https://github.com/user-attachments/assets/ab200043-3bfe-4524-8d17-73ebdc79f180" />

The exact algorithm used to export these timing diagrams and format them into JSON (to be used by wavedrom) is detailed in the UML Sequence Diagram below.

<img width="747" height="702" alt="sequenceDiagram" src="https://github.com/user-attachments/assets/be58ecca-69ad-45ee-a260-cb433fdf4c33" />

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

<img width="1104" height="600" alt="{D1A3C90D-A659-4EF5-969B-152879B43F41}" src="https://github.com/user-attachments/assets/7d1114e4-41c6-4cdd-b62a-813bec98bc14" />

As shown in the changes above, a new constant **FORMAT_WAVEDROM = 5** was added. Additionally, the **getFilter** method was updated to handle this new format case by returning an **ImageFileFilter** configured specifically for .json files.

To ensure this new format appears correctly in the application's file save dialog, the filter requires a display string. Instead of hardcoding the text into the Java class, the implementation respects the application's internationalization architecture by using **S.getter("exportWaveDromFilter")** to dynamically fetch the localized string from the **resource bundle**.

<img width="1460" height="723" alt="{8AD983AA-D804-43A9-B99F-17DC9FC4FA6E}" src="https://github.com/user-attachments/assets/3b6144f1-a7e9-4e44-9ad4-3b2b2f138798" />

In **PrintHandler.java**, a fail-safe method was added to ensure the application does not crash if somehow the export is invoked outside of the Timing Diagram context:

<img width="1071" height="706" alt="{8E37DB8A-B223-4D43-ADA6-73DCA25C51CE}" src="https://github.com/user-attachments/assets/58dc1fd1-f0c7-4579-879f-3bc50f65e01c" />
<img width="1258" height="551" alt="{7BA37F2C-0011-4DFB-9FB3-686A8E733D2A}" src="https://github.com/user-attachments/assets/9ffe405f-a2cd-4287-be92-5cee0c664ed3" />
<img width="1248" height="687" alt="{3C823773-B228-4207-AF41-D6FFC4B4E119}" src="https://github.com/user-attachments/assets/13836245-0eb9-4b83-89aa-7a0f46b2c1a3" />

The core data processing occurs in the overridden **exportWaveDrom** method within **ChronoPanel.java**. The system iterates through the simulation time steps based on the model's timeScale. During each tick, Logisim values are translated into WaveDrom syntax (0, 1, 2, x).

Crucially, a state-compression loop is implemented to optimize the output. If a signal's value does not change between ticks, a . (period) is appended to the wave string instead of repeating the value. This instructs the WaveDrom engine to stretch the previous state horizontally, preventing visual glitches and drastically reducing file size.

<img width="1164" height="773" alt="{B92B4E15-9C8B-4E80-981C-DF16E9564A91}" src="https://github.com/user-attachments/assets/b7854a00-33ee-4988-ac2a-e437fbbe481a" />
<img width="1032" height="735" alt="{C6A4A3A1-5E15-4500-B888-FE83C24D436C}" src="https://github.com/user-attachments/assets/c0ae7c2a-1dc1-4712-97a5-8368d1021044" />
<img width="1089" height="769" alt="{3812706C-7BE3-499D-BC49-F67DF47F1729}" src="https://github.com/user-attachments/assets/e487c2b1-469b-416a-8595-ffa6dd6cb797" />
<img width="1069" height="239" alt="{E800A796-BCC8-471A-93CA-459107959F63}" src="https://github.com/user-attachments/assets/72f0c79f-e4a2-4bd6-a1ff-6e84a2a46707" />

Finally, the generated strings and corresponding dataList arrays (used to populate bus values) are written directly to the .json destination file using a PrintWriter.

## Submit the fix

The fix was submitted as a Pull Request to the main Logisim-evolution repository. After successfully passing all CI/CD pipelines, including **Checkstyle linter** validations for **Google Java Style** compliance, the implementation was reviewed and accepted by the core maintainers.
The pull request can be found at https://github.com/logisim-evolution/logisim-evolution/pull/2524.
