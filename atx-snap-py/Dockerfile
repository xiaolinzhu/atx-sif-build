# Python half of ATX_snap@5f29ff9 for Stage 4 R2 (STAGE4_R2_DESIGN.md §1.2). No R: R comes from the
# Marlowe ArchR conda env + stage4_r2/Rlib at run time. No latch: shimmed by the R2 driver.
# Recorded drift from the private Latch base image: Python 3.10 (base unknown); numpy<2 and cython<3
# constraints (numpy is unpinned upstream; MACS2 2.2.9.1 needs them to build).
# dask<2025.1: dask is unpinned upstream; spatialdata==0.2.2 sets dataframe.query-planning=False, which dask>=2025.1.0
# rejects (NotImplementedError on import squidpy; run 46905991584 resolved dask 2026.11.0). 2024.12.1 imports OK.
FROM python:3.10.14-slim-bookworm
RUN apt-get update && apt-get install -y --no-install-recommends bedtools build-essential procps zlib1g-dev git \
    && rm -rf /var/lib/apt/lists/*
COPY requirements.txt /opt/req/requirements.txt
RUN printf 'numpy<2\ncython<3\ndask<2025.1\n' > /opt/req/constraints.txt \
    && python3 -m pip install --no-cache-dir -c /opt/req/constraints.txt numpy cython "setuptools==61.0.0" wheel \
    && python3 -m pip install --no-cache-dir --no-build-isolation -c /opt/req/constraints.txt MACS2==2.2.9.1 \
    && python3 -m pip install --no-cache-dir -c /opt/req/constraints.txt -r /opt/req/requirements.txt \
    && python3 -m pip install --no-cache-dir --no-deps https://github.com/atlasxomics/atx-common/archive/refs/tags/v0.1.0.tar.gz
