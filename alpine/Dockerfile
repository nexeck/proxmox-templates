FROM docker.io/library/alpine:3.25

# Base packages matching Proxmox's official Alpine template + SSH & Ansible prerequisites
RUN apk add --no-cache \
    alpine-base \
    openrc \
    dhcpcd \
    doas \
    logrotate \
    ca-certificates \
    tzdata \
    openssh-server \
    python3 \
    iproute2-minimal

# Proxmox/LXC-specific OpenRC configuration
RUN sed -i 's/^#\?rc_sys=.*/rc_sys="lxc"/' /etc/rc.conf \
    && sed -i 's/^#\?rc_tty_number=.*/rc_tty_number=12/' /etc/rc.conf

# Configure OpenRC runlevels
RUN rc-update add bootmisc boot \
    && rc-update add devfs boot \
    && rc-update add syslog boot \
    && rc-update add crond default \
    && rc-update add networking default \
    && rc-update add sshd default

COPY rootfs/ /

# Ensure sshd_config.d drop-ins are evaluated first (first match wins in OpenSSH)
RUN sed -i '\|^[[:space:]]*Include /etc/ssh/sshd_config\.d/\*\.conf$|d' /etc/ssh/sshd_config \
    && sed -i '1i Include /etc/ssh/sshd_config.d/*.conf' /etc/ssh/sshd_config

# Unlock root account for SSH public-key authentication (no password login)
RUN sed -i 's/^root:[^:]*:/root:*:/' /etc/shadow \
    && mkdir -p /root/.ssh \
    && chmod 0700 /root/.ssh

# Remove any pre-generated host keys so each LXC generates unique keys on first boot
RUN rm -f /etc/ssh/ssh_host_*
