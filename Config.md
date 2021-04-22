_true = 1_
_false = 0_

[latest config file](https://raw.githubusercontent.com/anderswodenker/beemo/master/conf.ini)


# conf.ini

[DEFAULT] <br>
**please use international standard (database names):  https://en.wikipedia.org/wiki/List_of_tz_database_time_zones** <br>
`timezone = Europe/Berlin` <br>

**device id No spaces, 1, True, False or special characters allowed** <br>
`device_id = dev_device`   <br>

**seconds of every cycle to gather data (if no wittypi connected)** <br>
`app_wait_seconds = 900` <br>

**not implemented yet** <br>
`errors_before_restart = 3` <br>

**median for all dataset data (excluding aht and fft)** <br>
`median = 5` <br>


**autoshutdown for wittypi** <br>
`autoshutdown = 1` <br>

`version = 1.0` <br>

[Online Caluclator](https://techoverflow.net/2020/01/10/fft-frequency-resolution-calculator/) <br>
[AUDIO] <br>
**how long the microphone record** <br>
`duration = 180` <br>

**sample rate** <br>
`fs = 8000` <br>
`nperseg = 4096` <br>
`noverlap = 2048` <br>
`nfft = 4096` <br>

[SCALE] <br>
`ratio = 0` <br>
`offset = 0` <br>
`calibrated = 0` <br>

**weight in grams to calibrate with** <br>
`calibrate_weight = 7500` <br>

**turn on sensors** <br>
[DATA] <br>
`scale=0` <br>
`dht22=0` <br>
`ds18b20=0` <br>
`fft=0` <br>
**true: the microphone samples .wav files (0.061mb per Second)** <br>
`wav=0` <br>
`aht20=0` <br>


**not implemented yet**<br>
[ERROR] <br>
`connection=0` <br>
`system=0` <br>
`scale=0` <br>
`dht22=0` <br>
`ds18b20=0` <br>
`fft=0` <br>
`wav=0` <br>
`aht20=0` <br>