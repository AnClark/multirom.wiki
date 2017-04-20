## Notice the following Special Features
<p>Compared with Tassadar's, my distribution has added some specified options. Please read them carefully.

#### _**They are all defined in BoardConfig.mk of your device configuration file.**_     
####     ______

### MR_USE_KEYMASTER
<p>This value determines the usage of Keymaster, an ENTRY for decryption in many devices especially Qualcomm's. <p>If set true, Keymaster will be applied to MultiROM, and libcryptfslollipop (the encryption module which **trampoline_encmnt** uses to decrypt your data partition) will call it when attempt to decrypt.
<p>If set false, your MultiROM will not support encryption in many cases. _Only consider it if your device is not encrypted!_

