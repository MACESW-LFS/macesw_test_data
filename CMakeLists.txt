cmake_minimum_required(VERSION 3.21)

project(macesw_test_data LANGUAGES NONE)

include(GNUInstallDirs)

set(macesw_test_data_build_dir ${CMAKE_BINARY_DIR}/test)
file(MAKE_DIRECTORY ${macesw_test_data_build_dir})

set(macesw_regression_data_root ${PROJECT_SOURCE_DIR}/macesw_regression_data.root)
configure_file(${macesw_regression_data_root} ${macesw_test_data_build_dir} COPYONLY)
