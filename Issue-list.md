The following problems are those I can see recently(this page will be improved later).

In order to do BSP tests on my porter board easily, I have tried to do some restructure for this repo from 2018/02/23.
But now, I find it's harder that I expected.
(Actually, I am not familiar with those drivers, especially using sysfs interface.)

Now, I have listed some problems as below,
1. The biggest issue for me is, how to do those configurations for different boards, e.g. I2C interrupt info for porter.
   Are those configurations for different boards shared somewhere?
2. The code style should be unified.
   E.g. for SATA test, there are "DEVICE_SATA", "SATA_DEVICE" and even hardcode "/dev/sda" in different tests,
        which take me a lot of time to find the differences between them.
3. A lot of code is redundant.

There are also some other issues not listed as above, but we can see that those test results seem to be not reliable as we expected, and, it will take me some time to restructure this repo.