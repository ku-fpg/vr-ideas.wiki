Switch to "B"; press button on top RHS of left panel; connection via bluetooth.

Demo
 * http://luser.github.io/gamepadtest/
 * https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API


Access

    $('a-camera')[0].components['gamepad-controls']
    document.getElementsByTagName('a-entity')[0].components['gamepad-controls'].data. invertedEnabled = true

Hacking

    var f = navigator.getGamepads