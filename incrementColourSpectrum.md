### Description
The incrementColourSpectrum function increments through the colour spectrum range based on the incrementAmount value given to it. Before this function can be used the colour spectrum must be set up using this function: [[setupColourSpectrum|setupColourSpectrum]]. Incrementing through the colours will set the engines internal light colour. So creating a light after incrementing the colour spectrum will create a light of that set colour. To decrement through the colour spectrum range use this function: [[decrementColourSpectrum|decrementColourSpectrum]]. 
### Parameters
* incrementAmount - amount to increase colour spectrum index by

### Returns
Void
### Code example
```Javascript
var incrementAmount = 20;

LightingEngine.incrementColourSpectrum(incrementAmount);
```