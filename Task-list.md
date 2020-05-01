Task 1
Investigate the possibility to extend json and document
- In what files it is needed to fix format when extending? 
- Document data flow
- Add this to wiki github documentation https://github.com/anton-mir/GL-SMARTCITY/wiki/

Task 2
Add to json 2 sets of data
Set 1
For AirC sensor box - temp, hum, spec, HCHO etc. check what needed in AirC sensors documentation (see link above)
Set 2
In-vehicle sensor - temp, hum, tvoc, co2 check what needed in AirC sensors documentation (see link above)

Task 3
Simulate input to /dev/ttyUSB0 before xlgyrod
- Add command line utility that will send data to /dev/ttyUSB0 or any other port
- Start xlgyrod with needed command line option, for ex. "./xlgyrod -- port /dev/ttyXXX" (check xlgyrod code for info about command line options src/pits/xlgyrod/xlgyro_options.c)
- Simulate different sensors in input data

Task 4
Make stub test function in xlgyrod that generate data
- Need to add command line option key to xlgyrod to enable this testing
- Simulate different sensors data

Task 5
Simulate input to sbc-car socket in obdlogger
- Add command line utility that will send data to 127.0.0.1:11333 in needed format (check src/sbc-car/src/logger code)
- Simulate different sensors data

6 Axelerometr - made non blocking run 
More info soon from Andrey

7 New gpsd api
More info soon Andrey

Some notes:

- Please do everything in your own branch - clone from AirC project at github. Get last version.
- Please document in github https://github.com/anton-mir/GL-SMARTCITY/wiki in any language
- Comment code with doxygen and inline comments (your and existing functions)
- Check naming convbention for common style https://google.github.io/styleguide/cppguide.html (may add wiki file to github documentation)
- Please change varibale/function names if you can improve them and know what they means and new name is better (for example "c" rename to "config" etc.)
- You can delete old unused code
