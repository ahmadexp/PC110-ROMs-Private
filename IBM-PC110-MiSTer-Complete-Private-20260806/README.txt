IBM PC110 COMPLETE PRIVATE MISTER PACKAGE
=========================================

PRIVATE USE ONLY. DO NOT UPLOAD OR REDISTRIBUTE THIS ARCHIVE.

This package contains everything needed to run the IBM PC110 core on a
standard MiSTer system:

  * Hardware-verified IBM PC110 MiSTer RBF
  * PersonaWare English 2.0.6 VHD
  * Native 2-head, 32-sector, 128-cylinder VHD metadata
  * Prepared IBM PC110 BIOS flash image
  * MiSTer boot0.rom and boot1.rom splits
  * IBM PC110 Japanese font ROM image
  * Backup-first installer and complete SHA-256 payload manifest
  * COM1/internal-modem MiSTer transport configuration

INSTALLATION

1. Copy this complete directory to the MiSTer SD card or to /tmp on MiSTer.
2. Open a MiSTer Linux terminal or connect through SSH.
3. Run:

     cd /path/to/IBM-PC110-MiSTer-Complete-Private-20260806
     sh install.sh

The installer verifies every payload file, switches MiSTer to the menu, and
backs up every replaced core, VHD, metadata, ROM, and selector file under:

  /media/fat/backup/IBM-PC110-<timestamp>

Each file is copied through a temporary name, renamed atomically, and checked
against the source after installation.

USING THE CORE

Open IBM PC110 under Computers. If the included PersonaWare disk is not
selected automatically, mount this file at IDE 0-0:

  /media/fat/games/ao486/Personaware-disk.vhd

Then select Reset and apply HDD. The browser-visible name is IBM PC110. The
internal service and Home directory remain AO486 so the core works with stock
MiSTer Main.

VERIFIED COMPONENT CHECKSUMS

Core:
  468ef3fd5fc7d8dc0e4224eb8b99633075a782cb083ada025633a21b7b2cb332

PersonaWare English 2.0.6 VHD:
  bb080741f5aac4a6cf9a47672a496c64ab4e332cd7e8535ce9d658e5707867e0

Prepared PC110 BIOS:
  e906af0cb235ef490b9d5d24eab300bcf865bd112dd8a096bdf1890816933eaa

Japanese font ROM:
  9829fdb8281c12022dc3b77686044ed1a5213ab526ce4329f2841cd64171784c

The core completed IBM BIOS POST with error count 00 and first error code 0000
on two DE10-Nano MiSTer systems. PersonaWare English 2.0.6 passed its separate
release verification and includes restored lower LCD captions and the NOEMS
startup fix.

LEGAL NOTICE

The included IBM firmware and PersonaWare software are not covered by the
FPGA core's GPL license. This archive is prepared only for the owner's private
use and must remain private.
