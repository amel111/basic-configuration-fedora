basic configuration and service for using sched scx

``sudo dnf copr enable bieszczaders/kernel-cachyos``

``sudo dnf copr enable bieszczaders/kernel-cachyos-addons``

``sudo dnf install kernel-cachyos kernel-cachyos-devel-matched``

``sudo setsebool -P domain_kernel_load_modules on``

all path for .service file is
``/etc/systemd/system/``
