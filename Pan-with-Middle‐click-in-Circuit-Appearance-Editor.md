The issue corresponds to feature request [#2437](https://github.com/logisim-evolution/logisim-evolution/issues/2437).

Logisim-evolution has two different editors: a schematic editor for circuits, and a circuit appearance editor where users can draw shapes. 

According to the issue, in the main schematic editor screen of Logisim-evolution, a user can click and drag the middle mouse button to pan the view. However, this panning behavior is inconsistent because it is not available within the Circuit Appearance Editor. 

Further testing revealed that panning was not implemented at all in the circuit appearance editor. Additionally, panning in the main editor includes directional arrows (N, W, E, S, NW, NE, SE, SW) pointing to out-of-view circuit components, as well as a center button to recenter the view on the canvas. We believe these features should also be implemented in the appearance editor.

### Requirements
Based on the issue description and an analysis of the source code's arrow-drawing logic, the following requirements were established:

* **As a user**, I want to use the middle mouse button to pan the view inside the Circuit Appearance Editor, matching the behavior of the main schematic editor, including the directional arrows and the center button.
* **As a developer**, I want the panning, zooming, and centering logic to be consolidated so it can be reused across different canvas areas without duplicating code.

### Source Code Files
The [PR](https://github.com/logisim-evolution/logisim-evolution/pull/2534) includes 326 additions and 290 deletions across 3 files. The architectural changes involve:

* **`CanvasPanZoomHelper` (New Utility Class):** A new file created to hold the extracted manual panning, zooming, center point math, and arrow-drawing logic.
* **`AppearanceCanvas`:** Updated to utilize the new `CanvasPanZoomHelper` class.
* **Main `Canvas`:** Modified to remove the hardcoded panning and zooming logic, delegating it to the new helper class instead.

### Design
The solution centers on refactoring existing code to make it modular and reusable. Instead of writing entirely new panning logic for the Appearance Editor, we extracted the existing, working logic from the main canvas.

However, there are differences in behavior between the two canvases, meaning not all logic could be extracted. The main canvas draws `Circuits.java` objects, while the appearance editor uses vectors to draw its shapes. Therefore, each canvas must implement its own specific logic to calculate the canvas bounds.
