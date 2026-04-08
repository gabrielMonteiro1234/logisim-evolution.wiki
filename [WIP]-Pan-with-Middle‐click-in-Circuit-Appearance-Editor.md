The issue corresponds to feature request [#2437](https://github.com/logisim-evolution/logisim-evolution/issues/2437).

Logisim-evolution has two different editors: a schematic editor for circuits, and a circuit appearance editor where users can draw shapes. 

According to the issue, in the main schematic editor screen of Logisim-evolution, a user can click and drag the middle mouse button to pan the view. However, this panning behavior is inconsistent because it is not available within the Circuit Appearance Editor. 

Further testing revealed that panning was not implemented at all in the circuit appearance editor. Additionally, panning in the main editor includes directional arrows (N, W, E, S, NW, NE, SE, SW) pointing to out-of-view circuit components, as well as a center button to recenter the view on the canvas. It was considered necessary to implement these features in the appearance editor as well.

## Requirements
Based on the issue description and an analysis of the source code's arrow-drawing logic, the following requirements were established:

* As a **user**, I want to use the middle mouse button to pan the view inside the Circuit Appearance Editor, matching the behavior of the main schematic editor, including the directional arrows and the center button.
* As a **developer**, I want the panning, zooming, and centering logic to be consolidated so it can be reused across different canvas areas without duplicating code.

## Design
The solution centers on refactoring existing code to make it modular and reusable. Instead of writing entirely new panning logic for the Appearance Editor, the existing, working logic was extracted from the main canvas.

However, there are differences in behavior between the two canvases, meaning not all logic could be extracted. The main canvas draws `Circuits.java` objects, while the appearance editor uses vectors to draw its shapes. Therefore, each canvas must implement its own specific logic to calculate the canvas bounds.

The following class diagram outlines both canvas classes and methods responsible for panning and zooming. It is a simplified representation due to the extensive size and complexity of these classes.

#### Class diagram
![class_diagram](https://github.com/user-attachments/assets/f832c247-08ba-4846-b96d-769ef208c5f4)

The following sequence diagrams illustrate the step-by-step runtime interactions between the user, the editor canvas, and the newly implemented `CanvasPanZoomHelper`. Because both the main `Canvas` and the `AppearanceCanvas` follow the exact same event delegation pattern, they are represented together as a single "Editor Canvas" participant for clarity.

#### **Panning Sequence Diagram**

![sequence_diagram_panning](https://github.com/user-attachments/assets/ed3d7e4d-9182-448c-9d77-ff0ced5f3063)

* When the user presses the middle mouse button, the canvas intercepts the event and passes it to the `CanvasPanZoomHelper`. 
* The helper flags `isPanning = true` and records the initial X/Y coordinates of the mouse and the scrollbars, effectively consuming the event so other drawing tools don't react.
* As the mouse is dragged, the helper dynamically calculates the delta (difference in position) and directly updates the `CanvasPane` scrollbars, moving the view.
* Releasing the button sets `isPanning = false`.

#### **Centering Sequence Diagram**

![sequence_diagram_center](https://github.com/user-attachments/assets/77b854de-c28c-4023-ba91-91bbdec0b599)

* When the user clicks the left mouse button, the helper checks if the click falls within the coordinates of the directional/center zoom button.
* If it hits the button, it darkens the button color to show active feedback and repaints the canvas.
* Upon releasing the click, the helper restores the button color and triggers the `centerAction` `Runnable` passed into it during initialization.
* This executes the `center()` method on the specific `Canvas` (or `AppearanceCanvas`).
* The canvas asks the helper to run the math (`getCenterScrollPosition()`) to find the exact coordinates needed to center its specific bounds (`proj.getCurrentCircuit().getBounds()` for the main canvas, or `getDrawingBounds()` for the appearance canvas).
* Finally, the canvas applies those coordinates to the `CanvasPane` scrollbars to jump the view to the center.

## Source Code
The [PR](https://github.com/logisim-evolution/logisim-evolution/pull/2543) includes 326 additions and 290 deletions across 3 files:

#### Creation of `CanvasPanZoomHelper.java` (New File)
* **State Extraction:** The new class encapsulates the state required for panning (`panStartX`, `panStartY`, `panStartScrollX`, `panStartScrollY`, `isPanning`) and zooming (`zoomButtonColor`, `zoomButtonVisible`).
* **Constructor:** Accepts the `canvasTarget` (for repaints), `canvasPane` (for scrollbar manipulation), and a `centerAction` `Runnable` to execute when the center button is clicked.
* **Arrow and Button Drawing (`drawZoomAndArrows`):** Calculates which directional arrows (N, S, E, W, NE, NW, SE, SW) to draw based on the provided canvas bounds and the current viewport size, and draws the center zoom button if any components are out of view.
* **Centering Math (`getCenterScrollPosition`):** Calculates the exact X and Y coordinates needed to center the scrollbars based on the bounding box and zoom factor.

```java
public Point getCenterScrollPosition(Bounds bounds, Dimension viewportSize, double zoomFactor) {
  if (bounds.getHeight() == 0 || bounds.getWidth() == 0) return new Point(0, 0);

  int xPos = (int) Math.round(bounds.getX() * zoomFactor 
               - (viewportSize.getWidth() - bounds.getWidth() * zoomFactor) / 2);
  int yPos = (int) Math.round(bounds.getY() * zoomFactor 
               - (viewportSize.getHeight() - bounds.getHeight() * zoomFactor) / 2);

  return new Point(xPos, yPos);
}
```

* **Event Handling (`processMouseEvent` & `processMouseMotionEvent`):** Intercepts middle-mouse clicks (or generic Mouse 2) to initiate and execute panning by directly updating the `CanvasPane` scrollbars. It also detects clicks on the center zoom button.

```java
public boolean processMouseEvent(MouseEvent e, double unscaledX, double unscaledY) {
  if (e.getButton() == MouseEvent.BUTTON1 && zoomButtonVisible) {
    if (autoZoomButtonClicked(canvasPane.getViewport().getSize(), unscaledX, unscaledY)) {
      if (e.getID() == MouseEvent.MOUSE_PRESSED) {
        zoomButtonColor = DEFAULT_ZOOM_BUTTON_COLOR.darker();
        canvasTarget.repaint();
        e.consume();
        return true;
      } else if (e.getID() == MouseEvent.MOUSE_RELEASED) {
        zoomButtonColor = DEFAULT_ZOOM_BUTTON_COLOR;
        centerAction.run();
        canvasTarget.repaint();
        e.consume();
        return true;
      }
    }
  }

  if (e.getID() == MouseEvent.MOUSE_RELEASED && zoomButtonColor != DEFAULT_ZOOM_BUTTON_COLOR) {
    zoomButtonColor = DEFAULT_ZOOM_BUTTON_COLOR;
    canvasTarget.repaint();
  }

  if (e.getButton() == MouseEvent.BUTTON2 || SwingUtilities.isMiddleMouseButton(e)) {
    if (e.getID() == MouseEvent.MOUSE_PRESSED) {
      isPanning = true;
      panStartX = e.getXOnScreen();
      panStartY = e.getYOnScreen();
      if (canvasPane != null) {
        panStartScrollX = canvasPane.getHorizontalScrollBar().getValue();
        panStartScrollY = canvasPane.getVerticalScrollBar().getValue();
      }
      e.consume();
      return true;
    } else if (e.getID() == MouseEvent.MOUSE_RELEASED) {
      isPanning = false;
      e.consume();
      return true;
    }
  }
  return false;
}

public boolean processMouseMotionEvent(MouseEvent e) {
  if (isPanning && e.getID() == MouseEvent.MOUSE_DRAGGED) {
    int dx = e.getXOnScreen() - panStartX;
    int dy = e.getYOnScreen() - panStartY;

    if (canvasPane != null) {
      canvasPane.getHorizontalScrollBar().setValue(panStartScrollX - dx);
      canvasPane.getVerticalScrollBar().setValue(panStartScrollY - dy);
    }
    e.consume();
    return true; 
  }
  return false;
}
```

#### Updates to `Canvas.java` (Main Schematic Editor)
* **Helper Integration:** Added a `CanvasPanZoomHelper panZoomHelper` field, which is initialized inside `setCanvasPane()` using `this::center` as the callback.
* **Refactored Centering:** The `center()` method was significantly simplified. It now passes the circuit bounds to `panZoomHelper.getCenterScrollPosition()` and applies the returned X and Y coordinates to the scrollbars.

```java
@Override
public void center() {
  final var g = getGraphics();
  final var bounds = (g != null) ? proj.getCurrentCircuit().getBounds(g) : proj.getCurrentCircuit().getBounds();

  Point centerPos = panZoomHelper.getCenterScrollPosition(
        bounds, canvasPane.getViewport().getSize(), getZoomFactor());
  setScrollBar(centerPos.x, centerPos.y);
}
```

* **Event Delegation:** `processMouseEvent()` and `processMouseMotionEvent()` were updated to pass events to the `panZoomHelper` first. If the helper processes the event (e.g., the user is panning), the method returns early, preventing standard selection/drawing tools from interfering.

```java
@Override
protected void processMouseEvent(final MouseEvent e) {
  Rectangle visRect = getVisibleRect();
  double unscaledX = e.getX() - visRect.x;
  double unscaledY = e.getY() - visRect.y;

  if (panZoomHelper.processMouseEvent(e, unscaledX, unscaledY)) {
    return;
  }
  repairMouseEvent(e);
  super.processMouseEvent(e);
}

@Override
protected void processMouseMotionEvent(final MouseEvent e) {
  if (panZoomHelper.processMouseMotionEvent(e)) {
    return;
  }
  repairMouseEvent(e);
  super.processMouseMotionEvent(e);
}
```

* **Viewport Rendering:** Inside `MyViewport.paintContents()`, the manual calculations for arrow directions were completely removed. It now calls `panZoomHelper.drawZoomAndArrows()`.

```java
void paintContents(Graphics g) {
  // ...
  if (canvasPane != null && panZoomHelper != null) {
    final var gMain = Canvas.this.getGraphics();
    final var bds = (gMain != null)
        ? proj.getCurrentCircuit().getBounds(gMain)
        : proj.getCurrentCircuit().getBounds();
    panZoomHelper.drawZoomAndArrows(g, sz, bds, getViewableBaseRect(), getZoomFactor());
  }
  // ...
}
```

#### Updates to `AppearanceCanvas.java` (Circuit Appearance Editor)
* **Helper Integration:** Similar to the main canvas, a `CanvasPanZoomHelper panZoomHelper` field was added and initialized in `setCanvasPane()` with `this::center` as the callback.
* **Custom Centering:** The `center()` method now relies on `panZoomHelper.getCenterScrollPosition()`, using its own `getDrawingBounds()` method to calculate the bounds of the drawn vector shapes instead of circuit components.

```java
@Override
public void center() {
  Bounds bounds = getDrawingBounds();

  Point centerPos = panZoomHelper.getCenterScrollPosition(
      bounds, canvasPane.getViewport().getSize(), getZoomFactor());

  canvasPane.getHorizontalScrollBar().setValue(centerPos.x);
  canvasPane.getVerticalScrollBar().setValue(centerPos.y);
}
```

* **Foreground Rendering:** Overrode `paintForeground()` to translate the graphics context to the visible rectangle and trigger `panZoomHelper.drawZoomAndArrows()`, bringing the directional arrows and center button to the appearance editor.

```java
@Override
protected void paintForeground(Graphics g) {
  // ...
  Rectangle vis = getVisibleRect();
  Graphics gVis = g.create();
  gVis.translate(vis.x, vis.y);

  Bounds bds = getDrawingBounds();
  Rectangle viewableBase = canvasPane.getViewport().getViewRect();

  panZoomHelper.drawZoomAndArrows(gVis, vis.getSize(), bds, viewableBase, zoom);
  gVis.dispose();
}
```

* **Event Delegation:** Added overrides for `processMouseEvent()` and `processMouseMotionEvent()` to intercept inputs and pass them to `panZoomHelper`, finally enabling middle-mouse drag panning in this editor.

## Pull Request and Merge

The fix was submitted as a [Pull Request](https://github.com/logisim-evolution/logisim-evolution/pull/2543) to the main branch, as per the [contributing guidelines](https://github.com/logisim-evolution/logisim-evolution/blob/main/docs/developers.md#how-to-contribute).
After successfully passing the CI/CD pipeline, with a Checkstyle linter validations for Google Java Style compliance, the implementation was reviewed and accepted by the core maintainer [Dr. Theo Kluter (BFH-ktt1)](https://github.com/BFH-ktt1).

## Future Steps: Architectural Improvements

*The following architectural improvements are proposed for future consideration and are outside the scope of the current issue ([#2437](https://github.com/logisim-evolution/logisim-evolution/issues/2437)). The current [PR](https://github.com/logisim-evolution/logisim-evolution/pull/2543) successfully resolves the immediate feature requirements.*

While the recent changes successfully consolidate the mathematical and rendering logic for panning and zooming, both `Canvas` and `AppearanceCanvas` still contain duplicated boilerplate code for event interception. Furthermore, managing a separate helper class requires passing state and events back and forth.

To further refine the architecture in a future iteration, the introduction of an abstract base class (e.g., AbstractCanvas) is proposed. This class would calculate the panning and zooming logic, eliminating the need for a separate helper component.

### Proposed Design: `AbstractPanZoomCanvas`

Using the **Template Method Pattern** and merging the helper's logic into an abstract class allows all panning, zooming, and boilerplate event routing to be pushed up the hierarchy, leaving only the domain-specific logic to the concrete implementations.

* **Native State Management:** The abstract class will internally hold the panning state variables (`panStartX`, `isPanning`, `zoomButtonVisible`, etc.) and the `CanvasPane` reference.
* **Integrated Event Handling:** `processMouseEvent` and `processMouseMotionEvent` will be implemented in the base class. It will process panning and zooming inputs first. If the input is standard drawing or selection (not panning), it will delegate to a protected hook method (e.g., `handleMouseEvent`) for the child class to process.
* **Abstract Bounds Calculation:** Since the main canvas calculates bounds via `Circuit` objects and the appearance canvas uses `CanvasObject` vectors, the abstract class will define an abstract method `protected abstract Bounds getCanvasBounds()`. The native `center()` method will call this to perform its calculations.

### Proposed Class Diagram
![class_diagram_future](https://github.com/user-attachments/assets/b17ae64c-559d-41d9-9834-643bf903031d)

### Implementation Considerations
* **Inheritance Hierarchy Compatibility:** Currently, `Canvas` extends `JPanel` directly, while `AppearanceCanvas` extends `com.cburch.draw.canvas.Canvas`. To make a shared abstract class work, their inheritance trees will need to be modified (e.g., making `AbstractCanvas` extend `JPanel` or `com.cburch.draw.canvas.Canvas`, and resolving any method signature conflicts).
* **Tighter Coupling:** While merging the helper into the abstract class reduces the number of classes, it does tightly couple the panning logic to the Canvas hierarchy. This is generally acceptable for a UI component, but is a trade-off to consider versus composition.