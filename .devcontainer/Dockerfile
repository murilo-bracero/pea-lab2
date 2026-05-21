FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Full TeX Live + tooling
RUN apt-get update && \
    apt-get -y install --no-install-recommends \
        texlive-full \
        pandoc \
        latexmk \
        biber \
        make git procps locales curl \
        cpanminus && \
    rm -rf /var/lib/apt/lists/*

# Locale
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    dpkg-reconfigure --frontend=noninteractive locales && \
    update-locale LANG=en_US.UTF-8
ENV LANG=en_US.UTF-8 LANGUAGE=en_US.UTF-8 LC_ALL=en_US.UTF-8

# latexindent Perl dependencies
RUN cpanm --notest Log::Dispatch::File YAML::Tiny File::HomeDir