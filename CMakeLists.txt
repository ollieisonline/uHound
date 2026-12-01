cmake_minimum_required(VERSION 3.13)

if(NOT DEFINED ENV{DEVKITPRO})
    message(FATAL_ERROR "DEVKITPRO env var not set -- did the devkitPro installer add it? Restart your terminal after installing.")
endif()

# The cross-toolchain must be chosen on the command line: devkitPro's
# powerpc-eabi-cmake wrapper passes its own (a plain set() here would shadow
# it and break CMake's compiler checks). Only fall back to wut's legacy
# toolchain file when plain cmake was used and nothing else chose one.
if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    set(CMAKE_TOOLCHAIN_FILE "$ENV{DEVKITPRO}/wut/share/wut.toolchain.cmake")
endif()

project(uhound CXX C)

# FFmpeg: prefer a vendored FFmpeg-wiiu build tree in the repo root over the
# portlibs install. The tree must be configured AND built (./configure-wiiu
# && make); its per-library static libs are picked up straight from the
# source layout (libavformat/libavformat.a etc.), so 'make install' is not
# needed and the old portlibs copy can't shadow it.
set(UHOUND_FFMPEG_TREE "")
foreach(_cand "${CMAKE_SOURCE_DIR}/FFmpeg-wiiu" "${CMAKE_SOURCE_DIR}/ffmpeg-wiiu")
    if(EXISTS "${_cand}/config.h")
        set(UHOUND_FFMPEG_TREE "${_cand}")
        break()
    endif()
endforeach()

if(UHOUND_FFMPEG_TREE)
    message(STATUS "FFmpeg: using in-repo tree ${UHOUND_FFMPEG_TREE}")
    file(READ "${UHOUND_FFMPEG_TREE}/config.h" _ffmpeg_cfg)
    if(NOT _ffmpeg_cfg MATCHES "#define CONFIG_MATROSKA_DEMUXER 1")
        message(WARNING "${UHOUND_FFMPEG_TREE} was built WITHOUT the matroska demuxer -- "
                "MKV streams will fail. Apply patches/ffmpeg-wiiu-mkv.patch to its "
                "configure-wiiu, then rerun ./configure-wiiu && make inside it.")
    endif()
    include_directories("${UHOUND_FFMPEG_TREE}")
    foreach(_lib avformat avcodec swresample swscale avutil)
        if(NOT EXISTS "${UHOUND_FFMPEG_TREE}/lib${_lib}/lib${_lib}.a")
            message(FATAL_ERROR "${UHOUND_FFMPEG_TREE} has config.h but is not built: "
                    "lib${_lib}/lib${_lib}.a is missing. Run './configure-wiiu && make' "
                    "inside that folder first.")
        endif()
        link_directories("${UHOUND_FFMPEG_TREE}/lib${_lib}")
    endforeach()
else()
    # FFmpeg (built from FFmpeg-wiiu, see configure-wiiu) installs here --
    # confirmed by actually running the build, not a guess.
    message(STATUS "FFmpeg: no in-repo tree found, using the portlibs install")
    include_directories("$ENV{DEVKITPRO}/portlibs/ppc/include")
    link_directories("$ENV{DEVKITPRO}/portlibs/ppc/lib")
endif()

# SDL2 (wiiu-sdl2, installed via dkp-pacman) -- devkitPro's convention for
# Wii U-specific portlibs is a separate "wiiu" folder, distinct from the
# generic "ppc" one FFmpeg's own configure script chose. UNVERIFIED: if
# the build fails to find SDL2 headers/libs, run
#   find /opt/devkitpro/portlibs -maxdepth 3 -iname '*SDL2*'
# and fix these two paths to match reality.
include_directories("$ENV{DEVKITPRO}/portlibs/wiiu/include")
link_directories("$ENV{DEVKITPRO}/portlibs/wiiu/lib")

