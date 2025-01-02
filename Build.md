This project is designed to be built on any ESP32 chip (adding support for more shouldn’t take too much effort), but it has only been tested on the ESP32 and ESP32-S3 (specifically, the M5Cardupter).

Once you have successfully setup your IDE, you can build the project.

> [!NOTE]
> Can work with the [M5Launcher project](https://github.com/bmorcelli/M5Stick-Launcher)

> [!IMPORTANT]
> Needed for the wsl bypass to work. ([See here](https://github.com/Retr0Kr0dy/esp-idf_wsl_bypass))

Clone the project:

```sh
git clone https://github.com/Retr0Kr0dy/BeamStalker
```

Then prepare your project (Here you can choose settings for your specific hardware):

### example for M5Cardputer

```sh
cd BeamStalker/Firmwares/BeamStalker # go to the project directory
idf.py set-target esp32s3 # For M5 StampS3
idf.py menuconfig
```
In menuconfig, we need to :

- 8MB flash size (Main -> Serial flasher config)
- Use custom partition.csv (Main -> Partition Table -> Partition Table)

Then you can build the project : 

> [!NOTE]
> Currently on v0.2 you can ignore all these step (as there is a sdkconfig file), you just need to achieve the wsl bypass before you can compile.

```sh
idf.py build
```