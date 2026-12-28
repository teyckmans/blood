FROM ubuntu:24.04
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    ca-certificates git curl gnupg build-essential libcurl4-openssl-dev libsqlite3-dev libssl-dev openssl python3 \
    && curl --proto '=https' -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key -o /tmp/key \
    && test "$(gpg --show-keys --with-colons /tmp/key | awk -F: '/^fpr:/ {print $10; exit}')" = 6084F3CF814B57C1CF12EFD515CF4D18AF4F7421 \
    && gpg --dearmor -o /usr/share/keyrings/apt-llvm.gpg /tmp/key \
    && echo 'deb [signed-by=/usr/share/keyrings/apt-llvm.gpg] https://apt.llvm.org/noble/ llvm-toolchain-noble-23 main' >/etc/apt/sources.list.d/llvm.list \
    && apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends clang-23 lld-23 libclang-rt-23-dev \
    && rm -rf /var/lib/apt/lists/* /tmp/key
ENV PATH="/opt/blood/bin:/usr/lib/llvm-23/bin:${PATH}" BLOOD_STD_STORE=/opt/blood/std-store
COPY . /opt/blood/
WORKDIR /work
CMD ["blood","--version"]
