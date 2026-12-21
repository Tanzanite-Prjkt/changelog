# Changelog 21/12/2026
- Tune charging thermal curve and fast-charge thresholds
- power: Drop TOUCH_ID from DISPLAY_INACTIVE ioctl args
- Drop unused fastbootD bypass_lock_state soong config
- rootdir: Fix flash_state chmod path and deduplicate thermal mkdirs
- audio: Route USB audio through primary HAL
- sync latest dolby from lunarisdolby

# Changelog 06/12/2026
- audio: Dropped audio spatial properties
- Adress avpud denials
- Build vbmeta image with --set_hashtree_disabled_flag
- Link Audio HAL against stock libalsautils
- proprietary-files: Add libOemcrypto_Hal
- Build libmtkfmjni and FMRadio
- Update Yuuka Prebuilt Kernel
- Sync Dolby from tsaritsa-prjkt

# Changelog 07/11/2026
- Dropped dolby sepolicy
- Build vndservicemanager
- Adress avpud denials
- Update Dolby Spatial Audio
- Fix the IPv6 flow label size check when converting QoS policies from AIDL.
- Redesign UI with expressive typography in LunarisDolby
- Update blobs Dolby properties from https://github.com/swiitch-OFF-Lab/hardware_dolby/commits/sony-A17

# Changelog 03/08/2026
- overlay: Reduce bright doze brightness overlay to 4
- overlay: Disable proximity usage during doze
- overlay: Use oem_pocket sensor on keyguard
- Match and Upstream security patches from OS2.0.214.0.VOGEUXM
- Match AVB setup with stock
- Refactor keymint blobs
- Refactor AVB mechanism
- Update fingerprint and attest properties
- Ship fenrir
- Drop TEE sepolicy duplicates
- Update netflix properties
- Import hotword blobs
- Define AVF remote attestation property
- Update Yuuka Prebuilt Kernel
- Update GameBar
- Update LunarisDolby and Dolby Blobs

# Changelog 06/06/2026
- Switch to 50% 1G ZRAM fstab from hw/pixel
- Re-configure ZRAM
- Enable zram writeback
- Switch to Pixel thermal service
- Refactor thermal configuration
- Update Dolby Atmos properties

# Changelog 25/05/2026
- Reduce kernel printk logging
- init: Kill Battery first_usage_date
- Set-up batterysecret properly
- overlay: Disable Bluetooth by Default
- init: rm package cache on early boot
- overlay: Enable AOD Wallpaper
- Switch from the BFQ to the mq-deadline I/O scheduler

# Changelog 17/05/2026
- init: implement kernel scheduler network optimizations
- thm: Remove CPU management logic
- rootdir: set ZRAM size to 60%
- init: optimize virtual memory ZRAM parameters
- recovery: fix battery reporting issue
- power: Optimize I/O and VM parameters
- sepolicy: Grant PowerHAL access to battery supply
- powerhint: Tune for MT6789 and 120Hz
- Resolve SEPolicy denials for Power HAL and overheat fix
- Introduce autonomous thermal monitoring service (thm)
- Update blobs from OS2.0.214.0.VOGEUXM

# Changelog 26/04/2026
- Update vibrator effects config
- hook up gamebar overlay for mtk
- Add Gamebar Overlay
- define vendor properties configs
- Improve thermal usage against Idle CPU and GPU

# Changelog 15/04/2026
- Bump vulkan to 1.3
- Bump opengl, vulkan deqp level to 2024-03-01
- Upgrade mali blobs to latest blobs gpu 1.3
- overlay: Update multiple vibration strength levels overlay for 13
- overlay: Enable vibration intensity control
- Disable memcg
- Disable kmem cgroup accounting
- Set PELT HALFLIFE to 8ms before early init boot stage
- Explicitly set log_buf_len
- Set product marketname properly

# Changelog 10/04/2026
- Sync RCU settings
- sepolicy: address vendor_init sysfs denials
- init: disable multiple kswapd threads
- init: match cpuset with Pixel layout
- Allow games to use 120fps
- rootdir: Drop ext4 fstab entries of dynamic partitions
- Force to use EROFS
- rootdir: Set auto for mmcblk0p1
- sepolicy: Allow recovery to read and write exfat partitions
- sepolicy: Allow recovery to read sysfs to get mmc type
- rootdir: Add entry for mounting sdcard in recovery

# Changelog 07/04/2026
- Import Dolby media and Device media codecs from stock
- rootdir: Refactor CPU policies and tune kernel parameters
- bluetooth: Disable unsupported power stats reporting
- kernel: Update kernel to Chihiro to v1.4

# Changelog 03/04/2026
- sepolicy: Allow libperfmgr to write to cpu_dma_latency_device
- overlay: Kang some haptic configurations from zumapro
- overlay: Disable Auxilary Cameras
- audio: Configure Lineout, Handset and ADDA_DL_GAIN volumes
- dolby: Whitelist permissions for Dolby
- dolby: Implement DSPVolumeSynchronizer
- dolby: Add privapp-permissions-dolby.xml as a dependency

# Changelog 14/03/2026
- Defer refresh rate changes when screen is off
- Switch to NCM USB tethering
- Switch to libperfmgr from hardware/google
- Ensure 1.5 GB free space before creating zram backing device
- Hand back GPU Frequency control to gpufreqv2
- Allow games to use 120fps
- Rename default bluetooth name to full device name

# Changelog 12/03/2026
- udfps: Set up HBM and force-disable FOD
- dolby: Update dolby blobs from pdx237

# Changelog 09/03/2026
- Include preloader_raw eng
- Use the proper way to disable console service
- Set preferred refresh rate on keyguard to 60
- Stop declaring PRODUCT_VIRTUAL_AB_COW_VERSION
- Dynamically enable VAB compression
- Allow Audio HAL to search sysfs_power_supply
- Cleanup FrameworksResOverlay
- Import phase offsets from Motorola
- Raise the frequency of sampling regions in SurfaceFlinger
- Drop framerate multi threshold
- powerhint: Nuke GPU Block boost
- Allow fod to be enabled when display is off

# Changelog 05/03/2026
- Update blobs from OS2.0.213.0.VOGEUXM
- Switch to AIDL Codec2
- Switch to source-built C2 service
- add Smart Pixels feature support
- Reduce QS blur radius to 23dp

# Changelog 23/02/2026
- tanzanite: Set ro.config.vc_call_vol_steps to 11
- Import activity open/close animations
- audio: improve mute duration
- Add Opt out of speaker_layout_channel_mask field

# Changelog 17/02/2026
- Add some popular game packages to sched_lib_name
- Enable ScrollOptimizer
- Build DSPVolumeSynchronizer

# Changelog 14/02/2026
- audio: Import volumes audio policy from raven
- Revert "tanzanite: readjust audio configs"
- Update wifi hal interfaces combination
- Set all of the supported wifi HAL combinations
- aidl: fingerprint: Add jiiov module
- Switch to external_wpa_supplicant_8 mediatek
- Update kernel to 5.10.247 vanilla

# Changelog 09/02/2026
- Build mediaTek WiFi lib and enable OUI support on wpa_supplicant_8
- fixup! tanzanite: wifi: Use lib_driver_cmd_mt66xx
- Patch some blobs to depend on libtinyxml2-v34.so
- Add com.android.bluetooth context to seapp_contexts
- Update blobs and firmware from OS2.0.212.0.VOGEUXM
- Move to Lunaris Dolby 
