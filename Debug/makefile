################################################################################
# Automatically-generated file. Do not edit!
# Toolchain: GNU Tools for STM32 (12.3.rel1)
################################################################################

-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include Drivers/STM32C0xx_HAL_Driver/Src/subdir.mk
-include Drivers/BSP/STM32C0xx_Nucleo/subdir.mk
-include Core/Startup/subdir.mk
-include Core/Src/subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

OPTIONAL_TOOL_DEPS := \
$(wildcard ../makefile.defs) \
$(wildcard ../makefile.init) \
$(wildcard ../makefile.targets) \


BUILD_ARTIFACT_NAME := ISXMPL3710ex2-IS3710 STM32 Reading All DMX Channels Example
BUILD_ARTIFACT_EXTENSION := elf
BUILD_ARTIFACT_PREFIX :=
BUILD_ARTIFACT := $(BUILD_ARTIFACT_PREFIX)$(BUILD_ARTIFACT_NAME)$(if $(BUILD_ARTIFACT_EXTENSION),.$(BUILD_ARTIFACT_EXTENSION),)

# Add inputs and outputs from these tool invocations to the build variables 
EXECUTABLES += \
ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.elf \

MAP_FILES += \
ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.map \

SIZE_OUTPUT += \
default.size.stdout \

OBJDUMP_LIST += \
ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.list \


# All Target
all: main-build

# Main-build Target
main-build: ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.elf secondary-outputs

# Tool invocations
ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.elf ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.map: $(OBJS) $(USER_OBJS) C:\Users\pf\OneDrive\Prsnl\EM_UP\3_Prod_ISXMPL\ (Example)\ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example\STM32C071RBTX_FLASH.ld makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-gcc -o "ISXMPL3710ex2-IS3710 STM32 Reading All DMX Channels Example.elf" @"objects.list" $(USER_OBJS) $(LIBS) -mcpu=cortex-m0plus -T"C:\Users\pf\OneDrive\Prsnl\EM_UP\3_Prod_ISXMPL (Example)\ISXMPL3710ex2-IS3710 STM32 Reading All DMX Channels Example\STM32C071RBTX_FLASH.ld" --specs=nosys.specs -Wl,-Map="ISXMPL3710ex2-IS3710 STM32 Reading All DMX Channels Example.map" -Wl,--gc-sections -static --specs=nano.specs -mfloat-abi=soft -mthumb -Wl,--start-group -lc -lm -Wl,--end-group
	@echo 'Finished building target: $@'
	@echo ' '

default.size.stdout: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-size  $(EXECUTABLES)
	@echo 'Finished building: $@'
	@echo ' '

ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.list: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objdump -h -S $(EXECUTABLES) > "ISXMPL3710ex2-IS3710 STM32 Reading All DMX Channels Example.list"
	@echo 'Finished building: $@'
	@echo ' '

# Other Targets
clean:
	-$(RM) ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.elf ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.list ISXMPL3710ex2-IS3710\ STM32\ Reading\ All\ DMX\ Channels\ Example.map ISXMPL3710ex2-IS3710\\ STM32\\ Reading\\ All\\ DMX\\ Channels\\ Example.elf default.size.stdout
	-@echo ' '

secondary-outputs: $(SIZE_OUTPUT) $(OBJDUMP_LIST)

fail-specified-linker-script-missing:
	@echo 'Error: Cannot find the specified linker script. Check the linker settings in the build configuration.'
	@exit 2

warn-no-linker-script-specified:
	@echo 'Warning: No linker script specified. Check the linker settings in the build configuration.'

.PHONY: all clean dependents main-build fail-specified-linker-script-missing warn-no-linker-script-specified

-include ../makefile.targets
