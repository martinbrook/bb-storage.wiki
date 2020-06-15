```
vgrade@vgrade-XPS-13-9370:~/buildbarn-auth/bb-deployments$ bazel build --config=mycluster-ubuntu16-04 --remote_header=authorization="Bearer notavalidjwt"  @abseil-hello//:hello_main
INFO: Options provided by the client:
  Inherited 'common' options: --isatty=1 --terminal_columns=203
INFO: Found applicable config definition build:mycluster-ubuntu16-04 in file /home/vgrade/buildbarn-auth/bb-deployments/.bazelrc: --config=mycluster --config=rbe-ubuntu16-04 --jobs=64
INFO: Found applicable config definition build:mycluster in file /home/vgrade/buildbarn-auth/bb-deployments/.bazelrc: --remote_executor=grpc://localhost:8980 --remote_instance_name=remote-execution
INFO: Found applicable config definition build:rbe-ubuntu16-04 in file /home/vgrade/buildbarn-auth/bb-deployments/.bazelrc: --action_env=BAZEL_DO_NOT_DETECT_CPP_TOOLCHAIN=1 --crosstool_top=@rbe_default//cc:toolchain --extra_execution_platforms=@rbe_default//config:platform --extra_toolchains=@rbe_default//config:cc-toolchain --host_java_toolchain=@bazel_tools//tools/jdk:toolchain_hostjdk8 --host_javabase=@rbe_default//java:jdk --host_platform=@rbe_default//config:platform --java_toolchain=@bazel_tools//tools/jdk:toolchain_hostjdk8 --javabase=@rbe_default//java:jdk --platforms=@rbe_default//config:platform --action_env=PATH=/bin:/usr/bin --cpu=k8 --host_cpu=k8
INFO: Invocation ID: cd05c3f5-6768-4b3e-bfe8-e9f3a1e5d34f
ERROR: java.io.IOException: io.grpc.StatusRuntimeException: UNAUTHENTICATED: REX says no , invalid jwt
	at com.google.devtools.build.lib.remote.RemoteServerCapabilities.get(RemoteServerCapabilities.java:82)
	at com.google.devtools.build.lib.remote.RemoteModule.verifyServerCapabilities(RemoteModule.java:148)
	at com.google.devtools.build.lib.remote.RemoteModule.beforeCommand(RemoteModule.java:346)
	at com.google.devtools.build.lib.runtime.BlazeCommandDispatcher.execExclusively(BlazeCommandDispatcher.java:384)
	at com.google.devtools.build.lib.runtime.BlazeCommandDispatcher.exec(BlazeCommandDispatcher.java:229)
	at com.google.devtools.build.lib.server.GrpcServerImpl.executeCommand(GrpcServerImpl.java:654)
	at com.google.devtools.build.lib.server.GrpcServerImpl.lambda$run$2(GrpcServerImpl.java:720)
	at io.grpc.Context$1.run(Context.java:595)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source)
	at java.base/java.lang.Thread.run(Unknown Source)
Caused by: io.grpc.StatusRuntimeException: UNAUTHENTICATED: REX says no , invalid jwt
	at io.grpc.stub.ClientCalls.toStatusRuntimeException(ClientCalls.java:233)
	at io.grpc.stub.ClientCalls.getUnchecked(ClientCalls.java:214)
	at io.grpc.stub.ClientCalls.blockingUnaryCall(ClientCalls.java:139)
	at build.bazel.remote.execution.v2.CapabilitiesGrpc$CapabilitiesBlockingStub.getCapabilities(CapabilitiesGrpc.java:221)
	at com.google.devtools.build.lib.remote.RemoteServerCapabilities.lambda$get$0(RemoteServerCapabilities.java:77)
	at com.google.devtools.build.lib.remote.Retrier.execute(Retrier.java:237)
	at com.google.devtools.build.lib.remote.RemoteRetrier.execute(RemoteRetrier.java:116)
	at com.google.devtools.build.lib.remote.RemoteServerCapabilities.get(RemoteServerCapabilities.java:77)
	... 10 more

ERROR: Failed to query remote execution capabilities: UNAUTHENTICATED: REX says no , invalid jwt
vgrade@vgrade-XPS-13-9370:~/buildbarn-auth/bb-deployments$ bazel build --config=mycluster-ubuntu16-04 --remote_header=authorization="Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhdWQiOiJodHRwczovL2Rldi02NTQ3NTIub2t0YS5jb20vb2F1dGgyL2RlZmF1bHQvdjEvdG9rZW4iLCJqdGkiOiJjM2QyYWU5OC1lNjA0LTQ5NjktYWUxYi0xODI1ZDYzMDk0MDMiLCJpYXQiOjE1OTE2Mzk0NzYsImV4cCI6MTU5MTYzOTc3NywiaXNzIjoiMG9hZWJiMHJsZFFLOTkzQ0U0eDYiLCJzdWIiOiIwb2FlYmIwcmxkUUs5OTNDRTR4NiJ9.jnryXwn91hJiu5x8hpF5dyN01OeV8FywzdLZvvMoCX0"  @abseil-hello//:hello_main
INFO: Invocation ID: 79515f17-6069-4ba4-8504-a13f77b7eaae
DEBUG: /home/vgrade/.cache/bazel/_bazel_vgrade/250e3407deb7ed0ada5dc2d75ee3bf82/external/bazel_toolchains/rules/rbe_repo/version_check.bzl:68:14: 
Current running Bazel is ahead of bazel-toolchains repo. Please update your pin to bazel-toolchains repo in your WORKSPACE file.
DEBUG: /home/vgrade/.cache/bazel/_bazel_vgrade/250e3407deb7ed0ada5dc2d75ee3bf82/external/bazel_toolchains/rules/rbe_repo/checked_in.bzl:125:14: rbe_default not using checked in configs; Bazel version 3.2.0 was picked/selected but no checked in config was found in map {"0.20.0": ["8.0.0"], "0.21.0": ["8.0.0"], "0.22.0": ["8.0.0", "9.0.0"], "0.23.0": ["8.0.0", "9.0.0"], "0.23.1": ["8.0.0", "9.0.0"], "0.23.2": ["9.0.0"], "0.24.0": ["9.0.0"], "0.24.1": ["9.0.0"], "0.25.0": ["9.0.0"], "0.25.1": ["9.0.0"], "0.25.2": ["9.0.0"], "0.26.0": ["9.0.0"], "0.26.1": ["9.0.0"], "0.27.0": ["9.0.0"], "0.27.1": ["9.0.0"], "0.28.0": ["9.0.0"], "0.28.1": ["9.0.0"], "0.29.0": ["9.0.0"], "0.29.1": ["9.0.0", "10.0.0"], "1.0.0": ["9.0.0", "10.0.0"], "1.0.1": ["10.0.0"], "1.1.0": ["10.0.0"], "1.2.0": ["10.0.0"], "1.2.1": ["10.0.0"], "2.0.0": ["10.0.0"], "2.1.0": ["10.0.0"], "2.1.1": ["10.0.0", "11.0.0"], "2.2.0": ["11.0.0"], "3.0.0": ["11.0.0"], "3.1.0": ["11.0.0"]}
DEBUG: /home/vgrade/.cache/bazel/_bazel_vgrade/250e3407deb7ed0ada5dc2d75ee3bf82/external/bazel_toolchains/rules/rbe_repo.bzl:477:10: Bazel 3.2.0 is used in rbe_default.
DEBUG: /home/vgrade/.cache/bazel/_bazel_vgrade/250e3407deb7ed0ada5dc2d75ee3bf82/external/bazel_toolchains/rules/rbe_repo/util.bzl:166:10: Found docker tool in /usr/bin/docker
INFO: Analyzed target @abseil-hello//:hello_main (24 packages loaded, 290 targets configured).
INFO: Found 1 target...
INFO: Deleting stale sandbox base /home/vgrade/.cache/bazel/_bazel_vgrade/250e3407deb7ed0ada5dc2d75ee3bf82/sandbox
Target @abseil-hello//:hello_main up-to-date:
  bazel-bin/external/abseil-hello/hello_main
INFO: Elapsed time: 38.487s, Critical Path: 0.03s
INFO: 0 processes.
INFO: Build completed successfully, 1 total action
```