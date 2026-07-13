cmake_minimum_required(VERSION 3.20)
project(OpenGLTemplate)  # <-- change this when duplicating

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# ── Paths to shared opengl-lab resources ───────────────────────────────────
set(OGL_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")
set(SHARED_INCLUDE "${OGL_ROOT}/include")
set(SHARED_GLAD_C  "${OGL_ROOT}/glad.c")

# ── GLFW via FetchContent (cross-platform, no .lib needed) ─────────────────
include(FetchContent)
FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG        3.4
    GIT_SHALLOW    TRUE
)
set(GLFW_BUILD_DOCS     OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(glfw)

# ── ImGui sources ──────────────────────────────────────────────────────────
set(IMGUI_DIR "${SHARED_INCLUDE}/imgui")
set(IMGUI_SOURCES
    ${IMGUI_DIR}/imgui.cpp
    ${IMGUI_DIR}/imgui_demo.cpp
    ${IMGUI_DIR}/imgui_draw.cpp
    ${IMGUI_DIR}/imgui_tables.cpp
    ${IMGUI_DIR}/imgui_widgets.cpp
    ${IMGUI_DIR}/backends/imgui_impl_glfw.cpp
    ${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp
    ${SHARED_GLAD_C}
)

add_executable(${PROJECT_NAME}
    src/main.cpp
    ${IMGUI_SOURCES}
)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${SHARED_INCLUDE}
    ${SHARED_INCLUDE}/imgui
    ${SHARED_INCLUDE}/imgui/backends
    ${SHARED_INCLUDE}/glad
)

target_link_libraries(${PROJECT_NAME} PRIVATE
    glfw
    $<$<PLATFORM_ID:Windows>:opengl32>
    $<$<PLATFORM_ID:Linux>:GL>
    $<$<PLATFORM_ID:Darwin>:"-framework OpenGL">
)