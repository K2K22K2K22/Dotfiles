# Fedora Maintenance Makefile

SHELL := /bin/bash
.SHELLFLAGS := -eu -c

.DEFAULT_GOAL := default

.PHONY: default help check update flatpak autoremove clean firmware

# One check pass before any target that changes the system (also safe under -j).
update flatpak autoremove clean firmware: check

# ---------------------------------
# Default: FULL MAINTENANCE
# ---------------------------------
default: check update flatpak autoremove clean
	@echo "Fedora maintenance completed."

# ---------------------------------
# Help
# ---------------------------------
help:
	@echo ""
	@echo "Fedora Maintenance"
	@echo "------------------"
	@echo "make              Run full maintenance"
	@echo ""
	@echo "Optional targets:"
	@echo "  make update      Upgrade system packages"
	@echo "  make flatpak     Update Flatpak apps"
	@echo "  make autoremove  Remove unused packages"
	@echo "  make clean       Clean DNF cache"
	@echo "  make firmware    Check firmware updates (fwupd)"
	@echo ""

# ---------------------------------
# Checks
# ---------------------------------
check:
	@command -v dnf >/dev/null || { echo "dnf not found"; exit 1; }
	@command -v flatpak >/dev/null || echo "Flatpak not installed (skipping)"
	@command -v fwupdmgr >/dev/null || echo "fwupd not installed (firmware skipped)"
	@echo " Checks complete"

# ---------------------------------
# System Update
# ---------------------------------
update:
	@echo " Updating Fedora packages..."
	sudo dnf upgrade --refresh -y

# ---------------------------------
# Flatpak
# ---------------------------------
flatpak:
	@if command -v flatpak >/dev/null; then \
		echo " Updating Flatpak apps..."; \
		flatpak update -y; \
	else \
		echo " Skipping Flatpak"; \
	fi

# ---------------------------------
# Remove unused packages
# ---------------------------------
autoremove:
	@echo " Removing unused packages..."
	sudo dnf autoremove -y

# ---------------------------------
# Clean cache
# ---------------------------------
clean:
	@echo " Cleaning DNF cache..."
	sudo dnf clean all
	rm -rf ~/.cache/thumbnails/*
	@echo "Cache cleaned"

# ---------------------------------
# Firmware Updates
# ---------------------------------
firmware:
	@if command -v fwupdmgr >/dev/null; then \
		echo " Checking firmware updates..."; \
		sudo fwupdmgr refresh --force; \
		sudo fwupdmgr get-updates; \
	else \
		echo " fwupd not installed"; \
	fi
