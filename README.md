// Temperature Converter App //

// Just some helper functions to switch between Celsius, Fahrenheit, Kelvin.
// Not calling them here, only definitions.

function celsiusToFahrenheit(tempC) {
    return (tempC * 9/5) + 32;  // formula for Celsius → Fahrenheit
}

function celsiusToKelvin(tempC) {
    return tempC + 273.15;
}

function fahrenheitToCelsius(tempF) {
    return (tempF - 32) * 5/9;
}

function fahrenheitToKelvin(tempF) {
    return (tempF - 32) * 5/9 + 273.15;
}

function kelvinToCelsius(tempK) {
    return tempK - 273.15;
}

function kelvinToFahrenheit(tempK) {
    return (tempK - 273.15) * 9/5 + 32;
}