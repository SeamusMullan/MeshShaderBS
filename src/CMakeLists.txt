set(SOURCES
    main.cpp
    application.cpp
    renderer.cpp
    window.cpp
)

set(HEADERS
    main.hpp
    application.hpp
    renderer.hpp
    window.hpp
)

add_executable(${PROJECT_NAME} ${SOURCES} ${HEADERS})

target_include_directories(${PROJECT_NAME} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})

target_link_libraries(${PROJECT_NAME} PRIVATE SDL3::SDL3)
