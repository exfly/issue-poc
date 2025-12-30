# envoy + ext_authz + with_request_body, grpcurl hang

## related issue

- [istio/istio/issues/27777](https://github.com/istio/istio/issues/27777), add `pack_as_bytes: true` not work
- [istio/istio/issues/31773](https://github.com/istio/istio/issues/31773)

## prepare

```bash
go run server/*.go
```

```bash
envoy -c envoy/config.yaml --log-level debug
```

## verify

```bash
grpcurl -plaintext 127.0.0.1:50050 list
```

expected：

```bash
envoy.service.auth.v3.Authorization
greet.GreetService
grpc.reflection.v1.ServerReflection
grpc.reflection.v1alpha.ServerReflection
```

result：

```bash
# hang
```

envoy log

```
[2025-12-30 15:33:40.437][54308294][info][main] [source/server/server.cc:467] initializing epoch 0 (base id=0, hot restart version=disabled)
[2025-12-30 15:33:40.437][54308294][info][main] [source/server/server.cc:469] statically linked extensions:
[2025-12-30 15:33:40.437][54308294][info][main] [source/server/server.cc:471]   envoy.tracers: envoy.tracers.datadog, envoy.tracers.fluentd, envoy.tracers.opentelemetry, envoy.tracers.skywalking, envoy.tracers.xray, envoy.tracers.zipkin, envoy.zipkin
[2025-12-30 15:33:40.437][54308294][info][main] [source/server/server.cc:471]   envoy.quic.connection_id_generator: envoy.quic.connection_id_generator.quic_lb, envoy.quic.deterministic_connection_id_generator
[2025-12-30 15:33:40.437][54308294][info][main] [source/server/server.cc:471]   envoy.http.stateful_session: envoy.http.stateful_session.cookie, envoy.http.stateful_session.envelope, envoy.http.stateful_session.header
[2025-12-30 15:33:40.437][54308294][info][main] [source/server/server.cc:471]   envoy.bootstrap: envoy.bootstrap.internal_listener, envoy.bootstrap.reverse_tunnel.downstream_socket_interface, envoy.bootstrap.reverse_tunnel.upstream_socket_interface, envoy.bootstrap.wasm, envoy.extensions.network.socket_interface.default_socket_interface
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.generic_proxy.codecs: envoy.generic_proxy.codecs.dubbo, envoy.generic_proxy.codecs.http1
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.thrift_proxy.transports: auto, framed, header, unframed
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.tracers.opentelemetry.resource_detectors: envoy.tracers.opentelemetry.resource_detectors.dynatrace, envoy.tracers.opentelemetry.resource_detectors.environment, envoy.tracers.opentelemetry.resource_detectors.static_config
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.access_loggers.extension_filters: envoy.access_loggers.extension_filters.cel
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.filters.udp.session: envoy.filters.udp.session.dynamic_forward_proxy, envoy.filters.udp.session.http_capsule
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.health_check.event_sinks: envoy.health_check.event_sink.file
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.resource_monitors: envoy.resource_monitors.cgroup_memory, envoy.resource_monitors.cpu_utilization, envoy.resource_monitors.fixed_heap, envoy.resource_monitors.injected_resource
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.ext_proc.response_processors: envoy.extensions.http.ext_proc.save_processing_response
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.upstream.local_address_selector: envoy.upstream.local_address_selector.default_local_address_selector
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.dubbo_proxy.filters: envoy.filters.dubbo.router
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.custom_response: envoy.extensions.http.custom_response.local_response_policy, envoy.extensions.http.custom_response.redirect_policy
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.health_checkers: envoy.health_checkers.grpc, envoy.health_checkers.http, envoy.health_checkers.redis, envoy.health_checkers.tcp, envoy.health_checkers.thrift
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.upstreams: envoy.filters.connection_pools.tcp.generic
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.formatter: envoy.formatter.cel, envoy.formatter.metadata, envoy.formatter.req_without_query
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.network.input: envoy.matching.inputs.application_protocol, envoy.matching.inputs.destination_ip, envoy.matching.inputs.destination_port, envoy.matching.inputs.direct_source_ip, envoy.matching.inputs.dns_san, envoy.matching.inputs.filter_state, envoy.matching.inputs.network_namespace, envoy.matching.inputs.server_name, envoy.matching.inputs.source_ip, envoy.matching.inputs.source_port, envoy.matching.inputs.source_type, envoy.matching.inputs.subject, envoy.matching.inputs.transport_protocol, envoy.matching.inputs.uri_san
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.retry_priorities: envoy.retry_priorities.previous_priorities
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.dubbo_proxy.protocols: dubbo
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.transport_sockets.downstream: envoy.transport_sockets.alts, envoy.transport_sockets.quic, envoy.transport_sockets.raw_buffer, envoy.transport_sockets.starttls, envoy.transport_sockets.tap, envoy.transport_sockets.tcp_stats, envoy.transport_sockets.tls, raw_buffer, starttls, tls
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.cache: envoy.extensions.http.cache.file_system_http_cache, envoy.extensions.http.cache.simple
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.router.cluster_specifier_plugin: envoy.router.cluster_specifier_plugin.lua, envoy.router.cluster_specifier_plugin.matcher
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.path.rewrite: envoy.path.rewrite.uri_template.uri_template_rewriter
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.built_in_formatters: envoy.built_in_formatters.cel, envoy.built_in_formatters.http.default, envoy.built_in_formatters.metadata, envoy.built_in_formatters.stream_info.default, envoy.built_in_formatters.xfcc_value
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.ssl.server_context_factory: envoy.ssl.server_context_factory.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.http.custom_matchers: envoy.matching.custom_matchers.domain_matcher, envoy.matching.custom_matchers.ip_range_matcher
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.load_balancing_policies: envoy.load_balancing_policies.client_side_weighted_round_robin, envoy.load_balancing_policies.cluster_provided, envoy.load_balancing_policies.least_request, envoy.load_balancing_policies.maglev, envoy.load_balancing_policies.override_host, envoy.load_balancing_policies.random, envoy.load_balancing_policies.ring_hash, envoy.load_balancing_policies.round_robin, envoy.load_balancing_policies.subset
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.tracers.opentelemetry.samplers: envoy.tracers.opentelemetry.samplers.always_on, envoy.tracers.opentelemetry.samplers.cel, envoy.tracers.opentelemetry.samplers.dynatrace, envoy.tracers.opentelemetry.samplers.parent_based, envoy.tracers.opentelemetry.samplers.trace_id_ratio_based
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.quic.server.crypto_stream: envoy.quic.crypto_stream.server.quiche
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.network.dns_resolver: envoy.network.dns_resolver.apple, envoy.network.dns_resolver.cares, envoy.network.dns_resolver.getaddrinfo
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.filters.http: envoy.bandwidth_limit, envoy.buffer, envoy.cors, envoy.csrf, envoy.ext_authz, envoy.ext_proc, envoy.extensions.filters.http.dynamic_modules, envoy.fault, envoy.filters.http.adaptive_concurrency, envoy.filters.http.admission_control, envoy.filters.http.alternate_protocols_cache, envoy.filters.http.api_key_auth, envoy.filters.http.aws_lambda, envoy.filters.http.aws_request_signing, envoy.filters.http.bandwidth_limit, envoy.filters.http.basic_auth, envoy.filters.http.buffer, envoy.filters.http.cache, envoy.filters.http.cache_v2, envoy.filters.http.cdn_loop, envoy.filters.http.composite, envoy.filters.http.compressor, envoy.filters.http.connect_grpc_bridge, envoy.filters.http.cors, envoy.filters.http.credential_injector, envoy.filters.http.csrf, envoy.filters.http.custom_response, envoy.filters.http.decompressor, envoy.filters.http.dynamic_forward_proxy, envoy.filters.http.ext_authz, envoy.filters.http.ext_proc, envoy.filters.http.fault, envoy.filters.http.file_system_buffer, envoy.filters.http.gcp_authn, envoy.filters.http.geoip, envoy.filters.http.grpc_field_extraction, envoy.filters.http.grpc_http1_bridge, envoy.filters.http.grpc_http1_reverse_bridge, envoy.filters.http.grpc_json_reverse_transcoder, envoy.filters.http.grpc_json_transcoder, envoy.filters.http.grpc_stats, envoy.filters.http.grpc_web, envoy.filters.http.header_mutation, envoy.filters.http.header_to_metadata, envoy.filters.http.health_check, envoy.filters.http.ip_tagging, envoy.filters.http.json_to_metadata, envoy.filters.http.jwt_authn, envoy.filters.http.local_ratelimit, envoy.filters.http.lua, envoy.filters.http.match_delegate, envoy.filters.http.mcp, envoy.filters.http.oauth2, envoy.filters.http.on_demand, envoy.filters.http.original_src, envoy.filters.http.proto_message_extraction, envoy.filters.http.rate_limit_quota, envoy.filters.http.ratelimit, envoy.filters.http.rbac, envoy.filters.http.router, envoy.filters.http.set_filter_state, envoy.filters.http.set_metadata, envoy.filters.http.stateful_session, envoy.filters.http.tap, envoy.filters.http.thrift_to_metadata, envoy.filters.http.wasm, envoy.geoip, envoy.grpc_http1_bridge, envoy.grpc_json_transcoder, envoy.grpc_web, envoy.health_check, envoy.ip_tagging, envoy.local_rate_limit, envoy.lua, envoy.rate_limit, envoy.router
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.srds_factory: envoy.srds_factory.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.common_inputs: envoy.matching.common_inputs.environment_variable
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.access_loggers: envoy.access_loggers.file, envoy.access_loggers.fluentd, envoy.access_loggers.http_grpc, envoy.access_loggers.open_telemetry, envoy.access_loggers.stderr, envoy.access_loggers.stdout, envoy.access_loggers.tcp_grpc, envoy.access_loggers.wasm, envoy.file_access_log, envoy.fluentd_access_log, envoy.http_grpc_access_log, envoy.open_telemetry_access_log, envoy.stderr_access_log, envoy.stdout_access_log, envoy.tcp_grpc_access_log, envoy.wasm_access_log
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.transport_sockets.upstream: envoy.transport_sockets.alts, envoy.transport_sockets.http_11_proxy, envoy.transport_sockets.internal_upstream, envoy.transport_sockets.quic, envoy.transport_sockets.raw_buffer, envoy.transport_sockets.starttls, envoy.transport_sockets.tap, envoy.transport_sockets.tcp_stats, envoy.transport_sockets.tls, envoy.transport_sockets.upstream_proxy_protocol, raw_buffer, starttls, tls
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.path.match: envoy.path.match.uri_template.uri_template_matcher
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.config_subscription: envoy.config_subscription.ads, envoy.config_subscription.ads_collection, envoy.config_subscription.aggregated_grpc_collection, envoy.config_subscription.delta_grpc, envoy.config_subscription.delta_grpc_collection, envoy.config_subscription.filesystem, envoy.config_subscription.filesystem_collection, envoy.config_subscription.grpc, envoy.config_subscription.rest
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.resolvers: envoy.ip, envoy.resolvers.reverse_connection
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.clusters: envoy.cluster.dns, envoy.cluster.eds, envoy.cluster.logical_dns, envoy.cluster.original_dst, envoy.cluster.static, envoy.cluster.strict_dns, envoy.clusters.aggregate, envoy.clusters.dynamic_forward_proxy, envoy.clusters.redis, envoy.clusters.reverse_connection
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.route.early_data_policy: envoy.route.early_data_policy.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.ext_proc.processing_request_modifiers: envoy.extensions.http.ext_proc.mapped_attribute_builder
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.geoip_providers: envoy.geoip_providers.maxmind
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   quic.http_server_connection: quic.http_server_connection.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.action: envoy.matching.actions.format_string, filter-chain-name
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.quic.proof_source: envoy.quic.proof_source.filter_chain
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.udp_packet_writer: envoy.udp_packet_writer.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.thrift_proxy.protocols: auto, binary, binary/non-strict, compact, twitter
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.network.custom_matchers: envoy.matching.custom_matchers.domain_matcher, envoy.matching.custom_matchers.ip_range_matcher
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.request_id: envoy.request_id.uuid
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.string_matcher: envoy.string_matcher.lua
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.injected_credentials: envoy.http.injected_credentials.generic, envoy.http.injected_credentials.oauth2
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.rds_factory: envoy.rds_factory.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.regex_engines: envoy.regex_engines.google_re2
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.compression.compressor: envoy.compression.brotli.compressor, envoy.compression.gzip.compressor, envoy.compression.zstd.compressor
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.quic.server_preferred_address: quic.server_preferred_address.datasource, quic.server_preferred_address.fixed
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.rate_limit_descriptors: envoy.rate_limit_descriptors.expr
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.connection_handler: envoy.connection_handler.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.wasm.runtime: envoy.wasm.runtime.null, envoy.wasm.runtime.v8
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.rbac.principals: envoy.rbac.principals.mtls_authenticated
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.filters.listener: envoy.filters.listener.http_inspector, envoy.filters.listener.local_ratelimit, envoy.filters.listener.original_dst, envoy.filters.listener.original_src, envoy.filters.listener.proxy_protocol, envoy.filters.listener.tls_inspector, envoy.listener.http_inspector, envoy.listener.original_dst, envoy.listener.original_src, envoy.listener.proxy_protocol, envoy.listener.tls_inspector
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.upstream_options: envoy.extensions.upstreams.http.v3.HttpProtocolOptions, envoy.extensions.upstreams.tcp.v3.TcpProtocolOptions, envoy.upstreams.http.http_protocol_options, envoy.upstreams.tcp.tcp_protocol_options
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.stateful_header_formatters: envoy.http.stateful_header_formatters.preserve_case, preserve_case
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.original_ip_detection: envoy.http.original_ip_detection.custom_header, envoy.http.original_ip_detection.xff
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.grpc_credentials: envoy.grpc_credentials.default, envoy.grpc_credentials.file_based_metadata
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.filters.network: envoy.echo, envoy.ext_authz, envoy.filters.network.connection_limit, envoy.filters.network.direct_response, envoy.filters.network.dubbo_proxy, envoy.filters.network.echo, envoy.filters.network.ext_authz, envoy.filters.network.ext_proc, envoy.filters.network.generic_proxy, envoy.filters.network.http_connection_manager, envoy.filters.network.local_ratelimit, envoy.filters.network.mongo_proxy, envoy.filters.network.ratelimit, envoy.filters.network.rbac, envoy.filters.network.redis_proxy, envoy.filters.network.reverse_tunnel, envoy.filters.network.set_filter_state, envoy.filters.network.sni_cluster, envoy.filters.network.sni_dynamic_forward_proxy, envoy.filters.network.tcp_proxy, envoy.filters.network.thrift_proxy, envoy.filters.network.wasm, envoy.filters.network.zookeeper_proxy, envoy.http_connection_manager, envoy.mongo_proxy, envoy.ratelimit, envoy.redis_proxy, envoy.tcp_proxy
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.generic_proxy.filters: envoy.filters.generic.router
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.header_validators: envoy.http.header_validators.envoy_default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.dubbo_proxy.serializers: dubbo.hessian2
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.quic.connection_debug_visitor: envoy.quic.connection_debug_visitor.basic, envoy.quic.connection_debug_visitor.quic_stats
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.rbac.matchers: envoy.rbac.matchers.upstream_ip_port
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.common.key_value: envoy.key_value.file_based
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.cache_v2: envoy.extensions.http.cache_v2.file_system_http_cache, envoy.extensions.http.cache_v2.simple
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.guarddog_actions: envoy.watchdog.abort_action, envoy.watchdog.profile_action
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.compression.decompressor: envoy.compression.brotli.decompressor, envoy.compression.gzip.decompressor, envoy.compression.zstd.decompressor
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.tls.cert_validator: envoy.tls.cert_validator.default, envoy.tls.cert_validator.spiffe
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.config.validators: envoy.config.validators.minimum_clusters, envoy.config.validators.minimum_clusters_validator
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.http.input: envoy.matching.inputs.cel_data_input, envoy.matching.inputs.destination_ip, envoy.matching.inputs.destination_port, envoy.matching.inputs.direct_source_ip, envoy.matching.inputs.dns_san, envoy.matching.inputs.dynamic_metadata, envoy.matching.inputs.filter_state, envoy.matching.inputs.network_namespace, envoy.matching.inputs.request_headers, envoy.matching.inputs.request_trailers, envoy.matching.inputs.response_headers, envoy.matching.inputs.response_trailers, envoy.matching.inputs.server_name, envoy.matching.inputs.source_ip, envoy.matching.inputs.source_port, envoy.matching.inputs.source_type, envoy.matching.inputs.status_code_class_input, envoy.matching.inputs.status_code_input, envoy.matching.inputs.subject, envoy.matching.inputs.uri_san, query_params
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.retry_host_predicates: envoy.retry_host_predicates.omit_canary_hosts, envoy.retry_host_predicates.omit_host_metadata, envoy.retry_host_predicates.previous_hosts
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.filters.udp_listener: envoy.filters.udp.dns_filter, envoy.filters.udp_listener.udp_proxy
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   filter_state.object: envoy.filters.listener.original_dst.local_ip, envoy.filters.listener.original_dst.remote_ip, envoy.network.application_protocols, envoy.network.ip, envoy.network.transport_socket.original_dst_address, envoy.network.upstream_server_name, envoy.network.upstream_subject_alt_names, envoy.ratelimit.hits_addend, envoy.router.debug_config, envoy.string, envoy.tcp_proxy.cluster, envoy.tcp_proxy.disable_tunneling, envoy.tcp_proxy.per_connection_idle_timeout_ms, envoy.upstream.dynamic_host, envoy.upstream.dynamic_port
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   network.connection.client: default, envoy_internal
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.config_mux: envoy.config_mux.delta_grpc_mux_factory, envoy.config_mux.grpc_mux_factory, envoy.config_mux.new_grpc_mux_factory, envoy.config_mux.sotw_grpc_mux_factory
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.filters.http.upstream: envoy.buffer, envoy.ext_proc, envoy.extensions.filters.http.dynamic_modules, envoy.filters.http.admission_control, envoy.filters.http.aws_lambda, envoy.filters.http.aws_request_signing, envoy.filters.http.buffer, envoy.filters.http.composite, envoy.filters.http.credential_injector, envoy.filters.http.ext_proc, envoy.filters.http.header_mutation, envoy.filters.http.lua, envoy.filters.http.match_delegate, envoy.filters.http.upstream_codec, envoy.filters.http.wasm
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.thrift_proxy.filters: envoy.filters.thrift.header_to_metadata, envoy.filters.thrift.payload_to_metadata, envoy.filters.thrift.rate_limit, envoy.filters.thrift.router
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.stats_sinks: envoy.dog_statsd, envoy.graphite_statsd, envoy.metrics_service, envoy.open_telemetry_stat_sink, envoy.stat_sinks.dog_statsd, envoy.stat_sinks.graphite_statsd, envoy.stat_sinks.hystrix, envoy.stat_sinks.metrics_service, envoy.stat_sinks.open_telemetry, envoy.stat_sinks.statsd, envoy.stat_sinks.wasm, envoy.statsd
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.listener_manager_impl: envoy.listener_manager_impl.default, envoy.listener_manager_impl.validation
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.route_config_update_requester: envoy.route_config_update_requester.default
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.stat_matching_data.input: stat_full_name_match_input
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.input_matchers: envoy.matching.input_matchers.generic_request_matcher, envoy.matching.matchers.cel_matcher, envoy.matching.matchers.consistent_hashing, envoy.matching.matchers.ip, envoy.matching.matchers.metadata_matcher, envoy.matching.matchers.runtime_fraction
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.matching.generic_proxy_request_input.input: envoy.matching.generic_proxy.input.host, envoy.matching.generic_proxy.input.method, envoy.matching.generic_proxy.input.path, envoy.matching.generic_proxy.input.property, envoy.matching.generic_proxy.input.request, envoy.matching.generic_proxy.input.service
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.http.early_header_mutation: envoy.http.early_header_mutation.header_mutation
[2025-12-30 15:33:40.438][54308294][info][main] [source/server/server.cc:471]   envoy.internal_redirect_predicates: envoy.internal_redirect_predicates.allow_listed_routes, envoy.internal_redirect_predicates.previous_routes, envoy.internal_redirect_predicates.safe_cross_scheme
[2025-12-30 15:33:40.441][54308294][warning][misc] [source/common/protobuf/message_validator_impl.cc:23] Deprecated field: type envoy.config.cluster.v3.Cluster Using deprecated option 'envoy.config.cluster.v3.Cluster.http2_protocol_options' from file cluster.proto. This configuration will be removed from Envoy soon. Please see https://www.envoyproxy.io/docs/envoy/latest/version_history/version_history for details. If continued use of this field is absolutely necessary, see https://www.envoyproxy.io/docs/envoy/latest/configuration/operations/runtime#using-runtime-overrides-for-deprecated-features for how to apply a temporary and highly discouraged override.
[2025-12-30 15:33:40.441][54308294][warning][misc] [source/common/protobuf/message_validator_impl.cc:23] Deprecated field: type envoy.config.cluster.v3.Cluster Using deprecated option 'envoy.config.cluster.v3.Cluster.http2_protocol_options' from file cluster.proto. This configuration will be removed from Envoy soon. Please see https://www.envoyproxy.io/docs/envoy/latest/version_history/version_history for details. If continued use of this field is absolutely necessary, see https://www.envoyproxy.io/docs/envoy/latest/configuration/operations/runtime#using-runtime-overrides-for-deprecated-features for how to apply a temporary and highly discouraged override.
[2025-12-30 15:33:40.441][54308294][info][main] [source/server/server.cc:531] HTTP header map info:
[2025-12-30 15:33:40.441][54308294][info][main] [source/server/server.cc:534]   request header map: 664 bytes: :authority,:method,:path,:protocol,:scheme,accept,accept-encoding,access-control-request-headers,access-control-request-method,access-control-request-private-network,authentication,authorization,cache-control,cdn-loop,connection,content-encoding,content-length,content-type,expect,grpc-accept-encoding,grpc-timeout,if-match,if-modified-since,if-none-match,if-range,if-unmodified-since,keep-alive,origin,pragma,proxy-connection,proxy-status,referer,te,transfer-encoding,upgrade,user-agent,via,x-client-trace-id,x-envoy-attempt-count,x-envoy-decorator-operation,x-envoy-downstream-service-cluster,x-envoy-downstream-service-node,x-envoy-expected-rq-timeout-ms,x-envoy-external-address,x-envoy-force-trace,x-envoy-hedge-on-per-try-timeout,x-envoy-internal,x-envoy-ip-tags,x-envoy-is-timeout-retry,x-envoy-max-retries,x-envoy-original-host,x-envoy-original-path,x-envoy-original-url,x-envoy-retriable-header-names,x-envoy-retriable-status-codes,x-envoy-retry-grpc-on,x-envoy-retry-on,x-envoy-upstream-alt-stat-name,x-envoy-upstream-rq-per-try-timeout-ms,x-envoy-upstream-rq-timeout-alt-response,x-envoy-upstream-rq-timeout-ms,x-envoy-upstream-stream-duration-ms,x-forwarded-client-cert,x-forwarded-for,x-forwarded-host,x-forwarded-port,x-forwarded-proto,x-request-id
[2025-12-30 15:33:40.441][54308294][info][main] [source/server/server.cc:534]   request trailer map: 120 bytes: 
[2025-12-30 15:33:40.441][54308294][info][main] [source/server/server.cc:534]   response header map: 432 bytes: :status,access-control-allow-credentials,access-control-allow-headers,access-control-allow-methods,access-control-allow-origin,access-control-allow-private-network,access-control-expose-headers,access-control-max-age,age,cache-control,connection,content-encoding,content-length,content-type,date,etag,expires,grpc-message,grpc-status,keep-alive,last-modified,location,proxy-connection,proxy-status,server,transfer-encoding,upgrade,vary,via,x-envoy-attempt-count,x-envoy-decorator-operation,x-envoy-degraded,x-envoy-immediate-health-check-fail,x-envoy-ratelimited,x-envoy-upstream-canary,x-envoy-upstream-healthchecked-cluster,x-envoy-upstream-service-time,x-request-id
[2025-12-30 15:33:40.441][54308294][info][main] [source/server/server.cc:534]   response trailer map: 144 bytes: grpc-message,grpc-status
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.shrink_heap.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.447][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 0
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.447][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 1
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.447][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 2
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.447][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 3
[2025-12-30 15:33:40.447][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.448][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 4
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.448][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 5
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.448][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 6
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reduce_timeouts.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.stop_accepting_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reject_incoming_connections.
[2025-12-30 15:33:40.448][54308294][debug][main] [source/server/overload_manager_impl.cc:623] No overload action is configured for envoy.overload_actions.reset_high_memory_stream.
[2025-12-30 15:33:40.448][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:427] starting worker: 7
[2025-12-30 15:33:40.448][54308294][info][main] [source/server/server.cc:942] runtime: {}
[2025-12-30 15:33:40.448][54308294][info][main] [source/server/server.cc:420] Raised file descriptor limits from 1048575 to 9223372036854775807.
[2025-12-30 15:33:40.448][54308294][info][main] [source/server/server.cc:781] No admin address given, so no admin HTTP server started.
[2025-12-30 15:33:40.448][54308294][info][config] [source/server/configuration_impl.cc:181] loading tracing configuration
[2025-12-30 15:33:40.448][54308294][info][config] [source/server/configuration_impl.cc:132] loading 0 static secret(s)
[2025-12-30 15:33:40.448][54308294][info][config] [source/server/configuration_impl.cc:138] loading 2 cluster(s)
[2025-12-30 15:33:40.448][54308298][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.448][54308294][debug][upstream] [source/common/upstream/upstream_impl.cc:520] transport socket match, socket default selected for host with address 0.0.0.0:50051
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/upstream_impl.cc:520] transport socket match, socket default selected for host with address 0.0.0.0:50051
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/upstream_impl.cc:1706] initializing Primary cluster grpc_auth completed
[2025-12-30 15:33:40.449][54308294][debug][init] [source/common/init/manager_impl.cc:49] init manager Cluster grpc_auth contains no targets
[2025-12-30 15:33:40.449][54308294][debug][init] [source/common/init/watcher_impl.cc:14] init manager Cluster grpc_auth initialized, notifying ClusterImplBase
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:178] cm init: init complete: cluster=grpc_auth primary=0 secondary=0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:198] maybe finish initialize state: 0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:143] cm init: adding: cluster=grpc_auth primary=0 secondary=0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/upstream_impl.cc:1706] initializing Primary cluster grpc_greet completed
[2025-12-30 15:33:40.449][54308294][debug][init] [source/common/init/manager_impl.cc:49] init manager Cluster grpc_greet contains no targets
[2025-12-30 15:33:40.449][54308294][debug][init] [source/common/init/watcher_impl.cc:14] init manager Cluster grpc_greet initialized, notifying ClusterImplBase
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:178] cm init: init complete: cluster=grpc_greet primary=0 secondary=0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:198] maybe finish initialize state: 0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:143] cm init: adding: cluster=grpc_greet primary=0 secondary=0
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:198] maybe finish initialize state: 1
[2025-12-30 15:33:40.449][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:207] maybe finish initialize primary init clusters empty: true
[2025-12-30 15:33:40.449][54308294][info][config] [source/server/configuration_impl.cc:148] loading 1 listener(s)
[2025-12-30 15:33:40.449][54308294][debug][config] [source/server/configuration_impl.cc:150] listener #0:
[2025-12-30 15:33:40.449][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:602] begin add/update listener: name=listener_grpc hash=2464161207739946363
[2025-12-30 15:33:40.449][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:641] use full listener update path for listener name=listener_grpc hash=2464161207739946363
[2025-12-30 15:33:40.449][54308294][warning][config] [source/common/listener_manager/listener_impl.cc:1122] reuse_port was configured for TCP listener 'listener_grpc' and is being force disabled because Envoy is not running on Linux. See the documentation for more information.
[2025-12-30 15:33:40.449][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:91]   filter #0:
[2025-12-30 15:33:40.449][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:104]     name: envoy.filters.network.http_connection_manager
[2025-12-30 15:33:40.449][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:107]   config: {"@type":"type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager","stat_prefix":"grpc_json","route_config":{"name":"route","virtual_hosts":[{"name":"vh","domains":["*"],"routes":[{"match":{"prefix":"/grpc","grpc":{}},"route":{"cluster":"grpc_greet","timeout":"60s"}},{"match":{"prefix":"/greet.GreetService/","grpc":{}},"route":{"cluster":"grpc_greet","timeout":"60s"}}]}]},"http_filters":[{"name":"envoy.filters.http.ext_authz","typed_config":{"@type":"type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz","grpc_service":{"envoy_grpc":{"cluster_name":"grpc_auth"},"timeout":"0.500s"},"with_request_body":{"max_request_bytes":8192,"allow_partial_message":true,"pack_as_bytes":true},"status_on_error":{"code":"ServiceUnavailable"},"transport_api_version":"V3"}},{"name":"envoy.filters.http.router","typed_config":{"@type":"type.googleapis.com/envoy.extensions.filters.http.router.v3.Router"}}]}
[2025-12-30 15:33:40.450][54308294][debug][config] [./source/common/http/filter_chain_helper.h:114]     http filter #0
[2025-12-30 15:33:40.450][54308294][debug][config] [./source/common/http/filter_chain_helper.h:160]       name: envoy.filters.http.ext_authz
[2025-12-30 15:33:40.450][54308294][debug][config] [./source/common/http/filter_chain_helper.h:163]     config: {"@type":"type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz","grpc_service":{"envoy_grpc":{"cluster_name":"grpc_auth"},"timeout":"0.500s"},"with_request_body":{"max_request_bytes":8192,"allow_partial_message":true,"pack_as_bytes":true},"status_on_error":{"code":"ServiceUnavailable"},"transport_api_version":"V3"}
[2025-12-30 15:33:40.450][54308294][debug][config] [./source/common/http/filter_chain_helper.h:114]     http filter #1
[2025-12-30 15:33:40.450][54308294][debug][config] [./source/common/http/filter_chain_helper.h:160]       name: envoy.filters.http.router
[2025-12-30 15:33:40.450][54308294][debug][config] [./source/common/http/filter_chain_helper.h:163]     config: {"@type":"type.googleapis.com/envoy.extensions.filters.http.router.v3.Router"}
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/filter_chain_manager_impl.cc:163] new fc_contexts has 1 filter chains, including 1 newly built
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/manager_impl.cc:24] added target Listener-init-target listener_grpc to init manager Server
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_impl.cc:177] Create listen socket for listener listener_grpc on address 0.0.0.0:50050
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_impl.cc:187] listener_grpc: Setting socket options succeeded
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_impl.cc:126] Set listener listener_grpc socket factory local address to 0.0.0.0:50050
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_impl.cc:985] add active listener: name=listener_grpc, original_hash=2464161207739946363, tag=1, address=0.0.0.0:50050
[2025-12-30 15:33:40.451][54308294][info][config] [source/server/configuration_impl.cc:164] loading stats configuration
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/manager_impl.cc:49] init manager RTDS contains no targets
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/watcher_impl.cc:14] init manager RTDS initialized, notifying RTDS
[2025-12-30 15:33:40.451][54308294][info][runtime] [source/common/runtime/runtime_impl.cc:551] RTDS has finished initialization
[2025-12-30 15:33:40.451][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:266] continue initializing secondary clusters
[2025-12-30 15:33:40.451][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:198] maybe finish initialize state: 2
[2025-12-30 15:33:40.451][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:207] maybe finish initialize primary init clusters empty: true
[2025-12-30 15:33:40.451][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:222] maybe finish initialize secondary init clusters empty: true
[2025-12-30 15:33:40.451][54308294][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:242] maybe finish initialize cds api ready: false
[2025-12-30 15:33:40.451][54308294][info][upstream] [source/common/upstream/cluster_manager_impl.cc:248] cm init: all clusters initialized
[2025-12-30 15:33:40.451][54308294][warning][main] [source/server/server.cc:1012] There is no configured limit to the number of allowed active downstream connections. Configure a limit in `envoy.resource_monitors.global_downstream_max_connections` resource monitor.
[2025-12-30 15:33:40.451][54308294][info][main] [source/server/server.cc:1031] all clusters initialized. initializing init manager
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/manager_impl.cc:53] init manager Server initializing
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/target_impl.cc:15] init manager Server initializing target Listener-init-target listener_grpc
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/manager_impl.cc:49] init manager Listener-local-init-manager listener_grpc 2464161207739946363 contains no targets
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/watcher_impl.cc:14] init manager Listener-local-init-manager listener_grpc 2464161207739946363 initialized, notifying Listener-local-init-watcher listener_grpc
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/watcher_impl.cc:14] target Listener-init-target listener_grpc initialized, notifying init manager Server
[2025-12-30 15:33:40.451][54308294][debug][init] [source/common/init/watcher_impl.cc:14] init manager Server initialized, notifying RunHelper
[2025-12-30 15:33:40.451][54308294][info][config] [source/common/listener_manager/listener_manager_impl.cc:1009] all dependencies initialized. starting workers
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 0
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 1
[2025-12-30 15:33:40.451][54308301][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 2
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 3
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 4
[2025-12-30 15:33:40.451][54308301][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 5
[2025-12-30 15:33:40.451][54308301][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.451][54308302][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 6
[2025-12-30 15:33:40.451][54308301][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.451][54308305][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308301][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308305][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308294][debug][config] [source/common/listener_manager/listener_manager_impl.cc:1049] starting worker 7
[2025-12-30 15:33:40.451][54308310][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308306][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308303][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308311][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308306][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308307][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308312][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308311][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308313][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308302][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308302][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.451][54308302][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.451][54308308][debug][main] [source/server/worker_impl.cc:146] worker entering dispatch loop
[2025-12-30 15:33:40.451][54308308][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308308][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.451][54308303][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308308][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.451][54308308][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308309][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308304][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308316][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308305][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.451][54308306][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.451][54308305][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.451][54308311][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.451][54308305][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308311][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.451][54308314][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308315][debug][grpc] [source/common/grpc/google_async_client_impl.cc:54] completionThread running
[2025-12-30 15:33:40.451][54308307][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_auth
[2025-12-30 15:33:40.451][54308307][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.452][54308307][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.452][54308307][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308302][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308303][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_auth added 1 removed 0
[2025-12-30 15:33:40.452][54308303][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.452][54308303][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308306][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1247] adding TLS cluster grpc_greet
[2025-12-30 15:33:40.452][54308306][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.451][54308311][debug][upstream] [source/common/upstream/cluster_manager_impl.cc:1506] membership update for TLS cluster grpc_greet added 1 removed 0
[2025-12-30 15:33:40.452][54308294][info][main] [source/server/server.cc:1051] starting main dispatch loop





# here: grpcurl xxx 
[2025-12-30 15:33:43.330][54308306][debug][conn_handler] [source/common/listener_manager/active_tcp_listener.cc:160] [Tags: "ConnectionId":"0"] new connection from 127.0.0.1:60236
[2025-12-30 15:33:43.331][54308306][debug][http2] [source/common/http/http2/codec_impl.cc:1657] [Tags: "ConnectionId":"0"] updating connection-level initial window size to 25165824
[2025-12-30 15:33:43.331][54308306][debug][http] [source/common/http/conn_manager_impl.cc:394] [Tags: "ConnectionId":"0"] new stream
[2025-12-30 15:33:43.331][54308306][debug][http] [source/common/http/conn_manager_impl.cc:1291] [Tags: "ConnectionId":"0","StreamId":"15459428805149406927"] request headers complete (end_stream=false):
':method', 'POST'
':scheme', 'http'
':path', '/grpc.reflection.v1.ServerReflection/ServerReflectionInfo'
':authority', '127.0.0.1:50050'
'content-type', 'application/grpc'
'user-agent', 'grpcurl/dev-build (no version set) grpc-go/1.61.0'
'te', 'trailers'
'grpc-accept-encoding', 'gzip'

[2025-12-30 15:33:43.331][54308306][debug][connection] [./source/common/network/connection_impl.h:101] [Tags: "ConnectionId":"0"] current connecting state: false
[2025-12-30 15:33:43.331][54308306][debug][ext_authz] [source/extensions/filters/http/ext_authz/ext_authz.cc:420] [Tags: "ConnectionId":"0","StreamId":"15459428805149406927"] ext_authz filter is buffering the request
[2025-12-30 15:33:43.331][54308306][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"0"] Http2Visitor: remaining data payload: 8, stream_id: 1, end_stream: false
```

works

```bash
envoy -c envoy/config.good.yaml --log-level debug
```

```bash
grpcurl -plaintext 127.0.0.1:50050 list
Failed to list services: rpc error: code = Internal desc = failed retrieving the api key: empty key
```

```bash
--- envoy/config.yaml   2025-12-30 15:38:59.632423192 +0800
+++ envoy/config.good.yaml      2025-12-30 15:39:12.825486407 +0800
@@ -33,10 +33,6 @@
                 timeout: 0.5s
               transport_api_version: V3
               failure_mode_allow: false
-              with_request_body:
-                max_request_bytes: 8192
-                allow_partial_message: true
-                pack_as_bytes: true
               status_on_error:
                 code: 503
```

envoy log:

```
[2025-12-30 15:39:38.194][54361079][debug][conn_handler] [source/common/listener_manager/active_tcp_listener.cc:160] [Tags: "ConnectionId":"0"] new connection from 127.0.0.1:62304
[2025-12-30 15:39:38.194][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1657] [Tags: "ConnectionId":"0"] updating connection-level initial window size to 25165824
[2025-12-30 15:39:38.194][54361079][debug][http] [source/common/http/conn_manager_impl.cc:394] [Tags: "ConnectionId":"0"] new stream
[2025-12-30 15:39:38.194][54361079][debug][http] [source/common/http/conn_manager_impl.cc:1291] [Tags: "ConnectionId":"0","StreamId":"16322416244313732936"] request headers complete (end_stream=false):
':method', 'POST'
':scheme', 'http'
':path', '/grpc.reflection.v1.ServerReflection/ServerReflectionInfo'
':authority', '127.0.0.1:50050'
'content-type', 'application/grpc'
'user-agent', 'grpcurl/dev-build (no version set) grpc-go/1.61.0'
'te', 'trailers'
'grpc-accept-encoding', 'gzip'

[2025-12-30 15:39:38.194][54361079][debug][connection] [./source/common/network/connection_impl.h:101] [Tags: "ConnectionId":"0"] current connecting state: false
[2025-12-30 15:39:38.195][54361079][debug][router] [source/common/router/router.cc:537] [Tags: "ConnectionId":"0","StreamId":"8734763271998969001"] cluster 'grpc_auth' match for URL '/envoy.service.auth.v3.Authorization/Check'
[2025-12-30 15:39:38.195][54361079][debug][router] [source/common/router/router.cc:809] [Tags: "ConnectionId":"0","StreamId":"8734763271998969001"] router decoding headers:
':method', 'POST'
':path', '/envoy.service.auth.v3.Authorization/Check'
':authority', 'grpc_auth'
':scheme', 'http'
'te', 'trailers'
'grpc-timeout', '500m'
'content-type', 'application/grpc'
'x-envoy-internal', 'true'
'x-forwarded-for', '10.2.74.239'
'x-envoy-expected-rq-timeout-ms', '500'

[2025-12-30 15:39:38.195][54361079][debug][pool] [source/common/http/conn_pool_base.cc:78] queueing stream due to no available connections (ready=0 busy=0 connecting=0)
[2025-12-30 15:39:38.195][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:356] trying to create new connection
[2025-12-30 15:39:38.195][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:208] creating a new connection (connecting=0)
[2025-12-30 15:39:38.195][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1657] [Tags: "ConnectionId":"1"] updating connection-level initial window size to 25165824
[2025-12-30 15:39:38.195][54361079][debug][connection] [./source/common/network/connection_impl.h:101] [Tags: "ConnectionId":"1"] current connecting state: true
[2025-12-30 15:39:38.195][54361079][debug][client] [source/common/http/codec_client.cc:57] [Tags: "ConnectionId":"1"] connecting
[2025-12-30 15:39:38.195][54361079][debug][connection] [source/common/network/connection_impl.cc:1110] [Tags: "ConnectionId":"1"] connecting to 0.0.0.0:50051
[2025-12-30 15:39:38.195][54361079][debug][connection] [source/common/network/connection_impl.cc:1129] [Tags: "ConnectionId":"1"] connection in progress
[2025-12-30 15:39:38.195][54361079][debug][router] [source/common/router/router.cc:966] [Tags: "ConnectionId":"0","StreamId":"8734763271998969001"] router decoding data: 550
[2025-12-30 15:39:38.195][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"0"] Http2Visitor: remaining data payload: 8, stream_id: 1, end_stream: false
[2025-12-30 15:39:38.195][54361079][debug][connection] [source/common/network/connection_impl.cc:813] [Tags: "ConnectionId":"1"] connected
[2025-12-30 15:39:38.195][54361079][debug][client] [source/common/http/codec_client.cc:96] [Tags: "ConnectionId":"1"] connected
[2025-12-30 15:39:38.195][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:400] [Tags: "ConnectionId":"1"] attaching to next stream
[2025-12-30 15:39:38.195][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:247] [Tags: "ConnectionId":"1"] creating stream
[2025-12-30 15:39:38.195][54361079][debug][router] [source/common/router/upstream_request.cc:599] [Tags: "ConnectionId":"0","StreamId":"8734763271998969001"] pool ready
[2025-12-30 15:39:38.195][54361079][debug][client] [source/common/http/codec_client.cc:150] [Tags: "ConnectionId":"1"] encode complete
[2025-12-30 15:39:38.196][54361079][debug][router] [source/common/router/router.cc:1699] [Tags: "ConnectionId":"0","StreamId":"8734763271998969001"] upstream headers complete: end_stream=false
[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/async_client_impl.cc:197] async http request response headers (end_stream=false):
':status', '200'
'content-type', 'application/grpc'
'x-envoy-upstream-service-time', '0'

[2025-12-30 15:39:38.196][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"1"] Http2Visitor: remaining data payload: 59, stream_id: 1, end_stream: false
[2025-12-30 15:39:38.196][54361079][debug][client] [source/common/http/codec_client.cc:137] [Tags: "ConnectionId":"1"] response complete
[2025-12-30 15:39:38.196][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:282] [Tags: "ConnectionId":"1"] destroying stream: 0 active remaining, readyForStream true, currentUnusedCapacity 1024
[2025-12-30 15:39:38.196][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/async_client_impl.cc:225] async http request response trailers:
'grpc-status', '0'
'grpc-message', ''

[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/filter_manager.cc:1128] [Tags: "ConnectionId":"0","StreamId":"16322416244313732936"] Sending local reply with details ext_authz_denied
[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/conn_manager_impl.cc:1948] [Tags: "ConnectionId":"0","StreamId":"16322416244313732936"] encoding headers via codec (end_stream=true):
':status', '200'
'content-type', 'application/grpc'
'grpc-status', '13'
'grpc-message', 'failed retrieving the api key: empty key'
'date', 'Tue, 30 Dec 2025 07:39:38 GMT'
'server', 'envoy'

[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/conn_manager_impl.cc:2063] [Tags: "ConnectionId":"0","StreamId":"16322416244313732936"] Codec completed encoding stream.
[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/conn_manager_impl.cc:258] [Tags: "ConnectionId":"0","StreamId":"16322416244313732936"] doEndStream() resetting stream
[2025-12-30 15:39:38.196][54361079][debug][http] [source/common/http/conn_manager_impl.cc:2020] [Tags: "ConnectionId":"0","StreamId":"16322416244313732936"] stream reset: reset reason: local reset, response details: -
[2025-12-30 15:39:38.196][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.196][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1245] [Tags: "ConnectionId":"0"] sent reset code=0
[2025-12-30 15:39:38.196][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1404] [Tags: "ConnectionId":"0"] stream 1 closed: 0
[2025-12-30 15:39:38.196][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1467] [Tags: "ConnectionId":"0"] Recouping 0 bytes of flow control window for stream 1.
[2025-12-30 15:39:38.196][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.196][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1404] [Tags: "ConnectionId":"1"] stream 1 closed: 0
[2025-12-30 15:39:38.196][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1467] [Tags: "ConnectionId":"1"] Recouping 0 bytes of flow control window for stream 1.
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:394] [Tags: "ConnectionId":"0"] new stream
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:1291] [Tags: "ConnectionId":"0","StreamId":"4121229211447141978"] request headers complete (end_stream=false):
':method', 'POST'
':scheme', 'http'
':path', '/grpc.reflection.v1.ServerReflection/ServerReflectionInfo'
':authority', '127.0.0.1:50050'
'content-type', 'application/grpc'
'user-agent', 'grpcurl/dev-build (no version set) grpc-go/1.61.0'
'te', 'trailers'
'grpc-accept-encoding', 'gzip'

[2025-12-30 15:39:38.197][54361079][debug][connection] [./source/common/network/connection_impl.h:101] [Tags: "ConnectionId":"0"] current connecting state: false
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:537] [Tags: "ConnectionId":"0","StreamId":"13971772638230872526"] cluster 'grpc_auth' match for URL '/envoy.service.auth.v3.Authorization/Check'
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:809] [Tags: "ConnectionId":"0","StreamId":"13971772638230872526"] router decoding headers:
':method', 'POST'
':path', '/envoy.service.auth.v3.Authorization/Check'
':authority', 'grpc_auth'
':scheme', 'http'
'te', 'trailers'
'grpc-timeout', '500m'
'content-type', 'application/grpc'
'x-envoy-internal', 'true'
'x-forwarded-for', '10.2.74.239'
'x-envoy-expected-rq-timeout-ms', '500'

[2025-12-30 15:39:38.197][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:330] [Tags: "ConnectionId":"1"] using existing fully connected connection
[2025-12-30 15:39:38.197][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:247] [Tags: "ConnectionId":"1"] creating stream
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/upstream_request.cc:599] [Tags: "ConnectionId":"0","StreamId":"13971772638230872526"] pool ready
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:966] [Tags: "ConnectionId":"0","StreamId":"13971772638230872526"] router decoding data: 549
[2025-12-30 15:39:38.197][54361079][debug][client] [source/common/http/codec_client.cc:150] [Tags: "ConnectionId":"1"] encode complete
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"0"] Http2Visitor: remaining data payload: 8, stream_id: 3, end_stream: false
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:1699] [Tags: "ConnectionId":"0","StreamId":"13971772638230872526"] upstream headers complete: end_stream=false
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/async_client_impl.cc:197] async http request response headers (end_stream=false):
':status', '200'
'content-type', 'application/grpc'
'x-envoy-upstream-service-time', '0'

[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"1"] Http2Visitor: remaining data payload: 59, stream_id: 3, end_stream: false
[2025-12-30 15:39:38.197][54361079][debug][client] [source/common/http/codec_client.cc:137] [Tags: "ConnectionId":"1"] response complete
[2025-12-30 15:39:38.197][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:282] [Tags: "ConnectionId":"1"] destroying stream: 0 active remaining, readyForStream true, currentUnusedCapacity 1024
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/async_client_impl.cc:225] async http request response trailers:
'grpc-status', '0'
'grpc-message', ''

[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/filter_manager.cc:1128] [Tags: "ConnectionId":"0","StreamId":"4121229211447141978"] Sending local reply with details ext_authz_denied
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:1948] [Tags: "ConnectionId":"0","StreamId":"4121229211447141978"] encoding headers via codec (end_stream=true):
':status', '200'
'content-type', 'application/grpc'
'grpc-status', '13'
'grpc-message', 'failed retrieving the api key: empty key'
'date', 'Tue, 30 Dec 2025 07:39:38 GMT'
'server', 'envoy'

[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:2063] [Tags: "ConnectionId":"0","StreamId":"4121229211447141978"] Codec completed encoding stream.
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:258] [Tags: "ConnectionId":"0","StreamId":"4121229211447141978"] doEndStream() resetting stream
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:2020] [Tags: "ConnectionId":"0","StreamId":"4121229211447141978"] stream reset: reset reason: local reset, response details: -
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1245] [Tags: "ConnectionId":"0"] sent reset code=0
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1404] [Tags: "ConnectionId":"0"] stream 3 closed: 0
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1467] [Tags: "ConnectionId":"0"] Recouping 0 bytes of flow control window for stream 3.
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1404] [Tags: "ConnectionId":"1"] stream 3 closed: 0
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1467] [Tags: "ConnectionId":"1"] Recouping 0 bytes of flow control window for stream 3.
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:394] [Tags: "ConnectionId":"0"] new stream
[2025-12-30 15:39:38.197][54361079][debug][http] [source/common/http/conn_manager_impl.cc:1291] [Tags: "ConnectionId":"0","StreamId":"17260491390959743518"] request headers complete (end_stream=false):
':method', 'POST'
':scheme', 'http'
':path', '/grpc.reflection.v1.ServerReflection/ServerReflectionInfo'
':authority', '127.0.0.1:50050'
'content-type', 'application/grpc'
'user-agent', 'grpcurl/dev-build (no version set) grpc-go/1.61.0'
'te', 'trailers'
'grpc-accept-encoding', 'gzip'

[2025-12-30 15:39:38.197][54361079][debug][connection] [./source/common/network/connection_impl.h:101] [Tags: "ConnectionId":"0"] current connecting state: false
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:537] [Tags: "ConnectionId":"0","StreamId":"16900236919855176354"] cluster 'grpc_auth' match for URL '/envoy.service.auth.v3.Authorization/Check'
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:809] [Tags: "ConnectionId":"0","StreamId":"16900236919855176354"] router decoding headers:
':method', 'POST'
':path', '/envoy.service.auth.v3.Authorization/Check'
':authority', 'grpc_auth'
':scheme', 'http'
'te', 'trailers'
'grpc-timeout', '500m'
'content-type', 'application/grpc'
'x-envoy-internal', 'true'
'x-forwarded-for', '10.2.74.239'
'x-envoy-expected-rq-timeout-ms', '500'

[2025-12-30 15:39:38.197][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:330] [Tags: "ConnectionId":"1"] using existing fully connected connection
[2025-12-30 15:39:38.197][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:247] [Tags: "ConnectionId":"1"] creating stream
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/upstream_request.cc:599] [Tags: "ConnectionId":"0","StreamId":"16900236919855176354"] pool ready
[2025-12-30 15:39:38.197][54361079][debug][router] [source/common/router/router.cc:966] [Tags: "ConnectionId":"0","StreamId":"16900236919855176354"] router decoding data: 550
[2025-12-30 15:39:38.197][54361079][debug][client] [source/common/http/codec_client.cc:150] [Tags: "ConnectionId":"1"] encode complete
[2025-12-30 15:39:38.197][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"0"] Http2Visitor: remaining data payload: 8, stream_id: 5, end_stream: false
[2025-12-30 15:39:38.198][54361079][debug][router] [source/common/router/router.cc:1699] [Tags: "ConnectionId":"0","StreamId":"16900236919855176354"] upstream headers complete: end_stream=false
[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/async_client_impl.cc:197] async http request response headers (end_stream=false):
':status', '200'
'content-type', 'application/grpc'
'x-envoy-upstream-service-time', '0'

[2025-12-30 15:39:38.198][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1825] [Tags: "ConnectionId":"1"] Http2Visitor: remaining data payload: 59, stream_id: 5, end_stream: false
[2025-12-30 15:39:38.198][54361079][debug][client] [source/common/http/codec_client.cc:137] [Tags: "ConnectionId":"1"] response complete
[2025-12-30 15:39:38.198][54361079][debug][pool] [source/common/conn_pool/conn_pool_base.cc:282] [Tags: "ConnectionId":"1"] destroying stream: 0 active remaining, readyForStream true, currentUnusedCapacity 1024
[2025-12-30 15:39:38.198][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/async_client_impl.cc:225] async http request response trailers:
'grpc-status', '0'
'grpc-message', ''

[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/filter_manager.cc:1128] [Tags: "ConnectionId":"0","StreamId":"17260491390959743518"] Sending local reply with details ext_authz_denied
[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/conn_manager_impl.cc:1948] [Tags: "ConnectionId":"0","StreamId":"17260491390959743518"] encoding headers via codec (end_stream=true):
':status', '200'
'content-type', 'application/grpc'
'grpc-status', '13'
'grpc-message', 'failed retrieving the api key: empty key'
'date', 'Tue, 30 Dec 2025 07:39:38 GMT'
'server', 'envoy'

[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/conn_manager_impl.cc:2063] [Tags: "ConnectionId":"0","StreamId":"17260491390959743518"] Codec completed encoding stream.
[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/conn_manager_impl.cc:258] [Tags: "ConnectionId":"0","StreamId":"17260491390959743518"] doEndStream() resetting stream
[2025-12-30 15:39:38.198][54361079][debug][http] [source/common/http/conn_manager_impl.cc:2020] [Tags: "ConnectionId":"0","StreamId":"17260491390959743518"] stream reset: reset reason: local reset, response details: -
[2025-12-30 15:39:38.198][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.198][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1245] [Tags: "ConnectionId":"0"] sent reset code=0
[2025-12-30 15:39:38.198][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1404] [Tags: "ConnectionId":"0"] stream 5 closed: 0
[2025-12-30 15:39:38.198][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1467] [Tags: "ConnectionId":"0"] Recouping 0 bytes of flow control window for stream 5.
[2025-12-30 15:39:38.198][54361079][debug][router] [source/common/router/router.cc:1145] Executing cleanup(): resetting retry_state_ and disabling timers
[2025-12-30 15:39:38.198][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1404] [Tags: "ConnectionId":"1"] stream 5 closed: 0
[2025-12-30 15:39:38.198][54361079][debug][http2] [source/common/http/http2/codec_impl.cc:1467] [Tags: "ConnectionId":"1"] Recouping 0 bytes of flow control window for stream 5.
[2025-12-30 15:39:38.198][54361079][debug][connection] [source/common/network/connection_impl.cc:777] [Tags: "ConnectionId":"0"] remote close
[2025-12-30 15:39:38.198][54361079][debug][connection] [source/common/network/connection_impl.cc:317] [Tags: "ConnectionId":"0"] closing socket: 0
[2025-12-30 15:39:38.198][54361079][debug][conn_handler] [source/common/listener_manager/active_stream_listener_base.cc:124] [Tags: "ConnectionId":"0"] adding to cleanup list
[2025-12-30 15:39:38.198][54361079][debug][connection] [source/common/network/connection_impl.cc:152] [Tags: "ConnectionId":"0"] Not closing conn, socket is not open
```