#
# Makefile for S.LSI Kernel Android Sdcardfs
#

subdir-ccflags-y += -Ifs
ifneq ($(filter s t,$(ANDROID_MAJOR_VERSION)),)
obj-y += p/
else
obj-y += $(ANDROID_MAJOR_VERSION)/
endif
