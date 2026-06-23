cmake_minimum_required(VERSION 3.8)
project(gtec_msgs)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(std_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/GenericRanging.msg"
  "msg/Ranging.msg"
  "msg/UWBRanging.msg"
  "msg/DWRanging.msg"
  "msg/PozyxRanging.msg"
  "msg/RangingDiff.msg"
  "msg/PozyxRangingWithCir.msg"
  "msg/ESP32S2FTMFrame.msg"
  "msg/ESP32S2FTMRanging.msg"
  "msg/ESP32S2FTMRangingExtra.msg"
  "msg/RadarCube.msg"
  "msg/RadarRangeAzimuth.msg"
  "msg/RadarRangeDoppler.msg"
  "msg/RadarFusedPointStamped.msg"
  "msg/DoorCounterEvent.msg"
  "msg/ZoneOccupancy.msg"
  DEPENDENCIES geometry_msgs std_msgs
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  set(ament_cmake_copyright_FOUND TRUE)
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
