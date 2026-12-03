cmake_minimum_required(VERSION 3.8)
project(sfg_remote)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

cmake_policy(SET CMP0072 NEW)

# ########################################################################################################
# Find dependencies.                                                                                     #
# ########################################################################################################
find_package(ament_cmake REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(image_transport REQUIRED)
find_package(magic_enum REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_components REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(sfg_agent_msgs REQUIRED)
find_package(sfg_hardware_interface_msgs REQUIRED)
find_package(sfg_imgui_vendor REQUIRED)
find_package(sfg_utils REQUIRED)

# ########################################################################################################
# Add nodes and libraries.                                                                               #
# ########################################################################################################
sfg_utils__add_component("remote" "${PROJECT_NAME}::Remote"
    SOURCES
    "src/app/agent_manager.cpp"
    "src/app/image_feed.cpp"
    "src/app/remote_gui.cpp"
    "src/remote.cpp"
    "src/remote_component.cpp"
    DEPENDENCIES
    PRIVATE
    magic_enum::magic_enum
    rclcpp_components::component
    sfg_utils::sfg_utils
    PUBLIC
    cv_bridge::cv_bridge
    geometry_msgs::geometry_msgs
    image_transport::image_transport
    rclcpp::rclcpp
    sensor_msgs::sensor_msgs
    sfg_agent_msgs::sfg_agent_msgs
    sfg_hardware_interface_msgs::sfg_hardware_interface_msgs
    sfg_imgui_vendor::sfg_imgui_vendor
    EXPORT_DEPENDENCIES
    cv_bridge
    geometry_msgs
    image_transport
    rclcpp
    sensor_msgs
    sfg_agent_msgs
    sfg_hardware_interface_msgs
    sfg_imgui_vendor
)

if(BUILD_TESTING)
    find_package(ament_lint_auto REQUIRED)

    # the following line skips the linter which checks for copyrights
    # comment the line when a copyright and license is added to all source files
    set(ament_cmake_copyright_FOUND TRUE)

    # the following line skips cpplint (only works in a git repo)
    # comment the line when this package is in a git repo and when
    # a copyright and license is added to all source files
    set(ament_cmake_cpplint_FOUND TRUE)
    ament_lint_auto_find_test_dependencies()
endif()

ament_package()
