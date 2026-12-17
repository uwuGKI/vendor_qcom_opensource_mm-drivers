# SPDX-License-Identifier: GPL-2.0
PD_ROOT := $(abspath $(src)/../platform-drivers)
KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../platform-drivers/*Module.symvers)
LINUXINCLUDE := -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
ccflags-y += -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -I$(PD_ROOT)/include/kalama_compat \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(src)/include -I$(src)/include/uapi -I$(src)/hw_fence/include \
             -DCONFIG_QTI_HW_FENCE=1 -DCONFIG_QCOM_SPEC_SYNC=1 -DCONFIG_MSM_EXT_DISPLAY=1 \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers

obj-m += msm_hw_fence.o
msm_hw_fence-y := hw_fence/src/msm_hw_fence.o hw_fence/src/hw_fence_drv_priv.o \
                  hw_fence/src/hw_fence_drv_utils.o hw_fence/src/hw_fence_drv_debug.o \
                  hw_fence/src/hw_fence_drv_ipc.o hw_fence/src/hw_fence_ioctl.o

obj-m += sync_fence.o
sync_fence-y := sync_fence/src/qcom_sync_file.o

obj-m += msm_ext_display.o
msm_ext_display-y := msm_ext_display/src/msm_ext_display.o
