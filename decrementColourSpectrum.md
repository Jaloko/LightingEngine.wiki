### Description
The decrementColourSpectrum function decrements through the colour spectrum range based on the decrementAmount value given to it. Before this function can be used the colour spectrum must be set up using this function: [[setupColourSpectrum|setupColourSpectrum]]. Decrementing through the colours will set the engines internal light colour. So creating a light after decrementing the colour spectrum will create a light of that set colour. To increment through the colour spectrum range use this function: [[incrementColourSpectrum|incrementColourSpectrum]]. 
### Parameters
* decrementAmount - amount to decrease colour spectrum index by

### Returns
Void
### Code example
```Javascript
var decrementAmount = 20;

LightingEngine.decrementColourSpectrum(decrementAmount);
```