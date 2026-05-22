from building import *
import rtconfig

cwd = GetCurrentDir()

src = ['./Source/system_MM32F103.c']
src += Glob('./HAL_lib/src/*.c')

CPPPATH = [
    cwd + '/../mm32f103xx-cmsis-latest/CMSIS/KEIL_CORE',
    cwd + '/Include',
    cwd + '/Source',
    cwd + '/HAL_lib/inc',
]

CPPDEFINES = ['USE_STDPERIPH_DRIVER']

if rtconfig.PLATFORM in ['gcc']:
    pass
elif rtconfig.PLATFORM in ['armcc', 'armclang']:
    src += ['./Source/KEIL_StartAsm/startup_MM32F103.s']
elif rtconfig.PLATFORM in ['iccarm']:
    src += ['./Source/IAR_StartAsm/startup_MM32F103.s']

group = DefineGroup('Libraries', src, depend = ['PKG_USING_MM32F103XX_HAL_DRIVER'], CPPPATH = CPPPATH, CPPDEFINES = CPPDEFINES)

Return('group')
