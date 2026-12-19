cmake_minimum_required(VERSION 3.25)

option(JOB_TEST_BENCHMARKS "Build and run benchmarks (Release only)" ON)
option(JOB_CI_BUILD "Build for continuous integration" OFF)

add_executable(test_job_net
    main.cpp
    # Utils and local helper
    ../transient_test_file.h
    test_loop.h
    test_url.cpp
    test_ipaddr.cpp
    test_http_header.cpp

    # sockets
    test_tcp_socket.cpp
    test_udp_socket.cpp
    test_unix_socket.cpp
    test_ssl_socket.cpp

    # # Clients / server testing
    test_tcp_client_server.cpp
    test_udp_client_server.cpp
    test_unix_client_server.cpp
    test_ssl_client_server.cpp

    # # http
    test_http_method.cpp
    test_http_status.cpp
    test_http_request.cpp
    test_http_response.cpp
    test_http_parser.cpp
    test_http_client.cpp

    # # later / independent
    # test_http_auth.cpp
    # test_aws4_signer.cpp
)

if(CMAKE_BUILD_TYPE STREQUAL "Release" AND JOB_TEST_BENCHMARKS)
    message(STATUS "Building benchmarks into tests")
    target_compile_definitions(test_job_net PRIVATE JOB_TEST_BENCHMARKS)
elseif(JOB_TEST_BENCHMARKS)
    message(STATUS "Benchmarks require a Release build")
else()
    message(STATUS "Benchmarks disabled")
endif()

if(JOB_CI_BUILD)
    target_compile_definitions(test_job_net PRIVATE JOB_CI_BUILD)
endif()

target_compile_options(test_job_net PRIVATE
    -freflection
    -fcontracts
)

target_link_options(test_job_net PRIVATE
    -fcontracts
)

set_target_properties(test_job_net PROPERTIES
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
)

target_link_libraries(test_job_net PRIVATE
    Catch2::Catch2WithMain
    Threads::Threads
    PkgConfig::LibOpenSSL
    Job::Threads
    Job::Crypto
    Job::Net
)

add_test(NAME job_net COMMAND test_job_net)