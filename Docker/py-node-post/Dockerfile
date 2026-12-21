# syntax=docker/dockerfile:1
FROM python:3.14.11-slim-trixie

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# --- uv (公式イメージからバイナリだけコピー) ---
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# Node.js LTS / Git / 日本語ロケール / タイムゾーン / postgresql-client-18
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && install -d /usr/share/postgresql-common/pgdg \
 && curl -fsSL -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
      https://www.postgresql.org/media/keys/ACCC4CF8.asc \
 && echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt trixie-pgdg main" \
      > /etc/apt/sources.list.d/pgdg.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends \
      unzip vim-nox locales tzdata git postgresql-client-18 libatomic1 \
 && sed -i 's/^# *\(en_US.UTF-8\)/\1/' /etc/locale.gen \
 && locale-gen \
 && rm -rf /var/lib/apt/lists/*

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    PYTHONUNBUFFERED=1 \
    LANG=en_US.UTF-8 \
    LC_ALL=en_US.UTF-8 \
    TZ=Asia/Tokyo

# --- Node.js (fnm 経由) ---
ENV FNM_DIR=/opt/fnm \
    NODE_VERSION=26.15.0

# --- uv (公式インストーラ) ---
ENV UV_VERSION=0.13.14

RUN curl -fsSL https://fnm.vercel.app/install | bash -s -- --install-dir "$FNM_DIR" --skip-shell \
 && "$FNM_DIR/fnm" install "$NODE_VERSION" \
 && "$FNM_DIR/fnm" default "$NODE_VERSION"

RUN curl -LsSf "https://astral.sh/uv/${UV_VERSION}/install.sh" | env UV_INSTALL_DIR=/usr/local/bin UV_NO_MODIFY_PATH=1 sh

# fnm env を使わずに node / npm / npx へ PATH を通す
ENV PATH="$FNM_DIR/aliases/default/bin:$FNM_DIR:$PATH"

# Vim の日本語設定
RUN printf 'set encoding=utf-8\nset fileencodings=utf-8,euc-jp,cp932,iso-2022-jp\nset fileformats=unix,dos\nset ambiwidth=double\n' > /etc/vim/vimrc.local

# bash のエイリアス登録（"alias 名前='コマンド'"）
RUN printf '%s\n' \
    "alias ls='ls --color=auto'" \
    "alias ll='ls -alF'" \
    "alias la='ls -A'" \
    "alias l='ls -CF'" \
    "alias grep='grep --color=auto'" \
    >> /root/.bashrc

RUN mkdir -p /work

WORKDIR /work

CMD ["bash"]