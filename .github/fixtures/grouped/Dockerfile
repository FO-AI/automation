# Fails unless the build argument arrives, and has a RUN layer for the layer cache to hold.
FROM busybox:1.37 AS build
ARG GREETING
RUN test "$GREETING" = "hello=world" && echo "$GREETING" > /greeting.txt

FROM scratch
COPY --from=build /greeting.txt /greeting.txt
COPY hello.txt /hello.txt
