# Steps to create an proper build environment
***

* _Init base LineageOS repo as described here:_ https://github.com/LineageOS/android/tree/lineage-15.1  
(repo init -u git://github.com/LineageOS/android.git -b lineage-15.1)  
* _create folder structure:_ .repo/local_manifests
* _content of_ roomservice.xml

    `<?xml version="1.0" encoding="UTF-8"?>`  
    `<manifest>`  
    `<project name="LineageOS/android_device_qcom_common" path="device/qcom/common" remote="github" revision="staging/lineage-15.1" />`  
    `<project name="PureFusionOS/android_external_busybox" path="external/busybox" remote="github" revision="pf-o-mr1" />`  
    `<remove-project name="LineageOS/android_bootable_recovery" />`  
    `<project name="nextgen-networks/android_bootable_recovery" path="bootable/recovery" remote="github" revision="android-8.1_v6-testing" />`  
    `</manifest>`  

* _content of_ roomservice_chiron.xml

    `<?xml version="1.0" encoding="UTF-8"?>`  
    `<manifest>`  
    `<project name="nextgen-networks/android_device_xiaomi_chiron-LOS" path="device/xiaomi/chiron" remote="github" revision="los-15.1-twrp" />`  
    `<project name="LineageOS-chiron/android_vendor_xiaomi_chiron" path="vendor/xiaomi/chiron" remote="github" revision="los-15.1-verevka" />`  
    `<project name="LineageOS-chiron/android_kernel_xiaomi_msm8998" path="kernel/xiaomi/msm8998" remote="github" revision="chiron-oreo-8.1" />`  
    `<project name="LineageOS/android_packages_resources_devicesettings" path="packages/resources/devicesettings" remote="github" />`  
    `<project name="LineageOS/android_hardware_lineage_livedisplay" path="packages/lineage/livedisplay" remote="github" />`  
    `</manifest>`  

# Steps to init an build environment
***
repo sync

# Steps to start an build
***
recoverydevice="chiron" && . build/envsetup.sh && breakfast $recoverydevice && lunch lineage_$recoverydevice-eng && croot && make -j8 recoveryimage && mv $OUT/recovery.img $OUT/twrp-3.2.1-0-$recoverydevice-raupe-$(date +%Y%m%d-%H%M)-LOS.img
