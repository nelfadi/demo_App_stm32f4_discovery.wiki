Welcome to the demo_App_stm32f4_discovery wiki!

This project is based on FreeRTOS' demo project CORTEX_M4F_STM32F40xx. It has been modified to build using the resources listed below.

Requrired resources

    * Eclipse (Eclipse Mars was used).

    * Eclipse gnuarm utilities.

    * Install from within Eclipse: Help > Eclipse Market Place, search for "gnu arm".

    * GCC ARM toolchain.

    * Eclipse needs to be configured to find this: Windows > Preferences > C/C++ > Build > Global Tools Paths set to               C:/Program Files (x86)/GNU Tools ARM Embedded/4.9 2015q3/bin (or wherever installed on your system).

    * OpenOCD to download and debug the compiled binary.

    * The STM32F4-Discovery board.

Import the project into Eclipse. It should build without errors or warning in Debug and Release mode.
