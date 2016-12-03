## ConversionMillis

This public variable is set to the number of milliseconds that the current conversions take place. It defaults to the maximum value and is updated each time a call to SetDeviceResolution() is made. Since only one value, the most recent, is stored and it is possible to set various thermometers to different resolutions it is possible to have an incorrect value.

The conversion times used for the various precision settings are as follows:

<table>
 <tr>
   <td><b>Precision</b></td>
   <td><b>Milliseconds</b></td>
 </tr>
 <tr>
   <td>12 bits</td>
   <td>750 ms</td>
 </tr>
 <tr>
   <td>11 bits</td>
   <td>375 ms</td>
 </tr>
 <tr>
   <td>10 bits</td>
   <td>188 ms</td>
 </tr>
 <tr>
   <td>9 bits</td>
   <td>94 ms</td>
 </tr>

</table>

***

### Example:

    const uint8_t ONE_WIRE_PIN = 8;             // 1-Wire microLAN pin
    DSFamily_Class ds(ONE_WIRE_PIN);            // Instantiate
    ds.ScanForDevices();                        // find all devices
    Serial.print("Conversion time is ");        // display results
    Serial.print(ds.ConversionMillis);          // show value
    Serial.prinln(" milliseconds.");
