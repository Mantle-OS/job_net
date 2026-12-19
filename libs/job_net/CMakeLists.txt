cmake_minimum_required(VERSION 3.25)
project(JosephsOddBuilder_Net
    VERSION 0.1
    DESCRIPTION "Networking I/O abstraction layer for Joseph's Odd Builder"
    LANGUAGES CXX
)

set(JOBNET_HEADERS
    isocket_io.h
    job_iana.h
    job_http_header.h
    job_url.h
)

set(JOBNET_SOURCES
    job_url.cpp
    job_http_header.cpp
    isocket_io.cpp
)

set(JOBNET_AUTH_HEADERS
    auth/job_http_auth_type.h
    auth/job_ihttp_auth.h
    auth/job_bearer_auth.h
    auth/job_token_auth.h
    auth/job_api_key_auth.h
    auth/job_basic_auth.h
    auth/job_custom_auth.h
    auth/job_aws4_auth.h
    auth/job_http_auth_factory.h
    # utils
    auth/job_aws4_signer.h
)

set(JOBNET_AUTH_SOURCES
    auth/job_ihttp_auth.cpp

    auth/job_bearer_auth.cpp
    auth/job_token_auth.cpp
    auth/job_api_key_auth.cpp
    auth/job_basic_auth.cpp
    auth/job_custom_auth.cpp
    auth/job_aws4_auth.cpp
    auth/job_http_auth_factory.cpp
    # utils
    auth/job_aws4_signer.cpp
)

set(JOBNET_HTTP_HEADERS
    http/job_http_method.h
    http/job_http_status_code.h
    http/job_http_status.h
    ## Blocked till auth is done
    http/job_http_request.h
    http/job_http_response.h
    http/job_http_parser.h
    http/job_http_client.h
)

set(JOBNET_HTTP_SOURCES
    http/job_http_status.cpp
    ## Blocked till auth is done
    http/job_http_request.cpp
    http/job_http_response.cpp
    http/job_http_parser.cpp
    http/job_http_client.cpp
)

set(JOBNET_RESOLVE_HEADERS
    resolve/job_ipaddr.h
    resolve/job_resolver.h
    resolve/job_ssl_context.h
    resolve/job_ssl_error.h
    resolve/job_proxy_config.h
)

set(JOBNET_RESOLVE_SOURCES
    resolve/job_ipaddr.cpp
    resolve/job_resolver.cpp

    resolve/job_ssl_error.cpp
    resolve/job_ssl_context.cpp
)

set(JOBNET_SOCKETS_HEADERS
    sockets/job_socket_error.h
    sockets/job_socket_io_result.h
    sockets/tcp_socket.h
    sockets/udp_socket.h
    sockets/unix_socket.h
    sockets/ssl_socket.h
)

set(JOBNET_SOCKETS_SOURCES
    sockets/job_socket_error.cpp
    sockets/tcp_socket.cpp
    sockets/udp_socket.cpp
    sockets/unix_socket.cpp
    sockets/ssl_socket.cpp
)

set(JOBNET_SERVERS_HEADERS
    servers/tcp_server.h
    servers/udp_server.h
    servers/unix_socket_server.h
    servers/ssl_server.h
)

set(JOBNET_SERVERS_SOURCES
    servers/tcp_server.cpp
    servers/udp_server.cpp
    servers/unix_socket_server.cpp
    servers/ssl_server.cpp
)

set(JOBNET_CLIENTS_HEADERS
    clients/tcp_client.h
    clients/udp_client.h
    clients/unix_socket_client.h
    clients/ssl_client.h
)

set(JOBNET_CLIENTS_SOURCES
    clients/tcp_client.cpp
    clients/udp_client.cpp
    clients/unix_socket_client.cpp
    clients/ssl_client.cpp
)

set(JOBNET_COMPILE_THIS
    ${JOBNET_HEADERS}           ${JOBNET_SOURCES}
    ${JOBNET_RESOLVE_HEADERS}   ${JOBNET_RESOLVE_SOURCES}
    ${JOBNET_SOCKETS_HEADERS}   ${JOBNET_SOCKETS_SOURCES}
    ${JOBNET_SERVERS_HEADERS}   ${JOBNET_SERVERS_SOURCES}
    ${JOBNET_CLIENTS_HEADERS}   ${JOBNET_CLIENTS_SOURCES}
    ${JOBNET_HTTP_HEADERS}      ${JOBNET_HTTP_SOURCES}
    ${JOBNET_AUTH_HEADERS}      ${JOBNET_AUTH_SOURCES}
)

