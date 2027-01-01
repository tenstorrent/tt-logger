cmake_minimum_required(VERSION 3.14)
project(tt-logger VERSION 1.1.9 LANGUAGES CXX)

include(GNUInstallDirs)

option(
    TT_LOGGER_SPDLOG_HEADER_ONLY
    "Use spdlog in header-only mode. When OFF (default), links against the compiled spdlog library for significantly faster build times."
    OFF
)
option(
    TT_LOGGER_FMT_HEADER_ONLY
    "Use fmt in header-only mode. When OFF, links against the compiled fmt library for faster build times."
    ON
)

if(TT_LOGGER_FMT_HEADER_ONLY)
    set(_tt_logger_fmt_target fmt::fmt-header-only)
    set(_tt_logger_spdlog_fmt_option "SPDLOG_FMT_EXTERNAL_HO ON")
else()
    set(_tt_logger_fmt_target fmt::fmt)
    set(_tt_logger_spdlog_fmt_option "SPDLOG_FMT_EXTERNAL ON")
endif()
message(STATUS "tt-logger: using fmt target ${_tt_logger_fmt_target}")

include(cmake/CPM.cmake)
if(NOT TARGET ${_tt_logger_fmt_target})
    cpmaddpackage(NAME fmt GITHUB_REPOSITORY fmtlib/fmt GIT_TAG 11.1.4)
endif()

if(NOT TARGET spdlog::spdlog AND NOT TARGET spdlog::spdlog_header_only)
    cpmaddpackage(
        NAME spdlog
        GITHUB_REPOSITORY gabime/spdlog
        VERSION 1.15.2
        OPTIONS
            "${_tt_logger_spdlog_fmt_option}"
            "SPDLOG_INSTALL ON"
    )
endif()

if(TT_LOGGER_SPDLOG_HEADER_ONLY)
    set(_tt_logger_spdlog_target spdlog::spdlog_header_only)
else()
    set(_tt_logger_spdlog_target spdlog::spdlog)
endif()
message(STATUS "tt-logger: using spdlog target ${_tt_logger_spdlog_target}")

# Header-only library
add_library(${PROJECT_NAME} INTERFACE)
add_library(${PROJECT_NAME}::${PROJECT_NAME} ALIAS ${PROJECT_NAME})

if(CMAKE_VERSION VERSION_GREATER_EQUAL 3.23)
    target_sources(
        ${PROJECT_NAME}
        INTERFACE
            FILE_SET api
            TYPE HEADERS
            BASE_DIRS ${CMAKE_CURRENT_SOURCE_DIR}/include
            FILES
                include/${PROJECT_NAME}/tt-logger.hpp
    )
endif()

target_include_directories(
    ${PROJECT_NAME}
    INTERFACE $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
)

if(CMAKE_VERSION VERSION_LESS 3.23)
    target_include_directories(
        ${PROJECT_NAME}
        INTERFACE $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
    )
endif()

target_link_libraries(
    ${PROJECT_NAME}
    INTERFACE ${_tt_logger_spdlog_target} ${_tt_logger_fmt_target}
)

option(TT_LOGGER_INSTALL "Configure for installation" OFF)

if(TT_LOGGER_INSTALL)
    if(CMAKE_VERSION VERSION_GREATER_EQUAL 3.23)
        install(
            TARGETS ${PROJECT_NAME}
            EXPORT ${PROJECT_NAME}-targets
            FILE_SET api
                DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
                COMPONENT ${PROJECT_NAME}-dev
        )
    else()
        install(
            TARGETS ${PROJECT_NAME}
            EXPORT ${PROJECT_NAME}-targets
            COMPONENT
            ${PROJECT_NAME}-dev
        )
        install(
            DIRECTORY include/
            DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
            COMPONENT ${PROJECT_NAME}-dev
        )
    endif()

    # Install export file
    install(
        EXPORT ${PROJECT_NAME}-targets
        FILE ${PROJECT_NAME}-targets.cmake
        NAMESPACE ${PROJECT_NAME}::
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
        COMPONENT ${PROJECT_NAME}-dev
    )

    include(CMakePackageConfigHelpers)

    write_basic_package_version_file(
        "${CMAKE_CURRENT_BINARY_DIR}/cmake/${PROJECT_NAME}-config-version.cmake"
        VERSION ${PROJECT_VERSION}
        COMPATIBILITY SameMajorVersion
    )

    configure_package_config_file(
        "${CMAKE_CURRENT_SOURCE_DIR}/cmake/${PROJECT_NAME}-config.cmake.in"
        "${CMAKE_CURRENT_BINARY_DIR}/cmake/${PROJECT_NAME}-config.cmake"
        INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
    )

    install(
        FILES
            "${CMAKE_CURRENT_BINARY_DIR}/cmake/${PROJECT_NAME}-config.cmake"
            "${CMAKE_CURRENT_BINARY_DIR}/cmake/${PROJECT_NAME}-config-version.cmake"
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/${PROJECT_NAME}
        COMPONENT ${PROJECT_NAME}-dev
    )
endif()

option(TT_LOGGER_BUILD_TESTING "Build tests" OFF)
if(TT_LOGGER_BUILD_TESTING)
    enable_testing()
    add_subdirectory(tests)
endif()
