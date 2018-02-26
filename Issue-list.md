The following problems are those that I can see now(this page will be improved later).

In order to do BSP tests on my porter board easily, I have tried to do some restructure for this repo from 2018/02/23.
But now, I find it's harder that I expected.
(Actually, I am not familiar with those drivers, especially using sysfs interface.)

Now, I have listed some problems as below,
1. The big issue is, how to do correct configurations for different boards, e.g. porter(GEN2).
   Are those configurations for different boards shared somewhere? E.g. interrupt for I2C.
2. The code style of those tests are not unified.
   E.g. for SATA test, there are "DEVICE_SATA", "SATA_DEVICE" and even hardcode "/dev/sda" in different tests,
        which take me a lot of time to find the differences between them.
3. A lot of code is redundant.

There are also some other issues which were not listed as above, but we can see that those test results seem to be not reliable as we expected and it will take some time to restructure this repo.