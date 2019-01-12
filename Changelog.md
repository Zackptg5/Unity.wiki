* v3.1 - Actually enforce minapi of 21, bring util_functions more in line with magisk util_functions, change debug paths - follow /sdcard symlink in bootmode and, same directory zip was in for twrp, overhauled cp_ch - added capability for folder copying with cp_ch - see OP for new usage, fixed boot script patching bug
* v3.0 - Bug fixes with variables - fix install path issues, Other bug fixes (mainly for system installs), Create addons feature - move all non-essentials to addons (like ramdisk), Add unity_upgrade function in config.sh - only for specific/unlikely situation in which something must run during an upgrade - such as backing up app data, Temporary fix/workaround for `cat: write error` (magisk bug)
* v2.2 - Change unityfiles from xz to gz for newer recoveries that use toybox tar rather than busybox tar 
* v2.1 - Fix UNITY variable in boot scripts, add ORIGVEN variable since that stuff is super confusing - saving you all lots of headache here, fixed debug in bootmode
* v2.0 - Added back backwards compatibility to magisk 15.3 like before, fix script install paths, made sepolicy more dynamic - supports quoted or unquoted statements now, entire installer now runs in bash shell - no more workarounds for shitty shell, cleaned up code
* v1.8.2 - Bug fix for ramdisk being mounted during uninstall
* v1.8.1 - Got rid of sepolicy-inject support (init.d injector uses magiskpolicy now)
* v1.8 - Fixed bugs, reorganized some stuff, updated ramdisk logic for newer magiskboot, added new option: sepolicy, added ability to patch sepolicy in ramdisk directly with systems that lack magisk/supersu boot script support, updated for magisk v18, removed backwards compatibilities, fixed limitation in zipname triggers - you can use spaces in the zipname now and trigger is case insensitive
* v1.7.2 - Fix dynamicoreo for lib64, update magisk binaries to 17.3 for pixel 3 support, fix bug with ramdisk uninstall
* v1.7.1 - Fix bug with ramdisk file copying
* v1.7 - Updated to new magisk module template - only compatible with magisk 17 and newer now, fix old BOOTMODE bug - rework busybox logic, fix bug in install_scripts function with bootmode
* v1.6.1 - Fix/improve cp_ch functions. Combine cp_ch, cp_ch_nb, and check_bak into cp_ch function - see OP on xda for how it works, improve how unity handles ramdisk stuff, modify install_script function so it can be used by devs - see OP on xda for details, need busybox for ramdisk stuff - note that since busybox is now bundled into unity you can use it with any of your mods (it replaces sbin in path like magisk does so you can call it like any binary), compress unity tools to save space (cut size in ~half), fix debug in magisk manager, misc bug fixes and improvements
* v1.6 - Added debug flag (set debug to true in config.sh or add debug to zipname), added ramdisk patching capability - limited usage, most people won't need this 
* v1.5.5 - Fix propfile removal on system uninstalls, update functions with magisk 16.6 stuff, use local variables in some unity functions
* v1.5.4 - Added support for init.d injector late_start and post-fs-data method
* v1.5.3 - Fixed/overhauled SYSOVERRIDE, fixes/improvements for system installs
* v1.5.2 - Removed ALWAYSRW option
* v1.5.1 - Fixes for file copying
* v1.5 - Add DYNAMICAPP option, add SYSOVERRIDE option, add ALWAYSRW option, rework some of the copy logic
* v1.4.1 - Don't use dynamic oreo for system kernel modules, fix prop file permissions for system installs
* v1.4 - Remove redundant code, don't use install binary anymore since it's weird on some devices, install apps to priv-app if /vendor/app folder doesn't exist, misc improvements
* v1.3 - Fix seg faults on system installs
* v1.2 - Fine tune prop logic, Update util_functions with magisk 15.4 stuff
* v1.1 - bootmode fixes
* v1.0 - initial release