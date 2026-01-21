.. zephyr:board:: axon_imx93

Overview
********

The TechNexion AXON-iMX93 platform is based on the NXP i.MX93 family, featuring
dual Cortex-A55 application cores and a Cortex-M33 core for real-time workloads.

This board support targets running Zephyr on the i.MX93 Cortex-M33 (MIMX9352).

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
| PINMUX    | on-chip    | pinctrl                             |
+-----------+------------+-------------------------------------+
| UART      | on-chip    | serial (LPUART2 console/shell)      |
+-----------+------------+-------------------------------------+

Devices
=======

System Clock
------------

This board configuration uses a system clock frequency of 24 MHz.

Serial Port
-----------

Zephyr console and shell are routed to LPUART2 by default (115200 8N1).

Programming and Debugging (M33)
*******************************

There are two common ways to start a Zephyr image on the Cortex-M33:

* Load and start the M33 firmware from U-Boot
* Load and start the M33 firmware from Linux using ``remoteproc``

Build Zephyr
============

Build a Zephyr application for the Cortex-M33, for example:

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :host-os: unix
   :board: axon_imx93/mimx9352/m33
   :goals: build

The resulting binaries are located at:

* ``build/zephyr/zephyr.bin``
* ``build/zephyr/zephyr.elf``

Load and Run from U-Boot
========================

Copy ``zephyr.bin`` to the first FAT partition of your boot media (e.g. SD card),
then stop at the U-Boot prompt.

If your U-Boot provides an environment helper like ``m33boot``, you can run:

.. code-block:: console

   => setenv m33image zephyr.bin
   => run m33boot

(Your ``m33boot`` typically performs a ``fatload``, copies the image to the M33
load address, flushes caches, runs any required M-core preparation, and then
executes ``bootaux``.)

If you prefer explicit commands (adjust ``mmcdev/mmcpart/loadaddr`` as needed):

.. code-block:: console

   => fatload mmc ${mmcdev}:${mmcpart} ${loadaddr} zephyr.bin
   => cp.b ${loadaddr} 0x201E0000 ${filesize}
   => dcache flush
   => bootaux 0x1FFE0000 0

After booting, you should see the Zephyr banner and application output on the
M33 UART console, for example:

.. code-block:: console

   *** Booting Zephyr OS build vX.Y.Z ***
   Hello World! axon_imx93/mimx9352/m33

Load and Run from Linux (remoteproc)
====================================

Transfer the built images to the target:

* Copy ``zephyr.elf`` to ``/lib/firmware/``
* (Optional) keep ``zephyr.bin`` in ``/boot/`` for U-Boot loading

Example (paths may differ depending on your BSP integration):

.. code-block:: console

   root@target:~# cp zephyr.elf /lib/firmware/
   root@target:~# echo zephyr.elf > /sys/class/remoteproc/remoteproc0/firmware
   root@target:~# echo start > /sys/class/remoteproc/remoteproc0/state

Check dmesg for remoteproc status and verify console output on the M33 UART.

References
**********

- `Zephyr Project documentation`_
- `TechNexion AXON-iMX93 product documentation`_
- `NXP i.MX93 product documentation`_

.. _Zephyr Project documentation:
   https://docs.zephyrproject.org/latest/develop/getting_started/index.html#select-and-update-os

.. _TechNexion AXON-iMX93 product documentation:
   https://www.technexion.com/products/system-on-modules/axon/axon-imx93/

.. _NXP i.MX93 product documentation:
   https://www.nxp.com/products/processors-and-microcontrollers/arm-processors/i-mx-applications-processors/i-mx-9-processors/i-mx-93-applications-processor-family-arm-cortex-a55-ml-acceleration-power-efficient-mpu:i.MX93