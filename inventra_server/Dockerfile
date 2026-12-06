# ─── 1) Derleme ──────────────────────────────────────────────────────────────
FROM dart:stable AS build
WORKDIR /app
# pubspec.lock repoda yok; bağımlılıklar derleme sırasında çözülür
COPY pubspec.yaml ./
RUN dart pub get
COPY . .
RUN dart compile exe bin/server.dart -o /app/inventra_server

# ─── 2) Çalışma imajı ────────────────────────────────────────────────────────
FROM debian:stable-slim
# Dart sqlite3 paketi libsqlite3.so dosyasını arar; libsqlite3-dev + kısayol bunu sağlar
RUN apt-get update && \
    apt-get install -y --no-install-recommends libsqlite3-dev ca-certificates && \
    rm -rf /var/lib/apt/lists/* && \
    ln -sf /usr/lib/x86_64-linux-gnu/libsqlite3.so.0 /usr/lib/x86_64-linux-gnu/libsqlite3.so
WORKDIR /app
COPY --from=build /app/inventra_server .
# Veriler (inventra.db, config.json) burada; Coolify'da kalıcı volume bağlanır
VOLUME /app/data
EXPOSE 5000
CMD ["./inventra_server"]