set(JOBNET_EXPORT ${CMAKE_CURRENT_BINARY_DIR}/jobnet_export.h)

if(BUILD_SHARED_LIBS)
    add_library(JosephsOddBuilder_Net SHARED ${JOBNET_COMPILE_THIS})
else()
    add_library(JosephsOddBuilder_Net STATIC ${JOBNET_COMPILE_THIS})
    target_compile_definitions(JosephsOddBuilder_Net PUBLIC JOBNET_STATIC_DEFINE)
endif()
add_library(Job::Net ALIAS JosephsOddBuilder_Net)

generate_export_header(JosephsOddBuilder_Net
    BASE_NAME JOBNET
    EXPORT_FILE_NAME "${JOBNET_EXPORT}"
)

target_compile_options(JosephsOddBuilder_Net PRIVATE
    -freflection
    -fcontracts
)

target_link_options(JosephsOddBuilder_Net PRIVATE
    -fcontracts
)

set_target_properties(JosephsOddBuilder_Net PROPERTIES
    EXPORT_NAME Net
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    OUTPUT_NAME "JobNet"
    CXX_STANDARD 26
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS OFF
    CXX_VISIBILITY_PRESET hidden
    VISIBILITY_INLINES_HIDDEN ON
)

target_include_directories(JosephsOddBuilder_Net PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/resolve>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net/resolve>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/sockets>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net/sockets>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/clients>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net/clients>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/servers>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net/servers>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/http>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net/http>

    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/auth>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/job_net/auth>

    ## export file
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
)

target_link_libraries(JosephsOddBuilder_Net PRIVATE
    atomic
    Threads::Threads
    PkgConfig::LibOpenSSL
    PkgConfig::LibCrypto
    Job::Core
    Job::Threads
    Job::Crypto
)

install(TARGETS JosephsOddBuilder_Net
    EXPORT JobNetTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net
)

install(FILES ${JOBNET_EXPORT}          DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net)
install(FILES ${JOBNET_HEADERS}         DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net)
install(FILES ${JOBNET_RESOLVE_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net/resolve)
install(FILES ${JOBNET_SOCKETS_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net/sockets)
install(FILES ${JOBNET_CLIENTS_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net/clients)
install(FILES ${JOBNET_SERVERS_HEADERS} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net/servers)
install(FILES ${JOBNET_HTTP_HEADERS}    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net/http)
install(FILES ${JOBNET_AUTH_HEADERS}    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/job_net/auth)

# [pkgconfig]
set(JOBNET_PC_CFLAGS "")
if(NOT BUILD_SHARED_LIBS)
    set(JOBNET_PC_CFLAGS "-DJOBNET_STATIC_DEFINE")
endif()

set(PKGCONFIG_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/pkgconfig")
set(PKGCONFIG_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobNet.pc")
configure_file("${CMAKE_CURRENT_SOURCE_DIR}/JobNet.pc.in" "${PKGCONFIG_FILE}" @ONLY)
install(FILES "${PKGCONFIG_FILE}" DESTINATION "${PKGCONFIG_INSTALL_DIR}")

# [Cmake packaging]
set(JOBNET_CMAKE_INSTALL ${CMAKE_INSTALL_LIBDIR}/cmake/JobNet)

install(EXPORT JobNetTargets
    FILE JobNetTargets.cmake
    NAMESPACE Job::
    DESTINATION "${JOBNET_CMAKE_INSTALL}"
)

set(JOBNET_VERSION_FILE "${CMAKE_CURRENT_BINARY_DIR}/JobNetConfigVersion.cmake")
write_basic_package_version_file(
    "${JOBNET_VERSION_FILE}"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)
install(FILES ${JOBNET_VERSION_FILE} DESTINATION ${JOBNET_CMAKE_INSTALL})

set(JOBNET_CONFIG_FILE ${CMAKE_CURRENT_BINARY_DIR}/JobNetConfig.cmake)
configure_package_config_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/JobNetConfig.cmake.in"
    "${JOBNET_CONFIG_FILE}"
    INSTALL_DESTINATION "${JOBNET_CMAKE_INSTALL}"
)
install(FILES ${JOBNET_CONFIG_FILE} DESTINATION ${JOBNET_CMAKE_INSTALL})