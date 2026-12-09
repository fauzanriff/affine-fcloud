# Patched AFFiNE image: the official release with only the web frontend
# replaced by this fork's build. Built by .github/workflows/fcloud-release.yml
# with the build context set to packages/frontend/apps/web/dist (no *.map).
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

# Drop the official web build but keep the admin and mobile apps, which are
# separate builds in their own folders.
RUN find /app/static -mindepth 1 -maxdepth 1 ! -name admin ! -name mobile -exec rm -rf {} +
COPY . /app/static/

ARG BASE_IMAGE
ARG FRONTEND_COMMIT
LABEL org.opencontainers.image.source="https://github.com/fauzanriff/affine-fcloud" \
      org.opencontainers.image.revision="${FRONTEND_COMMIT}" \
      org.opencontainers.image.base.name="${BASE_IMAGE}"
