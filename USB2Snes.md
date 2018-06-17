You will need the USB2Snes object in your main script. Magic2snes will find it (using the object name, so don't change it) so it can trigger the 3 defined signals on it. This object basically exists as a communication point between your QML application and Magic2Snes. When Magic2Snes start a script, it runs a timer that will tick by a number of milliseconds defined on the USB2Snes object.


# Properties

## timer

Specify the value of the interval between 2 timers ticks.

## windowTitle

Allow you to specify the window title of your application.

# Signals

## OnStart

This signal is called when the application is started

## OnTimerTick

This signal is called when the timer 'tick'

## OnEnd

This signal is called when the application ends.
