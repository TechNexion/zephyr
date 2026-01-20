.. zephyr:board:: pico_imx93

Overview
********
The TechNexion PICO-IMX93 is a compact PICO System-on-Module (SoM) based on the NXP i.MX 93
applications processor family. It integrates up to two Arm Cortex-A55 cores (up to 1.7 GHz)
and a Cortex-M33 real-time core (up to 250 MHz), along with an Arm Ethos-U65 microNPU for
machine learning inference acceleration.

Zephyr OS is built to run on the Cortex-M33 (arm) core on this platform.
The Cortex-A55 cores typically run Linux and are used to load/manage the M33 firmware.

Specs Summary
*************
- CPU
  - NXP i.MX 93
  - Up to 2x Cortex®-A55 @ 1.7 GHz
  - 1x Cortex®-M33 @ 250 MHz
  - 1x Ethos-U65 microNPU (0.5 TOPS)
- PMIC
  - NXP PCA9451
- Memory
  - Up to 2GB LPDDR4x
- Storage
  - 32GB eMMC (default)
- Connectivity
  - RGMII
  - Optional Wi-Fi / Bluetooth (NXP IW416 option)
- Display / Camera (SoC capability; carrier dependent)
  - LVDS x1 (single channel), TTL RGB x1, MIPI DSI x1
  - MIPI CSI-2 (2 lanes) x1
- Common interfaces (SoC capability; carrier dependent)
  - USB 2.0 x2
  - I2S x2
  - UART x2
  - I2C x3
  - SDIO x1
  - PWM x1

Supported Features
******************

+-----------+------------+-------------------------------------+
| Interface | Controller | Driver/Component                    |
+===========+============+=====================================+
| NVIC      | on-chip    | interrupt controller                |
+-----------+------------+-------------------------------------+
| SYSTICK   | on-chip    | systick                             |
+-----------+------------+-------------------------------------+
| CLOCK     | on-chip    | clock_control                       |
+-----------+------------+-------------------------------------+
| PINMUX    | on-chip    | pinmux / pinctrl                    |
+-----------+------------+-------------------------------------+
| UART      | on-chip    | serial (console / shell UART)       |
+-----------+------------+-------------------------------------+
| GPIO      | on-chip    | GPIO                                |
+-----------+------------+-------------------------------------+

Devices
========

System Clock
------------
This board configuration uses a system clock frequency of 24 MHz.
Cortex-A55 core runs up to 1.7 GHz.
Cortex-M33 core runs up to 200 MHz for Zephyr (SYSTICK runs on the same frequency).

Serial Port
-----------
This board configuration uses a single serial communication channel with the CPU's UART
for console output on M33. The exact UART instance is defined in the board DTS.
On TechNexion carrier boards, this is typically exposed via a debug UART connector.

Programming and Debugging (M33)
*******************************
.. zephyr:board-supported-runners::

There are two common methods to load M33 core images:
1) U-Boot command
2) Linux remoteproc

Load and Run M33 Zephyr Image from U-Boot
=========================================

Copy the compiled ``zephyr.bin`` to the boot directory of the boot media (e.g. SD card),
boot the board and stop U-Boot at the prompt.

Set the M33 image filename and run the predefined boot script:

.. code-block:: console

   setenv m33image zephyr.bin
   run m33boot

Load and Run M33 Zephyr Image by using Linux remoteproc
=======================================================
Transfer built binaries ``zephyr.bin`` and ``zephyr.elf`` to the target filesystem,
for example ``/boot`` and ``/lib/firmware`` respectively.

A generic remoteproc flow looks like this:

.. code-block:: console

   # Identify the correct remoteproc instance (often remoteproc0 for i.MX93 M33)
   root@pico-imx93:~# ls /sys/class/remoteproc/
   remoteproc0

   root@pico-imx93:~# cat /sys/class/remoteproc/remoteproc0/name
   imx-rproc

   # Stop the remote core if it is running
   root@pico-imx93:~# echo stop > /sys/class/remoteproc/remoteproc0/state

   # Point remoteproc to your firmware and start it
   root@pico-imx93:~# echo zephyr.elf > /sys/class/remoteproc/remoteproc0/firmware
   root@pico-imx93:~# echo start > /sys/class/remoteproc/remoteproc0/state

On success, you should see Zephyr boot logs on the M33 console UART, for example:

.. code-block:: console

   *** Booting Zephyr OS build vX.Y.Z ***
   Hello World! pico_imx93/mimx9352/m33

References
**********
- `TechNexion PICO-IMX93 product page`_
- `NXP i.MX 93 product family page`_


.. _TechNexion PICO-IMX93 product page:
    https://www.technexion.com/products/system-on-modules/pico/pico-imx93/

.. _NXP i.MX 93 product family page:
    https://www.nxp.com/products/processors-and-microcontrollers/arm-processors/i-mx-applications-processors/i-mx-9-processors/i-mx-93-applications-processor-family-arm-cortex-a55-ml-acceleration-power-efficient-mpu:i.MX93
