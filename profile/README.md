<a href="https://scoexpert.com"><img src="https://raw.githubusercontent.com/scoexpert/.github/main/profile/scoexpert-logo.png" alt="SCO Expert" width="240"></a>

# Modern software and drivers for SCO OpenServer 5

SCO OpenServer 5 still runs real businesses. The application usually works fine. The trouble is everything around it: no modern TLS, an SSH server that current clients refuse, and hardware that is getting old.

We build the missing pieces and publish them here, free for anyone to use.

## Start here

| If you want to | Use |
| --- | --- |
| Run OpenServer as a virtual machine | [VirtIO disk and network drivers](https://github.com/scoexpert/sco-openserver-proxmox) for Proxmox and KVM |
| Put modern tools on an existing system | On 5.0.7, [entropyd](https://github.com/scoexpert/entropyd-for-SCO-OpenServer-5) first, then [curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5) and [GNU tar](https://github.com/scoexpert/Tar-1.34-for-SCO-OpenServer-5). On 5.0.6, start with curl. On 5.0.5, follow [the 5.0.5 guide](https://scoexpert.com/guides/openssh-sco-openserver-5-0-5/). The rest can then be downloaded directly |
| Log in from a current computer | [OpenSSH](https://github.com/scoexpert/OpenSSH-for-SCO-OpenServer-5) |
| Back up to Linux or a NAS | [rsync](https://github.com/scoexpert/rsync-for-SCO-OpenServer-5) |
| Send email through a modern mail service | [msmtp](https://github.com/scoexpert/msmtp-1.8.34-for-SCO-OpenServer-5) |
| Find your installation CD | [OpenServer installation ISOs](https://scoexpert.com/guides/sco-openserver-installation-isos/) |

## Everything we have built

- **Network and security:** [curl](https://github.com/scoexpert/curl-for-SCO-OpenServer-5), [entropyd](https://github.com/scoexpert/entropyd-for-SCO-OpenServer-5), [OpenSSH](https://github.com/scoexpert/OpenSSH-for-SCO-OpenServer-5), [OpenSSL](https://github.com/scoexpert/OpenSSL-3.5.0-for-SCO-OpenServer-5), [rsync](https://github.com/scoexpert/rsync-for-SCO-OpenServer-5), [msmtp](https://github.com/scoexpert/msmtp-1.8.34-for-SCO-OpenServer-5)
- **Languages and data:** Python [3.10](https://github.com/scoexpert/Python-3.10.13-for-SCO-OpenServer-5), [3.7](https://github.com/scoexpert/Python-3.7.17-for-SCO-OpenServer-5), [3.6](https://github.com/scoexpert/Python-3.6.15-for-SCO-OpenServer-5), [3.4](https://github.com/scoexpert/Python-3.4.10-for-SCO-OpenServer-5) and [2.7](https://github.com/scoexpert/Python-2.7.18-for-SCO-OpenServer-5), [Perl](https://github.com/scoexpert/Perl-5.38.2-for-SCO-OpenServer-5), [Lua](https://github.com/scoexpert/Lua-for-SCO-OpenServer-5), [PostgreSQL](https://github.com/scoexpert/PostgreSQL-15.20-for-SCO-OpenServer-5), [SQLite](https://github.com/scoexpert/sqlite-sco-openserver), [jq](https://github.com/scoexpert/jq-1.7.1-for-SCO-OpenServer-5), [POSIX threads](https://github.com/scoexpert/FSU-Pthreads-3.14-for-SCO-OpenServer-5)
- **Shell and files:** [bash](https://github.com/scoexpert/Bash-for-SCO-OpenServer-5), [Midnight Commander](https://github.com/scoexpert/Midnight-Commander-4.8.14-for-SCO-OpenServer-5), [screen](https://github.com/scoexpert/screen-4.5.1-for-SCO-OpenServer-5), [top](https://github.com/scoexpert/top-for-SCO-OpenServer-5), [dialog](https://github.com/scoexpert/dialog-for-SCO-OpenServer-5), [nano](https://github.com/scoexpert/Nano-2.9.8-for-SCO-OpenServer-5), [coreutils](https://github.com/scoexpert/Coreutils-for-SCO-OpenServer-5), [findutils](https://github.com/scoexpert/Findutils-4.8.0-for-SCO-OpenServer-5), [grep](https://github.com/scoexpert/Grep-for-SCO-OpenServer-5), [sed](https://github.com/scoexpert/Sed-for-SCO-OpenServer-5), [gawk](https://github.com/scoexpert/Gawk-5.1.1-for-SCO-OpenServer-5)
- **Archives:** [tar](https://github.com/scoexpert/Tar-1.34-for-SCO-OpenServer-5), [gzip](https://github.com/scoexpert/Gzip-1.13-for-SCO-OpenServer-5), [xz](https://github.com/scoexpert/XZ-5.8.3-for-SCO-OpenServer-5), [Zstandard](https://github.com/scoexpert/zstd-for-SCO-OpenServer-5)
- **Printing and PDF:** [CUPS](https://github.com/scoexpert/CUPS-1.5.4-for-SCO-OpenServer-5), [Ghostscript](https://github.com/scoexpert/Ghostscript-9.06-for-SCO-OpenServer-5), [a2ps](https://github.com/scoexpert/a2ps-4.14-for-SCO-OpenServer-5)
- **Virtual machines:** [VirtIO drivers and install discs](https://github.com/scoexpert/sco-openserver-proxmox) for Proxmox and KVM, [vmtoolsd](https://github.com/scoexpert/vmtoolsd-1.0-for-SCO-OpenServer-5) for VMware

Check the repository for your exact OpenServer release before you install. Most builds were made for 5.0.6 or 5.0.7.

## Guides and reference

- [Software downloads, with notes on each tool](https://scoexpert.com/guides/sco-openserver-5-binaries/)
- [Running OpenServer on Proxmox](https://scoexpert.com/guides/sco-openserver-proxmox-virtio-drivers/)
- [Resetting a lost root password](https://scoexpert.com/guides/reset-root-password-sco-openserver/)
- [SCO technical articles](https://scoexpert.com/kb/), searchable
- [Mirror of ftp.sco.com](https://ftp.scoexpert.com/) and [the Skunkware archive](https://ftp2.scoexpert.com/)

## Need a hand?

If a build does not work for you, open an issue on its repository.

If you have a SCO system that has failed, or one you need looked after or moved, [get in touch](https://scoexpert.com/contact/). We have worked on OpenServer for more than 20 years and support the system you already have.

[scoexpert.com](https://scoexpert.com)
