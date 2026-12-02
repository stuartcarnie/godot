# [[[cog
#   import cog
#   from cmake_builders import list_files
#   cog.outl('set_abs(GODOT_MODULE_BETSY_SHADERS ${CMAKE_CURRENT_SOURCE_DIR}')
#   for file in list_files(cog, '.', exts=['glsl']):
#       cog.outl(f'        {file}')
#   cog.outl(')')
# ]]]
set_abs(GODOT_MODULE_BETSY_SHADERS ${CMAKE_CURRENT_SOURCE_DIR}
        alpha_stitch.glsl
        bc1.glsl
        bc4.glsl
        bc6h.glsl
        rgb_to_rgba.glsl
)
# [[[end]]]

set(BETSY_GENERATED_OUTPUT_DIR ${CMAKE_BINARY_INCLUDE_DIR}/modules/betsy)
string(REPLACE ${CMAKE_CURRENT_SOURCE_DIR} ${BETSY_GENERATED_OUTPUT_DIR} GODOT_MODULE_BETSY_SHADERS_GENERATED "${GODOT_MODULE_BETSY_SHADERS}")
string(REPLACE "glsl" "glsl.gen.h" GODOT_MODULE_BETSY_SHADERS_GENERATED "${GODOT_MODULE_BETSY_SHADERS_GENERATED}")
generate_shader_sources(glsl_raw "${GODOT_MODULE_BETSY_SHADERS}" "${GODOT_MODULE_BETSY_SHADERS_GENERATED}")

add_custom_target(generate_betsy_shaders DEPENDS ${GODOT_MODULE_BETSY_SHADERS_GENERATED})
set_target_properties(generate_betsy_shaders PROPERTIES FOLDER "generated")

#Apply them to the library
godot_add_library(godot-module-betsy FOLDER modules STATIC)
add_dependencies(godot-module-betsy generate_betsy_shaders)
# [[[cog
#   import cog
#   from cmake_builders import list_files
#   cog.outl('target_sources(godot-module-betsy PRIVATE')
#   for file in list_files(cog, '.'):
#       cog.outl(f'        {file}')
#   cog.outl(')')
# ]]]
target_sources(godot-module-betsy PRIVATE
        betsy_bc1.h
        image_compress_betsy.cpp
        image_compress_betsy.h
        register_types.cpp
        register_types.h
)
# [[[end]]]

target_link_libraries(godot-module-betsy
        PUBLIC
        core
        PRIVATE
        $<$<BOOL:${ENABLE_VULKAN}>:vulkan>
        $<$<BOOL:${ENABLE_METAL}>:metal>
)
target_include_directories(godot-module-betsy PRIVATE ${BETSY_GENERATED_OUTPUT_DIR})
target_compile_definitions(godot-module-betsy
        PRIVATE
        $<$<BOOL:${ENABLE_RENDERING_DEVICE}>:RD_ENABLED>
        $<$<AND:$<BOOL:${ENABLE_VULKAN}>,$<BOOL:${VULKAN_FOUND}>>:VULKAN_ENABLED>
        $<$<BOOL:${ENABLE_METAL}>:METAL_ENABLED>
)

group_target_sources(godot-module-betsy)
