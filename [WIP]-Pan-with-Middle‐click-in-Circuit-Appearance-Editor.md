The issue corresponds to feature request [#2437](https://github.com/logisim-evolution/logisim-evolution/issues/2437).

Logisim-evolution has two different editors: a schematic editor for circuits, and a circuit appearance editor where users can draw shapes. 

According to the issue, in the main schematic editor screen of Logisim-evolution, a user can click and drag the middle mouse button to pan the view. However, this panning behavior is inconsistent because it is not available within the Circuit Appearance Editor. 

Further testing revealed that panning was not implemented at all in the circuit appearance editor. Additionally, panning in the main editor includes directional arrows (N, W, E, S, NW, NE, SE, SW) pointing to out-of-view circuit components, as well as a center button to recenter the view on the canvas. We believe these features should also be implemented in the appearance editor.

## Requirements
Based on the issue description and an analysis of the source code's arrow-drawing logic, the following requirements were established:

* As a **user**, I want to use the middle mouse button to pan the view inside the Circuit Appearance Editor, matching the behavior of the main schematic editor, including the directional arrows and the center button.
* As a **developer**, I want the panning, zooming, and centering logic to be consolidated so it can be reused across different canvas areas without duplicating code.

## Design
The solution centers on refactoring existing code to make it modular and reusable. Instead of writing entirely new panning logic for the Appearance Editor, we extracted the existing, working logic from the main canvas.

However, there are differences in behavior between the two canvases, meaning not all logic could be extracted. The main canvas draws `Circuits.java` objects, while the appearance editor uses vectors to draw its shapes. Therefore, each canvas must implement its own specific logic to calculate the canvas bounds.

![class_diagram](https://github.com/user-attachments/assets/f832c247-08ba-4846-b96d-769ef208c5f4)

Because `Canvas` and `AppearanceCanvas` behave identically regarding this event flow, they are represented together as the "Editor Canvas".

![sequence_diagram](https://github.com/user-attachments/assets/1e5ac9fb-580e-47f9-9824-37bdf5f81510)

**1. Panning Flow (Steps 1–9)**
* When the user presses the middle mouse button, the canvas intercepts the event and passes it to the `CanvasPanZoomHelper`. 
* The helper flags `isPanning = true` and records the initial X/Y coordinates of the mouse and the scrollbars, effectively consuming the event so other drawing tools don't react.
* As the mouse is dragged, the helper dynamically calculates the delta (difference in position) and directly updates the `CanvasPane` scrollbars, moving the view.
* Releasing the button sets `isPanning = false`.

**2. Centering Flow (Steps 10–22)**
* When the user clicks the left mouse button, the helper checks if the click falls within the coordinates of the directional/center zoom button.
* If it hits the button, it darkens the button color to show active feedback and repaints the canvas.
* Upon releasing the click, the helper restores the button color and triggers the `centerAction` `Runnable` passed into it during initialization.
* This executes the `center()` method on the specific `Canvas` (or `AppearanceCanvas`).
* The canvas asks the helper to run the math (`getCenterScrollPosition()`) to find the exact coordinates needed to center its specific bounds (`proj.getCurrentCircuit().getBounds()` for the main canvas, or `getDrawingBounds()` for the appearance canvas).
* Finally, the canvas applies those coordinates to the `CanvasPane` scrollbars to jump the view to the center.

## Source Code
The [PR](https://github.com/logisim-evolution/logisim-evolution/pull/2534) includes 326 additions and 290 deletions across 3 files:

#### 1. Creation of `CanvasPanZoomHelper.java` (New File)
* **State Extraction:** The new class encapsulates the state required for panning (`panStartX`, `panStartY`, `panStartScrollX`, `panStartScrollY`, `isPanning`) and zooming (`zoomButtonColor`, `zoomButtonVisible`).
* **Constructor:** Accepts the `canvasTarget` (for repaints), `canvasPane` (for scrollbar manipulation), and a `centerAction` `Runnable` to execute when the center button is clicked.
* **Arrow and Button Drawing (`drawZoomAndArrows`):** Calculates which directional arrows (N, S, E, W, NE, NW, SE, SW) to draw based on the provided canvas bounds and the current viewport size, and draws the center zoom button if any components are out of view.
* **Centering Math (`getCenterScrollPosition`):** Calculates the exact X and Y coordinates needed to center the scrollbars based on the bounding box and zoom factor.
* **Event Handling (`processMouseEvent` & `processMouseMotionEvent`):** Intercepts middle-mouse clicks (or generic Mouse 2) to initiate and execute panning by directly updating the `CanvasPane` scrollbars. It also detects clicks on the center zoom button.

#### 2. Updates to `Canvas.java` (Main Schematic Editor)
* **Helper Integration:** Added a `CanvasPanZoomHelper panZoomHelper` field, which is initialized inside `setCanvasPane()` using `this::center` as the callback.
* **Refactored Centering:** The `center()` method was significantly simplified. It now passes the circuit bounds to `panZoomHelper.getCenterScrollPosition()` and applies the returned X and Y coordinates to the scrollbars.
* **Event Delegation:** `processMouseEvent()` and `processMouseMotionEvent()` were updated to pass events to the `panZoomHelper` first. If the helper processes the event (e.g., the user is panning), the method returns early, preventing standard selection/drawing tools from interfering.
* **Viewport Rendering:** Inside `MyViewport.paintContents()`, the manual calculations for arrow directions were completely removed. It now calls `panZoomHelper.drawZoomAndArrows()`.

#### 3. Updates to `AppearanceCanvas.java` (Circuit Appearance Editor)
* **Helper Integration:** Similar to the main canvas, a `CanvasPanZoomHelper panZoomHelper` field was added and initialized in `setCanvasPane()` with `this::center` as the callback.
* **Custom Centering:** The `center()` method now relies on `panZoomHelper.getCenterScrollPosition()`, using its own `getDrawingBounds()` method to calculate the bounds of the drawn vector shapes instead of circuit components.
* **Foreground Rendering:** Overrode `paintForeground()` to translate the graphics context to the visible rectangle and trigger `panZoomHelper.drawZoomAndArrows()`, bringing the directional arrows and center button to the appearance editor.
* **Event Delegation:** Added overrides for `processMouseEvent()` and `processMouseMotionEvent()` to intercept inputs and pass them to `panZoomHelper`, finally enabling middle-mouse drag panning in this editor.
