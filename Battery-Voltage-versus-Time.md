Plot of Voltage decay over time for 2000mAh LiPoly battery attached via PowerBoost 500C to Pi Zero

![PowerBoost500C voltage versus time](https://github.com/craic/pi_power/blob/master/wiki_images/powerboost500C_voltage_vs_time.png)

Red line is the voltage measured at the battery (Bat) pin on PowerBoost.
Blue Line is the voltage measured at the Low Battery (LB) pin on PowerBoost - note that this voltage is the same as the Battery when the ACD is not connected. When it is connected the red Low Battery LED on the PowerBoost is illuminated. The voltage divider required to drop the pin voltage to the ADC range creates a current path to ground and in doing so this illuminates the LED and drops the voltage. I'm not sure how to resolve this, but it doesn't seem to matter.

The takeaway from the plot is that the LB voltage is the same as the Battery until that drops to 3.2V at which point the LB voltage drops to near 0 and the red LED is lit.
