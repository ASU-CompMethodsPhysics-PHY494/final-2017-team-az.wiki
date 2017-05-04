#Entry 2#

This wiki entry will cover the second half of our progress.  

An Euler Integrator was initially used to integrate the Lotka-Volterra equations, but it was more difficult to implement rk4. Inspiration was drawn from the baseball homework that involved using numpy arrays and clumping all the differential equations into one function to integrate all at once instead of doing the integration one at a time. This method was a success and the rk4 algorithm proved to be much more stable.  

The second obstacle we encountered was developing accurate constants to keep all the animals, in particular the snake, alive. We have concluded that Lotka-Volterra constants are not readily available and that ones for our particular system may be extremely difficult, if not impossible, to find. We had trouble keeping the snake alive and believed our constants were the problem. After manipulating the constants a great deal, we concluded it was the structure of our food tree that was flawed. To remedy this, the snake/fox prey/predator relationship was abandoned. This tweak led to a more stable system and all the animals survived.  

The initial populations were determined using various census data found on the internet. Often, accurate data about a particular species in Arizona could not be obtained, so estimates had to be made. For example, the number of white-winged doves in America is 274 million. This number was divided by 17 because there are 17 species of doves in America, and multiplied by 3%, which is the percent of America Arizona covers by land area.  
 
We are preparing for the poster presentation tomorrow.