# Our own TLS client: Mbed TLS (vendored in src/vendor/mbedtls, Apache-2.0, trimmed to a TLS 1.2 client; see
# include/mbedtls/config.h) -- the console's system TLS is not emulated by Cemu and is refused by modern servers.
file(GLOB UHOUND_MBEDTLS_SOURCES ${CMAKE_CURRENT_SOURCE_DIR}/src/vendor/mbedtls/library/*.c)

add_executable(uhound
    src/main.cpp
    src/ufin_log.cpp
    src/config_loader.cpp
    src/http_client.cpp
    src/https_client.cpp
    src/dns_client.cpp
    src/tls_roots.cpp
    src/update_check.cpp
    src/http_stream_reader.cpp
    src/hound_client.cpp
    src/item_labels.cpp
    src/image_cache.cpp
    src/input.cpp
    src/vendor/cJSON.c
    ${UHOUND_MBEDTLS_SOURCES}
    src/media/file_stream_io.cpp
    src/media/http_stream_io.cpp
    src/media/decoder.cpp
    src/media/video_output.cpp
    src/media/audio_output.cpp
    src/media/audio_visualizer.cpp
    src/media/player.cpp
    src/media/menu_music.cpp
    src/ui/app_ui.cpp
    src/ui/format.cpp
    src/ui/gfx.cpp
    src/ui/glass_core.cpp
    src/ui/gpu_image.cpp
    src/ui/keyboard.cpp
    src/ui/model3d.cpp
    src/vendor/imgui/imgui.cpp
    src/vendor/imgui/imgui_draw.cpp
    src/vendor/imgui/imgui_tables.cpp
    src/vendor/imgui/imgui_widgets.cpp
    src/vendor/imgui/backends/imgui_impl_gx2.cpp
)

target_include_directories(uhound PRIVATE src src/vendor src/vendor/imgui)
# ImGui's default "open URL in shell" helper uses fork/execvp/waitpid,
# which the Wii U doesn't have (link error). uHound never uses it.
target_compile_definitions(uhound PRIVATE IMGUI_DISABLE_DEFAULT_SHELL_FUNCTIONS)
# HTTPS for the update check: the vendored Mbed TLS above (see src/https_client.h). BEFORE, so that a
# portlib copy of mbedtls in $DEVKITPRO/portlibs/ppc/include can never shadow the vendored headers.
target_include_directories(uhound BEFORE PRIVATE src/vendor/mbedtls/include src/vendor/mbedtls/library)
target_compile_definitions(uhound PRIVATE UHOUND_TLS_MBEDTLS)

# Compile our GLSL shaders (src/media/shaders/nv12_video.{vert,frag}) into
# a .gsh binary via glslcompiler.elf (from Exzap/CafeGLSL -- a Mesa-based
# GLSL-to-Latte/GX2 shader compiler, MIT-licensed for its own additions),
# then embed that binary into a C header via tools/bin2h.py so it ships
# inside the executable rather than needing to be loaded from the SD
# card at runtime.
#
# glslcompiler.elf itself is NOT part of this repo -- download it from
# https://github.com/Exzap/CafeGLSL/releases and place it at
# tools/glslcompiler.elf before building.
set(SHADER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/src/media/shaders)
set(GLSLCOMPILER ${CMAKE_CURRENT_SOURCE_DIR}/tools/glslcompiler.elf)
set(BIN2H ${CMAKE_CURRENT_SOURCE_DIR}/tools/bin2h.py)

add_custom_command(
    OUTPUT ${SHADER_DIR}/nv12_video_shader.h
    COMMAND ${GLSLCOMPILER} -vs ${SHADER_DIR}/nv12_video.vert -ps ${SHADER_DIR}/nv12_video.frag
            -o ${SHADER_DIR}/nv12_video.gsh
    COMMAND python3 ${BIN2H} ${SHADER_DIR}/nv12_video.gsh ${SHADER_DIR}/nv12_video_shader.h nv12_video_shader
    DEPENDS ${SHADER_DIR}/nv12_video.vert ${SHADER_DIR}/nv12_video.frag ${GLSLCOMPILER} ${BIN2H}
    COMMENT "Compiling nv12_video shader (glslcompiler.elf + bin2h.py)"
)
add_custom_target(uhound_shaders DEPENDS ${SHADER_DIR}/nv12_video_shader.h)
add_dependencies(uhound uhound_shaders)

# whb = "Wii U Homebrew Bootstrap" helper lib bundled with wut, gives us
# WHBProcInit/OSScreen-adjacent helpers without hand-rolling the app
# lifecycle. In current wut releases it's merged into libwut.a rather
# than shipping as a separate libwhb.a.
#
# FFmpeg libs: order matters for static linking -- avformat depends on
# avcodec, both depend on avutil, swresample/swscale depend on avutil.
# Listing avutil last lets the linker resolve symbols pulled in by the
# others above it. swscale is still linked because the h264_wiiu decoder
# inside libavcodec references it, even though uHound itself no longer
# converts pixels on the CPU (the NV12 shader does that on the GPU).
target_link_libraries(uhound
    wut
    SDL2
    avformat
    avcodec
    swresample
    swscale
    avutil
)

wut_create_rpx(uhound)

# Package into a .wuhb so it shows up directly on the Wii U menu under
# Aroma, instead of needing the Homebrew Launcher.
find_program(WUHBTOOL wuhbtool)
if(WUHBTOOL)
    add_custom_command(TARGET uhound POST_BUILD
        COMMAND ${WUHBTOOL} "$<TARGET_FILE_DIR:uhound>/uhound.rpx" "${CMAKE_BINARY_DIR}/uhound.wuhb"
            --name="uHound"
            --short-name="uHound"
            --author="ollieisonline"
            --icon="${CMAKE_CURRENT_SOURCE_DIR}/icon.png"
        COMMENT "Packing uhound.wuhb"
    )
else()
    message(WARNING "wuhbtool not found -- you'll get uhound.rpx but no .wuhb. Install the wiiu-dev group with pacman.")
endif()
