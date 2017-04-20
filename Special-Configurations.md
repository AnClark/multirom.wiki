## Notice the following Special Configurations
<p>Compared with Tassadar's, my distribution has added some specified options. Please read them carefully.

#### _**They are all defined in BoardConfig.mk of your device configuration file.**_     
####     ______

### MR_USE_KEYMASTER
This value determines the usage of Keymaster, an ENTRY for decryption in many devices especially Qualcomm's. 

If set true, Keymaster will be applied to MultiROM, and libcryptfslollipop (the encryption module which **trampoline_encmnt** uses to decrypt your data partition) will call it when attempt to decrypt.

If set false, your MultiROM will not implement Keymaster, and encryption will not work in many cases. Only consider it if your device is not encrypted!

####    _______

### MR_KEYMASTER_LIB_PATH
Specifics path to Keymaster module. **You MUST specify it if MR_USE_KEYMASTER = true.**

**Usually their names are keymaster._{platform name}_.so**. Platform name is defined by your vendor, you can query it by executing this command on your device:

`getprop ro.board.platform`

For example, if it returns "msm8952", then usually the library filename is keymaster.msm8952.so.

You can find it in your device's library dir(s), and usually it is in one of those folders:

- /system/lib64/hw
- /system/lib/hw
- /vendor/lib64/hw
- /vendor/lib/hw

If you found it, just export it to your device configuration folder, and specify this MultiROM option.
