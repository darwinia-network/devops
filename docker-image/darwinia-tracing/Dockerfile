FROM ubuntu:22.04

ARG DARWINIA_VERSION
ARG USERNAME=darwinia
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid "$USER_GID" "$USERNAME" \
  && useradd --uid "$USER_UID" --gid "$USER_GID" -m "$USERNAME" \
  && apt-get update && apt-get install -y --no-install-recommends ca-certificates curl libstdc++6 zstd \
  && rm -rf /var/lib/apt/lists/* \
  && install -d -o "$USERNAME" -g "$USERNAME" /data "/home/$USERNAME/darwinia-nodes" \
  && ln -s "/home/$USERNAME/darwinia-nodes/darwinia" /usr/local/bin/darwinia

USER $USERNAME
WORKDIR /home/$USERNAME/darwinia-nodes

RUN curl -fsSL --retry 3 -o node.tar.zst "https://github.com/darwinia-network/darwinia/releases/download/$DARWINIA_VERSION/darwinia-tracing-x86_64-linux-gnu.tar.zst" \
  && tar --zstd -xf node.tar.zst darwinia \
  && rm node.tar.zst \
  && /usr/local/bin/darwinia --version

COPY --chown=$USER_UID:$USER_GID overridden-runtimes ./overridden-runtimes

EXPOSE 9933 9944

ENTRYPOINT [ "/usr/local/bin/darwinia" ]
