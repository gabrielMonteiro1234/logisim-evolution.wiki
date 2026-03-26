# Fix horizontal scrolling on Linux for Canvas

## The issue

The issue can be found at https://github.com/logisim-evolution/logisim-evolution/issues/1484. It highlights a platform-specific bug where users on Linux distributions (such as Debian 11) are unable to pan the drawing area horizontally using a hardware horizontal scroll wheel (e.g., Logitech MX Master 3) or a two-finger horizontal touchpad gesture. 

While the panning works as expected on Windows 11 without any additional configuration, on Linux, the horizontal scroll actions are completely ignored by the Logisim-evolution canvas.

## Requirements

* **As a user on Linux**, I want to be able to pan the circuit drawing area horizontally using my mouse's horizontal scroll wheel or my laptop's touchpad gestures.
* **As a maintainer**, I want the fix to handle these missing events smoothly across all operating systems without breaking the existing stable scrolling behavior on Windows or macOS.

## Architecture & Event Flow

The root cause of the issue stems from how the Java Virtual Machine (JVM) interprets hardware events from the windowing system across different operating systems.

* **On Windows:** The JVM intercepts native horizontal scroll events and converts them into standard `MouseWheelEvent` objects, artificially injecting the `Shift` key modifier. The existing `MouseWheelListener` successfully caught these.
* **On Linux:** Horizontal scroll signals are often dispatched by input drivers as discrete mouse button presses (typically Buttons 4 and 5, or 6 and 7). The Linux JVM passes these through as raw `MouseEvent`s rather than `MouseWheelEvent`s, completely bypassing the scroll logic.

<img width="935" height="529" alt="image" src="https://github.com/user-attachments/assets/08f4eb83-a165-4a2b-b9d6-fba9b4584aab" />


## Implementation

To fix this, we intercept the raw button presses at the `MouseListener` level. By universally catching mouse buttons 4 through 7, we can manually map these hardware signals to the horizontal scrollbar. Because Windows natively dispatches standard `MouseWheelEvents` for horizontal scrolling, this button interception smoothly patches the Linux gap without disrupting Windows users.

```java
@Override
public void mousePressed(MouseEvent e) {
  // FIX FOR LINUX HORIZONTAL SCROLL (#1484)
  // On Linux, horizontal scrolling is often dispatched as raw button presses (4 through 7)
  // rather than standard MouseWheelEvents.
  int button = e.getButton();
  if (button >= 4 && button <= 7) {
    if (canvasPane != null) {
      final var bar = canvasPane.getHorizontalScrollBar();
      
      // Buttons 4 (Touchpad Left) and 6 (Wheel Left) move negatively.
      // Buttons 5 (Touchpad Right) and 7 (Wheel Right) move positively.
      int direction = (button == 4 || button == 6) ? -1 : 1;
      
      // Multiplier applied to convert discrete button clicks into fluid scrolling
      int scrollAmount = bar.getUnitIncrement() * 10 * direction;
      bar.setValue(bar.getValue() + scrollAmount);
    }
    return; // Consume the event so Logisim tools do not register a false "click"
  }

  // ... standard tool click handling ...
  viewport.setErrorMessage(null, null);
  // ...
}
```

This piece of code is called every time a mouse button is pressed on the canvas. It checks if the button pressed falls within the range traditionally used for X11 horizontal scrolling (4 through 7). If this condition is met, it manually calculates the translation and applies it to the `HorizontalScrollBar`, returning early to prevent the event from triggering active tools (like the Poke or Wiring tools). 

## Submit the fix

A pull request was submitted on the project's GitHub and can be found at https://github.com/logisim-evolution/logisim-evolution/pull/2542. It resolves issue #1484 by providing native-feeling horizontal scroll support for Linux users.