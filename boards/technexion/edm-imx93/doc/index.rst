.. zephyr:board:: edm_imx93

Overview
********

The TechNexion **EDM-iMX93** is an EDM form-factor System-on-Module (SoM) based on
NXP i.MX 93 family. It integrates dual Arm Cortex-A55 application cores and an
Arm Cortex-M33 real-time core.

This Zephyr board support focuses on running Zephyr on the **Cortex-M33** core.

Supported Features
******************

.. zephyr:board-supported-hw::

Building Zephyr Applications
****************************

To build Zephyr samples for the Cortex-M33 core:

Hello World
===========

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :host-os: unix
   :board: edm_imx93/mimx9352/m33
   :goals: build

Shell module sample (UART shell prompt)
======================================

.. zephyr-app-commands::
   :zephyr-app: samples/subsys/shell/shell_module
   :host-os: unix
   :board: edm_imx93/mimx9352/m33
   :goals: build

The resulting binaries are typically located at:

- ``build/zephyr/zephyr.bin``
- ``build/zephyr/zephyr.elf``

Programming and Debugging (M33)
*******************************

There are two common ways to load and run the M33 image:

1. **U-Boot** (load a ``.bin`` and start M33)
2. **Linux remoteproc** (load a ``.elf`` and start M33)

Run Zephyr on M33 from U-Boot
=============================

Copy ``zephyr.bin`` to the boot media (for example, the FAT partition under
``/boot``), then stop at the U-Boot prompt.

If your U-Boot environment provides ``m33boot`` and ``m33image``, you can run:

.. code-block:: console

   setenv m33image zephyr.bin
   run m33boot

If you do not have those helper environment variables, you may need to
manually load the image, copy it to M33 TCM, then start M33. The exact
addresses depend on your platform memory map and how Zephyr is linked.

Run Zephyr on M33 from Linux (remoteproc)
=========================================

Copy ``zephyr.elf`` to ``/lib/firmware`` on Linux:

.. code-block:: console

   root@edm-imx93:~# cp zephyr.elf /lib/firmware/zephyr.elf

Then stop the remote processor, select the firmware, and start it:

.. code-block:: console

   root@edm-imx93:~# echo stop  > /sys/class/remoteproc/remoteproc0/state
   root@edm-imx93:~# echo zephyr.elf > /sys/class/remoteproc/remoteproc0/firmware
   root@edm-imx93:~# echo start > /sys/class/remoteproc/remoteproc0/state

Expected Console Output
**********************

When the image starts correctly, you should see a Zephyr banner similar to:

.. code-block:: console

   *** Booting Zephyr OS build vX.Y.Z ***

For the shell module sample, you should get a UART shell prompt:

.. code-block:: console

   uart:~$

References
**********

- `Zephyr Project documentation`_
- `TechNexion EDM-iMX93 product documentation`_
- `NXP i.MX93 product documentation`_

.. _Zephyr Project documentation:
   https://docs.zephyrproject.org/latest/develop/getting_started/index.html#select-and-update-os

.. _TechNexion EDM-iMX93 product documentation:
   https://www.technexion.com/products/system-on-modules/edm/edm-imx93/

.. _NXP i.MX93 product documentation:
   https://www.nxp.com/products/processors-and-microcontrollers/arm-processors/i-mx-applications-processors/i-mx-9-processors/i-mx-93-applications-processor-family-arm-cortex-a55-ml-acceleration-power-efficient-mpu:i.MX93