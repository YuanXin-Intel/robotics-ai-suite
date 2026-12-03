# Copyright (C) 2026 Intel Corporation
#
# SPDX-License-Identifier: Apache-2.0

PACKAGE_NAME = kvm-config-tool
VERSION      = 1.0.0
ARCH         = amd64
DEB_DIR      = $(PACKAGE_NAME)_$(VERSION)_$(ARCH)
DEB_FILE     = $(DEB_DIR).deb
INSTALL_DIR  = /usr/share/$(PACKAGE_NAME)

.PHONY: all build deb clean install uninstall

all: build

## Install npm dependencies and build the frontend
build:
	npm install && npm run build

## Build the Debian package (runs build first)
deb: build
	rm -rf $(DEB_DIR)
	mkdir -p $(DEB_DIR)/DEBIAN
	mkdir -p $(DEB_DIR)$(INSTALL_DIR)
	mkdir -p $(DEB_DIR)/usr/share/applications
	mkdir -p $(DEB_DIR)/usr/share/pixmaps
	mkdir -p $(DEB_DIR)/usr/bin

	# Application files: pre-built frontend + dependency-free Node.js backend.
	# node_modules/ is build-time only and must not be shipped (it pulls in
	# vite/esbuild/rollup binaries that are flagged by binary scanners).
	cp -r _build $(DEB_DIR)$(INSTALL_DIR)/
	install -d $(DEB_DIR)$(INSTALL_DIR)/server
	install -m 644 server/api.mjs server/index.mjs $(DEB_DIR)$(INSTALL_DIR)/server/
	install -m 755 open_ui.py $(DEB_DIR)$(INSTALL_DIR)/
	@if [ -e $(DEB_DIR)$(INSTALL_DIR)/node_modules ]; then \
		echo "ERROR: node_modules must not be packaged" >&2; exit 1; fi

	# Packaging metadata
	cp debian/control  $(DEB_DIR)/DEBIAN/control
	cp debian/postinst $(DEB_DIR)/DEBIAN/postinst
	cp debian/prerm    $(DEB_DIR)/DEBIAN/prerm
	chmod 755 $(DEB_DIR)/DEBIAN/postinst $(DEB_DIR)/DEBIAN/prerm

	# Launcher and desktop integration
	install -m 755 debian/$(PACKAGE_NAME)          $(DEB_DIR)/usr/bin/$(PACKAGE_NAME)
	install -m 644 debian/$(PACKAGE_NAME).desktop   $(DEB_DIR)/usr/share/applications/
	install -m 644 debian/$(PACKAGE_NAME).svg       $(DEB_DIR)/usr/share/pixmaps/ 2>/dev/null || true

	dpkg-deb --build --root-owner-group $(DEB_DIR)
	@echo ""
	@echo "Package built: $(DEB_FILE)"
	@echo "Install with:  sudo dpkg -i $(DEB_FILE)"

## Install directly without deb packaging
install: build
	install -d $(DESTDIR)$(INSTALL_DIR)
	cp -r _build $(DESTDIR)$(INSTALL_DIR)/
	install -d $(DESTDIR)$(INSTALL_DIR)/server
	install -m 644 server/api.mjs server/index.mjs $(DESTDIR)$(INSTALL_DIR)/server/
	install -m 755 open_ui.py $(DESTDIR)$(INSTALL_DIR)/
	install -m 755 debian/$(PACKAGE_NAME) $(DESTDIR)/usr/bin/$(PACKAGE_NAME)
	install -m 644 debian/$(PACKAGE_NAME).desktop $(DESTDIR)/usr/share/applications/

## Uninstall (direct install only)
uninstall:
	rm -rf $(INSTALL_DIR)
	rm -f /usr/bin/$(PACKAGE_NAME)
	rm -f /usr/share/applications/$(PACKAGE_NAME).desktop

## Remove build artifacts
clean:
	rm -rf _build node_modules
	rm -rf $(DEB_DIR) $(DEB_FILE)
