SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
.ONESHELL:

packaging_dir := $(abspath $(dir $(lastword $(MAKEFILE_LIST)))/..)
spec ?= $(packaging_dir)/amberol.spec
outdir ?= $(CURDIR)

.PHONY: srpm
srpm:
	specfile="$(or $(strip $(spec)),$(packaging_dir)/amberol.spec)"
	if [ -d "$$specfile" ]; then
	    specfile="$$specfile/amberol.spec"
	fi
	specfile=$$(realpath -e -- "$$specfile")

	for tool in rpmbuild rpmspec spectool cargo rustc curl tar gzip xz; do
	    if ! command -v "$$tool" >/dev/null; then
	        dnf -y install rpm-build rpmdevtools cargo rust /usr/bin/curl tar gzip xz
	        break
	    fi
	done

	mkdir -p -- "$(outdir)"
	output=$$(realpath -e -- "$(outdir)")
	work=$$(mktemp -d "$$output/.amberol-srpm.XXXXXX")
	trap 'rm -rf -- "$$work"' EXIT
	sources="$$work/SOURCES"
	mkdir -- "$$sources"

	nvr=$$(rpmspec -q --srpm --qf '%{NAME}-%{VERSION}' "$$specfile")
	spectool -g -s 0 -C "$$sources" "$$specfile"
	(cd "$$sources" && sha256sum --strict -c "$(packaging_dir)/.copr/sources.sha256")
	tar -xf "$$sources/$$nvr.tar.gz" -C "$$work"
	(
	    cd "$$work/$$nvr"
	    CARGO_HOME="$$work/cargo-home" cargo vendor --locked vendor >/dev/null
	    LC_ALL=C tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner \
	        --mode='u+rwX,go+rX,go-w' -I 'xz -T2' -cf "$$sources/vendor.tar.xz" vendor
	)

	rpmbuild -bs --nodeps --define "_topdir $$work" --define "_sourcedir $$sources" \
	    --define "_srcrpmdir $$work/SRPMS" "$$specfile"
	mv -- "$$work"/SRPMS/*.src.rpm "$$output/"
