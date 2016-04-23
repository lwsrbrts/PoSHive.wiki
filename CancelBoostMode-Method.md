# CancelBoostMode()
If the current heating mode is set to BOOST, turn it off. This reverts the system to its previous configuration using the previousConfiguration value stored for the Thermostat when BOOST was activated.

##Syntax
`string CancelBoostMode()`

## State
You must be successfully logged in to use this method.

## Parameters
This method accepts no parameters.

## Return
This method returns a [string] on successful cancellation of boost mode.<br/>
`Boost mode stopped.`

## Errors
If BOOST mode is not activate when this method is called, an error is returned.<br/>
`The current heating mode is not BOOST.`
