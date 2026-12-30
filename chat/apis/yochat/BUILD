load("@rules_java//java:defs.bzl", "java_binary")
load("@rules_jvm_external//:defs.bzl", "artifact")

java_binary(
    name = "yochat",
    srcs = glob(["src/main/java/com/muchq/chat/yochat/*.java"]),
    main_class = "com.muchq.chat.yochat.App",
    visibility = ["//visibility:public"],
    deps = [
        "//chat/libs/yochat_lib:lib",
        artifact("io.netty:netty-common"),
        artifact("io.netty:netty-transport"),
        artifact("org.slf4j:slf4j-api"),
    ],
)
